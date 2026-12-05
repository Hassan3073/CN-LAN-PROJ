# CL3001 CN Lab Project — Work Division (v2)

**Team:** Humnah · Zaynab · Tehreem<br>
**Project:** Multi-Building Campus Network (Module A: Packet Tracer, Module B: Ubuntu + Wireshark)

---

## 0. What changed from v1

| Feedback on v1 | Change in v2 |
|---|---|
| Humnah had extra documentation work (compiling the report, merging the test matrix, the playbook, the final checklist, the conclusion) | All documentation is now **split equally**. Each member writes her own report pages, test rows and playbook page, and gets one equal part of the final compilation. |
| Marks were 29 / 26.5 / 29.5 | The Wireshark marks are now divided by work done. Marks are now **29 / 27 / 29**, a gap of 2 instead of 3 (see section 1). |
| Humnah alone was the report editor | Each member finishes her own ~5 pages with her own screenshots and references. The final compilation is done **together** in a joint session. |
| VLSM | All three calculate it **separately**, then compare. |
| Wireshark | **Zaynab: UDP**, **Tehreem: TCP**. |
| Troubleshooting | Each member **leads the faults in her own area**. |
| Viva | **All three prepare the whole project.** |

---

## 1. How the split works

The project has 10 rubric components. Two of them, Troubleshooting (10) and Report/Demo/Viva (5), are graded per person or for the whole team, so all three members share them. The other 85 marks are split three ways **by area**. Each person owns:

- one **Packet Tracer component**, which section 7.2 of the manual requires,
- one **Ubuntu/Wireshark piece or design piece**,
- their own **report pages, test-matrix rows, playbook page, fault area and viva topic**,
- **one equal part** of the final compilation.

| Member | Packet Tracer area (leads) | Second area | Rubric marks owned | Core hours |
|---|---|---|---|---|
| **Humnah** | Physical + Logical topology, VLSM, VLANs/trunks/inter-VLAN, Static stage | Day-1 Contract write-up, VLSM write-up | Physical 5 + VLSM 10 + VLANs 10 + Static 4 = **29** | ~19.5 h |
| **Zaynab** | RIPv2, OSPF, OSPF cost challenge, failover (RIP + OSPF) | UDP app + UDP Wireshark + TCP-vs-UDP comparison | RIPv2 5 + OSPF 6 + Cost/Failover 5 + UDP 8 + Wireshark 3 = **27** | ~20.5 h |
| **Tehreem** | DHCP server + relay, Static NAT, PAT | Concurrent TCP app + TCP Wireshark | DHCP 7 + NAT 4 + PAT 4 + TCP 12 + Wireshark 2 = **29** | ~20.5 h |
| **All three (equal)** | — | Troubleshooting (10), Report/Demo/Viva (5) | **15 shared** | ~6 h each |

**Why the marks can't be exactly equal:** the rubric components are fixed blocks (e.g. TCP = 12, VLSM = 10), and splitting one between two people would make someone depend on someone else. 29 / 27 / 29 is the closest split that keeps everyone independent. Zaynab's 2-mark gap is made up in hours: routing needs the most evidence (two protocols, a cost challenge and two failover tests).

**How the Wireshark marks (5) are divided:** Tehreem annotates TCP (handshake, flags, seq/ack, termination), worth **2**. Zaynab annotates UDP and writes the TCP-vs-UDP comparison, worth **3**. The "complete test matrix" part of that component is shared: each member fills in her own rows.

---

## 2. How nobody gets blocked

Usually Packet Tracer work has to happen in order: Static, then RIP, then OSPF, then services. Three rules let all three members work at the same time instead.

### Rule 1 — Day-1 "Contract" meeting (all three, ~1 hour, before anyone starts)
Together, agree on and write down these items in a shared file (`Contract.md` / Google Doc). Humnah types it up during the meeting. **Nobody changes the contract after that without telling the other two.**

1. **Group number G** and base network `172.20.G.0/24`.
2. **VLSM table:** all three calculate it **separately**, before or at the meeting. Compare the three answers, settle any differences, and freeze one table. *(The actual VLSM numbers are left out of this plan on purpose: the manual says the addressing must be the team's own work.)*
3. **Hostnames:** `R1-GXX, R2-GXX, R3-GXX, ISP-RTR-GXX, SW-ADMIN-GXX, SW-ACA-1-GXX, SW-ACA-2-GXX, SW-SVC-GXX`, plus server and PC names.
4. **Router/switch models and interface map:** which port connects to what (e.g. R1 G0/0 → SW-ADMIN, R1 G0/1 → R2, S0/0/0 → R3, …).
5. **Inter-VLAN method:** router-on-a-stick, with sub-interface names like `G0/0.20` and `G0/0.30` on R2.
6. **Static IPs:** DHCP server, application server, gateways, router link IPs.
7. **DHCP pool ranges** per VLAN, plus the excluded/static range for each VLAN.
8. **Temporary static PC IPs** for the Static stage, taken from outside the DHCP pool range.
9. **Module B settings:** TCP port, UDP port and request format (e.g. `ECHO <text>`, `TIME`, `COUNT`, `UPPER <text>`).

### Rule 2 — Build in your own sandbox, hand over config as text
Zaynab and Tehreem do **not** wait for Humnah's file. In Week 1, each of them builds a **small sandbox .pkt** with only the devices they need, using the contract's addresses and interface names. They write their configuration as **plain-text CLI scripts** (`rip.txt`, `ospf.txt`, `services.txt`) and test them in the sandbox. Later, these scripts are pasted into the real files in a few minutes.

### Rule 3 — One owner per .pkt file, everyone else works on copies
| File | Owner | Made from |
|---|---|---|
| `GroupXX_Static.pkt` | Humnah | Built from scratch (includes Physical mode) |
| `GroupXX_RIPv2.pkt` | Zaynab | Copy of Static.pkt |
| `GroupXX_OSPF_Final.pkt` | Zaynab | Copy of Static.pkt + Tehreem's `services.txt` |
| `Services_Work.pkt` (evidence only) | Tehreem | Copy of Static.pkt |

Only the owner of a file edits it. Anyone else who needs it **copies** it, so nobody overwrites anyone's work.

**Why this removes blockers:**
- Week 1 needs nothing from anyone else. All three work in parallel (Humnah on the real file, the other two on sandboxes and code).
- Static.pkt is due at the **end of Week 1**, which is also the manual's Week-1 gate. By then Zaynab's and Tehreem's scripts are already tested, so in Week 2 they only paste and collect evidence.
- Tehreem's `services.txt` is due at the end of Week 1. It already exists **before** Zaynab builds OSPF_Final in Week 2, so Zaynab never waits for it.
- TCP (Tehreem) and UDP (Zaynab) are separate programs, and each person captures and annotates her own Wireshark traffic.
- Each member writes her own report pages, test rows and playbook page. Only the short final assembly is done together, at the end.

---

## 3. Detailed tasks per member

### Humnah — Campus Design, Switching & Static Baseline
**Day 1**
- [ ] Calculate VLSM separately (like the other two), then type up `Contract.md` during the meeting.

**Week 1 (her heaviest week)**
- [ ] Build the logical topology: 4 routers, 4 switches, 7–9 PCs, 3 servers. Use group-numbered hostnames and the contract's interface map.
- [ ] Physical mode: 3 named buildings, a wiring closet in each, and a server room in Services/Data Centre. Use copper inside buildings and fibre between buildings (or document the substitution).
- [ ] Create VLANs 10/20/30/40 with names, access ports, and the 802.1Q trunk(s) in the Academic Building with an allowed VLAN list.
- [ ] Inter-VLAN routing with router-on-a-stick on R2 (VLAN 20/30), plus gateways for VLAN 10 on R1 and VLAN 40 on R3.
- [ ] Static stage: R1/R2 default route → R3; R3 `ip route 0.0.0.0 0.0.0.0 203.0.113.6`; ISP-RTR + external server addressing.
- [ ] Verify campus-wide ping/traceroute and R3 → 198.51.100.10. **Release `GroupXX_Static.pkt` by end of Week 1.**

**Week 2**
- [ ] Evidence for **T1–T4**: Physical Workspace screenshot, server-room close-up, physical-link table, VLAN/trunk outputs, and same-VLAN/inter-VLAN pings.
- [ ] VLSM write-up: prefix, mask, network, first/last usable, broadcast, gateway, capacity, unused addresses, non-overlap proof, VLSM vs FLSM justification.

**Week 3**
- [ ] Write her ~5 report pages (section 5), with her own cropped and annotated screenshots and references.
- [ ] Fill in her test-matrix rows: **T1, T2, T3, T4**.
- [ ] Write the **Addressing & Switching** page of the troubleshooting playbook.

**Week 4** — fault practice, her part of the final compilation and viva preparation (section 5).

**Leads:** Packet Tracer component = VLANs/Inter-VLAN + Static · Fault area = **Addressing & Switching** · Viva = VLSM and VLANs/trunks

---

### Zaynab — Routing, Path Selection & UDP
**Day 1**
- [ ] Calculate VLSM separately and bring it to the Contract meeting.

**Week 1 (sandbox + code)**
- [ ] Routing sandbox: R1, R2, R3, ISP-RTR in a triangle, with one PC or loopback per LAN using the contract IPs.
- [ ] Write and test `rip.txt`: version 2, no auto-summary, campus networks only (not 203.0.113.0/29), `default-information originate` on R3.
- [ ] Write and test `ospf.txt`: process 1, area 0, router-IDs 1.1.1.1/2.2.2.2/3.3.3.3, correct wildcards, `default-information originate` (without `always`).
- [ ] Calculate the OSPF cost prediction on paper: R1-R3=30, R1-R2=10, R2-R3=10, then R1-R2=25.
- [ ] Start the UDP server/client in C: sequence numbers, display addresses/ports, receive timeout.

**Week 2 (apply on real files, once Static.pkt is released)**
- [ ] Copy Static.pkt → `GroupXX_RIPv2.pkt`. Remove the static routes from R1/R2, apply RIP, show `R*` default route, routing tables, ping and traceroute. **(T5)**
- [ ] RIP failover test: route + traceroute before, `ping -t` Admin PC → app server, shut R1's R1-R3 interface, record lost pings and the new path, restore. **(T8)**
- [ ] Copy Static.pkt → `GroupXX_OSPF_Final.pkt`. Make sure no RIP config is present, then apply OSPF and show neighbours, `O*E2` default, ping and traceroute. **(T6)**
- [ ] OSPF cost challenge: set the costs, compare against your prediction, change R1-R2 to 25 and show the path change. **(T7)**
- [ ] OSPF failover test, done after the cost change. **(T8)**
- [ ] Paste Tehreem's `services.txt` into OSPF_Final as the last step, then save. *(Tehreem verifies it on a copy.)*

**Week 3**
- [ ] Finish UDP: at least 5 datagrams, detection of missing/repeated sequences, a clear timeout message, logs. **(T12)**
- [ ] **Wireshark UDP:** capture and annotate addresses, ports, the datagram exchange and the timeout. Save as .pcapng. **(T13, UDP part)**
- [ ] TCP-vs-UDP comparison paragraph. She uses her own UDP capture and Tehreem's TCP capture, which both exist once the Week-3 gate is passed.
- [ ] Write the UDP section of the README.
- [ ] Write her ~5 report pages (section 5), with her own screenshots and references.
- [ ] Fill in her test-matrix rows: **T5, T6, T7, T8, T12, T13 (UDP)**.
- [ ] Write the **Routing** page of the troubleshooting playbook.

**Week 4** — fault practice, her part of the final compilation and viva preparation (section 5).

**Leads:** Packet Tracer component = RIPv2/OSPF + cost/failover · Fault area = **Routing** · Viva = routing tables, OSPF cost and failover

---

### Tehreem — Centralised Services, NAT/PAT & TCP
**Day 1**
- [ ] Calculate VLSM separately and bring it to the Contract meeting.

**Week 1 (sandbox + code)**
- [ ] Services sandbox: R3, SW-SVC, DHCP server, app server, ISP-RTR, external server, plus one client router to test the helper-address.
- [ ] Configure the DHCP server pools for VLANs 10/20/30 (gateway, mask, DNS, excluded ranges), following the contract.
- [ ] Write and test `services.txt`:
  - `ip helper-address` lines for R1 (VLAN 10) and R2 (`.20`, `.30`)
  - R3 `ip nat inside/outside` interfaces
  - static NAT app server → 203.0.113.2
  - ACL for VLANs 10/20/30 + PAT `overload` on the outside interface
- [ ] **Put `services.txt` + the pool table in the shared folder by end of Week 1.**
- [ ] Start the concurrent TCP server in C with pthread or fork.

**Week 2 (apply on a copy of Static.pkt)**
- [ ] Copy Static.pkt → `Services_Work.pkt`, switch the PCs to DHCP and apply `services.txt`.
- [ ] DHCP evidence: client configs from all 3 VLANs, pool details, a lease renewal, cross-VLAN ping. **(T9)**
- [ ] NAT evidence: static translation entry plus access to 203.0.113.2. PAT evidence: concurrent traffic from 2+ VLANs, with translation entries showing port reuse. **(T10)**
- [ ] Write the explanation of DHCP Discover broadcasts and how relay works.
- [ ] When Zaynab saves OSPF_Final, re-check DHCP/NAT on a **copy** of it.

**Week 3**
- [ ] Finish TCP:
  - 3+ simultaneous clients, showing each client's IP and port
  - at least 3 of ECHO/TIME/COUNT/UPPER
  - rejects malformed requests and survives client disconnects
  - logs **(T11)**
- [ ] **Wireshark TCP:** capture and annotate the 3-way handshake, flags, seq/ack numbers, termination and any retransmissions. **(T13, TCP part)**
- [ ] Write the TCP section of the README.
- [ ] Write her ~5 report pages (section 5), with her own screenshots and references.
- [ ] Fill in her test-matrix rows: **T9, T10, T11, T13 (TCP)**.
- [ ] Write the **Services & Applications** page of the troubleshooting playbook.

**Week 4** — fault practice, her part of the final compilation and viva preparation (section 5).

**Leads:** Packet Tracer component = DHCP relay + NAT/PAT · Fault area = **Services & Applications** · Viva = DHCP relay, NAT/PAT and TCP concurrency

---

## 4. Timeline at a glance

| Week | Humnah | Zaynab | Tehreem | Gate / hand-over |
|---|---|---|---|---|
| **Day 1** | VLSM separately, then Contract meeting (types it up) | VLSM separately, then Contract meeting | VLSM separately, then Contract meeting | Contract frozen |
| **1** | Build Static.pkt (logical, physical, VLANs, static routes) | Routing sandbox, rip/ospf scripts, cost maths, start UDP | Services sandbox, services script, DHCP pools, start TCP | **Static.pkt + services.txt released** |
| **2** | T1–T4 evidence, VLSM write-up | RIPv2.pkt, OSPF_Final.pkt, cost challenge, both failover tests | DHCP/NAT/PAT evidence on copy, relay explanation | **RIPv2 + OSPF_Final saved** |
| **3** | Own report pages, test rows, playbook page | Finish UDP, UDP Wireshark, comparison, own pages, rows, playbook page | Finish TCP, TCP Wireshark, own pages, rows, playbook page | **3 TCP clients + 5 UDP datagrams working** |
| **4** | Fault practice, own part of compilation, viva preparation | Same | Same | **All deliverables complete** |

---

## 5. Shared work (split equally)

### 5.1 Report — 15 pages max, ~5 pages each
Each member writes her **own pages completely**, including her own cropped and annotated screenshots and references.

| Humnah (~5 pp) | Zaynab (~5 pp) | Tehreem (~5 pp) |
|---|---|---|
| Title page, scenario & design decisions, physical/logical topology, VLSM/addressing, VLANs, static stage | RIPv2, OSPF, OSPF-cost analysis, failover, UDP design, UDP Wireshark, TCP-vs-UDP comparison | DHCP/relay, static NAT, PAT, TCP design, TCP Wireshark, troubleshooting record |

### 5.2 Final compilation — split equally, done together
Each member does one equal part:

| Humnah | Zaynab | Tehreem |
|---|---|---|
| Contribution statement (all three check it) | Merge the T1–T15 test-matrix rows into one table | Combine the three README sections into one README (compile/run/test + Packet Tracer version) |
| Final-checklist items 1–3 (.pkt files open, no overlapping subnets, RIP/OSPF not left active together) | Limitations section; checklist items 4–5 (DHCP/NAT/PAT evidence, TCP/UDP behaviour) | Conclusion; checklist items 6–8 (Wireshark files, page count, matrix/contribution sheet) |

Then hold **one joint session (~2 hours, all three)** to merge the three parts into one document, use one consistent format, check the 15-page limit and read the report through once together.

### 5.3 Test matrix — each member fills in her own tests
| Humnah | Zaynab | Tehreem | All three |
|---|---|---|---|
| T1, T2, T3, T4 | T5, T6, T7, T8, T12, T13 (UDP) | T9, T10, T11, T13 (TCP) | T14 (own fault), T15 (own viva) |

### 5.4 Troubleshooting — each member leads her own area
- **Playbook:** each writes one page for her own area, with symptoms, the `show` / Ubuntu commands to run, and common fixes. The three pages together make the team playbook.
- **Practice (Week 4, round-robin):** each member injects **2 faults from her own area** into a *copy* of OSPF_Final.pkt. The other two diagnose them using the 9-step method. Everyone diagnoses 4 faults and creates 2.
- **Assessment day:**

| Fault area | Lead |
|---|---|
| Addressing / Switching | Humnah |
| Routing | Zaynab |
| Services / Applications | Tehreem |

### 5.5 Demonstration (~20 min) — ~7 min each, presenting your own component

### 5.6 Viva — all three prepare the complete project
The manual says *all* members are responsible for the whole submission, and T15 tests each student on addressing, routing/services and applications. To prepare:
- Everyone already knows VLSM, because all three calculated it separately on Day 1.
- In Week 4, each member gives the other two a **15-minute walkthrough** of her own part (configs, outputs, code).
- Each member practises explaining **one topic from each of the other two areas**, so nobody only knows her own part.

---

## 6. Workload check

| | Humnah | Zaynab | Tehreem |
|---|---|---|---|
| Packet Tracer component led | VLANs + Static | RIPv2/OSPF + cost/failover | DHCP + NAT/PAT |
| Programming / analysis | Contract + VLSM write-up | UDP + UDP Wireshark + comparison | TCP + TCP Wireshark |
| Rubric marks owned | 29 | 27 | 29 |
| Report pages | ~5 | ~5 | ~5 |
| Test-matrix rows | 4 (+T14, T15) | 6 (+T14, T15) | 4 (+T14, T15) |
| Playbook pages | 1 | 1 | 1 |
| Compilation part | 1 of 3 | 1 of 3 | 1 of 3 |
| Faults created / diagnosed | 2 / 4 | 2 / 4 | 2 / 4 |
| Core + shared hours | ~19.5 + ~6 | ~20.5 + ~6 | ~20.5 + ~6 |

---

## 7. Shared folder layout (suggested)
```
/Contract.md              ← frozen Day-1 decisions
/pkt/                     ← Static, RIPv2, OSPF_Final (owner-edited only)
/scripts/                 ← rip.txt, ospf.txt, services.txt, dhcp_pools.md
/code/tcp/  /code/udp/    ← sources, logs
/captures/                ← .pcapng files
/evidence/T1..T15/        ← cropped, annotated screenshots
/playbook/                ← one page per fault area
/report/                  ← each member's section + final compiled report
```
