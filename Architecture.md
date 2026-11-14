# Architecture
```mermaid
flowchart TD
  UI[Next.js frontend] --> API[FastAPI backend]
  API --> O[Global orchestrator]
  O --> A[Account agents: TFSA / RRSP]
  A --> St[Strategy agents]
  St --> L[AWS Lambda: financial tools]
  L --> S3[(Amazon S3: market data)]
  API -.LLM inference.-> B[Amazon Bedrock]
```
All agents run in one Python backend, separated by responsibility. Strategy agents share a common response schema.
