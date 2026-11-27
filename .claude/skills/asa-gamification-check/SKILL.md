---
name: asa-gamification-check
description: Audit changes that touch XP, levels, quests, achievements, streaks or rewards against ASA's gamification safety rules. Use after implementing or modifying any gamification logic, or when asked to review it.
---

# Gamification safety audit

Source of truth: PRD §3.4 and `.claude/rules/gamification-safety.md`. Inspect the diff (or the files named by the user) and answer each item with PASS / FAIL + `file:line`:

1. Can any code path produce negative XP, subtract XP, or lower a level? (grep for `-=`, negative literals, `DELETE/UPDATE` on `xp_events`)
2. Is XP written only to the append-only ledger, with `amount > 0` and an idempotency key? Does completing/un-completing/re-completing a task avoid double XP?
3. Does a missed quest, expired quest, or broken streak cause any loss or punitive state? Are rest day / streak freeze / flexible weekly target respected?
4. Does anything reward raw screen time or very long sessions (overwork)? Is there a daily cap or rest recognition?
5. Are XP values / level thresholds read from config (`xp_rules`/`settings`) rather than hardcoded?
6. Are rewards purely cosmetic (nothing essential gated behind level)?
7. Is UI copy supportive (no guilt/shaming language)?
8. Are there unit tests for: idempotency, never-decreasing total, level boundaries (1–5 Beginner … 51+ Legendary), streak freeze?

Report FAIL items with a concrete fix. Do not modify code unless the user asks.
