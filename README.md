# Local Linux Server Infrastructure

A hands-on DevOps portfolio project focused on provisioning, administering and operating a Linux server for an internal web application.

**Status:** Completed — Project 01 (local lab scope).

## Architecture

```mermaid
flowchart TD
    W["Windows workstation"] -->|Remote administration| V["Ubuntu VM"]
    W -->|HTTP| V
    V --> N["VMware NAT network"]
    N --> I["Internet"]
```

## Technology stack

- VMware Workstation Pro 17
- Ubuntu 24.04 LTS
- NAT networking
- OpenSSH Server
- Nginx
- UFW
- systemd and journald

## Milestones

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
| Incident simulation and troubleshooting | Complete (two scenarios) |
| Final documentation | Complete |

## Results

- Successfully hosted and validated a custom static website.
- Verified network connectivity, remote administration and access management.
- Practiced service monitoring, log analysis and resource diagnostics.
- Diagnosed and resolved two controlled operational incidents: service unavailability and file-access permissions.

## Documentation

- [Infrastructure and access management](docs/infrastructure.md)
- [Validation checklist](docs/validation.md)
- [Incident review](docs/incidents.md)
- [Lab Evidence & Engineering Notes](docs/evidence.md)

## Engineering principles

Least privilege, reproducible configuration, practical validation and evidence-based troubleshooting.

This is a local training environment, not a production deployment. Credentials, private keys and host-specific details are excluded.
