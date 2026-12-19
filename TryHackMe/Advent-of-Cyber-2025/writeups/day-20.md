# Day 20 — Race Conditions - Toy to The World

**Status:** ✅ Complete
**Topics:** Race conditions, Burp Suite, parallel requests

## The challenge

Abusing a checkout race condition with parallel requests so stock was sold beyond availability.

## What I learned

When check and action are not atomic, timing becomes a vulnerability.

## Blue Team note

Use atomic transactions and locks, and test business logic under concurrency.

[← Back to dashboard](../README.md)
