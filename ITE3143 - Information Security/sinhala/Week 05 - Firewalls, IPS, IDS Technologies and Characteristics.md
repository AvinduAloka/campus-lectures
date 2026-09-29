# Week 05 - Firewalls, IPS, IDS Technologies and Characteristics (ගිනිබල්, IDS/IPS)

> **ITE3143 – Information Security** | Lecture 5: Firewalls & IDS/IPS | **Dr. Sunimal Rathnayake** | 22 slides

---

## 🎨 Color Coding (ඔබේ Lecture එකේ භාවිත වූ නිර්තර කරන ආකාරය)

| ඉරිතාරය | අර්ථය | මේ Notes එකේ |
|---|---|---|
| 🔴 **RED** | ඉතා වැදගත් කරුණු | 🔴 must-memorize |
| 🔵 **BLUE** | highlight කළ යුතු, එචඊචම නොවේ | 🔵 අවශ්‍ය |
| 🟢 **GREEN** | terminology (terms) | 🟢 ඔබට කියන්න **ඕන** |
| 🟣 **PURPLE** | off-topic, නමුත් අවශ්‍ය | 🟣 real-world අතිරේක |

---

## 📋 Today's Lecture (අද Lecture එකේ Plan)

| # | කොටස | අන්තර්ගතය |
|---|---|---|
| 1 | 🔁 **Recap** | physical security, cryptography, access control |
| 2 | 🔥 **Firewalls** | ඒවා **මොනවාද**, main **types**, rules **කොහොමද** වැඩ කරන්නේ |
| 3 | 🏗️ **Architecture** | **DMZ** සහ firewalls **ඉන්නේ කොහේද** |
| 4 | 👁️ **Detection** | intrusion **detection (IDS)** සහ **prevention (IPS)** |
| 5 | 🛡️ **Together** | ඒවා **සැපිරීම** + **defence in depth** |
| 6 | 🎯 **Wrap-up** | best practices + key takeaways |

---

# Part 1: 🔁 Recap — පෙර සති 3 කොටුපලද?

```
   🔁 RECAP — ඔබ ඉගෙනගත්තා මේ කොටස් 3ක්!
   ═══════════════════════════════════════════════════════════

   ┌──────────────────────────────────────────────────────┐
   │ 🏢 WEEK 2 — PHYSICAL SECURITY                       │
   │ "දඩුකම පටන් ගත්තොත් Software security ට ඕන නැත!"  │
   │ 🚪 doors | 📹 CCTV | 🔥 fire | 👤 biometrics        │
   └──────────────────────────────────────────────────────┘
                          │
                          ▼
   ┌──────────────────────────────────────────────────────┐
   │ 🔑 WEEK 3 — CRYPTOGRAPHY CONCEPTS                   │
   │ "දත්තම ආරක්ෂා කරනවා — math මගින්!"              │
   │ 🔐 Symmetric (AES) | 🔑 Asymmetric (RSA/ECC)        │
   │ #️⃣ Hashing (SHA-256) | ✍️ Digital signatures        │
   │ 🏛️ Kerckhoffs: security = key, not secret algorithm │
   └──────────────────────────────────────────────────────┘
                          │
                          ▼
   ┌──────────────────────────────────────────────────────┐
   │ 🚪 WEEK 4 — ACCESS CONTROL MECHANISMS               │
   │ "කවුරු ද, ඒකට මොකද කරන්න පුළුවන්ද!"               │
   │ 🧱 IAAA | 📂 DAC | 🏷️ MAC | 👥 RBAC | 🧬 ABAC      │
   │ 🔒 Least privilege | 🛡️ Defence in depth            │
   └──────────────────────────────────────────────────────┘
                          │
                          ▼
   ╔══════════════════════════════════════════════════════╗
   ║ 🔥 WEEK 5 — FIREWALLS & IDS/IPS                      ║
   ║ "ලෝකයේ කවුරුත් ඇතුළු වෙන්න **එපා!**" 🔥        ║
   ╚══════════════════════════════════════════════════════╝
```

> ### 🟣 **ඉතාමත් වැදගතියක් — ඒ තුන එකට කොහොමද බැඳේ?**
> ```
>    🌐 ලෝකය (Internet)
>         │
>         │  😈 Hacker — "මම ඇතුළට යනවා!"
>         ▼
>    🔥 FIREWALL (Week 5!)  ──▶ "🚫 ඔයාට ඇතුළඔව එපා!"
>         │  ✅ pass rules
>         ▼
>    🖥️ SERVER
>         │
>         │  😈 Malware / Intrusion
>         ▼
>    👁️ IDS / 🛡️ IPS (Week 5!) ──▶ "🚨 ALERT!" / "🛑 BLOCK!"
>         │
>         ▼
>    🚪 ACCESS CONTROL (Week 4!) ──▶ "🚫 ඔබට මේක කරන්න බැහැ!"
>         │
>         ▼
>    📄 DATA ──▶ 🔐 CRYPTOGRAPHY (Week 3!) "කියවන්න බැහැ!"
>         │
>         ▼
>    🏢 BUILDING (Week 2!) ──▶ "🚪 දොර lock!"
> ```
> 🔒 **සෑම layer එකක්ම අලුත්!** ඒ නිසා 🛡️ **defence in depth** — Week 4 එකේ ඉගෙනගත් principle! 🎯

---

# Part 2: 🔥 What Is a Firewall?

> ### 🔴 **"A barrier that controls traffic between networks using a set of rules."**
> ### **"ජාලික අතර traffic **පාලනය** කරන **බාධකයක්** — rules කටුවකින්!"**

```
   🔥 FIREWALL — THE GATEKEEPER OF NETWORKS
   ══════════════════════════════════════════════════════════════

              🌍 INTERNET (ඍ ඔක්කොම තියෙනවා!)
                     │
                     │  😈😈😈 Attacks, malware, spam,
                     │     port scans, intrusions...
                     │
                     ▼
              ┌──────────────────────┐
              │                      │
              │   🔥🔥🔥🔥🔥🔥🔥      │
              │   🔥  F I R E W A L L  🔥 │
              │   🔥                  🔥 │
              │   🔥  📋 rules අනුව      🔥 │
              │   🔥  packet එකකටම      🔥 │
              │   🔥  check කරනවා!  🔥 │
              │   🔥                  🔥 │
              │   🔥🔥🔥🔥🔥🔥🔥      │
              └──────────┬───────────┘
                         │
             ✅ ALLOWED  │   ❌ BLOCKED
                         │
                         ▼
              🏢 ඔබේ INTERNAL NETWORK
              🖥️ servers 💻 workstations 🗄️ database

   🎯 Goal: "give the right people the right access
             — and stop everyone else!" (Week 4 principle!)
```

## 2.1 🟢 Definition එකේ කොටස් 4ක් (Source අනුව)

| 🟢 Term | අර්ථය (Source අනුව) | උදාහරණය |
|---|---|---|
| 🧱 **Barrier** | Networks අතර **traffic control** කරන බාධකය | 🚪 Firewall එකක්! |
| 🚰 **Choke point** | Zones අතර **සියලු traffic** එය **pass** වී inspect කරන තැන! | 🛣️ **එකම මාවත** ඇතුළට යන්න පුළුවන්! |
| 📋 **Policy** | 📦 **source, destination, port, protocol** අනුව packets **allow හෝ block** කරයි | "src=10.0.0.5, port=443 → ✅ ALLOW" |
| 🛑 **Default** | ❌ **�explicitly allow නොකළ** ඕනෑතරම → **blocked** | "අපි allow කරපු එක විතරයි! ඔක්කොම block!" |

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 **"Default: anything not explicitly allowed is blocked."** 🛑
> 🔴 **"Choke point: all traffic between zones passes through it for inspection."** 🚰

## 2.2 🔴 Firewall එකක් කොහොමද තියෙනවා? (Architecture — ඔබේ Lecture එකේ!)

```
   🖥️ HARDWARE  →  📦 Dedicated appliance (rack-mounted)
   💻 SOFTWARE  →  🌐 Software running on server/OS
   ☁️ CLOUD    →  ☁️ Cloud firewall (AWS/Azure/GCP)

   🟣 ඒ තුනම same logic — differences තියෙන්නේ කොහේද ධාවනය වෙන්නේ කියන එක!
```

| Type | උදාහරණ | ගුණ |
|---|---|---|
| 🖥️ **Hardware** | 🏢 Data centre එකක dedicated appliance | 🟢 **ඉතාමත් වේගවත්** — ලොකු traffic! |
| 💻 **Software** | 🐧 `iptables` / `nftables`, 🪟 Windows Defender Firewall | 🟢 **ලාබ / නොමිලේ** — පොදු use! |
| ☁️ **Cloud** | ☁️ AWS Security Group, Azure NSG | 🟢 **Auto-scaling** — ඔබේ ලෝකය කොතරමත් විශාල නම්! |

## 2.3 🔴 NOT a Cure-All — ඉතාමත් වැදගත්!

> ### 🔴 **"Not a cure-all: it cannot stop attacks that ride inside ALLOWED traffic."**
> ### **"ඒක **සාමයි නැත** — allowed traffic ඇතුළේ එන attacks **නවත්වන්න බැහැ!**"**

```
   🔴 FIREWALL — WHAT IT CANNOT DO!
   ═══════════════════════════════════════════════════════

   ✅ IT CAN:                          ❌ IT CANNOT:
   ───────────                         ──────────────
   ✅ Block IP-based attacks            ❌ Stop a virus INSIDE an email
   ✅ Block port scans                  ❌ Stop a valid login by a thief
   ✅ Block unauthorized ports          ❌ Stop attacks riding ALLOWED traffic
   ✅ Log all traffic                   ❌ Detect a zero-day exploit
   ✅ Enforce access policy             ❌ Replace patching / good passwords

   ═══════════════════════════════════════════════════════

   😈 EXAMPLE 1 — Malware එකක් allowed traffic එකේ!
   ────────────────────────────────────────────────────
   👨‍💼 Nimal → 📧 Email එකක් යවනවා (port 25 ALLOWED ✅)
             📎 Attachment එක: "Invoice.exe" 🦠
   😈 → 🦠 Malware එක firewall එක හරහා **legitimate email එකකින්**
        ඇතුළු වෙනවා! 🔥 Firewall: "Port 25 allowed? ✅ Pass!"
        😱 Malware **ඇතුළට** ආවා!

   😈 EXAMPLE 2 — Attacker ගේ credentials!
   ────────────────────────────────────────────────────
   😈 Hacker ට Nimal ගේ **password** එක **ලැබුණා** (phishing)
   😈 → 🌐 Valid HTTPS (443) එකෙන් **valid login** කරනවා!
   🔥 Firewall: "Valid traffic? ✅ ALLOW!"
   😱 → 😈 **ඔබේ Firewall එකට ඔහු කිසිම දෙයක් කරන්න බැරියි!**
      (ඒකට 🔐 MFA + 👁️ IDS/IPS + 🛡️ Defence in depth ඕන!)

   😈 EXAMPLE 3 — APT / Zero-day
   ────────────────────────────────────────────────────
   😈 → 💣 **Unknown exploit** (zero-day) — rule එකක් නැත්නම්
        packet filter **ගන්නේ නැත!** 😱
        🛡️ ඒකට **anomaly-based IDS** + **NGFW threat intel** ඕන!
   ═══════════════════════════════════════════════════════
```

> 🎓 **ඉතාමත් වැදගත් ඉගෙනුම:** 🔥 Firewall එකක් **ඔබට 100% ආරක්ෂාව දෙන්නේ නැත!** ඒක **එක layer එකක්** විතරයි — 🛡️ **defence in depth** ඕන!

---

# Part 3: 📋 How a Firewall Decides — Rules & Default-Deny

> ### 🔴 **"A firewall checks each packet against an ORDERED list of rules — FIRST MATCH WINS."**
> ### **"Packet එකක් rules **ලැයිස්තුවකට** check කරනවා — **පළමු match එක** win!"** 🎯

```
   🔴 FIRST MATCH WINS — "first match wins"
   ══════════════════════════════════════════════════════════════

   📦 Incoming packet
         │
         ▼
   ┌──────────────────────┐
   │ 🔥 FIREWALL         │
   │ match rules TOP-DOWN│
   └──────────┬───────────┘
              │
    ┌─────────▼─────────────────────────────────────┐
    │  📋 RULE LIST (top → bottom)                  │
    │                                               │
    │  Rule 1: ... ──▶ match? ──▶ ✅ ALLOW ✓ permit  │ ← STOP!
    │  Rule 2: ... ──▶ match? ──▶ ❌ DENY  ✗ drop    │ ← STOP!
    │  Rule 3: ... ──▶ match? ──▶ ...                │
    │  ...                                           │
    │  Rule N: no match ──▶ 🛑 DEFAULT POLICY: DENY   │
    └────────────────────────────────────────────────┘
              │
              ▼
   📤 Result: ALLOW or DROP

   🔴 KEY POINT: ඒත් rules එකේ order එක **ඉතාමත් වැදගත්!**
   ═══════════════════════════════════════════════════
```

> ⚠️ **🔴 Exam Trap — Rule ORDER!**
> ```
>    📋 Rule 1: DENY  admin LAN  →  Any
>    📋 Rule 2: ALLOW Any → Any
> ```
> 😱 **Rule 1** first match කරනවා → admin LAN **ඕනෑතරම block!** 🚫
> ✅ **Rule 1: ALLOW**, **Rule 2: DENY** — එතකොට පමණක් admin LAN pass!
>
> 🔴 **ඉතාමත් වැදගත්:** Rules **top-down** කියවේ! ඒ නිසා **specific rules ඉහලට**, **general rules පහළට** දාන්න!

## 3.1 🟢 ඔබේ Lecture එකේ Rules Table එක (මේකම copy කරන්න!)

> ### 🔵 **"Rules are read top-to-bottom; the final rule blocks everything else."**

```
   📋 FIREWALL RULES — REAL TABLE
   ══════════════════════════════════════════════════════════

   ┌─────┬─────────┬─────────────┬──────┬─────────┐
   │  #  │ Source  │ Destination │ Port │ Action  │
   ├─────┼─────────┼─────────────┼──────┼─────────┤
   │  1  │ Any     │ Web server  │ 443  │ ALLOW   │ ✅ https
   │  2  │ Admin   │ Any         │ 22   │ ALLOW   │ ✅ SSH
   │  3  │ Any     │ Any         │ Any  │ DENY    │ 🛑 default-deny
   └─────┴─────────┴─────────────┴──────┴─────────┘
         ▲                              ▲
         │                              │
    🆔 Source IP                 🆔 Destination + 🆔 Port
```

| # | Source | Destination | Port | Action | අර්ථය |
|---|---|---|---|---|---|
| **1** | Any | **Web server** | **443** | ✅ **ALLOW** | 🌐 HTTPS ඕන — customers වලට web! |
| **2** | **Admin LAN** | Any | **22** | ✅ **ALLOW** | 🔧 SSH ඕන — admins ට **පමණක්**! |
| **3** | Any | Any | Any | 🛑 **DENY** | 🛑 **default-deny** — ඔක්කොම block! |

> 🔴 **"Rule 3 = default-deny: block everything not explicitly allowed above."**
> 🎓 **එක වාක්‍යයෙන්:** *"ඉහත දී ඇති ඒවාට වෙන සියල්ල block කරන default-deny rule එකක් ලෙස rule 3!"*

### 🧪 Rules Table එක ඔබට ඇයි **secure**?

| 🧪 Scenario | Rule එක check කරනවා | Result | ඇයි? |
|---|---|---|---|
| 🌐 Customer → Web server HTTPS | Rule **1** | ✅ **ALLOW** | Port 443 = allowed! |
| 🔧 Admin SSH → Any | Rule **2** | ✅ **ALLOW** | Admin LAN එකෙනුයි! |
| 😈 Hacker → Any:23 (Telnet) | Rule **1** නැත, **2** නැත | 🛑 Rule **3** → **DENY** | Telnet allowed නැත! |
| 😈 Non-admin → Any:22 | Rule **2** match **නැත!** (Admin නොවේ) | 🛑 Rule **3** → **DENY** | 😈 ඔහු admin නොවේ → **block!** |
| 😈 Anyone → Database:3306 | කිසිවක් match නැත | 🛑 Rule **3** → **DENY** | 🛑 Database **ලෝකයට** නොකිරීම! |

> 🟢 **ඔබේ ජීවිතයේ ප්‍රසිද්ධ උදාහරණ — ඔබේ ගෙදර router!**
> - 📡 **Router firewall** — "Internet එකෙන් එන requests ට port forward rules"
> - 📱 **Mobile hotspot** — tethered devices ට Internet share කරන **built-in firewall**
> - 🖥️ **Windows Defender Firewall** — `Get-NetFirewallProfile | Format-Table` (PowerShell එකේ check කරන්න පුළුවන්!)
> - 🐧 **Linux iptables** — `sudo iptables -L -n -v` (rules list!)

---

# Part 4: 🔥 Firewall Types — 4ක්!

> ### 🟢 **"Packet filter — checks headers. Stateful — tracks connections. Proxy — inspects content. NGFW — app-aware + IPS."**

```
   🔥 FIREWALL TYPES — එකට වඩා ශක්තිමත්!
   ═══════════════════════════════════════════════════════════════════

   📦 Packet Filter ──▶ 🧠 Stateful ──▶ 🔍 Proxy ──▶ 🌟 NGFW
     (headers)            (connections)    (content)     (app-aware + IPS)
     🟢 FASTEST          🟢 BALANCED       🟡 SLOW        🟢 MODERN
     🔴 WEAKEST          🔵 STRONGER       🔵 DEEP        🟢 ALL-IN-ONE
     Network layer       Network+Transport Application  Everything!

        │                    │                 │              │
        ▼                    ▼                 ▼              ▼
    ┌───────────┐        ┌───────────┐     ┌───────────┐  ┌───────────┐
    │ Layer 3-4 │        │  Layer 4  │     │  Layer 7  │  │  Layer 7  │
    │ IP, port  │        │ + state   │     │ HTTP/FTP/ │  │ + ALL     │
    │ protocol  │        │  table    │     │  DNS      │  │  layers   │
    └───────────┘        └───────────┘     └───────────┘  └───────────┘
```

| Type | 🟢 එක වාක්‍යයෙන් | කොටස | වේගය |
|---|---|---|---|
| 📦 **Packet filter** | **"checks headers"** | 🧾 Header only | 🚀 **ඉතාමත් වේගවත්!** |
| 🧠 **Stateful** | **"tracks connections"** | 🗂️ State table | 🚀 **වේගවත් + බලගතු!** |
| 🔍 **Proxy** | **"inspects content"** | 📄 Full content | 🐌 **සෙමින් (latency!)** |
| 🌟 **NGFW** | **"app-aware + IPS"** | 🔍🌟 ඔක්කොම | 🚀 **Modern all-in-one** |

---

## 4.1 📦 Packet-Filtering Firewall (ඔබේ Lecture එකේ Example!)

> ### 🔴 **"Header-based: examines source/destination IP, port, and protocol."**
> ### 🔴 **"Stateless: treats each packet ALONE — no memory of connections."**

```
   📦 PACKET FILTER — Header only!
   ══════════════════════════════════════════════════════

   📦 Each packet එකක **HEADER** part එක බලනවා පමණයි!
         │
         ▼
   ┌─────────────────────────────────────────────────┐
   │  ┌───── PACKET ─────────────────────────────┐   │
   │  │ 📌 HEADER ← 🔥 firewall බලන්නේ මේක! │   │
   │  │                                         │   │
   │  │  🆔 Src IP: 203.0.113.45               │   │
   │  │  🆔 Dst IP: 10.0.0.5                    │   │
   │  │  🆔 Src Port: 54321                     │   │
   │  │  🆔 Dst Port: 443                      │   │
   │  │  🆔 Protocol: TCP                       │   │
   │  ├─────────────────────────────────────────┤   │
   │  │ 📦 DATA ← 👁️ බලන්නේ නැත! 🔴         │   │
   │  └─────────────────────────────────────────┘   │
   └─────────────────────────────────────────────────┘
                   │
                   ▼
         ✅ ALLOW  (port 443 allowed)
         ❌ DENY   (port 23 not allowed)
```

| 🟢 ගුණ | ❌ අඩුකම |
|---|---|
| 🚀 **Fast & simple** — 🟢 **low overhead!** | 😈 **Easily fooled by spoofing!** |
| 🟢 **Network layer** එකේ වැඩ කරනවා (OSI Layer 3-4) | 🚫 **Sessions track කරන්න බැහැ!** (stateless) |
| 🟢 **ලාබ හා සරල** — ගොඩක් ලාබයි | 🔴 **Content බලන්නේ නැත!** — virus එකක් ඇතුළේ තියෙනවා කියලා දන්නේ නැත! |

> ### 🔴 **"Stateless" එකේ ලොකු අවබෝධය — ප්‍රසිද්ධ උදාහරණයක්!**
> ```
>    👤 Nimal: 📧 Email එකක් **yuge කියවන්න** ඕන! (100 MB)
>
>    📦 Packet 1: TCP handshake  → ✅ ALLOW (port 993 ඔක්කොමම allow!)
>    📦 Packet 2: data...
>    📦 Packet 3: data...
>    ... ගොඩක් packets ...
>    📦 Packet 999: data...
>
>    😈 PROBLEM: මේ firewall එකට **කියන්න බැතියි** —
>       "මේක user ගේ **අලුත්** connection එකක්ද?
>        නැත්නම් **spoofed** packet ද?" 😱
>       එකම port එක open කරන **ඕනෑක් කෙනෙක්ටත්** pass වෙනවා!
> ```

> ### 🔴 **IP Spoofing — ඔබේ Lecture එකේ weakness!**
> ```
>    📦 Packet Filter බලන්නේ src IP එක පමණයි — "ඔබගේ IP මේකද?" කියලා verify කරන්නේ නැත!
>
>    😈 Attacker: src IP = **10.0.0.5** (internal, trusted) ලෙස **බොරු** කරලා
>       🔥 "මේක internal! ✅ ALLOW!" → 🛡️ **Firewall bypass!**
>
>    ⚠️ ඒකට **stateful** firewall එකක් ඕන — connection එකක් **start** වුණද check! 🔒
> ```

> 🟢 **ඔබේ ජීවිතයේත් packet filtering:**
> - 📡 **Home router** — "Port forwarding" / "Firewall" settings
> - 🖥️ **Windows Firewall** — inbound/outbound rules
> - 🐧 **iptables/nftables** — `sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT`
> - ☁️ **AWS Security Groups** — inbound/outbound rules by port! ☁️

---

# Part 5: 🧠 Stateful Inspection Firewall

> ### 🔴 **"Connection tracking: keeps a STATE TABLE of active sessions."**
> ### 🔵 **"Context-aware: permits RETURN TRAFFIC for connections IT started."**

```
   🧠 STATEFUL INSPECTION — The Memory!
   ══════════════════════════════════════════════════════════════

   🗂️ STATE TABLE (connections වල මතකය!)

   ┌────────────────────────────────────────────────────┐
   │ SRC IP        DST IP        PORT   STATE          │
   ├───────────────┬──────────────┬───────┬─────────────┤
   │ 10.0.0.5     │ 8.8.8.8     │ 443   │ 🟢 ESTABLISHED│
   │ 10.0.0.6     │ 1.1.1.1     │ 443   │ 🟢 ESTABLISHED│
   │ 192.168.1.9  │ ???         │ ???   │ 🚫 කිසිවක් නැත!  │
   └───────────────┴──────────────┴───────┴─────────────┘
              │
              ▼
   📦 Packet arriving: src=192.168.1.9
        │
        ├──▶ 🗂️ State table එකේ **මේ session එක තියෙනවාද?** බලනවා!
        │         │
        │         ├── ✅ YES → ඔහු start කරපු connection එකකට
        │         │        **return traffic** → 🟢 **ALLOW** (Context-aware!)
        │         │
        │         └── ❌ NO  → 😈 **Random/spoofed packet!**
        │                  🚫 **DROP!**
        ▼
   🎯 "Stronger: drops packets that DON'T belong to a known session!"
```

### 🧪 Real Example — Web browsing

```
   ✅ LEGITIMATE (stateful firewall ALLOWS!):
   ───────────────────────────────────────────────
   ① 👤 Nimal: GET https://bank.lk        ──▶ 🟢 ALLOW + table එකට record!
   ② 🖥️ Bank: Reply (response)             ──▶ 🟢 ALLOW (return traffic!)
   ③ 👤 Nimal: GET /account                ──▶ 🟢 ALLOW (same session!)
   ④ 🖥️ Bank: Reply                        ──▶ 🟢 ALLOW
   ══════════════════════════════════════════════════════
   🎯 Firewall එක දන්නවා — ඔහුගේ session එකට **response** යන්නේ!

   ❌ ATTACK (stateful firewall DROPS!):
   ───────────────────────────────────────────────
   ① 😈 Attacker: 10.0.0.5 (spoofed) ──▶ 🚫 **DROP!**
      "මේ connection එක table එකේ නැත — DROP!"
   ② 😈 Attacker: unsolicited data ──▶ 🚫 **DROP!**
      "ඔබ start කරපු session එකක් නැත්නම් ඔබ return traffic එකක්ද? NO!"
   ══════════════════════════════════════════════════════
   🛡️ ඒ නිසා **spoofing attacks block!** ✅
```

| 🟢 ගුණ | ❌ Trade-off |
|---|---|
| 🗂️ **State table** එකකින් **connection tracking** | 🔴 **More processing** ඕන! 🐌 |
| 🌍 **Context-aware** — return traffic **ඉඩම්** (permit) | 🔴 **More memory** ඕන! (table එක ලොකුයි) |
| 💪 **Stronger** — unknown session packets **drop** | 🔴 Packet filter එකට වඩා **සෙමඒන්** |
| 🛡️ **Spoofing වලට අඩු වශයෙන් ප්‍රතිචාරය! | 🐌 ලොකු traffic වලදී **latency** ↑ |

> 🎓 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"Connection tracking: keeps a state table of active sessions."*
> 🔵 *"Context-aware: permits return traffic for connections **it started**."*
> 🔴 *"Stronger: drops packets that **don't belong to a known session**."*
> 🔵 *"Trade-off: more processing and memory than packet filtering."*

> 🟢 **ඔබේ ජීවිතයේත් stateful:**
> - 🖥️ **Windows Defender Firewall** — default = stateful! 🪟
> - 📡 **ඔබේ home router** — "Connection Tracking" / "SPI Firewall" setting වලක් (Almost all modern routers!)
> - 🔥 **pfSense / OPNsense** (open source firewalls) — stateful by default
> - ☁️ **AWS NLB / ALB** — connection tracking! ☁️

---

# Part 6: 🔍 Proxy / Application-Layer Firewall

> ### 🔴 **"Middleman: clients connect to the PROXY, never directly to the server."**
> ### 🔵 **"Deep inspection: understands application protocols (HTTP, FTP, DNS)."**

```
   🔍 PROXY (Application-Layer) — THE MIDDLEMAN
   ══════════════════════════════════════════════════════════════

   ❌ WITHOUT PROXY:
   ┌────────┐                          ┌────────┐
   │ 👤 Client│ ────direct────▶         │ 🖥️ Server│
   └────────┘    😱 internal            └────────┘
                  structure EXPOSED!
                  (attacker ට දැනෙනවා server ඉන්නේ කොහේද!)

   ✅ WITH PROXY:
   ┌────────┐          ┌─────────┐         ┌────────┐
   │ 👤 Client│ ──────▶ │ 🔍 PROXY  │ ─────▶ │ 🖥️ Server│
   └────────┘          │ (middle-  │         └────────┘
        │               │  man)     │              │
        │               │ 🔍 Deep   │              │
        │               │ content   │              │
        │               │ inspect!  │              │
        │               └─────────┘              │
        │                 🛡️ internal            │
        ▼                 structure HIDDEN!        │
   🟢 Client ට server ගේ address කිසිදුටත් දන්නේ නැත! ✅

   ══════════════════════════════════════════════════════
```

```
   🔍 PROXY — DEEP INSPECTION (OSI Layer 7!)
   ══════════════════════════════════════════════════════

   📦 "GET /index.html HTTP/1.1  Host: bank.lk"
      │
      ▼
   ┌──────────────────────────────────────────────────────┐
   │ 🔍 PROXY — ඒක **application-level request** එකක්!     │
   │                                                      │
   │ ✅ URL allowed?         GET?  ✅ ALLOW               │
   │ ✅ Method allowed?      GET/POST only?               │
   │ ✅ File type allowed?   .html/.png — not .exe! 🦠    │
   │ ✅ Content scan!        virus/malware check! 🔍      │
   │ ✅ Protocol allowed?    HTTP/FTP/DNS — allowed       │
   │ 🔐 Filter URLs!         malicious sites block!       │
   │ 💾 Caching!             ඔක්කොමගේ common pages!     │
   └──────────────────────────────────────────────────────┘
```

| 🟢 ගුණ | ❌ අඩුකම |
|---|---|
| 🤝 **Middleman** — client ට server එක **directly** වෙන්නේ නැත! | 🐌 **Slower!** full content inspection = **latency** ↑↑ |
| 🔍 **Deep inspection** — 📄 **HTTP, FTP, DNS** තේරෙනවා! (Layer 7!) | 🔴 **Resource intensive** — CPU/RAM ගොඩක් ඕන! |
| 🙈 **Hides internals** — internal network **කිසිදුටත් expose නොවේ!** | 🔴 **Encrypted traffic** (HTTPS) ඇතුළේ **බලන්න බැහැ!** 🔴 |
| 💾 **Caching** — performance වැඩි කරනවා! | 🔴 **Protocol-specific** — HTTP විතරක් proxy කරන්න පුළුවන් නම්, අනිත් ඒවාට වෙනම proxy! |

> 🔴 **HTTPS + Proxy — ඉතාමත් වැදගතියක්!**
> 🔐 **Encrypted** traffic එකක් (HTTPS) proxy එකකට **යලා** — ඒකේ **data read කරන්න බැහැ!** (Week 3 crypto!)
> 📌 ඒ නිසා modern proxies **SSL inspection / MITM proxy** කරනවා — ඒත් ඒක එකම 🔴 **major privacy/security concern** එකක්! ⚠️
> 🟢 Modern solution → **NGFW** (app-aware, signature-based) — content decrypt **නොකරම** policy enforce! 🌟

> 🟢 **ඔබේ ජීවිතයේත් proxy:**
> - 🌐 **Web proxy server** (office / school — content filter!)
> - 📱 **VPN** (Week 9!) — ඔබ proxy/tunnel හරහා traffic route කරනවා!
> - 📲 **Mobile data** — carrier proxy caching! 📡
> - 🏢 **Corporate web gateway** — `proxy.company.lk:8080` (port 8080!)

---

# Part 7: 🌟 NGFW — Next-Generation Firewall

> ### 🔴 **"All-in-one: stateful filtering + deep packet inspection."**
> ### 🔴 **"App & user aware: identifies APPLICATIONS and USERS, not just ports."**

```
   🌟 NGFW — ALL-IN-ONE
   ══════════════════════════════════════════════════════════════

   ┌─────────────────────────────────────────────────────────┐
   │                    🌟 NGFW 🌟                           │
   │                                                         │
   │   🧠 Stateful filtering          ✅                    │
   │   🔍 Deep packet inspection      ✅                    │
   │   📱 App awareness!              ✅ ← NEW!             │
   │   👤 User awareness!             ✅ ← NEW!             │
   │   🛡️ Built-in IPS               ✅ ← NEW!             │
   │   🌐 Threat intelligence feeds   ✅ ← NEW!             │
   │                                                         │
   │   ═══════════════════════════════════════               │
   │   📦 Packet Filter + 🧠 Stateful + 🔍 Proxy + 🛡️ IPS   │
   │   ═══════════════════════════════════════               │
   └─────────────────────────────────────────────────────────┘
```

## 7.1 🔴 App & User Aware — මේක තමයි NGFW ගේ killer feature!

```
   🔴 PORTS vs APPLICATIONS — ඔබේ Lecture එකේ Key Point!
   ══════════════════════════════════════════════════════════════

   📦 OLD WAY (ports only):
   ─────────────────────────────────────────
   Port 443 → "TLS traffic" 🤔 ඒක මොකක්ද? කවුරුද යවන්නේ?
   😱 SSL port 443 භාවිත කරලා:
      💬 WhatsApp කරන්නත් පුළුවන්!
      💰 Cryptocurrency mining කරන්නත් පුළුවන්!
      🦠 Malware exfiltration කරන්නත් පුළුවන්!
      😱 සියල්ලම "port 443" කියලා පෙනෙනවා — filter කරන්න **බැහැ!**

   🌟 NGFW WAY (app & user aware!):
   ─────────────────────────────────────────
   👤 Nimal: Facebook (port 443)      → ✅ ALLOW (rule: social media OK for staff)
   👤 Nimal: Bitcoin Miner (port 443) → 🚫 **BLOCK!** (app identified! 🎯)
   👤 Nimal: Malware (port 443)       → 🚫 **BLOCK!** (signature matched!)
   👤 Contractor: Any internet        → 🚫 **BLOCK** (no rule for contractors!)
   ══════════════════════════════════════════════════════════════
```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"App & user aware: identifies applications and users, **not just ports**."*
> 🔴 *"Built-in IPS: detects and blocks known attack signatures."*
> 🔵 *"Threat intelligence: uses **live feeds** to block malicious sites and files."*

## 7.2 🛡️ Built-in IPS + Threat Intelligence

```
   🛡️ THREAT INTELLIGENCE — Live Feeds
   ══════════════════════════════════════════════════════

   ☁️ CLOUD FEEDS (continuously updated!)
          │
          │  📡 "මේ IP එක botnet එකක!"
          │  📡 "මේ domain phishing site එකක!"
          │  📡 "මේ file hash malware එකක!"
          │  📡 "මේ CVE critical exploit එකක!"
          ▼
   ┌──────────────────────────────────────┐
   │ 🌟 NGFW — Threat Intelligence Engine   │
   │ 🚫 block known-bad automatically!     │
   │ ⚡ LIVE = new attacks caught fast!    │
   └──────────────────────────────────────┘

   🎯 ඔබම signature update කරන්න ඕන නැත — cloud එකෙන් **auto** ලැබේ!

   ⚠️ TRADE-OFF: Cloud feeds ඕන්නම 🖥️ NGFW එකට **internet connection**
      ඕන! (Air-gapped networks වලට problem — manual updates ඕන!)
```

## 7.3 📊 Firewall Types — සම්පූර්ණ සංසිද්ධය

| | 📦 **Packet Filter** | 🧠 **Stateful** | 🔍 **Proxy** | 🌟 **NGFW** |
|---|---|---|---|---|
| **OSI Layer** | Layer 3-4 | Layer 4 | **Layer 7** 🌐 | **Layer 7** 🌐 |
| **බලන්නේ** | 🧾 Headers | 🗂️ Headers + state | 📄 **Content** | 📄 **Content + app** |
| **Sessions** | 🚫 නැත | ✅ Track | ✅ Track | ✅ Track |
| **App awareness** | ❌ | ❌ | 🔵 කුඩක් | ✅ **සම්පූර්ණයි!** |
| **User awareness** | ❌ | ❌ | 🔵 කුඩක් | ✅ **සම්පූර්ණයි!** |
| **Built-in IPS** | ❌ | ❌ | ❌ | ✅ **ඔව්!** |
| **Virus scan** | ❌ | ❌ | ✅ | ✅ |
| **වේගය** | 🚀 **ඉතාමත් වේගවත්** | 🚀 වේගවත් | 🐌 **සෙමින්** | 🚀 වේගවත් (hardware-accelerated) |
| **ආරක්ෂාව** | 🔴 අඩු | 🔵 මධ්‍යම | 🔵 ඉහළ | 🟢 **ඉතාමත් ඉහළ** |
| **දිරණම** | 💰 ලාබ | 💰💰 මධ්‍යම | 💰💰💰 ඉහළ | 💰💰💰💰 **ඉතාමත් ඉහළ** |
| **භාවිතය** | 🏠 Home | 🏢 Enterprise | 🌐 Web filter | 🏢 **Modern enterprise** |

> 🟣 **ප්‍රසිද්ධ උදාහරණ:**
> - 🏠 **ඔබේ ගෙදර router** — 📦 Packet filter (port forwarding + basic stateful)
> - 🏢 **ඔබේ University** — 🌟 NGFW (student Wi-Fi vs staff Wi-Fi වෙනස් policy!)
> - 🏦 **Bank** — 🌟 NGFW + 🛡️ IPS + 🧠 SSL inspection (compliance!)
> - ☁️ **AWS** — 🔍 **Network Firewall** / 🌟 **Firewall Manager** (stateful + app-aware)
> - 🏭 **SCADA / OT** — 📦 **Simple packet filters** (real-time ඕන — ඒත් deep inspection latency දෙනවා!)

---

# Part 8: 🏗️ Firewall Placement & the DMZ

> ### 🔴 **"A DMZ isolates PUBLIC-FACING servers between TWO firewalls."**
> ### 🔴 **"Breach the web server and the attacker is STILL TRAPPED in the DMZ — not on the internal LAN!"**

```
   🏗️ DMZ ARCHITECTURE — ඔබේ Lecture එකේ Diagram!
   ══════════════════════════════════════════════════════════════════

              🌍 INTERNET
                 │
                 │
        ┌────────▼────────┐
        │  🔥 Firewall #1 │  (Internet Firewall)
        │  (Perimeter)    │
        └────────┬────────┘
                 │
        ┌════════▼══════════════════════┐
        │        🏗️ DMZ                 │
        │   (Demilitarized Zone)        │
        │   "මධ්‍ය කොටස — යමක්       │
        │    hack වුණත් මටින්        │
        │    internal ට යන්න බැරියි!"  │
        │                               │
        │  🌐 Web server   📧 Mail      │
        │  📁 File server  🛒 DNS       │
        │                               │
        │  😈 HACKED? ──▶ 🔒 TRAPPED!   │
        │               (DMZ ඇතුළේම නවතිනවා)│
        └════════┬══════════════════════┘
                 │
        ┌────────▼────────┐
        │  🔥 Firewall #2 │  (Internal Firewall)
        │  ("Back door")  │
        └────────┬────────┘
                 │
        ┌════════▼══════════════┐
        │  🏢 INTERNAL LAN       │
        │  🖥️ servers            │
        │  💻 workstations        │
        │  🗄️ databases           │
        │  🔒 SENSITIVE DATA!     │
        │                         │
        │  🛡️ මේකට ඇතුළු       │
        │     වෙන්න attack එකක්    │
        │     නම් 2ම firewall එකම   │
        │     pass කරන්න ඕන!      │
        └════════════════════════┘
```

> ### 🔴 **ඇයි මේක ඔබට ඉතාමත් වැදගත්?**
> ```
>    😈 SCENARIO — Web server hack වුණාද?
>    ═══════════════════════════════════
>
>    ❌ SINGLE FIREWALL (DMZ නැත්නම්):
>    ─────────────────────────────────
>    🌍 → 🔥 → 🖥️ Web server → 🏢 Internal LAN 😱
>                                      ↑
>                           😈 Attacker මෙතනට පුළුවන්!!
>                           🗄️ Database steal! 💀
>
>    ✅ DMZ (TWO FIREWALLS):
>    ─────────────────────────────────
>    🌍 → 🔥#1 → 🏗️ DMZ (Web server) → 🔥#2 → 🏢 Internal LAN
>                         ↑
>              😈 Attacker TRAPPED! 🔒
>              🛡️ Database safe! ✅
>              💡 ඔහුට internal LAN එකට යන්න තවත් firewall
>                 pass කරන්න ඕන — attacker එකම කරන්න බැහැ!
> ```

| 🏗️ Zone | අන්තර්ගතය | Firewall |
|---|---|---|
| 🌍 **Internet** | ලෝකයේ පුරාම — 😈 attacks මෙතනගේ! | 🔥 #1 (**Perimeter**) |
| 🏗️ **DMZ** | 🌐 **Public-facing servers** — Web, Mail, DNS, FTP (attacker ට ඇතුළු වෙන විය හැකි ස්ථාන!) | 🔥 #1 (ඇතුළට) + 🔥 #2 (පිටතට) |
| 🏢 **Internal LAN** | 💻 workstations, 🖥️ servers, 🗄️ databases — 🔒 **sensitive!** | 🔥 #2 (**Internal**) |

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"A DMZ **isolates public-facing servers between two firewalls**."*
> 🔴 *"Breach the web server and the attacker is **still trapped in the DMZ** — not on the internal LAN."*
> 🔴 **"Internet Firewall → DMZ → Firewall → Internal LAN"** — diagram එකේ order එක!

> 🟣 **ප්‍රසිද්ධ උදාහරණ — ඔබ DMZ එක දකින තැන්!**
> - 🏦 **Bank එකක website** — `https://www.bank.lk` (🌐) — ඔබ **පිටත** ඉඳන් **පමණක්** access කරන්න පුළුවන්! 🔒 ඒත් **ATM system** එක (internal) — **ඔබට access නැත!**
> - 📧 **Gmail / Outlook** — webmail server එක public (DMZ-like) — ඒත් ඔබගේ **contacts database** internal!
> - ☁️ **AWS** — public **Application Load Balancer** (DMZ) + private **RDS database** (internal VPC, no public IP!) ☁️
> - 🎮 **Game server** — public port එකක් — ඒත් **admin panel** එක internal! 🎮
> - 🏛️ **University website** — public (www), ඒත් **student records** ද? internal! 🎓

---

# Part 9: 👁️ IDS — Intrusion Detection System

> ### 🔴 **"IDS: Monitors traffic — watches for suspicious or malicious activity."**
> ### 🔴 **"Alerts ONLY: raises an alarm — it DOES NOT BLOCK on its own!"**

```
   👁️ IDS — THE SECURITY CAMERA! 🎥
   ══════════════════════════════════════════════════════════════

   👤 Nimal  →  🖥️ Server        📦 File download
        │                             │
        ▼                             ▼
   ══════════════════════════════════════════════════════
   🌐 ──────▶ 📋 MIRROR PORT ──────▶ 👁️ IDS sensor
                 (copy of traffic)        │
                   🔵 OUT-OF-BAND          │
                   (PASSIVE — බලනවා      │
                    පමණක්, block        ▼
                    කරන්නේ නැත!)  🚨 ALERT!
                                        │
                                        ▼
                                 👨‍💼 SOC analyst
                                 "🚨 Attack detected!
                                  මම investigate
                                  කරන්නම්!"

   🎥 Camera analogy: CCTV camera **record** කරනවා + **alert**!
      🚨 ඒත් camera එක **robber එකට ලාබ්ලේ නොකරනවා!**
      (prevent කරන්නේ නැත — alert පමණයි!) 😱
   ══════════════════════════════════════════════════════
```

| 🟢 ගුණ | විස්තරය (Source අනුව) | උදාහරණය |
|---|---|---|
| 👁️ **Monitors traffic** | Suspicious / malicious activity **බලනවා** | 🦠 worm propagation pattern detect! |
| 🚨 **Alerts only** | Alarm **නැගීමක්** පමණයි — 🚫 **block නොකරයි** | "🚨 Port scan detected from 203.0.113.45!" |
| 🔵 **Out-of-band** | සාමාන්‍යයෙන් traffic එකේ **copy එකක්** inspect කරනවා (passive) | 🪞 mirror port එකකින්! |
| 📝 **Logs evidence** | Investigation සහ accountability **සඳහා** support! | 🕐 Timestamp + evidence ඉතිරි කරනවා |

> 🎓 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"**Alerts only**: raises an alarm — it **does not block on its own**."*
> 🔵 *"**Out-of-band**: usually inspects a **copy** of the traffic (passive)."*
> 🔴 *"**Logs evidence**: supports investigation and accountability."*

> ### 🟢 **Out-of-Band (Passive) — ඇයි වැදගත්?**
> ```
>    ✅ IDS PASSIVE නිසා:
>    🟢 Traffic එකට **latency add කරන්නේ නැත!** 🚀 (හැම දෙයම ක්‍රියාත්මකයි!)
>    🟢 Attack එක **ඇත්තටම** complete වෙනකම් **බලන්න පුළුවන්!** 📋
>       (attacker ගේ සියලු ක්‍රියා record වෙනවා!)
>    🟢 ඒත් attack **block කරන්නේ නැත** → 😱 damage **දැනටමත්** වුණා!
> ```

> 🟢 **ඔබේ ජීවිතයේත් IDS (WIDS ලෙස!):**
> - 🏫 **Campus Wi-Fi** — "Nmap scan detected on the network!" 🚨
> - 🏢 **Enterprise** — SIEM + IDS (Snort / Suricata / Zeek / Microsoft Sentinel) — attacks **passive monitor**! 👁️
> - 💻 **Endpoint** — Windows Defender / antivirus (HIDS!) — file changes detect! 🛡️
> - 🏦 **Bank** — IDS එක හැම suspicious transaction එකකටම alert! 🏦

---

# Part 10: 🛡️ IPS — Intrusion Prevention System

> ### 🔴 **"IPS: Detects AND BLOCKS — stops malicious traffic in REAL TIME."**
> ### 🔴 **"INLINE: sits DIRECTLY in the traffic path!"**

```
   🛡️ IPS — THE BOUNCER! 🚪
   ══════════════════════════════════════════════════════════════

   😈 Attacker  →  🖥️ Server
        │              ▲
        │              │
        │              │ 🚫 TRAFFIC PASSES THROUGH IPS!
        ▼              │
   ══════════════════════════════════════════════════════
              │
              ▼
   ┌──────────────────────────────────────┐
   │  🛡️ IPS — INLINE IN THE PATH!        │
   │                                      │
   │  📦 Packet → 🔍 Detect → ⚡ Action!  │
   │                                      │
   │  ① 🗑️ Drop the packet               │
   │  ② 🔄 Reset the connection          │
   │  ③ 🔒 Quarantine the file/host      │
   │  ④ 🚨 Alert the SOC                  │
   └──────────────────────────────────────┘
              │
              ▼
   🖥️ Server — 😈 attack එක **කිසිදාත් නොපැමිණේ!** 🛡️

   🎯 Bouncer analogy: 🚪 Club එකේ bouncer!
      🛡️ IPS = ඒ bouncer එක — "👊 ඔයා ඇතුළට එන්න බැහැ!" 🚫
      👁️ IDS  = CCTV camera — record කරනවා පමණයි! 🎥
   ══════════════════════════════════════════════════════
```

| 🟢 ගුණ | විස්තරය (Source අනුව) | උදාහරණය |
|---|---|---|
| 🛑 **Detects and blocks** | Malicious traffic **real time** එකේම **stop** කරනවා! | 💣 Port scan **දැනම** block! |
| 🔵 **Inline** | Traffic path එකේ **කෙලින්ම** ඉන්නවා! | 🔥 Firewall එකට **පසුව**! |
| ⚡ **Automated response** | 📦 **drop packets**, 🔄 **reset connections**, 🔒 **quarantine** | 🦠 Malware file **quarantine** කරනවා! |

## 10.1 🔴 RISK — False Positives!

> ### 🔴 **"Risk: a FALSE POSITIVE can block LEGITIMATE traffic."**
> ### **"False positive එකක් legitimate traffic **block** කළොත් — ඒක **real problem** එකක්!"** 😱

```
   😱 FALSE POSITIVE PROBLEM
   ══════════════════════════════════════════════════════

   🛡️ IPS: "🚫 මේ packet එක malware නේ! BLOCK!"

   😰 MEANWHILE ඒක ඇත්තටම:
   ├── 💰 ඔබේ **banking transaction** 💸 🛑 BLOCKED!
   ├── 👨‍💼 Boss ගේ **urgent email** 🛑 BLOCKED!
   ├── 🎥 **Zoom meeting** cut off! 🛑
   └── 🏥 Hospital system? 🏥 **PATIENT DATA DELAY!** 😱

   🎯 ඒත් ඒකට වෙන දේ! මොකද IPS ට **false positive** එකක්
      **cost** එකක්! ⚖️
   ══════════════════════════════════════════════════════
```

## 10.2 🔴 IDS vs IPS — ඔබේ Lecture එකේ Comparison!

> ### 🔴 **"An IDS watches a COPY of traffic and ALERTS; an IPS sits IN-LINE and BLOCKS."**
> ### 🔴 **"IDS **detects and alerts**; IPS **detects and stops** — at the cost of sitting in the traffic path."**

```
   📊 IDS vs IPS — THE DIAGRAM
   ══════════════════════════════════════════════════════════════

   👁️ IDS (passive)
   ──────────────────
   📊  Traffic ──┬────────────────────────▶ (main path continues)
                 │
                 └──▶ 👁️ IDS sensor → 🚨 **Alert / log**
                      🔵 out-of-band; **cannot block** 🚫

   🛡️ IPS (inline)
   ──────────────────
   📊  Traffic ──▶ 🛡️ IPS ──▶ Forward / **DROP**
                      inline in the path; **blocks attacks** 🛑

   ══════════════════════════════════════════════════════
```

| | 👁️ **IDS** | 🛡️ **IPS** |
|---|---|---|
| **එක වාක්‍යයෙන්** | **"detects and alerts"** | **"detects and stops"** |
| **Traffic** | 📊 **passive** — copy බලනවා | 📊 **inline** — path එකේම! |
| **Placement** | 🔵 **out-of-band** | 🔵 **in the path** |
| **කරන දේ** | 🚨 **Alert / log** | ➡️ **Forward / DROP** |
| **Block?** | ❌ **බැහැ!** | ✅ **ඔව් — block කරනවා!** |
| **Latency** | 🟢 **නැත** (copy බලන නිසා) | 🔴 **ඇති** (path එකේම inspect!) |
| **False positive** | 🟢 **අනතුරුකමක් නැත** — ඒත් alert එක **false** වෙන්න පුළුවන් | 🔴 **අනතුරුකමක්!** — legitimate traffic block! |
| **ඇයි important?** | 🟢 **Latte hurt?** attacker ට **කියන්නේ නැත** — attack **ගැන දන්නේ නැත**! 😈 | 🟢 **Attack actually blocked!** damage **නැත!** 🛡️ |
| **Downside** | 😱 Attack **block නොකරයි** — damage! | 🔴 **Downtime risk** — false positive නම්! |

> 🎓 **ඔබේ Lecture එකේ exact sentence:**
> ### 🔴 **"IDS detects and alerts; IPS detects and stops — at the cost of sitting in the traffic path."**

---

# Part 11: 🔍 Detection Methods — 3ක්!

> ### 🟢 **"Signature-based — matches known patterns. Anomaly-based — flags unusual behaviour. Heuristic — rules plus learning."**

```
   🔍 IDS/IPS DETECTION METHODS
   ═══════════════════════════════════════════════════════════════════

   🔬 Signature-based          🧠 Anomaly-based         🤖 Heuristic
   "මේ pattern              "මේ normal එකට           "rules + learning"
    බලන්න!"                    වෙනස්!"
   ─────────────────          ─────────────────        ─────────────────
   📚 Known attacks          📊 Baseline build         📋 Rules + ML
   = fingerprint DB!         = "normal" define         = adaptive!
        │                          │                        │
        ▼                          ▼                        ▼
   ✅ Fast & accurate         ✅ NEW/zero-day!         ✅ Combines both
   ✅ Low false positives     ✅ Unknown attacks        ✅ Learns & adapts
   ❌ Zero-day miss! 🔴       ❌ High false positives   ❌ Complex!
   ❌ DB update ඕන!          ❌ Baseline "training"    ❌ Implementation hard
   ═══════════════════════════════════════════════════════════════════
```

## 11.1 🔬 Signature-based Detection

```
   🔬 SIGNATURE-BASED — "Fingerprint Matching!"
   ══════════════════════════════════════════════════════════

   📚 SIGNATURE DATABASE (Known attacks!)
   ┌────────────────────────────────────────────────────┐
   │ 🦠 MD5: d41d8cd98f00b204e9800998ecf8427e          │
   │ 💣 Pattern: "\x90\x90\x90\x90..." (shellcode)      │
   │ 🌊 Pattern: SYN floods, particular packet sizes    │
   │ 📡 Port scan: "multiple SYN to different ports"    │
   │ 🕷️ SQL injection: "' OR '1'='1"                   │
   └────────────────────────────────────────────────────┘
              │
              ▼
   📦 Incoming packet → 🔬 DB එකේ **match** බලනවා
        │
        ├── ✅ Match! → 🚨 ALERT! (signature known!)
        └── ❌ No match → 😱 **Zero-day? Missed!** 🔴
```

> ### 🔴 **Signature-based ගේ දුර්වලතාව — ඉතාමත් වැදගත්!**
> ```
>    😈 Attacker: "මම **signature එක වෙනස්** කරනවා!"
>       🦠 Malware එක 0x01 byte එකක් වෙනස්! → 🔬 Signature match නැත!
>       🚫 **MISSED!** 😱
>
>    😈 APT (Advanced Persistent Threat):
>       🔴 **Zero-day** 😱 → DB එකේ signature **නැත!**
>       🚫 **MISSED!**
>
>    ✅ SOLUTION: 🧠 **Anomaly-based** + 🤖 **Heuristic** detection!
> ```

## 11.2 🧠 Anomaly-based Detection

```
   🧠 ANOMALY-BASED — "The Different Detector!"
   ══════════════════════════════════════════════════════════

   📊 BASELINE BUILD (normal behavior!)
   ┌────────────────────────────────────────────────────┐
   │ 📅 Nimal: 9AM-5PM, Mon-Fri (office hours!)        │
   │ 🖥️ Server: 100 requests/sec (normal!)               │
   │ 📁 File transfer: \<10 MB/hour (normal!)             │
   │ 🌐 Login from: Sri Lanka (normal!)                  │
   └────────────────────────────────────────────────────┘
              │
              ▼
   📦 Incoming activity → 📊 **Normal එකට වෙනස්ද?**
        │
        ├── ✅ Similar to baseline → 🟢 Normal — pass!
        └── ❌ Different! → 🚨 **ALERT!**
              "😱 Nimal 3AM login! From Russia!"
              "😱 Server 50,000 requests/sec!"
              "😱 5 GB file → unknown IP!"
```

> ### 🟢 **Anomaly-Based ගේ හරිම Power!**
> - 🔴 **Zero-day detect කරයි!** 🎉 (Signature එකක් නැතුවත් **වෙනස්** කම detect!)
> - 🎯 **Insider threats!** 👨‍💼 Employee එකක් **රහසිගතව** data අදිනවා නම් — anomaly!
> - 🧠 **Unknown attacks!** 🕵️ "මේ මම දැකපු එකක් නොවේ — suspicious!"

> ### ❌ **Anomaly-Based ගේ Problems!**
> - 🔴 **High false positives** — "Nimal 3AM login" = holiday after-hours working! 😴 (real!)
> - 📊 **Baseline build** කරන්න **කල් යනවා!** (weeks/months!)
> - 📈 **Baseline එක වෙනස් වෙනවා** — normal behavior **අලුතින්** model කරන්න ඕන!
> - 🔴 **Attacker ට slow-and-low යන්න පුළුවන්** — baseline එකට **ඉතා සෙමින්** blend! 😈

## 11.3 🤖 Heuristic Detection

> ### 🟢 **"Heuristic — rules plus learning."**

```
   🤖 HEURISTIC — "Hybrid Intelligence!"
   ══════════════════════════════════════════════════════════

   ┌─────────────────────────────────────────────┐
   │  📋 Rules (signature-like, but flexible!)   │
   │     "මේක **සමාන** ප්‍රහාරයක්!" 😊           │
   │                 +                            │
   │  🧠 Learning (ML / AI!)                     │
   │     "මම **අලුතින්** ඉගෙන ගන්නවා!" 🤖        │
   └─────────────────────────────────────────────┘
              │
              ▼
   ✅ Unknown threats (signature නැතුවත්!)
   ✅ නිවරදිව:
      ├── 📧 Spam filters! (Bayesian!)
      ├── 🦠 Antivirus heuristics! (file behavior!)
      └── 🕵️ Sandboxing! (behavior check!)
```

| 🟢 ගුණ | ❌ අඩුකම |
|---|---|
| 🤝 **Signature + Anomaly දෙකේම හොඳ** | 🔴 **Complex implementation** |
| 🆕 **Unknown attacks** detect! | 🟡 **False positives** තියෙනවා (anomaly වගේ) |
| 📈 **Learn & adapt** කරනවා | 🐌 **Slow** — training time ඕන |

## 11.4 📊 Detection Methods — Comparison

| Method | 🔴 Zero-day? | 🟢 False positives | 💾 DB update | 🧠 Learning | Example |
|---|---|---|---|---|---|
| 🔬 **Signature** | ❌ **Missed!** | ✅ අඩු | 🔴 ඕන | ❌ | 🦠 Antivirus, Snort |
| 🧠 **Anomaly** | ✅ **Detect!** | 🔴 **ඉහළ!** | ✅ ඕන නැත | ✅ Baseline | 👤 UEBA, ML-based |
| 🤖 **Heuristic** | ✅ **Detect!** | 🟡 මධ්‍යම | 🟡 ටික්කක් | ✅ Rules + ML | 📧 Spam filter, sandbox |

> 🟢 **Best Practice:** 🎯 **තුනම එකට!** = **Hybrid detection** — signature (fast) + anomaly (new) + heuristic (smart)! 🌟

> 🟢 **ඔබේ ජීවිතයේත්:**
> - 🦠 **Antivirus** — signature + heuristic! (Windows Defender!)
> - 📧 **Spam filter** — heuristic (Bayesian ML!) — "spam කියලා පෙනෙනවා"!
> - 🏦 **Bank fraud detection** — anomaly! ("₹500,000 transaction — normal නොවේ!") 🏦
> - 🎓 **University Wi-Fi** — anomaly! ("student login 3AM from China!") 🚨

---

# Part 12: 🖥️ NIDS vs HIDS — Where IDS Watches!

> ### 🔴 **"NIDS: a NETWORK sensor watching traffic on a segment. HIDS: runs on a HOST, watching its logs, files, and processes."**

```
   🖥️ NIDS vs HIDS — THE BATTLE!
   ═══════════════════════════════════════════════════════════════════

   🌐 NIDS (Network IDS)              💻 HIDS (Host IDS)
   ─────────────────────               ─────────────────────
   👁️ Network sensor                 👁️ Host agent
   📡 WATCH: Traffic on segment      📡 WATCH: Logs, files, processes
   🎯 SEES: Attacks crossing wire     🎯 SEES: Local changes
   🌍 SCOPE: Many hosts!              🌍 SCOPE: One host!
   ═══════════════════════════════════════════════════════════════════

   📊 ARCHITECTURE:
   ┌──────────────────────────────────────────────────────┐
   │  🏢 NETWORK                                           │
   │                                                       │
   │   🖥️ Host A        🖥️ Host B          🖥️ Host C       │
   │   ┌─────┐          ┌─────┐          ┌─────┐          │
   │   │💻HIDS│ ←─────── │💻HIDS│ ←─────── │💻HIDS│        │
   │   └──▲──┘           └──▲──┘           └──▲──┘          │
   │      │ host agent        │                │             │
   │      └────────┬──────────┴────────────────┘             │
   │               │                                          │
   │          🌐 Network Switch                              │
   │               │                                          │
   │           ┌───▼────┐                                     │
   │           │👁️ NIDS │ ← listening on the segment!        │
   │           └────────┘                                     │
   │                                                          │
   │   💡 NIDS කරනවා: "🕷️ SQL injection! port 80!"        │
   │   💡 HIDS කරනවා: "🦠 host පිළිබඳ file ලියනවා!"        │
   └──────────────────────────────────────────────────────┘
```

## 12.1 🌐 NIDS — Network Intrusion Detection System

> ### 🔴 **"NIDS sees: attacks crossing the WIRE, across MANY hosts."**

```
   🌐 NIDS — One sensor, MANY hosts!
   ══════════════════════════════════════════════════════════

   🖥️ Host1  🖥️ Host2  🖥️ Host3  🖥️ Host4 ... 100 hosts!
        │        │        │        │
        └────────┴────────┴────────┘
                    │
              🌐 Network Switch
                    │
              ┌─────▼─────┐
              │ 👁️ NIDS   │ ← ONE sensor!
              └─────┬─────┘
                    │
                    ▼
              🚨 ALERT!
              "🚨 Attack from 203.0.113.45!
               targeting web server port 443!"

   ✅ 🟢 GLOBAL view — කවුරුත් attack කරනවාද?
   ✅ 🟢 One sensor → Many hosts (cost-effective!)
   ✅ 🟢 Network-level attacks (DoS, scans, worms!) detect!
   ❌ 🔴 Encrypted traffic (HTTPS) පේන්නේ නැත! (Week 3 crypto!)
   ❌ 🔴 Switched network වලදී — traffic **copy එකක්** ඕන (SPAN/mirror!)! ⚠️
   ❌ 🔴 Host-level attacks (file tampering) **නොපෙනේ!**
```

## 12.2 💻 HIDS — Host Intrusion Detection System

> ### 🔴 **"HIDS sees: LOCAL changes — file tampering and privilege misuse."**

```
   💻 HIDS — One agent per host!
   ══════════════════════════════════════════════════════════

   🖥️ HOST
   ┌────────────────────────────────────────────────────┐
   │  📄 /etc/passwd        ← 🦠 changed? 🚨 ALERT!      │
   │  📝 System logs        ← 😈 privilege use? 🚨        │
   │  ⚙️ Processes          ← 🦠 crypto-miner? 🚨         │
   │  📁 Files              ← 🔄 integrity changed? 🚨    │
   │  🔑 Registry (Windows) ← 💀 persistence? 🚨          │
   │                                                     │
   │  ┌──────────────┐                                   │
   │  │ 💻 HIDS Agent │ ← local monitor!                 │
   │  └───────┬──────┘                                   │
   │          │                                           │
   │          ▼                                           │
   │   🚨 "File /etc/passwd modified at 03:42!"          │
   │   🚨 "New admin account created!"                    │
   │   🚨 "sshd restart! by unknown user!"                │
   └────────────────────────────────────────────────────┘

   ✅ 🟢 **Local changes** detect — file tampering! 🎯
   ✅ 🟢 **Privilege misuse** detect! 👑
   ✅ 🟢 **Encrypted traffic ද? කමක් නැත!** (host ඇතුළේ බලන්නේ!) ✅
   ❌ 🔴 One agent **per host** — 1000 hosts = 1000 agents! (cost!) 💰
   ❌ 🔴 Network-level attacks **නොපෙනේ!** (other hosts 😈!)
   ❌ 🔴 Attacker HIDS එක **disable** කරන්න පුළුවන්! ⚠️ (kernel rootkit!)
```

## 12.3 📊 NIDS vs HIDS — Comparison

| | 🌐 **NIDS** | 💻 **HIDS** |
|---|---|---|
| **Watch කරන්නේ** | 🖥️ Traffic on segment | 💻 Host logs, files, processes |
| **Sees** | 🌐 Attacks crossing the **wire** | 🏠 **Local** changes |
| **Scope** | 🌍 **Many hosts** | ① **One host** |
| **Detects** | 🌊 Network attacks (DoS, scans) | 🔄 **File tampering**, privilege misuse |
| **Encrypted traffic** | 🔴 **නොපෙනේ!** | 🟢 **Interesting** — host නිසා හොඳින් දනී! |
| **Cost** | 💰 **One sensor** for many hosts | 💰💰💰 **Agent per host!** |
| **Disable?** | 🟢 Passive (mirror port) | 🔴 Host එකේ agent — disable කරන්න පුළුවන්! |
| **Downside** | 🔴 Switched net = SPAN ඕන! | 🔴 Scaling! |
| **Example tools** | 🕷️ Snort, Suricata, Zeek | 🛡️ OSSEC, Wazuh, Tripwire, Defender |

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"**NIDS**: a network sensor watching traffic on a segment."*
> 🔴 *"**HIDS**: runs on a host, watching its **logs, files, and processes**."*
> 🔵 *"**NIDS sees**: attacks crossing the wire, **across many hosts**."*
> 🔵 *"**HIDS sees**: local changes — **file tampering and privilege misuse**."*

> 🟢 **ඇයි ඔබට 100% නම් NIDS විතරක් ඕන නැත?**
> ```
>    😈 Attacker: HTTPS (443) එකෙන් **attack** කරනවා!
>       🛡️ NIDS: "443 encrypted — මට බලන්න බැහැ!" 😱
>       💻 HIDS: "🖥️ host එකේ **shell** එකක් spawn වුණා!" 🚨
>       👉 **ඒ නිසා දෙකම ඕන!** 🎯
> ```

---

# Part 13: 🎯 Accuracy — False Positives & Negatives

> ### 🔴 **"False positive: a BENIGN event flagged as an attack — causes ALERT FATIGUE."**
> ### 🔴 **"False negative: a REAL attack MISSED — the most DANGEROUS outcome!"**

```
   🎯 ACCURACY — THE TWO BAD OUTCOMES
   ═══════════════════════════════════════════════════════════════════

                    🔬 IDS/IPS DECISION
                    ┌─────────┬──────────┐
                    │  ALERT  │   PASS   │
   ┌────────────────┼─────────┼──────────┤
   │ 😈 IS ATTACK?  │         │          │
   ├────────────────┼─────────┼──────────┤
   │ ✅ REAL ATTACK  │ ✅ TP   │ ❌ FN ①  │
   │                 │ (True   │ FALSE    │
   │                 │ Positive)│ NEGATIVE│
   ├────────────────┼─────────┼──────────┤
   │ 🕊️ NOT ATTACK  │ ❌ FP ② │ ✅ TN    │
   │ (benign)       │ FALSE   │ (True    │
   │                 │ POSITIVE│ Negative)│
   └────────────────┴─────────┴──────────┘

   ① ❌ FALSE NEGATIVE (FN) — 😱 MOST DANGEROUS!
   ══════════════════════════════════════════════════════
   😈 REAL ATTACK missed! 😱
   💀 Attack succeeded! Data stolen! System compromised!
   🔴🔴🔴 "the most dangerous outcome" — ඔබට කියන්නේ නැත කියලා! 😰
   📉 මොකද ඔබට alert එකක් නැතෙන් **ඔබටම කියන්න බැහැ** ඒක miss වුණාද! 💀

   ② ❌ FALSE POSITIVE (FP) — 😫 ANNOYING!
   ══════════════════════════════════════════════════════
   🕊️ BENIGN event flagged as attack! 😤
   👨‍💼 "🚨 False alarm! Attack නෙමෙයි!"
   🔴 **ALERT FATIGUE** — 😫 "අයියෝ, ආයෙත් false alarm!"
   📉 Analyst එක ඉවත්කරනවා — **real attacks ද මේකින් miss!**
   ═══════════════════════════════════════════════════════════════════
```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"**False positive**: a benign event flagged as an attack — causes **alert fatigue**."*
> 🔴 *"**False negative**: a real attack missed — **the most dangerous outcome**."*
> 🔵 *"**Tuning**: adjust sensitivity to reduce both over time."*
> 🔴 *"**Signature vs. anomaly**: signatures **miss new attacks**; anomaly **over-alerts**."*

## 13.1 🔧 Tuning — Sensitivity Balance

```
   🎛️ TUNING — Finding the Sweet Spot!
   ══════════════════════════════════════════════════════════

   ◄──── HIGH SENSITIVITY ────►◄──── LOW SENSITIVITY ────►
   │                              │                          │
   │ 😱😱😱 ALERT EVERYTHING!      │ 🕊️🕊️🕊️ ALERT ALMOST     │
   │                              │    NOTHING!               │
   │ False POSITIVES ↑↑↑         │ False NEGATIVES ↑↑       │
   │ 😫 Alert fatigue!            │ 💀 Miss real attacks!     │
   │ 📢 Noise!                    │ 🔇 Under-reporting!       │
   │                              │                          │
   │              🎯 SWEET SPOT!                          │
   │         (Balanced sensitivity)                         │
   ▼                              ▼
   High sensitivity              Low sensitivity
   = "මොකක්වත් මිස නොපුරා!"        = "ඔබට අනිත් evidence ඕන!"
   (Cast a wide net)             (Only alert on strong evidence)

   🛠️ TUNING methods:
   ────────────────────────────────────────────────
   📋 Whitelist (allow-list) — "මේ known-good ඒවා alert නොකරන්න"
   📊 Baseline adjust — "මේ behavior normal"
   🔇 Alert suppression — "මේ noise නවත්වන්න"
   📈 Analyze & refine — "මේ real patterns ටම focus!"
   ══════════════════════════════════════════════════════════
```

> 🟣 **ප්‍රසිද්ධ උදාහරණ:**
> - 👨‍💻 **Nimal** දිනපත් 10PM ට කොඩ් ලියනවා (overtime)
>    - 😱 FP 1: "😱 Abnormal login time!" → **Benign!** FP
>    - 🧠 Tune: whitelist "Nimal, 10PM-12AM" → FP අඩු!
> - 🎮 **Gaming traffic** port 27015 නිසා alerts ගොඩක්! 😫
>    - 🧠 Tune: threshold up / alert suppress!
> - 🔬 **Research lab** (UOM) එකේ port scans සාමාන්‍යයි! 🧪
>    - 🧠 Tune: **whitelist research subnet!** 🎯
> - 🦠 **WannaCry campaign** — 2017! 🚨
>    - ✅ FN බිහිනවාම: exploit detection දුර්වල → millions බැණ! 💀
>    - ✅ Lesson: **signatures update** + **patching** critical! 🔐

## 13.2 🧪 Tuning Best Practices

| ✅ Practice | 🔧 How |
|---|---|
| 🎯 **Whitelist known-good** | 📋 "මේ IP, app, admin ට alert එපා" |
| 📊 **Baseline build** | 📈 Normal behavior **ඉගෙන** ගන්න කල් යනවා |
| 🔇 **Suppress known noise** | 🚫 Scanner port 443 දක්කම නැතෙන්න suppress |
| 📈 **Analyze & refine** | 📊 Weekly FP review — "ඇයි මේක FP?" |
| 🔄 **Update signatures** | 🔄 නව attacks → signature DB එකට! |
| 👨‍💼 **Alert prioritization** | 🚨 Critical vs. Info — "🚨 Critical ට **කෙලින්ම** respond!" |

## 13.3 🔥 IPS vs IDS — Accuracy (FP Risk)

```
   🛡️ IPS + FP = 👻 GHOST SERVICE (Real Consequence!)
   ══════════════════════════════════════════════════════════

   🛡️ IPS: "🚫 Block!" (legitimate user!)
              │
              ├── 👨‍💼 Boss: "මට urgent email!" 🛑 BLOCKED!
              ├── 💰 Payment gateway: 💸 BLOCKED!
              ├── 🏥 Hospital: 🏥 BLOCKED! PATIENTS! 😱
              └── 👤 Customer: "😡 service down!"

   🎯 IPS ට බරක්! ⏰
   ══════════════════════════════════════════════════════════

   👁️ IDS + FP = 📢 ANNOYING ALERT
   ══════════════════════════════════════════════════════════
   👁️ IDS: "🚨 Alert!" (false!)
              │
              └── 👨‍💼 Analyst: "😤 False alarm, ignore!" (10 minutes lost)
   🎯 ගැටලුව අඩුයි — ඒත් ගොඩක් alerts ආවොත් **miss**! 😴
   ══════════════════════════════════════════════════════════
```

---

# Part 14: 🔥 vs 👁️ vs 🛡️ — Final Comparison

> ### 🟢 **"Firewall vs IDS vs IPS" — ඔබේ Lecture එකේ exact table!**

```
   🔥👁️🛡️ THE BIG THREE
   ═══════════════════════════════════════════════════════════════════

   🌍 Internet
       │
       ▼
   ┌─────────┐   Traffic  ┌──────────┐   Alert     ┌──────────┐
   │ 🔥      │──────────▶│ 👁️      │──────────▶│ 👨‍💼      │
   │ Firewall │  (cont.)  │  IDS     │  (alert)  │  SOC     │
   │ Allow/   │           │ passive  │           │ analyst  │
   │ Block    │           │ out-of-  │           │          │
   │ (perim.) │           │ band     │           │ responds │
   └────┬────┘           │ Cannot   │           └──────────┘
        │                │ block!   │
        ▼                └──────────┘
   ┌─────────┐  Traffic  ┌──────────┐  Blocks
   │ 🛡️ IPS  │◀───────────│ 🛡️       │
   │ Detects │ (inline)  │  IPS     │
   │ & blocks│           │ Detects  │
   └─────────┘           │ & blocks │
                         │ Can drop │
                         │ packets  │
                         └──────────┘
                         │  🖥️ Server / 🏢 Internal
   ═══════════════════════════════════════════════════════════════════
```

| 🔍 Criteria | 🔥 **Firewall** | 👁️ **IDS** | 🛡️ **IPS** |
|---|---|---|---|
| **එක වාක්‍යයෙන්** | **"controls traffic by rules"** | **"monitors & detects"** | **"detects & prevents"** |
| **Action** | ✅ **Allows or blocks** | 🚨 **Alerts only (passive)** | 🛑 **Blocks in real time** |
| **Placement** | 🏰 **At the perimeter** | 🔵 **Out-of-band copy** | 🔵 **Inline in the path** |
| **Purpose** | 📋 **Enforces policy** | 👁️ **Detection** | 🛡️ **Prevention** |
| **Block?** | ✅ **ඔව්!** (rules අනුව) | ❌ **බැහැ!** | ✅ **ඔව්!** (real time!) |
| **What it watches** | 📊 Traffic (headers/state/content) | 📊 **Copy** of traffic | 📊 **Actual** traffic |
| **Latency** | 🟢 Low (stateful) | 🟢 **නැත!** (passive) | 🔴 **ඇති!** (inline) |
| **False positive impact** | 🟢 Traffic blocked (expected) | 🟡 Annoying alert | 🔴 **Service disruption!** |
| **Traffic missed?** | 🔴 Allowed attacks pass | 🔴 **Not blocked** (but ✅ seen) | ✅ **Blocks!** |
| **Evidence** | 📝 Logs | 📝 **✅ Rich evidence!** | 📝 Logs |
| **Analyst ඕනද?** | 🟢 No (automated) | ✅ **Yes!** (triage) | 🟡 කුඩක් (for serious) |

> 🟢 **ඔබේ Lecture එකේ exact bullets:**
> ```
>    🔥 Firewall                    👁️ IDS                    🛡️ IPS
>    • Controls traffic by rules    • Monitors & detects       • Detects & prevents
>    • Allows or blocks             • Alerts only (passive)    • Blocks in real time
>    • At the perimeter             • Out-of-band copy         • Inline in the path
>    • Enforces policy              • Does not block           • Can drop packets
> ```

> 🎓 **ඒ 4-ම bullet එකක් අපිටම කියන්න පුළුවන් exam එකට! 🎯**

> ### 🟣 **ඒකම කතාව — 3ටම උදාහරණයක්!**
> ```
>    😈 Attacker  →  🔥 Firewall  →  👁️ IDS/🛡️ IPS  →  🖥️ Server
>
>    ① 🔥 Firewall: "Port 23? 🛑 DENY!"     → 🔥 **බාධනය!** Block!
>    ② 👁️ IDS: "🚨 Suspicious port scan!"  → 🚨 **ඇඟවීම!** (block නොකර)
>    ③ 🛡️ IPS: "💣 Attack! 🗑️ DROP!"       → 🛑 **නවත්වීම!**
>
>    💡 තුනම එකටම ඕන — 🛡️ **Defence in Depth!**
> ```

---

# Part 15: 🛡️ Defence in Depth

> ### 🔴 **"No SINGLE device is enough — LAYER them for defence in depth."**
> ### 🔵 **"Each layer catches what the PREVIOUS one MISSES — perimeter, network, and host."**

```
   🛡️ DEFENCE IN DEPTH — Layers!
   ═══════════════════════════════════════════════════════════════════

   🌍 INTERNET
       │
       ▼
   ╔═════════════════════════════════════════════════════════════════╗
   ║  LAYER 1: 🏰 PERIMETER  (Network edge)                      ║
   ║  ─────────────────────────────────────────                  ║
   ║  🔥 Firewall (perimeter!)     ← blocks basic attacks         ║
   ║  🏗️ DMZ (segmentation)       ← isolates public servers      ║
   ║  🛡️ IPS (inline!)            ← blocks real-time attacks     ║
   ║  👁️ IDS (monitor!)           ← alerts to SOC                ║
   ║  ✨ Host firewall (host!)     ← per-machine filter           ║
   ║  🛡️ Network segmentation (VLANs!) ← limits spread            ║
   ║  🔒 VPN (encrypted!)         ← remote access secure         ║
   ║                                                               ║
   ║  🎯 Catches: 🌍 Internet-based attacks, port scans, malware   ║
   ╚══════════════════════════════════════════════╤════════════════╝
                                                   │ 😈 Attack #1 ගිණවා!
                                                   ▼
   ╔═════════════════════════════════════════════════════════════════╗
   ║  LAYER 2: 🌐 NETWORK  (Internal segments)                    ║
   ║  ─────────────────────────────────────────                    ║
   ║  🧠 NGFW (internal firewall)   ← app-aware filtering         ║
   ║  🛡️ NIDS                     ← traffic monitoring            ║
   ║  🔒 Network ACLs              ← who talks to what             ║
   ║  🏗️ VLANs (segmentation!)     ← broadcast isolation          ║
   ║  💻 NAC (Network Access Ctrl) ← device compliance            ║
   ║                                                               ║
   ║  🎯 Catches: 🕷️ Lateral movement, internal scans             ║
   ╚══════════════════════════════════════════════╤════════════════╝
                                                   │ 😈 Attack #2 ගිණවා!
                                                   ▼
   ╔═════════════════════════════════════════════════════════════════╗
   ║  LAYER 3: 🖥️ HOST  (Endpoint)                                ║
   ║  ─────────────────────────────────────────                    ║
   ║  🛡️ Endpoint AV / EDR         ← malware, ransomware          ║
   ║  👁️ HIDS                      ← file tampering               ║
   ║  🔐 Disk encryption (BitLocker!) ← data safe at rest          ║
   ║  🔒 EDR (EDR)                 ← advanced detection           ║
   ║  👤 Patch management          ← vulns fixed!                  ║
   ║                                                               ║
   ║  🎯 Catches: 🦠 Ransomware, file tampering, zero-days         ║
   ╚══════════════════════════════════════════════╤════════════════╝
                                                   │ 😈 Attack #3 ගිණවා!
                                                   ▼
   ╔═════════════════════════════════════════════════════════════════╗
   ║  LAYER 4: 📊 DATA  (Information)                             ║
   ║  ─────────────────────────────────────────                    ║
   ║  🔐 Cryptography (Week 3!)   ← even if stolen, unreadable!    ║
   ║  🚪 Access control (Week 4!) ← only authorized access!       ║
   ║  💾 Backup & recovery          ← ransomware ට backup!         ║
   ║  🏢 Physical security (Wk 2!) ← server room locked!          ║
   ║                                                               ║
   ║  🎯 Catches: 🔓 Data exfiltration, theft!                     ║
   ╚═════════════════════════════════════════════╤═════════════════╝
                                                 ▼
                              🎯🛡️🛡️🛡️ **PROTECTED ASSETS!** 🛡️🛡️🛡️

   ═══════════════════════════════════════════════════════════════════
   🔴 "Each layer catches what the previous one MISSES!"
   ═══════════════════════════════════════════════════════════════════
```

> 🎯 **ඔබේ Lecture එකේ exact diagram:**
> ### 🔴 **"Internet → Firewall → IPS → IDS & segmentation → PROTECTED ASSETS"**

| Layer | 🔥 Controls | 🎯 ඒක කරන දේ |
|---|---|---|
| 🏰 **Perimeter** | 🔥 Firewall, 🏗️ DMZ, 🛡️ IPS, 👁️ IDS | 🌍 Internet attacks block! |
| 🌐 **Network** | 🧠 NGFW, 👁️ NIDS, 🔒 ACLs, 🏗️ VLANs | 🕷️ Internal movement limit! |
| 💻 **Host** | 🛡️ AV/EDR, 👁️ HIDS, 🔐 Encryption | 🦠 Malware detect/block! |
| 📊 **Data** | 🔐 Crypto, 🚪 Access control, 💾 Backup | 💀 Data protect! |

> 🟣 **ඇයි layers ඕන? — Attackers MULTI-LAYER කරනවා!**
> ```
>    😈 Attacker: 🔥 Firewall bypass කරන්න tried!
>       🔥 Firewall:  👁️ IDS:   🛡️ IPS:
>       ❌ Blocked    📝 Logged  🛑 Stopped
>                        │
>                        ▼
>    😈 Attacker: 🛡️ IPS bypass!
>       🛡️ IPS:      👁️ IDS:   💻 Host AV:
>       ❌ Blocked    📝 Logged  🛑 Stopped
>                                      │
>                                      ▼
>    😈 Attacker: 💻 Host AV bypass! (kernel rootkit)
>       💻 AV:       📊 NIDS:   🔐 Crypto:
>       ❌ Stopped   📝 Logged  🛡️ Data unreadable!
>                                          │
>                                          ▼
>    😈 Attacker: 🔐 Crypto bypass... 
>       ... 🛡️ **defence in depth** නිසා එවකටත් stop! 🎉
> ═══════════════════════════════════════════════════════════════════
>    🎯 "No single device suffices!" — ඒක තමයි **defence in depth**!
> ```

---

# Part 16: ✅ Best Practices

> ### 🟢 **5 ක practices — ඔබේ Lecture එකේ exact list!**

```
   ✅ BEST PRACTICES — 5ක්!
   ═══════════════════════════════════════════════════════════════════

   ① 🛑 Default-deny
   ② 🔒 Least exposure
   ③ 🛡️ Layer controls
   ④ 🔄 Keep updated
   ⑤ 📊 Monitor & review
   ═══════════════════════════════════════════════════════════════════
```

## 16.1 ① 🛑 Default-Deny

> ### 🔴 **"Default-deny: block EVERYTHING, then allow only what is NEEDED."**

```
   🛑 DEFAULT-DENY
   ══════════════════════════════════════════════════════════

   ❌ WRONG: "Allow all, then block bad"
   ────────────────────────────────────────
   🔥 Firewall: ✅ ALLOW ALL
                ❌ DENY (few bad ports)
   😈 PROBLEM: 2 million ports එකේ 1 blocked කළත්
               1,999,999 open! 😱 **Most are DANGEROUS!**

   ✅ RIGHT: "Deny all, then allow what we need"
   ────────────────────────────────────────
   🔥 Firewall: ❌ DENY ALL (default!)
                ✅ ALLOW (web 443, SSH 22, DB 3306)
   🟢 SECURE: Only what's NEEDED is open! ✅

   🎓 "Deny by default, permit by exception!" — security maxim! 💎
   ══════════════════════════════════════════════════════════
```

> 🟣 **ප්‍රසිද්ධ උදාහරණ:**
> - 🏠 **ඔබේ ගෙදර** — Router admin panel **WAN එකෙන් disable!** 🔒
> - 🖥️ **Linux** — `ufw default deny incoming` ✅
> - ☁️ **AWS Security Group** — default **deny all ingress**!
> - 📱 **Corporate WiFi** — guest network එක **internet only** (no internal access!)

## 16.2 ② 🔒 Least Exposure

> ### 🔴 **"Least exposure: open the FEWEST ports and services."**

```
   🔒 LEAST EXPOSURE — "අවශ්‍යත්මය පමණක්!"
   ══════════════════════════════════════════════════════════

   😱 BAD — "Open everything just in case!"
   ────────────────────────────────────────
   🖥️ Server: ports 1-65535 ALL open! 😰
   🦠 Malware, 😈 attackers, 🔍 scanners — ALL WELCOME!

   ✅ GOOD — "Open only what's needed!"
   ────────────────────────────────────────
   🖥️ Web Server:    port 443 ONLY        ✅ (web)
   🖥️ Mail Server:   ports 25, 587 ONLY  ✅ (email)
   🖥️ DB Server:     port 3306 — INTERNAL ONLY! ✅
   🖥️ SSH Admin:     port 22 — ADMIN LAN ONLY! ✅

   🟢 Principle: "If you don't need it, close it!" 🔒
   ══════════════════════════════════════════════════════════
```

> 🟣 **ප්‍රසිබල දැක්මපු attack! 🦠**
> ```
>    🦠 **WannaCry (2017)** 💀 — SMB port 445 open, **NOT patched!**
>       🌍 → 🔥 Firewall: port 445 **OPEN** (internal!) ⚠️
>       🦠 → 💀 **200,000+ computers** ලෝකය පුරාම compromised!
>       😱 Lessons: ① PATCH! ② Internal ports **close**! ③ **Segment**!
> ═══════════════════════════════════════════════════════════════════
> ```

> 🧪 **ඔබට ඇයි මේක ඕන? (ඔබේ laptop!)**
> ```
>    🖥️ ඔබේ laptop එකේ **Windows කලින් open පිටඔන්නක්** check කරන්න!
>    ⚠️ ඒවා internet එකට expose වෙනවා — 😈 attackers ට free entry!
>    ✅ **Unneeded services disable** + **patch updates**!
> ═══════════════════════════════════════════════════════════════════
> ```

## 16.3 ③ 🛡️ Layer Controls

> ### 🔴 **"Layer controls: COMBINE firewall, IPS, IDS, and segmentation."**

```
   🛡️ LAYER CONTROLS — Part 15 එකේ defence in depth!
   ══════════════════════════════════════════════════════════
   🔥 Firewall  + 🛡️ IPS  + 👁️ IDS  + 🏗️ Segmentation
   ══════════════════════════════════════════════════════════
   🎯 "No single device is enough!"
   ══════════════════════════════════════════════════════════
```

## 16.4 ④ 🔄 Keep Updated

> ### 🔴 **"Keep updated: REFRESH signatures and rule sets REGULARLY."**

```
   🔄 KEEP UPDATED — Old = Vulnerable!
   ══════════════════════════════════════════════════════════

   🦠 Antivirus:        අලුත් virus signatures update නැත්නම් 😱
   🛡️ IPS signatures:   නව attacks detect කරන්න බැරියි!
   📋 Firewall rules:    business changes අනුව update ඕන!
   🌐 Threat intel:     live feeds — auto update!
   💻 OS/Apps:          patches! (WannaCry avoid කරනවා!)

   📅 Schedule:
   ────────────────────────────────────────
   🛡️ Signatures:  DAILY auto-update (automated!)
   🌐 Threat feeds: REAL-TIME (cloud)
   💻 OS patches:   MONTHLY (Patch Tuesday!)
   📋 Rule review:  QUARTERLY (audit!)
   ══════════════════════════════════════════════════════════
```

> 🔴 **"A firewall with OUTDATED signatures is like a LOCK WITH THE OLD KEY!"** 🔑
> 🦠 **WannaCry ආපු reason** — Microsoft patch දුන්නා March 2017, ඒත් **organizations ඒක apply කළේ නැත!** 😱💀

## 16.5 ⑤ 📊 Monitor & Review

> ### 🔴 **"Monitor & review: TUNE alerts and AUDIT the rules OFTEN."**

```
   📊 MONITOR & REVIEW
   ══════════════════════════════════════════════════════════

   📝 Logging:  සියලුම traffic log! (incident investigation!)
   📈 Analysis: patterns identify! "ඔබේ attackers කොහොමද කරන්නේ?"
   🎛️ Tuning:   FP reduce! (less alert fatigue)
   📋 Auditing: rules clean up! (old rules remove!)
   👀 Review:   "මේ rule එක තවමත් ඕනද?" 🤔

   🔄 Regular tasks:
   ────────────────────────────────────────
   📋 Monthly:  rules audit! (unused rules remove)
   📊 Weekly:   FP/FN analysis!
   👨‍💼 Quarterly: full security review!
   ══════════════════════════════════════════════════════════
```

> 🟣 **ඔබේ Lecture එකේ 5 practices — කෙටියෙන්:**
> ```
>    ① 🛑 Default-deny      — block all, allow needed
>    ② 🔒 Least exposure    — fewest ports/services
>    ③ 🛡️ Layer controls    — firewall + IPS + IDS + segmentation
>    ④ 🔄 Keep updated      — refresh signatures & rules
>    ⑤ 📊 Monitor & review  — tune alerts, audit rules
> ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 17: 🎯 Key Takeaways

> ### 🔴 **4 Key Takeaways — ඔබේ Lecture එකේ closing!**

```
   🎯 KEY TAKEAWAYS — Week 5!
   ═══════════════════════════════════════════════════════════════════

   ① 🔥 "Firewalls ENFORCE a traffic policy between networks!"
   ② 📦 "TYPES: from simple PACKET FILTERS to NGFWs!"
   ③ 👁️🛡️ "IDS vs IPS: IDS ALERTS (passive); IPS BLOCKS (inline)!"
   ④ 🛡️ "DEFENCE IN DEPTH: combine controls — NO SINGLE DEVICE!"

   ═══════════════════════════════════════════════════════════════════
```

| # | 🔴 Takeaway | 🔑 එක වාක්‍යයෙන් (easy to remember) |
|---|---|---|
| ① | 🔥 **Firewalls enforce a traffic policy** | **"ජාල අතර traffic policy enforce කරනවා!"** |
| ② | 📦 **Types** — simple → advanced | **"Packet filter → Stateful → Proxy → NGFW"** |
| ③ | 👁️🛡️ **IDS vs IPS** | **"IDS බලනවා+alert කරනවා / IPS path එකේම block කරනවා"** |
| ④ | 🛡️ **Defence in depth** | **"එක device එකකින් මොකක්ත් නැත — layers!"** |

---

# Part 18: 📊 සම්පූර්ණ සාරාංශය — Week 5 Chart

```
   📊 WEEK 5 MASTER SUMMARY
   ═══════════════════════════════════════════════════════════════════

   🔥 FIREWALLS (Part 2-8)
   ├── 🧱 Barrier, 🚰 Choke point, 📋 Policy, 🛑 Default-deny
   ├── 📋 First match wins, top-down!
   ├── 📦 Packet Filter (headers, stateless, spoofable)
   ├── 🧠 Stateful (state table, context-aware)
   ├── 🔍 Proxy (middleman, Layer 7, deep inspection)
   ├── 🌟 NGFW (app+user aware, built-in IPS, threat intel)
   └── 🏗️ DMZ (Internet → FW#1 → DMZ → FW#2 → Internal)

   👁️🛡️ IDS/IPS (Part 9-13)
   ├── 👁️ IDS = passive, out-of-band, ALERTS only
   ├── 🛡️ IPS = inline, in path, BLOCKS real time
   ├── 🔬 Signature | 🧠 Anomaly | 🤖 Heuristic
   ├── 🌐 NIDS (many hosts) | 💻 HIDS (one host, local)
   └── ❌ FP (annoying) | ❌ FN (most dangerous!)

   🛡️ DEFENCE IN DEPTH (Part 15-16)
   ├── 🏰 Perimeter → 🌐 Network → 💻 Host → 📊 Data
   └── ① Default-deny ② Least exposure ③ Layer ④ Update ⑤ Review
   ═══════════════════════════════════════════════════════════════════
```

## 18.1 🔥 Firewall Types — එකම Table!

| Type | OSI | බලන්නේ | Sessions | වේගය | Block? | Malware? |
|---|---|---|---|---|---|---|
| 📦 **Packet Filter** | L3-4 | Headers | ❌ | 🚀 ඉතාමත් වේගවත් | ✅ | ❌ |
| 🧠 **Stateful** | L4 | Headers + State | ✅ | 🚀 වේගවත් | ✅ | ❌ |
| 🔍 **Proxy** | L7 | **Content** | ✅ | 🐌 සෙමින් | ✅ | ✅ |
| 🌟 **NGFW** | L7 | Content + **App** | ✅ | 🚀 වේගවත් | ✅ | ✅ + 🛡️ IPS |

## 18.2 👁️🛡️ IDS vs IPS — එකම Table!

| | 👁️ **IDS** | 🛡️ **IPS** |
|---|---|---|
| Function | **Detects & alerts** | **Detects & prevents** |
| Placement | Out-of-band (copy) | **Inline** (in path) |
| Action | Alert / log | **Forward / DROP** |
| Blocks? | ❌ | ✅ |
| Latency | නැත | ඇති |
| Risk | Damage නොකරයි | **False positive → service down!** |

---

# Part 19: ❓ Self-Check Questions

> 🎯 **මේ 22 questions වලට පිළිතුරු දෙන්න — exam එකට පෙනහන්!**

## 🔥 Firewalls

**Q1.** Firewall එකක් කියනුමේ කුමක්ද? ඒකගේ 4 key features මොනවාද?

**Q2.** Firewall එකක packet එකක් check කරන්නේ කොහොමද? "First match wins" කියන්නේ මොකක්ද?

**Q3.** මේ rules table එකෙන් කරන දේ ලියන්න. Default-deny එකක් ද?
```
1  Any     → Web server   443   ALLOW
2  Admin   → Any          22    ALLOW
3  Any     → Any          Any   DENY
```
- (a) Regular user එකක් විට **port 22** (SSH) connect කරනවා — pass වේද?
- (b) Hacker එකක් **port 23** (Telnet) try කරනවා — pass වේද?
- (c) Rules එක පහළින් ඉහලට ඔබ්බම වෙන දේ කුමක්ද?

**Q4.** Packet-filtering firewall එකක ගොඩක් අඩුකම මොනවාද? ඒවාට විසඳුම්?

**Q5.** Stateful firewall එකක state table එක ඇතුළේ මොනවාද? ඒක අඩුකමක් ද?

**Q6.** Proxy (application-layer) firewall එකක "middleman" කියන concept එක explain කරන්න.

**Q7.** NGFW එකක packet filter එකකට වඩා අලුත් කුමක්ද? **App & user awareness** කියනකොට උදාහරණයක් දෙන්න.

**Q8.** DMZ එකක් කියනුමේ මොකක්ද? ඒකට firewalls කීයද?

**Q9.** Web server එකක් hack වුණාම, DMZ එකේ business එකට මොකද වෙන්නේ? Single firewall එකක් ඇතිද?

## 👁️🛡️ IDS / IPS

**Q10.** IDS එකක් කරන දේ / **නොකරන** දේ මොනවාද? 4 points දෙන්න.

**Q11.** IPS එකක් IDS එකකට වඩා අඩුකම මොකක්ද? **False positive** එකක් block කරනවා නම් මොකද වෙන්නේ?

**Q12.** "Out-of-band" කියන එක IDS වලට අදාළ කොහොමද? ඒකගේ ප්‍රතිලාභය?

**Q13.** Signature-based සහ Anomaly-based detection compare කරන්න. දෙකම zero-day catch කරනවාද?

**Q14.** Heuristic detection කියන්නේ මොකක්ද? ඔබේ Lecture එකේ ඒක "rules plus ______" කියලා define කළා.

**Q15.** NIDS සහ HIDS අතර වෙනස ලියන්න. NIDS ද HIDS ද — **encrypted traffic** බලන්න කවක් හොඳම?

**Q16.** False positive vs False negative — definitions + ඒවාගේ බරපතලතාවය.

**Q17.** IPS FP එකක් නිසා **real service** එකක් stop වුණොත් — උදාහරණයක් දෙන්න.

## 🛡️ Putting it together

**Q18.** Firewall vs IDS vs IPS — තුනම compare කරන එකම table එකක් සකස් කරන්න (action, placement, block?).

**Q19.** "Defence in depth" කියන්නේ මොකක්ද? ඔබේ Lecture එකේ diagram එකේ layers 4ක් නම් කරන්න.

**Q20.** Best practices 5ක් ලියන්න.

**Q21.** Key takeaways 4ක් ලියන්න.

**Q22.** 🟣 **Bonus (ප්‍රසිද්ධ ප්‍රශ්නය):** ඔබේ University campus එකට firewall design එකක් propose කරන්න — ඔබේ network එකේ components (zones, firewall placements, IDS/IPS positions) එක්ක ඇතිව! ඔබ ඒකට diagram එකක් ඇඳන්න!

---

# Part 20: ✅ Answers

## 🔥 Firewalls

**A1.** Firewall එකක් කියනුමේ **rules කටුවකින් ජාලික අතර traffic control කරන බාධකයක්!**
- 🧱 **Barrier** — networks අතර barrier
- 🚰 **Choke point** — zones අතර සියලු traffic pass වී inspect වේ
- 📋 **Policy** — source/destination/port/protocol අනුව allow/block
- 🛑 **Default-deny** — explicitly allowed නොවුණු සියල්ල blocked

**A2.** Packet එකක් **top-down එක්තරා වෙනවඏවකම වගාව** නියමය අනුව match කරනවා. **පළමුයටම match වුණත් ඒකම action එක apply වෙනවා** — පහත rules බලන්නේ නැත. කිසිදු rule එකක්ම match නොවුණොත් **default policy (deny)** බැලෙනවා.
> ⚠️ **ඒ නිසා rule ORDER ඉතාමත් වැදගත්!** Specific rules ඉහලට, general/default පහළට!

**A3.** ✅ **ඔව් — මේක ගොඩක් secure කිරීමක්! Rule 3 = default-deny!**
- (a) 🚫 **නැහැ — pass වේන්නේ නැත!** Source එක "Admin" නොවේ (regular user) → Rule 2 match **නැත** → Rule 3 → **DENY** ✅
- (b) 🚫 **නැහැ!** Port 23 කිසිදු rule එකකත් නැත → Rule 3 → **DENY** ✅
- (c) 😱 **Terrible outcome!** Rule 1 ඉහලට යනවා නම් "**Any → Web server:443 → DENY**" — 🌍 ලෝකයේ සියලු customers ට website block! 🚫💀 (customer support calls! 📞)

**A4.** Packet filter ගේ weaknesses:
- 😈 **IP spoofing නිසා easily fooled** (src IP verify කරන්නේ නැත!)
- 🚫 **Sessions track කරන්න නැත** (stateless)
- 🔴 **Content inspect කරන්නේ නැත** → virus ඇතුළත් කරන්න බැහැ
- 🛡️ **විසඳුම:** 🧠 **Stateful** firewall එකක් භාවිත කරන්න (state table → spoofing block!)

**A5.** State table එකේ තියෙන්නේ **active sessions වල විස්තර** — source/destination IP, port, protocol, connection state (e.g., ESTABLISHED).
> **අඩුකම:** 🔴 **More processing + more memory** ඕන (table එක ලොකුයි, compute ගොඩක්) → packet filter එකට වඩා **සෙමින්** (latency!)

**A6.** Proxy = **middleman**. Client එක **proxy එකටක්** connect වෙනවා, server එකට **කිසිදාත් directly connect වෙන්නේ නැත**. එනිසා:
- 🌍 Internal network structure **hide** වෙනවා
- 🔍 Proxy **deep inspection** — HTTP/FTP/DNS තේරුම්ගන්න පුළුවන් (Layer 7)
- 🔐 Malicious content scan/block කරන්න පුළුවන්

**A7.** NGFW = packet filter + stateful + deep inspection + 🆕 මේ තුනක්:
| 🆕 Feature | එක වාක්‍යයෙන් | උදාහරණය |
|---|---|---|
| 📱 **App awareness** | port එකකට නොකල "application එක identify කරනවා" | 😈 Bitcoin miner port 443 මගින් mining කරනවා — app එක identify → **BLOCK!** (port-based නම් pass වෙනවා!) |
| 👤 **User awareness** | "කවුරු user කියලා identify කරනවා" | 👤 Staff Facebook OK / 👤 Contractor Facebook **BLOCK** (same port 443!) |
| 🛡️ **Built-in IPS** | "known attack signatures detect + block කරනවා" | 💣 SQL injection attempt → 🗑️ DROP (firewall එකම block!) |
| 🌐 **Threat intel** | "live feeds භාවිතයෙන් known-bad block" | ☁️ malware C2 domain → real-time **BLOCK** |

**A8.** **DMZ = Demilitarized Zone** — 🏗️ **public-facing servers isolate කරන zone එකක්, two firewalls අතර!** (Internet → 🔥FW1 → DMZ → 🔥FW2 → Internal LAN)

**A9.** ✅ **Business එකට ලොකු හානියක් නැත!**
```
😈 Attack path: 🌍 → 🔥FW1 → 🌐 Web server (HACKED!) → 🔥FW2 → 🏢 Internal
                                                    🛑 DENIED!
   🛡️ Business systems & databases SAFE! ✅ (attacker DMZ ඇතුළේ TRAPPED!)

❌ Single firewall එකක් ඇතිද? 🌍 → 🔥 → 🖥️ Web server → 🏢 Internal
                                       😱 NO BARRIER! → 🗄️ DB STOLEN! 💀
   💡 ඒ නිසා තමයි **DMZ ඕන** — 2 firewalls!
```

## 👁️🛡️ IDS / IPS

**A10.** ✅ **කරන දේ:**
- 👁️ **Traffic monitor** කරනවා — suspicious/malicious activity බලනවා
- 🚨 **Alerts** දානවා (alarm raise!)
- 🔵 **Out-of-band** — traffic එකේ **copy එකක්** inspect කරනවා (passive)
- 📝 **Logs evidence** — investigation + accountability සඳහා

❌ **නොකරන දේ:** 🚫 **Traffic block කරන්නේ නැත!** (alert only!)

**A11.** IPS ගේ අඩුකම = **traffic path එකේම (inline) ඉන්නවා** →
- 🔴 **False positive එකක් → legitimate traffic BLOCK!** 😱
- 🏦 Bank: payments stop! 💸 / 👨‍💼 Boss ගේ urgent email stop! 📧
- 🔴 **Downtime risk** + **Service disruption!**
- 💡 ඒ නිසා IDS ද, IPS ද යන තීරණයේ **tuning / FP rate** ඉතාමත් වැදගත්!

**A12.** **Out-of-band** = IDS එක traffic එකේ **main path එකෙන් කැඩවිම නැතිව**, **ඒකේ copy එකක්** බලනවා (e.g., **SPAN/mirror port**).
> **ප්‍රතිලාභය:** ✅ **Latency එකක් නැත!** (traffic එක නිරාවරණයක් නැත — performance 100%!) 🚀

**A13.**

| | 🔬 **Signature-based** | 🧠 **Anomaly-based** |
|---|---|---|
| **ක්‍රමය** | 📚 Known attack **pattern** match! | 📊 **Normal** behavior එකට **වෙනස**! |
| **Zero-day catch?** | ❌ **නැහැ!** — pattern එක DB එකේ නැත! | ✅ **ඔව්!** — අලුත් behavior detect! |
| **False positives** | ✅ **අඩු** (accurate known patterns) | 🔴 **ඉහළ** (normal variations වෙනස් වෙනවා) |
| **DB update** | 🔴 ඕන (නව attack → signature add!) | ✅ ඕන නැත (baseline පමණයි) |
| **Speed** | ✅ ඉතාමත් වේගවත් | 🐌 සෙමින් (baseline analysis!) |

> 💡 **Best: දෙකම එකට (hybrid!)** — signature (fast + accurate) + anomaly (new attacks)!

**A14.** Heuristic detection = **"rules plus LEARNING"** — 📋 predefined/flexible rules + 🧠 machine learning combine කරන method! ඒකින් signature DB එකේ නොමැති attacks ද catch කරනවා (unknown threats!)

**A15.**

| | 🌐 **NIDS** | 💻 **HIDS** |
|---|---|---|
| **Run වෙන්නේ** | 🌐 Network sensor (segment එකේ!) | 💻 **Host** එකේම! |
| **විසින්නේ** | 🌊 Traffic on the **wire** | 🏠 Host **logs, files, processes** |
| **දකින දේ** | 🕷️ Attacks crossing the wire, **many hosts** | 🔄 **Local** changes, file tampering, privilege misuse |
| **Scope** | 🌍 **Many hosts** (one sensor!) | ① **Single host** (one agent!) |
| **Cost** | 💰 Cheap (one sensor) | 💰💰💰 Expensive (per host!) |

> **Encrypted traffic බලන්න කවක් හොඳම?**
> - 🔴 **NIDS** — traffic **encrypted** (HTTPS) → ඇතුළේ **බලන්න බැහැ!**
> - ✅ **HIDS** — host **ඇතුළේ** run වෙනවා (decrypt කියන්න ඕන නැත!) → **HIDS better!** 🎯

**A16.**
- ❌ **False Positive (FP)** = benign event එකක් attack ලෙස **flag කිරීම** — 😫 **Alert fatigue** වශයෙන් analyst එක ඉවත් වෙනවා (real alerts miss කරන්න පුළුවන්!)
- ❌ **False Negative (FN)** = real attack එකක් **miss කිරීම** — 💀 **මේක තමයි MOST DANGEROUS outcome!** Attack සම්පූර්ණයෙන්ම සමත් වෙනවා, ඒත් ඔබට **කියන්නේ නැත!**

**A17.** 🏦 **Bank payment gateway** — 🛡️ IPS එක **false positive** එකකින් card payment request එකක් block කළොත්:
```
🛡️ IPS: "🚫 Unusual transaction pattern — BLOCK!"
💰 Customer: "😡 මගේ payment එක ඇතුළු නැත්නම් මොකද කියලා බලන්න එපා! 😤"
🏦 Bank: "⚠️ Service DOWN! Thousands of transactions blocked!" 💸
🎯 FINANCE + REPUTATION DAMAGE! 💀
```

## 🛡️ Putting it together

**A18.**

| 🔍 | 🔥 **Firewall** | 👁️ **IDS** | 🛡️ **IPS** |
|---|---|---|---|
| **Action** | ✅ **Allows or blocks** | 🚨 **Alerts only** (passive) | 🛑 **Blocks in real time** |
| **Placement** | 🏰 **At the perimeter** | 🔵 **Out-of-band copy** | 🔵 **Inline in the path** |
| **Block?** | ✅ ඔව් (rules අනුව) | ❌ බැහැ | ✅ ඔව් (drop packets) |
| **Role** | 📋 **Enforces policy** | 👁️ **Monitors & detects** | 🛡️ **Detects & prevents** |

**A19.** **Defence in depth** = එක device එකකින් මොකක්ත් solve නැත — **layers!** ඒ කොටස කරන දේ ඔහුගේ කරන දේ පුරාම ඉගෙන ගන්න පුළුවන්.

| Layer | 🔥 Controls |
|---|---|
| 🏰 **Perimeter** | Firewall, DMZ, IPS, IDS, VPN |
| 🌐 **Network** | NGFW, NIDS, ACLs, segmentation |
| 💻 **Host** | AV/EDR, HIDS, encryption, patching |
| 📊 **Data** | Cryptography, access control, backup |

> 🟢 **ඔබේ Lecture diagram:** `🌍 Internet → 🔥 Firewall → 🛡️ IPS → 👁️ IDS & segmentation → 🎯 Protected assets!`

**A20.** ① 🛑 **Default-deny** — block all, allow needed only
② 🔒 **Least exposure** — fewest ports/services
③ 🛡️ **Layer controls** — firewall + IPS + IDS + segmentation
④ 🔄 **Keep updated** — refresh signatures & rules
⑤ 📊 **Monitor & review** — tune alerts, audit rules

**A21.** ① 🔥 Firewalls **enforce a traffic policy** between networks
② 📦 Types — simple **packet filters** → **NGFWs**
③ 👁️🛡️ **IDS alerts (passive); IPS blocks (inline)**
④ 🛡️ **Defence in depth** — combine controls, no single device

**A22.** 🟣 **Sample design — University Campus**

```
   🌍 INTERNET
      │
      ▼
   ╔══════════════════════════════════════════════╗
   ║ 🔥 Perimeter Firewall (stateful)             ║
   ║    • default-deny inbound                    ║
   ║    • only 443 web, 25/587 mail open          ║
   ╚═══════════════════╤══════════════════════════╝
                       │
   ┌───────────────────▼──────────────────┐
   │  🏗️ DMZ                             │
   │  🌐 www.uom.lk  📧 mail  🌐 portal   │
   │  👁️ IDS (SPAN port) + 🛡️ IPS        │
   └───────────────────┬──────────────────┘
                       │
   ╔═══════════════════▼══════════════════╗
   ║ 🔥 Internal Firewall (NGFW)           ║
   ║    • staff vs student segmentation    ║
   ║    • app-aware + user-aware          ║
   ╚═══════════════════╤══════════════════╝
                       │
   ┌───────────────────▼──────────────────────────┐
   │  🏢 CAMPUS SEGMENTED ZONES                 │
   │  ├── 👨‍🏫 Faculty (VPN-only, no public)        │
   │  ├── 🎓 Student Wi-Fi (QoS + content filter) │
   │  ├── 🖥️ Labs (isolated VLAN, exam security)   │
   │  └── 🗄️ Research/Admin servers (no public)  │
   │  💻 Every host: AV/EDR + HIDS + BitLocker    │
   └───────────────────────────────────────────────┘
```
> 💡 **ඇයි මේක හොඳද?** Lab compromise වුණත් 🗄️ records safe (segmentation!), student Wi-Fi breach වුණත් faculty network safe (NGFW+ACL), web hack වුණත් admin data safe (DMZ+FW2)! 🛡️ **defence in depth!**

---

# Part 21: 🔜 Next Week Preview

```
   🔜 NEXT WEEK — Week 6!
   ═══════════════════════════════════════════════════════════════════

   🦠 MALICIOUS SOFTWARE & MITIGATION
   ═══════════════════════════════════════════════════════════════════

   🎯 මේකින් ඉගෙන ගන්න යන දේ:
   ───────────────────────────────────────────────
   🦠 Malware types: virus, worm, trojan, ransomware,
                   spyware, adware, rootkit, botnet, logic bomb
   🦠 How malware spreads (infection vectors)
   💊 Anatomy of malware infection
   🛡️ Mitigation: antivirus, antimalware, patching,
                  behaviour-based detection, sandboxing,
                  least privilege, backups, user awareness
   🔬 Analysis: static vs dynamic analysis
   🏢 Enterprise defence: EDR, email filtering, least privilege
   ═══════════════════════════════════════════════════════════════════

   💡 🔗 WEEK 5 → WEEK 6 connection:
   🔥 Firewall "port 25 ALLOWED" කියපු එකේම ඉඳන්
   🦠 malware email එකකින් එන්න පුළුවන්!
   🔓 firewall එකට තියෙන එකම gate එක
   🦠 malware වලට answer = **antimalware + mitigation!**
   ═══════════════════════════════════════════════════════════════════
```

---

# Part 22: 📊 Course Progress

| Week | Topic | File | Status |
|---|---|---|---|
| 1 | Introduction to Information Security | `Week 01 - Introduction to Information Security.md` | ✅ |
| 2 | Physical Security | `Week 02 - Physical Security.md` | ✅ |
| 3 | Cryptography Concepts | `Week 03 - Cryptography Concepts.md` | ✅ |
| 4 | Access Control Mechanisms | `Week 04 - Access Control Mechanisms.md` | ✅ |
| **5** | **Firewalls, IPS, IDS Technologies and Characteristics** | **මේ file එක!** | ✅ |
| 6 | Malicious Software & Mitigation | — | ⬜ |
| 7 | Network Attacks & Mitigation | — | ⬜ |
| 8.1 | Network Security Solutions | — | ⬜ |
| 8.2 | Network Security Solutions | — | ⬜ |
| 9 | Virtual Private Networks | — | ⬜ |
| 10 | Endpoint Protection Solutions | — | ⬜ |
| 11 | Endpoint Vulnerability Assessment | — | ⬜ |

> 📝 **ආයෙත් ඔබට ප්‍රතිලාභය:** Week 1 slides එකේ තිබුණු lecture outline එක 10-week එකක් ලෙස තිබේ, නමුත් actual course materials **12 lectures** ලෙස තිබේ (VPN = Week 9, Endpoint Protection = Week 10, Endpoint Vulnerability = Week 11).

---

## 🎉 Week 5 COMPLETE!

> ```
>  ╔══════════════════════════════════════════════════════╗
>  ║  🔥 Week 5: Firewalls, IDS & IPS — DONE! ✅        ║
>  ║                                                      ║
>  ║  📊 Covered:                                         ║
>  ║  • 22 parts                                          ║
>  ║  • 4 firewall types (Packet/Stateful/Proxy/NGFW)     ║
>  ║  • 4 comparison tables                              ║
>  ║  • 6 practical exam questions (with answers)         ║
>  ║  • 5 best practices                                 ║
>  ║  • 22 self-check questions ✅                        ║
>  ╚══════════════════════════════════════════════════════╝
>
>  🔜 Next: Week 6 — Malicious Software & Mitigation 🦠
> ═══════════════════════════════════════════════════════════
> ```

