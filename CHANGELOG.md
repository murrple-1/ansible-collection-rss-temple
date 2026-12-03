# Changelog

All notable changes to the `murrple_1.rss_temple` collection. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the collection follows
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Upgrading from 3.0.0

- **`gunicorn.conf.py` (optional):** the playbooks don't overwrite an existing `overrides/gunicorn.conf.py`. To
  pick up the new setting on an existing server, add `timeout = 30` to it by hand. This is Gunicorn's default, so
  leaving it out changes nothing.

### Added

- `rss_temple__gunicorn_timeout` (default `30`) sets Gunicorn's worker `timeout` in `gunicorn.conf.py`. Keep it
  above the backend's `APP_QUERY_STATEMENT_TIMEOUT_MS`.

## [3.0.0] - 2026-12-02

### Upgrading from 2.0.0

2.0.0 never reached Ansible Galaxy, which still offers 1.0.3. If you come from 1.0.3, first follow the steps in
"Upgrading from 1.0.3" in the 2.0.0 section of `CHANGELOG.md`, then the steps below.

The playbooks don't overwrite existing config files, so on an existing server merge these into the
`rss_temple_home` service directory by hand:

- **`.env`:** rename `TWITTER_URL` to `TWITTER_X_URL`, and add `SITE_URL` (the same value as
  `rss_temple_home__og_url_host`, such as `'https://rsstemple.com'`).
- **`Caddyfile`:** add `encode zstd gzip` and the `handle_errors 404` block.
- **`custom_html/*.head.html`:** change the `og:url` values to `<HOST>/`, `<HOST>/contact/`, `<HOST>/privacy/` and
  `<HOST>/tos/`.
- **`docker-compose.yml`:** take the new `init-rss_temple_home` service, and the `depends_on` that makes
  `rss_temple_home` wait for it. Keep the service name prefix, if you set one. The service gives the `caddy_srv`
  volume to user 1000, so that the site builder can write the built site to `/srv/`.

`SITE_URL`, and the 404 page `handle_errors` serves, need an `rss_temple_home` image built from
`rss_temple_ui` with its SEO changes. With an older image, `SITE_URL` is ignored and missing pages get Caddy's
empty 404, as before.

In the `rss_temple` service directory:

- **`Caddyfile`:** add the global `servers { trusted_proxies static private_ranges }` block at the top.
- **`.env`:** add `APP_NUM_PROXIES=2`, and `APP_ALLOWED_HOSTS` set to the API's domains (such as
  `api.rsstemple.com`).
- **`.env`:** if `APP_CSRF_TRUSTED_ORIGINS=` is empty, set it to the web app's origin (such as
  `APP_CSRF_TRUSTED_ORIGINS='https://app.rsstemple.com'`), then restart the containers (`docker compose up -d`).
  While it is empty, every logged-in write from the web app fails with 403.
- **`docker-compose.yml` (required before deploying a newer server image):** take the new `rss_temple_migrate` and
  `rss_temple_collectstatic` services, the `depends_on` that makes the app services wait for them, and the
  simplified `command`s of `rss_temple` and `rss_temple_schedulerdaemon`. Remove the `django_static` volume from
  `rss_temple`. Keep the service name prefix, if you set one. Server releases after 0.10.0 no longer have the
  `checkready` command that the old `command`s loop on, so with the old file those two containers hang without
  starting.

`APP_NUM_PROXIES` needs a server release with `NUM_PROXIES` support; older servers ignore it. The `Caddyfile`
change alone already gives each client its own rate-limit bucket.

In the `rss_temple_web_app` service directory:

- **`config.json`:** add `tosUrl` (such as `"https://rsstemple.com/tos"`). Without it, the support page has no
  Terms of Service link. Optionally, add `lemmyInstanceSuggestions` and `mastodonInstanceSuggestions` as lists of
  host names. Without them, the web app uses its built-in lists.
- **Docker volumes (web app images that run as the non-root `caddy` user):** the `caddy_data` and
  `caddy_config` volumes were created when the container ran as `root`, so they stay owned by `root` and Caddy
  can't write its state to them. Remove them so that Docker creates them again with the correct owner. They hold
  only Caddy state; TLS is done by the infra Caddy. In the service directory, run `docker compose down`, then
  `docker volume rm <project>_caddy_data <project>_caddy_config` (`docker volume ls` shows the names), then
  `docker compose up -d`.
- **Web app image:** use an image whose `/srv/` is owned by the `caddy` user (murrple-1/rss_temple_ui#183). With the first non-root images,
  the container logs `sed: can't create temp file '/srv/index.htmlXXXXXX': Permission denied` at start-up, and
  `custom_html/index.head.html` is not added to the page. Until a fixed image is available, set
  `rss_temple_web_app__docker_version` to a tag from before the change to non-root.

### Added

- The web app's `config.json` has `tosUrl`, from `rss_temple_web_app__tos_url`, which the `rss_temple_web_app` and
  `rss_temple_web_app_config` playbooks prompt for (default `https://rsstemple.com/tos`). Before, the key was
  missing, so the support page had no Terms of Service link.
- `rss_temple_web_app__app_lemmy_instance_suggestions` and `rss_temple_web_app__app_mastodon_instance_suggestions`,
  written to `config.json` as `lemmyInstanceSuggestions` and `mastodonInstanceSuggestions`. They set the instances
  suggested in the "Share to Lemmy" and "Share to Mastodon" dialogs. The defaults are the web app's built-in lists.
- The README recommends hardening the server with the `devsec.hardening` roles, with an example playbook that keeps
  `net.ipv4.ip_forward` on for Docker.
- The `pre_rss_temple` and `pre_rss_temple_config` playbooks prompt for `pre_rss_temple__server_domains`,
  `pre_rss_temple__web_app_domains` and `pre_rss_temple__home_domains`, as comma-separated lists (defaults
  `api.rsstemple.com`, `app.rsstemple.com` and `rsstemple.com`). The prompt answer takes precedence over a value
  set in the inventory; to skip the prompt, pass the variable with `--extra-vars`. A list or a comma-separated
  string are both accepted.
- The `pre_rss_temple` playbook prepares `pre_rss_temple__opt_path`, so it works on a fresh server where
  `/opt/rss_temple/` doesn't exist. Before, the play failed because the Ansible user can't write to `/opt`. A
  missing directory is created as the Ansible user if possible (eg under `~`), with mode 0755. Otherwise the
  `pre_rss_temple__opt_group` system group is created, the Ansible user is added to it, and the directory is
  created with `become` as `root:<pre_rss_temple__opt_group>`, mode 2775 (setgid). An existing directory is never
  changed: if the Ansible user can't write to it, the play fails and says why.
- `pre_rss_temple__opt_group` (default `rss_temple`), the group for that system directory.
- `SITE_URL` in the home page's `.env`, from `rss_temple_home__og_url_host`. The site uses it for canonical links,
  `sitemap.xml` and the `Sitemap:` line in `robots.txt`.
- The home page's Caddy compresses responses (`encode zstd gzip`) and serves `/404.html` for missing pages.
- `rss_temple__app_allowed_hosts`, prompted for by the playbooks (default `api.rsstemple.com`) and written to `.env`
  as `APP_ALLOWED_HOSTS`, so the server rejects requests for any other `Host`. It doesn't restrict which clients
  can use the API.
- `rss_temple__app_num_proxies` (default `2`), written to `.env` as `APP_NUM_PROXIES`, so the server's rate
  limiting keys on the real client IP.

### Changed

- The `pre_rss_temple` role fails before it changes the host if `pre_rss_temple__server_domains`,
  `pre_rss_temple__web_app_domains` or `pre_rss_temple__home_domains` is empty. Before, an empty list silently
  left that site out of the infra `Caddyfile`.
- `migrate` and `collectstatic` run as one-shot Compose services (`rss_temple_migrate` and
  `rss_temple_collectstatic`), instead of inside the `rss_temple` container's start-up command. `rss_temple` waits
  for both to finish successfully (`condition: service_completed_successfully`), and `rss_temple_dramatiq` and
  `rss_temple_schedulerdaemon` wait for `rss_temple_migrate`. A failed migration now stops `docker compose up` with
  an error, instead of starting the app on an old schema. The Dramatiq worker no longer starts before migrations
  are applied.
- The playbook starts PostgreSQL on its own and creates the app's PostgreSQL user before it starts the rest of the
  stack, because `rss_temple_migrate` connects as that user.

### Fixed

- `rss_temple__app_csrf_trusted_origins` defaulted to empty, in the role and in the `rss_temple` and
  `rss_temple_config` prompts. The server then trusts only `http://localhost:4200`, so it rejected every logged-in
  POST, PUT, PATCH and DELETE from the web app with 403 (`CSRF Failed: Origin checking failed`). The default is now
  the web app's origin, `https://app.rsstemple.com`, and both playbooks fail before they change the host if the
  value is empty.
- The server's rate limits were shared by every client. The `rss_temple` Caddy didn't trust the infra Caddy, so it
  replaced `X-Forwarded-For` with the infra Caddy's IP, and the server saw every request as coming from it. One
  client could use up the login and anonymous limits for everyone. The `rss_temple` Caddy now trusts private
  ranges, which only the Docker networks can reach it from.
- The home page's X (Twitter) link never showed, because `.env` set `TWITTER_URL` while the site reads
  `TWITTER_X_URL`.
- The `og:url` of the Contact, Privacy and Terms pages pointed to `/contact.html`, `/privacy.html` and `/tos.html`,
  which return 404. They now point to `/contact/`, `/privacy/` and `/tos/`.
- The `og_image_host` prompt said the image is `og_image.png`. It's `og_image.jpg`.
- The home page's site builder could not write to the `caddy_srv` volume, because the volume belonged to a different
  user. A one-shot `init-rss_temple_home` service now gives `/srv/` to user 1000 before the builder starts.
- 2.0.0 was never published to Ansible Galaxy, which still offers 1.0.3. Galaxy rejected the import because the
  roles had no `README.md` (`No role readme found`), and the CI publish step still passed, because it ran through
  `find -exec`, which ignores the command's exit code. Each role now has a README, and a failed publish or import
  fails the CI job.

## [2.0.0]

### Upgrading from 1.0.3

The playbooks never overwrite a config file that already exists: they save the new version next to it as
`<file>.<timestamp>` and print a notice. So most of the changes below only reach an existing server once the new
versions are merged in by hand, in each service directory.

- **Service directories:** the default service directories moved from `~/<name>/` to `/opt/rss_temple/<name>/`
  (`rss_temple_infra`, `rss_temple`, `rss_temple_web_app`, `rss_temple_home`). To keep using an existing deploy,
  set `pre_rss_temple__service_path`, `rss_temple__service_path`, `rss_temple_web_app__service_path` and
  `rss_temple_home__service_path` to the old `~/<name>/` paths, or move the directories. Otherwise the playbooks set
  up fresh directories, with newly generated passwords and secrets, as the same Compose projects (the project name
  comes from the directory name), and so on the same volumes. With PostgreSQL 18 that run fails at startup, because
  the 18 image refuses the old data volume.
- **Inventory and extra vars:** `rss_temple__postgres_local_data_directory` is renamed to
  `rss_temple__postgres_local_var_directory`, and is now mounted at `/var/lib/postgresql/` (see the PostgreSQL 18
  steps below). Install the collection's dependencies again (`ansible-galaxy collection install -r requirements.yml`),
  since it now needs `community.docker` 3.8.0 or later.
- **RSS Temple server version:** with this collection's default of `rss_temple__app_enable_silk: false`, the server
  must be **0.10.0 or later**. Every earlier server release crashes at startup with Silk disabled. To stay on an
  older server, set `rss_temple__app_enable_silk: true`.
- **`rss_temple/.env`:** add `POSTGRES_USER`, `POSTGRES_DB`, `APP_DB_NAME`, `APP_ENABLE_SILK` and
  `APP_CORS_ALLOWED_ORIGINS`. The new compose healthchecks read `POSTGRES_USER` and `POSTGRES_DB`.
- **`rss_temple/schedulerdaemon.json`:** add `"ignore_missed_top_images": {}`. Without it, the scheduler
  daemon of server 0.9.1 and later exits on startup and restarts in a loop.
- **`rss_temple/docker-compose.yml`:** merge in the PostgreSQL and Valkey healthchecks, the shared
  `depends_on`, and the `valkey_data` volume. Don't change the PostgreSQL image or volume path in the same step:
  see below.
- **`rss_temple/overrides/valkey.conf`:** add `appendonly yes` and `appendfsync everysec`.
- **`rss_temple/overrides/gunicorn.conf.py`:** add `preload_app = True` and the `on_starting` hook.
- **`rss_temple_web_app/Caddyfile`:** take the new `Content-Security-Policy` (its `connect-src` now comes from the
  API host), and drop `X-XSS-Protection` here and in `rss_temple_home/Caddyfile`.
- **Papertrail:** after the first `pre_rss_temple` run with Papertrail set up, remove the `logspout` service from
  `rss_temple_infra/docker-compose.yml` (otherwise logs reach Papertrail twice), then run
  `docker compose up --detach --force-recreate` in each service directory, so the containers pick up the new
  journald log driver.

#### PostgreSQL 17 to 18

New installs use `postgres:18-alpine`, with its data volume mounted at `/var/lib/postgresql/` (the layout the 18
image expects) instead of `/var/lib/postgresql/data/`. PostgreSQL 18 can't read a 17 data directory, so **don't just
change the image** of an existing server: dump the data, start 18 on an empty volume, and restore. Existing servers
keep running 17 until their `docker-compose.yml` is changed, so this can be done separately. In
`rss_temple/` (assuming the default `postgres` admin user and no service prefix):

1. Take a dump, and check it looks complete before going on:
   `docker compose exec -T postgresql pg_dumpall -U postgres > rss_temple.sql`
2. Stop the stack: `docker compose down`
3. Remove the old data volume (`docker volume ls` shows its name, `<project>_db_data`):
   `docker volume rm <project>_db_data`. With `rss_temple__postgres_local_var_directory`, point it at a new, empty
   directory instead.
4. In `docker-compose.yml`, change the image to `postgres:18-alpine` and the volume target to `/var/lib/postgresql/`.
5. Start PostgreSQL on its own: `docker compose up --detach --wait postgresql`
6. Restore: `docker compose exec -T postgresql psql -U postgres -d postgres < rss_temple.sql`. The errors
   `role "postgres" already exists` and `database "..." already exists` are expected.
7. Start the rest: `docker compose up --detach --wait`

Keep `rss_temple.sql` until the app is confirmed working.

### Added

- PostgreSQL and Valkey healthchecks. The app containers wait for both to be healthy, and the playbook waits for the
  whole stack (`docker compose up --wait`) instead of pausing for a fixed time.
- Valkey data (the Dramatiq job queue and caches) is persisted to a `valkey_data` volume, with the append-only file
  on (`rss_temple__valkey_appendonly`, default `true`).
- The `murrple_1.rss_temple.dotenv_quote` filter, which quotes values for a Docker Compose `.env` file.
- Server settings: `rss_temple__app_cors_allowed_origins` (prompted for; default `https://app.rsstemple.com`),
  `rss_temple__app_enable_silk` (default `false`) and the database name (`APP_DB_NAME`).
  `rss_temple_config.yml` now also prompts for the CSRF trusted origins.
- Gunicorn `preload_app`, with the server's URL resolver warm-up before forking, so the workers share the app's
  memory (`rss_temple__gunicorn_preload_app`, default `true`). With it, `kill -HUP` no longer reloads code: restart
  the container instead.
- `rss_temple_web_app__csp_extra_connect_src`, for extra `connect-src` sources in the web app's CSP.
- `pre_rss_temple__docker_group_user`, the user added to the `docker` group (default: `ansible_user`, or the
  connecting user).
- When a config file already exists and differs, the run prints where the new version was saved.
- A Development section in the README, on running the playbooks from a checkout.

### Changed

- **Breaking:** `rss_temple__postgres_local_data_directory` is renamed to `rss_temple__postgres_local_var_directory`.
- **Breaking:** new installs use PostgreSQL 18 (see the upgrade steps above).
- **Breaking:** the service directories moved to `/opt/rss_temple/<name>/` (see the upgrade steps above).
- **Breaking:** requires `community.docker` 3.8.0 or later, and declares its `community.general` and `ansible.posix`
  dependencies.
- The collection uses the standard layout: roles in `roles/`, the `django_secret` lookup in `plugins/lookup/`. The
  playbooks refer to roles and plugins by their full names (`murrple_1.rss_temple.<name>`), so run them by name
  (`ansible-playbook murrple_1.rss_temple.rss_temple`) from an installed collection.
- With Papertrail set up, container logs go to journald (tagged with the container name,
  `pre_rss_temple__docker_log_tag`) and from there through the host's rsyslog to Papertrail, instead of through
  `logspout`. The other settings in an existing `/etc/docker/daemon.json` are kept.
- Papertrail is optional: leave its host empty to skip it.
- Supported hosts are detected by OS family (Debian- or Red Hat-based), with a clear error on anything else.
- The Docker apt repository uses a `signed-by` keyring instead of the deprecated `apt_key`.
- The web app CSP's `connect-src` is derived from the API host, instead of a hard-coded `*.rsstemple.com`.
- Gunicorn workers are sized from the vCPU count, instead of the cores per socket.
- The app's Postgres user is created and configured in a single transaction, so a failure part-way no longer leaves
  a user without its grants.
- Facts are read through `ansible_facts[...]` throughout (ready for `INJECT_FACTS_AS_VARS=False`).
- Shared tasks (extras file, service directory) live in the `common` role.
- The "Unknown usage" prompts now describe the redirect URLs they set.
- Security defaults: config files get per-file modes, and the deploy user's shell profiles set `umask 027`.
- The service directories default to `/opt/rss_temple/<name>/` instead of the home directory, with a clear error
  when their parent isn't writable.
- CI lints the roles and playbooks, and publishes only for a tag matching `galaxy.yml`'s version, after lint passes.

### Fixed

- A `'` in a prompted value (such as a password) made Docker Compose reject the whole `.env` file, so the stack
  couldn't start. Values are now quoted for Compose instead of for a shell.
- `rss_temple_config.yml` failed because `overrides/` didn't exist yet.
- `local_settings.py` was written to the wrong service directory.
- The superuser was created with the unresolved `__rand__` placeholder instead of the generated password.
- Passwords passed to `psql` as arguments were shell-quoted, so their quotes became part of the password.
- A `'` in the app's Postgres password broke `CREATE USER`. The "user exists" check is also stricter, and retries
  while PostgreSQL starts.
- The scheduler daemon crash-looped: its config lacked the `ignore_missed_top_images` job.
- UFW was enabled before its allow rules were added, which could cut off the SSH connection.
- The `dnf` Docker repository step wasn't idempotent.
- The superuser email check rejected long TLDs and plus-addressing.
- Passwords and secrets were written to the extras files.
- rsyslog was restarted on every run, instead of only when its config changed.
- On local runs (`--connection=local`), the wrong user (or none) was added to the `docker` group.

### Removed

- The `logspout` container.
- The `X-XSS-Protection` header, which current browsers ignore.

## [1.0.3] - 2025-09-16

[Unreleased]: https://github.com/murrple-1/ansible-collection-rss-temple/compare/3.0.0...HEAD
[3.0.0]: https://github.com/murrple-1/ansible-collection-rss-temple/compare/2.0.0...3.0.0
[2.0.0]: https://github.com/murrple-1/ansible-collection-rss-temple/compare/1.0.3...2.0.0
[1.0.3]: https://github.com/murrple-1/ansible-collection-rss-temple/releases/tag/1.0.3
