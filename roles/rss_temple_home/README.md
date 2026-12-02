# rss_temple_home

Deploys the RSS Temple landing site (the `murraychristopherson/rss_temple_home` image) with Docker Compose. It
writes the site's `.env`, its `Caddyfile` and the per-page `*.head.html` files. It also copies the static
`contact.html`, `tos.html` and `privacy.html`. The image tag comes from `rss_temple_home__docker_version`.

Run it after `pre_rss_temple`, with the `murrple_1.rss_temple.rss_temple_home` playbook. The
`rss_temple_home_config` playbook writes only the config.

Variables are documented in [`defaults/main.yml`](defaults/main.yml). The playbook prompts for the others.

Config files that already exist are never overwritten. The new version is written next to them as
`<file>.<timestamp>`. See the collection's `CHANGELOG.md` for what to merge by hand when you upgrade.
