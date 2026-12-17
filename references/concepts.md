# Engineering Concepts

Pick the 3–8 that govern the task. Each entry gives a one-line meaning and the **signal** in the prompt or code that makes it relevant. If you can't point to the signal in this codebase, skip the concept.

## Contents
1. Architecture & design (1–10)
2. Programming fundamentals (11–20)
3. Frontend (21–30)
4. APIs & integration (31–40)
5. Data & databases (41–50)
6. Security & access (51–60)
7. AI & agents (61–80)
8. Performance & scale (81–90)
9. Quality & delivery (91–100)

---

## 1. Architecture & design
| # | Concept | Meaning | Relevant when |
|---|---|---|---|
| 1 | System Architecture | How components, services and data stores fit together. | Change spans more than one layer or service. |
| 2 | Separation of Concerns | Each module handles one responsibility. | UI, data fetching and business logic are mixed in one file. |
| 3 | Modularity | System built from independent, replaceable units. | Adding a feature that should be removable or swappable. |
| 4 | Abstraction | Hide complexity behind a simpler interface. | Same low-level calls (SDK, fetch, SQL) repeated in several places. |
| 5 | Encapsulation | Keep internals private; expose a narrow surface. | Other modules reach into a component's internal state. |
| 6 | Coupling | Degree modules depend on each other. | A small change forces edits in many files. |
| 7 | Cohesion | How related a module's contents are. | A "utils" or "helpers" file growing unrelated functions. |
| 8 | Monolithic Architecture | One deployable unit. | Single Next.js/Rails app; argue against splitting prematurely. |
| 9 | Microservices | Independently deployed services. | Separate services/edge functions already exist or are proposed. |
| 10 | Event Driven Architecture | Components react to emitted events. | Webhooks, queues, realtime subscriptions, DB triggers. |

## 2. Programming fundamentals
| # | Concept | Meaning | Relevant when |
|---|---|---|---|
| 11 | Data Types | The kind of value (string, number, date…). | Money, dates, IDs, or numeric strings are involved. |
| 12 | Data Structures | How data is organized (map, list, tree). | Lookups inside loops, nested arrays, O(n²) patterns. |
| 13 | Algorithms | Step-by-step procedures and their cost. | Sorting, matching, scoring, search over large sets. |
| 14 | Control Flow | Order statements execute; branches, early returns. | Deeply nested conditionals; missed edge cases. |
| 15 | Scope | Where a variable is visible. | Closures in loops, stale values in hooks. |
| 16 | Asynchronous Programming | Non-blocking operations via promises/async. | `await` in loops, unhandled promises, waterfalls. |
| 17 | Concurrency | Multiple operations in progress at once. | Parallel requests, background jobs, multiple tabs/users. |
| 18 | Race Conditions | Outcome depends on timing. | Double-submit, out-of-order responses, read-then-write. |
| 19 | Immutability | Data isn't modified in place. | React state mutations, shared config objects. |
| 20 | Type Safety | Compiler catches type errors. | TypeScript `any`, untyped API responses, Zod schemas. |

## 3. Frontend
| # | Concept | Meaning | Relevant when |
|---|---|---|---|
| 21 | Component Based Architecture | UI built from reusable components. | New UI, or duplicated JSX across pages. |
| 22 | State Management | Where UI state lives and how it updates. | Prop drilling, state duplicated in several components, context/store. |
| 23 | Rendering | How UI turns into pixels; re-render cost. | Slow interactions, unnecessary re-renders. |
| 24 | Server Side Rendering (SSR) | HTML built on the server per request. | Next.js server components, SEO, auth-gated pages. |
| 25 | Client Side Rendering (CSR) | HTML built in the browser. | `"use client"`, SPAs, highly interactive widgets. |
| 26 | Document Object Model (DOM) | Browser's tree of page elements. | Direct DOM access, layout thrash, refs. |
| 27 | Hydration | Client attaches interactivity to server HTML. | Hydration mismatch warnings; Date/random in render. |
| 28 | Design Systems | Shared tokens and components for consistent UI. | Tailwind theme, shared component library, brand rules. |
| 29 | Responsive Design | Layout adapts to screen size. | Mobile complaints, new layouts. |
| 30 | Optimistic UI | Show the result before the server confirms. | Likes, toggles, list edits that feel laggy. |

## 4. APIs & integration
| # | Concept | Meaning | Relevant when |
|---|---|---|---|
| 31 | Application Programming Interface (API) | Contract for how software talks to software. | Any route, SDK, or third-party call. |
| 32 | Representational State Transfer (REST) | Resource-oriented HTTP API style. | Designing or changing `/api/*` routes. |
| 33 | Endpoints | Specific URLs an API exposes. | Adding/modifying a route handler. |
| 34 | HTTP Methods | GET/POST/PUT/PATCH/DELETE semantics. | Mutations done via GET, wrong method for the action. |
| 35 | Payloads | Request/response bodies. | Shape changes, oversized responses, validation. |
| 36 | Middleware | Code that runs before handlers. | Auth checks, redirects, logging, `middleware.ts`/`proxy.ts`. |
| 37 | Webhooks | Server-to-server event callbacks. | Stripe, Supabase, GitHub, booking platforms calling in. |
| 38 | Idempotency | Repeating a request has the same effect as once. | Webhooks, payments, retries, form double-submit. |
| 39 | Rate Limiting | Caps on request frequency. | Public endpoints, LLM calls, third-party quotas. |
| 40 | Message Queues | Durable buffer for async work. | Long jobs, retries, fan-out processing. |

## 5. Data & databases
| # | Concept | Meaning | Relevant when |
|---|---|---|---|
| 41 | Relational Databases | Tables with relations (Postgres). | Any Supabase/Postgres work. |
| 42 | Database Schema | Tables, columns, types, constraints. | Adding/changing fields. |
| 43 | Primary and Foreign Keys | Unique row IDs and references between tables. | New relations, orphaned rows, joins. |
| 44 | Database Normalization | Remove redundant data across tables. | Same value stored in multiple places; reconciliation bugs. |
| 45 | Database Indexing | Structures that speed up lookups. | Slow queries, filters/sorts on large tables. |
| 46 | Database Migrations | Versioned, replayable schema changes. | Any schema change — never edit prod by hand. |
| 47 | Database Transactions | Group operations to succeed or fail together. | Multi-step writes (create order + line items). |
| 48 | ACID | Atomicity, Consistency, Isolation, Durability. | Financial data, inventory, booking conflicts. |
| 49 | Object Relational Mapping (ORM) | Code objects mapped to tables. | Prisma/Drizzle/Supabase client query building. |
| 50 | Multi Tenancy | One system serving many isolated customers. | `org_id`/`tenant_id` columns; B2B SaaS data. |

## 6. Security & access
| # | Concept | Meaning | Relevant when |
|---|---|---|---|
| 51 | Authentication | Proving who the user is. | Login, sessions, sign-up flows. |
| 52 | Authorization | Deciding what the user may do. | Any data access by a logged-in user. |
| 53 | Role Based Access Control (RBAC) | Permissions assigned by role. | Admin vs member vs viewer features. |
| 54 | Row Level Security (RLS) | DB enforces per-row access. | Supabase tables read from the client. |
| 55 | OAuth 2.0 | Delegated authorization via third-party. | Google/GitHub login, connecting external accounts. |
| 56 | JSON Web Tokens (JWT) | Signed tokens carrying claims. | Supabase auth, API auth headers, claims checks. |
| 57 | Encryption | Making data unreadable without a key. | Secrets, PII, files at rest/in transit. |
| 58 | Input Validation | Reject malformed input at the boundary. | Forms, route handlers, LLM tool arguments. |
| 59 | Principle of Least Privilege | Grant only the access needed. | Service-role keys, API tokens, agent tool permissions. |
| 60 | Audit Logging | Record who did what, when. | Compliance, financial changes, admin actions. |

## 7. AI & agents
| # | Concept | Meaning | Relevant when |
|---|---|---|---|
| 61 | Large Language Models (LLMs) | Models that generate text from prompts. | Any model call in the code. |
| 62 | Tokens and Context Windows | Units of text and the model's input limit. | Large documents, long chats, cost concerns. |
| 63 | Embeddings | Vectors representing meaning. | Similarity, dedup, search over text. |
| 64 | Vector Databases | Stores optimized for vector similarity. | pgvector, Pinecone, semantic retrieval. |
| 65 | Semantic Search | Search by meaning, not keywords. | "Find related…" features. |
| 66 | Retrieval Augmented Generation (RAG) | Fetch relevant context, then generate. | Answers grounded in docs/codes/regulations. |
| 67 | Chunking | Splitting documents for retrieval. | Long PDFs, code books, plan sets. |
| 68 | Tool Calling | Model invokes defined functions. | Agents that act (query DB, call APIs). |
| 69 | Structured Outputs | Model returns schema-conforming JSON. | Any LLM output parsed by code. |
| 70 | Agent Orchestration | Coordinating multiple agents/steps. | Multi-agent pipelines, planner/worker setups. |
| 71 | Context Engineering | Deciding what goes into the model's context. | Poor answers despite a good model; prompt bloat. |
| 72 | Model Context Protocol (MCP) | Standard for connecting tools/data to models. | MCP servers in config; tool integrations. |
| 73 | Agentic Workflows | Model loops: plan, act, observe. | Autonomous multi-step tasks. |
| 74 | Task Decomposition | Break a big task into small steps. | One giant prompt doing many jobs. |
| 75 | Agent Memory | Persisting info across agent turns/sessions. | Agents that forget prior work or user prefs. |
| 76 | Guardrails | Checks that constrain model behavior. | Unsafe outputs, off-scope answers, invented values. |
| 77 | Human in the Loop (HITL) | Human approves or corrects key steps. | High-stakes decisions; ambiguous results. |
| 78 | AI Evaluations (Evals) | Test sets that score model behavior. | Any prompt/model change — measure before and after. |
| 79 | Hallucinations | Confident but false model output. | Citations, numbers, code references from a model. |
| 80 | Model Routing | Choosing a model per task by cost/quality. | Mixed simple/complex calls; cost pressure. |

## 8. Performance & scale
| # | Concept | Meaning | Relevant when |
|---|---|---|---|
| 81 | Latency | Time for one operation. | "Slow", spinners, time-to-first-byte. |
| 82 | Throughput | Operations per unit time. | Batch jobs, many concurrent users. |
| 83 | Caching | Store results to avoid recomputing. | Repeated identical reads or LLM calls. |
| 84 | Lazy Loading | Load only when needed. | Heavy components, images, large bundles. |
| 85 | Pagination | Return data in pages. | Lists that load all rows. |
| 86 | Horizontal Scaling | Add more machines. | Stateless services under load. |
| 87 | Vertical Scaling | Bigger machine. | DB CPU/memory limits. |
| 88 | Load Balancing | Distribute traffic across instances. | Multiple servers/regions. |
| 89 | Content Delivery Network (CDN) | Serve assets from the edge. | Static assets, images, cache headers. |
| 90 | Observability | Logs, metrics, traces to understand the system. | "I don't know why it fails in prod." |

## 9. Quality & delivery
| # | Concept | Meaning | Relevant when |
|---|---|---|---|
| 91 | Technical Debt | Shortcuts that cost later. | Workarounds, TODOs, duplicated hacks. |
| 92 | Refactoring | Restructure without changing behavior. | Cleanup tasks — demands tests first. |
| 93 | Regression | Previously working behavior breaks. | Any change to shared code. |
| 94 | Unit Testing | Test one function/component in isolation. | Pure logic, parsers, calculators. |
| 95 | Integration Testing | Test components working together. | API + DB, service + SDK. |
| 96 | End to End Testing (E2E) | Test full user flows in a browser. | Critical paths: sign-up, checkout, upload. |
| 97 | CI/CD | Automated test and deploy pipeline. | GitHub Actions, Vercel previews. |
| 98 | Version Control | Tracked history of changes. | Uncommitted WIP to protect; branch strategy. |
| 99 | Rollback | Revert to a previous working state. | Risky deploys, migrations — plan the undo. |
| 100 | Acceptance Criteria | Conditions that define "done". | Always — section 7 of every spec. |
