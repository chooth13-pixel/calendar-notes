---
name: rename-term
description: Rename a term across the design docs, and optionally the project repos, while keeping each sentence's meaning. Use when the user asks to replace a word or phrase with another in the design docs or the repos' docs and comments, for example "use config instead of wiring" or "rename stand-in to mock, repos too".
---

# Rename term

> Copied on 2026-12-21 from the project's skills.

Replace an old term with a new one, keeping what each sentence means. The user gives the old and new terms. If either is missing, ask for it.

**Scope:** the design docs by default. If the user names the repos, for example "repos too", "--scope repos" or "everywhere", also cover the project repos (`web`, `gitops`, `infra`, `platform`): their docs, such as `README.md` and `TESTS.md`, and the comments in their code and scripts. If only the repos are named, cover only the repos.

## Steps

1. **Find every use.** Search the scope, including subfolders, ignoring case. In the design docs, search all Markdown files. In the repos, search every tracked file, but skip `.git`, `node_modules` and vendored code such as git submodules (for example the bats folders). Include word forms (plural, verb, capitalized) and any headings or anchor references such as `#old-term`.
2. **Read each use in context.** Read the whole sentence and its section, not just the matching word.
3. **Reword rather than blindly swap.** Pick the form of the new term that fits the sentence, and fix the grammar around it. For example, "wired the same way" becomes "configured the same way", and "a stand-in for curl" becomes "a mock of curl".
4. **Keep the meaning.** After the change, the sentence must say the same thing as before. If the new term would change, narrow or widen the meaning, don't force it. Leave that sentence as it is, and list it in the report with a suggested wording for the user to decide on.
   - **Exception:** suggest a wording, although `CLAUDE.md` (Suggestions) doesn't suggest changes.
5. **Skip unrelated uses and names.** If the old term means something else in a sentence, leave it and list it in the report. In the repos, change only prose: docs and comments. Leave names as they are, such as file and folder names, functions, variables and command options, and list them in the report.
6. **Check consistency.** In the design docs, update headings, references, the overview's glossary and any other doc that repeats the term. Don't add new glossary entries unless the user asks. In the repos, follow Public docs and Code comments in `CLAUDE.md`.
7. **Search again.** Confirm that the only uses left are the ones deliberately skipped. When the repos are in scope, run their script tests to confirm nothing broke.

## Report

Tell the user, in plain and short language:
- Each changed line as `file:line`, with its old and new wording.
- Any sentence left unchanged, with the reason and a suggested wording.
- Any names left unchanged in the repos.
- The result of the final search, and of the script tests when the repos were in scope.

## Rules

- Don't use git in this skill.
- Keep the design docs high-level, and don't add new content beyond the rename.
- In the repos, change docs and comments only, never code behavior.
