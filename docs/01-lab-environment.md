# 01 · Lab Environment & Virtual Machines

> Inventory, specifications and base configuration of every VM in the lab. All VMs run on **VMware Workstation** and share one isolated virtual LAN segment (`intnet`) that behaves like a virtual Layer 2 switch.

## VM inventory

| VM | Role | OS | RAM | Disk | Address(es) |
|----|------|----|-----|------|-------------|
| Kali Linux | Attacker / admin workstation | Kali Linux | 4 GB | 40 GB | `10.200.200.20/24` |
| OPNsense Master | Primary firewall | OPNsense | 2 GB | 20 GB | LAN `10.200.200.251`, pfsync `10.0.0.1` |
| OPNsense Backup | Standby firewall | OPNsense | 2 GB | 20 GB | LAN `10.200.200.252`, pfsync `10.0.0.2` |
| Windows 10 | Test client | Windows 10 | 4 GB | 60 GB | `10.200.200.40/24` |

Shared virtual IPs (CARP): LAN gateway `10.200.200.254`, WAN `10.0.2.254`. See [04 · High Availability](04-high-availability-firewall.md).

## Kali Linux (attack VM)

### Specifications

* 4GB RAM
* 40Gb Hard Disk storage separated into multiple files

### Configuration

* Credentials: not published (set locally)
* Network Adapters:
  * eth0 = NAT ADAPTER for internet connection
    * connected to my home network
  * eth1 = LAN segment called intnet
    * functions as a virtual L2 switch using vmware lan segment
    * eth1 IP address = 10.200.200.20/24
    * subnet mask = 255.255.255.0
    * default gateway = 10.200.200.254 (LAN IP address of opnsense vm)

#### Static IP configuration (nmcli)

Setting a static address through the desktop network GUI did not persist (the interface kept requesting DHCP, see [T-01](05-troubleshooting.md#t-01-kali-static-ip-reverts-to-dhcp)), so `eth1` is configured from the command line with NetworkManager (`nmcli`).

**1. Identify the connection profile bound to `eth1`**

```bash
nmcli device status
nmcli con show
```

The profile used here is named `Wired connection 1`.

**2. Apply the static settings**

```bash
sudo nmcli con mod "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses 10.200.200.20/24 \
  ipv4.gateway 10.200.200.254 \
  ipv4.dns 10.200.200.254 \
  ipv4.ignore-auto-dns yes \
  ipv4.never-default no \
  connection.autoconnect yes
```

| Setting | Value | Purpose |
|---------|-------|---------|
| `ipv4.method` | `manual` | Use a static address instead of DHCP |
| `ipv4.addresses` | `10.200.200.20/24` | Kali's address on the lab LAN |
| `ipv4.gateway` | `10.200.200.254` | OPNsense virtual LAN IP |
| `ipv4.dns` | `10.200.200.254` | Use OPNsense as the DNS server |
| `ipv4.ignore-auto-dns` | `yes` | Ignore any DNS handed out by DHCP |
| `ipv4.never-default` | `no` | Allow this connection to carry the default route |
| `connection.autoconnect` | `yes` | Bring the connection up automatically at boot |

**3. Restart the connection so the changes take effect**

```bash
sudo nmcli con down "Wired connection 1"
sudo nmcli con up "Wired connection 1"
```

`down` deactivates the profile (this briefly drops connectivity on `eth1`) and `up` re-activates it, reloading the saved settings.

**4. Verify**

```bash
ip -4 addr show eth1        # expect 10.200.200.20/24
ip route                    # expect default via 10.200.200.254
ping -c 4 10.200.200.254    # OPNsense should reply
```

Then browse to `http://10.200.200.254` from Kali. The OPNsense web GUI should load.

## OPNsense Master VM

### Specifications

* 2GB RAM
* 20GB STORAGE SINGLE FILE

### Configuration

* Credentials: not published (set locally)
* Network Adapters:
  * EM0= NAT Adapter for internet connection (WAN INTERFACE)
    * WAN addressing = DHCP on the `INTERNETSIMULATOR` NAT network (shared CARP virtual IP 10.0.2.254/24)
    * (In earlier part of setting up, was using actual NAT from vm, later on switched to custom NAT)
  * EM1 = LAN Interface (LAN segment called intnet)
    * functions as same virtual L2 switch using vmware lan segment
    * EM1 IP address = 10.200.200.251/24 (was 10.200.200.254/24 before the high availability setup)
    * subnet mask = 255.255.255.0
  * EM2 = LAN interface (LAN segment called pfsync)
    * PFSYNC IP ADDRESS = 10.0.0.1
* WEB GUI PROTOCOL HTTP used for connecting to opnsense web dashboard from kali linux

## OPNsense Backup VM

### Specifications

* 2GB RAM
* 20GB STORAGE SINGLE FILE

### Configuration

* Credentials: not published (set locally)
* Network Adapters:
  * EM0= NAT Adapter for internet connection (WAN INTERFACE)
    * WAN addressing = DHCP on the `INTERNETSIMULATOR` NAT network (shared CARP virtual IP 10.0.2.254/24)
    * (In earlier part of setting up, was using actual NAT from vm, later on switched to custom NAT)
  * EM1 = LAN Interface (LAN segment called intnet)
    * functions as same virtual L2 switch using vmware lan segment
    * EM1 IP address = 10.200.200.252/24
    * subnet mask = 255.255.255.0
  * EM2 = LAN Interface (LAN segment called pfsync)
    * PFSYNC IP address: 10.0.0.2
* WEB GUI PROTOCOL HTTP used for connecting to opnsense web dashboard from kali linux

## Windows 10 client VM

### Specifications

* 4GB RAM
* 60Gb Hard Disk storage separated into multiple files

### Configuration

* Credentials: not published (set locally)
* Network Adapters:
  * A single adapter is used. The NAT adapter originally added for internet access was removed once the preferred DNS server was pointed at OPNsense (see [T-04](05-troubleshooting.md#t-04-social-media-sites-not-blocked-from-the-windows-client)).
  * Adapter = LAN segment called intnet
    * functions as a virtual L2 switch using vmware lan segment
    * eth1 IP address = 10.200.200.40/24
    * subnet mask = 255.255.255.0
    * default gateway = 10.200.200.254 (LAN IP address of opnsense vm)

## General OPNsense notes
* OPNSENSE is a stateful firewall
* Network admins usually assign router/gateway highest or lowest avail number (254/253/1) as a convention so easier to rmb
* LAN IP address set to 10.200.200.254 instead of usual 192.168.x.x to avoid collision with home WIFI/ISP gateway
* production environment the web GUI protocol should be https not http, however since this is a lab environment, set to http instead
* To modify settings for OPNSENSE, head to http://10.200.200.254
