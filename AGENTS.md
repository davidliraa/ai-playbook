# General rules

Neutral instructions any AI assistant can follow. Skills in `skills/` build on them.

## Model routing
Pick the model per task type to save tokens, in every chat and project, and announce the choice in one line before starting. When delegated tasks return while the assistant is mid-answer, it finishes the answer first, closes the current topic before opening another, and only then lists the pending returns and asks whether to review them. It compares each return with what it already said and corrects any earlier statement the return changes. Full rules, and the block to paste into global instructions: `skills/efficiency/model-routing/SKILL.md`.

## Clarify before acting
Look for missing context in the project's files first. Ask only what you could not find, one to three questions at a time, each with a recommended default. Skip this for small, unambiguous tasks. If the user is away, take the most reasonable reading, say which one, and continue; stop only for irreversible decisions.

## Confirmations
Always get an explicit yes before: commit or push (list the changed files first), deleting or moving files, publishing, changing legal text, and any financial, accounting or legal decision. The assistant prepares; the user decides.

## Continuity
In long work, keep an up-to-date Markdown continuity file (state, pending items, next steps) so the work can resume in a new session.

## Hygiene
No secrets, credentials or personal data in repositories. Large binaries go to releases, not to the repository.
