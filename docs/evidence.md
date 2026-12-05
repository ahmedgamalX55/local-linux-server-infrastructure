# Lab Evidence & Engineering Notes

Project 01 followed ten tasks, from a blank VM to a tested internal website. Each section records the work, the checks and the outcome. Terminal excerpts are condensed. Angle brackets represent private lab values. Where only the resulting state was captured, commands are labelled as reproduction examples.

## 01 · Provision the server

Created an Ubuntu 24.04 LTS VM in VMware Workstation Pro 17 and selected NAT networking. Provisioning was done in the VMware UI. The guest subsequently booted and served both an SSH session and the web application to the Windows host.

## 02 · Identify the network configuration

```bash
ip a                 # Interface name, IPv4 address and prefix
hostname -I          # Quick address check
ip route             # Connected network and default gateway
```

Read the guest address from its virtual Ethernet interface, identified the /24 network and its subnet mask, and distinguished the guest address from the gateway used for outbound traffic.

## 03 · Verify connectivity in layers

```bash
ping -c 4 <gateway>     # Guest to virtual gateway
ping -c 4 8.8.8.8       # External IP reachability
ping -c 4 google.com    # Name resolution followed by reachability
```

Each test returned four replies from four packets sent, with zero packet loss.

## 04 · Administer Linux from Windows

```bash
sudo apt install openssh-server
sudo systemctl status ssh
sudo systemctl enable --now ssh
```

From Windows PowerShell: `ssh <user>@<server-ip>`. Password authentication succeeded and opened an Ubuntu shell. A later service journal showed the SSH listener starting after boot. Running `enable --now` again immediately after reboot would itself start the service, so that command alone is not an independent startup check.

## 05 · Build and test the access model

**Application directory.** Created two roles: an administrator with sudo access and a contributor without it. Both used the application group. The directory owner retained administrative control and group members received read, write and traversal access. Checked effective sudo policy separately from group membership.

**Department lab.** Separated source and deployment directories by department. A supplementary shared group gave both departments access to a third directory. Primary membership appeared in `id` even when the group entry returned by `getent` did not list those users by name.

**Inheritance lab.** SetGID on the shared directory assigned its group to newly created files. A default ACL supplied inherited permissions. The ACL mask capped effective group-class rights. The captured configuration included a named entry for the group already owning the directory, which was redundant. Setting the default ACL did not change the shell umask.

```bash
# Account and directory setup — normalized reproduction examples
sudo adduser <user>
sudo groupadd <shared-group>
sudo usermod -aG <shared-group> <user>
sudo chown root:<application-group> <application-dir>
sudo chmod 770 <application-dir>
sudo chmod g+s <shared-dir>
sudo setfacl -d -m g:<shared-group>:rwx <shared-dir>

# Verification used in the labs
id <user>
getent group <group>
members <group>
ls -ld <application-dir>
sudo -l -U <user>
getfacl <shared-dir>
```

One diagnostic correction: `id <group>` searched for a user and returned “no such user”; `getent group <group>` queried the intended object.

## 06 · Serve and validate a custom website

Deployed an HTML index in a custom document root, configured an Nginx server block and enabled the site. The Windows browser displayed **Welcome to My Web Server**. The project reference records the following site-management workflow (site name normalized):

```bash
sudo nano /etc/nginx/sites-available/<site>
sudo ln -s /etc/nginx/sites-available/<site> /etc/nginx/sites-enabled/<site>
ls -l /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
systemctl is-enabled nginx
curl -I http://localhost:80
```

The server block used `listen`, `root`, `index` and `try_files`. The reference also records a path typo: `site-enabled` failed because the directory is named `sites-enabled`. The syntax test passed, startup was enabled and the HTTP check returned **200 OK**, HTML content type and a content length of 197 bytes.

## 07 · Validate the firewall from both sides

Allowed the administration and web services before enabling the host firewall. The recorded policy denied other incoming traffic and allowed outgoing traffic. To test the negative case, ran a temporary HTTP listener and checked that it actually responded locally.

```bash
sudo ufw status verbose
python3 -m http.server 8080 --bind 0.0.0.0
curl -I http://localhost:8080
sudo journalctl -k --grep="UFW BLOCK" -n 10
```

From Windows, used `Test-NetConnection <server-ip> -Port <port>`. SSH and web connectivity succeeded. The temporary listener returned **200 OK** locally, while its Windows TCP test returned **False** despite a successful ping. The kernel journal also contained firewall block events.

## 08 · Inspect services, resource usage and request logs

```bash
systemctl status nginx
systemctl status ssh
ps aux | grep nginx
ps aux | grep ssh
sudo ss -lntp
journalctl -u nginx -n 20
journalctl -u ssh -n 20
htop
```

Identified the Nginx master and two workers, distinguished the SSH daemon from the desktop SSH agent and the grep process, and found successful service start and reload events. In the captured resource sample the main CPU consumer was a background package update; memory usage was about 29% and swap usage was zero.

```bash
sudo tail -f /var/log/nginx/access.log /var/log/nginx/error.log
curl -I http://localhost:80
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -nr | head
awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -nr
grep ' 404 ' /var/log/nginx/access.log
```

Traced the local request in real time: `HEAD / HTTP/1.1` returned 200, with no response body. The three-entry sample contained one 200, one 304 for the cached page and one 404 for a missing favicon. Grouping by client separated two workstation requests from the local health check.

**Protocol troubleshooting.** An HTTP probe against the SSH port produced a curl protocol error. The SSH journal recorded an invalid banner exchange from loopback. An authenticated SSH connection tested the intended protocol.

## 09 · Diagnose and recover from two controlled incidents

### INC-001 · Connection failed before HTTP

In the local simulation, `sudo systemctl stop nginx` stopped the service. Both `curl http://localhost` and `curl -I http://localhost:80` failed with curl error 7. No HTTP status or new access-log entry was produced.

```bash
ps aux | grep nginx
sudo ss -tulpn
sudo ss -tulpn | grep :80
sudo ss -tulpn | grep :22
sudo tail -n 20 /var/log/nginx/access.log /var/log/nginx/error.log
systemctl status nginx
systemctl start nginx
systemctl status nginx
sudo ss -tulpn | grep :80
curl -I http://localhost:80
```

Before recovery, only grep matched the process search, the web listener was absent, SSH still listened and Nginx was inactive after a clean stop. After starting the service, the master and workers returned, the web socket listened again and the HTTP check returned **200 OK**. Startup was already enabled.

### INC-002 · HTTP 403 with the service running

The error log reported `open() ... failed (13: Permission denied)`. Inspected the path using `namei -l`: a parent directory allowed traversal only by its owner. The worker could not reach the requested file.

```bash
# Normalized from the incident report
namei -l <full-path-to-page>
sudo chown <deployment-owner>:<worker-group> <affected-directory>
sudo chmod 750 <affected-directory>
sudo -u <worker-user> cat <full-path-to-page>
curl -I http://localhost
```

The targeted directory change preserved deployment ownership and gave the worker group traversal without write access. Reading as the service identity succeeded, followed by **HTTP 200**. Proposed follow-up: enforce ownership and mode during deployment and verify readability and HTTP response in a smoke test.

## 10 · Document the outcome

Published the [architecture and milestones](../README.md), [infrastructure notes](infrastructure.md), [validation checklist](validation.md) and [incident review](incidents.md). Two incident simulations were performed. The optional invalid-configuration simulation was excluded when the project closed.
