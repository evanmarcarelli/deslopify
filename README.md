# /deslopify

A Claude Code skill that turns a rough prompt into a codebase-grounded engineering spec before any code is written.

```
/deslopify the grading thing is kinda slow and sometimes gives weird scores, make it better
```

Claude reads the repo (CLAUDE.md, manifests, the files the prompt is about, schema, tests, git state), then rewrites the request into seven sections:

1. **Objective** — the business or technical outcome, led by a precise verb (Diagnose, Profile, Refactor, Migrate…)
2. **Context** — real files, data flow, dependencies and prior decisions, with verified paths only
3. **Constraints** — what must not change, the scope boundary, limitations
4. **Architecture** — the 3–8 engineering concepts that govern this task, each tied to a point in the code
5. **Execution** — ordered, verb-led steps
6. **Verification** — the exact commands and checks that prove it works
7. **Acceptance Criteria** — binary, checkable conditions for "done"

Between Objective and Context, a **Problem validation** block separates what you want from the fix you proposed and what the code shows is actually wrong. It lists the simpler routes it considered (existing features, config, deleting code) and says where the evidence disagrees with your proposed fix.

When the task forces a hard-to-reverse choice — data model, tenancy, auth, AI model, infrastructure — the spec adds a **Decision Record**: 2–3 options with tradeoffs, how hard each is to reverse, a recommendation tied to the codebase, and what would make that recommendation wrong. A Hard-to-reverse recommendation always waits for your confirmation.

If the Supabase or Vercel connector is available, it also checks live state, **read-only**:
- **Supabase:** table inventory plus the security and performance advisors.
- **Vercel:** project settings and environment variable *names* (never values).

It never writes to either service and never reads secrets or table rows. For database, deployment, caching and function work it consults the matching best-practice skill (`supabase-postgres-best-practices`, the Vercel skills) and cites the rule behind each recommendation.

It then stops and asks whether to run the spec as written or adjust it. Add `--run` to skip that pause:

```
/deslopify --run add a field for cleaning fee to the bookings table
```

Ask it to save the spec and it writes to `.claude/specs/<name>.md` in the repo.

## Learn mode

New to building with agents? Add `--learn`:

```
/deslopify --learn add a field for cleaning fee to the bookings table
```

The spec explains each engineering concept in plain terms and what would break in your code if it were skipped, and ends with a short glossary. While the work runs, every step ends with a change note: what changed, the principle it applied, why that fits this codebase, the best-practice source, and one thing you can check yourself.

If you have Node installed, learn mode can also open the spec in [lavish-axi](https://github.com/kunchenguid/lavish-axi), a browser view where you click any part of the page and ask "why?". It asks before the first download, runs a pinned version with telemetry off, keeps the page on your machine, and never uses lavish's public share feature.

## Project profiles

For a repo you work in often, a profile tells deslopify that repo's own agents, test and accuracy gates, and the changes that must always wait for you. Profiles live in `profiles/` inside the skill, matched by git remote (`profiles/<owner>__<repo>.md`), and are gitignored so they stay on your machine. See [`profiles/README.md`](profiles/README.md) for the format.

## Install

Clone into your personal skills folder so it's available in every project:

```bash
git clone https://github.com/evanmarcarelli/deslopify.git ~/.claude/skills/deslopify
```

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The workflow and output template |
| `references/verbs.md` | 30 action verbs, what each commits the agent to, and common verb chains by task type |
| `references/concepts.md` | 100 engineering concepts grouped by domain, each with the signal that makes it relevant |
| `references/live-recon.md` | Read-only Supabase and Vercel checks, their safety rules, and which best-practice skill to consult by area |
| `references/learn-mode.md` | The teaching layer, change notes, and the optional lavish view with its safety settings |
| `profiles/README.md` | Format for local, per-repo profiles (the profiles themselves are never committed) |
