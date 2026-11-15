# Agents

> **Your AI agent can trade. PortfolioGuard makes it show its work first.**

## Agent Architecture

Each agent is its own **Amazon Bedrock AgentCore runtime** (Strands Agents SDK). The FastAPI backend only signs and forwards: **every call goes to the Orchestrator**, which sends it to the agent that owns it.

```mermaid
flowchart TD
  U[User / Frontend] --> BE["FastAPI gateway<br/>signs and forwards"]
  EX["Your AI agent<br/>Claude · Muse · Dots"] -->|MCP connector| BE
  BE -->|every call| O["Orchestrator<br/>AgentCore runtime"]

  O -->|"trade check · chat about a trade"| IN
  O -->|"investor + account actions"| IN
  O -->|"sentiment questions"| CL
  O -->|"scenario analysis · knowledge answers"| XP
  O -->|"preload on Refresh"| MK
  O -->|"preload on Refresh"| CL

  IN["Intake<br/>AgentCore runtime"] <--> S3I[(S3 · investor record)]
  MK["Market<br/>AgentCore runtime"] --> LA["AWS Lambda<br/>deterministic calculations"]
  CL["Classifier<br/>AgentCore runtime"] --> LA
  LA --> S3D[(S3 · market data v1)]
  XP["Explainer<br/>AgentCore runtime"] --> BR["Amazon Bedrock"]
  O --> BR
```

**Trade check:** Orchestrator → Intake and Market (in parallel) → Classifier → Explainer → pop-up, then chat.

**Chat:** a model reads the message. A trade question runs the trade check, an account request goes to Intake, anything else goes to the Explainer.

## Who owns what

| Agent | Role | Owns | Tools |
|---|---|---|---|
| **Orchestrator** | Single entry point. Routes each call to the owning agent, passes evidence IDs along, records the execution trace. No calculation. | Routing, `preload`, `runtime` | Bedrock (chat routing and tool calling), the four agents below |
| **Intake** | Turns who is asking into a low, mid or high persona and applies the account rules (RRSP lowers the risk). | `set_investor`, `get_investor`, `clear_profile`, `accounts`, `delete_account`, `approve`, `reject`, account-creation chat | Persona presets, the investor record in S3, Bedrock for a self-description |
| **Market** | Compares the two market snapshots and reports what changed: price move, volume, how many tickers fell together. | Market comparison, `preload` | AWS Lambda over versioned S3 data |
| **Classifier** | Labels the move market-driven or company-driven, with fundamental, emotion and hype scores and a sentiment label. Adjusts for the investor's risk band and for growth holdings. | Classification, `sentiment_ask`, `preload` | Deterministic Lambda calculation, headline sentiment pre-scored by Bedrock |
| **Explainer** | Writes the pop-up warning, then the full detail in chat, citing only the Classifier's evidence IDs (no digits, output validated). | `analysis`, knowledge answers | Amazon Bedrock Converse API, Persona Fit |

## Preloading

Some answers depend on nothing else, so the agents compute them ahead of time:
- **Market and Classifier preload on Refresh market.** Market compares all tracked tickers in parallel. The Classifier scores buy and sell for the low, mid and high risk bands, because the verdict depends on the band, not on who is asking.
- **On a click, Market runs in parallel with Intake.** Cached answers are marked "preloaded answer" in the trace.
- Cached results are the Lambda's own output for the same inputs, kept for 10 minutes. They are never a guess.

## Seeing the trace

Every step in the chat's "How I got this" and in the Buy/Sell pop-up's "AWS agents that ran" shows the AgentCore runtime that ran it (for example `portfolioguard_classifier_workshop`).

> **Before you hit "sell", five agents check whether you're reacting to the market or to your own fear, and show you the proof.**

The system reads the market, not you. It helps you pause; you decide.
