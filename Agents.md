# Agents

## Agent Architecture

```mermaid
flowchart TD
  EX["Your AI agent<br/>Claude · Muse · Dot"] -->|"low / mid / high persona"| PR[Investor Profile]
  U[User / Frontend] --> O[Global Orchestrator]
  PR --> O
  O --> AC["Account Agent<br/>TFSA · RRSP · Non-registered"]
  AC -->|"tweaks risk<br/>(RRSP → lower)"| PR

  U -- "Buy / Sell" --> O
  M1[(Market Data 1 · current)] --> SS
  M2[(Market Data 2 · market change)] -->|Refresh| SS
  O --> SS["Sentiment Signal Agent<br/>fundamental · emotion · hype"]
  SS --> G[Governance]
  PR --> G
  G --> PU["🔔 Pop-up<br/>short emotion score"]
  G --> X[Explainability]
  X --> CH["💬 Chatbot<br/>full detail"]
```

**Trade flow:** Trade → Orchestrator → Sentiment Signal (two datasets) → Governance (persona + account) → Pop-up → Chatbot (full detail)

**Persona flow:** Your AI agent → Investor Profile → Account Agent tweaks risk → dataset on your account

## Global Orchestrator
- Role: receives your trade or question, routes it, combines the results
- Talks to: Frontend, Investor Profile, Account Agent, Sentiment Signal, Governance, Explainability

## Investor Profile Agent
- Role: holds your persona (low, mid or high risk) from your everyday AI agent
- Output is a simple dataset attached to your account

## Account Agent
- Role: TFSA, RRSP or Non-registered; adjusts the persona to the account
- Example: RRSP lowers the risk

## Market Data
- Two datasets: **current** and **market change**
- *Refresh market* loads the second one and changes the data

## Sentiment Signal Agent
- Role: classifies the move using the change between the two datasets
- Scores: fundamental (company-driven), emotion (market-driven), hype
- Headlines scored by Bedrock; all numbers from deterministic code (Lambda)
- See [Trade Check](Trade-Check-and-Sentiment)

## Governance Agent
- Role: checks the trade against your adjusted persona and simulation rules
- Flags conflicts (e.g. a conservative persona chasing a hyped stock)

## Explainability Agent
- Role: writes the full explanation with evidence, assumptions and limits
- Shown in the chatbot; the pop-up only shows the short score

## Status
- Built: Orchestrator, Account (TFSA / RRSP), Sentiment scoring, Governance, Explainability, chatbot
- Not yet: external AI agent feeding the persona, account type tweaking risk, pop-up
