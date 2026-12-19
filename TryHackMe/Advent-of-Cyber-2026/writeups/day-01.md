---
layout: page
title: "Advent of Cyber 2026 — Day 1"
---

# Advent of Cyber 2026 — Day 1: Who's Home (1 Dec)

**Status:** Complete.

## Challenge

- Room: Who's Home (TryHackMe Advent of Cyber 2026, Day 1)
- Topic: Investigating Windows local accounts to find an unwanted guest
- Difficulty: beginner-friendly

## What I did

1. Checked all local accounts and admins in Local Users and Groups.
2. In Event Viewer, filtered the Security log by Event ID 4720 (new account created) to find new accounts.
3. Filtered again by Event ID 4624 (successful login) and looked at logins between 30 Nov 18:00 and 1 Dec 08:00, when the building was empty.
4. Checked each suspect's alibi on the Notice Board and in Mail — the account with no explanation was the intruder.
5. Disabled that account in Local Users and Groups (Account is disabled) instead of deleting it, so the trail stays for investigation.

## What I learned

- Event ID 4720 = account created, Event ID 4624 = successful login.
- The investigation flow: list the accounts, trace them in the logs, filter by time, verify with alibis, then disable — don't delete.
