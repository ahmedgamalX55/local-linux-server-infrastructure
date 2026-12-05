# Local Linux Server Infrastructure

A hands-on DevOps portfolio project focused on provisioning, administering and operating a Linux server for an internal web application.

**Status:** In progress — 8 of 10 milestones completed.

## Architecture

```mermaid
flowchart TD
    W["Windows workstation"] -->|Remote administration| V["Ubuntu VM"]
    W -->|HTTP| V
    V --> N["VMware NAT network"]
    N --> I["Internet"]
```

## Environment

- VMware Workstation Pro 17
- Ubuntu 24.04 LTS
- NAT networking
- OpenSSH Server
- Nginx
- UFW
- systemd and journald

## Implementation progress

| Task | Status |
|---|---|
| VM provisioning | Complete |
| Network configuration | Complete |
| Connectivity testing | Complete |
| SSH remote administration | Complete |
| Users, groups and permissions | Complete |
| Nginx web hosting | Complete |
| Firewall configuration | Complete |
| Service and log management | Complete |
| Incident simulation and troubleshooting | Pending |
| Final documentation | Pending |

## Documentation

- [Infrastructure and access management](docs/infrastructure.md)
- [Validation checklist](docs/validation.md)

## Engineering principles

Least privilege, reproducible configuration, practical validation and documented engineering decisions.

This is a local training environment, not a production deployment. Credentials, private keys and host-specific details are excluded.
