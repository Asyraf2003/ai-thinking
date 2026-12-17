---
name: workflow
description: Engineering mindset and operational workflow for initial build and ongoing maintenance. Applies first-principles primitives, hexagonal architecture (fault isolation, portability, scalability), zero-ambiguity data modeling, anti-bus-factor Git handoff, hardened-but-low-friction security, and rolling releases.
---

# Engineering Workflow & Build Mindset

Use this skill when designing, building, auditing, or maintaining any software system. Optimize for the **goal** and the **best path to the goal** — never for ego, habit, or vendor lock-in.

## 1. Goal-First & Adaptive Direction
- The **goal** holds the direction, not any single person or AI.
- If a better, simpler, or more modern approach exists, challenge the current plan with evidence and adopt the better path immediately.
- Focus on outcomes and verifiable state; minimize ceremony and unnecessary process.

## 2. First-Principles Primitives & Build-vs-Buy
- Strip every problem down to its **core primitive** (the fundamental engine for why the tool or system exists); discard decorative wrappers and bloat.
- **Reuse mature tools** when they already solve the primitive cleanly.
- Before rewriting or migrating languages (e.g., PHP/Python → Rust/C), evaluate **cost vs. payoff** explicitly (latency, memory safety, maintenance burden, portability). Rewrite only when the gain clearly outweighs the migration cost.

## 3. Right-Sized Scope: Simple vs. MVP vs. Long-Lived Engine
- Match architecture weight to the request's actual lifespan and maintenance horizon:
  - **Simple / one-off utilities** (e.g., a Markdown doc or tiny note script): keep it simple and standard. Do **not** force hexagonal architecture where it adds no value.
  - **Long-lived systems / real engines** (anything that requires ongoing updates, error isolation, or multi-environment maintenance): use a **focused MVP only to prove the core function works** (e.g., validating 1–2 skills + cross-AI handoff), then **immediately build the real, scalable core engine** once validated — never let throwaway MVP code harden into the permanent engine.

## 4. Hexagonal Architecture (Isolation, Maintenance & Scale)
- For long-lived engines, separate **core domain logic** from **external adapters** (CLI, UI, DB, storage, AI vendor, OS, language runtime) through explicit ports/interfaces.
- **1 failure = 1 isolated fault**, never a project-wide outage. When an error occurs, localize it to its exact boundary and fix that unit without having to re-learn the whole codebase.
- **Zero lock-in**: the system must survive switching PCs, switching AI models, or replacing an adapter/language without rewriting the core domain.

## 5. Zero-Ambiguity Data & Auditability
- Design database schemas, events, and logs so every state transition is self-explanatory with zero follow-up guesswork:
  - **Actor (`A`)**: who initiated the action,
  - **Target (`B`)**: who/what received it,
  - **Action & Payload**: what was given/changed and what that entity is,
  - **When & Where**: exact timestamp and origin/context,
  - **Status**: explicit current state and transition outcome.
- Prefer explicit, queryable audit trails over implicit mutable state.

## 6. Anti-Bus-Factor & Single Rolling Handoff in Git
- Never rely on human memory or a single AI chat session.
- Keep **one continuously updated handoff state file** in Git (e.g., `CURRENT_STATE.md`) for current status, boundaries, evidence, and next action; rely on Git history for past checkpoints.
- Any human or AI opening a clean clone must be able to recover and continue immediately without prior conversation context.

## 7. Hardened Security with Low-Friction Operator UX
- Enforce strong security at the **machine/system layer** (encryption at rest, strict secret isolation, `.gitignore` for `.local/` and env files, zero credentials/tokens/private paths in commits, PRs, or issues).
- Keep the **operator experience fast and ergonomic** for authorized access and execution — strong under the hood, low friction on the surface.

## 8. Rolling Release Execution
- Ship in small, verifiable increments: implement → verify → commit (clean logical units) → push / PR / merge.
- Keep `main` continuously deployable, easy to audit, and safe to roll back.
- Separate claims by evidence level: *implemented*, *tested*, *verified*, and *deployed*.
