---
layout: page
title: "Advent of Cyber 2026 — Day 17"
---

# Advent of Cyber 2026 — Day 17: Unwrap the Evidence (17 Dec)

**Status:** Writeup draft — room completion to be confirmed in my own lab run.

## Challenge

- Room: Unwrap the Evidence (TryHackMe Advent of Cyber 2026, Day 17)
- Topic: Digital forensics — reviving a damaged evidence file and looking inside it

## What I did

1. The evidence file `grid_dump` had no extension and `file` could only call it generic data, so I inspected its first bytes with a hex dump.
2. The readable `JFIF` and `Exif` markers showed it was really a JPEG whose header had been wiped. I restored the JPEG magic bytes `FF D8 FF` at the start of the file, and it opened as an image again.
3. Checked the image metadata with `exiftool` — EXIF fields can carry timestamps, device details, and other clues the picture itself does not show.
4. Ran `binwalk` over the file and found a ZIP archive hidden inside the image: one file can carry another inside it.

## What I learned

- File type is decided by the magic bytes at the start of the file, not by the extension. A wiped header can be restored once you recognise the format.
- Metadata and embedded files are evidence too — always check EXIF and scan for appended archives.

## Blue Team note

- Preserve originals and work on copies, hash evidence before and after, and scan attachments for embedded archives before trusting them.
