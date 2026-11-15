# Agents

> **Your AI agent can trade. PortfolioGuard makes it show its work first.**

## Agent Architecture

```mermaid
flowchart TD
  U[User / Frontend] --> O[Global Orchestrator]
  EX["Your AI agent<br/>Claude · Muse · Dots"] --> O

  O <--> IN["Investor Profile<br/>persona + account rules"]
  O <--> MK[Market Data Agent]
  O <--> CL["Sentiment Classifier<br/>market- or company-driven"]
  O <--> X[Explainability]

  M1[(Market Data 1 · before)] --> MK
  M2[(Market Data 2 · after refresh)] -->|Refresh| MK
  MK -->|what changed| CL
  IN -. "TFSA · RRSP · non-registered rules" .-> CL

  X --> PU["🔔 Pop-up warning"]
  X --> CH["💬 Chat: full detail"]
  CL -. evidence IDs .-> X
```

**Trade flow:** User → Orchestrator → Investor Profile → Market Data → Sentiment Classifier → Explainability → Pop-up, then Chat

**Question flow:** User → Orchestrator → Explainability → Chat

| Agent | Role |
|---|---|
| **Intake** | Turns the AI agent's answer into a low, mid or high persona and applies the account rules (TFSA, RRSP, non-registered) |
| **Market** | Compares two market snapshots, before and after the refresh, and reports what changed |
| **Classifier** | Labels the move market-driven or company-driven and gives a sentiment label |
| **Explainer** | Writes the pop-up warning, then the full detail in chat |
| **Orchestrator** | Calls the four agents in order and passes the IDs between them. It does no calculation |

> **Before you hit "sell", five agents check whether you're reacting to the market or to your own fear, and show you the proof.**

The system reads the market, not you. It helps you pause; you decide.
