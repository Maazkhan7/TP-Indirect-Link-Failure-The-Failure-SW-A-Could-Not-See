<div align="center">

# 🕵️ STP Indirect Link Failure — The Failure SW-A Could Not See

### Cisco Packet Tracer · Switching Series · Max Age Timer, Silent Failures and STP Reconvergence

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Protocol](https://img.shields.io/badge/Protocol-STP%20(802.1D)-orange?style=for-the-badge)
![Layer](https://img.shields.io/badge/OSI-Layer%202%20Switching-blueviolet?style=for-the-badge)
![Failure](https://img.shields.io/badge/Failure%20Type-Indirect-critical?style=for-the-badge)
![MaxAge](https://img.shields.io/badge/Max%20Age-20%20sec-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Lab-Completed%20%E2%9C%85-brightgreen?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA%20%2F%20CCNP%20SWITCH-darkred?style=for-the-badge)

**In the previous lab the failed link was attached to SW-A, so SW-A knew instantly.**
This time the failed link is between **SW-B and SW-C**. SW-A has no link-down message and must find out through STP timers.

</div>

---

## 📑 Table of Contents

1. [Lab Objective](#-lab-objective)
2. [Direct vs Indirect Failure](#-direct-vs-indirect-failure)
3. [Topology](#-topology)
4. [Verification Stage by Stage](#-verification-stage-by-stage)
5. [Timeline](#-timeline)
6. [Why the Delay Happens](#-why-the-delay-happens)
7. [Lab Comparison](#-lab-comparison)
8. [How Real Networks Fix This](#-how-real-networks-fix-this)
9. [Commands Reference](#-commands-reference)
10. [Key Takeaways](#-key-takeaways)
11. [Next Labs](#-next-labs)
12. [Author](#-author)

---

## 🎯 Lab Objective

| # | Question | Evidence |
|---|----------|----------|
| 1 | What does SW-A look like in normal operation? | MAC table + `show spanning-tree` baseline |
| 2 | What does SW-A see when a link it is **not** connected to fails? | `show spanning-tree` right after the failure |
| 3 | How does SW-A react after the timer expires? | Port role change on Fa0/2 |
| 4 | What happens when the failed link comes back? | Fa0/2 returns to blocking, restored link waits to forward |

---

## 🔀 Direct vs Indirect Failure

| | **Direct failure** (previous lab) | **Indirect failure** (this lab) |
|---|---|---|
| Failed link | SW-A Fa0/1 (attached to SW-A) | **SW-B ↔ SW-C** (not attached to SW-A) |
| Does SW-A get a `%LINK-3-UPDOWN` message? | ✅ Yes, immediately | ❌ **No** |
| How is it detected? | Interface goes down | Missing or changed **BPDUs** on a port |
| Detection delay | None | **Max Age = 20 sec** |
| Then | Listening 15 s + Learning 15 s | Listening 15 s + Learning 15 s |
| Total (expected) | ≈ 30 sec | ≈ **50 sec** (20 + 15 + 15) |

---

## 🗺️ Topology

```text
                         ┌──────────────┐
                         │     PC0      │
                         │ 192.168.1.2  │
                         └──────┬───────┘
                                │ Fa0/24
                         ┌──────┴───────┐
                         │    SW-A      │  ← all outputs captured here
                         └──┬────────┬──┘
                       Fa0/2│        │Fa0/1
              (🟠 Alternate)│        │(🟢 Root port)
                            │        │
                       Fa0/2│        │Fa0/1
                    ┌───────┴──┐  ┌──┴───────┐
 PC1 ──── Fa0/24 ───┤  SW-B    │  │   SW-C   ├─── PC2
 192.168.1.1        │          ├──┤  (root)  │    192.168.1.3
                    └──────────┘  └──────────┘
                      Fa0/3 ═══✖═══ Fa0/3
                      ⬆️ THIS link is taken down
```

> 📸 `![Topology](images/01-indirect-link-down-topology.png)`

> 💬 **Annotation in the lab:** *"The indirect link is down, the updates are not exchanged with each other, and for this time the network is down. After 20 seconds the network is up."*

---

## 🔍 Verification Stage by Stage

### ✅ Stage 1 — Baseline: SW-A MAC Address Table

```text
SW-A# show mac-address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0060.700a.ae01    DYNAMIC     Fa0/1
   1    0090.2b89.baeb    DYNAMIC     Fa0/24
   1    00d0.ffc9.378a    DYNAMIC     Fa0/1
   1    00e0.f719.b576    DYNAMIC     Fa0/1
```

| Observation | Meaning |
|-------------|---------|
| PC0 (`0090.2b89.baeb`) on **Fa0/24** | The local access port |
| PC1 and PC2 MACs on **Fa0/1** | Everything remote is reached through Fa0/1 toward SW-C |
| Nothing on Fa0/2 | The blocked port is not used |

> 💬 **Annotation in the lab:** *"All exchange just in this port."*

> 📸 `![Stage 1](images/02-baseline-mac-table.png)`

---

### ✅ Stage 2 — Baseline: SW-A STP State

```text
SW-A# show spanning-tree
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0090.2B88.C4B7
             Cost        19
             Port        1 (FastEthernet0/1)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     00E0.F777.9232

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------
Fa0/1            Root FWD 19        128.1    P2p      <-- ✅ root port
Fa0/24           Desg FWD 19        128.24   P2p
Fa0/2            Altn BLK 19        128.2    P2p      <-- 🔴 alternate (blocked)
```

> 💬 **Annotation in the lab:** *"This link is root."* then *"Now I take down the SW-B and SW-C link."*

> 📸 `![Stage 2](images/03-baseline-spanning-tree.png)`

---

### ✅ Stage 3 — The Failure: SW-B ↔ SW-C Goes Down (Time `00:05:45`)

```text
SW-A# show spanning-tree
  Root ID    Priority    32769
             Address     0090.2B88.C4B7
             Cost        19
             Port        1 (FastEthernet0/1)

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------
Fa0/1            Root FWD 19        128.1    P2p
Fa0/24           Desg FWD 19        128.24   P2p
Fa0/2            Altn BLK 19        128.2    P2p      <-- ⚠️ unchanged
```

**🔎 Analysis**

- ⚠️ **Nothing changes on SW-A.** No log message, same roles, same states.
- SW-A has **no way to see** a failure between two other switches. It can only notice through BPDUs.
- Its blocked port Fa0/2 listens for BPDUs from SW-B. Until those stop or change, STP keeps the old picture.
- The topology screenshot shows the SW-B ↔ SW-C link removed.

> 💬 **Annotation in the lab:** *"For 20 sec no update with this link. After 20 sec this link goes down."*

> 📸 `![Stage 3](images/04-indirect-failure-no-change.png)`

---

### ✅ Stage 4 — STP Reconverges (Time `00:07:59`)

```text
SW-A# show spanning-tree
  Root ID    Priority    32769
             Address     0090.2B88.C4B7
             Cost        19
             Port        1 (FastEthernet0/1)

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------
Fa0/1            Root FWD 19        128.1    P2p
Fa0/24           Desg FWD 19        128.24   P2p
Fa0/2            Desg FWD 19        128.2    P2p      <-- 🟢 now DESIGNATED + FORWARDING
```

**🔎 Analysis**

| Port | Before | After | Meaning |
|------|:------:|:-----:|---------|
| **Fa0/1** | Root / FWD | Root / FWD | SW-A's best path to the root did **not** change |
| **Fa0/24** | Desg / FWD | Desg / FWD | Access port unchanged |
| **Fa0/2** | **Altn / BLK** | **Desg / FWD** | The blocked port now forwards, giving SW-B a path through SW-A |

- SW-B lost its direct link to SW-C, so its only way to the root is **through SW-A**. SW-A's Fa0/2 is now the forwarding link toward SW-B.
- The new path for SW-B is SW-B → SW-A → SW-C.

> ℹ️ This conclusion is drawn from SW-A's output. Run `show spanning-tree` on SW-B to confirm that **its** Fa0/2 became its root port.

> 📸 `![Stage 4](images/05-reconverged.png)`

---

### ✅ Stage 5 — Failed Link Restored (Time `00:08:53`)

```text
SW-A# show spanning-tree
Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------
Fa0/1            Root FWD 19        128.1    P2p
Fa0/24           Desg FWD 19        128.24   P2p
Fa0/2            Altn BLK 19        128.2    P2p      <-- 🔴 back to blocking immediately
```

**🔎 Analysis**

- SW-A's Fa0/2 goes **back to Alternate / Blocking** as soon as the better path returns.
- The restored SW-B ↔ SW-C link shows **orange** indicators on both ends in Packet Tracer: it is not forwarding yet and must pass through Listening and Learning.

> 💬 **Annotation in the lab:** *"I just brought this link up, this link suddenly is down."* then *"Now for new updates this link will wait for 30 sec."*

> 📸 `![Stage 5](images/06-link-restored-waiting.png)`

---

### ✅ Stage 6 — Fully Recovered (Time `00:12:16`)

```text
SW-A# show spanning-tree
Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------
Fa0/1            Root FWD 19        128.1    P2p
Fa0/24           Desg FWD 19        128.24   P2p
Fa0/2            Altn BLK 19        128.2    P2p
```

✅ Network is back to the **original loop-free topology**: SW-B ↔ SW-C is green (forwarding) again and SW-A Fa0/2 is the blocked backup.

> 💬 **Annotation in the lab:** *"Now you can see this port is up after 30 sec."*

> 📸 `![Stage 6](images/07-fully-recovered.png)`

---

## 📊 Timeline

```text
 EVENT 1: SW-B ↔ SW-C FAILS                      EVENT 2: LINK RESTORED
 ──────────────────────────                      ──────────────────────
 SW-A Fa0/2 : BLK ... (no BPDU update)           SW-A Fa0/2 : FWD ─▶ BLK (immediately)
                  └─ Max Age 20 s ─┘             SW-B/SW-C link : LIS ─▶ LRN ─▶ FWD
                                 ─▶ LIS ─▶ LRN ─▶ FWD                  15s    15s
                                     15s    15s                   └──── ≈ 30 sec ────┘
              └────────── ≈ 50 sec ──────────┘
```

| Event | What must happen | Expected time |
|-------|------------------|:-------------:|
| Indirect link fails | Max Age expires → Listening → Learning → Forwarding | ≈ **50 sec** |
| Link restored | Restored link: Listening → Learning → Forwarding | ≈ **30 sec** |

> ⏱️ The times above come from the STP timers shown in the output (Max Age 20 s, Forward Delay 15 s). For measured values, run a continuous ping (`ping -t`) from PC1 while you break the link.

---

## 🧠 Why the Delay Happens

1. 📡 Switches exchange **BPDUs** every Hello Time (2 sec).
2. 🔗 A **direct** failure is seen at once because the interface goes down.
3. 🤫 An **indirect** failure produces no link-down event on the other switches. They only know something is wrong when BPDUs **stop arriving** and the stored information is not refreshed.
4. ⏲️ A switch keeps the last BPDU information for **Max Age = 20 seconds** before it declares it stale.
5. 🚦 Only then does the port move through **Listening (15 s) → Learning (15 s) → Forwarding**.

**That is why an indirect failure is slower than a direct one.**

---

## ⚖️ Lab Comparison

| | Lab: Direct link down | Lab: **Indirect link down** |
|---|:---:|:---:|
| Failed link | SW-A Fa0/1 | SW-B ↔ SW-C |
| Link-down message on SW-A | ✅ | ❌ |
| SW-A root port changes | ✅ Fa0/1 → Fa0/2 | ❌ stays Fa0/1 |
| SW-A Fa0/2 | Alternate → Root | Alternate → **Designated** |
| Root path cost on SW-A | 19 → 38 | **stays 19** |
| Detection delay | none | **20 sec (Max Age)** |
| Expected total outage | ≈ 30 sec | ≈ **50 sec** |

---

## 🛠️ How Real Networks Fix This

| Feature | What it improves |
|---------|------------------|
| **Rapid PVST+ (802.1w)** | Converges in about 1 to 2 seconds, works with a proposal/agreement process |
| **BackboneFast** | Cisco feature that shortens the Max Age wait on **indirect** failures |
| **UplinkFast** | Speeds up failover on access-layer uplinks |
| **PortFast** | Access ports forward immediately (end devices only) |
| **EtherChannel** | Link failure is absorbed inside the bundle, STP does not reconverge |
| **Fixed root bridge priority** | Predictable topology and predictable failover |

---

## 🛠️ Commands Reference

```bash
! ---- Observe ----
show spanning-tree
show spanning-tree vlan 1
show spanning-tree interface fastEthernet 0/2
show mac-address-table

! ---- Break / restore the SW-B <-> SW-C link ----
SW-B(config)# interface fastEthernet 0/3
SW-B(config-if)# shutdown
SW-B(config-if)# no shutdown

! ---- Measure the outage ----
C:\> ping -t 192.168.1.2
```

---

## 🎓 Key Takeaways

1. 🤫 **An indirect failure is silent.** SW-A had no log message and its STP table did not change at first.
2. ⏲️ **Max Age (20 s)** is the extra delay that makes indirect failures slower than direct ones.
3. 🔄 After the timer, the blocked port **Fa0/2 became Designated/Forwarding** so SW-B could reach the root through SW-A.
4. ⚖️ SW-A's **root port and root cost did not change** (Fa0/1, cost 19). Only the blocked port's role changed.
5. 🔙 When the link returned, Fa0/2 went **back to blocking** and the restored link waited about **30 sec** to forward.
6. 📉 Classic STP is slow both ways: roughly **30 sec** for a direct failure and **50 sec** for an indirect one.
7. 🚀 Production networks use **Rapid PVST+**, **BackboneFast** and **EtherChannel** to avoid this.

---

## 🚀 Next Labs

- [ ] Measure the real outage with a continuous ping
- [ ] Capture `show spanning-tree` on SW-B and SW-C during the failure
- [ ] Hard-set the **root bridge** with priority
- [ ] Switch to **Rapid-PVST+** and repeat both failure tests
- [ ] **PortFast** and **BPDU Guard**

---

## 👨‍💻 Author

<div align="center">

**Maaz Khan**
CCNA-Certified Network and NOC Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-maazkhanms-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maazkhanms)
[![GitHub](https://img.shields.io/badge/GitHub-maazkhanms-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/maazkhanms)

⭐ If this lab helped you, give the repo a star!

`#CCNA` `#CCNP` `#STP` `#SpanningTree` `#MaxAge` `#Convergence` `#Switching` `#CiscoPacketTracer`

</div>
