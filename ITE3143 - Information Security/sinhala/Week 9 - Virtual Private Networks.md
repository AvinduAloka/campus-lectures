# Week 9 - Virtual Private Networks (කියවු ජාල ජාලයන් - VPN)

> **ITE3143 – Information Security** | Lecture 9: Virtual Private Networks | **Dr. Sunimal Rathnayake** | 18 slides

---

## 🎨 Color Coding (ඔබේ Lecture එකේ භාවිත වූ නිර්තර කරන ආකාරය)

| ඉරිතාරය | අර්ථය | මේ Notes එකේ |
|---|---|---|
| 🔴 **RED** | ඉතා වැදගත් කරුණු | 🔴 must-memorize |
| 🔵 **BLUE** | highlight කළ යුතු, එච්චම නොවේ | 🔵 අවශ්‍ය |
| 🟢 **GREEN** | terminology (terms) | 🟢 ඔබට කියන්න **ඕන** |
| 🟣 **PURPLE** | off-topic, නමුත් අවශ්‍ය | 🟣 real-world අතිරේක |

---

## 📋 Today's Lecture (අද Lecture එකේ Plan)

| # | 🟢 කොටස | 🔴 අන්තර්ගතය |
|---|---|---|
| 1 | 🔁 **Recap** | network security solutions and technologies |
| 2 | 🆕 **Fundamentals** | what a VPN is and how **tunneling** works |
| 3 | 🔀 **Types** | **remote-access** and **site-to-site** VPNs |
| 4 | 🔐 **Protocols** | **IPsec, SSL/TLS, and modern options** |
| 5 | 🔑 **Security** | **authentication and tunneling choices** |
| 6 | 🎯 **Wrap-up** | limitations, best practices, and takeaways |

> 🟣 **🔗 Weeks 1-8 → Week 9 connection:**
> ```
│
│    📅 W3: 🔐 Cryptography (DH, AES, HMAC, tunneling concept!)
│    📅 W5: 🔥 Firewalls (VPN gateway එකත් firewall එකකම feature!)
│    📅 W7: 😈 Public WiFi/evil twin attacks → 🆕 VPN එක solution එක!
│    📅 W8.1: 🆕 VPN basics (types, IPsec vs SSL/TLS, TLS handshake!)
│    📅 W8.2: 🛡️ Zero Trust → ZTNA teaser! (today! Part 9!)
│    📅 W9: 🌍 VPN DEEP DIVE — the engineering! 🎯
│
│    💡 "W8.1 gave the intro; W9 gives the DEPTH!"
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 1: 🆕 What Is a VPN?

> ### 🔴 **"Definition: a VPN extends a PRIVATE NETWORK across a PUBLIC one."**
> ### 🔴 **"Encrypted tunnel: traffic is WRAPPED so outsiders see only CIPHERTEXT."**
> ### 🔵 **"Feels local: a remote user works AS IF plugged into the office LAN."**
> ### 🔵 **"Over the internet: uses CHEAP public links instead of COSTLY private lines."**
> ### 🔴 **"Goal: CONFIDENTIALITY, INTEGRITY, and AUTHENTICITY of traffic in transit."**

```
   🆕 VPN — VIRTUAL PRIVATE NETWORK! 🆕
   ═══════════════════════════════════════════════════════════════════

   🔴 "A VPN EXTENDS A PRIVATE NETWORK ACROSS A PUBLIC ONE!"
│
│   🧒 Analogy: "ඔබේ office එකට කියන්න ඕන phone line එකක්!
│      ඒක ගෙනගෙන පැටවීම ගොඩක් මිල! 📞💸
│      ඒත් ඔබ normal phone line (internet) එකෙන්ම
│      secure tunnel එකක් හදලා use කරන්න පුළුවන්! 🌍🔐"
│
│      💡 "That's EXACTLY what a VPN does — a 'virtual' private line!"
│   ═══════════════════════════════════════════════════════════════════
```

## 1.1 🔴 The 4 Key Characteristics

```
   🔴 4 KEY CHARACTERISTICS OF A VPN
   ═══════════════════════════════════════════════════════════════════

   ① 🔐 ENCRYPTED TUNNEL
      "Traffic is WRAPPED so OUTSIDERS see ONLY CIPHERTEXT!"
│
│   ② 🏠 FEELS LOCAL
      "A remote user works AS IF PLUGGED INTO the office LAN!"
│
│   ③ 🌍 OVER THE INTERNET
      "Uses CHEAP public links instead of COSTLY private lines!"
│
│   ④ 🎯 GOAL: CIA!
      "CONFIDENTIALITY, INTEGRITY, and AUTHENTICITY of traffic in transit!"
│
│   ═══════════════════════════════════════════════════════════════════
> ```

```
   🆕 VPN vs LEASED LINE — ඔබට ප්‍රශ්න එන්න පුළුවන්! 🎯
   ═══════════════════════════════════════════════════════════════════

   ❌ OLD WAY — Leased line (dedicated!)
   ┌──────────────────────────────────────────────────────────┐
   │ 🏢 Office A ══════[ DEDICATED CABLE ]══════ 🏢 Office B  │
   │              💸💸💸 VERY EXPENSIVE! 💸💸💸              │
   │              📏 Physical circuit (no internet!)            │
   └──────────────────────────────────────────────────────────┘
   😱 Problems: 💰 huge cost | 🐌 slow to deploy | 🔧 physical work
│
│
│   ✅ VPN WAY — over the internet!
   ┌──────────────────────────────────────────────────────────┐
   │ 🏢 Office A ══[🔐 VPN tunnel 🌍 ══]══ 🏢 Office B        │
   │              💰 cheap! uses existing internet             │
   │              ⚡ deploy in hours, not months!              │
   └──────────────────────────────────────────────────────────┘
│
│   🔵 "Over the internet: uses cheap public links
│       instead of costly private lines!" 🔵
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🟢 4 Points — EXACT source wording (slide 3):**
> 🟢 *"A VPN **extends a private network** across a **public one**."*
> 🔴 *"**Encrypted tunnel**: traffic is **wrapped** so outsiders see **only ciphertext**."*
> 🔵 *"**Feels local**: a remote user works **as if plugged into the office LAN**."*
> 🔵 *"Over the internet: uses **cheap public links** instead of **costly private lines**."*
> 🔴 *"**Goal**: **confidentiality, integrity, and authenticity** of traffic in transit."*

> 🟣 **🧠 CIA triad connection (W1/W3!):**
> ```
│
│    🎯 VPN GOAL = CIA TRIAD (Week 1!) applied to TRAFFIC IN TRANSIT:
│
│    🔒 C — CONFIDENTIALITY  → 🔐 Encryption (ESP/TLS)
│       "outsiders see only ciphertext"
│
│    ✅ I — INTEGRITY        → 🔏 HMAC/AEAD
│       "tampering is DETECTED and REJECTED" (Part 2!)
│
│    🆔 A — AUTHENTICITY     → 📜 Certificates / PSK / MFA
│       "both ends PROVE THEIR IDENTITY" (Part 6!)
│
│    💡 "Availability කුඩුකම? ඒක availability control එකක්
│       (reliability, redundancy) — VPN එක directly solve කරන්නේ නැත"
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 2: 🔁 Why Use a VPN?

> ### 🔴 **"Privacy: protects data on UNTRUSTED networks such as public Wi-Fi."**
> ### 🔴 **"Remote work: secure access to INTERNAL systems from anywhere."**
> ### 🔵 **"Connect sites: link BRANCH offices into one private network."**
> ### 🔵 **"Reduce exposure: keep INTERNAL services OFF the public internet."**
> ### 🔵 **"Cost-effective: replaces EXPENSIVE dedicated leased lines."**

```
   💡 WHY USE A VPN? — 5 REASONS! 💡
   ═══════════════════════════════════════════════════════════════════

   ① 🔒 PRIVACY
      "Protects data on UNTRUSTED networks such as PUBLIC WI-FI!"
│
│   ② 🏠 REMOTE WORK
      "Secure access to INTERNAL systems from ANYWHERE!"
│
│   ③ 🏢 CONNECT SITES
      "Link BRANCH offices into ONE private network!"
│
│   ④ 🛡️ REDUCE EXPOSURE
      "Keep INTERNAL services OFF the public internet!"
│
│   ⑤ 💰 COST-EFFECTIVE
      "Replaces EXPENSIVE dedicated leased lines!"
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🧠 **🧒 ඔබට real-life analogy (exam එකේ explain කරන්න පුළුවන්!):**
> ```
│
│    🏢 Office එකේ තියෙන confidential files ටික
│       │  (internal HR documents, payroll)
│       ▼
│    ඔබ අද café එකක public Wi-Fi එකකට connect වෙලා ඉන්නවා ☕
│       │
│       │ 😱 without VPN: EVERYONE in the café can SNIFF!
│       │    (W7 Part X — evil twin / rogue AP attack! 🎭)
│       ▼
│    ✅ with VPN: ඔබේ traffic ENCRYPTED — sniffer ට පුළුවන්
│       │              පමණක් දකින්න පුළුවන් CIPHERTEXT! 🔐
│       │              ඔබ office එකකටම ඉන්නවා වගේ feel වෙනවා! 🏠
│
│    🧒 "VPN = 🕶️ ඔබේ ඇස් වගේ! ඔබට පේනවා, අන්‍යයෝනයාට නැත!"
│    ═══════════════════════════════════════════════════════════════════
> ```

## 2.1 🔴 The 5 Reasons — Detailed

```
   🔴 REASON ① — 🔒 PRIVACY (untrusted networks)
   ═══════════════════════════════════════════════════════════════════

   😰 THE THREAT (Week 7 connection!):
   ┌──────────────────────────────────────────────────────────┐
   │ 📶 Public Wi-Fi (café, airport, hotel)                   │
   │                                                          │
   │ 😈 ATTACK 1: 🚨 PASSIVE SNIFFING                          │
   │    → attacker captures ALL traffic, reads HTTP/FTP/SMTP  │
   │                                                          │
   │ 😈 ATTACK 2: 🎭 EVIL TWIN (rogue access point)           │
   │    → fake AP with same SSID, MITM everything             │
   │    (Week 7 — very common in public places!)              │
   │                                                          │
   │ 😈 ATTACK 3: 🔓 ROGUE AP                                  │
   │    → real AP, attacker just listens nearby               │
   └──────────────────────────────────────────────────────────┘
│
│   ✅ THE SOLUTION:
   ┌──────────────────────────────────────────────────────────┐
   │ 🔐 VPN ENCRYPTS everything BEFORE it leaves your device!  │
   │                                                          │
   │ 📤 Your device: [REAL DATA]                              │
   │        ↓ 🔐 encrypt                                      │
   │ 📤 On the wire: [XXXXXX gibberish XXXXXX]               │
   │        ↓                                                  │
   │    😈 Sniffer sees: "meaningless stream" — USELESS! 🧱    │
   └──────────────────────────────────────────────────────────┘
│
│   🟣 Real-world: "Traveling employees on hotel WiFi,
│      journalists protecting sources, students on campus
│      WiFi — all prime VPN users!" 📰🎓
│   ═══════════════════════════════════════════════════════════════════
```

```
   🔴 REASON ② — 🏠 REMOTE WORK
   ═══════════════════════════════════════════════════════════════════

   🏢 BEFORE VPN — internal systems NOT reachable from home:
   ┌──────────────────────────────────────────────────────────┐
   │                                                          │
   │        🌍 INTERNET                                       │
   │          │                                               │
   │   ❌ BLOCKED! (firewall: only public services allowed)  │
   │          │                                               │
   │    🏠 Home  ──────✗────── 📁 Internal File Server      │
   │                        📧 Internal Mail                  │
   │                        🗄️ Internal DB (Payroll!)         │
   │                                                          │
   │   😰 "Staff CAN'T work from home productively!"         │
   └──────────────────────────────────────────────────────────┘
│
│
│   🏢 AFTER VPN — feels like the office!
   ┌──────────────────────────────────────────────────────────┐
   │                                                          │
   │   🏠 Home laptop                                        │
   │       │  🔐 [ VPN CLIENT ]  ←  software ON the device    │
   │       │                                                   │
   │       └──🔐════════🔐═══════════🔐  ENCRYPTED TUNNEL     │
   │                       │                                   │
   │                   🌍 INTERNET                             │
   │                       │                                   │
   │   🔐 [ VPN GATEWAY ]  ← 🔥 authenticates                 │
   │       │                                                   │
   │       ├──→ 📁 File Server      ✅ accessible!             │
   │       ├──→ 📧 Internal Mail    ✅ accessible!             │
   │       └──→ 🗄️ Payroll DB        ✅ accessible!             │
   │                                                          │
   │   🏠 "As if sitting INSIDE the office!" 🎯              │
   └──────────────────────────────────────────────────────────┘
│
│   🟣 "Post-COVID, remote work is the NORM, not the exception.
│      This is WHY VPN demand exploded!" 🌍📈
│   ═══════════════════════════════════════════════════════════════════
```

```
   🔵 REASON ③ — 🏢 CONNECT SITES
   ═══════════════════════════════════════════════════════════════════

   🏬 Example: a company with HQ in Colombo + 3 branches
   ┌──────────────────────────────────────────────────────────┐
   │                                                          │
   │   🏢 HQ (Colombo)                                       │
   │       │  📁 ERP server, 🗄️ customer DB, 👥 200 staff   │
   │       │                                                   │
   │   ┌───┼───────────────────────────────┐                  │
   │   │   │   🔐 SITE-TO-SITE VPNs 🔐     │                  │
   │   │   │                               │                  │
   │ 🏢│🏢  │  🏢 Branch (Kandy)            │🏢│🏢 Branch        │
   │   │   │   👥 30 staff, 📦 local POS   │   │   (Galle)     │
   │   │   │   "can open HQ ERP now!"     │   │   👥 20 staff  │
   │   │   └───────────────────────────────┘                  │
   │                                                          │
   │   🎯 "Branch and HQ behave as ONE private network!"     │
   └──────────────────────────────────────────────────────────┘
│
│   🟣 Without VPN: 👤 Kandy staff travels to Colombo to check
│      the ERP (waste of time + travel cost! 💸)
│      With VPN: they access it from their desk. ✅
│   ═══════════════════════════════════════════════════════════════════
```

```
   🔵 REASON ④ — 🛡️ REDUCE EXPOSURE
   ═══════════════════════════════════════════════════════════════════

   ❌ WITHOUT VPN — internal services EXPOSED on the internet!
   ┌──────────────────────────────────────────────────────────┐
   │                                                          │
   │              🌍 PUBLIC INTERNET                          │
   │    😈 😈 😈 attackers scanning everything! 😈 😈 😈      │
   │              │                                           │
   │              │ direct exposure! ❌                       │
   │              ▼                                           │
   │   ┌────────────────────────────────────┐                │
   │   │ 🏢 Company Network                 │                │
   │   │  📁 File Server  ← VISIBLE 😱      │                │
   │   │  🗄️ SQL DB        ← VISIBLE 😱      │                │
   │   │  🖥️ Admin Panel   ← VISIBLE 😱      │                │
   │   │  📷 CCTV System   ← VISIBLE 😱      │                │
   │   └────────────────────────────────────┘                │
   │                                                          │
   │   😰 "EVERY exposed service is a TARGET for the scanners!"│
   └──────────────────────────────────────────────────────────┘
│
│   ✅ WITH VPN — services stay INTERNAL!
   ┌──────────────────────────────────────────────────────────┐
   │                                                          │
   │              🌍 PUBLIC INTERNET                          │
   │    😈 sees only: [ 🔐 CIPHERTEXT ] — nothing useful!     │
   │              │                                           │
   │              │  (VPN tunnel = the ONLY doorway)            │
   │              ▼                                           │
   │   ┌────────────────────────────────────┐                │
   │   │ 🏢 Company Network                 │                │
   │   │  📁 File Server  ← INTERNAL ONLY ✅ │                │
   │   │  🗄️ SQL DB        ← INTERNAL ONLY ✅ │                │
   │   │  🖥️ Admin Panel   ← INTERNAL ONLY ✅ │                │
   │   │  📷 CCTV System   ← INTERNAL ONLY ✅ │                │
   │   └────────────────────────────────────┘                │
   │                                                          │
   │   🔵 "Keep internal services OFF the public internet!"   │
   └──────────────────────────────────────────────────────────┘
│
│   🟣 Real-world attack: ⚠️ Many high-profile breaches started
│      with an EXPOSED RDP/VPN/DB service found by a scanner!
│      (This is exactly why the lecture says "reduce exposure"!) ⚠️
│   ═══════════════════════════════════════════════════════════════════
```

```
   🔵 REASON ⑤ — 💰 COST-EFFECTIVE
   ═══════════════════════════════════════════════════════════════════

   💸 LEASED LINE costs (typical figures, not lecture numbers):
   ┌──────────────────────────────────────────────────────────┐
   │                                                          │
   │  ❌ 2 Mbps leased line (HQ↔Branch) = 💰💰 $500-2000/MONTH │
   │  ❌ Installation: 💰💰💰 physical fibre pull, weeks!      │
   │  ❌ Scaling to 5 branches = 💰💰💰💰💰 disaster!          │
   │  ❌ Slow to deploy: 📅 months of paperwork                │
   │                                                          │
   │  ✅ VPN = cheap internet link + VPN software/hardware    │
   │     💰 $0 extra bandwidth (uses existing internet)       │
   │     ⚡ Deploy in hours: 📅 configure gateway, done!       │
   │     📈 Scales: ➕ add another branch in an hour!         │
   │                                                          │
   └──────────────────────────────────────────────────────────┘
│
│   💡 "CHEAP PUBLIC LINKS instead of COSTLY PRIVATE LINES!"
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧒 ඔබට මතක තියාගන්න ඕන සාරාංශය:**
> ```
│
│    🔒 Privacy      → 😈 WiFi snoffing එකට protection (W7 link!)
│    🏠 Remote work  → 🌍 ඕනතර ඉඳන් internal access
│    🏢 Connect sites→ 🏬 branches එකම network එකක් වගේ
│    🛡️ Reduce exposure → 📁 internal services public නොවේ
│    💰 Cost-effective → leased lines වලට වඩා ලාබයි
│
│    🧠 Mnemonic: **"P-R-C-C"** = **P**rivacy, **R**emote, **C**onnect, **C**ost
│       + Reduce exposure = the 5th (R)
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 3: ⚙️ How a VPN Works

> ### 🔴 **"Traffic is ENCRYPTED, WRAPPED, sent across the internet, then UNWRAPPED."**
> ### 🔴 **"Anyone watching the public link sees ONLY an encrypted, MEANINGLESS stream."**

## 3.1 🔴 The 5-Step Flow (source diagram!)

```
   ⚙️ HOW A VPN WORKS — THE FULL FLOW! ⚙️
   ═══════════════════════════════════════════════════════════════════

   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
   │ 🖥️ Your     │    │ 🔐 VPN      │    │  🌍 Public  │
   │   Device    │───▶│   Client    │───▶│   Internet  │
   │             │    │             │    │             │
   │  REAL DATA  │    │ ⚙️ encrypt  │    │  ciphertext │
   │  📊📊📊    │    │ ⚙️ & wrap   │    │  XXXXXXXX  │
   └─────────────┘    │  build the  │    │  XXXXXXXX  │
        │             │  TUNNEL 🔒  │    │  XXXXXXXX  │
        │             └─────────────┘    └──────┬──────┘
        │                                       │ "ciphertext only"
        │                                       ▼
   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
   │  🏢 Target │    │ 🔐 VPN      │◀───│  ciphertext │
   │   Network   │◀───│   Gateway   │    │  XXXXXXXX  │
   │             │    │             │    │  XXXXXXXX  │
   │ ✅ data     │    │ ⚙️ decrypt  │    │  XXXXXXXX  │
   │    arrives  │    │ & forward   │    │             │
   └─────────────┘    └─────────────┘    └─────────────┘
│
│   ═══════════════════════════════════════════════════════════════════
> ```

```
   ⚙️ STEP BY STEP — කොයි ද?
   ═══════════════════════════════════════════════════════════════════

   ① 🖥️ YOUR DEVICE
      "You open a document / send an email / open the intranet"
      📊 REAL, READABLE data.
│
│   ② 🔐 VPN CLIENT (on YOUR device!)
      ⚙️ "Encrypt & wrap" — ඔබේ device එකේම ඉන්න software එක
      🔐 plaintext → 🔒 ciphertext
      📦 wrapped inside a NEW outer packet (encapsulation!)
│
│   ③ 🌍 PUBLIC INTERNET
      😈 "CIPHERTEXT ONLY" — everyone watching sees XXXXXXXX
      🔴 "build the TUNNEL" — the encrypted path is now established
│
│   ④ 🔐 VPN GATEWAY (at the far end)
      ⚙️ "decrypt & forward" — authenticates, decrypts, passes the
         real data to the internal network
│
│   ⑤ 🏢 TARGET NETWORK
      ✅ Data arrives INTACT, READABLE, and AUTHENTIC.
│
│   ═══════════════════════════════════════════════════════════════════
> ```

## 3.2 🔴 What the Attacker Sees

```
   👁️ WHAT DOES THE ATTACKER ON THE PUBLIC LINK SEE? 👁️
   ═══════════════════════════════════════════════════════════════════

   📤 YOU SEND:                                   😈 THEY SEE:
   ┌────────────────────────────────────┐         ┌────────────────────┐
   │ FROM: 192.168.1.50:51000          │         │ FROM: 203.0.113.7   │
   │ TO:   10.0.0.5:445                │  🌍    │ TO:   198.51.100.2 │
   │ DATA: "Transfer $50,000 to        │───────▶│ DATA: a7#k9!x...    │
   │        Acct 1234567890"           │  VPN    │ DATA: b2@m8*p......  │
   │ (payroll = CONFIDENTIAL!)         │ tunnel │ DATA: q1#z4!r....... │
   └────────────────────────────────────┘         └────────────────────┘
      ✅ READABLE = USEFUL!                       ❌ MEANINGLESS = USELESS!
│
│   🔴 "Anyone watching the public link sees ONLY
│       an ENCRYPTED, MEANINGLESS stream!" 🔴
│
│   🧒 "Attacker ට තියෙන්නේ ሰሳሳዊ ᅚብ! 🤷 ඉන්න ඉඩම නැත!"
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🔴 5 Key Points — EXACT source wording (slide 5):**
> 🔴 *"Traffic is **encrypted**, **wrapped**, sent across the internet, then **unwrapped**."*
> 🔴 *"Your device — **VPN client** — **encrypt & wrap** — **build the tunnel**."*
> 🔴 *"Public internet — **ciphertext only**."*
> 🔴 *"**VPN gateway** — **decrypt & forward**."*
> 🔴 *"Anyone watching the public link sees **only an encrypted, meaningless stream**."*

> 🟣 **🧠 මතක තියාගන්න — 5 words, 5 steps:**
> ```
│
│    ⚙️ ENCRYPT → WRAP → SEND → UNWRAP → FORWARD
│       📦         📦      🌍        📦         📦
│
│    🧠 Mnemonic: **"E-W-S-U-F"**  (Encrypt, Wrap, Send, Unwrap, Forward)
│       🏃 "EWSUF කියන්නම run! ඉක්මනට කියන්න පුළුවන්!"
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧒 Real-world example (payroll!):**
> ```
│
│    👩‍💼 "ඔබ CEO කෙනෙක්. Mobile එකෙන් bank app එකේ
│       salary transfer එක approve කරනවා."
│
│       ❌ Without VPN (public WiFi):
│          😈 Hacker captures the request → replays/steals it! 💸
│
│       ✅ With VPN:
│          😈 Captures [a7#k9!x...] → can NOT do anything! 🛡️
│
│    🟣 "Same principle as HTTPS (W3) — but VPN එක PROTECTS
│       EVERY app, not just the browser! 🌐"
│    ═══════════════════════════════════════════════════════════════════
> ```

<!-- APPEND-W9-P3 -->
