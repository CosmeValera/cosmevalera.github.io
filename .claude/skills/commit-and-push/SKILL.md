---
name: commit-and-push
description: Stage relevant changes, create a git commit with a typed message (DOC / DEV / DevOps), and push it. Only runs when the user explicitly invokes /commit-and-push.
---

# /commit-and-push

Create a git commit for the current changes, then push it.

## Commit message format

Every subject starts with an emoji and a type prefix:

| Type   | Prefix              | Use for |
|--------|---------------------|---------|
| DOC    | `📝 DOC: <message>`    | Content and documentation: blog posts, CV/readings data, READMEs, `CLAUDE.md`/`AGENTS.md`, skills |
| DEV    | `💻 DEV: <message>`    | Site code: templates, SCSS, JS, `config.toml`, static assets |
| DevOps | `🚀 DevOps: <message>` | Build and deploy: GitHub Actions, `package.json` / Zola version, tooling config |

Example: `📝 DOC: Add Italian B1 to CV languages`.

If a change spans types, pick the dominant one, or split it into one commit per type when the parts are independent.

## Steps

1. Run in parallel:
   - `git status` (no `-uall`)
   - `git diff` (staged + unstaged)
   - `git log -n 10 --oneline` to match the repo's commit style
2. Review what would be committed:
   - Skip files that likely hold secrets (`.env`, credentials, keys).
   - Do not blanket-add with `git add -A`/`git add .` — stage files by name.
   - If `$ARGUMENTS` is non-empty, treat it as the commit message (or message hint) from the user.
3. Classify the change as DOC, DEV or DevOps and draft a concise subject in the format above, focused on the *why*, with a short imperative message (e.g. "Improve SEO", "Add tags to RabbitHole").
4. Stage the intended files and commit.
5. Push with `git push` (on `master` this triggers the deploy workflow).
6. Run `git status` after to confirm the commit landed and the branch is in sync with its remote.
7. Do **not** amend. If a pre-commit hook fails, fix the root cause and create a **new** commit. If the push is rejected (remote ahead), stop and tell the user — do not force-push.

## Guardrails

- Never use `--no-verify`, `--amend`, or force flags (`--force`, `--force-with-lease`).
- Never commit `.env`, credentials, or large binaries — warn the user instead.
- If there is nothing to commit, say so and stop — do not create empty commits.
- Do **not** add a `Co-Authored-By: Claude` trailer. Commits should look authored solely by the user.
