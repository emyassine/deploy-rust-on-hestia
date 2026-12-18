# deploy-rust-on-hestia

## Usage

Run `./deploy-rust-on-hestia.sh --version` to print the script version without
accessing Hestia. Generated systemd units record the same version in a comment.

On the HestiaCP server, use an administrative shell that already exports
`HESTIA`.

1. Place the `.tar.gz` made by `./platform.sh build` in the domain owner's
   `~/web/<domain>/public_html_bin/`, next to `public_html`. The script takes
   the most recently modified archive. A single standalone Linux executable
   in that folder also works if no archive is present.
2. Run `./deploy-rust-on-hestia.sh` and select the domain.
3. Open the URL printed after the domain passes the HTTP or HTTPS check.

`list` shows eligible domains and whether they are deployed, not deployed, or
unhealthy. `plan` previews the selected domain without changing anything.

The script picks a free loopback port, starts and enables a systemd service as
the domain owner, and checks that this user's executable is the one listening.
All domains use the shared `rust-forwarding-ws` Nginx template. Each account and
domain gets its own upstream port file under the template's settings directory.
Older per-domain templates created by earlier script versions are migrated
when they match the generated template exactly, then removed if unused. The
proxy health check retries while Hestia reloads. The previous unit and template
are restored if a deploy step fails.

The template forwards WebSocket upgrade requests to the same application
listener and keeps upgraded connections open. This supports WebSocket endpoints
implemented by the deployed process. Laravel Rust's local Reverb server is a
separate process and listener; this deployer does not start or supervise that
service. An app using Reverb needs a separately managed Reverb endpoint (or a
future Reverb service integration), plus its `reverb` Cargo feature and browser
client configuration. The example TheBestRecruit app does not currently enable
that feature or include Echo/Reverb client packages.

When the deployed binary has no `APP_KEY`, the script runs its
built-in `key:generate` command as the domain owner and restricts `.env` to
owner-only permissions. Existing keys are preserved.

## Runtime files

Archives are extracted as the domain owner into `public_html_bin/releases/`
with GNU tar. They carry the executable, `public/` and `resources/views/`.
For the first build, `./platform.sh build` asks whether to include initial
configuration and a consistent SQLite copy. It records the answer in the
local `platform.sh.history` only after building a complete archive. Following
builds skip the question and never include server state.

On a fresh target, the initial archive supplies `public_html_bin/.env` and
`public_html_bin/storage/app/database.sqlite`. Existing files are never replaced.
Versioned releases share that configuration and storage; no migrations are run.
The initial archive contains private data: send it only to the intended server
and keep it outside public folders and source control.

The deployment uses Hestia and systemd on this VPS. It does not deploy to
Laravel Cloud.
