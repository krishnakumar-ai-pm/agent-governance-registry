# AI Agent Governance Registry

A mini, OneTrust CORIE-style registry for governing AI agents: register agents and their tools, check every requested action against policy (allow / block / needs human approval), and keep a tamper-evident audit trail.

Built hands-on with the **BMAD Method** (Breakthrough Method for Agile AI-Driven Development) in Claude Code, as a portfolio project on AI-native delivery.

## Status

| BMAD stage | Agent | Output | Status |
|---|---|---|---|
| 1. Product brief | Mary (Analyst) | [`_bmad-output/brief-agent-governance-registry`](_bmad-output/brief-agent-governance-registry) | ✅ Done |
| 2. PRD (Product Requirements Document) | John (PM) | | Next |
| 3. Architecture | Winston (Architect) | | Planned |
| 4. Epics and stories | Sofia (Product Owner) | | Planned |
| 5. Build | One epic through GitHub Spec Kit (hybrid) | | Planned |

## Key decisions from the brief

- **Human approval:** "needs approval" stays blocked until an approver (the OS user) approves or denies, with a reason; nothing is auto-approved (fail closed).
- **Integration:** a CLI (Command Line Interface) over a core policy library; the first consumer is a Claude Code PreToolUse hook. A local HTTP service is a later phase.
- **Evidence:** a hash-chained audit log plus an anchor file, so `verify` detects edited, deleted or truncated entries. This protects against casual or accidental edits, not against someone with full access to the machine.

All data is fictional.
