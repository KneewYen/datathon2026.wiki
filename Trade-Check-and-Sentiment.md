# Trade Check & Sentiment

How a buy or sell is analyzed and turned into a signal.

```mermaid
flowchart LR
  U[User picks Buy / Sell on a holding] --> API["/api/trade-check"]
  API --> SG[Sell-Guard · deterministic]
  PX[(Prices + volume<br/>current → market change)] --> SG
  NW[(Headlines scored by Bedrock<br/>sentiment + scope)] --> SG
  SG --> SC[3 scores<br/>fundamental · emotion · hype]
  SC --> V[Verdict + 0–100 score + evidence]
  V --> UI[Holdings card]
```

## Flow
1. **Market change:** *Refresh* loads the second dataset as the live market.
2. **Signals per ticker:** drop / rise vs last pre-event close, volume vs typical, share of tickers falling together, headline scope and sentiment.
3. **Scores (0–1):**
   - **Fundamental:** company-driven (company headlines, negative sentiment, no rebound)
   - **Emotion:** market- or crowd-driven (market headlines, breadth, volume spike)
   - **Hype:** rally fuelled by enthusiasm (upbeat sentiment, volume, size of rise)
4. **Verdict** (only if volume ≥ 1.5× normal and move ≥ 3%):

| Action | Verdicts |
|---|---|
| Sell | `evidence_supported` · `panic_risk` · `mixed` · `no_signal` |
| Buy | `chasing_risk` · `falling_knife` · `dip_with_context` · `mixed` · `no_signal` |

## Sentiment
- Each headline is scored **once, ahead of time** by Bedrock (`scripts/score_news_sentiment.py`): sentiment −1…+1 and scope `company` / `market`.
- Scores are evidence only. No model runs at request time and the LLM never creates a number.

## Where AI is used
| Step | Engine |
|---|---|
| Headline sentiment + scope | Bedrock (precomputed) |
| Scores + verdict | Deterministic code (same module runs in Lambda) |
| Scenario explanation | Bedrock Explainability Agent, no digits |
| Persona / account rules | Governance Agent (deterministic) |

## Status
- Built: trade check API, holdings UI, scored headlines, governance rules.
- Not yet: persona and account type feeding the trade signal, chat calling the trade check, notification popup with a short number.
