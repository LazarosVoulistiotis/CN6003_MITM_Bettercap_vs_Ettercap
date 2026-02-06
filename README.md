# CN6003 — MITM Tools Evaluation: Bettercap vs Ettercap

Comparative evaluation of MITM tools (**Bettercap** vs **Ettercap**) in an isolated lab environment (Kali Linux ↔ Windows 11).  
The repository includes the final report and an evidence trail (screenshots) supporting the measured criteria and findings.

> ⚠️ Ethical notice: All experiments were executed **only in an isolated lab** with dummy/redacted data and explicit authorization.  
> Do not apply these techniques on systems or networks you do not own or have permission to test.

---

## Contents
- `report/` — Final report (DOCX/PDF)
- `CN6003_MITM/` — Evidence screenshots (organized by day/scenario)
- (optional) `results/` — Tables/CSVs used in the report

---

## Evaluation criteria (measurable)
1. **Success rate** (HTTP/DNS/HTTPS interception outcomes in the lab)
2. **Latency introduced (ms)** (baseline vs MITM-on RTT comparison)
3. **Ease of certificate injection / HTTPS limitations**
4. **Quality of logged flows** (what metadata/fields were observable)
5. **Stealth / detectability** (network/user-facing indicators)

Full methodology, metrics definitions, and results are documented in `report/`.

---

## Lab environment (summary)
- Attacker VM: Kali Linux
- Victim VM: Windows 11
- Packet capture/analysis: Wireshark/TShark
- Network: isolated lab segment (no production networks involved)

---

## Evidence trail
Screenshots in `CN6003_MITM/` document:
- tool/OS versions
- MITM-on confirmation screens
- capture/analysis proof (filters, counts)
- endpoint proof for controlled demos (redacted where needed)

---

## Notes
If this repository is public, sensitive content is redacted. If you spot anything that should be removed, open an issue.
