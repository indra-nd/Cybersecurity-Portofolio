# Day 07 — Do Not Disturb

**Topics:** Boot2Root, NoSQL bypass, template injection, disk group privesc

**Status:** ✅ Complete

## Challenge

A NoSQL bypass and template injection for a foothold, then a disk-group privilege escalation to root.

## What I learned

The core concept of this room was boot2root in a realistic hotel-incident setting, and how small misconfigurations chain into a full compromise.

## Blue Team note

Validate input server-side, and audit group memberships: disk group is effectively root.
