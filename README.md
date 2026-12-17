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
