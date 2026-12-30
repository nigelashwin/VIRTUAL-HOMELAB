# Virtual Security Homelab

![Status](https://img.shields.io/badge/status-in%20progress-yellow) ![Platform](https://img.shields.io/badge/platform-VMware%20Workstation-blue)

A virtual lab for practising firewall administration, intrusion detection, web filtering and, next, **SIEM monitoring with Wazuh**. Every build is documented step by step with screenshots and the problems I hit along the way.

> **Status:** work in progress. Core network security services are built and documented; Wazuh SIEM is the next milestone.

## Topology

```mermaid
flowchart TB
    NET["Simulated internet<br/>10.0.2.0/24 (VMware NAT)"] --- WAN["WAN virtual IP<br/>10.0.2.254"]
    WAN --- M["OPNsense MASTER<br/>LAN .251 - CARP skew 0"]
    WAN --- B["OPNsense BACKUP<br/>LAN .252 - CARP skew 100"]
    M <-->|"pfsync 10.0.0.1 / 10.0.0.2"| B
    M --- LAN
    B --- LAN
    LAN["intnet LAN 10.200.200.0/24<br/>gateway (virtual IP) .254"] --- K["Kali Linux<br/>.20"]
    LAN --- W["Windows 10 client<br/>.40"]
```

## What is built

| # | Write-up | What it demonstrates | Status |
|---|----------|----------------------|--------|
| 01 | [Lab environment & VMs](docs/01-lab-environment.md) | VM inventory, addressing, static IP config, segmented virtual LAN | Done |
| 02 | [Suricata IDS/IPS](docs/02-suricata-ids-ips.md) | Custom Suricata rule detecting Nmap SYN stealth scans | Done |
| 03 | [Squid proxy & web filtering](docs/03-squid-web-proxy-filtering.md) | Transparent proxy, SSL inspection, category blocking, bypass prevention | Done |
| 04 | [High-availability firewall](docs/04-high-availability-firewall.md) | CARP, pfsync, XMLRPC, tested failover | Done |
| 05 | [Troubleshooting log](docs/05-troubleshooting.md) | Seven documented issues with root cause and fix | Ongoing |
| 06 | Wazuh SIEM | Log collection, alerting, agent deployment | **Next** |

## Roadmap
- [x] OPNsense firewall with Suricata IDS/IPS
- [x] Transparent web proxy with SSL inspection and filtering
- [x] High-availability firewall pair with verified failover
- [ ] **Wazuh SIEM (priority)**
- [ ] Active Directory / DNS server
- [ ] Ubuntu server
- [ ] Mail server
- [ ] Elastic monitoring

## Troubleshooting highlights
Full detail in the [troubleshooting log](docs/05-troubleshooting.md).

| ID | Issue | Fix |
|----|-------|-----|
| [T-01](docs/05-troubleshooting.md#t-01-kali-static-ip-reverts-to-dhcp) | Kali static IP reverts to DHCP | Set the static IP with `nmcli` instead of the GUI |
| [T-02](docs/05-troubleshooting.md#t-02-squid-web-proxy-missing-in-opnsense-241) | Squid web proxy missing in OPNsense 24.1+ | Updated OPNsense, then installed the `os-squid` plugin |
| [T-03](docs/05-troubleshooting.md#t-03-transparent-proxy-port-forward-rules-not-created-automatically) | Transparent proxy port-forward rules not created automatically | Created the HTTP and HTTPS port-forward rules manually |
| [T-04](docs/05-troubleshooting.md#t-04-social-media-sites-not-blocked-from-the-windows-client) | Social media sites not blocked from the Windows client | Pointed the client DNS at OPNsense and removed the extra NAT adapter |
| [T-05](docs/05-troubleshooting.md#t-05-squid-access-log-is-empty) | Squid access log is empty | Switched the access log target from file to syslog |
| [T-06](docs/05-troubleshooting.md#t-06-opnsense-ca-certificate-downloads-as-pem-on-windows) | OPNsense CA certificate downloads as .pem on Windows | Renamed the downloaded certificate from `.pem` to `.crt` |
| [T-07](docs/05-troubleshooting.md#t-07-vip-wan-not-selectable-in-outbound-nat) | "VIP WAN" not selectable in outbound NAT | Entered the translation address manually |

## Skills demonstrated
Firewall administration (OPNsense) · IDS/IPS rule writing (Suricata) · Web proxy and SSL inspection (Squid) · NAT and firewall rules · High availability (CARP, pfsync) · Kali Linux and Nmap · Network segmentation · Virtualization (VMware Workstation) · Linux CLI · Technical documentation and troubleshooting

## Repository structure
```
README.md                  overview, topology, status
HOW_TO_UPDATE.md           how to add write-ups and push to GitHub
docs/
  01-lab-environment.md
  02-suricata-ids-ips.md
  03-squid-web-proxy-filtering.md
  04-high-availability-firewall.md
  05-troubleshooting.md    central log of issues and fixes
  _TEMPLATE.md             copy this for each new write-up
  images/                  screenshots, named topic-NN.png
```

## Notes
- This is an isolated lab. Weak defaults (HTTP admin GUI, root SSH login) are used for convenience and are not for production.
- Credentials are intentionally omitted from this repository.
- Setup followed the OPNsense lab playlist: https://www.youtube.com/playlist?list=PLjjkJroii8DDb0QZpWLo978VXcLp8-xW3, with my own troubleshooting where versions differed.
