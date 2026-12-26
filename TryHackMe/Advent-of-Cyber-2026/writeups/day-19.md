---
layout: page
title: "Advent of Cyber 2026 — Day 19"
---

# Advent of Cyber 2026 — Day 19: Battle Plan (19 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: Battle Plan (TryHackMe Advent of Cyber 2026, Day 19)
- Topic: Offensive fundamentals — running an authorised assessment from a signed brief, with scope, evidence, and safe proof

## What I did

1. Read the signed brief first: the goal, what was in scope, what was out of scope, and the stop condition. Only the training controller was authorised, so the production grid, resident accounts, and hospital, bank, and school systems stayed untouched.
2. Followed the method in order — confirm permission, define the goal, gather information, build and test a path, prove impact safely, then restore, stop, and report.
3. Built the attack path from evidence instead of guessing: reconnaissance on the training portal, the approved test account, and harmless test signals to the approved listener to confirm reachability.
4. Proved the risk with the smallest reversible action the brief allowed, restored the service straight after, and stopped once the proof was recorded.
5. Wrote the finding in five parts — finding, evidence, impact, recommendation, and limitation — claiming only what the evidence actually showed.

## What I learned

- Scope is the line between a security test and an unauthorised attack. Finding a way into an out-of-scope system is a reason to stop and report, not to follow it.
- Good proof is proportionate and reversible: the smallest action that answers the owner's question, then restore and stop.

## Red Team note

- Every step of an attack path should be justified by evidence gathered inside the authorised scope, and the report should state its limitations honestly.
