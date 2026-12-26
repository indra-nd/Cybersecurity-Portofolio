---
layout: page
title: "Advent of Cyber 2026 — Day 21"
---

# Advent of Cyber 2026 — Day 21: Top of the Stairs (21 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: Top of the Stairs (TryHackMe Advent of Cyber 2026, Day 21)
- Topic: Linux privilege escalation — a vulnerable `sudo` version and CVE-2025-32463

## What I did

1. Started from a low-privilege foothold and enumerated the box before trying anything: who I was, what the system was, and which privileged tools were installed.
2. Checked the `sudo` version. Version numbers matter here — CVE-2025-32463 affects sudo 1.9.14 through 1.9.17, so the installed version decides whether the path is even possible.
3. Studied how the flaw works at a high level: the `--chroot` option resolves paths before the sudoers policy is fully applied, which can let an unprivileged user influence what sudo loads.
4. Kept the exact exploit steps, credentials, and flag out of this draft while the event is running.
5. Recorded the evidence chain — foothold, version check, vulnerable range, escalation — so the finding can be explained, not just claimed.

## What I learned

- Privilege escalation starts with inventory. A single outdated privileged binary can undo an otherwise careful setup.
- A version number is a lead, not a conclusion. It has to be matched against the affected range and verified on the box.

## Blue Team note

- Patch sudo promptly and inventory privileged binaries, restrict who can run sudo at all, and monitor for unusual sudo invocations — especially with options like `--chroot` that normal users rarely need.
