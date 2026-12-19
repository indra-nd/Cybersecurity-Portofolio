# Day 23 — AWS Security - S3cret Santa

**Status:** ✅ Complete
**Topics:** AWS IAM enumeration, roles, S3 security

## The challenge

Enumerating AWS users, policies, groups, and roles with the AWS CLI, assuming a role, and reaching an S3 bucket.

## What I learned

Cloud privilege is a graph: small permissions chain into full access if roles are too broad.

## Blue Team note

Apply least privilege, review role trust policies, and alert on AssumeRole anomalies.

[← Back to dashboard](../README.md)
