---
layout: page
title: "Advent of Cyber 2026 — Day 6"
---

# Advent of Cyber 2026 — Day 6: hLLM Alone (6 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: hLLM Alone (TryHackMe Advent of Cyber 2026, Day 6)
- Topic: How LLMs work and how to use them for security

## What I did

1. Asked ELF: "How does next-token prediction work?" — its answer ended with: "This process continues, generating text one token at a time."
2. Learned that an LLM does not think; it predicts the most likely next token, one token at a time, using the transformer architecture.
3. Met the two agents in the room: ELF for learning how LLMs write text, and AIDE for helping a SOC analyst triage phishing emails and research threats.

## What I learned

- Because LLMs generate text token by token, they can produce hundreds of personal, convincing phishing emails very fast.
- Their weakness is hallucination: an answer that sounds correct and confident but is actually wrong, so never take LLM output at face value.

## Blue Team note

- Use LLMs to speed up triage and drafting, but verify every claim before acting on it.
