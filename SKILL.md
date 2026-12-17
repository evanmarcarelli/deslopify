---
name: deslopify
description: Converts a rough, vague or casual request into a precise engineering spec grounded in the current codebase, structured as Objective, Context, Constraints, Architecture, Execution, Verification and Acceptance Criteria, with a Decision Record (options, tradeoffs, reversibility, recommendation) for hard-to-reverse database, tenancy, auth, AI-model or infrastructure choices. Use this whenever the user types /deslopify, says "deslopify this", "engineer this prompt", "spec this out", "make this a real prompt", "turn this into a proper task", "clean up my prompt", or gives a loose one-liner for a coding task (e.g. "make the dashboard faster", "fix the login thing", "add AI to the upload flow") and asks for it to be tightened, structured or made technical before work starts. Also use it with --learn, or when someone newer to coding asks to have the engineering principles behind a change explained as the work happens.
---

# Deslopify

Turn a loose request into a spec an agent can execute with high accuracy. The value comes from two things the raw prompt lacks: **grounding** (real files, real dependencies, real data flow in this repo) and **precision** (exact verbs, named engineering concepts, testable completion criteria).

The input is whatever follows the command, or the user's most recent loose request if nothing follows. Flags: `--run` executes after presenting the spec (see step 6); `--learn` adds the teaching layer described in `references/learn-mode.md`.

## Workflow

### 1. Parse intent

Read the raw prompt and extract, in one or two lines each:
- **Desired outcome** — what the user wants to be true afterward, in business or user terms.
- **Task type** — bug, new feature, performance, refactor, data/schema, security, AI/agent, UI/UX, infra/deploy, investigation-only.
- **Primary verb** — pick from `references/verbs.md`. The verb sets the scope of the work: *Diagnose* is not *Fix*, *Audit* is not *Refactor*. If the prompt hides two jobs (e.g. "figure out why it's slow and fix it" = Profile → Isolate → Refactor), name the chain.

If the request has two or more materially different readings, note them; you will surface them as Open Questions rather than pick silently.

### 2. Ground it in the codebase (recon)

The spec is only as good as its context. Spend a bounded effort (roughly 8–15 read-only tool calls, plus up to ~6 for live-service checks when they apply; delegate to an Explore subagent if the repo is large) to collect facts. Do **not** edit anything during recon.

Check, in this order, skipping what doesn't exist:
1. `CLAUDE.md` / `AGENTS.md` / `README.md` at the repo root — project rules and conventions carry straight into Constraints. Then check for a project profile: take the repo's `git remote get-url origin`, and if `profiles/<owner>__<repo>.md` exists in this skill's folder, read it and follow it. A profile maps that repo's own agents, commands, gates and hold-for-owner rules onto the spec; it overrides this skill's defaults, and the repo's own instruction file overrides the profile. `profiles/README.md` describes the format.
2. Manifest and config: `package.json`, `pyproject.toml`, `tsconfig.json`, framework configs (`next.config.*`, `vite.config.*`), `.env.example` (never read real `.env` files or print secret values).
3. Directory shape: top two levels of `src/` / `app/` / `lib/` / `supabase/` / `api/`.
4. Search for the nouns in the prompt (feature names, page names, table names, component names) with grep/glob to find the files actually involved. Open the 2–5 most relevant and skim them.
5. Data layer: schema files, migrations, ORM models, RLS policies, edge functions — only if the task touches data.
6. Tests and tooling: test directories, test runner, lint/typecheck scripts — these become the Verification commands.
7. `git status` and `git log --oneline -10` if it's a repo — uncommitted WIP is something the spec must protect. If it isn't a repo, note that there's no rollback net; the spec must then require a list of touched files in place of a `git diff`.
8. External services: which MCP servers, APIs, SDKs (e.g. Supabase, Vercel, Anthropic SDK) the code depends on, from imports and config.
9. Live state: if the task touches data or deployment and the Supabase or Vercel connector is available, read `references/live-recon.md` and follow it — table inventory and security/performance advisors for Supabase; project settings and env var *names* for Vercel. Strictly read-only; never a write, never a secret value.
10. Best-practice sources: for database, deployment, caching or function work, load the matching best-practice skill listed in `references/live-recon.md` (Part 2) and pull the rules that bear on this task, so recommendations rest on vetted guidance rather than general knowledge.

Record what you found as **verified facts with paths**. Anything you inferred without confirming is an **assumption** and must be labeled as one. Never put a file path, function name, table or endpoint in the spec that you didn't see — an invented path sends the executing agent on a wild goose chase, which is worse than no path.

Recon stays free and side-effect-free: no installs, builds, dev servers or paid API calls. If a fact can only be learned by spending money (e.g. a baseline eval against a paid model), make it an Execution step gated on the user's approval with an estimated cost. Consulting another skill to check a fact (an API reference, a framework guide) is fine and doesn't count against the budget.

If there is no codebase (empty folder, greenfield), say so and ground the spec in the stated stack and the user's CLAUDE.md instead.

### 3. Validate the problem

Before specifying an implementation, distinguish between:

1. The user's desired outcome.
2. The user's proposed solution.
3. The verified underlying problem.
4. The assumptions connecting the solution to the problem.

Determine whether existing evidence supports the proposed solution.

Consider whether the outcome can be achieved through:

* Existing functionality
* Configuration changes
* Removing unnecessary code
* Correcting an underlying defect
* A simpler architectural approach

If the root cause is unknown, specify the investigation required to establish it before committing to a solution.

Do not introduce architectural complexity without evidence that the simpler approach is insufficient.

Preserve explicit user requirements and surface disagreements for the user to resolve.

Record the result in the spec's **Problem validation** section.

### Simplicity and complexity

Prefer the smallest implementation that fully satisfies the acceptance criteria and existing project conventions.

Before introducing any new dependency, abstraction, service, database table, background job or infrastructure component, establish:

* Why existing functionality is insufficient.
* What measurable problem the addition solves.
* What maintenance burden it introduces.
* Whether a simpler implementation would suffice.

Avoid speculative extensibility.

Do not design for hypothetical requirements unless the user has explicitly identified them.

Consider whether removing code would solve the problem.

### 4. Select concepts

Read `references/concepts.md` and pick the **3–8 concepts that actually govern this task** — the ones where getting it wrong would break something. Each chosen concept must be tied to a concrete point in this codebase (e.g. "Row Level Security — `projects` table is read from the client in `src/lib/db.ts`, so the new column must be covered by the existing policy"). A concept with no anchor in the code is decoration; leave it out. Do not list concepts to look thorough.

### 5. Write the spec

Use this exact structure. Write it as instructions to the executing agent (imperative voice), not as a description of the user's wish.

```markdown
## Engineered Prompt

> **Original:** "<the user's raw prompt, verbatim>"
> **Task type:** <type> · **Primary verb:** <Verb> (→ <Verb> → <Verb> if chained)

### 1. Objective
<One or two sentences: the business/technical outcome, starting with the primary verb. State what changes for the user or system, not just what code changes.>

### Problem validation
- **Desired outcome:** <what the user wants to be true afterward>
- **Proposed solution:** <the solution the user named, or "none stated">
- **Verified problem:** <what recon showed is actually wrong, with paths — or "unknown: established by Execution steps N–M">
- **Assumptions linking them:** <what must be true for the proposed solution to fix the verified problem, each marked verified or unverified>
- **Simpler routes considered:** <existing functionality, configuration, removing code, fixing a defect, a simpler design — which one the spec uses, and why the others fall short>
- **Disagreement:** <where the evidence doesn't support the proposed solution; it also goes in Open Questions. Omit if none.>
<If the problem is unknown, Execution starts with the investigation, and every change step after it names the finding it depends on, so the user can stop before any change if the finding points elsewhere.>

### 2. Context
- **Stack:** <framework, language, key libs with versions from the manifest>
- **Relevant files:**
  - `path/to/file.ts` — <what it does and why it matters here>
- **Data flow:** <trace the path the relevant data takes today: UI → handler → service → DB/API, using real names>
- **Dependencies / services:** <APIs, MCP servers, DB, env vars by name only>
- **Live state:** <what the connected services showed — tables involved, advisor findings with remediation links, deployed settings, env var coverage — or "not checked: <reason>". Omit if the task touches no live service.>
- **Adjacent findings (report, don't fix):** <live or code issues outside scope. Omit if none.>
- **Prior decisions:** <conventions from CLAUDE.md, patterns already used in the code that the change should follow>
- **Assumptions (unverified):** <anything inferred, so the agent checks before relying on it>

### 3. Constraints
- **Must not change:** <public APIs, schemas, UI copy/layout outside scope, files with uncommitted WIP>
- **Scope boundary:** <exactly which surfaces are in scope; everything else is reported, not fixed>
- **Limitations:** <runtime, rate limits, cost, backward compatibility, no new dependencies unless justified>

### 4. Architecture
- **<Concept>** — <how it applies at a specific point in this codebase>
- ...(3–8 entries)
- **Placement:** <where new code lives and why, matching existing module boundaries>

### Decision Record: <the decision, in a few words>
<Only when the task forces a hard-to-reverse choice — see "When to write a Decision Record" below. One record per decision; omit the section entirely otherwise.>
- **Decision needed:** <one sentence: what must be chosen and why it can't be deferred>
- **Options:**
  - **A. <name>**
    - + <advantage, tied to this project>
    - − <cost or risk, tied to this project>
    - **Reversibility:** <Easy / Moderate / Hard> — <what undoing it would take: a code change, a data migration, re-issuing tokens, re-architecting tenants…>
  - **B. <name>** — same shape
  - **C. <name>** — optional; two real options beat three padded ones
- **Recommendation:** <option> — <why, citing codebase facts, live state, and any best-practice rule by source>
- **What would make this wrong:** <the conditions or future facts under which a different option wins — scale thresholds, product changes, compliance needs — so the user can check them>

### 5. Execution
1. **<Verb>** <specific step on specific files>
2. **<Verb>** ...
<Ordered, each step small enough to verify. Investigation steps (Reproduce, Trace, Isolate) come before change steps. Mark steps that can run in parallel.>

### 6. Verification
- <Exact command(s): typecheck, lint, test, build — taken from the project's scripts>
- <Tests to add: unit / integration / E2E, naming the behavior each proves>
- <Manual or browser check: the route, the action, the expected observable result>
- <Regression check: what existing behavior must be re-confirmed>

### 7. Acceptance Criteria
- [ ] <Binary, observable condition — someone could check it without asking you>
- [ ] ...
- [ ] No changes outside the scope boundary; `git diff` (or, outside a repo, the reported list of touched files) shows only the files named in Execution, or explains any extra.

### Open Questions
<Only real ambiguities that change the implementation. Each with the default you'd take if not answered, and marked **[blocking]** or **[default ok]**. Omit the section if none.>
```

#### When to write a Decision Record

Write one when the task requires choosing between approaches that are expensive to undo once real data, users or integrations depend on them:
- **Data model** — table boundaries, primary key type (serial vs UUID), relations, denormalization, soft vs hard delete.
- **Tenancy** — shared tables with a tenant column vs schema-per-tenant vs database-per-tenant; how RLS scopes tenants.
- **Auth** — identity provider, session strategy, roles model (RBAC vs per-resource permissions), where authorization is enforced.
- **AI model** — provider and model choice, structured-output strategy, whether to fine-tune or use RAG, where evals gate changes.
- **Infrastructure** — database, queue, cache store, hosting/runtime, sync vs async processing, a public API contract.

Don't write one for choices that are cheap to change later (a component's internal structure, a helper's name, a CSS approach) — a Decision Record there is ceremony, and it dilutes the ones that matter. Write separate records for decisions the user could answer differently from each other (e.g. "how a shop is modelled" and "what staff may do"); merge them only when choosing one option forces the other. If a task surfaces more than three hard decisions, it's too large for one spec: say so in Open Questions and propose how to split it.

The Execution steps implement the recommended option. If the recommendation's reversibility is **Hard**, or it would change data, schema or auth, add a **[blocking]** Open Question asking the user to confirm the option before any step runs.

Guidance on quality:
- **Specific beats long.** A 40-line spec with real paths outperforms a 150-line spec of generic best practices. Cut any line that would be equally true for any codebase.
- **Acceptance criteria are binary.** "Page feels faster" is not a criterion; "LCP on `/dashboard` < 2.0s in a production build" is. If a number isn't knowable yet, make measuring it an Execution step and the criterion "improved vs. the baseline recorded in step N".
- **Verification is evidence, not vibes.** Prefer commands that exit non-zero on failure and checks with a visible expected result.
- **Preserve the user's intent.** Engineering the prompt must not change what they asked for. If the codebase suggests their request is the wrong fix, say so in Open Questions instead of silently redirecting the spec.
- **Respect the project's scope rules.** If a good implementation needs something the user's CLAUDE.md treats as out of bounds by default — restructuring an existing module, a new dependency, touching UI outside the named surface — put it in Open Questions as **[blocking]** rather than writing it into Execution.
- **The repo's own rules win over this skill's defaults.** If the project's CLAUDE.md, AGENTS.md or ownership docs say who may author migrations, where specs or handoffs go, how changes reach production, or which screens need explicit naming, shape Execution and Open Questions around those rules rather than the defaults here.
- **Blocking vs default.** Mark a question **[blocking]** when the default would spend money, change data or schema, change product behavior the user would notice (pricing, scoring, copy), or break a scope rule. Everything else is **[default ok]**: the executing agent proceeds on the stated default and reports it.

### 6. Hand off

After presenting the spec, stop and ask one question: run it as written, or adjust it. Don't start implementing until the user confirms — the point of the spec is that they can catch a wrong assumption before any code changes.

In learn mode, follow `references/learn-mode.md` for the hand-off and for execution: the spec carries plain-language notes, each step ends with a change note, and the spec can be opened in the optional lavish view.

Exception: if the user's invocation already said to run it (e.g. "engineer this and do it", "/deslopify --run ..."), present the spec and then execute it immediately, treating the spec as the task. Even then, stop at any **[blocking]** question until it's answered.

If the user asks to save it, write it where the repo's CLAUDE.md says specs go; if it says nothing, use `.claude/specs/<short-kebab-name>.md`.

## Reference files

- `references/verbs.md` — the 30 action verbs, what each commits the agent to, and common chains by task type. Read during step 1.
- `references/concepts.md` — the 100 engineering concepts grouped by domain, each with the signal that makes it relevant. Read during step 4.
- `references/live-recon.md` — read-only checks against Supabase and Vercel, the safety rules for them, and which best-practice skill to consult by area. Read during step 2 when the task touches data or deployment.
- `references/learn-mode.md` — the teaching layer: plain-language notes in the spec, a change note after each step, and the optional lavish browser view with its safety settings. Read when `--learn` is on or the user asks for explanations as the work happens.
- `profiles/` — per-repo profiles, local to this machine and never published. Read the matching one during step 2.
