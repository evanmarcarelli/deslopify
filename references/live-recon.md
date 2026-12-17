# Live Recon and Best-Practice Sources

Files show what the code *says*; live services show what production *is*. Missing indexes, tables without RLS, and env vars that exist in one environment but not another are invisible in the repo and are exactly what breaks programs in production. This file covers two things: reading live state safely, and grounding recommendations in vetted best-practice skills instead of general knowledge.

## Part 1 — Live services (read-only)

### When to check
- **Supabase:** the task touches data — tables, schema, queries, auth, RLS, storage, edge functions — or the Decision Record involves the data model, tenancy or auth.
- **Vercel:** the task touches deployment, caching, serverless/edge functions, environment variables, domains or build settings.

Skip a service the task doesn't touch; checking it adds time and noise without changing the spec.

### The safety rules
Recon is observation only. These rules exist because a spec-writing step that mutates production, or leaks a secret into a chat transcript, does more damage than the bad prompt it was fixing.
- **Never call a tool that writes, deploys, migrates, creates, deletes, pauses, merges, resets, rolls back or changes settings** — on any service, for any reason, during recon. If a fix needs one, it becomes an Execution step for the user to approve.
- **Never read or print secret values.** Env vars are reported by *name, target environment and type* only. Don't pass any `decrypt` option. Some tools return plain-text values for non-sensitive vars anyway — drop the value field; copy only the key.
- **Never read user data rows.** Table structure and advisor findings are in scope; the contents of tables are not.
- **Don't guess which project.** Identify it from the repo (below). If it can't be matched with confidence, don't pick one: record "live state not checked — project ambiguous" under Assumptions and add a **[default ok]** Open Question naming the candidates.
- **If a connector isn't connected or needs auth, skip it.** Note "live state not checked: <service> not connected" in Context and continue. Don't block the spec on it, and don't ask the user for tokens.
- **If the connector works but can't see the repo's project** (the repo names its project, it's missing from the project list, and a direct `get_project` on that id is denied), the connector is signed into a different account or org. Don't fall back to a similarly named project — that would ground the spec in the wrong database. Note "live state not checked: connector has no access to <project>" in Context, and add an Adjacent finding telling the user to reconnect the connector with the account that owns the project.

### Supabase
**Identify the project:** `supabase/config.toml` (`project_id`), a project ref in `.env.example` (e.g. `https://<ref>.supabase.co`), or a single match from the Supabase MCP's project list by name.

**Allowed calls:**
| Purpose | Tool (Supabase MCP) | Notes |
|---|---|---|
| Find the project | `list_projects`, `get_project` | Only to resolve the ref. |
| Table inventory | `list_tables` | `schemas: ["public"]` by default; `verbose: true` only for tables the task touches, to see columns, PKs and FKs. |
| Security checks | `get_advisors` with `type: "security"` | Or `get_issues` if that's the available replacement. |
| Performance checks | `get_advisors` with `type: "performance"` | Same. |

**What to carry into the spec:**
- **Context → Live state:** the tables involved (with PK/FK shape), and any advisor findings on those tables — keep the remediation link for each.
- **Constraints:** security findings on in-scope tables (e.g. RLS disabled, mutable `search_path` on a function the change touches) become must-fix or must-not-worsen items.
- **Architecture / Decision Record:** performance findings (unindexed foreign keys, unused or duplicate indexes) inform the recommendation.
- Findings on tables **outside** the task's scope go in a one-line "Adjacent findings (report, don't fix)" note — they're useful to the user but must not expand the scope.
- **Drift:** if migrations in the repo don't match the live tables (a column exists live but in no migration, or vice versa), call it out under Assumptions; it changes how any migration must be written.

### Vercel
**Identify the project:** `.vercel/project.json` (`projectId`, `orgId`). Otherwise match by the repo's `package.json` name; if no confident match, treat as ambiguous (rule above).

**Allowed calls:**
| Purpose | Tool (Vercel MCP) | Notes |
|---|---|---|
| Project settings | `get_project` | Framework, Node version, build/output settings, regions, function config. |
| Env var names | `filter_project_envs` | No `decrypt`. Report `key` + `target` + `type` only. |

**What to carry into the spec:**
- **Context → Live state:** framework and Node version as deployed (flag a mismatch with `package.json` `engines` or local tooling), regions, function settings relevant to the task.
- **Env var coverage:** which vars the code reads (`process.env.X`) versus which exist in production / preview / development. A var the code needs but that's missing in an environment is a likely bug and belongs in Constraints or Execution.

## Part 2 — Best-practice skills

The concept list in `concepts.md` says *what* matters; it doesn't say *what good looks like*. When the task or a Decision Record falls into one of these areas, load the matching skill (if it's installed in this session — it may appear with a plugin prefix such as `supabase:`) and read the sections relevant to the task.

| Area | Skill to consult |
|---|---|
| Postgres: schema design, column types, keys, indexes, RLS policies, query patterns, migrations | `supabase-postgres-best-practices` |
| Supabase-specific: auth, RLS with Supabase Auth, edge functions, storage, client/SSR setup | `supabase` |
| Deployment, previews, promotion, rollback, CI | Vercel `deployments-cicd` |
| Caching: CDN, ISR, revalidation, runtime cache | Vercel `cdn-caching`, `runtime-cache` |
| Serverless / edge functions: runtime, limits, timeouts, streaming | Vercel `vercel-functions` |
| AI model choice, token cost, prompt caching, batching, structured output (Claude/Anthropic) | `claude-api` |
| AI features on Vercel: AI SDK, provider routing, model fallbacks | Vercel `ai-sdk`, `ai-gateway` |

How to use them:
- **Cite the rule.** When a recommendation, constraint or Architecture entry rests on a skill's guidance, name the source inline: "*(supabase-postgres-best-practices: index foreign keys used in RLS policies)*". This lets the user tell vetted guidance from opinion.
- **Apply, don't paste.** Pull only the rules that bear on this task and tie each to a file, table or setting in this project. A list of generic rules fails the same "specific beats long" test as everything else in the spec.
- **If the skill isn't available**, fall back to your own knowledge and label the point "(general practice — no vetted source loaded)".
- Reading these skills doesn't count against the recon budget.
