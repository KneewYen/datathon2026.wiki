# Architecture

**One use case:** stop an emotional trade before it happens.

```mermaid
flowchart TD
  AI["🤖 Your everyday AI agent<br/>Claude · Muse · Dot"] -->|"simple persona: low / mid / high risk<br/>+ simple output"| DS[("📄 Persona dataset<br/>attached to your account")]
  DS --> ACC["🏦 Account<br/>TFSA · RRSP · Non-registered"]
  ACC -->|"account type tweaks the persona<br/>e.g. RRSP → lower risk"| PER["Adjusted persona"]

  TR["💸 You place a trade<br/>Buy / Sell"] --> SIM
  M1[("Market data 1<br/>current")] --> SIM
  M2[("Market data 2<br/>market change")] -->|"Refresh market"| SIM
  PER --> SIM["⚡ Simulation + calculation<br/>AWS Lambda · deterministic"]

  SIM --> SENT["🧠 Sentiment / emotion score<br/>fundamental · emotion · hype"]
  SENT --> POP["🔔 Pop-up<br/>short score + warning"]
  POP -->|"see full detail"| CHAT["💬 Chatbot<br/>full explanation + evidence"]
```

## Steps
1. **Connect your AI agent:** Claude, Muse or Dot gives a simple persona (low, mid or high risk) and a simple output. That output becomes a dataset attached to your account.
2. **Account type adjusts the persona:** the same persona is tweaked by the account. TFSA, RRSP or Non-registered. For example, RRSP lowers the risk.
3. **You trade:** the simulation compares the two market datasets, *current* and *market change*. **Refresh market** loads the second one and changes the data.
4. **Classify sentiment:** the change is used in the calculation to score how emotional the move is (company-driven, market-driven, hype).
5. **Pop-up:** shows your emotion as a short score, to save you from the wrong action.
6. **Chatbot:** open it to see the full details and evidence.

## Components
| Part | Role |
|---|---|
| Next.js frontend | Account, trade, pop-up, chatbot |
| FastAPI backend | Orchestrates the flow |
| AWS Lambda | All numbers and scores, deterministic |
| Amazon S3 | Market datasets and persona dataset |
| Amazon Bedrock | Scores headline sentiment, writes the chat explanation |

- Numbers come from Lambda, never from the LLM
- Simulated only, no brokerage or real trades

See [Trade Check](Trade-Check-and-Sentiment) for the scoring and [Agents](Agents) for the agent roles.

## Status
- Built: two datasets and refresh, trade check and sentiment scoring, holdings UI, chatbot, TFSA / RRSP accounts.
- Not yet: connecting an external AI agent to produce the persona, account type changing the risk, the pop-up.
