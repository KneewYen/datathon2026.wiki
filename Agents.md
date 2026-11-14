# Agents

## Global Orchestrator
- Role: understands the question, routes it, combines results
- Has: TFSA Agent, RRSP Agent
- Talks to: Frontend, Investor Profile, Governance, Explainability

## Investor Profile Agent
- Role: risk, horizon, goals, preferences
- Personas: Amira, Mateo, Robert
- Talks to: Global Orchestrator, Governance, TFSA Agent, RRSP Agent

## Governance Agent
- Role: checks output against the profile and simulation rules
- Flags conflicts (e.g. Robert wants a hyped stock)
- Talks to: Global Orchestrator, Investor Profile, Risk

## Explainability Agent
- Role: cites data, assumptions, limitations, uncertainty
- Builds the execution trace shown to the user
- Talks to: Global Orchestrator, all agents (reads their outputs)

## Risk Agent
- Role: volatility, drawdown, VaR, concentration
- Serves: TFSA Agent, RRSP Agent, Growth, Preservation, Governance

## Market Data Agent
- Role: prices, FX, macro, dividends from S3
- Talks to: Signal Agents, Risk, all strategy agents

## Signal Agents
### Technical Signal Agent
- Role: trends, moving averages, RSI
- Serves: Growth, Momentum

### Macro Signal Agent
- Role: rates, inflation, FX
- Serves: Dividend, Bond, Preservation, Index

### Sentiment Signal Agent *(optional)*
- Role: news and market mood
- Serves: Growth, Index
- Needs news data (not in starter dataset)

---

## TFSA Agent
- Role: TFSA goals, risk, allocation suggestions
- Has: Growth, Dividend, Momentum
- Talks to: Global Orchestrator, Investor Profile, Risk

### Growth Agent
- Role: tech, high-growth stocks, crypto
- Uses: Technical, Sentiment, Risk

### Dividend Agent
- Role: dividend yield, income stability
- Uses: Macro (rates)

### Momentum Agent
- Role: trend-following, backtesting
- Uses: Technical

## RRSP Agent
- Role: retirement horizon, risk, suggestions
- Has: Preservation, Bond, Index
- Talks to: Global Orchestrator, Investor Profile, Risk

### Preservation Agent
- Role: capital protection, gold, short bonds
- Uses: Risk, Macro

### Bond Agent
- Role: yield, duration
- Uses: Macro (rates)

### Index Agent
- Role: broad-market and ESG ETFs, fees
- Uses: Macro, Sentiment
