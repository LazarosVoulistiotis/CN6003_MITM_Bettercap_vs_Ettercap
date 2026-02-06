# CN6003 — Day 1 Notes (Environment & Baseline)
Ημερομηνία: 2025-12-24 / 2025-12-25  
Στόχος ημέρας: Setup lab, baseline μετρήσεις, εργαλεία & αποδεικτικά (χωρίς εκτέλεση επίθεσης).

---

## 1. Περιβάλλον (VMs / OS Versions)

### Windows 11 (Target)
- Edition: Windows 11 Pro
- Version: 25H2
- OS Build: 26200.7462
- System type: 64-bit OS, ARM-based processor (VM)

**Evidence**
- Screenshot: `D1_env_09_win11_about.png`
- Screenshot: `D1_env_08_win11_winver.png`
- Screenshot: `D1_baseline_01_win11_ipconfig.png`

### Kali Linux (Attacker)
- Kali GNU/Linux Rolling (2025.4)
- Kernel: 6.17.10-kali-arm64
- Arch: aarch64 (ARM64)

**Evidence**
- Screenshot: `D1_baseline_02_kali_ip_a.png`
- Screenshot: `D1_env_10_kali_os_release_uname.png`

---

## 2. Δικτυακή Τοπολογία & IP Addressing (Baseline)

Lab LAN (κοινό subnet):
- Win11 IPv4: 192.168.64.10/24
- Kali IPv4: 192.168.64.11/24
- Gateway: 192.168.64.1

**Evidence**
- Screenshot: `D1_baseline_01_win11_ipconfig.png`
- Screenshot: `D1_baseline_02_kali_ip_a.png`

Σημείωση: Η πρόσβαση στο internet επιβεβαιώθηκε τόσο από Win11 (page loads/ping) όσο και από Kali (ping + curl).

---

## 3. Baseline Συνδεσιμότητα & Latency (χωρίς MITM)

### Win11 ping (baseline)
- Target: 1.1.1.1
- 20 packets, 0% loss
- RTT avg: 13 ms (min 8–9 ms, max ~33–38 ms)

**Evidence**
- Screenshot: `D1_baseline_03_win11_ping_20.png`

### Kali internet proof (baseline)
- `ping -c 4 1.1.1.1` OK
- `curl -I https://example.com` HTTP/2 200 OK

**Evidence**
- Screenshot: `D1_env_12_kali_internet_ping_curl.png`

---

## 4. Baseline Web Page Loads (Win11 Browser + DevTools)

Χρησιμοποιήθηκαν 3 sites για baseline “page load” ενδεικτικά:
- example.com (HTTPS)
- wikipedia.org (HTTPS)
- github.com (HTTPS)

**Evidence**
- Screenshot: `D1_baseline_04_pageload_example.png`
- Screenshot: `D1_baseline_05_pageload_wikipedia.png`
- Screenshot: `D1_baseline_06_pageload_github.png`

---

## 5. Εγκατάσταση / Έλεγχος Εργαλείων (Versions)

### Bettercap
- bettercap v2.33.0 (linux arm64)

**Evidence**
- Screenshot: `D1_tools_03_bettercap_version.png`
- Screenshot: `D1_env_14_kali_apt_policy_tools.png` (APT candidate/installed)

### Ettercap
- ettercap 0.8.3.1 (binary available)

**Evidence**
- Screenshot: `D1_tools_04_ettercap_version.png`

Σημείωση APT:
Το `apt-cache policy ettercap` μπορεί να δείχνει `(none)` επειδή τα σχετικά packages είναι `ettercap-text-only/ettercap-common/ettercap-graphical`.

### Wireshark / TShark
- Wireshark 4.6.0
- TShark (θα χρησιμοποιηθεί για automation/metrics όπου χρειάζεται)

**Evidence**
- Screenshot: `D1_env_11_wireshark_tshark_versions.png`

---

## 6. Wireshark “Ready for Evidence”

Ρυθμίσεις:
- Display Time Format: Time of Day
- Προετοιμασμένα display filters: `arp`, `dns`, `http.request`, `tls.handshake`

Baseline captures:
- ARP baseline view:
  - Screenshot: `D1_wireshark_05_filter_arp_timeofday.png`
- DNS baseline view:
  - Screenshot: `D1_baseline_08_wireshark_dns.png`
- Baseline capture file:
  - `D1_baseline_capture.pcapng`

---

## 7. Timezone / Timestamp Consistency

Παρατηρήθηκε ότι:
- Terminal timestamps εμφανίζονται ως GMT/UTC (Kali)
- Wireshark εμφανίζει Time of Day (τοπική εμφάνιση)

**Evidence**
- Screenshot: `D1_env_15_kali_timezone_timedatectl.png`

Action:
Στο report θα δηλωθεί ρητά το timezone των logs/screenshots ώστε να μην υπάρχει ασάφεια.

---

## 8. Τι ΔΕΝ κάναμε στο Day 1 (επίτηδες)

- Δεν εκτελέσαμε MITM/ARP spoofing ή DNS spoofing στο Day 1.
- Day 1 είναι καθαρά: baseline + setup + εργαλεία + αποδεικτικά.
- Η εκτέλεση των πειραμάτων θα γίνει ακολουθώντας τις οδηγίες του Lecture 10 (Day 2/Day 3).

---

## 9. Next Steps (Day 2)

- Εκτέλεση πειραμάτων όπως ορίζει το Lecture 10 (Ettercap MITM / Bettercap DNS spoofing).
- Συλλογή metrics:
  - success rate HTTP/HTTPS
  - latency delta vs baseline
  - quality of logs
  - stealth/detectability (ARP packet rate / artifacts)
- Οργάνωση capture+logs ανά σενάριο με σταθερό naming.
