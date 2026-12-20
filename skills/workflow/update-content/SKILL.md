---
name: update-content
description: Use when updating any Git-versioned content project (books, guides, docs): clarify gaps first, apply the change, validate, list files, ask before committing, update the continuity file.
---

# Update content (generic workflow with a clarify-first step)

Project-specific details (paths, build and validation commands, content rules, languages) live in a config file inside the project, such as `PROJECT.md` or `CONTINUE.md`. Read it first and follow it. Reply in the user's language, short and plain. General rules are in `AGENTS.md`.

## 0. Clarify first

1. Read the continuity and config files, plus only the files the task touches.
2. List what is still unknown and would change the result: scope, target files, audience, language versions, constraints, what counts as done.
3. Ask only about what you could not find, one to three questions at a time, each with a recommended default.
4. Skip this step for small, unambiguous tasks. If the user is away, take the most reasonable reading, say which, and continue.
5. Restate the plan in one or two lines before executing.

## 1. Choose the model by task type
Apply `skills/efficiency/model-routing/SKILL.md`.

## 2. Apply
Change only what changed. Keep parallel versions (languages, formats) in sync. Follow the project's content rules.

## 3. Validate
Run the project's validation or build command and fix problems before moving on.

## 4. Sync (if the project keeps a local copy)
Copy changes without deleting anything. Obsolete files go to `_to_delete/`.

## 5. Commit with confirmation
Run `git status --short`, list the changed files, ask whether to push, and commit only after an explicit yes. Short commit message. Large binaries go to Releases.

## 6. Close
Update the continuity file. Answer in two or three sentences: what changed and what depends on the user.
