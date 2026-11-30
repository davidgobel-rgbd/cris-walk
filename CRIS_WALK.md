# The Cris Walk — Branching Propagation Analysis (David Gobel, April 2026)

Drop this protocol directly into your coding or review agent (`CLAUDE.md`, `.cursorrules`, or a direct review prompt)—ideally using a **different model** from the one that wrote the code.

```text
# The Cris Walk — Branching Propagation Analysis (David Gobel, April 2026)
# Canonical reference: https://github.com/davidgobel-rgbd/cris-walk
# DOI: https://doi.org/10.5281/zenodo.24667346

Execute David Gobel's Cris Walk protocol on [CHANGE / FEATURE / PLAN]:
- Maximum depth: [3–8] levels (3 for routine changes; up to 8 for load-bearing architecture, security, or recovery paths)
- Radius of examination: [TIGHT / MEDIUM / WIDE]
  * TIGHT: modified function, direct callers, unit tests
  * MEDIUM: adjacent modules, client/server contracts, stored state, UI assumptions
  * WIDE: OS/hardware state, Keychain/security boundaries, concurrent processes, recovery paths, and human-facing claims

Governing Question:
"If this is true, what else must now be true—and where can that truth become false, stale, misinterpreted, or dangerous?"

Rules:
1. Anchor the starting truth: establish the authoritative starting evidence and state what load-bearing truths must remain intact.
2. Fan out with hard pruning: within the specified radius of examination, trace breadth and depth across affected consumers, dependencies, stored/derived states, and human-facing claims (partial completion, retries, concurrency, stale state, capacity limits, ownership/security boundaries, and recovery). Only deepen a branch when the current hop is proven and crosses a trust, state, or recovery boundary; terminate any branch immediately once it resolves cleanly or lacks evidence.
3. Evidence-only branching:
   - For a Code Cris Walk: demonstrate every material branch against actual code, tests, logs, or reproducible behavior. Do not invent hypothetical edge cases ungrounded in the codebase.
   - For a Plan Cris Walk: convert every unverified assumption into a mandatory preflight verification gate before execution.
4. Stopping discipline: execute in three passes (load-bearing findings -> hostile review -> direct-file verification) and stop unless new code, failed tests, or contradictory runtime evidence appears.

Output format (for each broken propagation branch, report):
- Where propagation breaks (exact file/line or mechanism)
- The resulting harm or false confidence
- The earliest effective intervention
```
