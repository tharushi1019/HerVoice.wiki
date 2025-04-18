# ADR-001: Storing Firebase Config using GitHub Secrets

## Status
Accepted

## Context
The app requires two private files: `google-services.json` and `secrets.xml`. These should not be committed for security.

## Decision
Use GitHub Secrets + Base64 encoding. Decode them at runtime during CI builds.

## Consequences
- No secrets stored in the repository
- Safe and maintainable