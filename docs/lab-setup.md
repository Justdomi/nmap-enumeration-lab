# Lab Setup

How the isolated testing environment was built. This is what makes the scan meaningful — a target that's genuinely sealed off from any real network, reached through a firewall rather than sitting on the same LAN.

## Components

| Role | Platform | Network |
|------|----------|---------|
| Hypervisor | Proxmox VE | host |
| Firewall / router | OPNsense | all segments |
| Attacker | Kali Linux | LAN — `10.10.40.0/24` |
| Target | Metasploitable 2 | INT — `10.10.50.0/24` |

## Network segmentation

Three isolated Linux bridges on the Proxmox host provide the separation:

- **vmbr0** — the real home network / internet uplink (has the physical NIC)
- **vmbr4** — LAN segment (`10.10.40.0/24`), isolated bridge, no physical uplink
- **vmbr5** — INT segment (`10.10.50.0/24`), isolated bridge, no physical uplink

The two lab bridges (vmbr4, vmbr5) were created with **no bridge ports and no host IP** — this makes them pure virtual switches with no path off the host except through OPNsense. That is the wall that keeps the deliberately-vulnerable target away from anything real.

## OPNsense interface layout

| Interface | Bridge | Address | Role |
|-----------|--------|---------|------|
| WAN | vmbr0 | DHCP (`192.168.1.x`) | egress to internet |
| LAN | vmbr4 | `10.10.40.1/24` | attacker segment gateway |
| OPT1 | vmbr5 | `10.10.50.1/24` | target segment gateway |

OPNsense is the only device touching all three networks. It routes between LAN and OPT1, so the attacker can reach the target — and it NATs the range out to the internet for updates, while the default WAN block keeps the real network from reaching in.

## The firewall lesson: implicit deny

Getting the cross-segment scan to work surfaced a core firewall concept in a hands-on way.

Initially, the target on the OPT1 segment couldn't reach its own gateway, couldn't pull DHCP, and was invisible to the attacker — yet OPNsense itself could ping the target fine. That asymmetry (firewall → target works, target → firewall fails, on the same subnet) pointed to the cause: a freshly-created OPNsense optional interface (OPT1) has **no firewall rules**, and an interface with no pass rules **denies all inbound traffic by default** — the "implicit deny."

The firewall states this explicitly — with no rules defined, all incoming connections on the interface are blocked:

![OPNsense OPT1 with no rules — implicit deny](screenshots/opnsense-implicit-deny.png)

The fix was a single pass rule on OPT1 (source: OPT1 net, destination: any):

![OPNsense OPT1 pass rule](screenshots/opnsense-pass-rule.png) The instant it was applied, the previously-100%-loss gateway ping returned 0% loss, DHCP flowed, and the cross-segment Nmap scan succeeded. A clean, concrete demonstration of:

- **Implicit deny** — no rule means no traffic
- **Stateful firewalling** — one rule for the initiating direction; return traffic is auto-permitted because the firewall tracks connection state
- **Layer-by-layer troubleshooting** — link → IP → gateway → firewall

## Static addressing on the target

The target was pinned to a static IP so scans always hit a predictable address:

```
address 10.10.50.50
netmask 255.255.255.0
gateway 10.10.50.1
```

This is the correct pattern for a fixed lab target — DHCP is for disposable clients, static is for anything you want to find at the same address every time.
