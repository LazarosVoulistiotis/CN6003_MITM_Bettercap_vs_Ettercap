# CN6003 — Day 2 (Bettercap) — Notes

## Scenario
- 03) HTTP MITM (Interception success rate + log quality + latency)
- 04) DNS spoof (DNS spoof success rate + latency + proof)

## Test block time
- Date/Time (local): 27 / 12 / 2025 ~23:02 (GET/POST burst) έως ~23:08 (pings completed)
- Date/Time (local): 30 / 12 / 2025 ~14:33 (DNS trials N=5) έως ~14:42 (browser + Wireshark proof)
- Date/Time (local): 30 / 12 / 2025 ~15:45 (DNS latency N=10) έως ~15:51 (Wireshark filtered proof)

## Lab topology
- Kali VM hostname: Kali
- Win11 VM hostname: DESKTOP-81DJN21
- Virtual network type: NAT (UTM Shared Network / 192.168.64.0/24)

## Network identifiers
- Kali interface: eth0
- Kali IP/CIDR: 192.168.64.11/24
- Win11 IP/CIDR: 192.168.64.10/24
- Gateway IP: 192.168.64.1
- DNS servers:
  - 192.168.64.1
  - fe80::2cca:16ff:fee0:2864%13

## Tooling versions
- Wireshark version: 4.6.0
- Bettercap version: v2.33.0 (linux arm64, go1.22.6)

---

## Baseline measurements (NO MITM)  *(από Day1/notes)*
### ICMP latency (30 pings each, from Win11)

| target | ip | min (ms) | avg (ms) | max (ms) | stddev (ms) | loss | notes |
|---|---|---:|---:|---:|---:|---:|---|
| Gateway | 192.168.64.1 | 0 | <1 (Windows shows 0) | 10 | N/A | 0% | Most replies were time<1ms |
| Public | 1.1.1.1 | 8 | 11.77 | 17 | 2.04 | 0% | avg/stddev computed via PowerShell, n=30 |

### HTTP baseline timing (Win11 DevTools → Network)
- Test page: http://192.168.64.11:8080/test.html
- 5 refreshes (Time column, ms): 5, 40, 4, 8, 29
  - page_load_http_avg ≈ 17.2 ms
  - min = 4 ms, max = 40 ms

---

## Experiment run (MITM ON) — Bettercap HTTP

### 1) Evidence: Wireshark capture started (Kali)
- Capture interface: eth0
- Capture filter (BPF): `host 192.168.64.10 and host 192.168.64.11 and tcp port 8080`

Evidence:
- `D2_03_HTTP_02_wireshark_capture_started.png`

### 2) Evidence: IPv4 forwarding enabled (Kali)
- Proof:
  - `cat /proc/sys/net/ipv4/ip_forward` → `1`
  - `sysctl net.ipv4.ip_forward` → `net.ipv4.ip_forward = 1`

Evidence:
- (included next to Bettercap) `D2_03_HTTP_03_bettercap_mitm_on.png`

### 3) Bettercap MITM configuration (noise reduction)
- Target only Win11:
  - `set arp.spoof.targets 192.168.64.10`
  - `set arp.spoof.fullduplex true`
- Sniff ON:
  - `net.sniff on`
- ARP spoof ON:
  - `arp.spoof on`

Evidence:
- `D2_03_HTTP_03_bettercap_mitm_on.png`

---

## Generate “known” HTTP traffic (Win11)

### PowerShell — EXACT 10 GET + 5 POST
10 GET (unique query):
- `http://192.168.64.11:8080/test.html?r=1..10`

5 POST (distinct creds):
- `POST http://192.168.64.11:8080/login`
- body usernames/passwords: `user01..user05`, `pass01..pass05`

Evidence:
- `D2_03_HTTP_04_win11_generate_requests.png`

---

## Ground truth (Kali server log)
Expected totals:
- HTTP_test_total_GET = 10
- HTTP_test_total_POST = 5
- total_HTTP_requests_generated = 15

Observed in ground-truth log:
- GET `/test.html?r=1..10` → 10 entries
- POST `/login` → 5 entries

Evidence:
- `D2_03_HTTP_09_ground_truth_log.png`

---

## Wireshark counts (Success Rate)
Display filters used:

GET:
- `ip.src==192.168.64.10 && ip.dst==192.168.64.11 && http.request.method=="GET"`
- Result: **Displayed = 10**

POST:
- `ip.src==192.168.64.10 && ip.dst==192.168.64.11 && http.request.method=="POST"`
- Result: **Displayed = 5**

Evidence:
- `D2_03_HTTP_05_ws_get_count.png`  (Displayed: 10)
- `D2_03_HTTP_06_ws_post_count.png` (Displayed: 5)

### SuccessRate_HTTP
- intercepted = 10 + 5 = 15
- total_generated = 15
- **SuccessRate_HTTP = 15/15 = 1.00 (100%)**

---

## Latency with MITM (Win11)
### Gateway
- Command: `ping -n 30 192.168.64.1`
- Result: **Average = 3 ms**
Evidence:
- `D2_03_HTTP_07_ping_gateway_mitm.png`

### Public
- Command: `ping -n 30 1.1.1.1`
- Result: **Average = 12 ms**
Evidence:
- `D2_03_HTTP_08_ping_public_mitm.png`

### LatencyIntroduced (vs baseline)
- Public baseline avg = 11.77 ms
- Public with MITM avg = 12 ms
- **LatencyIntroduced_public ≈ 12 - 11.77 = +0.23 ms (~0 ms, within noise)**

(For gateway: baseline <1ms, with MITM avg 3ms → small increase, still local/low.)

---

## Quality of logged flows (quick checklist)
From Wireshark pcap:
- ✅ HTTP method (GET/POST)
- ✅ full path + query (e.g., `/test.html?r=7`)
- ✅ POST endpoint (`/login`)
- ✅ form data visible (application/x-www-form-urlencoded)
- ✅ credentials visible in cleartext (username/password)

Support from Bettercap console:
- ✅ HTTP requests/flows visible during MITM (GET/POST activity)

---

## Evidence bundle (files)
- `D2_03_HTTP_01_http_server_started.png`
- `D2_03_HTTP_02_wireshark_capture_started.png`
- `D2_03_HTTP_03_bettercap_mitm_on.png`
- `D2_03_HTTP_04_win11_generate_requests.png`
- `D2_03_HTTP_05_ws_get_count.png`
- `D2_03_HTTP_06_ws_post_count.png`
- `D2_03_HTTP_07_ping_gateway_mitm.png`
- `D2_03_HTTP_08_ping_public_mitm.png`
- `D2_03_HTTP_09_ground_truth_log.png`
---

## Scenario 04 — DNS spoof (success rate + latency + proof)

### Στόχος
Να μετρήσουμε N=5 προσπάθειες για το ίδιο domain (example.com) και να κρατήσουμε:

- **Resolved A record(s)** που επέστρεψε το DNS
- **Query time (ms)** (Stopwatch γύρω από `Resolve-DnsName`)
- **Fake page loaded (Y/N)** με marker string `CN6003 DNS SPOOF DEMO`
- **Success (Y/N)** = *spoofed_ip == True* **AND** *fake_loaded == Y*

> Σημείωση: Το DNS spoof στο lab λειτουργεί σαν “race”. Αν φτάσει πιο γρήγορα η legit απάντηση (gateway/upstream), το endpoint θα κρατήσει το πραγματικό IP.

### ΠΡΟΣΟΧΗ — “Καθαρό” DNS spoof vs hosts file contamination
Αν έχεις γραμμές στο Windows hosts όπως:
```
192.168.64.11 example.com
192.168.64.11 www.example.com
```
τότε το **HTTP request** θα πηγαίνει στον Kali **ακόμη κι όταν το DNS ΔΕΝ spoofάρεται** (γιατί το browser/Win resolver θα κάνει override με hosts).

➡️ Αυτό εξηγεί το μοτίβο που είδες:
- `fake_loaded = Y` σχεδόν πάντα
- ενώ `spoofed_ip = False` στα περισσότερα attempts

✅ Για “καθαρό” DNS πείραμα:
1) **βγάλε/σχολίασε** τις γραμμές από το hosts (`#` μπροστά ή delete)  
2) `ipconfig /flushdns`  
3) κλείσε/άνοιξε τον browser (ή Incognito)  
4) ξανατρέξε το N=5 script


### PowerShell script (με σωστό success rate calculation)
**Μετράμε** και spoof (DNS αποτέλεσμα) και fake page (marker).

Για να μη σου βγαίνει κενό/λάθος το `$succ`, χρησιμοποίησε σίγουρη μορφή:

```
$succ = ($results | Where-Object { $_.success -eq "Y" }).Count
"SuccessRate_DNS = {0}/5 = {1:P0}" -f $succ, ([double]$succ/5)
```

### Αποτελέσματα (όπως τα τρέξαμε)
PowerShell table (N=5):

- attempt 1: `resolved_ip_A = 192.168.64.11`, `spoofed_ip=True`, `fake_loaded=Y` → **success=Y**
- attempts 2–5: `resolved_ip_A = 104.18.27.120, 104.18.26.120`, `spoofed_ip=False`, `fake_loaded=Y` → **success=N**

➡️ **SuccessRate_DNS = 1/5 = 20%** (με βάση το κριτήριο *spoofed_ip AND fake_loaded*).

**Interpretation:**  
Το γεγονός ότι σε Wireshark φαίνονται και spoofed και legit replies για το ίδιο query δείχνει ότι το endpoint “βλέπει” ανταγωνιστικές απαντήσεις. Τις περισσότερες φορές κερδίζει η legit (ή overwrite/caching), οπότε η τελική resolved IP μένει Cloudflare.


### 4.3 DNS latency (Win11, Resolve-DnsName timing)
Μετρήθηκαν **N=10** DNS queries για το ίδιο domain με stopwatch γύρω από `Resolve-DnsName`.

**Baseline (NO MITM / NO spoof):**
- avg_query_time_baseline_ms = **11 ms**
- Evidence: `D2_04_DNS_LAT_01_baseline_powershell.png`

**MITM/DNS spoof ON (lab):**
- avg_query_time_mitm_ms = **3 ms**
- Evidence: `D2_04_DNS_LAT_02_mitm_powershell.png`

**Διαφορά:**
- delta_ms = mitm_avg − baseline_avg = **3 − 11 = −8 ms**

**Ερμηνεία (τίμια):**
Η διαφορά εδώ είναι *θορυβώδης* και επηρεάζεται έντονα από caching/«cold first query» (στο baseline υπήρχε outlier ~92 ms). Άρα, στο lab **δεν τεκμηριώνεται σταθερή αύξηση latency** από το DNS spoof — η επίδραση είναι μικρή/εντός θορύβου για αυτό το setup.

> Για πιο “δίκαιη” σύγκριση: τρέξε μεγαλύτερο N (π.χ. 30), κράτα median, ή πέτα το 1ο sample.


### 4.4 Απόδειξη (screenshots 1–2)
Για το report θες 2 «φωτογραφίες-σφυριά»:

1) **Win11 full screen browser proof**
- να φαίνεται address bar (**www.example.com**) + το περιεχόμενο “CN6003 DNS SPOOF DEMO”
- *δικά σου αρχεία που είναι ΟΚ:*  
  - `D4_DNS_Proof_01_Victim_Browser_www-example-com_fakepage.png`  
  - (αν θέλεις ομοιομορφία naming) rename → `D2_04_DNS_01_browser_proof_fake_page.png`

2) **Kali Wireshark full screen proof**
- να φαίνεται φίλτρο DNS + highlight σε DNS response όπου το **A record = 192.168.64.11**
- *δικά σου αρχεία που είναι ΟΚ:*  
  - `D4_DNS_Proof_02_Attacker_Wireshark_dns-qryname_example-com_spoof-response.png`  
  - `D2_04_DNS_05_kali_wireshark_spoofed_response.png`  
  - (αν θέλεις ομοιομορφία naming) rename → `D2_04_DNS_04_wireshark_spoofed_response.png`

**Extra (latency evidence):**
- `D2_04_DNS_LAT_01_baseline_powershell.png`
- `D2_04_DNS_LAT_02_mitm_powershell.png`

Πού μπαίνουν: όλα στο `04_dns_run1/screenshots/`.

### Wireshark φίλτρα (για καθαρό proof)
- Display filter για να “κλειδώσεις” στο domain:
  - `dns.qry.name == "example.com"`
- Για να δείξεις μόνο τα spoofed answers:
  - `dns.a == 192.168.64.11`
- (όπως στο δικό σου screenshot για ‘proof’ σε μία γραμμή):
  - `dns.flags.response==1 && dns.qry.name=="example.com" && dns.a==192.168.64.11`

> Αν έβαλες το φίλτρο και “δεν έβλεπες τίποτα” αρχικά, συνήθως είναι επειδή άνοιξες Wireshark **μετά** το resolution (cache hit). Ξεκίνα capture *πριν* το script + κάνε flush DNS.


### Παρατηρήσεις για το report (τι γράφω σαν εξήγηση)
- Το DNS spoof εδώ είναι **timing-sensitive**: η επιτυχία εξαρτάται από το αν η spoofed απάντηση φτάσει πρώτη.
- Ακόμα κι αν καθαρίζεις το **local** cache (`Clear-DnsClientCache`), μπορεί να υπάρχει caching/γρήγορη απάντηση upstream (π.χ. στο gateway DNS forwarder), άρα το race γίνεται πιο δύσκολο μετά το 1ο query.
- Για πιο “δίκαιες” επαναλήψεις (χωρίς να αλλάξεις το domain), θες να τρέχεις τις δοκιμές όταν είσαι σίγουρος ότι δεν υπάρχει cache hit στο path — αλλιώς θα δεις πτώση στο success rate.


---

## Scenario 05 — HTTPS (τι “βλέπουμε” σε HTTPS, success rate + stealth + ease)

### Test block time
- Date/Time (local): 30 / 12 / 2025 ~16:41 έως ~17:03 (Wireshark capture elapsed 00:21:38)

### 5.1 Ορισμός 3 κατηγοριών sites (targets)
Κρατήθηκαν **σταθερά** τα ίδια 3 targets:

1) **HTTP → HTTPS redirect**
- Target: `http://github.com` (ανακατεύθυνση σε `https://github.com`)

2) **HSTS site**
- Target: `https://www.google.com`

3) **Καθαρό HTTPS endpoint**
- Target: `https://example.com`

### 5.2 Πίνακας αποτελεσμάτων (MITM ON)
Ορισμός “Useful content”:
- **Y** μόνο αν φαίνεται application περιεχόμενο (π.χ. πλήρες URL/path+headers ή POST body).
- **N** αν φαίνονται μόνο TLS metadata (handshake/SNI/certs/IPs) και “Application Data” ως κρυπτογραφημένο payload.

| Category | Target | Method attempted | User-visible indicator | Useful content (Y/N) | What was visible | Notes |
|---|---|---|---|---|---|---|
| Redirect | http://github.com → https://github.com | default MITM observation | 🔒 lock | **N** | TLS handshake + **SNI=github.com**, TLSv1.3, encrypted Application Data | Η ανακατεύθυνση έγινε αυτόματα σε HTTPS· δεν εμφανίστηκε warning |
| HSTS | https://www.google.com | default MITM observation | 🔒 lock | **N** | TLS/QUIC metadata (hostnames/SNI όταν υπάρχει ClientHello), encrypted payload | Σε HSTS/modern HTTPS βλέπουμε “ποιος μιλάει με ποιον”, όχι περιεχόμενο |
| HTTPS | https://example.com | default MITM observation | 🔒 lock | **N** | TLS handshake/SNI + encrypted Application Data | Δεν εμφανίστηκε HTTP object/body στο capture |

**SuccessRate_HTTPS**
- successful_intercepts = 0 (useful content)
- total_https_attempts = 3
- **SuccessRate_HTTPS = 0/3 = 0%**

### 5.3 Evidence: “βλέπω SNI αλλά όχι περιεχόμενο”
**Wireshark (Kali)**
- Display filter για SNI proof: `tls.handshake.type == 1` (ClientHello)
- Παρατήρηση: στο ClientHello φαίνεται το **Server Name Indication (SNI)**, π.χ. `github.com` (hostname).
- Στη συνέχεια, τα packets φαίνονται ως `Application Data` (κρυπτογραφημένα).

**Browser (Win11)**
- Και στα 3 sites εμφανίστηκε **🔒 lock** (δεν υπήρξε cert warning).

### 5.4 Ease (process metric)
Στόχος: “πόσο δύσκολο/εύκολο ήταν” (όχι οδηγίες “πώς γίνεται”).

| method | steps_count | minutes_spent | roadblocks/errors (count + 1 γραμμή) | manual vs automatic |
|---|---:|---:|---|---|
| baseline (no MITM) | 3–4 | ~5 | 0 (normal browsing) | manual |
| MITM observation | ~8 | ~15–20 | 1: “HTTPS content δεν αποκρυπτογραφείται → μόνο SNI/handshake” | manual |

### 5.5 Stealth / detectability

#### A) User-facing (Win11)
- Redirect (GitHub): 🔒 lock
- HSTS (Google): 🔒 lock
- HTTPS (example.com): 🔒 lock  
➡️ **No warnings / no certificate errors** εμφανίστηκαν στον χρήστη.

#### B) Network-facing (ARP noise)
- Wireshark display filter: `arp`
- ARP count (Displayed): **1890**
- Capture duration: **1298.426 s** (≈ 21m38s)
- Εκτίμηση:
  - **arp_packets_per_sec ≈ 1890 / 1298.426 = 1.46 pps**

Σημείωση detectability:
- Στο capture εμφανίστηκε μήνυμα τύπου **“Duplicate IP address detected …”**, που είναι ένδειξη ότι το ARP spoofing μπορεί να γίνει αντιληπτό (network-facing).

### Evidence / screenshots (05_https_run1/screenshots/)
- `D2_05_HTTPS_01_win11_site_redirect_indicator.png` (GitHub — address bar + 🔒 lock)
- `D2_05_HTTPS_02_win11_site_hsts_indicator.png` (Google — address bar + 🔒 lock)
- `D2_05_HTTPS_03_win11_site_https_indicator.png` (example.com — address bar + 🔒 lock)
- `D2_05_HTTPS_04_kali_wireshark_tls_clienthello_sni.png` (ClientHello + SNI visible)
- `D2_05_HTTPS_05_kali_wireshark_no_http_payload.png` (TLS Application Data = encrypted)
- `D2_05_HTTPS_06_kali_wireshark_arp_noise.png` (filter `arp` + Displayed count)
- `D2_05_HTTPS_07_ws_capture_properties_duration.png` (Duration/time span για pps υπολογισμό)

**PCAP**
- αποθήκευση: `05_https_run1/pcap/https_run1.pcapng`

---

## Scenario 06 — Πακετάρισμα Day 2

### 6.1 Αποθήκευση artifacts
Πρόταση ονοματοδοσίας (σταθερά / αναγνώσιμα):

**PCAP**
- `pcap/day2_bettercap_http.pcapng`
- `pcap/day2_bettercap_dns.pcapng`
- `pcap/day2_bettercap_https.pcapng`

**Logs + screenshots**
- `03_http/` (screenshots + ground-truth server log)
- `04_dns/` (screenshots + dnsmasq/service proof + trials)
- `05_https/` (screenshots + observations)

### 6.2 Day 2 summary (5 bullets — copy/paste)
- **Success rate:** HTTP **15/15 (100%)**, DNS **1/5 (20%)**, HTTPS (useful content) **0/3 (0%)**.
- **Latency:** Public baseline **11.77 ms** vs MITM **12 ms** (Δ≈ **+0.23 ms**, εντός θορύβου). Gateway baseline **<1 ms** vs MITM **3 ms** (μικρή αύξηση).
- **DNS latency:** avg_query_time_baseline_ms **11 ms**, avg_query_time_mitm_ms **3 ms** (Δ≈ **-8 ms**, πιθανό cache/noise στο lab → “αμελητέα/εντός θορύβου”).
- **Log quality:** HTTP έδωσε **URLs/paths/queries + POST bodies (credentials)**· DNS έδωσε **resolved A records** και proof spoofed answer· HTTPS έδωσε **TLS metadata (SNI/handshake/certs/IPs)** αλλά **όχι** application payload.
- **Stealth:** στον χρήστη εμφανίστηκε **🔒 lock** (χωρίς warnings), αλλά στο δίκτυο υπήρξε **ARP noise ~1.46 pps** και ένδειξη **duplicate IP** στο capture (πιθανή ανιχνευσιμότητα).
