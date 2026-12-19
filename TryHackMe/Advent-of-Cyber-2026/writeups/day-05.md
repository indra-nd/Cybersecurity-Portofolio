---
layout: page
title: "Advent of Cyber 2026 — Day 5"
---

# Advent of Cyber 2026 — Day 5: Open House (5 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: Open House (TryHackMe Advent of Cyber 2026, Day 5)
- Topic: OSINT — intelligence from openly available information

## What I did

1. Found staff names, roles, and the email format on the Our Team page of the Wareville Gazette site.
2. Found a hidden `/archive/` page via `robots.txt` — a page with no links pointing to it.
3. In the archive, opened the annual report PDF and checked its metadata with `exiftool`: the author was `jfrostwood` — Jamie Frostwood.

## What I learned

- Small public details look harmless on their own, but combined they build a full profile that makes a phishing email feel personal.
- That is why the Day 3 phishing worked so well: the attacker already knew the victims.

## Blue Team note

- Review what the organisation publishes (staff pages, robots.txt, file metadata) and strip sensitive details before posting.
