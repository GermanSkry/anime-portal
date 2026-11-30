# Moving to a new VPS

A one-off runbook. Delete it once the old box is gone; the steady state is in
[DEPLOYMENT.md](DEPLOYMENT.md).

Plan: same hostname, `pg_dump` the database across, verify the new origin
before any DNS change, then switch Cloudflare and decommission.

Set these once and paste the blocks as they are:

```bash
OLD=root@76.13.250.179
NEW=root@62.83.137.242        # v2202611469206569680.hotsrv.de, Debian 13, 2 vCPU, 3.8 GB
```

**Status: done except decommissioning (2026-11-30).** DNS switched at 15:35;
the public URL, the Vercel frontend, semantic search, the graph and a chat
round trip were all verified against the new box afterwards. Only step 10 is
left, and it should wait a day or two.

---

## What has to travel

Git carries the code. These are the things it does not, measured on the old
box on 2026-11-30:

| | size | why it is not in git |
|---|---|---|
| `/opt/anime-portal/.env` | 849 B, 13 keys | secrets |
| `certs/fullchain.pem`, `certs/privkey.pem` | 16 KB | issued per host, valid to 16 Feb 2027 |
| `backend/data/anime.json` | 6.4 MB | gitignored build artefact |
| postgres volume | 28 MB | 2,501 anime, 2,501 embeddings, 20k neighbours, chat and search history |
| `/etc/nginx/sites-available/anime-portal` | — | outside the repo |
| `~/.acme.sh/` | — | outside the repo |
| `backend/models/` | 88 MB | the embedding model cache — **skip it**, it re-downloads on first start |

Redis and Redpanda hold nothing that outlives a restart, so they are not
copied.

---

## 1. Audit the new box first — done

It is the same Marzban/xray stack that was on the old box, already moved here:
nginx owns `443` (SNI stream router), `2096` and `8444`, Marzban's Python is on
`8000`, xray on `8443`. So the anime portal slots in exactly as before — a
second vhost on `2096`, selected by SNI — and `8010`, `8011`, `5432`, `6379`
and `9644` were all free. `ufw` already allowed 2096.

Re-run this on any future host before binding anything:

```bash
ssh $NEW 'ss -ltnp | grep -v 127.0.0.1; ufw status; docker ps --format "{{.Names}} {{.Ports}}"'
```

Write the answer down here before continuing:

- [ ] is anything on `2096`? If so pick another port and change it in three
      places: the nginx vhost, `frontend/.env.production`, and the Cloudflare
      origin port
- [ ] is anything on `8010`/`8011`/`5432`/`6379`/`9644`? They are published to
      `127.0.0.1` only, so a clash is a bind failure, not an exposure
- [ ] is nginx already installed, and does it already own `80`/`443`?

If the new box turns out to be **exclusively** this app, bind `443` and drop
`:2096` from the URL — that closes the standing item in ROADMAP.md. Do not
assume it; check.

## 2. Prerequisites on the new box

```bash
ssh $NEW 'apt-get update && apt-get install -y nginx postgresql-client
          docker --version || curl -fsSL https://get.docker.com | sh'
```

## 3. Code and the files git does not carry

```bash
ssh $NEW 'git clone https://github.com/GermanSkry/anime-portal.git /opt/anime-portal'

# keep `git pull` from sweeping the untracked files away — see Pitfalls in DEPLOYMENT.md
ssh $NEW 'printf "certs/\n.env.production\nstart.sh\n" >> /opt/anime-portal/.git/info/exclude'

scp $OLD:/opt/anime-portal/.env                 /tmp/anime.env
scp /tmp/anime.env                        $NEW:/opt/anime-portal/.env
scp $OLD:/opt/anime-portal/.env.production      /tmp/anime.env.production
scp /tmp/anime.env.production             $NEW:/opt/anime-portal/.env.production
ssh $NEW 'mkdir -p /opt/anime-portal/certs'
scp $OLD:/opt/anime-portal/certs/{fullchain,privkey}.pem /tmp/
scp /tmp/{fullchain,privkey}.pem          $NEW:/opt/anime-portal/certs/
ssh $NEW 'mkdir -p /opt/anime-portal/backend/data'
scp $OLD:/opt/anime-portal/backend/data/anime.json /tmp/anime.json
scp /tmp/anime.json                       $NEW:/opt/anime-portal/backend/data/anime.json
ssh $NEW 'chmod 600 /opt/anime-portal/.env /opt/anime-portal/certs/privkey.pem
          chmod +x /opt/anime-portal/deploy.sh'
rm -f /tmp/anime.env /tmp/anime.env.production /tmp/{fullchain,privkey}.pem /tmp/anime.json
```

Those files hold every secret the app has; delete the local copies when the
transfer is done, which the last line does.

## 4. Bring the data across

Start only the database on the new box, restore into it, then start the rest.
`pg_dump -Fc` is the custom format, so the restore order of constraints and the
`vector` extension are handled for us.

```bash
# dump from the old box, while it is still serving — pg_dump takes no locks
# that block reads or writes
ssh $OLD 'docker exec anime_db pg_dump -U postgres -Fc anime_db' > /tmp/anime_db.dump
ls -lh /tmp/anime_db.dump          # ~28 MB of database, rather less compressed

scp /tmp/anime_db.dump $NEW:/tmp/
ssh $NEW 'cd /opt/anime-portal && docker compose up -d postgres && sleep 10
          docker exec -i anime_db psql -U postgres -c "CREATE DATABASE anime_db;" || true
          docker cp /tmp/anime_db.dump anime_db:/tmp/
          docker exec anime_db pg_restore -U postgres -d anime_db --no-owner /tmp/anime_db.dump'
```

Check it landed before going further. Every number must match the old box:

```bash
for H in $OLD $NEW; do
  echo "== $H"
  ssh $H 'docker exec anime_db psql -U postgres -d anime_db -At -c "
    SELECT '\''anime'\'',count(*) FROM anime
    UNION ALL SELECT '\''embeddings'\'',count(*) FROM embeddings
    UNION ALL SELECT '\''neighbours'\'',count(*) FROM anime_neighbours
    UNION ALL SELECT '\''franchises'\'',count(DISTINCT franchise_id) FROM anime
    UNION ALL SELECT '\''chat'\'',count(*) FROM chat_history
    UNION ALL SELECT '\''search'\'',count(*) FROM search_history;"'
done
```

Expected on 2026-11-30: anime 2501, embeddings 2501, neighbours 20008,
franchises 1531, trailers 2033, chat 4, search 9. All matched, and both boxes
return byte-identical JSON for `/api/anime/19/related` and `/similar`.

The HNSW index is in the dump, but confirm it is really there — it has been
silently missing once before, and without it semantic search falls back to a
sequential scan that still returns correct answers:

```bash
ssh $NEW 'docker exec anime_db psql -U postgres -d anime_db -c "\d embeddings"' | grep -i hnsw
```

## 5. Start everything

```bash
ssh $NEW 'cd /opt/anime-portal && docker login ghcr.io   # only if the packages are private
          docker compose pull && docker compose up -d'
ssh $NEW 'cd /opt/anime-portal && docker compose ps'
```

The API takes about a minute to answer: it loads the embedding model at import,
and on a fresh box also downloads it (~88 MB).

Then the port check from DEPLOYMENT.md — every line must start with
`127.0.0.1`:

```bash
ssh $NEW 'docker ps --format "{{.Names}}" | grep "^anime_" | while read c; do docker port "$c"; done'
```

## 6. nginx and TLS

```bash
scp $OLD:/etc/nginx/sites-available/anime-portal /tmp/
scp /tmp/anime-portal $NEW:/etc/nginx/sites-available/
ssh $NEW 'ln -sf /etc/nginx/sites-available/anime-portal /etc/nginx/sites-enabled/
          nginx -t && systemctl reload nginx
          ufw allow 2096/tcp'
```

The certificate copied in step 3 is valid to 16 Feb 2027, so the new box serves
TLS immediately and renewal can be set up after the cutover — do not let it
block the move. Afterwards, on the new box:

```bash
curl https://get.acme.sh | sh -s email=<you>
~/.acme.sh/acme.sh --issue --standalone -d anime.necromemecon.party
~/.acme.sh/acme.sh --install-cert -d anime.necromemecon.party --ecc \
  --fullchain-file /opt/anime-portal/certs/fullchain.pem \
  --key-file /opt/anime-portal/certs/privkey.pem \
  --reloadcmd "nginx -t && systemctl reload nginx"
```

Two things to know: `--standalone` wants port 80 and a name that resolves to
this box, so it only works **after** the DNS switch, and with the Cloudflare
proxy paused for the minute it takes. A DNS-01 challenge with a Cloudflare API
token avoids both. Also note the `--reloadcmd` above is the corrected one; the
old box reloads the containers instead of nginx, which is the open bug in
ROADMAP.md — do not copy that configuration across.

## 7. Prove the new origin works before touching DNS

`--resolve` sends the real hostname to the new IP, so this exercises the vhost,
the certificate and the whole stack without any user reaching it:

```bash
NEWIP=<new-ip>
curl -s --resolve anime.necromemecon.party:2096:$NEWIP \
     -o /dev/null -w '%{http_code}\n' https://anime.necromemecon.party:2096/health
curl -s --resolve anime.necromemecon.party:2096:$NEWIP \
     "https://anime.necromemecon.party:2096/api/anime?limit=1"
curl -s --resolve anime.necromemecon.party:2096:$NEWIP \
     -X POST "https://anime.necromemecon.party:2096/api/search/semantic?query_text=giant%20robots&limit=1"
curl -s --resolve anime.necromemecon.party:2096:$NEWIP \
     "https://anime.necromemecon.party:2096/api/graph" | head -c 120
```

All four must answer before step 8. The semantic one is the real test: it
proves pgvector, the embeddings and the model all came across.

## 8. Cut over — done

1. Cloudflare → DNS → the `anime` A record → change the IP to the new box.
   Leave it proxied (orange cloud). TTL is Cloudflare's, so this takes effect
   in seconds, not hours.
2. Watch the old box stop receiving: `ssh $OLD 'tail -f /var/log/nginx/access.log'`
3. From a browser, load <https://anime-portal-gules.vercel.app>, open a title,
   run a chat message. The frontend needs no change — same hostname, same port.

Nothing in Vercel changes, and `frontend/.env.production` is untouched.

## 9. Point CI at the new box

The deploy key is per host, so make a new one rather than copying the old:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/animevibing_deploy_new -N '' -C 'github actions deploy'
ssh-copy-id -i ~/.ssh/animevibing_deploy_new.pub $NEW
```

On the new box, prefix that key's line in `~/.ssh/authorized_keys` with:

```
command="/opt/anime-portal/deploy.sh",no-port-forwarding,no-agent-forwarding,no-X11-forwarding,no-pty
```

Then update the repository secrets — `VPS_HOST` is the only value that changes
besides the key:

```bash
gh secret set VPS_HOST --body '<new-ip>'
gh secret set VPS_SSH_KEY < ~/.ssh/animevibing_deploy_new
```

`gh secret set VPS_SSH_KEY` must read from the file. Pasting the key into the
web form once cost an afternoon: it arrived without line breaks and every
deploy failed with `error in libcrypto`.

Then run **Deploy** by hand once (Actions → Deploy → Run workflow, leave the
inputs empty) and confirm it reaches the new box before trusting it on merge.

## 10. Decommission

Only after a day or two of the new box serving:

- [ ] final `pg_dump` from the old box, kept off-server
- [ ] `docker compose down` on the old box, so nothing writes to a database
      nobody reads
- [ ] cancel the hosting
- [ ] remove the old IP from this repo: `DEPLOYMENT.md` has it in four places
- [ ] delete this file

---

## If it goes wrong

The old box is untouched by every step above until decommissioning, so the
rollback is one DNS edit: point the A record back at `76.13.250.179`. Keep it
running until the new box has served a full day.
