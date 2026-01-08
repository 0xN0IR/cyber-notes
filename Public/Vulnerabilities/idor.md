# Insecure Direct Object Reference (IDOR)

## What it is
IDOR is a vulnerability where an application exposes internal object
identifiers (such as user IDs or file IDs) without verifying whether
the current user is authorized to access them.

## Simple example
A user accesses their profile using:
/profile?user_id=102


If changing `user_id=102` to `user_id=103` returns another user's data,
the application is vulnerable to IDOR.

## Why it happens
The server trusts user-supplied identifiers and fails to enforce
authorization checks on the backend.

## Impact
An attacker may:
- Access other users’ personal data
- Modify or delete resources they do not own
- Escalate privileges indirectly

## Mitigation
- Enforce server-side authorization checks
- Do not rely on client-side controls
- Validate object ownership before access
