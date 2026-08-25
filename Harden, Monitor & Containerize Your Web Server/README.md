[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/PmuZjtOs)
# Final Project: Harden, Monitor & Containerize Your Web Server

**Assigned:** Week 15  
**Due:** Week 17 (Finals Week)  
**Points:** 40 (25% of course grade)  
**Individual work** — collaboration is not permitted

---

## Overview

This project extends your midterm setup. Your Nginx portfolio server is running and hardened — now you will:

1. Add **HTTPS/TLS** encryption with security headers
2. Deploy **Fail2ban** to block brute-force attacks
3. Migrate to **Docker Compose** and harden the container
4. Write **Bash monitoring scripts** to watch your server's health

You work in your existing midterm repo. All new files go in the same repo alongside your midterm deliverables.

---

## Prerequisites

Before starting, confirm your midterm deliverables are working:

- `sudo systemctl is-active nginx` → `active`
- `sudo ufw status` → UFW enabled, ports 80/443/2222 open
- `docker ps` → portfolio container running (or you can rebuild it)
- `configs/sshd_config`, `configs/ufw-rules.sh`, `configs/auditd.rules` exist in your repo

---

## New Deliverables

Add these to your existing midterm repo:

| File | Description |
|------|-------------|
| `configs/nginx-ssl.conf` | Nginx HTTPS virtual host config with security headers |
| `configs/fail2ban/jail.local` | Fail2ban SSH + Nginx jail config |
| `docker-compose.yml` | Multi-service Compose definition |
| `Dockerfile` | Updated — must run as non-root user |
| `scripts/log_monitor.sh` | Nginx access log analysis script |
| `scripts/health_check.sh` | Service health check script (run by cron) |
| `FINAL_REPORT.md` | Filled from `FINAL_REPORT_TEMPLATE.md` |

`FINAL_REPORT.md` must include a `## Video` section with a YouTube link (unlisted is fine).

---

## Parts & Points

### Part 6 — HTTPS & TLS (8 pts)
*Extends Parts 2.3 and 4.2 from the midterm*

#### 6.1 — Self-Signed Certificate & HTTPS (4 pts)

Generate a self-signed TLS certificate and configure Nginx to serve your portfolio over HTTPS:

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/portfolio.key \
  -out /etc/ssl/certs/portfolio.crt \
  -subj "/CN=localhost/O=CSS262/C=KZ"
```

Nginx HTTPS virtual host requirements:
- Listen on port 443 with `ssl`
- Point `ssl_certificate` and `ssl_certificate_key` to your generated files
- Serve your portfolio HTML from `/srv/portfolio/`

```bash
# Verify
curl -k https://localhost
```

Save your final Nginx SSL config as `configs/nginx-ssl.conf`.

#### 6.2 — HTTP → HTTPS Redirect (2 pts)

Update your port 80 server block to redirect all traffic to HTTPS:

```nginx
server {
    listen 80;
    return 301 https://$host$request_uri;
}
```

Verify the redirect:

```bash
curl -I http://localhost
# Expect: HTTP/1.1 301 Moved Permanently
# Location: https://localhost/
```

#### 6.3 — HTTP Security Headers (2 pts)

Add the following headers to your HTTPS server block:

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header X-Frame-Options "DENY" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Content-Security-Policy "default-src 'self'" always;
```

Verify all four headers are present:

```bash
curl -Ik https://localhost | grep -E 'Strict-Transport|X-Frame|X-Content|Content-Security'
```

---

### Part 7 — Brute-Force Protection with Fail2ban (6 pts)
*Extends Part 4.1 from the midterm*

#### 7.1 — SSH Jail (3 pts)

Install Fail2ban and configure it to protect SSH on port 2222:

```bash
sudo apt install fail2ban -y
```

Create `configs/fail2ban/jail.local` with a `[sshd]` jail:

```ini
[sshd]
enabled  = true
port     = 2222
filter   = sshd
logpath  = /var/log/auth.log
maxretry = 3
bantime  = 1h
findtime = 10m
```

Copy the file to the system location and restart Fail2ban:

```bash
sudo cp configs/fail2ban/jail.local /etc/fail2ban/jail.local
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

Include the `fail2ban-client status sshd` output in your report.

#### 7.2 — Nginx Jail (3 pts)

Add an `[nginx-http-auth]` jail to `configs/fail2ban/jail.local` to block repeated failed HTTP authentication attempts:

```ini
[nginx-http-auth]
enabled  = true
port     = http,https
filter   = nginx-http-auth
logpath  = /var/log/nginx/error.log
maxretry = 5
bantime  = 30m
findtime = 5m
```

Verify the jail is active:

```bash
sudo fail2ban-client status nginx-http-auth
```

Include the output in your report.

---

### Part 8 — Docker Compose & Container Security (10 pts)
*Extends Part 5.2 from the midterm*

#### 8.1 — Docker Compose (4 pts)

Write a `docker-compose.yml` that defines two services:

- `web` — your portfolio Nginx container (built from your `Dockerfile`)
- `monitor` — the `nginx:alpine` image serving a static health page on port 8081

Minimum requirements:
- Both services use a named network (`app-net`)
- `web` maps host port 8080 → container port 80
- `monitor` maps host port 8081 → container port 80
- Both services have `restart: unless-stopped`

Bring up the stack and verify:

```bash
docker compose up -d
docker compose ps
curl -s localhost:8080 | head -5
curl -s localhost:8081 | head -5
```

#### 8.2 — Non-Root Container User (3 pts)

Nginx workers already run as `nginx` but the master process runs as root. Update your `Dockerfile` to use a non-root user for your build stage:

```dockerfile
FROM nginx:alpine
# ... COPY your HTML ...
EXPOSE 80
# Switch to a non-root user for any setup commands
USER nginx
```

Rebuild the image and verify the running user:

```bash
docker compose build
docker compose up -d
docker exec <container_id> whoami
# Expected: nginx (not root)
```

Include the `whoami` output in your report.

#### 8.3 — Container Vulnerability Scan with Trivy (3 pts)

Install Trivy and scan your portfolio image:

```bash
sudo apt install wget apt-transport-https gnupg -y
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
echo "deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main" \
  | sudo tee /etc/apt/sources.list.d/trivy.list
sudo apt update && sudo apt install trivy -y

trivy image portfolio
```

In your report:
- Paste the Trivy summary output (the table of vulnerability counts by severity)
- List any HIGH or CRITICAL CVEs found (if any)
- For each HIGH/CRITICAL CVE, write one sentence describing your proposed fix (or confirm the scan is clean)

---

### Part 9 — Monitoring & Alerting Scripts (6 pts)
*Extends Part 5.1 and Homework 2 Bash scripting*

#### 9.1 — Nginx Log Analysis Script (3 pts)

Write `scripts/log_monitor.sh` that parses `/var/log/nginx/access.log` and prints:

1. Top 5 client IPs by request count
2. Total count of 4xx responses
3. Total count of 5xx responses
4. The most frequently requested URL path

Requirements:
- Starts with `#!/bin/bash` and `set -euo pipefail`
- Accepts an optional `--last N` argument to analyse only the last N lines of the log
- Prints a labelled summary to stdout
- Works on an empty log file without errors

```bash
# Test runs
sudo ./scripts/log_monitor.sh
sudo ./scripts/log_monitor.sh --last 100
```

Include both outputs in your report.

#### 9.2 — Health Check Script & Cron Job (3 pts)

Write `scripts/health_check.sh` that:

1. Checks whether these services are active: `nginx`, `fail2ban`, `docker`
2. Makes an HTTP request to `http://localhost` and records the response code
3. Logs a timestamped result line to `/var/log/health_check.log`
4. Exits 0 if all checks pass, exits 1 otherwise

Log format (one line per run):
```
[2026-05-05 18:30:01] nginx=active fail2ban=active docker=active http=200 STATUS=OK
```

Requirements:
- `set -euo pipefail`
- Idempotent — appends to the log, never truncates it
- If a service is inactive, STATUS=DEGRADED

Schedule the script to run every 5 minutes via cron:

```bash
sudo chmod +x scripts/health_check.sh
crontab -e
# Add: */5 * * * * /path/to/your/repo/scripts/health_check.sh
```

In your report, include:
- The full script
- Your crontab entry (`crontab -l` output)
- At least 3 lines from `/var/log/health_check.log` showing the script ran

---

## Report

Use `FINAL_REPORT_TEMPLATE.md` as your starting point. Rename it to `FINAL_REPORT.md` and fill it in.

For every task, include:
1. The exact command(s) you ran
2. The terminal output (pasted as a code block)
3. A brief explanation (1–2 sentences) of what it does and why it matters

The report ends with 3 reflection questions — answer them in your own words (3–5 sentences each).

---

## Video Presentation

- Max **10 minutes**, screen recording + audio
- Upload to YouTube (unlisted is fine) — paste the link in `FINAL_REPORT.md` under `## Video`
- Your video must demonstrate:
  - HTTPS working (`curl -k https://localhost` and the redirect)
  - Security headers visible in the response
  - Fail2ban jails active (`fail2ban-client status sshd`)
  - Docker Compose stack running (`docker compose ps`)
  - `log_monitor.sh` producing output
  - `health_check.sh` log showing at least one entry
- Explain your decisions out loud — don't just run commands silently

---

## Grading Summary

| Component | Points |
|-----------|--------|
| Part 6: HTTPS & TLS | 8 |
| Part 7: Fail2ban | 6 |
| Part 8: Docker Compose & Container Security | 10 |
| Part 9: Monitoring & Alerting Scripts | 6 |
| Report (completeness, output, explanations, reflection) | 5 |
| Video (demo, explanation, time limit) | 5 |
| **Total** | **40** |

---

## Academic Integrity

- Individual work. Do not share scripts or configs.
- Every command must be run on your own VM; paste your real output.
- AI tools are allowed for learning — but you must understand and explain every line in your video.

---

## Resources

- Lecture slides: `lectures/lecture-NN/`
- `man nginx`, `man fail2ban-client`, `man openssl`, `man trivy`
- [Nginx SSL/TLS configuration](https://nginx.org/en/docs/http/configuring_https_servers.html)
- [Fail2ban documentation](https://www.fail2ban.org/wiki/index.php/MANUAL_0_8)
- [Trivy documentation](https://aquasecurity.github.io/trivy/)
- [Docker Compose reference](https://docs.docker.com/compose/compose-file/)
