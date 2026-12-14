---
title: "AI Agent Governance Registry — Initiative PRD"
template: prd
label: "Initiative PRD"
version: 1.5.0
status: final
created: 2026-12-14
updated: 2026-12-14
mode: fast
sources:
  - _bmad-output/brief-agent-governance-registry/brief-agent-governance-registry.md
  - user answers in chat, 2026-12-14 (policy format, first adopter)
---

# AI Agent Governance Registry — Initiative PRD

## Table of Contents
- [Problem and users](#problem-and-users)
- [OKRs](#okrs)
- [Scope and non-goals](#scope-and-non-goals)
- [Invariants](#invariants)
- [Shared nouns and seams](#shared-nouns-and-seams)
- [Journeys](#journeys)
- [Capabilities Matrix](#capabilities-matrix)
- [Epic map](#epic-map)
- [Deferred decisions and risks](#deferred-decisions-and-risks)

## Problem and users
Builds on the [product brief](../brief-agent-governance-registry/brief-agent-governance-registry.md). Stakes: internal pilot. [ASSUMPTION: internal stakes, so no regulatory text is quoted.]

Teams are encouraged to use AI agents, but nobody can say which agents exist, which tools they may use, or what they did. Governance teams cannot enforce policy or show evidence. A spreadsheet cannot fix this: it enforces nothing at runtime and cannot produce tamper-evident evidence.

**This initiative:** a CLI over a core policy library. It registers agents and tools (owner, EU AI Act risk tier), checks each requested action against a YAML policy (`allow`, `block`, `needs_approval`), and logs every decision in a hash-chained audit log.

**Who it serves**
- **Platform engineers** (first adopter: an internal platform team piloting Claude Code with 3 engineering teams): register agents, wire in the check.
- **AI governance / privacy teams:** write policy, decide pending approvals, review evidence.
- **Non-users in the MVP:** end users of the agents' outputs; auditors who need a UI.

## OKRs
**Objective:** The pilot platform team governs Claude Code use across 3 engineering teams with runtime enforcement and verifiable evidence.

Latency bands were set by the user (the check runs on every agent tool call). [ASSUMPTION: the other bands and all measures are my proposals; the user kept the other bands.]

| ID | Key result | Today | Passable (ship floor) | Good (target) | Excellent (stretch) | Measured by | Epics |
|---|---|---|---|---|---|---|---|
| **OKR-1 — Checked coverage** | Share of Claude Code tool calls in pilot teams that pass through the check | 0% | ≥ 90% | 100% of 3 teams | Same coverage for a second agent framework | Count of audit entries vs. hook-enabled sessions, read weekly | E02, E03, E05 |
| **OKR-2 — Tamper detection** | Share of injected log tampering (edit, delete, tail truncation) that `verify` detects | n/a | 100% in test suite | 100% in test suite, plus `verify` run weekly in pilot | Detects tampering by a user with full machine access (needs off-machine or signed anchor) | Test suite; weekly `verify` result | E03 |
| **OKR-3 — Check latency** | p95 time added to one agent action by the check | n/a | ≤ 200 ms | ≤ 100 ms | ≤ 50 ms | Hook timing logged per check, read weekly | E02, E05 |
| **OKR-4 — Evidence retrieval** | Time for a governance reviewer to answer "what did agent X do, and was it allowed?" | Not possible today | ≤ 30 min | ≤ 10 min | ≤ 2 min | Timed reviewer exercise at pilot end | E03, E01 |

**Counter-metric:** legitimate actions wrongly blocked (default deny) as reported by pilot engineers, kept honest against OKR-1. [ASSUMPTION: threshold set after the first pilot week.]

## Scope and non-goals
**In now:** agent and tool registry; YAML policy with default deny; `check` returning three outcomes; CLI approve/deny for pending requests; hash-chained audit log, anchor file and `verify`; Claude Code `PreToolUse` hook as first consumer.

**Later** (with what brings it in):
- Local HTTP service: a second consumer that cannot call the CLI.
- Reviewer UI: reviewers outside the platform team.
- Off-machine or signed anchor: a need to resist full machine access.
- Approver routing and notifications: pending requests wait too long.
- Other agent frameworks: pilot results (OKR-1 Excellent).

**Never** (this initiative): automatic risk-tier classification; being a general GRC suite; replacing the agent's own safety controls.

Ambition check: five epics for a small pod is a lot. The user chose to build E03, E01, E02, then E04 and E05, and the pilot needs all five to show the full loop.

## Invariants
- **INV-1 — Default deny:** IF the agent or the tool is not registered, THEN the Policy Check shall return `block`.
- **INV-2 — Fail closed:** IF the Policy Check cannot load or evaluate the policy, THEN the Policy Check shall return `block`.
- **INV-3 — Every decision logged:** The Policy Check shall append one audit entry for each decision before it returns the decision.
- **INV-4 — Log failure blocks:** IF the Policy Check cannot append the audit entry, THEN the Policy Check shall return `block`.
- **INV-5 — Pending never auto-approved:** WHILE an approval request is pending, the Policy Check shall treat the action as `block`.
- **INV-6 — Approver recorded:** WHEN an approver approves or denies a request, the CLI shall log the OS user and a reason.
- **INV-7 — No log edit command:** The CLI shall provide no command that edits or deletes an audit entry.
- **INV-8 — Verify detects tampering:** IF an audit entry is edited, deleted or truncated from the end, THEN `verify` shall report failure.

Latency is not an invariant: it is OKR-3, and its Passable band applies as the floor.

## Shared nouns and seams
| Noun | What it is | States | Record held by |
|---|---|---|---|
| **Agent** | An AI agent with owner and risk tier | registered, unregistered | Registry file |
| **Tool** | A capability an agent can call | registered, unregistered | Registry file |
| **Risk tier** | EU AI Act class of an agent [ASSUMPTION: minimal, limited, high, unacceptable] | n/a | Registry file |
| **Policy** | YAML rules matching risk tier, tool and action to an outcome | n/a | Policy file |
| **Action request** | An agent asks to use a tool for an action | n/a | Audit log |
| **Decision** | `allow`, `block` or `needs_approval` | n/a | Audit log |
| **Approval request** | A `needs_approval` decision waiting for a human | pending, approved, denied | Audit log |
| **Audit entry** | One logged decision or approval, with the previous entry's hash | n/a | Audit log |
| **Anchor** | The latest hash, stored apart from the log | n/a | Anchor file |

```mermaid
flowchart LR
  CC[Claude Code PreToolUse hook] -->|action request| CLI[CLI]
  CLI --> LIB[Core policy library]
  LIB --> REG[(Registry file)]
  LIB --> POL[(Policy YAML)]
  LIB --> LOG[(Audit log)]
  LIB --> ANC[(Anchor file)]
  CLI -->|decision| CC
  OS[OS user] -->|approver identity| CLI
```

**Seams**
- **Claude Code hook** (other side owned by the Claude Code product): passes the tool call to the CLI and acts on the decision. [ASSUMPTION: the hook sends tool name and input, and honors a block result. Verify the exact contract in E05.]
- **OS user identity** (owned by the operating system): the source of approver identity.

## Journeys
- **UJ-1 — Onboard an agent** (Priya, platform engineer). She registers a Claude Code agent with owner and tier, registers its tools, and installs the hook (E01, E05). Her next action shows up in the log (E02, E03).
- **UJ-2 — Approve a risky action** (Marcus, governance reviewer). An agent requests a tool the policy marks `needs_approval`. The action stays blocked. Marcus approves with a reason; his OS user is logged (E02, E04, E03).
- **UJ-3 — Review evidence** (Marcus). He lists decisions for one agent, then runs `verify`, which prints the anchor hash and reports the chain intact (E03).

```mermaid
sequenceDiagram
  participant A as Agent (Claude Code)
  participant H as PreToolUse hook
  participant C as CLI / policy library
  participant R as Reviewer
  A->>H: request tool action
  H->>C: check
  C-->>H: needs_approval (logged, pending)
  H-->>A: blocked
  R->>C: approve (reason)
  C->>C: log approval with OS user
  A->>H: retry action
  H->>C: check
  C-->>H: allow (logged)
```

[ASSUMPTION: after approval the agent retries, and the approval then lets the same request through. How an approval is bound to a retry is deferred, see OQ-3.]

## Capabilities Matrix
| ID | Capability | Owning Epics | OKRs Moved |
|---|---|---|---|
| **CAP-1 — Inventory** | Know which agents and tools exist, with owner and tier | E01 | OKR-4 |
| **CAP-2 — Runtime policy check** | Allow, block or escalate each action; default deny | E02 | OKR-1, OKR-3 |
| **CAP-3 — Tamper-evident evidence** | Hash-chained log, anchor, `verify`, query | E03 | OKR-2, OKR-4 |
| **CAP-4 — Human approval** | Approve or deny pending requests, fail closed | E04 | OKR-1 |
| **CAP-5 — Claude Code enforcement** | Hook that calls the check before each action | E05 | OKR-1, OKR-3 |

## Epic map
### E01: Agent and tool registry
Owns CAP-1. Platform engineers register agents (owner, risk tier) and tools, and list the inventory. Check: an unregistered agent is absent from the list and a registered one shows owner and tier. Moves OKR-4. Needs nothing.

Saved for this epic: none yet.

### E02: Policy check
Owns CAP-2. Loads the YAML policy and returns `allow`, `block` or `needs_approval` for an action request, with default deny. Check: every case in a policy test table returns the expected outcome. Moves OKR-1, OKR-3. Needs E01 (registry) and E03 (logging).

Saved for this epic: YAML rules match agent risk tier, tool and action.

### E03: Tamper-evident audit log
Owns CAP-3. Appends hash-chained entries, writes the anchor file, and offers `verify` and a decision query. Thin first slice: append, hash chain, anchor file, `verify`. The decision query comes after E02. Check: `verify` fails on each of an edit, a delete and a tail truncation. Moves OKR-2, OKR-4. Needs nothing.

Saved for this epic: `verify` prints the anchor hash on every run; the anchor is a separate file.

### E04: Human approval
Owns CAP-4. Pending requests can be approved or denied from the CLI with a reason; both are logged with the OS user. Check: a pending request stays blocked until decided. Moves OKR-1. Needs E02, E03.

Saved for this epic: approver identity is the OS user.

### E05: Claude Code hook
Owns CAP-5. A `PreToolUse` hook calls the CLI before each agent action and enforces the result. Check: in a pilot session, a blocked action does not run. Moves OKR-1, OKR-3. Needs E02.

Saved for this epic: first consumer is Claude Code; the HTTP service is a later phase.

**Order (user decision):** E03 first, kept thin (append, hash chain, anchor file, `verify`) so E02's policy decisions are logged from day one. Then E02, then E04 and E05. E01 slots in before E02, which needs the registry. [ASSUMPTION: E01 runs second or alongside E03 because it is small.] **Least sure of:** E02, because the policy semantics are still open (OQ-1).

## Deferred decisions and risks
| ID | Decision | Owner / epic | Needed by |
|---|---|---|---|
| **OQ-1 — Rule precedence** | What happens when several policy rules match (first match, most specific, deny wins)? | E02 | Before E02 starts |
| **OQ-2 — Action vocabulary** | How Claude Code tool calls map to policy `tool` and `action` values | E05 with E02 | Before E05 starts |
| **OQ-3 — Approval binding** | How an approval attaches to the retried request, and whether it expires | E04 | Before E04 starts |
| **OQ-4 — Storage and language** | Log and registry file format; implementation language | Architect | Before E01 starts |
| **OQ-5 — Agent identity** | How the hook tells the CLI which agent is acting | E05 with E01 | Before E05 starts |

**Risks**
- **Hook bypass:** an agent or user disables the hook, so actions go unchecked. Mitigation: OKR-1 compares logged checks to sessions; a gap shows up weekly.
- **Evidence limit:** the MVP resists casual or accidental edits only, not full machine access (anchor off-machine or signed is later).
- **Default deny friction:** pilot engineers are blocked until agents and tools are registered. Mitigation: a quick onboarding journey (UJ-1) and the counter-metric.
