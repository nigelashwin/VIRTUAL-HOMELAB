# 02 · Suricata IDS/IPS with a Custom Nmap Detection Rule

**Goal:** detect Nmap SYN stealth scans against the firewall using a custom Suricata rule written on Kali and loaded into OPNsense.

**Result:** rule loaded successfully; a stealth scan from Kali triggered the alert in OPNsense.

## Part 1 · Writing the custom rule (Kali)
* Created a custom rule set on Kali (`Documents/suricata/customnmap.rules`):

```
alert tcp $HOME_NET any -> 10.200.200.254/24 any (msg:"POSSIBLE NMAP SYN STEALTH SCAN DETECTED"; flow:stateless; flags:S; priority:5; threshold:type threshold, track by_src, count 50, seconds 1; classtype:attempted-recon; sid:1234;)
```
  * Rule breakdown:
      * alerts if the rules hit
      * tcp is the protocol to look for
      * `$HOME_NET` is placeholder for home network which is 10.200.200.0/24
      * any tcp traffic that comes from home network on any port going towards firewall IP 10.200.200.254/24 will generate message saying "POSSIBLE NMAP SYN STEALTH SCAN DETECTED"
      * flow of traffic is stateless
      * flags is S , refers to syn, usually syn stealth scan only sends syn request to server instead of full 3-way handshake
      * count 50, seconds 1 , if there are 50 syn requests in 1 sec the rule needs to be triggered and create a log and alert
      * class type is user-defined, in this case its attempted-recon which means nmap stealth scan and SID is user defined as well
* created file called customnmap.xml in documents/suricata folder
  * this file needs to be downloaded onto opnsense to tell it where to download the rules from
  * location url is kali linux vm (will be running http server on kali linux) , where the rule file is from
  * the file description customnmap rules... tells opnsense where to get the rule file from

```xml
<?xml version="1.0"?>
```

```xml
<ruleset documentation_url="http://docs.opnsense.org/">
   <location url="http://10.200.200.20/" prefix="customnmap"/>
   <files>
       <file description="customnmap rules">customnmap.rules</file>
       <file description="customnmap" url="inline::rules/customnmap.rules">customnmap.rules</file>
   </files>
</ruleset>
```

* filezilla was installed on kali linux in order to ssh into the opnsense firewall to download customnmap.xml created on kali linux into opnsense firewall
* in filezilla using kali linux , connected to opnsense vm:
  * host = sftp://10.200.200.254/24
  * username: root
  * password: `<redacted>`
  * navigated to "/usr/local/opnsense/scripts/suricata/metadata/rules" folder in opnsense vm then copy over customnmap.xml file from documents/suricata folder in kali linux into opnsense vm.
  ![suricata screenshot 1](images/suricata-01.png)
* opened terminal in the documents/suricata folder, ran following command:
  * python3 -m http.server 80

    ![suricata screenshot 2](images/suricata-02.png)
    * http server was run so that when opnsense runs the customnmap.xml file, it queries for the server and downloads the rule
    ![suricata screenshot 3](images/suricata-03.png)
    * In order to test the rule , had to run a stealth scan on opnsense vm IP address

      ![suricata screenshot 4](images/suricata-04.png)

## Part 2 · Enabling Suricata in OPNsense

![suricata screenshot 5](images/suricata-05.png)

![suricata screenshot 6](images/suricata-06.png)

* Under Interface settings, made sure the following was checked (recommended by OPNSENSE):
  * Hardware CRC
  * Hardware TSO
  * Hardware LRO
  ![suricata screenshot 7](images/suricata-07.png)
* Under services > Intrusion detection > administration >settings , enabled and changed following settings:
  * top left advanced mode on
  * IDS system enabled (first setting)
  * Capture mode changed to IPS
  * promiscous mode enabled
  * Pattern Matcher changed to hyperscan (most up to date)
  * Detect Profile changed to medium
  * Home network changed to 10.200.200.0/24 (Lab network)
  * syslog alerts changed to enabled
  ![suricata screenshot 8](images/suricata-08.png)
* enabled ssh in settings > administration
  * to transfer custom rules files over to opnsense firewall
  * enabled permit root user login
    * in production environment, best to create a specific user for ssh and not use root
  * enabled password login
  * port left as 22

    ![suricata screenshot 9](images/suricata-09.png)
  * interface was set to only LAN
* In web gui opened in kali linux, went to settings > intrusion detection > admininstration > downloads, restarted the service first at top right

  ![suricata screenshot 10](images/suricata-10.png)
  * the customnmap rules xml file was loaded into downloads

    ![suricata screenshot 11](images/suricata-11.png)
  * clicked the checkbox next to it then at bottom right, clicked on enable rule followed by download & update rules at bottom of page
  ![suricata screenshot 12](images/suricata-12.png)

  ![suricata screenshot 13](images/suricata-13.png)
  * the customnmap.rules was downloaded from http server ran on kali linux
* After running the stealth scan from kali linux to opnsense vm , alerts was triggered successfully

  ![suricata screenshot 14](images/suricata-14.png)
