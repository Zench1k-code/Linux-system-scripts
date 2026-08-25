[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/eFpyWpg7)
# Midterm Project: Deploy & Secure a Portfolio Web Server

**Assigned:** Week 12  
**Due:** Week 14  
**Points:** 30 (20% of course grade)  
**Individual work** — collaboration is not permitted  

---

## Overview

You are a junior Linux administrator. Your task is to deploy a simple Nginx web server on your VM, harden it using the security practices covered in the course, and document everything you did.

By the end, your VM will have: a running web server with proper user management, automated setup, a secured network perimeter, audit logging, a containerized version of the app, and a vulnerability scan report.

---

## Deliverables

Submit everything to your **GitHub Classroom repo** (link provided on LMS):

| File | Description |
|------|-------------|
| `bootstrap.sh` | Automation script (Part 1) |
| `Dockerfile` | Container definition (Part 5) |
| `configs/sshd_config` | Your hardened SSH config (Part 4) |
| `configs/ufw-rules.sh` | Script that applies your firewall rules (Part 4) |
| `configs/auditd.rules` | Your auditd watch rules (Part 5) |
| `PROJECT_REPORT.md` | Full project report (fill in `REPORT_TEMPLATE.md`) |

`PROJECT_REPORT.md` must include a `## Video` section with a YouTube link to your 10-minute presentation (unlisted is fine).

---

## Parts & Points

### Part 1 — System Setup & Automation (5 pts)
*Lectures 1, 2, 3, 5*

**1.1 — Users, Groups & Permissions (2 pts)**

- Create user `webadmin` with sudo privileges and user `visitor` (no sudo)
- Create group `webteam` and add `webadmin` to it
- Create directory `/srv/portfolio` owned by `root:webteam`
- Set the **SGID bit** on `/srv/portfolio` so new files inherit the `webteam` group
- Set permissions so `webteam` members can read/write but `visitor` cannot

Verify with:
```bash
ls -ld /srv/portfolio
stat /srv/portfolio
```

**1.2 — Bash Automation Script (3 pts)**

Write `bootstrap.sh` that automates the above. Requirements:

- Starts with `#!/bin/bash` and `set -euo pipefail`
- Accepts a `--user` argument (the name of the webadmin user to create)
- Creates the user, group, and directory if they don't exist (idempotent — safe to run twice)
- Logs every action with a timestamp to `/var/log/bootstrap.log`
- Prints a summary when done

```bash
sudo ./bootstrap.sh --user webadmin
```

---

### Part 2 — Services & Storage (4 pts)
*Lectures 3, 4, 7*

**2.1 — Install & Enable Nginx (1 pt)**

- Install Nginx using `apt`
- Enable it with `systemctl enable nginx` and start it
- Verify the service is `active (running)` with `systemctl status nginx`

**2.2 — LVM Volume (2 pts)**

- Create a new physical volume (PV) from an available disk or partition
- Create a volume group (VG) named `webvg` and a logical volume (LV) named `webdata` of at least 512MB
- Format as ext4 and mount at `/srv/portfolio/data`
- Add to `/etc/fstab` with mount options `noexec,nosuid`
- Verify with `lsblk` and `df -h /srv/portfolio/data`

**2.3 — Custom Web Page (1 pt)**

- Create a simple HTML page (your name + "CSS262 Midterm Project") in `/srv/portfolio/`
- Configure Nginx to serve it from `/srv/portfolio/`
- Verify with `curl -s localhost | head -20`

---

### Part 3 — Network Configuration (2 pts)
*Lecture 6*

**3.1 — Document Your Network (1 pt)**

Run and include the output of:
```bash
ip addr show
ip route
cat /etc/resolv.conf
```

**3.2 — Verify Connectivity (1 pt)**

- Look up your VM's gateway IP using `ip route`
- Confirm DNS resolution with `dig google.com` (or `nslookup`)
- Confirm reachability with `ping -c 4 8.8.8.8`

Include the command output in your report.

---

### Part 4 — Security Hardening (6 pts)
*Lectures 8, 9, 10*

**4.1 — SSH Hardening (2 pts)**

- Generate an Ed25519 key pair: `ssh-keygen -t ed25519`
- Add the public key to `~/.ssh/authorized_keys` for `webadmin`
- Edit `/etc/ssh/sshd_config` and set:
  - `PasswordAuthentication no`
  - `PermitRootLogin no`
  - `Port 2222`
  - `MaxAuthTries 3`
- Restart sshd and verify with `sudo sshd -T | grep -E 'passwordauth|permitroot|port|maxauth'`
- Save your final config as `configs/sshd_config`

**4.2 — Firewall Rules (2 pts)**

Using UFW (or iptables), configure:
- Default deny incoming, allow outgoing
- Allow SSH on port 2222
- Allow HTTP (port 80) and HTTPS (port 443)
- Enable UFW logging
- Verify with `sudo ufw status verbose`

Save your rules as a shell script `configs/ufw-rules.sh` that re-applies them from scratch.

**4.3 — SELinux / AppArmor (2 pts)**

*On Ubuntu (AppArmor):*
- Verify AppArmor is active: `sudo aa-status`
- Check that the Nginx AppArmor profile is loaded: `sudo aa-status | grep nginx`
- Restore Nginx to its default profile if it was changed: `sudo aa-enforce /etc/apparmor.d/usr.sbin.nginx`

*On CentOS/RHEL (SELinux):*
- Verify SELinux is enforcing: `getenforce`
- Check Nginx process context: `ps auxZ | grep nginx`
- Restore default file contexts: `sudo restorecon -Rv /srv/portfolio`

Include the command output in your report.

---

### Part 5 — Monitoring, Containers & Vulnerability Scan (3 pts)
*Lectures 11, 12, 13*

**5.1 — Audit Logging (1 pt)**

- Add an auditd watch rule for writes to `/etc/passwd`:
  ```bash
  sudo auditctl -w /etc/passwd -p wa -k passwd_changes
  ```
- Save the rule to `/etc/audit/rules.d/midterm.rules` (copy as `configs/auditd.rules`)
- Trigger an event (e.g. `sudo touch /etc/passwd`) and verify with:
  ```bash
  sudo ausearch -k passwd_changes
  ```
- Include the `ausearch` output in your report

**5.2 — Docker Container (1 pt)**

- Write a `Dockerfile` that:
  - Uses `nginx:alpine` as base image
  - Copies your custom HTML page into the default Nginx web root
  - Exposes port 80
- Build the image: `docker build -t portfolio .`
- Run it: `docker run -d -p 8080:80 --name portfolio portfolio`
- Verify: `curl -s localhost:8080 | head -5`

**5.3 — Vulnerability Scan (1 pt)**

- Install and run Lynis: `sudo lynis audit system`
- Find the **Hardening Index** score in the output
- List **3 specific suggestions** from the Lynis output (copy the exact suggestion text)
- For each suggestion, write one sentence explaining what you would do to fix it

---

## Report

Use `REPORT_TEMPLATE.md` as your starting point. Rename it to `PROJECT_REPORT.md` and fill it in.

For every task, you must include:
1. The exact command(s) you ran
2. The terminal output (pasted as a code block, not a screenshot)
3. A brief explanation (1–2 sentences) of what it does and why it matters for security

The report ends with 5 reflection questions — answer them in your own words.

---

## Video Presentation

- Max 10 minutes, screen recording + audio
- Upload to YouTube (unlisted is fine) — paste the link in `PROJECT_REPORT.md` under `## Video`
- Your video must demonstrate:
  - Nginx serving your custom page (`curl localhost`)
  - SSH key login working (`ssh -p 2222 webadmin@localhost`)
  - Firewall rules (`sudo ufw status verbose`)
  - Docker container running (`docker ps`, `curl localhost:8080`)
  - Your Lynis hardening score
- Explain your security decisions out loud as you demonstrate — don't just click

---

## Grading Summary

| Component | Points |
|-----------|--------|
| Part 1: System Setup & Automation | 5 |
| Part 2: Services & Storage | 4 |
| Part 3: Network Configuration | 2 |
| Part 4: Security Hardening | 6 |
| Part 5: Monitoring, Containers & Scanning | 3 |
| Report (completeness, output, explanations, reflection) | 5 |
| Video (demo, explanation, time limit) | 5 |
| **Total** | **30** |

---

## Academic Integrity

- This is **individual work**. Do not share scripts or configs.
- You must run every command on your own VM and include the real output.
- Pasting output from someone else's machine is plagiarism.
- AI tools are allowed for learning — but you must understand and explain every line in your video.

---

## Resources

- Lecture slides and READMEs: `lectures/lecture-NN/`
- `man nginx`, `man sshd_config`, `man ufw`, `man auditctl`, `man lynis`
- [Nginx Beginner's Guide](https://nginx.org/en/docs/beginners_guide.html)
- [Ubuntu UFW documentation](https://help.ubuntu.com/community/UFW)
- [Lynis documentation](https://cisofy.com/lynis/)
- [Docker reference](https://docs.docker.com/engine/reference/builder/)
