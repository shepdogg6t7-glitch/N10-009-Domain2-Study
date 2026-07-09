# Network+ N10-009 Domain 2: Network Implementation Study Guide

**Domain 2 = 20% of the N10-009 Exam**

This repository contains comprehensive, structured study materials for CompTIA Network+ Domain 2, organized by the four sub-objectives where most exam points are tested.

## 📋 Study Structure

### **2.1 Routing (Heaviest Section - Most Exam Points)**
- Routing decision order (longest prefix match → administrative distance → metric)
- Static vs. Dynamic routing
- BGP, OSPF, EIGRP comparison
- NAT, PAT, and overloading
- First Hop Redundancy Protocol (FHRP)
- Sub-interfaces (Router on a Stick)

### **2.2 Switching**
- VLANs and VLAN segmentation
- Trunk ports vs. Access ports
- 802.1Q tagging and native VLAN
- Link Aggregation (LACP)
- Speed and duplex configuration
- Spanning Tree Protocol (STP) - Port States
- RSTP and MSTP variants
- MTU and Jumbo Frames

### **2.3 Wireless**
- Wireless channels and frequency bands (2.4 GHz, 5 GHz, 6 GHz)
- Non-overlapping channels (1, 6, 11)
- Channel width and interference
- 802.11 standards (a/b/g/n/ac/ax)
- SSID, BSSID, ESSID
- WPA2 vs. WPA3 encryption
- PSK vs. Enterprise (802.1x + RADIUS)
- Antenna types and AP deployment modes

### **2.4 Physical Installation**
- MDF (Main Distribution Frame) vs. IDF (Intermediate Distribution Frame)
- Rack units (U) and sizing
- Port-side airflow and hot aisle/cold aisle
- Patch panels and structured cabling
- UPS and PDU power management
- Environmental controls (humidity, temperature, fire suppression)

---

## 🎯 Exam Readiness Checklist

You're ready for Domain 2 if you can:
- [ ] Recite the routing decision order without hesitation
- [ ] Explain why duplex mismatch causes late collisions
- [ ] Name the four STP forwarding states in order
- [ ] Recall non-overlapping 2.4 GHz channels (1, 6, 11)
- [ ] Explain why an IDF connects to an MDF
- [ ] Compare BGP vs. OSPF vs. EIGRP use cases
- [ ] Describe native VLAN security implications
- [ ] Differentiate PSK from Enterprise authentication
- [ ] Identify FHRP virtual IP concepts
- [ ] Match airflow direction in data center racks

---

## 📚 How to Use This Study Guide

1. **Start with 2.1 (Routing)** - This is where most exam points hide
2. **Focus on memory hooks** - Each section includes mnemonics to help retention
3. **Practice questions** - Work through each section's practice questions
4. **Scenario troubleshooting** - Study real-world misconfigurations
5. **Exam traps** - Learn the common mistakes the exam tests

---

## 🔑 Key Memory Hooks

- **Routing Decision Order:** "Longest prefix, then admin distance, then metric" (Burn this in!)
- **STP Port States:** "Brock listens, learns, forwards" (Blocking → Listening → Learning → Forwarding)
- **Non-overlapping Channels:** 1, 6, 11 (Only three in 2.4 GHz)
- **Always Pick Static:** When same prefix length, lower admin distance wins
- **Native VLAN:** Always change from default VLAN 1 on both sides of trunk
- **Speed/Duplex:** Auto on both ends OR hardcoded matching on both ends

---

## 📖 File Index

- `2.1-Routing/routing-fundamentals.md` - Core routing concepts
- `2.1-Routing/routing-protocols.md` - BGP, OSPF, EIGRP deep dive
- `2.1-Routing/nat-and-redundancy.md` - NAT, PAT, FHRP
- `2.1-Routing/practice-questions.md` - Routing scenario questions
- `2.2-Switching/vlans-and-trunking.md` - VLAN fundamentals
- `2.2-Switching/spanning-tree.md` - STP, RSTP, MSTP
- `2.2-Switching/layer2-troubleshooting.md` - Speed, duplex, MTU
- `2.2-Switching/practice-questions.md` - Switching scenarios
- `2.3-Wireless/channels-and-standards.md` - Frequencies and 802.11
- `2.3-Wireless/wireless-security.md` - WPA2, WPA3, authentication
- `2.3-Wireless/wireless-deployment.md` - AP modes and antennas
- `2.3-Wireless/practice-questions.md` - Wireless scenarios
- `2.4-Physical/racks-and-cabling.md` - Infrastructure basics
- `2.4-Physical/power-and-environment.md` - UPS, PDU, environmental controls
- `2.4-Physical/practice-questions.md` - Physical scenario questions
- `EXAM-READINESS-CHECKLIST.md` - Pre-exam verification

---

## ⚠️ Critical Exam Traps

1. **Longest Prefix Match** - Not first match. More specific always wins.
2. **Native VLAN Mismatch** - Traffic drops if not matched on both trunk ends.
3. **Duplex Mismatch** - Causes late collisions and CRC errors.
4. **Channel Overlap** - Using channel 4 interferes with both 1 and 6.
5. **STP Port States** - Wrong order loses points on scenario questions.
6. **MTU Mismatch** - Frames silently drop if oversized on one end.
7. **Airflow Direction** - Mismatched airflow causes overheating.
8. **Administrative Distance** - Lower number = higher trust (counterintuitive!).

---

## 🚀 Study Tips

- **Prioritize Routing** - 40% of Domain 2 points come from 2.1
- **Memorize Decision Order** - Routing decision order appears on multiple questions
- **Understand, Don't Memorize** - Know WHY, not just what
- **Practice Scenarios** - Exam questions are scenario-based, not definitions
- **Use Flashcards** - Convert memory hooks into Anki/Quizlet decks
- **Time Management** - Spend 50% of your study time on Routing and Switching

---

**Last Updated:** 2026-07-09  
**Author:** Copilot Study Aid Generator  
**Target:** CompTIA Network+ N10-009
