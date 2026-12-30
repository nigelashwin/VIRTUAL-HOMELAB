# 05 · Troubleshooting Log

Problems hit while building the lab, with symptom, root cause and fix. Each entry links back to the write-up where it occurred. Add new entries at the bottom using the entry template at the end of this file.

| ID | Issue | Area | Write-up |
|----|-------|------|----------|
| [T-01](#t-01-kali-static-ip-reverts-to-dhcp) | Kali static IP reverts to DHCP | Kali networking | [01](01-lab-environment.md#static-ip-configuration-nmcli) |
| [T-02](#t-02-squid-web-proxy-missing-in-opnsense-241) | Squid web proxy missing in OPNsense 24.1+ | Web proxy | [03](03-squid-web-proxy-filtering.md) |
| [T-03](#t-03-transparent-proxy-port-forward-rules-not-created-automatically) | Transparent proxy port-forward rules not created automatically | Web proxy | [03](03-squid-web-proxy-filtering.md) |
| [T-04](#t-04-social-media-sites-not-blocked-from-the-windows-client) | Social media sites not blocked from the Windows client | Client routing / DNS | [03](03-squid-web-proxy-filtering.md) |
| [T-05](#t-05-squid-access-log-is-empty) | Squid access log is empty | Logging | [03](03-squid-web-proxy-filtering.md) |
| [T-06](#t-06-opnsense-ca-certificate-downloads-as-pem-on-windows) | OPNsense CA certificate downloads as .pem on Windows | Certificates | [03](03-squid-web-proxy-filtering.md) |
| [T-07](#t-07-vip-wan-not-selectable-in-outbound-nat) | "VIP WAN" not selectable in outbound NAT | High availability | [04](04-high-availability-firewall.md) |

---

## T-01: Kali static IP reverts to DHCP
**Symptom:** After entering a static IP for `eth1` in the Kali network GUI, the interface kept requesting an address via DHCP.

**Resolution:** Configured the static address from the command line with `nmcli`. After that, Kali could ping OPNsense (`10.200.200.254`) and reach its web GUI.

**Details:** [01 · Static IP configuration (nmcli)](01-lab-environment.md#static-ip-configuration-nmcli)

---

## T-02: Squid web proxy missing in OPNsense 24.1+
**Symptom:** The web proxy option was missing from OPNsense.
![Proxy menu missing](images/proxy-03.png)
![Proxy menu missing (2)](images/proxy-04.png)

**Cause:** From OPNsense 24.1 onwards the web proxy is no longer built in. This lab runs 26.7.

**Resolution:**
1. Found on the OPNsense forum (https://forum.opnsense.org/index.php?topic=38734.0) that the `os-squid` plugin must be installed manually.
![Installing os-squid plugin](images/proxy-05.png)
2. The install was refused with "Installation out of date. The update to opnsense-26.7.10p1 is required."
3. Clicked **Status**, then **Check for updates**, ran the update and rebooted, then installed `os-squid`.
![Checking for updates](images/proxy-06.png)

**Details:** [03 · Squid web proxy](03-squid-web-proxy-filtering.md)

---

## T-03: Transparent proxy port-forward rules not created automatically
**Symptom:** The video walkthrough showed a button that prefills a firewall port-forward rule when *Enable transparent HTTP proxy* is ticked. That button does not exist in this version, and the walkthrough only created a rule for HTTP, not HTTPS.

**Cause:** Newer OPNsense versions do not offer the shortcut.

**Resolution:** Created the destination NAT port-forward rules manually under **Firewall > NAT > Destination NAT**, one for HTTP and one for HTTPS.

**Details:** [03 · Transparent proxy configuration](03-squid-web-proxy-filtering.md)

---

## T-04: Social media sites not blocked from the Windows client
**Symptom:** Browsing to facebook.com from the Windows client succeeded even though the proxy was set to block social networking.
![facebook still loads](images/proxy-24.png)

**Investigation:**
1. Reviewed the port-forward rules for HTTP and HTTPS. Unticked *Invert destination* and changed the destination address to *any*. No change.
![Destination NAT rule](images/proxy-25.png)
2. Changed the rule option from *Pass* to *Register rule* to rule out a problem with the rule itself. No change.
![Register rule option](images/proxy-26.png)
3. Confirmed the rule was at the top of the list so it matched first. No change.

**Root cause:** The Windows VM had two adapters (NAT and the `intnet` LAN segment) and an empty preferred DNS server, so its traffic bypassed OPNsense. The second adapter had been added on the assumption that the client needed a DHCP or DNS server on OPNsense to reach the internet, which is not the case when DNS is set statically.

**Resolution:** Disabled the NAT adapter in VMware and set the client's preferred DNS server to the OPNsense IP.
![Preferred DNS set to OPNsense](images/proxy-27.png)

**Verification:** Facebook, Twitter and Reddit were blocked.
![Sites blocked](images/proxy-28.png)
Removing the DNS setting again broke browsing through the proxy, confirming the fix was not a fluke.
![Confirmation test](images/proxy-29.png)

**Note:** Others following the same walkthrough hit this issue because it never shows the Windows client configuration.

**Details:** [03 · Testing](03-squid-web-proxy-filtering.md)

---

## T-05: Squid access log is empty
**Symptom:** The Squid *Access log* page showed no records, so visited pages could not be reviewed.
![Empty access log](images/proxy-30.png)

**Cause:** In advanced mode, access logging was enabled but the log target was a file, intended for later SIEM ingestion.
![Access log target set to file](images/proxy-31.png)

**Resolution:** Changed the target to syslog so the logs appear in the GUI. The file target can be restored when the SIEM is set up.
![Syslog target](images/proxy-32.png)
![Access log populated](images/proxy-33.png)

**Details:** [03 · Access log](03-squid-web-proxy-filtering.md)

---

## T-06: OPNsense CA certificate downloads as .pem on Windows
**Symptom:** After downloading the CA certificate from OPNsense to the Windows client, there was no *Install Certificate* option.
![Certificate saved as .pem](images/proxy-34.png)

**Cause:** The file downloaded with a `.pem` extension, whereas the tutorial showed `.crt`.

**Resolution:** Renamed the file to `.crt`, after which the install option appeared.
![Install option available](images/proxy-35.png)

**Details:** [03 · Client setup](03-squid-web-proxy-filtering.md)

---

## T-07: "VIP WAN" not selectable in outbound NAT
**Symptom:** When creating the outbound NAT rule for the high-availability pair, *VIP WAN* could not be selected as the translation address even though the virtual IPs had been created.
![VIP WAN option missing](images/ha-25.png)

**Resolution:** Entered the address manually (`10.0.2.254/24`) under *Translate source IP* and ticked *Log packets*.

**Details:** [04 · Source NAT](04-high-availability-firewall.md)

---

## Entry template

```markdown
## T-08: Short title
**Symptom:** What you saw. Add a screenshot: ![caption](images/topic-NN.png)

**Cause:** Why it happened (or "Not determined").

**Resolution:** What fixed it, step by step.

**Details:** [NN · Write-up name](NN-write-up.md)
```

After adding an entry, add a row to the table at the top and a callout in the related write-up, for example:
`(see [T-08](05-troubleshooting.md#t-08-short-title))`
