# Agents

> **Your AI agent can trade. PortfolioGuard makes it show its work first.**

Your everyday AI agent (Claude, Muse or Dots) sits outside the system and only sends the request in. Five agents take it from there.

## Agent Architecture

```mermaid
flowchart TD
  EX["Your AI agent<br/>Claude · Muse · Dots"] -->|request| O[Orchestrator]
  O --> IN["1 · Intake agent<br/>persona + account rules"]
  IN -->|"low / mid / high + TFSA · RRSP · non-registered rules"| O
  O --> MK["2 · Market agent<br/>before vs after snapshot"]
  M1[(Snapshot 1 · before trade)] --> MK
  M2[(Snapshot 2 · after refresh)] --> MK
  MK -->|what changed| O
  O --> CL["3 · Classifier<br/>market-driven or company-driven"]
  CL -->|"sentiment label + evidence IDs"| O
  O --> XP["4 · Explainer"]
  XP --> PU["🔔 Pop-up warning"]
  XP --> CH["💬 Chat: full detail"]
  O -->|"simulated record"| AC[(Your account)]
```

**Flow:** AI agent → Orchestrator → Intake → Market → Classifier → Explainer → Pop-up, then Chat. The trade itself is a simulated record added to the account.

## The five agents

| Agent | Type | Pitch line |
|---|---|---|
| **Intake agent** | LLM | Turns "I'm a mid-risk investor" into rules. TFSA, RRSP and non-registered accounts each get their own guardrails. |
| **Market agent** | Tool | Takes two snapshots of the market, before and after the refresh, and finds exactly what moved. |
| **Classifier** | Tool | Asks the question every panicking investor skips: is this drop about the company, or is it the whole market? |
| **Explainer** | LLM | Pauses you with a pop-up before you act, then opens the receipts in chat: every step, every source. |
| **Orchestrator** | LLM | Runs the crew in order and passes the IDs between agents. It does no calculation. |

> **Before you hit "sell", five agents check whether you're reacting to the market or to your own fear, and show you the proof.**

## Details
- **Intake:** reads the AI agent's answer, sets a low, mid or high risk persona, applies the account type rules (RRSP lowers the risk).
- **Market:** loads two versioned snapshots and reports the change. *Refresh market* loads the second one.
- **Classifier:** labels the move market-driven or company-driven and produces a market-sentiment label. See [Trade Check](Trade-Check-and-Sentiment) for the scores.
- **Explainer:** writes the short pop-up warning and the full chat detail from the classifier's evidence IDs.
- **Orchestrator:** calls the four agents in order. Every number traces to a calculation.

## What we claim
- The system reads the **market**, not you. It helps you **pause**; the human decides.
- It informs. It does not guarantee outcomes or prevent losses.
- Example numbers on slides are a sample scenario until real data produces them.

## Status
- Built: orchestration, TFSA / RRSP accounts, two-dataset refresh, sentiment scoring, explanation, chat.
- Not yet: external AI agent feeding the persona, account type tweaking risk, pop-up.
