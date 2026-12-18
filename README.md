# Active Directory Attack & Defense Lab

Stand up a small Active Directory domain, attack it from Kali, detect the attacks in Windows logs, then harden the domain and show the before/after — all on a single laptop under KVM/virt-manager.

> Portfolio project by **[your name]** · CSUMB CS (Networks & Security) · builds on a Security+ (SY0-701) capstone lab.

![status](https://img.shields.io/badge/status-in%20progress-yellow)

---

## ⚠️ Ethics & scope

Every attack here runs inside an **isolated** libvirt network with no route to the internet or any other network. All targets are machines I built myself; nothing is run against systems I don't own. Credentials shown are **deliberately weak, lab-only, and never reused** elsewhere.

---

## Overview

|  |  |
|---|---|
| **Goal** | AD → attack → detect → harden, documented end to end |
| **Host** | Framework 16 · Ubuntu + KVM/virt-manager |
| **Domain** | `northwind.lab` |
| **Network** | `ad-lab` 10.0.40.0/24 — isolated, no NAT |
| **Attacker** | Kali, assumed-breach (already on the LAN) |

### Architecture

<!-- replace with docs/diagrams/network.png -->
```
ad-lab  10.0.40.0/24  (isolated — no NAT, no route out)
├── DC01    10.0.40.10   Windows Server 2025 — AD DS + DNS
├── WIN10   10.0.40.20   Windows 10 Enterprise — domain client
└── kali    10.0.40.66   Kali — attacker
host bridge 10.0.40.1    (host file pulls only, not a gateway)
```

---

## Security objectives

| Phase | Focus | Objective | Maps to |
|---|---|---|---|
| 0 | Design, isolation, repo | Contain the lab; evidence & secrets hygiene | Network isolation; CIS Controls 3 & 4 |
| 1 | Promote DC (AD DS + DNS) | Known-good baseline before any attack | — |
| 2 | Client join + planted weaknesses | Realistic domain carrying the flaws | sets up the techniques below |
| 3 | Visibility baseline (log first) | You can't detect what you don't log | ATT&CK data sources; audit policy; Sysmon |
| 4 | Attack from Kali | Run AD techniques, observe telemetry | T1087/T1018, T1558.003, T1558.004, T1110.003 |
| 5 | Detect in logs | Map each attack to log evidence | events 4768 / 4769 / 4625 |
| 6 | Harden + re-attack | Apply controls, prove the attack fails | Microsoft / CIS AD hardening |
| 7 | Write-up | Communicate the work | — |

---

## Phase progress

- [ ] **Phase 0** — isolated network, repo scaffold, secrets locked out
- [ ] **Phase 1** — DC01 promoted, DNS + OU structure, `dcdiag` clean
- [ ] **Phase 2** — Win10 joined; SPN / AS-REP / weak-password accounts planted
- [ ] **Phase 3** — audit policy + Sysmon baseline
- [ ] **Phase 4** — enumeration, Kerberoast, AS-REP roast, password spray
- [ ] **Phase 5** — detections written for each attack
- [ ] **Phase 6** — hardening applied, attacks re-run
- [ ] **Phase 7** — write-up, diagrams, final secret scan

---

## Attack → Detect → Harden

The core of the project — each row is one story.

| Technique | ATT&CK | Detection | Hardening | Before → After |
|---|---|---|---|---|
| Kerberoasting | T1558.003 | 4769, RC4 (0x17) ticket | gMSA + AES-only; strong SPN pw | ⬜ |
| AS-REP roasting | T1558.004 | 4768, preauth not required | require Kerberos pre-auth | ⬜ |
| Password spray | T1110.003 | burst of 4625 / 4771 | lockout policy + FGPP | ⬜ |
| Enumeration / BloodHound | T1087 / T1018 | mass LDAP, 4662 | tiered admin, ACL cleanup | ⬜ |

<!-- Fill "Before → After" with screenshot links as you finish Phases 4–6. -->

---

## Problems & fixes

Running log of what broke and how I fixed it → [`docs/problems-and-fixes.md`](docs/problems-and-fixes.md).

---

## Repo structure

```
.
├── README.md
├── .gitignore
├── configs/            # Sysmon config, audit policy exports
├── detections/         # Event Viewer custom views, PowerShell/Sigma queries
├── scripts/            # setup + attack helper scripts
├── loot/               # (git-ignored) hashes, dumps
└── docs/
    ├── problems-and-fixes.md
    ├── lab-credentials.EXAMPLE.md
    ├── lab-credentials.md        # (git-ignored)
    ├── diagrams/
    └── screenshots/
```

---

## Tools

virt-manager / KVM · Windows Server 2025 · Windows 10 Enterprise · Kali Linux · Impacket · NetExec · BloodHound · kerbrute · hashcat · Sysmon · Windows Event Viewer

## Author

**[your name]** — [LinkedIn] · [GitHub]
