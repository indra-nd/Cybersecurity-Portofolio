---
layout: page
title: "Advent of Cyber 2026 — Day 2"
---

# Advent of Cyber 2026 — Day 2: Key Under the Mat (2 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: Key Under the Mat (TryHackMe Advent of Cyber 2026, Day 2)
- Topic: Weak passwords and how they get broken

## What I did

1. Looked at how the elf account on SleighTrack was compromised: its password was easy to guess, like `santa`, `snowflake123`, and `wareville1`.
2. Walked through the attack paths: brute force, dictionary attack, and credential stuffing when the same password is reused across accounts.

## What I learned

- A strong password is long, random, and unique per account — stored in a password manager.
- Add MFA, so a leaked password alone is not enough to take over the account.

## Blue Team note

- Enforce long, unique passwords plus MFA, and watch for brute-force and credential-stuffing attempts.
