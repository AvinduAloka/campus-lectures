# Week 8.1 - Network Security Solutions (ජාල ආරක්ෂණ විසඳුම් - කොටස 1)

> **ITE3143 – Information Security** | Lecture 8: Network Security Solutions **Part 1** | **Dr. Sunimal Rathnayake** | 21 slides

---

## 🎨 Color Coding (ඔබේ Lecture එකේ භාවිත වූ නිර්තර කරන ආකාරය)

| ඉරිතාරය | අර්ථය | මේ Notes එකේ |
|---|---|---|
| 🔴 **RED** | ඉතා වැදගත් කරුණු | 🔴 must-memorize |
| 🔵 **BLUE** | highlight කළ යුතු, එච්චම නොවේ | 🔵 අවශ්‍ය |
| 🟢 **GREEN** | terminology (terms) | 🟢 ඔබට කියන්න **ඕන** |
| 🟣 **PURPLE** | off-topic, නමුත් අවශ්‍ය | 🟣 real-world අතිරේක |

---

## 📋 Today's Lecture — Part 1 of 2 (අද Lecture එකේ Plan)

> 🟣 *"Recap: we've studied attacks; now we build the **defensive toolkit**."*
> 🟣 *"This lecture covers the **left of the stack**; **Part 2 covers detection and response**."*

| # | 🟢 කොටස | 🔴 අන්තර්ගතය |
|---|---|---|
| 1 | 🏰 **Defence in Depth** | layers complementary, එක failure එකට සියල්ල expose නොවේ |
| 2 | 🔥 **Perimeter** | firewalls and **next-generation** firewalls |
| 3 | 🔐 **Encryption** | **VPNs, TLS, IPsec, and SSH** |
| 4 | 🏗️ **Segmentation** | **VLANs, the DMZ, and proxies** |
| 5 | 🚪 **Access** | **NAC, wireless security, and PKI** |

```
   🧰 THE DEFENSIVE TOOLKIT (Part 1) — "අපි attack ඉගෙනගත්තඏ!
   ═══════════════════════════════════════════════════════════════════
   🔥 දැන් අපි "defensive toolkit" එක BUILD කරනවා! 🔧
   ═══════════════════════════════════════════════════════════════════

   🧰 Toolkit එකේ 4 sections මේ Part 1 එකේ:
   ├── 🚧 Perimeter   → 🔥 Firewalls, NGFW
   ├── 🔐 Encryption  → 🆕 VPN, 🔐 TLS, 🌐 IPsec, 🐚 SSH
   ├── 🏗️ Segmentation→ 🏗️ VLANs, 🧱 DMZ, 🔄 Proxies
   └── 🚪 Access      → 🔐 NAC, 📶 Wireless, 📜 PKI

   📅 Part 2 එකේ (Week 8.2): 👁️ Detection, 📊 Monitoring, 🛡️ Zero Trust
   ═══════════════════════════════════════════════════════════════════
```

> 🟣 **🧠 Week 7 → Week 8.1 Connection (ඉතාමත් වැදගත්!):**
> ```
│
│    📅 Week 7 එකේ: 😈 ATTACKS ඉගෙනගත්තා
│                    (sniffing, MitM, spoofing, DoS, evil twin...)
│                             ↓
│    📅 Week 8.1 එකේ: 🛡️ SOLUTIONS ඉගෙනගත්තා
│                    (ඒ attacks එක stop කරන tools!)
│
│    🎯 "Attack එකක් දැනගන්න" (W7) → "ඒකට counter එකක් build කරන්න" (W8.1)
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 1: 🏰 Defence in Depth — Complementary Layers

> ### 🟢 **"Layer complementary controls so no single failure exposes everything."**
> ### 🟢 *"This lecture covers the **left of the stack**; Part 2 covers **detection and response**."*

```
   🏰 DEFENCE IN DEPTH — THE STACK!
   ═══════════════════════════════════════════════════════════════════

                        👁️ DETECTION LAYER        ← ⚠️ Part 2 covers this!
                        ├─ IDS·IPS / SIEM
                        │
                   🚪 NETWORK LAYER
                        ├─ segment / NAC
                        │
                   💻 ENDPOINT LAYER
                        ├─ antivirus / EDR
                        │
                   🔐 DATA LAYER
                        ├─ encryption
                        │
                   🧱 PERIMETER LAYER
                        ├─ firewall / VPN
                        │
   ═══════════════════════════════════════════════════════════════════
   🏰 REASON: "No single failure exposes everything!"
   ═══════════════════════════════════════════════════════════════════
```

> ### 🟢 **"Layer complementary controls so no single failure exposes everything."**
> ```
│
│    🧠 මේක එක වාක්‍යයෙන් තේරුම් ගමු:
│
│    🏰 "Layers" = එකට එක layer ගොඩක් ගහනවා (pyramid!)
│
│    🛡️ "Complementary" = එක layer එක වෙනස්, ඒක වෙනස් එකක් ආවම
│        ඊට උඩම ඉන්න layer එක අල්ලගන්නවා! ✅
│
│    ❌ "No single failure exposes everything"
│        = firewall එක විතරක් fail වුණොත් ඔක්කොම expose වෙන්නේ නැත!
│
│    ═══════════════════════════════════════════════════════════════════
│
│    🏰 PYRAMID VIEW:
│
│                    ┌───────────┐
│                 👁️ │ DETECTION │  IDS·IPS / SIEM      (Part 2)
│                 🚪 │  NETWORK  │  segment / NAC       ✅ W8.1
│                 💻 │ ENDPOINT  │  antivirus / EDR     ✅ W8.1
│                 🔐 │    DATA   │  encryption          ✅ W8.1
│                 🧱 │ PERIMETER │  firewall / VPN      ✅ W8.1
│                    └───────────┘
│
│    📅 TODAY (Part 1): 🧱🚪💻🔐  ← "left of the stack"
│    📅 NEXT  (Part 2): 👁️        ← "detection and response"
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🟢 Slide එකේ ඇති පිරිසිදු ලැයිස්තුව:**
> | 🏰 Layer | 🟢 Controls |
> |---|---|
> | 🧱 **Perimeter** | **firewall / VPN** |
> | 🚪 **Network** | **segment / NAC** |
> | 👁️ **Detection** | **IDS·IPS / SIEM** |
> | 💻 **Endpoint** | **antivirus / EDR** |
> | 🔐 **Data** | **encryption** |
>
> 📌 මතක තියාගන්න: **Part 1 = Perimeter, Network, Endpoint, Data** | **Part 2 = Detection**

---

# Part 2: 🔥 Firewalls — The First Line

> ### 🟢 **"It inspects traffic between zones and permits or denies it by policy."**
> ### 🔴 **"Default-deny: block everything first, then open only what the business needs."**
> ### 🔴 **"Limitation: it can't read encrypted payloads or stop insider misuse."**

```
   🔥 FIREWALL — THE FIRST LINE OF DEFENCE! 🚧
   ═══════════════════════════════════════════════════════════════════

   🟢 "What it does: INSPECTS TRAFFIC BETWEEN ZONES
       and PERMITS or DENIES IT BY POLICY."
│
│   🚧 Firewall = traffic එක මතුරැටවන බිත්තිය (wall)!
│
│   📍 KEY IDEA: "BETWEEN ZONES" — zones 2ක් අතරම firewall ඉන්නවා!
│      🌐 Internet (untrusted)  ◀──🔥──▶  🏠 Internal (trusted)
│
│   ═══════════════════════════════════════════════════════════════════
> ```

## 2.1 🔴 Rule-Based — Rules Match 4 Fields

> ### 🟢 **"Rules match on source, destination, port, and protocol."**

```
   📋 FIREWALL RULE = 4 QUESTIONS ASKED! 🔍
   ═══════════════════════════════════════════════════════════════════

   📦 Every packet gets checked against a rule:
│
│   ┌────────────────────────────────────────────────────────────┐
│   │ 🔍 ① SOURCE       — මොන IP එකකින් ආවේද?               │
│   │ 🔍 ② DESTINATION  — කොයි IP එකට යනේද?                │
│   │ 🔍 ③ PORT         — කොන PORT එකද?                      │
│   │ 🔍 ④ PROTOCOL     — TCP? UDP? ICMP?                      │
│   └────────────────────────────────────────────────────────────┘
│
│   ✅ MATCH  → 🔓 ALLOW (permit)
│   ❌ NO MATCH → 🛑 DENY  (or default-deny!)
│   ═══════════════════════════════════════════════════════════════════
> ```

> 📋 **උදාහරණ rules (ඔබට ප්‍රායෝගිකව තේරෙනවා!):**
> | # | 🟢 Action | Source | Destination | Port | Protocol | 🟢 ඇයි? |
> |---|---|---|---|---|---|---|
> | 1 | ✅ ALLOW | 10.0.0.0/8 (LAN) | 10.0.0.5 (DB) | 3306 | TCP | 🗄️ අතරම DB access! |
> | 2 | ✅ ALLOW | Any | 203.0.113.10 (Web) | 443 | TCP | 🌐 public web! |
> | 3 | ✅ ALLOW | 10.0.0.0/8 | Any | 53 | UDP | 🌐 DNS ඕන! |
> | 4 | 🛑 DENY | Any | Any | 21 | TCP | 🚫 FTP insecure! |
> | 5 | 🛑 DENY | 192.168.0.0/16 | 10.0.0.0/8 | Any | Any | 🚫 guest → internal! |
> | 6 | 🛑 DENY | Any | Any | Any | Any | 🔴 **default-deny!** |
>
> 💡 **Read order ඉතාමත් වැදගත්!** — rule 5 එක rule 2 ට කලින් ආවොත් different result!

## 2.2 🔴 Default-Deny — ඉතාමත් important!

> ### 🔴 **"Default-deny: block everything first, then open only what the business needs."**

```
   🔴 DEFAULT-DENY — "මුලින්ම block කරලා, ඕන දේ විතරක් open!"
   ═══════════════════════════════════════════════════════════════════

   ❌ DEFAULT-ALLOW (අනතුරුදායක නොවේ! 😱)
   ═══════════════════════════════════════════════════════════════════
   ┌──────────────────────────────────────────────────────┐
   │  🚫 ඔක්කොම ALLOW (default)                          │
   │  ✅ ඊට පස්සේ few DENY rules                          │
   │                                                      │
   │  😱 ඔබට මතක නැති attack types → ALLOW වෙනවා!   │
   │  😱 "Attacker-friendly!"                            │
   └──────────────────────────────────────────────────────┘
│
│
│   ✅ DEFAULT-DENY (නිවැරදි එක! 🛡️)
   ═══════════════════════════════════════════════════════════════════
   ┌──────────────────────────────────────────────────────┐
   │  🛑 මුලින්ම DENY EVERYTHING (default-deny)            │
   │  ✅ ඊට පස්සේ business ට ඕන දේ විතරක් ALLOW   │
   │                                                      │
   │  ✅ ඔබට මතක නැති traffic → BLOCKED!                 │
   │  🛡️ "Attacker finds nothing open!"                  │
   └──────────────────────────────────────────────────────┘
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🎓 "Block everything first" — ඇයි මේක එචඊචම?**
> ```
│
│    💡 "Business needs" = ආයතනයට ඇත්තටම ඕන දේ විතරක්!
│       ඒක කියන්නේ "business justification" ඕන!
│
│    📋 නිවැරදි order:
│    ① 🛑 DEFAULT-DENY all
│    ② 📝 business එකට ඕන rules ADD කරනවා
│    ③ 📊 MONITOR (මේ rules ඇතිද බලනවා!)
│    ④ 🗑️ months කට පස්සේ UNUSED rules DELETE කරනවා
│
│    🛡️ "Least privilege" කියන concept එකම firewall එකට! (W4!)
│    ═══════════════════════════════════════════════════════════════════
> ```

## 2.3 📍 Placement & 🔴 Limitations

```
   📍 PLACEMENT — "at the network edge AND between internal zones"
   ═══════════════════════════════════════════════════════════════════

      🌐 Internet
         │
      [🧱 FW 1]  ← network EDGE (perimeter)
         │
      ┌────┴────┐
      │  🧱 FW 2 │ ← between INTERNAL ZONES (segmentation)
      │         │
   ┌──┴──┐   ┌──┴──┐
   │ 🏠  │   │ 🧱  │
   │ LAN │   │ DMZ │  ← 2 firewalls අතරම!
   └─────┘   └─────┘
   ═══════════════════════════════════════════════════════════════════
> ```

> ### 🔴 **"Limitation: it can't read encrypted payloads or stop insider misuse."**

```
   🔴 2 BIG LIMITATIONS — ඔබට exam ට ඕන!
   ═══════════════════════════════════════════════════════════════════

   🔴 ① CAN'T READ ENCRYPTED PAYLOADS! 🔐
   ═══════════════════════════════════════════════════════════════════
│
│    🔥 Firewall sees: src IP, dst IP, port, protocol
│    🔥 Firewall DOES NOT see: the actual DATA! (TLS නිසා!)
│
│    📦 HTTPS packet:
│    ┌────────────────────────────────────────────────┐
│    │ 🔓 HEADERS (visible!): src, dst, port 443     │
│    │ 🔒 PAYLOAD (encrypted!): 💀❓❓❓❓❓❓          │
│    └────────────────────────────────────────────────┘
│         │                    │
│    ✅ Firewall can see   ❌ Firewall CANNOT see
│       this!                 this!
│
│    💡 "Firewall is **blind inside** the TLS tunnel!"
│    ⚠️ Malware in HTTPS = invisible to firewall!
│
│
│   🔴 ② CAN'T STOP INSIDER MISUSE! 🕵️
   ═══════════════════════════════════════════════════════════════════
│
│    👤 Nimal (employee) → 🏠 Internal LAN
│    📋 Firewall: "Internal → Internal = ALLOW" ✅
│
│    😱 Nimal copies 10,000 customer records to a USB!
│    😱 Firewall can't stop that (it's allowed traffic)!
│    😱 Firewall can't detect intent! 🕵️
│
│    💡 "Insider threats need OTHER controls:"
│    ├── 🔑 least privilege (W4!)
│    ├── 📊 DLP (Data Loss Prevention)
│    ├── 👁️ audit logs / UEBA
│    └── 🔐 data encryption + endpoint controls
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🟢 ඔබේ Lecture එකේ exact wording (slide 4 එකේ!):**
> 🟢 *"**What it does**: inspects traffic between zones and **permits or denies it by policy**."*
> 🟢 *"**Rule-based**: rules match on **source, destination, port, and protocol**."*
> 🔴 *"**Default-deny**: **block everything first**, then open only what the **business needs**."*
> 🟢 *"**Placement**: at the **network edge** and **between internal zones**."*
> 🔴 *"**Limitation**: it **can't read encrypted payloads** or **stop insider misuse**."*

---

# Part 3: ⚙️ Firewall Technologies — 4 Types

> ### 🟢 **"Packet filtering: fast, stateless header checks — but easily evaded by spoofing."**
> ### 🔴 **"Stateful inspection: tracks connections and allows only valid return traffic."**
> ### 🟢 **"Proxy / application: understands protocols like HTTP; hides internal hosts."**
> ### 🔴 **"Next-gen (NGFW): adds deep inspection, app/user awareness, and a built-in IPS."**

```
   ⚙️ FIREWALL TECHNOLOGIES — 4 GENERATIONS! 🧬
   ═══════════════════════════════════════════════════════════════════

   ① 📦 Packet filtering  — stateless, header-only, FAST
   ② 🧠 Stateful inspection — tracks connections, SMART
   ③ 🔄 Proxy / application — understands protocols, HIDES
   ④ 🌟 Next-gen (NGFW)    — deep inspection + IPS, MODERN
   ═══════════════════════════════════════════════════════════════════

   ⬆️ Each type = more capability, more cost
   ═══════════════════════════════════════════════════════════════════
```

## 3.1 📦① Packet Filtering

> ### 🟢 **"Packet filtering: fast, stateless header checks — but easily evaded by spoofing."**

```
   📦 PACKET FILTERTING — "Header එක බලලා decide!"
   ═══════════════════════════════════════════════════════════════════

   📦 "Stateless" = එක packet එකක් හරියටම බලනවා,
      ඒක connect කියන connection එකකට අදාළද check කරන්නේ නැත!
│
│   🔍 ONLY looks at the HEADER (not the data!):
│   ┌────────────────────────────────────────────────┐
│   │ 📦 Packet header:                              │
│   │   src IP | dst IP | src port | dst port | flags│
│   └────────────────────────────────────────────────┘
│
│   ✅ වාසි:
│   ├── ⚡ **FAST!** (simple header compare!)
│   ├── 💰 cheap
│   └── 🔧 works at L3/L4
│
│   ❌ අවදානත:
│   ├── 🎭 **easily evaded by SPOOFING!** (W7!)
│   │      src IP බොරු කරන්න පුළුවන්! ඒක බලන්නේ නැත!
│   └── 🕳️ Blind to connection STATE
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🎓 Stateless vs Stateful (ඔබට ප්‍රශ්න එන්න පුළුවන්!):**
> ```
│
│    👤 OUTGOING request (src 10.0.0.2:51514 → dst 8.8.8.8:53)
│
│    🧠 STATEFUL FIREWALL එකේ දේ:
│    ┌──────────────────────────────────────────────────────┐
│    │ 📝 STATE TABLE:                                      │
│    │ ┌────┬─────────┬─────────┬──────────────────┐        │
│    │ │ #  │ src     │ dst     │ state            │        │
│    │ ├────┼─────────┼─────────┼──────────────────┤        │
│    │ │ 1  │ .2:51514│ 8.8.8.8:53│ 🔵 NEW (out)  │        │
│    │ │ 2  │ 8.8.8.8:53│ .2:51514│ ⚪ REPLY (in) │        │
│    │ └────┴─────────┴─────────┴──────────────────┘        │
│    │ ✅ Rule 2 matches an ESTABLISHED entry → ALLOW!       │
│    │ 🛡️ ඒකට නැත්නම් reply එක BLOCK වෙනවා!                │
│    └──────────────────────────────────────────────────────┘
│
│    📦 PACKET FILTER එකේ දේ:
│    ┌──────────────────────────────────────────────────────┐
│    │ ❌ "Is 8.8.8.8:53 allowed to reach .2:51514?"       │
│    │ ⚠️ Reply packet එක STATE බලන්නේ නැතින්           │
│    │    reverse rule එකක් ඕන!                            │
│    │ 😱 Attackers EXPLOIT this (open return rules!)       │
│    └──────────────────────────────────────────────────────┘
│
│    💡 "Stateful = smarter, fewer rules, safer!" 🧠
│    ═══════════════════════════════════════════════════════════════════
> ```

## 3.2 🧠② Stateful Inspection

> ### 🔴 **"Stateful inspection: tracks connections and allows only valid return traffic."**

```
   🧠 STATEFUL INSPECTION — "Connection එක මතක තියාගන්නවා!"
   ═══════════════════════════════════════════════════════════════════

   💡 "Tracks connections and allows ONLY VALID RETURN TRAFFIC!"
│
│   📝 Firewall එක state table එකක් maintain කරනවා:
│
│   🆕 ① NEW connection      → rules check → table add
│   🟡 ② ESTABLISHED         → rules bypass (fast!)
│   📥 ③ RETURN traffic      → table එකේ තියෙනවාද check
│   ❌ ④ INVALID/UNKNOWN     → 🛑 DROP!
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🎓 ඔබේ Lecture එකේ "valid return traffic" — අර්ථය මෙහෙමයි:**
> ```
│
│    📥 "Valid return traffic" = ඔබම OPEN කරපු request එකකට
│       REPLY එක පමණයි! (spoofed reply නොවේ!)
│
│    ✅ VALID:   📤 out .2→8.8.8.8  then  📥 in 8.8.8.8→.2  (same session!)
│    ❌ INVALID: 📥 6.6.6.6 → .2:51514   (ඒක open කරපු session එකක් නෙමෙයි!)
│
│    💡 "මේක නිසා **reverse-direction attacks** block වෙනවා!"
│    ═══════════════════════════════════════════════════════════════════
> ```

## 3.3 🔄③ Proxy / Application Firewall

> ### 🟢 **"Proxy / application: understands protocols like HTTP; hides internal hosts."**

```
   🔄 PROXY / APPLICATION FIREWALL — "ඒක protocol එක දන්නවා!"
   ═══════════════════════════════════════════════════════════════════

   🟢 "Understands protocols like HTTP; HIDES INTERNAL HOSTS!"
│
│   🔄 Proxy = "middleman" — request එක ඔබ වෙනුවෙන් ඔබ කරනවා!
│
│   ┌──────────────────────────────────────────────────────┐
│   │  👤 Client ──▶ 🔄 PROXY ──▶ 🌐 Internet              │
│   │  192.168.1.5    (proxy's IP)                        │
│   │                                                      │
│   │  🛡️ PROXY does:                                       │
│   │  ├── 📋 FILTER content! (block bad URLs!)            │
│   │  ├── ⚡ CACHE pages (faster!)                         │
│   │  ├── 📊 LOG everything!                              │
│   │  └── 🙈 HIDE real client IP! (internal hidden!)      │
│   └──────────────────────────────────────────────────────┘
│
│   ✅ වාසි:
│   ├── 🗣️ Protocol-aware (L7! HTTP, FTP, DNS...)
│   ├── 📋 Content filtering (URLs, keywords!)
│   ├── 🙈 **Hides internal hosts!** (IP ලැබෙන්නේ නැත!)
│   └── 📊 Full logging
│
│   ❌ අවදානත:
│   ├── 🐌 SLOW (double hop!)
│   ├── 🔁 එක protocol එකටම dedicated proxy ඕන
│   └── 📦 bulk traffic ට අනාර්යද ලොකුයි
│
│   ═══════════════════════════════════════════════════════════════════
> ```

## 3.4 🌟④ Next-Generation Firewall (NGFW)

> ### 🔴 **"Next-gen (NGFW): adds deep inspection, app/user awareness, and a built-in IPS."**

```
   🌟 NEXT-GEN FIREWALL (NGFW) — "ALL-IN-ONE! 🌟"
   ═══════════════════════════════════════════════════════════════════

   🔴 "Adds DEEP INSPECTION, APP/USER AWARENESS, and a BUILT-IN IPS!"
│
│   🌟 NGFW = 🧬 EVERYTHING COMBINED:
│   ┌──────────────────────────────────────────────────────┐
│   │ 📦 Packet filter                                     │
│   │ + 🧠 Stateful inspection                             │
│   │ + 🔄 Application awareness (L7!)                      │
│   │ + 👤 USER awareness (WHO, not just which IP!)         │
│   │ + 🛡️ BUILT-IN IPS (inline blocking!)                 │
│   │ + 🔍 Deep packet inspection (DPI!)                    │
│   │ + 📊 AppID / threat intelligence feeds               │
│   │ + 🦠 Malware / sandboxing                            │
│   └──────────────────────────────────────────────────────┘
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧠 User Awareness — ඔබට ඉතාමත් important concept එක!**
> ```
│
│    📦 TRADITIONAL firewall: "IP 192.168.1.5 → port 443 ALLOW"
│       😐 ඒක කවුද? කියන්නේ නැත! (device එකට පමණයි!)
│
│    👤 NGFW: "USER 'nimal@uom.lk' (Finance dept) → port 443 ALLOW"
│       😊 දැන් කවුදෆ, කුඩය ගන්නවද කියන්න පුළුවන්!
│
│    🎯 EXAMPLES:
│    ├── 👤 Nimal → Google Drive (personal) 🚫 BLOCKED (personal, DLP!)
│    ├── 👤 Finance → bank site ✅ ALLOWED
│    └── 👤 Unknown user → anything 🛑 QUARANTINE
│
│    💡 "App awareness = 'app' එකක් දැනගන්නවා,
│        ඒකක port එක බලලා නොවේ!"
│        (e.g. YouTube over HTTPS port 443 → NG knows it's YouTube!)
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🟢 Comparison Table — 4 Technologies (exam ට ඕන!):**
> | 🟢 Aspect | 📦 Packet Filter | 🧠 Stateful | 🔄 Proxy/App | 🌟 NGFW |
> |---|---|---|---|---|
> | **OSI Layer** | L3/L4 | L3/L4 | L7 (application) | L3–L7 |
> | **State?** | ❌ stateless | ✅ tracks | ✅ tracks | ✅ tracks |
> | **Content?** | ❌ no | ❌ no | ✅ yes | ✅ deep (DPI) |
> | **User-aware?** | ❌ no | ❌ no | 🟡 partial | ✅ yes |
> | **Built-in IPS?** | ❌ no | ❌ no | ❌ no | ✅ yes |
> | **Speed** | ⚡⚡⚡ fastest | ⚡⚡ fast | 🐌 slower | ⚡ fast (ASIC) |
> | **Cost** | 💰 low | 💰 low-med | 💰💰 med | 💰💰💰 high |
> | **Spoofing** | 🎭 easily evaded | 🟡 partial | ✅ better | ✅ best |
> | **Hides hosts?** | ❌ no | ❌ no | ✅ yes | ✅ yes |
>
> 🟢 *"**Packet filtering**: fast, **stateless** header checks — but **easily evaded by spoofing**."*
> 🔴 *"**Stateful inspection**: tracks connections and allows only **valid return traffic**."*
> 🟢 *"**Proxy / application**: understands protocols like **HTTP**; **hides internal hosts**."*
> 🔴 *"**Next-gen (NGFW)**: adds **deep inspection, app/user awareness**, and a **built-in IPS**."*

---

# Part 4: 🆕 What Is a VPN? (Virtual Private Network)

> ### 🔴 **"Definition: a VPN encrypts your traffic as it crosses a shared, public network."**
> ### 🟢 **"Remote-access: staff working from home connect securely back to the office."**
> ### 🟢 **"Site-to-site: two offices are joined as if on one private network."**
> ### 🔴 **"Confidentiality + integrity: an eavesdropper sees only ciphertext."**

```
   🆕 VPN — VIRTUAL PRIVATE NETWORK! 🆕
   ═══════════════════════════════════════════════════════════════════

   🔴 "A VPN ENCRYPTS YOUR TRAFFIC as it crosses a
       SHARED, PUBLIC NETWORK!"
│
│   🌍 "Public network" එක "private" කරනවා = VIRTUAL! 🆕
│      (සැබෑ cable එකක් නැතින්, encryption මගින්!)
│
│   🆕 V = Virtual     → සැබෑ cable එකක් නැතුව!
│   🆕 P = Private     → encrypted = ඔබට පමණක් කියන්න පුළුවන්!
│   🆕 N = Network     → ඔබේ company network එකකට connect!
│   ═══════════════════════════════════════════════════════════════════
```

## 4.1 🔴 Definition — එක වාක්‍යයෙන්!

```
   🔴 "ENCRYPTS TRAFFIC as it CROSSES A SHARED, PUBLIC NETWORK"
   ═══════════════════════════════════════════════════════════════════

   😈 Public internet = SHARED! 👥🌍👥
      වෙනත් අයගේ traffic එකත් same cable එකේ!
│
│   🔐 VPN ඒක ඔබගේ traffic ENCRYPT කරනවා:
│   📦 ඔබගේ packet: [🔒 encrypted] 🔒🔒🔒🔒🔒🔒🔒🔒
│                  "Attacker sees only CIPHERTEXT!" 😌
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🧠 Week 7 එකේ Part 13 එකේ VPN ගැන කිව්වා මතකද?**
> ```
│
│    📅 Week 7 (Part 13): 🔐 "VPN: ENCRYPTS ALL TRAFFIC across an
│                            UNTRUSTED NETWORK"
│    📅 Week 8.1 (Part 4): 🆕 "a VPN ENCRYPTS YOUR TRAFFIC as it
│                            crosses a SHARED, PUBLIC NETWORK"
│
│    🔗 SAME IDEA! Week 8.1 එකේ තව TYPES (remote-access, site-to-site)
│       සහ workings detail කරනවා! ✅
│    ═══════════════════════════════════════════════════════════════════
> ```

## 4.2 🟢 2 Types of VPN

```
   🆕 2 TYPES OF VPN — ඔබට ඕන! 🎯
   ═══════════════════════════════════════════════════════════════════

   ① 👤 REMOTE-ACCESS VPN (client-to-site!)
   ② 🏢 SITE-TO-SITE VPN (site-to-site!)
   ═══════════════════════════════════════════════════════════════════

   ① 👤 REMOTE-ACCESS
   ═══════════════════════════════════════════════════════════════════

   👤 Employee (home) ──▶ 🆕 ──▶ 🏢 Office network
      📱 laptop              VPN      🖥️ internal apps
      "staff working from
       home connect securely
       back to the office" ✅
│
│    💡 එක කෙනෙකුගේ device එකකින්!
│    🎯 Use: work from home, business travel!
│    ═══════════════════════════════════════════════════════════════════


   ② 🏢 SITE-TO-SITE
   ═══════════════════════════════════════════════════════════════════

   🏢 Office A ◀════════════▶ 🏢 Office B
      "two offices are
       JOINED AS IF ON ONE
       PRIVATE NETWORK" ✅
│
│    🆕🌐 internet එක මතුරට ඔබට "as if one network"!
│    🎯 Use: branch office → HQ connection!
│    💡 මුළු network එකම protect වෙනවා! (device එකකටත් නැති VPN config!)
│    ═══════════════════════════════════════════════════════════════════
> ```

> 📋 **Comparison (exam ට ඕන!):**
> | 🟢 Aspect | 👤 Remote-Access | 🏢 Site-to-Site |
> |---|---|---|
> | **Users** | 👤 individuals (mobile staff) | 🏢 networks |
> | **Endpoints** | 📱 device ↔ office | 🏢 office ↔ office |
> | **Setup** | 🔧 per-device client | 🔧 once at each site |
> | **For** | 🏠 WFH, travel | 🔗 branch ↔ HQ |
> | **Example** | 🌐 OpenVPN client on laptop | 🔗 Cisco router-to-router |
> | **Typically** | 🔐 SSL/TLS VPN | 🌐 IPsec VPN |

## 4.3 🔴 Confidentiality + Integrity

> ### 🔴 **"Confidentiality + integrity: an eavesdropper sees only ciphertext."**

```
   🔴 VPN gives you BOTH confidentiality AND integrity!
   ═══════════════════════════════════════════════════════════════════

   🔒 CONFIDENTIALITY (ඇතුහැලිය නැතිකම):
   ═══════════════════════════════════════════════════════════════════
│
│    😈 Eavesdropper (👂) sees ONLY CIPHERTEXT!
│
│    👂 Attacker on the wire:
│    ┌──────────────────────────────────────────────────────┐
│    │ 🔒 a8f3e1...9b2c  🔒 4d7a...1e0f  🔒 77b3...c4a9  │
│    └──────────────────────────────────────────────────────┘
│    😱 "This is USELESS to me! (Week 7 එකේ lesson! ✅)"
│
│    🟢 "an eavesdropper sees ONLY CIPHERTEXT" — ඔබට ආරක්ෂිතයි!
│
│
│   ✅ INTEGRITY (අඛණ්ඩතාව):
   ═══════════════════════════════════════════════════════════════════
│
│    🔐 Encryption alone ≠ integrity!
│    😈 Attacker ට bits වෙනස් කරන්න පුළුවන් (tampering!)
│
│    🛡️ VPN + HMAC/AEAD (authentication tag):
│    📦 "Ciphertext + 🔏 integrity tag"
│    ├── ✅ Modified in transit → tag MISMATCH → DROP! 🛑
│    └── 🛡️ "මොනවා හරි tamper කළත් ඔබට එන්නේ නැත!"
│
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧠 Week 3 connection — confidentiality vs integrity!**
> ```
│
│    📅 Week 3 එකේ: 🔐 CIA triad (Confidentiality, Integrity, Availability)
│    📅 Week 8.1 එකේ: 🆕 VPN = C + I (both!)
│
│    🧩 Crypto primitives (W3):
│    ├── 🔐 Encryption → CONFIDENTIALITY
│    └── 🔏 HMAC / AEAD (GCM) → INTEGRITY
│
│    💡 "Ciphertext + tag" = modern VPN tunnel packet!
│    ⚠️ Old SSL VPN: CBC mode (integrity separate, weak)
│    ✅ Modern: AES-GCM (confidentiality + integrity TOGETHER!)
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 5: ⚙️ How a VPN Works

> ### 🟢 **"A VPN wraps your traffic in an encrypted tunnel across the public internet."**
> ### 🟢 *"VPN gateway **authenticates you**."*
> ### 🟢 *"Even if the traffic is intercepted, the **tunnel keeps its contents confidential**."*

```
   ⚙️ HOW A VPN WORKS — THE TUNNEL! 🕳️
   ═══════════════════════════════════════════════════════════════════

   🟢 "A VPN WRAPS your traffic in an ENCRYPTED TUNNEL
       across the PUBLIC INTERNET!"
│
│   🕳️ "Tunnel" = ඔබගේ packet එක තවත් packet එකකට ඇතුළට දානවා!
│
│   📦 Original:      [ 📦 Your data ]           (plaintext)
│   📦 Encapsulated: [ 🔒Encrypted 📦 ][ headers ] (tunnel!)
│   ═══════════════════════════════════════════════════════════════════
```

## 5.1 🔄 The Full Flow

```
   ⚙️ VPN FLOW — ඔබේ ඇති diagram එකම! 🎯
   ═══════════════════════════════════════════════════════════════════

   ① 👤 Remote user off-site device
        📱 Nimal at home, on public WiFi
                    │
                    │ 🔐 VPN client starts
                    │    AUTHENTICATES (user + device!)
                    ▼
   ② 🌐 Encrypted tunnel over the internet
        🕳️  [🔒 your packet ] ───────▶ (public internet)
                    │                   👂 eavesdropper = USELESS
                    ▼
   ③ 🛡️ VPN gateway authenticates you
        🖥️ Corporate firewall / VPN concentrator
        ├── 👤 "ඔබ Nimal ද?" (password + MFA!)
        ├── 📜 "certificate valid ද?" (device identity!)
        └── ✅ AUTHENTICATED → tunnel OPEN!
                    │
                    ▼
   ④ 🏢 Corporate LAN internal apps
        🗄️ DB, 📁 file shares, 💻 intranet
        "ඔබ දැන් company network එක ඇතුළේ! 🏢"
   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧒 Non-technical explanation (ඔබේ family එකට කියන්න! 😄):**
> ```
│
│    📮 "ඔබ ලියන ලිපියක් tube එකකට දාලා,
│        seal කරලා යවනවා. Postman ට
│        ඇතුළට බලන්න බැරියි — ඒත්
│        receiver ට විතරක් open කරන්න පුළුවන්!"
│
│    📦 = letter      🔐 = sealed tube
│    🌐 = postman (public)     🏢 = receiver (office)
│
│    💡 "ඒත් postman ට TUBE එක MOVE කරන්න පුළුවන්,
│        ඒක තමයි VPN එකේ 'network' කොටස!"
│    ═══════════════════════════════════════════════════════════════════
> ```

## 5.2 🔴 The Key Guarantee

> ### 🔴 *"Even if the traffic is intercepted, the tunnel keeps its contents confidential."*

```
   🔴 "EVEN IF INTERCEPTED, CONTENTS STAY CONFIDENTIAL!"
   ═══════════════════════════════════════════════════════════════════

   👂 Eavesdropper tries to intercept:
│
│   ┌──────────────────────────────────────────────────────┐
│   │ 🌐 Internet: [🔒🔒🔒🔒🔒🔒🔒🔒🔒🔒] ──▶ [🔒🔒🔒🔒🔒🔒🔒🔒] │
│   │                👂 "Hmm?!"                                │
│   │             😱 "USELESS CIPHERTEXT!"                    │
│   └──────────────────────────────────────────────────────┘
│
│   🧠 WHY? ඔබ සහ server එකකර් ඇති keys!
│      👂 eavesdropper ට key නැතින් decrypt කරන්න **බැහැ!**
│
│   🛡️ "Tunnel keeps its CONTENTS confidential" = ඔබේ DATA safe!
│
│   ⚠️ නමුත් ඔබට පුළුවන්: ඔබ කවුද, කොයි IP, කොන port,
│      traffic ගණන, timing — මේ METADATA පමණක් පෙනෙනවා!
│      (metadata hiding ට Tor/DoH ඕන!)
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧠 VPN කොහොමට "wrap" කරනවා (encapsulation!):**
> ```
│
│    📦 BEFORE (plain packet):
│    ┌────────────────────────────────┐
│    │ 🌐src │ 🌐dst │ 🔌443 │ 📄 data │
│    └────────────────────────────────┘
│
│    📦 AFTER (VPN encapsulated!):
│    ┌──────────────────────────────────────────────────┐
│    │ 🌐VPNgw │ 🌐VPNgw │ 🔌4500 │ ┌───────────────┐ │
│    │  outer  │  outer  │  UDP  │ │ 🔒 inner hdr  │ │
│    │         │         │       │ │ 🌐src│🌐dst│… │ │
│    │         │         │       │ │ 📄 encrypted  │ │
│    │         │         │       │ │    data  🔐  │ │
│    │         │         │       │ └───────────────┘ │
│    └──────────────────────────────────────────────────┘
│    💡 "Outer packet එක route කරන්න, inner packet එක
│       end-to-end ENCRYPTED තියෙනවා!" 🔐
│
│    🧠 Term: "TUNNELING" / "ENCAPSULATION" (W8.1 slide 8!)
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 6: ⚖️ IPsec vs SSL/TLS VPN

> ### 🔴 **"IPsec VPN: works at the NETWORK layer, secures ALL IP traffic, needs a client & config, best for site-to-site."**
> ### 🔴 **"SSL/TLS VPN: works at the APPLICATION layer, runs over HTTPS in a browser, little or no client needed, best for remote users."**

```
   ⚖️ IPsec vs SSL/TLS VPN — ඔබට exam එකේ ඕන! 🎯
   ═══════════════════════════════════════════════════════════════════

        🌐 IPsec VPN                  🔐 SSL/TLS VPN
   ═══════════════════════════     ═══════════════════════════
   📍 NETWORK layer (L3)           📍 APPLICATION layer (L7)
   🔒 ALL IP traffic               🔒 Specific app traffic
   🔧 Client & config ඕන          🖥️ Browser එකෙන් කියවි!
   🏢 Best for SITE-TO-SITE        👤 Best for REMOTE USERS
   ═══════════════════════════     ═══════════════════════════
```

> 📋 **Source slide 9 එකේ ඇති comparison (EXACT!):**
>
> | 🟢 Criteria | 🌐 **IPsec VPN** | 🔐 **SSL/TLS VPN** |
> |---|---|---|
> | **Works at** | 🌐 **network layer** | 📱 **application layer** |
> | **Secures** | 🔒 **all IP traffic** | 🔒 **web/app traffic** |
> | **Client** | 🔧 **needs a client & config** | 🖥️ **little or no client** |
> | **Runs on** | 📡 native (OS-level) | 🌐 **HTTPS in a browser** |
> | **Best for** | 🏢 **site-to-site links** | 👤 **remote users** |
>
> 🔴 *"**IPsec VPN**: works at the **network layer**, secures **all IP traffic**, needs a **client & config**, best for **site-to-site** links."*
> 🔴 *"**SSL/TLS VPN**: works at the **application layer**, runs over **HTTPS in a browser**, **little or no client** needed, best for **remote users**."*

> 🟣 **🧠 OSI Layer එකේ තිබුණු දේ (ඔබට diagram!):**
> ```
│
│    📊 OSI / TCP-IP STACK
│    ═══════════════════════════════════════════════════════════════════
│    ┌──────────────────────────────────────────────────────────────┐
│    │ 7 │ 📱 Application   HTTP, DNS, SMTP   ← 🔐 SSL/TLS VPN!  │
│    ├──────────────────────────────────────────────────────────────┤
│    │ 6 │ 🎨 Presentation                                       │
│    ├──────────────────────────────────────────────────────────────┤
│    │ 5 │ 🔗 Session                                           │
│    ├──────────────────────────────────────────────────────────────┤
│    │ 4 │ 🚚 Transport        TCP, UDP                            │
│    ├──────────────────────────────────────────────────────────────┤
│    │ 3 │ 🌐 Network          IP   ← 🌐 IPsec VPN!               │
│    ├──────────────────────────────────────────────────────────────┤
│    │ 2 │ 🔗 Data Link        MAC                                 │
│    ├──────────────────────────────────────────────────────────────┤
│    │ 1 │ ⚡ Physical         Cable                               │
│    └──────────────────────────────────────────────────────────────┘
│
│    💡 "IPsec = L3 (network) → ALL apps covered automatically!"
│    💡 "SSL/TLS VPN = L7 (app) → only what goes through the tunnel!"
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🎯 Practical differences (ඔබගේ ජීවිතයෙන්!):**
> ```
│
│   👤 SSL/TLS VPN (remote user!)
│   ═══════════════════════════════════════════════════════════════════
│    🖥️ ඔබ අද laptop එකෙන් hotel WiFi එකකට connect!
│    🖥️ Browser එකේ https://vpn.company.lk යනවා
│    🔐 Log in → tunnel ON → ඔබගේ traffic route වෙනවා
│    ✅ NO software install! 🆕
│    🎯 Best for: WFH, travel, contractors!
│
│
│   🏢 IPsec VPN (site-to-site!)
│   ═══════════════════════════════════════════════════════════════════
│    🔧 Branch router config:
│       crypto isakmp policy ... ← IPsec config!
│       crypto ikev2 transform-set ...
│    🔒 ALL traffic between offices encrypted 🔒
│    ✅ Users notice NOTHING — transparent!
│    🎯 Best for: branch ↔ HQ, always-on!
│
│
│   🆕 Modern note (2026!): "SSL/TLS VPN" එකට දැන්
│      "ZTNA" (Zero Trust Network Access) + "WireGuard"
│      alternatives ලැබෙනවා — ඒත් course එකේ ඉඳලා මේක තමයි!
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **📋 IPsec ගැන extra (W3 connection!):**
> ```
│
│    🌐 IPsec ගොඩක් suite එකක් (W3 cryptography!):
│    ├── 🔐 ESP (Encapsulating Security Payload) — L3+L4 encryption+integrity
│    ├── 🔐 AH (Authentication Header) — integrity+auth only, NO encryption
│    └── 🤝 IKE (Internet Key Exchange) — key negotiation (DH + auth)
│
│    📦 IPsec MODES:
│    ├── 🚚 Transport mode — original IP header තියෙනවා (end-to-end)
│    └── 🏗️ Tunnel mode — WHOLE packet encapsulate කරනවා (site-to-site!)
│
│    💡 "Tunnel mode = site-to-site VPN එකකට ප්‍රධානත්වය දෙන්නේ!"
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 7: 🔐 Encryption in Transit — 3 Protocols

> ### 🔐 **"TLS/HTTPS secures web & apps."**
> ### 🔐 **"IPsec secures the network layer."**
> ### 🔵 **"SSH — encrypted remote admin."**

```
   🔐 ENCRYPTION IN TRANSIT — 3 PROTOCOLS! 🔐
   ═══════════════════════════════════════════════════════════════════

   🔐 TLS / HTTPS  →  🌐 web & apps
   🌐 IPsec        →  🔗 network layer
   🐚 SSH          →  🖥️ remote admin
   ═══════════════════════════════════════════════════════════════════

   🧩 ඔක්කොම "in transit" protect කරනවා — at rest නොවේ!
│
│   📦 Data states (important!):
│   ├── 🔐 IN TRANSIT → moving! (TLS, IPsec, SSH) ← මේ Part!
│   └── 🔐 AT REST    → stored!  (W7 Part 13: disk encryption) ← ඒක W9+!
│   ═══════════════════════════════════════════════════════════════════
> ```

> 📋 **Source slide 10 එකේ EXACT table:**
> | 🔐 Protocol | 🟢 Protects |
> |---|---|
> | 🔐 **TLS / HTTPS** | **secures web & apps** |
> | 🌐 **IPsec** | **secures the network layer** |
> | 🐚 **SSH** | **encrypted remote admin** |
>
> 🔐 *"**TLS/HTTPS** — secures web & apps"*
> 🔐 *"**IPsec** — secures the network layer"*
> 🔵 *"**SSH** — encrypted remote admin"*

---

# Part 8: 🔒 TLS / HTTPS in Depth

> ### 🔴 **"Secures the web: the 'S' in HTTPS — used by banking, email, and apps."**
> ### 🔴 **"Certificates: a trusted CA vouches that the site really owns its key."**
> ### 🔴 **"Cipher suites: client and server negotiate which algorithms to use."**
> ### 🔴 **"Forward secrecy: modern TLS keeps past sessions safe even if a key later leaks."**

```
   🔒 TLS / HTTPS — 4 PILLARS OF TRUST! 🔒
   ═══════════════════════════════════════════════════════════════════

   🔒 TLS / HTTPS = 4 කරුණු මත පදනම් වෙනවා:
│
│   ① 📜 CERTIFICATES   — "ඔබගේ key ඇත්තටම ඔබගේද?" (CA vouch)
│   ② 👤 AUTHENTICATION  — "client verify server (සහ සමහර විට reverse!)"
│   ③ 🔢 CIPHER SUITES  — "algorithms negotiate කරනවා!"
│   ④ 🔐 FORWARD SECRECY — "පරණ key leak උණත් පරණ sessions safe!"
   ═══════════════════════════════════════════════════════════════════
```

## 8.1 🔴 The 'S' in HTTPS

> ### 🔴 **"Secures the web: the 'S' in HTTPS — used by banking, email, and apps."**

```
   🔒 HTTPS = HTTP + TLS! 🔒
   ═══════════════════════════════════════════════════════════════════

   🌐 HTTP  = "HyperText Transfer Protocol" (plaintext!)
   🔒 HTTPS = "HTTP **over TLS**" (encrypted!)
│
│   📊 Comparison:
│   ┌──────────────────────────────────────────────────────┐
│   │ 🌐 http://  → 🔓 readable by anyone on the network  │
│   │ 🔒 https:// → 🔐 encrypted end-to-end                │
│   └──────────────────────────────────────────────────────┘
│
│   🔴 "USED BY BANKING, EMAIL, AND APPS!" 🏦📧📱
│
│   ┌──────────────┬──────────────┬────────────────────────┐
│   │ Use case     │ Example      │ ඇයි HTTPS ඕන?          │
│   ├──────────────┼──────────────┼────────────────────────┤
│   │ 🏦 Banking   │ online bank  │ 💳 card + credentials!  │
│   │ 📧 Email     │ Gmail web    │ 🔑 password reset links!│
│   │ 📱 Apps      │ social media │ 👤 session + privacy    │
│   │ 🛒 Shopping  │ checkout     │ 💳 payment details!      │
│   │ ☁️ Cloud     │ Drive/Docs   │ 📁 company data!         │
│   └──────────────┴──────────────┴────────────────────────┘
│
│   💡 "HTTPS = TLS මගින් protect කරන HTTP!"
│   ═══════════════════════════════════════════════════════════════════
> ```

## 8.2 🔴 Certificates — CA Vouches!

> ### 🔴 **"Certificates: a trusted CA vouches that the site really owns its key."**

```
   📜 CERTIFICATES — "CA මගින් ඔබගේ key ඇත්තද කියන අත්සන්න!"
   ═══════════════════════════════════════════════════════════════════

   🔴 "A TRUSTED CA VOUCHS that the site REALLY OWNS ITS KEY!"
│
│   🎫 X.509 Certificate එකක් ඇතුළේ:
│   ┌──────────────────────────────────────────────────────┐
│   │ 👤 Subject:    bank.lk                              │
│   │ 🔑 Public Key: [server public key]                  │
│   │ 📅 Validity:   2026-01-01 → 2027-01-01              │
│   │ 🏛️ Issuer:     DigiCert (the CA!)                  │
│   │ ✍️ Signature:  CA's private key ඇතින් තුවකර ඇත!   │
│   │ 🏅 Extensions: SAN (domains), Key Usage, etc.       │
│   └──────────────────────────────────────────────────────┘
│
│   🔐 TRUST CHAIN (crucial!):
│   ═══════════════════════════════════════════════════════════════════
│   🏛️ Root CA (self-signed, in OS/browser store!)
│         │ 🔏 signs
│         ▼
│   🏛️ Intermediate CA
│         │ 🔏 signs
│         ▼
│   📜 bank.lk Certificate (leaf!)
│         │ 🔏 signs
│         ▼
│   🔑 bank.lk's private key (keeps it SAFE!) ✅
│   ═══════════════════════════════════════════════════════════════════
│
│   🎓 "Website එකක private key එක CA ට demonstrate කරනවා
│       (CSR) — ඒකට ඊට certificate ලැබෙනවා!"
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧠 Week 3 + Week 7 connections!**
> ```
│
│    📅 Week 3: 🔐 Asymmetric crypto (RSA/ECDSA) + digital signatures!
│    📅 Week 7: 🕵️ MitM defence = "verified certificates"!
│    📅 Week 8.1: 📜 CA vouches for key ownership!
│
│    🔗 ඔබට flow එක මතක් කරන්න:
│
│    ① 🖥️ Server generates KEY PAIR (public + private)
│    ② 📝 Server creates CSR (contains public key + domain)
│    ③ 🏛️ CA VERIFIES domain ownership (DV/OV/EV! 🟣)
│    ④ 🔏 CA signs CSR hash with CA private key → CERT
│    ⑤ 📜 Server installs cert; KEEPS private key secret
│    ⑥ 🖥️ Client browser validates cert against ROOT CA store ✅
│    ═══════════════════════════════════════════════════════════════════
> ```

## 8.3 🔴 Authentication — Client & (Sometimes) Server

> ### 🔴 **"Authentication: the client verifies the server (and sometimes the reverse)."**

```
   👤 AUTHENTICATION — "දෙපැත්තටම verify!"
   ═══════════════════════════════════════════════════════════════════

   🔴 "The CLIENT VERIFIES THE SERVER (and sometimes the REVERSE)"
│
│   ① 🔒 NORMAL (very common!):
│      ┌──────────────────────────────────────────────────────┐
│      │ 👤 Client verifies 🖥️ Server                          │
│      │ 🖥️ ←── 📜 certificate ──                           │
│      │ ✅ "මේ site එක bank.lk ද? CA මගින් vouch කරලා!" │
│      │ 🛡️ Server ← does NOT verify client                  │
│      └──────────────────────────────────────────────────────┘
│      📌 "Only ONE certificate exchange — 1-RTT TLS 1.3"
│
│
│   ② 🔒🔒 MUTUAL TLS (mTLS! — both verify!):
│      ┌──────────────────────────────────────────────────────┐
│      │ 👤 Client verifies 🖥️ Server   ← ✅                │
│      │ 🖥️ Server verifies 👤 Client   ← ✅ (client cert!)  │
│      │ 🔐 "Both sides present certificates!"              │
│      └──────────────────────────────────────────────────────┘
│      🟣 "Used for API-to-API, banking, IoT, VPN portals!"
│      ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🎓 Certificate validation කරන check 5ක් (exam favourite!):**
> ```
│
│    ✅ Browser එක validate කරන checks:
│    ├── ① 📜 Is it signed by a TRUSTED CA? (chain to root!)
│    ├── ② 📅 Is it EXPIRED? (NotAfter date!)
│    ├── ③ 🌐 Does the NAME match? (hostname/SAN check!)
│    ├── ④ 🚫 Is it REVOKED? (CRL/OCSP check!)
│    └── ⑤ 🔑 Does the server hold the matching PRIVATE key?
│         (proof of possession — TLS handshake එකේ!)
│
│    ❌ ANY check fail → 🚫 "Certificate error!"
│    💡 "මේ 5ම Week 7 එකේ MitM එක defeat කරන්න පාවිසින්!"
│    ═══════════════════════════════════════════════════════════════════
> ```

## 8.4 🔴 Cipher Suites

> ### 🔴 **"Cipher suites: client and server negotiate which algorithms to use."**

```
   🔢 CIPHER SUITES — "Algorithms NEGOTIATE!"
   ═══════════════════════════════════════════════════════════════════

   🔴 "CLIENT and SERVER NEGOTIATE which ALGORITHMS to USE!"
│
│   🏷️ Cipher suite එකක නමක් දැනගන්න:
│   ┌──────────────────────────────────────────────────────┐
│   │ TLS_AES_256_GCM_SHA384                              │
│   │ ─────  ──────  ───  ────                            │
│   │  ①     ②      ③    ④                              │
│   │  │     │      │    └── 🔏 hash (SHA-384)            │
│   │  │     │      └─────── 🔄 mode (GCM)               │
│   │  │     └────────────── 🔐 cipher (AES-256)         │
│   │  └──────────────────── protocol version (TLS)       │
│   └──────────────────────────────────────────────────────┘
│
│   🤝 NEGOTIATION (ClientHello!)
│   ═══════════════════════════════════════════════════════════════════
│   👤 Client: "මට මේ suites OK! (list එකක් එවනවා)"        📋
│         │                                                 │
│         ▼                                                 │
│   🖥️ Server: "මම මේක pick කරනවා!" ✅ (best mutual)         ✅
│         │                                                 │
│         ▼                                                 │
│   ❌ NO COMMON suite → "handshake failure!" 💥
│
│   🛡️ "Server එක WEAK suite එකක් pick කළොත් = downgraded!" 🚨
│      (ඒ නිසා client ට MINIMUM strength enforce කරන්න ඕන!)
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **📋 Modern cipher suites (2026 — strong only!):**
> | 🟢 Suite | 🔐 Cipher | 🔄 Mode | ✅ Verdict |
> |---|---|---|---|
> | `TLS_AES_256_GCM_SHA384` | AES-256 | GCM | 🟢 **excellent** |
> | `TLS_AES_128_GCM_SHA256` | AES-128 | GCM | 🟢 **great** |
> | `TLS_CHACHA20_POLY1305_SHA256` | ChaCha20 | Poly1305 | 🟢 great (mobile) |
> | ~~`TLS_RSA_WITH_AES_128_CBC_SHA`~~ | AES-128 | CBC | 🔴 **WEAK** (no FS!) |
> | ~~`TLS_RSA_WITH_3DES_EDE_CBC_SHA`~~ | 3DES | CBC | 🔴 **BROKEN!** |
> | ~~`TLS_RSA_WITH_RC4_128_SHA`~~ | RC4 | — | 🔴 **BROKEN!** |
>
> 🔴 *"**Cipher suites**: client and server **negotiate** which **algorithms** to use."*

## 8.5 🔴 Forward Secrecy — ඉතාමත් important concept!

> ### 🔴 **"Forward secrecy: modern TLS keeps past sessions safe even if a key later leaks."**

```
   🔐 FORWARD SECRECY (FS / PFS) — "පරණ keys past sessions ට ආරක්ෂිතයි!"
   ═══════════════════════════════════════════════════════════════════

   🔴 "Modern TLS keeps PAST SESSIONS SAFE even if a KEY LATER LEAKS!"
│
│   ❌ OLD TLS (RSA key exchange) — NO forward secrecy! 💀
│   ═══════════════════════════════════════════════════════════════════
│      📅 Day 1: 🔑 Session 1 (key K1)
│      📅 Day 2: 🔑 Session 2 (key K2)
│         │
│         ▼
│      💀 Year 5: 😈 Attacker records ALL traffic (store now, decrypt later!)
│      💀 Year 10: 🔑 Server's LONG-TERM RSA key LEAKS (hack, subpoena)!
│         │
│         ▼
│      😱😱😱 Attacker decrypts **ALL PAST TRAFFIC**! (K1, K2, everything!)
│      😱 "ඒක නිසා forward secrecy නැති කරන්න ඕන!" 🔴
│
│
│   ✅ MODERN TLS (ECDHE!) — HAS forward secrecy! 🛡️
│   ═══════════════════════════════════════════════════════════════════
│      📅 Day 1: 🔑 Session 1 (temp ECDHE key)
│         🔒 long-term key leak උණත් K1 SAFE! (temp key කැබලිල්!)
│      📅 Day 2: 🔑 Session 2 (different temp key!)
│         🔒 long-term key leak උණත් K2 SAFE!
│
│      💡 "Each session has an EPHEMERAL key that is DELETED after use!"
│      🛡️ "ඒ නිසා FUTURE compromise ≠ PAST exposure!" ✅
│
│
│   🎓 TERM: "Ephemeral Diffie-Hellman (DHE / ECDHE)"
│      📅 P = forward secrecy, P = PFS (Perfect Forward Secrecy)
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧠 Temporal (time-based) diagram — ඔබට ප්‍රශ්න එන්න පුළුවන්:**
> ```
│
│   ❌ RSA KEY EXCHANGE (no FS):
│   ═══════════════════════════════════════════════════════════════════
│      🔑──────────────────────────────────────────────▶ 🖥️
│      server's PERMANENT key                            used for K1, K2...
│      │         │         │         │         │
│      ▼         ▼         ▼         ▼         ▼
│     S1        S2        S3        S4        S5   (sessions)
│      ╰──────────┴─────────┴─────────┴─────────╯
│               💀 ALL decryptable if permanent key leaks!
│
│   ✅ ECDHE (with FS):
│   ═══════════════════════════════════════════════════════════════════
│      🔑──────────────────────────────────────────────▶ 🖥️
│      permanent key (only for AUTHENTICATION, sign!)
│      │    🔑₁   🔑₂   🔑₃   🔑₄   🔑₅
│      │     │     │     │     │     │   (ephemeral, deleted!)
│      ▼     ▼     ▼     ▼     ▼     ▼
│     S1    S2    S3    S4    S5
│      ╰──╯   ╰──╯   ╰──╯   ╰──╯   ╰──╯
│       🔒     🔒     🔒     🔒     🔒   permanent key leak → still SAFE!
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 *"**Forward secrecy**: modern TLS keeps **past sessions safe** even if a key **later leaks**."*

---

# Part 9: 🤝 The TLS Handshake

> ### 🔴 **"Before any data flows, client and server agree on keys — securely."**
> ### 🔴 **"The client verifies the certificate, then both sides derive a shared session key."**

```
   🤝 THE TLS HANDSHAKE — 4 STEPS! 🤝
   ═══════════════════════════════════════════════════════════════════

   🔴 "BEFORE ANY DATA FLOWS, client and server AGREE ON KEYS
       — SECURELY!"
│
│   ① 👤 Client Hello     → "මම මේ cipher suites offer කරනවා!"
│   ② 🖥️ Server Hello     → "මම මේ cert + මේ suite select කරනවා!"
│   ③ 🔑 Key exchange     → "අපි session key derive කරනවා!"
│   ④ 🔒 Secure session   → "encrypt කරන traffic එක flow වෙනවා!"
   ═══════════════════════════════════════════════════════════════════
```

## 9.1 🔄 Step-by-Step

```
   🤝 TLS HANDSHAKE — FULL FLOW! 🤝
   ═══════════════════════════════════════════════════════════════════

   ① 👤 CLIENT HELLO — "offers cipher suites" 📋
   ═══════════════════════════════════════════════════════════════════
│
│      👤 Client                              🖥️ Server
│         │                                      │
│         │ ① ClientHello ────────────────────▶ │
│         │    📋 supported suites               │
│         │    🎲 client random                  │
│         │    🔑 key_share (ECDHE)              │
│         │    📜 (TLS1.3: SNI + ALPN)          │
│         │                                      │
│      "මට මේ algorithms OK:                      │
│       AES-256-GCM, ChaCha20...                 │
│       TLS 1.3 support තියෙනවා!"               │
│
│
│   ② 🖥️ SERVER HELLO — "sends its certificate" 📜
   ═══════════════════════════════════════════════════════════════════
│
│         │ ◀──────────────────── ② ServerHello │
│         │    ✅ selected suite (or HelloRetry!) │
│         │    🔑 key_share (ECDHE)              │
│         │    📜 CERTIFICATE (bank.lk!)         │
│         │    🔏 CertificateVerify (signature!) │
│         │    🏁 Finished (MAC!)                │
│         │                                      │
│      "📜 මේ cert එක validate කරන්න ඕන!      │
│       🏛️ CA ගේ signature check!                │
│       🌐 hostname එක bank.lk ද?                 │
│       📅 expired නේද?                          │
│       🚫 CRL check!                            │
│       ❌ FAIL → ABORT! 🙅"
│
│
│   ③ 🔑 KEY EXCHANGE — "derive a session key" 🔐
   ═══════════════════════════════════════════════════════════════════
│
│         │ ③ (Client) Finished ───────────────▶ │
│         │                                      │
│      "🧮 ECDHE math: both sides derive the     │
│       SAME session key!                        │
│       (Diffie-Hellman magic! 🎩)               │
│       🤫 ඒක PRIVATE — attacker ට දනන්න බැරියි!"
│
│
│   ④ 🔒 SECURE SESSION — "encrypted traffic" 🛡️
   ═══════════════════════════════════════════════════════════════════
│
│         │ ═══════ TLS 1.3: application data    │
│         │ ═══════ can flow right after          │
│         │        ServerHello (1-RTT!)            │
│         │ ◀════════════════════════════════════▶│
│         │    🔒🔒🔒 ENCRYPTED DATA! 🔒🔒🔒        │
│         │                                      │
│      "🎉 දැන් ඔක්කොම ENCRYPTED!               │
│       👂 eavesdropper ට USELESS (W7! ✅)"
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🔴 *"**Before any data flows**, client and server **agree on keys** — securely."*
> 🔴 *"**Client Hello** offers **cipher suites**."*
> 🔴 *"**Server Hello** sends its **certificate**."*
> 🔴 *"**Key exchange** derives a **session key**."*
> 🔴 *"**Secure session** = **encrypted traffic**."*
> 🔴 *"The **client verifies the certificate**, then both sides derive a **shared session key**."*

## 9.2 📊 Step Summary Table

| # | 🟢 Step | 🟢 Source wording | 🔴 Key point | 🛡️ Week 7 attack it stops |
|---|---|---|---|---|
| ① | 👤 **Client Hello** | "offers cipher suites" | 📋 algorithms + 🎲 random + 🔑 key_share | 🎭 downgrade prevention! |
| ② | 🖥️ **Server Hello** | "sends its certificate" | 📜 cert + 🔏 proof of key | 🕵️ **MitM fake CA!** |
| ③ | 🔑 **Key exchange** | "derive a session key" | 🤝 ECDHE → shared secret | 🕵️ MitM (no key knowledge) |
| ④ | 🔒 **Secure session** | "encrypted traffic" | 🔐 all data now protected | 👂 **sniffing!** |

## 9.3 🟣 TLS 1.2 vs 1.3

> 🟣 **🟣 ඔබට exam bonus ඕන (PPA notes වලට!):**
> ```
│
│    📊 TLS 1.2 vs TLS 1.3 — important differences!
│    ═══════════════════════════════════════════════════════════════════
│
│    🟢 Aspect        │ TLS 1.2                │ TLS 1.3 ✅ NEW
│    ────────────────┼────────────────────────┼──────────────────────
│    🔐 Ciphers       │ CBC or GCM             │ GCM / ChaCha20 ONLY
│    🔑 Key exchange  │ RSA or (EC)DHE         │ (EC)DHE ONLY ✅ FS!
│    🔐 FS required?  │ optional               │ MANDATORY ✅
│    🔢 Handshake     │ 2-RTT (full)           │ 1-RTT ✅ (+0-RTT)
│    ⚠️ Weak ciphers  │ possible (downgrade)   │ REMOVED ✅
│    🗜️ Older suites  │ present                │ ❌ removed
│    ═══════════════════════════════════════════════════════════════════
│
│    💡 "TLS 1.3 = simpler + faster + SAFER!"
│    🔴 "CBC modes (vulnerable to padding oracles!) GONE!" 🛡️
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧠 ECDHE math එක ටිකක් (W3 Diffie-Hellman!):**
> ```
│
│    🎩 DIFFIE-HELLMAN (how both derive the SAME key, secretly!)
│    ═══════════════════════════════════════════════════════════════════
│
│         🤝 Public knowledge: prime p, generator g
│
│    👤 Client: picks  a  (secret!)   → A = g^a mod p
│       │         A is PUBLIC
│       ▼
│    🖥️ Server: picks  b  (secret!)   → B = g^b mod p
│                 │         B is PUBLIC
│                 ▼
│    🔐 SHARED SECRET:
│       👤 Client computes:  B^a = g^(ab) mod p  ✅
│       🖥️ Server computes:  A^b = g^(ab) mod p  ✅
│
│    😱 Attacker sees A, B, p, g — ඒත් ab compute කරන්න
│       "discrete logarithm" solve කරන්න ඕන → COMPUTATIONALLY INFEASIBLE! 🧮
│
│    🎯 Modern: ELLIPTIC CURVE version (ECDHE) = faster + same security! ✅
│    💡 Plus: ECDHE keys are EPHEMERAL → forward secrecy! (Part 8.5)
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 10: 🐚 SSH — Secure Remote Access

> ### 🔴 **"Encrypted admin: replaces insecure Telnet for managing servers."**
> ### 🟢 **"Key-based login: stronger than passwords and ideal for automation."**
> ### 🟢 **"Tunnelling: can forward ports and carry other protocols securely."**
> ### 🟢 **"Ubiquitous: the default for Linux servers and network devices."**

```
   🐚 SSH — SECURE SHELL! 🐚
   ═══════════════════════════════════════════════════════════════════

   🔴 "ENCRYPTED ADMIN — replaces INSECURE TELNET!"
│
│   📞 Telnet (port 23)  = 😱 passwords PLAINTEXT on the wire!
│   🐚 SSH   (port 22)  = 🔐 everything ENCRYPTED!
│
│   ═══════════════════════════════════════════════════════════════════
│
│   👤 Nimal: ❌ telnet server.lk  → 🔓 password ගැන්‍යාම ගන්න පුළුවන්!
│   👤 Nimal: ✅ ssh nimal@server.lk → 🔐 ඔක්කොම encrypted!
│   ═══════════════════════════════════════════════════════════════════
```

## 10.1 🔴 Encrypted Admin — Telnet Replacement

> ### 🔴 **"Encrypted admin: replaces insecure Telnet for managing servers."**

```
   📞 Telnet vs 🐚 SSH — ඔබට ප්‍රශ්නද? 😱
   ═══════════════════════════════════════════════════════════════════

   ❌ TELNET (port 23) — INSECURE! 💀
   ═══════════════════════════════════════════════════════════════════
      👤 Nimal ──telnet──▶ 🖥️ Server
              "nimal / P@ssw0rd"  ← 😱 PLAINTEXT!
                    │
                    ▼
              👂 Attacker: "P@ssw0rd ගත්තා! 😈"
│
│      😱 Other problems: no encryption, no key auth, no integrity
│
│
   ✅ SSH (port 22) — SECURE! 🛡️
   ═══════════════════════════════════════════════════════════════════
      👤 Nimal ──ssh─────▶ 🖥️ Server
              "🔒🔒🔒🔒🔒🔒🔒🔒🔒🔒"  ← ENCRYPTED!
                    │
                    ▼
              👂 Attacker: "😱 USELESS CIPHERTEXT!" (W7! ✅)
│
│      🛡️ Also: key auth, integrity (no tampering!), tunnelling
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🎓 Practical SSH commands (ඔබට ඕන!):**
> ```
│
│    🐚 SSH COMMAND CHEAT SHEET
│    ═══════════════════════════════════════════════════════════════════
│
│    🔌 LOGIN
│    ├── ssh nimal@server.lk              → login as nimal
│    ├── ssh nimal@192.168.1.10           → by IP
│    └── ssh -p 2222 nimal@server.lk      → custom port
│
│    🔑 KEY-BASED AUTH (Part 10.2!)
│    ├── ssh-keygen -t ed25519            → generate key pair!
│    ├── ssh-copy-id nimal@server.lk      → copy public key
│    └── ssh -i ~/.ssh/mykey nimal@server.lk → use specific key
│
│    🔒 SECURE OPTIONS
│    ├── ssh -L 8080:localhost:80 ...     → local port forward (tunnel!)
│    ├── ssh -R 9000:localhost:9000 ...   → remote port forward
│    └── ssh -D 1080 ...                  → SOCKS proxy (dynamic!)
│
│    📁 FILE TRANSFER (also encrypted! W7's scp/sftp)
│    ├── scp file.lk nimal@server.lk:/tmp/ → copy securely
│    └── sftp nimal@server.lk               → interactive
│
│    💡 "scp = Secure Copy (SSH මගින්!) — plain `cp` එක නොවේ!"
│    ═══════════════════════════════════════════════════════════════════
> ```

## 10.2 🟢 Key-Based Login

> ### 🟢 **"Key-based login: stronger than passwords and ideal for automation."**

```
   🔑 KEY-BASED LOGIN — "Password ට වඩා STRONG!"
   ═══════════════════════════════════════════════════════════════════

   🟢 "Stronger than PASSWORDS and IDEAL for AUTOMATION!"
│
│   🔐 ASYMMETRIC (W3!) — key PAIR:
│   ┌──────────────────────────────────────────────────────┐
│   │ 🔒 PRIVATE KEY (ඔබගේ laptop එකේ, 🔐 SECRET!)       │
│   │    → "මම මේකට proof දෙනවා!"                        │
│   │                                                      │
│   │ 🔑 PUBLIC KEY (server එකේ, 🌐 ලැබිය යුතුයි!)     │
│   │    → "මේකෙන් verify කරන්න!"                     │
│   └──────────────────────────────────────────────────────┘
│
│   📝 FLOW:
│      👤 Nimal runs: ssh nimal@server.lk
│         │  📤 sends: PUBLIC key (safe to send!)
│         ▼
│      🖥️ Server checks: "is this key in authorized_keys?" ✅
│         │  If YES → 🔓 login WITHOUT password!
│         ▼
│      ✅ Session established (encrypted!)
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🔑 Password vs Key Auth (comparison table!):**
> | 🟢 Aspect | 🔑 Password | 🔑 SSH Key |
> |---|---|---|
> | **Strength** | 🟡 weak (guessable, reused) | 🔴 **very strong** (2048+ bit) |
> | **Phishing risk** | 😱 YES (type into fake page) | 🟢 lower (key won't "type") |
> | **Automation** | ❌ bad (scripts store passwords!) | 🟢 **ideal** ✅ |
> | **Sharing** | 😱 (people share passwords) | 🟡 give per-machine keys |
> | **Rotation** | 😱 painful | 🟢 easy (new key, revoke old) |
> | **Memory** | 😱 humans memorize | 🟢 machines store securely |
> | **User factor** | 🔑 know | 🟡 **have** (private key file) |
>
> 🟢 *"**Key-based login**: stronger than **passwords** and ideal for **automation**."*
> 💡 "Best practice: **keys ONLY** — disable password login (`PasswordAuthentication no`)!"

## 10.3 🟢 Tunnelling

> ### 🟢 **"Tunnelling: can forward ports and carry other protocols securely."**

```
   🕳️ SSH TUNNELLING — "Port forward කරනවා!"
   ═══════════════════════════════════════════════════════════════════

   🟢 "Can FORWARD PORTS and CARRY OTHER PROTOCOLS SECURELY!"
│
│   🔗 SSH tunnel = තවත්තු ENCRYPTED pipe! (VPN එකක කොෂණයක්!)
│
│   💻 LOCAL FORWARD (ssh -L):
│   ═══════════════════════════════════════════════════════════════════
│      💻 Nimal's laptop: localhost:8080
│              │
│              │ 🔐 SSH tunnel
│              ▼
│         🖥️ server.lk: 127.0.0.1:3306 (MySQL!)
│
│      🎯 "DB එක ONLY server එකෙන් access කරන්න පුළුවන්!
│         VPN එකක් ඕන නැතුව, DB එක public කරන්නත් ඕන නැත!"
│
│
│   🔁 REMOTE FORWARD (ssh -R):
   ═══════════════════════════════════════════════════════════════════
│      🖥️ server.lk: 9000 ◀──── 🔐 ────▶ 💻 laptop: 3000
│
│      🎯 "User ට remote server එකේ port එකකට access!"
│
│
│   🌐 SOCKS PROXY (ssh -D):
   ═══════════════════════════════════════════════════════════════════
│      💻 localhost:1080 ──▶ 🌐 ANY internet (through tunnel!)
│      🎯 Browser → SOCKS5 proxy → encrypted!
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🔗 "Carry other protocols" — අර්ථය:**
> ```
│
│    🔄 SSH tunnel එකක් packet protocol එකක්ම wrap කරනවා:
│
│    🖥️ ssh -L 2525:mail.server.lk:25  → send email SECURELY!
│    💻 ssh -L 3307:db.internal:3306   → MySQL over SSH!
│    🌐 ssh -D 1080                     → browse via SOCKS!
│
│    💡 "එක tunnel එකකින් MULTIPLE protocols carry කරන්න පුළුවන්!"
│    ═══════════════════════════════════════════════════════════════════
> ```

## 10.4 🟢 Ubiquitous

> ### 🟢 **"Ubiquitous: the default for Linux servers and network devices."**

```
   🐚 SSH IS EVERYWHERE! 🌍
   ═══════════════════════════════════════════════════════════════════

   🟢 "UBIQUITOUS: the DEFAULT for LINUX SERVERS
       and NETWORK DEVICES!"
│
│   📍 WHERE YOU'LL USE SSH:
│   ┌──────────────────────────────────────────────────────┐
│   │ 🐧 Linux servers       → ssh (default!)              │
│   │ 🌐 Network devices     → ssh (routers, switches!)  │
│   │ ☁️ Cloud (AWS/Azure)   → ssh (or SSM/ Bastion)     │
│   │ 📱 Android/iOS         → Termius, JuiceSSH, Blink   │
│   │ 💻 Windows              → OpenSSH (built-in since 2019!)│
│   │ 🔧 Git                  → git@github.com (SSH keys!)│
│   │ 🐳 Containers          → docker exec, CI/CD         │
│   │ 🏗️ Ansible             → ssh-based automation!      │
│   └──────────────────────────────────────────────────────┘
│
│   💡 "ඔබ device එකක් configure කරන්නකොට,
│       console cable එක නැතුව SSH පාවිච්චි කරනවා!" 🖥️→🌐
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🛡️ SSH SECURITY HARDENING (real-world best practice!):**
> ```
│
│    🛡️ ① DISABLE PASSWORD LOGIN (keys only!)
│       📝 PasswordAuthentication no
│       📝 PermitRootLogin no
│
│    🛡️ ② CHANGE PORT (22 → 2222) — reduce noise 🟡 (security by obscurity!)
│
│    🛡️ ③ FIREWALL / FAIL2BAN — block brute force! 🔥
│
│    🛡️ ④ KEY TYPES ONLY — ed25519 or rsa-sha2-512 🔑
│       🚫 ssh-rsa (SHA-1!) DISABLE!
│
│    🛡️ ⑤ ALLOWLIST — only office IPs 🛡️
│
│    🛡️ ⑥ AUDIT LOGS — /var/log/auth.log 📊
│
│    🛡️ ⑦ 802.1X / VPN + MFA for admin access 🏢
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 *"**Encrypted admin**: replaces insecure **Telnet** for managing servers."*
> 🟢 *"**Key-based login**: stronger than **passwords** and ideal for **automation**."*
> 🟢 *"**Tunnelling**: can **forward ports** and **carry other protocols** securely."*
> 🟢 *"**Ubiquitous**: the **default** for **Linux servers** and **network devices**."*

---

# Part 11: 🏗️ Network Segmentation & VLANs

> ### 🔴 **"Segmentation: divide the network into isolated zones by function or sensitivity."**
> ### 🔴 **"VLANs: logically separate traffic on the same physical switch."**
> ### 🔴 **"Contain breaches: a compromise in one zone can't freely reach the others."**
> ### 🟢 **"Least access: only permit the flows each zone genuinely needs."**
> ### 🔵 **"Microsegmentation: per-workload policies for very fine-grained control."**

```
   🏗️ SEGMENTATION — "Network එක ZONES වලට බෙදනවා!"
   ═══════════════════════════════════════════════════════════════════

   🔴 "Divide the network into ISOLATED ZONES
       BY FUNCTION or SENSITIVITY!"
│
│   ❌ FLAT network = 😱 ඔක්කොම එකට connect!
│   ✅ SEGMENTED network = 🛡️ zones separated, traffic CONTROLLED!
│   ═══════════════════════════════════════════════════════════════════
```

## 11.1 🔴 VLANs

> ### 🔴 **"VLANs: logically separate traffic on the same physical switch."**

```
   🏗️ VLANs — "එක SWITCH එකක, LOGICAL separation!"
   ═══════════════════════════════════════════════════════════════════

   🔴 "LOGICALLY SEPARATE traffic on the SAME PHYSICAL SWITCH!"
│
│   🧠 VLAN = Virtual LAN
│   💡 "Same cables, same switches — but LOGICALLY different networks!"
│
│   🖥️ ONE PHYSICAL SWITCH = multiple logical networks!
│   ═══════════════════════════════════════════════════════════════════
│
│      🔌 Switch port 1,2,3  →  VLAN 10 (Users)    🧑‍💻
│      🔌 Switch port 4,5     →  VLAN 20 (Servers)  🖥️
│      🔌 Switch port 6       →  VLAN 30 (Guest)    👥
│      🔌 Switch port 7       →  VLAN 40 (IP Phones)☎️
│      🔌 Switch port 8 (trunk) → carries ALL VLANs 🔀
│
│   ═══════════════════════════════════════════════════════════════════
> ```

```
   🖥️ ONE SWITCH — MULTIPLE VLANs (before / after!)

   ❌ BEFORE (one broadcast domain!):
   ┌──────────────────────────────────────────────┐
   │ 🖥️🖥️🖥️🖥️🖥️🖥️🖥️🖥️🖥️  ALL in VLAN 1                │
   │ 📢 broadcast goes EVERYWHERE!                 │
   │ 😱 Guest laptop → reaches servers!            │
   │ 😱 One infection → ALL infected (broadcast!)   │
   └──────────────────────────────────────────────┘

   ✅ AFTER (VLANs!):
   ┌───────────────┐ ┌───────────────┐ ┌───────────────┐
   │ VLAN 10       │ │ VLAN 20       │ │ VLAN 30       │
   │ 🧑‍💻 Users     │ │ 🖥️ Servers    │ │ 👥 Guest      │
   │               │ │               │ │               │
   │ 10.0.10.0/24  │ │ 10.0.20.0/24  │ │ 10.0.30.0/24  │
   └───────────────┘ └───────────────┘ └───────────────┘
         🔒                🔒                🔒
      separation        separation        separation
```

> 🟣 **🎓 VLAN කරන ක්‍රම (exam ට!):**
> ```
│
│    🔀 TAGGING MECHANISMS
│    ═══════════════════════════════════════════════════════════════════
│
│    🏷️ 802.1Q (Dot1Q) — THE standard!
│    │  📦 Ethernet frame එකට 4-byte TAG එකක් දානවා:
│    │  ┌────────────────────────────────────────────────┐
│    │  │ DA (6) │ SA (6) │ 0x8100 │ VLAN ID (4) │ ... │
│    │  │ MAC     │ MAC    │ TPID   │ 0x00A = VLAN 10│
│    │  └────────────────────────────────────────────────┘
│    │  🎯 VLAN ID = 12 bits → 4094 VLANs (0 & 4095 reserved!)
│    │
│    ├── 🖥️ ACCESS PORT — 1 port = 1 VLAN (untagged)
│    │  💡 "user ට tag ගැන කියන්නත් ඕන නැත!"
│    │
│    └── 🔀 TRUNK PORT — carries MULTIPLE VLANs (tagged)
│       🔀 "Switch-to-switch, switch-to-router" links!
│       💡 Inter-VLAN routing ට router-on-a-stick හෝ L3 switch!
│
│    ═══════════════════════════════════════════════════════════════════
> ```

## 11.2 🔴 Contain Breaches

> ### 🔴 **"Contain breaches: a compromise in one zone can't freely reach the others."**

```
   🔴 "A COMPROMISE IN ONE ZONE CAN'T FREELY REACH THE OTHERS!"
   ═══════════════════════════════════════════════════════════════════

   🦠 RANSOMWARE SCENARIO (W6 connection!)
   ═══════════════════════════════════════════════════════════════════
│
│   ❌ WITHOUT segmentation:
│      🦠💀💀💀💀💀💀💀💀💀💀💀💀💀  entire network!
│      😱 1 click → WHOLE company down!
│
│   ✅ WITH segmentation:
│      ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐
│      │ VLAN 10│  │ VLAN 10│  │ VLAN 20│  │ VLAN 30│
│      │  🦠💀  │  │  🦠💀  │  │   ✅   │  │   ✅   │
│      │ infected│ │ infected│ │ safe!  │  │ safe!  │
│      └────────┘  └────────┘  └────────┘  └────────┘
│                     🔒 ACL between VLANs = CONTAINED! 🛡️
│      💡 "Containment බිය වුණත් damage LIMITED!"
│
│   ═══════════════════════════════════════════════════════════════════
> ```

## 11.3 🟢 Least Access

> ### 🟢 **"Least access: only permit the flows each zone genuinely needs."**

```
   🟢 "ONLY PERMIT THE FLOWS EACH ZONE GENUINELY NEEDS!"
   ═══════════════════════════════════════════════════════════════════

   🔑 "LEAST ACCESS" = අවශ්‍ය flows විතරක්! (W4 least privilege!)
│
│   ┌──────────────────────────────────────────────────────────┐
│   │ 🔁 FLOW MATRIX — ✅ = allow, ❌ = deny                   │
│   ├──────────────┬────────┬────────┬────────┬────────┬───────┤
│   │ From \ To   │ Users  │ Servers│ Guest  │ Guest │       │
│   ├──────────────┼────────┼────────┼────────┼───────┼───────┤
│   │ 👤 Users     │   ✅   │  :443  │   ❌   │  ❌   │ 80/443│
│   │ 🖥️ Servers   │   ❌   │   ✅   │   ❌   │  ❌   │ 25    │
│   │ 👥 Guest     │   ❌   │   ❌   │   ✅   │  ❌   │ 80    │
│   └──────────────┴────────┴────────┴────────┴───────┴───────┘
│                              ↑
│                    🔒 default = DENY!
│
│   💡 "ඒකට නිසා compromise වුණත් spread වෙන්නේ නැත!"
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **📋 Common segmentation by function/sensitivity (ඔබට ඕන!):**
> | 🏗️ Zone | 🎯 Function | 🔐 Sensitivity | 🟢 Typical traffic |
> |---|---|---|---|
> | 👤 **Users VLAN** | staff PCs | 🟡 medium | HTTP/S, DNS, email |
> | 🖥️ **Server VLAN** | app/DB servers | 🔴 high | app ports only |
> | 👥 **Guest VLAN** | visitors | ⚪ none | internet only! |
> | 💰 **Finance VLAN** | accounting | 🔴 very high | ERP only |
> | 🧪 **Lab VLAN** | research | 🟡 medium | isolated |
> | 📱 **IP Phone VLAN** | VoIP | 🟢 | voice + DHCP |
> | 🖧 **Management VLAN** | switch/router admin | 🔴 critical | SSH/SNMP only! |
> | 📹 **CCTV VLAN** | cameras | 🟡 | RTSP, no internet! |
>
> 🧠 *"By **function** or **sensitivity**"* — slide එකේ exact words!

## 11.4 🔵 Microsegmentation

> ### 🔵 **"Microsegmentation: per-workload policies for very fine-grained control."**

```
   🔵 MICROSEGMENTATION — "PER-WORKLOAD policies!"
   ═══════════════════════════════════════════════════════════════════

   🔵 "PER-WORKLOAD POLICIES for VERY FINE-GRAINED CONTROL!"
│
│   🏗️ Segmentation = ලොකු බෙදුම (VLAN = group)
│   🔬 Microsegmentation = කුඩා බෙදුම (per workload/service!)
│
│   ═══════════════════════════════════════════════════════════════════
│
│   🏗️ TRADITIONAL (VLAN එකක 50 servers = එකම zone! 😬)
│   ┌──────────────────────────────────────────────────────┐
│   │ VLAN 20: [db1][db2][web1][mail1][backup][print]...   │
│   │ 😱 print server compromise → db reachable?!          │
│   └──────────────────────────────────────────────────────┘
│
│   🔬 MICROSEGMENTATION (per workload! 🛡️)
│   ┌──────┬──────┬──────┬──────┬────────┬──────────────┐
│   │ db1  │ db2  │ web1 │ mail1│ backup │ print        │
│   │ ──── │ ──── │ ──── │ ──── │ ────── │ ────         │
│   │ only │ only │ only │ only │ only   │ only         │
│   │ app1 │ app1 │ www  │ 25   │ db1-2  │ localhost    │
│   └──────┴──────┴──────┴──────┴────────┴──────────────┘
│     🔒     🔒     🔒     🔒      🔒        🔒
│   🛡️ "Print server → DB = DENIED by policy!"
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🎓 Segmentation types (comparison!):**
> | 🟢 Type | 🟢 Granularity | 🟢 Tech | 🟢 Deployment |
> |---|---|---|---|
> | 🏗️ **VLAN segmentation** | group/port | 802.1Q switches | 🟢 simple, cheap |
> | 🔒 **Subnet segmentation** | network | routing + ACLs | 🟢 common |
> | 🔬 **Microsegmentation** | per-workload | host firewalls, VXLAN, SDN | 🔴 complex, powerful |
>
> 🔵 *"**Microsegmentation**: **per-workload policies** for **very fine-grained control**."*
>
> 🟣 **🟣 Zero Trust link (Part 2 එකේ teaser!):**
> ```
│
│    🔬 Microsegmentation = "ZERO TRUST NETWORKING" ගොඩක්!
│    🎯 "Never trust, always verify" — හැම workload එකකටම own policy!
│    📅 Week 8.2 එකේ ZERO TRUST ගැන විස්තර! ✅
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🔴 *"**Segmentation**: divide the network into **isolated zones** by **function or sensitivity**."*
> 🔴 *"**VLANs**: **logically separate** traffic on the **same physical switch**."*
> 🔴 *"**Contain breaches**: a compromise in one zone **can't freely reach the others**."*
> 🟢 *"**Least access**: only permit the flows each zone **genuinely needs**."*
> 🔵 *"**Microsegmentation**: **per-workload policies** for **very fine-grained control**."*

---

# Part 12: 🧱 DMZ Architecture

> ### 🔴 **"A DMZ isolates public-facing servers between two firewalls."**
> ### 🔴 **"Breach the web server and the attacker is still TRAPPED in the DMZ — not on the internal LAN."**

```
   🧱 DMZ — DEMILITARIZED ZONE! 🧱
   ═══════════════════════════════════════════════════════════════════

   🔴 "ISOLATES PUBLIC-FACING SERVERS BETWEEN TWO FIREWALLS!"
│
│   🧠 DMZ = "යුද්ධ කලාපය" — neither fully inside nor outside! ⚔️
│      🌐 untrusted  ← 🧱 →  🧱  →  🏠 trusted
│                  DMZ
│
│   ═══════════════════════════════════════════════════════════════════
> ```

```
   🧱 DMZ ARCHITECTURE — ඔබේ diagram එකම!
   ═══════════════════════════════════════════════════════════════════

   🌐 Internet (untrusted)
   ┌──────────────────────────────────────────────────────────┐
   │                                                          │
   │  👥 Attackers 😈   ☁️   🛡️ FIREWALL (OUTER)               │
   │                       🔥 inbound rules: 443/80 → DMZ     │
   │                              │                           │
   │                              ▼                           │
   │                    ┌─────────────────┐                   │
   │                    │   🧱 DMZ        │                   │
   │                    │  🌐 web / mail  │  ← public-facing! │
   │                    │  🖥️ DNS / proxy │                   │
   │                    └────────┬────────┘                   │
   │                             │                            │
   │                   🛡️ FIREWALL (INNER)                   │
   │                   🔥 strict: DMZ → LAN only essentials    │
   │                             │                            │
   │                             ▼                            │
   │                    ┌─────────────────┐                   │
   │                    │ 🏠 Internal LAN │  ← TRUSTED!      │
   │                    │ 💻 workstations  │                   │
   │                    │ 🗄️ DB, file srv  │                   │
   │                    │ 🔒 admin panels  │                   │
   │                    └─────────────────┘                   │
   └──────────────────────────────────────────────────────────┘
   ═══════════════════════════════════════════════════════════════════
> ```

## 12.1 🔴 The Key Promise — "Trapped in the DMZ"

> ### 🔴 **"Breach the web server and the attacker is still trapped in the DMZ — not on the internal LAN."**

```
   😈 ATTACK SCENARIO — ඔබට ප්‍රශ්නද? 🔥
   ═══════════════════════════════════════════════════════════════════

   😈 Attacker: exploits web server vulnerability!
│
│   ① 😈 Exploit web.lk (DMZ)
│         │  💀 Got shell access!
│         ▼
│   ② 😈 Attacker now INSIDE DMZ: 10.0.20.5
│         │
│         │  🧑‍💻 "Next: reach the internal LAN (10.0.10.x)..."
│         │  😱 Attempts: ssh 10.0.10.50 ❌ BLOCKED by inner FW
│         │  😱 Attempts: mysql 10.0.10.30:3306 ❌ BLOCKED!
│         │  😱 Attempts: 10.0.10.0/24 scan ❌ BLOCKED!
│         ▼
│   ③ 🛑 **TRAPPED IN THE DMZ!**
│      🔒 "NOT on the internal LAN!" ✅
│      🧹 Response team can isolate & wipe the server safely
│
│   💡 "DMZ එක = a CONTROLLED SACRIFICE ZONE!" 🎯
│      Breach වුණත් damage BOUNDED!
│   ═══════════════════════════════════════════════════════════════════
> ```

## 12.2 🧠 DMZ Rule Design (ඔබට ඕන!)

```
   🔥 FIREWALL RULE PATTERNS — DMZ! 🔥
   ═══════════════════════════════════════════════════════════════════

   🧱 OUTER firewall (Internet → DMZ):
   ┌──────────────────────────────────────────────────────┐
   │ ✅ ALLOW  Internet → DMZ:80/443   (web, public!)     │
   │ ✅ ALLOW  Internet → DMZ:25       (mail, public!)     │
   │ ✅ ALLOW  Internet → DMZ:53       (DNS!)              │
   │ 🛑 DENY   Internet → DMZ:22/3389  (NO admin from net!)│
   │ 🛑 DENY   Internet → LAN         (jump to LAN!)      │
   │ 🛑 DENY   Internet → Internal zones ❌❌             │
   └──────────────────────────────────────────────────────┘

   🔥 INNER firewall (DMZ ↔ LAN):
   ┌──────────────────────────────────────────────────────┐
   │ ✅ ALLOW  DMZ → LAN:443    (DMZ web → internal API)  │
   │ ✅ ALLOW  DMZ → LAN:25     (DMZ mail → internal MX)  │
   │ ✅ ALLOW  DMZ → LAN:123     (DMZ → NTP, time sync!)  │
   │ 🛑 DENY   DMZ → LAN:22     (no SSH into LAN!)        │
   │ 🛑 DENY   DMZ → LAN:3389   (no RDP into LAN!)        │
   │ 🛑 DENY   DMZ → LAN:3306   (DMZ must NOT touch DB!)  │
   │ 🛑 DENY   DMZ → LAN:445    (no SMB!)                 │
   │ 🛑 DENY   DMZ → LAN:any    (default-deny!) ✅        │
   └──────────────────────────────────────────────────────┘

   💡 "DMZ → LAN = ALLOW LIST ONLY! (whitelist mindset)"
   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **📋 What's IN a DMZ vs NOT (exam favourite!):**
> | 🧱 Place in DMZ ✅ | 🚫 NEVER in DMZ | 🏠 Internal LAN only |
> |---|---|---|
> | 🌐 Web server (public) | 🗄️ Database | 💻 Workstations |
> | 📧 Mail server (relay) | 🔑 Domain controller | 🗄️ Internal DB |
> | 🌐 DNS (public) | 🔐 Certificate/private keys | 🔒 Admin panels |
> | 🔄 Reverse proxy | 💳 Payment DB | 🖧 Core routers |
> | 📊 Monitoring collector | 👤 User devices | 🔐 Key management |
> | 🖥️ VPN concentrator | — | 🗂️ File servers |
>
> 🟣 **🟣 DMZ variants (bonus):**
> ```
│
│    🧱 ① SCREAMING FORTRESS — 3+ firewalls, dual DMZ (high security!)
│    🧱 ② SINGLE DMZ — 2 firewalls, 1 DMZ (most common ✅)
│    🧱 ③ SERVICE-ORIENTED DMZ — per-service DMZs (web DMZ, mail DMZ)
│    🧱 ④ MULTI-TIER — e-commerce with app/db tiers
│
│    💡 "Course එකේ = 2 firewalls between DMZ!" (slide 15) ✅
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🔴 *"A **DMZ** isolates public-facing servers **between two firewalls**."*
> 🔴 *"**Internet** = untrusted | **DMZ** = web/mail | **Internal LAN** = trusted."*
> 🔴 *"**Outer** firewall | **Inner** firewall."*
> 🔴 *"**Breach** the web server and the attacker is still **trapped in the DMZ** — **not on the internal LAN**."*
>
> 🟣 **🔗 Week 5 connection:** ඔබ Week 5 එකේ DMZ ඉගෙනගත්තා! මේක same concept එක — architecture එක detail කරලා + attack perspective එකෙන්! ✅

---

# Part 13: 🔄 Proxies & Reverse Proxies

> ### 🔴 **"Forward proxy: clients reach the internet through it — filtering, caching, logging."**
> ### 🔴 **"Reverse proxy: sits in front of servers for load balancing and TLS termination."**
> ### 🟢 **"Inspection point: a natural place to filter and monitor traffic."**
> ### 🟢 **"Concealment: the real servers' addresses stay hidden from clients."**

```
   🔄 PROXIES — "FORWARD vs REVERSE!" 🔄
   ═══════════════════════════════════════════════════════════════════

   🔀 FORWARD proxy    → 🖥️ clients reach INTERNET through it
   🔃 REVERSE proxy    → 👥 clients reach SERVERS through it
│
│   ═══════════════════════════════════════════════════════════════════
> ```

## 13.1 🔀 Forward Proxy

> ### 🔴 **"Forward proxy: clients reach the internet through it — filtering, caching, logging."**

```
   🔀 FORWARD PROXY — "CLIENTS → INTERNET"
   ═══════════════════════════════════════════════════════════════════

   🔴 "Clients reach the INTERNET through it —
       FILTERING, CACHING, LOGGING!"
│
│   🔀 = "ඉදිරියට! (forward)" — client ගේ direction එකට!
│
│   ┌──────────────────────────────────────────────────────┐
│   │ 👤 Client ──▶ 🔀 PROXY ──▶ 🌐 Internet               │
│   │  10.0.1.5     10.0.0.9      (proxy's IP seen!)      │
│   └──────────────────────────────────────────────────────┘
│
│   🎯 3 CORE FUNCTIONS (source!):
│   ═══════════════════════════════════════════════════════════════════
│
│   📋 ① FILTERING
│      ├── 🛑 Block specific URLs (malware sites!)
│      ├── 🛑 Block categories (gambling, adult!)
│      └── 🛡️ WAF-like content control
│
│   ⚡ ② CACHING
│      ├── 💾 Store frequently-requested pages locally
│      ├── ⚡ "YouTube cached → 10 Gbps instead of 1 Mbps!"
│      └── 💰 Saves bandwidth + money!
│
│   📊 ③ LOGGING
│      ├── 📝 Who visited what, when
│      ├── 🔍 Forensics + compliance
│      └── 👤 User accountability!
│
│   💡 Bonus: 🕵️ anonymity (real IP hidden), 📊 bandwidth control
│   ═══════════════════════════════════════════════════════════════════
> ```

## 13.2 🔃 Reverse Proxy

> ### 🔴 **"Reverse proxy: sits in front of servers for load balancing and TLS termination."**

```
   🔃 REVERSE PROXY — "CLIENTS → SERVERS"
   ═══════════════════════════════════════════════════════════════════

   🔴 "SITS IN FRONT OF SERVERS for LOAD BALANCING
       and TLS TERMINATION!"
│
│   🔃 = "පිටුපසට! (reverse)" — server ගේ direction එකට!
│
│   ┌──────────────────────────────────────────────────────┐
│   │ 👥 Clients ──▶ 🔃 REVERSE PROXY ──▶ 🖥️ Servers       │
│   │  see only       203.0.113.10     10.0.20.5 (hidden!)│
│   │  the proxy      (LB + TLS)        10.0.20.6        │
│   └──────────────────────────────────────────────────────┘
│
│   🎯 2 CORE FUNCTIONS (source!):
│   ═══════════════════════════════════════════════════════════════════
│
│   ⚖️ ① LOAD BALANCING
│      ├── 🔀 Distribute requests across N servers
│      ├── ⚖️ Least-connections / round-robin / IP hash
│      ├── 📈 Handle traffic spikes!
│      └── 🛡️ "Server 1 down? → traffic to server 2!" (HA!)
│
│   🔐 ② TLS TERMINATION
│      ├── 🔒 Proxy accepts HTTPS from clients (decrypt here!)
│      ├── 🔓 → re-encrypt (HTTPS) to backend servers
│      └── ⚡ "CPU load OFFLOADED from app servers!" 💪
│
│   💡 Bonus: 🛡️ WAF, caching, compression, HTTP/2→HTTP/1.1 conversion
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **📊 Load balancing diagram (ඔබට ඕන!):**
> ```
│
│   ⚖️ LOAD BALANCING (reverse proxy / LB!)
│   ═══════════════════════════════════════════════════════════════════
│
│                    👥 10,000 clients
│                           │
│                           ▼
│                  ┌─────────────────┐
│                  │ 🔃 Reverse Proxy │
│                  │    (the LB)     │
│                  └───┬────┬────┬───┘
│                      │    │    │
│         ┌────────────┘    │    └────────────┐
│         ▼                 ▼                 ▼
│    ┌─────────┐      ┌─────────┐      ┌─────────┐
│    │ 🖥️ web1 │      │ 🖥️ web2 │      │ 🖥️ web3 │
│    │ 30% ⚖️  │      │ 40% ⚖️  │      │ 30% ⚖️  │
│    └─────────┘      └─────────┘      └─────────┘
│         │                 │                 │
│         └────────────┬────┴─────────────────┘
│                      ▼
│                  🗄️ Database
│
│    💡 "web2 ට අඩු load! Server 1 crash වුණත් LB ඒක skip කරනවා!"
│    ═══════════════════════════════════════════════════════════════════
> ```

## 13.3 🔐 TLS Termination Deep Dive

```
   🔐 TLS TERMINATION — "කොයි layer එකේ END?"
   ═══════════════════════════════════════════════════════════════════

   🔒 SSL offloading: proxy එකම TLS handshake එක කරනවා!
│
│   ┌──────────────────────────────────────────────────────┐
│   │ 👤 Client ═══HTTPS═══▶ 🔃 Proxy ═══HTTPS═══▶ 🖥️ web1 │
│   │            🔒 END      │            🔒 END (re-enc)  │
│   │            (decrypt)   │                             │
│   └──────────────────────────────────────────────────────┘
│   📍 "END" = encryption එක එතුන්නම = terminate!
│
│   ✅ WINS:
│   ├── ⚡ CPU offload (TLS = expensive math!)
│   ├── 🎯 Central cert management (renew once!)
│   ├── 🛡️ WAF + rate limiting at the same point
│   └── 📊 Full traffic visibility
│
│   ⚠️ RISK:
│   ├── 🔓 Proxy → backend must be encrypted too! (east-west!)
│   └── 🧠 "Your proxy IS a high-value target!" (MitM risk!)
│   ═══════════════════════════════════════════════════════════════════
> ```

## 13.4 🟢 Inspection Point & 🟢 Concealment

> ### 🟢 **"Inspection point: a natural place to filter and monitor traffic."**
> ### 🟢 **"Concealment: the real servers' addresses stay hidden from clients."**

```
   🟢 INSPECTION POINT — "බලන තැන!"
   ═══════════════════════════════════════════════════════════════════

   🟢 "A NATURAL PLACE to FILTER and MONITOR TRAFFIC!"
│
│   🎯 WHY proxies are PERFECT inspection points:
│   ├── 📍 ALL traffic PASSES THROUGH (no bypass!)
│   ├── 👁️ Can see URLs, users, content
│   ├── 📊 Full logging for compliance
│   ├── 🛑 Filter malware URLs, DLP, policies
│   └── 📊 Analytics (what's popular, what's slow)
│
│   🔗 = the SAME logic as the firewall limitation!
│   🔥 Firewall can't read HTTPS → but a TLS-terminating CAN! 💡
│   ═══════════════════════════════════════════════════════════════════
> ```

```
   🟢 CONCEALMENT — "REAL SERVER ADDRESSES HIDDEN!"
   ═══════════════════════════════════════════════════════════════════

   🟢 "The REAL SERVERS' ADDRESSES stay HIDDEN from CLIENTS!"
│
│   ✅ WITH reverse proxy:
│   ┌──────────────────────────────────────────────────────┐
│   │ 👥 Client requests: https://bank.lk (203.0.113.10)  │
│   │                       ▲                             │
│   │              🔃 Reverse proxy (the public face!)     │
│   │                       │                             │
│   │            🖥️ Real server: 10.0.20.5 (private!) 🔒 │
│   └──────────────────────────────────────────────────────┘
│
│   💡 Benefits:
│   ├── 🙈 Internal topology HIDDEN from attackers!
│   ├── 🔀 Move servers without updating DNS!
│   ├── 🛡️ Attackers can't SCAN internal range!
│   └── ⚖️ Absorb volumetric attacks (CDN case, W7! ✅)
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **📋 Forward vs Reverse — EXAM COMPARISON TABLE!**
> | 🟢 Aspect | 🔀 **Forward Proxy** | 🔃 **Reverse Proxy** |
> |---|---|---|
> | **Sits** | between **client** and internet | in front of **servers** |
> | **Serves** | 🧑‍💻 **clients** | 🏢 **server farm** |
> | **Clients know?** | 🔵 yes (configured) | ❌ no (transparent!) |
> | **Main uses** | 🛑 filter, ⚡ cache, 📊 log | ⚖️ load balance, 🔐 TLS term |
> | **Hides** | client's IP | **server's IP** |
> | **Example** | 🏢 corporate web filter, 🖥️ school proxy | 🔃 nginx, HAProxy, AWS ALB |
> | **Web front** | 🏫 school blocks games | 🛒 load-balanced e-commerce |

> 🔴 *"**Forward proxy**: clients reach the internet through it — **filtering, caching, logging**."*
> 🔴 *"**Reverse proxy**: sits **in front of servers** for **load balancing** and **TLS termination**."*
> 🟢 *"**Inspection point**: a natural place to **filter and monitor** traffic."*
> 🟢 *"**Concealment**: the real servers' **addresses stay hidden** from clients."*

---

# Part 14: 🚪 Network Access Control (NAC)

> ### 🔴 **"Admission control: only known, compliant devices may join the network."**
> ### 🔴 **"802.1X: the device authenticates BEFORE it is even given an address."**
> ### 🟢 **"Posture check: verify OS patches, antivirus, and configuration first."**
> ### 🟢 **"Quarantine: non-compliant devices are isolated or sent for remediation."**

```
   🚪 NAC — NETWORK ACCESS CONTROL! 🚪
   ═══════════════════════════════════════════════════════════════════

   🔴 "ONLY KNOWN, COMPLIANT DEVICES MAY JOIN THE NETWORK!"
│
│   🚪 NAC = "Network එකට ඇතුළු වෙන දොරට ආරක්ෂකයි!"
│   🔑 Question: "ඔබ WHO ද? ඔබ ආරක්ෂිතද?"
│   ═══════════════════════════════════════════════════════════════════
```

## 14.1 🔴 Admission Control + 802.1X

> ### 🔴 **"802.1X: the device authenticates BEFORE it is even given an address."**

```
   🔴 "THE DEVICE AUTHENTICATES BEFORE IT IS EVEN GIVEN AN ADDRESS!"
   ═══════════════════════════════════════════════════════════════════

   🧠 KEY INSIGHT: IP address ලැබෙන්න **කලින්ම** auth කරනවා!
│
│   ❌ WITHOUT 802.1X:
│      🔌 device connects ──▶ 📍 gets IP (10.0.1.50) ──▶ 😱 ALREADY INSIDE!
│                                    └─ 😈 attacker now has foothold!
│
│   ✅ WITH 802.1X (port-based!):
│      🔌 device connects ──▶ 🔒 port UNBLOCKED? NO! ──▶ ❌ NO IP GIVEN!
│                                            │
│                                            ▼
│                                      🤝 authenticate (802.1X)
│                                            │
│                                    ✅ success → port opens → IP given!
│
│   ═══════════════════════════════════════════════════════════════════
> ```

```
   🔐 802.1X MECHANISM — 3 components!
   ═══════════════════════════════════════════════════════════════════

   ┌──────────────┐      ┌──────────────────┐      ┌──────────────┐
   │ 📱 Supplicant│      │ 🔀 Authenticator │      │ 🖥️ RADIUS    │
   │  (client,    │ ───▶ │  (switch/AP)     │ ───▶ │  (server,    │
   │   laptop/    │      │                  │ ◀─── │   AAA store) │
   │   phone)     │      │  🚪 door to      │      │              │
   │              │      │   the network    │      │  ✅ verify    │
   └──────────────┘      └──────────────────┘      └──────────────┘

   ① 📱 Supplicant = the device requesting access
   ② 🔀 Authenticator = switch/AP (controls the port!)
   ③ 🖥️ RADIUS/TACACS+ = central AAA server
   🔵 AAA = Authentication, Authorization, Accounting (W4! ✅)

   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🎯 802.1X + EAP methods (exam ට!):**
> | 🟢 Method | 🟢 Full name | 🟢 Use | 🟢 Security |
> |---|---|---|---|
> | 🟡 **EAP-TLS** | EAP Transport Layer Security | 🏢 best (certificates both sides!) | 🟢 **strongest** |
> | 🟡 **PEAP** | Protected EAP | 🖥️ Windows (server cert only) | 🟢 good |
> | 🔴 **LEAP** | EAP (legacy) | ❌ **obsolete — vulnerable!** | 🔴 weak |
> | 🟡 **EAP-MD5** | EAP with MD5 | ❌ **broken** (as in W3! ) | 🔴 weak |
>
> 💡 "EAP-TLS = 802.1X's best (certificate-based, mutual!)"

## 14.2 🟢 Posture Check

> ### 🟢 **"Posture check: verify OS patches, antivirus, and configuration first."**

```
   🩺 POSTURE CHECK — "DEVICE එක HEALTHY ද?"
   ═══════════════════════════════════════════════════════════════════

   🟢 "Verify OS PATCHES, ANTIVIRUS, and CONFIGURATION first!"
│
│   🩺 "Posture" = ඔබ ඉන්න posture/stance! (device එකේ health state!)
│
│   🔍 CHECKS PERFORMED:
│   ┌──────────────────────────────────────────────────────┐
│   │ ⬆️ ① OS PATCHES up to date?                          │
│   │       (unpatched = W7 attacks succeed!)               │
│   │ 🛡️ ② ANTIVIRUS installed AND running?               │
│   │ 🔥 ③ FIREWALL enabled?                                │
│   │ 🔑 ④ ANTISPYWARE / EDR present?                       │
│   │ ⚙️ ⑤ CONFIGURATION compliant? (no debug mode!)        │
│   │ 🔒 ⑥ ENCRYPTION enabled (disk/boot)?                  │
│   │ 📋 ⑦ AV definitions UP TO DATE? (not just installed!) │
│   │ 🚫 ⑧ Endpoints protection agent running?              │
│   └──────────────────────────────────────────────────────┘
│   ═══════════════════════════════════════════════════════════════════
> ```

## 14.3 🟢 Quarantine

> ### 🟢 **"Quarantine: non-compliant devices are isolated or sent for remediation."**

```
   🔒 QUARANTINE — "NON-COMPLIANT = ISOLATE & FIX!"
   ═══════════════════════════════════════════════════════════════════

   🟢 "Non-compliant devices ARE ISOLATED or SENT FOR REMEDIATION!"
│
│   🔄 2 OUTCOMES:
│      ├── 🔒 ISOLATED (quarantine network)
│      └── 🔧 REMEDIATED (auto-fix then allow)
│   ═══════════════════════════════════════════════════════════════════
> ```

## 14.4 📋 NAC Admission Flow — ඔබේ Diagram!

> 🟢 *"Every device is checked before it is trusted on the network."*
> 🟢 *"Compliant devices get **least-privilege access**; the rest are **isolated or remediated**."*

```
   🚪 NAC ADMISSION FLOW — 4 STEPS! 🚪
   ═══════════════════════════════════════════════════════════════════

   ① Device connects / requests access 🔌
   ② Authenticate (802.1X identity) 🔐
   ③ Posture check (patched? AV on?) 🩺
   ④ Grant / quarantine (least access) ⚖️
   ═══════════════════════════════════════════════════════════════════

      📱 Device                    🔀 Switch/AP              🖥️ RADIUS
         │                             │                          │
   ① ────│──── 🔌 "I'm new here!" ────▶│                          │
         │                             │                          │
   ② ────│──── 🔐 802.1X identity ───▶│─────────────────────────▶│
         │                             │  🔍 verify credentials   │
         │                             │◀─────── ✅ or ❌ ────────│
         │                             │                          │
   ③ ────│──── 🩺 posture: patches? AV? ▶│                          │
         │        (agent reports)       │                          │
         │                             │  📊 evaluate policy      │
         │                             │                          │
   ④ ────│◀─── ⚖️ GRANT or 🔒 QUARANTINE│                          │
         │                             │                          │
   ═══════════════════════════════════════════════════════════════════
         │
    ┌────┴─────┬──────────────┬────────────────┐
    ▼          ▼              ▼                ▼
   ✅        ⚠️              🔒              🔧
 COMPLIANT  PARTIAL       QUARANTINE     REMEDIATE
 least-     limited       (isolated      (auto-patch,
 privilege  VLAN)         VLAN only)     then allow)
  ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **📊 4 NAC outcomes (exam table!):**
> | 🟢 Result | 🟢 Condition | 🟢 Access granted |
> |---|---|---|
> | ✅ **Grant** | fully compliant + authenticated | 🏢 full least-privilege access! |
> | ⚠️ **Limited** | partial compliance (e.g. no AV, patched) | 🟡 restricted VLAN only |
> | 🔒 **Quarantine** | seriously non-compliant | 🔒 isolated VLAN, remediation server only |
> | 🚫 **Deny** | unknown/unauthorised | ❌ no access at all! |
>
> 🔴 *"**Admission control**: only **known, compliant** devices may join."*
> 🔴 *"**802.1X**: the device authenticates **before it is even given an address**."*
> 🟢 *"**Posture check**: verify **OS patches, antivirus, and configuration** first."*
> 🟢 *"**Quarantine**: non-compliant devices are **isolated** or sent for **remediation**."*
> 🟢 *"Compliant devices get **least-privilege access**; the rest are **isolated or remediated**."*

> 🟣 **🔗 Week 7 connection:** W7 එකේ "NAC = control who joins" කිව්වා — මේකට **802.1X + posture check** detail! ✅

---

# Part 15: 📶 Wireless Security

> ### 🔴 **"WPA3: strong, modern encryption for Wi-Fi networks."**
> ### 🔴 **"Enterprise (802.1X): a unique per-user login instead of one shared key."**
> ### 🟢 **"Guest isolation: keep visitor Wi-Fi separate from internal systems."**
> ### 🟢 **"Rogue-AP monitoring: detect fake or unauthorised access points."**
> ### 🔴 **"Strong keys: long passphrases defeat handshake-cracking attacks."**

```
   📶 WIRELESS SECURITY — 5 CONTROLS! 📶
   ═══════════════════════════════════════════════════════════════════

   ① WPA3                      — strong, modern encryption!
   ② Enterprise (802.1X)        — per-user login, NOT shared key!
   ③ Guest isolation           — visitors separate!
   ④ Rogue-AP monitoring       — detect fakes!
   ⑤ Strong keys               — long passphrases!
   ═══════════════════════════════════════════════════════════════════
```

## 15.1 🔴 WPA3

> ### 🔴 **"WPA3: strong, modern encryption for Wi-Fi networks."**

```
   🔴 WPA3 — "STRONG, MODERN ENCRYPTION!"
   ═══════════════════════════════════════════════════════════════════

   📶 WPA3 improvements over WPA2:
│
│   ┌──────────────────────────────────────────────────────┐
│   │ 🔐 SAE (Simultaneous Auth. of Equals)               │
│   │    🛡️ Protects against OFFLINE DICTIONARY attacks!   │
│   │    💡 Even if the handshake is captured,             │
│   │       the password CANNOT be verified offline! ✅     │
│   │                                                      │
│   │ 🔑 Stronger key derivation (192-bit for Enterprise!) │
│   │ 🛡️ Forward secrecy                                   │
│   │ 🚫 KRACK attack mitigation (WPA2 flaw!)              │
│   │ 🛡️ 802.11w protected management frames (deauth fix!) │
│   └──────────────────────────────────────────────────────┘
│
│   💡 "WPA3 = WiFi ට modern standard!"
│   ═══════════════════════════════════════════════════════════════════
> ```

## 15.2 🔴 Enterprise (802.1X)

> ### 🔴 **"Enterprise (802.1X): a unique per-user login instead of one shared key."**

```
   🔴 "A UNIQUE PER-USER LOGIN instead of ONE SHARED KEY!"
   ═══════════════════════════════════════════════════════════════════

   ❌ WPA2-PSK (Personal!) — ONE SHARED KEY! 😱
   ═══════════════════════════════════════════════════════════════════
   ┌──────────────────────────────────────────────────────┐
   │           🔑 PSK = "OfficeWifi@2026"                  │
   │                                                      │
   │  👤 Nimal knows it!                                  │
   │  👤 Kamal knows it!                                  │
   │  👤 👥 GUEST knows it!! (!!) 😱                        │
   │  😈 Neighbor cracked it! → ALL YOUR TRAFFIC! 💀       │
   │                                                      │
   │  😱 "Leave → 1 person changes key → ALL 50 re-configured!"│
   │  😱 "Fire someone → they still know the KEY!" 🚪     │
   └──────────────────────────────────────────────────────┘

   ✅ WPA3-ENTERPRISE (802.1X) — PER-USER! 🛡️
   ═══════════════════════════════════════════════════════════════════
   ┌──────────────────────────────────────────────────────┐
   │  👤 Nimal logs in with HIS credentials (RADIUS/AD!)  │
   │  👤 Kamal logs in with HIS credentials                │
   │  👥 Guest → SEPARATE network, captive portal!        │
   │  🔀 Switch can do VLAN assignment per user!           │
   │                                                      │
   │  ✅ Fire Kamal → his access REVOKED instantly!        │
   │  ✅ No shared secret = no "key sharing" problem!      │
   │  🔴 W3: EAP-TLS = certificate-based (strongest!)      │
   └──────────────────────────────────────────────────────┘
   ═══════════════════════════════════════════════════════════════════
> ```

> 📋 **Personal (PSK) vs Enterprise (802.1X) — EXAM TABLE:**
> | 🟢 Aspect | 🔑 **WPA2/3-PSK (Personal)** | 🏢 **Enterprise (802.1X)** |
> |---|---|---|
> | **Users** | 👥 all share ONE key | 👤 **unique per user** |
> | **Auth** | 🔑 shared passphrase | 🖥️ RADIUS/AD + EAP-TLS |
> | **Revoke access** | 😱 change key for ALL | ✅ **just that user** |
> | **Offboarding** | 😱 impossible! | ✅ instant revoke |
> | **Identity** | ❌ anonymous | ✅ **per-user attribution** |
> | **Scalability** | 🟡 limited (key sharing) | 🟢 **scales** |
> | **Setup** | ✅ simple | 🔴 needs RADIUS |
> | **Security** | 🟡 medium | 🟢 **high** |
> | **VLAN by user** | ❌ no | ✅ **yes** (dynamic!) |

## 15.3 🟢 Guest Isolation

> ### 🟢 **"Guest isolation: keep visitor Wi-Fi separate from internal systems."**

```
   👥 GUEST ISOLATION — "Visitors වෙනස් කරන්න!"
   ═══════════════════════════════════════════════════════════════════

   🟢 "Keep VISITOR WI-FI SEPARATE from INTERNAL SYSTEMS!"
│
│   ✅ GOOD practice (home/office!):
   ┌─────────────────┐        ┌─────────────────┐
   │ 👥 Guest WiFi   │        │ 🏢 Internal     │
   │ VLAN 30         │        │ VLAN 10         │
   │ 10.0.30.0/24    │  🔒    │ 10.0.10.0/24    │
   │                 │  ACL   │                 │
   │ ✅ Internet     │◀──────▶│ ✅ Internal apps │
   │ ❌ NO internal  │❌ deny │ ❌ NO guest     │
   │ ✅ Client       │❌ deny │                 │
   │    isolation    │        │                 │
   └─────────────────┘        └─────────────────┘
│
│   🔐 ALSO: "AP isolation / client isolation"
│   📡 Clients within a VLAN can't talk to EACH OTHER!
│      👤 Guest1 → 👤 Guest2 = ❌ BLOCKED (protects from each other!)
│
│   💡 "Guest ට internet දෙන්න ඕන, company data නොවේ!"
│   ═══════════════════════════════════════════════════════════════════
> ```

## 15.4 🟢 Rogue-AP Monitoring

> ### 🟢 **"Rogue-AP monitoring: detect fake or unauthorised access points."**

```
   🔍 ROGUE-AP MONITORING — "FAKE APs හගයන්න!"
   ═══════════════════════════════════════════════════════════════════

   🟢 "Detect FAKE or UNAUTHORISED ACCESS POINTS!"
│
│   🔍 WIDS (Wireless IDS) / WIPS (Wireless IPS):
│   ├── 📡 Listen for unexpected SSIDs/BSSIDs
│   ├── 📍 Locate the rogue AP (signal triangulation!)
│   ├── 🚫 Deauth the rogue AP or alert security team
│   └── 📋 Detect evil twins (same SSID, different BSSID)
│
│   🎯 ALSO prevent (best!):
│   ├── 📊 Only authorised MACs in the AP allow-list
│   ├── 🛡️ 802.11w (protected management frames) vs deauth
│   └── 📶 Reduce TX power + antenna placement
│
│   🔗 W7 connection: 🎭 evil twin attack prevention! ✅
│   ═══════════════════════════════════════════════════════════════════
> ```

## 15.5 🔴 Strong Keys

> ### 🔴 **"Strong keys: long passphrases defeat handshake-cracking attacks."**

```
   🔴 "LONG PASSPHRASES DEFEAT HANDSHAKE-CRACKING ATTACKS!"
   ═══════════════════════════════════════════════════════════════════

   🔑 PSK length matters ENORMOUSLY (W7 WPA cracking!):
│
│   ┌──────────────────┬───────────┬───────────┬────────────────┐
│   │ Passphrase       │ Key bits  │ Cracking │ Verdict         │
│   ├──────────────────┼───────────┼───────────┼────────────────┤
│   │ "12345678"       │ 64 bits   │ ⚡ secs   │ 💀 hopeless!    │
│   │ "wifi1234"       │ 64 bits   │ ⚡ mins   │ 💀 hopeless!    │
│   │ "office2026"     │ 64 bits   │ ⏰ hours  │ 🔴 weak!        │
│   │ "Blue-Tiger-Sings-Rain" │ 64 | 🕐 days │ 🟡 better!      │
│   │ "Correct-Horse-Battery-Cheese!" │64 | 🕐 years│ 🟢 good!     │
│   │ 20+ random chars │ 128 bits* │ 🕐 millennia│ 🟢 excellent! │
│   └──────────────────┴───────────┴───────────┴────────────────┘
│
│   💡 *WPA2 personal = 256-bit (from passphrase); cracking time scales
│      MASSIVELY with length. "Long > complex"!
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🔴 *"**WPA3**: strong, modern encryption for Wi-Fi networks."*
> 🔴 *"**Enterprise (802.1X)**: a **unique per-user login** instead of **one shared key**."*
> 🟢 *"**Guest isolation**: keep visitor Wi-Fi **separate** from internal systems."*
> 🟢 *"**Rogue-AP monitoring**: detect **fake or unauthorised** access points."*
> 🔴 *"**Strong keys**: **long passphrases** defeat handshake-cracking attacks."*

---

# Part 16: 🔑 Authentication & PKI

> ### 🔴 **"RADIUS: central authentication for VPN, Wi-Fi, and switches."**
> ### 🔴 **"PKI: certificates bind identities to public keys, signed by a CA."**
> ### 🟢 **"MFA: combine password, token, and biometric factors."**
> ### 🟢 **"SSO & federation: one trusted login (SAML/OIDC) across many services."**

```
   🔑 AUTHENTICATION & PKI — 4 TOOLS! 🔑
   ═══════════════════════════════════════════════════════════════════

   🖥️ RADIUS   — central authentication server
   📜 PKI      — certificates + CA
   📱 MFA     — multiple factors
   🔗 SSO     — one login, many services
   ═══════════════════════════════════════════════════════════════════
```

## 16.1 🔴 RADIUS

> ### 🔴 **"RADIUS: central authentication for VPN, Wi-Fi, and switches."**

```
   🖥️ RADIUS — "CENTRAL AUTHENTICATION!"
   ═══════════════════════════════════════════════════════════════════

   🔴 "CENTRAL AUTHENTICATION for VPN, WI-FI, and SWITCHES!"
│
│   🧠 "Without RADIUS" — 😱 credentials ඔක්කොම duplicate!
   ═══════════════════════════════════════════════════════════════════
│
│   ❌ WITHOUT RADIUS:
│      🔀 Switch1 has its own local user list 😬
│      🔀 Switch2 has its own local user list 😬
│      🔀 Router has its own local user list  😬
│      📱 VPN gateway has its own list        😬
│      ├── 😱 Change password → change 4 places!
│      ├── 😱 Fire employee → remove from 4 places! (miss one? 💀)
│      └── 😱 Each device = separate attack surface!
│
│   ✅ WITH RADIUS:
│              ┌─────────────────┐
│              │ 🖥️ RADIUS SERVER │
│              │  (one source of │
│              │    truth! ✅)   │
│              └────────┬────────┘
│         ┌─────────────┼─────────────┬─────────────┐
│         ▼             ▼             ▼             ▼
│      🔀 Switch    🔀 Switch      📶 WiFi AP    🆕 VPN
│      "user list?  "user list?    "user list?"  "user list?"
│         │             │             │             │
│         └─────────────┴─────────────┴─────────────┘
│                       "ඔබට එක වගකුවක් විතරක් manage!" 🧘
│
│   💡 "ONE list, MANY devices = consistency + security!" 🎯
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **📊 AAA — 3 functions (W4 connection!):**
> | 🟢 Letter | 🟢 Full name | 🟢 Question | 🟢 Example |
> |---|---|---|---|
> | 🅰️ | **Authentication** | "ඔබ කවුද?" (who are you?) | 🔑 password/cert check |
> | 🅱️ | **Authorization** | "ඔබට මොන්න පුළුවන්?" | 👥 role → permission |
> | 🅲️ | **Accounting** | "ඔබ මොකද කළේ?" | 📊 logs for audit! |
>
> 🧠 **AAA = 3 A's!** RADIUS does all three; TACACS+ (Cisco) is AAA too (stronger separation, used for device admin!).

> 🟣 **🟣 RADIUS attributes (ඔබට ඕන technical depth!):**
> ```
│
│    📦 RADIUS PACKET STRUCTURE (RFC 2865):
│    ═══════════════════════════════════════════════════════════════════
│    ┌──────────┬─────────┬──────────┬────────┬────────────────┐
│    │ Code     │ Identifier│ Length   │ Auth   │ Attributes     │
│    ├──────────┼─────────┼──────────┼────────┼────────────────┤
│    │ 1=Access-Req         │        │  16b   │  🔑 User-Name  │
│    │ 2=Access-Accept ✅   │        │       │  🔑 User-Pass  │
│    │ 3=Access-Reject ❌   │        │       │  🔑 NAS-IP      │
│    │ 4=Accounting        │        │       │  ⏱️ Acct-Status │
│    └──────────┴─────────┴──────────┴────────┴────────────────┘
│
│    🔐 Security: RADIUS uses UDP 1812/1813, shared secret + MD5-ish
│       🔴 "Over UNSAFE networks, use RADSEC (TLS)!" (RADIUS over TLS!)
│    ═══════════════════════════════════════════════════════════════════
> ```

## 16.2 🔴 PKI

> ### 🔴 **"PKI: certificates bind identities to public keys, signed by a CA."**

```
   📜 PKI — PUBLIC KEY INFRASTRUCTURE! 📜
   ═══════════════════════════════════════════════════════════════════

   🔴 "CERTIFICATES BIND IDENTITIES TO PUBLIC KEYS, SIGNED BY A CA!"
│
│   🧠 PKI එක = ඔබ ඉගෙනගත් ඔක්කොම එකට! (W3 + W7 Part 8.2!)
│
│   ┌──────────────────────────────────────────────────────┐
│   │         🏛️ ROOT CA (self-signed, TRUSTED!)           │
│   │              │ 🔏                                    │
│   │              ▼                                      │
│   │         🏛️ INTERMEDIATE CA(s)                        │
│   │              │ 🔏                                    │
│   │       ┌──────┴──────┬──────────┐                     │
│   │       ▼             ▼          ▼                     │
│   │  📜 web cert   📜 email cert  📜 code-sign cert      │
│   │  (bank.lk)     (nimal@uom)   (software)             │
│   │  🔑 🔑         🔑              🔑                   │
│   │  identity +    identity +      identity +           │
│   │  public key!   public key!     public key!          │
│   └──────────────────────────────────────────────────────┘
│
│   📜 = "IDENTITY + PUBLIC KEY, SIGNED BY A CA"
│      🔗 binding! (ඒ binding එකට ඔබගේ identity guarantee!)
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🎓 PKI COMPONENTS (5ක් — exam classic!):**
> | 🟢 Component | 🟢 Role | 🟢 Example |
> |---|---|---|
> | 👤 **End entity (EE)** | the subject holding the cert | 🌐 bank.lk server |
> | 🏛️ **CA** | issues & signs certificates | 🏛️ DigiCert |
> | 📜 **Certificate** | identity + public key, signed | 📜 TLS cert |
> | 📑 **Certificate Revocation List (CRL)** | list of revoked certs | 📑 published CRL |
> | 🏛️ **Certificate Repository/Directory** | where certs published | 🌐 LDAP / OCSP |
>
> 🔗 **🎫 W3 connection:** Public key, digital signature, hash (W3) + certificate (W3) + trust chain = PKI!

> 🟣 **🧠 Certificate types (SAN/validation levels!):**
> ```
│
│    🟢 DV (Domain Validated)   — prove domain control only! 🔵
│       🎯 Most common (Let's Encrypt) — cheap & fast!
│
│    🟢 OV (Organization Validated) — prove organisation exists! 🟡
│       🎯 Company info verified.
│
│    🟢 EV (Extended Validation) — thorough vetting! 🔴
│       🎯 Highest trust, expensive (rare now).
│
│    🟢 Wildcard (*.bank.lk) — covers all subdomains! 🟡
│
│    🎫 ALSO: client certs (mTLS), code-signing, email certs (S/MIME!)
│    ═══════════════════════════════════════════════════════════════════
> ```

## 16.3 🟢 MFA

> ### 🟢 **"MFA: combine password, token, and biometric factors."**

```
   📱 MFA — MULTI-FACTOR AUTHENTICATION! 📱
   ═══════════════════════════════════════════════════════════════════

   🟢 "Combine PASSWORD, TOKEN, and BIOMETRIC factors!"
│
│   🧠 THE 3 FACTOR CATEGORIES (W4! ✅)
│   ═══════════════════════════════════════════════════════════════════
│
│   ┌──────────────────────────────────────────────────────┐
│   │ 🧠 SOMETHING YOU KNOW  (knowledge)                   │
│   │    🔑 password, PIN, security question                 │
│   └──────────────────────────────────────────────────────┘
│   ┌──────────────────────────────────────────────────────┐
│   │ 📱 SOMETHING YOU HAVE  (possession)                  │
│   │    📱 phone, 🔑 hardware token, 🔐 smart card          │
│   └──────────────────────────────────────────────────────┘
│   ┌──────────────────────────────────────────────────────┐
│   │ 👤 SOMETHING YOU ARE   (biometric)                   │
│   │    👆 fingerprint, 👁️ iris, 😃 face                    │
│   └──────────────────────────────────────────────────────┘
│
│   ✅ MFA = 2+ DIFFERENT categories!
│      🔑 password + 📱 OTP  = MFA ✅ (know + have)
│      🔑 password only      = NOT MFA ❌ (know only)
│      📱 SMS OTP only       = NOT MFA 🟡 (have only, phishable!)
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🎓 MFA factor comparison (exam table!):**
> | 🟢 Method | 🟢 Category | 🟢 Strength | 🟢 Notes |
> |---|---|---|---|
> | 🔑 password | know | 🔴 weak alone | reusable, phishable |
> | 📱 SMS OTP | have | 🟡 medium | SIM-swap risk! 🟣 |
> | 📧 email OTP | have | 🟡 medium | phishing-prone |
> | 🔐 TOTP app | have | 🟢 **strong** | ✅ offline, 30s codes |
> | 🔑 U2F/YubiKey | have | 🟢 **strongest** | 🟢 phishing-resistant! |
> | 👆 fingerprint | are | 🟢 strong | can't be phished |
> | 👁️ iris/face | are | 🟢 strong | careful w/ photos! 🟣 |
>
> 🧠 **"MFA = combining password + token + biometric factors"** (source wording!)

## 16.4 🟢 SSO & Federation

> ### 🟢 **"SSO & federation: one trusted login (SAML/OIDC) across many services."**

```
   🔗 SSO — SINGLE SIGN-ON! 🔗
   ═══════════════════════════════════════════════════════════════════

   🟢 "ONE TRUSTED LOGIN (SAML/OIDC) across MANY SERVICES!"
│
│   ❌ WITHOUT SSO (😱 15 logins!):
   ═══════════════════════════════════════════════════════════════════
│      🖥️ Gmail 🔑 → 📁 Drive 🔑 → 📅 Calendar 🔑 → 💬 Chat 🔑
│      🗂️ Docs 🔑 → 🗃️ Drive2 🔑 → 🎓 LMS 🔑 → ...
│      😱 15 different passwords = 15 places to forget/leak!
│
│   ✅ WITH SSO (1 login!):
   ═══════════════════════════════════════════════════════════════════
│              👤 Nimal logs in ONCE (central IdP!)
│                         🔑
│                         ▼
│              🏛️ IDENTITY PROVIDER (IdP)
│              (AD, Okta, Google, Keycloak)
│                         │
│         ┌───────┬───────┼───────┬───────┬────────┐
│         ▼       ▼       ▼       ▼       ▼        ▼
│       📧     📁      📅      💬     🎓      🗃️
│      Gmail  Drive  Calendar Chat    LMS    Drive2
│      "Auto-logged in via SSO!" ✅ (tokens!)
│
│   🔗 FEDERATION = extending SSO ACROSS organisational boundaries!
│      🏢 UOM uses Google Workspace → students log in to LMS via Google! 🎓
│      "Trust relationship between IdPs" (AIM model!)
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🎓 SSO Protocols — SAML vs OIDC (exam!):**
> | 🟢 Aspect | 🟢 **SAML 2.0** | 🟢 **OpenID Connect (OIDC)** |
> |---|---|---|
> | **Type** | 🏛️ older (XML-based) | 🆕 newer (JSON/REST) |
> | **Use** | 🏢 enterprise SSO (Auth) | 🔑 SSO + **API for apps** |
> | **Transport** | 🔒 usually POST/redirect | 🌐 HTTPS (JSON) |
> | **Tokens** | 🎫 Assertion (XML) | 🎫 **ID token (JWT)** + Access token |
> | **Mobile/SPAs** | 🟡 clunky | 🟢 **built for it** |
> | **Analogy** | 🏛️ formal diplomatic letter | 🆕 modern API response |
> | **Spec** | OASIS | OpenID Foundation |
>
> 🧠 **Both = ASSERTION-based**: IdP sends signed assertion → Service Provider trusts it (no password shared!)

> 🟣 **🎫 SSO login flow (behind the scenes!):**
> ```
│
│   ① 👤 Nimal → 🛒 shop.lk (not logged in!)
│   ② 🛒 "Login with Google?" 🔵
│   ③ 👤 → 🏛️ accounts.google.com (logs in! ✅)
│   ④ 🏛️ → 🛒 back with 🎫 assertion (signed!)
│   ⑤ 🛒 verifies signature → creates session ✅
│
│   💡 "Password NEVER shared with shop.lk! Only the assertion!"
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🔴 *"**RADIUS**: central authentication for **VPN, Wi-Fi, and switches**."*
> 🔴 *"**PKI**: certificates **bind identities to public keys**, **signed by a CA**."*
> 🟢 *"**MFA**: combine **password, token, and biometric** factors."*
> 🟢 *"**SSO & federation**: one trusted login (**SAML/OIDC**) across many services."*

---

# Part 17: 🎯 Part 1 — Key Takeaways

> ### 🟢 *"Control the edges: firewalls and NAC decide what and who gets in."*
> ### 🔴 *"Encrypt in transit: VPNs, TLS, and SSH defeat eavesdropping and MitM."*
> ### 🔴 *"Divide and contain: segmentation limits how far a breach can spread."*
> ### 🟢 *"Verify identity: strong authentication underpins every other control."*
> ### 🔵 *"Coming next: detection, monitoring, and zero trust (Part 2)."*

## 🟢 4 Key Takeaways (EXACT source wording!)

```
   🎯 KEY TAKEAWAYS — PART 1
   ═══════════════════════════════════════════════════════════════════

   ① 🚧 CONTROL THE EDGES
      "Firewalls and NAC decide WHAT and WHO gets in!"
      → 🔥 firewall = what (traffic) | 🚪 NAC = who (device)
│
│   ② 🔐 ENCRYPT IN TRANSIT
      "VPNs, TLS, and SSH DEFEAT EAVESDROPPING and MitM!"
      → 🆕 VPN, 🔐 TLS, 🐚 SSH (W7 attacks → W8.1 solutions!)
│
│   ③ 🏗️ DIVIDE AND CONTAIN
      "Segmentation LIMITS HOW FAR a breach can SPREAD!"
      → 🏗️ VLANs, 🧱 DMZ, 🔄 Proxies
│
│   ④ ✅ VERIFY IDENTITY
      "Strong authentication UNDERPINS every other control!"
      → 🖥️ RADIUS, 📜 PKI, 📱 MFA, 🔗 SSO
│
│   ⑤ 🔵 COMING NEXT (Part 2!):
      "DETECTION, MONITORING, and ZERO TRUST!"
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🧠 4 takeaways ගේ ගැඹුරු අර්ථය:**
> ```
│
│   ① 🚧 "WHAT and WHO" — 2 different questions!
│      🔥 WHAT = traffic (firewall rules, zones!)
│      🚪 WHO  = device/user (NAC, 802.1X, RADIUS!)
│
│   ② 🔐 "DEFEAT eavesdropping and MitM" — W7 එකේ attacks!
│      📅 Week 7 Part 7 said: "MitM is defeated by end-to-end encryption"
│      📅 Week 8.1 gives you the TOOLS: VPN, TLS, SSH ✅
│
│   ③ 🏗️ "HOW FAR a breach can SPREAD" — blast radius!
│      🧠 W7 Part 11: "Segmentation limits lateral movement"
│      🧠 W8.1: zones by function/sensitivity, DMZ, microsegmentation ✅
│
│   ④ ✅ "UNDERPINS every other control" — foundation!
│      💡 ඔබ authenticate කරන්නේ නැත්තම් firewall rules කොචඊචම
│         strong වුණත් ඔබට ආරක්ෂිතයි කියන්න බැරියි!
│         (authorized user ගේ ඔබ "permit" කරනවා!)
│   ═══════════════════════════════════════════════════════════════════
> ```

## 📋 Complete Tool Summary — Part 1

| 🟢 Category | 🟢 Tools | 🟢 Part |
|---|---|---|
| 🧱 **Perimeter** | 🔥 Firewall (packet filter, stateful, proxy, NGFW) | Part 2, 3 |
| 🔐 **Encryption** | 🆕 VPN (remote-access, site-to-site), 🌐 IPsec, 🔐 TLS/HTTPS, 🐚 SSH | Part 4, 5, 6, 7, 8, 9, 10 |
| 🏗️ **Segmentation** | 🏗️ VLANs, 🔒 Subnets, 🧱 DMZ, 🔄 Proxies (forward/reverse) | Part 11, 12, 13 |
| 🚪 **Access** | 🚪 NAC (802.1X, posture, quarantine), 📶 Wireless (WPA3, Enterprise, guest, rogue-AP, keys) | Part 14, 15 |
| ✅ **Identity** | 🖥️ RADIUS, 📜 PKI/CA, 📱 MFA, 🔗 SSO/federation | Part 16 |
| 👁️ **Detection** | IDS·IPS, SIEM, EDR | ⏭️ **Part 2 (Week 8.2)!** |

## 🎓 Mnemonics

```
   🎓 MEMORY AIDS — WEEK 8.1!
   ═══════════════════════════════════════════════════════════════════

   🔥 4 FIREWALL TYPES:
   🧠 **"P S P N"** = **"P**acket **S**tateful **P**roxy **N**GFW"
│
│
│   🔐 4 ENCRYPTION TOOLS (in transit):
   🧠 **"V T I S"** = **"V**PN, **T**LS, **I**Psec, **S**SH
│
│
│   🤝 4 TLS HANDSHAKE STEPS:
   🧠 **"C S K E"** = **C**lient Hello → **S**erver Hello →
                        **K**ey exchange → **E**ncrypted session
│
│
│   🚪 4 NAC FLOW STEPS:
   🧠 **"C A P G"** = **C**onnect → **A**uthenticate →
                        **P**osture check → **G**rant/quarantine
│
│
│   🏗️ 4 SEGMENTATION/ACCESS TOOLS:
   🧠 **"V D P N"** = **V**LANs, **D**MZ, **P**roxies, **N**AC
│
│
│   ✅ 4 IDENTITY TOOLS:
   🧠 **"R P M S"** = **R**ADIUS, **P**KI, **M**FA, **S**SO
│
│
│   🏰 DEFENCE IN DEPTH LAYERS (top→bottom):
   🧠 **"D N E D P"** = **D**etection, **N**etwork, **E**ndpoint,
                          **D**ata, **P**erimeter
│
│   💡 "Part 1 = P, N, E, D (everything except Detection!)"
│      "Part 2 = D (Detection & Response) + Zero Trust!" ⏭️
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 18: ❓ Self-Check Questions

> ### 🟢 **ඔබේම පරීක්ෂා කරන්න! — Answers Part 19 හි තියෙනවා!**

## 📝 Level 1: Basic Understanding

**Q1.** What is **defence in depth** and why does the lecture say it prevents a single point of failure?

**Q2.** What does a firewall do, and what **4 fields** do its rules match on?

**Q3.** What is **default-deny** and why is it considered safer than default-allow?

**Q4.** What are the **2 limitations** of a firewall mentioned in the lecture?

**Q5.** What is a **VPN**? Give the 2 types.

**Q6.** What does **IPsec** secure and which OSI layer does it work at? What about **SSL/TLS VPN**?

**Q7.** What is the difference between **TLS** and **SSH**?

**Q8.** What is a **VLAN** and how is it different from **segmentation**?

**Q9.** What is a **DMZ**, and what happens if an attacker breaches a web server inside it?

**Q10.** What is the difference between a **forward proxy** and a **reverse proxy**?

**Q11.** What does **NAC** do? What is **802.1X** and **posture check**?

**Q12.** What is **PKI**, and what are the 3 main components involved?

## 📝 Level 2: Comparison & Application

**Q13.** Compare the **4 firewall technologies** (packet filter, stateful, proxy, NGFW) across at least 3 dimensions.

**Q14.** Compare **IPsec VPN** and **SSL/TLS VPN**. When would you choose each?

**Q15.** Explain the **TLS handshake** step by step. What is the role of the certificate?

**Q16.** What is **forward secrecy** and why is it important? How does old RSA key exchange lack it?

**Q17.** What are the **3 factor categories** in MFA? Give one example of each and explain why "SMS OTP only" is not ideal MFA.

**Q18.** Compare **WPA2-PSK** and **WPA3-Enterprise**. Why is a shared key risky?

**Q19.** Explain how **RADIUS** improves on having local user databases on each device.

**Q20.** Explain the **DMZ firewall rule design** — what should be allowed from Internet→DMZ and DMZ→LAN, and why?

## 📝 Level 3: Analysis & Scenario

**Q21.** A company has 50 employees, 5 servers, and 20 guest visitors. Design a **segmented network** with VLANs and describe the traffic rules.

**Q22.** You are a network admin. An employee plugs in a personal laptop. Walk through the **NAC admission flow** and explain what happens if AV is disabled.

**Q23.** Your web server in the DMZ was compromised. Explain step by step how the DMZ **contains** the attacker and what you should do.

**Q24.** An attacker performs a **man-in-the-middle** attack on an employee browsing a bank site. Which controls from this lecture defeat it, and how?

**Q25.** A startup wants a VPN for 20 remote workers across 3 offices. Which VPN type would you deploy for each and why?

## 📝 Level 4: Design & Analysis (Hard)

**Q26.** Compare **SAML 2.0** and **OpenID Connect**. When would you choose each, and what happens in the SSO flow?

**Q27.** Explain the **3 A's of AAA** and how RADIUS uses them. What is the security weakness of RADIUS over untrusted networks?

**Q28.** Your company wants to move from **WPA2-PSK** to **WPA3-Enterprise**. Outline the migration plan and the challenges.

**Q29.** The lecture says "**strong authentication underpins every other control**." Explain this with 2 examples of what happens when authentication is weak.

**Q30.** Design a **defence in depth** strategy for a hospital, listing at least 4 layers from the stack and how each maps to the tools from this lecture.

---

# Part 19: ✅ Answers

## 📝 Level 1 Answers

**A1.** 🏰 **Defence in depth** means **layering complementary controls** (perimeter, network, endpoint, data, detection) so that if one layer fails, another still protects. It prevents a **single point of failure** because no single control is trusted alone.

**A2.** 🔥 A firewall **inspects traffic between zones** and **permits or denies it by policy**. Rules match on: 🔍 **source**, 🔍 **destination**, 🔍 **port**, and 🔍 **protocol**.

**A3.** 🔴 **Default-deny** means **block everything first**, then open only what the **business needs**. It is safer than default-allow because any unanticipated traffic is **blocked by default**, so an attacker cannot exploit a port you forgot to think about.

**A4.** 🔴 ① It **can't read encrypted payloads** (TLS traffic is opaque to the firewall). 🔴 ② It **can't stop insider misuse** (a legitimate user doing something wrong looks like allowed traffic).

**A5.** 🆕 A **VPN** **encrypts your traffic** as it crosses a **shared, public network**. Types: 👤 **remote-access** (staff work from home → office) and 🏢 **site-to-site** (two offices joined as one private network).

**A6.** 🌐 **IPsec** works at the **network layer** and secures **all IP traffic** (needs a client & config; best for **site-to-site**). 🔐 **SSL/TLS VPN** works at the **application layer**, runs **over HTTPS in a browser** (little or no client; best for **remote users**).

**A7.** 🔐 **TLS** secures **web & apps** (the "S" in HTTPS). 🐚 **SSH** provides **encrypted remote administration** (replaces Telnet; also tunnels ports and other protocols).

**A8.** 🏗️ **Segmentation** = dividing the network into **isolated zones** by function or sensitivity. 🏗️ **VLANs** = a specific technique that **logically separates** traffic on the **same physical switch**.

**A9.** 🧱 A **DMZ** isolates public-facing servers **between two firewalls**. If an attacker breaches the web server, they are still **trapped in the DMZ** — **not on the internal LAN** — so damage is contained.

**A10.** 🔀 A **forward proxy** sits between **clients and the internet** (filtering, caching, logging). 🔃 A **reverse proxy** sits **in front of servers** for **load balancing** and **TLS termination**, and hides the real server addresses.

**A11.** 🚪 **NAC** ensures only **known, compliant devices** may join the network. **802.1X** is a port-based standard where the device **authenticates before it is even given an IP address**. A **posture check** verifies **OS patches, antivirus, and configuration** before granting access.

**A12.** 📜 **PKI** (Public Key Infrastructure) is the system where **certificates bind identities to public keys, signed by a CA**. Main components: 👤 **end entity** (holder of cert), 🏛️ **CA** (issuer), and 📜 **certificate** (the binding document).

## 📝 Level 2 Answers

**A13.** Comparison across dimensions:
| Dimension | Packet Filter | Stateful | Proxy/App | NGFW |
|---|---|---|---|---|
| **Layer** | L3/L4 | L3/L4 | L7 | L3–L7 |
| **State** | ❌ stateless | ✅ tracks | ✅ tracks | ✅ tracks |
| **User-aware** | ❌ | ❌ | 🟡 | ✅ |
| **Built-in IPS** | ❌ | ❌ | ❌ | ✅ |
| **Spoofing risk** | 🎭 high | 🟡 lower | ✅ low | ✅ lowest |

**A14.** Use **IPsec** for **site-to-site** links (branch ↔ HQ) because it secures **all IP traffic** at the network layer transparently. Use **SSL/TLS** for **remote users** because it runs **in a browser** with little or no client install — perfect for WFH and contractors.

**A15.** 🤝 ① **Client Hello** — client offers **cipher suites** (+ random, key_share). ② **Server Hello** — server sends its **certificate** (+ selects suite, signs). ③ **Key exchange** — client **verifies the certificate** (CA chain, hostname, expiry), then both derive a **shared session key**. ④ **Secure session** — **encrypted traffic** flows. The certificate's role is to **prove the server owns its key** (via a trusted CA), preventing a MitM from impersonating the server.

**A16.** 🔐 **Forward secrecy** ensures past sessions remain safe **even if a long-term key later leaks**. Old **RSA key exchange** derives the session key from the server's **permanent** RSA key — if that key is later stolen (breach/subpoena), the attacker can decrypt **all recorded past traffic**. Modern TLS uses **ephemeral ECDHE** keys (deleted after each session), so stealing the permanent key does not reveal past sessions.

**A17.** 🧠 Three factor categories: 🧠 **something you know** (password, PIN) — e.g. password; 📱 **something you have** (phone, token) — e.g. TOTP app; 👤 **something you are** (biometric) — e.g. fingerprint. "SMS OTP only" is not ideal because it uses only **one** category (**possession**) — an attacker can **SIM-swap** or **intercept** the SMS, and SMS codes are **phishable** (no phishing-resistance).

**A18.** 🔑 **WPA2-PSK** uses **one shared key** for all users — anyone who knows it (including guests or ex-employees) can join, changing it requires reconfiguring everyone, and you cannot revoke one person's access. 🏢 **WPA3-Enterprise** uses **802.1X** so each user has a **unique per-user login** (RADIUS/AD + EAP-TLS), enabling **instant revocation**, per-user accountability, and no shared secret.

**A19.** 🖥️ **RADIUS** centralises authentication so there is **one source of truth** for credentials. Instead of maintaining separate user lists on every switch, AP, and VPN (which leads to inconsistent passwords and missed revocations), all devices query the same RADIUS server — simplifying management and ensuring access is revoked everywhere at once.

**A20.** **Internet → DMZ:** allow only public services (e.g. 80/443 web, 25 mail, 53 DNS) and **deny admin ports** (22, 3389) and any direct path to the LAN. **DMZ → LAN:** allow only the **minimum** the DMZ servers need (e.g. 443 to internal APIs, 25 to mail, 123 NTP) and **deny everything else** (SSH, RDP, SMB, database ports) with **default-deny**. Rationale: the DMZ is untrusted, so it should have the **least** access to the trusted LAN — this ensures a compromised web server **cannot** pivot into the internal network.

## 📝 Level 3 Answers

**A21.** Suggested design:
```
   🏗️ Hospital/Company Network Segmentation
   ┌──────────────────────────────────────────────────────┐
   │ 👥 VLAN 30 — Guest (visitors)   10.0.30.0/24       │
   │    ✅ Internet only, ❌ no internal, AP isolation     │
   ├──────────────────────────────────────────────────────┤
   │ 👤 VLAN 10 — Users (employees) 10.0.10.0/24        │
   │    ✅ Internet, ✅ app VLAN; ❌ no server admin       │
   ├──────────────────────────────────────────────────────┤
   │ 💰 VLAN 40 — Finance              10.0.40.0/24      │
   │    ✅ ERP only, tightly restricted                   │
   ├──────────────────────────────────────────────────────┤
   │ 🖥️ VLAN 20 — Servers             10.0.20.0/24      │
   │    ✅ only app VLAN + backup; ❌ no guest/users       │
   ├──────────────────────────────────────────────────────┤
   │ 🖧 VLAN 99 — Management          10.0.99.0/24      │
   │    ✅ SSH/SNMP from admin VLAN only!                 │
   └──────────────────────────────────────────────────────┘
   Rules: default-deny between VLANs; Guests ❌→LAN;
          Users ❌→Mgmt; Finance ❌→everything except ERP.
```

**A22.** 🚪 The employee's laptop requests access → 🔐 it **authenticates** via **802.1X** (validates identity) → 🩺 a **posture check** runs (OS patches, AV, config) → because **AV is disabled**, the laptop is **not compliant** → ⚖️ it is **granted limited/quarantine access** (isolated VLAN with access only to a **remediation server**) → 🔧 the laptop is **sent for remediation** (AV installed/updated) → once compliant, it is **re-checked** and granted **least-privilege** access. The device never touches the trusted network while non-compliant.

**A23.** 🧱 The **inner firewall** between the DMZ and internal LAN **blocks** the attacker's attempts to reach internal systems (SSH, RDP, DB ports all denied) → 🔒 the attacker is **trapped in the DMZ**. I would: 🔒 **isolate** the compromised server, 📊 **preserve logs/forensics**, 🧹 **rebuild** the server from a clean image (do not just clean malware), 🔏 **patch** the exploited vulnerability, 📝 **review DMZ firewall rules** (tighten), and 👁️ **monitor** the DMZ for further attacker activity (W7/W8.2 detection!).

**A24.** 🕵️ The **TLS/HTTPS** control defeats it: 🔒 the connection is **end-to-end encrypted**, so the MitM only sees **ciphertext**. The **certificate verification** defeats it: the MitM cannot present a certificate **signed by a trusted CA** for the bank's domain, so the client shows a **certificate error** and aborts. Additionally: 🆕 a **VPN** (or WAF) could further protect, and 🏗️ **NAC/802.1X** ensures the device is trusted. The key insight: encryption + certificate validation = the attacker cannot impersonate the server.

**A25.** For the startup: 👤 **Remote users (20 workers from home)** → use **SSL/TLS VPN** (browser-based, no client install, easy to deploy and manage). 🏢 **3 offices** → use **IPsec site-to-site** tunnels between the offices (secures all IP traffic transparently, no per-user setup). This combination gives: secure remote access + a private network linking all offices.

## 📝 Level 4 Answers

**A26.** **SAML 2.0** is an older, **XML-based** enterprise standard focused on **authentication** (SSO) — suited to **workforce/enterprise** integrations (e.g. corporate AD into SaaS). **OpenID Connect (OIDC)** is a newer, **JSON/REST** layer built **on top of OAuth 2.0** — it provides **both authentication (ID token) and an API for authorization** — better for **mobile apps, SPAs, and public APIs**. In the SSO flow: ① user logs into the **IdP**; ② the SP redirects the user to the IdP; ③ the IdP authenticates and sends a **signed assertion** (SAML) or **ID token JWT** (OIDC); ④ the SP **verifies the signature** and creates a session — the password is **never shared** with the SP.

**A27.** The **3 A's**: 🅰️ **Authentication** (who are you? — verify credentials), 🅱️ **Authorization** (what may you do? — role → permission), 🅲️ **Accounting** (what did you do? — logs for audit). RADIUS uses all three in the **Access-Request → Access-Accept/Reject** and **Accounting-Start/Stop** flows. 🔴 The weakness: RADIUS traditionally runs over **UDP** with **simple shared-secret + MD5-style hashing**, so over an **untrusted network** an attacker could **sniff or tamper** with the exchange. ✅ Fix: use **RADSEC (RADIUS over TLS)** or tunnel RADIUS through a **VPN/IPsec**.

**A28.** Migration plan: ① 🏛️ set up a **RADIUS/identity server** (AD/LDAP + EAP-TLS certificates); ② 🔐 issue **client certificates** to all devices (or use certificate + password for initial rollout); ③ 🔄 configure each AP to **802.1X/EAP-TLS** (test on a pilot group first); ④ 📊 **monitor RADIUS logs** and fix connectivity issues; ⑤ 🚀 cut over all users from **PSK → Enterprise**; ⑥ 🗑️ **delete the old shared PSK**; ⑦ 👥 move visitors to a separate **guest SSID** (captive portal). Challenges: 🔧 certificate deployment complexity, 🕐 per-device onboarding time, 🧑‍💻 legacy devices that don't support 802.1X, and 💰 cost of RADIUS infrastructure.

**A29.** "Underpins" means authentication is the **foundation** the other controls rely on. Example ①: if an **unauthenticated attacker** can join the network, then all your **firewall rules are irrelevant** — you granted them "permit" the moment they connected. Example ②: if a **compromised legitimate account** (weak password, no MFA) logs in, then **segmentation, DMZ, and data encryption** are weakened because the attacker is now a "trusted" identity and can reach whatever that user can reach. Without strong authentication (MFA, RADIUS, 802.1X), every other control operates on an **unverified assumption**.

**A30.** Hospital defence in depth:
| 🏰 Layer | 🛡️ Controls from this lecture |
|---|---|
| 🧱 **Perimeter** | 🔥 **NGFW** (deep inspection, app awareness) between zones; 🧱 **DMZ** for public-facing portals; 🆕 **site-to-site IPsec VPN** for partner hospitals. |
| 🚪 **Network** | 🏗️ **VLANs** separating clinical devices, admin, guest, and biomedical equipment; 🚪 **NAC/802.1X** for every device; 🛡️ **microsegmentation** for medical devices. |
| 💻 **Endpoint** | (Part 2 topic!) 🛡️ **EDR/antivirus** on all medical devices with **posture checks**; strong keys on WiFi (**WPA3-Enterprise**). |
| 🔐 **Data** | 🔐 **Encryption at rest** (EHR databases, medical images) + **TLS in transit**; backups for recovery. |
| 👁️ **Detection** | (Part 2!) 📊 **SIEM** + **IDS/IPS** to monitor the clinical VLAN for anomalies (e.g. unusual access to patient records). |
| ✅ **Identity** | 🖥️ **RADIUS/AD**, 📜 **PKI** (certificates for every device/user), 📱 **MFA** for all staff accessing records. |

🛡️ Result: a compromise at one layer (e.g. a stolen laptop) is **contained** by segmentation, its access is **restricted** by authentication, and the breach is **detected** by monitoring — no single failure exposes the hospital.

---

# Part 20: 🗺️ Progress Summary

```
   🗺️ WEEK 8.1 — NETWORK SECURITY SOLUTIONS (PART 1) COMPLETE! ✅
   ═══════════════════════════════════════════════════════════════════

   ✅ Part  1  🏰 Defence in Depth (layers)
   ✅ Part  2  🔥 Firewalls — first line, rules, default-deny, limits
   ✅ Part  3  ⚙️  Firewall Technologies (4 types)
   ✅ Part  4  🆕 What Is a VPN (types, C+I)
   ✅ Part  5  ⚙️  How a VPN Works (tunnel, flow)
   ✅ Part  6  ⚖️ IPsec vs SSL/TLS VPN
   ✅ Part  7  🔐 Encryption in Transit (3 protocols)
   ✅ Part  8  🔒 TLS/HTTPS in Depth (certs, suites, forward secrecy)
   ✅ Part  9  🤝 The TLS Handshake (4 steps)
   ✅ Part 10  🐚 SSH — secure remote access
   ✅ Part 11  🏗️ Segmentation & VLANs (+ microsegmentation)
   ✅ Part 12  🧱 DMZ Architecture
   ✅ Part 13  🔄 Proxies & Reverse Proxies
   ✅ Part 14  🚪 Network Access Control (NAC)
   ✅ Part 15  📶 Wireless Security
   ✅ Part 16  🔑 Authentication & PKI
   ✅ Part 17  🎯 Key Takeaways
   ✅ Part 18  ❓ Self-Check Questions
   ✅ Part 19  ✅ Answers
   ✅ Part 20  🗺️ Progress Summary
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
| 📅 **Week 8.1** | 🛡️ **Network Security Solutions (Part 1)** | ✅ **Complete!** |
| 📅 Week 8.2 | 🛡️ Network Security Solutions (Part 2) | ⏭️ Next! |
| 📅 Week 9 | 🌍 Virtual Private Networks | 📋 Pending |
| 📅 Week 10 | 💻 Endpoint Protection Solutions | 📋 Pending |
| 📅 Week 11 | 🔍 Endpoint Vulnerability Assessment | 📋 Pending |

---

# Part 21: 👀 Week 8.2 Preview — Network Security Solutions (Part 2)

> ### 🔵 *"Coming next: **detection, monitoring, and zero trust** (Part 2)."*

```
   👀 WEEK 8.2 PREVIEW — NETWORK SECURITY SOLUTIONS (PART 2)
   ═══════════════════════════════════════════════════════════════════

   📅 Part 1 එකේ (W8.1): 🛡️ PREVENTION (ඒක තමයි left of the stack!)
      🔥 Perimeter | 🔐 Encryption | 🏗️ Segmentation | 🚪 Access
│
│   📅 Part 2 එකේ (W8.2): 👁️ DETECTION & RESPONSE!
│
│   ═══════════════════════════════════════════════════════════════════
   🔮 EXPECTED TOPICS (Part 2 covers the RIGHT of the stack!):
   ├── 👁️ IDS (already seen in W5) — detection in depth
   ├── 🛡️ IPS — inline blocking
   ├── 📊 SIEM — Security Information & Event Management!
   ├── 📈 Log analysis & correlation
   ├── 🚨 Incident detection & response
   ├── 🛡️ Zero Trust (never trust, always verify!)
   └── 🔬 Microsegmentation / Zero Trust Network Access
│
│
│   🎯 WHY THIS MATTERS:
│   ═══════════════════════════════════════════════════════════════════
│   🔴 "Part 1 ඔබට PREVENTION දුන්නවා (attacks නවත්වන්න!)
│       Part 2 ඔබට DETECTION දෙනවා (attacks දැනගන්නම!)
│
│   🧠 ඇයි මේක important?
│   💡 "ඔබට 100% block කරන්න බැරියි! (0-day, new attacks)
│       ඒ නිසා DETECT + RESPOND equally important!" 🔴
│
│   🧠 ZERO TRUST connection:
│   🔬 Microsegmentation (W8.1) → Zero Trust (W8.2)!
│   "Never trust, always verify" — හැම access එකටම verify!
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> ### 🎉 **Week 8.1 COMPLETE! 🎉**
>
> **ඔබ දැන්තම ඉඳලා ඉගෙනගත්තා:**
>
> 🏰 Defence in depth (the 5-layer stack)
> 🔥 Firewalls & 4 technologies
> 🆕 VPN, IPsec, TLS/HTTPS, SSH
> 🏗️ VLANs, segmentation, microsegmentation
> 🧱 DMZ architecture
> 🔄 Forward/reverse proxies
> 🚪 NAC & 802.1X
> 📶 Wireless security (WPA3, enterprise)
> ✅ RADIUS, PKI, MFA, SSO
>
> ❓ 30 questions + ✅ full answers
>
> 🚀 **Ready for Week 8.2 — Detection, Monitoring & Zero Trust! 👁️**
