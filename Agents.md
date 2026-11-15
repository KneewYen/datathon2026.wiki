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

## Intake
- **Does:** turns the AI agent's answer into a low, mid or high risk persona
- **Does:** applies the account rules (TFSA, RRSP, non-registered); RRSP lowers the risk
- **Tools:** Amazon Bedrock (LLM), persona and risk presets

## Market
- **Does:** compares two market snapshots, before and after the refresh
- **Does:** reports what changed: price move, volume, how many tickers fell together
- **Tools:** versioned CSVs in Amazon S3, AWS Lambda data access, Refresh market endpoint

## Classifier
- **Does:** labels the move market-driven or company-driven
- **Does:** gives a sentiment label and scores: fundamental, emotion, hype
- **Tools:** deterministic sell-guard calculation (runs in AWS Lambda), headline sentiment pre-scored by Amazon Bedrock

## Explainer
- **Does:** writes the short pop-up warning
- **Does:** writes the full detail in chat, using only the classifier's evidence IDs
- **Tools:** Amazon Bedrock Converse API (no digits allowed, output validated)

## Orchestrator
- **Does:** calls the four agents in order and passes the IDs between them
- **Does:** no calculation; records an execution trace
- **Tools:** FastAPI backend, LLM routing

> **Before you hit "sell", five agents check whether you're reacting to the market or to your own fear, and show you the proof.**

The system reads the market, not you. It helps you pause; you decide.
