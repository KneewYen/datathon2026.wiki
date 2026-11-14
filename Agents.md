# Agents

## Global Orchestrator
- Role: understands the question, routes it, combines results
- Has: TFSA Agent, RRSP Agent
- Talks to: Frontend, Investor Profile Agent, Risk Guard Agent

## Investor Profile Agent *(new)*
- Role: risk tolerance, horizon, goals
- Has: none
- Talks to: Global Orchestrator, TFSA Agent, RRSP Agent

## Risk Guard Agent *(new)*
- Role: checks suggestions against account limits and risk, adds disclaimers
- Has: none
- Talks to: Global Orchestrator, TFSA Agent, RRSP Agent

## Market Data Agent *(new)*
- Role: fetches and validates prices, FX, macro data from S3
- Has: none
- Talks to: all strategy agents

## TFSA Agent
- Role: TFSA goals, risk, allocation suggestions
- Has: Growth, Dividend, Momentum
- Talks to: Global Orchestrator, Investor Profile Agent, Risk Guard Agent

### Growth Agent
- Role: volatility, drawdown, concentration
- Talks to: TFSA Agent, Market Data Agent

### Dividend Agent
- Role: dividend history, yield, income stability
- Talks to: TFSA Agent, Market Data Agent

### Momentum Agent
- Role: momentum signals, backtesting
- Talks to: TFSA Agent, Market Data Agent

## RRSP Agent
- Role: retirement horizon, risk, suggestions
- Has: Preservation, Bond, Index *(new)*
- Talks to: Global Orchestrator, Investor Profile Agent, Risk Guard Agent

### Preservation Agent
- Role: capital protection, low volatility
- Talks to: RRSP Agent, Market Data Agent

### Bond Agent
- Role: yield, duration, interest-rate risk
- Talks to: RRSP Agent, Market Data Agent

### Index Agent *(new)*
- Role: broad-market ETFs, diversification, fees
- Talks to: RRSP Agent, Market Data Agent
