# Week 8.2 - Network Security Solutions Part 2 (ජාල ආරක්ෂණ විසඳුම් - කොටස 2)

> **ITE3143 – Information Security** | Lecture 8: Network Security Solutions **Part 2** | **Dr. Sunimal Rathnayake** | 21 slides

---

## 🎨 Color Coding (ඔබේ Lecture එකේ භාවිත වූ නිර්තර කරන ආකාරය)

| ඉරිතාරය | අර්ථය | මේ Notes එකේ |
|---|---|---|
| 🔴 **RED** | ඉතා වැදගත් කරුණු | 🔴 must-memorize |
| 🔵 **BLUE** | highlight කළ යුතු, එච්චම නොවේ | 🔵 අවශ්‍ය |
| 🟢 **GREEN** | terminology (terms) | 🟢 ඔබට කියන්න **ඕන** |
| 🟣 **PURPLE** | off-topic, නමුත් අවශ්‍ය | 🟣 real-world අතිරේක |

---

## 📋 Today's Lecture — Part 2 of 2 (අද Lecture එකේ Plan)

> 🟣 *"Recap: Part 1 — firewalls, VPNs, encryption, and access."*
> 🟣 *"This lecture covers the **right of the stack**"*

| # | 🟢 කොටස | 🔴 අන්තර්ගතය |
|---|---|---|
| 1 | 🚫 **Why prevention isn't enough** | breaches happen, dwell time, visibility |
| 2 | 👁️🛡️ **Detection** | **IDS/IPS, honeypots, detection methods** |
| 3 | 📊 **Monitoring** | **SIEM, the SOC, and incident response** |
| 4 | 💻📧🌐 **Endpoint & content** | **EDR, email, and web security** |
| 5 | 🛡️ **Modern model** | **zero trust architecture** |
| 6 | 🎯 **Wrap-up** | bringing the whole stack together |

```
   🧭 WEEK 8 = 2 PARTS — ඔබට full picture එක ලැබේවා!
   ═══════════════════════════════════════════════════════════════════

   📅 Part 1 (W8.1) — PREVENTION! 🛡️🚧
      🔥 Perimeter | 🔐 Encryption | 🏗️ Segmentation | 🚪 Access
      = "attacks නවත්වන්න attempt කරනවා!"
│
│   📅 Part 2 (W8.2) — DETECTION & RESPONSE! 👁️🚨  ← මේක දැන්!
      👁️ IDS/IPS | 🍯 Honeypots | 📊 SIEM | 🏢 SOC | 💻 EDR
      | 📧 Email | 🌐 WAF | 🛡️ Zero Trust
      = "attacks ගැනගෙන දැනගන්නම + respond කරනවා!"
│
│   🏰 Together = ONE CONTINUOUS LAYERED DEFENCE! ✅
   ═══════════════════════════════════════════════════════════════════
```

---

# Part 1: 🚫 Why Prevention Isn't Enough

> ### 🔴 **"Breaches happen: no control is perfect — assume some attacks get through."**
> ### 🔴 **"Dwell time: attackers often lurk for weeks before they act."**
> ### 🔴 **"Visibility: you cannot defend what you cannot see."**
> ### 🔴 **"Detect + respond: the essential second half of defence in depth."**

```
   🚫 WHY PREVENTION ISN'T ENOUGH!
   ═══════════════════════════════════════════════════════════════════

   🔴 "NO CONTROL IS PERFECT — ASSUME SOME ATTACKS GET THROUGH!"
│
│   😰 "ඔබට firewall 500ක් තියෙනවා, MFA දාලා, encrypt කරලා...
│       ඒත් BREACHES HAPPEN! 😱 (0-days, mistakes, humans!)"
│
│   ═══════════════════════════════════════════════════════════════════
> ```

## 1.1 🔴 Detect Fast

> ### 🔴 **"Detect fast: the sooner you spot an intrusion, the less the damage."**

```
   🔴 "THE SOONER YOU SPOT AN INTRUSION, THE LESS THE DAMAGE!"
   ═══════════════════════════════════════════════════════════════════

   ⏱️ SAME ATTACK — DIFFERENT DETECTION TIME = DIFFERENT DAMAGE!
│
│   🕐 Detected in HOURS:
   ┌──────────────────────────────────────────────────────┐
   │ 😈 Attacker → 💀 breach → 🔍 detected (hours)         │
   │ Damage: ▓▓▓░░░░░░░░░░░ 30%  🟡 manageable!            │
   │ Cost: cleanup + a few records lost                    │
   └──────────────────────────────────────────────────────┘
│
│   🕐 Detected in MONTHS:
   ┌──────────────────────────────────────────────────────┐
   │ 😈 Attacker → 💀 breach → ⏳ ... ⏳ ... ⏳           │
   │    → 📤 exfiltrating → 🔍 detected (months!)         │
   │ Damage: ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 100% 💀 CATASTROPHIC!     │
   │ Cost: millions, regulatory fines, reputation gone     │
   └──────────────────────────────────────────────────────┘
│
│   📊 FORMULA:  Damage ∝ (Dwell time)!
│                ⏱️ කෙටි = 🟢 අඩු damage
│                ⏱️ දිග = 🔴 වැඩි damage
│   ═══════════════════════════════════════════════════════════════════
> ```

## 1.2 🔴 Dwell Time — ඉතාමත් important!

> ### 🔴 **"Dwell time: attackers often lurk for weeks before they act."**

```
   🔴 "DWELL TIME — ATTACKERS LURK FOR WEEKS!"
   ═══════════════════════════════════════════════════════════════════

   🕐 Dwell time = attack එක ආවට පස්සේ, ඔබට DETECT වෙනකම් ගත වෙන කාලය!
│
│   😈 Attacker's hidden agenda (inside your network!):
│
│   📅 Day 1     — 🎯 Initial access (phishing, exploit)
│   📅 Day 1-7   — 🔍 Recon (learn the network, find data)
│   📅 Day 7-20  — 🕵️ Lateral movement (spread to more systems)
│   📅 Day 20-30 — 💤 LURKING (sit still, avoid detection!)
│   📅 Day 30+   — 💀 ACT! (ransomware, exfiltration, sabotage)
│
│   ⏱️ "WEeks = 3-4 weeks or even MONTHS!" 😱
│
│   🟣 REAL STATISTICS (2024-ish reports, 🟣 off-topic but useful!):
│   ┌──────────────────────────────────────────────────────┐
│   │ 📊 Mean time to identify breach: ~200+ days! 😱     │
│   │ 📊 Attacker dwell time: often 4+ weeks               │
│   │ 🏢 Target: UNDER 24 HOURS (MTTD) = mature security   │
│   └──────────────────────────────────────────────────────┘
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **📊 Why dwell time is so long (real reasons!):**
> ```
│
│    🧠 ① 🔇 LOG NOISE — millions of events/day, humans can't find it
│    🧠 ② 🌐 BLIND SPOTS — encrypted traffic, cloud, IoT, BYOD
│    🧠 ③ 🏢 NO CENTRAL LOGS — logs scattered, no correlation (SIEM solves!)
│    🧠 ④ 😴 ALERT FATIGUE — too many false positives → analyst ignores
│    🧠 ⑤ 🕵️ STEALTHY TACTICS — living off the land, valid credentials
│
│    💡 "මේ අවදානතවලට උත්තර = SIEM + EDR + SOC (Parts 3, 4, 6!) ✅"
│    ═══════════════════════════════════════════════════════════════════
> ```

## 1.3 🔴 Visibility

> ### 🔴 **"Visibility: you cannot defend what you cannot see."**

```
   🔴 "YOU CANNOT DEFEND WHAT YOU CANNOT SEE!"
   ═══════════════════════════════════════════════════════════════════

   👁️ VISIBILITY — ඔබට පේන ද?
│
│   ❌ BLIND ORGANISATION (😱 dangerous!):
│   ┌──────────────────────────────────────────────────────┐
│   │ 📁 Cloud SaaS (Gmail, Drive)   → ❓ no logs!         │
│   │ 📱 BYOD phones                → ❓ no visibility!    │
│   │ ☁️ AWS/Azure workloads        → ❓ no visibility!    │
│   │ 📶 Guest WiFi users           → ❓ no visibility!    │
│   │ 🔐 Encrypted HTTPS traffic     → ❓ opaque!          │
│   │ 🏠 Remote workers (home net)   → ❓ no visibility!    │
│   │                                                      │
│   │ 😱 Attacker moves in HERE and you're BLIND!         │
│   └──────────────────────────────────────────────────────┘
│
│   ✅ VISIBLE ORGANISATION (🛡️ ready!):
│   ┌──────────────────────────────────────────────────────┐
│   │ 📊 All logs → 📊 SIEM (central!)                     │
│   │ 💻 All endpoints → 💻 EDR (telemetry!)               │
│   │ 👁️ Network → 👁️ IDS/IPS (traffic!)                  │
│   │ 🏢 People → 🏢 SOC (humans watching!)                │
│   │                                                      │
│   │ 🛡️ "Attack එකක් ආවොත් MINUTES ඇතුළක ATTACKER ටම     │
│   │    අඩුකම තියෙනවා!" ✅                               │
│   └──────────────────────────────────────────────────────┘
│   ═══════════════════════════════════════════════════════════════════
> ```

## 1.4 🔴 The Second Half of Defence in Depth

> ### 🔴 **"Detect + respond: the essential second half of defence in depth."**

```
   🏰 DEFENCE IN DEPTH — BOTH HALVES NEEDED! 🏰
   ═══════════════════════════════════════════════════════════════════

   🏰 THE 5-LAYER STACK (from W8.1!):
   ┌──────────────────────────────────────────────────────┐
   │                    👁️ DETECTION LAYER                │
   │                    ├─ IDS·IPS / SIEM                │
   │                    │  ← 📅 PART 2 = THIS LAYER!     │
   │   ┌──────────────────────────────────────────────┐   │
   │   │              🚪 NETWORK LAYER                 │   │
   │   │              ├─ segment / NAC                 │   │
   │   │  ┌───────────────────────────────────────┐   │   │
   │   │  │         💻 ENDPOINT LAYER             │   │   │
   │   │  │         ├─ antivirus / EDR     ←W8.2!  │   │   │
   │   │  │  ┌────────────────────────────┐      │   │   │
   │   │  │  │     🔐 DATA LAYER          │      │   │   │
   │   │  │  │     ├─ encryption         │      │   │   │
   │   │  │  │  ┌─────────────────┐      │      │   │   │
   │   │  │  │  │ 🧱 PERIMETER     │      │      │   │   │
   │   │  │  │  │ ├─ firewall / VPN│      │      │   │   │
   │   │  │  │  └─────────────────┘      │      │   │   │
   │   │  │  │   📅 PART 1 = ALL THIS   │      │   │   │
   │   │  │  └────────────────────────────┘      │   │   │
   │   │  └───────────────────────────────────────┘   │   │
   │   └──────────────────────────────────────────────┘   │
   └──────────────────────────────────────────────────────┘

   🔴 "DETECT + RESPOND = THE ESSENTIAL SECOND HALF!" 🔴
│
│   🧒 Analogy: "Bank එකකින්!
│      🧱 ගල් බිත්තිය = perimeter (prevention!)
│      🚨 CCTV + guards = detection + response!
│      💡 'ගල් බිත්තියක් තියෙනවා නම් CCTV ඕන නැත!' කියන්න එපා —
│         ඒක බොරු යන්න පුළුවන්!" 😱
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🔴 *"**Breaches happen**: no control is perfect — **assume some attacks get through**."*
> 🔴 *"**Detect fast**: the **sooner you spot** an intrusion, the **less the damage**."*
> 🔴 *"**Dwell time**: attackers often **lurk for weeks** before they act."*
> 🔴 *"**Visibility**: you **cannot defend what you cannot see**."*
> 🔴 *"**Detect + respond**: the **essential second half** of defence in depth."*

---

# Part 2: 👁️🛡️ IDS vs. IPS

> ### 🔴 **"An IDS watches a COPY of traffic and ALERTS; an IPS sits IN-LINE and BLOCKS."**
> ### 🔴 **"IDS = passive, out-of-band, CANNOT block."**
> ### 🔴 **"IPS = inline, in the path, DROPs attacks."**
> ### 🔴 **"IDS detects and alerts; IPS detects and STOPS — at the cost of sitting in the traffic path."**

```
   👁️🛡️ IDS vs IPS — ඔබට exam ටම favourite! 🎯
   ═══════════════════════════════════════════════════════════════════

   👁️ IDS  = passive    → 🔔 ALERT / LOG (cannot block!)
   🛡️ IPS  = inline     → 🛑 FORWARD / DROP (blocks!)
   ═══════════════════════════════════════════════════════════════════

   🔴 "An IDS WATCHES A COPY of TRAFFIC and ALERTS;
       an IPS SITS IN-LINE and BLOCKS!"
   ═══════════════════════════════════════════════════════════════════
> ```

## 2.1 📊 The Comparison — EXACT from slide 4

| 🟢 Aspect | 👁️ **IDS** | 🛡️ **IPS** |
|---|---|---|
| **Deployment** | 🔴 **passive**, **out-of-band** | 🔴 **inline**, **in the path** |
| **Sees** | 👀 a **COPY** of traffic | 🚦 the **actual** passing traffic |
| **Action** | 🔔 **Alert / log** | 🛑 **Forward / DROP** |
| **Blocks?** | ❌ **cannot block** | ✅ **blocks attacks** |
| **Effect on traffic** | ✅ none (mirror port) | 🟡 latency risk (bottleneck!) |
| **Failure impact** | 🟢 low (blind, not down) | 🔴 **HIGH** (traffic stops if it dies!) |

> 🔴 *"**IDS**: passive, traffic IDS **sensor**, **Alert / log**, **out-of-band**; **cannot block**."*
> 🔴 *"**IPS**: inline, traffic IPS **inline**, **Forward / DROP** in the path; **blocks attacks**."*
> 🔴 *"**IDS detects and alerts; IPS detects and STOPS** — at the cost of **sitting in the traffic path**."*

## 2.2 🖼️ Deployment Diagrams

```
   👁️ IDS — OUT-OF-BAND (passive!)
   ═══════════════════════════════════════════════════════════════════

      👤 Users ──▶ 🔀 Switch ──▶ 🌐 Internet
                   │
                   └─▶ 🪞 MIRROR PORT (copy!)
                          │
                          ▼
                      👁️ IDS SENSOR
                      📊 "Alert! 🚨"
                      📝 log only — CANNOT block! ❌

   ✅ No latency, no bottleneck
   😱 But attack PASSES THROUGH! (only notified)
   ═══════════════════════════════════════════════════════════════════


   🛡️ IPS — INLINE (active!)
   ═══════════════════════════════════════════════════════════════════

      👤 Users ──▶ 🛡️ IPS ──▶ 🌐 Internet
                   │      │
                   │  🔍 inspect EVERY packet
                   │  🛑 malicious? DROP!
                   ▼
              ✅ clean traffic passes

   ✅ Blocks attacks in real-time!
   😱 Risk: IPS failure = network DOWN! (single point of failure!)
   😱 Risk: adds LATENCY (inline processing)
   ═══════════════════════════════════════════════════════════════════
```

> 🟣 **📋 Deployment modes (ඔබට ඕන!):**
> | 🟢 Mode | 🟢 How | 🟢 Use | 🟢 Risk |
> |---|---|---|---|
> | 👁️ **IDS — SPAN/mirror** | 🔀 switch copies traffic | 🟢 general monitoring | 🟢 **no** impact |
> | 👁️ **IDS — TAP** | 🔌 network tap (line-rate copy) | 🟢 full visibility | 🟢 **no** impact |
> | 🛡️ **IPS — inline** | 🔀 sits in the path | 🟢 critical perimeters | 🔴 **latency/failure** |
> | 🛡️ **IPS — virtual** | 💻 inside firewall/NGFW | 🟢 common now! | 🟢 lower risk |
>
> 💡 **Modern practice:** most orgs run **IDS everywhere (cheap visibility)** + **IPS only at the critical edge** or **virtually inside NGFW** (avoiding hardware SPOF).

## 2.3 🧠 Why Both?

```
   🧠 WHY NEED BOTH IDS AND IPS?
   ═══════════════════════════════════════════════════════════════════

   🛡️ IPS alone: ❌
   ├── 😱 Inline = single point of failure!
   ├── 😱 False positive = blocks LEGITIMATE traffic! 💀
   │      (one wrong rule → company can't work!)
   └── 😱 Sophisticated/zero-day attacks slip past anyway
│
│   👁️ IDS alone: ❌
   ├── 😱 Only alerts — humans must ACT (slow!)
   │      (alert at 3AM → analyst sleeps → 6 hours lost!)
   └── 😱 Doesn't stop anything
│
│   ✅ BOTH TOGETHER (defence in depth!):
   ┌──────────────────────────────────────────────────────┐
   │ 🛡️ IPS → blocks the KNOWN/OBVIOUS attacks (fast)     │
   │ 👁️ IDS → alerts on the SUBTLE/UNKNOWN ones          │
   │ 🏢 SOC analyst → investigates IDS alerts            │
   │ 📊 SIEM → correlates both for context                │
   │                                                      │
   │ 💡 "IPS = first responder, IDS = detective!" 🔍       │
   └──────────────────────────────────────────────────────┘
   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🔗 W5 + W7 connections:**
> ```
│
│    📅 Week 5: 👁️ IDS/IPS ඉගෙනගත්තා (NIDS/HIDS, signature/anomaly/heuristic!)
│    📅 Week 7: 😈 attacks (port scan, MitM, DoS) — ඒවා detect කරන්න IDS!
│    📅 Week 8.1: 🛡️ NGFW (built-in IPS!) — එකම device එකේ!
│    📅 Week 8.2 (now): 👁️ IDS vs IPS distinction CLEARLY! ✅
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 3: 🔍 Detection Methods — 3 Ways

> ### 🟢 **"Signature: matches known attacks."**
> ### 🟢 **"Anomaly: flags unusual behaviour."**
> ### 🟢 **"Behaviour: learns normal, spots deviations."**

```
   🔍 DETECTION METHODS — 3 APPROACHES! 🔍
   ═══════════════════════════════════════════════════════════════════

   1️⃣  Signature  — "matches KNOWN attacks"        🎯 KNOWN
   2️⃣  Anomaly    — "flags UNUSUAL behaviour"        📊 ODD
   3️⃣  Behaviour  — "learns NORMAL, spots DEVIATIONS" 🧠 LEARN
   ═══════════════════════════════════════════════════════════════════
```

## 3.1 1️⃣ Signature-Based

> ### 🟢 **"Signature: matches known attacks."**

```
   🎯 SIGNATURE-BASED DETECTION — "දන්නා attack එකක්!"
   ═══════════════════════════════════════════════════════════════════

   🟢 "MATCHES KNOWN ATTACKS!"
│
│   🎯 = "fingerprint" / "ඇඟිතුරු" — attack එකේ exact pattern!
│
│   📋 HOW:
│   ┌──────────────────────────────────────────────────────┐
│   │ 📝 Signature DB:                                    │
│   │ ├── 🔍 "GET /cgi-bin/../../etc/passwd" → CVE-2021 │
│   │ ├── 🦠 EICAR test string → malware!                  │
│   │ ├── 💥 "SYN flood pattern" → DoS                    │
│   │ └── 🔑 "0000:0000:FFFF:0000" → unusual IPv6 scan     │
│   └──────────────────────────────────────────────────────┘
│         │
│         ▼
│   📦 Traffic/event ──▶ 🔍 MATCH against DB? ──▶ 🚨 ALERT!
│                          NO match → pass (no alert)
│
│   ✅ WINS: 🟢 accurate (low false positives!), 🔍 explains WHAT attack
│   ❌ LIMITS:
│   ├── 🔴 Can't find UNKNOWN (zero-day) attacks! 😱
│   ├── 🔴 Need SIGNATURE UPDATES constantly!
│   └── 🔴 🐛 Polymorphic malware = different each time!
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧠 W5 connection:** Week 5 එකේ signature-based IDS ඉගෙනගත්තා! මේක same — exact match! 🟣 Bonus: **Snort/Suricata** rules are signatures!
> ```
│
│    🧬 POLYMORPHIC malware (W6 connection!):
│    ═══════════════════════════════════════════════════════════════════
│    🦠 Same malware, but the BYTES change each time!
│
│    Variant 1: 89 50 4E 47 ... (signature matches!)
│    Variant 2: A3 F1 22 90 ... (signature MISSES! 😱)
│
│    💡 "Signature එකක් match කරන්න බැරි එක → ඒක ගොනවන්න බැරියි!"
│    ═══════════════════════════════════════════════════════════════════
> ```

## 3.2 2️⃣ Anomaly-Based

> ### 🟢 **"Anomaly: flags unusual behaviour."**

```
   📊 ANOMALY-BASED DETECTION — "ODD behaviour!"
   ═══════════════════════════════════════════════════════════════════

   🟢 "FLAGS UNUSUAL BEHAVIOUR!"
│
│   📊 = "NORMAL ට වඩා ODD දේ!"
│
│   📈 BASELINE: ඔබ normal traffic pattern එක ඉගෙනගන්නවා
│
│   ┌──────────────────────────────────────────────────────┐
│   │ 📈 NORMAL traffic (learned baseline)                 │
│   │    ▁▂▃▅▆▅▃▂▁▂▃▄▅▆▅▄▃▂▁▂▃▄▅▆  ← normal pattern      │
│   │                                                       │
│   │ 🚨 ANOMALY detected!                                 │
│   │    ▁▂▃▅█▇███▇▅▃▂▁▂▃▄▅▆  ← SPIKE! off baseline!     │
│   │       ↑                                                 │
│   │    "10x normal traffic at 3AM?!" 🚨                   │
│   └──────────────────────────────────────────────────────┘
│
│   🎯 EXAMPLES of anomalies:
│   ├── 📊 Login from another country (impossible travel!)
│   ├── 💾 Massive data download (exfiltration!)
│   ├── 🕐 Traffic spike at 3AM (when nobody works!)
│   ├── 🖥️ Server talking to new external IP
│   └── 🔑 Service account used interactively (suspicious!)
│
│   ✅ WINS: 🔴 finds UNKNOWN attacks! (zero-day!) ✅
│   ❌ LIMITS:
│   ├── 🔴 FALSE POSITIVES! (new normal behaviour = flagged!) 😱
│   ├── 🔴 Needs GOOD baseline (garbage in = garbage out)
│   └── 🔴 Attacker can "blend in" (slow, low-volume attacks!)
│   ═══════════════════════════════════════════════════════════════════
> ```

## 3.3 3️⃣ Behaviour-Based

> ### 🟢 **"Behaviour: learns normal, spots deviations."**

```
   🧠 BEHAVIOUR-BASED DETECTION — "LEARN normal!"
   ═══════════════════════════════════════════════════════════════════

   🟢 "LEARNS NORMAL, SPOTS DEVIATIONS!"
│
│   🧠 = ඔබ deeper ඉගෙනගන්නවා — "NORMAL" behaviour profile!
│   📊 = statistical/heuristic analysis (UEBA — User Entity Behaviour Analytics!)
│
│   📋 LEARNED BEHAVIOUR PROFILE (per user/device!):
│   ┌──────────────────────────────────────────────────────┐
│   │ 👤 Nimal's normal behaviour:                        │
│   │ ├── ⏰ Works 9AM-5PM weekdays                        │
│   │ ├── 📁 Accesses: HR files, email, code repos         │
│   │ ├── 📍 From: campus WiFi, home                      │
│   │ ├── 🖥️ Devices: laptop + phone                      │
│   │ └── 📊 Reads 50 files/day, writes 5/day              │
│   │                                                       │
│   │ 🚨 DEVIATION detected:                              │
│   │ ├── ⏰ 2:47 AM Saturday?! 😱                         │
│   │ ├── 📁 Accessing: payroll, HR admin, finance         │
│   │ ├── 📥 Downloading 50,000 files at once!             │
│   │ └── 📍 From: unusual country                         │
│   │                                                       │
│   │ 💡 "ඒක Nimal නොවේ — ACCOUNT COMPROMISE!" 🚨          │
│   └──────────────────────────────────────────────────────┘
│
│   ✅ WINS: 🔴 catches INSIDER THREATS! (legit credentials, wrong use!)
│   ❌ LIMITS:
│   ├── 🔴 Hard to set up (needs good data + ML!)
│   ├── 🔴 "Insider" sometimes looks normal (careful!)
│   └── 🔴 Privacy concerns (profiling users!) 🟣
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🟢 3 Detection Methods — EXAM COMPARISON TABLE:**
> | 🟢 Aspect | 🎯 **Signature** | 📊 **Anomaly** | 🧠 **Behaviour** |
> |---|---|---|---|
> | **Basis** | 📝 known attack patterns | 📊 unusual vs threshold | 🧠 learned normal |
> | **Finds** | 🟢 **known** attacks | 🔴 **unknown/odd** | 🔴 **insider/deviant** |
> | **Zero-day** | ❌ no | ✅ yes | ✅ yes |
> | **False positives** | 🟢 **low** | 🔴 high | 🟡 medium |
> | **Setup** | 🟢 easy (signatures) | 🟡 needs baseline | 🔴 complex (ML!) |
> | **Updates** | 🔴 need constant updates | 🟢 auto | 🟢 auto |
> | **Explains what** | 🟢 **yes** (known) | ❌ no | ❌ no |
> | **Speed** | ⚡ real-time | 🟡 near-real-time | 🟡 slower |
>
> 🟢 *"**Signature**: matches **known** attacks."*
> 🟢 *"**Anomaly**: flags **unusual** behaviour."*
> 🟢 *"**Behaviour**: learns **normal**, spots **deviations**."*

> 🟣 **🧠 Best practice = COMBINE all 3!**
> ```
│
│    🎯 Signature → "I KNOW this attack"
│    📊 Anomaly   → "This is ODD"
│    🧠 Behaviour → "This person is NOT acting NORMAL"
│
│    💡 "Each catches what the others miss!"
│    📊 Example: ransomware = 🧠 behaviour spike (mass encryption!)
│       + 🎯 signature (known ransomware family) = high confidence! 🎯
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 4: 🍯 Honeypots & Deception

> ### 🔴 **"Honeypot: a decoy system whose ONLY PURPOSE is to be attacked."**
> ### 🔴 **"High-signal alerts: ANY interaction with it is ALMOST CERTAINLY malicious."**
> ### 🟢 **"Learn the enemy: study attacker tools and techniques SAFELY."**
> ### 🟢 **"Deception tech: decoy files and credentials SCATTERED as tripwires."**

```
   🍯 HONEYPOTS — "බඩ දමා, කියන්නම කරන්න!" 🍯
   ═══════════════════════════════════════════════════════════════════

   🔴 "A DECOY SYSTEM whose ONLY PURPOSE is to BE ATTACKED!"
│
│   🧠 HONEYPOT = "මං බඩක්! 🍯 මට පමණක් ඇති!
│      මම කිසිම real data එකක් නැතුව fake කෙනෙක්!
│      කවුද මට touch කරන්නේ? 😈 Attacker විතරයි!"
│
│   ═══════════════════════════════════════════════════════════════════
> ```

## 4.1 🍯 What Makes Honeypots Special

```
   🍯 HONEYPOT — ඔබේ honeypot එකේ ගුණාංග!
   ═══════════════════════════════════════════════════════════════════

   🍯 No real data!  → 😈 ඔබට කියන්න ඕන data එකක් නැත!
   🚫 No real service! → ❌ production එකට බර නැත!
   👁️ Fully logged!   → 📊 ඔබ attacker ගේ EVERY move එක record කරනවා!
   📖 Valuable intel!  → 🎓 attacker ගේ tools, techniques, tactics ඉගෙනගන්නවා!
│
│   🎯 = "A TRAP, not a real system!" 🎭
│   ═══════════════════════════════════════════════════════════════════
> ```

## 4.2 🔴 High-Signal Alerts

> ### 🔴 **"High-signal alerts: any interaction with it is almost certainly malicious."**

```
   🔴 "HIGH-SIGNAL ALERTS — ANY INTERACTION IS ALMOST CERTAINLY MALICIOUS!"
   ═══════════════════════════════════════════════════════════════════

   💡 "මොකක් වුණත් REAL system එකක log එකක බලන්න ඕන alert 100ක්!
│      ඒත් HONEYPOT එකකට touch වුණම?! 😱
│      ඒක අනිවැරදියෙන්ම ATTACK!"
│
│   📊 Compare ALERT QUALITY:
│   ┌──────────────────────────────────────────────────────┐
│   │ 🖥️ Real server hit      → 500 alerts/day            │
│   │    🟡 99% false positives (scanners, bots!)          │
│   │                                                       │
│   │ 🍯 Honeypot touched     → 1 alert                   │
│   │    🟢 100% REAL signal! 🎯 (nobody touches a         │
│   │       decoy by accident!)                             │
│   └──────────────────────────────────────────────────────┘
│
│   💡 "High-signal = ඔබට REAL intelligence ලැබෙනවා, noise නැත!"
│   ═══════════════════════════════════════════════════════════════════
> ```

## 4.3 🟢 Learn the Enemy

> ### 🟢 **"Learn the enemy: study attacker tools and techniques safely."**

```
   📖 LEARN THE ENEMY — "Attacker ගේ ක්‍රම SAFE ව study!"
   ═══════════════════════════════════════════════════════════════════

   🟢 "STUDY ATTACKER TOOLS and TECHNIQUES SAFELY!"
│
│   🍯 Honeypot එක attack වුණාම ඔබ ලබාගන්නවා:
│   ├── 🛠️ What TOOLS? (nmap, Metasploit, custom scripts!)
│   ├── 🎯 What TARGETED? (which ports, which vulns?)
│   ├── 🧑‍💻 From WHERE? (source IP, geo, ISP — attribution clues!)
│   ├── 📅 WHEN? (time patterns, campaigns!)
│   ├── 🔑 WHAT CREDENTIALS? (tried passwords = reused ones! 🟣)
│   └── 🧬 WHAT MALWARE? (samples — analyse in sandbox!)
│
│   🎓 "ATTACKER'S TTPs — Techniques, Tactics & Procedures!"
│      📊 MITRE ATT&CK framework maps these! 🟣
│
│   🛡️ WHY SAFE?
│   ├── ✅ No real data to steal/exfiltrate
│   ├── ✅ Isolated from the real network (contained!)
│   ├── ✅ Attacker's malware trapped (sandboxed!)
│   └── ✅ You observe without being compromised
│   ═══════════════════════════════════════════════════════════════════
> ```

## 4.4 🟢 Deception Technology

> ### 🟢 **"Deception tech: decoy files and credentials scattered as tripwires."**

```
   🪤 DECEPTION TECH — "TRIPWIRES තියන්න!"
   ═══════════════════════════════════════════════════════════════════

   🟢 "DECOY FILES and CREDENTIALS SCATTERED as TRIPWIRES!"
│
│   🪤 Tripwire = "ඇණුමක්" — touch කරපු පුරාම දැනවනවා!
│
│   ┌──────────────────────────────────────────────────────┐
│   │ 📁📄 Decoy FILES:                                    │
│   │ ├── 📄 "salaries_2026_FINAL.xls" (fake!)             │
│   │ ├── 📄 "admin_passwords.txt" (fake!)                 │
│   │ ├── 📄 "customer_database.sql" (fake!)               │
│   │ └── 📄 "M&A_Project_Confidential.docx" (fake!)       │
│   │     → 👆 opened/downloaded = 🚨 ALERT!               │
│   │                                                       │
│   │ 🔑 Decoy CREDENTIALS:                                │
│   │ ├── 🔑 svc_backup / Tr0ub4dor! (fake!)               │
│   │ │     → used anywhere = 🚨 ALERT!                    │
│   │ └── 🔑 "honeypot_admin@realdomain.lk" (fake email)   │
│   │     → if it RECEIVES mail = 🚨 someone phished!      │
│   │                                                       │
│   │ 🗄️ Decoy SHARES/HOSTS:                               │
│   │ └── 📁 "Finance_2026" share — nobody should touch!   │
│   └──────────────────────────────────────────────────────┘
│
│   🧒 Analogy: "Bank එකට බොරු වට්ටම්ම දානවා (honeypot accounts).
│      කවුද ඒවා try කරනවාද? — ඒක තමයි ඔබට ඕන signal!"
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **📋 Deception types (ඔබට ඕන depth!):**
> | 🟢 Type | 🟢 What it is | 🟢 Detects |
> |---|---|---|
> | 🍯 **Honeypot (host)** | fake server/host | 🖥️ scans, brute force, exploits |
> | 🕸️ **Honeytoken** | fake API key/credential | 🔑 credential misuse |
> | 🪤 **Decoy file** | fake sensitive document | 📂 data hunting (insiders!) |
> | 📧 **Honey email** | fake email address | 🎣 phishing campaigns |
> | 🗄️ **Decoy share** | fake network share | 🔍 lateral movement |
> | 🌐 **Honey DNS** | fake domain | 🕸️ C2 domains, DNS tunnelling |
> | 🔀 **Fake VLAN** | decoy subnet | 🔀 attacker routing/pivoting |
>
> 💡 "W6 connection: honeypots ද **trap** for **malware/botnets** analysis වලටත් use කරනවා!"

---

# Part 5: 📊 SIEM — Centralised Monitoring

> ### 🔴 **"Aggregation: collects logs from servers, firewalls, endpoints, and apps."**
> ### 🔴 **"Correlation: links events ACROSS SYSTEMS to reveal a SINGLE ATTACK."**
> ### 🟢 **"Alerting: raises PRIORITISED alerts for the analysts."**
> ### 🟢 **"Retention: stores evidence for investigations and compliance."**
> ### 🔵 **"Automation (SOAR): can trigger AUTOMATIC RESPONSE playbooks."**

```
   📊 SIEM — SECURITY INFORMATION & EVENT MANAGEMENT! 📊
   ═══════════════════════════════════════════════════════════════════

   🔴 "A SIEM TURNS A FLOOD OF RAW LOGS into
       A HANDFUL OF MEANINGFUL ALERTS!"
│
│   🧒 Analogy: "CCTV room එකේ 1000 cameras එකක recordings බලනවා.
│      ඒත් 1000කට මුූලට බැලුවොත් කිසිම එකක් catch කරන්න බැරියි!
│      SIEM = ඒ 1000 cameras එකක්ම 'someone doing something
│      suspicious' කියලා ALERT කරන කෙනා! 🎯"
│   ═══════════════════════════════════════════════════════════════════
```

## 5.1 🔴 The 5 SIEM Functions

> ### 🔴 **"Aggregation: collects logs from servers, firewalls, endpoints, and apps."**
> ### 🔴 **"Correlation: links events across systems to reveal a single attack."**
> ### 🟢 **"Alerting: raises prioritised alerts for the analysts."**
> ### 🟢 **"Retention: stores evidence for investigations and compliance."**
> ### 🔵 **"Automation (SOAR): can trigger automatic response playbooks."**

```
   📊 SIEM — 5 CORE FUNCTIONS! 📊
   ═══════════════════════════════════════════════════════════════════

   ① 📥 AGGREGATION — collect logs from EVERYWHERE
   ② 🔗 CORRELATION  — link events across systems
   ③ 🚨 ALERTING     — prioritised alerts for analysts
   ④ 🗄️ RETENTION    — store evidence (legal/compliance)
   ⑤ 🤖 AUTOMATION   — SOAR playbooks (auto-response!)
   ═══════════════════════════════════════════════════════════════════
```

### ① 📥 Aggregation

```
   📥 AGGREGATION — "LOGS COLLECT!"
   ═══════════════════════════════════════════════════════════════════

   🔴 "COLLECTS LOGS from SERVERS, FIREWALLS, ENDPOINTS, and APPS!"
│
│   📊 BEFORE (logs scattered! 😱):
   ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐
   │ 🖥️ srv │  │ 🔥 FW  │  │ 💻 EDR │  │ 📧 mail│  │ ☁️cloud│
   │ logs   │  │ logs   │  │ logs   │  │ logs   │  │ logs   │
   └───┬────┘  └───┬────┘  └───┬────┘  └───┬────┘  └───┬────┘
│
│    😱 Analyst: "අන්තිම attack එක FW එකේ log එකක ද?
│       server log එකක ද? EDR එකේ ද? කොහෙද? 😵‍💫"
│    ⏱️ එක log එකක් manually හොයන්න HOURS!
│
│
│   ✅ AFTER (SIEM = central hub! 📊):
   ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐
   │ 🖥️ srv │  │ 🔥 FW  │  │ 💻 EDR │  │ 📧 mail│  │ ☁️cloud│
   └───┬────┘  └───┬────┘  └───┬────┘  └───┬────┘  └───┬────┘
│       │          │          │          │          │
│       └──────────┴─────┬────┴──────────┴──────────┘
│                        ▼
│                 ┌──────────────┐
│                 │  📊 SIEM     │
│                 │ ONE place!   │
│                 └──────────────┘
│
│    😊 "එකතුවට ඔක්කොම බලන්න පුළුවන්! ⏱️ SECONDS!"
│   ═══════════════════════════════════════════════════════════════════
> ```

### ② 🔗 Correlation — THE POWER OF SIEM

> ### 🔴 **"Correlation: links events across systems to reveal a SINGLE ATTACK."**

```
   🔗 CORRELATION — "EVENTS එකට එකට එක් කරනවා!"
   ═══════════════════════════════════════════════════════════════════

   🔴 "LINKS EVENTS ACROSS SYSTEMS to REVEAL a SINGLE ATTACK!"
│
│   🎯 "කොටස කොටස එකට බලන්න පුළුවන් NOTHING!
│      ඒත් COMBINE කරනකොට ATTACK එක CLEARLY පේනවා!"
│
│   ┌──────────────────────────────────────────────────────┐
│   │ 📜 EVENT 1 — 🔥 Firewall log:                       │
│   │    10:02:05  DENY  10.0.1.50 → 185.220.101.5:4444   │
│   │    😐 (individually: just a blocked connection)      │
│   │                                                       │
│   │ 📜 EVENT 2 — 💻 EDR log:                            │
│   │    10:03:11  Nimal-PC: powershell ENCODED command!   │
│   │    😐 (individually: odd, but maybe a script)        │
│   │                                                       │
│   │ 📜 EVENT 3 — 🖥️ Auth log:                           │
│   │    10:03:15  10.0.1.50 → 10.0.20.10 (RDP) ALLOWED  │
│   │    😐 (individually: normal internal RDP)            │
│   │                                                       │
│   │ 📜 EVENT 4 — 📧 DNS log:                            │
│   │    10:03:20  query *.tunnel-dns.xyz (known C2!)      │
│   │    😐 (individually: maybe a typo)                   │
│   │                                                       │
│   │ ═══════════════════════════════════════════════════  │
│   │ 🚨 CORRELATED (SIEM joins them!):                   │
│   │ "10.0.1.50 was blocked from C2 (185.220.101.5)      │
│   │  → then ran encoded PowerShell                     │
│   │  → then RDP'd to a server                           │
│   │  → then DNS-tunnelled to a KNOWN C2 domain!"         │
│   │                                                       │
│   │ 💀 "ONE ALERT for a FULL ATTACK CHAIN! 🎯"          │
│   │ "This is a C2 BEACON + lateral movement!" 🚨         │
│   └──────────────────────────────────────────────────────┘
│
│   🔴 "CORRELATION ACROSS MANY SOURCES REVEALS ATTACKS
│       NO SINGLE DEVICE WOULD NOTICE!" 🔴
│   ═══════════════════════════════════════════════════════════════════
> ```

### ③ 🚨 Alerting

> ### 🟢 **"Alerting: raises prioritised alerts for the analysts."**

```
   🚨 ALERTING — "PRIORITISED alerts!"
   ═══════════════════════════════════════════════════════════════════

   🟢 "Raises PRIORITISED alerts for the ANALYSTS!"
│
│   😱 WITHOUT prioritisation: 10,000 alerts/day → 😵 analyst gives up!
│   ✅ WITH prioritisation: 10,000 → 50 real → 5 critical → 🔨 ACT!
│
│   📊 PRIORITY FUNNEL:
│   ┌──────────────────────────────────────────────────────┐
│   │ 📥 10,000 raw events                                  │
│   │      ▼                                                │
│   │ 🔗 500 correlated findings                           │
│   │      ▼                                                │
│   │ 🚨 50 prioritised alerts                             │
│   │      ▼                                                │
│   │ 🔥 5 critical incidents (P1)                         │
│   │      ▼                                                │
│   │ 🔨 1 active response                                 │
│   └──────────────────────────────────────────────────────┘
│
│   🎯 PRIORITISATION criteria:
│   ├── 🏢 Asset value (server > laptop!)
│   ├── 👤 User privilege (admin > normal!)
│   ├── 🔍 Threat severity (CVE CVSS score!)
│   ├── 🔥 Confidence (low FP = high priority!)
│   └── 📅 Compliance (regulatory impact!)
│   ═══════════════════════════════════════════════════════════════════
> ```

### ④ 🗄️ Retention

> ### 🟢 **"Retention: stores evidence for investigations and compliance."**

```
   🗄️ RETENTION — "EVIDENCE STORE!"
   ═══════════════════════════════════════════════════════════════════

   🟢 "STORES EVIDENCE for INVESTIGATIONS and COMPLIANCE!"
│
│   🎯 WHY KEEP LOGS?
│   ├── 🔍 **INVESTIGATIONS** — "ඒ attack එක කවුද කළේ? කොහොමද?"
│   ├── ⚖️ **COMPLIANCE** — audit trails (ISO 27001, PCI-DSS, GDPR! 🟣)
│   ├── 🔎 **FORENSICS** — legal evidence! ⚖️
│   └── 🧠 **LEARNING** — patterns over months!
│
│   ⏰ Retention periods (typical!):
│   ├── 🔥 Firewall logs: 90 days - 1 year
│   ├── 🖥️ Server logs: 6-12 months
│   ├── 💻 EDR telemetry: 30-90 days (hot) + archive
│   ├── 📧 Email logs: 1-2 years
│   └── ⚖️ Compliance-sensitive: 5-7 YEARS! (financial!)
│   ═══════════════════════════════════════════════════════════════════
> ```

### ⑤ 🤖 SOAR — Automation

> ### 🔵 **"Automation (SOAR): can trigger automatic response playbooks."**

```
   🤖 SOAR — SECURITY ORCHESTRATION, AUTOMATION & RESPONSE!
   ═══════════════════════════════════════════════════════════════════

   🔵 "CAN TRIGGER AUTOMATIC RESPONSE PLAYBOOKS!"
│
│   🎭 = "Playbook" = pre-defined response steps!
│
│   🚨 ALERT: "Ransomware detected on Nimal-PC!"
│         │
│         ▼
│   🤖 SOAR AUTOMATICALLY:
│   ┌──────────────────────────────────────────────────────┐
│   │ ① 🔒 ISOLATE the endpoint from network (EDR API)     │
│   │ ② 🔑 DISABLE the user account (AD API)               │
│   │ ③ 📁 BACK UP critical files (snapshot)               │
│   │ ④ 📊 CAPTURE evidence (memory dump, logs)            │
│   │ ⑤ 📱 NOTIFY the on-call analyst (Slack/PagerDuty)    │
│   │ ⑥ 🕐 RECORD everything (audit trail!)                │
│   │                                                       │
│   │ ⏱️ ඔක්කොම SECONDS ඇතුළක! (human: 20+ min!) ⚡       │
│   └──────────────────────────────────────────────────────┘
│
│   💡 "SOAR = MTTR (Mean Time To Respond) ගොඩක් අඩු කරනවා!"
│   ═══════════════════════════════════════════════════════════════════
> ```

## 5.2 ⚙️ How a SIEM Works — EXACT from slide 8

> ### 🔴 **"A SIEM turns a flood of raw logs into a handful of meaningful alerts."**
> ### 🔴 **"Correlation across many sources reveals attacks no single device would notice."**

```
   ⚙️ HOW A SIEM WORKS — 4 STAGES! ⚙️
   ═══════════════════════════════════════════════════════════════════

   Log sources (firewall, host, app) → 📥 COLLECT
   → 🔀 NORMALISE the data
   → 🔗 CORRELATE (find the patterns)
   → 🚨 ALERT & RESPOND (analyst / SOAR)
   ═══════════════════════════════════════════════════════════════════
```

```
   ⚙️ SIEM PIPELINE — ඔබේ diagram එකම! 🎯
   ═══════════════════════════════════════════════════════════════════

   ① 📥 LOG SOURCES → COLLECT
   ═══════════════════════════════════════════════════════════════════
      🔥 firewall   🖥️ host logs   📱 app logs   💻 endpoint
           │              │             │            │
           └──────────────┴──────┬──────┴────────────┘
                                  ▼
                          ┌──────────────┐
                          │  📥 COLLECT  │
                          │  (aggregate) │
                          └──────┬───────┘
                                 │
                                 ▼
   ② 🔀 NORMALISE THE DATA
   ═══════════════════════════════════════════════════════════════════
                          ┌──────────────┐
                          │ 🔀 NORMALISE │
                          └──────┬───────┘
                                 │
      💡 Different formats → ONE standard! (parse, tag, enrich)
      ┌──────────────────────────────────────────────────────┐
      │ 🔥 Cisco:  *.*.255255.255, 1, TCP, 445              │
      │ 📧 Postfix: "Feb 12 10:02:05 mail blocked"           │
      │ 💻 Sysmon: EventID=1 Image=...                       │
      │        ↓ ALL CONVERTED ↓                             │
      │ 🏛️ Common schema: time | src | user | action | host  │
      │ 🏛️       timestamp | src_ip | user | type | hostname │
      └──────────────────────────────────────────────────────┘
                                 │
                                 ▼
   ③ 🔗 CORRELATE — FIND THE PATTERNS!
   ═══════════════════════════════════════════════════════════════════
                          ┌──────────────┐
                          │ 🔗 CORRELATE │
                          │ (find        │
                          │  patterns)   │
                          └──────┬───────┘
                                 │
      💡 "1,000,000 events → 5 meaningful patterns!"
      📊 MITRE ATT&CK rules, thresholds, ML, UEBA... 🟣
                                 │
                                 ▼
   ④ 🚨 ALERT & RESPOND
   ═══════════════════════════════════════════════════════════════════
                          ┌──────────────┐
                          │ 🚨 ALERT &   │
                          │   RESPOND    │
                          │ analyst/SOAR │
                          └──────────────┘

   🔴 "CORRELATION ACROSS MANY SOURCES REVEALS ATTACKS
       NO SINGLE DEVICE WOULD NOTICE!" 🔴
   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🟢 Source slide 8 pipeline — EXACT:**
> | 🟢 Stage | 🟢 Wording |
> |---|---|
> | 📥 | **Log sources** — firewall, host, app |
> | 📥 | **Collect** |
> | 🔀 | **Normalise** the data |
> | 🔗 | **Correlate** — find the patterns |
> | 🚨 | **Alert & respond** — analyst / SOAR |
>
> 🔴 *"A SIEM turns a **flood of raw logs** into **a handful of meaningful alerts**."*
> 🔴 *"Correlation across **many sources** reveals attacks **no single device would notice**."*

> 🟣 **📋 Log sources (ඔබට ඕන examples!):**
> | 🟢 Source | 🟢 Example logs | 🟢 Value |
> |---|---|---|
> | 🔥 Firewall | allow/deny rules | 🛡️ network boundary |
> | 🖥️ Servers | auth, system, app | 🔍 internal activity |
> | 💻 Endpoints (EDR) | process, file, network | 🦠 malware, C2 |
> | 📧 Email gateway | spam, phishing scores | 🎣 phishing |
> | 🌐 DNS | queries | 🕸️ C2, tunnelling |
> | 🔥 IDS/IPS | alerts, signatures | 😈 attack detection |
> | ☁️ Cloud | API, auth, config | ☁️ cloud misuse |
> | 📱 Mobile | MDM events | 📱 device security |
> | 🏢 IAM/AD | logons, group changes | 🔑 privilege abuse |
> | 🏗️ DevOps/CI/CD | pipeline changes | ⚙️ supply chain! |

---

# Part 6: 🏢 The SOC & Incident Response

> ### 🔴 **"Security Operations Centre: the team that watches and responds AROUND THE CLOCK."**
> ### 🔴 **"IR process: prepare, detect, contain, eradicate, recover, and learn."**
> ### 🔴 **"Contain: isolate affected systems to STOP THE SPREAD."**
> ### 🟢 **"Lessons learned: feed findings back to STRENGTHEN DEFENCES."**

```
   🏢 SOC — SECURITY OPERATIONS CENTRE! 🏢
   ═══════════════════════════════════════════════════════════════════

   🔴 "THE TEAM THAT WATCHES and RESPONDS **AROUND THE CLOCK**!"
│
│   🧒 Analogy: "Hospital එකක emergency room එකක්! 🏥
│      ඔබට 24/7 doctors + nurses + monitors ඕන!
│      ඒක තමයි SOC! 🚨"
│   ═══════════════════════════════════════════════════════════════════
```

## 6.1 🏢 SOC Structure

```
   🏢 THE SOC — WHO'S ON THE TEAM? 🏢
   ═══════════════════════════════════════════════════════════════════

      📊 TOOLS ─────────────────────────────────────────────
      📊 SIEM  👁️ IDS/IPS  💻 EDR  📧 Email GW  🌐 WAF  🧪 TI
      ──────────────────────────────────────────────────────
      │
      ▼
   ┌──────────────────────────────────────────────────────┐
   │ 👔 SOC MANAGER — manages the team & escalations       │
   │    ├── Escalation policy, SLAs, metrics              │
   │    └── Reports to CISO                                │
   │ ┌──────────────────────────────────────────────────┐ │
   │ │ 🔍 TIER 1 — TRIAGE (watching the queue)         │ │
   │ │    👨‍💻 Analysts review alerts daily               │ │
   │ │    ✅ Known issue? → close/ticket                 │ │
   │ │    ❓ Unknown? → escalate to Tier 2               │ │
   │ │    🕐 Shift: 24/7 rota                             │ │
   │ │ ┌──────────────────────────────────────────────┐ │ │
   │ │ │ 🔬 TIER 2 — INVESTIGATION (deep analysis)     │ │ │
   │ │ │    👩‍💻 Root-cause, malware analysis, forensics  │ │ │
   │ │ │    🛠️ Contain + remediate                       │ │ │
   │ │ │ 🕐 On-call / business hours                    │ │ │
   │ │ │ ┌──────────────────────────────────────────┐  │ │ │
   │ │ │ │ 🚨 TIER 3 — THREAT HUNTING / FORENSICS   │  │ │ │
   │ │ │ │    👨‍🔬 Proactive hunting, threat intel      │  │ │ │
   │ │ │ │    🧩 New attack types, APT attribution    │  │ │ │
   │ │ │ └──────────────────────────────────────────┘  │ │ │
   │ │ └──────────────────────────────────────────────┘ │ │
   │ └──────────────────────────────────────────────────┘ │
   │ 🧑‍💼 DFIR (Digital Forensics & Incident Response)    │
   │    🔬 Malware analysis, evidence, recovery          │
   └──────────────────────────────────────────────────────┘
│
│   🕐 24/7 rota: Day / Swing / Night shifts! (like hospital!)
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🟣 SOC models (ඔබට ඕන!):**
> | 🟢 Model | 🟢 Description | 🟢 Who |
> |---|---|---|
> | 🏢 **In-house SOC** | your own staff, 24/7 | 🏛️ banks, telcos, gov |
> | ☁️ **MSSP** (Managed) | third-party monitors for you | 🟢 SMEs (cheaper!) |
> | 🔀 **Hybrid** | you + MSSP together | 🟢 most common ✅ |
> | 🤖 **MSSP + SOAR** | automation-heavy | 🟡 modern trend |
>
> 🟣 **🧠 SOC vs NOC:** NOC = network availability (uptime); SOC = security (attacks). 🟣 Both watch 24/7, different goals!

## 6.2 🔄 IR Process — 6 Phases

> ### 🔴 **"IR process: prepare, detect, contain, eradicate, recover, and learn."**

```
   🔄 INCIDENT RESPONSE — 6 PHASES! 🔄
   ═══════════════════════════════════════════════════════════════════

   ① 🧰 PREPARE   → before anything happens
   ② 👁️ DETECT    → something's wrong
   ③ 📦 CONTAIN   → stop the spread
   ④ 🧹 ERADICATE → remove the threat
   ⑤ 🔄 RECOVER   → get back to normal
   ⑥ 📚 LEARN     → improve for next time
   ═══════════════════════════════════════════════════════════════════
```

```
   🔄 IR LIFECYCLE — ඔබේ diagram එකම! 🎯
   ═══════════════════════════════════════════════════════════════════

   ① 🧰 PREPARE
   ═══════════════════════════════════════════════════════════════════
      📋 IR plan/playbooks written & tested
      👥 Roles assigned (who does what)
      🧰 Tools ready (SIEM, EDR, isolation!)
      🏢 Backups working (tested!)
      🎓 Training & tabletop exercises
│
│
│   ② 👁️ DETECT & ANALYSE
   ═══════════════════════════════════════════════════════════════════
      🚨 Alert from SIEM/IDS/EDR/user report
      🔍 Triage: is it a TRUE POSITIVE?
      📊 Scope: which systems/accounts/data?
      ⚖️ Severity: P1 (critical) → P4 (low)
│
│
│   ③ 📦 CONTAIN — "ISOLATE TO STOP THE SPREAD!"
   ═══════════════════════════════════════════════════════════════════
      🔴 "ISOLATE AFFECTED SYSTEMS to STOP THE SPREAD!"
│
│      📦 Short-term containment:
│      ├── 💻 EDR: isolate the host from network!
│      ├── 🔥 Firewall: block attacker IPs/ports!
│      ├── 🔑 Revoke sessions, disable accounts
│      └── 📧 Block malicious senders/URLs
│
│      🕐 "SPEED MATTERS! minutes matter! ⏱️"
│      ⚠️ "Do NOT power off (loses volatile evidence! 🟣)"
│
│
│   ④ 🧹 ERADICATE
   ═══════════════════════════════════════════════════════════════════
      🧹 Remove the ROOT CAUSE:
      ├── 🦠 Delete malware, persistence mechanisms
      ├── 🔧 Patch the exploited vulnerability!
      ├── 🔑 Reset compromised credentials
      └── 🧹 Rebuild from clean image (safer!)
│
│
│   ⑤ 🔄 RECOVER
   ═══════════════════════════════════════════════════════════════════
      📁 Restore from clean backups
      🔧 Systematically return to production
      👁️ MONITOR CLOSELY (attacker may return!)
│
│
│   ⑥ 📚 LEARN — "LESSONS LEARNED"
   ═══════════════════════════════════════════════════════════════════
      🟢 "FEED FINDINGS BACK to STRENGTHEN DEFENCES!"
      📝 Post-incident review (blameless!)
      🔧 Update IR playbooks
      🛡️ Patch/fix gaps discovered
      📚 Share knowledge with SOC team
   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧠 W7 connection — IR cycle (W6 used I-E-R-I-L!):**
> ```
│
│    📅 Week 6 (Malware): 🚑 Response = I-E-R-I-L!
│       I=Identify, E=Eradicate, R=Recover, I=Immunise, L=Lessons learned
│
│    📅 Week 8.2 (now): 🔄 IR = Prepare-Detect-Contain-Eradicate-Recover-Learn
│
│    🔗 Same philosophy, more complete! (NIST SP 800-61 style! 🟣)
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **📊 IR metrics (ඔබට ඕන exam bonus!):**
> | 🟢 Metric | 🟢 Full | 🟢 Meaning | 🟢 Good target |
> |---|---|---|---|
> | ⏱️ | **MTTD** | Mean Time To **Detect** | < 24 hours |
> | ⏱️ | **MTTR** | Mean Time To **Respond/Recover** | < 4 hours (P1) |
> | 📉 | **Dwell time** | time undetected | as low as possible |
> | ✅ | **False positive rate** | wrong alerts | < 5% |
> | 📊 | **Detection coverage** | % of assets monitored | > 95% |
>
> 🟣 "MTTR අඩු කරන්න SOAR එක use කරන්න! 🤖"

---

# Part 7: 💻 Endpoint Protection: AV → EDR → XDR

> ### 🔴 **"Antivirus: blocks KNOWN malware by signature."**
> ### 🔴 **"EDR: records endpoint BEHAVIOUR and enables HUNTING and RESPONSE."**
> ### 🟢 **"XDR: extends detection ACROSS endpoints, network, and cloud."**
> ### 🟢 **"Central console: ONE place for policy, visibility, and response."**
> ### 🔴 **"Isolate on demand: CUT a compromised device OFF the network INSTANTLY."**

```
   💻 ENDPOINT PROTECTION — AV → EDR → XDR! 📈
   ═══════════════════════════════════════════════════════════════════

        🦠 AV                 👁️ EDR               🌐 XDR
   "blocks KNOWN by    "records BEHAVIOUR,    "ACROSS endpoints,
    SIGNATURE"           hunt + respond"       network, cloud"
   ═══════════════════════════════════════════════════════════════════
              simpler                    broadest view! 🌍
   ═══════════════════════════════════════════════════════════════════
```

## 7.1 🦠 vs 👁️ vs 🌐 — Evolution

```
   📈 THE EVOLUTION — 3 GENERATIONS
   ═══════════════════════════════════════════════════════════════════

   🦠 ① ANTIVIRUS (AV) — 1980s-2000s
   ═══════════════════════════════════════════════════════════════════
   🔴 "BLOCKS KNOWN MALWARE by SIGNATURE!"
│
│   🧬 HOW:
│      📁 file downloaded ──▶ 🔍 hash check vs signature DB
│                                   │            │
│                       NO match ───┘            └── match → 🛑 QUARANTINE!
│                       (allow)                     (block!)
│
│   ✅ WINS: 🟢 simple, effective on known malware
│   ❌ LIMITS:
│   ├── 🔴 **SIGNATURE-ONLY** = unknown malware PASSES! 😱
│   ├── 🔴 Signatures need constant updates
│   └── 🔴 Blind to fileless, in-memory attacks!
│
│
   👁️ ② EDR (Endpoint Detection & Response) — 2010s+
   ═══════════════════════════════════════════════════════════════════
   🔴 "RECORDS ENDPOINT BEHAVIOUR and ENABLES HUNTING and RESPONSE!"
│
│   🧠 = ඔබ ඉඳලා බලනවා මොකද වෙනවා! (not just file names!)
│
│   📹 RECORDS EVERYTHING (telemetry!):
│   ├── ⚙️ Process execution (what ran?)
│   ├── 📁 File creation/modification
│   ├── 🔑 Registry changes
│   ├── 🌐 Network connections (C2! 🕸️)
│   ├── 👤 User/account activity
│   └── 📥 DLL loading, memory injection (fileless!)
│
│   ✅ WINS:
│   ├── 🔴 detects **UNKNOWN/fileless** malware (behaviour!)
│   ├── 🔴 enables **THREAT HUNTING** (proactive!)
│   ├── 🔴 enables **RESPONSE** (isolate, kill process!)
│   └── 🔴 full forensics ("exactly what happened")
│
│
   🌐 ③ XDR (Extended Detection & Response)
   ═══════════════════════════════════════════════════════════════════
   🟢 "EXTENDS DETECTION ACROSS ENDPOINTS, NETWORK, and CLOUD!"
│
│   🌐 = EDR idea එක WHOLE environment එකටම extend කරනවා!
│
│   ┌──────────────────────────────────────────────────────┐
│   │  💻 endpoint  ←→  🌐 network  ←→  ☁️ cloud           │
│   │  ↕                ↕                ↕                │
│   │  📧 email   ←→  🖥️ server  ←→  🏢 identity (AD)    │
│   │                                                      │
│   │  💡 "ONE correlation engine for EVERYTHING!"          │
│   │  💡 "Attack chain across layers එකට පේනවා! 🔥"     │
│   └──────────────────────────────────────────────────────┘
│   🟣 "XDR = SIEM + EDR + NDR + CDR + more, integrated! 🟣"
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **📋 AV vs EDR vs XDR — EXAM TABLE:**
> | 🟢 Aspect | 🦠 **AV** | 👁️ **EDR** | 🌐 **XDR** |
> |---|---|---|---|
> | **Method** | 📝 signature | 🧠 behaviour/telemetry | 🔗 cross-layer correlation |
> | **Knows** | 🟢 **known** malware | 🔴 known + **unknown** | 🔴 **all** |
> | **Records** | 🟡 limited | 🟢 **full telemetry** | 🟢 **full + cross-layer** |
> | **Hunting** | ❌ no | ✅ **yes** (proactive) | ✅ **yes** |
> | **Response** | 🟡 delete file | ✅ **isolate, kill, rollback** | ✅ **automated** |
> | **Scope** | 💻 endpoint | 💻 **endpoint** | 💻🌐☁️ **everything** |
> | **Fileless** | ❌ blind | ✅ **detects** | ✅ detects |
> | **Analyst** | — | 👤 **hunts** | 👤 hunts, correlates |
> | **Cost** | 💰 low | 💰💰 high | 💰💰💰 highest |
>
> 🔴 *"**Antivirus**: blocks **known malware** by **signature**."*
> 🔴 *"**EDR**: records endpoint **behaviour** and enables **hunting and response**."*
> 🟢 *"**XDR**: extends detection **across endpoints, network, and cloud**."*

## 7.2 🖥️ Central Console & Isolate on Demand

> ### 🟢 **"Central console: ONE place for policy, visibility, and response."**
> ### 🔴 **"Isolate on demand: CUT a compromised device OFF the network INSTANTLY."**

```
   🖥️ CENTRAL CONSOLE — "ONE PLACE!"
   ═══════════════════════════════════════════════════════════════════

   🟢 "ONE PLACE for POLICY, VISIBILITY, and RESPONSE!"
│
│   ┌──────────────────────────────────────────────────────┐
│   │              🖥️ EDR CENTRAL CONSOLE                  │
│   │                                                      │
│   │  📋 POLICY   — deploy rules to all endpoints         │
│   │  👁️ VISIBILITY — fleet health, all activity          │
│   │  🚨 RESPONSE  — investigate & act                    │
│   │  📊 REPORTING — compliance dashboards                │
│   └───────────┬──────────────┬──────────────┬───────────┘
│               │              │              │
│     ┌─────────┴───┐ ┌────────┴──┐ ┌────────┴────┐
│     ▼             ▼ ▼           ▼ ▼             ▼
│   💻 laptop   💻 server   💻 kiosk   💻 POS     💻 IoT
│   👤 Nimal     🖥️ DC        🏪 shop   🏥 clinic  🏭 sensor
│
│   💡 "Policy එකක් CHANGE කරන්න = එක click, ALL endpoints ටම!"
│   ═══════════════════════════════════════════════════════════════════
> ```

> ### 🔴 **"Isolate on demand: cut a compromised device off the network instantly."**

```
   🔴 "ISOLATE ON DEMAND — CUT IT OFF INSTANTLY!"
   ═══════════════════════════════════════════════════════════════════

   💡 "One click → device එක network එකෙන් විනාවනවා! 🔪"
│
│   ✅ NORMAL:
│      💻 Nimal's laptop ─────→ 🖥️ servers → 🌐 internet
│      🟢 full access
│
│   🚨 COMPROMISED (ransomware detected!):
│      💻 Nimal's laptop ⛔ 🚫 🖥️ servers → 🌐 internet
│                        ║
│                  🔒 ISOLATED!
│      ✅ Still accessible to EDR console (remediation!)
│      ❌ No LAN, no internet, no spread!
│
│   🛡️ "ISOLATION ≠ POWER OFF!" 🔴
│   ├── 🔌 Power off → volatile memory LOST! (evidence!)
│   ├── 💾 Data might be lost/encrypted!
│   └── 🔬 Forensics ට ඕන memory dump! 🟣
│      💡 "Isolate, don't destroy!" 🎯
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **📋 EDR response actions (ඔබට ඕන!):**
> | 🟢 Action | 🟢 Effect | 🟢 Use when |
> |---|---|---|
> | 🔒 **Isolate host** | network cut, console kept | 🔴 active compromise |
> | 💀 **Kill process** | stop malware immediately | 🦠 malware detected |
> | 📁 **Quarantine file** | remove, don't delete | 📄 malicious file |
> | 🔄 **Rollback** | restore to clean state | ⚠️ limited infection |
> | 🚫 **Block hash/URL/IP** | prevent spread | 🕸️ known IOC |
> | 🔍 **Hunt** | search across fleet | 🔎 same campaign? |
> | 📊 **Triage** | classify alert | 📋 SOC workflow |

## 7.3 🔄 EDR Response Flow

> ### 🔴 **"Detect, investigate, contain, remediate."**
> ### 🔴 **"Recorded telemetry lets responders see exactly what happened and UNDO it."**

```
   🔄 EDR RESPONSE FLOW — 4 STEPS! 🔄
   ═══════════════════════════════════════════════════════════════════

   ① 👁️ Detect       — suspicious behaviour
   ② 🔍 Investigate   — trace the activity
   ③ 📦 Contain      — isolate the host
   ④ 🔧 Remediate    — clean & restore
   ═══════════════════════════════════════════════════════════════════
```

```
   🔄 EDR FLOW — "WHEN SOMETHING LOOKS WRONG, ACT QUICKLY!"
   ═══════════════════════════════════════════════════════════════════

   👁️ ① DETECT — suspicious behaviour!
   ═══════════════════════════════════════════════════════════════════
      🦠 Ransomware encrypting 500 files/min! 😱
      📊 Endpoint: 97% CPU, mass file writes
      🚨 ALERT to EDR console!
│
│
│   🔍 ② INVESTIGATE — trace the activity!
   ═══════════════════════════════════════════════════════════════════
      📹 EDR timeline (telemetry!):
│
│      🕐 09:15  📥 phishing attachment opened (macro!)
│      🕐 09:16  ⚙️ powershell ENCODED command run! 😱
│      🕐 09:17  🔑 credential dumped from LSASS memory!
│      🕐 09:18  🌐 C2 connection to bad-domain.xyz! 🕸️
│      🕐 09:19  ↔️ lateral movement to \\fileserver\share
│      🕐 09:20  🔒 shadow copies DELETED! (anti-recovery!)
│      🕐 09:21  💀 RANSOMWARE EXE EXECUTED! 💀
│
│      🧒 "දැන් අපට පේනවා EXACTLY මොකද වුණේ! 🔍"
│      📌 Entry point: phishing email! (W7 lesson! 🎣)
│      📌 Used TTP: PowerShell + credential dumping!
│      📌 Scope: this laptop + fileserver reached!
│
│
│   📦 ③ CONTAIN — isolate the host!
   ═══════════════════════════════════════════════════════════════════
      💻🔒 Nimal-PC ISOLATED (network cut!)
│
│      🛡️ ALSO (SOAR automation!):
│      ├── 🔒 Isolate \\fileserver (already reached!) 🔥
│      ├── 🔑 Disable Nimal's account + reset password!
│      ├── 🌐 Block bad-domain.xyz (DNS + firewall!)
│      └── 📧 Quarantine the phishing email (all mailboxes!)
│
│
│   🔧 ④ REMEDIATE — clean & restore!
   ═══════════════════════════════════════════════════════════════════
      🧹 Wipe/reimage Nimal-PC from clean image
│
│      🔧 Remediations:
│      ├── ⬆️ Patch the exploited vulnerability!
│      ├── 🛡️ Block macro execution from email!
│      ├── 📚 Train Nimal on phishing (awareness!)
│      ├── 🔑 Force MFA (prevent credential theft reuse!)
│      └── 📊 Hunt for the same indicators across the fleet!
│
│
│   ✅ ⑤ VERIFY — did it work?
   ═══════════════════════════════════════════════════════════════════
      👁️ Monitor for 72h — any sign of return?
│
│      🔴 "RECORDED TELEMETRY lets responders see EXACTLY
│          WHAT HAPPENED and UNDO IT!" 🔴
│
│      💡 "Undo" = rollback to clean snapshot! 🔄
│      💡 "See exactly what happened" = full forensic timeline! 📹
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🔴 *"**Detect** suspicious **behaviour**."*
> 🔴 *"**Investigate** — **trace the activity**."*
> 🔴 *"**Contain** — **isolate the host**."*
> 🔴 *"**Remediate** — **clean & restore**."*
> 🔴 *"**Recorded telemetry** lets responders **see exactly what happened and undo it**."*

> 🟣 **🔗 W6 connection!** ඔබ Week 6 එකේ ransomware lifecycle ඉගෙනගත්තා!
> ```
│
│    📅 W6: 🦠 Ransomware: 📦 delivery → 🔓 foothold → 💀 encrypt → 💰 ransom
│    📅 W8.2: EDR ඒක DETECT කරනවා (behaviour!) + CONTAIN + REMEDIATE!
│
│    🔗 "W6 taught what malware DOES; W8.2 teaches how to STOP it!"
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 8: 📧 Email Security

> ### 🔴 **"Phishing: fake mail that LURES users into revealing credentials."**
> ### 🔴 **"Spoofing: forging the 'From' address to look legitimate."**
> ### 🔴 **"Malicious attachments: documents and links that DELIVER MALWARE."**
> ### 🔴 **"Business email compromise: FRAUDULENT payment and wire-transfer requests."**

```
   📧 EMAIL SECURITY — 4 THREATS! 📧
   ═══════════════════════════════════════════════════════════════════

   🔴 Email = #1 ATTACK VECTOR! (most common entry point!)
│
│   ① 🎣 Phishing        — lure users to reveal credentials
│   ② 🎭 Spoofing        — forge the 'From' address
│   ③ 📎 Malicious attachments — deliver malware
│   ④ 💰 BEC (Business Email Compromise) — fraudulent payments
   ═══════════════════════════════════════════════════════════════════
```

## 8.1 🎣🔴 The 4 Threats

```
   🎣 ① PHISHING — "FAKE MAIL that LURES USERS"
   ═══════════════════════════════════════════════════════════════════
      📧 "🏦 URGENT: Your account will be closed! Verify now! [LINK]"
      👆 Nimal clicks → bank-verify.xyz (clone!) → types credentials 💀
│
│      🟣 🦈 Spear phishing — targeted at ONE person (CEO, HR!)
│      🟣 🐳 Whaling — phish EXECUTIVES specifically!
│      🟣 📱 SMS/Smishing — phishing by TEXT message!
│      🟣 📞 Vishing — phishing by VOICE (phone call!) 🟣
│
│
│   🎭 ② SPOOFING — "FORGE the 'From' ADDRESS"
   ═══════════════════════════════════════════════════════════════════
      📧 From: ceo@uom.ac.lk  ← 😱 NOT the real CEO!
      📧 Reply-To: attacker@evil.com ← 😱 goes to attacker!
│
│      💡 "Display name එක 'CEO - UOM' කියනවා නම්
│         ඔබට පේනවා ඒත් ඇත්තටම email එක fake!"
│
│
│   📎 ③ MALICIOUS ATTACHMENTS — "DOCUMENTS and LINKS that DELIVER MALWARE"
   ═══════════════════════════════════════════════════════════════════
      📎 "Invoice_2026.xlsx" (macro malware! 🦠 — W6!)
      📎 "Payslip.pdf.exe" (executable! 💀)
      📎 "Document.doc" (exploit CVE! 😱)
│
│      💡 "Office docs CAN carry macros & exploits!"
│      🛡️ Modern gateways: sandbox attachments, strip macros!
│
│
│   💰 ④ BEC — "FRAUDULENT PAYMENT and WIRE-TRANSFER REQUESTS"
   ═══════════════════════════════════════════════════════════════════
      📧 "This is Finance Director. I'm in a meeting —
          transfer Rs. 5,000,000 to this NEW account urgently."
│
│      😱 Attacker HAS compromised the real executive's email!
│      💀 Company loses lakhs — NO malware needed! (pure social engineering!)
│      🟣 "BEC = most costly cybercrime category! 💸💸💸" 🟣
│
│      🛡️ DEFENCE: dual authorisation for payments + callback verification!
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **📊 Why email is THE #1 entry point (W7 connection!):**
> ```
│
│    🧒 "ඔබේ gateway එකට දැන්තම එක විදියක් ඇතිම් mail එක ගන්නවා!"
│
│    📊 Stats (2024-ish, 🟣 off-topic but useful):
│    ├── 🦠 90%+ of breaches involve a phishing email! 😱
│    ├── 💰 BEC average loss: $125,000+ 💸
│    └── 📧 3.4 billion emails sent/day (spam volume!) 🟣
│
│    🔗 W7: "Phishing: trick the user into revealing credentials"
│    🔗 W8.2: NOW ඔබට ඒක STOP කරන tools! 🛡️
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 9: 📜 SPF, DKIM & DMARC

> ### 🔴 **"SPF: publishes WHICH SERVERS may send mail for your domain."**
> ### 🔴 **"DKIM: CRYPTOGRAPHICALLY signs each message so TAMPERING shows."**
> ### 🔴 **"DMARC: tells receivers to QUARANTINE or REJECT fakes — and REPORTS ABUSE."**
> ### 🔴 **"Together: the three COMBINE to shut down domain spoofing."**

```
   📜 SPF + DKIM + DMARC — THE TRIO! 📜
   ═══════════════════════════════════════════════════════════════════

   🔴 "TOGETHER: THE THREE COMBINE to SHUT DOWN DOMAIN SPOOFING!"
│
│   📜 SPF   → "WHO is ALLOWED to send?"        (sender permission)
│   ✍️ DKIM  → "WAS this message TAMPERED?"    (integrity/signature)
│   📋 DMARC → "WHAT to DO if it fails?"        (policy + reporting)
│   ═══════════════════════════════════════════════════════════════════
```

## 9.1 📜 SPF

> ### 🔴 **"SPF: publishes which servers may send mail for your domain."**

```
   📜 SPF — "Sender PERMISSION Policy!"
   ═══════════════════════════════════════════════════════════════════

   🔴 "PUBLISHES WHICH SERVERS MAY SEND MAIL for YOUR DOMAIN!"
│
│   🧠 SPF = DNS record එකක් (TXT record) ඔබේ domain එකේ!
│   📜 "මේ domains විතරක් මගේ email එක යවන්න පුළුවන්!"
│
│   📜 SPF RECORD (in DNS!):
│   ┌──────────────────────────────────────────────────────┐
│   │ uom.ac.lk. TXT "v=spf1 ip4:203.0.113.5            │
│   │                    include:_spf.google.com          │
│   │                    -all"                            │
│   └──────────────────────────────────────────────────────┘
│
│   🔍 Reading it:
│   ├── v=spf1        → SPF version 1
│   ├── ip4:203.0.113.5 → our mail server ✅ allowed
│   ├── include:...   → third-party senders (Google!) ✅
│   └── -all          → ❌ everyone else FORBIDDEN (hard fail!)
│
│   🆕 Modern: -all (hard fail) vs ~all (soft fail) — දෙකම තියනවා!
│
│   🎯 LIMITATIONS (🟣 important!):
│   ├── ❌ SPF checks ENVELOPE sender (MAIL FROM), not From: header!
│   ├── ❌ Doesn't stop the message being MODIFIED
│   ├── ❌ 10 DNS lookups limit 🟣
│   └── ❌ Forwarded email breaks SPF ❌
│   💡 "ඒ නිසා DKIM ඕන!" ✅
│   ═══════════════════════════════════════════════════════════════════
> ```

## 9.2 ✍️ DKIM

> ### 🔴 **"DKIM: cryptographically signs each message so tampering shows."**

```
   ✍️ DKIM — "CRYPTOGRAPHICALLY SIGNS each MESSAGE!"
   ═══════════════════════════════════════════════════════════════════

   🔴 "SIGNS EACH MESSAGE so TAMPERING SHOWS!"
│
│   🔐 DKIM = W3 එකේ DIGITAL SIGNATURE (W3 connection! ✅)
│
│   ⚙️ HOW:
│   ① 🔑 Mail server has a PRIVATE KEY (per domain!)
│   ② 📊 Hashes the message headers + body
│   ③ ✍️ Signs the hash with the PRIVATE key → SIGNATURE
│   ④ 📤 Adds headers: DKIM-Signature, From-Signature (DomainKey-Signature)
│   ⑤ 🔑 Publishes the PUBLIC KEY in DNS (_domainkey.example.com)
│
│   📦 What travels:
│   ┌──────────────────────────────────────────────────────┐
│   │ DKIM-Signature: v=1; a=rsa-sha256;                   │
│   │   d=uom.ac.lk; s=mail;                                │
│   │   h=from:to:subject:date;                            │
│   │   bh=38d7a1b2c... (body hash!);                     │
│   │   b=k1J9x8a...(SIGNATURE of the hash!) 🔏            │
│   └──────────────────────────────────────────────────────┘
│
│   🔍 RECEIVER VERIFIES:
│      📥 get public key from DNS (_domainkey)
│      🔑 verify signature over the hash
│         ├── ✅ VALID → not tampered, domain confirmed!
│         └── ❌ INVALID → 😱 TAMPERED or FORGED!
│
│   ✅ WINS:
│   ├── 🔴 Detects TAMPERING (W3 integrity! 🟢)
│   ├── 🔴 Survives FORWARDING ✅ (headers preserved)
│   └── 🔴 Proves the domain AUTHORISED the sender
│   ═══════════════════════════════════════════════════════════════════
> ```

## 9.3 📋 DMARC

> ### 🔴 **"DMARC: tells receivers to quarantine or reject fakes — and reports abuse."**

```
   📋 DMARC — "WHAT TO DO WHEN SPF/DKIM FAIL!"
   ═══════════════════════════════════════════════════════════════════

   🔴 "TELLS RECEIVERS to QUARANTINE or REJECT FAKES — and REPORTS ABUSE!"
│
│   📜 DMARC RECORD (in DNS!):
│   ┌──────────────────────────────────────────────────────┐
│   │ _dmarc.uom.ac.lk. TXT "v=DMARC1; p=reject;         │
│   │   rua=mailto:dmarc-reports@uom.ac.lk;              │
│   │   pct=100; adkim=s; aspf=s"                         │
│   └──────────────────────────────────────────────────────┘
│
│   📖 Reading it:
│   ├── p=reject      → 🚫 REJECT failing mail! (strictest!)
│   ├── p=quarantine  → 📥 move to SPAM folder
│   ├── p=none        → 📊 monitor only (no action)
│   ├── rua=mailto:   → 📊 SEND REPORTS of failures to us! 📈
│   ├── pct=100       → apply policy to 100% of mail
│   ├── adkim=s / aspf=s → STRICT alignment (harder to spoof!) 🟢
│
│   📊 RUA REPORTS = FREE THREAT INTELLIGENCE! 🟣
│      "ඔබගේ DMARC reports ඔබට කියනවා: ඔබේ domain එකෙන්
│       WHO is faking you! 🎯" — ඒක attack එකක්!
│   ═══════════════════════════════════════════════════════════════════
> ```

## 9.4 📊 Email Authentication Flow

> ### 🔴 **"SPF, DKIM, and DMARC work together on EVERY inbound message."**
> ### 🔴 **"If the checks fail and DMARC says REJECT, the spoofed mail NEVER reaches the inbox."**

```
   📊 EMAIL AUTHENTICATION FLOW — 4 STEPS! 📊
   ═══════════════════════════════════════════════════════════════════

   ① Message arrives (claims a domain!)
   ② SPF + DKIM checks pass?
   ③ DMARC policy (align & decide)
   ④ Inbox or REJECT (deliver / block!)
   ═══════════════════════════════════════════════════════════════════
```

```
   📊 SPF/DKIM/DMARC FLOW — ඔබේ diagram එකම! 🎯
   ═══════════════════════════════════════════════════════════════════

   ① MESSAGE ARRIVES
   ═══════════════════════════════════════════════════════════════════
      📧 From: "HR <hr@uom.ac.lk>"  ← claims a domain!
      📥 arrives at Nimal's inbox
│
│
│   ② SPF + DKIM CHECKS PASS?
   ═══════════════════════════════════════════════════════════════════
      📜 SPF:  "uom.ac.lk" publishes ip4:203.0.113.5
                sender IP = 185.220.101.5 (attacker!) ❌ FAIL
      ✍️ DKIM:  signature doesn't match public key ❌ FAIL
│
│      ❌ BOTH FAILED → "spoofed!" 🚨
│
│
│   ③ DMARC POLICY — ALIGN & DECIDE!
   ═══════════════════════════════════════════════════════════════════
      📋 Receiver fetches DMARC record for uom.ac.lk
      📋 Policy = "p=reject"
│
│      🔍 ALIGNMENT check (strict! adkim=s, aspf=s):
│         SPF aligns? NO ❌
│         DKIM aligns? NO ❌
│      📋 Neither aligned → DMARC FAILS → apply p=reject!
│
│
│   ④ INBOX or REJECT!
   ═══════════════════════════════════════════════════════════════════
      p=reject     → 🗑️ REJECT — NEVER DELIVERED! ✅
│
│      p=quarantine → 📥 SPAM folder (not inbox!)
│
│      p=none       → 📊 delivered + reported (monitoring mode)
│
│      📊 rua= report sent to dmarc-reports@uom.ac.lk
│
│   ═══════════════════════════════════════════════════════════════════
│   🔴 "IF THE CHECKS FAIL and DMARC SAYS REJECT,
│       THE SPOOFED MAIL NEVER REACHES THE INBOX!" 🔴
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🟢 3 Components — EXAM SUMMARY TABLE:**
> | 🟢 | 🟢 **SPF** | 🟢 **DKIM** | 🟢 **DMARC** |
> |---|---|---|---|
> | **Question** | Who may **SEND**? | Was it **TAMPERED**? | What to do on **FAIL**? |
> | **Type** | 📜 DNS TXT record | ✍️ cryptographic signature | 📜 DNS TXT policy |
> | **Checks** | envelope sender IP/domain | headers + body hash | alignment + policy |
> | **Provides** | 🔒 sender authorisation | 🔐 integrity + authenticity | 📋 **enforcement** |
> | **Reports** | ❌ no | ❌ no | ✅ **yes (rua=)**! |
>
> 🔴 *"**SPF**: publishes **which servers may send mail** for your domain."*
> 🔴 *"**DKIM**: **cryptographically signs** each message so **tampering shows**."*
> 🔴 *"**DMARC**: tells receivers to **quarantine or reject** fakes — and **reports abuse**."*
> 🔴 *"**Together**: the three **combine** to **shut down domain spoofing**."*

> 🟣 **🧠 Domain spoofing attack (W7 connection!):**
> ```
│
│    🎭 W7 Part 6: Email spoofing = forge the sender!
│    📜 W8.2: SPF + DKIM + DMARC = STOP it!
│
│    💡 DKIM = W3 digital signature! (W3 connection! 🔗)
│    💡 DMARC = W4/W8.1 access control (policy enforcement!) 🔗
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 10: 🌐 Web Application Security — WAF

> ### 🔴 **"Web app firewall: inspects HTTP requests for attack patterns."**
> ### 🔴 **"Blocks OWASP risks: SQL injection, cross-site scripting, and more."**
> ### 🔵 **"Virtual patching: shields a known flaw until developers can fix it."**
> ### 🟢 **"At the edge: often delivered as part of a CDN or reverse proxy."**

```
   🌐 WAF — WEB APPLICATION FIREWALL! 🌐
   ═══════════════════════════════════════════════════════════════════

   🔴 "INSPECTS HTTP REQUESTS for ATTACK PATTERNS!"
│
│   🧠 Network firewall vs WAF:
│   ├── 🔥 Network FW: L3/L4 (IP, port, protocol) — "WHO connects?"
│   └── 🌐 WAF:        L7 (HTTP content)       — "WHAT they're sending?"
│
│   💡 "WAF ඔබේ apps TARGET කරනවා, ඔබේ network එක නොවේ!"
│   ═══════════════════════════════════════════════════════════════════
> ```

## 10.1 🔴 Inspects HTTP Requests

```
   🌐 HOW A WAF INSPECTS — 4 PHASES! 🌐
   ═══════════════════════════════════════════════════════════════════

   👤 Browser ──▶ 🔥 Firewall ──▶ 🌐 WAF ──▶ 🖥️ Web Server
                    (L3/L4)     (L7 deep!)      (app)
│
│   🌐 WAF analyses:
│   ├── 📋 REQUEST headers (Host, User-Agent, Referer)
│   ├── 🔍 URL & query parameters
│   ├── 🍪 Cookies
│   ├── 📦 Request BODY (form data, JSON, XML!)
│   ├── 📎 File uploads
│   └── 🔢 Protocol compliance (HTTP version, headers present!)
│
│   🎯 Then: ALLOW ✅ or BLOCK ❌ based on rules/OWASP patterns
│   ═══════════════════════════════════════════════════════════════════
> ```

## 10.2 🔴 Blocks OWASP Risks

> ### 🔴 **"Blocks OWASP risks: SQL injection, cross-site scripting, and more."**

```
   🔴 WAF BLOCKS OWASP RISKS! 🔴
   ═══════════════════════════════════════════════════════════════════

   🧠 OWASP = Open Web Application Security Project (top 10! 🟣)
│
│   ┌───────────────────────────────┬─────────────────────────────┐
│   │ 💉 SQL INJECTION (SQLi)       │ 🎭 XSS (Cross-Site Scripting)│
│   ├───────────────────────────────┼─────────────────────────────┤
│   │ Normal:                        │ Normal:                     │
│   │ /user?id=5                    │ /search?q=books             │
│   │                                │                             │
│   │ Attack:                        │ Attack:                     │
│   │ /user?id=5' OR '1'='1          │ /search?q=<script>steal()   │
│   │                                │          </script>          │
│   │ 😱 Returns ALL user data!      │ 😱 Steals cookies! Sessions! │
│   │                                │                             │
│   │ 🌐 WAF: detects quotes/OR →    │ 🌐 WAF: detects <script> →  │
│   │    BLOCK! ✅                    │    BLOCK! ✅                 │
│   └───────────────────────────────┴─────────────────────────────┘
│
│   ┌───────────────────────────────┬─────────────────────────────┐
│   │ 📂 Path Traversal              │ 🕸️ SSRF                    │
│   ├───────────────────────────────┼─────────────────────────────┤
│   │ /file?name=../../etc/passwd   │ /fetch?url=http://internal  │
│   │ 😱 Reads server files!        │ 😱 Reaches internal network!│
│   └───────────────────────────────┴─────────────────────────────┘
│
│   📚 OTHERS WAF BLOCKS: command injection, file upload abuse,
│      broken authentication, XXE, CSRF... 🟣
│   ═══════════════════════════════════════════════════════════════════
> ```

## 10.3 🔵 Virtual Patching

> ### 🔵 **"Virtual patching: shields a known flaw until developers can fix it."**

```
   🔵 VIRTUAL PATCHING — "Temporary SHIELD!"
   ═══════════════════════════════════════════════════════════════════

   🔵 "SHIELDS A KNOWN FLAW until DEVELOPERS CAN FIX IT!"
│
│   ⏱️ THE PROBLEM: CVE published → devs need WEEKS to patch
│   😱 In those weeks, apps are EXPOSED!
│
│   💡 SOLUTION: WAF blocks the exploit pattern NOW! 🛡️
│
│   📅 Timeline:
│   ├── Day 0:  🔍 CVE-2026-1234 published (SQLi in app!)
│   ├── Day 0:  🌐 WAF rule created — blocks the attack pattern! ✅
│   ├── Day 7:  👨‍💻 Developers fix the real bug
│   ├── Day 30: 🌐 App updated + deployed
│   └── Day 30+: 🌐 Virtual patch rule can be relaxed
│
│   🛡️ "VIRTUAL = the fix isn't in the code, it's in the WAF! 🧙"
│   ⏱️ "Br buys TIME while devs do the REAL fix! ⏱️"
│   ═══════════════════════════════════════════════════════════════════
> ```

## 10.4 🟢 At the Edge — CDN / Reverse Proxy

> ### 🟢 **"At the edge: often delivered as part of a CDN or reverse proxy."**

```
   🟢 "AT THE EDGE — OFTEN DELIVERED AS PART OF A CDN or REVERSE PROXY!"
   ═══════════════════════════════════════════════════════════════════

   👥 Users ──▶ ☁️ CDN Edge (WAF included!) ──▶ 🖥️ Origin servers
                │
│
│   🎯 "ALL IN ONE place! WAF + DDoS protection + caching + TLS!"
│
│   ┌──────────────────────────────────────────────────────┐
│   │ ☁️ CDN EDGE NODE                                     │
│   │ ├── 🛡️ WAF (OWASP blocking!)                        │
│   │ ├── 💥 DDoS protection (W7! ✅)                      │
│   │ ├── ⚡ Caching (faster!)                             │
│   │ ├── 🔐 TLS termination (W8.1! ✅)                    │
│   │ └── 📊 Analytics                                    │
│   └──────────────────────────────────────────────────────┘
│
│   ✅ WAF = "one place to protect ALL your apps!"
│   💡 "Origin servers ට direct access block කරන්න!
│      (only the CDN IP allowed! 🔒)" — prevents bypass!
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **📋 WAF types (ඔබට ඕන!):**
> | 🟢 Type | 🟢 How | 🟢 Pros | 🟢 Cons |
> |---|---|---|---|
> | 🌐 **Reverse proxy WAF** | standalone before servers | 🔍 sees app data, flexible | 🔴 adds latency |
> | ☁️ **Cloud/CDN WAF** | Cloudflare, AWS WAF | ⚡ fast, DDoS included | 🟡 vendor lock-in |
> | 📚 **Embedded WAF** | in app framework | 🟢 deep app context | 🔴 per-app work |
> | 🧬 **ModSecurity/WAF** | OSS, on Apache/Nginx | 💰 free, customisable | 🔴 needs tuning |
>
> 🟣 **WAF vs RASP (bonus!):** RASP (Runtime Application Self-Protection) runs **inside the app**, sees **logic/decrypted data** — WAF is at edge, sees raw HTTP. 🟣 Best = both.

---

# Part 11: 🔍 Content Filtering & DLP

> ### 🔴 **"Content filtering: block malicious or policy-violating websites."**
> ### 🔴 **"URL & DNS filtering: stop connections to known-bad domains EARLY."**
> ### 🔴 **"Data Loss Prevention: DETECT and BLOCK sensitive data LEAVING the organisation."**
> ### 🔵 **"Channels: watch EMAIL, WEB UPLOADS, and REMOVABLE MEDIA."**

```
   🔍 CONTENT FILTERING & DLP — 2 TOOLS! 🔍
   ═══════════════════════════════════════════════════════════════════

   🔍 CONTENT FILTERING → block bad SITES
   🛡️ DLP                → block bad DATA
   ═══════════════════════════════════════════════════════════════════
```

## 11.1 🔍 Content & URL/DNS Filtering

> ### 🔴 **"Content filtering: block malicious or policy-violating websites."**
> ### 🔴 **"URL & DNS filtering: stop connections to known-bad domains EARLY."**

```
   🔍 CONTENT FILTERING — "BLOCK BAD SITES!"
   ═══════════════════════════════════════════════════════════════════

   🔴 "BLOCK MALICIOUS or POLICY-VIOLATING WEBSITES!"
│
│   📂 Categories blocked:
│   ├── 🦠 Malware/phishing (malware.com, phishing-kit.xyz)
│   ├── 🎰 Gambling, 🍷 Adult content
│   ├── 💼 Job/finance scam sites
│   └── 🕐 Social media during work hours (policy!)
│
│
│   🌐 URL & DNS FILTERING — "STOP IT EARLY!"
   ═══════════════════════════════════════════════════════════════════
│
│   🔴 "STOP CONNECTIONS to KNOWN-BAD DOMAINS EARLY!"
│
│   👤 Nimal types "bank-verify.xyz" (phishing!)
│          │
│          ▼
│      📡 DNS FILTER (the EARLY checkpoint!):
│          ├── 🔍 "known-bad? YES!"
│          ├── 🛑 BLOCK! (never even resolved!)
│          └── 🚨 LOG + ALERT (phishing attempt!)
│
│   💡 "DNS level එකේම block කරනවා — connection එකම
│      establish වෙන්නේ නැත! 🚫 ඉතින් FAST + SAFE!"
│
│   📊 Filtering methods:
│   ├── 📋 **Blocklist** — known-bad domains
│   ├── ✅ **Allowlist** — only approved sites
│   ├── 🔍 **Category/heuristic** — ML-based
│   ├── ⏰ **Time-based** — social media after 6pm only
│   └── 👤 **Per-user** — different rules per person/role
│   ═══════════════════════════════════════════════════════════════════
> ```

## 11.2 🛡️ DLP

> ### 🔴 **"Data Loss Prevention: detect and block sensitive data LEAVING the organisation."**

```
   🛡️ DLP — DATA LOSS PREVENTION! 🛡️
   ═══════════════════════════════════════════════════════════════════

   🔴 "DETECT and BLOCK SENSITIVE DATA LEAVING the ORGANISATION!"
│
│   🧒 Analogy: "Bank එකට notes ගන්න යනේ බලනවා!
│      💵 වැඩි money ගියොත් 🚨 ALARM!
│      ඒක තමයි DLP! (data එක out වෙනවද check!)"
│
│   💡 "Firewall එක බලන්නේ TRAFFIC එක (bytes)
│      DLP බලන්නේ CONTENT එක (data meaning!) 🔍"
│   ═══════════════════════════════════════════════════════════════════
> ```

```
   🛡️ DLP — 3 CHANNELS! 🛡️
   ═══════════════════════════════════════════════════════════════════

   🔵 "CHANNELS: WATCH EMAIL, WEB UPLOADS, and REMOVABLE MEDIA!"
│
│   ┌──────────────────────────────────────────────────────┐
│   │ 📧 CHANNEL 1 — EMAIL                                  │
│   │    📤 Nimal emails 50,000 customer records to         │
│   │       personal Gmail! 😱                              │
│   │    🔍 DLP: detects SSN/PAN patterns → 🚫 BLOCK/quarantine│
│   │                                                       │
│   │ 🌐 CHANNEL 2 — WEB UPLOADS                            │
│   │    📤 Nimal uploads database.sql to personal Drive!   │
│   │    🔍 DLP: "SQL dump detected" → 🛑 BLOCK!            │
│   │                                                       │
│   │ 💾 CHANNEL 3 — REMOVABLE MEDIA                        │
│   │    💾 Nimal copies 2GB to a USB stick!                │
│   │    🔍 DLP on endpoint: → 🚫 BLOCK + 🔔 ALERT          │
│   │                                                       │
│   │ 🖨️ ALSO: 📝 printing, 💬 chat/Teams, ☁️ cloud storage │
│   └──────────────────────────────────────────────────────┘
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **📋 DLP workflow (ඔබට ඕන!):**
> ```
│
│    🔍 ① DISCOVER — find where sensitive data LIVES
│          📊 scan files, DBs, emails for labels/patterns
│
│    📋 ② CLASSIFY — label data (Public/Internal/Confidential/Restricted)
│          🏷️ "This = customer PII → RESTRICTED!"
│
│    🛡️ ③ PROTECT — apply controls by label
│          🔐 encrypt, 🛑 block, ✏️ redact, 👁️ monitor
│
│    🔔 ④ RESPOND — alert & act on violations
│          📧 alert manager, 📊 log incident, 🔒 revoke access
│    ═══════════════════════════════════════════════════════════════════
>
│    🟣 CONTEXT: DLP බොහෝ teams ට painful 😩 — over-blocking
│       legitimate business! ඒ නිසා ඔබට DISCIPLINE (training)
│       + RIGHT balance ඕන! 🟣
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **📊 Content filtering vs DLP (compare!):**
> | 🟢 Aspect | 🔍 **Content/URL filtering** | 🛡️ **DLP** |
> |---|---|---|
> | **Blocks** | 🌐 websites/URLs | 📁 **data** leaving |
> | **Focus** | 🔍 where you GO | 📊 **what** you send |
> | **Direction** | 🚫 outbound destination | 🚫 **outbound content** |
> | **Inspects** | URL, DNS, page content | file content, patterns, labels |
> | **Fireswall-like?** | 🟢 yes (destination) | 🟡 no (content-aware) |
> | **Example** | 🚫 malware.com | 🚫 customer SSNs in email |

---

# Part 12: 🛡️ Zero Trust Architecture

> ### 🔴 **"'Never trust, always verify' — WHETHER INSIDE the NETWORK or OUT."**
> ### 🔴 **"Trust is NEVER ASSUMED by LOCATION — every request is AUTHENTICATED and AUTHORISED."**
> ### 🔴 **3 steps: Request → Verify (identity · device · context) → Access (least privilege).**

```
   🛡️ ZERO TRUST — "NEVER TRUST, ALWAYS VERIFY!" 🛡️
   ═══════════════════════════════════════════════════════════════════

   🔴 "'NEVER TRUST, ALWAYS VERIFY' — WHETHER INSIDE or OUT!"
│
│   🧠 The big idea: 🔒 ඔබ INSIDE network එකට ආවත් TRUST කරන්නේ නැත!
│      🏢 "Attacker in your office? Still verified!"
│      🏠 "Home? Remote? Still verified!"
│      📍 LOCATION MEANS NOTHING! 🚫
│   ═══════════════════════════════════════════════════════════════════
```

## 12.1 🧠 The Problem Zero Trust Solves

```
   ❌ OLD "TRUSTED NETWORK" MODEL (perimeter security!)
   ═══════════════════════════════════════════════════════════════════

      🧱 Perimeter (firewall)
   ┌────────┴────────┐
   │  🏠 TRUSTED INSIDE        │ 😱 "Inside = safe!"
   │  ├── 👤 Users              │ 😱 But: insider threats!
   │  ├── 🖥️ Servers           │ 😱 But: once breached, attacker
   │  └── 📱 BYOD               │    MOVES FREELY! 💀 lateral!
   └───────────────────────────┘
        😈 "Attacker breaches the edge → now they're 'trusted'!"
│
│   🧒 Analogy: "Bank එකක ගාර ඉණිමාවන් ගැන විශ්වාසය!
│      ඒත් ගාරට එන්න කලින් CHECK කරන්න ඕන!
│      'ඔබ ගාරට ආවත් verify කරනවා!' = ZERO TRUST ✅"
│   ═══════════════════════════════════════════════════════════════════
```

## 12.2 🔄 The 3-Step Flow

```
   🛡️ ZERO TRUST — REQUEST → VERIFY → ACCESS! 🛡️
   ═══════════════════════════════════════════════════════════════════

   ① 📨 Request (user or device)
   ② 🔍 Verify (identity · device · context)
   ③ 🔓 Access (least privilege)
   ═══════════════════════════════════════════════════════════════════
```

```
   🛡️ ZERO TRUST FLOW — ඔබේ diagram එකම! 🎯
   ═══════════════════════════════════════════════════════════════════

   ① 📨 REQUEST — user or device!
   ═══════════════════════════════════════════════════════════════════
      👤 Nimal opens fileserver.northwind.lk from home
      📨 request + credentials + device cert
│
│
│   ② 🔍 VERIFY — identity · device · context!
   ═══════════════════════════════════════════════════════════════════
      ┌──────────────────────────────────────────────────────┐
      │ 👤 WHO?      → 🆔 MFA! valid? role?                 │
      │                "Nimal = Finance, MFA ✅"              │
      │ 💻 WHAT?     → 📱 device posture? certificate?      │
      │                "Managed laptop, patched, EDR ✅"       │
      │ 📍 WHERE?    → 🌐 location? geofenced? unusual?     │
      │                "Home (expected) ✅"                   │
      │ ⏰ WHEN?     → 🕐 time? odd hours?                    │
      │                "9AM Monday ✅"                         │
      │ 📶 HOW?      → 📡 network? device health? risk score?│
      │                "Low risk ✅"                           │
      │ 📊 RISK      → 📊 overall score → allow/block/challenge│
      │ └──────────────────────────────────────────────────────┘
│
│      📊 "Signals" collected & evaluated (continuous!)
│      🔴 NOT just "inside/outside" — it's CONTEXT!
│
│
│   ③ 🔓 ACCESS — least privilege!
   ═══════════════════════════════════════════════════════════════════
      ✅ Request allowed → 📁 Finance share ONLY
      │                   ⏱️ just-in-time, short session!
      │                   📊 every action logged
│
│      ❌ Denied/challenged:
│      ├── 🛑 blocked entirely
│      ├── 🔐 step-up MFA required
│      ├── 🖥️ device must be patched first (NAC!)
│      └── 📱 only read-only / limited apps
│
│   🔴 "TRUST IS NEVER ASSUMED BY LOCATION — EVERY REQUEST
│       IS AUTHENTICATED AND AUTHORISED!" 🔴
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧠 "Every request" — modern microservices version (🟣 bonus!):**
> ```
│
│    💬 Service-to-service (East-West!) also verified!
│
│    ┌──────────┐  mTLS + token   ┌──────────┐
│    │ 🖥️ svc1  │◀───────────────▶│ 🖥️ svc2  │
│    └──────────┘  (both verify!) └──────────┘
│
│    🔐 "Never trust in transit" — encrypt + authenticate EVERY hop!
│    🔗 W8.1 mTLS (Part 8.3) + PKI (Part 16) = Zero Trust foundation! ✅
│    ═══════════════════════════════════════════════════════════════════
> ```

## 12.3 🔴 5 Zero Trust Principles

> ### 🔴 **"Verify explicitly: authenticate and authorise every single request."**
> ### 🔴 **"Least privilege: grant the minimum access, just in time."**
> ### 🔴 **"Assume breach: design as if attackers are already inside."**
> ### 🔴 **"Microsegment: tiny zones so a breach cannot spread laterally."**
> ### 🔴 **"Continuous checks: re-evaluate trust from device health and context."**

```
   🔴 5 ZERO TRUST PRINCIPLES! 🔴
   ═══════════════════════════════════════════════════════════════════

   ① ✅ VERIFY EXPLICITLY    — every single request!
   ② 🔑 LEAST PRIVILEGE      — minimum access, just in time!
   ③ 😈 ASSUME BREACH        — as if attackers are INSIDE!
   ④ 🔬 MICROSEGMENT         — tiny zones, no lateral spread!
   5️⃣ 🔄 CONTINUOUS CHECKS   — re-evaluate from health & context!
   ═══════════════════════════════════════════════════════════════════
```

### ① ✅ Verify Explicitly

> ### 🔴 **"Verify explicitly: authenticate and authorise every single request."**

```
   ✅ "VERIFY EXPLICITLY — EVERY SINGLE REQUEST!"
   ═══════════════════════════════════════════════════════════════════

   ❌ Traditional: "logged in once → session for 8 hours"
   ✅ Zero Trust: "prove it AGAIN for EVERY request! 🔁"
│
│   🔑 MECHANISMS:
│   ├── 🆔 MFA/SSO (W8.1 Part 16!)
│   ├── 📜 Short-lived tokens (JWT! ⏱️ 15 min)
│   ├── 💻 Device certificates (mTLS/PKI!)
│   ├── 🚪 802.1X + NAC (W8.1 Part 14!)
│   └── 📊 Risk-based (conditional access!)

   🧠 "Token expires → re-authenticate → verify AGAIN! 🔁"
   ═══════════════════════════════════════════════════════════════════
> ```

### ② 🔑 Least Privilege

> ### 🔴 **"Least privilege: grant the minimum access, JUST IN TIME."**

```
   🔑 "LEAST PRIVILEGE — MINIMUM ACCESS, JUST IN TIME!"
   ═══════════════════════════════════════════════════════════════════

   🔗 W4 connection: least privilege = foundation of access control!
│
│   ⏱️ "JUST IN TIME (JIT)" = temporary elevation!
│   ═══════════════════════════════════════════════════════════════════
│   👤 Nimal: "I need admin rights for 30 minutes to fix a bug."
│
│   ❌ OLD: 🛑 permanent admin (privilege creep! forever!)
│   ✅ NEW: ⏱️ approved for 30 min, then AUTO-EXPIRED! 🔄
│
│   💡 "Permanent admin = permanent risk! (W4 lesson! 🛡️)"
│
│   🎯 Least privilege implementation:
│   ├── 🎯 Role-based (RBAC — W4!)
│   ├── ⏱️ Time-bound access (JIT!)
│   ├── 🔐 Just enough (not full admin!)
│   └── 📊 Logged & reviewed!
│   ═══════════════════════════════════════════════════════════════════
> ```

### ③ 😈 Assume Breach

> ### 🔴 **"Assume breach: design as if attackers are already INSIDE."**

```
   😈 "ASSUME BREACH — DESIGN AS IF ATTACKERS ARE ALREADY INSIDE!"
   ═══════════════════════════════════════════════════════════════════

   🧒 Analogy: "Fire drill! 🔥 ඔබ assume කරනවා ගින්නක් ඇති
│      කියලා design කරනවා — exit signs, alarms, sprinklers!
│      ඔබ assume කරන්නේ ගින්නක් නැති කියලා නොවේ!"
│
│   🛡️ "Assume breach" කියන්නේ:
│   ├── 🔬 **Microsegmentation** — limit spread!
│   ├── 🔑 **MFA everywhere** — stolen creds insufficient!
│   ├── 👁️ **Continuous monitoring** — catch them fast!
│   ├── 📊 **Assume lateral movement** — encrypt east-west!
│   ├── 🔒 **Least privilege** — limited blast radius!
│   └── ⏱️ **Short sessions** — less time to operate!
│
│   💡 "Zero Trust ASSUMES compromise and contains it! 🧱"
│   ═══════════════════════════════════════════════════════════════════
> ```

### ④ 🔬 Microsegment

> ### 🔴 **"Microsegment: tiny zones so a breach CANNOT SPREAD LATERALLY."**

```
   🔬 MICROSEGMENT — "TINY ZONES, NO LATERAL SPREAD!"
   ═══════════════════════════════════════════════════════════════════

   🔴 "TINY ZONES so a BREACH CANNOT SPREAD LATERALLY!"
│
│   🔗 W8.1 Part 11.4 connection: MICROSEGMENTATION! ✅
│
│   🏗️ VLAN 1 zone (coarse) vs microsegment (fine!):
│   ═══════════════════════════════════════════════════════════════════
│   ┌──────────────────────────────────────────────────────┐
│   │ 🏗️ COARSE (traditional VLAN):                        │
│   │ [user1][user2][user3]...[user99]  ← all VLAN 10     │
│   │ 😱 user1 infected → reaches user2-99 (same VLAN!)   │
│   │                                                       │
│   │ 🔬 FINE (microsegmentation):                        │
│   │ [user1] | [user2] | [user3] | ... [user99]          │
│   │    🔒        🔒        🔒                🔒         │
│   │ 😱 user1 infected → REACHES NOTHING! 🛡️            │
│   └──────────────────────────────────────────────────────┘
│
│   🛡️ POLICY-DRIVEN:
│   ├── 📋 "user1 → can talk to payroll ONLY"
│   ├── 📋 "user2 → can talk to leave mgmt ONLY"
│   └── 📋 "user1 → user2 = DENIED by default!"
│   ═══════════════════════════════════════════════════════════════════
> ```

### ⑤ 🔄 Continuous Checks

> ### 🔴 **"Continuous checks: re-evaluate trust from device health and context."**

```
   🔄 "CONTINUOUS CHECKS — RE-EVALUATE TRUST!"
   ═══════════════════════════════════════════════════════════════════

   🔴 "Re-evaluate trust FROM DEVICE HEALTH and CONTEXT!"
│
│   ❌ "ONE-TIME auth": connect → trusted for 8 hours
│   ✅ "CONTINUOUS": re-check every few minutes! 🔄
│
│   📅 Timeline of a session:
│   ═══════════════════════════════════════════════════════════════════
│   09:00  ✅ login — MFA, managed device, home IP → ALLOW
│   09:15  ✅ re-check — all good → CONTINUE
│   09:30  ⚠️ AV definitions out of date! → 📢 NOTIFY user
│   09:45  ❌ device goes ROOTKITED (EDR alert!) → 🚨 SESSION TERMINATED!
│          🔒 access REVOKED immediately!
│   09:46  📱 MFA challenge on next login + device quarantined
│
│   💡 "Trust is a LEASE, not a PERMANENT state! 🔄
│      Conditions change → re-evaluate AUTOMATICALLY!"
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🔴 5 Principles — EXAM TABLE (exact source wording!):**
> | # | 🟢 Principle | 🟢 Wording | 🟢 Practical meaning |
> |---|---|---|---|
> | 1️⃣ | ✅ **Verify explicitly** | "**authenticate and authorise every single request**" | 🔁 no session trust; re-verify |
> | 2️⃣ | 🔑 **Least privilege** | "grant the **minimum access, just in time**" | ⏱️ JIT temporary elevation |
> | 3️⃣ | 😈 **Assume breach** | "design as if **attackers are already inside**" | 🧱 contain by design |
> | 4️⃣ | 🔬 **Microsegment** | "**tiny zones** so a breach **cannot spread laterally**" | 🎯 per-workload policy |
> | 5️⃣ | 🔄 **Continuous checks** | "**re-evaluate trust** from **device health and context**" | 📊 adaptive access |
>
> 🟣 **🧠 NIST SP 800-207 "Zero Trust Architecture" (🟣 terminology!):**
> ```
│
│    📜 "Zero Trust" term was COINED by FORRESTER (2010)! 🟣
│    📜 NIST standard: SP 800-207 (2020) 🟣
│    🧠 Related: BeyondCorp (Google) — device-aware access! 🟣
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 13: 🏗️ Bringing It Together — The Full Defence Lifecycle

> ### 🔴 **"The two parts combine into ONE CONTINUOUS, LAYERED DEFENCE."**
> ### 🔴 **"Prevention, containment, detection, response, and verification — WORKING AS ONE."**

```
   🏗️ BRINGING IT TOGETHER — 5 STAGES! 🏗️
   ═══════════════════════════════════════════════════════════════════

   🛡️ PREVENT   → firewall, VPN, NAC
   📦 CONTAIN   → segmentation
   👁️ DETECT    → IDS / SIEM
   🚨 RESPOND   → EDR / SOC
   ✅ VERIFY    → zero trust
   ═══════════════════════════════════════════════════════════════════
   🔴 "WORKING AS ONE!" 🔴
   ═══════════════════════════════════════════════════════════════════
```

```
   🏗️ THE FULL LIFECYCLE — ඔබේ diagram එකම! 🎯
   ═══════════════════════════════════════════════════════════════════

   😈 ATTACKER
       │ 💀 attack starts
       ▼
   ┌──────────────────────────────────────────────────────┐
   │ 🛡️ ① PREVENT                                         │
   │    🔥 firewall | 🆕 VPN | 🚪 NAC                      │
   │    🎯 "Attack NEVER gets in! (or heavily limited)"     │
   └───────────────────┬──────────────────────────────────┘
                       │ 😈 some get through (assume breach!)
                       ▼
   ┌──────────────────────────────────────────────────────┐
   │ 📦 ② CONTAIN                                         │
   │    🏗️ segmentation | 🧱 DMZ | 🔬 microsegmentation    │
   │    🎯 "Limit the BLAST RADIUS! 🧱"                    │
   └───────────────────┬──────────────────────────────────┘
                       │ attacker inside
                       ▼
   ┌──────────────────────────────────────────────────────┐
   │ 👁️ ③ DETECT                                          │
   │    👁️ IDS/IPS | 📊 SIEM | 🧠 behaviour               │
   │    🎯 "SPOT IT FAST! ⏱️ (minimise dwell time)"        │
   └───────────────────┬──────────────────────────────────┘
                       │ alert!
                       ▼
   ┌──────────────────────────────────────────────────────┐
   │ 🚨 ④ RESPOND                                         │
   │    💻 EDR | 🏢 SOC | 🤖 SOAR | 🔄 IR process          │
   │    🎯 "CONTAIN, ERADICATE, RECOVER! 🔨"                │
   └───────────────────┬──────────────────────────────────┘
                       │ fixed? restore access carefully
                       ▼
   ┌──────────────────────────────────────────────────────┐
   │ ✅ ⑤ VERIFY                                          │
   │    🛡️ zero trust | 🔄 continuous checks              │
   │    🎯 "EVERY request verified — always! 🔐"            │
   └───────────────────┬──────────────────────────────────┘
                       │
                       └──▶ 🔁 FEEDBACK LOOP: lessons learned
                            → strengthen PREVENTION! 🔄
   ═══════════════════════════════════════════════════════════════════
> ```

> 🧠 **🎯 The key insight (exam-worthy!):**
> ```
│
│    🏗️ මේක CYCLE එකක් නොවේ — LINE එකක් නොවේ!
│    🔄 ඒක CONTINUOUS LOOP එකක්!
│
│    📚 Lessons learned (Part 6 ⑥!) → strengthens PREVENT
│       ↓
│    🛡️ Better prevention → less reaches CONTAIN
│       ↓
│    👁️ Fewer reach DETECT → faster RESPOND
│       ↓
│    ✅ Better VERIFY → more caught early
│       ↓
│    📚 Better lessons learned 🔁
│
│    🧒 "ඔබ PERFECT වෙන්න try කරනවා, PERFECT නැතුව
│       IMPROVE වෙනවා — that's the mindset!" 📈
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **📋 Tool → Stage mapping (exam table!):**
> | 🟢 Stage | 🟢 Tools | 🟢 W8.1/W8.2 Part |
> |---|---|---|
> | 🛡️ **Prevent** | 🔥 firewall, NGFW, 🆕 VPN, 🌐 IPsec, 🔐 TLS, 🐚 SSH | W8.1 P2-P10 |
> | 🛡️ **Prevent** | 🚪 NAC/802.1X, 📶 WPA3, 📜 WAF, 📧 SPF/DKIM/DMARC | W8.1 P14-16, W8.2 P8-P11 |
> | 📦 **Contain** | 🏗️ VLANs, 🧱 DMZ, 🔄 proxies, 🔬 microsegmentation | W8.1 P11-P13 |
> | 👁️ **Detect** | 👁️ IDS (signature/anomaly/behaviour), 🍯 honeypots | W8.2 P2-P4 |
> | 👁️ **Detect** | 📊 SIEM (aggregation/correlation/alerting) | W8.2 P5 |
> | 🚨 **Respond** | 💻 EDR, 🏢 SOC, 🤖 SOAR, 🔄 IR process | W8.2 P6-P7 |
> | 🚨 **Respond** | 📦 containment (isolation), 🔍 investigation | W8.2 P6-P7 |
> | ✅ **Verify** | 🛡️ Zero Trust (5 principles), 🔄 continuous checks | W8.2 P12 |
> | 🔍 **Support** | 🔍 content filtering, 🛡️ DLP | W8.2 P11 |

---

# Part 14: 🎯 Part 2 — Key Takeaways

> ### 🔴 **"Assume breach: detection and response matter AS MUCH AS prevention."**
> ### 🔴 **"See everything: SIEM and EDR give the visibility NEEDED to act."**
> ### 🔴 **"Secure content: email and web are THE MOST COMMON entry points."**
> ### 🔴 **"Zero trust: verify every request, everywhere, every time."**
> ### 🔵 *"Next lecture: Virtual Private Networks."*

## 🟢 4 Key Takeaways (EXACT source wording!)

```
   🎯 KEY TAKEAWAYS — PART 2
   ═══════════════════════════════════════════════════════════════════

   ① 😈 ASSUME BREACH
      "Detection and response matter AS MUCH AS prevention!"
│
│   ② 👁️ SEE EVERYTHING
      "SIEM and EDR give the VISIBILITY NEEDED to act!"
│
│   ③ 📧🌐 SECURE CONTENT
      "Email and web are THE MOST COMMON ENTRY POINTS!"
│
│   ④ 🛡️ ZERO TRUST
      "Verify EVERY request, EVERYWHERE, EVERY TIME!"
│
│   ⑤ ⏭️ NEXT LECTURE: Virtual Private Networks! 🆕
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🧠 4 takeaways ගේ connection (W7 + W8.1!):**
> ```
│
│   ① 😈 ASSUME BREACH
│      📅 W8.2 P1: "No control is perfect — assume some get through"
│      🛡️ → W8.1's segmentation + W8.2's zero trust "assume breach"!
│
│   ② 👁️ SEE EVERYTHING
│      📅 W8.2 P1: "You cannot defend what you cannot see"
│      📊 SIEM (visibility across network) + 💻 EDR (visibility on endpoint)
│      🔗 = the ANSWER to W7's "blind spots" (encrypted traffic, cloud)!
│
│   ③ 📧🌐 SECURE CONTENT
│      📅 W7: phishing, DNS poisoning, evil twin were all content attacks
│      🛡️ W8.2: SPF/DKIM/DMARC (email) + WAF (web) + filtering/DLP (content)
│
│   ④ 🛡️ ZERO TRUST
│      📅 W8.1: "strong auth underpins everything" + microsegmentation
│      📅 W8.2: formalise into Zero Trust architecture (5 principles!)
│      🧠 = the MODERN evolution of everything from W8.1! 🔄
│
│   ═══════════════════════════════════════════════════════════════════
> ```

## 🎓 Mnemonics

```
   🎓 MEMORY AIDS — WEEK 8.2!
   ═══════════════════════════════════════════════════════════════════

   👁️🛡️ IDS vs IPS:
   🧠 **"IDS = Idsay/See (out-of-band) | IPS = I-P-S-top (inline)"**
   🧠 simpler: **"IDS = Alert (out-of-band) | IPS = Action (inline)"**
│
│
│   🔍 3 DETECTION METHODS:
   🧠 **"S A B"** = **S**ignature (known) | **A**nomaly (odd) | **B**ehaviour (learn)
│
│
│   📊 SIEM 5 FUNCTIONS:
   🧠 **"A C A R A"** = **A**ggregation | **C**orrelation | **A**lerting |
                          **R**etention | **A**utomation (SOAR)
│
│
│   🔄 IR 6 PHASES:
   🧠 **"P D C E R L"** = **P**repare | **D**etect | **C**ontain |
                            **E**radicate | **R**ecover | **L**earn
│
│
│   💻 AV → EDR → XDR:
   🧠 **"File → Behaviour → Everything"** 📝 🧠 🌐
│
│
│   🔄 EDR FLOW:
   🧠 **"D I C R"** = **D**etect | **I**nvestigate | **C**ontain | **R**emediate
│
│
│   📜 EMAIL AUTH:
   🧠 **"SPF-DKIM-DMARC"** = **"Sender (who) → Signature (tamper) → Policy (fail)"**
│
│
│   🛡️ ZERO TRUST 5 PRINCIPLES:
   🧠 **"V L A M C"** = **V**erify | **L**east privilege | **A**ssume breach |
                          **M**icrosegment | **C**ontinuous checks
│
│
│   🏗️ FULL LIFECYCLE:
   🧠 **"P C D R V"** = **P**revent | **C**ontain | **D**etect | **R**espond | **V**erify
│      = **"Prevent–Contain–Detect–Respond–Verify"** ✅
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 15: ❓ Self-Check Questions

> ### 🟢 **ඔබේම පරීක්ෂා කරන්න! — Answers Part 16 හි තියෙනවා!**

## 📝 Level 1: Basic Understanding

**Q1.** Why is **prevention not enough**? Give the lecture's 4 reasons.

**Q2.** What is **dwell time** and why does it matter?

**Q3.** What is the difference between an **IDS** and an **IPS**? In what mode does each operate?

**Q4.** Name the **3 detection methods** and describe each in one line.

**Q5.** What is a **honeypot**? Why are its alerts "high-signal"?

**Q6.** What is **deception technology**? Give two examples of decoy items.

**Q7.** What does **SIEM** stand for, and what are its 5 core functions?

**Q8.** What is a **SOC** and what are the 6 phases of the **IR process**?

**Q9.** What is the difference between **AV**, **EDR**, and **XDR**?

**Q10.** What are the **4 email security threats** covered in the lecture?

**Q11.** What does **SPF**, **DKIM**, and **DMARC** each do?

**Q12.** What is a **WAF** and what is **virtual patching**?

**Q13.** What does **DLP** protect, and name the **3 channels** it watches.

**Q14.** What is the **Zero Trust** motto, and what are its 5 principles?

## 📝 Level 2: Comparison & Application

**Q15.** Compare IDS and IPS across 3 dimensions, including the cost of inline deployment.

**Q16.** Compare **signature**, **anomaly**, and **behaviour** detection. Which finds zero-days and which has the lowest false positives?

**Q17.** Explain how **correlation** in a SIEM reveals attacks that no single device would notice. Give a concrete 3-event example.

**Q18.** Compare **WPA2-PSK** and **WPA3-Enterprise** in the context of a company of 100 employees.

**Q19.** How do **SPF**, **DKIM**, and **DMARC** work together? What happens if SPF passes but DKIM fails and DMARC is `p=reject`?

**Q20.** Compare **content filtering** with **DLP**. When would each be used?

**Q21.** What is the difference between a **network firewall** and a **WAF**?

**Q22.** Compare **IR Containment** and **IR Eradication**. Why must they be separate steps?

## 📝 Level 3: Analysis & Scenario

**Q23.** Your firewall is NGFW with IPS, but an attacker still got in and stayed for 3 weeks. Which controls from this lecture would you deploy to reduce that dwell time?

**Q24.** Walk through the **EDR response flow** for a ransomware incident on a finance laptop, including what telemetry would reveal.

**Q25.** An employee receives a "URGENT: change your bank password" email. Explain step by step how SPF, DKIM, and DMARC would evaluate it, and what other controls (WAF-equivalent) protect the user.

**Q26.** A hospital wants to adopt **Zero Trust**. Which of the 5 principles is most challenging to implement and why?

**Q27.** Explain the difference between **isolation** and **powering off** an endpoint during a ransomware incident. Why does it matter?

**Q28.** Why does the lecture say "**correlation across many sources reveals attacks no single device would notice**"? Give an example where the firewall, EDR, and DNS logs each looked benign individually.

## 📝 Level 4: Design & Analysis (Hard)

**Q29.** Design a **full defence lifecycle** (Prevent → Contain → Detect → Respond → Verify) for a university using tools from both W8.1 and W8.2. Map each stage to specific tools.

**Q30.** A company has only budget for one new tool. Should it be a **SIEM**, an **EDR**, a **WAF**, or a **NAC**? Justify your choice with reference to the lecture's key takeaways.

**Q31.** You discover via SIEM correlation that an attacker has been inside for 2 weeks, moving laterally. Using the 6 IR phases, outline your response.

**Q32.** Compare the "**assume breach**" principle with the "**perimeter**" model. Why does Zero Trust replace the traditional perimeter, and what could an organisation lose?

---

# Part 16: ✅ Answers

## 📝 Level 1 Answers

**A1.** 🔴 **Breaches happen** because **no control is perfect** — some attacks get through. 🔴 **Detect fast** — the sooner you spot an intrusion, the less the damage. 🔴 **Dwell time** — attackers lurk for weeks before acting, so long undetected = more damage. 🔴 **Visibility** — you cannot defend what you cannot see.

**A2.** 🔴 **Dwell time** is the time between an attack starting and the organisation detecting it. Attackers often **lurk for weeks** before acting, and the longer the dwell time, the **more damage** they can do (data exfiltrated, systems compromised, time to cover tracks).

**A3.** 👁️ An **IDS** watches a **copy** of traffic, is **out-of-band/passive**, and only **alerts/logs** — it **cannot block**. 🛡️ An **IPS** sits **in-line** in the traffic path and can **forward or DROP** traffic — it **blocks attacks**, at the cost of being in the path (latency/failure risk).

**A4.** 🎯 **Signature** — matches **known attacks** using known patterns. 📊 **Anomaly** — flags **unusual behaviour** compared to a baseline. 🧠 **Behaviour** — **learns normal** behaviour and spots deviations (used for insider threats).

**A5.** 🍯 A **honeypot** is a **decoy system** whose **only purpose is to be attacked**. Its alerts are "high-signal" because **nobody has any legitimate reason to touch a fake system** — so **any interaction is almost certainly malicious** (no false positives from normal users).

**A6.** 🎭 **Deception technology** scatters **decoy items as tripwires** to detect attackers. Examples: 🪤 **decoy files** (fake "salaries.xlsx" — if opened, alert) and 🔑 **decoy credentials** (fake admin passwords — if used anywhere, alert). Also honeytokens, decoy shares, honey email addresses.

**A7.** 📊 **SIEM** = **Security Information and Event Management**. Its 5 functions: 📥 **Aggregation** (collect logs), 🔗 **Correlation** (link events to reveal a single attack), 🚨 **Alerting** (prioritised alerts), 🗄️ **Retention** (store evidence for investigation/compliance), and 🤖 **Automation/SOAR** (automatic response playbooks).

**A8.** 🏢 A **SOC** (Security Operations Centre) is the **team that watches and responds around the clock**. The 6 **IR** (Incident Response) phases: 🧰 **Prepare**, 👁️ **Detect**, 📦 **Contain**, 🧹 **Eradicate**, 🔄 **Recover**, 📚 **Learn**.

**A9.** 🦠 **AV** blocks **known malware by signature**. 👁️ **EDR** records endpoint **behaviour** (telemetry) and enables **hunting and response**. 🌐 **XDR** extends detection **across endpoints, network, and cloud** for a broader, correlated view.

**A10.** 🎣 **Phishing** (fake mail luring users to reveal credentials), 🎭 **Spoofing** (forging the From address), 📎 **Malicious attachments** (delivering malware), and 💰 **Business email compromise** (fraudulent payment/wire-transfer requests).

**A11.** 📜 **SPF** publishes **which servers may send mail** for your domain. ✍️ **DKIM** **cryptographically signs** each message so **tampering shows**. 📋 **DMARC** tells receivers to **quarantine or reject** fakes and **reports abuse** back to you. Together they shut down domain spoofing.

**A12.** 🌐 A **WAF** (Web Application Firewall) **inspects HTTP requests** for attack patterns and blocks **OWASP risks** like SQL injection and XSS. **Virtual patching** uses a WAF rule to **shield a known vulnerability** until developers can deploy a real fix.

**A13.** 🛡️ **DLP** (Data Loss Prevention) **detects and blocks sensitive data leaving** the organisation. The 3 channels: 📧 **email**, 🌐 **web uploads**, and 💾 **removable media**.

**A14.** 🛡️ The motto is **"Never trust, always verify"** — whether inside or outside the network. The 5 principles: ✅ **Verify explicitly**, 🔑 **Least privilege**, 😈 **Assume breach**, 🔬 **Microsegment**, and 🔄 **Continuous checks**.

## 📝 Level 2 Answers

**A15.**
| Dimension | 👁️ IDS | 🛡️ IPS |
|---|---|---|
| **Mode** | passive, out-of-band | inline, in the path |
| **Action** | alert/log only | forward or DROP |
| **Deployment cost/risk** | 🟢 low (no impact) | 🔴 high (latency, single point of failure) |
| **Effectiveness** | detects only | detects **and** stops |

**A16.** 📊 **Anomaly** and 🧠 **behaviour** detection find **zero-days/unknown attacks** (they look for odd/deviant behaviour rather than known patterns). 🎯 **Signature** detection has the **lowest false positives** (it only matches known patterns), but misses anything unknown.

**A17.** 🔗 **Correlation** joins events from different sources that are individually benign. Example: ① the firewall log shows a **blocked outbound connection** to a known C2 IP (looks like just a blocked port scan); ② the EDR log shows the same host ran **encoded PowerShell** (looks like a normal admin script); ③ the DNS log shows the host querying a **known malicious domain** (looks like a typo). Individually none raises a strong alarm, but correlated they reveal a **beaconing host being compromised and possibly reaching out to C2** — an attack no single device would flag confidently.

**A18.** 🔑 **WPA2-PSK** uses one shared key for all 100 employees — anyone who learns it (including ex-employees and guests) can join, and revoking one person's access is impossible without changing the key for everyone. 🏢 **WPA3-Enterprise (802.1X)** gives each employee a **unique per-user login** (via RADIUS), enabling **instant revocation**, per-user accountability, and no shared secret.

**A19.** 📜 **SPF** checks the envelope sender is authorised; ✍️ **DKIM** checks the message is signed and untampered; 📋 **DMARC** checks that at least one (SPF or DKIM) **aligned with the From domain** and applies your policy. If **SPF passes but DKIM fails**, the receiver checks **alignment**: if DKIM fails and SPF aligns, DMARC may pass (SPF alone satisfies it). But if **DMARC is `p=reject`** and **neither SPF nor DKIM aligns with the From domain**, the message is **rejected and never delivered** (only a report is sent to your `rua=` address).

**A20.** 🔍 **Content filtering** blocks users from reaching **malicious or policy-violating websites** — used for web security (e.g. blocking malware sites) and policy (e.g. blocking social media). 🛡️ **DLP** blocks **sensitive data from leaving** the organisation — used to prevent data exfiltration (e.g. stopping an employee emailing customer credit-card numbers to a personal address).

**A21.** 🔥 A **network firewall** operates at **L3/L4**, controlling **who can connect** (IP, port, protocol). 🌐 A **WAF** operates at **L7**, inspecting the **HTTP content** of requests to block application attacks (SQL injection, XSS). The firewall protects the network perimeter; the WAF protects the web application logic.

**A22.** 📦 **Containment** **isolates** affected systems to **stop the spread** (e.g. network-isolating a compromised host, disabling an account). 🧹 **Eradication** **removes the root cause** (e.g. deleting the malware, patching the exploited vulnerability, resetting credentials). They must be separate because **containment stops the bleeding first** (limiting spread), and **eradication removes what was used** — doing eradication first risks re-infection if the attacker still has access.

## 📝 Level 3 Answers

**A23.** To reduce a 3-week dwell time, deploy: 👁️ **IDS/IPS** with behavioural detection (not just signatures) to spot lateral movement early; 📊 a **SIEM** to **correlate** firewall, EDR, and DNS logs and raise prioritised alerts; 💻 **EDR** on all endpoints to record behaviour and detect attacker tooling; 🏢 a **SOC** with 24/7 monitoring to investigate alerts quickly; and 🛡️ **microsegmentation/zero trust** to limit where the attacker can move once inside. The key is **behaviour-based detection plus correlation**, because signature tools missed this attack.

**A24.** 🔄 ① **Detect** — ransomware behaviour flagged (mass file encryption, shadow copy deletion, 100% CPU). 🔍 **Investigate** — the EDR telemetry shows: phishing attachment opened at 09:00, encoded PowerShell at 09:05, LSASS credential dump at 09:10, C2 beacon at 09:12, lateral movement to the file server, then shadow copies deleted and the ransomware executed. 📦 **Contain** — isolate the laptop via EDR, disable the account, isolate the file server, block the C2 domain. 🔧 **Remediate** — wipe/reimage the laptop, patch the initial access vector (the macro/phishing), force MFA, and hunt the fleet for the same indicators. The telemetry revealed **exactly what happened** and allowed the team to **undo it** (rollback/reimage).

**A25.** The email claims to be from the bank, so the receiver checks: 📜 **SPF** — does the sending IP belong to the bank's published SPF servers? (likely **fail**, attacker server not listed). ✍️ **DKIM** — is there a valid signature from the bank's domain? (**fail/absent**, attacker can't sign). 📋 **DMARC** — neither SPF nor DKIM aligns with the bank's From domain, so apply the policy: if `p=reject`, the mail is **blocked and never delivered**. If it slipped through (e.g. a permissive `p=none`), additional protections help: 📧 **email gateway** attachment sandboxing and link rewriting, 📚 **security awareness** training so the user knows the bank will never ask for a password by email, 🔑 **MFA** so a stolen password is insufficient, and 🎣 **phishing simulation** to reinforce awareness.

**A26.** 🔑 **Least privilege** is typically the most challenging because it requires **knowing what each user/job actually needs** — that needs detailed business analysis, correct **role/job mapping**, continuous policy tuning, and enforcement of **just-in-time** access. It can slow down work if over-restrictive, and under-restrictive defeats the purpose. 😈 **Assume breach** and 🔬 **microsegment** are also hard (need segmentation tooling), but the biggest organisational challenge is usually least privilege — because it requires continuous engagement with business owners to define and maintain accurate, minimal access policies.

**A27.** 🔒 **Isolation** (network cut via EDR) keeps the device **powered on and reachable to responders** but **cuts it off** from the network, so it cannot spread or exfiltrate. ⚡ **Powering off** destroys **volatile evidence** (memory-resident malware, encryption keys, network connections) and may cause **data loss** if the ransomware was mid-encryption. Therefore responders **isolate rather than power off**, preserving memory for **forensics** and avoiding abrupt data loss, while still stopping the spread.

**A28.** Each log showed a **fragment** that looked innocent: the **firewall** showed a blocked outbound connection (routine); the **EDR** showed a script running (could be a normal admin task); the **DNS** showed a domain lookup (could be a typo or ad). The **SIEM correlates** them by **time, host, and user** into a single story: "this host was blocked contacting a C2 IP, then ran a suspicious script, then resolved a related malicious domain." Because no single device had the **full picture** or the context, **only the SIEM's cross-source correlation** reveals the coordinated attack — proving that a single sensor can miss what many correlated sensors expose.

## 📝 Level 4 Answers

**A29.**
```
   🏛️ UNIVERSITY FULL DEFENCE LIFECYCLE
   ═══════════════════════════════════════════════════════════════════

   🛡️ PREVENT:
   ├── 🔥 NGFW at internet edge (W8.1 P3)
   ├── 🆕 Site-to-site IPsec VPN between campuses (W8.1 P6)
   ├── 🔐 TLS/HTTPS everywhere (W8.1 P8-P9)
   ├── 🚪 NAC/802.1X for all devices (W8.1 P14)
   ├── 📶 WPA3-Enterprise WiFi (W8.1 P15)
   ├── 📜 SPF/DKIM/DMARC for email (W8.2 P9)
   └── 🌐 WAF at the web edge (W8.2 P10)

   📦 CONTAIN:
   ├── 🏗️ VLANs: users / servers / labs / guest / management (W8.1 P11)
   ├── 🧱 DMZ for the public web/portal (W8.1 P12)
   └── 🔬 Microsegmentation for research/lab data (W8.1 P11.4)

   👁️ DETECT:
   ├── 👁️ IDS (behaviour + signature) across segments (W8.2 P2-P3)
   ├── 📊 SIEM aggregating all logs (W8.2 P5)
   └── 🍯 Honeypots for exposed services (W8.2 P4)

   🚨 RESPOND:
   ├── 💻 EDR on all endpoints (W8.2 P7)
   ├── 🏢 24/7 SOC + IR playbooks (W8.2 P6)
   └── 🤖 SOAR for auto-isolation/quarantine (W8.2 P5)

   ✅ VERIFY:
   └── 🛡️ Zero Trust: verify every request, JIT least privilege,
       microsegment, continuous device-health checks (W8.2 P12)
   ═══════════════════════════════════════════════════════════════════
```

**A30.** The best single choice is a **SIEM**. 📊 Justification from the lecture's key takeaways:
- 🔴 *"**See everything**: SIEM and EDR give the **visibility needed to act**."* Without a SIEM, the university (like many orgs) is **blind** — it cannot correlate across the firewall, endpoint, DNS, and email logs, so it suffers long **dwell times** (attacks going unnoticed for weeks).
- 🔴 *"**Assume breach**: detection and response matter **as much as prevention**."* The lecture stresses that no single control is perfect, so **visibility is the multiplier** that makes every other control's alerts actionable.
- 🛡️ A **SIEM** correlates signals from the tools it already has (firewall, EDR, DNS, email) and **prioritises alerts for the SOC**, dramatically shortening **MTTD/MTTR**. An EDR protects only endpoints; a WAF only the web app; NAC only device admission. The SIEM provides the **broadest, cross-cutting visibility** — the foundation on which detection and response depend.

**A31.**
```
   🔄 2-WEEK LATERAL MOVEMENT — IR RESPONSE
   ═══════════════════════════════════════════════════════════════════

   ① 🧰 PREPARE (hindsight — what SHOULD have existed)
      ❌ Detect took 2 weeks → alert quality/response needed improving
      🛠️ ACTION: tune SIEM rules, add behavioural detection, alert on
         lateral movement (SMB/RDP between workstations).
│
│   ② 👁️ DETECT & ANALYSE
      🔍 SIEM correlation reveals: initial phishing → creds stolen →
         RDP to server → lateral to 5 more hosts.
      📊 SCOPE: 6 hosts, 1 domain service account, ~200 records accessed.
      ⚖️ SEVERITY: P1 (data exfiltration likely!).
│
│   ③ 📦 CONTAIN (stop the spread NOW)
      ├── 🔒 EDR: isolate all 6 affected hosts
      ├── 🔑 Disable the compromised service account, force password reset
      ├── 🔥 Block the attacker's C2 IP/domain at firewall + DNS
      ├── 🚪 NAC: quarantine the compromised device
      └── 📧 Block the phishing sender/domain
│
│   ④ 🧹 ERADICATE (remove root cause)
      ├── 🧹 Rebuild the 6 hosts from clean images
      ├── ⬆️ Patch the exploited vulnerability
      ├── 🛡️ Force MFA on all privileged/service accounts
      └── 🔍 Threat hunt across the whole network for the same TTPs
│
│   ⑤ 🔄 RECOVER (cautiously!)
      ├── 📁 Restore services from verified clean backups
      ├── 👁️ MONITOR closely for 30 days (attacker may return)
      └── 🔐 Re-enable access gradually, only with MFA
│
│   ⑥ 📚 LEARN (prevent recurrence!)
      ├── 📝 Blameless post-incident review
      ├── 🛡️ Deploy EDR behavioural blocking + memory scanning
      ├── 🔑 Conditional MFA everywhere
      ├── 🔬 Microsegmentation to stop lateral movement
      └── 🔧 Shorten MTTD: tune SIEM to alert in hours, not weeks
   ═══════════════════════════════════════════════════════════════════
```

**A32.** 🔴 **"Assume breach"** means designing as if the attacker is **already inside** — so controls focus on **limiting spread and impact** (microsegmentation, least privilege, continuous verification) rather than just blocking entry. The traditional **perimeter** model trusted everything inside the firewall, so once an attacker was in, they moved freely.

**Why Zero Trust replaces it:** because the modern perimeter is **porous** — cloud, BYOD, remote work, and mobile mean "inside" no longer implies "safe," and 80%+ of attacks bypass the perimeter via email/web (W8.2). Zero Trust removes the concept of "trusted inside" and **verifies every request** regardless of location.

**What an organisation could lose:** ⚖️ **Convenience and productivity** — every request is verified, so logins and access take longer; users may face repeated MFA. 💰 **Cost** — microsegmentation, identity governance, and continuous verification are expensive to deploy. 🏢 **Legacy systems** that cannot support modern identity/microsegmentation may be harder to protect and may need to be retired. 👥 **User friction** and potential workarounds (e.g. shadow IT) if the experience is poor. However, the trade-off is justified because a single uncontained breach (see the cost of a 2-week dwell time) far outweighs these costs.

---

# Part 17: 🗺️ Progress Summary

```
   🗺️ WEEK 8.2 — NETWORK SECURITY SOLUTIONS (PART 2) COMPLETE! ✅
   ═══════════════════════════════════════════════════════════════════

   ✅ Part  1  🚫 Why Prevention Isn't Enough (dwell time, visibility)
   ✅ Part  2  👁️🛡️ IDS vs IPS
   ✅ Part  3  🔍 Detection Methods (signature/anomaly/behaviour)
   ✅ Part  4  🍯 Honeypots & Deception
   ✅ Part  5  📊 SIEM — Centralised Monitoring
   ✅ Part  6  🏢 The SOC & Incident Response
   ✅ Part  7  💻 Endpoint Protection: AV to EDR to XDR
   ✅ Part  8  📧 Email Security Threats
   ✅ Part  9  📜 SPF, DKIM & DMARC
   ✅ Part 10  🌐 Web Application Security: WAF
   ✅ Part 11  🔍 Content Filtering & DLP
   ✅ Part 12  🛡️ Zero Trust Architecture
   ✅ Part 13  🏗️ Bringing It Together (full lifecycle)
   ✅ Part 14  🎯 Key Takeaways
   ✅ Part 15  ❓ Self-Check Questions
   ✅ Part 16  ✅ Answers
   ✅ Part 17  🗺️ Progress Summary
   ═══════════════════════════════════════════════════════════════════
```

| 🗓️ Week | 🟢 Topic | 🛡️ Status |
|---|---|---|
| 📅 Week 1 | 🎯 Introduction to Information Security | ✅ Done |
| 📅 Week 2 | 🔒 Physical Security | ✅ Done |
| 📅 Week 3 | 🔐 Cryptography Concepts | ✅ Done |
| 📅 Week 4 | 🚪 Access Control Mechanisms | ✅ Done |
| 📅 Week 5 | 🔥 Firewalls, IPS, IDS | ✅ Done |
| 📅 Week 6 | 🦠 Malicious Software & Mitigation | ✅ Done |
| 📅 Week 7 | 🌐 Network Attacks & Mitigation | ✅ Done |
| 📅 Week 8.1 | 🛡️ Network Security Solutions (Part 1) | ✅ Done |
| 📅 **Week 8.2** | 🛡️ **Network Security Solutions (Part 2)** | ✅ **Complete!** |
| 📅 Week 9 | 🌍 Virtual Private Networks | ⏭️ Next! |
| 📅 Week 10 | 💻 Endpoint Protection Solutions | 📋 Pending |
| 📅 Week 11 | 🔍 Endpoint Vulnerability Assessment | 📋 Pending |

---

# Part 18: 👀 Week 9 Preview — Virtual Private Networks

> ### 🔵 *"Next lecture: **Virtual Private Networks**."*

```
   👀 WEEK 9 PREVIEW — VIRTUAL PRIVATE NETWORKS! 🌍
   ═══════════════════════════════════════════════════════════════════

   📅 W8.1: 🆕 VPN basics (what, types, IPsec vs SSL/TLS)
   📅 W8.2: 🔐 how they fit into the full defence
   📅 W9: 🌍 DEEP DIVE into VPNs! 🎯
   ═══════════════════════════════════════════════════════════════════

   🔮 EXPECTED TOPICS (typical VPN lecture!):
   ├── 🆕 VPN fundamentals & history
   ├── 🌐 Tunneling vs transport mode
   ├── 📡 Remote access vs site-to-site (deeper!)
   ├── 🔑 IPsec suite (ESP, AH, IKE, DH groups)
   ├── 🔐 SSL/TLS & OpenVPN
   ├── 🏗️ VPN topologies (full mesh, hub & spoke, star!)
   ├── ⚖️ VPN vs leased line / dial-up (why VPN won!)
   └── 🛡️ VPN security considerations & best practices
│
│
│   🔗 WEEK 3 → WEEK 8.1 → WEEK 9 CONNECTION:
│    ═══════════════════════════════════════════════════════════════════
│
│    📅 Week 3: 🔐 Cryptography (symmetric, asymmetric, DH, tunneling!)
│    📅 W8.1:   🆕 VPN as a network solution (2 types, IPsec vs SSL)
│    📅 Week 9: 🌍 HOW VPNs work in depth — the full protocol stack
│
│    💡 "Week 3 gave the crypto, W8.1 introduced the concept,
│        Week 9 dives into the engineering!" 🔧
│
│
│   🎯 WEEK 9 LEARNING OUTCOMES:
│    ═══════════════════════════════════════════════════════════════════
│   ├── ✅ Explain how a VPN creates a secure tunnel
│   ├── ✅ Compare tunneling vs transport mode
│   ├── ✅ Describe the IPsec suite (ESP, AH, IKE)
│   ├── ✅ Compare remote access vs site-to-site
│   ├── ✅ Draw VPN topologies (hub & spoke, full mesh)
│   └── ✅ Apply VPN security best practices
│
│
│   💬 "See you in Week 9! 👋"
│    ═══════════════════════════════════════════════════════════════════
> ```

> ### 🎉 **Week 8 COMPLETE! (Both Parts!) 🎉**
>
> **ඔබ දැන්තම ඉඳලා ඉගෙනගත්තා:**
>
> **Part 1 (W8.1):** 🏰 defence in depth, 🔥 firewalls & 4 types, 🆕 VPN/IPsec/TLS/SSH, 🏗️ VLANs & segmentation, 🧱 DMZ, 🔄 proxies, 🚪 NAC, 📶 wireless, ✅ RADIUS/PKI/MFA/SSO
>
> **Part 2 (W8.2):** 👁️ IDS vs IPS, 🔍 detection methods, 🍯 honeypots, 📊 SIEM, 🏢 SOC & IR, 💻 AV→EDR→XDR, 📧 email + SPF/DKIM/DMARC, 🌐 WAF, 🔍 DLP, 🛡️ zero trust, 🏗️ the full lifecycle
>
> ❓ 64 questions + ✅ full answers (30 + 32)
>
> 🚀 **Ready for Week 9 — Virtual Private Networks! 🌍**
