# Domain 2 Exam Readiness Checklist

## ✅ Pre-Exam Verification

Use this checklist to verify you're ready for Domain 2 on exam day. You should be able to answer **all** of these without hesitation.

---

## 2.1 ROUTING (40% of Domain 2)

### Routing Decision Order
- [ ] Can you recite the three-step routing lookup order?
  - Step 1: **Longest Prefix Match** (more specific always wins)
  - Step 2: **Administrative Distance** (lower number = higher trust)
  - Step 3: **Metric** (protocol's cost measurement)
- [ ] If two routes exist for 10.0.0.0/8 and 10.50.0.0/16 to reach 10.50.4.200, which wins?
  - **Answer:** /16 (longest prefix match)
- [ ] What is the administrative distance order from most to least trusted?
  - Static: 1, EBGP: 20, OSPF: 110, RIP: 120, IBGP: 200
  - **Mnemonic:** "Always Pick Static"

### Static vs. Dynamic Routing
- [ ] When do you use static routing?
  - Small networks, stub networks (single exit), links requiring zero protocol overhead
- [ ] When do you use dynamic routing?
  - More than 3 routers OR needs to survive link failure automatically
- [ ] Name the three dynamic protocols the exam tests
  - BGP, OSPF, EIGRP

### BGP, OSPF, EIGRP
- [ ] BGP: What does it do and where?
  - **Answer:** Routing protocol of the internet. Runs BETWEEN autonomous systems (ISPs). Uses path vector logic with policy attributes.
- [ ] OSPF: What does it do and where?
  - **Answer:** Open standard interior gateway protocol. Runs INSIDE a single organization. Uses link-state, converges fast.
- [ ] EIGRP: What does it do and where?
  - **Answer:** Cisco's hybrid. Runs on Cisco networks. Uses distance vector with link-state behaviors. Fastest converging of the three.
- [ ] Exam scenario: "Routing between two ISPs" → Which protocol?
  - **Answer:** BGP
- [ ] Exam scenario: "Multi-vendor campus needing fast convergence" → Which protocol?
  - **Answer:** OSPF
- [ ] Exam scenario: "Cisco network" → Which protocol?
  - **Answer:** OSPF is safe answer (though EIGRP is Cisco-specific option)

### NAT (Network Address Translation)
- [ ] What problem does NAT solve?
  - Multiple internal devices share a smaller pool of public addresses
- [ ] NAT 1:1 vs. NAT 1:Many - what's the difference?
  - **1:1:** Each internal address gets its own dedicated public address
  - **1:Many (Overloading):** Multiple internal addresses share one public address using port numbers
- [ ] What is PAT?
  - **Answer:** Port Address Translation. Same as NAT 1:Many. Uses port numbers to track conversations. Also called "overloading."
- [ ] What do most home and small office routers actually do?
  - **Answer:** PAT (not true NAT)

### FHRP (First Hop Redundancy Protocol)
- [ ] What problem does FHRP solve?
  - Allows two routers to share one virtual gateway address so network stays alive if one router dies
- [ ] Name two FHRP protocols
  - HSRP (Cisco), VRRP (Open Standard)
- [ ] What is a Virtual IP (VIP)?
  - The address shared by FHRP routers. Also used by load balancers in front of server farms.
- [ ] In an FHRP setup, how long does failover take?
  - **Answer:** Within seconds. Hosts never know anything changed.

### Sub-interfaces (Router on a Stick)
- [ ] How does a router run multiple VLAN gateways on a single physical interface?
  - **Answer:** Sub-interfaces. Each sub-interface gets its own VLAN tag and IP address.
- [ ] Exam scenario: "Router with single Ethernet link to switch trunk port. How do multiple VLANs route through it?"
  - **Answer:** Sub-interfaces (Router on a Stick)

---

## 2.2 SWITCHING (30% of Domain 2)

### VLANs Fundamentals
- [ ] What is a VLAN?
  - Logical separation of traffic on same physical switch (like apartments in same building)
- [ ] Can traffic in VLAN 10 reach traffic in VLAN 20 automatically?
  - **Answer:** No. Requires a hallway = router or layer 3 switch
- [ ] What is a VLAN database?
  - Configuration list stored on switch that tracks which VLANs exist and their numbers
- [ ] What is an SVI (Switched Virtual Interface)?
  - Layer 3 interface that gives a VLAN its gateway address on a layer 3 switch

### Trunk Ports vs. Access Ports
- [ ] What does a trunk port carry?
  - **Answer:** Traffic for MULTIPLE VLANs over a single link
- [ ] What does an access port carry?
  - **Answer:** Traffic for ONE VLAN only
- [ ] Exam trap: Misconfig where port is access mode but user expects multiple VLANs. What's the symptom?
  - **Answer:** Some traffic works, other traffic drops
- [ ] Fix for above: What should the port be set to?
  - **Answer:** Trunk mode

### 802.1Q Tagging and Native VLAN
- [ ] What is 802.1Q?
  - Trunk tagging standard that inserts a 4-byte tag inside Ethernet frame (between source MAC and ether type)
- [ ] What does the tag tell the next switch?
  - Which VLAN the frame belongs to
- [ ] When is the tag removed?
  - When frame exits a trunk on its way to an access port
- [ ] What is the native VLAN?
  - **Answer:** The ONE VLAN whose traffic crosses trunk UNTAGGED
- [ ] What is the default native VLAN?
  - **Answer:** VLAN 1 (security trap!)
- [ ] ⚠️ Critical: What happens if both sides of trunk DON'T agree on native VLAN?
  - **Answer:** Traffic gets dropped or leaks into wrong VLAN
- [ ] What should you do with native VLAN?
  - **Answer:** Change it from default 1 and match it on BOTH SIDES of every trunk

### Voice VLAN
- [ ] What is a Voice VLAN?
  - Special VLAN for IP phones. Same port carries normal data on access VLAN + tagged voice traffic on voice VLAN.
- [ ] What does the phone get its own VLAN for?
  - **Answer:** Quality of Service (QoS) treatment. Different priority than data.

### Link Aggregation (LACP)
- [ ] What does link aggregation do?
  - Combines multiple physical links into one logical link (e.g., four 1GB cables → one 4GB logical link)
- [ ] What else does it provide?
  - Redundancy. If one cable fails, other three keep link alive.
- [ ] What is the standard for negotiating the bundle?
  - **Answer:** LACP (Link Aggregation Control Protocol)
- [ ] Exam scenario: "Combining cables for both speed AND resilience" → Answer?
  - **Answer:** Link aggregation

### Speed and Duplex Configuration
- [ ] What causes more Layer 2 outages than any other issue?
  - **Answer:** Speed and duplex mismatches
- [ ] What does autonegotiation require?
  - **Answer:** Both ends set to auto
- [ ] Exam trap: One end hardcoded to 100Mbps full duplex, other end auto. What happens?
  - **Answer:** Auto end detects 100Mbps but falls back to HALF duplex = duplex mismatch
- [ ] What are the symptoms of duplex mismatch?
  - Slow connection, late collisions, lots of CRC errors
- [ ] What's the fix?
  - **Answer:** Either both ends AUTO or both ends hardcoded to match

### Spanning Tree Protocol (STP)
- [ ] What problem does STP solve?
  - Prevents loops on Layer 2 networks. Without STP, broadcast frames circle forever and multiply.
- [ ] What are the five STP port states?
  - Disabled, Blocking, Listening, Learning, Forwarding
- [ ] ⚠️ Critical: What's the order of the four active states (excluding disabled)?
  - **Blocking → Listening → Learning → Forwarding**
  - **Mnemonic:** "Brock listens, learns, forwards"
- [ ] What does each state do?
  - **Blocking:** Port refuses to forward traffic because STP decided this path would cause loop
  - **Listening:** Port watching for BPDUs to figure out topology
  - **Learning:** Port building MAC address table
  - **Forwarding:** Port working normally
- [ ] What is the root bridge?
  - Switch STP elects to anchor the spanning tree
- [ ] How is root bridge elected?
  - **Answer:** Based on bridge ID (priority + MAC address). Lower bridge ID wins.
- [ ] What's the default priority?
  - **Answer:** 32,768
- [ ] In practice, which switch becomes root?
  - **Answer:** Switch with oldest MAC address (unless you manually set priority lower)
- [ ] How long does original STP (802.1D) take to converge?
  - **Answer:** 30-50 seconds (too slow for modern networks)
- [ ] What is RSTP (802.1w)?
  - Rapid Spanning Tree Protocol. Converges in under 6 seconds.
- [ ] What runs on almost every modern switch by default?
  - **Answer:** RSTP
- [ ] What is MSTP?
  - Multiple Spanning Tree Protocol. Lets multiple VLANs share single spanning tree instance. Scales better in large networks.
- [ ] Three-word summary: STP vs. RSTP vs. MSTP
  - **Answer:** STP is slow, RSTP is fast, MSTP scales

### MTU (Maximum Transmission Unit)
- [ ] What is MTU?
  - Largest frame size an interface will forward without fragmenting
- [ ] What's the default Ethernet MTU?
  - **Answer:** 1,500 bytes
- [ ] What are jumbo frames?
  - Frames larger than 1,500 bytes. Used in storage networks and high-throughput data centers.
- [ ] Why use jumbo frames?
  - Reduces per-frame processing overhead
- [ ] ⚠️ Exam trap: MTU mismatch. One end jumbo, other end 1,500. What happens?
  - **Answer:** Link silently drops oversized frames
- [ ] Fix for MTU mismatch:
  - **Answer:** Match MTU on both ends of link

---

## 2.3 WIRELESS (15% of Domain 2)

### Channels and Frequency Bands
- [ ] What is a wireless channel?
  - Slice of frequency that AP and clients use to talk
- [ ] What is channel width?
  - How wide that slice is
- [ ] Channel width tradeoff: wider channels carry more data but cause what?
  - **Answer:** More interference
- [ ] What's the standard channel width?
  - **Answer:** 20 MHz
- [ ] What are the wider channel widths?
  - 40 MHz, 80 MHz, 160 MHz (for 802.11n, AC, AX respectively)
- [ ] ⚠️ Critical: What are the three non-overlapping channels in 2.4 GHz band?
  - **Answer:** 1, 6, and 11 (ONLY THREE. Any other channel overlaps with at least one of these.)
- [ ] Exam trap: Three APs in building. What channels should they use?
  - **Answer:** 1, 6, and 11 (to avoid interference)
- [ ] What if you deploy AP on channel 4?
  - **Answer:** Interfering with both channel 1 AND channel 6
- [ ] What are the three frequency bands?
  - 2.4 GHz, 5 GHz, 6 GHz
- [ ] Describe each band:
  - **2.4 GHz:** Crowded (microwaves, baby monitors, Bluetooth)
  - **5 GHz:** More channels, less interference, shorter range (suburb)
  - **6 GHz:** Opened 2020 for Wi-Fi 6E, 14 non-overlapping 80MHz channels, cleanest band
- [ ] What is 802.11H?
  - Standard letting access points coordinate with radar and weather systems on 5 GHz band
- [ ] If certain channels unavailable in a country, what is it?
  - **Answer:** Regulatory restriction (not a fault)
- [ ] What is band steering?
  - Feature on dual-band and tri-band APs that nudges capable clients onto higher frequency to relieve 2.4 congestion

### SSID, BSSID, ESSID
- [ ] What is SSID?
  - Wireless network name (storefront sign on coffee shop)
- [ ] What is BSSID?
  - MAC address of single access point's radio
- [ ] What is ESSID?
  - Same logical network across multiple access points all advertising same SSID (for roaming)

### Wireless Network Types
- [ ] Name the four wireless network types
  - Infrastructure, Mesh, Ad-hoc, Point-to-point
- [ ] Infrastructure mode:
  - **Answer:** Standard model. Clients connect to APs, APs connect to wired backbone.
- [ ] Mesh mode:
  - **Answer:** APs themselves talk wirelessly to each other to extend coverage without running cables.
- [ ] Ad-hoc mode:
  - **Answer:** Temporary peer-to-peer link between two clients, no AP.
- [ ] Point-to-point mode:
  - **Answer:** Long-distance wireless link between two specific locations, often using directional antennas across miles.

### Wireless Security
- [ ] What has been the standard since 2004?
  - **Answer:** WPA2 (uses AES)
- [ ] What is the current standard?
  - **Answer:** WPA3 (mandatory for new Wi-Fi 6 and 6E certification)
- [ ] What does WPA3 use for encryption?
  - **Answer:** Simultaneous Authentication of Equals (SAE) - protects against offline password guessing
- [ ] ⚠️ Exam best practice: Current standard for new deployments?
  - **Answer:** WPA3
- [ ] What is a guest network?
  - Isolated SSID that gives visitors internet access without exposing internal network
- [ ] What are captive portals?
  - Splash pages that pop up before granting access (hotels, airports). Handle auth, ToS, sometimes payment.

### Authentication: PSK vs. Enterprise
- [ ] What is PSK (Pre-Shared Key)?
  - Password you share with everyone connecting to network
- [ ] PSK pros/cons?
  - **Pros:** Easy to deploy
  - **Cons:** Hard to revoke when someone leaves
- [ ] What is Enterprise mode?
  - Uses 802.1x, authenticates each user individually against RADIUS server
- [ ] Enterprise mode pros/cons?
  - **Pros:** Every user gets own credentials. Disable account = instant access revocation.
  - **Cons:** More complex to deploy
- [ ] When to use PSK vs. Enterprise?
  - **PSK:** Home and guest networks
  - **Enterprise:** Corporate networks

### Antennas
- [ ] Two main antenna types?
  - Omnidirectional, Directional
- [ ] Omnidirectional antenna:
  - Radiates in all horizontal directions (like light bulb). Covers circular area. Used in standard office APs.
- [ ] Directional antenna:
  - Focuses signal in one direction (like flashlight). Used for point-to-point links between buildings or narrow areas like hallways.

### Access Point Modes
- [ ] Autonomous AP mode:
  - Runs independently with full configuration on each one
- [ ] Lightweight AP mode:
  - Dumb radios controlled by central Wireless LAN Controller (WLC)
- [ ] What does WLC handle?
  - Configuration, security, roaming, channel management for ALL APs
- [ ] When does lightweight mode win?
  - Any enterprise deployment (configure once, not 50 times)

---

## 2.4 PHYSICAL INSTALLATION (15% of Domain 2)

### MDF and IDF
- [ ] What is MDF (Main Distribution Frame)?
  - Central wiring closet where building's network gear lives, including connection to outside world
- [ ] What is IDF (Intermediate Distribution Frame)?
  - Satellite wiring closet that aggregates cable runs from one section back to MDF
- [ ] Typical building layout:
  - One MDF in basement, one IDF per floor
- [ ] ⚠️ Exam trap: IDF connects to what?
  - **Answer:** MDF (not the other way around)

### Racks and U-Height
- [ ] What is a U (rack unit)?
  - **Answer:** 1U = 1.75 inches of vertical space
- [ ] Standard rack height?
  - **Answer:** 42U tall
- [ ] Equipment is labeled with what?
  - **Answer:** Its U-height (so you can plan rack layout)
- [ ] Examples:
  - 1U switch takes 1 slot, 2U server takes 2 slots
- [ ] What dimensions matter besides U-height?
  - **Answer:** Half-depth and full-depth (limited rear clearance in some racks)

### Airflow Direction
- [ ] What do "port-side exhaust" and "port-side intake" describe?
  - Direction air flows relative to network gear
- [ ] Hot aisle/cold aisle layout:
  - All cold air enters front of racks, all hot air exits rear
- [ ] What must match?
  - **Answer:** Switches and routers must match this airflow inside the rack
- [ ] How should gear be oriented?
  - Pull cold air from cold aisle, exhaust hot air into hot aisle
- [ ] Port-side intake means:
  - Air pulls in from side with cable ports (data center cold aisle)
- [ ] Port-side exhaust means:
  - Reverse (air pulls from opposite side)
- [ ] ⚠️ Exam trap: Mismatched airflow inside single rack causes what?
  - **Answer:** Switch overheats by pulling its own exhaust back in

### Patch Panels and Cabling
- [ ] What are patch panels?
  - Structured cabling termination points at each end of a run
- [ ] How does patch panel work?
  - Every cable from wall jack lands on panel in wiring closet. Short patch cable connects it to switch port.
- [ ] Benefit of patch panels?
  - Change patch cables (not infrastructure cables). Infrastructure cables installed once, stay for building's life.
- [ ] What do fiber distribution panels do?
  - Same job as patch panels but for fiber strands. Aggregate fibers from outside plant into central termination with LC or SC connectors.
- [ ] What is lockable cabling?
  - **Answer:** Locking patch cables or locking ports on gear. Prevents accidental or deliberate unplugging.
- [ ] When is lockable cabling used?
  - Data centers, high security, compliance environments

### Power Management
- [ ] What is UPS (Uninterruptible Power Supply)?
  - Battery backup that keeps gear alive through short power dips and gives admin time to shut down during longer outage
- [ ] What is PDU (Power Distribution Unit)?
  - Rack-mounted power strip that distributes power from UPS or wall circuit to all gear in rack
- [ ] Exam scenario: "Server stays up but loses connectivity during power blip." Diagnosis?
  - **Answer:** Network device on wall circuit, not UPS. Move network gear behind UPS.
- [ ] What is power load?
  - Total wattage of all gear in rack
- [ ] Power load constraint:
  - **Answer:** Must not exceed circuit's rating
- [ ] Why does voltage matter?
  - Most enterprise gear is dual voltage (110 and 220)
- [ ] Why run 220 in dense data centers?
  - **Answer:** Higher voltage = less current for same wattage = less heat and lower copper costs

### Environmental Controls
- [ ] Three environmental factors:
  - Humidity, Temperature, Fire Suppression
- [ ] Humidity risk below 30%:
  - **Answer:** Static electricity discharge damages components
- [ ] Humidity risk above 60%:
  - **Answer:** Condensation and corrosion
- [ ] Target humidity:
  - **Answer:** 40-60%
- [ ] Target temperature (at rack inlet):
  - **Answer:** 64-81°F
- [ ] What happens if hotter than target temp?
  - **Answer:** Gear starts to fail
- [ ] Modern data center fire suppression:
  - **Answer:** Clean agent (FM200 or inert gas) - NOT water sprinklers
- [ ] Why not water sprinklers?
  - **Answer:** Destroy electronic equipment
- [ ] How do clean agents work?
  - Displace oxygen or absorb heat without damaging gear

---

## 🎯 Final Verification

Before exam day, verify:

- [ ] **Routing:** Can recite decision order + identify when to use static vs. dynamic
- [ ] **Switching:** Know STP port state order + native VLAN implications + duplex mismatch symptoms
- [ ] **Wireless:** Remember 1-6-11 channels + WPA3 best practice + 802.1x enterprise mode
- [ ] **Physical:** Understand MDF/IDF roles + airflow direction + clean agent suppression

✅ **If you checked all boxes, you're ready for Domain 2!**
