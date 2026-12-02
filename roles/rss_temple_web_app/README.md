# rss_temple_web_app

Deploys the RSS Temple web app (the `murraychristopherson/rss_temple_web_app` image) with Docker Compose. It
writes the app's runtime `config.json`, its `Caddyfile` and the `index.head.html` that is added to the page. The
image tag comes from `rss_temple_web_app__docker_version`.

Run it after `pre_rss_temple`, with the `murrple_1.rss_temple.rss_temple_web_app` playbook. The
`rss_temple_web_app_config` playbook writes only the config.

Variables are documented in [`defaults/main.yml`](defaults/main.yml). The playbook prompts for the others.

Config files that already exist are never overwritten. The new version is written next to them as
`<file>.<timestamp>`. See the collection's `CHANGELOG.md` for what to merge by hand when you upgrade.
