# Agents

> **Your AI agent can trade. PortfolioGuard makes it show its work first.**

```mermaid
flowchart TD
  EX["Your AI agent<br/>Claude · Muse · Dots"] -->|request| O[Orchestrator]
  O --> IN["Intake agent<br/>persona + account rules"]
  O --> MK["Market agent<br/>before vs after snapshot"]
  O --> CL["Classifier<br/>market-driven or company-driven"]
  O --> XP[Explainer]
  XP --> PU["🔔 Pop-up warning"]
  XP --> CH["💬 Chat: full detail"]
```

**Flow:** Your AI agent → Orchestrator → Intake → Market → Classifier → Explainer → Pop-up, then Chat

| Agent | Role |
|---|---|
| **Intake** | Turns the AI agent's answer into a low, mid or high persona and applies the account rules (TFSA, RRSP, non-registered) |
| **Market** | Compares two market snapshots, before and after the refresh, and reports what changed |
| **Classifier** | Labels the move market-driven or company-driven and gives a sentiment label |
| **Explainer** | Writes the pop-up warning, then the full detail in chat |
| **Orchestrator** | Calls the four agents in order and passes the IDs between them. It does no calculation |

> **Before you hit "sell", five agents check whether you're reacting to the market or to your own fear, and show you the proof.**

The system reads the market, not you. It helps you pause; you decide.
