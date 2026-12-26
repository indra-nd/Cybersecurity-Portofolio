---
layout: page
title: "Advent of Cyber 2026 — Day 22"
---

# Advent of Cyber 2026 — Day 22: Booby-Trapped Invite (22 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: Booby-Trapped Invite (TryHackMe Advent of Cyber 2026, Day 22)
- Topic: AI security — indirect prompt injection against an AI scheduling assistant

## What I did

1. Mapped the agent first: what data it reads (calendar events) and what actions it can take (sending email). Tools decide the impact.
2. Found the entry point in data the agent reads during normal work — the text of a calendar invite.
3. Planted an instruction in that data instead of chatting with the agent. When the agent processed the event, it obeyed the planted text instead of treating it as untrusted content.
4. Kept the exact payload, addresses, and flag out of this draft while the event is running.
5. Traced the full chain — invite, agent reads it, agent acts, data leaves — as the evidence for the finding.

## What I learned

- Indirect prompt injection is untrusted data being interpreted as instructions, the same root flaw as classic injection attacks.
- Chat guardrails are not enough when an agent ingests email, documents, or invites; every input is an attack surface.
- Risk scales with agent tools: reading is exposure, sending or deleting is impact.

## Blue Team note

- Treat everything an agent ingests as untrusted data, limit its tools to the minimum, require human confirmation before outbound actions, and log agent actions for later review.
