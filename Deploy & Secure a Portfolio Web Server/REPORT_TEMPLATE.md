# Midterm Project Report — Deploy & Secure a Portfolio Web Server

**Student Name:** Zarip Kanat  
**GitHub Username:** zarip057  
**Date:** 20.04.2026  
**VM OS:** Kali Linux Rolling  

---

## Video

> Paste your YouTube link here (unlisted is fine).

**Video URL:** https://youtu.be/h-pYFyeV6lk

---

## Part 1 — System Setup & Automation

### 1.1 Users, Groups & Permissions

**Commands run:**

```bash
sudo useradd -m -s /bin/bash webadmin
sudo usermod -aG sudo webadmin
sudo useradd -m visitor
sudo groupadd webteam
sudo usermod -aG webteam webadmin
sudo mkdir -p /srv/portfolio
sudo chown root:webteam /srv/portfolio
sudo chmod 2770 /srv/portfolio
```

**Output:**

```
(kali㉿kali)-[~/css-262-midterm-project-zarip057]
$ ls -ld /srv/portfolio
stat /srv/portfolio
id webadmin
id visitor
drwxrws--- 2 root webteam 4096 Apr 20 08:12 /srv/portfolio
  File: /srv/portfolio
  Size: 4096      	Blocks: 8          IO Block: 4096   directory
Device: 8,1	Inode: 5111811     Links: 2
Access: (2770/drwxrws---)  Uid: (    0/    root)   Gid: ( 1003/ webteam)
Access: 2026-04-20 08:12:09.888927949 -0400
Modify: 2026-04-20 08:12:09.888927949 -0400
Change: 2026-04-20 08:12:09.948927951 -0400
 Birth: 2026-04-20 08:12:09.888927949 -0400
uid=1001(webadmin) gid=1001(webadmin) groups=1001(webadmin),27(sudo),1003(webteam)
uid=1002(visitor) gid=1002(visitor) groups=1002(visitor)

(kali㉿kali)-[~/css-262-midterm-project-zarip057]
$
```

**Explanation:** The SGID bit ensures that all new files created in the directory inherit the group ownership, allowing controlled shared access.

---

### 1.2 Bash Automation Script (`bootstrap.sh`)

**Commands run to test it:**

```bash
sudo ./bootstrap.sh --user testuser
```

**Output:**

```
(kali㉿kali)-[~/css-262-midterm-project-zarip057]
$ sudo ./bootstrap.sh --user testuser
[sudo] password for kali: 
Mon Apr 20 08:31:54 AM EDT 2026 - Created user testuser
Mon Apr 20 08:31:55 AM EDT 2026 - Setup completed successfully
Done
```

**Key sections of `bootstrap.sh`:**

```bash
#!/bin/bash
set -euo pipefail
while [[ $# -gt 0 ]]; do
  case $1 in
    --user)
      USER_NAME="$2"
      shift 2
      ;;
    *)
      echo "Unknown argument: $1"
      exit 1
      ;;
  esac
done
log() {
  echo "$(date) - $1" | sudo tee -a "$LOG_FILE"
}

if ! id "$USER_NAME" &>/dev/null; then
  sudo useradd -m -s /bin/bash "$USER_NAME"
  log "Created user $USER_NAME"
fi

sudo groupadd -f webteam
sudo usermod -aG webteam "$USER_NAME"
sudo chown root:webteam /srv/portfolio
sudo chmod 2770 /srv/portfolio

log "Setup completed successfully"
echo "Done"

```

**Explanation:** The script automates user and directory creation. It uses strict mode to handle errors and logs actions to ensure reliability.

---

## Part 2 — Services & Storage

### 2.1 Nginx Service

**Commands run:**

```bash
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx
```

**Output:**

```
Active: active (running) since Mon 2026-04-20 08:39:56 EDT; 17s ago
```

**Explanation:** Nginx was installed and started successfully, allowing the server to serve web content.

---

### 2.2 LVM Volume

**Commands run:**

```bash
sudo pvcreate /dev/sdb
sudo vgcreate webvg /dev/sdb
sudo lvcreate -L 512M -n webdata webvg
sudo mkfs.ext4 /dev/webvg/webdata
sudo mount /dev/webvg/webdata /srv/portfolio/data
```

**Output:**

```
┌──(kali㉿kali)-[~/css-262-midterm-project-zarip057]
└─$ lsblk                                                   
sudo df -h /srv/portfolio/data
NAME            MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda               8:0    0 80.1G  0 disk 
└─sda1            8:1    0 80.1G  0 part /
sdb               8:16   0   10G  0 disk 
└─webvg-webdata 254:0    0  512M  0 lvm  /srv/portfolio/data
sr0              11:0    1 1024M  0 rom  
[sudo] password for kali: 
Filesystem                 Size  Used Avail Use% Mounted on
/dev/mapper/webvg-webdata  488M  152K  452M   1% /srv/portfolio/data
                                                                       
```

**`/etc/fstab` entry added:**

```
/dev/webvg/webdata /srv/portfolio/data ext4 defaults,noexec,nosuid 0 0
```

**Explanation:** LVM allows flexible disk management by creating logical volumes on top of physical storage. The noexec and nosuid options improve security by preventing execution of binaries and disabling privilege escalation via SUID programs.

---

### 2.3 Custom Web Page

**Nginx config change (if any):**

```nginx
server {
    listen 80 default_server;
    root /srv/portfolio;
    index index.html;
}
```

**Verification:**

```bash
curl -s localhost | head -20
```

**Output:**

```
<h1>Zarip - CSS262 Midterm Project</h1>
<p>This is my secure web server</p>
```

---

## Part 3 — Network Configuration

### 3.1 Network State

```bash
ip addr show
```

```
┌──(kali㉿kali)-[~]
└─$ ip addr show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:63:b0:05 brd ff:ff:ff:ff:ff:ff
    inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic noprefixroute eth0
       valid_lft 84280sec preferred_lft 84280sec
    inet6 fd17:625c:f037:2:e138:3a40:c181:be0f/64 scope global dynamic noprefixroute 
       valid_lft 86298sec preferred_lft 14298sec
    inet6 fe80::30ac:2852:6091:eea/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
```

```bash
ip route
```

```
┌──(kali㉿kali)-[~/css-262-midterm-project-zarip057]
└─$ ip route
default via 10.0.2.2 dev eth0 proto dhcp src 10.0.2.15 metric 100 
10.0.2.0/24 dev eth0 proto kernel scope link src 10.0.2.15 metric 100 
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 
```

```bash
cat /etc/resolv.conf
```

```
┌──(kali㉿kali)-[~/css-262-midterm-project-zarip057]
└─$ cat /etc/resolv.conf
# Generated by NetworkManager
nameserver 10.14.139.131
nameserver fd17:625c:f037:2::3
```

### 3.2 Connectivity Check

```bash
dig google.com +short
ping -c 4 8.8.8.8
```

**Output:**

```
(kali㉿kali)-[~]
$ dig google.com +short
ping -c 4 8.8.8.8
64.233.164.102
64.233.164.100
64.233.164.139
64.233.164.101
64.233.164.113
64.233.164.138
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=255 time=80.8 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=255 time=82.2 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=255 time=82.7 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=255 time=83.3 ms

--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3001ms
rtt min/avg/max/mdev = 80.753/82.228/83.326/0.948 ms
```

**Explanation:**The system has a valid IP, gateway, and DNS, allowing communication with external networks.

---

## Part 4 — Security Hardening

### 4.1 SSH Hardening

**Key generation:**

```bash
ssh-keygen -t ed25519
```

**`sshd_config` changes (show only the lines you changed):**

```
PasswordAuthentication no
PermitRootLogin no
Port 2222
MaxAuthTries 3
```

**Verification:**

```bash
sudo sshd -T | grep -E 'passwordauth|permitroot|port|maxauth'
```

**Output:**

```
(kali㉿kali)-[~]
$ sudo sshd -T | grep -E 'passwordauth|permitroot|port|maxauth'
port 2222
maxauthtries 3
permitrootlogin no
passwordauthentication no
gatewayports no
```

**Explanation:** Disabling password authentication prevents brute-force attacks and improves security.

---

### 4.2 Firewall Rules

**Commands run:**

```bash
sudo ufw default deny incoming
sudo ufw allow 2222/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw default allow outgoing
sudo ufw logging on
sudo ufw status verbose
```

**Verification:**

```bash
sudo ufw status verbose
```

**Output:**

```
┌──(kali㉿kali)-[~/css-262-midterm-project-zarip057]
└─$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
2222/tcp                   ALLOW IN    Anywhere                  
80/tcp                     ALLOW IN    Anywhere                  
443/tcp                    ALLOW IN    Anywhere                  
2222/tcp (v6)              ALLOW IN    Anywhere (v6)             
80/tcp (v6)                ALLOW IN    Anywhere (v6)             
443/tcp (v6)               ALLOW IN    Anywhere (v6) 
```

**Explanation:** A default deny policy blocks unauthorized access and only allows necessary services.

---

### 4.3 SELinux / AppArmor

**Commands run:**

```bash
sudo aa-status
sudo aa-status | grep nginx
sudo apt install nginx-common -y
sudo aa-status | grep nginx
sudo aa-enforce /etc/apparmor.d/usr.sbin.nginx
```

**Output:**

```
┌──(kali㉿kali)-[~/css-262-midterm-project-zarip057]
└─$ sudo aa-status
sudo aa-status | grep nginx
sudo apt install nginx-common -y
sudo aa-status | grep nginx
sudo aa-enforce /etc/apparmor.d/usr.sbin.nginx
apparmor module is loaded.
114 profiles are loaded.
14 profiles are in enforce mode.
24 profiles are in complain mode.
0 profiles are in prompt mode.
0 profiles are in kill mode.
76 profiles are in unconfined mode.
Summary:
  Upgrading: 0, Installing: 0, Removing: 0, Not Upgrading: 636
   /usr/sbin/nginx (51702) docker-default
   /usr/sbin/nginx (51778) docker-default
   /usr/sbin/nginx (51779) docker-default
   /usr/sbin/nginx (51780) docker-default
   /usr/sbin/nginx (51781) docker-default
Profile for /etc/apparmor.d/usr.sbin.nginx not found, skipping
```

**Explanation:**AppArmor restricts what nginx can access, even if it has file permissions. This reduces the impact of a compromised web server.

---

## Part 5 — Monitoring, Containers & Vulnerability Scan

### 5.1 Audit Logging

**Rule added:**

```bash
sudo auditctl -w /etc/passwd -p wa -k passwd_changes
```

**`configs/auditd.rules` content:**

```
-w /etc/passwd -p wa -k passwd_changes
```

**Triggering an event and checking the log:**

```bash
sudo touch /etc/passwd
sudo ausearch -k passwd_changes
```

**Output:**

```
time->Mon Apr 20 14:01:08 2026
type=PROCTITLE msg=audit(1776708068.791:357): proctitle=617564697463746C002D77002F6574632F706173737764002D70007761002D6B007061737377645F6368616E676573
type=SYSCALL msg=audit(1776708068.791:357): arch=c000003e syscall=44 success=yes exit=1084 a0=4 a1=7ffdb520b120 a2=43c a3=0 items=0 ppid=222727 pid=222728 auid=1000 uid=0 gid=0 euid=0 suid=0 fsuid=0 egid=0 sgid=0 fsgid=0 tty=pts2 ses=2 comm="auditctl" exe="/usr/sbin/auditctl" subj=unconfined key=(null)
type=CONFIG_CHANGE msg=audit(1776708068.791:357): auid=1000 ses=2 subj=unconfined op=add_rule key="passwd_changes" list=4 res=1
----
time->Mon Apr 20 14:02:41 2026
type=PROCTITLE msg=audit(1776708161.808:364): proctitle=746F756368002F6574632F706173737764
type=PATH msg=audit(1776708161.808:364): item=0 name="/etc/passwd" inode=4850260 dev=08:01 mode=0100644 ouid=0 ogid=0 rdev=00:00 nametype=NORMAL cap_fp=0 cap_fi=0 cap_fe=0 cap_fver=0 cap_frootid=0
type=CWD msg=audit(1776708161.808:364): cwd="/home/kali/css-262-midterm-project-zarip057"
type=SYSCALL msg=audit(1776708161.808:364): arch=c000003e syscall=257 success=yes exit=3 a0=ffffffffffffff9c a1=7ffe26d386c5 a2=941 a3=1b6 items=1 ppid=223511 pid=223512 auid=1000 uid=0 gid=0 euid=0 suid=0 fsuid=0 egid=0 sgid=0 fsgid=0 tty=pts2 ses=2 comm="touch" exe="/usr/bin/touch" subj=unconfined key="passwd_changes"
```

**Explanation:** This audit rule monitors changes to the /etc/passwd file, which stores user account information. It detects write and attribute changes, helping identify unauthorized modifications. This file is sensitive because it controls user accounts and system access.

---

### 5.2 Docker Container

**`Dockerfile` contents:**

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
            
```

**Build and run:**

```bash
docker build -t portfolio .
docker run -d -p 8080:80 --name portfolio portfolio
curl -s localhost:8080 | head -5
docker ps 
```

**Output:**

```
CONTAINER ID   IMAGE       COMMAND                  CREATED       STATUS       PORTS                                     NAMES
d2678d23b424   portfolio   "/docker-entrypoint.…"   3 hours ago   Up 3 hours   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   portfolio

<h1>Zarip - CSS262 Midterm Project</h1>
<p>This is my secure web server</p>
```

**Explanation:** Containers provide process isolation and reduce the attack surface by limiting interaction with the host system. This improves both security and deployment consistency.

---

### 5.3 Vulnerability Scan (Lynis)

**Lynis Hardening Index score:** 66

**3 specific suggestions from Lynis output:**

| # | Lynis Suggestion (exact text) | Your proposed fix |
|---|-------------------------------|-------------------|
| 1 | Install fail2ban to automatically ban hosts that commit multiple authentication errors. | Install and configure fail2ban to protect the SSH service from brute-force attacks. |
| 2 | Install a PAM module for password strength testing like pam_cracklib or pam_passwdqc or libpam-passwdqc. | Install pam_cracklib or a similar module to enforce strong password policies. |
| 3 | Set a password on GRUB boot loader to prevent altering boot configuration. | Configure a GRUB password to prevent unauthorized modification of boot settings. |

**Explanation:** The hardening index shows system security level. A higher score is better, but not perfect security.

---

## Reflection Questions

Answer each question in your own words (3–5 sentences each).

**Q1 (Part 1) — Why is the SGID bit important on a shared directory like `/srv/portfolio`?**

> The SGID bit is important because it makes all new files and directories inherit the group ownership of the parent directory. In /srv/portfolio, this means new files stay in the webteam group automatically. This helps maintain consistent shared access for authorized users. Without SGID, files could be created with different groups and collaboration would become harder to manage securely.

**Q2 (Part 2) — What is the difference between a Physical Volume (PV), Volume Group (VG), and Logical Volume (LV) in LVM? Why is LVM more flexible than a regular partition?**

> A Physical Volume (PV) is the real disk or partition used by LVM. A Volume Group (VG) is a storage pool created from one or more physical volumes. A Logical Volume (LV) is the usable virtual partition created from the volume group. LVM is more flexible than regular partitions because logical volumes can be resized or extended more easily when storage needs change.

**Q3 (Part 4) — What would happen if your SSH server still had `PasswordAuthentication yes` even after you added a key? Give a specific attack scenario.**

> If PasswordAuthentication yes is still enabled, attackers can continue trying to guess account passwords even if key-based authentication is configured. For example, a bot could repeatedly target the webadmin account with a brute-force attack over SSH. If the password is weak, the attacker may still gain access. Disabling password authentication removes that attack path and forces the use of SSH keys.

**Q4 (Part 4) — Why is the firewall default policy set to `DROP` (deny) rather than `ACCEPT`? What is the security principle behind this?**

> The firewall default policy is set to deny so that only explicitly allowed traffic can reach the server. This follows the principle of least privilege. Instead of trusting all traffic by default, the system only permits necessary services such as SSH, HTTP, and HTTPS. This reduces the attack surface and blocks unexpected connections automatically.

**Q5 (Part 5) — What does the Lynis hardening index score measure? Is a higher score always "secure enough"? Why or why not?**

> The Lynis hardening index measures the general security posture of the system based on many configuration and hardening checks. A higher score usually means the system follows more security best practices. However, a higher score does not always mean the system is fully secure. New vulnerabilities, missing updates, weak passwords, or application-specific issues can still exist even with a good score.

---

## Self-Assessment Checklist

Before submitting, confirm that your repo contains:

- [x] `bootstrap.sh` — runs without errors, accepts `--user`, logs to `/var/log/bootstrap.log`
- [x] `Dockerfile` — builds successfully with `docker build -t portfolio .`
- [x] `configs/sshd_config` — contains the 4 required settings
- [x] `configs/ufw-rules.sh` — re-applies firewall rules from scratch
- [x] `configs/auditd.rules` — contains the `/etc/passwd` watch rule
- [x] `PROJECT_REPORT.md` — all sections filled in, terminal output pasted (not screenshots), reflection questions answered
- [x] `## Video` section contains a working YouTube link
- [x] Video is under 10 minutes and demonstrates all 5 parts live
