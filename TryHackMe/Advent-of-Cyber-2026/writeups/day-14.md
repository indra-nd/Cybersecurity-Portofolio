---
layout: page
title: "Advent of Cyber 2026 — Day 14"
---

# Advent of Cyber 2026 — Day 14: The Pickpocket (14 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: The Pickpocket (TryHackMe Advent of Cyber 2026, Day 14)
- Topic: Malware awareness — info stealers and saved browser passwords

## Primer (before starting)

- An info stealer is spyware that quietly lifts saved credentials and other data from a machine, then sends them to the attacker.
- Passwords saved in a browser can be decrypted by malware already running as the logged-in user — the browser has to be able to read them back, so the stealer can too.
- A locked password-manager vault (e.g. KeePass) resists this: without the master password, the stored entries stay encrypted.
- MFA limits the damage even if a password leaks, because the password alone is not enough to log in.

## What I did

1. [Fill in after finishing the room]
2. [Fill in after finishing the room]
3. [Result]

## What I learned

- [One or two sentences, in my own words]

## Blue Team note

- Watch for processes reading browser credential stores, and push users to a password manager + MFA instead of browser-saved passwords.
