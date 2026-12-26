---
layout: page
title: "Advent of Cyber 2026 — Day 18"
---

# Advent of Cyber 2026 — Day 18: Homemade (18 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: Homemade (TryHackMe Advent of Cyber 2026, Day 18)
- Topic: Living Off the Land — a ClickFix lure, trusted Windows tools abused as LOLBins, and the intrusion rebuilt from Sysmon logs

## What I did

1. Started from the EDR alert: unusual outbound traffic from a workstation, but no antivirus alert before it. That gap is the clue — no custom malware was dropped, so there was nothing for signature-based AV to catch.
2. Traced the entry point to a ClickFix phishing page: a fake "verify you are human" checkbox that silently copies a PowerShell command to the clipboard and talks the victim into pasting and running it themselves.
3. Read the Sysmon logs stage by stage — process creation (Event ID 1), network connections (Event ID 3), and file creation (Event ID 11) — to follow the chain: encoded PowerShell running a downloaded script in memory, a trusted Windows utility fetching the next stage, and a scheduled task keeping the access alive after reboot.
4. Checked the parent process of each step, because with LOLBins the binary itself looks legitimate — the abnormal parent-child relationship and command-line flags are what give it away.

## What I learned

- Living Off the Land means abusing tools Windows already trusts, so detection has to look at behaviour and context, not file signatures.
- ClickFix needs no exploit and no attachment: the victim runs the attacker's command in their own session, which is why user awareness and least privilege matter as much as tooling.

## Blue Team note

- Alert on unusual parent-child chains and encoded or hidden PowerShell, watch trusted utilities making unexpected network connections, and audit newly created scheduled tasks.
