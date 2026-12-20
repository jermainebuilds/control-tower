# Control Tower

**The command layer of a Customer Success Operating System.** A multi-agent orchestration design that sits *above* the individual agents and runs the portfolio: monitoring metrics, routing attention, and recommending the day's work while the human executes and approves.

> **Architecture and design.** This is a documented agent design, not a claim of a deployed autonomous system. Nothing here acts on a customer. All role language is generic and sanitized. No metrics or results are claimed; any results slot is a marked placeholder.

## The concept

A control tower for a customer success book. Specialized agent roles each watch different signals. An orchestrator synthesizes their recommendations into prioritized actions. The human reviews, decides, and executes. **Nothing acts autonomously on a customer.**

## The eight roles

| # | Role | Watches | Produces | Human takes over when |
| --- | --- | --- | --- | --- |
| 1 | **Control Tower Orchestrator** | The outputs of the other seven roles | One prioritized action list, each item with its evidence | Always: the human reviews the list, reorders it, and approves any consequential action |
| 2 | **Account Intelligence** | Account context, history, and signals | A current account picture, with confirmed facts separated from assumptions | An assumption would drive a customer-facing action, or signals conflict |
| 3 | **Client Engagement** | Outreach quality and cadence across the book | Flags for accounts with weak or lapsed outreach, with suggested approach | A message would be sent; the human approves wording and timing |
| 4 | **Research Delivery** | Research requests and their fulfillment status | A queue view: what is requested, in progress, delivered, or overdue | Research is judged insufficient or conflicts with what the customer said |
| 5 | **Recovery and Risk** | Stalled relationships, missed meetings, risk indicators | A ranked risk list with the evidence for each flag | Any recovery contact or escalation is proposed |
| 6 | **Daily Call Pace** | The day's conversation targets versus actuals | Pacing recommendations for the rest of the day | The human decides whether to adjust the day's plan |
| 7 | **SPIN Discovery** | Discovery quality: situation, problem, implication, need-payoff coverage in conversations | Coverage notes per conversation and gaps to probe next time | The human decides how to use the coaching notes |
| 8 | **Conversion Management** | Movement from conversation to committed next steps | A list of conversations without a committed next step, and suggested follow-through | A commitment is to be proposed or recorded with a customer |

## How a day runs

```mermaid
flowchart LR
  S["Signals in<br/>(account, engagement, research,<br/>risk, pace, discovery, conversion)"] --> R["Roles assess<br/>(seven specialist roles)"]
  R --> O["Orchestrator prioritizes<br/>(one action list with evidence)"]
  O --> H{{"Human reviews,<br/>decides, executes"}}
  H --> L["Outcomes logged"]
  L --> N["Next day's priorities adjust"]
  N --> S
```

1. **Signals in:** the data each role watches.
2. **Roles assess:** each specialist role evaluates its own signals.
3. **Orchestrator prioritizes:** combines recommendations into a single list.
4. **Human reviews and executes:** the tower recommends, the human decides.
5. **Outcomes logged:** what was done, and what happened.
6. **Next day adjusts:** logged outcomes change the next day's priorities.

## Design principles

- **Human approval before consequential actions.** The tower never contacts a customer.
- **Confirmed evidence is separated from assumptions.** Every recommendation says which is which.
- **Recommendations carry their evidence.** An item without a source is not an item.
- **The tower recommends; the human decides.**

## Relationship to the OS

This repo is the layer above the others:

- [`enterprise-ai-infrastructure`](https://github.com/jermainebuilds/enterprise-ai-infrastructure): the CS Operating System map, where the agent team that executes lives.
- [`engage-engine`](https://github.com/jermainebuilds/engage-engine): the communications subsystem.
- [`act-clear-framework`](https://github.com/jermainebuilds/act-clear-framework): the communication standard.
- [`applied-ai-case-studies`](https://github.com/jermainebuilds/applied-ai-case-studies): subsystems in depth.

## Results

`[Results slot: to be supplied by Jermaine. No results are claimed.]`

---

*Designed by Jermaine Frazier-Collins; built with Claude. AI use disclosed. Sample and sanitized throughout.*
