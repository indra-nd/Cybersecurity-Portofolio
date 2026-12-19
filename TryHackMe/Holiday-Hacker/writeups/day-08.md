# Day 08 — Towel on the Sunbed

**Topics:** Web, race condition, reward claim

**Status:** ✅ Complete

## Challenge

A race condition in a reward claim, won by sending parallel requests before the state updated.

## What I learned

The core concept of this room was web in a realistic hotel-incident setting, and how small misconfigurations chain into a full compromise.

## Blue Team note

Make claim operations atomic and idempotent on the server.
