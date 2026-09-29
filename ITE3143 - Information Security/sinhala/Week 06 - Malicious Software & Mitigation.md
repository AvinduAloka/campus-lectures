# Week 06 - Malicious Software & Mitigation (අනතුරුකම් මෘදුකාංගය සහ එහි මුදන්‍යය)

> **ITE3143 – Information Security** | Lecture 6: Malicious Software & Mitigation | **Dr. Sunimal Rathnayake** | 24 slides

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
| 1 | 🔁 **Recap** | cryptography, access control, **network defences** |
| 2 | 🦠 **Malware** | ඒක **මොකක්ද** + කොහොමද **spread** වෙන්නේ |
| 3 | 🦠 **Types** | viruses, worms, trojans, **ransomware** සහ තවත් |
| 4 | 🔄 **Behaviour** | attack එකක් කොහොමද **unfolds** වෙන්නේ — **lifecycle** |
| 5 | 🛡️ **Mitigation** | **prevention, detection, recovery** |
| 6 | 🎯 **Wrap-up** | best practices + key takeaways |

---

# Part 1: 🔁 Recap — පෙර සති 3 කොටුපලද?

```
   🔁 RECAP — ඔබ ඉගෙනගත්තා මේ කොටස් 3ක්!
   ═══════════════════════════════════════════════════════════

   ┌──────────────────────────────────────────────────────┐
   │ 🔑 WEEK 3 — CRYPTOGRAPHY CONCEPTS                   │
   │ 🔐 Symmetric (AES) | 🔑 Asymmetric (RSA/ECC)        │
   │ #️⃣ Hashing (SHA-256) | ✍️ Digital signatures        │
   │ 🏛️ Kerckhoffs: security = key, not secret algorithm │
   └──────────────────────────────────────────────────────┘
                          │
                          ▼
   ┌──────────────────────────────────────────────────────┐
   │ 🚪 WEEK 4 — ACCESS CONTROL MECHANISMS               │
   │ 🧱 IAAA | 📂 DAC | 🏷️ MAC | 👥 RBAC | 🧬 ABAC      │
   │ 🔒 Least privilege | 🛡️ Defence in depth            │
   └──────────────────────────────────────────────────────┘
                          │
                          ▼
   ┌──────────────────────────────────────────────────────┐
   │ 🔥 WEEK 5 — FIREWALLS, IDS & IPS                    │
   │ 📦 Packet Filter | 🧠 Stateful | 🔍 Proxy | 🌟 NGFW   │
   │ 🏗️ DMZ | 👁️ IDS (alert) | 🛡️ IPS (block)          │
   │ 🛡️ Defence in depth: "no single device suffices!"   │
   └──────────────────────────────────────────────────────┘
                          │
                          ▼
   ╔══════════════════════════════════════════════════════╗
   ║ 🦠 WEEK 6 — MALICIOUS SOFTWARE & MITIGATION         ║
   ║ "ඔබේ machine එක **ඇතුළට** malware එකක් එනවා!" 🦠 ║
   ╚══════════════════════════════════════════════════════╝
```

> ### 🟣 **ඉතාමත් වැදගතියක් — Week 5 → Week 6 bridge!**
> ```
>    🦠 RANSOMWARE EMAIL ATTACK — ඔබේ firewall එකට ලැබුණු challenge!
>    ══════════════════════════════════════════════════════════════
>
>    😈 Attacker  →  👤 **Nimal**  →  💻 Nimal's laptop
>         │              │                 ▲
>         │    📧 Phishing email            │ 😱 "Invoice.pdf.exe"
>         │    "🏦 Urgent: Bank notice!"  ───┼──▶ 👤 Clicks!
>         │                                  │
>         ▼                                  ▼
>    📧 Email goes to nimal@uom.lk      🔥 FIREWALL: "Port 25?
>                                          ✅ ALLOWED!" (outbound)
>                                                │
>                                                ▼
>                                          💻 Malware installed!
>                                          🦠 Ransomware runs!
>                                          🔐 All files ENCRYPTED!
>                                          💰 "Pay 1 BTC or lose
>                                              everything!" 😱
>
>    🎓 LESSON (Week 5): 🔥 Firewall එක traffic block කරනවා — ඒත්
>       **allowed traffic ඇතුළේ එන malware** block කරන්න බැහැ! 🔴
>       👉 ඒ නිසා **Week 6 — Malware mitigation** ඕන! 🛡️
> ══════════════════════════════════════════════════════════════
> ```

---

# Part 2: 🦠 What Is Malware?

> ### 🔴 **"Malware: malicious software built to HARM, STEAL, or TAKE CONTROL."**
> ### **"ඔබට **ඔබේ කරන්නට නැති** දේ කරන **අනතුරුකම් මෘදුකාංගයක්**!"**

```
   🦠 MALWARE — අර්ථය එක ප්‍රශ්න 4කින්!
   ═══════════════════════════════════════════════════════════════════

   🔴 Q1: ඒක කුමක්ද?        → 💻 Software එකක්!
   🔴 Q2: කොටස 3ක්?
         ├── 💀 HARM — ඔබේ system එකට ඔබ්බන හානිය!
         ├── 💰 STEAL — ඔබේ data/passwords ගන්නවා!
         └── 🎮 TAKE CONTROL — ඔබේ machine එක පාලනය කරනවා!
   ═══════════════════════════════════════════════════════════════════
```

| 🟢 කොටස | අර්ථය (Source අනුව) | උදාහරණය |
|---|---|---|
| 🎯 **Goals** | 💰 steal data, 💸 extort money, 🕵️ spy, 🎮 hijack resources | 😈 passwords ගන්නවා, webcam record, CPU hijack crypto mine! |
| 📦 **Delivery** | 📧 email, ⬇️ downloads, 💾 removable media, 🌐 network exploits | 🦠 "Free PDF!" ⬇️, infected USB 🔌 |
| 👤 **Human factor** | 😰 **most infections begin with a USER ACTION!** | 👆 click, download, plug-in drive! |
| 🔄 **Evolving** | 🆕 **new variants APPEAR DAILY** — ❌ no single defence perfect! | 📅 දෛනකට **400,000+** new malware samples! 😱 |

## 2.1 🔴 The HUMAN Factor — ඉතාමත් වැදගත්!

> ### 🔴 **"Human factor: MOST infections BEGIN with a USER ACTION."**
> ### **"ගොඩක් infections **ඔබගේ click** එකකින් පටන් ගන්නවා!"** 👆😰

```
   🔴 WHY "HUMAN FACTOR" SO IMPORTANT
   ═══════════════════════════════════════════════════════════════════

   😰 ඔබ තමයි malware ඇතුළට ගන්න **cheapest** මාවත!

   😈 Hacker එකට ඕන:  💰 $0 (user action! social engineering!)
   😈 Hacker එකට නොමිලේ:  🦠 Malware exploit code!
   😈 Hacker එකට නොමිලේ:  📧 Phishing email templates!

   😱 vs. Technical attack:
   🔥 Firewall bypass: 💰💰💰 ලොකු cost! 🔧 complex!
   👆 Phishing click:   💰 $0 + 😇 5 seconds! 🎯

   ═══════════════════════════════════════════════════════════════════
   🎓 ඉතින් 👤 **USER AWARENESS = FRONTLINE DEFENCE!** 🛡️
   ═══════════════════════════════════════════════════════════════════
```

> 🟣 **ප්‍රසිද්ධ උදාහරණ — ඇත්තතන්ම වුණ දේ:**
> ```
>    🦠 2020 COVID vaccines trial — 🧬 AstraZeneca/Oxford research center hack!
>       😈 Russian hackers (APT, see later!) — 🔬 vaccine research **steal**!
>       😈 ransomware එක encrypt කරලා **extort** කළා!
>       🏥 Hospital vaccine records encrypt! 😱
>       💡 **Email + user action = entry!** 👆
>
>    🦠 COVID "work from home" era:
>       💻 Employees remote access → 🔥 firewall exposure ↑↑
>       📧 **Phishing volume ගොඩක් වැඩි වුණා!** 📈 (FBI: 800% increase!)
>       🦠 Emotet, TrickBot, Ryuk — 🆕 "new variants" daily!
>    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"Malware: malicious software built to **harm, steal, or take control**."*
> 🔴 *"Goals: **steal data, extort money, spy, or hijack resources**."*
> 🔴 *"Delivery: **email, downloads, removable media, or network exploits**."*
> 🔴 *"Human factor: **most infections begin with a user action**."*
> 🔴 *"Evolving: new variants appear **daily** — **no single defence is perfect**."*

---

# Part 3: 📬 How Malware Spreads — Delivery Vectors

> ### 🔴 **"Malware needs a WAY IN — most infections start with a USER ACTION."**
> ### 🔵 **"A click, a download, or a plugged-in drive is ALL IT TAKES to get in!"**

```
   📬 HOW MALWARE SPREADS — 4 PATHS!
   ═══════════════════════════════════════════════════════════════════

              ┌──────────────────────┐
              │   😈 SOURCES OF      │
              │   MALWARE           │
              └──────────┬───────────┘
                         │
         ┌───────────────┼───────────────┬───────────────┐
         │               │               │               │
         ▼               ▼               ▼               ▼
   ┌──────────┐   ┌──────────┐   ┌──────────────┐  ┌───────────┐
   │ 📧       │   │ ⬇️       │   │ 💾           │  │ 🌐        │
   │ Phishing │   │ Malicious│   │ Infected     │  │ Network   │
   │ email    │   │ download │   │ USB drive    │  │ exploit   │
   └────┬─────┘   └────┬─────┘   └──────┬───────┘  └─────┬─────┘
        │              │                │                │
        │ 📧 "Bank     │ ⬇️ "Free       │ 🔌 Plug in    │ 🐛 Vuln    │
        │ notice!       │ PDF reader!"  │ drive         │ exploit!   │
        │ Click!"       │ Run it!"      │ Autorun!      │ No click   │
        │              │              │               │ needed! 😱│
        └──────┬───────┴──────┬───────┴───────┬───────┘
               │              │               │
               └──────────────┼───────────────┘
                              │
                              ▼
                    ┌───────────────────────┐
                    │  💻 VICTIM DEVICE     │
                    │  "gets INFECTED" 😱   │
                    │                       │
                    │  🦠 Malware installed! │
                    │  🔄 Runs on startup   │
                    │  📡 Phone home to C2  │
                    │  💀 Damage begins!    │
                    └───────────────────────┘

   🔴 "A click, a download, or a plugged-in drive is ALL IT TAKES!"
   ═══════════════════════════════════════════════════════════════════
```

| 🟢 Vector | කොහොමද? | ඔබගේ action ඕනද? | උදාහරණය |
|---|---|---|---|
| 📧 **Phishing email** | 🎣 බතලක් ලෙස එන ලියුම | ✅ **ඕන** — click කරනවා | "🏦 Your account suspended! Click here!" |
| ⬇️ **Malicious download** | 🌐 website එකකින් fake software | ✅ **ඕන** — install කරනවා | "🆓 Free Photoshop! Download!" |
| 💾 **Infected USB** | 🔌 USB drive plug කරනවා | ✅ **ඕන** — plug කරනවා | 🏫 ඔබේ friend ගේ pen drive! |
| 🌐 **Network exploit** | 🐛 vulnerability exploit කරනවා | ❌ **ඕන නැත!!** 😱 | 🐛 EternalBlue → WannaCry! |

> 🔴 **"Network exploit" එක — ඔබේ ඇස් පියවන තැන!**
> ```
>    📧 ✉️  ✉️  ✉️  ✉️  ✉️  ✉️
>    👆👆👆👆👆👆   →  3 න් 3ම click කළා! 😱
>    🦠 → 💻 laptop ඔබේ! 💀
>
>    🐛 Network exploit (❌ ඔබේ action නැත!):
>    🌍 Internet → 🔥 Firewall: pass ✓ (legit traffic!)
>                 → 🐛 exploit: 💻 ඔබේ laptop OVER THE WIRE!
>                 → 🦠 WannaCry installed AUTOMATICALLY! 😱
>    💡 ඒ නිසා **PATCHING** critical! 🔐
> ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **ප්‍රසිබල දැක්මපු real attacks:**
> - 🦠 **NotPetya (2017)** — 🇺🇦 Ukraine power grid + 🏥 hospitals + 💼 Maersk shipping! 📦 ($10bn damage!)
> - 🦠 **WannaCry (2017)** — 200,000+ systems worldwide! 🌍 NHS hospitals! 🏥
> - 📧 **Emotet** — 4 million+ infected PCs, used as **botnet** for DDoS! 🌍
> - 💾 **BadUSB** — USB drive එකක chip එකක් keyboard ලෙස act කරනවා! 🔌 (no click needed!)
> - 🕸️ **Stuxnet** — 🏭 nuclear power plant centrifuge computers! ☢️ (worm එකක්!)

---

# Part 4: 🦠 Types of Malware — ලොකු සටහන

> ### 🟢 **"Virus — attaches to files. Worm — self-spreading. Trojan — disguised program. Ransomware — encrypts for money."**

```
   🦠 TYPES OF MALWARE — 4 MAIN (Slide එකේ!)
   ═══════════════════════════════════════════════════════════════════

   🦠🦠🦠 ALL MALWARE
      │
      ├── 🦠 SELF-REPLICATING (ගමන් ගමන් පුපුරන ඒවා)
      │      ├── 🦠 VIRUS   — file එකකට ATTACH (trigger ඕන!)
      │      └── 🐛 WORM    — STANDALONE, self-spread!
      │
      ├── 🎭 DISGUISED (බොරු ඇඳගෙන එන ඒවා)
      │      └── 🐴 TROJAN   — useful ලෙස DISGUISED!
      │
      ├── 💰 DESTRUCTIVE (ඔබේ data අඳුරු කරන ඒවා)
      │      └── 🔐 RANSOMWARE — encrypt + extort!
      │
      └── 🕵️/🤖 STEALTHY (නිහ෬දැකිය යන ඒවා)
             ├── 🕵️ SPYWARE, ⌨️ KEYLOGGER, 📢 ADWARE
             ├── 🎭 ROOTKIT, 🚪 BACKDOOR
             ├── 🤖 BOTNET
             └── 💣 LOGIC BOMB, 👻 FILELESS, 🎯 APT, 🗑️ PUP
   ═══════════════════════════════════════════════════════════════════
```

---

# Part 5: 🦠 Viruses — File එකකට ඇතුළු!

> ### 🔴 **"Attaches to a HOST: embeds itself INSIDE a file or program."**
> ### 🔴 **"Needs a TRIGGER: runs only when the user OPENS the infected file."**
> ### 🔵 **"Self-replicates: COPIES ITSELF into other files."**
> ### 🔵 **"Payload: may CORRUPT, DELETE, or STEAL data."**

```
   🦠 VIRUS — THE PARASITE! 🧬
   ═══════════════════════════════════════════════════════════════════

   🧬 "බිමගිලියක ජීවීන් — cell එකකට attach, cell එකක් ඇතුළේ multiply!"
   ═══════════════════════════════════════════════════════════════════

   ✅ CLEAN FILE              🦠 INFECTED FILE
   ┌──────────────┐          ┌──────────────────────────────┐
   │ .docx        │          │ .docx  🦠🦠🦠 .docx            │
   │              │   ───►   │ ████│Hello│████World│████│   │
   │ Hello        │          │  ↑   └──────┘  ↑     └─────┘  │
   │ World        │          │  │    virus     │  virus code  │
   │              │          │  │    code 1     │  (copied!)   │
   └──────────────┘          └──────────────────────────────┘
                              👆 virus code එක 2 පාරක්!

   🔄 4 FEATURES:
   ═══════════════════════════════════════════════════════════════════

   ① 🔴 ATTACHES to a HOST file
   ─────────────────────────────
   📄 clean.docx  ──▶  📄🦠 infected.docx
   🧬 virus එක file එකක් **ඇතුළේ** hide! 🫥

   ② 🔴 NEEDS a TRIGGER (user action!)
   ─────────────────────────────
   📄 infected.docx exists → 😴 Nothing happens! (sleeping 🛌)
   👆👆 User OPENS the file  → 💥 VIRUS ACTIVATES! 💥
   🎬 analogy: 💣 **Time bomb** — tick... tick... BOOM!

   ③ 🔵 SELF-REPLICATES
   ─────────────────────────────
   💾 infected.docx → 📄 infected2.docx
   💾 infected.docx → 📄 infected3.docx
   💾 infected.docx → 📄 infected4.docx
   🔄 "ඒකම උපුරනය කරනවා!"

   ④ 🔵 PAYLOAD (the damage!)
   ─────────────────────────────
   💀 Corrupt data — 📄 file එක damage!
   💀 Delete data — 📄 file එක DELETE!
   💀 Steal data   — 🔑 passwords exfiltrate!
   🦠 Worm function — 🔄 network එකට spread!
   ═══════════════════════════════════════════════════════════════════
```

## 5.1 🧪 Virus Real Example

```
   👤 Nimal: 📧 Email එකක් ලැබෙනවා
   ┌──────────────────────────────────────────────────┐
   │ 📧 From: accounts@bank-lk-alerts.com             │
   │ Subject: URGENT: Your account is suspended!       │
   │                                                  │
   │ Dear Customer, your account has been suspended.  │
   │ Click here to verify: [Download_Statement.exe]   │
   └──────────────────────────────────────────────────┘
              │
              ▼
   👆 Nimal clicks! (👤 **USER ACTION** = 🔴 human factor!)
              │
              ▼
   💻 "Statement.exe" එක RUN වෙනවා — 🦠 VIRUS INSTALLED!
              │
              ▼
   🔄 Virus replicates: 📄 Word.docx 🦠 → 📄 Excel.xlsx 🦠
   🔄 Virus replicates: 🖼️ Photo.jpg 🦠 (jpg එකට append!)
              │
              ▼
   💀 PAYLOAD: 🎲 Documents corrupt! 🎲 Excel formulas broken!
   📡 "phone home" — 😈 attacker ට ඔබේ IP දැනුණා!
   ═══════════════════════════════════════════════════════════════════
```

> 🟣 **ප්‍රසිද්ධ උදාහරණ — කීයද ඔබට මතක තියෙනවද?**
> - 🦠 **"ILOVEYOU" virus (2000)** — 💌 email subject: "ILOVEYOU" — 😱 **10 million computers** ගත්තා! Philippines ඉඳන්! ($5-10bn damage) 💀
> - 🦠 **"Melissa" (1999)** — 📧 MS Word macro virus — 📧 **1 million** emails!
> - 🦠 **"Chernobyl" (CIH) (1998)** — 💥 destroys computer **firmware**! 😱
> - 🦠 **COVID-era macro viruses** — 📄 "invoice.docm" with malicious macro! 🦠

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"**Attaches to a host**: embeds itself inside a file or program."*
> 🔴 *"**Needs a trigger**: runs only when the user **opens** the infected file."*
> 🔵 *"**Self-replicates**: copies itself into other files."*
> 🔵 *"**Payload**: may **corrupt, delete, or steal** data."*

> 🎓 **🎯 Exam Tip — Virus එකක 4 keywords!**
> ```
>    🦠 VIRUS = 🧬 HOST file + 👆 TRIGGER + 🔄 REPLICATE + 💀 PAYLOAD
> ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 6: 🐛 Worms — Standalone & Self-Spreading!

> ### 🔴 **"Standalone: a SELF-CONTAINED program — NO host file needed."**
> ### 🔴 **"Spreads itself: MOVES ACROSS NETWORKS AUTOMATICALLY."**
> ### 🔴 **"Exploits FLAWS: uses UNPATCHED VULNERABILITIES to HOP machine to machine."**
> ### 🔵 **"Impact: can spread WORLDWIDE in MINUTES and CLOG networks."**

```
   🐛 WORM — THE SELF-REPLICATING NETWORK PEST! 🪱
   ═══════════════════════════════════════════════════════════════════

   🎯 "Virus එකක file එකකට ඇතුළු වෙනවා — Worm එක ගමන් ගමන් යනවා!"
   ═══════════════════════════════════════════════════════════════════

   🐛 WORM එකක 4 ගුණ (Source අනුව!):
   ───────────────────────────────────────────
   ① 🟢 STANDALONE — self-contained! 😎
      🦠 Worm එක EXE එකක්! (.exe, .dll, script)
      ❌ "host file" එකකට ATTACH වෙන්නේ නැත!
      🧬 analogy: 🦠 Virus = 🪱 parasite (host ඕන!)
                    🐛 Worm  = 🐜 free-living (ඒකම ඉන්න පුළුවන්!)

   ② 🔴 SPREADS ITSELF (AUTOMATICALLY!)
      📡 එයම **networks පුරාම** automatically move!
      👆 **කවුරු හරි click කරන්න ඕන නැත!** 😱
      🦠 "Fiji worm 2003" — 📧 emails sent **automatically** by infected PC!

   ③ 🔴 EXPLOITS FLAWS (unpatched vulns!)
      🐛 Known vulnerability **exploit** කරනවා!
      🔓 **Unpatched** systems → 🪱 machine-to-machine hop!
      🐛 MS08-067 (SMB) → 💀 WannaCry/NotPetya!

   ④ 🔵 IMPACT — WORLDWIDE IN MINUTES!
      🌍 **මිනිටු** ඇතුළත ලෝකය පුරාම!
      🌊 **Network CLOG!** 🐌 (traffic ගොඩක් → service නැත!)
      💀 Businesses DOWN! 🏥 Hospitals! 🏦 Banks!
   ═══════════════════════════════════════════════════════════════════
```

## 6.1 🕸️ WORM එකක ප්‍රචකණය — ඔබේ Lecture එකේ worm architecture!

```
   🐛 HOW A WORM SPREADS — Machine-to-Machine!
   ═══════════════════════════════════════════════════════════════════

   🦠 PC-A infected!        💻 PC-A (victim 1)
   ║ "Scan for vulns..."
   ║ 🔍 Finds PC-B open SMB 445, unpatched!
   ║ 🐛 Exploits MS08-067!
   ║ 📤 Sends worm copy + launches it!
   ║
   ▼
   💻 PC-B infected!        💻 PC-B (victim 2)  ← 🦠 දැන් එයම scan!
   ║ "Scan for vulns..."
   ║ 🔍 Finds PC-C!
   ║ 🐛 Exploits!
   ║
   ▼
   💻 PC-C infected!        💻 PC-B (victim 3)  ← 🦠 මේකත්!
   ║ "Scan..."
   ║
   ▼
   ... 🌍 NETWORK පුරාම!
   ═══════════════════════════════════════════════════════════════════

   ⏱️ TIMELINE: MINUTES to HOURS!
   ┌────────────────────────────────────────────────┐
   │ 0 min   → 1 host infected                       │
   │ 5 min   → 10 hosts                              │
   │ 15 min  → 100 hosts                             │
   │ 30 min  → 1,000 hosts  😱                       │
   │ 1 hour  → 10,000 hosts 💀                       │
   │ 2 hours → 200,000+ hosts (WannaCry!) 🌍         │
   └────────────────────────────────────────────────┘
   ═══════════════════════════════════════════════════════════════════
```

> ### 🔴 **"CLOG NETWORKS" — Worm එකකින් network එකට මොකද වෙන්නේ?**
> ```
>    😈 Worm එක replicate වෙද්දි ගොඩක් network traffic! 📡
>
>    📊 NORMAL: ────── (small traffic)
>    📊 INFECTED: ██████████████████████████████ (FLOODED!)
>
>    🐌 Network එක CLOG! Users can't work!
>    📧 Email slow! 💸 Payment sites down! 🏦
>    🏥 Hospital systems slow! 🏥 (!!!) 
>
>    💡 "I LOVE YOU" worm (2000):
>       🌍 10 million computers 💻
>       📧 Servers OVERLOADED (millions of emails!)
>       💰 $5-10 BILLION damage! 💀
>    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"**Standalone**: a self-contained program — **no host file needed**."*
> 🔴 *"**Spreads itself**: moves across networks **automatically**."*
> 🔴 *"**Exploits flaws**: uses **unpatched vulnerabilities** to hop machine to machine."*
> 🔵 *"**Impact**: can spread **worldwide in minutes** and **clog networks**."*

> 🟣 **ප්‍රසිද්ධ උදාහරණ — Famous Worms!**
> | 🐛 Worm | 📅 කවදාද? | 💥 Impact |
> |---|---|---|
> | **ILOVEYOU** | 2000 | 📧 10M+ computers, $5-10bn 💀 |
> | **Code Red** | 2001 | 🌍 700,000 servers in HOURS! |
> | **Slammer** | 2003 | 🐌 Internet **clogged** (!!), unpatched MS SQL |
> | **Conficker** | 2008 | 💻 10M+ computers, 🎯 military networks! |
> | **WannaCry** | 2017 | 🌍 200,000+ systems, 🏥 NHS! |
> | **NotPetya** | 2017 | 💰 **$10bn** (Maersk, Merck!) |

> 🟢 **Virus vs Worm — ඉක්මනින් වෙනස! 🎯**
> ```
>    🦠 VIRUS              🐛 WORM
>    ═══════════          ═══════════
>    🧬 Attaches host 🗄️  📦 Standalone 📦
>    👆 Needs user      👆❌ **No user!** automatic!
>    🔄 Replicates     🔄 Spreads itself!
>    🖥️→🖥️ file copy    🖥️→🌐→🖥️ network exploit!
>    🐌 Slow           🐛 **FAST!** ⏱️ minutes!
> ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 7: 🐴 Trojan Horses — බොරු ඇඳගලා!

> ### 🔴 **"Disguised: looks like USEFUL or LEGITIMATE software."**
> ### 🔴 **"Tricks the user: relies on the victim INSTALLING it."**
> ### 🔵 **"Opens a BACKDOOR: gives attackers REMOTE ACCESS."**
> ### 🔵 **"No self-spread: does NOT replicate on its own."**

```
   🐴 TROJAN HORSE — THE DISGUISED DANGER!
   ═══════════════════════════════════════════════════════════════════

   🏛️ Greek Story (කවදාද?):
   ─────────────────────────────────────
   😈 Greeks ඔබගේ **city එකට** attack කරන්න ආවා!
   🐴 ඔවුන් **ලොකු අලුත් wooden horse** එකක් එළිමත් තුළටම
      ගෙනාව! 🐴 City එකට ඇතුළු කළා!
      🗡️ ඒත් **ඇතුළේ ගිය soldier 30ක් සැඟවුණා!** 😈
      🌙 රාත්‍රියේ දොරු **අරින්ගෙන** ඔබගේ city එක ගත්තා! 💀
   ═══════════════════════════════════════════════════════════════════

   🐴 DIGITAL TROJAN — අදත් එකම කතාව!
   ═══════════════════════════════════════════════════════════════════

   🎁 "Free Game! Full version FREE! Download NOW!"
       │
       │  👆 User DOWNLOADS + INSTALLS (trust! 🤝)
       ▼
   📦 "EpicGame_v2_setup.exe"  ← 🐴 **Trojan horse!**
       │
       ├── 💾 Installs (seemingly) the game ✅
       ├── 📦 Contains: 🎮 Game (works fine!)
       └── 🎁 HIDDEN EXTRA: 🦠 Malicious payload! 😈
              ├── 🚪 Backdoor installed!
              ├── 🔑 Keylogger running!
              ├── 📡 C2 connection (phone home!)
              └── 💰 Crypto miner (CPU hijack!)

   ⚠️ Trojan ගේ 4 features:
   ═══════════════════════════════════════════════════════════════════
   ① 🔴 DISGUISED — "useful or legitimate software ලෙස පෙනේ!"
   ② 🔴 TRICKS THE USER — "victim install කරන්න රඳා පවතී! 👆"
   ③ 🔵 OPENS A BACKDOOR — "attackers ට REMOTE ACCESS! 🚪"
   ④ 🔵 NO SELF-SPREAD — "එය පමණක් පුපුරන්නේ නැත! 🐴"
   ═══════════════════════════════════════════════════════════════════
```

## 7.1 🦠 Trojan Real Examples

| 🐴 Trojan | 🎭 Disguise | 💀 Actual Purpose |
|---|---|---|
| 🦠 **AgentTesla** | 📧 "Email client" | 🔑 **Keylogger** + credentials steal! |
| 🐴 **Emotet** | 📄 "Invoice.doc" macro | 🤖 **Botnet** recruitment! |
| 🐴 **Agent** | 🖥️ "Remote admin tool" | 🚪 **Full remote control!** |
| 🦠 **Zeus/Zbot** | 🏦 "Banking app" | 💰 **Bank credentials** steal! |
| 🎮 **Crack/Keygen** | 🎮 "Game activator" | 🚪 Backdoor + miner! 💰 |
| 📥 **Fake installer** | "Free PDF converter" | 🔑 Passwords steal! |

> 🟣 **ඔබට මතක තියෙන "Trojan in daily life":**
> ```
>    🎮 "PUBG Mobile hack/APK" download කරලා ද? 😈
>       🐴 App install කරලා **game** එක ගහනවා (works! 🎮)
>       💀 ඒත්: 📱 contacts ගන්නවා! 📷 camera ON! 🎤 mic ON!
>       💰 Crypto mining! 📊 Battery drain! 🪫
>       ⚠️ "cracked apps = Trojan ඉන්න පුළුවන්!" 🔴
>
>    📥 "Adobe Acrobat free download" — 🌐 pirate site!
>       🐴 ඒක Trojan එකක්! 🚫 Real Adobe නෙමෙයි!
>
>    🆓 "Free software" — 🌐 "Cracks" sites!
>       🐴 90% malicious! 🦠 (install කරන්න එපා!)
│
>    ═══════════════════════════════════════════════════════════════════
>    🎓 RULE: 🟢 ඔබේ ජීවිතයේ RULE එකක්:
>       "🔒 අපේ software **official source** එකෙන් විතරයි!"
>          🦠 Cracked/pirated apps = 🚫 Trojan පිරිමිණුම් බහ ගනී!
>    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"**Disguised**: looks like useful or legitimate software."*
> 🔴 *"**Tricks the user**: relies on the victim **installing** it."*
> 🔵 *"**Opens a backdoor**: gives attackers **remote access**."*
> 🔵 *"**No self-spread**: does not replicate on its own."*

---

# Part 8: 🦠 vs 🐛 vs 🐴 — Comparison

> ### 🟢 **"Virus vs. Worm vs. Trojan" — ඔබේ Lecture එකේ 4x4 Table!**

```
   🦠 VIRUS        🐛 WORM        🐴 TROJAN
   ═══════════     ═══════════    ═══════════
   🧬 Attaches     📦 Standalone  🎭 Disguised
      host file       program       as useful
   👆 Needs user   👆❌ Spreads   👆 Tricks user
      to run it       by itself      into it
   🔄 Self-        🔄 Exploits   🔄 Does NOT
      replicates     network       self-replicate
   💀 Corrupts/    🌊 Clogs       🚪 Opens a
      deletes data  networks fast  backdoor
   ═══════════     ═══════════    ═══════════
```

| 🔍 Criteria | 🦠 **Virus** | 🐛 **Worm** | 🐴 **Trojan** |
|---|---|---|---|
| **එක වාක්‍යයෙන්** | **"attaches to files"** | **"self-spreading"** | **"disguised program"** |
| **Structure** | 🧬 **Host file එකකට attach!** | 📦 **Standalone!** (self-contained) | 🎭 **Disguised** as useful |
| **Spread** | 🔄 Files තුළ **copy** (replicate) | 🔄 **ඒකම ඔයාට!** automatically | ❌ **ඔබව trick** කරනවා පමණයි! |
| **User action?** | ✅ **ඕන** — trigger (file open!) | ❌ **ඕන නැත!** | ✅ **ඕන** — install කරයි! |
| **Propagation** | 🐌 file → file | 🐛 **network** → network | 🚫 **ඔබ ගිය තැනට පමණක්!** |
| **Exploits vulns?** | ❌ | ✅ **ඔව්!** unpatched vulns | ❌ |
| **Speed** | 🐌 සෙමින් (user run කරනකම්) | 🐇 **FAST!** ⏱️ minutes! | 🐌 user install කරනකම් |
| **Purpose** | 💀 Corrupt/delete data | 🌊 Clog networks / damage | 🚪 **Backdoor** → remote access |
| **Example** | 🦠 ILOVEYOU (2000) | 🐛 WannaCry (2017) | 🐴 Emotet, cracked games |
| **Defense** | 🛡️ AV + **awareness** | 🔐 **Patching** + segmentation | 🛡️ AV + **source verify** |

> 🎓 **🎯 Exam ට ඉක්මනින් මතක තියාගන්න — 3 KEY WORDS:**
> ```
>    🦠 VIRUS  = 🧬 HOST  + 👆 TRIGGER  + 🔄 REPLICATE  (file-based)
>    🐛 WORM   = 📦 STANDALONE + 🐛 SPREAD ITSELF + 🐛 VULN  (network-based)
>    🐴 TROJAN = 🎭 DISGUISED + 👆 USER TRICK + 🚪 BACKDOOR
> ═══════════════════════════════════════════════════════════════════
> ```

## 8.1 🧪 ඔබේ Lecture Table එකේ 4 Bullets (පියවන්න!)

```
   🦠 VIRUS                    🐛 WORM                      🐴 TROJAN
   ─────────────────           ─────────────────           ─────────────────
   • Attaches to a host file   • Standalone program        • Disguised as useful
   • Needs the user to run it  • Spreads by itself         • Tricks the user into it
   • Self-replicates            • Exploits network flaws    • Does not self-replicate
   • Corrupts or deletes data   • Clogs networks fast       • Opens a backdoor
   ═══════════════════════════════════════════════════════════════════════════
```

---

# Part 9: 💰 Ransomware — ඔබේ Data ගෙලා වැටණවා!

> ### 🔴 **"Encrypts data: locks your files with a KEY only the ATTACKER holds."**
> ### 🔴 **"Demands payment: usually in CRYPTOCURRENCY, for the decryption key."**
> ### 🔵 **"Time pressure: threatens PERMANENT LOSS or DATA LEAKS."**
> ### 🔴 **"Example — WannaCry (2017): spread via an SMB flaw to 200,000+ systems."**
> ### 🔴 **"Best defence: OFFLINE, TESTED backups — NOT PAYING."**

```
   💰 RANSOMWARE — THE DIGITAL KIDNAP! 😱
   ═══════════════════════════════════════════════════════════════════

   😈 Attacker's ඇත්ත අරමුණ: ඔබේ files ENCRYPT කරලා,
   🔑 **ඒ key එක ඔහුගේ තුළ තියෙනවා!**
   💵 ඒකට payment ඉල්ලනවා (cryptocurrency — Bitcoin! ₿)

   ⏰ Time pressure: "🕐 24 HOURS LEFT! Else data අපිංගෙන
       ලෝකයට PUBLISH කරනවා!" 😨
   ═══════════════════════════════════════════════════════════════════

   🔴 RANSOMWARE ගේ 4 FEATURES:
   ═══════════════════════════════════════════════════════════════════

   ① 🔴 ENCRYPTS DATA (with attacker's key!)
   ─────────────────────────────────────────
   📄 report.docx  ──🔐──▶  🔒 report.docx.locked
   📄 data.xlsx   ──🔐──▶  🔒 data.xlsx.locked
   🗄️ database    ──🔐──▶  🔒 database.locked
   💡 ඔබේ key නැතින් decrypt කරන්න **බැහැ!** 😱
   (Week 3 crypto — මේක ඔබගේ lesson එක පොරුස්තරයයි!)

   ② 🔴 DEMANDS PAYMENT (in cryptocurrency!)
   ─────────────────────────────────────────
   📜 "ඔබේ files unlock කරන්න 1 Bitcoin ($30,000!) ඍියන්න!
       Wallet: 1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa
       ⏰ Deadline: 72 hours!"

   ③ 🔵 TIME PRESSURE
   ─────────────────────────────────────────
   😨 "24 hours left — else data DOUBLE කරනවා!" 😱
   😨 "7 days left — else **PUBLICLY LEAK** කරනවා!" 😱
   🕸️ "ඔබේ SSN, credit cards, tax returns!"
   (exfiltration = leak threat = double extortion! 🔴)

   ④ 🔴 EXAMPLE — WannaCry (2017) 🌍
   ─────────────────────────────────────────
   🐛 SMB vulnerability (MS08-067) exploit!
   💀 200,000+ systems ලෝකය පුරාම!
   🏥 **NHS England** — 🏥 hospital screens encrypted! A&E canceled!
   🏭 **Maersk** (shipping) — 💰 $300M loss!
   📊 "Within 4 hours: 200,000 computers!" ⏱️😱
   ═══════════════════════════════════════════════════════════════════
```

## 9.1 🔴 4 Ransomware ප්‍රභාරය! ඉතාමත් වැදගත්

```
   🔴 RANSOMWARE EVOLUTION — 4 PHASES
   ═══════════════════════════════════════════════════════════════════

   🔴 Phase 1: 🕹️  "CRYPTO-RANSOMWARE"
   ─────────────────────────────────
   🔐 Files encrypt!
   💰 "Pay 0.1 BTC to unlock!"
   😰 Victim pay කරනවා (ඔහුට key ලැබේ!)
   ⚠️ Trust issue — pay කරන්නද?

   🔴 Phase 2: 🕹️  "WIPER RANSOMWARE" ⚠️⚠️⚠️
   ─────────────────────────────────
   💀 Destroy data WITHOUT offering key!
   😱 "Pay or we DELETE everything!"
   🦠 NotPetya (2017) — 💰 $10bn! 😱

   🔴 Phase 3: 🕹️  "EXFILTRATION / DOUBLE EXTORTION" 🔴
   ─────────────────────────────────
   📥 FIRST steal data! THEN encrypt!
   💀 "Pay 1 OR we PUBLISH your data!"
   😨 Hospital → patient data leak threat! 🏥
   😨 Company → trade secrets leak threat! 🏭
   🎯 **MOST MODERN & DANGEROUS!**

   🔴 Phase 4: 🕹️  "RANSOMWARE AS A SERVICE (RaaS)" 🔴
   ─────────────────────────────────
   🦠 "ඔබ ransomware වරනන්න! අපි commission එකට 20%!"
   🕸️ Criminal service — no skill needed!
   🌍 "Ransomware operators" — professional criminals!
   ═══════════════════════════════════════════════════════════════════
```

> 🔴 **🔴 ඔබේ Lecture එකේ BEST DEFENCE:**
> ### 🔴 **"Best defence: OFFLINE, TESTED backups — NOT PAYING."**
> ### **"හොඳම defence: **offline** සහ **tested** backups — pay කරන්න එපා!"**
>
> ```
>    🤔 "Tested" කියන්නේ මොකක්ද? 🔴 VERY IMPORTANT!
>    ═══════════════════════════════════════════════════════════════════
>    😱 BACKUP එකක් තියෙනවා... ඒත් ඒක **WORK** කරනවද කියලා
>       **ඔබ කවදාවත් check කරලා නැත!**
>    💀 Ransomware hit! "Backup එක restore කරන්නම්!" 😰
>    🖥️ Restore attempt... ❌ FAILED! Corruption! 😱
>    🦠 Backups **ඇතුළේත්** තිබුණා!! 💀
>
>    ✅ නිවැරදි ආරක්ෂාව:
>    💾 Backup 1: local disk (⚠️ ransomware can encrypt!)
│
>    💾 Backup 2: **OFFLINE** (disconnect කරලා! 🔌) 🟢
>    💾 Backup 3: **Immutable/WORM** storage (write-once!) 🟢
│
>    ✅ **Regularly TEST** — "මොකක් වුණත් restore කරලා **verify** කරනවා!"
>    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **ප්‍රසිබල real-world ransomware:**
> | 💰 Ransomware | 📅 | 💥 Impact |
> |---|---|---|
> | 🔴 **WannaCry** | 2017 | 🌍 200,000+ systems, 🏥 NHS! |
> | 🔴 **NotPetya** | 2017 | 💰 **$10bn** (Maersk, Merck, FedEx!) |
> | 🔴 **LockBit** | 2019- | 🎯 Targets **big companies**, RaaS! |
> | 🔴 **Conti** | 2021 | 🏥 Healthcare, 🏦 banks! |
> | 🔴 **BlackCat/ALPHV** | 2022+ | 🌍 Most active RaaS! |
> | 🦠 **CryptoLocker** | 2013 | 🏦 First big "ransomware wave", $500M ransom collected! |
>
> 🟢 **ඔබේ ජීවිතයේ ප්‍රතිචාරය — ඔබට කොහොමද?**
> ```
>    🦠 Ransomware infected? **DON'T PANIC!** 😰
>    ────────────────────────────────────────────────
>    ❌ **ඔව්කට pay කරන්න එපා!** 🚫
>       📉 "Pay කරලා **data ආපහු ගන්නේ නැත**" case ගොඩක් තියෙනවා!
│
>    ✅ ඒත් **quickly කරන්න ඕන දේ:**
>    🔌 1. **Isolate** — network එකෙන් disconnect! (Week 6 Part 15!)
>    🛡️ 2. AV scan — malware identify!
│
>    💾 3. **Restore** from **clean backups**! (offline!)
│
>    🔍 4. **Investigate** — entry point හොයන්න!
│
>    📧 5. **Report** — authorities/law enforcement (Sri Lanka CERT!)
│
>    💡 ඔබ **professor/lecturer** නම් — 🏫 University systems!
│
>    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 10: 💰 Ransomware in Action — ඔබේ Lecture Sequence!

> ### 🔴 **"Ransomware follows a SIMPLE, DAMAGING sequence."**
> ### **4 Steps: Infect → Encrypt → Ransom → Recover"**

```
   💰 RANSOMWARE IN ACTION — 4 STEPS!
   ═══════════════════════════════════════════════════════════════════

   ① 🦠 INFECT
   ───────────────────
   👆 "user opens file"
   📧 Phishing attachment open!
   💻 "Invoice.pdf.exe" RUN!
   🦠 Malware installed + system compromised!
   ⏱️ 0 minutes
   │
   ▼
   ② 🔐 ENCRYPT
   ───────────────────
   📄 "files locked"
   🔐 All docs/xlsx/pdfs encrypt!
   💾 Shadow copies DELETED! (bypass!)
   ⏱️ minutes to hours (hundreds of GB!)
   │
   ▼
   ③ 💰 RANSOM
   ───────────────────
   💸 "pay in crypto"
   📜 "1 Bitcoin or files GONE!"
   ⏱️ 72-hour deadline!
   │
   ▼
   ④ 💾 RECOVER
   ───────────────────
   ✅ "restore backup"
   🛡️ **BEST case** — from offline backups!
   ❌ NO backup? → 💀 **pay or lose everything!**
   ═══════════════════════════════════════════════════════════════════

   🔴 "The REAL DEFENCE is OFFLINE, TESTED backups —
      paying RARELY gets your data back!" 😰
   ═══════════════════════════════════════════════════════════════════
```

## 10.1 🧪 Ransomware Full Scenario — ඔබේ Campus!

```
   👤 Dr. Nimal: 📧 Email — "Attendance Report.xlsx" (HR!)
        │
        │  😈 Sender: hrcampus@uom-**secure**.lk  (typo squatter!)
        │     (real: uom.lk  vs  fake: uom-secure.lk! 😱)
        │  👆 Nimal opens → macro runs! 🦠
        ▼
   💻 Nimal's laptop: 🦠 RANSOMWARE INSTALLED!
        │
        ▼  (minutes later)
   💻 "\\fileserver\shared" — SHARES ENCRYPTED! 🔐
   🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ 🖥️ — ALL 200 PCs! 😱
        │
        │  🦠 "Shadow copy delete" — vssadmin! (backup bypass!)
        ▼
   📜 💰 RANSOM NOTE on every screen:
   ╔════════════════════════════════════════════════════╗
   ║  ⚠️ YOUR FILES HAVE BEEN ENCRYPTED! 🔐            ║
   ║  🏫 UOM Campus Network — COMPROMISED!             ║
   ║  💸 Send 3 BTC to: bc1q... (no later than 72hrs)  ║
   ║  📧 Contact: decypher@protonmail.com              ║
   ║  💀 If not paid — ALL DATA WILL BE PUBLISHED!     ║
   ╚════════════════════════════════════════════════════╝
        │
        ▼
   💾 RECOVERY: 🏫 "Isolated offline backups තියෙනවා!
                  Restore කරන්න පුළුවන්!" ✅ 🎉
   ═══════════════════════════════════════════════════════════════════

   🟢 ඔබේ Lecture එකේ 4 steps:
   ① 🦠 Infect (user opens file) → ② 🔐 Encrypt (files locked)
   → ③ 💰 Ransom (pay in crypto) → ④ 💾 Recover (restore backup)
   ═══════════════════════════════════════════════════════════════════
```

> 🎓 **🎯 Ransom Note එකක features — ඔබ දකිනවද ඒවා?**
> - ⏰ **Countdown timer** (deadline pressure!)
> - ₿ **Crypto wallet address** (untraceable!)
> - 💀 **Threat to publish** (double extortion!)
> - 📧 **Contact email** (Tor/ProtonMail — private!)
> - 🏢 **Organization name** (customized! 😱 — ඔබේ නම!)

---

# Part 11: 🕵️ Spyware, ⌨️ Keyloggers & 📢 Adware

> ### 🔴 **"Spyware: SECRETLY monitors activity and STEALS information."**
> ### 🔴 **"Keyloggers: RECORD KEYSTROKES to capture passwords."**
> ### 🔵 **"Adware: FLOODS you with ads and TRACKS your browsing."**
> ### 🔵 **"Stealthy: often BUNDLED with free downloads."**

```
   🕵️ SPYWARE — THE SECRET STALKER!
   ═══════════════════════════════════════════════════════════════════

   🕵️ Spyware = "spy" + "software" — ඔබ නොදැනුවම ඔබේ
   activity monitor කරලා information steal කරන මෘදුකාංගය!

   👤 Nimal: 💻 laptop (unaware!)
              │
              ├── 📸 Screen capture every 5 min!
              ├── 📷 Webcam ON! 🎥 (spy!)
              ├── 🎤 Microphone recording! 🎙️
              ├── 📋 Clipboard monitoring! 📋 (copied passwords!)
              └── 📤 ALL SENT to attacker! 🦠😈
              │
              ▼
          😈 ATTACKER gets everything!
   ═══════════════════════════════════════════════════════════════════
```

### ⌨️ Keylogger — Passwords සොරියෙන්! 🔴

```
   ⌨️ KEYLOGGER — "ඔබ ලියන හැම අකුරක්ම record!"
   ═══════════════════════════════════════════════════════════════════

   👤 Nimal types: 🔑
   ┌──────────────────────────────────────────────────┐
   │ ⌨️ KEYSTROKES  →  📝 LOG FILE                    │
   │──────────────────────────────────────────────────│
   │ N → n                                            │
   │ i → ni                                           │
   │ m → nim                                          │
   │ a → nima                                         │
   │ ... → nimal                                      │
   │ B → nimalB        ← 🏦 Bank එකට login!           │
   │ a → nimalBa                                        │
   │ n → nimalBan                                      │
   │ k → nimalBank                                     │
   │ ... → nimalBank1234   ← 🔑 PASSWORD CAPTURED! 😱│
   └──────────────────────────────────────────────────┘
                   │
                   ▼
              🦠 "stealthly" sent to attacker! 📤
              😈 Attacker: "Bank එකකට ගියා!"

   ⚠️ විශේෂයෙන්: 🔐 2FA (MFA) ඕන!
   💡 Password alone ඔව්කට මොකක්ත් කරන්න බැහැ! (Week 4!)
   ═══════════════════════════════════════════════════════════════════
```

| 🦠 Type | 🔑 එක වාක්‍යයෙන් (Source) | 🔍 එය කරන දේ | 🎯 ඔබට අන්තිථය |
|---|---|---|---|
| 🕵️ **Spyware** | "secretly monitors activity and **steals information**" | 📸📷🎤 screen/webcam/mic monitor + exfiltrate | 😱 Personal life, passwords, docs! |
| ⌨️ **Keylogger** | "record **keystrokes** to capture **passwords**" | ⌨️ හැම key press එකක්ම log | 🔑 **ඔබේ passwords!** |
| 📢 **Adware** | "floods you with **ads** and **tracks your browsing**" | 📢 pop-up ads + browsing history track | 😤 Annoying + privacy loss |

> 🔵 **"Stealthy: often BUNDLED with FREE DOWNLOADS!"** 🎁
> ```
>    ⬇️ "Free eBook reader!" (🆓)
>       ✅ Reader install!
│
>       🎁 Bundle: 🕵️ Spyware + 📢 Adware + ⌨️ Keylogger!
│
>    ⬇️ "Free game/tool/extension!" (🆓)
>       ✅ Tool install!
│
>       🎁 Bundle: "PUPs" (Part 15 — Unwanted Programs!) 🗑️
│
>    🟢 ඉතින් free downloads "ALWAYS" ආරක්ෂාකාරී නෙමෙයි!
>    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **ප්‍රසිබල උදාහරණ:**
> - 🕵️ **Pegasus** (NSO Group) — 📱 iOS/Android spyware! 🦠 Government-level tool, journalists targeted! 😱
> - 🕵️ **AgentTesla** — 🖥️ Info-stealer! Credentials + keylogging! 🔑
> - ⌨️ **Keylogger (HW)** — 🔌 tiny device **between keyboard & PC**! (!!) Hardware! 😱
> - ⌨️ **Refloat** — 🏢 NSA's alleged keylogger tool! 🕵️
> - 📢 **Adware** — 📱 "free app" games! 😤 ඔබගේ battery ගියා! Battery drain! 🪫
│
>    🔍 Real case: 🕵️ **Pegasus + journalists**! Activists, journalists
>       (e.g., Jamal Khashoggi case) phones hacked! 📱😱
│
>    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"**Spyware**: secretly monitors activity and steals information."*
> 🔴 *"**Keyloggers**: record keystrokes to capture passwords."*
> 🔵 *"**Adware**: floods you with ads and tracks your browsing."*
> 🔵 *"**Stealthy**: often bundled with **free downloads**."*

---

# Part 12: 🎭 Rootkits & 🚪 Backdoors

> ### 🔴 **"Rootkit: hides DEEP in the system with HIGH privileges."**
> ### 🔴 **"Evades detection: CONCEALS files, processes, and ITSELF."**
> ### 🔵 **"Backdoor: a HIDDEN way back in, BYPASSING normal login."**
> ### 🔴 **"Hard to remove: may require REBUILDING the system."**

```
   🎭 ROOTKIT — THE INVISIBLE ENEMY!
   ═══════════════════════════════════════════════════════════════════

   🎭 Rootkit = "root" (👑 superuser) + "kit" (tools)
   🔴 Hides DEEP in the system with HIGH privileges (root/admin!)
   🔴 CONCEALS files, processes, and ITSELF!
   💀 AV ටම **බලන්න බැහැ** — ඒකම rootkit එකයි! 😱
   ═══════════════════════════════════════════════════════════════════

   ❌ WITHOUT ROOTKIT:
   💻 Normal system: 🛡️ AV scans
   ├── 📄 files: list → "safe"
   ├── ⚙️ processes: list → "safe"
   └── 🦠 Malware: ⚠️ DETECTED! → REMOVED! ✅
   🟢 AV WIN! 🎉

   ✅ WITH ROOTKIT:
   💻 Compromised system: 🛡️ AV scans
   ├── 📄 files: list → 😈 rootkit HIDES ITSELF!
   │         → "safe" (ඔබේ malicious files නොපෙනේ!)
   ├── ⚙️ processes: list → 😈 HIDDEN!
   │         → "safe" (malicious process නොපෙනේ!)
   └── 🦠 Malware: ⚠️ NOT DETECTED! → STILL RUNNING! 💀
   🔴 AV ට කරන්න **බැහැ**! ඒකම **"hiding in plain sight"**! 🫥
   ═══════════════════════════════════════════════════════════════════

   🎯 Rootkit එකක කොටස්:
   ────────────────────────────────────────
   👑 HIGH PRIVILEGES — root/admin level! (everything!)
   🫥 HIDES ITSELF — files/processes හැමෝම වලට නොපෙනේ!
   🛡️ EVADES DETECTION — AV/firewall bypass!
   💀 ROOT ACCESS — 😈 attacker ගේ **FULL CONTROL!**
   ═══════════════════════════════════════════════════════════════════
```

```
   🚪 BACKDOOR — "A HIDDEN WAY BACK IN!"
   ═══════════════════════════════════════════════════════════════════

   🚪 Backdoor = 🔐 main door (normal login) **පස්සේ** hidden door!
   ═══════════════════════════════════════════════════════════════════

   🔐 NORMAL ACCESS:                    🚪 BACKDOOR ACCESS:
   ┌──────────────────┐                ┌──────────────────┐
   │ 👤 username      │                │ 🕳️ Hidden path!  │
   │ 🔑 password      │                │ 🔑 Secret key!    │
   │ ✅ MFA code      │                │ ❌ NO password!   │
   │ 🛡️ RULES APPLY!  │                │ 🚫 RULES BYPASS!  │
   │ 📋 Logged!       │                │ 📋 Not logged!   │
   └──────────────────┘                └──────────────────┘
              │                                   │
              ▼                                   ▼
         🖥️ Server                      🖥️ Server 😈
                                          (ATTACKER!)

   🔴 Bypasses NORMAL LOGIN! 😱
   🔴 Attacker ට **normal account** එකක් ඕන **නැත**! 🎭
   🔴 💡 ඔබේ password change කළත් **backdoor** එකට access! 😱
   ═══════════════════════════════════════════════════════════════════

   🏛️ HISTORY:
   ────────────────────────────────────────
   🏛️ "Backdoor" term එක — "back door" (පිටිපසු දොර)!
   🏛️ Hollywood movies — 🚪 secret passages in mansions! 🏰
   ═══════════════════════════════════════════════════════════════════
```

> ### 🔴 **"HARD TO REMOVE: may require REBUILDING the system!"**
> ```
>    😱 Rootkit infected laptop!
│
│    ❌ TRYING: 🛡️ AV scan → "No threats found" (it hides!) 😤
│    ❌ TRYING: 🗑️ Uninstall suspicious software → it's hidden!
│    ❌ TRYING: 🔄 Format C: drive (reinstall) → 💀 **STILL THERE!**
│                 (rootkit **survives** format! 😱 — it's in BIOS/firmware!)
│
│    ✅ THE ONLY WAY: 🔨 **REBUILD the system from scratch!**
│                 (fresh OS install from trusted media!) 🏗️
│
│    ═══════════════════════════════════════════════════════════════════
│    🎯 ඒ නිසා rootkit = **ඉතාමත් රනිතර** ආරක්ෂාවක්! 💀
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"**Rootkit**: hides deep in the system with **high privileges**."*
> 🔴 *"**Evades detection**: conceals **files, processes, and itself**."*
> 🔵 *"**Backdoor**: a hidden way back in, **bypassing normal login**."*
> 🔴 *"**Hard to remove**: may require **rebuilding the system**."*

> 🟣 **ප්‍රසිද්ධ උදාහරණ:**
> - 🎭 **Sony BMG DRM rootkit (2005)** — 😱 **Copy-protected CDs**! Installed rootkit!
>    💀 "Windows update downloads 200,000 extra drivers!" 🦠
>    💀 "Anti-virus **disabled** automatically!" 🛡️❌
>    🔴 **Lawsuit** — Sony **$35M** settlement! ⚖️
│
>    🎭 **"Zeroaccess" rootkit (2012)** — 🌍 millions! P2P botnet!
│
│    🚪 **SolarWinds backdoor (2020)** — 🔴 **SUPPLY CHAIN** attack! 😱
│       😈 **SUNBURST backdoor** — U.S. government agencies infiltrated!
│       📦 SolarWinds software **legitimate** update ඇතුළේ backdoor!
│       💀 "ඔබ trusted software install කරනවා — ඒකේම backdoor!" 😱
│
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **Backdoor "types" (supplemental):**
> | 🟢 Type | 📖 අර්ථය | 💡 උදාහරණ |
> |---|---|---|
> | 🚪 **Supply chain** | 🏭 vendor එකගේ software එකේම! | 🛡️ SolarWinds (2020)! |
> | 🔑 **Hardcoded creds** | 👨‍💻 default passwords in code! | 🏭 Routers/cameras default pwd! |
> | 👤 **Default creds** | 🔑 vendor default password! | 📷 "admin/admin" cameras! |
> | 🕸️ **Web shell** | 📁 uploaded PHP/ASP file! | 🌐 "webshell.php" in web root! |
> | 🔌 **Physical** | 🕶️ hidden USB/Ethernet port! | 🏫 Behind wall socket! |

---

# Part 13: 🤖 Botnets & Command-and-Control (C2)

> ### 🔴 **"A BOTNET is an ARMY of infected computers under REMOTE CONTROL."**
> ### 🔵 **"Infected 'ZOMBIE' machines obey a COMMAND-AND-CONTROL server — used for DDoS, spam, and theft."**

```
   🤖 BOTNET — THE ZOMBIE ARMY! 🧟
   ═══════════════════════════════════════════════════════════════════

   🎯 "Botnet = Bot (robot) + Net (network) — 😈ගෙන් පාලනය කරන
      bot ගණනක network එකක්!"
   ═══════════════════════════════════════════════════════════════════

              😈 ATTACKER
                  │
                  │  📡 "Orders" send!
                  │
                  ▼
          ┌───────────────┐
          │ 🎛️ C&C SERVER │  Command & Control
          │  (Command and │  (ඔබේ සියලු orders මෙතනට!)
          │   Control)    │
          └───────┬───────┘
                  │  📡 "Relays commands"!
        ┌─────────┼─────────┬──────────┐
        ▼         ▼         ▼          ▼
    ┧ 🧟      🧟 🧟      🧟 🧟      🧟 🧟
     PC1      PC2 PC3     PC4 PC5    PC6 PC7
   zombie  zombie zombie  zombie zombie zombie zombie
        └─────────┴─────────┴──────────┘
                  │
                  ▼
         🎯 VICTIM → DDoS / spam / theft!
   ═══════════════════════════════════════════════════════════════════
```

## 13.1 🧟 Zombie Bots — ඔබේ PC එකත් Bot!

```
   🧟 HOW YOUR PC BECOMES A ZOMBIE
   ═══════════════════════════════════════════════════════════════════

   💻 Nimal's PC:
   │
   ├── 😈 before: 🖥️ (normal — user in control!)
   │
   ├── 🦠 Trojan/Infection installed!
   │       📥 "Free download" ⬇️ 🦠
   │       (or worm spreads to it)
   │
   ├── 📡 "Phone home" to C&C!
   │       💡 Agent silently registers with botnet!
   │
   ├── 💤 PC "sleeps" — 😴 user doesn't know!
   │       ⚙️ Still runs! (startup script!)
   │
   └── 😈 C&C: "ALL BOTS → Attack bank.lk NOW!" 📡
           │
           ▼
       💻 Nimal's PC → 🏦 bank.lk → 100,000 requests! 💥 DDoS!
       😱 "මටම DDoS කරපු! මම attack කළේ නැහැ! 😰"
   ═══════════════════════════════════════════════════════════════════
```

## 13.2 🎯 Botnet භාවිතය — 3ක්

| 🟢 Use | 🔍 කොහොමද? | 😱 ප්‍රතිලාභය |
|---|---|---|
| 💥 **DDoS** | 🧟 bots ගොඩක් එකම site එකට request! | 🌐 Site **crash**! Service down! 🏦 |
| 📧 **Spam** | 📧 bots ගණනකින් spam email! | 📧 Inbox flood! 🗑️ |
| 💰 **Theft** | 🔑 bots banking credentials steal! | 💀 Bank accounts empty! |

> 🔵 **"DDoS" = Distributed Denial of Service**
> - 🌍 **Distributed** — ගොඩක් ලෝකය පුරාම ගැටුම (bots ගොඩක් එකට!)
> - 💥 **Denial of Service** — service එක **නොලකින** කරනවා!

> 🟣 **Famous Botnets (botnet = ප්‍රසිද්ධ names!):**
> | 🤖 Botnet | 📅 | 💥 Impact |
> |---|---|---|
> | 🦠 **Emotet** | 2018- | 🌍 **4.1 million** bots! (largest ever!) |
> | 🦠 **Mirai** | 2016 | 📱 **IoT devices** (cameras, routers)! |
> | 🦠 **Dorkbot** | 2014- | 🌍 P2P botnet! |
> | 🦠 **Conficker** | 2008 | 💻 Millions of PCs! |
> | 🦠 **Zeus** | 2007 | 💰 Banking trojan botnet! |
│
│    ═══════════════════════════════════════════════════════════════════
>    🟢 **ඔබේ Lecture එකේ botnet diagram:**
>    😈 Attacker → 🎛️ C&C Server → 🧟 Zombie bots → 🎯 Victim (DDoS/spam)
>    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"A botnet is an **army of infected computers** under **remote control**."*
> 🔵 *"Infected '**zombie**' machines obey a **command-and-control server** — used for **DDoS, spam, and theft**."*

> 🔴 **🟣 IoT + Botnet = Mirai (2016) — ඉතාමත් වැදගතියක්!**
> ```
>    📷 <IoT camera, router, DVR> — default passwords "admin/admin"!
>    🦠 Mirai botnet scans Internet for IoT devices!
│
│    🧟 Botnet built from THOUSANDS of IoT devices!
│    💥 DDoS attacks (Dyn 2016! — Twitter, Netflix DOWN!) 😱
│
│    💡 LESSON: 🔒 IoT device default passwords CHANGE! 🔐
│       (Part: Endpoint Protection Week 10 එකේ!)
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 14: 💣 Other Threats — 4ක්!

> ### 🔴 **"Logic bomb: malicious code that TRIGGERS on a date or CONDITION."**
> ### 🔴 **"Fileless malware: runs in MEMORY, leaving LITTLE on disk."**
> ### 🔵 **"APT: STEALTHY, LONG-TERM intrusions by SKILLED attackers."**
> ### 🔵 **"PUPs: UNWANTED programs bundled with legitimate software."**

## 14.1 💣 Logic Bomb — කාලය අනුව පුපුරන!

```
   💣 LOGIC BOMB — "කාලය පුපුරනවා!" ⏰💥
   ═══════════════════════════════════════════════════════════════════

   💣 "malicious code that TRIGGERS on a DATE or CONDITION!"
   ═══════════════════════════════════════════════════════════════════

   💣 HOW IT WORKS:
   ────────────────────────────────────────
   👨‍💻 Employee (disgruntled) secretly adds code!
   │
   │  🖥️ System එකේ code plant කරනවා (in payroll system!)
│
   │  ⏰ "IF date > April 15 THEN delete all records!"
│
   ▼
   📅 April 14: 😴 System runs fine (trigger not reached)
   📅 April 16: 💥 **BOOM!** All records DELETED! 😱
│
   🟢 🎯 CONDITION examples:
   ────────────────────────────────────────
   ⏰ "IF date = 2 weeks after I resign" THEN delete!
   👤 "IF login_count > 3" THEN exfiltrate!
   🌐 "IF network = disconnected" THEN start!
   ═══════════════════════════════════════════════════════════════════

   🟢 🎓 Logic bomb = ⏰ "Time bomb" that self-destructs!
   💣 Movie reference: "Mission Impossible" ticking bomb! 🎬
   ═══════════════════════════════════════════════════════════════════
```

## 14.2 👻 Fileless Malware — ඩිස්කෑ නැත!

```
   👻 FILELESS MALWARE — "Disk එකේ කිසිම file එකක් නැත!"
   ═══════════════════════════════════════════════════════════════════

   👻 "runs in MEMORY, leaving LITTLE on disk!"
   ═══════════════════════════════════════════════════════════════════

   ❌ CONVENTIONAL MALWARE:
   💻 Disk: 📄 malware.exe 😱 ← AV ට පේනවා! EASY DETECT!
   ═══════════════════════════════════════════════════════════════════

   ✅ FILELESS MALWARE:
   💻 Disk: 📂 (empty!) 😇 ← AV ට බලන්න දේ නැත! 😈
   🧠 Memory: 🦠 Running in RAM only!
   🔄 Restart! → 💨 **GONE!** (never on disk!)
   ═══════════════════════════════════════════════════════════════════

   🕵️ HOW IT WORKS:
   ────────────────────────────────────────
   📥 Phishing: "📄 Invoice.docm" with PowerShell macro!
   ├── 📜 PowerShell: "Invoke-Expression (encoded command)!"
   ├── 🧠 Loads directly into MEMORY! (fileless!)
   ├── 🦠 Uses Windows built-in tools (LOLBins!) 🎭
   └── 💨 No .exe file EVER written to disk!
   ═══════════════════════════════════════════════════════════════════

   🟢 COMMON TECHNIQUES:
   ────────────────────────────────────────
   🧠 PowerShell (Invoke-Expression) 🐚
   📜 WMI (Windows Management Instrumentation) 🖥️
   📋 Script interpreters (Python, Perl) 🐍
   🏛️ Registry-resident code 💾
   🧬 Memory-only, fileless techniques!
   ═══════════════════════════════════════════════════════════════════

   🟣 WINDOWS LOLBINS — built-in tools attackers abuse!
   ────────────────────────────────────────
   🔧 certutil — download files! 📥
   🔧 mshta — run HTML apps! 📄
   🔧 rundll32 — run DLLs! 📦
   🔧 regsvr32 — register COM! 📋
   🔧 wmic — WMI operations! 🖥️
   ═══════════════════════════════════════════════════════════════════
```

## 14.3 🎯 APT — Advanced Persistent Threat

```
   🎯 APT — THE ELITE, LONG-TERM ATTACK! 🕵️‍♂️
   ═══════════════════════════════════════════════════════════════════

   🎯 "stealthy, LONG-TERM intrusions by SKILLED attackers!"
   ═══════════════════════════════════════════════════════════════════

   🔴 APT එකක 5 ගුණ:
   ────────────────────────────────────────
   ① 🔴 **Advanced** — 🧠 ඉතාමත් උසසක් ක්‍රම!
      💰 Resources unlimited (state-sponsored!)
   ② 🔴 **Persistent** — ⏰ මාස ගණනක් හෝ අවුරුදු ගණනක්! ⏳
      🔄 "Lateral movement" — සම්පූර්ණ network එකටම!
   ③ 🔴 **Threat** — 💀 ජාතියක්/රජයක් ලකුණු කරන ලක්ෂණය!
   ④ 🟢 **Stealthy** — 🫥 AV **අන්තර්ගතයටත්** ගලනවා!
      🔧 Custom malware built! (no signatures exist!)
   ⑤ 🟢 **Skilled** — 🧠 Expert-level operators!
      👨‍💻 Nation-state, military, or elite groups!
   ═══════════════════════════════════════════════════════════════════

   🎯 APT LIFECYCLE:
   ────────────────────────────────────────
   🔍 1. **RECON** — 🎯 target select, network map!
   🔑 2. **WEAPONIZE** — 🦠 custom tool create!
   📧 3. **DELIVER** — 📧 phishing/supply chain!
   🐛 4. **EXPLOIT** — 🐛 vulnerability exploit!
   🔓 5. **INSTALL** — 🦠 persistence establish!
   🔐 6. **C2** — 📡 C&C channel setup!
   🔍 7. **DISCOVER** — 🎯 network reconnaissance!
   🏃 8. **LATERAL MOVEMENT** — 🖥️→🖥️ spread!
   📥 9. **COLLECT** — 📊 data exfiltrate!
   💀 10. **EXFILTRATE** — 📤 data STEAL!
   ═══════════════════════════════════════════════════════════════════
```

> 🟣 **Famous APT Groups (ඔබට ඉතාමත් වැදගතියක්!):**
> | 🎯 Group | 🏴‍☠️ අපේදුර | 🎯 ඉලක්ක | 🕵️ නිර්තරය |
> |---|---|---|---|
> | 🎯 **APT29 / Cozy Bear** | 🇷🇺 Russia | 🖥️ Govt, research | 🎓 SolarWinds! |
> | 🎯 **APT28 / Fancy Bear** | 🇷🇺 Russia | 🏛️ Govt, elections | 🗳️ DNC hack (2016)! |
> | 🎯 **Lazarus Group** | 🇰🇵🇰🇷 N. Korea | 💰 Crypto, banks | 💰 $4.5bn crypto theft! |
> | 🎯 **Equation Group** | 🇺🇸 USA | 🎓 Universities, research | 🦠 Shakshuka! |

> 🟢 **Real APT case — ඔබේ Lecture එකේ hint?**
> ```
>    🎯 APT attack on **COVID vaccine research** (2020)! 🧬
│
│    😈 APT29 (Cozy Bear, 🇷🇺) — tried to **steal vaccine data!**
│    🧬 AstraZeneca/Oxford research center network! 😱
│
│    🎯 **SolarWinds (2020)** — 🎯 APT29!
│    📦 Trusted software update ඇතුළේ **SUNBURST backdoor!**
│    🏛️ U.S. Treasury, Microsoft, Department of State... 😱
│
│    💡 APT එකක key insight: 🔴 **TIME**! Patience!
│    ⏰ ඔබට fast respond කරන්න බැරියි ඒ නිසා!
│    🎓 APT = "GHOST in your network for MONTHS!" 👻
│    ═══════════════════════════════════════════════════════════════════
> ```

## 14.4 🗑️ PUPs — Unwanted Programs

```
   🗑️ PUPs — "UNWANTED Programs bundled with legit software!"
   ═══════════════════════════════════════════════════════════════════

   🗑️ PUP = Potentially Unwanted Program!
   ═══════════════════════════════════════════════════════════════════

   📦 Install "antivirus" (free version)
│
├── ✅ AV install (working!)
│   └── 🗑️ PUPS bundle! 😤
│       ├── 📢 "Security Tool Pro" (!!! adware)
│       ├── 🛒 "Coupon Finder" (!!! spyware)
│       ├── 🔍 "Browser Helper" (!!! toolbar hijacker)
│       └── 💰 Set as DEFAULT search engine! 😱
│
│    ⚠️ PUPS = "Gray zone"! — technically not malware!
│       😈 But annoying + often malware-adjacent!
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"**Logic bomb**: malicious code that triggers on a **date or condition**."*
> 🔴 *"**Fileless malware**: runs in **memory**, leaving little on disk."*
> 🔵 *"**APT**: **stealthy, long-term** intrusions by **skilled** attackers."*
> 🔵 *"**PUPs**: unwanted programs **bundled with legitimate software**."*

## 14.5 📊 Other Threats — Summary

| 🦠 Threat | 🔑 එක වාක්‍යයෙන් | 🔍 විශේෂ ලක්ෂණය | 🎯 එකම භයකරණය | 🛡️ ආරක්ෂාව |
|---|---|---|---|---|
| 💣 **Logic bomb** | "triggers on date/condition" | ⏰ Time/condition-activated | 💀 System damage on trigger | 🛡️ Code audit, monitoring |
| 👻 **Fileless** | "runs in memory, no disk" | 🧠 RAM-only, LOLBins | 🫥 AV can't scan files! | 🛡️ EDR, behavior analysis, script control |
| 🎯 **APT** | "stealthy, long-term" | ⏰ Months/years, skilled | 💀 Nation-state theft | 🛡️ Segmentation, threat intel, IR team |
| 🗑️ **PUPs** | "unwanted bundled programs" | 🎁 Bundled w/ legit | 😤 Annoying + risky | 🛡️ Careful installs, remove extras |

---

# Part 15: 🔄 The Malware Attack Lifecycle

> ### 🔴 **"Most attacks move through the SAME stages."**
> ### 🔴 **"BREAK any SINGLE stage and the ATTACK FAILS — defence in depth AGAIN!"**

```
   🔄 THE MALWARE ATTACK LIFECYCLE — 5 STAGES!
   ═══════════════════════════════════════════════════════════════════

   ① 📦 DELIVERY          ② 🐛 EXPLOIT         ③ 💾 INSTALL
   ───────────             ───────────         ───────────
   📧 email, 💾 USB        💻 "run code"        🔒 "persist"
   "ඔබට දෙනවා"           "code run කරනවා"   "තමත්මක වුණා"
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 ▼
                    🦠 MALWARE IS NOW ON THE SYSTEM!
                                 │
                    ┌────────────▼────────────┐
                    │  ④ 📡 C2 (phone home)   │
                    │  "attacker ට signal!"    │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │  ⑤ 💀 ACTIONS           │
                    │  steal, encrypt         │
                    │  "ultimate damage!"     │
                    └─────────────────────────┘

   ═══════════════════════════════════════════════════════════════════
   🔴 "BREAK ANY SINGLE STAGE AND THE ATTACK FAILS!"
   ═══════════════════════════════════════════════════════════════════
```

## 15.1 🔄 එක් එක් stage එකට 🛡️ countermeasure!

```
   🔄 LIFECYCLE × DEFENCE IN DEPTH!
   ═══════════════════════════════════════════════════════════════════

   ① 📦 DELIVERY
   ──────────────────────────────────────────────────────
   📧 email      → 🛡️ Email filtering + gateway! 📧
   💾 USB        → 🛡️ USB control / write-protect! 💾
   🌐 network    → 🛡️ Firewall + IPS! 🔥
   │
   🛑 BREAK HERE: "Email එක **කිසිදාත්** victim ට නොපැමිණියි!"

   ② 🐛 EXPLOIT (code execution)
   ──────────────────────────────────────────────────────
   📄 Open file   → 🛡️ Email sandbox! AV scan attachments! 🦠
   🐛 Vuln exploit → 🛡️ PATCHING! (close the hole!) 🔐
   👆 User click  → 🛡️ Awareness training! 👤
   │
   🛑 BREAK HERE: "Malware execute **වෙන්නේ නැත!**"

   ③ 💾 INSTALL (persistence)
   ──────────────────────────────────────────────────────
   🔧 Registry    → 🛡️ App whitelisting! 🔒
   ⚙️ Startup     → 🛡️ EDR behavior alerts! 🛡️
   👤 Privilege   → 🛡️ Least privilege! (Week 4!) 🔑
   │
   🛑 BREAK HERE: "Install **කරන්න බැහැ** or persistence **ගන්න බැහැ!**"

   ④ 📡 C2 (phone home)
   ──────────────────────────────────────────────────────
   📡 Connection  → 🛡️ Firewall egress filtering! 🌍
   📡 DNS         → 🛡️ DNS monitoring / blocking! 🌐
   📡 HTTPS       → 🛡️ SSL inspection! 🔐
   │
   🛑 BREAK HERE: "Malware ට **attacker ට talk** කරන්න බැහැ! ඒක **invisible**!"

   ⑤ 💀 ACTIONS (steal, encrypt)
   ──────────────────────────────────────────────────────
   💰 Data theft  → 🛡️ DLP (Data Loss Prevention)! 📊
   🔐 Encryption  → 🛡️ Backups! + least exposure! 💾
   🔑 Creds       → 🛡️ MFA! (Week 4!) 🔑
   💾 Damage      → 🛡️ Backups + recovery plan! 💾
   │
   🛑 BREAK HERE: "Damage **අවම**! Recover **කරන්න පුළුවන්!**"

   ═══════════════════════════════════════════════════════════════════
   🛡️ "Break ANY SINGLE stage and the attack FAILS!"
   ═══════════════════════════════════════════════════════════════════
```

## 15.2 🧪 Lifecycle — ඔබේ Campus Scenario

```
   📧 ① DELIVERY: 🦠 Phishing email to staff!
       🛡️ Email gateway BLOCKS! ✅ (or quarantines 🗄️)
       🛑 ATTACK FAILED STAGE 1!
│
   ├─── (email gets through) ─── ▼
│
   🐛 ② EXPLOIT: 👆 Staff clicks! Macro runs!
       🛡️ Attachment sandbox detects! AV blocks! 🛡️
       🛑 ATTACK FAILED STAGE 2!
│
   ├─── (macro executes) ─── ▼
│
   💾 ③ INSTALL: 🦠 Malware persists (startup script!)
       🛡️ EDR alerts on behavior! Admin investigates!
       🛡️ Least privilege → can't spread! 🔒
│
   ├─── (installs) ─── ▼
│
   📡 ④ C2: 📡 "phone home" to C&C!
       🛡️ Egress firewall blocks unknown destinations! 🌍
       🛡️ DNS filter blocks C2 domain! 🌐
│
   ├─── (C2 connects) ─── ▼
│
   💀 ⑤ ACTIONS: 💰 Try to steal data!
       🛡️ DLP blocks upload! 📊
       🛡️ Data encrypted by org already! 🔐
       💾 Restore from clean backups! ✅
│
   ═══════════════════════════════════════════════════════════════════
   🎯 බලන්න — 🛡️ **5 layers** එකටම counter! **defence in depth!** 🎉
   ═══════════════════════════════════════════════════════════════════
```

> 🔴 **🟣 APT = Full lifecycle walkthrough (months!)**
> ```
>    📅 Month 1: 📧 Delivery (spear-phishing email!)
>    📅 Week 2:   🐛 Exploit (0-day!) 💀
>    📅 Week 3:   💾 Install (persistence, hard to detect!)
>    📅 Week 4:   📡 C2 (C&C channel!)
│
>    📅 Month 3:  🔍 Discover (internal recon!)
>    📅 Month 4:  🏃 Lateral movement (PC→Server!)
│
>    📅 Month 6:  📥 Collect (gather data!)
│
>    📅 Month 9:  💀 EXFILTRATE (steal 10GB data!) 😱
│
>    ⏰ 9 MONTHS of undetected access!!! 😱
>    💡 ඒ නිසා ඔබට threat hunting + monitoring ඕන! 🕵️
>    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **ඔබේ Lecture එකේ 5 Stages (මතක තියාගන්න!):**
> ```
>    📦 Delivery  →  🐛 Exploit  →  💾 Install  →  📡 C2  →  💀 Actions
│
│    📦 = email, USB
│    🐛 = run code
│    💾 = persist
│    📡 = phone home
│    💀 = steal, encrypt
│
│    🔴 "Break any single stage and the attack FAILS!"
│    🔴 "defence in depth AGAIN!" — Week 5 principle repeat! 🛡️
│    ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 16: 🚨 Signs of Infection — ඉතාමත් වැදගත්!

> ### 🔴 **5 Signs of infection — ඔබේ Lecture එකේ list!**

```
   🚨 SIGNS OF INFECTION — 5ක්!
   ═══════════════════════════════════════════════════════════════════

   🐢 ① SLOWDOWNS                — "device becomes SLUGGISH or CRASHES"
   🎭 ② POP-UPS & REDIRECTS      — "unexpected ADS or BROWSER CHANGES"
   ⚙️ ③ UNKNOWN PROCESSES        — "STRANGE programs RUNNING in BACKGROUND"
   📡 ④ ODD NETWORK TRAFFIC      — "data LEAVING at UNUSUAL TIMES"
   🛡️ ⑤ SECURITY DISABLED        — "antivirus or updates MYSTERIOUSLY OFF"
   ═══════════════════════════════════════════════════════════════════
```

| # | 🚨 Sign | 🔍 එක වාක්‍යයෙන් (Source) | 💻 ඔබගේ PC එකේ (Windows) | 🛡️ කරන දේ |
|---|---|---|---|---|
| ① 🐢 **Slowdowns** | "sluggish or crashes" | 💻 Fans loud, taskbar lag, auto-restart! | 🦠 Background crypto mining! ⛏️ |
| ② 🎭 **Pop-ups & redirects** | "unexpected ads or browser changes" | 🌐 Ads on every site! Home page changed! Search engine swapped! | 🗑️ Adware / browser hijacker! |
| ③ ⚙️ **Unknown processes** | "strange programs running" | ⚙️ Task Manager → "RandomName.exe" 🔍 | 🦠 Malware running! |
| ④ 📡 **Odd network traffic** | "data leaving at unusual times" | 📡 Uploading 2GB at 3AM! 🕐 | 💀 **Data exfiltration!** 😱 |
| ⑤ 🛡️ **Security disabled** | "antivirus mysteriously off" | 🛡️ Defender says "Off"! Updates stopped! 🔄 | 😈 Malware **turned off** protection! |

> 🔴 **🟣 REAL EXAMPLES — ඔබ දකින signs!**
> ```
>    🦠 **Crypto-jacking** ⛏️ (2020s popular!)
│
│    💻 Symptoms: 🐢 PC SLOW! Fans ALWAYS loud! 🔊
│    🔋 Battery drains in 3 hours! 🪫
│    🖥️ 100% CPU usage when idle! 🔥
│
│    🎯 Cause: 😈 Website cryptominer! Or malware!
│    ⚠️ YOUR PC mining crypto for attacker! 💰
│
│    ═══════════════════════════════════════════════════════════════════
>    🦠 **Browser hijacker** 🌐
│
│    Symptoms: 🎭 Home page = "CoolSearchNow.com" 😱
│              🔍 Default search = "SearchPartner" 🔍
│              📢 Pop-up ads everywhere! 🎰
│              🔒 "Your browser has been infected! Call +94..." 📞
│         (⚠️ **SCAM CALL** — don't call! 🚫)
│
│    🦠 **Banking trojan (Zeus variant)** 🏦
│
│    Symptoms: 📡 **Unknown network traffic at 3AM!** 📡
│              🔑 Passwords "typed" but you didn't! ⌨️
│              💰 Money disappears from accounts! 😱
│         💡 මේ sign එක දැක්කම් **immediately** bank එකට inform! 🏦
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🧪 **🛡️ Windows එකේ ඔබට check කරන්න පුළුවන් commands:**
> ```
>    ⚙️ Unknown processes:
│    PowerShell → "Get-Process | Sort-Object CPU -Descending | Select-Object -First 10"
│
│    📡 Odd network traffic:
│    PowerShell → "Get-NetTCPConnection -State Established"
│
│    🛡️ Security status:
│    PowerShell → "Get-MpComputerStatus | Select-Object AntivirusEnabled,RealTimeProtectionEnabled"
│
│    📊 Startup programs:
│    PowerShell → "Get-CimInstance Win32_StartupCommand"
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"**Slowdowns**: the device becomes sluggish or crashes."*
> 🔴 *"**Pop-ups & redirects**: unexpected ads or browser changes."*
> 🔵 *"**Unknown processes**: strange programs running in the background."*
> 🔵 *"**Odd network traffic**: data leaving at unusual times."*
> 🔴 *"**Security disabled**: antivirus or updates mysteriously turned off."*

---

# Part 17: 🛡️ Mitigation — PREVENTION

> ### 🟢 **4 Prevention controls — ඔබේ Lecture එකේ list!**
> ### 🔴 **"Patch — fix vulnerabilities. AV/EDR — block & detect. Least privilege — limit the damage. Awareness — train the users."**

```
   🛡️ MITIGATION: PREVENTION — 4 CONTROLS!
   ═══════════════════════════════════════════════════════════════════

   🔧 ① PATCH           🛡️ ② ANTIVIRUS / EDR
   ─────────────────     ─────────────────────
   "fix VULNERABILITIES" "block & DETECT"
   🔐 Close the holes!   🦠 Catch the malware!
       │                     │
   ⚙️ ③ LEAST PRIVILEGE  👤 ④ AWARENESS
   ─────────────────     ────────────────
   "LIMIT the DAMAGE"    "TRAIN the USERS"
   🔒 Damage අවම!       👆 ඔබ first line defence!
   ═══════════════════════════════════════════════════════════════════
```

## 17.1 🔧 ① Patch — Fix Vulnerabilities!

> ### 🔴 **"Patch — FIX VULNERABILITIES."**
> ### **"Vulnerabilities **close** කරන්න patches install කරන්න!"** 🔐

```
   🔧 PATCHING — THE #1 DEFENSE!
   ═══════════════════════════════════════════════════════════════════

   🐛 Attackers බලන්නේ මොකක්ද?
│
│    🔍 VULN = "ඔබේ software එකේ known WEAKNESS!"
│
│    📊 Kaspersky (2022):
│    🦠 WannaCry → Windows SMB vuln (MS17-010)
│    🐛 Patched by Microsoft — March 2017
│    💀 WannaCry hit — May 2017
│
│    🎯 If you PATCHED: 🛡️ 100% SAFE!
│    🎯 If you DIDN'T:  💀 200,000+ systems GONE!
│    ═══════════════════════════════════════════════════════════════════

   🔧 WHY PATCHING IS #1:
   ────────────────────────────────────────
   ✅ Fixes KNOWN vulnerabilities
   ✅ Prevents WORMS (they need unpatched vulns!)
   ✅ Closes the door worms/exploits use!
   ✅ Many breaches = UNPATCHED vulns! 😱
│
│    💡 "Patching is the most COST-EFFECTIVE security measure!"
│    ═══════════════════════════════════════════════════════════════════
```

| 🟢 Patch Type | 🔍 කරන දේ | 🗓️ කවදාද? | 🎯 භාවිතය |
|---|---|---|---|
| 🔴 **Security patch** | 🐛 Vulnerabilities fix! | 🆕 ASAP! (urgent) | 💀 Exploited vulns! |
| 🔵 **Critical patch** | 🔥 Major fixes! | 🗓️ Monthly | ⚙️ OS/app updates |
| 🟢 **Minor/optional** | ⬆️ Features! | 📅 As available | 🎁 Nice-to-have |
| 🔁 **Update** | 🆕 New version! | 🗓️ Scheduled | ⬆️ Latest features |

> 🟣 **ඔබට දැනෙන ප්‍රසිබල patch failures! 😱**
> ```
>    💀 WannaCry (2017):
│    ├── 🐛 "Unpatched Windows (no MS17-010)!"
│    ├── 🏥 **NHS England** — 🏥 **80,000 computers!** 😱
│    │      💰 Cost: **$120 MILLION** (!!) 💸
│    │      🏥 Patients turned away! A&E cancelled!
│    └── 🌍 **200,000+ systems** across 150 countries!
│
│    💀 NotPetya (2017):
│    ├── 🐛 "Unpatched Windows + lateral movement!"
│    ├── 💰 **$10 BILLION** (!!) 💸 — most expensive!
│    └── 📦 Maersk (shipping) — 💰 $300M loss!
│
│    ═══════════════════════════════════════════════════════════════════
│    💡 **LESSON: PATCH PROMPTLY!** 🔐
│    📅 "Microsoft Patch Tuesday" (2nd Tue/month) — plan around it!
│    ═══════════════════════════════════════════════════════════════════
> ```

## 17.2 🛡️ ② Antivirus / EDR — Block & Detect!

> ### 🔴 **"Antivirus / EDR — BLOCK & DETECT."**
> ### **"Malware **නවත්වන්න** + **detect** කරන්න!"**

```
   🛡️ ANTIVIRUS / EDR — CATCH & BLOCK!
   ═══════════════════════════════════════════════════════════════════

   🛡️ What it does:
   ├── 📥 **Scans** files/apps for malware! 🔍
   ├── 🚫 **Blocks** known malware! 🛑
   ├── 🔄 **Quarantines** infected files! 🔒
   ├── 🔄 **Updates** signatures! ⬆️ (daily!)
   └── 🛡️ **EDR** = **E**ndpoint **D**etection & **R**esponse (advanced!)
   ═══════════════════════════════════════════════════════════════════

   🛡️ EDR vs BASIC ANTIVIRUS:
   ═══════════════════════════════════════════════════════════════════
   🛡️ AV:     🔍 Scan + block known malware (signature-based)
   🛡️ EDR:    + 🧠 Behavior analysis (suspicious activity!)
               + 📊 Threat hunting (proactive!)
               + 📡 Remote response (isolate device!)
               + 🔍 Rootkit/fileless detection!
   ═══════════════════════════════════════════════════════════════════

   🟢 EDR CAPABILITIES:
   ────────────────────────────────────────
   🧠 Behavior analysis — "මේ app එක අනිත් apps එක්ක කරන දේ සාමාන්‍යයිද?"
   📊 Threat hunting — 🔍 analysts proactively hunt!
   📡 Remote response — 🔒 "මේ device එක **isolate** කරන්න!" (remote!)
   📋 Forensic memory — 🔬 "Memory එකේ fileless malware හොයන්න!"
   ═══════════════════════════════════════════════════════════════════

   🟣 ඔබේ ජීවිතයේ EDR/AV examples:
   ────────────────────────────────────────
   🛡️ **Windows Defender** (built-in! 🪟) — EDR for consumers!
   🛡️ **Microsoft Defender for Endpoint** — enterprise
   🛡️ **CrowdStrike Falcon** — industry leader
   🛡️ **SentinelOne** — AI-powered
   🛡️ **ESET / Kaspersky / Bitdefender** — AV
│
│    💡 ඔබේ ජීවිතයේ 🟢 **Windows Defender** ON කරන්න!
│       (Settings → Windows Security → Virus & threat protection)
│    ═══════════════════════════════════════════════════════════════════
> ```

## 17.3 🔒 ③ Least Privilege — Limit the Damage!

> ### 🔴 **"Least Privilege — LIMIT THE DAMAGE."**
> ### **"Malware එකට **ලොකු damage කරන privileges දෙන්න එපා!**"** (Week 4!)

```
   🔒 LEAST PRIVILEGE — BIGGEST "LIMIT DAMAGE" TOOL!
   ═══════════════════════════════════════════════════════════════════

   🦠 Assume MALWARE GOT IN (100%). Question: how MUCH damage?
│
│    👤 Regular user account (no admin!)
│    ├── 💻 ඔබගේ files modify! 😱
│    ├── 📁 Other users' files? 🚫 (cannot!)
│    ├── 🔧 System settings? 🚫 (cannot!)
│    ├── 👑 System files? 🚫 (cannot!)
│    └── 🏢 Network spread? 🚫 (limited!)
│
│    👑 Admin account (FULL access!)
│    ├── 💻 ඔබගේ files modify! 😱
│    ├── 📁 Other users' files? 😱 (CAN!)
│    ├── 🔧 System settings? 😱 (CAN!)
│    ├── 👑 System files? 😱 (CAN!)
│    ├── 🌐 Network: 💀 INSTALL ANYTHING! (CAN!)
│    └── 💀 DISABLE SECURITY! (CAN!)
│
│    💡 LEAST PRIVILEGE = "හැම user ටම ඔහුට ඕන පමණක් දෙන්න!"
│    ═══════════════════════════════════════════════════════════════════

   🦠 WORM එකකට least privilege! 😱
│
│    👤 Standard user infected → 🐛 worm එක **STOP** කරන්න බැරියි! 🛡️
│    (network exploit ට admin/admin creds ඕන!)
│
│    👑 Admin infected → 🐛 worm එක **නිදහස්!** 💀
│    (privilege escalation කරලා හැමත්මටම යනවා!)
│    ═══════════════════════════════════════════════════════════════════
```

> 🟣 **Least privilege examples (ඔබේ ජීවිතයේ!):**
> - 🖥️ **ඔබේ laptop** — 🛡️ "Run as Administrator" හැම විටම **නැත**! (Week 2/4 principle! 🔒)
│    💡 "Admin ලෙස install කරන්න ඕන නම් ඒක **prompt** කරන්න — කවදාවත් permanent නොකරන්න!"
│
│    - 🏛️ **Bank teller** — 👤 Cashier ට **withdraw $50,000** කරන privilege **නැත**! 🔒
│      💡 "least exposure" (Week 5!) + "least privilege" (Week 4/6!) 🎯
│
│    - 🏥 **Hospital** — 👨‍⚕️ Nurse ට **doctor ගේ records** access නැත! 🔐
│      (RBAC — Week 4! 👥)
│
│    💡 **මතක තියාගන්න (Weeks 2, 4, 5, 6 connect!):**
│    ═══════════════════════════════════════════════════════════════════
│    🔒 Least privilege (W4) + 🔒 Least exposure (W5) = 🛡️ DAMAGE LIMITED!
│    ═══════════════════════════════════════════════════════════════════
> ```

## 17.4 👤 ④ Awareness — Train the Users!

> ### 🔴 **"Awareness — TRAIN THE USERS."**
> ### **"ඔබ පළමු defence line!"** 👆🛡️

```
   👤 USER AWARENESS — THE FIRST LINE OF DEFENSE!
   ═══════════════════════════════════════════════════════════════════

   🔴 "HUMAN FACTOR" — most infections start with a USER ACTION!
│
│    👤 If users are TRAINED:
│    ├── 📧 Phishing email → 👆 user spots it! 🛡️ "Fake link!"
│    ├── 📥 Download → 🤔 user checks source! 🔍
│    ├── 💾 USB → ❌ user rejects unknown! 🛑
│    └── 🦠 Malware → 🛡️ AV blocks + user reports! 🚨
│
│    👤 If users are UNTRAINED:
│    ├── 📧 Phishing → 👆 clicks! 😱 → 🦠
│    ├── 📥 Download → 😤 installs! 💀
│    └── 😈 → CATASTROPHE! 💥
│
│    ═══════════════════════════════════════════════════════════════════
│    🎓 "User awareness = FRONTLINE DEFENCE!" 👤🛡️
│    ═══════════════════════════════════════════════════════════════════

   👤 WHAT TO TRAIN:
   ────────────────────────────────────────
   📧 1. Phishing recognition — 🚩 red flags!
   🔗 2. Don't click unknown links! 🚫
   📥 3. Verify download sources! ✅
   💾 4. Don't use unknown USB drives! 🚫
   🔑 5. Strong passwords + MFA! 🔐
   📊 6. Report suspicious activity! 🚨
   🧹 7. Keep software UPDATED! 🔄
│
│    🟢 ඔබේ ජීවිතයේ:
│    🏫 University students → 🎓 phishing workshops!
│    🏢 Company → 📋 annual security training!
│    👨‍👩‍👧‍👦 Family → 💡 parents teach kids!
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🚩 Phishing Red Flags (ඔබට ඉතාමත් වැදගත්!):**
> ```
>    🔴 ① Urgency/pressure! "Act NOW!" "Account will be closed!"
│    🔴 ② Suspicious sender! "noreply@bank-lk-**secure**.com" (fake!)
│    🔴 ③ Generic greeting! "Dear Customer" (not your name!)
│    🔴 ④ Spelling/grammar errors! 🇱🇰 "Dear valued costumer"
│    🔴 ⑤ Urgent money request! "Send $500 NOW!" 💸
│    🔴 ⑥ Weird link! "http://ban**k**-lk.com" (hover to check!)
│    🔴 ⑦ Unexpected attachment! ".exe", ".scr", ".html"
│    ═══════════════════════════════════════════════════════════════════
│    💡 GOLDEN RULE: 🔴 **Hover over links to see the REAL URL!**
│       + Only open banking from the app/bookmark, NOT email! 🏦
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"**Patch** — fix vulnerabilities."*
> 🔴 *"**Antivirus / EDR** — block & detect."*
> 🔴 *"**Least privilege** — limit the damage."*
> 🔴 *"**Awareness** — train the users."*

---

# Part 18: 🔍 Detection Methods — 3ක්!

> ### 🟢 **"Signature-based — matches known malware. Behaviour-based — spots suspicious actions. Sandboxing — runs it SAFELY first."**

```
   🔍 DETECTION METHODS — 3ක්!
   ═══════════════════════════════════════════════════════════════════

   🔬 Signature-based         🧠 Behaviour-based        📦 Sandboxing
   "matches KNOWN            "spots SUSPICIOUS         "RUNS IT SAFELY
    MALWARE"                   ACTIONS"                  FIRST!"
   ─────────────────          ─────────────────        ─────────────────
   📚 Known malware DB        👀 What app DOES          🏃 Isolated env
   🔍 Fingerprint match!      🦠 Abnormal behavior!     🔒 No real damage!
        │                          │                        │
        ▼                          ▼                        ▼
   ✅ Fast & accurate         ✅ NEW/zero-day!         ✅ See behaviour
   ✅ Low false positives     ✅ Malware-independent   ✅ C2 detected!
   ❌ Zero-day miss! 🔴       ❌ FP possible            ❌ Resource-heavy
   ❌ DB update ඕන!          ❌ Baseline needed         ❌ Evasion possible
   ═══════════════════════════════════════════════════════════════════
```

> 💡 **Week 5 එකේ IDS detection methods සමඟ comparison — එකම concept!**
> ```
>    Week 5 (IDS/IPS):           Week 6 (Malware):
>    ─────────────────           ─────────────────
>    🔬 Signature-based          🔬 Signature-based     (SAME!)
>    🧠 Anomaly-based            🧠 Behaviour-based     (= anomaly!)
│
│    🆕 Week 6 adds: 📦 Sandboxing (run it safely first!)
│    ═══════════════════════════════════════════════════════════════════
> ```

## 18.1 📦 Sandboxing — Run it Safely!

> ### 🔴 **"Sandboxing — RUNS IT SAFELY FIRST."**

```
   📦 SANDBOXING — THE SAFE TESTING GROUND! 🏖️
   ═══════════════════════════════════════════════════════════════════

   🦠 "මේ malware එක safe ද?" — ඔබේ real PC එකේ **නොතබා** test! 🧪
│
│    📦 SANDBOX = 🔒 isolated, disposable environment!
│
│    ┌──────────────────────────────────────────────────┐
│    │  🧪 SANDBOX ENVIRONMENT                          │
│    │                                                   │
│    │  📦 "Invoice.pdf.exe"  🦠 uploaded!              │
│    │  🖥️ Isolated VM / container                     │
│    │  🌐 Network: simulated / filtered                │
│    │  💾 Files: throwaway                             │
│    │  ⏱️ Timeout: 5-10 minutes!                       │
│    │  📊 Recorded: ALL behavior!                      │
│    │                                                   │
│    │  🦠 What it does:                                 │
│    │  ├── 📝 Writes to registry? 📋                   │
│    │  ├── 📡 Connects to C2? 🌍 → 🚨 DETECTED!        │
│    │  ├── 🔐 Tries to encrypt? 💾 → 🚨 DETECTED!       │
│    │  ├── 📂 Modifies system files? 🛡️ → 🚨 DETECTED!  │
│    │  └── ⌨️ Keylogs? → 🚨 DETECTED!                  │
│    │                                                   │
│    │  📊 VERDICT: 🦠 MALWARE! (or ✅ safe)             │
│    │  🗑️ Sandbox destroyed! Nothing escaped! ✅        │
│    └──────────────────────────────────────────────────┘
│
│    ═══════════════════════════════════════════════════════════════════
│    🎯 "runs it SAFELY first" — real system එකට touch කරන්නේ නැත! 🛡️
│    ═══════════════════════════════════════════════════════════════════
```

> 🟣 **Sandboxing examples:**
> - 🛡️ **Windows Defender** — 🏖️ cloud sandbox! (files analyzed in Microsoft cloud!)
│    💡 "Sent to Microsoft for analysis" pop-up! 🖥️☁️
> - 🌐 **VirusTotal** (virustotal.com) — 📤 upload file → 🔍 70+ AV engines scan!
│    🟢 "Don't upload confidential files!" ⚠️
> - ☁️ **AWS S3 / Gmail** — 📦 attachments auto-sandboxed!
│    💡 Gmail "**BLOCKED** (possible virus)" warning! 📧🛑
> - 🔬 **Cuckoo/CAPE Sandbox** — 🧪 automated dynamic analysis
│    🟢 "3. ඔබේ malware file එක sandbox එකට upload කරන්න! Observe!"

## 18.2 🧠 Behaviour-based — Suspicious Actions

> ### 🔴 **"Behaviour-based — spots SUSPICIOUS ACTIONS."**

```
   🧠 BEHAVIOUR-BASED — "ඒක කරන දේ බලන්න!"
   ═══════════════════════════════════════════════════════════════════

   👀 "මේ app එක NORMAL ද? BEHAVIOUR බලන්න!"
│
│    🦠 Suspicious behaviours:
│    ├── 🔧 Startup entries added (persistence!) ⚙️
│    ├── 🔑 Keylogging activity! ⌨️
│    ├── 📡 Unexpected data leaving! 🌐
│    ├── 🔐 File encryption activity! 🔒
│    ├── 🛡️ AV being disabled! (!!) 🚫
│    └── 👑 Privilege escalation! (user → admin!) ⬆️
│
│    💡 Malware NEW variant → no signature! 😱
│    🧠 BEHAVIOUR SAME! → 🚨 DETECTED!
│
│    ═══════════════════════════════════════════════════════════════════
│    🎯 "මම unknown app එකක් ක්‍රියාත්මක කළා" — monitor!
│    🛡️ ඒක malware! Block it! 🚫
│    ═══════════════════════════════════════════════════════════════════
> ```

## 18.3 🔬 Signature-based — Known Malware

> ### 🔴 **"Signature-based — matches KNOWN MALWARE."**

```
   🔬 SIGNATURE-BASED — "Fingerprint matching!"
   ═══════════════════════════════════════════════════════════════════

   📚 MALWARE SIGNATURE DATABASE:
   ┌──────────────────────────────────────────────────┐
   │ 🦠 Known malware fingerprints                   │
   │ ├── 📄 File hash (MD5/SHA256) — Week 3! #️⃣     │
   │ ├── 🦠 Byte pattern (signature bytes)            │
   │ ├── 📜 Behaviour signature (what it does)        │
   │ └── 🌐 Network signature (C2 domains/IPs)        │
   └──────────────────────────────────────────────────┘
│
│    📦 "Invoice.pdf.exe" hash: d41d8cd98f00...
│         │
│    🔍 DB එකේ hash එකක් මේකට තියෙනවද?
│         ├── ✅ MATCH! → 🦠 MALWARE DETECTED!
│         │              🚫 QUARANTINE!
│         └── ❌ No match → 😱 (zero-day or variant!)
│
│    ⚠️ Malware එක 1 byte වෙනස් කළොත් hash එකත් වෙනස්!
│    😱 SIGNATURE MISS! 🔴
│
│    ═══════════════════════════════════════════════════════════════════
│    💡 ඒ නිසා BEHAVIOUR-based + SANDBOX ඕන! (zero-day catch කරන්න!)
│    ═══════════════════════════════════════════════════════════════════
> ```

## 18.4 📊 Detection Methods — Comparison

| Method | 🔑 එක වාක්‍යයෙන් | Zero-day? | FP risk | 🟢 වාසි | 🔴 අඩුකම | Example |
|---|---|---|---|---|---|---|
| 🔬 **Signature** | "matches known malware" | ❌ **miss!** | ✅ අඩු | 🚀 වේගවත්, accurate | 🔄 DB updates ඕන | 🛡️ AV traditional |
| 🧠 **Behaviour** | "spots suspicious actions" | ✅ **ඔව්!** | 🟡 මධ්‍යම | 🦠 new variants දලාගනී | 📊 Baseline needed | 🛡️ EDR, heuristic AV |
| 📦 **Sandboxing** | "runs it safely first" | ✅ **ඔව්!** | ✅ අඩු | 📊 සම්පූර්ණ behavior! | 🖥️ Resource-heavy | ☁️ VirusTotal, Gmail |

> 🎯 **Best Practice:** 🔬 + 🧠 + 📦 **තුනම එකට!** (multi-layered detection) 🌟

---

# Part 19: 🚑 Response & Recovery — 5 Steps!

> ### 🔴 **"Isolate → Eradicate → Restore → Investigate → Learn"**
> ### **Incident response එකකට **5 steps**!**

```
   🚑 RESPONSE & RECOVERY — 5 STEPS!
   ═══════════════════════════════════════════════════════════════════

   ① 🔌 ISOLATE
   ──────────────────
   📡 "disconnect the infected device IMMEDIATELY!"
   🔌 Unplug network cable / airplane mode! ✈️
   📱 Turn off Wi-Fi! 📴
   🛡️ Goal: STOP SPREAD before it's everywhere! 🛑
│
│    ❌ WRONG: 😰 "දැනටම ඒක fix කරන්න බලන්න..."
│       🦠 → 🖥️ → 🖥️ → 🖥️ 🌍 ALL INFECTED! (minutes!)
│
│    ✅ RIGHT: 🔌 ISOLATE FIRST, fix later! ✅
│
│    💡 If enterprise: EDR remote isolation! 📡
│
│
│   ② 🧹 ERADICATE
   ──────────────────
   🦠 "remove the MALWARE — or REBUILD the system!"
   🛡️ AV scan + quarantine! 🔒
   🔄 Full system scan!
   💻 If rootkit: 🏗️ REBUILD from scratch!
   📝 Document what was found! 📋
│
│
│   ③ 💾 RESTORE
   ──────────────────
   ✅ "recover CLEAN data from OFFLINE backups!"
   💾 Restore from offline/tested backup! 🟢
   📊 Verify data integrity! 🔍
   🔄 Patch/update before reconnecting! 🔐
│
│
│   ④ 🔍 INVESTIGATE
   ──────────────────
   🔎 "find the ENTRY POINT and CLOSE IT!"
   ❓ HOW did it get in? Entry vector find!
   📊 What was accessed? Data breach scope!
   📋 Timeline reconstruct! ⏱️
│
│
│   ⑤ 📚 LEARN
   ──────────────────
   🔄 "UPDATE DEFENCES to prevent a REPEAT!"
   📋 What went wrong? Root cause!
   🛡️ What controls to add/improve?
   👤 Train users! 👆
│
│    ═══════════════════════════════════════════════════════════════════
│    🎓 "Attackers **repeat** successful tactics — learn or repeat!"
│    ═══════════════════════════════════════════════════════════════════
```

> 🎓 **🎯 Exam Tip — මේ 5 එකට letters!**
> ```
>    🔌 **I**solate  →  🧹 **E**radicate  →  💾 **R**estore  →  🔍 **I**nvestigate  →  📚 **L**earn
│
│    I - E - R - I - L  =  **"IERIL"** 🎯
│
│    💡 "මට මතක: **I** **E** **R** **I** **L** ඔබට **ඔබේ ජීවිතය** ආරක්ෂා කරනවා!"
│       (personal mnemonic — ඔබට ඕන කියන්න!) 😂
│    ═══════════════════════════════════════════════════════════════════
```

> 🟣 **🧪 Full Scenario — Ransomware at University! 🏫**
> ```
>    🎬 09:00 — 💻 Lab PC-15 screen encrypted! 🔐 "PAY 2 BTC!"
│
│    ① 🔌 ISOLATE:
│       ├── 🔌 unplug network cable!
│       ├── 📡 disable switch port! (Poison-antidote)
│       └── ✅ Spread STOPPED! (5 more PCs saved!)
│
│    ② 🧹 ERADICATE:
│       ├── 🦠 scan → 🧹 clean other 4 infected!
│       ├── 🔒 quarantine malware!
│       └── 📋 document incident!
│
│    ③ 💾 RESTORE:
│       ├── 💾 restore from offline backup (yesterday's)!
│       ├── 📊 verify! ✅ (tests passed!)
│       └── 🔄 patch ALL before reconnect! 🔐
│
│    ④ 🔍 INVESTIGATE:
│       ├── ❓ entry point: 📧 phishing email to student!
│       ├── ⏱️ timeline: 3 days undetected!
│       └── 📊 scope: 5 PCs, no data leaked (DLP saved! ✅)
│
│    ⑤ 📚 LEARN:
│       ├── 📋 Email filtering rules strengthen!
│       ├── 👆 student awareness session! 📢
│       ├── 🔐 MFA enforce everywhere! 🔑
│       └── 💾 3-2-1 backup policy adopt! (1 offline!)
│
│    ═══════════════════════════════════════════════════════════════════
│    🎯 RESULT: 🏫 Recovered in 4 hours, NO ransom paid, NO data loss! 🎉
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"**Isolate**: disconnect the infected device immediately."*
> 🔴 *"**Eradicate**: remove the malware — **or rebuild the system**."*
> 🔴 *"**Restore**: recover clean data from **offline backups**."*
> 🔵 *"**Investigate**: find the entry point and **close it**."*
> 🔵 *"**Learn**: update defences to **prevent a repeat**."*

---

# Part 20: 🛡️ Defence in Depth vs. Malware

> ### 🔴 **"NO single tool stops EVERYTHING — layer PREVENTION, DETECTION, and RECOVERY."**
> ### 🔴 **"ASSUME something EVENTUALLY GETS THROUGH — and be ready to RECOVER."**

```
   🛡️ DEFENCE IN DEPTH vs MALWARE — LAYERS!
   ═══════════════════════════════════════════════════════════════════

   ╔═════════════════════════════════════════════════════════════════╗
   ║  📧🆔 / 🌐 WEB FILTERING                                      ║
   ║  ─────────────────────                                       ║
   ║  🎯 Catches: 📧 phishing, 💾 bad attachments, 🌐 bad sites     ║
   ║  🛑 Blocks BEFORE delivery!                                  ║
   ╚══════════════════════════════════════════════╤════════════════╝
                                                    │ 😈 gets through
                                                    ▼
   ╔═════════════════════════════════════════════════════════════════╗
   ║  🔥 FIREWALL & 🛡️ IPS                                        ║
   ║  ─────────────────────                                       ║
   ║  🎯 Catches: 🌐 malware traffic, 🐛 exploits, 📡 C2!         ║
   ║  🛡️ Network-level defense!                                   ║
   ╚══════════════════════════════════════════════╤════════════════╝
                                                    │ 😈 gets through
                                                    ▼
   ╔═════════════════════════════════════════════════════════════════╗
   ║  🛡️ ANTIVIRUS & EDR                                         ║
   ║  ─────────────────────                                       ║
   ║  🎯 Catches: 🦠 malware on endpoint! (signature + behavior!)   ║
   ║  🛡️ Host-level defense!                                      ║
   ╚══════════════════════════════════════════════╤════════════════╝
                                                    │ 😈 gets through
                                                    ▼
   ╔═════════════════════════════════════════════════════════════════╗
   ║  🔧 PATCHING & 🔒 LEAST PRIVILEGE                            ║
   ║  ─────────────────────────────                               ║
   ║  🎯 Catches: 🐛 exploits (close holes!), 🔒 limits damage!   ║
   ║  🛡️ Preventive layer!                                        ║
   ╚══════════════════════════════════════════════╤════════════════╝
                                                    │ 😈 gets through
                                                    ▼
   ╔═════════════════════════════════════════════════════════════════╗
   ║  💾 BACKUPS — RECOVER!                                        ║
   ║  ─────────────────────                                       ║
   ║  🎯 Catches: 💀 ransomware, data destruction!                 ║
   ║  ✅ "Assume breach — be READY to recover!"                    ║
   ╚═════════════════════════════════════════════╤═════════════════╝
                                                 ▼
                    🎯🛡️🛡️🛡️ **RECOVERED & PROTECTED!** 🛡️🛡️🛡️
   ═══════════════════════════════════════════════════════════════════
   🔴 "Assume something eventually gets through — and be ready to RECOVER!"
   ═══════════════════════════════════════════════════════════════════
```

| Layer | 🛡️ Control | 🎯 ඒක කරන දේ | 🔴 Attack එකකට |
|---|---|---|---|
| 1️⃣ | 📧🆔 **Email/web filtering** | 📧 phishing + 💾 attachments block | 🚫 **Delivery** block! |
| 2️⃣ | 🔥 **Firewall & IPS** | 🌐 network attacks, 📡 C2 | 🛡️ **Network** protect! |
| 3️⃣ | 🛡️ **Antivirus & EDR** | 🦠 endpoint malware | 🚫 **Execution** stop! |
| 4️⃣ | 🔧 **Patching & least priv** | 🐛 holes closed, damage limited | 🛡️ **Exploit** prevent! |
| 5️⃣ | 💾 **Backups** | 💀 ransomware damage | ✅ **Recovery!** |

> 🔴 **"Assume something EVENTUALLY GETS THROUGH!"** 😱
> ```
>    🤔 "අපිට ඒක break කරන්න බැරිද?" — **නැහැ!** 😈
│
│    😈 Advanced attacker → ඔබගේ ඒ 5 layers ඇතිත් bypass!
│    💡 ඒ නිසා: **"Assume breach"** mindset! 🔐
│
│    🏛️ "Assume breach" = "ඔබ ඔබේ system එක compromise වුණා කියලා
│       හිතන්න — ඊට අනුව plan කරන්න!" (NIST phrase!)
│
│    🛡️ Planning questions:
│    ├── 🤔 "අපේ sensitive data කොහේද?"
│    ├── 🤔 "ඒක compromise වුණොත් impact කුමක්ද?"
│    ├── 🤔 "Attack detect කරන්න කොහොමද?"
│    └── 🤔 "අපිට recover කරන්න පුළුවන්ද?"
│
│    ═══════════════════════════════════════════════════════════════════
│    🔴 "Assume something eventually gets through —
│        and BE READY TO RECOVER!" 🎯
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🟢 3-2-1 Backup Rule (ඉතාමත් important!):**
> ```
>    💾 3 copies of your data
>    📀 2 different media/storage types
>    🌍 1 offsite (different location!)
│
│    🏫 University example:
│    ├── 💾 Copy 1: Work laptop (local)
│    ├── 🖥️ Copy 2: Network share (fast restore)
│    └── 🌐 Copy 3: Cloud/remote (offsite — fire safe! 🔥)
│
│    ⚠️ + ransomware-proof: 1 copy **OFFLINE** (disconnected)! 🔌
│    ⚠️ + **TESTED** — actually verify restore works! ✅
│
│    🦠 WannaCry එකේ NHS ට offline backups තිබුණේ නැතේ!
│       "backup තියෙනවා!" කිව්වා — ඒත් network එකේම!
│       🦠 → 🛑 ඒවාත් encrypt! 😱
│    💡 **OFFLINE** + **TESTED** = ඇත්තටම වැඩ කරන backup! ✅
│    ═══════════════════════════════════════════════════════════════════
> ```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"**No single tool stops everything** — layer **prevention, detection, and recovery**."*
> 🔴 *"**Assume something eventually gets through** — and **be ready to recover**."*

---

# Part 21: 🎯 Key Takeaways

> ### 🔴 **4 Key Takeaways — ඔබේ Lecture එකේ closing!**

```
   🎯 KEY TAKEAWAYS — Week 6!
   ═══════════════════════════════════════════════════════════════════

   ① 🦠 "Malware is ANY software built to cause HARM!"
   ② 🦠 "Know the TYPES: viruses, worms, trojans, ransomware
         DIFFER in HOW THEY SPREAD!"
   ③ 👤 "PEOPLE are targeted: USER AWARENESS = FRONTLINE DEFENCE!"
   ④ 🛡️ "DEFENCE IN DEPTH: PREVENT, DETECT, and RECOVER!"

   ═══════════════════════════════════════════════════════════════════
```

| # | 🔴 Takeaway | 🔑 එක වාක්‍යයෙන් |
|---|---|---|
| ① | 🦠 **Malware = harm software** | "ඔබට ඔබගේ කරන්න නැති දේ කරන software!" |
| ② | 🦠 **Know the types** | "Virus 🧬 / Worm 🐛 / Trojan 🐴 / Ransomware 💰 — spread කරන ආකාරය වෙනස්!" |
| ③ | 👤 **People are targeted** | "ඔබ **first line** ආරක්ෂාව! Awareness critical!" |
| ④ | 🛡️ **Defence in depth** | "**Prevent** 🔧, **Detect** 🔍, **Recover** 💾 — 3ම!" |

---

# Part 22: ❓ Self-Check Questions

## 🦠 What is malware & how it spreads

**Q1.** Malware කියනුමේ මොකක්ද? ඒකගේ 4 ප්‍රධාන ඉලක්ක (goals) මොනවාද?

**Q2.** Malware delivery vectors 4ක් name කරන්න. ඒවායේ අතර **user action** අවශ්‍යද?

**Q3.** 🔴 "Human factor" එක malware වලට ඉතාමත් වැදගත් ඇයි?

## 🦠 Types

**Q4.** 🦠 Virus එකක 4 features මොනවාද?

**Q5.** 🐛 Worm එකක 4 features මොනවාද? ඒක virus එකකට වඩා අඩු කරන්නේ ඇයි?

**Q6.** 🐴 Trojan එකක 4 features මොනවාද? Greek mythology එකේ මේකට example එකක් දෙන්න.

**Q7.** 🦠 vs 🐛 vs 🐴 — තුනම compare කරන table එකක් සකස් කරන්න (structure, spread, user action, purpose, speed).

**Q8.** 💰 Ransomware එකක 4 features මොනවාද? ඔබේ Lecture එකේ WannaCry example එකේ කොච්චර ද?

**Q9.** 💰 Ransomware "In Action" එකේ 4 steps මොනවාද?

**Q10.** 🕵️ Spyware, ⌨️ Keylogger, 📢 Adware — එක් එක්කක් define කරන්න + "stealthy" කියන feature එක explain කරන්න.

**Q11.** 🎭 Rootkit එකක 4 features මොනවාද? ඒක remove කරන්න අමාරු ඇයි?

**Q12.** 🤖 Botnet එකක් කියනුමේ මොකක්ද? Diagram එක draw කරලා C&C role එක explain කරන්න.

**Q13.** 💣 Logic bomb, 👻 Fileless malware, 🎯 APT, 🗑️ PUPs — එක් එක්කක් define කරන්න (2 sentences each).

## 🔄 Behaviour

**Q14.** 🔄 Malware Attack Lifecycle එකේ 5 stages මොනවාද?

**Q15.** 🔴 "Break any single stage and the attack fails" — ඒක ඇයි ප්‍රතිබහතිද?

**Q16.** 🚨 Signs of infection 5ක් name කරන්න.

## 🛡️ Mitigation

**Q17.** 🛡️ Mitigation: Prevention එකේ 4 controls මොනවාද? එක් එක් control එක ගැන 2 sentences ලියන්න.

**Q18.** 🔧 Patching ඇයි malware mitigation එකේ #1 ලෙස තියෙනවද?

**Q19.** 🔍 Detection methods 3ක් name කරන්න. Zero-day catch කරන්න කුමක් හොඳම?

**Q20.** 📦 Sandboxing කියන්නේ මොකක්ද? ඒක ඇතුලත් කරන දේ ලියන්න.

**Q21.** 🚑 Response & Recovery එකේ 5 steps මොනවාද? පළමු step එක ඇයි ඉතාමත් වැදගත්?

**Q22.** 🛡️ Defence in depth layers 5ක් name කරන්න. 🔴 "Assume something eventually gets through" — ඒකෙන් අදහස් මොකක්ද?

## 🟣 Bonus

**Q23.** 🟣 **ඔබේ ජීවිතය පුරාම ගල්ලන්න!**
- (a) ඔබේ laptop එකේ කුමක් ද දැනටමත් malware ඇති? Check කරන්න!
- (b) ඔබ free downloads ගන්නවද? ඒවා Trojan ද?
- (c) ඔබ phishing ඉගෙනගන්න පුළුවන්ද?
- (d) Ransomware වලට ඔබ backups තියෙනවද? Offline ද?

**Q24.** 🟣 **Design Challenge:** ඔබේ University/ඔබේ organization එකට malware defence strategy එකක් propose කරන්න — prevention, detection, response, recovery layers ඇතිව! Diagram එකක් ඇඳන්න!

---

# Part 23: ✅ Answers

## 🦠 What is malware & how it spreads

**A1.** 🦠 **Malware** = malicious software built to **harm, steal, or take control** (ඔබට ඔබගේ කරන්නට නැති දේ කරන software එකක්!).

4 Goals:
| # | 🎯 Goal | උදාහරණය |
|---|---|---|
| 💰 | **Steal data** | 🔑 passwords, 📄 documents steal! |
| 💸 | **Extort money** | 💰 ransomware! (encrypt + demand) |
| 🕵️ | **Spy** | 🕵️ spyware, ⌨️ keylogger! |
| 🎮 | **Hijack resources** | ⛏️ crypto mining (CPU steal!) |

**A2.** 4 Delivery vectors:
| Vector | User action ඕනද? |
|---|---|
| 📧 **Phishing email** | ✅ **ඕන** — click! |
| ⬇️ **Malicious download** | ✅ **ඕන** — install! |
| 💾 **Infected USB drive** | ✅ **ඕන** — plug in! |
| 🌐 **Network exploit** | ❌ **ඕන නැත!!** 😱 (automatic!) |

> 🔴 **Network exploit එක තමයි භයකරණය** — user action නොකර ඔබේ machine එකට ඇතුළු වෙන්න පුළුවන්!

**A3.** 🔴 **"Human factor"** ඉතාමත් වැදගත් නිසා:
- 🔴 **"Most infections BEGIN with a USER ACTION!"** (Source exact!)
- 👆 Click, download, plug-in drive — **ඒක පමණක්!** 😰
- 💰 ඔබට (user) click කරන්න **5 seconds**! Hacker ට **$0**! 🎯
- 🔥 Technical attacks මගින් bypass කරන්න **ලොකු cost!** (firewall bypass 💰💰💰)
- 👉 ඒ නිසා 👤 **User Awareness = FRONTLINE DEFENCE!** 🛡️
> 💡 **MITIGATION එකේ 4න් එක "Awareness" — ඒක නිසාම!**

## 🦠 Types

**A4.** 🦠 **Virus** එකක 4 features:
1. 🔴 **Attaches to a host** — file/program එකකට embed වෙනවා!
2. 🔴 **Needs a trigger** — user ඒ file එක open කරනකම් run වෙනවා! (time bomb 💣)
3. 🔵 **Self-replicates** — අනිත් files තුළටම copy කරනවා!
4. 🔵 **Payload** — 💀 corrupt, 💀 delete, 💀 steal data!

**A5.** 🐛 **Worm** එකක 4 features:
1. 🔴 **Standalone** — self-contained, **host file එකක් ඕන නැත!**
2. 🔴 **Spreads itself** — networks **automatically** move!
3. 🔴 **Exploits flaws** — **unpatched vulnerabilities** exploit කරනවා!
4. 🔵 **Impact** — **worldwide in minutes!** + **clog networks!**

> **Virus එකට වඩා අඩු කරන්නේ ඇයි?** 🐛 ඒක **user action නැතුවම** + **network vulnerabilities** exploit කරලා **automatically** spread වෙනවා! ඒ නිසා 🐛 **minutes** ඇතුළත **ලෝකය පුරාම** යනවා! (Virus 🦠 කරන්න user run කරනකම් ඉන්න ඕන!)

**A6.** 🐴 **Trojan** එකක 4 features:
1. 🔴 **Disguised** — useful/legitimate software ලෙස **පෙනේ!**
2. 🔴 **Tricks the user** — victim එක **install** කරන්න රඳා පවතී!
3. 🔵 **Opens a backdoor** — attackers ට **remote access!**
4. 🔵 **No self-spread** — **එය replicate නොකරයි!**

> 🏛️ **Greek mythology example:** 🏛️ Greeks (ඔබගේ city එකට attack!) **ලොකු wooden horse** එකක් එළිමත් තුළටම ගත්තොත්! 🐴 ඇතුළේ **soldier 30ක්** සැඟවුණා! 🗡️ රාත්‍රීයේ දොරු **ඇරලා** city එක **ගත්තා!** 💀
> 💡 Trojan එකත් එහෙමයි — පිටතින් **ආරක්ෂිතයි** කියලා ඇතුළටම **ඔබව** attack! 😱

**A7.** 🦠 vs 🐛 vs 🐴:

| 🔍 Criteria | 🦠 **Virus** | 🐛 **Worm** | 🐴 **Trojan** |
|---|---|---|---|
| **Structure** | 🧬 **Attaches** to host file | 📦 **Standalone** program | 🎭 **Disguised** as useful |
| **Spread** | 🔄 Replicates into files | 🔄 **Spreads by itself** (network) | 👆 User **installs** it |
| **User action?** | ✅ ඕන (trigger!) | ❌ **ඕන නැත!** | ✅ ඕන (tricked!) |
| **Exploits vulns?** | ❌ | ✅ **ඔව්!** network flaws | ❌ |
| **Speed** | 🐌 සෙමින් | 🐇 **minutes!** | 🐌 user install කරනකම් |
| **Purpose** | 💀 Corrupt/delete data | 🌊 **Clog networks** fast | 🚪 **Backdoor** → remote access |
| **Self-spread?** | 🔄 ඔව් (files හරහා) | 🐛 ඔව් (network!) | ❌ **නැහැ!** |

**A8.** 💰 **Ransomware** එකක 4 features:
1. 🔴 **Encrypts data** — 🔑 key **only the attacker holds!**
2. 🔴 **Demands payment** — **cryptocurrency** (Bitcoin) ලෙස! 💸
3. 🔵 **Time pressure** — ⏰ permanent loss / data leak threaten!
4. 🔴 **WannaCry (2017)** — 🐛 SMB flaw මගින් **200,000+ systems!**

> 🛡️ **Best defence: OFFLINE, TESTED backups — NOT PAYING!** (lecture exact!)

**A9.** 💰 **4 steps:**
1. 🦠 **Infect** — user opens file!
2. 🔐 **Encrypt** — files locked! 🔒
3. 💰 **Ransom** — pay in crypto! 💸
4. 💾 **Recover** — restore from backup! ✅

> 🔴 *"The REAL defence is OFFLINE, TESTED backups — paying RARELY gets your data back!"*

**A10.**
- 🕵️ **Spyware** = secretly monitors activity & **steals information** (📸 screen, 📷 webcam, 🎤 mic!)
- ⌨️ **Keylogger** = **records keystrokes** to capture **passwords** (🔑 NimalBank1234 capture!)
- 📢 **Adware** = floods with **ads** + **tracks browsing** (😤 annoying + privacy loss)

> 🔵 **"Stealthy"** = 😈 ඒවා **free downloads සමඟ bundle** කරලා එනවා! ⬇️ "Free eBook reader!" + 🎁 spyware bundle! ඒ නිසා ඔබට දැනෙන්නේ නැත!

**A11.** 🎭 **Rootkit** 4 features:
1. 🔴 **Hides deep in system** with **high privileges** (👑 root/admin!)
2. 🔴 **Evades detection** — conceals **files, processes, and itself!**
3. 💀 **Full control** — attacker gets 👑 root access!
4. 🔴 **Hard to remove** — may require **REBUILDING the system!**

> 🎯 **ඇයි remove කරන්න අමාරු?** 😱 ඒක **ඇතුළේම hide** කරනවා! 🛡️ AV scan කරලා **"safe"** කියනවා — 😱 files/processes **අපේම නොපෙනේ!** 🫥 Format කරනත් **survive** කරනවා (BIOS ඇතුළේ!) — එකම එක **fresh OS install!** 🏗️

**A12.** 🤖 **Botnet** = 😈 attacker ගේ **remote control** යටතේ ඇති **infected computers ගොඩකගේ network එකක්** ("zombie army"!)

```
   😈 Attacker → 📡 → 🎛️ C&C Server → 📡 relays → 🧟 Zombie bots → 🎯 Victim
                (orders)  (relays)      (obey!)    (DDoS/spam/theft)
```
- 🎛️ **C&C (Command & Control)** = 😈 attacker ගේ **control center** — ඒක ඔක්කොම **command** කරනවා!
- 🧟 **Zombie bots** = infected machines — 😴 owner ට නොදැනුවම **orders obey** කරනවා!
- 🎯 **Victim** = 😈 **DDoS** (💥 crash කරනවා), **spam** (📧), **theft** (💰)

**A13.**
- 💣 **Logic bomb** = 📅 එකක **date** හෝ **condition** trigger වුණාම activate වෙන malicious code! (e.g., "IF date > April 15 THEN delete all!") ⏰💥
- 👻 **Fileless malware** = 🧠 **memory (RAM) එකේම run** වෙලා, 🛡️ disk එකේ **little/no trace** එකක් නොතබන malware! (PowerShell, LOLBins!) 🔴
- 🎯 **APT (Advanced Persistent Threat)** = 🕵️ **skilled attackers** ගේ **stealthy, long-term** (මාස/අවුරුදු ගණනක්) intrusions! (nation-state, SolarWinds!)
- 🗑️ **PUPs (Potentially Unwanted Programs)** = 🎁 legitimate software එකක් **bundle** කරලා ඇතුළට එන **unwanted programs!** 😤

**A14.** 🔄 **5 stages:**
1. 📦 **Delivery** — 📧 email, 💾 USB!
2. 🐛 **Exploit** — 💻 "run code"!
3. 💾 **Install** — 🔒 "persist"!
4. 📡 **C2** — 📡 "phone home"!
5. 💀 **Actions** — 💰 steal, 🔐 encrypt!

**A15.** 🔴 *"Break any single stage and the attack FAILS!"*

ඒක ඇයි ප්‍රතිබහතිද? — 🛡️ ඒක **defence in depth AGAIN!** (Week 5 principle repeat!) 🔴
```
   ඔබ එකම එක control එක block කළත්, අනිත් ඒවා attack එක නවත්වනවා!
   📦 Delivery: 🛡️ email filter block! 🛑 FAIL
   🐛 Exploit: 🛡️ patching! 🛑 FAIL
   💾 Install: 🛡️ EDR + least priv! 🛑 FAIL
   📡 C2: 🛡️ egress filter! 🛑 FAIL
   💀 Actions: 🛡️ backups! 🛑 MINIMAL DAMAGE!
```
> 🎓 ඔබ ඒ 5 stages ට ගණන 1, 2, 3, 4, 5 **ගණනය** කරන්න පුළුවන්! (kill chain! 🔗)

**A16.** 🚨 **5 signs of infection:**
1. 🐢 **Slowdowns** — device sluggish/crashes! 💻
2. 🎭 **Pop-ups & redirects** — unexpected ads/browser changes! 🌐
3. ⚙️ **Unknown processes** — strange programs in background! 🔍
4. 📡 **Odd network traffic** — data leaving at unusual times! 🕐
5. 🛡️ **Security disabled** — antivirus/updates mysteriously off! 🚫

> 💡 ඔබට **5ම** දැනුණොත් — 🦠 **immediately** action ගන්න!

**A17.** 🛡️ **4 prevention controls:**

| Control | කරන දේ | උදාහරණය |
|---|---|---|
| 🔧 **Patch** | fix **vulnerabilities**! | 🔐 Windows updates කරනවා — WannaCry නවත්වනවා! |
| 🛡️ **AV/EDR** | **block & detect**! | 🦠 malware detect + quarantine! |
| 🔒 **Least priv** | **limit damage**! | 👤 standard user (admin නොවේ) — worm stop! |
| 👤 **Awareness** | **train users**! | 👆 phishing recognize! ඔබ first line! |

**A18.** 🔧 **Patching** #1 ලෙස තියෙන්නේ ඇයි?

- ✅ **Fixes known vulnerabilities** — holes close වෙනවා!
- 🐛 **Prevents WORMS** — worms ට **unpatched vulns** ඕන! Patch කරලා worm ට exploit කරන්න කොහොමත් නැත! 🛡️
- 💰 **Most cost-effective** security measure! (ලාබ + effective!)
- 🦠 WannaCry පෙන්නුම: 🐛 Microsoft **March 2017** patch කළා, 🦠 **May 2017** attack කළා — 😱 **patch නොකළ systems 200,000!** (NHS $120M loss!)
- 📊 Studies show: breaches ගොඩක් **unpatched vulnerabilities** නිසා! 😱

> 💡 "If you patch → **100% safe** from that exploit!"

**A19.** 🔍 **3 detection methods:**
1. 🔬 **Signature-based** — matches **known** malware! (❌ zero-day miss)
2. 🧠 **Behaviour-based** — spots **suspicious actions**! (✅ new attacks!)
3. 📦 **Sandboxing** — **runs it safely first!** (✅ full behavior seen!)

> **Zero-day catch කරන්න කුමක් හොඳම?**
> - 🧠 **Behaviour-based** (suspicious actions detect!) ✅
> - 📦 **Sandboxing** (novel malware run කරලා observe!) ✅
> - 🔴 **Signature-based එකට ඒක බැහැ!** (new = no signature!)

> 🎯 **Best: තුනම එකට!** 🔬 (known) + 🧠 (suspicious) + 📦 (safe run) = full coverage!

**A20.** 📦 **Sandbox** = 🔒 malware එකක් **safe environment** එකක run කරලා ඒක **කරන දේ observe** කරන ක්‍රමය! (real system එකට touch කරන්නේ නැත!)

ඒක ඇතුලත් කරන දේ:
- 🧪 Isolated VM/container එකක run කරනවා (throwaway!)
- ⏱️ **Timeout** (5-10 min) — ඊට පස්සේ destroy!
- 📊 **ALL behavior record** කරනවා:
  ├── 📡 C2 connections? 🚨
  ├── 🔐 File encryption attempts? 🚨
  ├── 📂 System file changes? 🚨
  ├── ⌨️ Keylogging? 🚨
  └── 🛡️ AV disabling? 🚨
- 📊 **Verdict**: 🦠 MALWARE or ✅ SAFE

> 🟢 Examples: ☁️ **VirusTotal** (70+ AV engines), 🛡️ **Windows Defender cloud sandbox**, 📧 **Gmail attachment sandbox**!

**A21.** 🚑 **5 steps: I-E-R-I-L**

| # | Step | කරන දේ | ඇයි ඕන |
|---|---|---|---|
| 1 | 🔌 **Isolate** | infected device **disconnect!** | 🛑 **STOP SPREAD!** |
| 2 | 🧹 **Eradicate** | malware remove / rebuild! | 🦠 ඒකින් ඉවත්! |
| 3 | 💾 **Restore** | clean data from **offline backup**! | ✅ ඔබගේ data ආපහු! |
| 4 | 🔍 **Investigate** | entry point find & **close**! | 🚫 repeat නොවෙන! |
| 5 | 📚 **Learn** | defences **update**! | 🎓 ආපහුත් ආරක්ෂා! |

> 🔴 **ඇයි පළමු step එක (Isolate) ඉතාමත් වැදගත්?**
> ```
>    😈 1 infected PC → 🖥️🖥️🖥️🖥️ → 🌍 whole network in MINUTES!
│
│    🔌 Isolate කරන්න කලින්:
│    🦠 malware එක 🖥️ 1, 2, 3, 4, 5... **spread** වෙනවා! 😱
│
│    🔌 Isolate කරපු පසුව:
│    ✅ ඒ PC එක පමණක් ගැටුම! පුරාම **safe!** 🛡️
│
│    💡 "FIRST isolate, THEN fix!" — ඒක තමයි rule එක!
> ```

**A22.** 🛡️ **5 layers:**
1. 📧🆔 **Email/web filtering** — phishing, bad attachments!
2. 🔥 **Firewall & IPS** — network attacks, C2!
3. 🛡️ **Antivirus & EDR** — endpoint malware!
4. 🔧 **Patching & least privilege** — close holes, limit damage!
5. 💾 **Backups** — recovery!

🔴 *"Assume something eventually gets through — and be ready to RECOVER!"*
> 💡 අර්ථය: 😈 **කවදාවත් attacker ට** ඔබ නවත්වන්න **බැරි වෙයි!** 🛡️
> 🤝 ඒ නිසා "**assume breach**" mindset එකක් ගන්න! — 🤔 "අපේ data compromise වුණොත් අපට **impact** කුමක්ද?" "recover කරන්න **පුළුවන්ද**?" plan කරන්න!
> 💾 **Backups** = ඒ "recover" එකට **ultimate answer!** 🛡️

## 🟣 Bonus Answers

**A23.** 🟣 **ඔබේ ජීවිතය ගැන!**
- (a) ✅ **Check:** ① Windows Security scan run! ② Task Manager → unknown processes? ③ Startup tab check! ④ Browser home page normal? 🚨
- (b) 🛡️ **Trojan risk:** ⚠️ cracked/pirated = **Trojan බහ!** 🐴 ඔබ 100% ආරක්ෂිත නැත! 🔒 official source විතරයි!
- (c) 👆 **Awareness:** 🚩 phishing red flags පුරුදු වෙන්න ඕන! link hover check, urgency බය!
- (d) 💾 **Backups:** ⚠️ **OFFLINE** + **TESTED** backups තියෙනවද? ransomware වලට ready? 🛡️

**A24.** 🟣 **Sample strategy — University Campus:**

```
   ╔════════════════════════════════════════════════════════════╗
   ║  PREVENTION (වැටවීම වළකිනවා!)                               ║
   ║  📧 Email gateway + web filtering (phishing block!)        ║
   ║  🔧 Monthly patching (MS Patch Tuesday!)                   ║
   ║  👤 Awareness program (students + staff) 👆               ║
   ║  🔒 Least privilege (no admin for students!)              ║
   ║  🔐 MFA everywhere                                        ║
   ╚════════════════════════════════════════════════════════════╝
                              ▼
   ╔════════════════════════════════════════════════════════════╗
   ║  DETECTION (දකිනවා!)                                       ║
   ║  🛡️ EDR on all endpoints                                  ║
   ║  👁️ NIDS + IDS (perimeter + internal)                     ║
   ║  📊 Centralized logging + SIEM                            ║
   ║  🛡️ Sandboxed email attachments                           ║
   ║  👨‍💼 24/7 SOC team monitoring!                            ║
   ╚════════════════════════════════════════════════════════════╝
                              ▼
   ╔════════════════════════════════════════════════════════════╗
   ║  RESPONSE (ප්‍රතිචාර!)                                      ║
   ║  🚑 Documented IR plan (I-E-R-I-L!)                       ║
   ║  📡 EDR remote isolation capability                        ║
   ║  📞 Contact: IT helpdesk + campus security                ║
   ║  📋 Incident reporting + lessons learned                   ║
   ╚════════════════════════════════════════════════════════════╝
                              ▼
   ╔════════════════════════════════════════════════════════════╗
   ║  RECOVERY (නිවුණනය කරනවා!)                                 ║
   ║  💾 3-2-1 backups (1 OFFLINE + immutable!)               ║
   ║  ✅ Regularly TESTED restores!                             ║
   ║  🏗️ Rebuild capability (clean images)                     ║
   ║  📊 RTO/RPO targets defined                               ║
   ╚════════════════════════════════════════════════════════════╝
```
> 🎯 **ඇයි හොඳද?** — 🔴 "Assume breach!" 😈 ඇති නම් **ඒ 4 phase එකටම** ready! 🛡️
> 💡 **prevent → detect → respond → recover** = ඔබේ defence in depth cycle එක! 🎯

---

# Part 24: 🔜 Next Week Preview

```
   🔜 NEXT WEEK — Week 7!
   ═══════════════════════════════════════════════════════════════════

   🌐 NETWORK ATTACKS & MITIGATION
   ═══════════════════════════════════════════════════════════════════

   🎯 මේකින් ඉගෙන ගන්න යන දේ:
   ───────────────────────────────────────────────
   🔍 Reconnaissance & scanning (Nmap, port scan)
   💥 Common network attacks:
      ├── 🕵️ Sniffing (ARP spoofing, MAC flood)
      ├── 🔄 MITM attacks
      ├── 💥 DoS / DDoS (SYN flood, Smurf, Botnet)
      ├── 🕸️ DNS poisoning / spoofing
      ├── 🔌 Rogue access points
      └── 🐛 Exploits & privilege escalation
   🛡️ Mitigation: IDS/IPS, segmentation, encryption,
      rate limiting, anti-spoofing, WAF
   🎓 Distinction: malware (Week 6) vs network attacks (Week 7!)
   ═══════════════════════════════════════════════════════════════════

   💡 🔗 WEEK 6 → WEEK 7 connection:
   🦠 Worm (Week 6) → **network එකක් පුරාම spread!**
   🐛 ඒක **exploit** කරන්නේ → **network vulnerabilities!**
   👉 Week 7 එකේ attack කරන **එකම මාර්ගය** deep dive! 🌐
   🦠 Malware = **දේ (payload)**
   🌐 Network attack = **එකට යන මාර්ගය (channel)!**
   ═══════════════════════════════════════════════════════════════════
```

---

# Part 25: 📊 Course Progress

| Week | Topic | File | Status |
|---|---|---|---|
| 1 | Introduction to Information Security | `Week 01 - Introduction to Information Security.md` | ✅ |
| 2 | Physical Security | `Week 02 - Physical Security.md` | ✅ |
| 3 | Cryptography Concepts | `Week 03 - Cryptography Concepts.md` | ✅ |
| 4 | Access Control Mechanisms | `Week 04 - Access Control Mechanisms.md` | ✅ |
| 5 | Firewalls, IPS, IDS Technologies and Characteristics | `Week 05 - Firewalls, IPS, IDS Technologies and Characteristics.md` | ✅ |
| **6** | **Malicious Software & Mitigation** | **මේ file එක!** | ✅ |
| 7 | Network Attacks & Mitigation | — | ⬜ |
| 8.1 | Network Security Solutions | — | ⬜ |
| 8.2 | Network Security Solutions | — | ⬜ |
| 9 | Virtual Private Networks | — | ⬜ |
| 10 | Endpoint Protection Solutions | — | ⬜ |
| 11 | Endpoint Vulnerability Assessment | — | ⬜ |

> 📝 **ආයෙත් ඔබට ප්‍රතිලාභය:** Week 1 slides එකේ තිබුණු lecture outline එක 10-week එකක් ලෙස තිබේ, නමුත් actual course materials **12 lectures** ලෙස තිබේ (VPN = Week 9, Endpoint Protection = Week 10, Endpoint Vulnerability = Week 11).

---

## 🎉 Week 6 COMPLETE!

> ```
>  ╔══════════════════════════════════════════════════════╗
>  ║  🦠 Week 6: Malicious Software & Mitigation — DONE! ✅ ║
>  ║                                                      ║
>  ║  📊 Covered:                                         ║
>  ║  • 25 parts                                          ║
>  ║  • 12+ malware types with examples                  ║
>  ║  • Attack lifecycle (5 stages!)                      ║
>  ║  • IR steps (I-E-R-I-L!)                             ║
>  ║  • 24 self-check questions ✅                         ║
>  ╚══════════════════════════════════════════════════════╝
│
>  ╔══════════════════════════════════════════════════════╗
>  ║  🧠 CONCEPT CONNECTIONS (Weeks 2-6):                 ║
>  ║  • 🛡️ Defence in depth (W5) → W6 lifecycle!         ║
>  ║  • 🔒 Least privilege (W4) → limits damage!         ║
>  ║  • 🔒 Least exposure (W5) → closes ports!           ║
>  ║  • 🔐 Encryption (W3) → ransomware uses it!         ║
>  ║  • 👁️ IDS/IPS (W5) → C2 detection!                  ║
>  ║  • 🏗️ Segmentation (W5 DMZ) → contain malware!      ║
>  ╚══════════════════════════════════════════════════════╝
│
>  🔜 Next: Week 7 — Network Attacks & Mitigation 🌐
>  ═══════════════════════════════════════════════════════════
> ```

