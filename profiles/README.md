# Project profiles

A profile tunes deslopify for one repo you work in often: which of the repo's own tools to route work to, which commands prove a change, and which changes always wait for you. Profiles stay on your machine. Everything in this folder except this file is gitignored, so a profile never reaches the public skill repo or the repo it describes.

## How a profile is found

During recon, deslopify reads the repo's git remote (`git remote get-url origin`) and looks for `profiles/<owner>__<repo>.md`. For `https://github.com/acme/shop.git` that is `profiles/acme__shop.md`. A repo with no remote, or no matching file, gets the default behaviour.

## What a profile holds

Keep it short and point at the repo's own docs instead of copying them; copied rules go stale when the repo changes. Use these sections, skipping any that don't apply:

- **Authority** — the repo's instruction file (AGENTS.md, CLAUDE.md) and which of its sections matter most. The repo's file always wins over the profile.
- **Routing** — task type → the repo's own agent, command or owner that should do the work.
- **Verification** — the exact commands that prove a change, and which only run on the operator's machine.
- **Always [blocking]** — change types that must wait for the owner, whatever the default would be.
- **Acceptance criteria shape** — the metrics "done" is measured in (F1, latency, a gate's PASS lines).
- **Live state** — which connector project matches this repo and what may be read.
- **Teaching notes** — domain terms a newcomer needs explained in learn mode.
