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

## Offloading work to a local-model CLI agent (maintainer's workstation only)

On the maintainer's main workstation, `opencode` is set up with two
self-hosted models (a Qwen4 model on a home server and a smaller local Qwen
model), so a session there can hand small jobs to a separate CLI agent instead
of spending its own context and vendor usage on them. Both models are
self-hosted, so work given to them stays on the maintainer's own
infrastructure. This applies on that workstation only; anywhere else, check
what is installed first.

- **What to offload:** light admin work, simple coding tasks, online lookups
  and other small, self-contained jobs. Give the agent one clear task and the
  paths it needs. You stay responsible for the result: read it and check it
  before you rely on it. Commits and pushes stay with you.
- **How to start one:** `o4 "<task>"` runs one job on the server model,
  `o9 "<task>"` runs one job on the local model, and `oc` is the same wrapper
  for anything else. Always go through these wrappers: they supply the
  credentials. The agent works in the directory it is started in. Put
  `OPENCODE_ENABLE_EXA=1` in front of the command when the task needs web
  search; the search queries are the one part that goes to an external
  service, so keep private data out of a task that has it turned on.
- **Exit watcher, required.** Whoever starts a CLI agent (opencode or any
  other) must hold a watcher that notifies that same session, inside its own
  terminal interface, when the agent exits. Use your harness's own mechanism:
  in Claude Code, start the agent with Bash `run_in_background` (the session
  is notified when it exits) or watch it with Monitor; in other CLIs, their
  equivalent tracked background task. If yours has none, run the agent in the
  foreground within the tool's time limit, so that the call returning is the
  notice. A log file, a marker file, mail or any other place nobody is
  watching is not a watcher, and neither is a detached process (`nohup`, `&`,
  `setsid`, a detached tmux) that reports nothing back to your session. The
  agent's output may go to a file; the exit notice may not. If the agent has
  exited and no notification appeared in your session, the wrong watcher is
  configured: fix it before you start another agent. Start agents
  non-interactively (`o4`, `o9`, `oc run`), not in the interactive `oc`
  screen.
