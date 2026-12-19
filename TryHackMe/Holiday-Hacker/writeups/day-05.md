# Day 05 — Beach Bar

**Topics:** Unsafe YAML deserialization, leaked root password

**Status:** ✅ Complete

## Challenge

A jukebox taking network requests, an unsafe YAML import for a foothold, and a leaked root password for a shell.

## What I learned

The core concept of this room was unsafe yaml deserialization in a realistic hotel-incident setting, and how small misconfigurations chain into a full compromise.

## Blue Team note

Use safe YAML loaders, and never leave root passwords where a foothold can read them.
