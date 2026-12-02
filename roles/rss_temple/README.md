# rss_temple

Deploys the RSS Temple backend (the `murraychristopherson/rss_temple` image) with Docker Compose: the API
(Gunicorn), the Dramatiq worker, the scheduler daemon, PostgreSQL, Valkey and the role's own Caddy. The image tag
comes from `rss_temple__docker_version`.

Run it after `pre_rss_temple`, with the `murrple_1.rss_temple.rss_temple` playbook. The `rss_temple_config`
playbook writes only the config.

Variables are documented in [`defaults/main.yml`](defaults/main.yml). The playbook prompts for the others,
including the secrets. A secret prompt left at `__rand__` is generated and stored on the control node.

Config files that already exist (`.env`, `docker-compose.yml`, `Caddyfile` and others) are never overwritten. The
new version is written next to them as `<file>.<timestamp>`. See the collection's `CHANGELOG.md` for what to merge
by hand when you upgrade.
