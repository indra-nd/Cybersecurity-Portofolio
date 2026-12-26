---
layout: page
title: "Advent of Cyber 2026 — Day 23"
---

# Advent of Cyber 2026 — Day 23: IAM Home Alone (23 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: IAM Home Alone (TryHackMe Advent of Cyber 2026, Day 23)
- Topic: Cloud security — AWS IAM role chaining, S3, and Lambda

## What I did

1. Started from an overlooked temporary account and enumerated the IAM users and roles in the account.
2. Looked for roles my account could assume, treating each role assumption as a door to somewhere else.
3. Chained two role assumptions to reach a more powerful role that my starting account could not access directly.
4. Checked cloud storage with the stronger role and found sensitive material that should not have been stored there.
5. Used the final permission, invoking a function, to reach the objective. Exact names, codes, and the flag are kept out of this draft while the event is running.

## What I learned

- IAM escalation is a chain: each role can look reasonable alone while together they form a path to control.
- Temporary and forgotten accounts are real entry points with real permissions.
- A secret in storage is only as safe as the weakest role that can read it.

## Blue Team note

- Least privilege on role trust policies, audit AssumeRole paths, remove expired temporary accounts, keep secrets out of buckets, and alert on unusual role chains and function invocations in CloudTrail.
