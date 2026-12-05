# Incident Review

Two controlled operational incidents were completed in the local training lab.

| Incident | Finding | Outcome |
|---|---|---|
| Web service unavailable | Service lifecycle issue | Service restored; HTTP health check passed |
| HTTP forbidden | File-access permission issue | Least-privilege access restored; HTTP health check passed |

## Lessons learned

- Collect diagnostic evidence before making changes.
- Distinguish service availability from application-level errors.
- Validate access using the intended service identity.
- Verify recovery with an application health check.

## Proposed preventive measures

Automated deployment checks, configuration validation and service health monitoring.

These improvements are proposals and have not yet been implemented. Raw logs, identities and host-specific settings are intentionally omitted.
