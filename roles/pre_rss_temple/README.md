# pre_rss_temple

Prepares a Debian- or Red Hat-family host for RSS Temple:

- Installs Docker and the other packages it needs.
- Opens only SSH, 80 and 443 in the firewall (ufw or firewalld).
- Optionally forwards logs to Papertrail.
- Starts the "infra" Caddy, which serves TLS for every RSS Temple domain and proxies each one to its service.

Run it before the other roles, with the `murrple_1.rss_temple.pre_rss_temple` playbook. The
`pre_rss_temple_config` playbook writes only the config.

Variables are documented in [`defaults/main.yml`](defaults/main.yml). The three domain lists must not be empty.
The playbooks prompt for them.

Config files that already exist are never overwritten. The new version is written next to them as
`<file>.<timestamp>`. See the collection's `CHANGELOG.md` for what to merge by hand when you upgrade.
