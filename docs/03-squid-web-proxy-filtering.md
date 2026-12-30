# 03 · Squid Transparent Web Proxy, SSL Inspection & Web Filtering

**Goal:** force all client web traffic through OPNsense, inspect HTTPS, block categories (e.g. social networks) and keep per-user web logs at the firewall.

**Result:** social networking sites blocked from the Windows client; access logs visible in OPNsense.

## Proxy and filtering configuration (OPNsense)
* **OPNsense web filtering / proxy configuration**
  * **Create trust certificate authority**
    * used for ssl transparent proxy setup
    * left side of screen > system > trust > authorities
      * click on add firsts
      * give a name to authority ( OPNSENSE-webca)
      * click on create an internal certificate authority
    ![proxy screenshot 1](images/proxy-01.png)
    * CA cert needs to be installed on client for it to trust the opnsense as proxy
      * manual method is just to download it onto clients, can also use group policy object to install in windows environments or active directory certificate services
      * download the ca cert from download button at top right
      ![proxy screenshot 2](images/proxy-02.png)
      * The web proxy is no longer built into OPNsense 24.1 and later (this lab runs 26.7), so install the `os-squid` plugin instead (see [T-02](05-troubleshooting.md#t-02-squid-web-proxy-missing-in-opnsense-241)).
      * If the install reports *Installation out of date*, click **Status**, then **Check for updates**, and update OPNsense first.

  * I then had to wait for it to check and once done, scrolled all the way to the buttom of the page to update.

    ![proxy screenshot 7](images/proxy-07.png)

  * After update was done system was rebooted. I was then able to install the os-squid plugin

    ![proxy screenshot 8](images/proxy-08.png)

  * enabled web-proxy and used OPNSENSE as the error page

    ![proxy screenshot 9](images/proxy-09.png)

  * **Transparent proxy configuration**
    * Clicked on forward proxy
    * proxy interface set to LAN
    * proxy port on default
    * enabled transparent http proxy
    * enabled ssl inspection
    * CA to use is the OPNSENSE-webca created earlier

      ![proxy screenshot 10](images/proxy-10.png)

      * This OPNsense version does not offer the prefilled port-forward shortcut and does not create an HTTPS rule, so both rules are created manually (see [T-03](05-troubleshooting.md#t-03-transparent-proxy-port-forward-rules-not-created-automatically)).
      * Go to **Firewall > NAT > Destination NAT** and add a port-forward rule for HTTP, then one for HTTPS:
        ![proxy screenshot 11](images/proxy-11.png)

      * **Interface:**`LAN`
      * **Version:**`IPv4`
      * **Protocol:**`TCP`
      * **Source Address:**`LAN network`
      * **Invert Destination:** Checked
      * **Destination Address:**`This Firewall`
      * **Destination Port:**`HTTP (80)`
      * **Redirect Target IP:**`Single host or Network` → `127.0.0.1`
      * **Redirect Target Port:**`Single port` → `3128`
      * **Firewall rule:**`Pass`*(in the newer OPNsense NAT UI, setting this to**`Pass`**automatically allows the redirected traffic without needing a separate filter rule)*

        ![proxy screenshot 12](images/proxy-12.png)

      ![proxy screenshot 13](images/proxy-13.png)

      ![proxy screenshot 14](images/proxy-14.png)
      * Same thing will be done for https, copied exact settings from above except destination port is changed to 443 and redirect target port to 3129 which is the ssl proxy port
      * The reason why invert destination for http is checked along with "This firewall" is so that every internet web traffic except firewall (being able to access OPNsense web gui) is redirected to squid
      * invert destination for https is also checked just incase I change my webgui from http to https , ill still be able to access it
  * **Web filtering configuration**
    * went to remote access control lists and click on add

      ![proxy screenshot 15](images/proxy-15.png)
    * click on enabled
    * filename set to UT1
    * URL used is ftp://ftp.ut-capitole.fr/pub/reseau/cache/squidguard\_contrib/blacklists.tar.gz

      ![proxy screenshot 16](images/proxy-16.png)
    * Then selected the remote blacklist and clicked on download ACLs which took sometime

      ![proxy screenshot 17](images/proxy-17.png)
    * After downloading click on edit and for testing purposes, remove all the categories except for social\_networks

      ![proxy screenshot 18](images/proxy-18.png)
    * After saving select the remote blacklist and download ACLs again and once done click on apply
  * **Firewall setup to prevent proxy bypass**
    * Went to firewall > rules in left hotbar

      ![proxy screenshot 19](images/proxy-19.png)
    * clicked on plus icon at bottom right to add new rule
    * rules are as follows:
      * Description : block http bypass
      * Interface(rule) : LAN
      * Interface (origin): ANY
      * Quick: checked
      * Action: Block
      * Direction: IN
      * Version: IPV4
      * Protocol: TCP/UDP
      * Source: LAN network
      * Source port: Any
      * Destination: Any
      * Destination Port: http(80)

        ![proxy screenshot 20](images/proxy-20.png)

        ![proxy screenshot 21](images/proxy-21.png)
    * Clone the rule but change Destination port from http(80) to https(443) as well as description to block https bypass
    * Firewall rules are evaluated on first match basis so move the two new rules created by click on the checkbox for those rules and then click on arrow at the first rule on the right side. Then click on apply

      ![proxy screenshot 22](images/proxy-22.png)
    * Then went over to Squid web proxy under services then restarted services by using the button at the top right

      ![proxy screenshot 23](images/proxy-23.png)
  * **Testing**
    * **Initial result:** facebook.com still loaded instead of being blocked because the client's traffic was not being routed through OPNsense. Fix: set the Windows client's preferred DNS server to the OPNsense IP (`10.200.200.254`) and remove its extra NAT adapter (see [T-04](05-troubleshooting.md#t-04-social-media-sites-not-blocked-from-the-windows-client)).
    * **Verification:** facebook, twitter and reddit are now blocked.
      ![proxy screenshot 28](images/proxy-28.png)
  * **Access log:** in *Services > Squid Web Proxy > Administration* (advanced mode), set the access log target to **syslog** so requests appear in the *Access log* page (see [T-05](05-troubleshooting.md#t-05-squid-access-log-is-empty)).
    ![proxy screenshot 32](images/proxy-32.png)

    ![proxy screenshot 33](images/proxy-33.png)
  * I can use these logs to track users web activity which act as centralized threat blocking, full domain-level visibility across encrypted traffic, and reliable forensic logging right at the firewall edge. Instead of relying on every individual device to protect itself, OPNsense acts as a single security checkpoint for all outbound web requests.

## Client setup (Windows 10)

* Installed trusted certificate authority downloaded from opnsense web gui into windows client
  * Rename the downloaded file from `.pem` to `.crt` so that Windows offers the *Install Certificate* option (see [T-06](05-troubleshooting.md#t-06-opnsense-ca-certificate-downloads-as-pem-on-windows)).
  * Right click on the crt file and click on install certificate
  * Then click on install on local machine so that it will be active irregardless of the user on that pc
  ![proxy screenshot 36](images/proxy-36.png)
  *   clicked on "Place all certificates in the following store" then click on browse
  ![proxy screenshot 37](images/proxy-37.png)
  * chose trusted root certificate authorities, clicked Ok and it was done
  ![proxy screenshot 38](images/proxy-38.png)
