---
layout: page
title: "Advent of Cyber 2026 — Day 8"
---

# Advent of Cyber 2026 — Day 8: Behind Every Door (8 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: Behind Every Door (TryHackMe Advent of Cyber 2026, Day 8)
- Topic: Directory brute-forcing to find hidden pages

## What I did

1. Learned that hidden pages are not really hidden — they just have no links from the main page, like the admin panel on the Wareville Gazette site.
2. Ran Gobuster to try thousands of folder names from a wordlist: `gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt`
3. Found `/admin` from the scan results, then an exposed config file inside it that could be used to log in to the admin panel.

## What I learned

- Anything served by a web server can be found if the path is guessable — "no link" is not access control.
- Exposed config files turn a simple directory listing into a full login.

## Blue Team note

- Block or authenticate sensitive paths like /admin, and never leave config files reachable from the web.
