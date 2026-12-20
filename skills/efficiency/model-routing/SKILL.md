---
name: model-routing
description: Use at the start of any multi-step task to pick the right model per task type and save tokens: small tasks directly, bulk research to a mid-size model, mechanical work to a light model, the strongest model only to plan, decide and review.
---

# Model routing

Choose the cheapest model that does the job well. Provider-agnostic: "mid-size", "light" and "strongest" map to whatever tiers your tool offers (for example Sonnet, Haiku and Opus in Claude).

## Decision table

| Task type | Who does it |
|---|---|
| Small or quick task (a few steps, one file, a short answer) | The current model, directly. No delegation: handing it off costs more than doing it. |
| Bulk research (many searches, reading many pages, comparing sources) | A mid-size model in a separate agent, run in the background when possible. It returns a short summary, not raw material. |
| Mechanical work (formatting, checking lists, short translations, first drafts from a clear outline, renaming, simple conversions) | A light model in a separate agent. |
| Planning, trade-off decisions, final review | The strongest model, only at the three moments below. |

## The three moments for the strongest model
1. Before locking a plan, when the work is large, expensive to redo, or hard to reverse.
2. When the same error happens a second time. Stop retrying and have the strongest model diagnose it.
3. Before calling the work done: a review of the result against the request.

Outside these moments, do not use the strongest model for routine steps.

## How to delegate well
- Give the agent a complete, standalone brief: goal, constraints, files, output format and where to write it. It does not see the conversation.
- Ask for a concise result and an explicit list of what could not be verified.
- Do not send the same question to several agents. Split by distinct topic instead.
- Independent tasks run in parallel; dependent ones run in order.
- The main chat model is chosen by the user in the app. Routing controls only what you delegate.

## Rules that never change with the model
- Delegating does not remove confirmations: commit, push, deletion, publishing and financial, legal or accounting decisions still need the user's explicit yes.
- Research for legal, tax or medical topics is preparation only; mark unverified items and take them to a professional.

## Self-check
Before delegating, ask: is this bigger than a handful of steps, and can the result be summarized briefly? If not, do it directly.
