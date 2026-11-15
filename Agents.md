# Agents

## Agent Architecture

```mermaid
flowchart TD
  U[User / Frontend] --> O[Global Orchestrator]
  O <--> P[Investor Profile]
  O <--> KB[(Knowledge Base)]
  O <--> G[Governance]
  O <--> X[Explainability]
  G <--> P
  G <--> R[Risk]
  G -- user approves --> AC[Account Creation]
  AC --> LT & MT & ST

  O --> LT[Long-Term · Amira]
  O --> MT[Mid-Term · Mateo]
  O --> ST[Short-Term · Robert]
  ST <--> G

  LT --> Gr[Growth]
  LT --> Cr[Crypto]
  LT --> Mo[Momentum]
  MT --> ES[ESG]
  MT --> Dv[Dividend]
  MT --> BI[Balanced Index]
  ST --> Pr[Preservation]
  ST --> Bo[Bond]
  ST --> Qu[Quality]

  LT & MT & ST <--> R

  Te[Technical Signal] --> Gr & Cr & Mo
  Ma[Macro Signal] --> Dv & BI & Pr & Bo
  Se[Sentiment Signal] -.-> Gr & Qu

  MD[(Market Data · S3)] --> Te & Ma & Se & R

  X -. reads outputs .-> LT & MT & ST
```

**Question flow:** User → Orchestrator → Knowledge Base → owning agent (e.g. Macro Signal, Risk) → Explainability → User

**Account flow:** User → Orchestrator → Investor Profile recommends → Governance → user approves → Account Creation → Horizon agent

## Global Orchestrator
- Role: understands the question, routes it to the right horizon, combines results
- Has: Long-Term, Mid-Term, Short-Term Agents
- Talks to: Frontend, Investor Profile, Governance, Explainability

## Investor Profile Agent
- Role: risk, horizon, goals, preferences
- Recommends account type and risk (e.g. short term → Non-registered, Conservative)
- Maps: Amira → Long, Mateo → Mid, Robert → Short
- Talks to: Global Orchestrator, Governance, all horizon agents

## Governance Agent
- Role: checks output against the profile and simulation rules
- Flags conflicts (e.g. Robert wants a hyped stock)
- Talks to: Global Orchestrator, Investor Profile, Risk

## Account Creation Agent
- Role: creates a simulated account after user approval
- Assigns it to a horizon agent based on chosen risk
- Talks to: Governance, horizon agents

## Knowledge Base *(tool)*
- FAQ answers (recession, rates, crypto, ESG, account types…)
- Each entry points to the agent that owns it

## Explainability Agent
- Role: cites data, assumptions, limitations, uncertainty
- Builds the execution trace shown to the user
- Talks to: Global Orchestrator, all agents (reads their outputs)

## Risk Agent
- Role: volatility, drawdown, VaR, concentration
- Serves: all horizon agents, Governance

## Market Data Agent
- Role: prices, FX, macro, dividends from S3
- Talks to: Signal Agents, Risk, all strategy agents

## Signal Agents
### Technical Signal Agent
- Role: trends, moving averages, RSI
- Serves: Growth, Crypto, Momentum

### Macro Signal Agent
- Role: rates, inflation, FX
- Serves: Dividend, Balanced Index, Bond, Preservation

### Sentiment Signal Agent
- Role: news and market mood
- Serves: Growth, Quality
- Headlines scored by Bedrock (sentiment + scope), feeding the [Trade Check](Trade-Check-and-Sentiment)

---

## Long-Term Agent (15+ yrs) · Amira
- Role: aggressive growth, keeps diversification
- Has: Growth, Crypto, Momentum
- Talks to: Global Orchestrator, Investor Profile, Risk

### Growth Agent
- Role: AI and high-growth stocks (NVDA, SHOP, TSLA…)
- Uses: Technical, Sentiment, Risk

### Crypto Agent
- Role: BTC, ETH, capped position size
- Uses: Technical, Risk

### Momentum Agent
- Role: trend-following, backtesting
- Uses: Technical

## Mid-Term Agent (8–12 yrs) · Mateo
- Role: balanced growth and stability, ESG
- Has: ESG, Dividend, Balanced Index
- Talks to: Global Orchestrator, Investor Profile, Risk

### ESG Agent
- Role: ESG screen, excludes controversies (ESGV)
- Uses: Risk
- Needs ESG data beyond starter dataset

### Dividend Agent
- Role: dividend yield, income stability
- Uses: Macro (rates)

### Balanced Index Agent
- Role: broad-market ETFs + bonds mix (XIU, SPY, AGG)
- Uses: Macro, Risk

## Short-Term Agent (3–5 yrs) · Robert
- Role: preserve capital, some growth
- Has: Preservation, Bond, Quality
- Talks to: Global Orchestrator, Investor Profile, Risk, Governance

### Preservation Agent
- Role: capital protection, gold, short bonds (GLD, ZST)
- Uses: Risk, Macro

### Bond Agent
- Role: yield, duration (XBB, AGG, TLT)
- Uses: Macro (rates)

### Quality Agent
- Role: established blue chips (RY, JNJ, PG)
- Uses: Risk, Sentiment
