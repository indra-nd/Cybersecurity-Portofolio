---
layout: page
title: "Advent of Cyber 2026 — Day 9"
---

# Advent of Cyber 2026 — Day 9: Next Door Neighbour (9 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: Next Door Neighbour (TryHackMe Advent of Cyber 2026, Day 9)
- Topic: IDOR — Insecure Direct Object Reference

## What I did

1. Logged in to the Wareville Gazette subscriber portal as mcskidy. The account page URL was `account.php?user_id=54`.
2. Changed the number in the URL from 54 to 55 — another subscriber's account appeared, with name, address, and private data. The app only checked that I was logged in, not that the account was mine.
3. Tried `user_id=1`: the account of Head of Security Wendell Barlowe.

## What I learned

- Authentication only answers who you are; authorization answers what you are allowed to access. This portal did the first and skipped the second.
- Hiding or randomizing IDs does not fix IDOR — the server must check ownership on every request.

## Blue Team note

- Check server-side that the requested account belongs to the logged-in user, on every request.
