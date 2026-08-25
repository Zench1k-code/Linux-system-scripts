# Quick Start — Final Project

---

## What You're Building

Four additions on top of your midterm Nginx server:

1. **HTTPS** — TLS certificate + HTTP redirect + security headers
2. **Fail2ban** — Automatic IP banning for SSH and Nginx brute-force attempts
3. **Docker Compose** — Multi-service stack + non-root container + Trivy scan
4. **Monitoring scripts** — Nginx log analyser + cron-scheduled health check

You work in your **existing midterm repo**. There is no new Classroom assignment — push everything to the same repo.

---

## Before You Start

Make sure your midterm setup is still working:

```bash
sudo systemctl is-active nginx        # should print: active
sudo ufw status | head -5             # should show UFW enabled
docker ps                             # should show your portfolio container (or rebuild below)
```

If the Docker container stopped, rebuild it:

```bash
cd ~/your-midterm-repo
docker build -t portfolio .
docker run -d -p 8080:80 --name portfolio portfolio
```

---

## Steps

### 1. Set Up New Repo Structure

```bash
mkdir -p configs/fail2ban scripts
cp FINAL_REPORT_TEMPLATE.md FINAL_REPORT.md
```

Your repo additions when done:

```
your-midterm-repo/
├── configs/
│   ├── nginx-ssl.conf          ← NEW
│   ├── fail2ban/
│   │   └── jail.local          ← NEW
│   ├── sshd_config             (midterm)
│   ├── ufw-rules.sh            (midterm)
│   └── auditd.rules            (midterm)
├── scripts/
│   ├── log_monitor.sh          ← NEW
│   └── health_check.sh         ← NEW
├── docker-compose.yml          ← NEW
├── Dockerfile                  (midterm — updated for Part 8.2)
├── FINAL_REPORT.md             ← NEW (filled from template)
├── FINAL_REPORT_TEMPLATE.md    ← keep as reference
└── PROJECT_REPORT.md           (midterm)
```

### 2. Work Through Each Part

Follow `README.md` in order (Parts 6 → 9). After each part:

```bash
git add .
git commit -m "Complete Part 6: HTTPS and TLS"
git push
```

### 3. Record Your Video

Same rules as the midterm: screen capture with audio, max 10 minutes, uploaded to YouTube (unlisted). Cover all 4 new parts. Paste the URL into `FINAL_REPORT.md` under `## Video`.

### 4. Submit

```bash
git add .
git commit -m "Final project submission"
git push
```

---

## Common Issues

| Issue | Fix |
|-------|-----|
| `nginx: [emerg] SSL_CTX_use_certificate_file failed` | Check that the path in `ssl_certificate` exactly matches where openssl wrote the `.crt` file |
| `nginx -t` reports a syntax error | Run `sudo nginx -t 2>&1` for the full error; check for missing semicolons or unmatched braces |
| Curl still returns HTTP (not redirected) | Make sure you reloaded Nginx after editing: `sudo systemctl reload nginx` |
| `fail2ban-client status sshd` shows "Sorry but jail sshd does not exist" | The jail didn't load; check `sudo journalctl -u fail2ban -n 20` for the parse error in `jail.local` |
| Fail2ban can't find the log file | Confirm the `logpath` in `jail.local` matches the actual file: `ls /var/log/auth.log` |
| `docker compose: command not found` | Install the Compose plugin: `sudo apt install docker-compose-plugin -y` |
| Docker build fails after adding `USER nginx` | The `nginx` user must exist in the base image. `nginx:alpine` already has it — no extra steps needed |
| `trivy: command not found` | Follow the installation steps in `README.md` Part 8.3; make sure you ran `sudo apt update` after adding the repo |
| `health_check.sh: permission denied` | Run `sudo chmod +x scripts/health_check.sh` |
| Cron job not writing to the log | Check the full path in your crontab entry — cron doesn't know your `$HOME`; use the absolute path like `/home/youruser/repo/scripts/health_check.sh` |

---

## Useful Commands Reference

```bash
# Part 6 — HTTPS & TLS
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/portfolio.key \
  -out /etc/ssl/certs/portfolio.crt \
  -subj "/CN=localhost/O=CSS262/C=KZ"
sudo nginx -t
sudo systemctl reload nginx
curl -k https://localhost
curl -I http://localhost
curl -Ik https://localhost | grep -E 'Strict-Transport|X-Frame|X-Content|Content-Security'

# Part 7 — Fail2ban
sudo apt install fail2ban -y
sudo cp configs/fail2ban/jail.local /etc/fail2ban/jail.local
sudo systemctl restart fail2ban
sudo systemctl enable fail2ban
sudo fail2ban-client status
sudo fail2ban-client status sshd
sudo fail2ban-client status nginx-http-auth
sudo journalctl -u fail2ban -n 30

# Part 8 — Docker Compose & Security
docker compose up -d
docker compose ps
docker compose down
docker compose build
docker exec $(docker compose ps -q web) whoami
trivy image portfolio

# Part 9 — Monitoring Scripts
sudo ./scripts/log_monitor.sh
sudo ./scripts/log_monitor.sh --last 100
sudo ./scripts/health_check.sh
cat /var/log/health_check.log
crontab -l
```

---

## Final Checklist

- [ ] `configs/nginx-ssl.conf` — HTTPS block, redirect block, 4 security headers
- [ ] `configs/fail2ban/jail.local` — `[sshd]` and `[nginx-http-auth]` jails
- [ ] `docker-compose.yml` — two services, named network
- [ ] `Dockerfile` — `USER` directive present
- [ ] `scripts/log_monitor.sh` — runs, `--last N` works, 4 outputs
- [ ] `scripts/health_check.sh` — runs, logs to `/var/log/health_check.log`, scheduled in cron
- [ ] `FINAL_REPORT.md` — all sections filled, output as code blocks, 3 reflections answered
- [ ] `## Video` section has a working YouTube link
- [ ] Video is under 10 minutes
