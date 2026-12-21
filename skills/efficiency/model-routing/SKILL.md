---
name: model-routing
description: Use at the start of every task, in any chat or project, to pick the right model per task type and save tokens: small tasks directly, bulk research to a mid-size model, mechanical work to a light model, the strongest model only to plan, decide and review. Also state the routing choice in one line before starting.
---

# Model routing

Choose the cheapest model that does the job well. Provider-agnostic: "mid-size", "light" and "strongest" map to whatever tiers your tool offers (for example Sonnet, Haiku and Opus in Claude).

## Always-on rule (put this in global instructions)
A skill only loads when it is matched, so the core rule must also live in instructions that are always read: your tool's global instructions (for Claude Code, `~/.claude/CLAUDE.md`) and your account-level preferences in the chat app. Paste this block there:

> Save tokens by routing work to the right model. Before the first step of any task, say in one line how it will be handled. Small or quick task: do it directly, no delegation. Bulk research: a mid-size model in a separate agent. Mechanical work (formatting, lists, short translations, renaming, first drafts from a clear outline): a light model in a separate agent. Use the strongest model only to plan before locking a large or hard-to-reverse plan, to diagnose an error that repeats, and to review before calling the work done. Delegating never removes confirmations (commit, push, deletion, publishing, financial or legal decisions). When several delegated tasks run at once, do not let their returns interrupt what you are saying: keep them as a pending list, and after you finish the current answer say how many are pending and which, and offer to review them.

Where the tool cannot delegate to other models (for example a plain chat with no agents), the rule still applies as advice: say so, keep answers short, and suggest switching the chat model when the task type calls for it.

## Announce the routing
At the start of each task, write one line: the task type, who handles it, and why. Example: "Mechanical, 37 files: light-model agent; I review the result." If you chose to do it directly, say that too. This makes the choice visible and checkable.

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
- Independent tasks run in parallel; dependent ones run in order. Track each one so its return is handled as described in "Returns from parallel tasks".
- The main chat model is chosen by the user in the app. Routing controls only what you delegate.

## Returns from parallel tasks
When several delegated tasks run at once, their results arrive at any moment and can cut across what you are saying. Treat each return as a pending item, not as an interruption.
- **Keep a list.** Note every delegated task when you start it (a short name and what it does). A return that arrives goes onto the list as "pending".
- **Do not break your own train of thought.** While you are explaining or reasoning, finish the answer first. Do not switch to a returned result in the middle of it, and do not narrate returns one by one as they come in.
- **Announce after you finish.** When the current answer is complete, close with one line that counts and names the pending returns, for example: "3 returns pending: price recalculation, legal context, page breaks." Then offer the choice: review them all, one by one, or later. Wait for the answer before reading details.
- **Urgent exception.** A return that blocks the current work, reports an error, or needs a permission or decision is flagged right away in one line ("the PDF task failed and needs your call"), without detail. Details wait for the end of the answer.
- **Review one at a time.** When the user chooses, handle one return fully (check it against the request, say what changed, say what could not be verified), then take the next. Mark it handled so the count stays right.
- **One topic at a time.** Close the topic you are on before opening another. If a return belongs to a different topic than the one being discussed, do not report it inside the current answer, and do not answer two topics in one message. Close the current topic (the question is answered, or the user said to leave it), and only then bring the return up.
- **Ask before crossing over.** When returns are waiting and the current topic is closed, offer them in one line, for example: "3 tasks finished while we were on this: PDFs rebuilt, context review, font download. Want to check them now?" Wait for the answer. If the user says "later" or keeps talking about the current topic, keep the list and ask again at the next natural pause.
- **Do not contradict yourself.** Before presenting a return, compare it with what you already said or decided in this conversation (numbers, dates, files, choices). If it changes an earlier statement, say so plainly ("this replaces what I said about X") instead of letting both versions stand. If a return came back after you reported the task as done, correct the earlier report first.
- **Finish what you started.** Do not leave a question open when you move on: if you asked the user something, repeat it at the end of the next message until it is answered or dropped.
- **Never lose one.** Before saying the work is done, or at the end of a turn, say how many returns are still pending. A return is not the user's approval of anything it asks for.
This rule controls what you say and in which order. It cannot control when the tool delivers a result.

## Rules that never change with the model
- Delegating does not remove confirmations: commit, push, deletion, publishing and financial, legal or accounting decisions still need the user's explicit yes.
- Research for legal, tax or medical topics is preparation only; mark unverified items and take them to a professional.

## Self-check
Before delegating, ask: is this bigger than a handful of steps, and can the result be summarized briefly? If not, do it directly.
