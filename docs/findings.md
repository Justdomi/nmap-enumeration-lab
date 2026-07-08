# Findings & Analysis

Analysis of the `nmap -sV 10.10.50.50` scan against the target. Each open service is identified, explained, and mapped to the known vulnerabilities associated with the detected version.

The value of a version-detection scan is exactly this: every version string is a lead. An attacker takes each one and cross-references it against a vulnerability database (Exploit-DB, the CVE list, `searchsploit`) to find a way in.

---

## Full service inventory

| Port | Service | Version detected | Significance |
|------|---------|------------------|--------------|
| 21 | FTP | vsftpd 2.3.4 | Backdoored version — CVE-2011-2523 |
| 22 | SSH | OpenSSH 4.7p1 | Old; also vulnerable to the Debian weak-key issue (CVE-2008-0166) |
| 23 | Telnet | Linux telnetd | Cleartext protocol — credentials sent unencrypted |
| 25 | SMTP | Postfix smtpd | Mail service; user enumeration via VRFY |
| 53 | DNS | ISC BIND 9.4.2 | Outdated BIND with multiple CVEs |
| 80 | HTTP | Apache 2.2.8 (DAV/2) | Old Apache; WebDAV enabled |
| 111 | rpcbind | RPC #100000 | Exposes RPC services (feeds NFS) |
| 139/445 | SMB | Samba 3.x | `usermap_script` RCE — CVE-2007-2447 |
| 512/513/514 | r-services | rexec / rlogin / rsh | Legacy trust-based remote access, no real auth |
| 1099 | Java RMI | GNU Classpath grmiregistry | RMI registry — remote class loading |
| 1524 | bindshell | "root shell" | A root shell left listening on the port |
| 2049 | NFS | RPC #100003 | Network file share — often world-readable |
| 2121 | FTP | ProFTPD 1.3.1 | Second FTP daemon with its own CVEs |
| 3306 | MySQL | 5.0.51a | Weak/blank default credentials |
| 5432 | PostgreSQL | 8.3.x | Default/weak credentials |
| 5900 | VNC | protocol 3.3 | Remote desktop, weak/default password |
| 6000 | X11 | access denied | X display server exposed |
| 6667 | IRC | UnrealIRCd | Backdoored build — CVE-2010-2075 |
| 8009 | AJP13 | Apache Jserv | AJP connector (Ghostcat-class issues) |
| 8180 | HTTP | Tomcat/Coyote 1.1 | Tomcat manager with default credentials |

---

## The high-value targets

These are the services an attacker would prioritize, because each has a well-known, reliable path to code execution.

### vsftpd 2.3.4 backdoor — port 21 (CVE-2011-2523)
This specific version of vsftpd was distributed with a backdoor: a login where the username ends in `:)` triggers a root shell to bind on port 6200. It is the single most iconic vulnerability on this target because it goes from "open port" to "root" with no exploit code — just a crafted username. High impact, trivial to trigger, and a clean demonstration of why an unexpected service version is a red flag.

### Samba `usermap_script` — ports 139/445 (CVE-2007-2447)
Samba 3.0.20 through 3.0.25rc3, when a certain option is enabled, passes unsanitized input to a shell command during username mapping — allowing remote command execution as root. A staple of SMB exploitation and a realistic-looking finding, since SMB is everywhere in real enterprise environments.

### UnrealIRCd backdoor — port 6667 (CVE-2010-2075)
The UnrealIRCd source was compromised on its own download mirrors and shipped with a backdoor that executes any command following a specific trigger string. Like vsftpd, this is a supply-chain backdoor — a good talking point about trusting software sources.

### The 1524 bindshell — port 1524
Not even a vulnerability in the traditional sense: a root shell is simply left listening on the port. Connecting to it (`nc 10.10.50.50 1524`) yields an immediate root prompt. It exists on this target as a teaching example of how catastrophic a misconfiguration can be — an open port that *is* the compromise.

### Tomcat manager — port 8180
Apache Tomcat with default manager credentials allows an attacker to log into the management console and deploy a malicious WAR file, resulting in code execution. This mirrors a genuinely common real-world finding: exposed admin interfaces with unchanged default passwords.

---

## Methodology notes

**Why `-sV` and not just a port scan.** A plain `nmap 10.10.50.50` tells you *which* ports are open. `-sV` tells you *what is running on them*. The difference is the difference between "port 21 is open" and "port 21 is running the one FTP version with a known root backdoor." Enumeration is about specificity.

**Cross-segment scanning.** The attacker (`10.10.40.180`) and target (`10.10.50.50`) are on different subnets, separated by the OPNsense firewall. The scan only succeeds because the firewall is configured to route between the LAN and internal segments. This reflects real engagements, where you rarely share a subnet with your target and must account for network boundaries and filtering.

**Next steps in a real engagement.** From this scan, the natural follow-ups are: deeper enumeration of individual services (`nmap --script` NSE scripts, `enum4linux` for SMB, `nikto` for the web servers), then targeted exploitation of the highest-value findings, then post-exploitation and reporting.

---

## References

- Nmap documentation — https://nmap.org/book/man.html
- CVE database — https://www.cve.org
- Exploit-DB — https://www.exploit-db.com
- Metasploitable 2 (the target platform) — Rapid7
