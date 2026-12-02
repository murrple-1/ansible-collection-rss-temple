# common

Shared task files for the other roles in `murrple_1.rss_temple`. This role has no `tasks/main.yml`. Use it with
`include_role` and `tasks_from`:

| Task file | What it does |
| --- | --- |
| `extras_file` | Writes the role's variables (not passwords or secrets) to a timestamped file in the remote user's home, so a run can be repeated with `-e @<file>`. |
| `opt_dir` | Creates the directory that holds the service directories. It never changes one that already exists. |
| `service_dir` | Creates a service directory. |
| `safe_template_overwrite` | Writes a template. It never overwrites a file that already exists. The new version goes next to it as `<file>.<timestamp>`. |
| `safe_file_overwrite` | The same as `safe_template_overwrite`, for a static file. |

Each task file starts with a comment that lists its parameters.
