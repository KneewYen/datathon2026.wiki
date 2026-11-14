# Architecture

## System Architecture

```mermaid
flowchart TD
  FE["🖥️ Next.js Frontend<br/>Chat · Persona · Horizons · Strategies · Dashboards"]

  subgraph BE["FastAPI Backend: orchestration + business logic"]
    O["Global Orchestrator<br/>Understands · Routes · Synthesizes"]
    LT["Long-Term · Amira<br/>Growth · Crypto · Momentum"]
    MT["Mid-Term · Mateo<br/>ESG · Dividend · Balanced Index"]
    ST["Short-Term · Robert<br/>Preservation · Bond · Quality"]
    O <--> LT & MT & ST
  end

  BR["🧠 Amazon Bedrock<br/>LLM for all agents"]
  LA["⚡ AWS Lambda<br/>Financial calculations"]
  S3[("🗄️ Amazon S3<br/>Prices · FX · Macro · Outputs")]

  FE <--> BE
  BE <--> BR
  BE <--> LA
  LA <--> S3
```

- **Frontend ↔ Backend:** user question in, answer + metrics + trace out
- **Backend → Bedrock:** agent reasoning
- **Backend → Lambda:** approved calculations only
- **Lambda → S3:** reads market data
- All agents in one Python backend, split by role
- Numbers come from Lambda, never from the LLM
- Simulated only, no brokerage or real trades

See [Agents](Agents) for how agents talk to each other.
