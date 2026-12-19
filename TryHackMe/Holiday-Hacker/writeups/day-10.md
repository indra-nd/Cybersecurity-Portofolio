# Day 10 — The Hollow Shell

**Topics:** Web, Zip Slip, file upload, RCE

**Status:** ✅ Complete

## Challenge

A Zip Slip in file upload handling that wrote outside the target folder and led to remote code execution.

## What I learned

The core concept of this room was web in a realistic hotel-incident setting, and how small misconfigurations chain into a full compromise.

## Blue Team note

Canonicalise extracted paths and reject entries that escape the destination directory.
