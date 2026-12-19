# Day 13 — The Guest Book

**Topics:** Indirect prompt injection, LLM, VERA

**Status:** ✅ Complete

## Challenge

Indirect prompt injection through guest book entries that the AI concierge later read and obeyed.

## What I learned

The core concept of this room was indirect prompt injection in a realistic hotel-incident setting, and how small misconfigurations chain into a full compromise.

## Blue Team note

Treat all retrieved text as untrusted input to an LLM, including user-generated content.
