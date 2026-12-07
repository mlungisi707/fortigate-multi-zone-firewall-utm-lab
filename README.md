<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&color=0:EE3124,100:2B2B2B&height=230&section=header&text=FortiGate%20Multi-Zone%20Firewall&fontSize=44&fontColor=ffffff&desc=LAN%20%2F%20DMZ%20%2F%20WAN%20%7C%20VIP%20%7C%20Web%20Filter%20%7C%20Antivirus&descSize=18&descAlignY=65)

![FortiOS](https://img.shields.io/badge/FortiOS-7.4.14-EE3124?style=for-the-badge&logo=fortinet&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-Lab-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)
![Alpine](https://img.shields.io/badge/Alpine%20Linux-3.25-0D597F?style=for-the-badge&logo=alpinelinux&logoColor=white)
![Zones](https://img.shields.io/badge/Zones-LAN%20%7C%20DMZ%20%7C%20WAN-2E7D32?style=for-the-badge)
![UTM](https://img.shields.io/badge/UTM-Web%20Filter%20%2B%20Antivirus-6A1B9A?style=for-the-badge)
![Evidence](https://img.shields.io/badge/Evidence-Before%20%2F%20After%20%2B%20Logs-F57C00?style=for-the-badge)

**A three-zone FortiGate firewall built from nothing and proven with tests.**
Every feature has a before test, an after test and, where the firewall writes one, a log line.

</div>

---

## 01 · 🧭 Network design
![NETWORK DESIGN](https://img.shields.io/badge/NETWORK_DESIGN-EE3124?style=for-the-badge)

One FortiGate VM sits between three zones. Each zone has one Alpine Linux VM, so every test starts from a real host and not from the firewall itself.

```
                    Internet-Client  192.168.65.50/24
                             |
                       WAN-NAT (NAT Network)
                             |
                  port2  192.168.65.99/24   (WAN)
                             |
PC-A ---- port3 ----[  FortiGate-FW  ]---- port1 ---- Server-A
192.168.10.10   192.168.10.1        192.168.56.99   192.168.56.10
(LAN-NET)         (LAN)               (DMZ + management, Host-only)
```

| Device | Interface / adapter | Address | Gateway | Role |
|---|---|---|---|---|
| FortiGate-FW | port1, Host-only adapter | 192.168.56.99/24 | - | DMZ and management (ping, https, ssh) |
| FortiGate-FW | port2, NAT Network `WAN-NAT` | 192.168.65.99/24 | 192.168.65.1 (default route) | WAN (ping) |
| FortiGate-FW | port3, Internal Network `LAN-NET` | 192.168.10.1/24 | - | LAN (ping) |
| PC-A | Internal Network `LAN-NET` | 192.168.10.10/24 | 192.168.10.1 | LAN client |
| Server-A | Host-only adapter | 192.168.56.10/24 | 192.168.56.99 | DMZ web server |
| Internet-Client | NAT Network `WAN-NAT` | 192.168.65.50/24 | 192.168.65.1 | Outside client |

FortiGate adapter 4 (`DMZ-NET`) is enabled in VirtualBox but is not used. The FortiGate lists only `port1` to `port3` (Figure 02).

---

## 02 · 🔌 Interfaces and reachability
![INTERFACES](https://img.shields.io/badge/INTERFACES_AND_REACHABILITY-0A66C2?style=for-the-badge)

First the licence and the ports, then proof that every host can reach the firewall port on its own side.

<p align="center">
<img src="images/01-licence-dashboard.png" width="900"><br>
<em>Figure 01 - Dashboard: the Licenses boxes are orange, the Virtual Machine box shows an FGVMEV licence warning, vCPU is 1/1 and RAM is 2 GiB / 2 GiB.</em>
</p>

<p align="center">
<img src="images/02-interfaces-gui.png" width="900"><br>
<em>Figure 02 - Interfaces page: DMZ (port1) 192.168.56.99, LAN (port3) 192.168.10.1 and port2 192.168.65.99. No port4 is listed.</em>
</p>

<p align="center">
<img src="images/03-port3-lan-config.png" width="900"><br>
<em>Figure 03 - LAN interface (port3) configuration.</em>
</p>

<p align="center">
<img src="images/04-port-1-dmz-config.png" width="900"><br>
<em>Figure 04 - DMZ interface (port1) configuration. It also carries management (ping, https, ssh).</em>
</p>

<p align="center">
<img src="images/05-pc-a-to-firewall.png" width="900"><br>
<em>Figure 05 - PC-A pings its firewall port: 0% packet loss.</em>
</p>

<p align="center">
<img src="images/06-server-a-to-firewall.png" width="900"><br>
<em>Figure 06 - Server-A pings its firewall port: 0% packet loss.</em>
</p>

<p align="center">
<img src="images/07-internet-client-to-firewall.png" width="900"><br>
<em>Figure 07 - Internet-Client pings its firewall port: 0% packet loss.</em>
</p>

---

## 03 · 🚦 Firewall policies, before and after
![POLICIES](https://img.shields.io/badge/FIREWALL_POLICIES-2E7D32?style=for-the-badge)

A FortiGate drops traffic that no policy allows. The lab shows this first, then adds one policy at a time.

| ID | Name | From to | Source / destination | Service | NAT | Security profiles |
|---|---|---|---|---|---|---|
| 1 | LAN-WAN | port3 to port2 | all / all | ALL | On | `LAN-AV` and `LAN-Web-Filter` |
| 2 | LAN-to-DMZ | port3 to port1 | all / all | ALL | Off | none |
| 3 | WAN-to-DMZ-Web | port2 to port1 | all / `Server-A-HTTP` (VIP) | HTTP | Off | none |

All three policies log all sessions. A default route (`192.168.65.1` out of `port2`) is also configured.

<p align="center">
<img src="images/08-before-policy-no-access.png" width="900"><br>
<em>Figure 08 - Before any policy: PC-A cannot reach Server-A or 8.8.8.8 (100% packet loss).</em>
</p>

<p align="center">
<img src="images/09-after-policy1-internet.png" width="900"><br>
<em>Figure 09 - After policy 1 (LAN to WAN, NAT on): PC-A reaches 8.8.8.8 with 0% packet loss.</em>
</p>

<p align="center">
<img src="images/10-after-policy2-dmz.png" width="900"><br>
<em>Figure 10 - After policy 2 (LAN to DMZ, NAT off): PC-A reaches Server-A 192.168.56.10 with 0% packet loss and TTL 63, one routed hop.</em>
</p>

There is no policy from the DMZ to the WAN, so Server-A cannot reach the internet. This is on purpose.

---

## 04 · 🌐 Port forwarding with a VIP
![VIP](https://img.shields.io/badge/PORT_FORWARDING_VIP-F57C00?style=for-the-badge)

A Virtual IP (VIP) maps an address on the WAN side to a private server. Here `192.168.65.99:80` on `port2` is mapped to Server-A `192.168.56.10:80`. Policy 3 allows only HTTP to that VIP.

<p align="center">
<img src="images/12-before-policy3-timeout.png" width="900"><br>
<em>Figure 12 - Before policy 3: Internet-Client runs wget to 192.168.65.99 and it times out.</em>
</p>

<p align="center">
<img src="images/13-after-policy3-web-page.png" width="900"><br>
<em>Figure 13 - After policy 3: the same wget returns "Server-A DMZ web server".</em>
</p>

<p align="center">
<img src="images/11-vip-server-a-http.png" width="900"><br>
<em>Figure 11 - Virtual IP list: Server-A-HTTP on port2, 192.168.65.99 (TCP 80) mapped to 192.168.56.10 (TCP 80), Hit Count 10 after ten test requests.</em>
</p>

---

## 05 · 📋 The finished policy table
![POLICY TABLE](https://img.shields.io/badge/POLICY_TABLE-6A1B9A?style=for-the-badge)

<p align="center">
<img src="images/14-firewall-policy-table.png" width="900"><br>
<em>Figure 14 - All three policies after test traffic: LAN-to-DMZ 12.94 kB, LAN-WAN 103.15 kB, WAN-to-DMZ-Web 1.57 kB. Policy 1 shows both security profiles.</em>
</p>

---

## 06 · 🕸️ UTM: web filter
![WEB FILTER](https://img.shields.io/badge/UTM_WEB_FILTER-C62828?style=for-the-badge)

A web filter profile decides which websites a policy allows. The FortiGuard category filter needs a paid licence, which this box does not have (Figure 15), so the profile `LAN-Web-Filter` uses the **static URL filter**. One entry blocks `neverssl.com`, a plain-HTTP test site. The category filter stays off.

| Setting | Value |
|---|---|
| Profile | `LAN-Web-Filter`, attached to policy 1 |
| URL entry | `neverssl.com`, type Simple, action **Block**, status Enable |
| Category filter | Off (no FortiGuard licence) |
| Test method | `wget http://neverssl.com` from PC-A |

<p align="center">
<img src="images/15-licence-warning-fortiguard.png" width="900"><br>
<em>Figure 15 - Enabling the category filter shows: this device is not licensed for the FortiGuard web filtering service.</em>
</p>

<p align="center">
<img src="images/16-webfilter-before.png" width="900"><br>
<em>Figure 16 - Before the filter: PC-A downloads the NeverSSL page.</em>
</p>

<p align="center">
<img src="images/17-webfilter-on-off-on.png" width="900"><br>
<em>Figure 17 - On, off, on test: the NeverSSL page loads with the rule switched off, and wget gets HTTP 403 Forbidden once the rule is switched back on.</em>
</p>

<p align="center">
<img src="images/18-webfilter-log-blocked.png" width="900"><br>
<em>Figure 18 - Security Events, Web Filter: source 192.168.10.10, URL http://neverssl.com/, action Blocked.</em>
</p>

<p align="center">
<img src="images/19-webfilter-control-example.com.png" width="900"><br>
<em>Figure 19 - Control test: example.com still loads, so the filter blocks only the listed site.</em>
</p>

---

## 07 · 🦠 UTM: antivirus
![ANTIVIRUS](https://img.shields.io/badge/UTM_ANTIVIRUS-00838F?style=for-the-badge)

An antivirus profile scans files that pass through a policy and blocks the ones that match a virus signature. The profile `LAN-AV` scans **HTTP** with `av-scan block` and is attached to policy 1 next to the web filter.

The test file is the standard **EICAR** test string, a harmless text file that every antivirus treats as a virus on purpose. It is served from Internet-Client (192.168.65.50) and downloaded by PC-A through policy 1.

<p align="center">
<img src="images/20-antivirus-log-eicar-blocked.png" width="900"><br>
<em>Figure 20 - PC-A downloads eicar.txt: the test line prints while scanning is off, and wget gets HTTP 403 Forbidden once <code>av-scan block</code> is on.</em>
</p>

<p align="center">
<img src="images/21-antivirus-log-eicar.png" width="900"><br>
<em>Figure 21 - Security Events, AntiVirus: service HTTP, source 192.168.10.10, file eicar.txt, virus EICAR_TEST_FILE, action Blocked (two rows, one per blocked download).</em>
</p>

The profile on policy 1 is also visible in Figure 14.

---

## 08 · ⚠️ Lab limits
![LAB LIMITS](https://img.shields.io/badge/LAB_LIMITS-F9A825?style=for-the-badge&labelColor=F9A825)

This is an evaluation VM without FortiGuard subscriptions. These are the limits seen in the lab, and what was done about each one.

| Area | What was seen | Evidence | What was done |
|---|---|---|---|
| Licence | FortiGuard boxes orange, FGVMEV licence warning, 1 vCPU and 2 GiB RAM allocation | Figure 01 | Lab sized for it |
| Interfaces | Only `port1` to `port3` are listed although adapter 4 is enabled in VirtualBox. The cause was not confirmed. | Figure 02 | DMZ port also carries management |
| Web filter categories | Warning: not licensed for FortiGuard web filtering | Figure 15 | Category filter off, static URL filter used |
| Antivirus signatures | Starter set only (version 1.00000, 2018), no update contract. It still detects the EICAR test file. | Figures 20 and 21 | Tested with EICAR only |
| Application control and IPS | Starter definitions dated 2015, no update contract | Text below | Not tested, so not claimed as a working feature |

Output of `diagnose autoupdate versions` (shortened):

```
AV Engine            Version: 7.00062 signed   Contract Expiry Date: n/a
Virus Definitions    Version: 1.00000 signed   Last Updated: Mon Apr  9 19:07:00 2018
Attack Definitions   Version: 6.00741 signed   Last Updated: Tue Dec  1 02:30:00 2015
Application Definitions  Version: 6.00741 signed   Last Updated: Tue Dec  1 02:30:00 2015
FMWP Definitions     Version: 0.00000          Result: Connectivity failure
```

Notes:
- The dashboard RAM bar showed 97% of the 2 GiB allocation. `get system performance status` showed real memory use at 36.4%.
- The firewall clock runs 10 hours behind the laptop clock, so log times differ from the screenshot taskbars.
- UTM profiles are used with `no-inspection` for SSL, so only plain HTTP is inspected. The GUI shows a warning for this.

---

## 09 · 🛠️ Troubleshooting matrix
![TROUBLESHOOTING](https://img.shields.io/badge/TROUBLESHOOTING-AD1457?style=for-the-badge)

| Symptom | Cause | Fix or check |
|---|---|---|
| Dashboard RAM at 97% | Looked like a memory shortage | `get system performance status` showed 36.4% real use, no action |
| Server-A web page gone after a reboot | The netcat web loop is not saved | Start the loop again (see section 11) |
| Server-A cannot resolve or reach internet names | No DMZ to WAN policy, by design | Expected. Test internet access from PC-A |
| PC-A web tests need names | `/etc/resolv.conf` is not saved on the Alpine live image | `echo "nameserver 8.8.8.8" > /etc/resolv.conf` before the test |
| New URL filter entry defaults to **Exempt** | Exempt skips filtering for that site | Change the action to Block before saving |
| Category filter shows a licence warning | No FortiGuard licence | Keep it off, use the static URL filter |
| Blocked test only timed out and Security Events was empty | Timeout alone does not prove a block, and the cause of the empty log was not found | Proved with the saved config, the on/off/on test (403) and the Blocked log row |
| `set av-scan` gives a parse error | Command typed outside the `config http` section | Enter `config http` first, the prompt shows `(http)` |
| EICAR line still downloaded with `LAN-AV` on | Home-made netcat reply had no HTTP headers | Send `HTTP/1.1 200 OK`, `Content-Type` and `Content-Length` headers |
| EICAR file had the wrong size (67 bytes) | Symbols lost when typing into the VM window | `wc -c` must print 69 for the file |
| Shell error: unexpected word `done` | The `\|` character was lost while typing | Retype, or build the reply into a file and use `nc -l -p 80 < file` |
| SSH to the firewall refused after several tries | Login lockout after repeated attempts | Wait a few minutes, or use the CLI console in the web GUI |
| UTM warning on the policy | `no-inspection` cannot inspect HTTPS | Test with plain HTTP and note the limit |

---

## 10 · 📁 Config files
![CONFIGS](https://img.shields.io/badge/CONFIG_FILES-455A64?style=for-the-badge)

```
.
├── README.md
├── configs/
│   └── fortigate-lab-config.conf
└── images/
    ├── 01-licence-dashboard.png          ├── 12-before-policy3-timeout.png
    ├── 02-interfaces-gui.png             ├── 13-after-policy3-web-page.png
    ├── 03-port3-lan-config.png           ├── 14-firewall-policy-table.png
    ├── 04-port1-dmz-config.png           ├── 15-licence-warning-fortiguard.png
    ├── 05-pc-a-to-firewall.png           ├── 16-webfilter-before.png
    ├── 06-server-a-to-firewall.png       ├── 17-webfilter-on-off-on.png
    ├── 07-internet-client-to-firewall.png├── 18-webfilter-log-blocked.png
    ├── 08-before-policy-no-access.png    ├── 19-webfilter-control-example-com.png
    ├── 09-after-policy1-internet.png     ├── 20-antivirus-eicar-blocked.png
    ├── 10-after-policy2-dmz.png          └── 21-antivirus-log-eicar.png
    └── 11-vip-server-a-http.png
```

`fortigate-lab-config.conf` holds only the parts this lab built or changed: the interfaces, default route, VIP, firewall policies, the `LAN-Web-Filter` profile with its URL filter table, and the antivirus profiles. It was cut from a FortiOS backup with the password mask on and was checked for passwords, keys and certificates before publishing. The full backup is kept private. The factory profiles and tunnel interfaces in the file are FortiGate defaults.

---

## 11 · 🧪 Re-run the tests
![RE-RUN](https://img.shields.io/badge/RE_RUN_THE_TESTS-3949AB?style=for-the-badge)

Each block says which VM to use.

**Server-A (DMZ).** The page is not saved across reboots:

```
mkdir -p /www; echo "Server-A DMZ web server" > /www/index.html
while true; do printf 'HTTP/1.0 200 OK\r\n\r\nServer-A DMZ web server\n' | nc -l -p 80; done >/dev/null 2>&1 &
```

**Internet-Client (WAN).** Test the VIP and policy 3:

```
wget -T 10 -O - http://192.168.65.99
```

**Internet-Client (WAN).** Serve the EICAR file with proper headers. Write the standard EICAR string (68 characters, from eicar.org) into `/www/eicar.txt` with `echo`, so the file is 69 bytes, then:

```
wc -c /www/eicar.txt
printf 'HTTP/1.1 200 OK\r\nContent-Type: text/plain\r\nContent-Length: 69\r\nConnection: close\r\n\r\n' > /www/resp.txt
cat /www/eicar.txt >> /www/resp.txt
while true; do nc -l -p 80 < /www/resp.txt; done >/dev/null 2>&1 &
```

**PC-A (LAN).** Policy 1 tests:

```
echo "nameserver 8.8.8.8" > /etc/resolv.conf
ping -c 4 8.8.8.8
ping -c 4 192.168.56.10
wget -T 10 -O - http://neverssl.com | head -n 8
wget -T 10 -O - http://example.com | head -n 8
wget -T 10 -O - http://192.168.65.50/eicar.txt
```

**FortiGate (SSH or CLI console).** Check what is attached to policy 1:

```
show firewall policy 1
show antivirus profile LAN-AV
show webfilter urlfilter
```

---

## 12 · 🎓 Skills shown
![SKILLS](https://img.shields.io/badge/SKILLS_SHOWN-00695C?style=for-the-badge)

| Skill | Where it shows |
|---|---|
| Zone design and addressing | Sections 01 and 02 |
| Policy-based access with before and after tests | Section 03 |
| NAT and Virtual IP port forwarding | Sections 03 and 04 |
| UTM profiles attached to a policy | Sections 06 and 07 |
| Proving a result with config, test and log | Figures 17, 18, 20 and 21 |
| Reading licence limits honestly | Section 08 |
| Troubleshooting from symptoms | Section 09 |

---

<div align="center">

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:2B2B2B,100:EE3124&height=140&section=footer&text=Built%20and%20tested%20by%20@mlungisi&fontSize=24&fontColor=ffffff&fontAlignY=65)

</div>
