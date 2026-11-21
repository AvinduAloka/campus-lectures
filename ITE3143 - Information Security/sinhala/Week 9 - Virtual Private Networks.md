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

---

# Part 4: 📦 Tunneling & Encryption

> ### 🔴 **"Encapsulation: the original packet is placed INSIDE a NEW outer packet."**
> ### 🔴 **"Encryption: the payload is SCRAMBLED so it can't be read in transit."**
> ### 🔴 **"Authentication: BOTH ENDS PROVE their identity before the tunnel forms."**
> ### 🔵 **"Integrity: any TAMPERING with packets is DETECTED and REJECTED."**
> ### 🔴 **"Result: a secure 'TUNNEL' built over an INSECURE public network."**

## 4.1 🔴 The 4 Building Blocks

```
   📦 4 BUILDING BLOCKS OF A SECURE TUNNEL
   ═══════════════════════════════════════════════════════════════════

   ① 📦 ENCAPSULATION  →  the packet is WRAPPED
   ② 🔐 ENCRYPTION     →  the payload is SCRAMBLED
   ③ 🆔 AUTHENTICATION →  both ends PROVE their identity
   ④ ✅ INTEGRITY      →  tampering is DETECTED and REJECTED
│
│   ═══════════════════════════════════════════════════════════════════
> ```

## 4.2 🔴 ① Encapsulation — මොකක්ද?

```
   📦 ENCAPSULATION — "ඇතුළට ඇතුළට packet එකක්!"
   ═══════════════════════════════════════════════════════════════════

   💡 Definition: "The ORIGINAL packet is placed INSIDE a NEW OUTER packet."
│
│
│   📊 THE OUTER (NEW) HEADER — added by the VPN!
   ┌────────────────────────────────────────────────────────────┐
   │  📦 VPN OUTER HEADER                                        │
   │  ┌──────────────────────────────────────────────────────┐  │
   │  │ 🌐 New src/dst (e.g. 203.0.113.7 → 198.51.100.2)     │  │
   │  │ 🔐 VPN protocol (IPsec/TCP/UDP) + ports              │  │
   │  ├──────────────────────────────────────────────────────┤  │
   │  │ 📊 THE ORIGINAL (INNER) PACKET  ← the real data!     │  │
   │  │  ┌────────────────────────────────────────────────┐  │  │
   │  │  │ 🌐 IP hdr: 192.168.1.50 → 10.0.0.5              │  │  │
   │  │  │ 🔌 TCP hdr: port 51000 → 445                    │  │  │
   │  │  │ 📦 Payload: "Transfer $50,000..."              │  │  │
   │  │  └────────────────────────────────────────────────┘  │  │
   │  └──────────────────────────────────────────────────────┘  │
   └────────────────────────────────────────────────────────────┘
│
│   🧒 Analogy: "ඔබගේ letter එක තවත් envelope එකකට දානවා!
│      ✉️ original letter  →  📦 new envelope
│      Courier ට පුළුවන් කියන්නේ NEW address එක (VPN gateway).
│      ඒත් ඇතුළේ original letter එක නොවෙනස්ම තියෙනවා!" ✅
│    ═══════════════════════════════════════════════════════════════════
> ```

```
   🧒 WHY ENCAPSULATE AT ALL? (exam question එකක් වුණොත්!)
   ═══════════════════════════════════════════════════════════════════

   ❓ "ඇයි original packet එක ඇතුළට දාන්නේ — පිටතටම encrypt කරලා යවන්න බැරිද?"
│
│   ✅ නිසායක නිසායක! (4 ලේඛනත් හේතු):
│
│   ① 🌐 ROUTING!
│      Internet එක ඔබේ packet එක ROUTE කරන්නේ
│      public addresses ට විතරයි. 10.0.0.5 (private IP) ට
│      internet එක මග route කරන්න බැහැ! 🚫
│      🆕 New outer header එකෙන් public-to-public route කරනවා!
│
│   ② 🏢 PRIVATE ADDRESSING PRESERVED
│      🔵 "Internal network එක ඇතුළේ ඔබගේ තමන්ගේ
│         private IP scheme එක (10.x, 192.168.x) කියවන්න පුළුවන්!"
│      → ඒකත් "FEELS LOCAL" (Part 1!) කරන එකට උදව්වෙනවා! 🏠
│
│   ③ 🛡️ ORIGINAL HEADERS PROTECTED
│      Encrypted දේ ඇතුළේ — attacker ට original src/dst IPs,
│      ports කියන්නත් බැරි! 🔒
│      (Traffic ANALYSIS (W7!) කරන්නත් අමාරු!) 🕵️
│
│   ④ 🔀 PROTOCOL INDEPENDENCE
│      🆕 VPN එකක් ANY protocol එකකටම tunnel කරන්න පුළුවන් —
│      TCP, UDP, ICMP, SMB... සියල්ලම! 🔄
│      (TLS VPN එකකට UDP ගොඩක් පුළුවන් නැත —
│       ඒකත් encapsulation එකෙන් UDP ඇතුළට දානවා!) 📦
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **📖 IPsec terminology (GREEN — must know!):**
> ```
│
│   🟢 ENCAPSULATION = "the packet INSIDE another packet"
│      → Sinhala: "ඇතුළට ඇතුළට දැම්ම" / "කටුව ඇතුළට කටුවක් දැම්ම"
│      → Exam words: wrapping, tunneling, outer header, inner packet
│
│   🟢 📦 OUTER/OUTER HEADER = the new VPN-added header
│   🟢 📊 INNER/ORIGINAL PACKET = the real original packet (encrypted inside)
│
│   🟣 "Encapsulation" is NOT a VPN-only term!
│      🌍 IP-in-IP tunneling, GRE (Generic Routing Encapsulation),
│      🐧 VXLAN, 🔌 PPPoE — all do the same thing!
│      (Same family of idea — W7 DNS tunneling was a FORM of tunneling too!) 🎭
│    ═══════════════════════════════════════════════════════════════════
> ```

## 4.3 🔴 ② Encryption — ඇයි මේක වැදගත්?

```
   🔐 ENCRYPTION — "payload එක SCRAMBLE කරනවා!"
   ═══════════════════════════════════════════════════════════════════

   💡 Definition: "The PAYLOAD is scrambled so it CAN'T BE READ in transit."
│
│
│   📊 BEFORE (plaintext):
   ┌────────────────────────────────────────────────────────────┐
   │ 📦 Payload: "Meeting at 3pm. Project Falcon budget is $2M." │
   └────────────────────────────────────────────────────────────┘
│
│            🔐 encrypt (AES-256) 🔐
│
│            ▼
│
│   📊 AFTER (ciphertext):
   ┌────────────────────────────────────────────────────────────┐
   │ 📦 Payload: 8f#k2!xQ...mB9\$pL...3nV&y...  (gibberish)    │
   └────────────────────────────────────────────────────────────┘
│
│   🔴 "Outsiders see ONLY CIPHERTEXT!" 🔴 (Part 1 + Part 3!)
│    ═══════════════════════════════════════════════════════════════════
> ```

```
   🧒 බලන්න — REAL conversations! 🧒
   ═══════════════════════════════════════════════════════════════════

   👩‍💼 "ඔබ $2,000,000 ගැන CONFIDENTIAL message එකක්
│      WhatsApp එකේ official වගේ send කරනවා..."
│
│   ❌ NO encryption (plaintext):
│      👤 Anyone looking 👤 → 👤 can READ everything! 😱
│      (W3 lesson: plaintext in transit = DATA LEAK)
│
│   ✅ WITH encryption:
│      👤 Anyone looking 👤 → sees [8f#k2!xQ...] 🧱
│      🔑 Only someone with the KEY can read it! ✅
│
│   🟣 VPN = "end-to-end encrypted 🗣️ CHANNEL between two points"
│      W1: "Data in transit" — VPN protects it! ✅
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🔗 W3 (Cryptography) connection — exam gold! 🔗**
> ```
│
│    📅 W3 said:
│    ├── 🔐 Symmetric (AES) — same key both sides, FAST
│    │      → Used for DATA (bulk encryption of the payload!)
│    ├── 🔑 Asymmetric (RSA/ECC) — public+private, SLOW but secure key exchange
│    │      → Used for KEY EXCHANGE & AUTHENTICATION (not bulk data!)
│    ├── 🤝 Diffie-Hellman (DH) — shared secret without sharing the key!
│    │      → Used by IKE to build the tunnel (Part 8! IKE!) 🤝
│    └── 🆔 Digital certificates (PKI) — identity proof
│           → Used for VPN peer authentication (Part 4 ③! Part 6!) 📜
│
│    🎯 VPN = CRYPTOGRAPHY IN ACTION!
│       🔐 AES (sym) for data + RSA/ECDSA/DH (asym) for keys & identity
│
│    🧠 "W3 gave you the tools. W9 shows you the ASSEMBLY! 🔧"
│    ═══════════════════════════════════════════════════════════════════
> ```

## 4.4 🔴 ③ Authentication — "මොනවද කරන්නේ?!"

```
   🆔 AUTHENTICATION — "BOTH ENDS PROVE THEIR IDENTITY!"
   ═══════════════════════════════════════════════════════════════════

   💡 Definition: "Both ends PROVE their identity BEFORE the tunnel forms."
│
│
│   🤔 WHY IS THIS NEEDED? (VERY important!)
│   ┌────────────────────────────────────────────────────────────┐
│   │ 😈 MITM ATTACK RISK!                                     │
│   │                                                            │
│   │         😈 Attacker (impersonates your VPN gateway)        │
│   │            │                    │                          │
│   │   ┌────────▼────────┐   ┌───────▼────────┐                │
│   │   │  🖥️ You         │   │  🔐 Fake VPN   │                │
│   │   │  think this is  │   │  (attacker)    │                │
│   │   │  your company   │   │                │                │
│   │   └─────────────────┘   └────────────────┘                │
│   │                                                            │
│   │ 😱 Without authentication, you encrypt data to the ATTACKER!│
│   │                                                            │
│   │ ✅ With authentication, the FAKE gateway can't prove who    │
│   │    it is → handshake FAILS → tunnel never forms! 🛑        │
│   └────────────────────────────────────────────────────────────┘
│
│   🔴 "Authenticate FIRST, THEN tunnel!" — order matters! 🔴
│    ═══════════════════════════════════════════════════════════════════
> ```

```
   🆔 HOW VPN PROVES IDENTITY — 3 WAYS (Part 6 deep dive!)
   ═══════════════════════════════════════════════════════════════════

   ① 🔑 PRE-SHARED KEY (PSK)
      📜 "A SHARED SECRET — both sides already know the password"
      ✅ Simple to set up (small sites, home)
      ❌ "Hard to manage AT SCALE" (share with 500 branches? 😰)
│
│   ② 📜 CERTIFICATES (PKI-based mutual authentication)
      🆔 "STRONGER and SCALABLE"
      🔐 Each gateway proves its identity with a signed certificate
│
│   ③ 🔑 MFA (Multi-Factor Authentication)
      📱 "Add a SECOND FACTOR to remote-access logins"
      👤 something you KNOW (password) + 📱 something you HAVE (phone)
│
│   🟢 + RADIUS/AAA — "central authentication and access policies" (Part 6!)
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧠 Mutual authentication (very important exam point!):**
> ```
│
│   🆔 MUTUAL = "BOTH sides" verify each other!
│
│   ✅ YOU verify the SERVER  → "Are you really my company's VPN?"
│   ✅ SERVER verifies YOU    → "Is this really my employee?"
│
│   🔴 "BOTH ENDS PROVE THEIR IDENTITY" = MUTUAL AUTHENTICATION!
│
│   🟣 Without mutual (one-way):
│      😈 You verify the server ✅ but the server doesn't verify you ❌
│      → Anyone could connect pretending to be an employee! 😰
│
│   🟣 W8.1 connection: "RADIUS + MFA + PKI" (W8.1 P15-P16!)
│      → These EXACT mechanisms are reused for VPN! 🔄
│    ═══════════════════════════════════════════════════════════════════
> ```

## 4.5 🔵 ④ Integrity — Tampering Detection

```
   ✅ INTEGRITY — "TAMPERING කළත් DETECT කරනවා!"
   ═══════════════════════════════════════════════════════════════════

   💡 Definition: "Any TAMPERING with packets is DETECTED and REJECTED."
│
│
│   😈 THE ATTACK — Man-in-the-Middle MODIFICATION:
│   ┌────────────────────────────────────────────────────────────┐
│   │  📊 Original: "Transfer $50,000 to Acct 1234"            │
│   │                                                            │
│   │            😈 ATTACKER EDITS IT!                           │
│   │                        ▼                                   │
│   │  📊 Tampered: "Transfer $95,000 to Acct 9999"  💸💸💸   │
│   └────────────────────────────────────────────────────────────┘
│
│   🔴 ENCRYPTION ALONE DOES NOT STOP THIS! 🔴
│   ┌────────────────────────────────────────────────────────────┐
│   │ ⚠️ Important: the attacker can't READ the data,            │
│   │    but they CAN still FLIP BITS in the ciphertext!         │
│   │    → Result: garbage decrypts to garbage.                  │
│   │    → Without integrity checks you might not notice! 😱     │
│   └────────────────────────────────────────────────────────────┘
│
│   ✅ THE SOLUTION — Integrity check (Hash/HMAC/AEAD):
│   ┌────────────────────────────────────────────────────────────┐
│   │  📊 Data  +  🔏 HMAC / AEAD tag                         │
│   │  ═══════════════════════════════════════════              │
│   │  HMAC = Hash-based Message Authentication Code            │
│   │  (a HASH + a SECRET KEY — W3 revision!) 🔐              │
│   │                                                            │
│   │  Receiver recomputes the HMAC:                            │
│   │  ├── ✅ match    → data untampered → ACCEPT              │
│   │  └── ❌ mismatch → TAMPERED → REJECT! 🛑                  │
│   │                                                            │
│   │  🔴 "DETECTED and REJECTED!" 🔴                           │
│   └────────────────────────────────────────────────────────────┘
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧒 ඔබට real example එකක් දෙන්නම් — bank transfer! 🧒**
> ```
│
│   👨‍💼 You: "Transfer $50,000 to my friend's account 1234"
│      │
│      │ 🔐 VPN encrypts: [enc:8f#k...]  🔏 [HMAC:a9x2...]
│      ▼
│   😈 Attacker (MITM) on public WiFi:
│      ├── 👁️ can't read [enc:8f#k...]        ← encryption saves you! 🔐
│      ├── ✋ can't modify without breaking HMAC ← integrity saves you! ✅
│      │      └── if they try: HMAC mismatch → RECEIVER REJECTS 🛑
│      └── 😰 so they give up and move on!
│
│   🧒 "ENCRYPTION hides the message. INTEGRITY proves nobody
│      changed it. TOGETHER they're bulletproof! 🛡️"
│    ═══════════════════════════════════════════════════════════════════
> ```

## 4.6 🔴 The Result — ඔක්කොම Combine කළාම

```
   🏗️ PUTTING IT ALL TOGETHER — THE SECURE TUNNEL
   ═══════════════════════════════════════════════════════════════════

                    🔴 "BEFORE" (public WiFi, no VPN)
   ┌────────────────────────────────────────────────────────────┐
   │  🖥️ Device → 🌍 INTERNET → 😈 SNIFFER → 🏢 Server        │
   │       📊 READABLE                                        │
   │       😈 can read, can MODIFY                             │
   │       ❌ NO identity proof                                │
   │       ❌ NO tamper detection                              │
   └────────────────────────────────────────────────────────────┘
│
│                    ✅ "AFTER" (WITH VPN)
   ┌────────────────────────────────────────────────────────────┐
   │  🖥️ Device                                                │
   │    🆔 [Auth: prove identity ✅]                            │
   │    🔐 [Encrypt: payload scrambled ✅]                     │
   │    📦 [Encapsulate: wrapped in outer packet ✅]           │
   │    🔏 [Integrity: HMAC tag attached ✅]                   │
   │         │                                                 │
   │         └──🔐════════🔐═══════════🔐  TUNNEL 🌍           │
   │                   │                                       │
   │              😈 sees: [XXXXX...] — useless! 🧱            │
   │                   │                                       │
   │    🔐 VPN GATEWAY                                       │
   │    🔏 [Verify HMAC → no tampering ✅]                     │
   │    🔓 [Decrypt ✅]  → forward to internal network          │
   │         │                                                 │
   │         ▼                                                 │
   │    🏢 Server: receives ORIGINAL, INTACT, AUTHENTIC data ✅ │
   └────────────────────────────────────────────────────────────┘
│
│   🔴 "RESULT: a secure 'TUNNEL' built over an INSECURE
│       PUBLIC NETWORK!" 🔴
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🔴 4 Points — EXACT source wording (slide 6):**
> 🔴 *"**Encapsulation**: the original packet is placed **inside a new outer packet**."*
> 🔴 *"**Encryption**: the payload is scrambled so it **can't be read** in transit."*
> 🔴 *"**Authentication**: **both ends prove their identity** before the tunnel forms."*
> 🔵 *"**Integrity**: any **tampering** with packets is **detected and rejected**."*
> 🔴 *"**Result**: a secure '**tunnel**' built over an **insecure public network**."*

> 🧠 **🎓 Exam-ready summary table:**
> | 🟢 Element | 🟢 What it does | 🟢 If missing → |
> |---|---|---|
> | 📦 **Encapsulation** | wraps packet in outer header | Internet can't route private IPs ❌ |
> | 🔐 **Encryption** | scrambles payload | 😈 reads everything in transit ❌ |
> | 🆔 **Authentication** | both ends prove identity | 😈 MITM impersonation ❌ |
> | ✅ **Integrity** | detects tampering | 😈 silent data modification ❌ |
│
│   🧠 Mnemonic: **"E-E-A-I"** = **E**ncapsulation, **E**ncryption,
>      **A**uthentication, **I**ntegrity
│    🏃 "EEAI කියන්නම ඇඳගන්න! Easy-Exam-Always-Important!"
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 5: 🔀 Remote-Access vs. Site-to-Site

> ### 🔴 **"Two types of VPN — REMOTE-ACCESS (one user) and SITE-TO-SITE (whole networks)."**
> 🔴 **"This is THE most commonly asked VPN comparison in exams!"**

## 5.1 🔴 Quick Comparison (exam table!)

```
   🔀 REMOTE-ACCESS vs SITE-TO-SITE — SIDE BY SIDE
   ═══════════════════════════════════════════════════════════════════

   📱 REMOTE-ACCESS VPN              🏢 SITE-TO-SITE VPN
   ═══════════════════════════       ═══════════════════════════
   👤 Connects ONE USER            🏢 Connects WHOLE NETWORKS
      to a network                    
│
│   💻 Client software ON           🔐 Gateway-to-gateway
      the DEVICE                    
│
│   ⏱️ On-demand (connect when       🔄 ALWAYS ON (permanent!)
      needed)                      
│
│   🎯 Ideal for REMOTE &           🎯 Ideal for LINKING OFFICES
      MOBILE staff                 
│
│   📝 Example: WORK-FROM-HOME     📝 Example: HQ ↔ BRANCH
│
   ═══════════════════════════════════════════════════════════════════
> ```

| 🟢 Dimension | 📱 **Remote-Access** | 🏢 **Site-to-Site** |
|---|---|---|
| 🟢 **Connects** | 👤 one **user** | 🏢 whole **networks** |
| 🟢 **Software location** | 💻 **client on the device** | 🔐 gateway-to-gateway (no user client) |
| 🟢 **Connection style** | ⏱️ on-demand, when needed | 🔄 **always on**, permanent |
| 🟢 **Ideal for** | 🎯 remote & mobile staff | 🎯 linking offices |
| 🟢 **Example** | 📝 work-from-home | 📝 HQ + branch |
| 🟢 **Users need VPN software?** | ✅ **YES** | ❌ **NO** |
| 🟢 **Scales with** | 👥 number of users | 🏬 number of sites |

> 🎓 **🔴 Exact source wording (slide 7):**
> 📱 **Remote-access VPN**: *"Connects **one user** to a network"* • *"**Client software** on the device"* • *"Ideal for **remote & mobile** staff"* • *"Example: **work-from-home**"*
> 🏢 **Site-to-site VPN**: *"Connects **whole networks**"* • *"**Gateway-to-gateway**, always on"* • *"Ideal for **linking offices**"* • *"Example: **HQ branch**"*

## 5.2 Visual Side-by-Side

```
   📱 REMOTE-ACCESS                        🏢 SITE-TO-SITE
   ════════════════════                    ════════════════════

   👤👤👤                                  🏢━━━━━━━━━━🏢
   Each user has                          HQ ═══🔐═══ 🏬
   their OWN tunnel                             Branch
        │  │  │
        ▼  ▼  ▼
   💻💻💻 (clients)
        │  │  │
        └┬─┴─┬─┘
         │   │
   🔐════╪═══╪════🔐   tunnels (one per user)
         │   │
      🌍 │   │ 🌍
   🔐 [GATEWAY] 🔐   ← ONE gateway
         │
      🏢 Corporate LAN
   ────────────────────────────────────────────────────────────
   🎯 "1 user → 1 network"                🎯 "network → network"
   🔑 100 users = 100 tunnels             🔑 100 users = SAME tunnel!
   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧒 ඔබටම differentiate කරන්න ඉගෙනගන්න — ලේඛන ක්‍රමය:**
> ```
│
│   📝 EXAM QUESTION: "Remote-access vs Site-to-site?"
│
│   ✅ STEP 1: WHO initiates?
│      📱 Remote: a PERSON (user) connects
│      🏢 Site-to-site: GATEWAYS connect automatically
│
│   ✅ STEP 2: WHO needs software?
│      📱 Remote: the USER's device needs a client
│      🏢 Site-to-site: NO user software (transparent!)
│
│   ✅ STEP 3: WHEN is it up?
│      📱 Remote: WHEN THE USER NEEDS IT (on-demand)
│      🏢 Site-to-site: 24/7 ALWAYS ON
│
│   ✅ STEP 4: WHAT does it connect?
│      📱 Remote: a DEVICE → a network
│      🏢 Site-to-site: a NETWORK → a network
│
│   🎓 "Person needs client & connects on-demand?
│       = REMOTE-ACCESS! 🔑
│       Network connects to network automatically?
│       = SITE-TO-SITE! 🏢"
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧒 ඔබට real-life analogies (memory වෙන්න!):**
> ```
│
│   📱 REMOTE-ACCESS = 🏠 "ඔබ HOME එකෙන් OFFICE එකට PHONE
│      කරනවා" — ඔබ personally dial කරනවා, ඔබට
│      phone app එක use කරන්න ඕන! 📞
│
│   🏢 SITE-TO-SITE = 🚇 "ඔබ ගෙදර ඉඳන් තව office එකකට
│      යනවා" — ඒකට door එකක් තියනවා (permanent),
│      ඔබ personal app එකක් use කරන්න ඕන නැත! 🚪
│
│   🧒 Both = SECURE TUNNEL, but "who uses it" differs!
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧒 W1 connection — why this matters (Security POINT!):**
> ```
│
│   🔒 DIFFERENT RISK PROFILES:
│
│   📱 Remote-Access (higher risk!):
│      😈 Users work from UNCONTROLLED devices
│         (personal laptops, cafés, home networks) ☕
│      😈 Much BIGGER user population
│      😈 One stolen laptop = compromised tunnel
│      ✅ → needs MFA, EDR, patching discipline (Part 9 best practices!)
│
│   🏢 Site-to-Site (lower risk):
│      ✅ Gateway devices are PHYSICALLY CONTROLLED
│      ✅ Always managed by IT
│      ✅ Consistent config
│      ⚠️ But if ONE gateway falls → whole tunnel fails
│
│   🟣 "This is WHY remote-access needs STRICTER auth (Part 6): 🔐"
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 6: 📱 Remote-Access VPN — Deep Dive

> ### 🔴 **"A SINGLE USER'S DEVICE tunnels into the corporate network from ANYWHERE."**
> ### 🔴 **"The user gets a SECURE CONNECTION as if SITTING INSIDE the office."**

## 6.1 The Flow (source diagram!)

```
   📱 REMOTE-ACCESS VPN — THE FLOW
   ═══════════════════════════════════════════════════════════════════

   👤 Remote user
   ┌─────────────────────┐
   │ 💻 laptop / phone   │  ← the DEVICE (travelling!)
   └──────────┬──────────┘
              │
              │ 🔐 VPN client  (software ON the device)
              │    ⚙️ encrypt + encapsulate
              │ 📦 build the tunnel
              │
   ═══════════▼═══════════════════════════════════════════
   🔐           ENCRYPTED TUNNEL (over public internet)   🌍
   ═══════════════════════════════════════════════════════
              │
              │ 🔐 VPN gateway
              │    🆔 AUTHENTICATES  ← "who are you?"
              │    🔓 decrypt
              │
              ▼
   ┌───────────────────────────────┐
   │ 🏢 Corporate LAN             │
   │    📁 internal apps ✅        │
   │    🗄️ internal DB ✅          │
   │    📧 internal mail ✅        │
   └───────────────────────────────┘
│
│   🔴 "As if SITTING INSIDE the office!" 🔴
   ═══════════════════════════════════════════════════════════════════
> ```

## 6.2 Step by Step

```
   📱 STEP-BY-STEP — ඔබ ඉඳන් ඉන්නේ Home එකේ! 🏠
   ═══════════════════════════════════════════════════════════════════

   ① 🏠 You open your laptop at home
      ☕ Connected to home WiFi (or a café!)
│
│   ② 💻 You click the VPN client and LOG IN
      👤 username + 🔑 password
      📱 + MFA code (Part 6 — modern practice!)
│
│   ③ 🆔 The VPN GATEWAY AUTHENTICATES you
      ❌ Wrong credentials → connection REJECTED 🛑
      ✅ Correct → tunnel forms
│
│   ④ 🔐 Tunnel established
      ┌────────────────────────────────────────┐
      │ 🔒 All your traffic is now ENCRYPTED    │
      │ 📦 and travels via the secure tunnel   │
      │ 🌍 Even on public WiFi! ✅              │
      └────────────────────────────────────────┘
│
│   ⑤ 🏢 You work normally
      ├── 📁 open the internal file share
      ├── 🗄️ query the internal database
      ├── 📧 send internal email
      └── 💻 join an internal meeting
│
│   ⑥ 🔚 You disconnect when done
      🔴 "On-demand" — the tunnel exists only while needed!
│
│   ═══════════════════════════════════════════════════════════════════
> ```

## 6.3 📊 What You Can & Cannot Do

```
   📊 WITH REMOTE-ACCESS VPN
   ═══════════════════════════════════════════════════════════════════

   ✅ CAN DO:                              ❌ CANNOT DO:
   ├── 📁 Access internal file shares      ├── 🌐 Access normal public
   ├── 🗄️ Reach internal databases            │    websites VIA the
   ├── 📧 Use internal mail                  │    tunnel (if split-tunnel!)
   ├── 🖥️ Reach internal admin panels        ├── 🔓 Bypass corporate
   └── 💻 Use internal apps                  │    web filtering
│
│   🔐 Everything travels through the       🌍 (public internet traffic
│   encrypted tunnel                         goes DIRECT unless
│   🆔 Only AUTHORISED users can connect     full-tunnel — Part 8!)
   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🔴 Key points — EXACT source wording (slide 8):**
> 🔴 *"A **single user's device** tunnels into the corporate network **from anywhere**."*
> 🔴 *"**Encrypted tunnel**" between user device and network.*
> 🔴 *"**VPN client** on the device."*
> 🔴 *"**VPN gateway authenticates**."*
> 🔴 *"**Corporate LAN** — internal apps."*
> 🔴 *"The user gets a **secure connection as if sitting inside the office**."*

> 🟣 **🧒 ඔබට real scenarios (ඔබේ life එකෙන්ම! 🧒):**
> ```
│
│   👩‍💻 Scenario 1: WFH
│      "ඔබ home එකෙන෉ uni portal එකට marks check කරන්න
│       connect වෙනවා, ඒත් campus network එකට
│       access කරන්න බැරි! හෝ office එකේ file
│       share එකට ඕන!" 🏢
│      ✅ VPN connect කරලා — ඔබ ඉඳන් office එකේ ඉන්නවා වගේ!
│
│   👨‍💼 Scenario 2: Business travel
│      "Client meeting එකකට Singapore ගියා. Hotel
│       WiFi 😱 ඒත් confidential proposal එක
│       අතට send කරන්න ඕන!" ✈️
│      ✅ VPN on → අනිත් people ට කියන්න බැරි! 🔐
│
│   🧒 "VPN = MOBILE OFFICE IN YOUR POCKET! 🎒"
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **⚠️ Important caveat (exam-worthy!):**
> ```
│
│   🔴 REMOTE-ACCESS IS NOT RISK-FREE!
│
│   ⚠️ LIMITS of the protection:
│   ├── 🖥️ Malware on your device → still active
│   │      (VPN doesn't scan for viruses! AV/EDR does — W8.2 Part 7! 💻)
│   ├── 🕵️ VPN hides network location, but METADATA can leak
│   │      (W7 traffic analysis! W3 k-anonymity! 🔍)
│   ├── 🏠 Home network may be INSECURE
│   │      (Your neighbour could sniff your HOME router! 😱)
│   └── 🧑‍🤝‍🧑 Physical security risks still exist
│          (Shoulder surfing! W2! 👀)
│
│   🟢 "VPN protects DATA IN TRANSIT only — not the device,
│      not the data at rest, not what you download!" 🔍
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 7: 🏢 Site-to-Site VPN — Deep Dive

> ### 🔴 **"TWO GATEWAYS form a PERMANENT tunnel — users need NO VPN client."**
> ### 🔴 **"Branch and HQ behave as ONE private network ACROSS the public internet."**

## 7.1 The Flow (source diagram!)

```
   🏢 SITE-TO-SITE VPN — THE FLOW
   ═══════════════════════════════════════════════════════════════════

   🏢 Office A                    🌍 INTERNET                    🏢 Office B
   ┌──────────────┐                                          ┌──────────────┐
   │ branch LAN   │                                          │ HQ LAN       │
   │ 👥 staff     │                                          │ 👥 staff     │
   │ 📦 local POS │                                          │ 📁 ERP       │
   └──────┬───────┘                                          └──────▲───────┘
          │                                                         │
   ┌──────┴───────┐   ════════════════════════════════   ┌──────────┴─────────┐
   │ 🔐 Gateway A │   🔐   PERMANENT TUNNEL (always on)  │ 🔐 Gateway B      │
   │ ⚙️ ENCRYPTS  │══════════════════════════════════════│ 🔓 DECRYPTS       │
   └──────────────┘                                          └────────────────────┘
│
│   🔴 "Users need NO VPN client — it's TRANSPARENT! 🏢"
   ═══════════════════════════════════════════════════════════════════
> ```

## 7.2 Step by Step

```
   🏢 STEP-BY-STEP — HQ ↔ BRANCH
   ═══════════════════════════════════════════════════════════════════

   ① 🔐 Gateways AUTHENTICATE each other
      🆔 "Is this really my HQ gateway?" (certificates/PSK — Part 6!)
      📍 Once at setup, then remembered ✅
│
│   ② 🤝 Tunnel BUILDS automatically
      🔴 "PERMANENT" = always on, no manual action!
      ⏱️ Traffic flows 24/7 whenever needed
│
│   ③ 📤 Branch staff opens the HQ ERP
      ├── 👨‍💼 Kandy accountant wants HQ's payroll data
      └── 🎯 He types the normal internal address!
│
│   ④ 🔐 Gateway A ENCRYPTS
      📦 The request is wrapped + encrypted automatically
│
│   ⑤ 🌍 Across the public internet
      😈 outsiders see only ciphertext! 🧱
│
│   ⑥ 🔓 Gateway B DECRYPTS
      📦 Unwraps, decrypts, forwards to the HQ LAN
│
│   ⑦ ✅ HQ system responds — same path in reverse
│
│   🏢 Result: "AS IF both offices were on the SAME LAN cable!"
   ═══════════════════════════════════════════════════════════════════
> ```

## 7.3 🔴 The Big Advantage — TRANSPARENCY

```
   🏢 THE KILLER FEATURE: USERS DON'T KNOW A VPN IS THERE!
   ═══════════════════════════════════════════════════════════════════

   👨‍💼 Branch employee's experience:
   ┌────────────────────────────────────────────────────────────┐
   │                                                            │
   │   💻 He opens:  https://erp.hq.company.local/reports       │
   │                                                            │
   │   🤔 "Same as if I were sitting in Colombo HQ!"            │
   │                                                            │
   │   ❌ No VPN client to install                               │
   │   ❌ No VPN password to type                                │
   │   ❌ No awareness of any tunnel                             │
   │                                                            │
   │   🔐 The gateways do EVERYTHING automatically               │
   │                                                            │
   └────────────────────────────────────────────────────────────┘
│
│   📱 vs 🏢 SIDE BY SIDE:
│   ┌──────────────────────┬──────────────────────────────────┐
│   │ 📱 Remote-access     │ 🏢 Site-to-site                   │
│   ├──────────────────────┼──────────────────────────────────┤
│   │ 👤 USER does it      │ 🔐 GATEWAY does it                │
│   │ 💻 Client installed  │ ❌ No client needed                │
│   │ 🔑 User authenticates│ 🆔 Gateway authenticates          │
│   │ ⏱️ On-demand         │ 🔄 Always on                      │
│   │ 👁️ User is AWARE     │ 🏢 TRANSPARENT to users           │
│   └──────────────────────┴──────────────────────────────────┘
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🔴 Key points — EXACT source wording (slide 9):**
> 🔴 *"**Two gateways** form a **permanent tunnel** — users need **no VPN client**."*
> 🔴 *"**Office A** — branch LAN — **Gateway A** **encrypts**."*
> 🔴 *"**Internet** — **tunnel**."*
> 🔴 *"**Gateway B** **decrypts** — **Office B** — HQ LAN."*
> 🔴 *"Branch and headquarters **behave as one private network** across the public internet."*

> 🟣 **🧒 ඔබට real scenarios (ඔබේ Sri Lanka context එකෙන්ම! 🇱🇰):**
> ```
│
│   🏢 Scenario 1: Bank branches
│      "🏦 මාතර බැංකුවේ branch එකක counter system
│       ඉඳන් HQ system එකට transaction send කරනවා.
│       ඒක කොයි වෙන්නේ? Site-to-site VPN! 🔐
│       Customer ට ඒක invisible — bank ඒක 'ඔබේ ඇතුළේම' feel කරනවා."
│
│   🏥 Scenario 2: Hospital chain
│      "🏥 Colombo hospital එකේ lab results Kandy
│       clinic එකේ doctor ට real-time පෙන්වන්න ඕන.
│       Site-to-site VPN එකකින් patient records
│       safe විදියට share කරනවා! 🏥🔐"
│
│   🏬 Scenario 3: Retail chain
│      "🛒 Fashion chain එකක 12 stores එකක stock
│       system එකක් තියෙනවා. දෙන්නමත්
│       POS system update ගන්න Site-to-site VPN use කරනවා!"
│
│   🧒 "Sri Lanka එකේ මේ pattern එක ගොඩක් පුළුවන් දකින්න පුළුවන්! 🇱🇰"
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **⚠️ Site-to-site downsides (mention for full marks!):**
> ```
│
│   ⚠️ CONS of site-to-site:
│   │
│   ① 🏢 Requires GATEWAY HARDWARE/SOFTWARE at each site
│      💰 Small branch → VPN router cost might not be worth it!
│   │
│   ② 🔧 If the tunnel FAILS, ALL inter-office access stops
│      😱 Single point of failure per site!
│   │
│   ③ 🔍 COARSE ACCESS CONTROL
│      🔴 "Once connected, users often reach the WHOLE network!"
│         (This is the lecture's LIMITATION in Part 10! → ZTNA fixes it!) 🛡️
│   │
│   ④ ⏱️ Not for mobile users
│      📱 Someone travelling in a taxi can't join a site-to-site tunnel!
│      → Need remote-access for that (Part 6!) 🚕
│   │
│   🧠 "Big orgs use BOTH: 🏢 site-to-site for branches
│      + 📱 remote-access for mobile staff!" 💼
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🧠 **🎯 Exam-ready comparison (write this from memory!):**
> | 🟢 Question | 📱 Remote-access | 🏢 Site-to-site |
> |---|---|---|
> | 🟢 **What connects?** | 👤 a device | 🏢 a network |
> | 🟢 **Who is authenticated?** | 👤 the user | 🔐 the gateway |
> | 🟢 **Client software?** | ✅ yes, on the device | ❌ no |
> | 🟢 **Availability** | ⏱️ on demand | 🔄 permanent |
> | 🟢 **Best for** | 🏠 WFH / mobile | 🏬 linking offices |
> | 🟢 **Access scope** | 🎯 specific resources | 🔴 often whole network |
│
│   🧠 Mnemonic: **"R = Remote worker, one person, on-demand"**
│                  **"S = Site, silent, seamless, always"** 🔇
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 8: 🔐 VPN Protocols

> ### 🔴 **"THREE protocol families: IPsec, SSL/TLS, and WireGuard."**
> 🔴 **"This is the 'PROTOCOLS' section of the lecture!"**

## 8.1 The Three Families (source slide!)

```
   🔐 VPN PROTOCOLS — THE BIG THREE! 🔐
   ═══════════════════════════════════════════════════════════════════

   ① 🔒 IPsec
      🟢 "NETWORK-LAYER STANDARD"
      📍 OSI Layer 3
      🏢 The classic, most-deployed VPN protocol
│
│   ② 🔓 SSL / TLS
      🟢 "RUNS OVER HTTPS"
      📍 Layer 4/5 (inside TLS)
      🌍 Passes firewalls easily (looks like normal web traffic!)
│
│   ③ ⚡ WireGuard
      🟢 "MODERN & FAST"
      📍 Layer 3
      🚀 Newest, leanest, simplest
│
│   ═══════════════════════════════════════════════════════════════════
> ```

| 🟢 Protocol | 🟢 Layer | 🟢 Runs over | 🟢 Character |
|---|---|---|---|
| 🔒 **IPsec** | 🟢 **network layer (L3)** | 🟢 directly over IP | 🟢 the standard, widely supported |
| 🔓 **SSL/TLS** | 🟢 above TCP/443 | 🟢 **HTTPS** | 🟢 passes firewalls, little client needed |
| ⚡ **WireGuard** | 🟢 network layer (L3) | 🟢 UDP | 🟢 modern, fast, simple |

> 🎓 **🔴 Exact source wording (slide 10):**
> 🔒 *"**IPsec** — **network-layer standard**."*
> 🔓 *"**SSL / TLS** — **runs over HTTPS**."*
> ⚡ *"**WireGuard** — **modern & fast**."*

> 🟣 **🧒 ඔබට මේක visually තේරුම්ගන්න (OSI layers — W1/W3!):**
> ```
│
│    🏢 OSI / TCP-IP STACK — where each protocol lives
│
│    ┌─────────────────────────────────────────────┐
│    │ 7 Application    📧 HTTP, HTTPS             │  ← 🔓 SSL/TLS lives HERE
│    │                  (TLS is HTTP's security)   │     (runs INSIDE HTTPS!)
│    ├─────────────────────────────────────────────┤
│    │ 6 Presentation   📜 encryption layer        │
│    ├─────────────────────────────────────────────┤
│    │ 5 Session        🔗 connection management  │
│    ├─────────────────────────────────────────────┤
│    │ 4 Transport      🚚 TCP / UDP              │
│    ├─────────────────────────────────────────────┤
│    │ 3 Network        🌐 IP, ICMP, ARP          │  ← 🔒 IPsec lives HERE
│    │                                             │     ⚡ WireGuard too!
│    ├─────────────────────────────────────────────┤
│    │ 2 Data link      🔗 Ethernet, WiFi         │
│    ├─────────────────────────────────────────────┤
│    │ 1 Physical       💡 cables, radio          │
│    └─────────────────────────────────────────────┘
│
│    🔴 IPsec = "NETWORK-LAYER standard" (L3) — encrypts at the PACKET level!
│    🔴 SSL/TLS = "RUNS OVER HTTPS" (App layer) — encrypts the SESSION!
│
│    🟣 "Both achieve the same GOAL (secure tunnel) but at DIFFERENT layers!"
│    ═══════════════════════════════════════════════════════════════════
> ```

## 8.2 🟣 Why the Layer Difference Matters (W1!)

```
   🧒 "L3 (IPsec) vs HTTPS (SSL/TLS) — REAL difference ද?"
   ═══════════════════════════════════════════════════════════════════

   🔒 IPsec (L3):
│
│    📊 Your packet: [L3 IP hdr][L4 TCP][data]
│                    ↓
│    🔐 IPsec: [L3 IP][🆕 ESP hdr][🔐 encrypted data][🔏 trailer]
│              ↑ encrypts EVERYTHING inside — ALL protocols!
│
│    ✅ Encrypts ANY protocol (TCP, UDP, ICMP, SMB, anything)
│    ❌ BUT: some firewalls BLOCK non-standard protocols ❌
│
│
│   🔓 SSL/TLS (over HTTPS):
│
│    📊 Your packet: [L3][L4][🆕 TLS hdr][🔐 app data]
│                                     ↑
│                     only the APPLICATION data is encrypted
│                     (outer headers still visible)
│
│    ✅ Uses TCP 443 → looks like NORMAL web browsing → firewalls allow it ✅
│    ✅ Often needs LESS client software ("little client needed"!)
│    ❌ BUT: can't carry arbitrary protocols (e.g. UDP-heavy VoIP/gaming)
│
│
│   🎯 SIMPLE SUMMARY:
│   ┌────────────────────────────────────────────────────────┐
│   │ 🔒 IPsec   = "PROTOCOL-agnostic, L3, powerful"          │
│   │             but firewalls may block it                  │
│   │                                                        │
│   │ 🔓 SSL/TLS = "HTTPS-compatible, passes firewalls"     │
│   │             but app-layer, less protocol flexibility    │
│   │                                                        │
│   │ ⚡ WireGuard= "modern fast, but fewer enterprise features"│
│   └────────────────────────────────────────────────────────┘
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧒 Comparison with W8.1 (no repeat කරන්න, connect කරන්න!):**
> ```
│
│    📅 W8.1 gave a HIGH-LEVEL comparison:
│       "IPsec = network layer, strong, more complex"
│       "SSL/TLS = app layer, web-friendly, easier"
│       (see Week 8.1 Part 5-6)
│
│    📅 W9 (TODAY) gives the DEPTH:
│       🔒 IPsec's components: ESP, AH, IKE (next Part 9!)
│       🔓 SSL/TLS's variants: OpenVPN (Part 10!)
│       ⚡ WireGuard's modern approach (Part 10!)
│
│    💡 "W8.1 = WHAT protocols exist. W9 = HOW they work internally!"
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧒 Which one should YOU use? (practical guidance):**
> ```
│
│   📋 DECISION GUIDE:
│   ┌────────────────────────────────────────────────────────┐
│   │ 🤔 "Corporate site-to-site between offices?"            │
│   │    → 🔒 IPsec (industry standard)                      │
│   │                                                        │
│   │ 🤔 "Remote worker through a picky firewall?"            │
│   │    → 🔓 SSL/TLS (HTTPS disguise!)                      │
│   │                                                        │
│   │ 🤔 "Need raw speed, small/simple setup, modern?"        │
│   │    → ⚡ WireGuard                                      │
│   │                                                        │
│   │ 🤔 "Legacy/old system (DON'T use!)"                     │
│   │    → 🚫 PPTP, old L2TP (WEAK! see Part 10!)            │
│   └────────────────────────────────────────────────────────┘
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 9: 🔒 IPsec in Depth

> ### 🔴 **"IPsec = THE most important VPN protocol family to memorise."**
> ### 🔴 **"TWO modes: TRANSPORT (host-to-host) and TUNNEL (gateway-to-gateway)."**
> ### 🔴 **"Common use: the BACKBONE of most site-to-site VPNs."**

## 9.1 The Three IPsec Components

```
   🔒 IPsec — 3 COMPONENTS YOU MUST KNOW! 🔒
   ═══════════════════════════════════════════════════════════════════

   ① 🔐 ESP — Encapsulating Security Payload
      🔴 "ENCRYPTS the DATA!"
      ✅ confidentiality + integrity + anti-replay
      🏢 Most commonly used (it's the one doing the work!)
│
│   ② 🔏 AH — Authentication Header
      🔵 "INTEGRITY and ORIGIN, but NO ENCRYPTION!"
      ⚠️ Protects authenticity + integrity only
      ❌ No confidentiality (data readable!)
│
│   ③ 🤝 IKE — Internet Key Exchange
      🔴 "NEGOTIATES KEYS and BUILDS the TUNNEL!"
      🔑 Agrees on algorithms, exchanges keys, sets up the SA
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🔴 EXACT source wording (slide 11):**
> 🔴 *"**ESP**: Encapsulating Security Payload — **encrypts the data**."*
> 🔵 *"**AH**: Authentication Header — **integrity and origin, but no encryption**."*
> 🔴 *"**IKE**: Internet Key Exchange **negotiates keys and builds the tunnel**."*
> 🔴 *"Two modes: **transport (host-to-host)** and **tunnel (gateway-to-gateway)**."*
> 🔴 *"Common use: the **backbone of most site-to-site VPNs**."*

## 9.2 🔴 ① ESP — the Workhorse

```
   🔐 ESP — Encapsulating Security Payload
   ═══════════════════════════════════════════════════════════════════

   🔴 "ENCRYPTS the DATA!" 🔴
│
│   📦 ESP PACKET STRUCTURE (tunnel mode):
│   ┌────────────────────────────────────────────────────────────┐
│   │ 🌐 New IP header (routers see this — to route the packet)   │
│   ├────────────────────────────────────────────────────────────┤
│   │ 🔐 ESP HEADER                                           │  ← encryption
│   │    ├── SPI (Security Parameters Index) — which SA?        │     parameters
│   │    └── Sequence number — anti-replay protection 🔁         │
│   ├────────────────────────────────────────────────────────────┤
│   │ 🔒 ENCRYPTED PAYLOAD  (original IP hdr + TCP + data)     │  ← 🔐 CONFIDENTIALITY!
│   │                                                            │
│   │    ┌────────────────────────────────────────────────┐     │
│   │    │ 🌐 Original IP hdr  ← also encrypted! 🔒         │     │
│   │    │ 🔌 TCP/UDP header    ← also encrypted! 🔒        │     │
│   │    │ 📦 Data              ← also encrypted! 🔒        │     │
│   │    │ 🔏 Integrity check   ← also encrypted! 🔒        │     │
│   │    └────────────────────────────────────────────────┘     │
│   ├────────────────────────────────────────────────────────────┤
│   │ 🔏 ESP TRAILER                                         │
│   │    ├── Integrity check (detects tampering ✅)             │
│   │    └── Padding                                         │
│   └────────────────────────────────────────────────────────────┘
│
│   🔴 "The WHOLE inner packet is encrypted — even the headers!" 🔴
│    ═══════════════════════════════════════════════════════════════════
> ```

```
   🔐 ESP — 3 PROTECTIONS (GIVE THE FULL PICTURE!)
   ═══════════════════════════════════════════════════════════════════

   ✅ ① CONFIDENTIALITY → 🔐 encryption (payload scrambled)
      😈 Eavesdropper sees nothing
│
│   ✅ ② INTEGRITY → 🔏 integrity check / AEAD tag
      😈 Tampering detected → packet REJECTED
│
│   ✅ ③ ANTI-REPLAY → 🔁 sequence numbers
      😈 Attacker cannot capture & re-inject old packets
│
│   🟣 "ESP gives you confidentiality AND integrity — the full package!"
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧒 Anti-replay explained (exam favourite!):**
> ```
│
│   😈 REPLAY ATTACK (W1 principle — a form of masquerade!):
│   ┌────────────────────────────────────────────────────────────┐
│   │  Original:  "Transfer $1,000"  (packet #500)              │
│   │                                                            │
│   │  😈 Attacker COPIES packet #500 and sends it 10 times!    │
│   │      → Server executes 10 transfers!! 💸💸💸             │
│   └────────────────────────────────────────────────────────────┘
│
│   ✅ ESP FIX: every packet has a SEQUENCE NUMBER 🔁
│      ├── Packet #500 accepted (first time)
│      ├── Packet #500 again → REJECTED! (already seen) 🛑
│      └── Packet #501 next → accepted ✅
│
│   🧒 "Sequence number = one-time ticket! 🎫 පමණක් එක පාරකට!"
│    ═══════════════════════════════════════════════════════════════════
> ```

## 9.3 🔵 ② AH — the Odd One Out

```
   🔏 AH — Authentication Header
   ═══════════════════════════════════════════════════════════════════

   🔵 "INTEGRITY and ORIGIN, but NO ENCRYPTION!" 🔵
│
│   ⚠️ AH PROVIDES:
│   ├── ✅ INTEGRITY (data not tampered)
│   ├── ✅ AUTHENTICITY (origin verified — no spoofing)
│   └── ❌ NO CONFIDENTIALITY (data is READABLE!) 😱
│
│   📊 AH PACKET:
│   ┌────────────────────────────────────────────────────────────┐
│   │ 🌐 IP header ← ⚠️ NOT modified by AH                       │
│   │ 🔏 AH header: ICV (Integrity Check Value)                 │
│   │ 📦 Payload  ← ⚠️ PLAINTEXT — anyone can READ it! 😱        │
│   └────────────────────────────────────────────────────────────┘
│
│   😱 So why does AH exist at all?
│   ├── 🛡️ Some very old environments need origin authentication
│   ├── 🛡️ Protects the IP HEADER itself (which ESP can't!)
│   └── 📜 Historical (defined in older IPsec specs)
│
│   🔴 MODERN REALITY: AH is RARELY used!
│      ESP is preferred because AH gives NO confidentiality. 🏆
│   ═══════════════════════════════════════════════════════════════════
> ```

```
   🔴 ESP vs AH — THE CRITICAL COMPARISON! 🔴
   ═══════════════════════════════════════════════════════════════════

   ┌────────────────┬──────────────────────┬──────────────────────┐
   │ 🟢 Feature     │ 🔐 ESP                │ 🔏 AH                 │
   ├────────────────┼──────────────────────┼──────────────────────┤
   │ 🟢 Confidentiality│ ✅ YES (encrypts)   │ ❌ NO                 │
   │ 🟢 Integrity      │ ✅ YES              │ ✅ YES                │
   │ 🟢 Authentication │ ✅ YES              │ ✅ YES                │
   │ 🟢 Anti-replay    │ ✅ YES              │ ✅ YES                │
   │ 🟢 Encrypts hdrs  │ ✅ YES              │ ❌ NO (hdr visible)   │
   │ 🟢 NAT-T friendly │ ⚠️ tricky (adds UDP  │ ✅ better (no extra   │
   │                   │    4500 port)       │    port)              │
   │ 🟢 Modern usage   │ ✅ MOST COMMON      │ ❌ RARE               │
   └────────────────┴──────────────────────┴──────────────────────┘
│
│   🔴 KEY EXAM LINE: "ESP encrypts. AH only authenticates."
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧒 "ඇයි ESP ට tunnel mode එකේ extra port එකක් ඕන?" (NAT-T question!)**
> ```
│
│   😈 THE PROBLEM:
│   ┌────────────────────────────────────────────────────────────┐
│   │ 🖥️ Your device  [NAT router]  🌍        🏢 Company        │
│   │  10.0.0.5  →  203.0.113.7  →  →  →  →  198.51.100.2     │
│   │                                                            │
│   │ ⚠️ NAT CHANGES the source port!                             │
│   │    ESP normally uses IP protocol 50 —                     │
│   │    many NAT routers & firewalls BLOCK that! 🚫              │
│   └────────────────────────────────────────────────────────────┘
│
│   ✅ NAT-T (NAT Traversal) SOLUTION:
│   ┌────────────────────────────────────────────────────────────┐
│   │ 🆕 Wrap ESP inside UDP port 4500!                          │
│   │                                                            │
│   │ [IP][UDP 4500][🔐 ESP packet]                              │
│   │      ↑ looks like normal HTTPS-ish traffic                │
│   │      ↑ passes firewalls & NAT devices ✅                   │
│   │                                                            │
│   │ 🟢 "that's why you'll see 500/4500 in VPN configs"         │
│   └────────────────────────────────────────────────────────────┘
│   ═══════════════════════════════════════════════════════════════════
> ```

## 9.4 🔴 ③ IKE — the Negotiator

```
   🤝 IKE — Internet Key Exchange
   ═══════════════════════════════════════════════════════════════════

   🔴 "NEGOTIATES KEYS and BUILDS the TUNNEL!" 🔴
│
│   🧒 Analogy: "ඔබ, ඔබේ මිතුර නව වීදුරුව වෙනුවට
│      ගොඩනැගන්න කලින් AGREE කරනවා:
│      🔧 'අපි concrete ද, wood ද?'
│      🔑 'කීය key ද?'
│      📏 'කොච්චර height ද?'
│      ඊට පස්සේ BUILD කරනවා! 🏗️"
│
│   IKE = that AGREEMENT phase! 🤝
│    ═══════════════════════════════════════════════════════════════════
> ```

```
   🤝 WHAT IKE ACTUALLY DOES (3 JOBS!)
   ═══════════════════════════════════════════════════════════════════

   ① 🆔 AUTHENTICATE the peers
      📜 certificates or 🔑 pre-shared keys
      "Proving we're really who we say we are"
│
│   ② 🔐 NEGOTIATE algorithms
      "Which encryption? Which hash? Which DH group?"
      ┌──────────────────────────────────────────────────────┐
      │ 🤝 Both sides list what they SUPPORT                  │
      │ 📋 Match them into a Security Association (SA)         │
      │                                                      │
      │ Example negotiation:                                 │
      │  Side A offers: AES-256 + SHA-256 + DH group 14     │
      │  Side B wants:  AES-256 + SHA-384 + DH group 19     │
      │  ═══════════════════════════════════════════════════  │
      │  AGREED:  AES-256 + SHA-256 + DH group 14  ✅        │
      │  (highest COMMON denominator — W3 lesson!)           │
      └──────────────────────────────────────────────────────┘
│
│   ③ 🤝 EXCHANGE keys (Diffie-Hellman!)
│      🔑 "Share a secret WITHOUT ever sending the key"
│      (W3 — DH key exchange! 🧠)
│
│   🔴 IKE v1 = 6-round main+aggressive mode (SLOW, complex)
│   🔵 IKEv2 = simplified, faster, more secure — MODERN STANDARD ✅
│    ═══════════════════════════════════════════════════════════════════
> ```

```
   🧒 IKE PHASE 1 vs PHASE 2 (know the difference!)
   ═══════════════════════════════════════════════════════════════════

   📊 IKE PHASE 1 — "BUILD THE TRUST"
      🤝 Authenticate peers (certs/PSK)
      🔑 Agree on a secure channel
      📦 Result: an ISAKMP SA / Child SA created
      ⏱️ Slower (main mode = 6 messages)
│
│   📊 IKE PHASE 2 — "BUILD THE TUNNEL"
      🔐 Negotiate the DATA encryption (ESP/AH, algorithms)
      📦 Create the CHILD SA (the actual data tunnel)
      ⏱️ Fast (quick mode = 3 messages)
│
│   🧒 Mnemonic: "P1 = PEOPLE (who's who), P2 = PIPES (data path)"
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🔗 W3 (Cryptography) link — IKE uses everything you learned! 🔗**
> ```
│
│    IKE = the W3 toolbox in production:
│
│    ├── 🤝 Diffie-Hellman (W3) → shared secret without sharing
│    ├── 🔐 Symmetric keys (W3) → AES for actual data
│    ├── 🔑 Asymmetric (W3) → RSA/ECDSA to sign & authenticate
│    ├── 🔏 Hashing (W3) → integrity in negotiation
│    ├── 🧮 DH groups → forward secrecy! 🔄
│    └── 📜 Certificates / PKI (W3) → identity
│
│    🟢 Forward secrecy ( PFS ):
│       Even if the long-term key leaks later, PAST sessions
│       stay secure because new keys came from DH. 🛡️
│       (This is why DH groups matter for VPN security!)
│
│    🧠 "W3 taught the algorithms. IKE orchestrates them." 🎼
│    ═══════════════════════════════════════════════════════════════════
> ```

## 9.5 🔴 ④ Two Modes — TRANSPORT vs TUNNEL

> ### 🔴 **"TWO modes: TRANSPORT (host-to-host) and TUNNEL (gateway-to-gateway)."**

```
   🔴 IPsec TWO MODES — MOST IMPORTANT COMPARISON! 🔴
   ═══════════════════════════════════════════════════════════════════

   ┌──────────────────┬────────────────────────┬────────────────────────┐
   │ 🟢 Feature       │ 🚚 TRANSPORT MODE       │ 🛣️ TUNNEL MODE          │
   ├──────────────────┼────────────────────────┼────────────────────────┤
   │ 🟢 Connects      │ 🟢 HOST ↔ HOST         │ 🟢 NETWORK ↔ NETWORK   │
   │                  │   (host-to-host)        │   (gateway-to-gateway)  │
   ├──────────────────┼────────────────────────┼────────────────────────┤
   │ 🟢 Encrypts      │ 🟢 payload ONLY        │ 🟢 WHOLE PACKET        │
   │                  │   (IP header visible)  │   (header + payload)   │
   ├──────────────────┼────────────────────────┼────────────────────────┤
   │ 🟢 Typical use   │ 🟢 protecting a host's  │ 🟢 SITE-TO-SITE VPNs   │
   │                  │   own traffic          │   🏢 (the common case)  │
   ├──────────────────┼────────────────────────┼────────────────────────┤
   │ 🟢 Overhead      │ 🟢 lower               │ 🟢 higher (adds header) │
   └──────────────────┴────────────────────────┴────────────────────────┘
│
│   🔴 "TUNNEL MODE = what 95% of real VPNs use!" 🔴
│    ═══════════════════════════════════════════════════════════════════
> ```

```
   🚚 TRANSPORT MODE — HOST-TO-HOST
   ═══════════════════════════════════════════════════════════════════

   📦 Structure:
   ┌────────────────────────────────────────────────────────────┐
   │ 🌐 IP hdr │ 🔐 ESP/AH │ 🔌 TCP │ 📦 Data                   │
   │  👁️ visible  encrypted  encrypted  encrypted                │
   │  (routers  ←── everything INSIDE is protected ──→          │
   │   need it)                                               │
   └────────────────────────────────────────────────────────────┘
│
│   🖥️ Host A  ═══[ transport tunnel ]═══  🖥️ Host B
│      10.0.0.5                                10.0.0.9
│      🏢 both INSIDE the same network
│
│   🔵 "The original IP header is kept so packets route normally"
│   🟣 Used when two hosts talk directly (e.g. protecting a server)
│   ═══════════════════════════════════════════════════════════════════
> ```

```
   🛣️ TUNNEL MODE — GATEWAY-TO-GATEWAY (THE COMMON ONE!)
   ═══════════════════════════════════════════════════════════════════

   📦 Structure:
   ┌────────────────────────────────────────────────────────────┐
   │ 🌐 NEW IP │ 🔐 ESP/AH │ 🌐 ORIG IP │ 🔌 TCP │ 📦 Data     │
   │  👁️ visible  encrypted  encrypted   encrypted  encrypted   │
   │            ←───── EVERYTHING encrypted ─────→              │
   └────────────────────────────────────────────────────────────┘
│
│   🏢 Branch ═══[ tunnel ]═══ 🌍 ═══[ tunnel ]═══ 🏢 HQ
│    Gateway A   encrypted        internet    Gateway B
│                (whole packet)
│
│   🔴 "TUNNEL MODE = whole packet encrypted, new outer header!" 🔴
│   ═══════════════════════════════════════════════════════════════════
> ```

```
   🧒 ඔබටම difference එක පේන්න පුළුවන් diagram! 🧒
   ═══════════════════════════════════════════════════════════════════

   🚚 TRANSPORT — 🏠 to 🏠 (එකම building එකක rooms!):
   ┌────────────────────────────────────────────────────┐
   │ 🏠 OFFICE BUILDING                                  │
   │  ┌──────────┐   direct corridor   ┌──────────┐      │
   │  │ Host A 🚪│ ═══════════════════> │ Host B 🚪│      │
   │  └──────────┘   (door-to-door)     └──────────┘      │
   │   room numbers stay VISIBLE to the corridor 🏷️       │
   └────────────────────────────────────────────────────┘
│
│   🛣️ TUNNEL — 🏢 to 🏢 (different buildings!):
   ┌──────────────────┐        ┌──────────────────┐         │
   │ 🏢 BRANCH        │        │ 🏢 HQ            │         │
   │ ┌──────────────┐ │  🌍🌍  │ ┌──────────────┐ │         │
   │ │ users 🚶🚶🚶 │ ├════════┤ │ users 🚶🚶🚶 │ │         │
   │ └──────────────┘ │ tunnel │ └──────────────┘ │         │
   │  🏷️ addresses    │🔐hidden │  🏷️ addresses    │         │
   │  wrapped inside  │  │ │ │  │ wrapped inside  │         │
   │ └──────────────┘ │  │ │ │  └──────────────┘ │         │
   │   🔐 Gateway A ───┘  │ │  └─── Gateway B 🔐  │         │
   └──────────────────┘    └─┴─┘   └──────────────────┘         │
│                          public street                          │
│                   (nobody can tell who's inside!) 🕶️           │
│
│   🧠 "Transport = SAME building, room numbers visible"
│      "Tunnel = DIFFERENT buildings, addresses hidden" 🏢🔐
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🔴 EXAM SUMMARY — IPsec in one block (memorise this!):**
> ```
│
│   🔒 IPsec = NETWORK-LAYER (L3) VPN standard — the BACKBONE of
│      most site-to-site VPNs.
│
│   ① ESP  = Encapsulating Security Payload → ENCRYPTS data 🔐
│   ② AH   = Authentication Header → integrity + origin, NO encryption 🔏
│   ③ IKE  = Internet Key Exchange → negotiates keys, builds tunnel 🤝
│
│   🔀 MODES:
│   🚚 Transport = host-to-host, payload only encrypted
│   🛣️ Tunnel    = gateway-to-gateway, WHOLE packet encrypted ✅ (common)
│
│   🧠 Mnemonic: **"I-E-A-I"** = **I**KE (negotiate), **E**SP (encrypt),
│      **A**H (authenticate), then choose **T**unnel or **T**ransport!
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 10: 🔓 SSL/TLS & Modern VPNs

> ### 🔴 **"SSL/TLS VPN runs over HTTPS — PASSES FIREWALLS, little client needed."**
> ### 🔴 **"WireGuard: lean, fast, modern cryptography — SIMPLE to configure."**
> ### 🔴 **"AVOID LEGACY: PPTP and old L2TP are WEAK — DO NOT USE THEM."**

## 10.1 🔓 SSL/TLS VPN

```
   🔓 SSL/TLS VPN — "RUNS OVER HTTPS!"
   ═══════════════════════════════════════════════════════════════════

   🔴 "Runs over HTTPS — PASSES FIREWALLS, LITTLE CLIENT NEEDED!" 🔴
│
│   📊 WHY THIS IS CLEVER:
│   ┌────────────────────────────────────────────────────────────┐
│   │ 🌍 Your traffic leaves on TCP port 443                    │
│   │                                                            │
│   │ 😈 Network admin's rule: "allow HTTPS out"                │
│   │                        (because people browse the web!)    │
│   │                                                            │
│   │ 🔓 VPN traffic → ALSO on 443 → rule ALLOWS it! ✅         │
│   │                                                            │
│   │ 🕶️ VPN looks like normal web browsing to outsiders!        │
│   │    "It looks just like HTTPS — the admin can't tell" 🎭  │
│   └────────────────────────────────────────────────────────────┘
│
│   🔴 "LITTLE CLIENT NEEDED" — many SSL VPNs are pure
│      browser-based (no software to install!): 📱💻
│
│   🧒 Analogy: "ඔබ secret message එකක් school එකේ
│      pass කරන්න use කරනවා. Teacher ට ඒක just
│      another NOTE එකක් වගේ පේනවා! 📝"
│    ═══════════════════════════════════════════════════════════════════
> ```

```
   🔓 SSL/TLS VPN — HOW IT WORKS
   ═══════════════════════════════════════════════════════════════════

   💻 User's browser/device
   ┌────────────────────┐
   │ 🔐 VPN client      │   (or even just the BROWSER!)
   │    (TLS handshake) │  ← SAME handshake as HTTPS (W3! 🤝)
   └─────────┬──────────┘
             │  🔐 TLS session
             │  (TCP 443)
   ══════════▼══════════════════════════
             🌍 PUBLIC INTERNET
   ══════════╤══════════════════════════
             │
   ┌─────────┴──────────┐
   │ 🔐 VPN gateway     │   "terminates the TLS session"
   │ 🔓 decrypts        │
   └──┬──────────┬──────┘
      ▼          ▼
   📁 files   🗄️ apps
│
│   🟣 Key point: the VPN gateway ENDS the TLS session —
│      so your device trusts IT (certificate validation!)
│      🔴 This is a trust decision — if the gateway is fake,
│         your data goes to the attacker! (Part 4 ③ MITM!) ⚠️
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧒 SSL/TLS vs IPsec (deep comparison for full marks!):**
> ```
│
│   ┌────────────────┬────────────────────┬────────────────────┐
│   │ 🟢 Feature     │ 🔒 IPsec           │ 🔓 SSL/TLS VPN     │
│   ├────────────────┼────────────────────┼────────────────────┤
│   │ 🟢 Layer       │ 🟢 L3 (network)    │ 🟢 L4/5 (TLS/443)  │
│   │ 🟢 Port        │ 🟢 50 / UDP 4500   │ 🟢 TCP 443 (HTTPS) │
│   │ 🟢 Firewall    │ 🟢 may be blocked  │ 🟢 passes ✅        │
│   │ 🟢 Client      │ 🟢 software needed │ 🟢 little/none     │
│   │ 🟢 Speed       │ 🟢 very fast       │ 🟢 slightly slower │
│   │ 🟢 Best for   │ 🟢 site-to-site    │ 🟢 remote access   │
│   │ 🟢 Deployment  │ 🟢 harder          │ 🟢 easy            │
│   └────────────────┴────────────────────┴────────────────────┘
│
│   🧠 Mnemonic: "IPsec = PROTOCOL-agnostic but picky about firewalls"
│               "TLS = firewall-friendly but app-bound" 🔥🚪
│   ═══════════════════════════════════════════════════════════════════
> ```

## 10.2 🟢 OpenVPN

```
   🟢 OpenVPN — "POPULAR, FLEXIBLE, and OPEN-SOURCE (built on TLS)!"
   ═══════════════════════════════════════════════════════════════════

   🔵 "Popular, flexible, and open-source (built on TLS)."
│
│   📌 WHAT IT IS:
│   ├── 🟢 An SSL/TLS-based VPN (uses the SAME crypto as HTTPS!)
│   ├── 🟢 Runs on UDP 1194 (fast) or TCP 443 (firewall-friendly)
│   ├── 🟢 Open source — free, auditable, cross-platform
│   ├── 🟢 Works on Windows, macOS, Linux, iOS, Android, routers
│   └── 🟢 Configurable in extreme detail (very flexible!)
│
│   ✅ WHY PEOPLE LIKE IT:
│   ├── 💰 FREE (no licence fees!)
│   ├── 🔍 Auditable (security researchers can inspect it)
│   ├── 🌐 Works almost anywhere
│   ├── 🎛️ Highly tunable (cipher, compression, routing)
│   └── 🧪 Huge community & tons of tutorials
│
│   ⚠️ DOWNSIDES:
│   ├── 🐌 Slower than IPsec/WireGuard (user-space crypto)
│   ├── 🖥️ Needs a client on the device
│   └── ⚙️ Config is complex (lots of options)
│
│   🟣 "Think of OpenVPN as the 'Swiss Army knife' of SSL VPNs 🔪"
│   ═══════════════════════════════════════════════════════════════════
> ```

## 10.3 ⚡ WireGuard — the Modern Challenger

```
   ⚡ WireGuard — "LEAN, FAST, MODERN, SIMPLE!"
   ═══════════════════════════════════════════════════════════════════

   🔴 "Lean, fast, MODERN CRYPTOGRAPHY — SIMPLE to configure!"
│
│   📌 WHAT IT IS:
│   ├── 🟢 Modern VPN protocol (2015+, in Linux kernel)
│   ├── 🟢 ⚡ EXTREMELY fast (near line-speed)
│   ├── 🟢 🧹 Tiny codebase (~4,000 lines — easy to audit!)
│   ├── 🟢 🔧 Simple config (often 10 lines!)
│   └── 🟢 Modern crypto only (no legacy baggage)
│
│   🔬 MODERN CRYPTOGRAPHY IT USES:
│   ├── 🔐 ChaCha20-Poly1305 (encryption + integrity in one)
│   ├── 🧮 Curve25519 (key exchange — like DH/ECDH)
│   ├── 🔑 BLAKE2s (fast hashing)
│   └── 🛡️ Noise protocol framework (simple, clean design)
│
│   📊 COMPARISON (approximate throughput — for understanding):
│   ┌──────────────────────────────────────────────────────────┐
│   │ 🟢 WireGuard   ████████████████████████████  very fast  │
│   │ 🟢 IPsec       ████████████████████████      fast      │
│   │ 🟢 OpenVPN     ████████████                moderate   │
│   └──────────────────────────────────────────────────────────┘
│   🟣 Exact numbers vary by hardware; the KEY point is
│      WireGuard ≈ line speed with tiny CPU cost. ⚡
│   ═══════════════════════════════════════════════════════════════════
> ```

```
   📊 OpenVPN vs WireGuard — WHY WireGuard is "modern"
   ═══════════════════════════════════════════════════════════════════

   ┌────────────────────┬────────────────────┬──────────────────┐
   │ 🟢 Feature         │ 🟢 OpenVPN         │ 🟢 WireGuard      │
   ├────────────────────┼────────────────────┼──────────────────┤
   │ 🟢 Code size       │ 🟢 ~100,000+ lines │ 🟢 ~4,000 lines  │
   │ 🟢 Speed           │ 🟢 moderate        │ 🟢 very fast ⚡   │
   │ 🟢 Config lines    │ 🟢 many (complex)  │ 🟢 few (simple) 🔧│
   │ 🟢 Crypto agility  │ 🟢 many options    │ 🟢 one modern set │
   │ 🟢 Cryptos         │ 🟢 can be many/old │ 🟢 modern only    │
   │ 🟢 Auditing        │ 🟢 harder          │ 🟢 easy (small!)  │
   │ 🟢 Maturity        │ 🟢 20+ years       │ 🟢 ~10 years      │
   │ 🟢 Edge/roaming    │ 🟢 excellent       │ 🟢 good           │
   │ 🟢 Roaming (mobile)│ 🟢 OK              │ 🟢 EXCELLENT 📱   │
   │ 🟢 TCP fallback    │ 🟢 ✅              │ 🟢 limited        │
   │ 🟢 Enterprise feat.│ 🟢 rich            │ 🟢 fewer          │
   └────────────────────┴────────────────────┴──────────────────┘
│
│   🟣 🏃 "WireGuard philosophy: delete features, keep only
│      modern crypto, make it FAST and SMALL."
│   ═══════════════════════════════════════════════════════════════════
> ```

## 10.4 🚫 AVOID LEGACY — PPTP & Old L2TP

> ### 🔴 **"AVOID LEGACY: PPTP and old L2TP are WEAK — DO NOT USE THEM."**

```
   🚫 LEGACY PROTOCOLS — DO NOT USE! 🚫
   ═══════════════════════════════════════════════════════════════════

   🔴 "PPTP and OLD L2TP are WEAK — DO NOT USE THEM!" 🔴
│
│   🚫 PPTP — Point-to-Point Tunneling Protocol
│   ┌────────────────────────────────────────────────────────────┐
│   │ 😈 WHY IT'S BAD:                                          │
│   │ ├── 🔓 WEAK ENCRYPTION (MS-CHAPv2 / MPPE can be BROKEN!) │
│   │ ├── 🔑 Password hashes can be CRACKED from the handshake!│
│   │ ├── 💀 Microsoft's OWN docs said DON'T use it!            │
│   │ ├── 😱 MS-CHAPv2 = trivially crackable (Impacket!)        │
│   │ └── 📜 Very old design (1990s), never secured properly    │
│   │                                                            │
│   │ 🔴 "PPTP is INSECURE — it gives FALSE confidence!" 🔴     │
│   └────────────────────────────────────────────────────────────┘
│
│
│   🚫 OLD L2TP (L2TP *without* IPsec)
│   ┌────────────────────────────────────────────────────────────┐
│   │ 😈 WHY IT'S BAD:                                          │
│   │ ├── 🔓 L2TP ALONE = NO ENCRYPTION AT ALL!                 │
│   │ │      (it just wraps data — no security by itself)       │
│   │ ├── ⚠️ Confusingly named — "L2TP/IPsec" is different!     │
│   │ └── 🚫 "L2TP" = often means the weak, unencrypted version │
│   │                                                            │
│   │ 💡 CLARIFY (exam trap!):                                  │
│   │ ├── ❌ L2TP alone          → NO security                  │
│   │ └── ✅ L2TP + IPsec (L2TP/IPsec) → actually FINE          │
│   │      (IPsec provides the security; L2TP is just transport)│
│   └────────────────────────────────────────────────────────────┘
│
│
│   ✅ WHAT TO USE INSTEAD:
│   ┌────────────────────────────────────────────────────────────┐
│   │ ✅ IPsec  (ESP + IKEv2)  → modern, strong                 │
│   │ ✅ SSL/TLS (OpenVPN)    → firewall-friendly               │
│   │ ✅ WireGuard            → fastest, simplest, modern       │
│   │                                                            │
│   │ 🔴 "If a vendor only offers PPTP → choose a different      │
│   │     product or provider!" 🚫                              │
│   └────────────────────────────────────────────────────────────┘
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧒 ඔබට මතක තියාගන්න — legacy vs modern (exam table!):**
> ```
│
│   🚫 LEGACY (AVOID!)          ✅ MODERN (USE THESE!)
│   ┌─────────────────┐         ┌─────────────────┐
│   │ PPTP            │         │ IPsec (IKEv2)   │
│   │  💀 broken      │   →     │  🔒 strong      │
│   │  crypto         │         │                 │
│   ├─────────────────┤         ├─────────────────┤
│   │ L2TP alone      │         │ SSL/TLS VPN     │
│   │  🔓 no crypto   │   →     │  🔓 HTTPS port  │
│   │                 │         │                 │
│   ├─────────────────┤         ├─────────────────┤
│   │ L2TP/IPsec      │         │ WireGuard       │
│   │  ✅ actually OK │         │  ⚡ fast+simple  │
│   │  (IPsec secures)│         │                 │
│   └─────────────────┘         └─────────────────┘
│
│   🧠 "PPTP = NO. L2TP alone = NO. L2TP/IPsec = OK.
│      IPsec / SSL-TLS / WireGuard = YES!" ✅🚫
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🔴 Key points — EXACT source wording (slide 12):**
> 🔓 *"**SSL/TLS VPN**: runs over HTTPS — **passes firewalls**, **little client needed**."*
> 🟢 *"**OpenVPN**: **popular, flexible**, and **open-source** (built on TLS)."*
> ⚡ *"**WireGuard**: **lean, fast, modern cryptography** — **simple to configure**."*
> 🔴 *"**Avoid legacy: PPTP and old L2TP are weak — do not use them.**"*

---

# Part 11: 🔀 Split Tunnel vs. Full Tunnel

> ### 🔴 **"TWO routing choices: FULL TUNNEL (all traffic) vs SPLIT TUNNEL (corporate only)."**
> 🔵 **"This decides WHAT leaves through the tunnel and what does NOT."**

## 11.1 The Two Options

```
   🔀 SPLIT TUNNEL vs FULL TUNNEL
   ═══════════════════════════════════════════════════════════════════

   🛡️ FULL TUNNEL — "ALL traffic goes through the VPN"
   ┌──────────────────────────────────────────────────────────┐
   │ 💻 Laptop                                                │
   │    ├── 📁 corporate file server  ──🔐tunnel──▶ 🏢        │
   │    ├── 🗄️ internal DB            ──🔐tunnel──▶ 🏢        │
   │    └── 🌐 youtube.com            ──🔐tunnel──▶ 🏢 🌍    │
   │                                                          │
   │ 🔴 EVERYTHING through the VPN!                            │
   │ ✅ Maximum inspection & control                           │
   │ ⚠️ Higher latency, gateway load                           │
   └──────────────────────────────────────────────────────────┘
│
│
   🔀 SPLIT TUNNEL — "ONLY CORPORATE traffic tunnels"
   ┌──────────────────────────────────────────────────────────┐
   │ 💻 Laptop                                                │
   │    ├── 📁 corporate file server  ──🔐tunnel──▶ 🏢        │
   │    ├── 🗄️ internal DB            ──🔐tunnel──▶ 🏢        │
   │    └── 🌐 youtube.com            ─────────────▶ 🌍 direct!│
   │                                            (NO tunnel)   │
   │                                                          │
   │ 🔴 Only corporate traffic is protected!                   │
   │ ✅ Faster, less load                                     │
   │ ⚠️ Weaker visibility & control                           │
   └──────────────────────────────────────────────────────────┘
│
│   ═══════════════════════════════════════════════════════════════════
> ```

| 🟢 Feature | 🛡️ **Full Tunnel** | 🔀 **Split Tunnel** |
|---|---|---|
| 🟢 **What goes through VPN** | 🔴 **ALL traffic** | 🔵 **only corporate traffic** |
| 🟢 **Non-corporate traffic** | 🔵 also via VPN | 🔴 **direct to the internet** |
| 🟢 **Inspection & control** | ✅ **maximum** | ⚠️ **weaker** |
| 🟢 **Visibility** | ✅ all traffic visible | ❌ public traffic invisible to IT |
| 🟢 **Speed / latency** | ❌ **higher latency** | ✅ **faster** |
| 🟢 **Gateway load** | ❌ **higher load** | ✅ **less load** |
| 🟢 **Overall security** | 🔴 **more secure** | ⚠️ weaker |
| 🟢 **Best for** | 🔒 high-security orgs | ⚏️ performance-conscious users |

> 🎓 **🔴 EXACT source wording (slide 13):**
> 🛡️ **Full tunnel**: *"**All traffic** goes through the VPN"* • "*Maximum inspection & control*" • "*More secure overall*" • "*Higher latency and gateway load*"
> 🔀 **Split tunnel**: "*Only corporate traffic tunnels*" • "*Other traffic goes direct*" • "*Faster, less load*" • "*Weaker visibility & control*"

## 11.2 Visual Comparison

```
   🛡️ FULL TUNNEL — EVERYTHING through the company
   ═══════════════════════════════════════════════════════════════════

        💻 User's laptop
         │  ┌──────────────────────────────┐
         │  │ 📁 corporate   🌐 personal   │   BOTH
         │  │    traffic        traffic    │   go via
         │  └──────┬───────────────┬───────┘   tunnel
         └─────────┴───────────────┴──────────┐
                                                 ▼
   🌍 ─────────────────────────────────▶ 🔐 VPN GATEWAY ──▶ 🏢 LAN
   (all of it)                                    │
                                                 └──▶ 🌍 (egress via company)
│
│   🎯 Company sees EVERYTHING. Filtered, logged, controlled. ✅
│   ⚠️ Personal browsing goes through the office link — slow! 🐌
│   ═══════════════════════════════════════════════════════════════════
│
│
   🔀 SPLIT TUNNEL — ONLY corporate through
   ═══════════════════════════════════════════════════════════════════

        💻 User's laptop
         │  ┌──────────────────────────────┐
         │  │ 📁 corporate   🌐 personal   │
         │  │    traffic        traffic    │
         │  └──────┬──────────────┬────────┘
         └─────────┘              └────────────────▶ 🌍 direct
                ▼                                          (no VPN!)
   🌍 ─────▶ 🔐 VPN GATEWAY ──▶ 🏢 LAN
   (corporate only)
│
│   🎯 Company protects internal systems only.
│   🏃 Personal stuff is FAST (direct route).
│   ⚠️ Company CANNOT see/filter/block personal traffic. 👁️❌
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧒 ඔබටම decide කරන්න — ඒත් ඇයි? (critical thinking! 🎯)**
> ```
│
│   🛡️ FULL TUNNEL — choose when:
│   ├── 🏢 company requires FULL visibility/monitoring
│   ├── 🔒 compliance demands ALL traffic inspected
│   ├── 🛡️ threat level HIGH (must block malware everywhere)
│   └── 🌍 company has enough bandwidth for all users
│
│   🔀 SPLIT TUNNEL — choose when:
│   ├── 🏃 users complain full-tunnel is SLOW
│   ├── 🎥 need good speed for video calls/gaming
│   ├── 💰 company wants to SAVE bandwidth
│   ├── 🌍 corporate traffic is limited to specific systems
│   └── 👥 users mostly work on few internal apps
│
│   🔴 REAL-WORLD TREND: most organisations have MOVED to
│      FULL TUNNEL (or ZTNA, Part 10!) for security!
│      Split tunnel is popular for PERFORMANCE though. ⚖️
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **⚠️ DANGER of split tunnel (W7 + W8.2 connections!):**
> ```
│
│   😈 RISK 1: 🦠 MALWARE ON PUBLIC INTERNET
│      "If personal traffic bypasses the VPN, employees can
│       download malware from anywhere — and the corporate
│       gateway CAN'T inspect it!"
│      🔗 W8.2 Part 11 — content filtering bypassed! 🛡️
│
│   😈 RISK 2: 👁️ BLIND SPOT
│      "IT can't see what users do online → can't detect
│       C2 traffic or exfiltration from the personal path!"
│      🔗 W8.2 Part 1 — 'You cannot defend what you cannot see!' 👁️
│
│   😈 RISK 3: 🕵️ WORKING FROM HOME
│      "Home network could be compromised; split tunnel lets
│       attackers pivot more easily if the device is hit."
│      🔗 W8.2 — public WiFi attacks (Part 2!) ☕
│
│   🟣 "The whole POINT of a VPN is to protect traffic.
│      Split tunnel protects SOME traffic only — and
│      creates a path attackers can exploit!" ⚠️
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🧠 **🎯 Exam tip:**
> ```
│
│   🔴 "FULL TUNNEL = safer but slower. SPLIT TUNNEL =
│       faster but weaker visibility & control!"
│
│   🧠 Mnemonic:
│      "FULL = ALL FLOW through the funnel 🌊"
│      "SPLIT = the flow SPLITS in two ways ✂️"
│
│   💡 If asked "which is more secure?" → **FULL TUNNEL** ✅
│      If asked "which is faster?" → **SPLIT TUNNEL** ✅
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 12: 🔑 VPN Authentication

> ### 🔴 **"Authenticate BEFORE the tunnel forms — HOW you prove who you are."**
> 🔴 **"4 methods: PSK, certificates, MFA, and RADIUS/AAA."**

## 12.1 The 4 Methods (source slide!)

```
   🔑 VPN AUTHENTICATION — 4 METHODS! 🔑
   ═══════════════════════════════════════════════════════════════════

   ① 🔑 PRE-SHARED KEY (PSK)
      🔵 "A shared secret — SIMPLE, but hard to manage at scale"
│
│   ② 📜 CERTIFICATES
      🔴 "PKI-based MUTUAL authentication — STRONGER and SCALABLE"
│
│   ③ 🔑 MFA
      🔴 "Add a SECOND FACTOR to remote-access logins"
│
│   ④ 🏢 RADIUS / AAA
      🔵 "Central authentication and access policies"
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🔴 EXACT source wording (slide 14):**
> 🔑 *"**Pre-shared key**: a **shared secret** — **simple, but hard to manage at scale**."*
> 📜 *"**Certificates**: **PKI-based mutual authentication** — **stronger and scalable**."*
> 🔑 *"**MFA**: add a **second factor** to remote-access logins."*
> 🏢 *"**RADIUS / AAA**: **central authentication and access policies**."*

## 12.2 🔑 ① Pre-Shared Key (PSK)

```
   🔑 PSK — "A SHARED SECRET"
   ═══════════════════════════════════════════════════════════════════

   🔵 "Simple, but hard to manage AT SCALE"
│
│   🧒 Analogy: "ඔබ ගෙදර දොරට key එකක් තියෙනවා.
│      ඒක family members ට share කරනවා.
│      4 අයට OK — 500 අයට කොහොමද?! 🔑😅"
│
│   ✅ SIMPLE pros:
│   ├── 🔧 Easiest to set up (one shared string)
│   ├── 💰 No PKI infrastructure needed
│   ├── ⚡ Fast for tiny setups (2 gateways)
│   └── 📜 Good for a single branch pair
│
│   ❌ PROBLEMS at scale:
│   ├── 😰 500 branches = 500 keys to distribute & rotate
│   ├── 🔄 Rotating = must change EVERYWHERE, causing downtime
│   ├── 👥 No per-user accountability (who leaked it?)
│   ├── 😱 If ONE key leaks → attacker can impersonate a gateway!
│   └── 📊 Can't tell which branch is misbehaving
│
│   🔴 VERDICT: fine for 2-3 sites, a NIGHTMARE for large orgs! 🌙
│   ═══════════════════════════════════════════════════════════════════
> ```

## 12.3 📜 ② Certificates (PKI)

```
   📜 CERTIFICATES — "PKI-BASED MUTUAL AUTHENTICATION!"
   ═══════════════════════════════════════════════════════════════════

   🔴 "Stronger and SCALABLE" 🔴
│
│   🧒 Analogy: "ඔබේ company එකේ EVERYONE ට ID card එකක්
│      තියෙනවා — name, photo, signature. 🪪
│      ඒක verify කරන්න TRUSTED CA කෙනෙක් ඕන.
│      Key share කරන්න ඕන නැත! ✅"
│
│   🔄 HOW IT WORKS (from W3 + W8.1!):
│   ┌────────────────────────────────────────────────────────────┐
│   │ 1️⃣  🏢 CA (Certificate Authority) issues certificates      │
│   │     to each gateway (a digital "ID card")                  │
│   │                                                            │
│   │ 2️⃣  📜 Each gateway presents its certificate to the other   │
│   │                                                            │
│   │ 3️⃣  🆔 Both verify the certificate's signature against      │
│   │     the CA's public key                                    │
│   │                                                            │
│   │ 4️⃣  🤝 If valid → mutual trust established → tunnel forms  │
│   │                                                            │
│   │ 5️⃣  ❌ If invalid/expired → handshake fails → no tunnel    │
│   └────────────────────────────────────────────────────────────┘
│
│   ✅ SCALABLE advantages:
│   ├── 📈 Revoke ONE certificate (not all keys!)
│   ├── 🕵️ PER-ENDPOINT accountability (which gateway signed in?)
│   ├── ⏱️ Short certificate lifetimes = safer (rotate often)
│   ├── 🏢 Central CA manages everything
│   └── 🤝 Standard (works with any PKI, any vendor)
│
│   🟣 "This is EXACTLY what W8.1 Part 16 taught (PKI)!
│      Same infra, used again for VPN peer auth." 🔄
│   ═══════════════════════════════════════════════════════════════════
> ```

## 12.4 🔑 ③ MFA — the Second Factor

```
   🔑 MFA — "ADD A SECOND FACTOR to remote-access logins"
   ═══════════════════════════════════════════════════════════════════

   🔴 Why MFA? (W1 principles — knowledge vs possession!)
   ┌────────────────────────────────────────────────────────────┐
   │ 😈 Attack 1: 🔑 PASSWORD STOLEN (phishing, breach, reuse)   │
   │    → MFA BLOCKS it! (attacker has password, not phone) 🛑  │
   │                                                            │
   │ 😈 Attack 2: 📱 PHONE STOLEN                                  │
   │    → but no password → still blocked! 🛑                   │
   │                                                            │
   │ 😈 Attack 3: 🎭 Both phished socially                       │
   │    → much harder to succeed!                                │
   └────────────────────────────────────────────────────────────┘
│
│   🟢 3 FACTOR CATEGORIES (W4!):
│   ├── 🧠 SOMETHING YOU KNOW    → password, PIN
│   ├── 📱 SOMETHING YOU HAVE    → phone, token, smart card
│   └── 👤 SOMETHING YOU ARE     → fingerprint, face, retina
│
│   🎯 MFA = ANY TWO of the three! (e.g. password + phone code)
│
│   🟣 "This is why MFA is CRITICAL for remote-access:
│      that's where attackers phish most (email + home)!" 📧
│   ═══════════════════════════════════════════════════════════════════
> ```

## 12.5 🏢 ④ RADIUS / AAA

```
   🏢 RADIUS / AAA — "CENTRAL AUTHENTICATION and ACCESS POLICIES"
   ═══════════════════════════════════════════════════════════════════

   🔵 "Central authentication and access policies"
│
│   🟢 AAA = 3 FUNCTIONS (W4!):
│   ┌────────────────────────────────────────────────────────────┐
│   │ 🆔 A — AUTHENTICATION                                    │
│   │      "Who are you? Verify credentials" 🔐                 │
│   │                                                            │
│   │ 🔑 A — AUTHORIZATION                                     │
│   │      "What may you do? Which resources/policies?" 🎯     │
│   │                                                            │
│   │ 📊 A — ACCOUNTING (or AUDITING)                          │
│   │      "What did you do? Log usage for billing/compliance"📋│
│   └────────────────────────────────────────────────────────────┘
│
│   🏢 RADIUS = the CENTRAL SERVER that does all three:
│   ┌────────────────────────────────────────────────────────────┐
│   │                                                            │
│   │   💻 laptop    💻 phone    💻 tablet    🖥️ other devices  │
│   │      │            │           │            │              │
│   │      └────────────┴─────┬─────┴────────────┘              │
│   │                        │                                    │
│   │                   📡 RADIUS server                         │
│   │                   (central AAA!)                           │
│   │                   ┌──────────────────────┐                 │
│   │                   │ 🗄️ users DB          │                 │
│   │                   │ 📋 access policies   │                 │
│   │                   │ 📊 session logs      │                 │
│   │                   └──────────────────────┘                 │
│   │                                                            │
│   │   🔐 VPN gateway just FORWARDS the auth request!           │
│   └────────────────────────────────────────────────────────────┘
│
│   ✅ WHY CENTRALISED:
│   ├── 📈 One place to ADD/REMOVE staff (joiners/leavers!)
│   ├── 📋 One policy set applied EVERYWHERE
│   ├── 🔍 Full audit trail for compliance
│   ├── ⚡ Auto-revocation (disable once, instantly locked out)
│   └── 🔗 Same infra as NAC (W8.1 Part 14) — reuse! ✅
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧒 ඔබට 4 methods compare කරන්න (exam table!):**
> ```
│
│   ┌──────────────┬──────────────┬──────────────┬──────────────┐
│   │ 🟢 Method    │ 🟢 Strength  │ 🟢 Scalability│ 🟢 Use for   │
│   ├──────────────┼──────────────┼──────────────┼──────────────┤
│   │ 🔑 PSK       │ 🔵 medium    │ ❌ poor       │ 🏠 2-3 sites │
│   ├──────────────┼──────────────┼──────────────┼──────────────┤
│   │ 📜 Certs     │ 🔴 HIGH      │ ✅ excellent  │ 🏢 branches  │
│   ├──────────────┼──────────────┼──────────────┼──────────────┤
│   │ 🔑 MFA       │ 🔴 HIGH      │ ✅ good       │ 📱 remote    │
│   │              │              │              │    users     │
│   ├──────────────┼──────────────┼──────────────┼──────────────┤
│   │ 🏢 RADIUS    │ 🔴 HIGH      │ ✅ excellent  │ 🌍 central   │
│   │   /AAA       │              │              │    control   │
│   └──────────────┴──────────────┴──────────────┴──────────────┘
│
│   🎯 BEST PRACTICE: use them TOGETHER!
│   ┌──────────────────────────────────────────────────────┐
│   │ 🏢 Remote user:  📜 certs + 🔑 MFA + 🏢 RADIUS      │
│   │ 🏢 Site-to-site: 📜 certs (mutual) + 🏢 RADIUS       │
│   │ 🏠 Small setup:  🔑 PSK is FINE                        │
│   └──────────────────────────────────────────────────────┘
│
│   🧠 "MFA protects the DOOR. PSK/Certs prove the BUILDER.
│      RADIUS is the SECURITY GUARD office." 🏢🔐
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🔗 W8.1 connection (exam favourite!):**
> ```
│
│    W8.1 taught: RADIUS, PKI, MFA, SSO (Parts 14-16)
│    W9 reuses them: for VPN auth!
│
│    🧠 "Same toolbox, new door! 🔧"
│    — Part 4 ③ (auth), Part 6 (client auth), Part 12 (methods) 🔄
│   ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 13: ⚠️ Limitations & VPN vs. ZTNA

> ### 🔴 **"VPN limitations: BROAD ACCESS, PERFORMANCE, ATTACK SURFACE."**
> ### 🔴 **"ZTNA grants APP-BY-APP access, not FULL-NETWORK access."**

## 13.1 The 3 Limitations

```
   ⚠️ VPN LIMITATIONS — 3 REAL PROBLEMS!
   ═══════════════════════════════════════════════════════════════════

   ① 🔓 BROAD ACCESS
   ┌────────────────────────────────────────────────────────────┐
   │ 🔴 "Once connected, a user often reaches the WHOLE network"  │
   │                                                            │
   │ 😈 THE PROBLEM:                                            │
   │ ┌──────────────────────────────────────────────────────┐   │
   │ │ 🔐 VPN tunnel established ✅                          │   │
   │ │         ↓                                            │   │
   │ │ 🏢 Network: [📁 files][🗄️ DB][🖥️ admin][🧪 legacy] │   │
   │ │             [💰 payroll][🔧 dev servers][🖧 printers]  │   │
   │ │                                                            │   │
   │ │ 😰 User only needs the 📁 file share...                │   │
   │ │    but can now reach EVERYTHING! 😱                    │   │
   │ └──────────────────────────────────────────────────────┘   │
   │                                                            │
   │ 😈 WORSE: if the device is INFECTED, the malware can roam  │
   │    the whole network! (Lateral movement — W7! 🦠)          │
   │                                                            │
   │ 🔴 This is the W8.2 lesson repeating: "Verify least         │
   │    privilege" — VPN breaks it! (Part 12 zero trust!) 🛡️   │
   └────────────────────────────────────────────────────────────┘
│
│
│   ② 🐌 PERFORMANCE
   ┌────────────────────────────────────────────────────────────┐
   │ 🔴 "Encryption + a CENTRAL GATEWAY add LATENCY"            │
   │                                                            │
   │ 📊 WHY:                                                    │
   │ ├── 🔐 Every packet must ENCRYPT then DECRYPT              │
   │ │      (twice! 🔐→🔓→🔐→🔓 — CPU work!)                  │
   │ ├── 🚚 ALL traffic funnels through ONE central point        │
   │ │      🌍 ──▶ 🔐 GATEWAY ──▶ 🏢                          │
   │ │      = BOTTLENECK! 🐌 (single point of congestion)      │
   │ └── 📡 Long distance = extra hops                          │
   │                                                            │
   │ 🧒 "Everything must pass through ONE gate — like a         │
   │    single toll booth on a highway. 🛣️ Traffic backs up!"   │
   │                                                            │
   │ 📊 Impact:                                                │
   │ ├── 🐌 video calls laggy                                  │
   │ ├── 📁 large file transfers slow                          │
   │ └── 😤 user complaints → pressure to disable VPN!          │
   └────────────────────────────────────────────────────────────┘
│
│
│   ③ 🎯 ATTACK SURFACE
   ┌────────────────────────────────────────────────────────────┐
   │ 🔴 "The VPN GATEWAY ITSELF is a TARGET if left UNPATCHED!" │
   │                                                            │
   │ 😈 WHY SO DANGEROUS:                                       │
   │ ┌──────────────────────────────────────────────────────┐   │
   │ │ 🔐 The gateway is PUBLIC-FACING (on the internet)     │   │
   │ │ 🌐 Attackers SCAN for it 24/7!                        │   │
   │ │         ↓                                            │   │
   │ │ 😈 If it has a CVE and is unpatched → 💀 PWNED        │   │
   │ │         ↓                                            │   │
   │ │ 🔓 Attacker walks into the internal network!         │   │
   │ └──────────────────────────────────────────────────────┘   │
   │                                                            │
   │ 📰 REAL-WORLD: "VPN appliances are among the MOST          │
   │    hacked devices — attackers scan for them constantly.      │
   │    Unpatched VPNs = one-shot entry to the network!" 🚨     │
   │                                                            │
   │ 🔗 W8.2 Part 5 (SIEM) — how you'd DETECT such attempts!     │
   └────────────────────────────────────────────────────────────┘
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🔴 EXACT source wording (slide 15):**
> 🔴 *"**Broad access**: once connected, a user often reaches the **whole network**."*
> 🔴 *"**Performance**: encryption and a **central gateway** add **latency**."*
> 🔴 *"**Attack surface**: the **VPN gateway** itself is a **target** if left **unpatched**."*

## 13.2 🛡️ The Answer: ZTNA

```
   🛡️ ZTNA — ZERO-TRUST NETWORK ACCESS
   ═══════════════════════════════════════════════════════════════════

   🔴 "ZTNA grants APP-BY-APP access, NOT full-network access!" 🔴
│
│   🔴 "ZERO TRUST" — direct W8.2 Part 12 connection!! 🛡️
│   "Never trust, always verify" → applied to the NETWORK! 🌐
│
│
│   ❌ OLD VPN — "ONCE IN, YOU'RE IN" (like a castle!)
   ═══════════════════════════════════════════════════════════════════

           🔐 VPN
      👤 ──┤  ├──▶ 📁 files      ✅
   Remote    │   ├──▶ 🗄️ DB        ✅
   user      │   ├──▶ 🖥️ admin    ✅  ← didn't need this!
   (verified │   ├──▶ 💰 payroll  ✅  ← DEFINITELY didn't need!
│    once)   │   ├──▶ 🧪 legacy   ✅  ← shouldn't be reachable!
             │   └──▶ 🖧 printers ✅
             │
   🔴 "ONE AUTHENTICATION → WHOLE NETWORK ACCESS!"
   🔴 Castle model: ONE gate, then FREE access inside! 🏰
│
│
│   ✅ ZTNA — "PER-APP ACCESS, PER-REQUEST VERIFICATION"
   ═══════════════════════════════════════════════════════════════════

           🛡️ ZTNA
      👤 ──┤  ├──▶ 📁 files      ✅ (AUTHORISED)
   Remote    │   ├──▶ 🗄️ DB        ❌ NOT authorised
   user      │   ├──▶ 🖥️ admin    ❌ NOT authorised
   (verified │   ├──▶ 💰 payroll  ❌ NOT authorised
│    EVERY   │   ├──▶ 🧪 legacy   ❌ NOT authorised
│    request)│   └──▶ 🖧 printers ❌ NOT authorised
             │
   🔴 "EVERY request verified + ONLY the authorised APPs!"
│
│
│   ┌────────────────────────────────────────────────────────────┐
│   │ 🟢 ZTNA = W8.2 Part 12's ZERO TRUST, applied to network   │
│   │         access! Same 5 principles:                          │
│   │         ✅ verify explicitly, 🔑 least privilege,            │
│   │         😈 assume breach, 🔬 microsegment,                   │
│   │         🔄 continuous checks                               │
│   └────────────────────────────────────────────────────────────┘
│   ═══════════════════════════════════════════════════════════════════
> ```

## 13.3 🔴 VPN vs. ZTNA — Full Comparison

| 🟢 Feature | 🔐 **VPN** | 🛡️ **ZTNA** |
|---|---|---|
| 🟢 **Access granted** | 🔴 **whole network** | ✅ **app-by-app** |
| 🟢 **Trust model** | 🟢 trust once connected | 🟢 **verify every request** |
| 🟢 **User visible network?** | 👁️ yes (sees the LAN) | 👁️ **no** (apps only) |
| 🟢 **Lateral movement risk** | 🔴 **HIGH** (network reachable) | ✅ **LOW** (only apps) |
| 🟢 **Device posture checked?** | 🟢 often not | ✅ **yes, before access** |
| 🟢 **Where app runs** | 🟢 on the internal network | 🟢 **closer to the user (cloud/edge)** |
| 🟢 **Cloud-friendly** | 🟢 limited | ✅ **built for cloud/SaaS** |
| 🟢 **Connection model** | 🟢 device-to-network | 🟢 **user/app-to-app** |
| 🟢 **Maturity** | ✅ decades | 🟢 newer |

> 🧒 **🧒 ඔබටම difference එක real life analogy එකකින් (super memorable!):**
> ```
│
│   🔐 VPN = 🏰 CASTLE with ONE gate
│      "Guard checks you at the gate ✅ then you walk
│       ANYWHERE inside — the throne room, the vault,
│       the armory! 👑💰⚔️"
│
│   🛡️ ZTNA = 🏢 MODERN OFFICE with badge doors
│      "Your badge opens ONLY the rooms you're cleared for.
│       You reach the meeting room ✅ but the server
│       room 🚫 and the safe room 🚫 stay locked!" 🚪🔒
│
│   🧒 "VPN = one key opens every door 🔑
│      ZTNA = your badge opens only YOUR doors 🎫"
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧠 Where this all fits (the W1–W9 story!):**
> ```
│
│   📅 W1:  CIA triad → security goals
│   📅 W3:  cryptography → the tools
│   📅 W4:  access control → least privilege
│   📅 W5:  firewalls → perimeter
│   📅 W7:  network attacks → why we need protection
│   📅 W8.1: network security solutions (VPN as ONE solution)
│   📅 W8.2: zero trust architecture (the philosophy)
│   📅 W9:   VPN deep dive + its LIMITS + ZTNA (the evolution) 🆕
│
│   🎯 THE ARC: perimeter → layered defence → zero trust
│      🔥 firewall era → 🛡️ VPN era → 🛡️ ZTNA era
│
│   🟣 "VPN is not OBSOLETE — it's a TOOL. But it must be
│      combined with zero-trust thinking (W8.2 Part 12)!" 🔄
│   ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 14: ✅ Best Practices

> ### 🔴 **"5 BEST PRACTICES — this is likely an exam question!"**
> ### 🔴 **"Strong protocols, MFA, patching, least access, and LOG & MONITOR."**

## 14.1 The 5 Best Practices

```
   ✅ VPN BEST PRACTICES — THE 5 MUST-DO'S! ✅
   ═══════════════════════════════════════════════════════════════════

   ① 💪 STRONG PROTOCOLS
      🔴 "Use IPsec, TLS, or WireGuard — NEVER PPTP!"
│
│   ② 🔑 REQUIRE MFA
      🔴 "Protect EVERY remote-access login!"
│
│   ③ 🔧 PATCH THE GATEWAY
      🔴 "VPN appliances are PRIME TARGETS for attackers!"
│
│   ④ 🎯 LEAST ACCESS
      🔴 "Segment and LIMIT what VPN users can REACH!"
│
│   ⑤ 📋 LOG & MONITOR
      🔴 "Watch VPN SESSIONS for ANOMALIES!"
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🔴 EXACT source wording (slide 16):**
> 🔴 *"**Strong protocols**: use **IPsec, TLS, or WireGuard** — **never PPTP**."*
> 🔴 *"**Require MFA**: protect **every remote-access login**."*
> 🔴 *"**Patch the gateway**: VPN appliances are **prime targets** for attackers."*
> 🔴 *"**Least access**: **segment and limit** what VPN users can reach."*
> 🔴 *"**Log & monitor**: watch VPN **sessions for anomalies**."*

## 14.2 Detailed Breakdown

```
   ① 💪 STRONG PROTOCOLS
   ═══════════════════════════════════════════════════════════════════
   ✅ DO:   IPsec (IKEv2 + ESP)  |  SSL/TLS (OpenVPN)  |  WireGuard
   ❌ DON'T: PPTP  |  L2TP alone  |  weak ciphers (DES, 3DES, RC4)  |  old TLS
│
│   🔵 Also inside "strong":
   ├── 🔐 Modern ciphers only (AES-256, ChaCha20 — W3!)
   ├── 🧮 Strong DH groups (14, 19, 21 — not group 1/2!)
   ├── 🔏 Strong hashes (SHA-256+ — not MD5/SHA-1!)
   └── 🚫 Disable weak algorithms in the config
│
│   🧒 "Old crypto = old holes. W3 taught why! Use the modern set." 🔐
│   ═══════════════════════════════════════════════════════════════════
```

```
   ② 🔑 REQUIRE MFA
   ═══════════════════════════════════════════════════════════════════
   🔴 "Protect EVERY remote-access login!"
│
│   📋 What this means in practice:
│   ├── 📱 VPN login = password + second factor (app/Push/hardware key)
│   ├── 🚫 No exceptions for admins! (ironically, admins get bypasses 😰)
│   ├── 📋 Enforce via RADIUS/AAA policy (Part 12!)
│   ├── ⏱️ Re-authenticate on sensitive actions
│   └── 🔔 Alert on failed attempts (brute force detection!)
│
│   🧒 "A VPN password without MFA is just a door with a
│      key under the doormat! 🔑🪨" 😱
│   ═══════════════════════════════════════════════════════════════════
```

```
   ③ 🔧 PATCH THE GATEWAY
   ═══════════════════════════════════════════════════════════════════
   🔴 "VPN appliances are PRIME TARGETS!"
│
│   😈 WHY so critical (Part 13 ③!):
│   ├── 🌐 The gateway is INTERNET-FACING → constantly scanned
│   ├── 💀 CVEs appear fast (VPN devices are heavily researched)
│   ├── 🔓 Compromise = FREE pass into the internal network
│   └── 🚨 Real breaches have started exactly here
│
│   ✅ PRACTICAL STEPS:
│   ├── 🔄 Patch firmware REGULARLY (same week as CVEs drop!)
│   ├── 🔒 Change default credentials, disable admin web UI on internet
│   ├── 🧹 Remove unused features/protocols (reduce surface!)
│   ├── 🛡️ Restrict management access to internal only
│   └── 📋 Monitor vendor advisories (subscribe to CERT alerts)
│
│   🟣 "Assume breach (W8.2 Part 1): if the gateway FALLS,
│      segmentation must limit the damage!" 📦
│   ═══════════════════════════════════════════════════════════════════
```

```
   ④ 🎯 LEAST ACCESS
   ═══════════════════════════════════════════════════════════════════
   🔴 "Segment and LIMIT what VPN users can reach!"
│
│   ❌ THE OLD (BAD) WAY:
   ┌────────────────────────────────────────────────────────────┐
   │ 🔐 VPN in → 👁️ sees the WHOLE network                     │
   │    📁 files  🗄️ DB  🖥️ admin  💰 payroll  🧪 legacy       │
   │    😱 way too much!                                        │
   └────────────────────────────────────────────────────────────┘
│
│   ✅ THE BETTER WAY (W8.2 principles!):
   ┌────────────────────────────────────────────────────────────┐
   │ 🔐 VPN in → 🎯 only what the ROLE needs                    │
   │    ✅ sales user   → 📁 shared drive only                   │
   │    ✅ accountant    → 🗄️ finance DB only                    │
   │    ❌ NOBODY        → 💰 payroll server (W4 least priv!)   │
   │                                                            │
   │ 🏗️ + Segmentation (W8.1 Part 11!):                        │
   │    ├── 📁 file VLAN (users here)                           │
   │    ├── 🗄️ DB VLAN (DB team only)                            │
   │    └── 💰 finance VLAN (restricted!)                        │
   │                                                            │
   │ 🛡️ + MFA + microsegmentation = least privilege in action!   │
   └────────────────────────────────────────────────────────────┘
│
│   🧒 "Give people keys to the rooms they need — and NO MORE!" 🔑
│   ═══════════════════════════════════════════════════════════════════
```

```
   ⑤ 📋 LOG & MONITOR
   ═══════════════════════════════════════════════════════════════════
   🔴 "Watch VPN SESSIONS for ANOMALIES!"
│
│   🔗 DIRECT W8.2 CONNECTIONS:
│   ├── 📊 Feed VPN logs into the SIEM! (W8.2 Part 5)
│   ├── 💻 Correlate with EDR (is the device clean?) (W8.2 Part 7)
│   ├── 👁️ SOC watches for anomalies (W8.2 Part 6)
│   └── 🍯 Honeypots can catch post-login probing (W8.2 Part 4)
│
│   😈 WHAT ANOMALIES TO WATCH FOR:
│   ├── 🕐 Login at 3 AM from a new country 🌍
│   ├── 📍 Impossible travel (LHR → SIN in 2 hours! ✈️)
│   ├── 🖥️ New device / unknown user agent
│   ├── 📊 Sudden bandwidth spike (exfiltration! 💸)
│   ├── 🕵️ Scanning behaviour after login (lateral movement!)
│   ├── 🔁 Many failed attempts then success (brute force → breach!)
│   └── ⏱️ Session longer/busier than the user's normal pattern
│
│   🧒 "VPN logs = GOLD. If you don't log them, you can't
│      see the attack that W8.2 taught you to watch for!" 🪙
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧠 5 Best Practices — quick-fire memory table:**
> ```
│
│   ┌────┬──────────────────────┬───────────────────────────┐
│   │ #  │ 🟢 Practice          │ 🟢 Why (1 line)            │
│   ├────┼──────────────────────┼───────────────────────────┤
│   │ ①  │ 💪 Strong protocols  │ weak crypto = broken       │
│   │ ②  │ 🔑 Require MFA       │ stops stolen passwords     │
│   │ ③  │ 🔧 Patch the gateway│ it's a prime target 🎯     │
│   │ ④  │ 🎯 Least access      │ limits blast radius 🧱     │
│   │ ⑤  │ 📋 Log & monitor     │ you can't see what you    │
│   │    │                      │ don't watch 👁️            │
│   └────┴──────────────────────┴───────────────────────────┘
│
│   🧠 Mnemonic: **"S-M-P-L-L"**
│      **S**trong protocols | **M**FA | **P**atch |
│      **L**east access | **L**og & monitor
│   🏃 "S-M-P-L-L = Sample My Perfect Little Laptop!" 💻
│   ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 15: 🎯 Key Takeaways

> ### 🔴 **"A VPN is an ENCRYPTED TUNNEL over a PUBLIC network."**
> ### 🔴 **"TWO types: REMOTE-ACCESS (one user) and SITE-TO-SITE (whole networks)."**
> ### 🔴 **"Protocols: IPsec, SSL/TLS, and WireGuard — AVOID legacy."**
> ### 🔴 **"SECURE IT: strong auth, MFA, patching, and least access."**
> ### 🔵 *"Next lecture: Endpoint Protection."*

## 15.1 The 4 Key Takeaways (EXACT source wording!)

```
   🎯 KEY TAKEAWAYS — WEEK 9!
   ═══════════════════════════════════════════════════════════════════

   ① 🔐 A VPN IS AN ENCRYPTED TUNNEL over a public network!
│
│   ② 🔀 TWO TYPES:
      📱 remote-access (ONE USER)
      🏢 site-to-site (WHOLE NETWORKS)
│
│   ③ 🔐 PROTOCOLS:
      🔒 IPsec  |  🔓 SSL/TLS  |  ⚡ WireGuard
      🚫 AVOID LEGACY OPTIONS (PPTP, old L2TP)!
│
│   ④ 🔒 SECURE IT:
      🔑 strong auth | 🔑 MFA | 🔧 patching | 🎯 least access
│
│   ⑤ ⏭️ NEXT LECTURE: ENDPOINT PROTECTION! 💻
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🔴 EXACT source wording (slide 17):**
> 🔴 *"A VPN is an **encrypted tunnel** over a **public network**."*
> 🔴 *"**Two types**: **remote-access (one user)** and **site-to-site (whole networks)**."*
> 🔴 *"Protocols: **IPsec, SSL/TLS, and WireGuard** — **avoid legacy options**."*
> 🔴 *"**Secure it**: **strong auth, MFA, patching, and least access**."*
> 🔵 *"Next lecture: **Endpoint Protection**."*

> 🧒 **🧠 ඔබට 4 takeaways ගේ memory aids:**
> ```
│
│   ① 🔐 "TUNNEL over PUBLIC" — VPN = encrypted tunnel on the internet
│      🧠 "Secret tunnel on the public road! 🛣️🔐"
│
│   ② 🔀 "ONE user vs WHOLE networks" — the type distinction
│      🧠 "Remote = ONE person 📱 | Site = WHOLE sites 🏢"
│
│   ③ 🔐 "Modern trio + avoid legacy" — IPsec/TLS/WireGuard ✅ 🚫 PPTP
│      🧠 "IPsec-TLS-WireGuard = GOOD. PPTP-L2TP-alone = BAD!"
│
│   ④ 🔒 "Strong auth + MFA + patch + least access" — secure it right
│      🧠 "Authenticate, Patch, Limit — with MFA on top! 🔑"
│
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧒 ඔබේ complete W1–W9 journey (දැන් ඔබට picture එක පේනවා! 🎯):**
> ```
│
│    📅 W1–W2: Foundations (CIA, physical security)
│    📅 W3–W4: Crypto & access control (the toolbox)
│    📅 W5–W6: Firewalls & malware (perimeter defence)
│    📅 W7:    Network attacks (the threats)
│    📅 W8.1:  Network security solutions (VPN, NAC, DMZ...)
│    📅 W8.2:  Detection/response + Zero Trust (the philosophy)
│    📅 W9:    VPN deep dive + limits + ZTNA (the reality) 🆕
│
│    🎯 THE BIG PICTURE:
│    ┌──────────────────────────────────────────────────────────┐
│    │  🔥 W5  → perimeter defence (firewall)                   │
│    │  🌐 W9  → private connectivity (VPN) — still needed!    │
│    │  🛡️ W8.2 → zero trust mindset — where we're HEADING      │
│    │  🆕 W10 → endpoint protection (protecting the device!)   │
│    └──────────────────────────────────────────────────────────┘
│
│    🧠 "W9 taught you the TUNNEL. W10 will teach you to
│        protect what INSIDE the tunnel is running!" 💻
│   ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 16: ❓ Self-Check Questions

> ### 🟢 **ඔබේම පරීක්ෂා කරන්න! — Answers Part 17 හි තියෙනවා!**

## 📝 Level 1: Basic Understanding

**Q1.** What is a VPN? Give the lecture's definition.

**Q2.** What is an **encrypted tunnel** and why do outsiders see only ciphertext?

**Q3.** List the **4 key characteristics** of a VPN.

**Q4.** Name the **5 reasons** to use a VPN.

**Q5.** How does a VPN replace expensive **leased lines**?

**Q6.** Describe the **5-step flow** of how a VPN works.

**Q7.** What are the **4 building blocks** of a secure tunnel (Part 4)?

**Q8.** What is **encapsulation** and why is it needed in a VPN?

**Q9.** What does **authentication** achieve in a VPN tunnel, and what attack does it prevent?

**Q10.** Why is **integrity** needed if we already have encryption?

**Q11.** What is the difference between **remote-access** and **site-to-site** VPNs?

**Q12.** Name the **3 VPN protocol families** and the layer each operates at.

**Q13.** What are the **3 IPsec components** (ESP, AH, IKE) and what does each do?

**Q14.** What are the **2 IPsec modes** and which is most common?

**Q15.** What does **SSL/TLS VPN** run over, and why is that useful?

**Q16.** What are the characteristics of **OpenVPN** and **WireGuard**?

**Q17.** Which **legacy protocols** must be avoided, and why?

**Q18.** What is the difference between **split tunnel** and **full tunnel**?

**Q19.** Name the **4 VPN authentication methods**.

**Q20.** What are the **5 VPN best practices** from the lecture?

## 📝 Level 2: Comparison & Application

**Q21.** Compare **remote-access** and **site-to-site** across 4 dimensions (what connects, client software, availability, best use).

**Q22.** Compare **ESP** and **AH** in IPsec. Why is AH rarely used today?

**Q23.** What is **IKE** and what are its 3 jobs during tunnel setup?

**Q24.** Compare **IPsec** and **SSL/TLS VPN** across layer, port, firewall-friendliness, and typical use.

**Q25.** Compare **OpenVPN** and **WireGuard** on code size, speed, configuration complexity, and cryptographic modernity.

**Q26.** Compare **full tunnel** and **split tunnel** in terms of security, visibility, and performance.

**Q27.** Compare **pre-shared key** authentication and **certificate** authentication, especially at scale.

**Q28.** What is **AAA** and how does RADIUS support VPN authentication?

## 📝 Level 3: Analysis & Scenario

**Q29.** A company has 50 branches across the country. Their IT team says "we'll use a pre-shared key for each branch." What problem will they hit, and what should they use instead?

**Q30.** A remote worker connects to the corporate VPN, but their personal browsing traffic also goes through the corporate gateway and it's slowing everything down. Which tunneling option is in use, and what are the trade-offs?

**Q31.** Security analysts notice VPN login attempts from a country where the company has no operations, followed by network scanning. Which best practice would have limited the damage, and which would have helped detect it?

**Q32.** Explain how a VPN gateway being unpatched is a serious security risk even though the VPN "encrypts everything."

**Q33.** Why can encryption alone fail to stop an attacker from modifying a payment instruction inside a VPN tunnel?

**Q34.** A bank wants to give remote auditors access to only the audit application, not the entire internal network. Should they use a traditional VPN or ZTNA? Justify using the lecture's limitations.

## 📝 Level 4: Design & Analysis (Hard)

**Q35.** Design a complete VPN solution for a company with: 3 offices (HQ + 2 branches), 40 remote staff, and a strict compliance requirement. Specify: tunnel type per site, protocol choice, authentication method, tunneling mode, and which best practices apply.

**Q36.** Compare **VPN** and **ZTNA** as long-term architectures. Which would you recommend for a cloud-first company with BYOD staff, and why?

**Q37.** A company currently uses PPTP for remote access. Write a migration plan to a modern protocol, explaining each step and the risks involved.

**Q38.** Map the **5 best practices** to the **5 stages** of the W8.2 defence lifecycle (Prevent, Contain, Detect, Respond, Verify). Which stage is most under-served by VPN alone?

**Q39.** Your organisation wants full-tunnel VPN for security, but staff complain about speed. Propose a compromise that preserves security goals, and justify it with the lecture's reasoning.

---

# Part 17: ✅ Answers

## 📝 Level 1 Answers

**A1.** 🔴 A VPN is a **virtual private network that extends a private network across a public one**. It creates an **encrypted tunnel** so that traffic crossing the public internet is visible to outsiders only as **ciphertext**.

**A2.** 🔴 An **encrypted tunnel** is the protected channel created by wrapping and encrypting traffic before it leaves the device. Because the payload is scrambled, anyone watching the public link sees only an **encrypted, meaningless stream** — they cannot read the contents.

**A3.** 🔴 The 4 characteristics are: 🔐 **encrypted tunnel** (traffic wrapped, outsiders see only ciphertext), 🏠 **feels local** (the user works as if plugged into the office LAN), 🌍 **over the internet** (cheap public links instead of costly private lines), and 🎯 the **goal** of **confidentiality, integrity, and authenticity** of traffic in transit.

**A4.** 🔴 The 5 reasons are: 🔒 **privacy** (protects data on untrusted networks like public Wi-Fi), 🏠 **remote work** (secure access to internal systems from anywhere), 🏢 **connect sites** (link branch offices into one private network), 🛡️ **reduce exposure** (keep internal services off the public internet), and 💰 **cost-effective** (replaces expensive dedicated leased lines).

**A5.** 🔵 A VPN carries traffic across **existing, cheap public internet links** instead of a physically dedicated private circuit. So instead of paying for (and physically installing) a leased line, the organisation configures a secure tunnel over the internet it already pays for.

**A6.** 🔴 The 5-step flow is: ① the **user's device** has real, readable data; ② the **VPN client** on that device **encrypts and wraps** it, building the tunnel; ③ it crosses the **public internet as ciphertext only**; ④ the **VPN gateway** **decrypts and forwards** it; ⑤ the data arrives at the internal network. Anyone watching sees only an encrypted, meaningless stream.

**A7.** 🔴 The 4 building blocks are: 📦 **encapsulation** (the original packet placed inside a new outer packet), 🔐 **encryption** (the payload scrambled so it can't be read in transit), 🆔 **authentication** (both ends prove their identity before the tunnel forms), and ✅ **integrity** (any tampering is detected and rejected). Together they build a secure tunnel over an insecure public network.

**A8.** 📦 **Encapsulation** means placing the original packet inside a new outer packet. It's needed because the internet can only route **public** addresses, so the outer header provides public-to-public routing while preserving the internal private addressing (which is why it "feels local"). It also hides the original headers, protects against traffic analysis, and makes the tunnel protocol-independent.

**A9.** 🆔 **Authentication** ensures **both ends prove their identity before the tunnel forms**. It prevents a **man-in-the-middle (MITM)** attack, where an attacker impersonates your VPN gateway and you unknowingly encrypt your data to the attacker. Without authentication, a fake gateway cannot prove who it is, the handshake fails, and the tunnel never forms.

**A10.** ✅ **Encryption hides the content but does not prevent modification.** An attacker can still flip bits in the ciphertext, so a message could be altered or corrupted without being read. **Integrity** checking (HMAC/AEAD tags) detects any such tampering and **rejects** the packet — so you know the data you received is exactly what was sent.

**A11.** 📱 A **remote-access VPN** connects **one user** (or a single device) to a network using **client software on the device**, is used **on demand** by remote and mobile staff (e.g. work-from-home). 🏢 A **site-to-site VPN** connects **whole networks** via **gateway-to-gateway** links that are **always on**, linking offices (e.g. HQ and a branch) with no client software needed by users.

**A12.** 🔴 The 3 families are 🔒 **IPsec** (the **network-layer standard**, operating at layer 3), 🔓 **SSL/TLS** (which **runs over HTTPS**), and ⚡ **WireGuard** (**modern & fast**).

**A13.** 🔴 🔐 **ESP (Encapsulating Security Payload)** **encrypts the data** (providing confidentiality, integrity, and anti-replay). 🔵 **AH (Authentication Header)** provides **integrity and origin authentication but no encryption**. 🤝 **IKE (Internet Key Exchange)** **negotiates keys and builds the tunnel**.

**A14.** 🔴 The two modes are 🚚 **transport mode** (**host-to-host**, encrypting only the payload and leaving the IP header visible) and 🛣️ **tunnel mode** (**gateway-to-gateway**, encrypting the whole packet inside a new outer header). **Tunnel mode** is the common case and forms the **backbone of most site-to-site VPNs**.

**A15.** 🔓 SSL/TLS VPN runs over **HTTPS (TCP 443)**. This is useful because traffic on port 443 looks like ordinary web browsing, so it **passes firewalls** easily, and it needs **little or no client software** (many are browser-based).

**A16.** 🟢 **OpenVPN** is **popular, flexible, and open-source**, built on TLS. ⚡ **WireGuard** is **lean, fast, uses modern cryptography, and is simple to configure**.

**A17.** 🚫 Avoid **PPTP** (its MS-CHAPv2/MPPE encryption can be broken and cracked from the captured handshake) and **old L2TP alone** (L2TP by itself provides no encryption — only **L2TP/IPsec** is acceptable, because IPsec supplies the security).

**A18.** 🛡️ In a **full tunnel**, **all traffic** goes through the VPN, giving **maximum inspection and control** and being **more secure overall**, at the cost of **higher latency and gateway load**. 🔀 In a **split tunnel**, **only corporate traffic** tunnels while other traffic goes **direct**, which is **faster with less load** but gives **weaker visibility and control**.

**A19.** 🔴 The 4 methods are 🔑 **pre-shared key** (a shared secret — simple, but hard to manage at scale), 📜 **certificates** (PKI-based **mutual authentication** — stronger and scalable), 🔑 **MFA** (adds a **second factor** to remote-access logins), and 🏢 **RADIUS/AAA** (central authentication and access policies).

**A20.** 🔴 The 5 best practices are: 💪 use **strong protocols** (IPsec, TLS, or WireGuard — **never PPTP**); 🔑 **require MFA** for every remote-access login; 🔧 **patch the gateway** because VPN appliances are prime targets; 🎯 enforce **least access** by segmenting and limiting what VPN users can reach; and 📋 **log & monitor** VPN sessions for anomalies.

## 📝 Level 2 Answers

**A21.**
| 🟢 Dimension | 📱 Remote-Access | 🏢 Site-to-Site |
|---|---|---|
| 🟢 **What connects** | 👤 one user's device | 🏢 two whole networks |
| 🟢 **Client software** | ✅ required on the device | ❌ none (gateways only) |
| 🟢 **Availability** | ⏱️ on demand | 🔄 always on (permanent) |
| 🟢 **Best for** | 🏠 remote & mobile staff | 🏬 linking offices (HQ ↔ branch) |
| 🟢 **Authentication** | 👤 authenticates the user | 🆔 authenticates the gateway |

**A22.** 🔐 **ESP encrypts the data** and also provides integrity and anti-replay protection, so it gives confidentiality. 🔏 **AH provides integrity and origin authentication but no encryption**, so the payload remains readable. AH is rarely used today because it offers **no confidentiality** — modern requirements demand encryption, so **ESP is preferred**. AH's only remaining advantages are that it authenticates the IP header itself and avoids needing an extra UDP port for NAT traversal.

**A23.** 🤝 **IKE (Internet Key Exchange)** is the setup phase that prepares a secure channel. Its 3 jobs are: 🆔 **authenticating the peers** (via certificates or PSK), 🔐 **negotiating the algorithms** to use (encryption, integrity, and key-exchange groups — agreeing on the highest common option), and 🤝 **exchanging keys** using **Diffie-Hellman** so both ends share a secret that was never transmitted. It then **builds the tunnel** (Phase 1 establishes trust; Phase 2 creates the data-carrying child SA).

**A24.**
| 🟢 Feature | 🔒 IPsec | 🔓 SSL/TLS VPN |
|---|---|---|
| 🟢 **Layer** | network layer (L3) | runs over HTTPS (TCP 443) |
| 🟢 **Port** | IP protocol 50 / UDP 4500 | TCP 443 |
| 🟢 **Firewall** | ⚠️ may be blocked | ✅ passes firewalls easily |
| 🟢 **Client** | software needed | little client needed |
| 🟢 **Typical use** | site-to-site VPNs | remote-access users |

**A25.** 🟢 **OpenVPN** has a large codebase (~100,000+ lines), moderate speed, complex configuration, and can use many (including older) crypto options — but it is mature and feature-rich. ⚡ **WireGuard** has a tiny codebase (~4,000 lines, easy to audit), is very fast, has very simple configuration, and uses only modern cryptography — though it offers fewer enterprise features and less TCP fallback.

**A26.** 🛡️ **Full tunnel** is **more secure** and gives **maximum inspection, control, and visibility** (the company sees all traffic), but incurs **higher latency and gateway load**. 🔀 **Split tunnel** is **faster with less load** because only corporate traffic is tunnelled, but provides **weaker visibility and control** — the company cannot filter or monitor personal traffic, creating a blind spot.

**A27.** 🔑 A **pre-shared key** is simple and needs no PKI, but at scale it is painful: every site holds the same type of secret, rotation requires changing keys everywhere (causing downtime), there is **no per-endpoint accountability** if one leaks, and you cannot tell which site is responsible. 📜 **Certificates** are **stronger and scalable** because each gateway has its own certificate issued by a CA, you can **revoke one endpoint** without touching others, you get **per-endpoint accountability**, and short certificate lifetimes keep the system safe.

**A28.** 🏢 **AAA** stands for 🆔 **Authentication** (who are you?), 🔑 **Authorization** (what may you do?), and 📊 **Accounting/Auditing** (what did you do?). **RADIUS** is a central server that performs these functions for many remote users: it holds the user database, applies access policies, and records session usage. The VPN gateway simply forwards each authentication request to RADIUS, so staff can be added, removed, or disabled in **one central place**, with consistent policies and a full audit trail.

## 📝 Level 3 Answers

**A29.** 🔑 With 50 branches they would hit the classic PSK problem: **50 shared secrets to distribute, store, and rotate**. Rotating one key forces changes at both ends (and a **downtime** window), there is **no per-branch accountability** if a key leaks, and it is impossible to tell which branch was compromised. They should use 📜 **certificates** (PKI-based mutual authentication), because certificates are **stronger and scalable** — a central CA issues each gateway its own certificate, and a single certificate can be revoked without touching the other 49 branches, usually with a central **RADIUS/AAA** server enforcing policy.

**A30.** 🔵 They are using a **full tunnel** (all traffic, including personal browsing, is forced through the corporate gateway). The trade-offs are exactly those the lecture states: full tunnel gives **maximum inspection and control** and is **more secure overall**, but the central gateway becomes a bottleneck, so personal browsing suffers **higher latency and gateway load**. If they switched to **split tunnel**, only corporate traffic would tunnel and performance would improve, but the organisation would lose **visibility and control** over non-corporate traffic and create a potential blind spot for malware or exfiltration.

**A31.** 🔴 The damage would have been **limited by best practice ④ (least access)** — segmenting and limiting what VPN users can reach, so a compromised session could not roam the whole network. 🛡️ The attack would have been **detected by best practice ⑤ (log & monitor)**: watching VPN sessions for anomalies (impossible travel, failed-then-successful logins, post-login scanning) and feeding those logs into a SIEM. 🔑 **MFA (②)** would also have made a stolen credential far less useful.

**A32.** 🔴 Encryption protects data **in transit**, but it does not protect the **device performing the encryption**. The VPN gateway is typically **internet-facing**, so it is continuously scanned by attackers. If it runs vulnerable firmware (a known CVE) and is left unpatched, an attacker can compromise the gateway itself — and because the gateway is trusted and holds the decryption keys, compromising it gives a **direct, authenticated path into the internal network**, bypassing every other control. This is why the lecture calls it a **prime target** and insists on patching.

**A33.** 🔴 Because encryption only guarantees **confidentiality**, not **integrity**. An attacker in the middle cannot read the ciphertext, but can still **modify the encrypted bytes**. Without an integrity mechanism, a modified ciphertext would simply decrypt into corrupted or malicious content, and the receiver might accept it. This is why the tunnel also needs **integrity checking** (HMAC or AEAD) so that any tampering is **detected and the packet rejected**.

**A34.** 🛡️ They should use **ZTNA**. The lecture's first VPN limitation is **broad access** — once connected, a user often reaches the **whole network**, which violates least privilege. Auditors need only the audit application, so **ZTNA grants app-by-app access** rather than full-network access, and verifies every request (consistent with the zero-trust model from W8.2). With a traditional VPN, the auditors would receive unnecessary reach into payroll, legacy systems, and other internal resources they have no business touching.

## 📝 Level 4 Answers

**A35.**
```
   🏢 VPN SOLUTION DESIGN — 3 offices + 40 remote staff (compliant)
   ═══════════════════════════════════════════════════════════════════

   🏬 HQ ↔ BRANCH 1,  BRANCH 2 — SITE-TO-SITE
   ├── Protocol: 🔒 IPsec (IKEv2 + ESP, AES-256/GCM, DH group 19)
   │             📜 certificate-based mutual authentication
   │             ⏱️ PFS enabled (forward secrecy)
   ├── Mode:    🛣️ TUNNEL mode (gateway-to-gateway)
   ├── Routing: corporate subnets only
   └── HA:     dual gateways / failover
│
│
   👤 40 REMOTE STAFF — REMOTE-ACCESS
   ├── Protocol: 🔓 SSL/TLS (OpenVPN) or ⚡ WireGuard
   │             (chosen because staff connect from home/café
   │              networks where port 443 is permitted)
   ├── Client:  managed profile, auto-updates, EDR installed
   ├── Auth:    📜 user certificate + 🔑 MFA (app push/hardware key)
   │             🏢 RADIUS/AAA for central policy
   └── Mode:    🛡️ FULL tunnel (compliance requires full visibility),
                with performance managed by regional gateways
│
│
   🔒 COMPLIANCE REQUIREMENTS
   ├── 📋 Log ALL sessions; retain ≥ 1 year; SIEM integration
   ├── 🎯 Least access: per-role ACLs, no access to legacy subnet
   ├── 🔑 MFA mandatory for every remote login (no exceptions)
   ├── 📜 Config baselines; change control on gateways
   └── 🔍 Annual pen test of the remote access path
│
│
   ✅ BEST PRACTICES MAPPED
   ├── ① Strong protocols: IPsec + TLS/WireGuard only, no PPTP
   ├── ② Require MFA on all remote logins
   ├── ③ Patch gateways within 7 days of vendor advisories
   ├── ④ Least access: segmentation + per-role ACLs
   └── ⑤ Log & monitor: SIEM correlation, anomaly alerting
│
│   🧠 Note: full tunnel chosen over split tunnel BECAUSE the
│      compliance requirement demands full inspection; latency is
│      mitigated with regional gateways rather than weakening control.
│   ═══════════════════════════════════════════════════════════════════
```

**A36.**
```
   🔐 VPN vs 🛡️ ZTNA — LONG-TERM ARCHITECTURE
   ═══════════════════════════════════════════════════════════════════

   🔐 VPN — network-centric
   ├── grants access to a WHOLE NETWORK (broad access ❌)
   ├── assumes the device is fine once authenticated
   ├── backhaul of all traffic through a central gateway (latency ❌)
   ├── gateway is a prime, internet-facing target ❌
   └── fits: on-premises networks, static sites
│
│   🛡️ ZTNA — identity- and app-centric
   ├── grants APP-BY-APP access (least privilege ✅)
   ├── verifies EVERY request, checks device posture
   ├── traffic goes closer to user/cloud (less backhaul ✅)
   ├── no single internet-facing chokepoint
   └── fits: cloud/SaaS, BYOD, distributed workforce
│
│
   🎯 RECOMMENDATION for a cloud-first, BYOD company: **ZTNA**
│   ├── Most apps are SaaS/cloud — no need for network-level reach
│   ├── BYOD devices are untrusted → zero-trust verification fits
│   ├── Reduces the broad-access problem (limitation ①)
│   ├── Reduces the central-gateway latency problem (limitation ②)
│   └── Aligns with W8.2's zero trust: verify explicitly, assume breach
│
│   ⚠️ BUT keep VPNs where they still fit:
│   ├── Legacy on-premises protocols that ZTNA cannot proxy
│   ├── Site-to-site links between fixed offices
│   └── Third-party/vendor access needing a controlled tunnel
│
│   🧠 "ZTNA replaces network-level access; it does not eliminate
│      the need for encrypted tunnels — it makes them per-app." 🔄
│   ═══════════════════════════════════════════════════════════════════
```

**A37.**
```
   🚫 PPTP → ✅ MODERN PROTOCOL — MIGRATION PLAN
   ═══════════════════════════════════════════════════════════════════

   ① 📋 ASSESS (week 1-2)
   ├── Enumerate who uses remote access and from where
   ├── Record OS/client versions (PPTP needs admin rights anyway)
   ├── Identify which internal resources are actually needed
   │   └── 🎯 enables least-access design (W4 principle!)
│
│   ② 🏗️ BUILD THE NEW SERVICE (week 2-4)
   ├── Deploy new gateway: IPsec/IKEv2 for site-to-site,
   │   SSL/TLS (OpenVPN) or WireGuard for remote staff
   ├── 🔑 Issue certificates via the existing CA (W8.1 Part 16)
   ├── 🏢 Enforce MFA + RADIUS policy on the new gateway
   ├── 🛡️ Run in PARALLEL with PPTP (both active, not yet cut over)
│
│   ③ 🧪 PILOT + TEST (week 4-5)
   ├── Migrate a small user group first
   ├── Test: all platforms (Windows/macOS/iOS/Android),
   │   captive portals, hotel/café networks, throughput
   ├── 🛡️ Pen-test the new gateway BEFORE users rely on it
│
│   ④ 📣 MIGRATE USERS (week 5-8)
   ├── Communicate changes; supply pre-configured clients
   ├── Force profile updates; monitor adoption
│
│   ⑤ 🚫 CUT OVER + HARDEN (week 8+)
   ├── DISABLE PPTP entirely once migration is complete
   ├── Remove PPTP firewall rules; block port 1723
   └── 🔧 Patch the new gateway on a strict cycle
│
│   ⚠️ RISKS & MITIGATIONS
   ├── ❌ Legacy OS that only supports PPTP
   │      → 🛡️ Upgrade the OS or replace the device; do NOT
   │        keep a parallel PPTP service as a permanent fallback
   ├── ❌ User lockout if the new gateway misbehaves
   │      → 🧪 Pilot thoroughly; keep a tested rollback path
   ├── ❌ Performance surprises on poor links
   │      → ⚡ WireGuard or a lighter cipher suite where needed
│
│   🔴 WHY: PPTP's MS-CHAPv2/MPPE can be broken, giving a false
│      sense of security. Migration must END with PPTP gone —
│      a partial migration leaves the weakest link in place.
│   ═══════════════════════════════════════════════════════════════════
```

**A38.**
```
   🔗 BEST PRACTICES × DEFENCE LIFECYCLE (W8.2 Part 13!)
   ═══════════════════════════════════════════════════════════════════

   🛡️ PREVENT
   ├── ① Strong protocols (IPsec/TLS/WireGuard, never PPTP)
   └── ② Require MFA on every remote-access login
│
│   📦 CONTAIN
   └── ④ Least access — segment and limit reachable systems
│
│   👁️ DETECT
   ├── ⑤ Log & monitor VPN sessions for anomalies
│
│   🚨 RESPOND
   └── (partially — VPN gives you the ability to revoke sessions
│        and cut the tunnel, but the playbooks live in the IR
│        process and SOC, not in the VPN itself)
│
│   ✅ VERIFY
   ├── ② MFA + ④ least access are the VPN's contribution
   └── ⚠️ but TRUE continuous verification is where VPN is weak
│
│
│   🎯 MOST UNDER-SERVED STAGE: **VERIFY** ⚠️
│
│   🔴 Why: a VPN authenticates ONCE at connection time, then the
│   user holds broad access for the session's lifetime. It does not
│   continuously re-evaluate posture, so it cannot satisfy
│   "verify every request" — that is precisely the ZTNA /
│   zero-trust model (Part 13).
│
│   🔗 The other under-served stage is RESPOND — VPN provides
│   kill-switch and session-revocation capability, but detection
│   and response orchestration (SIEM/SOC/EDR) must come from W8.2.
│
│   🧠 "VPN is a strong CONNECTIVITY and PREVENTION control,
│      but zero trust and detection/response must complete the picture."
│   ═══════════════════════════════════════════════════════════════════
```

**A39.**
```
   ⚖️ COMPROMISE — SECURITY vs SPEED (full vs split tunnel)
   ═══════════════════════════════════════════════════════════════════

   🎯 The conflict: full tunnel = maximum inspection & control
      (security ✅) but higher latency & gateway load (speed ❌)
│
│   🛡️ OPTIONS THAT PRESERVE THE SECURITY GOAL
│
│   ① 🌍 REGIONAL/GEODISTRIBUTED GATEWAYS  ← best option
│      └── 🧠 Same security posture (full tunnel), but users connect
│          to a nearby gateway, so the long backhaul (the real
│          cause of latency) is removed. ✅ Security kept intact.
│
│   ② ⚡ FASTER CRYPTOGRAPHY
│      └── Choose WireGuard or AES-GCM hardware acceleration so the
│          encrypt/decrypt step (the CPU cost) stops being the
│          bottleneck. Security improves AND speed improves. ✅
│
│   ③ 🎯 SPLIT TUNNEL WITH CONTROLS (partial compromise)
│      └── Tunnel corporate traffic; block risky categories
│          (streaming, gambling, adult) via DNS filtering; enforce
│          EDR + compliance on the device.
│          ⚠️ Honest drawback: this sacrifices some visibility
│          (limitation of split tunnel), so it does NOT fully
│          preserve the "inspect everything" goal.
│
│   ④ ⏱️ ADDRESS SPECIFIC PAIN POINTS
│      └── Not every app needs the VPN. Exempt trusted, low-risk
│          traffic (e.g. video calls) via policy, while keeping
│          sensitive traffic tunnelled.
│
│   ⑤ 📢 SET EXPECTATIONS
│      └── Explain that latency is the price of central inspection,
│          and that security requirements (compliance) mandate it.
│
│   🎯 RECOMMENDED PLAN: ① + ② first (no security loss at all).
│      Only fall back to ③ if business needs still demand it, and
│      record the accepted risk — because the lecture is explicit
│      that split tunnel gives weaker visibility and control, and
│      creates a blind spot for malware and exfiltration.
│
│   🧒 "If you can fix speed at the GATEWAY, never trade away
│      VISIBILITY at the user. 🔐 ➡️ ⚙️, not 🔐 ➡️ ❌"
│   ═══════════════════════════════════════════════════════════════════
```

---

# Part 18: 🗺️ Progress Summary

```
   🗺️ WEEK 9 — VIRTUAL PRIVATE NETWORKS COMPLETE! ✅
   ═══════════════════════════════════════════════════════════════════

   ✅ Part  1  🆕 What Is a VPN?
   ✅ Part  2  🔁 Why Use a VPN?
   ✅ Part  3  ⚙️ How a VPN Works
   ✅ Part  4  📦 Tunneling & Encryption
   ✅ Part  5  🔀 Remote-Access vs. Site-to-Site
   ✅ Part  6  📱 Remote-Access VPN — Deep Dive
   ✅ Part  7  🏢 Site-to-Site VPN — Deep Dive
   ✅ Part  8  🔐 VPN Protocols
   ✅ Part  9  🔒 IPsec in Depth
   ✅ Part 10  🔓 SSL/TLS & Modern VPNs
   ✅ Part 11  🔀 Split Tunnel vs. Full Tunnel
   ✅ Part 12  🔑 VPN Authentication
   ✅ Part 13  ⚠️ Limitations & VPN vs. ZTNA
   ✅ Part 14  ✅ Best Practices
   ✅ Part 15  🎯 Key Takeaways
   ✅ Part 16  ❓ Self-Check Questions
   ✅ Part 17  ✅ Answers
   ✅ Part 18  🗺️ Progress Summary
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
| 📅 Week 8.2 | 🛡️ Network Security Solutions (Part 2) | ✅ Done |
| 📅 **Week 9** | 🌍 **Virtual Private Networks** | ✅ **Complete!** |
| 📅 Week 10 | 💻 Endpoint Protection Solutions | ⏭️ Next! |
| 📅 Week 11 | 🔍 Endpoint Vulnerability Assessment | 📋 Pending |

---

# Part 19: 👀 Week 10 Preview — Endpoint Protection Solutions

> ### 🔵 *"Next lecture: **Endpoint Protection Solutions**."*

```
   👀 WEEK 10 PREVIEW — ENDPOINT PROTECTION SOLUTIONS! 💻
   ═══════════════════════════════════════════════════════════════════

   📅 W6:  🦠 Malicious software & mitigation (the THREAT!)
   📅 W8.2: 💻 AV → EDR → XDR (a quick intro!)
   📅 W10: 🛡️ ENDPOINT PROTECTION — the FULL DEEP DIVE! 🎯
   ═══════════════════════════════════════════════════════════════════

   🔮 EXPECTED TOPICS:
   ├── 🖥️ What is an endpoint? (device + user = the last line!)
   ├── 🦠 Endpoint threats (malware, ransomware, phishing, insider)
   ├── 🛡️ Endpoint protection suites (AV, EDR, XDR, HIDS)
   ├── 🔒 Endpoint hardening (patching, least privilege, encryption)
   ├── 📱 Mobile & BYOD endpoint protection
   ├── 🤖 AI/ML-based detection & behavioural analytics
   └── 🏢 Managing endpoints at scale (MDM, EDR management, policy)
│
│
│   🔗 W6 → W8.2 → W10 CONNECTION:
│    ═══════════════════════════════════════════════════════════════════
│
│    📅 Week 6:  🦠 malware TYPES & mitigation techniques
│    📅 W8.2 P7: 💻 AV, EDR, XDR (introduced briefly)
│    📅 Week 10: 🛡️ how these solutions WORK & are DEPLOYED
│
│    💡 "W6 = the enemy. W8.2 = a first look. W10 = the arsenal." 🛡️
│
│
│   🎯 WEEK 10 LEARNING OUTCOMES:
│    ═══════════════════════════════════════════════════════════════════
│   ├── ✅ Define an endpoint and enumerate endpoint threats
│   ├── ✅ Explain how AV, EDR, and XDR differ in capability
│   ├── ✅ Describe endpoint hardening practices
│   ├── ✅ Explain the role of EDR in detection & response
│   └── ✅ Justify endpoint protection as the LAST LINE of defence
│
│
│   💬 "See you in Week 10! 👋"
│    ═══════════════════════════════════════════════════════════════════
> ```

> ### 🎉 **WEEKS 1–9 COMPLETE! (9 of 12) 🎉**
>
> **ඔබ දැන්තම cover කරලා ඉන්නේ:**
>
> ✅ Foundations (W1-W2) → Crypto & Access Control (W3-W4) → Perimeter (W5) → Malware (W6) → Attacks (W7) → Network Solutions (W8.1-W8.2) → VPNs (W9)
>
> 🛡️ **9 complete guides** · ❓ **hundreds of exam-style questions** with full ✅ answers
>
> 🚀 **Remaining: Week 10 (Endpoint Protection) + Week 11 (Endpoint Vulnerability Assessment)!**
