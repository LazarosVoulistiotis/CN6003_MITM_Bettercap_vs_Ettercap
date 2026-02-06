# Day 3 — Ettercap (MITM) — Working Notes (notes3.md)

> **Πλαίσιο**: Ελεγχόμενο lab (Kali attacker ↔ Win11 victim ↔ Gateway).  
> **Στόχος Day 3**: Να αξιολογήσουμε το Ettercap σε σενάρια MITM (ARP poisoning), με έμφαση σε:
> - **Interception success (HTTP/HTTPS)**  
> - **Latency introduced (ms)**  
> - **Ease of certificate injection / SSL stripping** (θα καλυφθεί στα επόμενα βήματα)  
> - **Quality of logged flows**  
> - **Stealth / detectability**

---

## 0) Lab στοιχεία (για μεθοδολογία)

- **Attacker (Kali)**: `192.168.64.11`
- **Victim (Win11)**: `192.168.64.10`
- **Gateway/Router**: `192.168.64.1`
- **Interface Kali**: `eth0`

---

## A) ARP MITM με Ettercap (GUI) — στόχος: “βάζουμε τη Win11 στη μέση”

### A1. Ανακάλυψη hosts + επιλογή targets
- Κάναμε scan/host list και επιλέξαμε:
  - **Target 1**: `192.168.64.10` (Win11 victim)
  - **Target 2**: `192.168.64.1` (Gateway)

**Evidence (GUI targets/host list):**
- `D3_01_ettercap_gui_hostlist_targets_selected.png`

### A2. Έναρξη ARP poisoning + sniffing
- Με την επίθεση ενεργή, η Kali αρχίζει να στέλνει ARP replies ώστε το victim και το gateway να “βλέπουν” λάθος MAC για τις IPs → traffic περνάει μέσω attacker.

**Evidence (Wireshark / ARP symptoms):**
- `D3_02_wireshark_arp_poisoning_duplicate_ip_detected.png`  
  (φαίνονται ARP frames και ένδειξη *duplicate use detected*, τυπικός δείκτης ARP poisoning/MITM σε lab)

---

## B) HTTP interception — απόδειξη ότι “πιάνουμε” requests + plaintext data

### B1. Controlled traffic (curl από Win11) + Wireshark φίλτρα
Στη Win11 τρέξαμε ελεγχόμενα HTTP requests με **curl** και στο Wireshark (Kali) φιλτράραμε:
- `ip.src==192.168.64.10 && http.request && http.user_agent contains "curl"`

Παρατηρήθηκαν:
- **10 HTTP GET** προς `/userinfo.php`  
  Evidence: `day03_http_success_wireshark_curl_get_displayed10.png`
- **5 HTTP POST** (form urlencoded) προς `/userinfo.php`  
  Evidence: `day03_http_success_wireshark_curl_post_displayed5.png`
- Συνδυαστικά (GET + POST μαζί στο ίδιο view)  
  Evidence: `day03_http_success_wireshark_curl_requests_displayed15.png`

> **Συμπέρασμα**: Σε αυτά τα controlled requests, η υποκλοπή HTTP είναι επιτυχής (τα HTTP requests εμφανίζονται καθαρά στο attacker capture).

### B2. Plaintext form fields / credentials στο HTTP POST
Σε POST με `application/x-www-form-urlencoded` το Wireshark εμφανίζει τα form fields (π.χ. `uname`, `upass`, `uemail`) ως **plain-text**, επιβεβαιώνοντας ότι το HTTP είναι ευάλωτο σε MITM interception.

**Evidence:**
- `day03_wireshark_02_http_post_formdata_plaintext.png`

---

## C) Latency (ICMP ping) — baseline vs MITM

Μετρήσαμε ping (N=30) σε:
- **Gateway** (`192.168.64.1`) — “τοπικό” latency στο LAN
- **Public target** (`1.1.1.1`) — “internet path”

### C1. Baseline (χωρίς MITM)
- Gateway avg: **9 ms**  
  Evidence: `day03_latency_baseline_gateway_ping_n30_avg9ms.png`
- Public avg: **16 ms**  
  Evidence: `day03_latency_baseline_public_ping_n30_avg16ms.png`

### C2. Με ενεργό MITM (Ettercap ARP)
- Gateway avg: **13 ms**  
  Evidence: `day03_latency_mitm_gateway_ping_n30_avg13ms.png`
- Public avg: **15 ms**  
  Evidence: `day03_latency_mitm_public_ping_n30_avg15ms.png`

### C3. Διαφορά (Δms)
- **Gateway**: 13 − 9 = **+4 ms**
- **Public**: 15 − 16 = **−1 ms**

> **Ερμηνεία**: Παρατηρείται μικρή αύξηση προς το gateway (+4 ms), αλλά προς δημόσιο host η διαφορά είναι εντός θορύβου. Σε virtualized lab τα outliers/φορτίο επηρεάζουν έντονα τα ICMP averages, άρα το αποτέλεσμα το κρατάμε ως “ένδειξη”, όχι ως απόλυτη απόδειξη performance impact.

---

## D) Logging / ορατότητα ροών (Quality of logged flows)

- **Ettercap GUI**: καλή για targets/κατάσταση poisoning, αλλά περιορισμένη ορατότητα σε application-layer λεπτομέρειες.
- **Ettercap CLI (+ plugins/dissectors)**: μπορεί να εμφανίσει χρήσιμα parsed στοιχεία (π.χ. credentials/fields σε plaintext HTTP), ανάλογα με plugin.
- **Wireshark**: πλήρης ορατότητα σε HTTP:
  - GET/POST, Host/URL/path
  - POST body / form fields
  - plaintext δεδομένα όταν το traffic είναι HTTP

**Evidence (CLI plugin output / plaintext parsing):**
- `day03_ettercap_cli_01_arp-remote_autoadd_output.png`

> **Report takeaway**: Το Ettercap δεν “στερείται” MITM capability· όμως για πλούσια και δομημένη καταγραφή flows, το Wireshark/pcap παραμένει το πιο δυνατό αποδεικτικό μέσο στο lab.

---

## E) Ettercap DNS Spoofing (με ARP MITM) — σύνοψη για report

### E0. Στόχος πειράματος
Να αξιολογηθεί το **dns_spoof** plugin του Ettercap σε LAN, με κριτήριο επιτυχίας:
1) το domain resolves στη spoofed IP (**192.168.64.11**) και  
2) ο browser φορτώνει τη demo σελίδα της Kali (“DNS SPOOF DEMO” / bank demo page).

### E1. Έλεγχοι εγκυρότητας (για να μην “σε κοροϊδέψει” το cache)
- Έλεγχος ότι **δεν υπάρχει** mapping στο Windows **hosts file** για το domain-στόχο.
- Flush DNS resolver cache στη Win11 πριν από μετρήσεις.
- Browser σε Private/Incognito (ή καθαρό cache), για να μειώνονται caching artifacts.
- Ίδιο domain σε όλες τις επαναλήψεις (συγκρισιμότητα).

> Αυτό το γράφουμε και ως *Controls / Threats to validity*.

### E2. DNS mapping στο `/etc/ettercap/etter.dns`
Προσθέσαμε εγγραφές A για domain-στόχο → `192.168.64.11` (TTL 60s), π.χ.:
- `example.com` → `192.168.64.11`
- `www.example.com` → `192.168.64.11`

**Evidence (etter.dns edit):**
- `Screenshot 2025-12-31 at 7.16.31 PM.png`

### E3. Demo “ψεύτικη” σελίδα στην Kali
Φιλοξενήσαμε μια απλή demo σελίδα (π.χ. το `bank.html` ως `index.html`) σε HTTP server στην Kali, ώστε όταν η Win11 πλοηγηθεί στη spoofed IP να δει άμεσα το “δόλωμα”.

**Evidence (server running):**
- `Screenshot 2025-12-31 at 7.12.02 PM.png`

### E4. Plugin ενεργοποίηση + παρατήρηση αποτελέσματος
- Ενεργοποιήσαμε το plugin **dns_spoof** στο Ettercap και κρατήσαμε ενεργό το ARP MITM ώστε τα DNS queries του θύματος να περνούν μέσω attacker.

**Evidence (plugin ενεργό):**
- `Screenshot 2025-12-31 at 7.06.54 PM.png`

**Evidence (victim browser φορτώνει attacker page):**
- `Screenshot 2025-12-31 at 7.06.32 PM.png`  
  *(Ιδανικά στο τελικό report θέλουμε screenshot όπου φαίνεται το **domain** στη γραμμή διεύθυνσης, όχι μόνο η IP. Αν έχεις/τραβήξεις τέτοιο, είναι “χρυσό”.)*

### E5. Τι περιμένουμε να δούμε στο Wireshark (το “δικαστήριο”)
Σε DNS spoofing εμφανίζεται συχνά **race condition**:
- Spoofed DNS reply από Kali
- Legit DNS reply από κανονικό resolver  
Το ποια απάντηση θα “κερδίσει” εξαρτάται από timing/caching.

---

## F) Checklist: “τα κάναμε σωστά;” (γρήγορος έλεγχος πριν τις μετρήσεις)
- [ ] Targets σωστά: Win11 ως Target1, gateway ως Target2
- [ ] ARP poisoning ενεργό (MITM) + ενδείξεις σε Wireshark/ARP
- [ ] HTTP proof: βλέπω GET/POST από Win11 στο capture
- [ ] Latency: baseline & MITM με ίδιο N και ίδιους στόχους
- [ ] DNS spoof: **hosts file καθαρό**, DNS cache flushed, ίδιο domain κάθε φορά
- [ ] Demo page σε HTTP server στην Kali (ώστε το spoof να έχει ορατό αποτέλεσμα)

---

## G) Προτεινόμενα screenshots για τελικό report (λίγα αλλά “καρφί”)

### Must-have (σφιχτό report, 4–6 εικόνες)
1. `D3_01_ettercap_gui_hostlist_targets_selected.png` — targets / setup
2. `D3_02_wireshark_arp_poisoning_duplicate_ip_detected.png` — ARP poisoning evidence
3. `day03_http_success_wireshark_curl_requests_displayed15.png` — HTTP interception success (GET+POST)
4. `day03_wireshark_02_http_post_formdata_plaintext.png` — plaintext form fields (impact)
5. `day03_latency_baseline_gateway_ping_n30_avg9ms.png` + `day03_latency_mitm_gateway_ping_n30_avg13ms.png` — latency delta (gateway)  
   *(ή αντί για gateway, τα public pings αν θες να δείξεις “internet” path)*

### Optional (αν θες να δείξεις και DNS spoofing σε 1–2 εικόνες)
- `Screenshot 2025-12-31 at 7.06.54 PM.png` — dns_spoof ενεργό (*)
- `Screenshot 2025-12-31 at 7.06.32 PM.png` — victim βλέπει demo page  
  *(προτίμησε screenshot με domain στη γραμμή διεύθυνσης αν το έχεις)*

---



---

## Day 3 — DNS Spoofing (dns_spoof) Μετρήσεις & Evidence

### Ορισμός επιτυχίας (κριτήριο “δικαστηρίου”)
Successful attempt =
(1) το Win11 έκανε resolve το `cn6003.test` σε **192.168.64.11** ΚΑΙ  
(2) ο browser φόρτωσε τη demo σελίδα της Kali στο **http://cn6003.test/** (π.χ. “Secure Bank Login / Educational demo”).

### N=5 δοκιμές (ίδιες συνθήκες κάθε φορά)
Για κάθε προσπάθεια έγινε: `ipconfig /flushdns` → `nslookup cn6003.test 192.168.64.1` → άνοιγμα `http://cn6003.test/` (InPrivate).

| Attempt | Resolved IP | Page loaded | Wireshark frame (DNS A response) |
|---:|---|---|---:|
| 1 | 192.168.64.11 | Yes | 35381 |
| 2 | 192.168.64.11 | Yes | 38577 |
| 3 | 192.168.64.11 | Yes | 38931 |
| 4 | 192.168.64.11 | Yes | 39026 |
| 5 | 192.168.64.11 | Yes | 39027 |

**SuccessRate_DNS = 5/5 = 100%**

### Wireshark “race condition” (ερμηνεία)
Στο capture φαίνεται DNS response τύπου **A** για `cn6003.test` με τιμή **192.168.64.11**, επιβεβαιώνοντας το spoofing.  
Παράλληλα καταγράφονται queries/απαντήσεις για πολλούς τύπους εγγραφών (A/AAAA/HTTPS). Σε ρεαλιστικές συνθήκες αυτό μπορεί να οδηγήσει σε **race condition** (π.χ. ποια απάντηση γίνεται δεκτή πρώτη / ποιος record type τελικά χρησιμοποιεί ο client), άρα και σε μεταβλητό success rate.

### Latency (Resolve-DnsName / Measure-Command)
Μετρήθηκε ο χρόνος resolve (Type A, Server 192.168.64.1) με flush πριν από κάθε προσπάθεια:

Attempt times (ms): **292.23, 7.82, 3.80, 5.58, 3.22**  
Stats: **min=3.22 ms**, **max=292.23 ms**, **avg=62.53 ms**, **median=5.58 ms**.  
Ο πολύ μεγάλος χρόνος στο Attempt 1 λειτουργεί ως outlier (π.χ. transient delay/timeout/retry) και “φουσκώνει” τον μέσο όρο. Για πιο τίμια σύγκριση προτείνεται να αναφερθεί και median ή/και trimmed mean (π.χ. avg χωρίς το outlier ≈ **5.11 ms**). Συνολικά, δεν προέκυψε σταθερό latency overhead λόγω dns_spoof εντός του θορύβου του δικτύου.

## 6) HTTPS “downgrade” / SSL stripping με Ettercap + sslstrip (lab demo)

> Στόχος: να δείξουμε *πότε* μπορεί να υποκλαπεί “ευαίσθητο” web traffic όταν ο χρήστης παραμένει σε **HTTP** λόγω υποβάθμισης (SSL stripping), και *πότε* αποτυγχάνει λόγω **HSTS** ή άμεσης πρόσβασης σε **https://**.

### 6.1 Γιατί χρειάζεται sslstrip (περιορισμός Ettercap)
Το Ettercap, ως εργαλείο MITM (ARP poisoning), μπορεί να περάσει την κίνηση μέσω του attacker αλλά **δεν “σπάει” από μόνο του TLS** (δεν κάνει δυναμικό certificate MITM όπως άλλα εργαλεία). Για να παρατηρήσουμε υποκλοπή σε “HTTPS σενάρια” χωρίς εγκατάσταση πιστοποιητικού στο θύμα, χρησιμοποιήθηκε το εξωτερικό εργαλείο **sslstrip**.

**Κρίσιμη προϋπόθεση:** το sslstrip λειτουργεί μόνο όταν υπάρχει “στάδιο HTTP” (π.χ. ο χρήστης γράψει `http://...` ή ο server δώσει redirect από HTTP → HTTPS). Αν ο browser πάει **απευθείας** σε `https://` ή αν το domain έχει **HSTS (ιδίως preload)**, το downgrade πρακτικά μπλοκάρεται.

### 6.2 Setup (περιγραφικά)
- Στην Kali έγινε **NAT redirect** ώστε η εισερχόμενη HTTP κίνηση (port 80) που περνά από τον attacker να ανακατευθύνεται σε local port όπου “ακούει” το sslstrip.
- Εκκινήθηκε το sslstrip ως listener (local port).
- Παράλληλα, εκτελέστηκε **ARP poisoning** (Ettercap) για να εξασφαλιστεί ότι η Win11 βρίσκεται σε MITM κατάσταση και το web traffic της διέρχεται από την Kali.

Με αυτή τη ρύθμιση, όταν το θύμα ξεκινήσει από HTTP και λάβει redirect σε HTTPS, το sslstrip μπορεί να τροποποιήσει το redirect ώστε ο browser του θύματος να παραμείνει σε HTTP, ενώ ο attacker προωθεί το αίτημα προς τον πραγματικό server μέσω HTTPS (proxy).

### 6.3 Δοκιμές (3 σενάρια)
Ορίσαμε ως “επιτυχία” το εξής:

Successful attempt (SSLstrip) =
(1) ο browser στη Win11 **μένει σε HTTP** (χωρίς “λουκέτο”), *και*
(2) στην έξοδο του sslstrip/attacker εμφανίζεται **POST** με παραμέτρους φόρμας (π.χ. uname/pass) σε plaintext.

#### Σενάριο A — Site χωρίς HSTS (success)
Χρησιμοποιήθηκε demo/vulnerable site που επιτρέπει αρχική πρόσβαση από HTTP (χωρίς HSTS). Η Win11 άνοιξε τη σελίδα με `http://...`. Το expected redirect σε HTTPS υποβαθμίστηκε, με αποτέλεσμα:
- ο χρήστης να βλέπει “Not secure”/HTTP στη μπάρα,
- και στην πλευρά της Kali να καταγράφεται POST με πεδία login σε απλό κείμενο (απόδειξη υποκλοπής).

#### Σενάριο B — Site με HSTS preload (failure)
Σε domain με HSTS (π.χ. facebook.com), ο browser κάνει αυτόματα upgrade σε HTTPS **πριν** σταλεί HTTP αίτημα (preload list). Άρα:
- δεν υπάρχει HTTP στάδιο για να “πιάσει” το sslstrip,
- δεν παρατηρείται downgrade,
- δεν καταγράφονται credentials από sslstrip.

#### Σενάριο C — Άμεση πρόσβαση σε https:// (failure)
Ακόμη και σε site χωρίς HSTS, όταν ο χρήστης γράψει εξαρχής `https://...`:
- η σύνδεση ξεκινά απευθείας ως TLS,
- το sslstrip δεν μπορεί να παρέμβει χωρίς επιπλέον τεχνική (π.χ. εγκατάσταση CA cert στο θύμα),
- άρα δεν έχουμε plaintext υποκλοπή.

### 6.4 Μετρήσεις (Success rate + latency)
- **N=3 σενάρια** (A/B/C), **επιτυχές μόνο το A** → **1/3 = 33% success rate** με ορισμό “downgrade + plaintext credentials capture”.
- Σημείωση εγκυρότητας: σε “modern web” με εκτεταμένο HSTS/preload, το πρακτικό success rate του sslstrip τείνει να είναι **πολύ χαμηλό** (συχνά κοντά στο 0 για δημοφιλή domains).

**Latency:** Δεν έγινε ποσοτικό timing test για το sslstrip. Υποκειμενικά, η φόρτωση των σελίδων στο LAN δεν εμφάνισε εμφανή καθυστέρηση. Το proxy hop προσθέτει overhead, αλλά στο συγκεκριμένο lab δεν ήταν ορατό στον χρήστη (εκτιμάται μικρό/εντός θορύβου).

### 6.5 Σύγκριση με Bettercap (σύντομη παρατήρηση)
Σε αντίθεση με Bettercap όπου η ροή/λειτουργικότητα είναι “ενιαία” μέσα στο ίδιο εργαλείο, στο Ettercap απαιτήθηκε συνδυασμός εργαλείων (Ettercap + sslstrip) και το αποτέλεσμα ήταν πιο περιορισμένο λόγω HSTS και άμεσων HTTPS συνδέσεων.

### Screenshots για report (πρόταση ονοματολογίας)

> Στόχος: κάθε screenshot να “αποδεικνύει” 1 πράγμα, καθαρά. Ιδανικά 6–8 εικόνες συνολικά για Day 3.

**DNS spoof (Ettercap dns_spoof):**
- `D3_DNS_01_ettercap_plugin_manager_dns_spoof_enabled.png`  
  (Plugin Manager με ενεργό το `dns_spoof` και evidence ότι τρέχει MITM/ARP poisoning)
- `D3_DNS_02_win11_nslookup_spoofed_ip.png`  
  (Win11: `nslookup cn6003.test 192.168.64.1` → `192.168.64.11`)
- `D3_DNS_03_wireshark_spoofed_dns_answer.png`  
  (Wireshark: DNS response A `cn6003.test → 192.168.64.11` με frame number)

**Latency (DNS timing):**
- `D3_DNS_04_win11_powershell_resolve_dnsname_timing.png`  
  (PowerShell output με 5 μετρήσεις + avg/min/max)

**HTTPS downgrade / SSL stripping (Ettercap + sslstrip):**
- `D3_HTTPS_01_kali_redirect_and_sslstrip_running.png`  
  (Kali: setup/terminal που δείχνει redirect + sslstrip “listening”)
- `D3_HTTPS_02_kali_sslstrip_credentials_capture.png`  
  (Kali: output που δείχνει POST parameters (uname/pass) σε plaintext – *demo creds μόνο*)
- `D3_HTTPS_03_win11_http_downgraded_not_secure.png`  
  (Win11 browser: “Not secure” + URL σε HTTP στο επιτυχημένο σενάριο)
- `D3_HTTPS_04_win11_hsts_preload_failure.png` *(προαιρετικό)*  
  (Win11: domain με HSTS (π.χ. facebook.com) φορτώνει σε HTTPS – attack failed)

Σημείωση: Σε όλα τα screenshots με credentials/φόρμες χρησιμοποιούμε **ψεύτικα στοιχεία** (demo μόνο).

## Notes / TODO (για συνέχεια Day 3)
- [x] HTTPS scenario (SSL stripping feasibility + HSTS/HTTPS failure cases) — success 1/3 (33%)
- [x] DNS spoofing measurements (N=5) + success rate (5/5 = 100%)
- [ ] Καταγραφή “stealth indicators” στη Win11 (warnings, ARP anomalies, browser security UI)
---

## H) HTTPS υποκλοπή με SSLstrip (Ettercap + sslstrip)

> **Σκοπός (lab demo):** Να δείξουμε ότι το Ettercap από μόνο του δεν “σπάει” TLS, αλλά σε *συγκεκριμένες* συνθήκες μπορεί να γίνει **downgrade** από HTTPS→HTTP με τη βοήθεια του sslstrip, ώστε credentials να περάσουν σε plain-text.

### H1. Setup (redirect + sslstrip + ARP MITM)
Στήσαμε το sslstrip σαν “ενδιάμεσο” HTTP proxy. Η λογική είναι:
1) Το θύμα στέλνει HTTP traffic (ή λαμβάνει HTTP→HTTPS redirect).
2) Το sslstrip αφαιρεί/αλλοιώνει το redirect ώστε ο browser να **παραμείνει σε HTTP**.
3) Η Kali προωθεί προς τον πραγματικό server (HTTPS upstream), αλλά προς το θύμα σερβίρει HTTP.

**Evidence (setup ενεργό):**
- `D3_HTTPS_01_kali_iptables_redirect_sslstrip_listening.png` *(iptables redirect + sslstrip listening)*

### H2. Δοκιμές σε sites (3 σενάρια)
- **Scenario 1 — Site χωρίς HSTS (success):** Επισκεφθήκαμε site που επιτρέπει αρχική πρόσβαση με `http://` και κάνει redirect σε `https://`. Το sslstrip “κράτησε” το θύμα σε HTTP, και credentials σε φόρμα login εμφανίστηκαν **σε plain-text** στο output.
  - Evidence (captured credentials): `D3_HTTPS_02_kali_sslstrip_or_ettercap_plaintext_post.png`
  - Evidence (victim HTTP / no lock): `D3_HTTPS_03_win11_http_downgrade_no_lock.png`

- **Scenario 2 — Site με HSTS / preloaded (failure):** Σε domain τύπου Facebook, ο browser εφαρμόζει HSTS (συχνά preloaded) και μετατρέπει εσωτερικά το URL σε HTTPS *πριν* φύγει HTTP αίτηση. Άρα δεν υπάρχει “HTTP στάδιο” για να δουλέψει το sslstrip.
  - Evidence (HTTPS enforced): `D3_HTTPS_04_win11_hsts_https_enforced.png`

- **Scenario 3 — Άμεση πρόσβαση σε https:// (failure):** Όταν ο χρήστης πάει κατευθείαν σε `https://` (bookmark/typing), δεν υπάρχει HTTP redirect για να γίνει stripping. Χωρίς εγκατάσταση CA/cert στο θύμα (full TLS MITM), δεν παίρνουμε credentials.

### H3. Μετρήσεις (HTTPS success rate + latency note)
**Ορισμός επιτυχίας (κριτήριο “δικαστηρίου”):**  
Successful HTTPS attempt = (1) έγινε downgrade/παρέμεινε σε HTTP **και** (2) υποκλάπηκαν credentials σε plain-text.

**Αποτελέσματα:**  
Σε 3 δοκιμαστικά scenarios, επιτυχές ήταν μόνο το Scenario 1 ⇒ **1/3 = 33.3% success rate**.

**Latency (ποιοτικά):** Δεν έγινε ποσοτικοποιημένο timing test για SSLstrip. Υποκειμενικά δεν παρατηρήθηκε αισθητή καθυστέρηση στη φόρτωση (πιθανό πολύ μικρό overhead που δεν ξεχωρίζει εύκολα σε LAN).

---

## I) Πίνακας N=5 (DNS Spoof Success Rate) — τελικό log για report

Κριτήριο επιτυχίας:
(1) resolve σε **192.168.64.11** ΚΑΙ (2) φόρτωση demo σελίδας στο domain.

| Attempt | Resolved IP | Page loaded | Wireshark frame (A record → 192.168.64.11) |
|---:|---|:---:|---:|
| 1 | 192.168.64.11 | Yes | 35381 |
| 2 | 192.168.64.11 | Yes | 38577 |
| 3 | 192.168.64.11 | Yes | 38931 |
| 4 | 192.168.64.11 | Yes | 39026 |
| 5 | 192.168.64.11 | Yes | 39027 |

**SuccessRate_DNS = 5/5 = 100%**

---

## J) Ανάλυση Ettercap — αποτίμηση ανά κριτήριο σύγκρισης (Bettercap vs Ettercap)

### J1. Success rate interception
- **HTTP:** Στο lab, το Ettercap πέτυχε σταθερό MITM και καταγραφή HTTP ροών. Με ARP spoofing ενεργό, όλα τα HTTP requests της Win11 πέρασαν από Kali και ήταν ορατά (success στην πράξη).
- **DNS spoof:** Με ενεργοποιημένο `dns_spoof`, είχαμε **5/5** επιτυχείς προσπάθειες σύμφωνα με το “κριτήριο δικαστηρίου”.
- **HTTPS:** Το Ettercap δεν μπορεί από μόνο του να διαβάσει TLS payload. Με sslstrip, η επιτυχία περιορίζεται σε legacy/non-HSTS flows. Στα 3 scenarios, είχαμε **1/3 (33.3%)** επιτυχία. Σε HSTS/preloaded domains ή σε άμεσο `https://`, το downgrade δεν λειτούργησε.

### J2. Latency introduced
- Σε επίπεδο εμπειρίας χρήστη, δεν παρατηρήθηκε αισθητό latency penalty από την MITM διαμεσολάβηση στο LAN.
- Για DNS timing (Resolve-DnsName) καταγράφηκαν τιμές με **ένα outlier** (π.χ. πρώτο resolve μετά από flush) και μικρές τιμές στα υπόλοιπα. Για “τίμια” σύνοψη, προτιμάμε **median** αντί για mean όταν υπάρχουν outliers.  
  *(Κράτα το screenshot των timing μετρήσεων ως evidence.)*

### J3. Ease of certificate injection / SSL stripping
- **Ettercap:** Για HTTPS χρειάζεται *εξωτερικό* εργαλείο (sslstrip) + redirect rules + σωστές προϋποθέσεις (όχι HSTS / να υπάρξει HTTP στάδιο). Δεν υπάρχει “εύκολο” built‑in CA injection workflow.
- **Bettercap:** Προσφέρει πιο ενιαία ροή εργασίας (modules) και πιο “μοντέρνο” UX για MITM workflows. Σε σενάρια όπου μπορεί να εγκατασταθεί CA στο θύμα, μπορεί να επιτύχει ευρύτερα HTTPS MITM (με προϋποθέσεις).

### J4. Quality of logged flows
- **Ettercap:** Το raw logging θέλει plugins/extra βήματα και συχνά συμπληρώνεται από Wireshark. Τα dumps (π.χ. `etter.dmp`) είναι λιγότερο “structured” και θέλουν χειροκίνητο φιλτράρισμα.
- **Bettercap:** Τείνει να δίνει πιο συγκεντρωμένα/αναγνώσιμα logs σε πραγματικό χρόνο.

### J5. Stealth / detectability
- Και τα δύο στηρίζονται σε ARP spoofing, άρα παράγουν παρόμοια network-level ίχνη (συχνά ARP replies, αλλαγές ARP cache).
- Στο sslstrip, το βασικό “user indicator” είναι το **absence of lock** / “Not secure” (HTTP) — ορατό σε χρήστη που προσέχει.
- Σε IDS/IPS επίπεδο, τόσο το ARP poisoning όσο και η ύποπτη πτώση από HTTPS σε HTTP είναι ανιχνεύσιμα μοτίβα.

---

## K) Day 3 — Συλλογή Αποτελεσμάτων / Output Files (Artifacts)

### K1. Προτεινόμενη δομή φακέλων
```
cn6003/
  day3_ettercap/
    pcap/
    logs/
      ettercap/
      sslstrip/
      cmd/
    screenshots/
```

### K2. Τι συγκεντρώνουμε (με “γιατί”)
1) **Ettercap dump / credentials**
- `logs/ettercap/etter.dmp`  
  Περιέχει raw credentials/strings που εντοπίστηκαν από plugins (όπου εφαρμόστηκε).

2) **Wireshark captures**
- `pcap/D3_http_mitm.pcapng` — HTTP MITM (ARP poisoning + HTTP flows)
- `pcap/D3_dns_spoof.pcapng` — DNS queries/responses για `cn6003.test`
- *(optional)* `pcap/D3_https_sslstrip.pcapng` — αν θες να “δέσεις” και το SSLstrip scenario με packet evidence

3) **SSLstrip output**
- `logs/sslstrip/sslstrip.log` *(αν κρατήθηκε με -w)*  
  Περιλαμβάνει τα downgraded HTTP requests και τυχόν POST bodies (credentials σε plain-text).

4) **Command evidence (για reproducibility)**
- `logs/cmd/D3_iptables_nat_rules.txt` *(π.χ. export του nat table)*  
- `logs/cmd/D3_ettercap_commands.txt` *(τι flags/targets/plugins χρησιμοποιήθηκαν)*
- `logs/cmd/D3_sysctl_ip_forward.txt` *(ότι το forwarding είναι ενεργό)*

5) **Screenshots (evidence ανά σενάριο)**
- `D3_HTTP_01_ettercap_arp_poisoning_active.png`
- `D3_HTTP_02_wireshark_arp_replies_http_flows.png`
- `D3_DNS_01_ettercap_dns_spoof_enabled.png`
- `D3_DNS_02_wireshark_spoofed_A_record.png`
- `D3_DNS_03_win11_nslookup_spoofed_ip.png`
- `D3_DNS_LAT_01_powershell_resolve_dnsname_timings.png`
- `D3_HTTPS_01_kali_iptables_redirect_sslstrip_listening.png`
- `D3_HTTPS_02_kali_sslstrip_or_ettercap_plaintext_post.png`
- `D3_HTTPS_03_win11_http_downgrade_no_lock.png`
- `D3_HTTPS_04_win11_hsts_https_enforced.png`

> **Σημείωση report:** Χρησιμοποίησε *dummy* credentials (π.χ. test/test) και αν χρειάζεται θόλωσε/κόψε τυχόν πραγματικά προσωπικά δεδομένα σε screenshots.

