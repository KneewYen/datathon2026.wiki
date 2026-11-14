# Agents

## Global Orchestrator
- Role: understands the question, routes it, combines results
- Has: TFSA Agent, RRSP Agent
- Talks to: Frontend, Investor Profile Agent, Risk Agent

## Investor Profile Agent *(new)*
- Role: risk tolerance, horizon, goals
- Has: none
- Talks to: Global Orchestrator, TFSA Agent, RRSP Agent

## Risk Agent *(new)*
- Role: portfolio risk (volatility, drawdown, VaR, concentration), checks limits, adds disclaimers
- Has: none
- Talks to: Global Orchestrator, TFSA Agent, RRSP Agent

## Signal Agents *(new)*
- Role: generate buy/hold/reduce signals for strategy agents
- Has: Technical, Sentiment, Macro
- Talks to: all strategy agents, Market Data Agent

### Technical Signal Agent
- Role: trends, moving averages, RSI
- Talks to: Signal Agents, Market Data Agent

### Sentiment Signal Agent
- Role: news and market sentiment
- Talks to: Signal Agents, Market Data Agent

### Macro Signal Agent
- Role: rates, inflation, FX
- Talks to: Signal Agents, Market Data Agent

## Market Data Agent *(new)*
- Role: fetches and validates prices, FX, macro data from S3
- Has: none
- Talks to: all strategy agents, Signal Agents

## TFSA Agent
- Role: TFSA goals, risk, allocation suggestions
- Has: Growth, Dividend, Momentum
- Talks to: Global Orchestrator, Investor Profile Agent, Risk Agent

### Growth Agent
- Role: volatility, drawdown, concentration
- Talks to: TFSA Agent, Market Data Agent, Signal Agents

### Dividend Agent
- Role: dividend history, yield, income stability
- Talks to: TFSA Agent, Market Data Agent, Signal Agents

### Momentum Agent
- Role: momentum signals, backtesting
- Talks to: TFSA Agent, Market Data Agent, Signal Agents

## RRSP Agent
- Role: retirement horizon, risk, suggestions
- Has: Preservation, Bond, Index *(new)*
- Talks to: Global Orchestrator, Investor Profile Agent, Risk Agent

### Preservation Agent
- Role: capital protection, low volatility
- Talks to: RRSP Agent, Market Data Agent, Signal Agents

### Bond Agent
- Role: yield, duration, interest-rate risk
- Talks to: RRSP Agent, Market Data Agent, Signal Agents

### Index Agent *(new)*
- Role: broad-market ETFs, diversification, fees
- Talks to: RRSP Agent, Market Data Agent, Signal Agents
