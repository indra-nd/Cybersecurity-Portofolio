# Day 11 — Infinity Pool

**Topics:** Boot2Root, RCE, port forwarding, leaked credentials

**Status:** ✅ Complete

## Challenge

Remote code execution, port-forwarding to a localhost-only service, and a leaked-credential chain to an API running as root.

## What I learned

The core concept of this room was boot2root in a realistic hotel-incident setting, and how small misconfigurations chain into a full compromise.

## Blue Team note

Localhost services still need authentication; one leaked credential should not chain to root.
