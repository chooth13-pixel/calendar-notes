---
name: sync-rule
description: Find outdated wording in CLAUDE.md and the project skills after a rule changes. Use when the user changes a rule or moves where something lives, for example "decisions now live in the phase docs", or asks to check that the rules and skills still agree.
---

# Sync rule

> Copied on 2026-12-21 from the project's skills.

Check that `CLAUDE.md` and every project skill still agree with a changed rule. The user describes the rule. If it's unclear what changed, ask before searching.

## Steps

1. **Pin down the change.** State in one line what the rule was and what it is now.
2. **Search.** Look through `CLAUDE.md`, every `SKILL.md` under `.claude/skills/`, and every file in `.claude/agents/`. Look for the old wording, and for steps or paths that rely on the old rule.
3. **Check paths too.** Flag any file or folder path in those files that doesn't exist on disk.
4. **Label each mismatch.** Mark it "blocker" if it would stop a task or make the build fail. Otherwise mark it "non-blocker" (cosmetic, rare, or covered by a later task), with a short reason.
5. **Report.** List each mismatch with `file:line`, its label, and a short note on what's out of date. If there are none, say so.
   - **Exception:** list every mismatch at once, although `CLAUDE.md` (Issues) brings issues up one at a time.
   - Then ask what to do about the mismatches, following Questions in `CLAUDE.md`.

## Rules

- Report only. Don't edit anything unless the user asks.
- Don't use git in this skill.
- Keep the report short and in plain language, per the Tone rule in `CLAUDE.md`.
