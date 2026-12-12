# BOT. commits, pushes and pull requests

Sources of truth: `CONTRIBUTING.md` and `docs/DEVELOPMENT.md` in the repository.

## Commit messages

- First line `type: summary in Traditional Chinese`, with type `feat`, `fix`, `docs`, `style`, `refactor`, `test` or `chore`.
- When more is needed, a blank line and a Chinese body saying what changed and why (often a `- ` list).
- Read `git log -3 --format=%B` first and follow the existing style.

## Commit only what belongs to the change

- Stage explicit paths; never `git add -A`.
- Never commit: `.env`, `data/` (node packages and runtime data included), node pairing files and keys (`.file-tools-worker.json`, `.image-review-worker.json`, `worker.json`, `worker-key.pem`), `run_bot*.bat`, `bot-panel.ico`, tokens, passwords, encryption keys, cookies, user data, database files or local backups.
- Look at `git status` before committing and scan the staged diff for anything that looks like a token or key.

## Pull requests

`main` of keeiv/bot is protected: every change arrives through a pull request, the owner's included. It merges once the `CI result` check is green and the branch is up to date with `main`.

- Title: the same prefix plus a Traditional Chinese summary.
- Body: three sections, `## 問題` (what was wrong or missing), `## 變更` (what changed) and `## 驗證` (what was actually run, with numbers; anything not run is listed as 未執行). For data migrations add backup, compatibility and rollback. There is no form to fill in.
- Contributors tick exactly one box under `## AI 輔助` in the template: used AI assistance, or did not. The `AI disclosure` check reads it; editing the description re-runs nothing, so push or reopen after changing it. Pull requests from the owner and collaborators of keeiv/bot skip this check: the team does not fill in the form.
- `CI result` gathers the other jobs: Lint (sizes, names, flake8, black, isort, bandit), Test on Python 3.11, 3.12 and 3.13, MySQL integration, Co-authors and AI disclosure.

## No AI co-authors

The `Co-authors` check rejects a pull request when any commit has an AI tool as its author, its committer or in a `Co-authored-by` trailer: a name, e-mail or account that names Claude, Anthropic, ChatGPT, OpenAI, Codex, Copilot, Cursor, Gemini, Devin, Aider, Windsurf, Codeium, Tabnine or Jules, any `[bot]` account, and any commit whose author is not a person's account. Using an AI tool is allowed and is declared with the checkbox; the tool is never credited as an author. Never add `Co-Authored-By` or "Generated with" lines for a tool, and remove them from a commit message a tool wrote before pushing.

## By role

### Owner (maintainer)

- Work on a branch and open a pull request; do not push to `main`. Merge with rebase once `CI result` is green, then delete the branch.
- Before opening it: `git fetch`, rebase on `origin/main`, and run every check in done.md.
- After merging: confirm the local `main` matches `origin/main`.
- Force pushes, history rewrites and changes to the repository's rules need explicit consent every time.

### Contributor

- Use a fork and a pull request; never push to keeiv/bot directly.
- A pull request with a security risk is not merged (see the security checklist in done.md).
- The bot and the website are separate repositories; cross-project changes are submitted separately.

## License

AGPL-3.0-only, author Keeiv. New contributions use the same license and keep contributors' and third-party copyright notices.
