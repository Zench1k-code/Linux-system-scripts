# Quick Start — Midterm Project

---

## What You're Building

A secure Nginx web server on your Linux VM, hardened using the tools from Lectures 1–13. You document everything in a report and record a 10-minute video demo.

---

## Prerequisites

- Linux VM running (Ubuntu 22.04 recommended — matches course labs)
- Git installed and GitHub account ready
- Completed or reviewed Lectures 1–13

---

## Steps

### 1. Accept the Assignment

1. Click the GitHub Classroom link posted on LMS
2. Accept the assignment — GitHub creates a private repo for you (e.g. `midterm-project-YOURNAME`)
3. Clone it to your VM:
   ```bash
   git clone https://github.com/SDU-CSS262-2026/midterm-project-YOURNAME.git
   cd midterm-project-YOURNAME
   ```

### 2. Set Up Your Repo Structure

Create the required folders and copy the report template:

```bash
mkdir -p configs
cp REPORT_TEMPLATE.md PROJECT_REPORT.md
```

Your repo will look like this when done:

```
midterm-project-YOURNAME/
├── bootstrap.sh
├── Dockerfile
├── PROJECT_REPORT.md
├── REPORT_TEMPLATE.md       ← keep this as reference
├── configs/
│   ├── sshd_config
│   ├── ufw-rules.sh
│   └── auditd.rules
└── README.md
```

### 3. Work Through Each Part

Follow `README.md` in order (Parts 1 → 5). For each task:

1. Run the commands on your VM
2. Copy the terminal output into `PROJECT_REPORT.md`
3. Write 1–2 sentences explaining what it does

**Tip:** Commit and push after each part so you don't lose work:
```bash
git add .
git commit -m "Complete Part 1: users and bootstrap script"
git push
```

### 4. Record Your Video

- Record a **screen capture with audio** (OBS Studio, Loom, or any tool you prefer)
- Max **10 minutes** — plan your demo before recording
- Show your terminal live; don't use pre-recorded clips or screenshots
- Cover at least: Nginx serving your page, SSH key login, firewall status, Docker container, Lynis score
- Upload to YouTube (set to **Unlisted** if you don't want it public)
- Paste the URL into `PROJECT_REPORT.md` under `## Video`

### 5. Final Checklist

Before pushing your final submission, verify:

- [ ] `bootstrap.sh` runs without errors: `sudo ./bootstrap.sh --user webadmin`
- [ ] `Dockerfile` builds: `docker build -t portfolio .`
- [ ] `configs/sshd_config` exists and contains the 4 required settings
- [ ] `configs/ufw-rules.sh` exists and is executable
- [ ] `configs/auditd.rules` exists
- [ ] `PROJECT_REPORT.md` has all sections filled (no empty placeholders)
- [ ] Terminal output is pasted as code blocks — not described or screenshot
- [ ] All 5 reflection questions answered
- [ ] `## Video` section has a working YouTube link
- [ ] Video is under 10 minutes

### 6. Submit

```bash
git add .
git commit -m "Final submission"
git push
```

That's it. The instructor reviews your repo and watches the video from the link in your report. There is no Actions/auto-grading for this project.

---

## Common Issues

| Issue | Fix |
|-------|-----|
| LVM: no free disk space | Add a second virtual disk in VirtualBox (Settings → Storage → Add disk) |
| SSH locked out after changing port | Make sure UFW allows the new port **before** restarting sshd |
| Docker: permission denied | Run `sudo usermod -aG docker $USER` then log out and back in |
| Lynis not found | Install with `sudo apt install lynis` |
| `ausearch` shows no results | Make sure auditd is running: `sudo systemctl status auditd`; trigger the event again |
| AppArmor profile not found for Nginx | Install it: `sudo apt install nginx-common` then check `ls /etc/apparmor.d/` |

---

## Useful Commands Reference

```bash
# Part 1
sudo useradd -m -s /bin/bash -G sudo webadmin
sudo groupadd webteam
sudo chown root:webteam /srv/portfolio
sudo chmod g+s /srv/portfolio

# Part 2
sudo pvcreate /dev/sdX
sudo vgcreate webvg /dev/sdX
sudo lvcreate -L 512M -n webdata webvg
sudo mkfs.ext4 /dev/webvg/webdata

# Part 4
ssh-keygen -t ed25519 -C "midterm"
sudo ufw default deny incoming
sudo ufw allow 2222/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw logging on
sudo ufw enable

# Part 5
sudo auditctl -w /etc/passwd -p wa -k passwd_changes
docker build -t portfolio .
docker run -d -p 8080:80 --name portfolio portfolio
sudo lynis audit system
```
