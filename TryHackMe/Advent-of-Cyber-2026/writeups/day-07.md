---
layout: page
title: "Advent of Cyber 2026 — Day 7"
---

# Advent of Cyber 2026 — Day 7: Home (Page) Alone (7 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: Home (Page) Alone (TryHackMe Advent of Cyber 2026, Day 7)
- Topic: How websites work, through a saved copy of the Day 3 phishing page

## What I did

1. Broke the page down: HTML for structure, CSS for styling, JavaScript for interaction.
2. Spotted what was wrong with the fake TBFC Holiday Gift Portal: a page claiming a holiday gift asked for the system password instead.
3. Traced the browser flow from the URL `https://tbfc-holiday-2026.thm/confirm`: DNS turns the domain into the server IP, the browser sends an HTTP GET request, and the server replies with the page.

## What I learned

- A legitimate-looking page can still be a trap — the giveaway is what it asks for, not how it looks.
- Knowing the request flow (URL → DNS → HTTP GET → response) makes it easier to spot where a page came from.

## Blue Team note

- Never enter system credentials into a web page; verify the domain and the request before trusting a login form.
