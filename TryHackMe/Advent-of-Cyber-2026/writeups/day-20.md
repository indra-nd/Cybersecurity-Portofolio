---
layout: page
title: "Advent of Cyber 2026 — Day 20"
---

# Advent of Cyber 2026 — Day 20: Casing the Joint (20 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: Casing the Joint (TryHackMe Advent of Cyber 2026, Day 20)
- Topic: Network reconnaissance and enumeration with Nmap — open ports, service versions, UDP, and port knocking

## What I did

1. Started with host and port discovery, then moved to service and version detection so each open port could be tied to the software actually listening on it.
2. Treated version banners as leads, not conclusions: a named service and version help prioritise research, but still need verification before any claim is made.
3. Included UDP in the recon plan, since a TCP-only scan can miss UDP services and a quiet UDP response can still carry an important clue.
4. Worked through port knocking: a hidden service stays closed until the correct sequence of connection attempts is made, after which a control channel becomes reachable. The exact sequence is kept out of this draft while the event is running.
5. Recorded the recon path as evidence — what was scanned, what responded, and which observation justified the next action.

## What I learned

- Enumeration is disciplined curiosity: every later action should be justified by something the target actually revealed, not by a guess.
- Hidden does not mean absent. A service can be filtered, UDP-based, or protected by a knock sequence and still become visible to careful recon.

## Blue Team note

- Reduce exposed services, patch and inventory versions, monitor scanning and knock-like connection patterns, and never rely on a hidden port as the only control.
