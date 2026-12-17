# Action Verbs

The verb tells the executing agent what kind of work it is authorized to do. Choosing it precisely is half the spec: *Diagnose* stops at a root cause; *Fix* changes code. Pick the narrowest verb that delivers the user's outcome.

| Verb | What it asks the agent to do | Changes code? |
|---|---|---|
| **Audit** | Systematically examine something for problems. | No — produces findings |
| **Inspect** | Examine the current implementation. | No |
| **Trace** | Follow the execution or movement of data through the system. | No |
| **Diagnose** | Determine the underlying cause of a problem. | No |
| **Isolate** | Narrow a problem down to its specific origin. | No (may add temporary logging) |
| **Profile** | Measure computing performance and resource consumption. | No |
| **Benchmark** | Establish measurable performance results for comparison. | No (may add a bench script) |
| **Reproduce** | Reliably recreate a reported problem. | Adds a failing test or repro script |
| **Verify** | Establish through evidence that something works as intended. | No (may add tests) |
| **Refactor** | Improve internal code structure while preserving behavior. | Yes — behavior must not change |
| **Decouple** | Reduce dependencies between components. | Yes |
| **Consolidate** | Combine unnecessarily duplicated functionality. | Yes |
| **Abstract** | Create a reusable interface around underlying complexity. | Yes |
| **Encapsulate** | Restrict direct access to implementation details. | Yes |
| **Centralize** | Establish a common location for shared functionality. | Yes |
| **Normalize** | Bring information into a consistent, structured representation. | Yes (data or code) |
| **Validate** | Check whether information satisfies defined requirements. | Yes — adds checks |
| **Sanitize** | Transform potentially problematic input for a specific context. | Yes |
| **Enforce** | Make a requirement mandatory through implementation. | Yes |
| **Instrument** | Add mechanisms for measuring system behavior. | Yes — logging/metrics/tracing |
| **Persist** | Save information beyond the current execution or session. | Yes |
| **Reconcile** | Identify and resolve discrepancies between sources of information. | Yes |
| **Orchestrate** | Coordinate multiple operations to accomplish an objective. | Yes |
| **Parallelize** | Execute independent operations simultaneously where appropriate. | Yes |
| **Serialize** | Convert information into a format suitable for storage or transmission. | Yes |
| **Deprecate** | Gradually retire existing functionality. | Yes — marks, doesn't delete |
| **Migrate** | Move information or functionality to a new structure. | Yes |
| **Scaffold** | Create the initial structure of a system or feature. | Yes — new files |
| **Derive** | Calculate information from existing information. | Yes |
| **Invalidate** | Mark previously valid information as outdated or unusable. | Yes — caches/tokens/records |

## Common chains by task type

Loose prompts usually hide a chain. Name it in the spec header and order the Execution steps to match.

| Task type | Typical loose prompt | Chain |
|---|---|---|
| Bug | "X is broken" / "fix the login thing" | Reproduce → Isolate → Diagnose → (fix) → Verify |
| Performance | "make it faster" | Benchmark → Profile → Isolate → Refactor/Parallelize → Benchmark |
| Cleanup | "this code is a mess" | Audit → Consolidate/Decouple → Refactor → Verify |
| New feature | "add X" | Inspect → Scaffold → (implement) → Validate → Verify |
| Data integrity | "numbers don't match" | Trace → Reconcile → Normalize → Enforce → Verify |
| Security | "lock this down" | Audit → Enforce/Validate/Sanitize → Verify |
| AI / agent | "make the AI better" | Inspect → Instrument (evals) → Benchmark → (change) → Benchmark |
| Schema change | "add a field for X" | Inspect → Migrate → Validate → Verify |
| Observability | "I can't tell what's happening" | Trace → Instrument → Verify |
| Investigation only | "why does X happen?" | Trace → Isolate → Diagnose (stop — report, don't fix) |

For a single task type, the primary verb is the one that names the main work (e.g. **Scaffold** for a new feature, **Diagnose** for an investigation); the chain's earlier verbs are just the steps that lead there. For a bug, the primary verb is **Diagnose** while the cause is unknown (the fix is then a later step chosen by the diagnosis), and the change verb (e.g. **Refactor**, **Validate**, **Reconcile**) once recon has already pinned the cause. For performance, the primary verb is **Profile** while the bottleneck is unmeasured: the chain still opens with a Benchmark baseline, but the main work is finding where the time goes, and the change (cache, query, bundle, concurrency) is a later step chosen by what profiling shows. Once a measurement already in hand points at the bottleneck, lead with the change verb instead (e.g. **Refactor**, **Parallelize**, **Invalidate**, **Consolidate**). A solution named in the prompt ("add a cache") doesn't count as a measured bottleneck.

When a prompt spans two task types (e.g. "slow *and* gives weird scores" = Performance + AI), merge the chains into one: all measurement and investigation verbs first, then the change verbs, then a single closing Benchmark/Verify. The primary verb is the first one that produces evidence.

"Fix", "build", "implement" and "update" aren't in the table on purpose: they're fine inside an Execution step, but the Objective should lead with the verb that states the real nature of the work.
