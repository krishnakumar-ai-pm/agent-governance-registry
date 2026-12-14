---
title: "AI Agent Governance Registry — Product Brief"
template: brief
label: "Product Brief"
version: 1.4.0
status: final
created: 2026-12-14
updated: 2026-12-14
mode: fast
sources: [user input in chat, 2026-12-14]
---

# AI Agent Governance Registry — Product Brief

## Executive summary
Companies are pushing teams to adopt AI agents, but few can say which agents exist, what tools those agents may use, or prove what they did. The AI Agent Governance Registry is a registry where agents and their tools are registered with an accountable owner and an EU AI Act risk tier. Every action an agent requests is checked against policy and resolved as allow, block, or needs human approval, and every decision is logged as audit evidence. It is a deliberately small take on what OneTrust CORIE does for enterprises. The MVP is a local service or CLI with no UI, serving governance/privacy teams who set policy and review evidence, and platform engineers who register agents and wire in the check.

## Problem
Agent adoption is encouraged top-down, yet governance lags. Three questions go unanswered in most organisations today: *Which agents exist? What tools can each use? What did they actually do?* Without an inventory, owner, and risk classification, governance teams cannot apply policy; without a decision log, they cannot demonstrate control to auditors or regulators. [ASSUMPTION: "few have clear governance" is the user's observation; no market evidence has been gathered yet.]

## Solution
A registry plus a policy check, run locally:
1. **Register** agents and their tools, each with a named owner and an EU AI Act risk tier.
2. **Check** — before acting, an agent (or its platform) asks the registry whether an action is permitted. Policy returns **allow**, **block**, or **needs human approval**.
3. **Log** — every decision is written as audit evidence that governance teams can review.

Form factor: a CLI over a core policy-check library, no UI. The library holds all decision logic, so a local HTTP service can be added later without changing it. First consumer: a Claude Code `PreToolUse` hook that calls the CLI before each agent action.

**Human approval.** A "needs approval" decision is logged as *pending*. An approver runs `approve` or `deny` with a reason; the approver is identified by the OS user, and that decision is logged too. Pending requests are never auto-approved: if nobody decides, the action stays blocked (fail closed).

**Tamper-evident evidence.** Each audit entry stores a hash of the previous entry (a simple hash chain). The latest hash is also stored in a separate anchor file, and `verify` prints it on every run. `verify` detects any edited or deleted entry, including truncation of the log's tail. Append-only alone is not treated as sufficient for audit evidence.

*Limit:* for the MVP, the hash chain and anchor file give tamper-evidence against casual or accidental edits, not against someone with full access to the machine. Stronger protection (anchor stored off-machine or signed) is a later phase.

## What makes it different
Honest position: this is a focused, developer-friendly slice of a category that enterprise suites (the user cites OneTrust CORIE) already address. [ASSUMPTION: the edge is lightweight and local, inline enforcement tied to the registry, and evidence-by-default; none of this is validated against actual competitors.] The alternative today is spreadsheets and nothing at runtime. A competitor scan is not yet done.

## Who it serves
- **AI governance / privacy teams** — set policy and risk tiers, review the decision log as evidence. Great looks like: answering "what did agent X do and was it allowed?" in minutes.
- **Platform engineers** — register agents and tools, integrate the check into agent runtimes. Great looks like: integration is a small, predictable call that doesn't slow agents down. [ASSUMPTION]

## Success criteria
[ASSUMPTION: draft bar, to confirm with user]
- An agent and its tools can be registered with owner and risk tier, and the inventory listed, in minutes.
- A requested action returns allow / block / needs-approval consistently from policy.
- 100% of checks produce a log entry that a reviewer can query by agent, tool, and decision.
- `verify` passes on an untouched log and fails when any entry is edited, deleted, or truncated from the end.
- A pending request stays blocked until an approver decides, and the approver's OS user and reason are logged.
- One end-to-end demo through the Claude Code `PreToolUse` hook: register → check (all three outcomes) → approve/deny → verify evidence.

## Scope
**In (MVP):** agent and tool registry (owner, risk tier); policy rules evaluated per requested action; three outcomes; CLI approve/deny for pending requests (fail closed); hash-chained audit log with a separate anchor file and a `verify` command; CLI over a core library; Claude Code `PreToolUse` hook as first consumer.
**Out (MVP):** protection against a user with full machine access (off-machine or signed anchor); any UI; local HTTP service (later phase); enterprise integrations and SSO; automated risk-tier classification; notifications or approver routing; multi-tenant hosting.

## Vision
If the core loop proves useful, grow toward an off-machine or signed anchor for stronger evidence, a local HTTP service, a reviewer UI, approver routing, exportable evidence packs mapped to EU AI Act obligations, and integrations with common agent frameworks. [ASSUMPTION: direction only]

## Open questions
- How is policy expressed (file format, rules by tier/tool/action)?
- Who is the first real user, and what would make them adopt it over a spreadsheet?

## Decisions
- Approver identity: OS user (MVP).
- Truncation detection: latest hash kept in a separate anchor file and printed on every `verify` run.
- Evidence limit: MVP tamper-evidence covers casual or accidental edits only, not full machine access; off-machine or signed anchor is a later phase.
- Policy format and first adopter: deliberately left open, to be settled in the PRD.
