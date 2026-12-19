---
layout: page
title: "Advent of Cyber 2026 — Day 4"
---

# Advent of Cyber 2026 — Day 4: /home Alone (4 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: /home Alone (TryHackMe Advent of Cyber 2026, Day 4)
- Topic: Linux CLI basics through an inventory of McSkidy's old machine

## What I did

1. Used `pwd` to confirm the current location (`/home/mcskidy`), `ls` to list files, `whoami` and `hostname` to identify the user and the machine (ECTO1-WEB).
2. Checked `uptime` (machine up 397 days), `cat` to read notes.txt, `lsb_release` for Ubuntu 24.04, `free` and `df` for RAM and disk (88% full), and `systemctl` to check the Apache service.
3. In `/var/www/ecto1`, read `call-ecto1.sh` with `cat` and `grep` and found a hidden flag inside the script.

## What I learned

- Basic Linux commands (`pwd`, `ls`, `cat`, `grep`) are enough to map a machine and find what is hidden in plain sight.
- Always read scripts before running them — the interesting part is often inside.

## Blue Team note

- Audit old scripts and files on web servers; leftover code can leak secrets.
