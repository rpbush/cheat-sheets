# AGENTS.md

This repository is a fork of [ChristianLempa/cheat-sheets](https://github.com/ChristianLempa/cheat-sheets): Markdown command-reference sheets grouped by topic folder (`cloud/`, `infra/`, `linux/`, `macos/`, `misc/`, `tools/`, `windows/`). It has no build, tests or CI; the content is plain Markdown.

## Fork rules

- Upstream owns the content. Do not restructure, rename, move or reformat upstream files, and do not rewrite them for style.
- Keep local changes minimal, so the fork can still be synced cleanly with upstream. Fixes that are generally useful belong upstream as a PR to ChristianLempa/cheat-sheets.
- Put fork-only additions in new files rather than editing upstream sheets heavily.
- Work on a branch and open a PR against `main` on rpbush/cheat-sheets. Do not push directly to `main`.

## Writing sheets

- Follow the existing shape: an `# <Tool> Cheat-Sheet` title, `##` sections, and `| Command | Description |` tables with commands in backticks.
- Escape a literal `|` inside a table cell as `\|`, or the table breaks.
- End every file with a newline.

## Safety

- This is a public repository. Never commit secrets, tokens, real hostnames, IP addresses or personal data; use placeholders such as `<pool>` or `<host>`.
- `.env` files are gitignored and must stay out of commits.
