---
layout: page
title: "Advent of Cyber 2026 — Day 13"
---

# Advent of Cyber 2026 — Day 13: Neighbourhood Watch (13 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: Neighbourhood Watch (TryHackMe Advent of Cyber 2026, Day 13)
- Topic: SOC / SIEM basics — log sources, detection rules, and triage

## What I did

1. Sorted log sources: logs from a device itself (laptop, server) are host/endpoint logs; a stored record of one or more events is a log.
2. A SIEM applies detection/correlation rules to collected logs to decide what needs a person's attention.
3. Triaged the grid alerts: the generator alert matched the scheduled daily maintenance, so it was expected. But after repeated connections, the grid controller's heartbeat stopped — that part is still a lead to investigate, not a confirmed incident, and the hand-off should not name who caused it before that is proven.

## What I learned

- Context (like a maintenance schedule) is what separates an expected alert from a real one.
- A lead is not an incident: report what happened, not who you think did it.

## Blue Team note

- Tune SIEM rules with maintenance windows and asset context to cut false positives, and escalate unexplained heartbeat loss for investigation.
