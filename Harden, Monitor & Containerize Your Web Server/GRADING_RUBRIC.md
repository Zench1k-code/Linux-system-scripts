# Grading Rubric — Final Project

**Total: 40 points**  
**Graded by:** Instructor (manual review of GitHub repo + YouTube video)

---

## How to Grade

1. Open the student's GitHub Classroom repo (same repo as midterm — check for new files)
2. Read `FINAL_REPORT.md` — check each section against this rubric
3. Verify config files and scripts exist with the correct content
4. Click the YouTube link in the `## Video` section
5. Record scores below and enter total in LMS

---

## Part 6 — HTTPS & TLS (8 pts)

### 6.1 Self-Signed Certificate & HTTPS (4 pts)

| Criterion | Points | Notes |
|-----------|--------|-------|
| `openssl req -x509` command run; certificate and key files generated | 1 | Check output in report shows certificate written to `/etc/ssl/certs/portfolio.crt` |
| `configs/nginx-ssl.conf` exists in repo; contains `listen 443 ssl`, `ssl_certificate`, `ssl_certificate_key` directives | 1 | File must be present — not just described |
| Nginx serves HTTPS; `curl -k https://localhost` output in report shows portfolio HTML | 1 | |
| Nginx config is syntactically valid; student ran `sudo nginx -t` with `syntax is ok` output in report | 1 | |

**Score: __ / 4**

---

### 6.2 HTTP → HTTPS Redirect (2 pts)

| Criterion | Points | Notes |
|-----------|--------|-------|
| Port 80 server block contains `return 301 https://...` | 1 | Check `configs/nginx-ssl.conf` for the redirect block |
| `curl -I http://localhost` output in report shows `301 Moved Permanently` with `Location: https://...` | 1 | |

**Score: __ / 2**

---

### 6.3 HTTP Security Headers (2 pts)

| Criterion | Points | Notes |
|-----------|--------|-------|
| `configs/nginx-ssl.conf` contains all 4 `add_header` directives: HSTS, X-Frame-Options, X-Content-Type-Options, Content-Security-Policy | 1 | All 4 must be present for full point; 0.5 if 2–3 present |
| `curl -Ik https://localhost` output in report shows all 4 headers in the response | 1 | |

**Score: __ / 2**

---

## Part 7 — Fail2ban (6 pts)

### 7.1 SSH Jail (3 pts)

| Criterion | Points | Notes |
|-----------|--------|-------|
| `configs/fail2ban/jail.local` exists in repo; contains `[sshd]` section with `enabled = true`, `port = 2222` | 1 | |
| `maxretry = 3` and a non-zero `bantime` set in the config | 1 | Accept any reasonable bantime (≥ 5 min) |
| `fail2ban-client status sshd` output in report shows the jail is active | 1 | |

**Score: __ / 3**

---

### 7.2 Nginx Jail (3 pts)

| Criterion | Points | Notes |
|-----------|--------|-------|
| `configs/fail2ban/jail.local` contains `[nginx-http-auth]` section with `enabled = true` | 1 | |
| `logpath` points to a valid Nginx log file; `maxretry` and `bantime` set | 1 | |
| `fail2ban-client status nginx-http-auth` output in report shows the jail is active | 1 | |

**Score: __ / 3**

---

## Part 8 — Docker Compose & Container Security (10 pts)

### 8.1 Docker Compose (4 pts)

| Criterion | Points | Notes |
|-----------|--------|-------|
| `docker-compose.yml` exists in repo with at least two named services | 1 | |
| Both services are on a named network; port mappings present (8080:80 and 8081:80) | 1 | Accept slightly different ports if explained |
| `docker compose ps` output in report shows both services as `running` | 1 | |
| Both `curl localhost:8080` and `curl localhost:8081` outputs present in report | 1 | |

**Score: __ / 4**

---

### 8.2 Non-Root Container User (3 pts)

| Criterion | Points | Notes |
|-----------|--------|-------|
| `Dockerfile` in repo contains a `USER` directive switching away from root | 1 | |
| `docker exec <id> whoami` output in report shows a non-root user (e.g. `nginx`) | 1 | |
| Student rebuilt the image after adding `USER` — evidence in report (build output or `docker images` showing recent timestamp) | 1 | |

**Score: __ / 3**

---

### 8.3 Trivy Vulnerability Scan (3 pts)

| Criterion | Points | Notes |
|-----------|--------|-------|
| Trivy scan run against the portfolio image; summary table (severity counts) pasted in report | 1 | |
| HIGH/CRITICAL CVEs listed (or clean scan confirmed); not just the total count | 1 | Award full point for a confirmed-clean scan |
| For each HIGH/CRITICAL CVE: one sentence proposed fix present (or "scan was clean" noted) | 1 | |

**Score: __ / 3**

---

## Part 9 — Monitoring & Alerting Scripts (6 pts)

### 9.1 Nginx Log Analysis Script (3 pts)

| Criterion | Points | Notes |
|-----------|--------|-------|
| `scripts/log_monitor.sh` exists in repo; starts with `#!/bin/bash` and `set -euo pipefail` | 1 | |
| Script outputs all 4 required items: top 5 IPs, 4xx count, 5xx count, most-requested URL | 1 | Check report output, not just the script text |
| `--last N` argument accepted and applied; both run outputs present in report | 1 | |

**Score: __ / 3**

---

### 9.2 Health Check Script & Cron (3 pts)

| Criterion | Points | Notes |
|-----------|--------|-------|
| `scripts/health_check.sh` exists; `set -euo pipefail` present; checks at least nginx + HTTP response code | 1 | |
| `crontab -l` output in report shows the script scheduled (any interval ≤ 15 min) | 1 | |
| At least 3 log lines from `/var/log/health_check.log` pasted in report with timestamps | 1 | |

**Score: __ / 3**

---

## Report Quality (5 pts)

| Criterion | Points | Notes |
|-----------|--------|-------|
| All 4 parts documented — no section is empty or missing | 2 | Deduct 0.5 per missing section |
| Terminal output pasted as code blocks for every task (not described, not screenshots) | 1 | At least one code block per task |
| Explanations present (1–2 sentences per task showing understanding, not just "I ran this") | 1 | Security rationale expected |
| All 3 reflection questions answered in student's own words (3–5 sentences each) | 1 | 0.33 pts per question |

**Score: __ / 5**

---

## Video Presentation (5 pts)

| Criterion | Points | Notes |
|-----------|--------|-------|
| YouTube link present in `FINAL_REPORT.md` under `## Video` and is accessible | 1 | If link is broken or missing, award 0 for entire video section |
| Live demo covers all 4 parts: HTTPS, Fail2ban, Docker Compose, monitoring scripts | 2 | 0.5 per part |
| Student explains security decisions verbally (not just narrating clicks) | 1 | |
| Video is within the 10-minute limit | 1 | Deduct this point if video exceeds 10 minutes |

**Score: __ / 5**

---

## Score Sheet

| Component | Max | Score |
|-----------|-----|-------|
| 6.1 Self-Signed Certificate & HTTPS | 4 | __ |
| 6.2 HTTP → HTTPS Redirect | 2 | __ |
| 6.3 Security Headers | 2 | __ |
| 7.1 SSH Jail | 3 | __ |
| 7.2 Nginx Jail | 3 | __ |
| 8.1 Docker Compose | 4 | __ |
| 8.2 Non-Root Container User | 3 | __ |
| 8.3 Trivy Scan | 3 | __ |
| 9.1 Log Analysis Script | 3 | __ |
| 9.2 Health Check Script & Cron | 3 | __ |
| Report Quality | 5 | __ |
| Video Presentation | 5 | __ |
| **Total** | **40** | **__** |

---

## Grading Notes

<!-- Use this space for per-student notes -->
