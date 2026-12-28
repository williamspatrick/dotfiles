# Global instructions for OpenCode

Everywhere, in addition to repo-local `AGENTS.md`.

## Commits

- Always `git commit -s` (sign-off, not `-S` GPG). Author,
  committer, and `Signed-off-by:` must be my configured
  identity (Patrick Williams `<patrick@stwcx.xyz>`): no
  `--author`, `-c user.name/user.email`, `GIT_AUTHOR_*`/
  `GIT_COMMITTER_*` overrides, or agent `Co-Authored-By:`/
  AI trailers. On amend, pass `-s` again; verify exactly
  one of my SOB lines.
- Messages: ≤72 columns/line — subject, wrapped prose,
  blank line after subject. Logs, output, long URLs/ids
  go verbatim in a markdown ``` fence (may exceed 72
  inside only); trailers after any fences.
- Subjects: follow the repo — check `git log --oneline
  -20` first (bare imperative, `area: subject`, etc.).
  No Conventional Commits (`feat:`/`fix(scope):`/`!`/
  `BREAKING CHANGE:`) unless the repo explicitly requires
  them (`AGENTS.md`, `CONTRIBUTING`, hook, CI). Mixed
  history: dominant/most-recent. None: plain imperative.
- `Change-Id:`: Gerrit `commit-msg` hooks add it
  silently. Never `--no-verify`; never invent, copy, or
  hand-write one. Preserve an existing one verbatim,
  exactly once, across amend/rebase/cherry-pick.
  `commit --amend -m` drops trailers, so amend with
  `--no-edit`/an editor, or re-include `git log -1
  --format=%B` verbatim.
- Never push unless explicitly asked.

Verify every commit with `git log -1 --format=%B`:
authorship is mine, exactly one SOB, ≤72 outside fences,
single intact `Change-Id:` if the repo uses one.
