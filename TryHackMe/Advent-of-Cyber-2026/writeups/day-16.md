---
layout: page
title: "Advent of Cyber 2026 — Day 16"
---

# Advent of Cyber 2026 — Day 16: Footprints in the Snow (16 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: Footprints in the Snow (TryHackMe Advent of Cyber 2026, Day 16)
- Topic: Linux authentication logs — spotting an SSH brute-force attack

## What I did

1. Worked through the Linux authentication log, separating normal logins from the noise.
2. Found the brute-force pattern: around 1,200 failed SSH logins from a single source, `192.168.130.54`.
3. The attempts cycled through usernames including `it-admin`, `it-backup`, and `it-support`.
4. Checked which attempts succeeded: `it-support` eventually got in, so the attack was not just noise — one account was compromised.

## What I learned

- Volume plus repetition from one source is the signature of brute force; the important question is always whether any attempt succeeded.
- Service-style account names like `it-support` are predictable targets and need stronger protection.

## Blue Team note

- Alert on repeated SSH failures from one source, enforce key-based login and MFA where possible, and lock or rate-limit after repeated failures.
