---
name: release
description: Use when the user asks to cut, tag, publish, ship or prepare a new release or version of the murrple_1.rss_temple Ansible collection, bump galaxy.yml, or asks whether a release reached Ansible Galaxy.
---

# Releasing the collection

A release is a git tag on `main` that equals `version` in `galaxy.yml`. When you push it, CircleCI runs `lint`,
then `build_tag` checks the tag against `galaxy.yml`, builds the collection and publishes it to Ansible Galaxy.
The tag is created by `gh release create`, whose body is the version's `CHANGELOG.md` section. Tags are bare
SemVer (`2.0.0`, not `v2.0.0`).

**A green `build_tag` does not prove the collection was published.** The publish step runs through
`find … -exec`, which exits 0 even when Galaxy rejects the import. The 2.0.0 tag is green, but Galaxy rejected it
(`No role readme found`), so Galaxy stayed at 1.0.3. Only the Galaxy API is proof. A version number that Galaxy
accepted can't be published again.

This skill is the one exception to AGENTS.md's "do not create git tags or bump `galaxy.yml`" rule. It allows the
bump in the release PR, and one tag after the user says yes at gate 2. It stops when Galaxy has the version. It
never runs a playbook.

## 1. Preflight (read-only)

```sh
git fetch origin --tags
git status --short --untracked-files=no            # must be empty
last=$(git describe --tags --abbrev=0 origin/main)
git log --oneline "$last"..origin/main
gh api repos/murrple-1/ansible-collection-rss-temple/commits/$(git rev-parse origin/main)/status --jq '.state'
gh pr list --state open
curl -s https://galaxy.ansible.com/api/v3/plugin/ansible/content/published/collections/index/murrple_1/rss_temple/ \
  | python3 -c 'import json,sys; print(json.load(sys.stdin)["highest_version"]["version"])'
for r in roles/*/; do [ -f "$r/README.md" ] || echo "missing $r/README.md"; done
```

If the tree has uncommitted changes, ask the user whether to stash them or to work in a worktree.

Stop and report if:

- CI is not `success`, or there are no commits since `$last`.
- A role has no `README.md`. Galaxy rejects the import without one. Offer to prepare the fix as its own PR
  (branch `fix/role-readmes`): add a short README to each role, and make the CI publish step fail when the
  publish fails. After it merges, start this skill again from preflight.

If Galaxy's highest version is not `$last`, tell the user which tagged versions never reached Galaxy. Those
versions stay as they are: don't move or delete their tags. The next version replaces them, and its notes must
cover upgrading from Galaxy's version.

List the open PRs, Dependabot's too, and ask if any must go in first. Wait for the answer. Work from
`origin/main`, not the local checkout.

## 2. Pick the version (SemVer)

- **Major**: a renamed or removed variable, prompt, playbook or role, a changed default that changes existing
  servers, a new minimum server or image version, or a role that now fails on
  input it used to accept.
- **Minor**: new variables, prompts or template content, or anything with an "Upgrading from" note that only
  adds.
- **Patch**: only fixes, with nothing for operators to merge.

Tell the user the version and give one line on why. If the choice is not clear, ask.

## 3. Release PR

Run `git switch -c chore/prepare-<version> --no-track origin/main`.

First, check that `[Unreleased]` covers every change since `$last` that an operator would notice. Read
`git log --oneline $last..origin/main -- roles playbooks plugins galaxy.yml` and the PRs it names. Every template
change that existing servers must merge by hand needs an "Upgrading from" bullet. Add what is missing. The user
reviews these entries in the gate 1 diff.

Then:

1. In `galaxy.yml`, set `version: <version>`.
2. In `CHANGELOG.md`, rename `## [Unreleased]` to `## [<version>] - <YYYY-MM-DD>` (today), and add an empty
   `## [Unreleased]` above it. If Galaxy skipped versions (see preflight), keep the heading
   `### Upgrading from <last>` and add a first line under it that says operators coming from `<Galaxy version>`
   must also follow the skipped versions' "Upgrading" sections. Don't change older sections.
3. At the bottom, add or update the links, newest first:
   `[Unreleased]: https://github.com/murrple-1/ansible-collection-rss-temple/compare/<version>...HEAD` and
   `[<version>]: https://github.com/murrple-1/ansible-collection-rss-temple/compare/<last>...<version>`.
4. Run `ansible-lint . roles/ playbooks/`, `pre-commit run --all-files`, and `ansible-galaxy collection build`
   in the scratchpad (`--output-path <scratchpad>`). The build must succeed. With `tar tzf`, check that it has
   every role's `README.md`, and no `*.password` or `*.django_secret` files, and nothing in `_credentials/`
   except its `.gitignore`.

Commit with the subject `Prepare <version>: version bump and changelog`. **Gate 1:** show the diff and ask
before you run `git push -u origin chore/prepare-<version>` and `gh pr create`. The user merges the PR.

## 4. Gate 2: the tag

After the merge, run `git fetch origin` and use `sha=$(git rev-parse origin/main)`. Check that
`git show $sha:galaxy.yml` has `version: <version>` and `git show $sha:CHANGELOG.md` has `## [<version>]`. Wait
until the CI status of `$sha` is `success`.

Write the notes to `notes.md` in the session's scratchpad directory. They are the section body without its
heading:

```sh
git show "$sha:CHANGELOG.md" \
  | awk -v v="<version>" '$0 ~ "^## \\[" v "\\]" {f=1; next} /^## \[/ {f=0} f' > <scratchpad>/notes.md
```

Then show the user this block and wait for an explicit yes:

```
Release <version> of murrple_1.rss_temple
Commit:   <sha> (<subject>), CI: success, galaxy.yml: <version>
Previous: <last> (tag), <Galaxy version> (on Galaxy)
Publishes: murrple_1.rss_temple <version> on Ansible Galaxy (the version can never be reused)
Notes:    <path to notes.md>, <first lines of the notes>
Command:  gh release create <version> --target <sha> --title <version> --notes-file <path>
```

On yes, run that command exactly. A yes to gate 1 does not cover gate 2.

## 5. Verify the publish

Wait for the tag pipeline with Monitor and an until-loop on the commit status, not with repeated sleeps. Then
ask Galaxy, whatever CI says:

```sh
gh api repos/murrple-1/ansible-collection-rss-temple/commits/<version>/status \
  --jq '.statuses[] | "\(.context) \(.state) \(.target_url)"'
curl -s https://galaxy.ansible.com/api/v3/plugin/ansible/content/published/collections/index/murrple_1/rss_temple/versions/<version>/ \
  | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d.get("version"), d.get("created_at"))'
```

Galaxy's import can take a few minutes after `build_tag` ends. If the version is still missing after about 15
minutes, tell the user it failed. Point to the `build_tag` log (`target_url`) and its `ERROR` lines. Do not move
the tag or reuse the version: the fix ships as the next version.

## 6. Report and hand off

Report the release URL and the Galaxy version and `created_at`. If the notes require a server or web app
version ("needs an image built after …"), check that the image tag exists on Docker Hub
(`https://hub.docker.com/v2/repositories/murraychristopherson/<image>/tags/<tag>`). If it doesn't, tell the user
that `../rss_temple` or `../rss_temple_ui` needs a release first.

## Common mistakes

| Mistake | Instead |
| --- | --- |
| Calling it published because `build_tag` is green | Check the Galaxy API for the version |
| Tagging without the `galaxy.yml` bump merged | `git show $sha:galaxy.yml` must match the tag |
| Moving a failed tag, or retagging the same version | Release the next version |
| `git tag` and `git push origin <tag>`, then a release | One `gh release create --target <sha>` |
| Running a playbook to "test the release" | Never run playbooks. The release is done when Galaxy has it |
