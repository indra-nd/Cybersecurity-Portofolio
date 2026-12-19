# Day 11 — XSS - Merry XSSMas

**Status:** ✅ Complete
**Topics:** Reflected and stored XSS, output encoding

## The challenge

Finding reflected and stored cross-site scripting in a messaging portal and seeing how injected script runs in a victim's browser.

## What I learned

XSS is a trust problem: the browser runs attacker code because the site reflected or stored it unsafely.

## Blue Team note

Encode output, validate input, and use a Content Security Policy as defence in depth.

[← Back to dashboard](../README.md)
