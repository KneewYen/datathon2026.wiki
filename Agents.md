# Agents

## Global Orchestrator
- Role: understands the question, routes it, combines results
- Has: TFSA Agent, RRSP Agent
- Talks to: Frontend, Investor Profile Agent, Risk Agent

## Investor Profile Agent
- Role: risk tolerance, horizon, goals
- Talks to: Global Orchestrator, TFSA Agent, RRSP Agent

## Risk Agent
- Role: volatility, drawdown, VaR, concentration, account limits
- Serves: TFSA Agent, RRSP Agent, Growth, Preservation
- Talks to: Global Orchestrator, Market Data Agent

## Market Data Agent
- Role: prices, FX, macro data from S3
- Talks to: Signal Agents, Risk Agent, all strategy agents

## Signal Agents
### Technical Signal Agent
- Role: trends, moving averages, RSI
- Serves: Growth, Momentum

### Sentiment Signal Agent
- Role: news and market mood
- Serves: Growth, Index

### Macro Signal Agent
- Role: rates, inflation, FX
- Serves: Dividend, Bond, Preservation, Index

---

## TFSA Agent
- Role: TFSA goals, risk, allocation suggestions
- Has: Growth, Dividend, Momentum
- Talks to: Global Orchestrator, Investor Profile Agent, Risk Agent

### Growth Agent
- Role: high-growth stocks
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
- Talks to: Global Orchestrator, Investor Profile Agent, Risk Agent

### Preservation Agent
- Role: capital protection
- Uses: Risk, Macro

### Bond Agent
- Role: yield, duration
- Uses: Macro (rates)

### Index Agent
- Role: broad-market ETFs, fees
- Uses: Macro, Sentiment
