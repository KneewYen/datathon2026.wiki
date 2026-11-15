# Technologies

**Design principle:** a language model never produces a number. Financial figures and verdicts come from deterministic code. Models only score headlines, write explanations, or choose which lookup to run.

## Stack

| Layer | Technology | Used for | Why |
| --- | --- | --- | --- |
| Web app | Next.js 16, React 19, TypeScript, Tailwind CSS 4 | Persona selection, Holdings panel with a Buy/Sell popup, chat, execution trace, English and French UI | Fast to build and typed end to end; a missing French string fails the build |
| API | FastAPI, Pydantic, Python 3.12 | Chat, trade check, live analysis, sentiment and market endpoints | Validated requests and automatic API docs; same language as the Lambda code |
| Agents | Five Amazon Bedrock AgentCore runtimes built with the Strands Agents SDK: Orchestrator, Intake, Market, Classifier, Explainer | Every call goes to the Orchestrator, which routes it to the owning agent and records a visible trace | Delegation can be inspected per runtime; agents plan and route, they do not calculate; Market and Classifier preload independent answers |
| Agent connector | MCP server (remote connector), FastAPI `POST /persona` | Receives the persona your own AI agent (Claude, Muse, Dots) produces | Your agent calls a typed tool; no copy-paste, and the schema rejects invalid input (planned) |
| Calculation | AWS Lambda (Python 3.12) | Returns, volatility and drawdown for the live analysis scenario | A bounded, auditable, least-privilege calculator over versioned data |
| Verdict engine | Pure Python (`sell_guard`, `sentiment_tools`, `backtest`) | Panic sell, buying after a drop and the other verdicts from price, volume and news | Deterministic and testable; written to run in Lambda, and run in the backend today (labelled `local-engine`) |
| Storage | Amazon S3 (private, encrypted, versioned) | Starter dataset (prices, FX, macro, dividends) with checksums | Reproducible, tamper-evident data |
| Language model | Amazon Bedrock, Amazon Nova Lite (`us.amazon.nova-lite-v1:0`), Converse API | Scoring headlines, writing the explanation, choosing sentiment lookups | Managed, no servers or GPUs, scoped IAM access, cheap enough for many short prompts |
| Infrastructure | AWS SAM / CloudFormation, IAM, CloudWatch Logs | Deploy the bucket, function, role and log group; correlated request logs | Repeatable setup with minimum permissions |
| Data | Starter dataset, simulated market-change dataset with scored headlines, optional NewsAPI | Prices, volumes, news tone | Real prices with controlled simulated news so the demo is reproducible |
| Quality | pytest, Python unittest, ESLint, TypeScript, GitHub Actions | Backend, Lambda and frontend checks | Catches regressions in the verdict rules and the translations |

## Connecting your AI agent *(planned)*

Your everyday AI agent stays outside the app. It reaches the app through an **MCP connector**.

```mermaid
sequenceDiagram
  actor You
  participant AI as Your AI agent<br/>(Claude · Muse · Dots)
  participant MCP as App MCP server<br/>(connector)
  participant API as FastAPI<br/>POST /persona
  participant DB as Account dataset
  participant IN as Intake agent

  You->>AI: "Give me a persona based on my profile"
  AI->>MCP: tool call submit_persona({risk, horizon, goals})
  MCP->>API: forward JSON
  API->>API: validate schema (Pydantic)
  API->>DB: save persona on your account
  DB->>IN: persona
  IN->>IN: apply TFSA / RRSP / non-registered rules
  API-->>AI: confirmed
  AI-->>You: "Persona saved"
```

1. **Connector:** the app exposes a remote MCP server. You add its URL to Claude (or another MCP-capable agent) once and sign in.
2. **Prompt:** you ask your agent for a persona based on your profile.
3. **Tool call:** the agent calls a typed tool, for example `submit_persona`, with structured JSON such as `{ "risk": "low | mid | high", "horizon": "...", "goals": [...] }`.
4. **Forward:** the MCP server sends it to the FastAPI backend (`POST /persona`).
5. **Validate and store:** Pydantic rejects anything outside the schema. The persona is saved as the dataset attached to your account, and the Intake agent applies the account rules (TFSA, RRSP, non-registered).

- **Authentication:** the connector requires sign-in so nobody else can overwrite your persona.
- **Never trusted:** the agent's JSON is validated like any other input.
- **Fallback:** if an agent does not support MCP, a REST webhook or a paste-JSON box sends the same payload to the same endpoint.
- **Status:** not built yet. Support for Muse and Dots has to be confirmed.

## What the model does and does not do

- **Scores each headline once, offline:** a sentiment from -1 to +1, whether the news is about the company or the whole market, and a topic category. The results are saved, so no model runs at trade time.
- **Writes the explanation** for the live analysis. The answer is rejected if it contains any digit or cites evidence that does not exist.
- **Chooses which ticker to look up** through one allowed tool. The lookup returns saved evidence and the answer may contain no digits.
- **Never** decides a verdict, calculates a metric or predicts a price.
- **Why Nova Lite and not RoBERTa or FinBERT:** a general model with a short prompt needs no labelled training data, hosting or GPU, and gives a score, scope and category in one call. There is no labelled finance news set in the project to train or fairly evaluate a classifier. A model like FinBERT could be swapped in later by changing only the scoring script.

## How a buy or sell is classified

1. **Signals:** price drop or rise, volume against the typical level, rebound, the share of tracked holdings also falling, the share of company-specific news, recency-weighted sentiment and peer sentiment.
2. **Scores:** these roll up into three scores: company-driven, market-driven and hype.
3. **Verdict:** nothing is flagged unless volume is at least 1.5 times normal and the price moved at least 3%. A sell becomes a panic sell, a reasoned sell or unclear. A buy becomes buying after a market-wide drop, buying out of excitement, or buying into bad company news.
4. **Emotion and persona layer:** rule tables turn the verdict into plain wording about the feeling (fear, excitement, the pull of a bargain) and adjust it for the investor's risk, horizon and goal.

See [Trade Check](Trade-Check-and-Sentiment) for the flow.

## Validation

- Tests: backend 69, Lambda 36; TypeScript and ESLint clean.
- A grid search over the three verdict thresholds against 33 labelled simulated cases found the current values already classify all 33 and sit in the most robust region, so they were left unchanged. No model is trained or fine-tuned.
- A backtest of verdicts against the following price move held 41 of 44 testable verdicts. The data is simulated and covers a few days, so this checks the logic, not predictive skill.

## Limits

- No price forecasts; the app says so on screen.
- The multi-model voting and the Bedrock chat bridge are tested with fake clients, not run live.
- Persona stances and the plain-language cutoffs are rules of thumb, not tuned values.
