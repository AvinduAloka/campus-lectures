# Week 07 - Network Attacks & Mitigation (ජාල ආකරණ සහ ඒවාට මුදන්‍යය)

> **ITE3143 – Information Security** | Lecture 7: Network Attacks & Mitigation | **Dr. Sunimal Rathnayake** | 22 slides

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
| 1 | 🔁 **Recap** | access control, **network defences**, **malware** |
| 2 | 🌐 **Threats** | networks ට **කොහොමද සහ ඇයි** attack වෙන්නේ |
| 3 | ⚔️ **Attacks** | sniffing, spoofing, **MitM**, **DoS** සහ තවත් |
| 4 | 🛡️ **Mitigation** | **encryption, network controls, hardening** |
| 5 | 🛡️ **Together** | network එකට **defence in depth** |
| 6 | 🎯 **Wrap-up** | key takeaways |

---

# Part 1: 🔁 Recap — පෙර සති 3 කොටුපලද?

```
   🔁 RECAP — ඔබ ඉගෙනගත්තා!
   ═══════════════════════════════════════════════════════════

   ┌──────────────────────────────────────────────────────┐
   │ 🚪 WEEK 4 — ACCESS CONTROL MECHANISMS               │
   │ 🧱 IAAA | 📂 DAC | 🏷️ MAC | 👥 RBAC | 🧬 ABAC      │
   │ 🔒 Least privilege | 🔑 MFA                         │
   └──────────────────────────────────────────────────────┘
                          │
                          ▼
   ┌──────────────────────────────────────────────────────┐
   │ 🔥 WEEK 5 — FIREWALLS, IDS & IPS                    │
   │ 📦 Packet Filter | 🧠 Stateful | 🔍 Proxy | 🌟 NGFW   │
   │ 🏗️ DMZ | 👁️ IDS (alert) | 🛡️ IPS (block)          │
   │ 🔍 Signature | 🧠 Anomaly | 🤖 Heuristic            │
   │ 🌐 NIDS | 💻 HIDS                                   │
   └──────────────────────────────────────────────────────┘
                          │
                          ▼
   ┌──────────────────────────────────────────────────────┐
   │ 🦠 WEEK 6 — MALICIOUS SOFTWARE & MITIGATION         │
   │ 🦠 Virus 🧬 | 🐛 Worm | 🐴 Trojan | 💰 Ransomware   │
   │ 🤖 Botnet + C2 | 🎭 Rootkit | 👻 Fileless | 🎯 APT  │
   │ 🔄 Lifecycle: 📦→🐛→💾→📡→💀                        │
   │ 🚑 Response: I-E-R-I-L!                             │
   └──────────────────────────────────────────────────────┘
                          │
                          ▼
   ╔══════════════════════════════════════════════════════╗
   ║ 🌐 WEEK 7 — NETWORK ATTACKS & MITIGATION            ║
   ║ "ජාලය තමයි **battlefield** එක!" ⚔️🌐                ║
   ╚══════════════════════════════════════════════════════╝
```

> ### 🟣 **ඉතාමත් වැදගතියක් — Week 6 → Week 7 bridge!**
> ```
>    🦠 MALWARE (Week 6) vs 🌐 NETWORK ATTACK (Week 7)
>    ══════════════════════════════════════════════════════════════════
>
>    🦠 Malware = 🔫 **දේ (payload / weapon)** — ඔබ අතේ තියෙන gun!
│
│    🌐 Network attack = 🛣️ **එකට යන මාර්ගය (channel)**
│       — ඒ gun එක **කොහොමද** ඔබට ලැබේ!
│
│    ══════════════════════════════════════════════════════════════════
>    🧠 ANALOGY:
>    ══════════════════════════════════════════════════════════════════
│
│    🔫 ඔබ තියෙන්නේ තුළම තියෙන ගඩුම (gun) = 🦠 MALWARE!
│       🏢 ඔබ ඉන්නේ ගෙදර (network) ඇතුළේ!
│
│    🧑‍🔧 😈 අයිබගයිගේ ගමේ නියමයේ ගත්තෝංගවලින්
│       ගියට ගොඩේ ඇතුළට **කරන** route එක = 🌐 NETWORK ATTACK!
│
│    💡 Week 6 = **ඔබේ gun එක ආරක්ෂා කරනවා** (antivirus!)
│       💡 Week 7 = **ඒ route එක block කරනවා** (firewall, encryption!)
│    ══════════════════════════════════════════════════════════════════
> ```
>
> 🎓 **ඉතාමත් වැදගත් ඉගෙනුම:**
> ```
>    🦠 Week 6 — MALWARE (software එකක් ඇතුළේ!)
│
│       🦠 Malware types ──────── 🌐 ATTACK types
│       ────────────────         ─────────────
│       🦠 Virus         ──────▶  📡 packet එකක ඇතුළේ copy!
│       🐛 Worm         ──────▶  🌐 Network පුරාම spread (exploit!)
│       🐴 Trojan       ──────▶  🎭 Spoofing (trust කරලා!) හෝ MitM
│       💰 Ransomware   ──────▶  💥 DoS/DDoS (availability destroy!)
│       🤖 Botnet       ──────▶  💥 DDoS attack! (bots! — Part 7 බලන්න!)
│       ⌨️ Keylogger    ──────▶  🕵️ Sniffing (traffic capture!)
│       🎭 Rootkit      ──────▶  🔑 Credential/Sniffing attacks
│
│       ══════════════════════════════════════════════════════════════════
>       🔴 Week 6 focus: **malicious software මුලින්ම** (the payload)
│       🔴 Week 7 focus: **network එක මත** attacks (the transport)
│       ══════════════════════════════════════════════════════════════════
> ```

---

# Part 2: 🌐 The Network Threat Landscape

> ### 🟢 **"Networks are EXPOSED: data travels across shared, untrusted links."**
> ### 🔴 **"ONE WEAK LINK: a single exposed service can COMPROMISE a network!"**

```
   🌐 THE NETWORK THREAT LANDSCAPE
   ═══════════════════════════════════════════════════════════════════

   🌍 ලෝකයේ network traffic ගලා යනවා...
   ═══════════════════════════════════════════════════════════════════

        👤 A ──╮
                │  ═════╗
        👤 B ──╢  untrusted ════╢──▶ 🖥️ SERVER
                │   links  ════╢      (bank login!)
        👤 C ──╣          ════╢
                │  ═════╝      ⬇️
        👤 D ──╯                🎯 Attacker listens HERE! 🕵️

   ═══════════════════════════════════════════════════════════════════
   🔴 EVERY link එකක්ම attack එකකට EXPOSED! 😱
   ═══════════════════════════════════════════════════════════════════
```

| 🟢 කොටස | අර්ථය (Source) | විස්තරය |
|---|---|---|
| 🌐 **Exposed** | data travels across **shared, untrusted links** | 📡 Wi-Fi, Internet, ISP links — 😈 **ඔබව නොදැන** බලන්න පුළුවන්! |
| 👥 **Many attackers** | **hobbyists → organised crime → nation-states** | 😈 "script kiddie" එකකුත් (easy tools) සිට 😱 **APT** (Week 6!) දක්වා! |
| 🎯 **Two broad aims** | **observe/steal data** හෝ **disrupt availability** | 🕵️ බලනවා/steal කරනවා (confidentiality) 💥 හෝ service නවත්වනවා (availability) |
| ⚙️ **Automated** | tools **constantly** scan & attack whole internet | 🤖 **Bots 24/7**! ඔබ නිදුපෙන තියනවත් scan! 😱 |
| 🔴 **One weak link** | single **exposed service** → compromise network | 🚪 **එකම** open port/service එකක් = සම්පූර්ණ network එකට ඇතුළු වීම! 💀 |

## 2.1 🔴 The "One Weak Link" Problem

```
   🔴 "ONE WEAK LINK" — THE CHAIN REACTION!
   ═══════════════════════════════════════════════════════════════════

   🔗 "ඔබගේ ජාලය chain එකක් වගේද?"
   ═══════════════════════════════════════════════════════════════════

   🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️
    🔒  🔒  🔒  🔒  🔒  🔒  🔓  🔒  🔒  🔒  🔒  🔒  🔒  🔒  🔒  🔒
                                   ↑
                    මේ ONE weak link එක නිසා ඔක්කොම පියවෙනවා! 💀

   😱 SCENARIO:
   ═══════════════════════════════════════════════════════════════════
   🖥️ PC-01 ... 🖥️ PC-14 (servers) — 🔒 ALL PATCHED, SECURED! ✅
   🖥️ PC-15 — 🔓 ONE outdated service! (port 3389 RDP unpatched!)
                  │
                  ▼
   😈 Attacker: "🧐 Recon (Part 3) කරලා දැනගත්තා port 3389 open!"
   🐛 Exploit! → 💀 PC-15 compromised!
   🏃 **Lateral movement** → 🖥️ PC-14 → 🖥️ PC-13 → 🖥️ PC-01!
   🗄️ DATABASE — 💀 **ඔක්කොම compromise!** (1 weak link නිසා!)
   ═══════════════════════════════════════════════════════════════════

   💡 LESSON: 🎯 ඔබේ ඔක්කොම PC patched කරලා තියෙනවා, **ඒත් 1 PC** එක
      නොගැන්තත් ඔක්කොම **risk** එකට! 🔴
│
│      👉 ඒ නිසා: 🔧 **Patching** (W6!), 🏗️ **Segmentation** (W5 DMZ!),
│         📊 **Monitoring** (Part 11 බලන්න!) — ඔක්කොම ඕන! 🛡️
│    ═══════════════════════════════════════════════════════════════════
```

## 2.2 🎯 Two Broad Aims — CIA Triad!

```
   🎯 TWO BROAD AIMS — CIA Triad Map!
   ═══════════════════════════════════════════════════════════════════

   🔴 Aim 1: 👁️ OBSERVE / STEAL DATA
   ──────────────────────────────────────
   🔓 **Confidentiality** broken! (CIA එකේ C! 🔴)
   🕵️ Attackers ඔබේ secrets බලනවා! steal කරනවා!
│
│   Examples:
│   ├── 🕵️ Sniffing (Part 4) — traffic capture!
│   ├── 🎭 MitM (Part 6) — read/alter!
│   ├── 🔑 Credential theft (Part 9) — passwords!
│   └── 🎯 DNS spoofing (Part 8) — fake sites!
│
│   ═══════════════════════════════════════════════════════════════════
│
│   🔴 Aim 2: 💥 DISRUPT AVAILABILITY
│   ──────────────────────────────────────
   🔓 **Availability** broken! (CIA එකේ A! 🔴)
│
│   💥 Service නවත්වනවා — users ට **service ලැබෙන්නේ නැත!**
│
│   Examples:
│   ├── 💥 DoS/DDoS (Part 7) — flood!
│   ├── 🦠 Worm (W6!) — network clog!
│   ├── 🤖 Botnet (W6!) — distributed attack!
│   └── 🔒 Ransomware (W6!) — data lock!
│
│   ═══════════════════════════════════════════════════════════════════
│
│   💡 Aim 2 එකේ bonus: "cover for OTHER attacks!"
│      😈 DoS එකක් කරනවා → 👨‍💼 busy → 😈 ඇත්ත attack එක කරනවා
│         unnoticed! 🎭 (ඔබේ Lecture: "cover for other attacks")
│    ═══════════════════════════════════════════════════════════════════
```

> 🎓 **🟢 CIA Triad — ඔබ Week 1 ඉගෙනගත්තා මේක මතක තියාගන්න!**
> ```
>    🎯 CIA TRIAD
>    ═══════════════════════════════════════════════════════════════════
│
│          🔐 C onfidentiality         ← 🔴 Aim 1 (observe/steal!)
│              (data secret)
│              ↑
│              │ ATTACKERS GOAL
│              ↓
│          ✅ I ntegrity
│              (data unchanged)    ← 🎭 MitM alters data!
│
│          💥 A vailability           ← 🔴 Aim 2 (disrupt!)
│              (service running)
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔵 *"Networks are **exposed**: data travels across **shared, untrusted links**."*
> 🔵 *"Many attackers: from **hobbyists to organised crime and nation-states**."*
> 🔴 *"**Two broad aims**: observe/steal data, or **disrupt availability**."*
> 🔵 *"**Automated**: tools **scan and attack the whole internet constantly**."*
> 🔴 *"**One weak link**: a single exposed service can **compromise a network**."*

---

# Part 3: 👁️ vs ⚔️ Passive vs. Active Attacks

> ### 🟢 **"Passive — ONLY LISTENS (no change). Active — ALTERS or INJECTS traffic."**

```
   👁️ PASSIVE  vs  ⚔️ ACTIVE ATTACKS
   ═══════════════════════════════════════════════════════════════════

   👁️ PASSIVE                          ⚔️ ACTIVE
   ═══════════                         ═══════════
   🎧 "Only LISTENS"                   ✏️ "ALTERS or INJECTS"
   🚫 No change to traffic!            ✏️ Traffic MODIFIES!
   🫥 VERY HARD to detect! 😱          👁️ EASIER to detect!
   🕵️ Sniffing & eavesdropping         🎭 Spoofing, MitM, DoS
   📊 Traffic analysis, recon          💥 Can DISRUPT or DAMAGE!
   ═══════════════════════════════════════════════════════════════════
```

| 🔍 Criteria | 👁️ **Passive** | ⚔️ **Active** |
|---|---|---|
| **එක වාක්‍යයෙන්** | **"Only listens — no change"** | **"Alters or injects traffic"** |
| **Traffic** | 🎧 **බලනවා පමණයි!** (no modify) | ✏️ **modify/inject කරනවා!** |
| **Detection** | 🫥 **VERY hard!** 😱 | 👁️ **Easier!** |
| **Examples** | 🕵️ **Sniffing & eavesdropping**, 📊 **traffic analysis, recon** | 🎭 **Spoofing, MitM**, 💥 **DoS** |
| **Damage** | 🔓 data කියවනවා (steal!) | 💥 **disrupt or damage**! |
| **Goal** | 🕵️ **Confidentiality** 💰 | 💥 **Availability** (or both!) |

> ### 🔴 **ඇයි PASSIVE attacks "VERY HARD to detect"?**
> ```
>    👁️ PASSIVE attack — victim ට කියන්න දේ **නැත!**
│
│    🎧 ඔබ Wi-Fi එකට connect (hotel airport ✈️)
│    🕵️ Attacker SAME network එකේ — traffic sniff කරනවා
│    👤 Nimal: "📧 email යවනවා..." (කිසිම change නැත!)
│    🕵️ Attacker: "😈 මට පුරාම කියවෙනවා! HTTP cleartext!"
│
│    😱 Nimal ට **කියන්න බැහැ** — ඔහුට කුමක් දැනෙන්නේ නැත! 🫥
│    💡 ඒ නිසා පමණක් **ENCRYPT** කරන්න පුළුවන්! 🔐
│
│    ═══════════════════════════════════════════════════════════════════
│    🟣 BOOK EXAMPLE — "The Wire" TV series! 📺
│    👤 Nimal checks email on public Wi-Fi at a coffee shop ☕
│    🕵️ Man at the next table captures all packets! 🕵️
│    😱 "How did they know my bank PIN?!" 💀
│    💡 SOLUTION: HTTPS 🔐 (encrypted) or VPN! 🛡️
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 👁️ **Passive:** *"Only listens — no change. Very hard to detect. Sniffing & eavesdropping. Traffic analysis, recon."*
> ⚔️ **Active:** *"Alters or injects traffic. Easier to detect. Spoofing, MitM, DoS. Can disrupt or damage."*

---

# Part 4: 🔍 Reconnaissance & Scanning

> ### 🟢 **"Footprinting: gather PUBLIC INFO — domains, IPs, and staff."**
> ### 🟢 **"Port scanning: find OPEN PORTS and RUNNING SERVICES (e.g., Nmap)."**
> ### 🟢 **"Fingerprinting: identify OPERATING SYSTEMS and SOFTWARE VERSIONS."**
> ### 🔴 **"Goal: MAP the target THOROUGHLY BEFORE attacking."**

```
   🔍 RECONNAISSANCE & SCANNING — THE ATTACKER'S FIRST STEP!
   ═══════════════════════════════════════════════════════════════════

   🎯 "MAP the target THOROUGHLY before attacking!"
│
│    😈 Attacker's journey:
│    ═══════════════════════════════════════════════════════════════════
│    ① 👣 FOOTPRINTING     ──▶ ② 🚪 PORT SCANNING     ──▶ ③ 🔎 FINGERPRINTING
│       "public info"            "open ports"              "OS + versions"
│           │                         │                          │
│           └─────────────────────────┴──────────────────────────┘
│                                     │
│                                     ▼
│                            💡 ATTACK PLAN ready! 🎯
│    ═══════════════════════════════════════════════════════════════════
```

## 4.1 👣 ① Footprinting — Public Info එකවල්!

```
   👣 FOOTPRINTING — "Public info gather කරනවා!"
   ═══════════════════════════════════════════════════════════════════

   😈 TARGET: 🏦 bank.lk
│
│    🔍 Step 1: 🌐 Domain lookup (WHOIS)
│    ┌────────────────────────────────────────────────────┐
│    │ Domain: bank.lk                                    │
│    │ Registrant: Bank of Ceylon PLC                    │
│    │ Registrar: <Registrar Info>                       │
│    │ Contact email: it-support@bank.lk   ← 😈 FIND!    │
│    │ DNS: ns1.bank.lk, ns2.bank.lk                    │
│    │ IP: 203.109.64.x  (public!)                       │
│    └────────────────────────────────────────────────────┘
│
│    🔍 Step 2: 📧 Email discovery (WHOIS → pattern guessing)
│    👨‍💻 → admin@, info@, support@, it@, ceo@, root@ ...
│         "😈 මේ email එකට phishing email යවන්නම්!" 🎣
│
│    🔍 Step 3: 🕸️ Public sources (Google, LinkedIn, social media!)
│    ├── LinkedIn: "IT Manager at Bank — 247 followers" 😈
│    ├── Facebook: org page reveals IT vendor! 
│    ├── Org chart: CEO names, department structure! 👤
│    └── GitHub/shodan/zoomeye: leaked configs! 😱
│
│    🟣 ඔබ ඉතින්! 😱
│    ═══════════════════════════════════════════════════════════════════
│    🐍 Python engineer! 💻
│    ├── GitHub profile → **repository names!** 😈
│    ├── Commits → tech stack visible!
│    └── 👨‍💻 LinkedIn → "Backend Developer at <Company>" 😈
│
│    💡 MITIGATION: 🛡️ minimize public info exposure!
│       🏢 ඔබේ ජාලයට attack එකක් ආවොත් ඔබට **ඕනෑවට වඩා
│          info** දෙන්න එපා! 🔒
│    ═══════════════════════════════════════════════════════════════════
> ```

## 4.2 🚪 ② Port Scanning — ඇති දොරු හොයනවා!

```
   🚪 PORT SCANNING — "ඇති doors හොයනවා!"
   ═══════════════════════════════════════════════════════════════════

   🖥️ TARGET SERVER: 203.109.64.5
│
│    🔍 Nmap scan: "nmap -sS -sV 203.109.64.5"
│
│    📊 RESULTS:
│    ┌────────┬──────────┬──────────────────────┐
│    │ PORT   │ STATE    │ SERVICE              │
│    ├────────┼──────────┼──────────────────────┤
│    │ 22/tcp │ open     │ 🐚 SSH (OpenSSH 7.4)  │ ← 😈 exploit!
│    │ 80/tcp │ open     │ 🌐 HTTP (Apache 2.4)  │ ← 😈 web attack!
│    │ 443/tcp│ open     │ 🔐 HTTPS (nginx 1.18) │
│    │ 3306/tcp│ open ⚠️│ 🗄️ MySQL 5.7 (!)       │ ← 😱 DB exposed!
│    │ 3389/tcp│ open ⚠️│ 🖥️ RDP (Windows)       │ ← 😱 REMOTE!
│    │ 21/tcp  │ open    │ 📁 FTP (vsftpd 3.0)   │
│    │ 23/tcp  │ closed  │ ❌ Telnet (good!)     │
│    │ 1-1024  │ filtered│ 🔒 (mostly closed)   │
│    └────────┴──────────┴──────────────────────┘
│
│    😈 "😈 මේ තුන services ට exploits තියෙනවා!
│        FTP 3.0.21 — known CVE! 🎯
│        OpenSSH 7.4 — old version, vulnerable! 🎯
│        MySQL 5.7 — old, default creds? 🎯"
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🟢 Port Scanning ක්‍රම 3ක් (ඔබට ඕන කියන්න ඕන!):**
> ```
>    🚪 PORT SCANNING TECHNIQUES
│
│    ① 📡 TCP Connect Scan (-sT)
>       ├── 🔗 Full TCP handshake (SYN→SYN-ACK→ACK)
>       ├── 👁️ VERY LOUD! (logged everywhere!)
│       └── 😱 EASY to detect & block
│
│    ② 🕵️ SYN Scan / Half-open Scan (-sS)
>       ├── 📤 Sends SYN, **never completes** handshake
│       ├── 🧠 "stealthy" — less detectable!
│       └── 🎯 Most popular (Nmap default for root)
│
│    ③ 🧟 UDP Scan (-sU)
│       ├── 📤 No UDP handshake (UDP = connectionless!)
│       ├── 🐌 SLOW! (send + wait for timeout)
│       └── 🎯 Finds open UDP services (53, 161, 500)
│    ═══════════════════════════════════════════════════════════════════
> ```

## 4.3 🔎 ③ Fingerprinting — OS + Software දනනවා!

```
   🔎 FINGERPRINTING — "මේ ඔක්කොම මොනවද කියලා දනනවා!"
   ═══════════════════════════════════════════════════════════════════

   🎯 Fingerprint කරන්න ක්‍රම 4ක්:
│
│    ① 🌐 HTTP Banner Grabbing
│    ┌────────────────────────────────────────────────────┐
│    │ HTTP/1.1 200 OK                                    │
│    │ Server: Apache/2.4.29 (Ubuntu)    ← 😈 Ubuntu!   │
│    │ X-Powered-By: PHP/7.2.24           ← 😈 PHP!     │
│    └────────────────────────────────────────────────────┘
│
│    ② 🔌 TCP/IP Stack Analysis
│    ├── TCP window size, TTL value → OS family!
│    ├── 📡 TTL=128 → Windows! | TTL=64 → Linux! 🐧
│    └── 🍏 TTL=255 → macOS/BSD!
│
│    ③ 🔍 Vulnerability Scanning (Nessus, OpenVAS)
│    ├── 📊 CVE IDs found! 😈
│    └── 🎯 "මේ version එකේ මේ vulnerability තියෙනවා!" 💀
│
│    ④ 🕵️ Malformed Packets (fingerprinting scripts)
│    ├── 🔧 Crafted packets යවලා stack එක probe කරනවා
│    └── 📊 Response differences → OS exact version!
│    ═══════════════════════════════════════════════════════════════════
> ```

## 4.4 📊 Recon Phases — Summary

| 🔍 Phase | 🟢 එක වාක්‍යයෙන් (Source) | 🛠️ Tools | 🎯 ඉලක්කය |
|---|---|---|---|
| 👣 **Footprinting** | "gather **public info** — domains, IPs, and **staff**" | 🌍 WHOIS, DNS lookup, Google, LinkedIn | 📋 **ඔබ කවුද!** map කරනවා |
| 🚪 **Port scanning** | "find **open ports** and **running services**" | 🛠️ **Nmap**, Nessus, masscan | 🚪 **ඇති doors** හොයනවා! |
| 🔎 **Fingerprinting** | "identify **OS** and **software versions**" | 🛠️ Nmap -sV, banner grab, Shodan | 🏷️ **ඔබ මොන OS?** exact! |

> 🔴 *"Goal: map the target THOROUGHLY before attacking!"*
> 🎓 **🟢 Recon = ඔබේ Lecture එකේ "traffic analysis, recon" — passive attack එකකට! 👁️**

> 🟢 **ඔබේ ජීවිතයේ recon examples:**
> - 🕵️ "මගේ Instagram profile බලන්න ඔබගේ posts මොනවද කියලා post එකක් post කරනවා" — footprinter! 😈
│
│    - 🗺️ Google Maps එකේ **ඔබේ ගෙදර** දන්නවා (location recon)! 🏠😱
│
│    - 🕵️ **Shodan** / **ZoomEye** — internet එකේ ඔබේ server එක සොයනවා!
│    💡 MITIGATION: 🛡️ **patch**, close ports, hide banners, minimize public info!
│
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🛡️ ඔබට recon එකට මුහුණලින් යන්න පුළුවන්? (Ethical hacking! 🎓):**
> ```
>    🛡️ ඔබ ඔබේ **ජාලය** scan කරන්න (ඔබට permission තියෙනවා නම්!):
│
│    🛠️ Windows:
│    nmap -sS -sV -p- 192.168.1.1
│
│    🛠️ Linux:
│    sudo nmap -sS -sV -O -p- 192.168.1.0/24
│
│    🎓 ඔබේ university labs එකේ "Network Security" course එකේ! 🎯
│    ⚠️ ETHICS: 🚫 **අනිත්තන්ගේ** networks scan කරන්නේ **නැත** — ඒක illegal! 📜
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 5: 🕵️ Sniffing / Eavesdropping

> ### 🔴 **"Packet sniffing: CAPTURING TRAFFIC ON THE WIRE (e.g., Wireshark)."**
> ### 🔴 **"Shared media: Wi-Fi and HUBS expose traffic to EVERYONE on them."**
> ### 🔵 **"Steals secrets: UNENCRYPTED passwords, cookies, and data."**
> ### 🔴 **"Defence: ENCRYPT EVERYTHING — HTTPS, VPN, SSH."**

```
   🕵️ SNIFFING / EAVESDROPPING — THE WIRETAP! 🎧
   ═══════════════════════════════════════════════════════════════════

   🕵️ "capturing TRAFFIC ON THE WIRE!"
│
│    👤 Nimal ──╮          ┌────────────────────┐
│               │  ═══════▶│ 🕵️ SNIFFER        │
│    👤 Kavisha─╢  wire    │ (Wireshark/tcpdump)│
│               │  ═══════▶│ captures EVERYTHING│
│    👤 Saman ──╯          └────────────────────┘
│                                  │
│                                  ▼
│                            💰 SECRETS EXTRACTED!
│    ═══════════════════════════════════════════════════════════════════
> ```

## 5.1 🔴 Shared Media — ඇයි ඔබට sniff කරන්න පුළුවන්?

```
   🔴 SHARED MEDIA — "traffic ඔක්කොමටම EXPOSED!"
   ═══════════════════════════════════════════════════════════════════

   ❌ OLD: 🏗️ HUB (Ethernet hub!) — ඔක්කොම එකටම! 😱
   ═══════════════════════════════════════════════════════════════════
   👤 A ──┬──▶ 🏗️ HUB ──┬──▶ 👤 B
          │               │
          └──▶ 🏗️ HUB ────┼──▶ 👤 C
                          │
                          └──▶ 👤 D  (pkt ඔක්කොමටම! 🕵️)
│
│    😱 "HUB එකකට කවුරුවත් traffic යනවා — ඔක්කොමටම ලැබේ!"
│    💡 "ඒ නිසා traffic sniffing EASY!" 🕵️
│
│
│   ⚠️ සම්පූර්ණ shared segment එකක traffic එකක් ගත්තම!
│      ඒක **promiscuous mode** ට අරන් — ඔක්කොමටම copy! 📡🕵️
│
│
│   ✅ TODAY: 🌐 Wi-Fi (shared medium! — everyone on same AP)
   ═══════════════════════════════════════════════════════════════════
   👤 A ──┐
          │ 📡  📶 AP (Access Point)     🕵️ ඔක්කොමටම broadcast!
   👤 C ──┤         │
          │         └──▶ 👤 E
   👤 D ──┘              😈 (sniffs all Wi-Fi traffic!)
│
│    😱 ඔබ Wi-Fi එකට connect — ඒක **shared medium** එකක්!
│    🕵️ 😈 ඒකට connect කරපු **ඕනෑක් කෙනෙක්ට** traffic ඔබක්!
│    💡 ඒ නිසා "WEP/WPA" weak නම්, sniff/crack **easily!**
│
│
│   ✅ SOLUTION: SWITCHED network (per-port!)
   ═══════════════════════════════════════════════════════════════════
   👤 A ──┬──▶ 🔀 SWITCH ──┬──▶ 👤 B
          │      (learns MACs)│
          └──▶ 👤 C          └──▶ 👤 D
│
│    🟢 "Switch එක MAC table ඇතුළට unicast කරනවා!" 🔀
│       🛡️ ඒත් switch එකටම MITM කළොත් — ARP spoofing! (Part 6)
│    ═══════════════════════════════════════════════════════════════════
> ```

## 5.2 💰 Sniffing මගින් Steal වෙන දේ

```
   💰 WHAT SNIFFERS STEAL — CLEARTEXT DATA!
   ═══════════════════════════════════════════════════════════════════
│
│   ❌ UNENCRYPTED (sniffable! 😈)          ✅ ENCRYPTED (safe! 🛡️)
│   ──────────────────────────────         ──────────────────────
│   📧 SMTP email  ─────────────────▶      🔐 HTTPS (TLS 1.3)
│   🔑 FTP passwords ────────────▶         🔐 SFTP
│   🌐 HTTP web      ────────────▶         🔐 SSH
│   📧 POP3/IMAP    ────────────▶         🔐 IMAPS/POP3S
│   🗄️ Telnet       ────────────▶         🔐 SSH
│   🎫 SNMP v1/v2   ────────────▶         🔐 SNMPv3
│   🌍 DNS (plain)  ────────────▶         🔐 DoH/DoT
│   💳 HTTP credit card ────────▶         🔐 HTTPS + tokenization
│   🍪 Cookies      ────────────▶         🔐 Secure+HttpOnly+SameSite
│
│   🎓 RULE: "If it's not encrypted, assume it's public!" 📡
│   ═══════════════════════════════════════════════════════════════════
> ```

## 5.3 🔴 Defence — Encrypt Everything!

```
   🛡️ DEFENCE: ENCRYPT EVERYTHING!
   ═══════════════════════════════════════════════════════════════════
│
│   🌐 ┌────────┐         ┌────────┐         ┌────────┐
│   👤 Nimal │  🔐      │ 🕵️     │         │  🏦    │
│   │ ──────▶│ ═══════▶│ SNIFFER │         │ Server │
│   └────────┘ ENCRYPT  │ ──────▶│ ──────▶ └────────┘
│                🔐     │  💀     │  🔐      clear
│                      └────────┘
│                      😈 "මට සියල්ල
│                         ciphertext පමණයි!
│                         USELESS!" 🛡️
│
│   🎓 "Sniffer එක **capture** කරන්න පුළුවන් — ඒත් **read**
│      කරන්න බැරියි! Encryption = **cryptographically useless!** 🔐"
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🟢 EXACT WORDING (Source):**
> 🔴 *"**Packet sniffing**: capturing traffic on the wire (e.g., **Wireshark**)."*
> 🔴 *"**Shared media**: **Wi-Fi and hubs** expose traffic to **everyone** on them."*
> 🔵 *"**Steals secrets**: **unencrypted** passwords, cookies, and data."*
> 🔴 *"**Defence**: **encrypt everything** — **HTTPS, VPN, SSH**."*

> 🟣 **🟢 TOOLS & REAL CASES:**
> | 🛠️ Tool | 🎯 Use | 🔍 Detail |
> |---|---|---|
> | 🧪 **Wireshark** | 📊 capture + analyze traffic | 🟢 GUI, deep analysis! |
> | 🐧 **tcpdump** | 📦 raw packet capture | 🟢 Linux CLI! |
> | 🔍 **dsniff** | 😈 steal FTP/HTTP passwords | 🔴 ARP spoofing + sniff! |
│
│    ═══════════════════════════════════════════════════════════════════
│    📰 **REAL INCIDENT — UK Government (2013)! 🇬🇧😱**
│    ═══════════════════════════════════════════════════════════════════
│    🕵️ GCHQ (UK signals intel) — ᛒ**Snowden leaks** ᛒ!
│    🚨 ඔවුන් packet sniffing programs **operated for decades!**
│    🌍 **"Oversight"** program — massive VPN/traffic capture!
│    💀 **Privacy scandal** — global! 😱
│
│    📡 "This is a reminder — plaintext traffic = public!"
│    ═══════════════════════════════════════════════════════════════════
│
│    🟣 **🛡️ DEFENCE TIPS:**
>    - 🌐 **HTTPS everywhere** (HSTS!) — no mixed content! 🔒
│    - 📶 **Public WiFi = DANGER** — 🛡️ VPN දාන්න! (Week 9!) 🆘
│    - 🔐 **Never ignore the padlock!** 🔒 "Not secure" = 🚨 DANGER!
│    - 📱 **Private/Incognito** — hmm, helps in browser history only!
│    - 🛡️ **WPA3/WPA2** on your own Wi-Fi! (Part 9 wireless attacks!)
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 6: 🎭 Spoofing — Identity බොරු කරනවා!

> ### 🔴 **"IP spoofing: FORGING the SOURCE ADDRESS of packets."**
> ### 🔴 **"ARP spoofing: linking the attacker's MAC to ANOTHER HOST'S IP."**
> ### 🔴 **"DNS spoofing: RETURNING FAKE ADDRESSES for domain names."**
> ### 🔵 **"Email spoofing: FAKING the SENDER to enable PHISHING."**

```
   🎭 SPOOFING — "I'm NOT me! I'm someone else!" 😈
   ═══════════════════════════════════════════════════════════════════

   😈 Identity එකක් **FAKE** කරලා, ඔබේ trust exploit කරනවා!
│
│    4 TYPES:
│    ├── 📍 IP spoofing     — packet source fake!
│    ├── 🔗 ARP spoofing   — MAC ↔ IP mapping fake!
│    ├── 🌐 DNS spoofing    — domain → wrong IP!
│    └── 📧 Email spoofing  — sender fake!
│    ═══════════════════════════════════════════════════════════════════
```

## 6.1 📍 ① IP Spoofing

```
   📍 IP SPOOFING — "මගේ IP බොරුයි!"
   ═══════════════════════════════════════════════════════════════════

   😈 Attacker: "මම 10.0.0.5 (internal!) කියලා pretend කරනවා!"
│
│    📦 Packet: src IP = **10.0.0.5** (fake!), dst = 🏦 server
│         │
│         ▼
│    🏦 Server: "src 10.0.0.5 නේ? 😱 ඒක internal trusted!
│               ✅ TRUSTED! Access GRANTED!" 😱
│
│    ═══════════════════════════════════════════════════════════════════
│
│   🛡️ DEFENCE:
│   ├── 📍 **Ingress filtering** — ඔබ ISP/router ටින් IP spoof block!
│   ├── 📍 **Egress filtering** — ඔබගේ network එකෙන් fake IP එපා!
│   └── 🧠 **Stateful firewall** (W5!) — state table check!
│
│   🎓 "IP spoofing ට විසඳුම = **address authentication**!"
│      නමුත් 🛡️ **egress filtering** + **ingress** (best practice)!
│   ═══════════════════════════════════════════════════════════════════
> ```

## 6.2 🔗 ② ARP Spoofing / Poisoning

> ### 🔴 **"ARP spoofing: linking the attacker's MAC to ANOTHER HOST'S IP."**
> ### 🔴 **"The attacker FORGES ARP REPLIES so the VICTIM'S TRAFFIC FLOWS THROUGH THEM."**
> ### 🔴 **"The attacker MAPS ITS MAC to the GATEWAY'S IP — a STEPPING STONE to a MAN-IN-THE-MIDDLE."**

```
   🔗 ARP POISONING — THE STEPPING STONE TO MitM! 🪨
   ═══════════════════════════════════════════════════════════════════

   📖 ARP කියන්නේ මොකක්ද? (Address Resolution Protocol)
│
│    🖥️ "මේ IP එකට මොන MAC address ද?"
│    🗺️ ARP = 📞 "IP → MAC address" phonebook!
│
│    📋 Normal ARP cache:
│    ┌────────────────┬──────────────────┐
│    │ IP             │ MAC              │
│    ├────────────────┼──────────────────┤
│    │ 10.0.0.1 (GW)  │ AA:BB:CC:DD:EE:01│
│    │ 10.0.0.2       │ AA:BB:CC:DD:EE:02│
│    └────────────────┴──────────────────┘
│
│
│   ✅ NORMAL TRAFFIC (no attack):
│   ═══════════════════════════════════════════════════════════════════
│      👤 Victim (10.0.0.2)                🌍 Gateway (10.0.0.1)
│      MAC: ...:02                         MAC: ...:01
│           │                                     │
│           └───────── direct ───────────────────┘
│                     🌐
│
│
│   😈 AFTER ARP POISONING:
│   ═══════════════════════════════════════════════════════════════════

│      👤 Victim (10.0.0.2)      😈 ATTACKER          🌍 Gateway (10.0.0.1)
│      "10.0.0.1 is ...:01"     MAC: ...:99          MAC: ...:01
│           │                  "I am ...:01"!          │
│           │                        │                 │
│           └─────── traffic ───────▶│◀──── traffic ───┘
│                       👀            │          (!!)
│                            "I'm the gateway!"
│
│    😱 Victim's ARP cache POISONED! 💀
│    🕵️ "ඉතින් ඔබගේ traffic එකට attacker ගෙන! MitM-ready!" 🎯
│
│    ═══════════════════════════════════════════════════════════════════
│
│   📖 HOW THE POISONING WORKS:
│   ═══════════════════════════════════════════════════════════════════
│    😈 Attacker:
│    ① Sends FAKE ARP REPLY to VICTIM:
│       "10.0.0.1 (gateway) is at AA:BB:CC:DD:EE:**99**" (attacker MAC!)
│    ② Sends FAKE ARP REPLY to GATEWAY:
│       "10.0.0.2 (victim) is at AA:BB:CC:DD:EE:**99**" (attacker MAC!)
│    ③ 🔁 REPEATS (keep cache poisoned!)
│
│    😱 Now BOTH sides send traffic THROUGH ATTACKER!
│    🕵️ Attacker: 📖 Read + ✏️ Modify + 📥 Capture!
│    💀 This = **MAN-IN-THE-MIDDLE** (next part!)
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🛡️ **DEFENCE — ඔබේ Lecture එකේ exact phrase!**
> ```
>    🛡️ "Spoofing / ARP poisoning → **Authentication; dynamic ARP inspection**"
│
│    🔐 DAI (Dynamic ARP Inspection) — switch එකම guard! 🔀
│    ├── 🔀 Switch tracks which MAC sent which IP!
│    ├── 🚫 If MAC 99 claims to be gateway (MAC 01) — BLOCK! 🛑
│    └── 🛡️ "that MAC sent that IP's ARP reply" — legitimate check!
│
│    🔐 Port security — එක switch port එකට MAC limit!
│    ├── 👤 One port = one authorized MAC!
│    └── 🚫 Unauthorized MAC on port = shutdown! 🛑
│
│    🔐 Static ARP entries — critical hosts (GW) pin!
│    └── 🔒 gateway MAC change නොකර fix! 🛡️
│
│    🔐 VLANs — segmentation! (network controls!)
│    ├── 🏗️ Separate networks = separate broadcast domains
│    └── 🛡️ Limits blast radius!
│
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"The attacker **forges ARP replies** so the victim's traffic **flows through them**."*
> 🔴 *"The attacker **maps its MAC to the gateway's IP** — a **stepping stone** to a **man-in-the-middle**."*

> 🎓 **🟢 "Poisoning" කියන නම ඇයි?**
> ```
>    🍄 Poison = "වභක්තින ද!" (poison!)
│
│    🔗 ARP cache එක **poison** කරනවා — corrupt කරනවා!
│    📋 "legitimate MAC map" එක "malicious MAC map" එකකින් replace කරනවා!
│    💡 ඒ නිසා "ARP cache poisoning" / "ARP poisoning"! 🍄
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 7: 🕵️ Man-in-the-Middle (MitM)

> ### 🔴 **"The attacker SECRETLY RELAYS traffic between TWO PARTIES, READING or ALTERING it."**
> ### 🔵 **"Client THINKS it's SAFE."**
> ### 🔴 **"Defence: END-TO-END ENCRYPTION (TLS) and VERIFIED CERTIFICATES make interception USELESS."**

```
   🕵️ MAN-IN-THE-MIDDLE (MitM) — THE INVISIBLE RELAY! 🎭
   ═══════════════════════════════════════════════════════════════════

   ✅ NORMAL (legitimate):
   ═══════════════════════════════════════════════════════════════════

      👤 Client                    🖥️ Server
         │  "මට ඔයා ආරක්ෂිතයි         │
         │   කියලා විශ්වාසය!"      │
         │ ────────────────────▶ │
         │ ◀──────────────────── │
         │  "මම secure!" 🔒        │
      😊 Client FEELS SAFE!        😌 Server OK!
│
│
   😈 WITH MitM ATTACKER:
   ═══════════════════════════════════════════════════════════════════

      👤 Client         😈 Attacker              🖥️ Server
         │                  │                        │
         │ "ඔයාට මම        │ 🤫 (secrets!)          │
         │  කියනවා!"        │ ◀──── "Login: Nimal   │
         │ ───────────────▶│──────  Pwd: 1234" ──▶│
         │                  │                        │
         │ "Server safe!"   │ ✏️ ALTER DATA!         │
         │ ◀───────────────│◀──────────────────────││
      😱 Client thinks     🕵️ READ + MODIFY!        │
         server is real!                                 │
│
│    😱 Client has NO IDEA — attacker in the middle!
│    ═══════════════════════════════════════════════════════════════════
> ```

## 7.1 🔴 "Client thinks it's SAFE" — ඔබේ Lecture එකේ exact point!

> ### 🔵 **"Client thinks it's safe" — මේක MITM එකේ DANGER!**
> ```
>    🕵️ MitM එකේ සුරක්තත්තෙක දේ:
│
│    ① 👤 Client → "මම ආරක්ෂිතයි!" කියලා විශ්වාසය! 🤡
│       😊 ඒක browser එකේ padlock 🔒 බලලා තීරණයයි!
│
│    ② 😈 Attacker එක "අතින්ගෙන" යනවා — ඔබට **කියන්න බැරියි!**
│       🕵️ Client ට attacker එක ගැන **කියන්න දෙයක් නැත!**
│
│    ③ 😱 ඒ නිසා user (client) ඒ attack එක දැනුණු නැත කරලා
│       passwords/credit card numbers attacker ට දෙනවා! 💀
│    ═══════════════════════════════════════════════════════════════════
> ```

## 7.2 🔍 MitM Attack Varieties (ඔබට ඕන!)

| 🕵️ Type | 🔑 එක වාක්‍යයෙන් | 🛠️ කොහොමද? | 🎯 ඉලක්කය |
|---|---|---|---|
| 🔗 **ARP poisoning** | attacker MAC→GW IP map! | 🔗 Part 6 (W5 එකේ learning!) | 🖥️ LAN traffic! |
| 🌍 **DNS spoofing** | fake IP for domain! | 🌐 Part 8 බලන්න! | 🌐 websites! |
| 📧 **Email hijack** | relay SMTP traffic! | 📧 fake server! | 📧 email content! |
| 🛡️ **SSL stripping** | HTTPS→HTTP downgrade! | 😈 padlock ගලනවා! | 💳 credentials! |
| 📶 **Evil twin** | fake WiFi AP! | 📶 Part 9 wireless! | 📱 all WiFi traffic! |
| 🔧 **Compromised router** | attacker owns router! | 🔧 supply chain! | 🏠 home network! |

> 🟣 **🔍 SSL Stripping (Downgrade Attack) — ඔබට ඕන ඕනම! 😱**
> ```
>    👤 Client wants: https://bank.lk (HTTPS!)
│
│    😈 Attacker (MitM) intercepts + downgrades:
│         │
│         ├── 📥 Client → Attacker: "https://bank.lk" 🔒
│         ├── 😈 Attacker → Client: "http://bank.lk" (plain!)
│         │         💡 "Attacker's proxy accepts the connection!"
│         ├── 📥 Client → Attacker: "http://bank.lk"
│         ├── 😈 Attacker → Server: "https://bank.lk" (real!)
│         └── 😈 "Attacker can now READ all traffic in the middle!" 💀
│
│    🛡️ DEFENCE: **HSTS** (HTTP Strict Transport Security)!
│    🔒 Browser only allows HTTPS — auto-upgrades! No downgrade! ✅
│    ═══════════════════════════════════════════════════════════════════
> ```

## 7.3 🛡️ Defence — End-to-End Encryption + Certificates

> ### 🔴 **"Defence: END-TO-END ENCRYPTION (TLS) and VERIFIED CERTIFICATES make interception USELESS."**

```
   🛡️ DEFENCE: END-TO-END ENCRYPTION + VERIFIED CERTS
   ═══════════════════════════════════════════════════════════════════

   😈 MITM ATTACK + TLS:
   ═══════════════════════════════════════════════════════════════════

      👤 Client         😈 ATTACKER                     🖥️ Server
         │                  │                              │
         │ 🔐 Client←→Server key exchange (TLS handshake)   │
         │ ◀───────────────│──────────────────────────────▶ │
         │         CERT ✓   │           CERT ✓              │
         │                  │                              │
         │ ⚠️ PROBLEM! Attacker presents own CERT!         │
         │ 😱 Client: "CERTIFICATE ERROR!" ⚠️❌              │
         │     "ඔබ trust store එකේ bank.lk නෙමෙයි! ඔබගේ   │
         │      cert එක verify කරන්න බැහැ!" 🚫          │
         │                  │                              │
         │                  │  🛡️ MITM FAILED!            │
         │                  │  "ඔබ ගේ connection             │
         │                  │   MITM කරන්න බැහැ!"         │
         │                  │  "Ciphertext attack          │
         │                  │   = USELESS!" 🔐             │
      💚 Client SAFE!                                     │
   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🛡️ MITM එකට vs Defence (ඔබේ lecture!):**
> ```
│
│    🛡️ ① END-TO-END ENCRYPTION (TLS) — 🔐
│    │  ┌────────────────────────────────────────────────────┐
│    │  │ Client ←──TLS──→ Server                          │
│    │  │         (attacker is outside the tunnel!)         │
│    │  │ "Attacker only sees ciphertext! 🔒"              │
│    │  └────────────────────────────────────────────────────┘
│    │  💡 "TLS = key EXCHANGE between client+server ONLY!"
│    │     Attacker ට key නැතින් decrypt කරන්න බැහැ! 🔐
│    │
│    │  🛡️ ② VERIFIED CERTIFICATES — 📜 (from Week 3!)
│    │  ┌────────────────────────────────────────────────────┐
│    │  │ 📜 Certificate = proof of identity!               │
│    │  │ 🔗 Signed by CA (Certificate Authority)          │
│    │  │ ✅ Browser validates cert!                        │
│    │  │ 🚫 Fake cert (from MitM) = REJECTED!            │
│    │  └────────────────────────────────────────────────────┘
│    │  💡 "Certificate නැති/untrusted නම් = attack ඇඟවීම!"
│    │
│    │  🛡️ ③ PROTOCOL SECURITY (bonus, 📋 from lecture!)
│    │  ├── 🔒 HSTS — force HTTPS always!
│    │  ├── 📜 Certificate pinning — specific key expected!
│    │  ├── 🔐 DNSSEC — verified DNS responses (Part 8!)
│    │  └── 🔑 Certificate Transparency — rogue certs! (CT)
│    │
│    │  🛡️ ④ SUPERVISED vs UNTRUSTED NETWORKS (📋!)
│    │  ├── 🖥️ Corporate LAN = trusted (cert pinning, monitoring)
│    │  └── 📱 Home/Public WiFi = untrusted (extra vigilance)
│    │  💡 "In untrusted network = assume EVERYONE is an attacker!"
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🔴 *"**Read: sensitive** without end-to-end encryption (e.g., HTTP on public Wi-Fi)."*
> 🟢 *"**Encrypted (HTTPS):** intercepted traffic is just ciphertext — **useless** to MitM attacker."*

---

# Part 8: 💥 Denial of Service (DoS) & DDoS

> ### 🔴 **"DoS: FLOOD a target so it CANNOT SERVE legitimate users."**
> ### 🔴 **"DDoS: THOUSANDS of BOTS attack AT ONCE — HARD TO BLOCK."**
> ### 🔴 **"Amplification: SMALL requests trigger HUGE replies (DNS, NTP)."**
> ### 🔵 **"Impact: DOWNTIME, LOST REVENUE, and COVER for other attacks."**

```
   💥 DoS / DDoS — THE AVAILABILITY KILLER! 🧟
   ═══════════════════════════════════════════════════════════════════

   🔴 "FLOOD a target so it CANNOT SERVE legitimate users!"
│
│    ✅ NORMAL: 🖥️ Server serves 👤 👤 👤 👤 👤 👤 👤 👤 👤 👤 👤 👤 👤 👤 👤
│    😈 FLOOD:  🖥️ Server 💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀💀
│                              ↑ Server OVERWHELMED!
│    😱 Legitimate users: "🕐 Loading... Loading... ERROR! ⏳"
│                            "Service UNAVAILABLE!" 💥
│    ═══════════════════════════════════════════════════════════════════
```

## 8.1 💥 DoS vs DDoS

| 🔍 Criteria | 💥 **DoS** | 💥💥 **DDoS** |
|---|---|---|
| **එක වාක්‍යයෙන්** | "**FLOOD** a target" | "**THOUSANDS of BOTS** AT ONCE" |
| **Sources** | ① **One** attacker/system | 🧟 **Thousands!** distributed (botnet!) |
| **Blockable?** | ✅ **EASY!** (block 1 IP!) | ❌ **HARD!** (bots from everywhere!) |
| **Power** | 💪 limited | 💪💪💪 **HUGE!** |
| **Traffic pattern** | From 1 IP (obvious!) | From 1000s of IPs (disguised!) |
| **Defense** | 🚫 IP block, rate limit | 🛡️ requires **scrubbing/CDN/Anycast** |

> ### 🔴 **ඇයි DDoS block කරන්න අමාරුද?**
> ```
>    💥 DoS:  😈 203.0.113.5 ────💥───▶ 🖥️ Server
│
│             ✅ SOLUTION: "🚫 203.0.113.5 block!"
│                🛑 DONE! 1 minute! ✅
│
│
│    💥💥 DDoS: 😈 1 ─┐  😈 2 ─┐  😈 3 ─┐  🧟 N ─┐
│                   │          │          │         │
│                   ▼          ▼          ▼         ▼
│                 💥💥💥💥💥💥💥💥💥💥💥💥💥💥💥💥💥💥──▶ 🖥️ Server
│
│                ❌ "203.0.113.5 block කරන්නද? ... ඔක්කොමම block!"?
│                   😱 LEGITIMATE USERS affected! 💀
│                ❌ "ඔක්කොම real bots!" (botnet එකක්!)
│                🛡️ ඒ නිසා **MANY** countermeasures ඕන!
│    ═══════════════════════════════════════════════════════════════════
> ```

## 8.2 🎯 DDoS in Action — ඔබේ Lecture එකේ diagram!

```
   💥 DDoS IN ACTION
   ═══════════════════════════════════════════════════════════════════

   😈 ATTACKER
        │ 📡 commands!
        ▼
   ┌──────────────────────┐
   │ 🤖 BOTNET            │
   │ "thousands of BOTS"  │
   └──────────┬───────────┘
              │ 📡 thousands of requests!
   ┌──────────┼──────────┬──────────┬──────────┐
   ▼          ▼          ▼          ▼          ▼
  🧟1        🧟2        🧟3        🧟4        🧟N
   │          │          │          │          │
   └──────────┴──────────┴──────────┴──────────┘
              │
              ▼
        ┌───────────┐
        │ 🎯 TARGET │  "overwhelmed!" 💥
        │  💀 100%  │  "CANNOT serve!"
        │  DOWN!    │
        └───────────┘
   ═══════════════════════════════════════════════════════════════════
   🛡️ "Defences: **rate limiting**, **upstream filtering**,
       and **cloud scrubbing / CDNs**!"
   ═══════════════════════════════════════════════════════════════════
```

> 🎓 **🛡️ DDoS Defences — ඔබේ Lecture එකේ 3ක් (Part 13 එකේ විස්තර!):**
> ```
│
│    🛡️ ① RATE LIMITING
│    │  ├── 📊 "per second requests limit"!
│    │  ├── 🚫 "user එකට 1 min ට 100 requests පමණයි!"
│    │  └── 💡 Over-limit traffic = DROP! ✅
│
│    🛡️ ② UPSTREAM FILTERING
│    │  ├── 🌐 ISP/firewall level filtering!
│    │  ├── 🛡️ Ingress/egress filters (spoofed IPs block!)
│    │  └── 💡 Botnet IPs known = upstream block! ✅
│
│    🛡️ ③ CLOUD SCRUBBING / CDNs
│    │  ├── ☁️ CloudFlare, Akamai, CloudFront!
│    │  ├── 🧹 "Scrubbing" = clean traffic pass, bad traffic drop!
│    │  ├── 🌍 **Anycast** = spread load across globe!
│    │  └── 💡 "Target behind CDN = attack spread across nodes!" ✅
│
│    🛡️ ④ BONUS (from mitigation section!)
│    │  ├── 🏗️ Segmentation (contain impact!)
│    │  ├── 📊 Anomaly detection (identify attack traffic!)
│    │  └── 🔄 Failover/DR site (secondary target!)
│    ═══════════════════════════════════════════════════════════════════
> ```

## 8.3 🔍 Amplification Attacks

> ### 🔴 **"Amplification: SMALL requests trigger HUGE replies (DNS, NTP)."**

```
   🔍 AMPLIFICATION — "small in, HUGE out!" 📢
   ═══════════════════════════════════════════════════════════════════

   😈 Amplification attack එකේ flow:
│
│    ① 😈 Attacker: tiny request → open resolver!
│       📡 60 bytes request ──▶ 📡
│                            🌐 Open DNS Resolver
│                              (recursion enabled!)
│
│    ② 🌐 Resolver: HUGE reply → VICTIM (spoofed src!)
│       📡 4000 bytes reply ──▶ 😱🖥️ VICTIM!
│
│    💥 AMPLIFICATION RATIO: 60 → 4000 = **67x!!!** 😱😱😱
│
│    🧟 Botnet of 1000 servers x 67x = **67,000x** traffic!!! 💀
│
│    ═══════════════════════════════════════════════════════════════════
│
│    🛡️ 2 MAIN AMPLIFICATION ATTACKS:
│    ═══════════════════════════════════════════════════════════════════
│
│    ① 🌐 DNS Amplification (most common!)
│    │  ├── 📡 "ANY" record queries!
│    │  ├── 📦 tiny request (60B) → huge response (4KB+)
│    │  └── 🛡️ Fix: 🛑 block open resolvers! close recursion!
│    │
│    ② 🕐 NTP Amplification (monlist!)
│    │  ├── 📡 "monlist" query!
│    │  ├── 📦 tiny request (60B) → HUGE response (up to 65535B!)
│    │  └── 🛡️ Fix: 🛑 NTP monlist disable! (mode 6/7 remove)
│
│    ③ 📧 SMTP Amplification (mail bounce!)
│    │  ├── 📧 spam → spam trap → back to spoofed victim!
│    │  └── 🛡️ Fix: open relays block!
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🔵 **"Impact: DOWNTIME, LOST REVENUE, and COVER for other attacks."**
> ```
│
│    💥 DDoS IMPACT — 3ක් (Source!)
│
│    ① ⏰ DOWNTIME
│    │  └── 🖥️ Server offline! 🕐 Hours/days!
│
│    ② 💸 LOST REVENUE
│    │  └── 🛒 E-commerce down = sales lost! 💳
│    │  └── 🏦 Bank down = transactions fail! 🧾
│    │  └── ☁️ SaaS down = customers churn! 📉
│
│    ③ 🎭 COVER FOR OTHER ATTACKS
│       └── 😈 "IT team busy with DDoS → real attack slips through!"
│       └── 😈 "Chaos + distraction = perfect time for exfiltration!"
│       └── 💀 "While everyone watches the fire, thief enters back door!"
│
│    💡 "ඒ 3ම **availability** attack එකක impact! 🔴"
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"**DoS**: flood a target so it cannot serve legitimate users."*
> 🔴 *"**DDoS**: thousands of bots attack at once — **hard to block**."*
> 🔴 *"**Amplification**: small requests trigger huge replies (**DNS, NTP**)."*
> 🔵 *"**Impact**: **downtime, lost revenue**, and **cover for other attacks**."*

> 🟣 **📰 Real DDoS attacks (ඔබට ඉතාමත් වැදගත්!):**
> | 💥 Attack | 📅 | 💀 Impact |
> |---|---|---|
> | 💥 **Dyn (2016)** | 🌍 DNS provider | 📱 **Twitter, Netflix, GitHub DOWN!** 😱 |
> | 💥 **Cloudflare (2023)** | 🛡️ provider itself! | 😱 "Cloudflare itself attacked!" |
> | 💥 **Sri Lanka banks (2017)** | 🇱🇰 | 🏦 "Central Bank + 7 private banks offline!" |
> | 💥 **Estonia (2007)** | 🇪🇪 | 🏛️ "Government online services DOWN!" |
> | 💥 **Mirai (2016)** | 📶 IoT botnet | 📷 "Cameras, routers as bots!" |
│
│    🟢 **Exam tip:** ඔබ ට "**DoS** vs **DDoS**" අහලා **differences** 3ක්
│       (source count, blockability, power) ලියන්න! 🎯
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 9: 🌐 DNS & Session Attacks

> ### 🔴 **"DNS cache poisoning: INJECT FALSE RECORDS so users reach FAKE SITES."**
> ### 🔴 **"Session hijacking: STEAL a SESSION TOKEN to IMPERSONATE a user."**
> ### 🔵 **"Replay attack: CAPTURE valid messages and RESEND them."**
> ### 🔴 **"Defences: DNSSEC, ENCRYPTED SESSIONS, tokens with EXPIRY and NONCES."**

```
   🌐 DNS & SESSION ATTACKS
   ═══════════════════════════════════════════════════════════════════

   🌐 DNS cache poisoning        🔑 Session hijacking
   (users → fake sites!)         (steal session token!)
   ═══════════════════════════════ ═══════════════════════════════════
              │                              │
              └────────────┬─────────────────┘
                           │
                    ⏰ REPLAY ATTACK
                 (resend valid messages!)
   ═══════════════════════════════════════════════════════════════════
```

## 9.1 🌐 DNS Cache Poisoning

> ### 🔴 **"DNS cache poisoning: INJECT FALSE RECORDS so users reach FAKE SITES."**

```
   🌐 DNS CACHE POISONING — "DNS බොරු කරලා ඔබ නව fake site එකට! "
   ═══════════════════════════════════════════════════════════════════

   📖 DNS කියන්නේ මොකක්ද?
│
│    🗺️ DNS = Internet එකේ "📞 Phonebook"!
│       "bank.lk කියන domain එකේ IP address මොකක්ද?"
│
│    ✅ NORMAL DNS RESOLUTION:
│    ═══════════════════════════════════════════════════════════════════
│       👤 Nimal types "bank.lk"
│              │
│              ▼
│         📡 DNS Server: "bank.lk = 203.109.64.5" ✓ (legit!)
│              │
│              ▼
│         🌐 Nimal → **203.109.64.5** (REAL bank site!) 🏦
│
│
│    😈 DNS CACHE POISONING:
│    ═══════════════════════════════════════════════════════════════════
│       😈 Attacker: injects FAKE record into DNS cache!
│         "🚫 bank.lk = **6.6.6.6** (ATTACKER server!)" 🍄
│
│       👤 Nimal types "bank.lk"
│              │
│              ▼
│         📡 DNS Server: "bank.lk = **6.6.6.6**" 😱 (POISONED!)
│              │
│              ▼
│         🌐 Nimal → **6.6.6.6** (FAKE bank site!) 😈
│              │
│              ▼
│         😱 Nimal: "🏦 Real bank look-alike site!"
│              💀 Nimal types username+password!
│              💀 **Credentials STEAL!** 😈
│
│    ═══════════════════════════════════════════════════════════════════
│    💡 CACHE POISONING = **once poisoned, MANY victims**!
│       (Cache එකේ record එක poison කරපු පසු ඔක්කොමගේ!
│        ඒ නිසා "cache" poisoning! 🍄)
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🛡️ **DEFENCE (from lecture "DNS attacks"!):**
> ```
│
│    🛡️ ① DNSSEC (DNS Security Extensions)
│    │  📜 DNS responses **cryptographically SIGNED!**
│    │  ├── ✅ If record tampered → SIGNATURE INVALID → reject! 🛑
│    │  ├── 🔐 Trust chain: root → TLD → authoritative
│    │  └── 💡 "Spoofed answer = DNSSEC validation FAIL!" ✅
│
│    🛡️ ② TRUSTED RESOLVERS ONLY
│    │  🖥️ Client → ONLY trusted recursive resolver (e.g. ISP, 1.1.1.1)!
│    │  🚫 "Do NOT query random DNS servers directly!"
│    │  └── 💡 "Known-good resolver = no direct spoof!" ✅
│
│    🛡️ ③ DoH / DoT (DNS over HTTPS / TLS)
│    │  🔐 DNS queries ENCRYPTED! (Part 5 principle!)
│    │  └── 💡 "No interception possible on the DNS path!" ✅
│
│    🛡️ ④ SHORT TTLs
│    │  ⏰ "Short cache time → poison expires quickly!"
│    └── 💡 "TTL 300 not 86400 → faster recovery!" ✅
│
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🟣 Real-world DNS attacks:**
> - 🇨🇳 **China Great Firewall (DNS poisoning)** — blocks Google/Facebook via DNS! 🚫
> - 😈 **DNS hijacking on routers** — many home routers vulnerable! 🏠
> - 🦠 **Malware DNS** — C2 domains hard-coded! (Week 6 botnet!)

## 9.2 🔑 Session Hijacking

> ### 🔴 **"Session hijacking: STEAL a SESSION TOKEN to IMPERSONATE a user."**

```
   🔑 SESSION HIJACKING — "Token එක ගත්තම ඔබේ ඇති!"
   ═══════════════════════════════════════════════════════════════════

   ✅ NORMAL SESSION:
   ═══════════════════════════════════════════════════════════════════
│
│    👤 Nimal: 🔑 login (username + password!)
│         │
│         ▼
│    🖥️ Server: validates! ✅ Creates SESSION!
│         │ Session token: "SESSION_abc123XYZ" (unique!)
│         ▼
│    📱 Nimal's browser: cookie 🍪 = "SESSION_abc123XYZ"
│         │ (each request එකටම එයම cookie එක යවනවා!)
│         ▼
│    🖥️ Server: "cookie valid? ✅ → Nimal (logged in!)"
│
│
│   😈 SESSION HIJACKING:
│    ═══════════════════════════════════════════════════════════════════
│    🕵️ Attacker SNATCHES the token!
│    ├── 🍪 Via sniffing (HTTP!) — Part 5!
│    ├── 🖥️ Via XSS — steal cookie JS!
│    ├── 💻 Via session fixation
│    └── 🔑 Via other means
│
│    🕵️ Attacker: 🍪 cookie = "SESSION_abc123XYZ"
│         │
│         ▼
│    🖥️ Server: "cookie valid? ✅ → NIMAL! 😱"
│    ═══════════════════════════════════════════════════════════════════
│
│    😱 "Attacker = Nimal now! No password needed!"
│    💀 Fully IMPERSONATED! Can transfer money! 📤
│
│    ═══════════════════════════════════════════════════════════════════
│    💡 Difference from cookie theft:
│    🍪 Cookie theft → need server to KEEP old session alive
│    🔑 Session hijack → can REPLACE user's session directly!
│    ═══════════════════════════════════════════════════════════════════
```

> 🛡️ **DEFENCE (from lecture "tokens with EXPIRY and NONCES"!):**
> ```
│
│    🛡️ ① TOKEN EXPIRY ⏰
│    │  🕐 "Session 15 min නවත්වන්න!" — long-lived tokens dangerous!
│    │  └── 💡 "Short session = less time to hijack!" ✅
│
│    🛡️ ② NONCES (one-time-use tokens!) 🎫
│    │  🎫 "මේ token එක ONCE use කරන්න පුළුවන්!"
│    │  ├── ✅ Replay කරන්න බැහැ! (used = invalid!)
│    │  └── 💡 "Prevents REPLAY attacks!" (9.3 බලන්න!)
│
│    🛡️ ③ ENCRYPTED SESSIONS
│    │  🔐 HTTPS everywhere! (Part 7!)
│    │  └── 💡 "Attacker can't sniff the token in transit!" ✅
│
│    🛡️ ④ SECURE COOKIE FLAGS
│    │  🍪 HttpOnly → JS access නැත (XSS stop!)
│    │  🍪 Secure → HTTPS විතරක් යවනවා!
│    │  🍪 SameSite → CSRF නවත්වනවා!
│    └── 💡 "Proper cookie flags = big win!" ✅
│
│    🛡️ ⑤ BIND SESSION TO DEVICE/FINGERPRINT
│    │  📱 "Same device + same network + same behavior?"
│    │  └── 💡 "Hijacked token on other device = flag & block!" ✅
│    ═══════════════════════════════════════════════════════════════════
> ```

## 9.3 ⏰ Replay Attack

> ### 🔵 **"Replay attack: CAPTURE valid messages and RESEND them."**

```
   ⏰ REPLAY ATTACK — "හරිම valid message එකක්, නමුත් පරණයේ!"
   ═══════════════════════════════════════════════════════════════════

   🏛️ Military analogy (classical cryptography! 🔐):
│
│    🎖️ "General: attack at dawn" message!
│    ✉️ Courier intercepted by 😈 enemy!
│    💾 Enemy COPIES the message! (kept!)
│    ✉️ Courier DELIVERS to general! ✅
│
│    🕐 Later that day:
│    😈 Enemy: 📜 (replays old message) → "GENERAL, DO THIS AGAIN!"
│    ═══════════════════════════════════════════════════════════════════
│
│   💻 NETWORK EXAMPLE (real!):
│    ═══════════════════════════════════════════════════════════════════
│
│    ✅ Legit transfer:
│       👤 Nimal → 🖥️ Bank: "Transfer $100 to Nimal's savings"
│
│    😈 Attacker CAPTURES it (MITM/sniffing, but even with TLS...:
│       e.g. weak session, or app-level flaw!)
│
│    ⏰ REPLAY (1 min later):
│       😈 → 🖥️ Bank: "Transfer $100 to Nimal's savings" (again!)
│    🖥️ Bank: "🔄 processing... ✅ DONE!"
│    💀 "Nimal's account debited AGAIN!" 😱💸
│
│    😱 "Message VALID — ඒත් DUPLICATE!"
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🛡️ **DEFENCE (from lecture!):**
> ```
│
│    🛡️ ① NONCES (Number used ONCE)
│    │  🎫 "මේ transaction එකට unique number!"
│    │  Bank: "Nonce=xyz789 — මේක දැනටත් use කරලා නැතිද?"
│    │  ✅ used → REJECT! 🛑 (replay prevented!)
│    │
│    🛡️ ② TIMESTAMPS / TIME WINDOW
│    │  🕐 "Timestamp: 14:23:45" — server accepts only ±5 min!
│    │  ⏰ Old message (>5 min) → REJECT! 🛑
│    │
│    🛡️ ③ ENCRYPTED SESSIONS
│    │  🔐 TLS prevents capture! (root cause eliminated!)
│    │
│    🛡️ ④ TRANSACTION ID TRACKING
│    │  🆔 Server remembers all processed transaction IDs!
│    │  🚫 Duplicate ID → REJECT (idempotency!)
│    │
│    🛡️ ⑤ DIGITAL SIGNATURES
│    │  ✍️ Signed message includes timestamp+nonce
│    │  🛡️ Any alteration → signature INVALID! (Week 3!)
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"**DNS cache poisoning**: inject false records so users reach **fake sites**."*
> 🔴 *"**Session hijacking**: steal a **session token** to **impersonate a user**."*
> 🔵 *"**Replay attack**: capture valid messages and **resend them**."*
> 🔴 *"**Defences**: **DNSSEC, encrypted sessions, tokens with expiry and nonces**."*

> 🎓 **🟢 මේ 3ම concept එකට connect:**
> ```
│
│    🔗 Nonce = Week 3 (cryptography: numbers used once!)
│    🔗 TLS/encryption = Week 3 (protect data in transit!)
│    🔗 Token expiry = best practice (limit exposure window!)
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 10: 🔑 Password Attacks

> ### 🔴 **"Brute force: TRY EVERY COMBINATION until one works."**
> ### 🔴 **"Dictionary: TEST COMMON WORDS and LEAKED passwords."**
> ### 🔴 **"Credential stuffing: REUSE BREACHED username/password pairs."**
> ### 🔵 **"Phishing: TRICK the user into revealing credentials."**
> ### 🔴 **"Defences: MFA, ACCOUNT LOCKOUTS, STRONG UNIQUE passwords."**

```
   🔑 PASSWORD ATTACKS
   ═══════════════════════════════════════════════════════════════════

   😈 4 MAIN TYPES:
│
│    ① 🔢 Brute force         — "TRY EVERY combination!"
│    ② 📖 Dictionary         — "COMMON WORDS test!"
│    ③ 🗃️ Credential stuffing — "REUSE BREACHED pairs!"
│    ④ 🎣 Phishing           — "TRICK the user!"
│    ═══════════════════════════════════════════════════════════════════
```

## 10.1 🔢① Brute Force

```
   🔢 BRUTE FORCE — "ඔක්කොම combinations try කරනවා!"
   ═══════════════════════════════════════════════════════════════════

   😈 Attacker: script tries passwords 24/7!
│
│    🔢 "Nimal"      → ❌
│    🔢 "Nimal1"     → ❌
│    🔢 "Nimal123"   → ❌
│    🔢 "Nimal@123"  → ❌
│    🔢 ...          → ❌
│    🔢 "Nimal@2024" → ❌
│    🔢 "Nimal@2025" → ❌
│    🔢 "Nimal@2026" → ✅ **FOUND!!!** 🎉
│
│    💡 ඒක 100% GUARANTEED to work eventually!
│    ⏱️ ඒත් TIME ගත වෙනවා — weak password ට seconds, strong ට CENTURIES!
│
│    🛡️ MITIGATION: 🔒 STRONG long passwords + 🔒 RATE LIMITING!
│    ═══════════════════════════════════════════════════════════════════
> ```

## 10.2 📖② Dictionary Attack

```
   📖 DICTIONARY ATTACK — "Common words ඔක්කොම try!"
   ═══════════════════════════════════════════════════════════════════

   📚 Attacker has a WORDLIST (common passwords!)
│
│    📖 password     → ❌
│    📖 123456       → ❌
│    📖 qwerty       → ❌
│    📖 letmein      → ❌
│    📖 dragon       → ❌
│    📖 monkey       → ❌
│    📖 Nimal        → ❌
│    📖 nimal123     → ❌
│    📖 P@ssw0rd     → ❌
│    📖 SriLanka     → ❌
│    📖 password1    → ❌
│    📖 qwerty123    → ✅ **FOUND!** (very common!) 🎉
│
│    💡 FASTER than brute force! (billions/sec with GPU!)
│    ⚠️ Weak passwords get cracked in SECONDS!
│    ═══════════════════════════════════════════════════════════════════
> ```

## 10.3 🗃️③ Credential Stuffing (ඉතාමත් effective! 😱)

```
   🗃️ CREDENTIAL STUFFING — "ඔබගේ OLD password එක ඔබටම ඔබවට attack!"
   ═══════════════════════════════════════════════════════════════════

   📱😈 Attacker: has MILLIONS of leaked (email:password) pairs!
│
│    📊 From breaches: LinkedIn, Adobe, MySpace, etc!
│
│    💡 Key insight: 😈 "ඔබ ඔබගේ password REUSE කරනවා!"
│       Same email+password → another site!
│
│    😈 Attacker: tries ALL leaked pairs on bank.lk!
│    ├── user1@gmail.com : P@ss123    → 🎯 (already have this!)
│    ├── nimal@mail.lk   : SriLanka2020 → 🎯 **BANK LOGIN!** 😱
│    ├── nimal@mail.lk   : SriLanka2020 → 🎯 (bank reused!)
│    └── nimal@mail.lk   : SriLanka2020 → 🎯 (email reused!)
│
│    😱 "මට PASSWORD KNOW නැත — ඒත් try කරන්න ඕන!"
│    🏦 Bank: "Account TAKEOVER!" 💀
│    ═══════════════════════════════════════════════════════════════════
> ```

## 10.4 🎣④ Phishing

```
   🎣 PHISHING — "User ගෙනේ trick!"
   ═══════════════════════════════════════════════════════════════════

   📧 Phishing: emails that trick users into revealing credentials!
│
│    📧 "🏦 URGENT: Verify your bank account NOW! [Click here]"
│    👆 Nimal clicks → fake bank page → types credentials! 💀
│
│    📊 **95% of successful breaches start with a phish!** 😱
│    🏢 **Targeted phishing (spear phishing):** specific person!
│    💀 **Whaling:** phish executives! 🐳
│    ═══════════════════════════════════════════════════════════════════
> ```

## 10.5 🛡️ Password Attack Defences

> ### 🔴 **"Defences: MFA, ACCOUNT LOCKOUTS, STRONG UNIQUE passwords."**

```
   🛡️ DEFENCES
   ═══════════════════════════════════════════════════════════════════

   🔴 ① MFA (Multi-Factor Authentication) — the BIGGEST defence!
   ═══════════════════════════════════════════════════════════════════
│
│    😈 Password stolen? → 😱 Still blocked by 2FA!
│
│    🔐 Login = 3 factors!
│    ├── 🔑 Password (something you know)
│    ├── 📱 Phone/code (something you have)
│    └── 👤 Fingerprint (something you are)
│
│    🟢 **99% of automated attacks blocked by MFA!** (Microsoft claim!)
│    ═══════════════════════════════════════════════════════════════════

   🔴 ② ACCOUNT LOCKOUTS
   ═══════════════════════════════════════════════════════════════════
│
│    🔐 "5 failed attempts → LOCKED 30 min!"
│    📊 Locks: 5 → 30 min → 24 hours → admin unlock
│    🛡️ Brute force SLOWED dramatically!
│    ⚠️ Trade-off: DoS vulnerability (attacker locks YOU out!)
│    ═══════════════════════════════════════════════════════════════════

   🔴 ③ STRONG UNIQUE PASSWORDS
   ═══════════════════════════════════════════════════════════════════
│
│    💪 STRONG = long + complex + unique!
│
│    ❌ WEAK: "password123" 😱 (cracked in SECONDS!)
│    ✅ STRONG: "Nimal-Lanka-2026#Bank" 💪 (hard!)
│
│    🛡️ Use a PASSWORD MANAGER! 🔐
│    └── 🎯 Unique password for EVERY site!
│
│    📊 Password strength table:
│    ┌──────────────────────┬───────┬──────────────┐
│    │ Method                │ Time  │ Status       │
│    ├──────────────────────┼───────┼──────────────┤
│    │ "password"            │ <1s   │ 💀 CRACKED   │
│    │ "Nimal123"            │ <1h   │ 💀 CRACKED   │
│    │ "P@ssw0rd2024!"       │ days  │ ⚠️ WEAK      │
│    │ "Nimal-Lanka-2026#Bk" │ years │ 🟢 STRONG    │
│    │ random 20 chars       │ centuries│ 🟢 VERY STRONG│
│    └──────────────────────┴───────┴──────────────┘
│
│    💡 "Longer > complex! 16+ chars is the goal!"
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"**Brute force**: try every combination until one works."*
> 🔴 *"**Dictionary**: test common words and **leaked** passwords."*
> 🔴 *"**Credential stuffing**: reuse **breached** username/password pairs."*
> 🔵 *"**Phishing**: trick the user into revealing credentials."*
> 🔴 *"**Defences**: **MFA, account lockouts, strong unique passwords**."*

> 🎓 **🟣 ඔබේ Lecture Table එකේ (Part 15 "Password attacks → MFA; lockouts; strong passwords"):**
> ```
│
│    🛡️ "Password attacks → **MFA; lockouts; strong passwords**"
│
│    🎯 MFA = Biggest win! 🔐 (99% of attacks blocked!)
│    🎯 Unique passwords = stops CREDENTIAL STUFFING!
│    🎯 Lockouts = slows BRUTE FORCE!
│
│    💡 ALL THREE work together = strong protection!
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 11: 📶 Wireless Attacks

> ### 🔴 **"Rogue AP: an UNAUTHORISED access point on the network."**
> ### 🔴 **"Evil twin: a FAKE HOTSPOT mimicking a legitimate one."**
> ### 🔴 **"Deauth attack: KICK USERS OFF to force RECONNECTION."**
> ### 🔵 **"WPA cracking: CAPTURE HANDSHAKES to guess WEAK KEYS."**
> ### 🔴 **"Defences: WPA3, STRONG KEYS, and MONITORING for rogue APs."**

```
   📶 WIRELESS ATTACKS — WiFi එක ඔබේ WEAKEST LINK! 📶
   ═══════════════════════════════════════════════════════════════════

   😈 Wireless is BROADCAST — anyone in range can listen/capture!
│
│    📶 4 MAIN WIRELESS ATTACKS:
│
│    🔓 ① ROGUE AP         — "Unauthorized access point!"
│    🎭 ② EVIL TWIN        — "Fake legitimate hotspot!"
│    ⚡ ③ DEAUTH           — "Kick users off!"
│    🔑 ④ WPA CRACKING     — "Capture handshakes!"
│    ═══════════════════════════════════════════════════════════════════
```

## 11.1 🔓① Rogue Access Point

```
   🔓 ROGUE AP — "ඔබ නොදැන ඔබේ ජාලයට පිවිසෙන AP!"
   ═══════════════════════════════════════════════════════════════════

   😈 Attacker plants an UNAUTHORIZED AP in your office!
│
│    🏢 YOUR OFFICE:
│    ├── 📶 "UOM-Staff" (legit AP!) ✅
│    └── 📶 "UOM-Staff-Guest" (legit AP!) ✅
│
│    😈 Attacker: hidden AP in the ceiling! 🕵️
│    └── 📶 "UOM-Staff" (EVIL TWIN — same name!) 😈
│
│    👤 Nimal: "😮 UOM-Staff weak signal? Let me try the other one!"
│    👤 Nimal connects to ROGUE AP → all traffic goes through attacker! 💀
│
│    🛡️ MITIGATION: 🔍 MONITOR for rogue APs! (Wireless IDS!)
│    ═══════════════════════════════════════════════════════════════════
```

## 11.2 🎭② Evil Twin

```
   🎭 EVIL TWIN — "ඔබගේ WiFi එකේ කට්ටා!"
   ═══════════════════════════════════════════════════════════════════

   🏛️ Greek mythology (twins! 👬):
│
│    😈 EVIL TWIN = "the EVIL look-alike twin!" 😈👬
│
│    ═══════════════════════════════════════════════════════════════════
│
│    ✈️ AT AN AIRPORT / CAFE:
│    ├── 📶 "AirportFreeWiFi" (REAL!) ✅
│    └── 📶 "AirportFreeWiFi" (EVIL TWIN — FAKE!) 😈
│
│    👤 Nimal: "📶 2 networks with same name! Which is real?"
│    😈 Attacker: "Let me make MY one look STRONGER..." 💪
│    👤 Nimal connects to EVIL TWIN! 😱
│
│    💀 All Nimal's traffic → attacker (MITM, sniffing, DNS hijack!)
│    🛡️ MITIGATION: 🔐 Always use VPN on public WiFi! (Week 9!)
│    ═══════════════════════════════════════════════════════════════════
> ```

## 11.3 ⚡③ Deauthentication Attack

```
   ⚡ DEAUTH ATTACK — "ඔබව ඉවත් කරලා ආපහු connect කරන්න!"
   ═══════════════════════════════════════════════════════════════════

   📡 802.11 management frames are often **UNAUTHENTICATED**! 😱
│
│    😈 Attacker: broadcasts deauth frames to YOUR MAC!
│
│       👤 Nimal          📶 AP                 😈 Attacker
│         │                │                       │
│         │                │◀── 💥 DEAUTH! ────────│
│         │◀── 💥 (forced   │                       │
│         │     disconnect!)│                       │
│         │                                        │
│         │ 😱 "WiFi disconnected! Why??"           │
│         │ ──────▶ reconnect? ─────────────────────▶
│         │                                        │
│         │  ⚡ If attacker ALSO answers with       │
│         │     deauth → Nimal keeps getting       │
│         │     kicked! (denial of service!) 💀     │
│         │                                        │
│         │  💀 If attacker runs an EVIL TWIN AP    │
│         │     with same name + higher signal →    │
│         │     Nimal connects to ATTACKER! 😱      │
│
│    🎯 Goal: force 4-way handshake → then crack it! (11.4 බලන්න!)
│    ═══════════════════════════════════════════════════════════════════
> ```

## 11.4 🔑④ WPA Cracking

```
   🔑 WPA CRACKING — "Handshake එක capture කරලා key guess!"
   ═══════════════════════════════════════════════════════════════════

   📶 WPA HANDSHAKE (4-way!) — ඔබ පුරුදු ද!
│    ① Client ──── EAPOL ────▶ AP  (Message 1: client → AP)
│    ② AP     ──── EAPOL ────▶ Client (Message 2: AP → client, ANonce)
│    ③ Client ──── EAPOL ────▶ AP  (Message 3: client → AP, SNonce + MIC)
│    ④ AP     ──── EAPOL ────▶ Client (Message 4: AP → client, MIC)
│
│    🔐 From ①③④ attacker can DERIVE the KEY by offline brute force!
│
│    😈 Attacker: captures 4-way handshake (air capture)
│         │
│         ▼
│    💻 Cracks with hashcat/aircrack-ng (GPU = fast!)
│         │
│         ├── "WPA-PSK + weak password" → hours/days 💀
│         ├── "WPA-PSK + strong password" → years 🛡️
│         └── "WPA3 (SAE)" → resistant to offline attacks! ✅
│
│    🛡️ MITIGATION: 🛡️ **WPA3** + 🔑 **STRONG KEYS**!
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🛡️ **DEFENCES (from lecture!):**
> ```
│
│    🛡️ ① WPA3
│    │  🔐 Strongest! Uses SAE (Simultaneous Authentication of Equals)
│    │  ├── ✅ Resistant to offline dictionary attacks!
│    │  ├── ✅ Forward secrecy
│    │  └── 📶 "WPA3 = 2018+ standard, use it!" ✅
│
│    🛡️ ② STRONG KEYS
│    │  🔑 16+ char WPA passphrase (WPA2), 20+ for WPA3
│    │  ├── ✅ Not dictionary words!
│    │  └── 🚫 "WPA-PSK + 8-char password = crackable!"
│
│    🛡️ ③ MONITOR FOR ROGUE APs
│    │  🔍 Wireless IDS / WIPS (Wireless Intrusion Prevention)
│    │  ├── 🕵️ Detect unauthorized APs!
│    │  ├── 🚫 Auto-block or alert!
│    │  └── 📊 "Regular wireless audits!" ✅
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🟢 Security standards evolution (bonus knowledge!):**
> ```
│
│    📶 WiFi Security Evolution:
│    ├── WEP (1997) — 💀 **BROKEN!** 40-bit, crackable in MINUTES!
│    ├── WPA (2003) — 🔐 TKIP (better but flawed)
│    ├── WPA2 (2004) — 🔐 AES (good! most common today)
│    └── WPA3 (2018) — 🔐 SAE (best! strongest protection)
│
│    🛡️ ALWAYS: disable WEP! Use WPA2/WPA3 AES! 🚫
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🟢 ඔබට ඔබේ OWN WiFi check කරන්න (Windows):**
> ```
│
│    🛠️ Settings → Network & Internet → WiFi → Properties
│    📋 Shows: Security type (WPA2/WPA3), your router
│
│    🛠️ Command: netsh wlan show profiles
│    └── Lists all saved WiFi networks!
│
│    🛡️ BEST PRACTICE for HOME:
│    1. 🔐 WPA2-AES or WPA3! (NOT WEP, NOT WPA!)
│    2. 🔑 20+ character passphrase
│    3. 📡 Change default router password!
│    4. 🔄 Keep router firmware updated!
│    5. 👤 Guest network for visitors!
│    6. 🛡️ Monitor for unknown devices!
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 12: 🛡️ Mitigation Overview — 4 Pillars

> ### 🟢 **4 Mitigation pillars — ඔබේ Lecture එකේ 4 කෝලමය!**
> ### 🔴 **Encrypt — Authenticate — Segment — Monitor**

```
   🛡️ MITIGATION — 4 PILLARS!
   ═══════════════════════════════════════════════════════════════════

   🔐 ENCRYPT        🔑 AUTHENTICATE    🏗️ SEGMENT     📊 MONITOR
   "protect data    "verify            "limit LATERAL  "detect and
    in TRANSIT"      IDENTITIES"        MOVEMENT"       respond"
   ═══════════════════════════════════════════════════════════════════
```

| 🛡️ Pillar | 🟢 එක වාක්‍යයෙන් (Source) | 🛠️ Tools | 🛡️ Attacks defended |
|---|---|---|---|
| 🔐 **Encrypt** | "protect data **in transit**" | TLS/HTTPS, VPN, IPsec, SSH | 🕵️ sniffing, 🎭 MitM, 📶 evil twin |
| 🔑 **Authenticate** | "**verify identities**" | MFA, certificates, RADIUS | 🔑 password attacks, 🎭 spoofing |
| 🏗️ **Segment** | "**limit lateral movement**" | VLANs, DMZ, subnets, ACLs | 🐛 worm spread, 🕵️ lateral movement |
| 📊 **Monitor** | "**detect and respond**" | SIEM, IDS/IPS, logs, NDR | 💥 all attacks — **visibility!** |

---

# Part 13: 🔐 Encryption in Transit

> ### 🔴 **"TLS/HTTPS: SECURES web and application traffic END-TO-END."**
> ### 🔴 **"VPN: ENCRYPTS ALL TRAFFIC across an UNTRUSTED network."**
> ### 🔵 **"IPsec: SECURES traffic at the NETWORK LAYER."**
> ### 🔵 **"SSH: ENCRYPTED remote administration."**

```
   🔐 ENCRYPTION IN TRANSIT — 4 PROTOCOLS
   ═══════════════════════════════════════════════════════════════════

   🔐 TLS/HTTPS        🆕 VPN            🌐 IPsec         🐚 SSH
   ════════════        ═════════         ═════════         ═══════
   Web + apps         ALL traffic      Network layer    Remote admin
   END-TO-END         over untrusted   (L3)             (encryption)
   ════════════        ═════════         ═════════         ═══════
   🌐 https://         🆘 public WiFi   🔗 site-to-site  🔧 admin
   🛒 banking!         🏢 remote work!  🔗 tunnel!        🖥️ server!
```

| 🟢 Protocol | 🟢 එක වාක්‍යයෙන් | 📍 OSI Layer | 🎯 Use | 🛡️ Defends |
|---|---|---|---|---|
| 🔐 **TLS / HTTPS** | "secures web & app traffic **end-to-end**" | Layer 7 (Application) | 🌐 websites, APIs, email | 🕵️ sniffing, 🎭 MitM |
| 🆕 **VPN** | "encrypts **ALL traffic** across an untrusted network" | Layer 3 (Network) | 🏠 remote work, public WiFi | 📶 evil twin, 🕵️ sniffing |
| 🌐 **IPsec** | "secures traffic at the **network layer**" | Layer 3 (Network) | 🔗 site-to-site, VPN base | 🌐 network-level attacks |
| 🐚 **SSH** | "encrypted **remote administration**" | Layer 4/7 | 🖥️ server admin | 🕵️ Telnet sniffing, 🎭 MitM |

> 🎓 **🟢 ඔබේ Lecture එකේ exact wording:**
> 🔴 *"**TLS/HTTPS**: secures web and application traffic **end-to-end**."*
> 🔴 *"**VPN**: encrypts **all traffic** across an **untrusted network**."*
> 🔵 *"**IPsec**: secures traffic at the **network layer**."*
> 🔵 *"**SSH**: encrypted remote administration."*

> 🟣 **🟢 Use cases (ඔබගේ ජීවිතයේ!):**
> ```
│
│    🔐 TLS/HTTPS — 🌐 EVERY website! (padlock 🔒)
│    ├── 🛒 Online banking! 🏦
│    ├── 📧 Gmail web! 📧
│    └── 🔔 API calls!
│
│    🆕 VPN — Week 9 එකේ! ඒත් දැනටමත් use කරන්න ඕන:
│    ├── 📶 Public WiFi (airport ☕) — MUST USE! 🆘
│    ├── 🏢 Work from home → company network! 🏢
│    └── 🌍 Bypass geo-restrictions (careful!)
│
│    🌐 IPsec — 🏢 Large enterprises
│    ├── 🔗 Branch office → HQ tunnel
│    └── 🆕 VPN එකක protocol!
│
│    🐚 SSH — 🖥️ Server administration
│    ├── ssh user@server  (not Telnet! 🚫)
│    └── 🔐 scp, sftp also encrypted!
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 14: 🌐 Network Controls

> ### 🔴 **"Firewall — filter traffic. IDS/IPS — detect & block. Segmentation — VLANs & zones. NAC — control who joins."**

```
   🌐 NETWORK CONTROLS — 4 TOOLS!
   ═══════════════════════════════════════════════════════════════════

   🔥 FIREWALL        👁️🛡️ IDS/IPS      🏗️ SEGMENTATION     🚪 NAC
   ═══════════        ═══════════      ═══════════════     ═══════
   "filter traffic"  "detect & block" "VLANs & zones"    "control
                                                      who JOINS"
   ═══════════        ═══════════      ═══════════════     ═══════
   🚧 Gate            👁️ Eyes         🏗️ Walls          🚪 Door
   (W5! ✅)           (W5! ✅)         (W5 DMZ! ✅)       (NEW!)
   ═══════════════════════════════════════════════════════════════════
```

| 🟢 Control | 🟢 එක වාක්‍යයෙන් (Source) | 🛠️ How | 🛡️ Role |
|---|---|---|---|
| 🔥 **Firewall** | "**filter traffic**" | 📋 rules (W5!) | 🚧 Allow/block by policy! |
| 👁️🛡️ **IDS/IPS** | "**detect & block**" | 🕵️ signature/anomaly (W5!) | 👁️ Alert/block attacks! |
| 🏗️ **Segmentation** | "**VLANs & zones**" | VLAN, DMZ, subnet, ACL | 🧱 Contain blast radius! |
| 🚪 **NAC** | "**control who joins**" | device check + admission | ✅ Only compliant devices! |

> 🎓 **🔗 Weeks 5-7 Connection — ඔබට මතක ද?**
> ```
│
│    🔥 Firewall, 🏗️ DMZ, IDS/IPS  →  Week 5! ✅ (ඔබ ඉගෙනගත්තා!)
│
│    📅 Week 5 → "මේවා network defence වලට use කරන්න පුළුවන්!"
│    📅 Week 7 → "ඒවා MITIGATION වලට connect වෙනවා!"
│
│    🆕 NAC එක Week 7 එකේ අලුතින්! 🚪
│    💡 NAC = "ජාලයට join වෙන device එක ආරක්ෂිතද check!"
│    ═══════════════════════════════════════════════════════════════════
> ```

## 14.1 🏗️ Segmentation Deep Dive

```
   🏗️ SEGMENTATION — "Walls build කරනවා!"
   ═══════════════════════════════════════════════════════════════════

   ❌ FLAT NETWORK (no segmentation! 😱)
   ═══════════════════════════════════════════════════════════════════
│
│    🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️
│    ═══════════════════════════════════════════════════════
│    😈 1 infected → ALL infected! (worm!) 🐛
│    😱 "ONE weak link = whole network!" 🔴
│
│
│   ✅ SEGMENTED NETWORK (with VLANs! 🛡️)
│    ═══════════════════════════════════════════════════════════════════
│
│    ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│    │ VLAN 10     │   │ VLAN 20     │   │ VLAN 30     │
│    │ 👥 Users    │   │ 🖥️ Servers   │   │ 🧪 Labs     │
│    │             │   │             │   │             │
│    │ 🖥️🖥️🖥️     │🔒 │ 🖥️🖥️🖥️     │🔒 │ 🖥️🖥️🖥️     │
│    └──────┬──────┘   └──────┬──────┘   └──────┬──────┘
│           │                 │                 │
│           └────────► 🔥 ◄────┘                 │
│              🔥 Internal Firewall! 🔥          │
│           (segmentation boundaries!)           │
│
│    🛡️ "1 infected in VLAN 10 → VLAN 20/30 SAFE!" ✅
│    💡 "Limits LATERAL MOVEMENT" (the pillar!) 🔑
│    ═══════════════════════════════════════════════════════════════════
> ```

## 14.2 🚪 NAC — Network Access Control (new!)

```
   🚪 NAC — WHO CAN JOIN? 🤝
   ═══════════════════════════════════════════════════════════════════

   🔍 "control WHO JOINS" — network එකට කවුරුවත් join වෙන්නේද?
│
│   💡 NAC = "ආයතනයක device එකක් join වෙන්න කලින්
│       CHECK කරන controller/device!"
│
│   🚪 NAC FLOW:
│    ═══════════════════════════════════════════════════════════════════
│    📱 Device connects (WiFi / Ethernet)
│         │
│         ▼
│    🔍 NAC Agent on device checks:
│    ├── 🔐 AV installed & running? 🛡️
│    ├── 🔄 OS patched & updated? ⬆️
│    ├── 🔥 Firewall enabled? 🔥
│    ├── 📜 Device certificate valid? 📜
│    └── 🔑 User authenticated (802.1X)? 🔑
│         │
│         ▼
│    ⚖️ NAC POLICY DECISION:
│    ├── ✅ COMPLIANT → 🟢 JOIN ALLOWED! 🏗️ full network
│    ├── ⚠️ QUARANTINED → 🟡 GUEST VLAN only! 🏗️ limited
│    └── ❌ NON-COMPLIANT → 🔴 DENIED! ❌ no access
│
│    ═══════════════════════════════════════════════════════════════════
│
│   🟢 EXAMPLES: Cisco ISE, FreeRADIUS, Windows NAP, 802.1X
│
│   💡 "Student laptop එකට AV නැත්නම් → GUEST network only!
│       🛡️ Patching කරලා ආපහු try කරන්න!" ✅
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 15: 🔧 Hardening & Monitoring

> ### 🔴 **"Patch: CLOSE KNOWN VULNERABILITIES QUICKLY."**
> ### 🔴 **"Reduce ATTACK SURFACE: DISABLE unused services and ports."**
> ### 🔵 **"Strong auth: ENFORCE MFA and LEAST PRIVILEGE."**
> ### 🔵 **"Logging & SIEM: COLLECT and CORRELATE security events."**
> ### 🔵 **"Monitor: WATCH for ANOMALIES and RESPOND FAST."**

```
   🔧 HARDENING & MONITORING — 5 PRACTICES
   ═══════════════════════════════════════════════════════════════════

   🔧 ① PATCH                  ──▶ 🐛 close known vulns!
   🚪 ② REDUCE ATTACK SURFACE   ──▶ 🛑 disable unused!
   🔐 ③ STRONG AUTH             ──▶ 🛡️ MFA + least privilege!
   📊 ④ LOGGING & SIEM          ──▶ 🔍 collect + correlate!
   👁️ ⑤ MONITOR                 ──▶ 🚨 watch anomalies!
   ═══════════════════════════════════════════════════════════════════
```

| 🟢 Practice | 🟢 එක වාක්‍යයෙන් (Source) | 🛠️ Actions | 🎯 ඇයි ඕන? |
|---|---|---|---|
| 🔧 **Patch** | "close known vulnerabilities **quickly**" | ⬆️ OS/app/security updates | 🐛 **WannaCry** නවත්වනවා! |
| 🚪 **Reduce attack surface** | "**disable** unused services and ports" | 🔧 close ports! (W5 least exposure!) | 🎯 **fewer entry points!** |
| 🔐 **Strong auth** | "enforce **MFA and least privilege**" | 🔑 MFA everywhere + RBAC (W4!) | 🔑 **password attacks** block! |
| 📊 **Logging & SIEM** | "**collect and correlate** security events" | 📊 central logs! | 🔍 **patterns** බලන්න! |
| 👁️ **Monitor** | "watch for **anomalies** and **respond fast**" | 🚨 alerts + response! | ⚡ **early detection!** |

## 15.1 🚪 Reduce Attack Surface (🔴 ඉතාමත් වැදගත්!)

```
   🚪 ATTACK SURFACE — "ඔබේ ඇති දොරු කීයද?"
   ═══════════════════════════════════════════════════════════════════

   🖥️ SERVER ATTACK SURFACE = ඔබේ open ports/services!
│
│    🖥️ EXPOSED (attackers attack!):
│    ├── 🌐 22 (SSH)      — open to world
│    ├── 🌍 80 (HTTP)     — open to world
│    ├── 🗄️ 3306 (MySQL)  — 😱 should be INTERNAL only!
│    ├── 📁 21 (FTP)      — 😱 should be DISABLED!
│    └── 🖥️ 3389 (RDP)    — 😱 admin only!
│
│    🛡️ HARDENED:
│    ├── 🌐 443 (HTTPS)   — only public service
│    ├── 🗄️ 3306 (MySQL)  — INTERNAL firewall only
│    ├── 📁 21 (FTP)      — DISABLED
│    ├── 🖥️ 3389 (RDP)    — VPN only
│    └── 🌐 80 (HTTP)     — redirect to 443
│
│    💡 "Every open port = another attack chance!"
│    🛡️ "If you don't need it, CLOSE it!" 🔒
│    ═══════════════════════════════════════════════════════════════════
> ```

## 15.2 📊 Logging & SIEM

```
   📊 LOGGING & SIEM — "Events collect + CORRELATE!"
   ═══════════════════════════════════════════════════════════════════

   📍 SIEM = Security Information & Event Management
│
│    🖥️ Server logs ─┐
│    🔥 Firewall logs ─┤
│    🛡️ IDS/IPS logs ─┤   📊 SIEM   ──▶ 🔍 CORRELATE
│    🖥️ Server logs ─┤   (central)      │
│    📱 Endpoint logs ─┘                 ├── 🎯 1000 events →
│                                       │    ONE real attack!
│                                       │
│                                       └── 📊 Charts, patterns, alerts!
│
│    💡 WITHOUT SIEM: 1 million events/day = 😵 OVERWHELMED
│    💡 WITH SIEM: correlated = 🚨 "this is an attack pattern!"
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 16: 🏰 Defence in Depth — 6 Layers

> ### 🟢 **"Defence in depth: MULTIPLE layers so NO SINGLE failure compromises everything."**
> ### 🟢 **"Layers: PREVENTION → DETECTION → CONTAINMENT → RESPONSE → RECOVERY."**

```
   🏰 DEFENCE IN DEPTH — 6 LAYERS, 5 PHASES!
   ═══════════════════════════════════════════════════════════════════

   🏰 Layer    5: 🛡️ Monitoring        — 👁️ watch!
   🚪 Layer    4: 🚪 Network controls   — Firewall, IDS, segment!
   🖥️ Layer    3: 🖥️ Host controls      — harden, patch, AV!
   📦 Layer    2: 📦 Data protection    — encrypt, backup!
   👤 Layer    1: 👤 Perimeter         — secure edge!
   ─────────────────────────────────────────────────────────────
   👤 Layer    0: 📋 Policy/Practice   — THE FOUNDATION!
   ═══════════════════════════════════════════════════════════════════

   📋 Policy & Practice (foundation!)
         ↓
   👤 PERIMETER — firewall, IDS at edge
         ↓
   📦 DATA — encryption, backups
         ↓
   🖥️ HOST — hardening, patching, AV
         ↓
   🚪 NETWORK — segmentation, NAC
         ↓
   🛡️ MONITORING — SIEM, alerts
   ═══════════════════════════════════════════════════════════════════

   💡 If ONE layer FAILS → next layer catches it! ✅
      = "NO SINGLE POINT OF FAILURE" 🛡️
   ═══════════════════════════════════════════════════════════════════
```

> 🟢 **5 PHASES (NIST-style incident response, related!):**
> | 🔄 Phase | 🟢 එක වාක්‍යයෙන් | 🛠️ Actions | 🎯 Goal |
> |---|---|---|---|
> | 🛡️ **Prevention** | "stop it happening" | 🔧 patch, MFA, firewall rules | 🚫 No attack! |
> | 👁️ **Detection** | "notice it" | 📊 SIEM, IDS, anomaly detection | 👀 Spot the attack! |
> | 📦 **Containment** | "limit damage" | 🚧 isolate host, block IP | 🧱 Stop spreading! |
> | 🔧 **Response** | "fix it" | 🧹 remove malware, reset creds | 🛠️ Eliminate attacker! |
> | 🔄 **Recovery** | "restore" | 📁 backups, monitor closely | ✅ Back to normal! |
> 
> 🟢 **"Prevention — Detection — Containment — Response — Recovery"**
> 🏰 **"Defence in depth: MULTIPLE layers, so NO SINGLE FAILURE COMPROMISES EVERYTHING"**
> ```
│
│    💡 ඒකට පස්සේ තමයි **Week 8.1 (Cryptographic Protocols)** එකට! 🔐
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 17: 📋 Attack → Mitigation MASTER TABLE

> ### 🟢 **මේක exam ට ගොඩක් important! — හැම attack එකකටම ඊට මුවද mitigation!**

| 💥 Attack | 🔴 එක වාක්‍යයෙන් (Source) | 🛡️ Mitigation (Source) | 🛠️ Tools |
|---|---|---|---|
| 📶 **Passive sniffing** | "capture traffic silently" | 🔐 **encryption**, VLANs, switch port security | TLS, WPA3, 802.1X |
| 🔎 **Active reconnaissance** | "scan ports & fingerprint OS" | 🔒 **hide banners**, rate limiting, honeypots | IDS, filtered scans |
| 🎭 **IP / ARP spoofing** | "forge source IP / MAC" | 🔍 **DAI, port security, static ARP** | DHCP snooping, DAI |
| 🕵️ **Man-in-the-middle** | "relay traffic secretly" | 🔐 **end-to-end encryption + certs** | TLS, HSTS, pinning |
| 🌐 **DNS poisoning** | "inject false records" | 🔐 **DNSSEC**, trusted resolvers, DoH | DNSSEC, DoT/DoH |
| 🔑 **Session hijacking** | "steal session token" | ⏰ **token expiry + nonces**, HTTPS | Secure cookies, short TTL |
| ⏰ **Replay attack** | "capture & resend messages" | 🎫 **nonces + timestamps** | HMAC, OTP |
| 💥 **DoS** | "flood one target" | 📊 **rate limiting**, filtering | Firewall rules, resource caps |
| 💥💥 **DDoS** | "thousands of bots at once" | ☁️ **cloud scrubbing / CDN** | Anycast, ISP scrubbing |
| 🔊 **Amplification** | "small request → huge reply" | 🚫 **block open resolvers** | Disable NTP monlist, closed recurs. |
| 🔢 **Brute force** | "try every combination" | 🔐 **MFA, lockouts, strong passwords** | Rate limits, lockout policy |
| 📖 **Dictionary** | "test common words" | 🔐 **strong unique passwords** | Password policy, breach checks |
| 🗃️ **Credential stuffing** | "reuse breached pairs" | 🔐 **MFA + unique passwords** | MFA, breached-cred checks |
| 🎣 **Phishing** | "trick user to reveal creds" | 📚 **awareness**, MFA, email filters | Training, SPF/DKIM/DMARC |
| 🔓 **Rogue AP** | "unauthorised AP" | 📊 **monitor**, antenna placement | WIPS/WIDS, port security |
| 🎭 **Evil twin** | "fake legitimate hotspot" | 🔐 **VPN, WPA3, cert pinning** | VPN, 802.1X, DoH |
| ⚡ **Deauthentication** | "force users off" | 🔐 **WPA3 (SAE)**, 802.11w (management) | Protected management frames |
| 🔑 **WPA cracking** | "capture handshake, guess key" | 🔐 **WPA3 + strong keys** | Long passphrase, WPA3 |
| 🦠 **(W6) Malware** | "infect, spread, damage" | 🔧 **patch, AV, least privilege** | EDR, patching, backups |

> 🟢 **Lecture එකේ තිබුණු කෙටි කොටස (verify කරන්න):**
> 🔴 *"Passive sniffing → encryption; VLANs; switch port security"*
> 🔴 *"Spoofing / ARP poisoning → authentication; dynamic ARP inspection"*
> 🔴 *"DoS / DDoS → rate limiting; upstream filtering; cloud scrubbing / CDNs"*
> 🔴 *"DNS attacks → DNSSEC; trusted resolvers"*
> 🔴 *"Credential attacks → MFA; lockouts; strong unique passwords"*
> 🔴 *"Wireless → WPA3; strong keys; monitoring for rogue APs"*

---

# Part 18: 🎯 Key Takeaways

> ### 🟢 **මේ Week එකේ ඉගෙනගත්ත ප්‍රධාන කරුණු — මතක තියාගන්න!**

## 🧠 මතක තියාගන්න ඕන Key Points

| # | 🟢 Takeaway (Source) | 🎯 ඒකේ තේරුම |
|---|---|---|
| 1 | 🔴 "**Passive attacks** intercept; **active attacks** modify" | 🎭 passive = බලනවා, active = වෙනස් කරනවා |
| 2 | 🔴 "**Unencrypted traffic** is readable on a shared network" | 🔐 encryption නැති = open! |
| 3 | 🔴 "**Spoofing** = forged identity (IP, MAC, DNS, email)" | 🎭 identity බොරු කරනවා! |
| 4 | 🔴 "**ARP poisoning** → man-in-the-middle" | 🔗 → 🕵️ chain එකක්! |
| 5 | 🔴 "**MitM** is defeated by **end-to-end encryption**" | 🔐 TLS + certs! |
| 6 | 🔴 "**DDoS** is hard to block (many bot sources)" | 💥💥 thousands of bots! |
| 7 | 🔴 "**Amplification** turns small requests into huge traffic" | 🔊 67x+! |
| 8 | 🔴 "**MFA** blocks most credential attacks" | 🔐 biggest single win! |
| 9 | 🔴 "**WPA3 + strong keys + monitoring** for wireless" | 📶 modern WiFi defence! |
| 10 | 🟢 "**Defence in depth** — no single point of failure" | 🏰 multiple layers! |
| 11 | 🟢 "**Patch, reduce attack surface, monitor**" | 🔧 practical habits! |
| 12 | 🔴 "**Impact = downtime, lost revenue, cover for other attacks**" | 💸 real business cost! |

## 🎯 ඔබට Exam එකට ඕන Mnemonics!

```
   🎓 MEMORY AIDS!
   ═══════════════════════════════════════════════════════════════════

   🔢 PASSWORD ATTACKS — 4ක්:
   🧠 **"B D C P"** = **"B**rute **D**ictionary **C**redential **P**hishing"
│
│
│   🛡️ 4 MITIGATION PILLARS:
   🧠 **"E A S M"** = **"E**ncrypt **A**uthenticate **S**egment **M**onitor"
│
│
│   🔐 4 ENCRYPTION PROTOCOLS:
   🧠 **"T V I S"** = **"T**LS **V**PN **I**Psec **S**SH"
│
│
│   🔄 5 RESPONSE PHASES:
   🧠 **"P D C R R"** = **"P**revention **D**etection **C**ontainment
│                              **R**esponse **R**ecovery"
│
│
│   📶 WI-FI STANDARDS:
   🧠 **"WEP → WPA → WPA2 → WPA3"** = "🔓→🔐→🔐→🔐🔐"
│
│   💡 "WEP broken, WPA3 best — අලුත් එක best!"
│    ═══════════════════════════════════════════════════════════════════
> ```

## 🔍 Part එක එක ඔබක් ඉගෙනගත්තා!

```
   ✅ Week 7 Roadmap — 18 Parts!
   ═══════════════════════════════════════════════════════════════════

   Part  1-2  📖 Recap + threat landscape
   Part  3     🎭 Passive vs active attacks
   Part  4     🔎 Reconnaissance & port scanning
   Part  5     🕵️ Sniffing / eavesdropping
   Part  6     🎭 Spoofing & ARP poisoning
   Part  7     🕵️ Man-in-the-middle
   Part  8     💥 DoS / DDoS / amplification
   Part  9     🌐 DNS & session attacks
   Part 10     🔑 Password attacks
   Part 11     📶 Wireless attacks
   Part 12     🛡️ Mitigation overview (4 pillars)
   Part 13     🔐 Encryption in transit
   Part 14     🌐 Network controls
   Part 15     🔧 Hardening & monitoring
   Part 16     🏰 Defence in depth
   Part 17     📋 Attack → Mitigation master table
   Part 18     🎯 Key takeaways
   ═══════════════════════════════════════════════════════════════════
```

---

# Part 19: ❓ Self-Check Questions

> ### 🟢 **ඔබේම බරක් පරීක්ෂා කරන්න — answers Part 20 හි තියෙනවා!**

## 📝 Level 1: Basic Understanding

**Q1.** What is the difference between a **passive** and an **active** network attack? Give one example of each.

**Q2.** Explain what **ARP poisoning** is and how it leads to a **man-in-the-middle** attack.

**Q3.** What is **IP spoofing**? Name two spoofing types from the lecture.

**Q4.** Why is a **DDoS** attack harder to block than a simple **DoS**?

**Q5.** What is an **amplification** attack? Name two services commonly abused.

**Q6.** What is a **session hijacking** attack?

**Q7.** What is a **replay** attack and how do **nonces** prevent it?

**Q8.** What is a **rogue AP** and how does it differ from an **evil twin**?

## 📝 Level 2: Comparison & Application

**Q9.** Compare **credential stuffing** with **dictionary** attacks. Which is more dangerous and why?

**Q10.** Describe the **4 mitigation pillars** from the lecture with one real-world example for each.

**Q11.** Why does **end-to-end encryption** defeat a **MitM** attacker? What happens if the attacker presents a **fake certificate**?

**Q12.** Explain the **4-way WPA handshake** and how an attacker uses it for **WPA cracking**.

**Q13.** What is **defence in depth**? Why is a single firewall insufficient?

**Q14.** Explain how **deauthentication** and **evil twin** attacks can be **combined** against a victim.

**Q15.** How does **patching** and **reducing attack surface** prevent attacks like those in Week 6 (malware)?

## 📝 Level 3: Analysis & Scenario

**Q16.** A company installs a firewall but employees still fall for phishing. Using the **4 pillars**, explain the gap and how to fix it.

**Q17.** A public WiFi network at an airport shows **two** hotspots named "AirportFreeWiFi". What attack is likely, and what should a user do?

**Q18.** A bank's login page works over **HTTP** and the bank sees replayed transactions. Which **two** attacks from this week are involved, and what two controls fix them?

**Q19.** Why is **WEP** considered insecure? Which standards should replace it and why?

**Q20.** Your SIEM alerts: 10,000 failed logins from 200 IPs in 1 minute. Which attack is this, and which **3** mitigations apply?

## 📝 Level 4: Design & Comparison (Hard)

**Q21.** Design a **segmented** network for a university with **users**, **servers**, and **IoT labs**. Which VLANs and firewall rules would you use?

**Q22.** Your company is hit by a **DDoS**. List the **first 3** actions you would take, and the **2** preventive measures to deploy afterwards.

**Q23.** Compare **WPA2** and **WPA3** for a hospital. Which do you choose and why?

**Q24.** Explain the **WEEK 5 → WEEK 7** relationship: how do firewalls, IDS/IPS and DMZ from Week 5 defend against the attacks in Week 7?

**Q25.** If an attacker performs **ARP poisoning** in your network, list the **exact step-by-step** actions to detect, contain, respond, and recover.

---

# Part 20: ✅ Answers

## 📝 Level 1 Answers

**A1.** 🔴 **Passive** attacks only **intercept/monitor** traffic without changing it (e.g., **sniffing** on a shared LAN). 🔴 **Active** attacks **modify, inject, or disrupt** traffic or services (e.g., **ARP poisoning**, **DDoS**).

**A2.** 📖 ARP maps **IP → MAC**. The attacker **forges ARP replies** so the victim's cache believes the attacker's MAC is the **gateway's IP**. Victim traffic is then sent **through the attacker** — a **stepping stone to man-in-the-middle**.

**A3.** 📍 **IP spoofing** = **forging the source IP address** of packets (e.g., claiming to be an internal trusted host). Other types: **ARP spoofing, DNS spoofing, email spoofing**.

**A4.** 💥 DoS comes from **one** source, so blocking that IP is easy. 💥💥 **DDoS** uses **thousands of bots** from many IPs — blocking one IP does nothing, and blocking all would also block **legitimate users**.

**A5.** 🔊 **Amplification** = a small request produces a **huge** response directed at a spoofed victim. Services: **DNS** (ANY queries) and **NTP** (monlist).

**A6.** 🔑 The attacker **steals the session token/cookie** and replays it, so the server treats the attacker as the **legitimate user** — full **impersonation** without the password.

**A7.** ⏰ The attacker records a **valid** message and **resends** it later. A **nonce** is a **one-time-use number**; the server rejects a message whose nonce was **already used**.

**A8.** 🔓 A **rogue AP** is an **unauthorised** access point on your network. An **evil twin** is a rogue AP that **mimics a legitimate hotspot's name (SSID)** to attract users.

## 📝 Level 2 Answers

**A9.** 📖 **Dictionary** tests a **wordlist of common passwords** against one account. 🗃️ **Credential stuffing** uses **real breached username/password pairs** from other sites. 🗃️ **Credential stuffing is more dangerous** because users **reuse passwords** — one breach can unlock many accounts.

**A10.**
| 🛡️ Pillar | Example |
|---|---|
| 🔐 Encrypt | 🔒 HTTPS on the bank site (stops sniffing) |
| 🔑 Authenticate | 📱 MFA on email login (stops credential attacks) |
| 🏗️ Segment | 🏗️ VLANs separating guest WiFi from servers |
| 📊 Monitor | 📊 SIEM alerting on failed-login spikes |

**A11.** 🔐 In **end-to-end encryption** only the **client and server** hold the keys; the attacker in the middle sees only **ciphertext**. If the attacker presents a **fake certificate**, **certificate validation fails** (not signed by a trusted CA / wrong hostname) and the **client aborts the connection** — MitM fails.

**A12.** 📶 The **4-way handshake** = ① Client→AP, ② AP→Client (ANonce), ③ Client→AP (SNonce + MIC), ④ AP→Client (MIC). The messages carry **encrypted material** that can be **offline tested**. An attacker captures the handshake, then **brute-forces/dictionary-attacks the PSK** with a GPU. **WPA3's SAE** prevents offline verification.

**A13.** 🏰 **Defence in depth** layers controls (policy, perimeter, data, host, network, monitoring) so that **if one layer fails, the next still protects**. A single firewall is insufficient because it cannot stop **phishing**, **credential attacks**, or **insider threats**.

**A14.** 😈 The attacker first sends **deauth** frames so the victim is **kicked off** the real AP, then runs an **evil twin** AP with the **same SSID and stronger signal**. The victim reconnects to the **attacker's AP**, and the attacker can **sniff, hijack sessions, or MitM**.

**A15.** 🦠 Malware (e.g., ransomware) spreads via **unpatched vulnerabilities** and enabled services. 🔧 **Patching** closes known holes; 🚪 **reducing attack surface** removes the **unused open ports** malware would otherwise exploit. 🔑 **Least privilege** limits the damage even if code runs.

## 📝 Level 3 Answers

**A16.** 🎯 The gap is **Identity + Awareness + Monitoring**:
- 🔑 **Authenticate** — enforce **MFA** so a phished password is not enough.
- 📚 **Awareness** — phishing simulation training + email filters (SPF/DKIM/DMARC).
- 📊 **Monitor** — alert on **impossible-travel logins** and credential-stuffing patterns.
- 🛡️ Also 🔐 encrypt and 🏗️ segment so a compromised account has limited reach.

**A17.** 🎭 Two hotspots with the **same SSID** = almost certainly an **evil twin** attack. ✅ The user should: 🔐 use a **VPN** on public WiFi, ✅ prefer **cellular data** or ask staff which network is official, ✅ disable **auto-join**, ✅ use **DoH** and never ignore certificate warnings.

**A18.** 🕵️ **Session hijacking** and ⏰ **replay** attacks. ✅ **Fix 1:** Serve the login page over **HTTPS with HSTS** (encrypted sessions + secure/HttpOnly cookies + short token expiry). ✅ **Fix 2:** Require **unique transaction IDs/nonces and timestamps**, rejecting duplicates server-side.

**A19.** 💀 **WEP** uses a **short, static, easily cracked key** and weak initialisation vectors — it can be broken in **minutes** even with captured packets. ✅ Replace with **WPA2-AES** or **WPA3** (WPA3's **SAE** resists offline dictionary attacks and provides **forward secrecy**).

**A20.** 🔐 This is a **brute-force / credential-stuffing** pattern (many IPs = **distributed**). 🛡️ **1) MFA** on all accounts, 🛡️ **2) rate limiting / progressive lockouts** per account and per IP, 📊 **3) geo/anomaly-based blocking + SIEM correlation**, 🔐 and **4) alerting** for immediate response.

## 📝 Level 4 Answers

**A21.**
```
   🏗️ University Segmentation Design
   ═══════════════════════════════════════════════════════════════════

   ┌──────────────┐      ┌──────────────┐      ┌──────────────┐
   │ VLAN 10      │      │ VLAN 20      │      │ VLAN 30      │
   │ 👥 Student   │      │ 🖥️ Server    │      │ 🧪 IoT Lab   │
   │    PCs       │      │    VLAN      │      │              │
   │ (802.1X)     │      │ (no student  │      │ (isolated!   │
   │              │      │  access)     │      │  no internet │
   └──────┬───────┘      └──────┬───────┘      └──────┬───────┘
          │                     │                     │
          └────────► 🔥 ◄───────┘                     │
             FW1: Student → Server: 443 only ✅        │
             FW2: IoT → Internet: blocked ❌            │
             FW3: Student → IoT: blocked ❌             │
          ───────────────────────────────────────────  │
          │              🌐 Internet (FW0) 🛡️          │
   ═══════════════════════════════════════════════════════════════════
```

**A22.**
```
   🆘 DDoS Response — FIRST 3 ACTIONS
   ═══════════════════════════════════════════════════════════════════
   ① ☁️ ENABLE upstream/cloud SCRUBBING (CDN/Anycast absorbs traffic!)
   ② 📊 IDENTIFY & confirm the attack (flow analysis, NDR, logs)
   ③ 📞 ENGAGE ISP / upstream provider for BGP blackholing + rate limit
   ═══════════════════════════════════════════════════════════════════

   🛡️ PREVENTIVE MEASURES (2)
   ① 📊 RATE LIMITING + load shedding at the edge (ingress/egress filtering!)
   ② 🏗️ SCALE OUT: CDN + Anycast + tested DR/failover site
   ═══════════════════════════════════════════════════════════════════
```

**A23.** 🏥 For a hospital:
- ✅ **WPA3-Enterprise** (802.1X) is best — **per-device certificates + centralised policy**, no shared PSK.
- ⚠️ **WPA2-Enterprise** is the fallback for old medical devices.
- 🚫 **Never** use **WEP/WPA-PSK** — a single stolen PSK exposes all devices.
- 💡 Also separate **medical devices (IoT)** into their own VLAN with **strict egress rules**, and monitor for rogue APs.

**A24.**
```
   🔗 WEEK 5 → WEEK 7 MAPPING
   ═══════════════════════════════════════════════════════════════════
   Week 5 Control         Week 7 Attack it stops
   ───────────────────────────────────────────────────────────────────
   🔥 Firewall rules       🎭 spoofing, 📶 rogue AP, 💥 DoS
   👁️ IDS/IPS (signature) 🎭 scanning, 🕵️ MitM indicators
   🛡️ IPS (inline block)   💥 DoS, 🕵️ sniffing attempts
   🏗️ DMZ                  🕵️ MitM on public services
   🚦 NAT/firewall         🎭 IP spoofing (egress filter!)
   📊 Logging              🕵️ detection of all of the above
   ═══════════════════════════════════════════════════════════════════
```

**A25.**
```
   🔗 ARP POISONING INCIDENT — STEP BY STEP
   ═══════════════════════════════════════════════════════════════════

   👁️ DETECT
   ├── 📊 Monitor: traffic volume to gateway MAC changed! ⚠️
   ├── 👁️ IDS/IPS alert: duplicate IP/MAC use, ARP flood!
   └── 🔍 Check: arp -a on hosts (MAC mismatch!)

   📦 CONTAIN
   ├── 🚫 Enable DAI + DHCP snooping on switches!
   ├── 🚧 802.1X / port security (1 MAC per port!)
   └── 🔒 Static ARP for gateway (critical hosts)

   🔧 RESPOND
   ├── 🧹 Identify attacker port/NAC logs!
   ├── 🔑 Change credentials, invalidate sessions (W5 — key mgmt!)
   └── 🔄 Forensics: capture evidence, review NTP/DNS/logs

   🔄 RECOVER
   ├── 🧹 Clear ARP caches (flush!) on all hosts
   ├── ✅ Verify legitimate MAC mappings restored
   └── 📊 Tighten baseline monitoring + documentation
   ═══════════════════════════════════════════════════════════════════
```

---

# Part 21: 🗺️ Week 7 Progress Summary

> ### 🎯 **මුළු Week 7 එකම එක නැලකිල්ලක! — හැමකම ඉගෙනගත්තා!**

```
   🗺️ WEEK 7 COMPLETE — NETWORK ATTACKS & MITIGATION
   ═══════════════════════════════════════════════════════════════════

   ✅ Part  1-2  📖 Recap + threat landscape
   ✅ Part  3     🎭 Passive vs active
   ✅ Part  4     🔎 Reconnaissance & port scanning
   ✅ Part  5     🕵️ Sniffing / eavesdropping
   ✅ Part  6     🎭 Spoofing & ARP poisoning
   ✅ Part  7     🕵️ Man-in-the-middle
   ✅ Part  8     💥 DoS / DDoS / amplification
   ✅ Part  9     🌐 DNS & session attacks
   ✅ Part 10     🔑 Password attacks
   ✅ Part 11     📶 Wireless attacks
   ✅ Part 12     🛡️ 4 mitigation pillars
   ✅ Part 13     🔐 Encryption in transit
   ✅ Part 14     🌐 Network controls
   ✅ Part 15     🔧 Hardening & monitoring
   ✅ Part 16     🏰 Defence in depth
   ✅ Part 17     📋 Master table
   ✅ Part 18     🎯 Key takeaways
   ✅ Part 19     ❓ Questions
   ✅ Part 20     ✅ Answers
   ✅ Part 21     🗺️ Progress summary
   ═══════════════════════════════════════════════════════════════════
```

| 🗓️ Week | 🟢 Topic | 🛡️ Status |
|---|---|---|
| 📅 Week 1 | 🎯 Introduction to Information Security | ✅ Done |
| 📅 Week 2 | 🔒 Physical Security | ✅ Done |
| 📅 Week 3 | 🔐 Cryptography Concepts | ✅ Done |
| 📅 Week 4 | 🚪 Access Control Mechanisms | ✅ Done |
| 📅 Week 5 | 🔥 Firewalls, IDS/IPS | ✅ Done |
| 📅 Week 6 | 🦠 Malicious Software & Mitigation | ✅ Done |
| 📅 Week 7 | 🌐 Network Attacks & Mitigation | ✅ **Complete!** |
| 📅 Week 8.1 | 🔐 Cryptographic Protocols | ⏭️ Next! |
| 📅 Week 8.2 | 🏛️ Network Security Protocols | 📋 Pending |
| 📅 Week 9 | 🌍 VPNs | 📋 Pending |
| 📅 Week 10 | 🛡️ Security Operations | 📋 Pending |
| 📅 Week 11 | 🏢 Risk Management | 📋 Pending |

---

# Part 22: 👀 Week 8.1 Preview — Cryptographic Protocols

> ### 🟢 **Next week — ආයතනයේම continue! Week 8.1 බලමු!**

```
   👀 WEEK 8.1 PREVIEW — CRYPTOGRAPHIC PROTOCOLS
   ═══════════════════════════════════════════════════════════════════

   📅 Week 7 එකේ ඉගෙනගත්ත: attacks & how to MITIGATE them
   📅 Week 8.1 එකේ: ඒ MITIGATIONS කොහොමද WORK කරන්නේ! 🔐
   ═══════════════════════════════════════════════════════════════════

   🔮 EXPECTED TOPICS (Course outline අනුව!):
   ├── 🔐 SSH (Secure Shell)
   ├── 📧 S/MIME (Secure/Multipurpose Internet Mail Extensions)
   ├── 🌐 TLS/SSL (Transport Layer Security)
   ├── 🔑 Kerberos (authentication!)
   ├── 🪟 IPsec (network layer!)
   └── 🔗 Kerberos, PGP, S/MIME...
│
│
│   🔗 WEEK 3 → WEEK 7 → WEEK 8.1 CONNECTION:
│    ═══════════════════════════════════════════════════════════════════
│
│    📅 Week 3: 🔐 Cryptography fundamentals (algorithms, keys, hashes)
│            ↓
│    📅 Week 7: 🌐 Network attacks + 🔐 TLS/VPN/IPsec/SSH as MITIGATIONS
│            ↓
│    📅 Week 8.1: 🔐 HOW these protocols use Week 3's cryptography
│
│    💡 "Week 3 = tools 🔧, Week 7 = threats 😈, Week 8.1 = how they're used 🔐"
│    ═══════════════════════════════════════════════════════════════════
│
│
│   🎯 WEEK 8.1 LEARNING OUTCOMES:
│    ═══════════════════════════════════════════════════════════════════
│   ├── ✅ Explain how **SSH** provides secure remote access
│   ├── ✅ Describe **S/MIME** for secure email
│   ├── ✅ Explain **TLS/SSL** handshake (from Week 7's MitM defence!)
│   ├── ✅ Describe **Kerberos** authentication (tickets, KDC, TGT!)
│   ├── ✅ Explain **IPsec** (transport vs tunnel mode)
│   └── ✅ Compare these protocols by layer, purpose, and use
│
│
│   💬 "See you in Week 8.1! 👋"
│    ═══════════════════════════════════════════════════════════════════
> ```

---

> ### 🎉 **Week 7 COMPLETE! 🎉**
>
> **ඔබ දැන්තම ඉඳලා ඉගෙනගත්තා:**
>
> 🌐 Network attacks (sniffing, spoofing, MitM, DoS, DNS, session, password, wireless)
> 🛡️ සහ mitigations (encryption, authentication, segmentation, monitoring)
> 🏰 Defence in depth
> 📋 Attack → mitigation mapping
> ❓ 25 questions + ✅ full answers
>
> 🚀 **Ready for Week 8.1 — Cryptographic Protocols! 🔐**
