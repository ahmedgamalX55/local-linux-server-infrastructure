# Local Linux Server Infrastructure

A hands-on DevOps portfolio project focused on provisioning, administering and operating a Linux server for an internal web application.

**Status:** In progress.

## Architecture

```mermaid
flowchart TD
    W["Windows workstation"] -->|SSH| V["Ubuntu VM"]
    V --> N["VMware NAT network"]
    N --> I["Internet"]
    W -.->|HTTP planned| V
```

## Environment

- VMware Workstation Pro 17
- Ubuntu 24.04 LTS
- NAT networking
- OpenSSH Server

## Implementation progress

| Task | Status |
|---|---|
| VM provisioning | Complete |
| Network configuration and connectivity | Complete |
| SSH remote administration | Complete |
| Users, groups and permissions | Complete |
| SetGID and default ACL | Configured |
| Nginx web hosting | Next |
| Firewall configuration | Planned |
| Service and log management | Planned |
| Final validation | Planned |

## Documentation

- [Infrastructure and access management](docs/infrastructure.md)
- [Validation checklist](docs/validation.md)

## Engineering principles

Least privilege, reproducible configuration, practical validation and documented engineering decisions.

This is a local training environment, not a production deployment. Credentials and private keys are excluded.
