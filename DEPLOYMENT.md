# Deployment

Live as of 2026-11-30, when the stack moved to a new VPS. Replaces
`DEPLOYMENT_GUIDE.md`, `DEPLOYMENT_STATUS.md` and
`ANIME_PORTAL_VPS_DEPLOYMENT.md`. The move itself is in
[MIGRATION.md](MIGRATION.md), which can be deleted once the old box is gone.

| | |
|---|---|
| Frontend | <https://anime-portal-gules.vercel.app> (Vercel, auto-deploys on push to `main`) |
| API | `https://anime.necromemecon.party:2096` (`62.83.137.242`, Debian 13, 2 vCPU / 3.8 GB, behind Cloudflare) |
| Cost | €5/month, VPS only |

```
browser ──► Vercel (static React build)
   └──────► Cloudflare (proxied) ──► https://anime.necromemecon.party:2096   nginx, TLS
                ├── /api/search/{web,anime,concurrent,history,stats} → go-search  127.0.0.1:8011
                └── /api/…                                           → python-api 127.0.0.1:8010
                                                                          │
                              postgres+pgvector · redis · redpanda ───────┘  (all loopback)
```

The VPS hosts other services too. **Read `VPS ports` below before changing
anything that binds a port.**

---

## VPS ports

| Port | Owner | |
|---|---|---|
| 80 | nginx, `anime-acme` vhost | the ACME HTTP-01 challenge only; everything else 404s. Nothing else on the box listens here |
| 443 | SNI stream router (`/etc/nginx/stream.d/443.conf`) | routes by `$ssl_preread_server_name`; do not add an http server here. `anime.necromemecon.party` is **not** in the map, so plain `:443` falls through to xray |
| 2096 | nginx | shared — the anime vhost is `server_name anime.necromemecon.party`, Marzban's is `montreuilresistance.duckdns.org` |
| 8444 | nginx | Marzban vhosts — **never bind this** |
| 8000 | Marzban (python) | **never bind this** |
| 8001, 8443 | xray | **never bind this** |
| 10001 | Marzban | **never bind this** |
| 8010, 8011, 5432, 6379, 9644 | anime portal | bound to `127.0.0.1` only |

Verified on 2026-11-30. The box also runs the VPN stack, so check what is
listening before binding anything:

```bash
ss -ltnp | grep -v 127.0.0.1
```

Enforced in three places: `docker-compose.yml` publishes every port as
`127.0.0.1:<port>`; `/opt/anime-portal/.env` sets `PORT=8010`; and
`backend/main.py` binds `127.0.0.1` when run directly (the container passes
`--host 0.0.0.0` on its command line, so the deployment is unaffected).

Check after any change — every line must start with `127.0.0.1`, and none may
be 8000, 8001 or 8443:

```bash
docker ps --format '{{.Names}}' | grep '^anime_' | while read c; do docker port "$c"; done
```

---

## Deploying a change

**Frontend** — merge to `main`. Vercel builds and deploys automatically.
`frontend/.env.production` supplies the API URL, so no dashboard step. Vercel's
project root directory is `frontend/`, which is why `vercel.json` lives there
and carries only the SPA rewrite.

**Backend / Go service** — merge to `main`. `.github/workflows/deploy.yml`
waits for Code Quality to pass, builds both images on a GitHub runner, pushes
them to `ghcr.io`, then SSHes to the VPS and runs `deploy.sh`, which pulls and
restarts. The box only pulls: building the backend image here takes 15-40
minutes on one vCPU and starves everything else on the host.

Images are tagged with the commit SHA as well as `latest`, so a rollback is a
`workflow_dispatch` run of **Deploy** with an older SHA in the `tag` input —
that path skips the build entirely and only pulls.

Recreating `anime_api` costs about a minute while the embedding model loads.
The site stays up and returns empty results during that window; `deploy.sh`
waits for `/health` and fails with container logs if it never answers.

*Manual fallback*, for when CI is unavailable:

```bash
ssh root@62.83.137.242
cd /opt/anime-portal
git pull --ff-only origin main      # never `git stash -u` here: see Pitfalls
docker compose build python-backend  # or go-search; `build:` is still defined
docker compose up -d python-backend go-search
```

**Data** — ingest runs automatically on merge, but only when a commit touches
`ingest_anime.py`, `fetch_anime_enhanced.py`, `embeddings.py` or
`query_terms.py`. A commit to `fetch_anime_enhanced.py` runs a fetch first:
when the fetcher changes what it asks AniList for, the new field is not in the
server's `anime.json` at all, and ingesting the old file would write the same
nulls. That is how trailers stayed empty for weeks — the column, the ingest
mapping and the iframe were all correct, and the query never asked for them. It is safe to run often: it upserts on `anilist_id` and only
recomputes an embedding when that title's plot changed, so an unchanged
catalogue takes seconds rather than minutes, and anime ids stay stable across
runs.

To refresh the catalogue, or to re-ingest after a change CI did not detect, run
**Deploy** by hand (Actions → Deploy → Run workflow) with:

| input | |
|---|---|
| `fetch` | re-download from AniList, ~4 min, then ingest |
| `ingest` | ingest the catalogue already on disk |

A fetch implies an ingest — new data is pointless until it is loaded. The
fetcher refuses to replace a good file with a smaller one, so a failed fetch
leaves the existing catalogue alone.

The same thing over SSH, if CI is unavailable:

```bash
docker compose exec python-backend python scripts/fetch_anime_enhanced.py   # ~4 min, AniList is rate limited
docker compose exec python-backend python scripts/ingest_anime.py
```

Rebuilds the schema and all 250 embeddings. `backend/data/anime.json` must be
present — it is gitignored, so copy it up with `scp` or regenerate it with
`scripts/fetch_anime_enhanced.py`.

---

## Operating it

```bash
docker compose ps
docker compose logs -f python-backend
docker compose logs -f go-search        # Kafka consumers log here
docker compose restart go-search

docker exec anime_db psql -U postgres -d anime_db -c '\dt'
docker exec anime_db psql -U postgres -d anime_db -c 'SELECT count(*) FROM anime;'

nginx -t && systemctl reload nginx      # after editing the vhost
docker builder prune -f                 # reclaim build cache
```

Config lives at `/etc/nginx/sites-available/anime-portal`. Secrets are in
`/opt/anime-portal/.env` (gitignored, never committed).

---

## First-time setup

Done; recorded so it can be repeated on a new host. Doing it for real on
2026-11-30 took about twenty minutes, most of it waiting for the database
restore and the first image pull — the order below is the order that worked.

**Bringing up a new box, start to finish.** [MIGRATION.md](MIGRATION.md) is the
long version, with the verification at each step; this is the shape of it:

1. *Audit what is already listening.* This host is shared with the VPN, so
   `ss -ltnp | grep -v 127.0.0.1` before binding anything. See the ports table
   above.
2. *Clone, and place the four things git does not carry* — `.env`,
   `certs/{fullchain,privkey}.pem`, `backend/data/anime.json` and
   `.env.production`. Add `certs/`, `.env.production` and `start.sh` to
   `.git/info/exclude`, so a later `git pull` cannot sweep them.
3. *Database.* `docker compose up -d postgres`, then restore a `pg_dump -Fc`
   from the old host. Check the row counts, and that `idx_embeddings_cosine`
   is there — a missing HNSW index does not fail, it degrades silently.
4. *Start the rest*, then confirm every published port is `127.0.0.1`.
5. *nginx vhost*, `nginx -t`, reload. On a shared box, curl the neighbouring
   vhosts before and after the reload, so a mistake shows up immediately
   rather than as a VPN complaint tomorrow.
6. *TLS* and *CI* — both below.
7. *Prove it with `curl --resolve`* before any DNS change: the real hostname
   against the new IP exercises the vhost, the certificate and the whole stack
   without a single user reaching it.

**CI deploys.** Done, and redone on 2026-11-30 for the new box — a deploy key
is per host, so a move means a new pair, not a copy:

1. *Deploy key.* Generate a pair used for nothing else, and restrict it on the
   server to the one command it needs:

   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/animevibing_deploy_new -N '' -C 'github actions deploy'
   ssh-copy-id -i ~/.ssh/animevibing_deploy_new.pub root@62.83.137.242
   ```

   Then on the VPS, prefix that key's line in `~/.ssh/authorized_keys` with:

   ```
   command="/opt/anime-portal/deploy.sh",no-port-forwarding,no-agent-forwarding,no-X11-forwarding,no-pty
   ```

   The key can then only run the deploy, not open a shell. `deploy.sh` reads
   the requested tag out of `SSH_ORIGINAL_COMMAND`, because a forced command
   drops the client's environment.

2. *Repository secrets* (Settings → Secrets and variables → Actions):

   | name | value |
   |---|---|
   | `VPS_SSH_KEY` | contents of `~/.ssh/animevibing_deploy_new` (the private half), set with `gh secret set VPS_SSH_KEY < file` — pasting it into the web form strips the line breaks and every deploy fails with `error in libcrypto` |
   | `VPS_HOST` | `62.83.137.242` |
   | `VPS_USER` | `root` |

3. *Package visibility.* The first run creates `anime-portal-backend` and
   `anime-portal-go-search` under the account's Packages. They are private by
   default, so either set both to Public — the repository is already public —
   or run `docker login ghcr.io` on the VPS with a read:packages token.

Then run **Deploy** once by hand (Actions → Deploy → Run workflow) before
trusting it on every merge. `deploy.sh` comes with the clone, so it only needs
`chmod +x`; copy it up separately only if the box has no checkout yet.

Two checks that the forced command is really in place, both worth doing
because a mistake here is a key that can open a shell:

```bash
ssh -i ~/.ssh/animevibing_deploy_new root@62.83.137.242 'id'   # runs the deploy, not id
gh secret list                                                  # VPS_HOST, VPS_SSH_KEY, VPS_USER
```

**TLS** — Let's Encrypt via acme.sh, re-issued on the new box 2026-11-30,
valid to 28 Feb 2027, renewing itself on 29 Dec 2026. acme.sh was already
installed and registered on this host by the VPN stack, and its existing daily
cron at 05:17 picks our certificate up too, so there is one scheduler, not two.

The challenge is **HTTP-01 over webroot**, not `--standalone` as on the old
box:

```bash
~/.acme.sh/acme.sh --issue -d anime.necromemecon.party -w /var/www/acme --keylength ec-256
~/.acme.sh/acme.sh --install-cert -d anime.necromemecon.party --ecc \
  --fullchain-file /opt/anime-portal/certs/fullchain.pem \
  --key-file /opt/anime-portal/certs/privkey.pem \
  --reloadcmd "nginx -t && systemctl reload nginx"
```

Three things make that work, and all three are easy to undo by accident:

- `/etc/nginx/sites-enabled/anime-acme` serves `/.well-known/acme-challenge/`
  from `/var/www/acme` on port 80 for this hostname, and 404s everything else.
  Delete that vhost and renewal fails silently until the certificate expires.
- port 80 must stay open in `ufw`, because Let's Encrypt reaches the origin
  through Cloudflare's proxy on 80
- `--standalone` cannot be used here: it wants port 80 for itself, and
  `--nginx` would rewrite a config shared with the VPN

DNS-01 with a Cloudflare API token would avoid the vhost and the open port
entirely. It was not used because it needs a token stored on the box, and this
needs nothing.

Check it rather than trusting it — this is the one piece of the stack that
fails months later and in silence:

```bash
~/.acme.sh/acme.sh --list                       # Renew column is the date it will act
echo | openssl s_client -connect 127.0.0.1:2096 \
  -servername anime.necromemecon.party 2>/dev/null | openssl x509 -noout -dates
```

Note the second command goes to the origin. Against the public hostname you
get Cloudflare's edge certificate (`CN=necromemecon.party`), not this one.

**Firewall** — `ufw status` to confirm. Two ports matter: **2096**, which
serves the API, and **80**, which Let's Encrypt reaches through Cloudflare for
the renewal challenge. Nothing else needs opening, because every service port
is loopback. Closing 80 does not break the site — it breaks the renewal, three
months later and in silence.

**Vercel** — project `necromemecon/anime-portal`, connected to the GitHub repo,
root directory `frontend`. No environment variables are set in the dashboard;
they come from `frontend/.env.production`.

---

## Pitfalls that have actually bitten

**Compose has to pass every key a service reads.** `python-backend` was given
`OPENROUTER_API_KEY` and `SERPAPI_KEY` but not `SENTRY_DSN` or
`POSTHOG_API_KEY`, so for its whole life in production it reported no
exceptions and no product events — while `go-search`, which was given them,
looked fine. The code was correct and verified locally; only the wiring was
missing, and nothing fails when a key is absent, by design. If an integration
looks dead in production, check `docker compose config` before the code.


**`git stash -u` in `/opt/anime-portal` deletes the TLS certificate.**
`certs/`, `.env.production` and `start.sh` are untracked, and `-u` sweeps
untracked files. nginx keeps serving from memory, so the damage only appears at
the next reload. `.git/info/exclude` now covers them. Use plain `git pull
--ff-only`.

**Never run `python main.py` on the VPS.** It used to bind `0.0.0.0:8000` and
take that port from the service that owns it, leaving a hung process that also
blocked `docker compose up`. It now defaults to loopback, but use compose.

**`aiokafka` must stay at a version with a cp313 wheel.** `0.10.0` has none and
cannot compile in `python:3.13-slim`, which fails the whole image build.

**torch must come from the CPU index.** The default pulls the CUDA build —
about 5 GB of `nvidia-*` wheels onto a box with no GPU. `backend/Dockerfile`
installs the CPU wheel first; the image is 2.12 GB instead of 9.76 GB.

**Both Kafka clients must agree on `redpanda:9092`.** Redpanda previously
advertised `:29092` while listening on `:9092`, and the backend had no
`KAFKA_BROKERS` at all and fell back to `localhost`.

---

## Verifying a deploy

```bash
B=https://anime.necromemecon.party:2096
curl -s -o /dev/null -w '%{http_code}\n' $B/health
curl -s "$B/api/anime?limit=1"
curl -s -X POST "$B/api/search/semantic?query_text=giant%20robots&limit=1"
curl -s -X POST "$B/api/search/anime" -H 'Content-Type: application/json' -d '{"query":"ninja"}'

U=https://anime-portal-gules.vercel.app
JS=$(curl -s $U/ | grep -oE '/assets/[^"]+\.js' | head -1)
curl -s "$U$JS" | grep -c 'necromemecon.party:2096'   # want 1
curl -s -o /dev/null -w '%{http_code}\n' $U/browse    # want 200 (SPA routing)
```

A chat message should land in the database, proving API → Kafka → consumer:

```bash
docker exec anime_db psql -U postgres -d anime_db -c 'SELECT count(*) FROM chat_history;'
```

---

## Outstanding

**Port 2096 is still in the URL.** The hostname is proxied by Cloudflare, so
the origin IP is hidden and DDoS protection applies, but the browser still
connects on `:2096` — a visitor on a network that blocks non-standard ports
will load the site and have every API call fail.

The fix is a Cloudflare **Origin Rule** rewriting the destination port to 2096,
which lets visitors use `https://anime.necromemecon.party` with no port:

```
browser ──:443──► Cloudflare ──:2096──► nginx
```

Then drop `:2096` from both lines of `frontend/.env.production` and redeploy.
This avoids editing `/etc/nginx/stream.d/443.conf`, which is shared with
another service on the host. Without the rule, plain `:443` returns 404,
because Cloudflare reaches the origin on 443 where the SNI router does not know
this hostname.

**`docker compose` has no healthcheck on the two app services**, so `up -d`
reports success before the API can serve.

**`ENVIRONMENT` in `/opt/anime-portal/.env` is `production`** — correct here,
but the same file is the template people copy locally.
