# Screenshots

Evidence captures from the lab session, referenced throughout the docs.

| File | Shows |
|------|-------|
| `nmap-network-sweep.png` | `nmap -sn` ping sweep — live hosts on the segment |
| `nmap-scan.png` | The `nmap -sV` command and top of the service scan (vsftpd 2.3.4) |
| `nmap-scan-results.png` | Full service list and scan completion |
| `opnsense-implicit-deny.png` | OPT1 interface with no rules — all incoming blocked |
| `opnsense-pass-rule.png` | The OPT1 pass rule enabling cross-segment scanning |
| `searchsploit-vsftpd.png` | Confirming vsftpd 2.3.4 is exploitable |
| `exploit-trigger.png` | Triggering the backdoor with a poisoned username |
| `root-shell-proof.png` | Root shell — `id` returns `uid=0(root)` |
| `etc-shadow-access.png` | Reading `/etc/shadow` as root — proof of full access |
