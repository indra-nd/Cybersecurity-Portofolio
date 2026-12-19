---
layout: page
title: "Advent of Cyber 2026 — Day 15"
---

# Advent of Cyber 2026 — Day 15: Who Turned Out the Lights (15 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: Who Turned Out the Lights (TryHackMe Advent of Cyber 2026, Day 15)
- Topic: Network forensics with Wireshark — reading a packet capture of the Wareville blackout

## What I did

1. Opened `blackout.pcapng` in Wireshark and filtered for `http` traffic to cut the noise down to web requests.
2. Followed the HTTP stream of the suspicious request to read the full conversation between client and server.
3. Found the request that triggered the blackout: a `POST` to `/admin/blackout`, sent with the user agent `GET-Bandits/1.0`.
4. The request carried HTTP Basic Auth credentials for the `gridops` account. Basic Auth only encodes the username and password in base64 — it does not encrypt them, so anyone reading the capture can decode them.

## What I learned

- A display filter plus Follow Stream turns a raw capture into a readable story of who asked the server to do what.
- Base64 is encoding, not encryption. Credentials sent over plain HTTP are effectively public to anyone on the path.

## Blue Team note

- Serve admin endpoints over HTTPS only, and alert on unusual user agents and POSTs to admin paths.
