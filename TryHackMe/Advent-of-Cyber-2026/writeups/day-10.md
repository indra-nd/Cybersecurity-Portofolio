---
layout: page
title: "Advent of Cyber 2026 — Day 10"
---

# Advent of Cyber 2026 — Day 10: Let Myself In (10 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: Let Myself In (TryHackMe Advent of Cyber 2026, Day 10)
- Topic: Authentication bypass with SQL injection

## What I did

1. Found a login page whose query puts user input straight into SQL, like `SELECT * FROM users WHERE username = 'mcskidy' AND password = 'letmein';`
2. Typed the payload `' OR 1=1 --` into the username field. The `'` closes the string, `OR 1=1` is always true, and `--` comments out the rest of the query — so the login check passes without a real password.

## What I learned

- A login form that builds its SQL query from raw user input can be tricked into treating input as code instead of data.
- The fix is parameterized queries (prepared statements): user input is always treated as data, never as part of the SQL command.

## Blue Team note

- Use parameterized queries everywhere user input reaches the database, and never build SQL by concatenating strings.
