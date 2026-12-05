# Lab Evidence & Engineering Notes

This page collects selected, sanitized evidence from the completed local infrastructure project. Results are taken from the lab session and screenshots; command examples are normalized, and host-specific identifiers are omitted.

## 1. Provisioning and connectivity

| Check | Command / tool | Observed result |
|---|---|---|
| Network interface inspection | `ip a`, `ip route` | Interface and routing identified |
| Connectivity | `ping -c 4 <target>` | Four replies, zero packet loss |
| Remote administration | SSH client | Authenticated session established |

## 2. Linux access management

The access-management lab covered ownership, group membership, permission inheritance and default ACLs.

```bash
id <user>
getent group <group>
ls -ld <directory>
getfacl <directory>
```

The configuration was reviewed against the assigned access requirements.

## 3. Web service validation

A custom static HTML page was successfully displayed in a browser from the workstation.

```text
Welcome to My Web Server
Linux Infrastructure Project
Powered by Nginx
```

Selected terminal output:

```text
$ systemctl is-enabled nginx
enabled

$ sudo nginx -t
nginx: configuration file /etc/nginx/nginx.conf test is successful

$ curl -I http://localhost
HTTP/1.1 200 OK
Content-Type: text/html
```

## 4. Firewall validation

The screenshots and connectivity tests showed that required services remained accessible while a temporary test service was accessible locally but unavailable remotely. Firewall logging was also inspected.

| Test | Result |
|---|---|
| Local HTTP health check | PASS |
| Required remote service connectivity | PASS |
| Unauthorized test connection | Blocked |
| Firewall event review | PASS |

## 5. Operations and log analysis

```bash
systemctl status nginx
ps aux | grep nginx
sudo ss -lntp
journalctl -u nginx -n 20
sudo tail -f /var/log/nginx/access.log /var/log/nginx/error.log
awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -nr
```

The HTTP status aggregation showed successful requests, a cached response and a request for a missing favicon. The missing favicon did not indicate a website outage.

Resource consumption and active processes were inspected with `htop`. A background package update was identified as the main CPU consumer during the observed sample.

## 6. Incident response

| Incident | Diagnostic approach | Recovery evidence |
|---|---|---|
| Web service unavailable | Service state, running processes, socket inspection and logs | Service restored; HTTP 200 |
| HTTP 403 Forbidden | Web server error logs, path-permission review and service identity validation | Access corrected; HTTP 200 |

See [Incident review](incidents.md) for the engineering lessons and proposed prevention measures.

## Evidence integrity

This is a sanitized transcription and summary of observed lab evidence, not a set of fabricated screenshots. Raw screenshots and logs containing machine identifiers or account details are retained privately.
