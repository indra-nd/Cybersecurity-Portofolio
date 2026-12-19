# Day 14 — Containers - DoorDasher's Demise

**Status:** ✅ Complete
**Topics:** Docker security, container escape, exposed socket

## The challenge

Exploring Docker images and layers, and how an exposed Docker socket leads to container escape and privilege escalation.

## What I learned

Containers share the host kernel, so a misconfigured socket or privileged container is a host compromise.

## Blue Team note

Never expose the Docker socket, run containers unprivileged, and scan images before deployment.

[← Back to dashboard](../README.md)
