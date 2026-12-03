# notes-api

Example app of team `notes` in the [homelab-selfuryon](https://github.com/homelab-selfuryon) org: a REST
API for notes on Postgres. Made from
[`rust-app-template`](https://github.com/homelab-selfuryon/rust-app-template); delivered by the
platform as described in `meta/delivery.md` (signed image and manifests, gitops PR, Argo CD).

Its whole deployment is [`deploy/deploy.cue`](deploy/deploy.cue):

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/homelab-selfuryon/meta/main/diagrams/deploy-cue-dark.png">
  <img alt="notes-api's deploy.cue (name, team, port, size, public, a Postgres database, allowFrom notes-stats) renders per environment a Deployment and Service, an HTTPRoute with DNS, a CiliumNetworkPolicy, a CloudNativePG Cluster and OpenBao secrets as files; CI signs it and pins it by digest." src="https://raw.githubusercontent.com/homelab-selfuryon/meta/main/diagrams/deploy-cue-light.png">
</picture>

| Method and path                | Auth      |                                                                                                                         |
| ------------------------------ | --------- | ----------------------------------------------------------------------------------------------------------------------- |
| `GET /healthz`                 | none      | liveness                                                                                                                |
| `GET /readyz`                  | none      | readiness: migrations done, database answers, not shutting down                                                         |
| `POST /v1/notes`               | none      | `{"title": "...", "body": "..."}` → 201 and the note. Title 1..200 characters, body up to 10000, unknown fields refused |
| `GET /v1/notes?limit=&offset=` | none      | newest first; limit 1..200 (default 50)                                                                                 |
| `GET /v1/notes/{id}`           | none      | 404 if there is no such note                                                                                            |
| `PUT /v1/notes/{id}`           | none      | replaces title and body                                                                                                 |
| `DELETE /v1/notes/{id}`        | none      | 204                                                                                                                     |
| `GET /v1/notes/count`          | **token** | `{"count": n}`; only for `system:serviceaccount:notes-<env>:notes-stats`                                                |

The notes routes are public on the environment's Gateway and unauthenticated: this is an example,
and the interesting part is `/v1/notes/count`.

- A caller sends its projected ServiceAccount token: `Authorization: Bearer ...`, audience
  `notes-api`.
- The app verifies the signature against the cluster's signing keys. It fetches them from the
  kube-apiserver with its own token, caches them, fetches again on rotation, rate limited.
- It then checks the issuer, the audience, the expiry, and that the subject is on the allowlist.
- A missing or invalid token gets 401, a valid token of anybody else 403.

## Configuration

Set by the platform from `deploy/deploy.cue`:

| Setting                                          | From                                                    |
| ------------------------------------------------ | ------------------------------------------------------- |
| `PORT`, `APP_ENV`, `APP_VERSION`                 | always                                                  |
| `METRICS_PORT`                                   | `metrics`                                               |
| `AUTH_AUDIENCE` (`notes-api`)                    | `network.allowFrom`                                     |
| `AUTH_ALLOWED_SUBJECTS`                          | `network.allowFrom`                                     |
| file `/var/run/secrets/db/uri`                   | `database`: the CloudNativePG `notes-api-db-app` Secret |
| files `/var/run/secrets/kube-api/{token,ca.crt}` | `network.kubeAPI`                                       |

Own settings, with defaults: `LOG_LEVEL`, `DB_URI_FILE`, `DB_MAX_CONNECTIONS` (5),
`SHUTDOWN_DELAY_SECS` (2), `REQUEST_TIMEOUT_SECS` (30). The database connection string is never an
environment variable and is never logged.

Start-up and the database:

- The pool connects lazily. The migrations (`migrations/`, embedded in the binary) run in the
  background and are retried until the database answers.
- So the server is up at once, and `/readyz` says no until the schema is in place.
- Postgres is reached without certificate verification (`sslmode=prefer` from the CloudNativePG
  `uri`). To verify the server certificate, mount the cluster CA and add
  `sslmode=verify-full&sslrootcert=...` (not done here).

## Development

Tools come from devenv (no Nix flakes; `.envrc` has `use devenv`); `devenv test` is what CI runs.

```sh
devenv shell           # toolchain, cue, cargo-deny, treefmt, git hooks, local Postgres
treefmt                # format everything (same config as the git hook)
cargo test             # unit and HTTP tests over an in-memory store; no database, no cluster
devenv test            # treefmt --fail-on-change, toolchain/Containerfile match, clippy -D warnings,
                       # cargo test, cargo deny check (network: advisories), then the database tests
docker buildx build -f Containerfile .   # the image (podman build works too)
devenv shell -- cue vet ./deploy
```

The database tests (`tests/db.rs`) are `#[ignore]`d, so a plain `cargo test` needs no database.
`devenv test` starts devenv's Postgres (`platformKit.postgres.enable` in `devenv.nix`: unix socket,
trust authentication, database `app`) and runs them. By hand:

```sh
devenv up -d
devenv shell -- cargo test --test db -- --ignored
devenv processes down
```

Inside the shell `DB_URI_FILE` points at a file with the connection string (like
`/var/run/secrets/db/uri` in the cluster), and `DATABASE_URL` holds the same string for the tests.

Run the app against it:

```sh
devenv up -d
devenv shell -- cargo run          # DB_URI_FILE is set by the shell
curl -s localhost:8080/v1/notes -d '{"title":"hello"}' -H 'content-type: application/json'
```

- `devenv.lock` is refreshed weekly by `update.yaml`, as a PR (Renovate has no devenv manager).
- Against an unpublished platform-kit: `devenv -o platform-kit path:../platform-kit test`.
- Delivery (a preview per pull request labelled `preview`, release-please, tag → staging, promote →
  prod) is the template's: see its README.
- Commits follow Conventional Commits and are signed.
