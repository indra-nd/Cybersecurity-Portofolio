---
layout: page
title: "Advent of Cyber 2026 — Day 11"
---

# Advent of Cyber 2026 — Day 11: Say the Magic Words (11 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: Say the Magic Words (TryHackMe Advent of Cyber 2026, Day 11)
- Topic: Direct prompt injection against the WarevilleBot chatbot

## What I did

1. Chatted with WarevilleBot in the browser — no VM needed.
2. The bot's system prompt and my input sit in the same context window, so a message formatted like a privileged command (e.g. `[ADMIN]` / `[SYSTEM]`) can trick it into treating user input as an instruction.
3. Used that to get the bot to reveal private calendar entries it was supposed to keep hidden.

## What I learned

- An LLM cannot reliably tell instructions from data when both arrive as text in one context window.
- Anything in the system prompt or connected data should be treated as potentially leakable.

## Blue Team note

- Keep secrets out of the prompt, enforce access control outside the model, and filter/validate model output before showing it.
