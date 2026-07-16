# Home Lab: Network Footprinting & Enumeration Exercise

This document walks through a personal home lab exercise where I practiced reconnaissance, service enumeration, and credential discovery against a target VM on my isolated lab network. The goal was to sharpen my footprinting and scanning workflow using standard tooling (`nmap`, `ftp`, `mysql`).

## Lab Environment

- **Attacker host:** Kali Linux (local VM)
- **Target host:** `target.ine.local` (192.212.222.3), isolated lab network
- **Objective:** Enumerate services, identify misconfigurations, and retrieve marker files left on the system to confirm each stage of access

### /etc/hosts configuration

```
127.0.0.1       localhost
::1     localhost ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
10.1.0.13       INE
127.0.0.1 AttackDefense-Kali
192.212.222.2   INE
192.212.222.3 target.ine.local
```

## Stage 1: Port Scanning & Service Discovery

Kicked off with an `nmap` service/version scan against the target:

```
nmap -sVC -sS -O target.ine.local
```

Results:

```
PORT     STATE SERVICE  VERSION
21/tcp   open  ftp      vsftpd 3.0.5
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
| -rw-r--r--    1 0        0              22 Oct 28 06:11 creds.txt
|_-rw-r--r--    1 0        0              39 Dec 29 19:35 flag.txt

80/tcp   open  http     Werkzeug/3.0.6 Python/3.10.12
|_http-server-header: Werkzeug/3.0.6 Python/3.10.12
|_http-title: CTF Challenge
| http-robots.txt: 3 disallowed entries
|_/photos /secret-info/ /data/
```

Key takeaways:
- FTP allowed anonymous login — a classic misconfiguration worth flagging in any real audit.
- The web server banner leaked extra info in the `Server` header.
- `robots.txt` disclosed hidden directories that aren't linked anywhere on the site.

## Stage 2: Web Enumeration

Checked `robots.txt` and the disallowed paths it revealed:

```
http://target.ine.local/robots.txt
http://target.ine.local/secret-info/
http://target.ine.local/secret-info/flag.txt
```

Browsing to `/secret-info/` surfaced a marker file confirming this path was indeed unprotected despite being "disallowed" — a good reminder that `robots.txt` is a suggestion for crawlers, not an access control mechanism.

## Stage 3: FTP Anonymous Access

Anonymous FTP was enabled, so I logged in and pulled down the available files:

```
ftp target.ine.local
Name (target.ine.local:root): anonymous
Password:
230 Login successful.

ftp> ls
-rw-r--r--    1 0        0              22 Oct 28 06:11 creds.txt
-rw-r--r--    1 0        0              39 Dec 29 19:35 flag.txt

ftp> get flag.txt
226 Transfer complete.

ftp> exit
```

This confirmed the FTP misconfiguration was exploitable end-to-end, not just visible in the nmap scan.

## Stage 4: Database Access via Leaked Credentials

The second downloaded file, `creds.txt`, contained credentials for a MySQL/MariaDB service running on the box:

```
mysql -u db_admin -p -h target.ine.local
Enter password:

Welcome to the MariaDB monitor.
Server version: 8.0.39-0ubuntu0.22.04.1 (Ubuntu)
```

Verified the session and enumerated available databases:

```
MySQL [(none)]> SELECT USER();
+--------------+
| USER()       |
+--------------+
| db_admin@INE |
+--------------+

MySQL [(none)]> SHOW DATABASES;
+----------------------------------------+
| Database                               |
+----------------------------------------+
| information_schema                     |
| mysql                                  |
| performance_schema                     |
| sys                                    |
+----------------------------------------+
```

This confirmed full database access was achievable purely by chaining two low-effort misconfigurations: anonymous FTP exposing credentials, which then unlocked the database service.

## Summary of Findings

| Stage | Vector | Finding |
|-------|--------|---------|
| 1 | Nmap scan | Open FTP (anon login), HTTP with verbose banners |
| 2 | Web enumeration | `robots.txt` disclosed hidden, unprotected paths |
| 3 | FTP | Anonymous access allowed file downloads |
| 4 | Database | Leaked credentials from FTP granted MySQL access |

## Lessons Reinforced

- Always check for anonymous FTP access — it's still common in the wild.
- `robots.txt` should never be relied on for access control.
- Credential reuse/leftover files are a frequent chain point between services.
- Verbose service banners (like the Werkzeug/Python version) aid an attacker's recon with almost no effort.

---
*Personal lab notes — for practicing enumeration methodology and reinforcing secure configuration habits.*
