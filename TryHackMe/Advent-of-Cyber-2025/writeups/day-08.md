# Day 8 — Prompt Injection - Sched-yule conflict

**Status:** ✅ Complete
**Topics:** Prompt injection, agentic AI, reasoning logs

## The challenge

Manipulating an AI calendar assistant through prompt injection so it leaked its own functions and reset the schedule.

## What I learned

An LLM follows instructions in its context, including hostile ones hidden in data. That is the core prompt-injection risk.

## Blue Team note

Constrain agent tools with least privilege and validate actions outside the model.

[← Back to dashboard](../README.md)
