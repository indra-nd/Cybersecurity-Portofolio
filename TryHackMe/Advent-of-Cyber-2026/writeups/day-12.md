---
layout: page
title: "Advent of Cyber 2026 — Day 12"
---

# Advent of Cyber 2026 — Day 12: Last Cookie Standing (12 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: Last Cookie Standing (TryHackMe Advent of Cyber 2026, Day 12)
- Topic: Race condition (TOCTOU) in Wareville's Incident Review Portal

## What I did

1. One report should only ever produce one investigation token.
2. The backend checks "has a token been issued?" and updates that state as two separate, non-atomic steps, with no locking in between.
3. Sent many POST requests to the issue-token endpoint at the same time (Python, `concurrent.futures` + `requests`), so every request read the old state and passed the check before any of them marked the report as processed — more than one token came out.

## What I learned

- This gap between checking and acting is TOCTOU: time-of-check to time-of-use.
- A check is only safe if the state cannot change between the check and the action.

## Blue Team note

- Make check-and-update atomic: database transactions, unique constraints, or locking around token issuance.
