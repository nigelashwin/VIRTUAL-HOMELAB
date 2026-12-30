# 04 · High Availability OPNsense Firewall (CARP + pfsync)

**Goal:** run two OPNsense firewalls as an active/standby pair so clients keep internet access if the master fails.

**Result:** failover verified. Disconnecting the master made the backup take over, and the master resumed its role once reconnected.

## Design
- Protocol: **CARP** (Common Address Redundancy Protocol) with advertisement skew. Lower skew wins (master `0`, backup `100`).
- **pfsync** over a dedicated, isolated link replicates firewall state; **XMLRPC** syncs configuration.
- Clients use the virtual LAN IP `10.200.200.254` as their default gateway.

## Build steps
  * notes/information
    * redundant firewalls with automatic failover
    * requires a master and backup firewall (in my homelab environment) which are connected to virtual layer 2 switch (INTNET)
    * in this lab, a wan connection will be simulated
      * vmware will provide DHCP and  wan interface with 2 ip addresses
    * protocol used is common address redundancy protocol
      * communicates with multicast packets on network and signal the firewalls of each other's status eg alive or not
    * will also be using skew
      * lower number means it will be preferred over higher number
    * PFsync works by allowing 2 firewalls to exchange and replicate states between master and backup
      * best practice to have dedicated link between two firewalls for security advantages
        * pfsync network will be isolated network betwwen 2 firewalls that can prevent state injection or manipulating of states
      * XMLRPC is a protocol that allows configuration to sync between master and backup firewall
    * Clients will be using 10.200.200.254/24 (virtual lan IP) as default gateway to connect to firewall and access internet
    * master and backup firewalls will be using 10.0.2.254/24 as a single wan interface between 2 firewalls.
    * virtual IP for wan Ip will be group 2 and virtual IP for lan ip will be group 1
  * **Setting up master and backup opnsense firewall LAN IP address**
    * Firstly clone the current opnsense firewall(renamed to opnsense master firewall) and name clone as (opnsense backup firewall
    * go to vmware virtual network editor, create new network named "INTERNETSIMULATOR"
      * set it to NAT
      * subnet IP change to 10.0.2.0
      * subnet mask change to 255.255.255.0
      * keep the rest as default settings
      * click apply then ok

        ![ha screenshot 1](images/ha-01.png)
    * Reason why we specifically setup NAT network is it lets us communicate with all devices connected to network as though its a layer 2 network
    * normal nat mode wont be able to communicate with each other
    * Go to virtual machine settings for both master and backup opnsense firewalls and changed the network adapter 1 to the custom internet simulator (NAT) which was created earlier

      ![ha screenshot 2](images/ha-02.png)
    * Added Network Adapter 3 and created a new lan segment called pfsync which will be used by both firewalls to communicate and sync with each other

      ![ha screenshot 3](images/ha-03.png)

      ![ha screenshot 4](images/ha-04.png)
    * Started backup firewall first to change LAN IP to prevent any IP address conflicts
      * Change IP to 10.200.200.252 by logging into webgui first
      * Go to interfaces > lan then first make sure than IPV4 configuration type is set to static

        ![ha screenshot 5](images/ha-05.png)
      * Then at the bottom of the page change IP address to 10.200.200.252/24

        ![ha screenshot 6](images/ha-06.png)
    * Now can start up Master Opnsense firewall without any issues
    * Do the same steps as above for Master Opnsense firewall to change IP to 10.200.200.251/24
  * **Pfsync network configuration**
    * Under interfaces > Assignments, click on the plus icon at bottom right to add new interface (em2) which is used for pfsync

      ![ha screenshot 7](images/ha-07.png)
    * Description set to pfsync
    * Device is set to em2 which is the pfsync lan segment created earlier in virtual machine settings
    * IPV4 configuration type changed to static IPV4
      * address set to 10.0.0.1/24
      ![ha screenshot 8](images/ha-08.png)

      ![ha screenshot 9](images/ha-09.png)
    * Click on save and apply changes
    * Do the same for Backup OPNsense but change IPV4 address to 10.0.0.2/24
    * Since these new interface was created on both firewalls, they wont be able to communicate with each other as firewall will explicilty block all traffic thats not allowed
    * Under firewall > rules, select pfsync at top left of the menu and click on plus icon at bottom right to add new rule for pfsync interface

      ![ha screenshot 10](images/ha-10.png)
    * Leave settings as is and click on save at bottom right

      ![ha screenshot 11](images/ha-11.png)

      ![ha screenshot 12](images/ha-12.png)

      ![ha screenshot 13](images/ha-13.png)
    * Do the same for backup opnsense firewall
    * I wanted to test and confirm that firewall rule was created properly and the two firewalls are capable of communicating with each other before proceeding so i used the shell in any of the firewall to ping the other

      ![ha screenshot 14](images/ha-14.png)
  * **Virtual IP configuration**
    * need to configure virtual IPS that is shown in the diagram
      * To create virtual LAN IP of 10.200.200.254/24
        * go to interfaces > virtual IPS > settings and click on plus icon at bottom right

          ![ha screenshot 15](images/ha-15.png)
          * Mode set to CARP
          * INTERFACE set to LAN
          * NETWORK/ADDRESS SET TO 10.200.200.254/24
          * password needs to be set to protect the vhid group
          * vhid group set to 1
          * advbase set to 1 (default)
          * advskew set to 0 (master needs to have skew of 0 as lower number takes priority)
          * description set to VIP LAN

            ![ha screenshot 16](images/ha-16.png)

            ![ha screenshot 17](images/ha-17.png)
          * Click on save
      * Create virtual IP for WAN following same steps
        * go to interfaces > virtual IPS > settings and click on plus icon at bottom right
          * MODE set to carp
          * INTERFACE set to LAN
          * network address set to 10.0.2.254/24
          * set password
          * VHID group set to 2
          * advbase set to 1
          * advskew set to 0
          * description set to VIP WAN
          * Click on save
          ![ha screenshot 18](images/ha-18.png)

          ![ha screenshot 19](images/ha-19.png)
      * After creating both for master opnssense firewall, create the exact same for the backup opnsense firewall but set advskew to 100

        ![ha screenshot 20](images/ha-20.png)
  * **High avalability setup**
    * On master opnsense
      * go to system > high availability > settings > general settings
      * synchronize all states via: pfsync
      * synchronize peer IP: 10.0.0.2 (IP address of backup opnsense firewall)
      * Under Configuration Synchronization Settings (XMLRPC Sync) (**only needs to be done on master firewall)**
        * synchronize config: 10.0.0.2
        * remote system username: root
        * remote system password: `<redacted>`
          * (for remote system username and password, best to create a separate account specifically for improved security in production environment, will be doing this later)
        * services to synchronize: select all
          * (all services to be synced to the slave firewall)
        ![ha screenshot 21](images/ha-21.png)

        ![ha screenshot 22](images/ha-22.png)
      * click on apply
    * on backup OPNsense firewall
      * go to system > high availability > settings > general settings
      * synchronize all states via: pfsync
      * synchronize peer IP: 10.0.0.1 (IP address of the master firewall)

        ![ha screenshot 23](images/ha-23.png)
  * **OUTBOUND NAT rule config**
    * need to tell both firewalls use virtual IP address 10.0.2.254/24(WAN IP) and have nat translation from my LAN onto that address
    * Go to firewall > NAT > source NAT
      * Chose hybrid source NAT rule generation

        ![ha screenshot 24](images/ha-24.png)
      * click on apply and then the plus icon at bottom right to add new rule
      * Leave the settings at default, but enter `10.0.2.254/24` manually under *Translate source IP*, because the *VIP WAN* option is not selectable (see [T-07](05-troubleshooting.md#t-07-vip-wan-not-selectable-in-outbound-nat)).
        * select log packets checkbox at bottom of page

          ![ha screenshot 26](images/ha-26.png)

          ![ha screenshot 27](images/ha-27.png)

          ![ha screenshot 28](images/ha-28.png)

          ![ha screenshot 29](images/ha-29.png)

          ![ha screenshot 30](images/ha-30.png)
        * Then click on save and do the same configuration for backup opnsense firewall
    * **Testing**
      * Go to dashboard of master opnsense firewall, at top right of dashboard click on add widget and add CARP status widget.
      ![ha screenshot 31](images/ha-31.png)
      * the widget shows both the IP addresses of the WAN and LAN as well as the MASTER status
      * On the backup firewall, did the same
      ![ha screenshot 32](images/ha-32.png)
      * Displays the same details except that it shows this is the backup instead of master.
      * To simulate a failure on master firewall, first we are going to use windows vm to ping 10.200.200.254 which is virtual LAN IP, 10.200.200.251 is master firewall, 10.200.200.254 which is backup firewall

        ![ha screenshot 33](images/ha-33.png)
      * We are then going to disconnect the NAT adapter and the INTNET lan segment adapter  for the master firewall which can be seen at bottom right of the vm

        ![ha screenshot 34](images/ha-34.png)
      * unable to reach 10.200.200.251 which is the master firewall

        ![ha screenshot 35](images/ha-35.png)

        ![ha screenshot 36](images/ha-36.png)
      * Unable to access web gui of master firewall however I can still access the backup firewall
      ![ha screenshot 37](images/ha-37.png)
      * The backup firewall has now assumed master firewall position which shows that the failover / high availability is working as intended!
      * Turned the NAT and INTNET lan segment back on for master firewall , now able to ping again

        ![ha screenshot 38](images/ha-38.png)
      * When refreshing the web gui for both master firewall and backup firewall, the master has resumed its role as master while backup resumed as backup

        ![ha screenshot 39](images/ha-39.png)

        ![ha screenshot 40](images/ha-40.png)
        * **Successfully setup OPNsense with high availability**
