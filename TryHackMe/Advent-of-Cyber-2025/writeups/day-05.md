# Day 5 — IDOR - Santa's Little IDOR

**Status:** ✅ Complete
**Topics:** IDOR, broken access control, Base64/hash/UUIDv1 IDs

## The challenge

Exploiting insecure direct object references in the TryPresentMe platform to reach other users' data by changing object IDs.

## What I learned

Authentication proves who you are; authorization decides what you may touch. Encoding an ID is not protecting it.

## Blue Team note

Check authorization on every object access server-side, and log cross-account access attempts.

[← Back to dashboard](../README.md)
