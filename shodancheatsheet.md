# Shodan.io — The Complete Cheat Sheet
### From Beginner to Advanced — Search Syntax, Filters, IoT/Camera/ICS Dorks, CLI & API

---

## 1. What is Shodan?

Shodan is a search engine that indexes **banners** from internet-connected devices instead of web pages. When a server, router, camera, or PLC responds to a connection on a port, Shodan grabs that response (the "banner") and stores it — along with IP, location, org, port, and service info — so you can search across the entire internet for it.

Used for:
- Attack surface discovery / recon
- Finding exposed IoT, cameras, ICS/SCADA
- Vulnerability research (paired with CVE data)
- Asset inventory for your own org
- OSINT

> ⚠️ **Legal note:** Searching Shodan is legal (it only indexes what's already publicly exposed). Actually **connecting to, logging into, or interacting with** a device you don't own or have written permission to test is illegal in most jurisdictions. Use this for authorized pentests, your own infrastructure, research, and education only.

---

## 2. Getting Started

1. Create an account at https://account.shodan.io/register
2. Free accounts get limited query credits and can't use most filters
3. Get an **API key** from https://account.shodan.io — needed for CLI/API/scripts
4. Install the CLI:
   ```bash
   pip install shodan --break-system-packages
   shodan init YOUR_API_KEY
   ```

### Membership tiers (roughly)
| Tier | What you get |
|---|---|
| Free | Basic search, 2 filters, limited results |
| Membership (one-time, cheap) | Full filter access, more results per query |
| Freelancer/Corp/Enterprise | API credits, bulk data, monitoring, Shodan Monitor, network alerts |

---

## 3. The Basics — Simple Keyword Search

Just typing a word searches banners for that string:

```
apache
nginx
webcam
"default password"
```

Shodan search = **banner text + metadata**, not "crawled webpage content" like Google.

---

## 4. Core Search Filters (Syntax: `filter:value`)

You can combine as many as you want. Filters are AND'd together; use quotes for exact phrases.

| Filter | Description | Example |
|---|---|---|
| `country:` | 2-letter country code | `country:GH` |
| `city:` | City name | `city:Accra` |
| `org:` | Organization/ISP name | `org:"MTN Ghana"` |
| `isp:` | ISP name | `isp:"Vodafone"` |
| `port:` | Specific port | `port:554` |
| `hostname:` | Hostname/domain contains | `hostname:.edu.gh` |
| `net:` | CIDR / IP range | `net:41.66.0.0/16` |
| `os:` | Operating system | `os:"Windows 7"` |
| `product:` | Software/product name | `product:nginx` |
| `version:` | Software version | `version:1.18.0` |
| `before:` / `after:` | Date range (yyyy-mm-dd) | `after:2024-01-01` |
| `geo:` | Lat,long,radius(km) | `geo:5.6,-0.2,10` |
| `asn:` | Autonomous system number | `asn:AS37475` |
| `has_screenshot:true` | Only results with a screenshot | `has_screenshot:true` |
| `has_ssl:true` | Has SSL/TLS enabled | `has_ssl:true` |
| `ssl.cert.subject.cn:` | SSL cert common name | `ssl.cert.subject.cn:"*.company.com"` |
| `vuln:` | Known CVE present (paid feature) | `vuln:CVE-2021-44228` |
| `http.title:` | Page title | `http.title:"Dashboard"` |
| `http.html:` | Raw HTML body contains | `http.html:"Welcome to"` |
| `http.status:` | HTTP status code | `http.status:200` |
| `http.favicon.hash:` | Match by favicon hash (fast fingerprinting) | `http.favicon.hash:-1170589991` |
| `device:` | Device type classification | `device:webcam` |

---

## 5. Boolean & Combination Logic

```
apache country:US                → apache servers in the US
nginx port:8080,8443             → nginx on either port
"MOTD" -telnet                   → contains MOTD but NOT telnet banner
title:"login" port:80,443        → login pages on http/https
```

- Space = AND
- `-filter:value` = NOT
- Comma inside a filter = OR (`port:80,443`)
- `"exact phrase"` = literal match

---

## 6. Beginner Recon Recipes

**Find your own exposed assets:**
```
org:"Your Company Name"
net:YOUR.IP.RANGE/24
```

**Find open RDP:**
```
port:3389
```

**Find exposed FTP with anonymous login:**
```
"230 Login successful" port:21
```

**Find open Telnet:**
```
port:23 "login"
```

**Find exposed databases:**
```
product:MongoDB port:27017 -authentication
product:"MySQL" port:3306
product:redis port:6379
product:Elasticsearch port:9200
```

**Find exposed Docker APIs:**
```
"Docker Containers" port:2375
```

---

## 7. 📷 Finding Cameras (IP Webcams / CCTV / DVR/NVR)

This is one of Shodan's most famous use cases. Camera manufacturers often ship with default banners, making them easy to fingerprint.

**Generic camera search:**
```
webcam
"webcamXP"
"Network Camera"
device:webcam
```

**By brand:**
```
product:"Hikvision"                       → Hikvision DVR/cameras
product:"Dahua"                           → Dahua devices
"Server: GoAhead-Webs"                    → Common embedded camera web server
"IP Camera" http.title:"Live View"
title:"WEB SERVICE" "Netwave"             → Netwave IP cameras (infamous for default creds)
"AXIS" "Network Camera"                   → Axis cameras
title:"YAWCAM"                            → Yawcam webcam software
```

**RTSP cameras (streaming protocol, port 554):**
```
port:554 has_screenshot:true
```

**Default-credential-prone camera search (educational — do not log in without authorization):**
```
"Server: yawcam" port:8081
title:"i-Catcher Console Web Client"
"WWW-Authenticate: Basic realm=\"NETSurveillance\""
```

**Cameras with live screenshots already captured by Shodan:**
```
has_screenshot:true webcam
```
This is huge — Shodan periodically screenshots HTTP/RTSP services, so you can browse thumbnails without connecting yourself.

---

## 8. 🧊 Finding "Weird" IoT (Fridges, Smart Home, Random Devices)

Shodan indexes anything reachable — including consumer IoT that shouldn't be exposed.

```
"Server: Boa" "Content-Length: 0"        → Common embedded IoT web server (routers/cameras/etc.)
"Server: uhttpd"                          → Common on OpenWRT/embedded Linux devices
product:"MQTT"                            → IoT messaging protocol (smart home hubs)
port:1883                                 → Default MQTT port, often unauthenticated
port:8883 "MQTT"
title:"Smart TV"
title:"Samsung SmartThings"
"Server: Sonos"                           → Sonos speakers
product:"Chromecast"
"Crestron"                                → Building/AV automation controllers
title:"Miele"                             → yes — smart appliances have shown up on Shodan
"Server: EchoLink"
```

**"Fridges" specifically:** internet-connected fridges usually don't have a unique fingerprint of their own — they get indexed because they run an embedded web server (often the same firmware stacks as routers/cameras, e.g. `Boa`, `lighttpd`, `GoAhead`). Realistic dorks combine the appliance brand with the embedded server:
```
"Server: Boa" title:"Samsung"
"lighttpd" "smart" "refrigerator"
```
Don't expect huge result counts — genuinely exposed smart fridges are rare; this is more a novelty/demo search than a reliable technique.

---

## 9. 🏭 ICS / SCADA / Industrial Control Systems

**Extremely sensitive category — critical infrastructure. Research/awareness only, never interact.**

```
port:502                          → Modbus (industrial protocol)
port:102 "Siemens, SIMATIC"       → Siemens S7 PLCs
port:20000 "DNP3"                 → DNP3 SCADA protocol
port:44818                        → EtherNet/IP (Rockwell/Allen-Bradley)
port:1911,4911                    → Fox / Niagara building automation
"Schneider Electric"
"Modicon"
product:"Niagara Web Server"
tag:ics                           → Shodan's built-in ICS tag
```

**Shodan has a dedicated ICS Radar / Explore page:**
https://www.shodan.io/explore/category/industrial-control-systems

---

## 10. 🌐 Routers / Network Gear

```
"Server: RomPager"                → Old embedded router firmware, many known CVEs
"default password" router
product:"MikroTik"
title:"RouterOS"
"Set-Cookie: ccm_id" title:"Cisco"
title:"D-Link" "login"
```

---

## 11. 🖥️ Exposed Remote Access / Admin Panels

```
port:5900 "RFB"                   → VNC
"authentication disabled" port:5900
port:3389 "Remote Desktop Protocol"
title:"phpMyAdmin"
title:"Jenkins" -login
product:"Kubernetes"
title:"Grafana" http.status:200
```

---

## 12. Vulnerability-Focused Searches

```
vuln:CVE-2021-44228              → Log4Shell (needs paid vuln filter access)
vuln:CVE-2019-19781               → Citrix ADC RCE
product:"Exchange" "X-AspNet-Version"
```

Pair with **Shodan Exploits** (https://exploits.shodan.io) which cross-references ExploitDB/Metasploit modules against banner data.

---

## 13. Screenshots, Tags & Facets

- `has_screenshot:true` — only devices Shodan captured a visual of (huge for cameras/RDP/VNC)
- `tag:` — Shodan's curated tags: `tag:iot`, `tag:ics`, `tag:database`, `tag:vpn`, `tag:starttls`, `tag:self-signed`
- **Facets** (via web UI or API) let you get counts/breakdowns, e.g. top countries or ports for a query — click "Facet Analysis" on any search result page.

---

## 14. Shodan Explore & Prebuilt Dashboards

Shodan curates dozens of ready-made search categories at:
https://www.shodan.io/explore

Includes: Webcams, Industrial Control Systems, Databases, New Devices, Video Games, Random ICS, and more — a great way to learn dork patterns by example.

---

## 15. Shodan CLI Cheat Sheet

```bash
shodan init API_KEY                       # set your key
shodan myip                                # show your public IP
shodan count "apache country:GH"           # just get result count (cheap)
shodan search "port:554 has_screenshot:true" --limit 20
shodan search --fields ip_str,port,org "product:MongoDB"
shodan download results.json.gz "port:502"       # bulk export
shodan parse --fields ip_str,port results.json.gz
shodan host 8.8.8.8                        # look up a single IP's banners
shodan scan submit 1.2.3.4                 # request an on-demand scan (uses credits)
shodan stats "port:23" --facets country     # aggregate stats
shodan honeyscore 1.2.3.4                  # is this IP a honeypot?
shodan alert create "MyNet" 41.66.0.0/16   # create a network monitor alert
```

---

## 16. Python API Cheat Sheet

```python
import shodan

api = shodan.Shodan("YOUR_API_KEY")

# Simple search
results = api.search("apache country:GH")
for r in results['matches']:
    print(r['ip_str'], r['port'], r['org'])

# Host lookup
host = api.host("8.8.8.8")
print(host['org'], host['os'], host['ports'])

# Streaming (real-time firehose, needs higher-tier plan)
for banner in api.stream.banners():
    print(banner['ip_str'], banner.get('port'))

# Search count only (cheap, no credits used for count)
print(api.count("port:502"))

# Facets / aggregate stats
facets = api.search("webcam", facets=['country'])
```

---

## 17. Honeypot Detection

Shodan runs a honeypot-detection heuristic:
```
shodan honeyscore 1.2.3.4
```
Score close to 1.0 = likely honeypot. Always sanity-check "juicy" results (open ICS, cameras with no auth) since researchers/defenders seed honeypots specifically to bait scanners like Shodan users.

---

## 18. Shodan Monitor (Attack Surface Management)

For orgs (fits directly into pentest/ASM workflows):
- https://monitor.shodan.io — add your IP ranges, get alerted when new ports/services/CVEs appear
- Good for continuously watching client attack surfaces during an engagement or retainer

---

## 19. Combining Shodan with Other Recon Tools

| Tool | How it pairs with Shodan |
|---|---|
| **Censys** | Alternative banner search engine — cross-check results |
| **ZoomEye** | China-based equivalent, different indexing coverage |
| **Nmap** | Validate/re-scan a Shodan-found host (only with authorization) |
| **Metasploit** | `shodan_search` module inside msfconsole |
| **theHarvester / Recon-ng** | Recon-ng has a Shodan module for OSINT pipelines |
| **CVE databases (NVD, ExploitDB)** | Cross-ref `product:`/`version:` findings against known CVEs |

---

## 20. Advanced Dork Combos (Copy-Paste Ready)

```
# Unauthenticated MongoDB with data
product:MongoDB port:27017 -authentication

# Elasticsearch instances leaking indices
product:Elasticsearch port:9200 "cluster_name"

# Exposed Jupyter Notebooks with no auth token
title:"Jupyter Notebook" "X-XSS-Protection"

# Exposed Docker daemons
port:2375 "Docker"

# Grafana instances (often default creds admin/admin)
title:"Grafana"

# Kubernetes dashboards
title:"Kubernetes Dashboard"

# Printer web interfaces (frequently forgotten, often no auth)
"Server: HP HTTP Server"
title:"Printer" http.status:200

# SSH banners with old/vulnerable versions
"SSH-2.0-OpenSSH_5" port:22

# Cameras by facet-driven country breakdown
webcam country:GH
```

---

## 21. Best Practices & Ethics Checklist

- ✅ Use for your own infrastructure, authorized client engagements, or general research/education
- ✅ Cross-check "interesting" hosts with `honeyscore` before drawing conclusions
- ✅ Respect `robots`-equivalent norms — Shodan already did the scanning; you don't need to re-scan aggressively
- ❌ Never log into a device found via Shodan without explicit written authorization
- ❌ Never treat a Shodan result as proof of compromise-readiness — verify legally first
- ❌ Don't publish raw IP lists of vulnerable ICS/camera devices publicly — report responsibly (CERT, vendor, or the owning org) instead

---

## 22. Quick Reference Card (Print/Pin This)

```
port:X              → filter by port
country:XX           → 2-letter country code
org:"Name"           → organization
product:X            → software fingerprint
version:X             → software version
title:"X"            → HTTP page title
html:"X"             → raw HTML body match
has_screenshot:true  → visual thumbnail exists
has_ssl:true         → TLS enabled
net:CIDR             → IP range
before:/after:YYYY-MM-DD → date range
tag:iot / tag:ics / tag:database → curated category
vuln:CVE-XXXX-XXXXX  → known CVE (paid filter)
-filter:value        → exclude/NOT
"a,b" in filter       → OR within same filter
```

---

*Compiled as a training/reference sheet for offensive-security education and authorized recon work. Keep it in your bootcamp materials or terminal notes.*
