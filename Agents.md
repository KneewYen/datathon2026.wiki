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

| Agent | Role | Tools |
|---|---|---|
| **Intake** | Turns the AI agent's answer into a low, mid or high persona and applies the account rules (TFSA, RRSP, non-registered). RRSP lowers the risk. | Amazon Bedrock (LLM), persona and risk presets |
| **Market** | Compares two market snapshots, before and after the refresh, and reports what changed: price move, volume, how many tickers fell together. | Versioned CSVs in Amazon S3, AWS Lambda data access, Refresh market endpoint |
| **Classifier** | Labels the move market-driven or company-driven and gives a sentiment label with fundamental, emotion and hype scores. | Deterministic sell-guard calculation (AWS Lambda), headline sentiment pre-scored by Amazon Bedrock |
| **Explainer** | Writes the pop-up warning, then the full detail in chat, using only the classifier's evidence IDs. | Amazon Bedrock Converse API (no digits allowed, output validated) |
| **Orchestrator** | Calls the four agents in order and passes the IDs between them. It does no calculation and records an execution trace. | FastAPI backend, LLM routing |

> **Before you hit "sell", five agents check whether you're reacting to the market or to your own fear, and show you the proof.**

The system reads the market, not you. It helps you pause; you decide.
