# Final Project Report — Harden, Monitor & Containerize Your Web Server

**Student Name:** Zarip Kanat  
**GitHub Username:** zarip057  
**Date:** May 7, 2026
**VM OS:** Kali Linux   

---

## Video

> Paste your YouTube link here (unlisted is fine).

**Video URL:** https://youtu.be/T1gL-d2Diow

---

## Part 6 — HTTPS & TLS

### 6.1 Self-Signed Certificate & HTTPS

**Certificate generation command:**

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout /etc/ssl/private/portfolio.key \
-out /etc/ssl/certs/portfolio.crt \
-subj "/CN=localhost/O=CSS262/C=KZ"
ls -l /etc/ssl/private/portfolio.key
ls -l /etc/ssl/certs/portfolio.crt
```

**Output:**

```
-rw------- 1 root root 1704 May  7 07:04 /etc/ssl/private/portfolio.key
-rw-r--r-- 1 root root 1196 May  7 07:04 /etc/ssl/certs/portfolio.crt
```

**`configs/nginx-ssl.conf` — key sections:**

```nginx
server {
    listen 80;
    server_name localhost;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name localhost;

    ssl_certificate /etc/ssl/certs/portfolio.crt;
    ssl_certificate_key /etc/ssl/private/portfolio.key;

    root /srv/portfolio;
    index index.html;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Content-Security-Policy "default-src 'self'" always;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

**Config syntax test:**

```bash
sudo nginx -t
```

**Output:**

```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

**HTTPS verification:**

```bash
curl -k https://localhost
```

**Output:**

```
<h1>Zarip - CSS262 Midterm Project</h1>
<p>This is my secure web server</p>
```

**Explanation:** The -x509 flag tells OpenSSL to output a self-signed certificate instead of a certificate signing request. The -nodes (no DES) flag is used so the private key is not encrypted with a passphrase, allowing Nginx to start automatically without manual intervention.

---

### 6.2 HTTP → HTTPS Redirect

**Redirect block added to `configs/nginx-ssl.conf`:**

```nginx
server {
    listen 80;
    server_name localhost;
    return 301 https://$host$request_uri;
}
```

**Verification:**

```bash
curl -I http://localhost
```

**Output:**

```
HTTP/1.1 301 Moved Permanently
Server: nginx
Date: Thu, 07 May 2026 13:39:18 GMT
Content-Type: text/html
Content-Length: 162
Connection: keep-alive
Location: https://localhost/
```

**Explanation:** A 301 redirect is a permanent redirect, while a 302 is temporary; using a 301 is crucial for HTTPS enforcement because it tells browsers to always use the secure version and helps preserve SEO rankings.

---

### 6.3 HTTP Security Headers

**Headers added to Nginx config:**

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header X-Frame-Options "DENY" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Content-Security-Policy "default-src 'self'" always;
```

**Verification:**

```bash
curl -Ik https://localhost | grep -E 'Strict-Transport|X-Frame|X-Content|Content-Security'
```

**Output:**

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Content-Security-Policy: default-src 'self'
```

**Explanation:** The X-Frame-Options: DENY header prevents Clickjacking attacks by ensuring that your website cannot be embedded in an '<iframe>' on other malicious sites.

---

## Part 7 — Fail2ban

### 7.1 SSH Jail

**Installation:**

```bash
sudo apt update && sudo apt install fail2ban -y
```

**`configs/fail2ban/jail.local` — SSH jail section:**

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

**Activation:**

```bash
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

**Output:**

```
Status for the jail: sshd
|- Filter
|  |- Currently failed: 0
|  |- Total failed: 0
|  `- Journal matches: _SYSTEMD_UNIT=ssh.service + _COMM=sshd
`- Actions
   |- Currently banned: 0
   |- Total banned: 0
   `- Banned IP list:
```

**Explanation:** Unlike a static firewall rule that blocks an IP forever regardless of behavior, Fail2ban is dynamic; it monitors log files in real-time and creates temporary bans automatically based on detected malicious patterns.

---

### 7.2 Nginx Jail

**`configs/fail2ban/jail.local` — Nginx jail section:**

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

**Verification:**

```bash
sudo fail2ban-client status nginx-http-auth
```

**Output:**

```
Status for the jail: nginx-http-auth
|- Filter
|  |- Currently failed: 0
|  |- Total failed: 0
|  `- File list: /var/log/nginx/error.log
`- Actions
   |- Currently banned: 0
   |- Total banned: 0
   `- Banned IP list:
```

**Explanation:** The findtime parameter defines the time window during which a certain number of failed attempts (maxretry) must occur to trigger a ban. It allows the system to distinguish between a user occasionally forgetting a password and a rapid-fire brute-force attack.

---

## Part 8 — Docker Compose & Container Security

### 8.1 Docker Compose

**`docker-compose.yml` contents:**

```yaml
services:
  web:
    build: .
    ports:
      - "8080:80"
    networks:
      - app-net
    restart: unless-stopped

  monitor:
    image: nginx:alpine
    ports:
      - "8081:80"
    networks:
      - app-net
    restart: unless-stopped

networks:
  app-net:
    driver: bridge
```

**Bring up and verify:**

```bash
docker compose up -d
docker compose ps
```

**Output:**

```
NAME                                      IMAGE                                      COMMAND                  SERVICE   CREATED             STATUS             PORTS
css-262-midterm-project-zarip057-monitor-1   nginx:alpine                              "/docker-entrypoint.…"   monitor   About an hour ago   Up About an hour   0.0.0.0:8081->80/tcp, [::]:8081->80/tcp
css-262-midterm-project-zarip057-web-1       css-262-midterm-project-zarip057-web      "/docker-entrypoint.…"   web       About an hour ago   Up About an hour   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
```

**Verification of both services:**

```bash
curl -s localhost:8080 | head -5
curl -s localhost:8081 | head -5
```

**Output:**

```
<h1>Zarip - CSS262 Midterm Project</h1>
<p>This is my secure web server</p>

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
```

**Explanation:** A named Docker network provides built-in service discovery via DNS, allowing containers to communicate using service names (like web or db) instead of unstable IP addresses, while providing better isolation than the default bridge.

---

### 8.2 Non-Root Container User

**Updated `Dockerfile` (show only the changed lines):**

```dockerfile
RUN touch /var/run/nginx.pid && \
    chown -R nginx:nginx /var/run/nginx.pid /var/cache/nginx /var/log/nginx /etc/nginx/conf.d

EXPOSE 80
USER nginx
```

**Rebuild and verify:**

```bash
docker compose build
docker compose up -d
docker exec $(docker compose ps -q web) whoami
```

**Output:**

```
[+] Building 1/1
✔ css-262-midterm-project-zarip057-web  Built
[+] Running 2/2
✔ Container css-262-midterm-project-zarip057-web-1      Running
✔ Container css-262-midterm-project-zarip057-monitor-1  Running
nginx
```

**Explanation:** If a container is compromised, a root user inside the container could potentially exploit kernel vulnerabilities to gain root access to the entire host system. Using the USER directive limits the "blast radius" by ensuring the process has the minimum necessary privileges.
---

### 8.3 Trivy Vulnerability Scan

**Scan command:**

```bash
trivy image css-262-midterm-project-zarip057-web
```

**Summary output (vulnerability counts by severity):**

```
css-262-midterm-project-zarip057-web (alpine 3.23.4)
===================================================
Total: 3 (UNKNOWN: 0, LOW: 0, MEDIUM: 2, HIGH: 1, CRITICAL: 0)
```

**HIGH/CRITICAL findings:**

| CVE ID | Package | Severity | Proposed Fix |
|--------|---------|----------|--------------|
| CVE-2026-27135 | nghttp2-libs | HIGH | Update the base image or upgrade nghttp2-libs to version 1.68.1 or later. |


**Explanation:** A CRITICAL severity rating means the vulnerability is likely easy to exploit and may allow serious compromise. My scan did not show CRITICAL CVEs, but it did show one HIGH CVE in `nghttp2-libs`, so the safest fix is to update the affected package or rebuild from a patched base image.
---

## Part 9 — Monitoring & Alerting Scripts

### 9.1 Nginx Log Analysis Script

**Full `scripts/log_monitor.sh`:**

```bash
#!/bin/bash
set -euo pipefail

LOG_FILE="/var/log/nginx/access.log"

[ -f "$LOG_FILE" ] || sudo touch "$LOG_FILE"

if [[ "${1:-}" == "--last" && -n "${2:-}" ]]; then
    DATA=$(tail -n "$2" "$LOG_FILE")
    echo "--- Analysing last $2 lines ---"
else
    DATA=$(cat "$LOG_FILE")
    echo "--- Analysing full log ---"
fi

echo "1. Top 5 Client IPs:"
echo "$DATA" | awk '{print $1}' | sort | uniq -c | sort -nr | head -5

echo -e "\n2. Total 4xx responses: $(echo "$DATA" | awk '$9 ~ /^4/ {print $9}' | wc -l)"
echo "3. Total 5xx responses: $(echo "$DATA" | awk '$9 ~ /^5/ {print $9}' | wc -l)"

echo -e "\n4. Most requested path:"
echo "$DATA" | awk '{print $7}' | sort | uniq -c | sort -nr | head -1
```

**Test run (full log):**

```bash
sudo ./scripts/log_monitor.sh
```

**Output:**

```
—— Analysing full log ——
1. Top 5 Client IPs:
     33 127.0.0.1
      6 ::1

2. Total 4xx responses: 1
3. Total 5xx responses: 0

4. Most requested path:
     38 /
```

**Test run (last 100 lines):**

```bash
sudo ./scripts/log_monitor.sh --last 100
```

**Output:**

```
—— Analysing last 100 lines ——
1. Top 5 Client IPs:
     33 127.0.0.1
      6 ::1

2. Total 4xx responses: 1
3. Total 5xx responses: 0

4. Most requested path:
     38 /
```

**Explanation:** Analyzing the top requesting IPs is vital for security because it helps identify potential DDoS attacks, aggressive web scrapers, or botnets that are targeting specific resources before they cause a service outage.

---

### 9.2 Health Check Script & Cron Job

**Full `scripts/health_check.sh`:**

```bash
#!/bin/bash
set -euo pipefail

NGINX=$(systemctl is-active nginx || echo "inactive")
FAIL2BAN=$(systemctl is-active fail2ban || echo "inactive")
DOCKER=$(systemctl is-active docker || echo "inactive")
HTTP_CODE=$(curl -o /dev/null -s -w "%{http_code}" http://localhost || echo "000")

STATUS="OK"

if [[ "$NGINX" != "active" ]] || \
   [[ "$FAIL2BAN" != "active" ]] || \
   [[ "$DOCKER" != "active" ]] || \
   [[ "$HTTP_CODE" != "200" && "$HTTP_CODE" != "301" ]]; then
    STATUS="DEGRADED"
fi

LOG_ENTRY="[$(date '+%Y-%m-%d %H:%M:%S')] nginx=$NGINX fail2ban=$FAIL2BAN docker=$DOCKER http=$HTTP_CODE STATUS=$STATUS"
echo "$LOG_ENTRY" >> /var/log/health_check.log

if [[ "$STATUS" == "OK" ]]; then
    exit 0
else
    exit 1
fi
```

**Cron setup:**

```bash
sudo chmod +x scripts/health_check.sh
crontab -l
```

**Crontab output:**

```
*/5 * * * * /home/kali/css-262-midterm-project-zarip057/scripts/health_check.sh
```

**Log entries from `/var/log/health_check.log`:**

```
[2026-05-07 10:10:01] nginx=active fail2ban=active docker=active http=301 STATUS=OK
[2026-05-07 10:15:01] nginx=active fail2ban=active docker=active http=301 STATUS=OK
[2026-05-07 10:20:02] nginx=active fail2ban=active docker=active http=301 STATUS=OK
```

**Explanation:** The script exits with code 1 so that automation tools or cron-monitoring services can programmatically detect a failure. This non-zero exit status acts as a "tripwire" that can trigger email alerts or automated recovery actions in a production pipeline.

---

## Reflection Questions

Answer each question in your own words (3–5 sentences each).

**Q6 — Why is a self-signed certificate insufficient for production use? What would you use instead, and how does it establish trust differently?**

> A self-signed certificate is insufficient for production because it is not validated by a trusted third-party Certificate Authority (CA), causing browsers to display a "Not Secure" warning to visitors. This warning damages user trust and can discourage users from interacting with the site. In a production environment, I would use a certificate from a trusted CA like Let's Encrypt. These authorities establish trust through a validation process that proves I own the domain, allowing browsers to automatically verify the site's identity without manual intervention from the user.

**Q7 — What is the difference between Fail2ban banning an IP and UFW blocking a port? Can the two mechanisms complement each other? Give a concrete example.**

> The primary difference is that UFW (Uncomplicated Firewall) provides static protection by opening or closing ports based on fixed rules, whereas Fail2ban provides dynamic protection by analyzing log files for malicious behavior. These two mechanisms complement each other by providing layered security: UFW acts as the perimeter fence, and Fail2ban acts as a security guard monitoring behavior. For a concrete example, you might use UFW to keep port 2222 open for your team, while Fail2ban automatically blocks any specific IP address that attempts to "brute-force" that port with five failed login attempts.

**Q8 — What security risk does running a container process as root introduce? How does adding a `USER` directive to your Dockerfile mitigate that risk, and what are its limitations?**

> Running a container as root is dangerous because if an attacker compromises the application, they inherit root privileges, which could lead to a container breakout where they gain control of the host system. Adding a USER directive mitigates this risk by enforcing the principle of least privilege, ensuring the application runs as a restricted user that cannot modify system-critical files. However, its limitations include the fact that it does not protect against kernel exploits or misconfigured volume mounts, meaning it must be combined with other security practices like using minimal base images.

---

## Self-Assessment Checklist

Before submitting, confirm:

- [x] `configs/nginx-ssl.conf` — HTTPS server block + HTTP redirect + all 4 security headers
- [x] `configs/fail2ban/jail.local` — `[sshd]` and `[nginx-http-auth]` jails, both enabled
- [x] `docker-compose.yml` — two services, named network, correct port mappings
- [x] `Dockerfile` — includes `USER` directive switching away from root
- [x] `scripts/log_monitor.sh` — `set -euo pipefail`, `--last N` support, all 4 outputs
- [x] `scripts/health_check.sh` — checks services + HTTP, logs with timestamp to `/var/log/health_check.log`
- [x] `FINAL_REPORT.md` — all sections filled, terminal output pasted as code blocks
- [x] All 3 reflection questions answered
- [x] `## Video` section contains a working YouTube link
- [x] Video is under 10 minutes and demonstrates all 4 parts live
