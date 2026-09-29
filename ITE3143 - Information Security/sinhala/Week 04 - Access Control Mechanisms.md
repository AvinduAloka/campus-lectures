# Week 04 - Access Control Mechanisms (ප්‍රවේශ පාලන යාන්ත්‍රණ)

> **ITE3143 – Information Security** | Lecture 4 | **Dr. Sunimal Rathnayake** | 25 slides

---

## 🎨 Color Coding (ඔබේ Lecture එකේ භාවිත වූ නිර්තර කරන ආකාරය)

| ඉරිතාරය | අර්ථය | මේ Notes එකේ |
|---|---|---|
| 🔴 **RED** | ඉතා වැදගත් කරුණු | 🔴 ගොඩක් බිය ඇති (must-memorize) |
| 🔵 **BLUE** | highlight කළ යුතු, නමුත් එචඊචම නොවේ | 🔵 අවශ්‍ය |
| 🟢 **GREEN** | ඔක්කොම terminology (terms) | 🟢 ඔබට කියන්න **ඕන** |
| 🟣 **PURPLE** | off-topic, නමුත් අවශ්‍ය | 🟣 අතිරේක දැනුම (real-world) |

---

## 📋 Today's Lecture (අද Lecture එකේ Plan)

| # | කොටස | අන්තර්ගතය |
|---|---|---|
| 1 | 🔁 **Recap** | CIA triad, physical security, cryptography basics |
| 2 | 🧱 **Foundations** | subjects, objects, **IAAA**, authentication |
| 3 | 🏛️ **Models** | **DAC, MAC, RBAC, ABAC** — real examples සමඟ |
| 4 | ⚙️ **Implementation** | file permissions, access matrix, **ACLs**, capabilities |
| 5 | 📜 **Principles** | least privilege සහ common pitfalls |
| 6 | 🎯 **Wrap-up** | key takeaways |

---

# Part 1: 🔁 Recap — පෙර සති 3 කොටුපලද?

> 🟢 **ඉතාමත් වැදගත්!** Access control ඉගෙනගන්න කලින් පෙර ඉගෙනගත් පදනම මතක තියාගන්න!

## 1.1 CIA Triad — අපි කියපු "ආරක්ෂාවේ තුන"

```
          🔺 CIA TRIAD
          ═══════════
                  /\
                 /  \
                / C  \     C = Confidentiality
               / I    \    I = Integrity
              /   A    \   A = Availability
             /__________\
                🔺 TRUST
```

| Letter | නම | අර්ථය | ඔබේ ජීවිතයේ උදාහරණය |
|---|---|---|---|
| 🔒 **C** | **Confidentiality** | කියවන්න බැරියි | 🔒 **Password**, 🔐 **Encryption** |
| ✋ **I** | **Integrity** | වෙනස් කරන්න බැරියි | #️⃣ **Hashing**, ✍️ **Digital signature** |
| ⚡ **A** | **Availability** | ඕන මොහොතට ලබාගත හැක | 🔁 **Backups**, **RAID**, redundancy |

> 🎓 **Access control මොකද දෙයි?**
> 🔐 **Cryptography** කියන්නේ **ආරක්ෂාව දත්තය මත** යොදන උපක්‍රමයක්.
> 🚪 **Access control** කියන්නේ **ආරක්ෂාව අයගේ මත** යොදන උපක්‍රමයක් — **"කවුරුත් මේකට **ඇතුළු වෙන්නේ කෙහෙද?"**

## 1.2 🏢 Physical Security (Week 2) — ඔබ මතකයෙන්ද?

> 🟣 **සිහිනය ගැනට** — ඔබ Week 2 එකේ ඉගෙනගත්තා කවදාවත් **hardware මතකයක් නැතුව** software protect කරන්න බැරියි!

| ඔබ ඉගෙනගත්තා | දිනාගත් ආරක්ෂාව |
|---|---|
| 🚪 **Doors, locks, badges** | භෞතික ප්‍රවේශය රැගුම |
| 📹 **CCTV, sensors** | නිරන්තරණය බලන්නා (monitoring) |
| 🔥 **Fire protection** | 🌍 **Availability** (ගිනින් ආරක්ෂාව) |
| 👤 **Biometrics** | අනන්‍යතාවය තහවුරු කිරීම (**Something you are**) |
| 🌡️ **Environmental controls** | උපකරණ නිවැරදිව තබාගැනීම |

> 🟢 **ඒත් දැන්කම ප්‍රශ්නය — ඒ කවුරු ද ඇතුළු වෙන්නේ?**
> 🔑 ඔබ **ගෙදරට** key එකකින් ඇතුළු වෙනවා (physical). නමුත් 🖥️ **Network එකෙන්** — ලෝකයේ ඕනෑකෙකුට ඔබේ **server එකට** යන්න පුළුවන්! 😱 ඒකට **Access Control!**

## 1.3 🔑 Cryptography (Week 3) — ඔබ මතකයෙන්ද?

> 🔴 **ඔබ Week 3 එකේ ඉගෙනගත්තා මේ 4ක්:**

| Tool | කුමක්ද | ආරක්ෂා කරන දේ |
|---|---|---|
| 🔐 **Symmetric (AES)** | එකම key encrypt/decrypt | 🤫 **Confidentiality** — ඉතාමත් FAST 🚀 |
| 🔑 **Asymmetric (RSA, ECC)** | public key එකකින් encrypt, private එකෙන් decrypt | 🤝 **Key exchange** + digital signatures |
| #️⃣ **Hashing (SHA-256)** | One-way "fingerprint" | ✋ **Integrity** — tamper කිරීම detect! |
| ✍️ **Digital Signature** | private key එකකින් sign | ✅ **Authenticity + Non-repudiation** |

> 🟢 **ඔබේ notes:**
> - 📄 **Week 01** — Introduction to Information Security (44.9 KB, 600 lines)
> - 📄 **Week 02** — Physical Security (93.2 KB, 971 lines)
> - 📄 **Week 03** — Cryptography Concepts (100 KB, 1455 lines)
> - 📄 **Week 04** — ඔබ දැන් මෙතනයි! (මේ file එක) ✅

> ### 🔴 **Week 3 එකෙන් ඉගෙනගත්තා මතක තියාගන්න ඕන දේවල් 4ක්!**
> 1. 🔐 **Encryption ≠ Hashing!** — encryption ආපසු **යන්න පුළුවන්**, hash **ආපසු යන්න බැහැ!**
> 2. 🏛️ **Kerckhoffs's principle** — security **key** එක මත, secret algorithm එක මත නොවේ!
> 3. 🤝 **Hybrid encryption** — asymmetric key exchange + symmetric data!
> 4. 🛑 **Never DIY crypto!**

---

# Part 2: 🚪 What Is Access Control?

> ### 🔴 **"Access control decides who may do what to which resource."**
> ### **"කවුරු ද, ඒකට මොකද කරන්න පුළුවන්ද, කුමන සම්පතටද — යන තුනම තීරණය!**" 🎯

## 2.1 🟢 පදනම් පර්යාය 3ක් (Subject, Object, Operation)

```
   🚪 ACCESS CONTROL — THE GATEWAY MODEL
   ═══════════════════════════════════════════════════

        👤 SUBJECT                    🚪 GATE
        (active entity)                   │
   ┌──────────────────┐                   ▼
   │ 👨‍💼 User          │ ──▶ ┌──────────────────────┐
   │ ⚙️ Process        │     │  🛡️ ACCESS CONTROL   │
   │ 📱 Device         │     │     DECISION         │
   │                  │     │  (Reference Monitor) │
   │ "මම ඉල්ලා!"      │     └──────────┬───────────┘
   └──────────────────┘                │
                            ✅ ALLOW     │  ❌ DENY
                                       ▼
                            📦 OBJECT
                            (protected resource)
                            📄 File  🗄️ Database
                            🚪 Room  🖥️ Device
```

| 🟢 Term | අර්ථය (Source අනුව) | උදාහරණය |
|---|---|---|
| 👤 **Subject** | **Active entity එකක්** — request එකක් යවන entity | 👨‍💼 **User** කෙනෙක්, ⚙️ **process** එකක්, 📱 **device** එකක් |
| 📦 **Object** | **Protected resource එකක්** | 📄 file එකක්, 🗄️ database එකක්, 🚪 room එකක්, 🖥️ device එකක් |
| ⚡ **Operation** | **ඉල්ලන action එක** | 📖 **read**, ✏️ **write**, ▶️ **execute**, 🗑️ **delete** |
| 🛡️ **Reference Monitor** | **Gatekeeper** — request **එකක්කොටක්** check කරන පාලකයා | 🚪 **දොර** — කවුද ඇතුළු වෙන්නේ ද? check කරන්නා |

> 🟢 **ඉතාමත් වැදගතියක් ඒකේ!**
> 🎓 **Reference monitor** = Access control mechanism එකේ **central gatekeeper**. ඔබ මතක තියාගන්න ඕන:
> 1. 🛡️ **ඒක සම්පූර්ණයෙන්ම mediate කරනවා** — subject → object කියන **හැම path එකක්ම** ඒක හරහා යන්න ඕන!
> 2. 🚫 **Bypass කරන්න බැහැ!**
> 3. 🧪 **Testable / Verifiable** — decisions check කරන්න පුළුවන්
> 4. 🔒 **Always invoked** — හැම request එකකටම!

## 2.2 🎯 Access Control එකේ Goal එක

> ### 🔴 **"Give the right people the right access — and stop everyone else."**
> ### **"නිවැරදි අයට නිවැරදි access — සියලු අනුන්ටම නවත්වනවා!"** ✅🚫

```
   🎯 THE GOAL
   ══════════════════════════════════════════════════

   👥 මුළු ලෝකය / ඔබේ organization එක
        │
        ├── 👨‍💼 Manager  ────────▶ ✅ "Approve" (ඕන!)
        ├── 👨‍💼 Manager  ────────▶ ❌ "Delete payroll" (අනවශ්‍යයි!)
        ├── 👩‍💼 Clerk    ────────▶ ✅ "View" (ඕන!)
        ├── 👩‍💼 Clerk    ────────▶ ❌ "Approve" (ඕන නැත!)
        └── 😈 Hacker    ────────▶ ❌ ඔක්කොම නැත!

   ✅ Right people + right access = GOAL ACHIEVED! 🎉
   🚫 Everyone else = STOPPED!
```

## 2.3 🔴 Authentication vs Authorization — ඔබේ Lecture එකේ Red Point!

> ### 🔴 **"Authentication = proving WHO you are. Authorization = deciding WHAT you may do."**
> ### **"Authentication කියන්නේ ඔබ **කවුද** කියන ඔප්පු කිරීම. Authorization කියන්නේ ඔබට **මොකද කරන්න පුළුවන්** කියන තීරණය!"**

### ✈️ Airport Analogy (ඔබගේ Lecture එකේ Example — ඉතාමත් හොඳයි!)

```
   ✈️ AIRPORT CHECK-IN
   ══════════════════════════════════════════════════════

   ① 🛂 AUTHENTICATION = "Showing your passport at check-in"
   ───────────────────────────────────────────────────
   👤 ඔබ passport එක **පෙන්වනවා**
   👮 Officer එක check කරනවා — "ඔබ ඇත්තටම ඔබද?" ✅
   🎯 ප්‍රශ්නය: **WHO ARE YOU?** (ඔබ **කවුද**)

   ② 🎫 AUTHORIZATION = "A boarding pass for ONE seat"
   ───────────────────────────────────────────────────
   🎫 ඔබගේ boarding pass එකේ: **Seat 24A** කියලා තියෙනවා
   👮 "ඔබට **24A** විතරයි යන්න පුළුවන්!"
   🎯 ප්‍රශ්නය: **WHAT MAY YOU DO?** (ඔබට **මොකද** කරන්න පුළුවන්)

   ───────────────────────────────────────────────────
   🔴 COMMON MIX-UP: "A valid login does not automatically
      mean full access!" 😱
   ───────────────────────────────────────────────────
   ✅ ඔබගේ login VALID ද? ඔව්! (ඔබ check-in කරන්න පුළුවන්)
   ❌ ඒත් ඒකෙන් **ඕනෑකුත් seat එකකට** යන්න බැති නිසා!
      (authorization තවම ඕන!) 🎯
```

| | 🔓 **Authentication** | 🔑 **Authorization** |
|---|---|---|
| **ප්‍රශ්නය** | **WHO are you?** | **WHAT may you do?** |
| **අර්ථය** | 🆔 **අනන්‍යතාවය ඔප්පු කිරීම** | 🎯 **අනුමත ක්‍රියා ලබාදීම** |
| **උදාහරණය** | ✈️ **Passport** පෙන්වනවා | 🎫 **Boarding pass (Seat 24A)** |
| **ක්‍රම** | 🔑 Password, 👤 Biometrics, 📱 OTP | 📋 ACL, 👥 Role, 🏷️ Policy |
| **ප්‍රතිඵලය** | ✅ **Authenticated** හෝ ❌ Denied | ✅ **Allowed** හෝ ❌ **Denied** |
| **දෙකම** | 🔐 Access control එකේ **කොටස**! | 🔐 Access control එකේ **කොටස**! |

> ### 🔴 **ORDER MATTERS! ඔබේ Lecture එකේ කිව්වේ:**
> ### 👉 **"You authenticate FIRST, then the system authorizes each action."**
> ### **"පළමුව authenticate කරනවා, ඊට පසුව authorize කරනවා!"**

```
   ⏰ SEQUENCE — අනුපිළිවෙලය ඉතාමත් වැදගත්!

   🔓 AUTHENTICATE  ──▶  🔑 AUTHORIZE  ──▶  📝 ACCOUNTABILITY
      (මම කවුද?)         (මට මොකද පුළුවන්?)     (කළම ලංගුවරණය)
            │
            └──▶ ❌ මෙතන fail උනොත් authorize කරන්නේ **නැත!**
                  (Identity නැත්නම් permission කෙනවද?!)
```

---

# Part 3: 🧱 The IAAA Model

> ### 🔴 **ඔබේ Lecture එකේ ඉතාමත් වැදගත්!**
> ### **IAAA = Identification + Authentication + Authorization + Accountability**

```
   🧱 IAAA MODEL
   ══════════════════════════════════════════════════════════════

                        🚪 ACCESS CONTROL REQUEST
                                   │
   ┌───────────────────────────────┼───────────────────────────────┐
   │                               │                               │
   ▼                               ▼                               ▼
┌─────────────────┐   ┌─────────────────────┐   ┌─────────────────────┐
│ 🆔 IDENTIFY     │   │ 🔓 AUTHENTICATE     │   │ 🔑 AUTHORIZE        │
│                 │   │                     │   │                     │
│ "Claim an       │   │ "Prove that         │   │ "Grant permitted    │
│  identity"      │   │  identity"          │   │  actions"           │
│                 │   │                     │   │                     │
│ 👤 Username     │   │ 🔑 Password         │   │ 📋 Access rules     │
│    ලබා දෙනවා   │   │ 👤 Biometric        │   │ 👥 Role             │
│    (claim එක   │   │ 📱 OTP              │   │ 🏷️ Policy           │
│     පමණයි!)     │   │ 🔐 Certificate       │   │ 🛡️ ACL              │
└─────────────────┘   └──────────┬──────────┘   └──────────┬──────────┘
                                   │                         │
                                   ▼                         ▼
                          ┌────────────────────────────────────────┐
                          │ 📝 ACCOUNTABILITY                      │
                          │                                        │
                          │ "Log what was done"                   │
                          │                                        │
                          │ 🕐 Who?  📦 What?  🕐 When?  📍Where?  │
                          │ 💾 Audit trail (SIEM, logs)            │
                          └────────────────────────────────────────┘
```

## 3.1 🟢 IAAA — 4 steps මුළු ලෙස

| # | Letter | Term | අර්ථය (Source අනුව) | ප්‍රසිද්ධ උදාහරණය |
|---|---|---|---|---|
| **1** | 🆔 **I** | **Identification** | **අනන්‍යතාවයක් claim කිරීම** | 👤 "මම **Avindu**" කියලා username එක type කරනවා |
| **2** | 🔓 **A** | **Authentication** | **ඒ identity එක ඔප්පු කිරීම** | 🔑 Password / 👤 fingerprint / 📱 OTP **දානවා** |
| **3** | 🔑 **A** | **Authorization** | **අනුමත ක්‍රියා ලබාදීම** | 📋 "ඔබට **payroll edit** කරන්න **පුළුවන්!**" |
| **4** | 📝 **A** | **Accountability** | **කළ දේ log කිරීම** | 💾 "Avindu අද 14:30 ට payroll එක **කළේ**" |

> 🟣 **ඉතාමත් වැදගතියක් — Identification vs Authentication!**
> | | 🆔 **Identification** | 🔓 **Authentication** |
> |---|---|---|
> | **කරන දේ** | 🗣️ **Claim** කරයි | 🆔 **Prove** කරයි |
> | **උදාහරණය** | "මම Avindu" **කියනවා** | "මම Avindu" **කියලා ඔප්පු කරනවා** 🔑 |
> | **සාම්පල්තිය** | 😬 **ඕනෑකුත්තෙක්ටත් කියන්න පුළුවන්!** | 🔒 **ඔප්පු කරන්න අමාරුයි!** |
> | **නිර්තරය** | 🆔 ඔබ "**හඳුනාගන්නවා**" | ✅ ඔබ "**ඔප්මු කරනවා**" |

## 3.2 🔴 The Access-Control Sequence — Request එකකට ප්‍රශ්න 4ක්!

> ### 🔴 **"Access control answers four questions, in order, for every request."**
> ### **"Request **එකකට** — ප්‍රශ්න **4ක්**, **අනුපිළිවෙලයට**!"**

```
   🔴 THE 4 QUESTIONS — EVERY SINGLE REQUEST!
   ══════════════════════════════════════════════════════════

   👨‍💼 Avindu: "📄 report.txt එක open කරන්න ඕන!" 📖

   ┌──────────────────────────────────────────────────┐
   │ ①  🆔 IDENTIFICATION                              │
   │    "Who are you?"                                │
   │    → 👤 "Avindu" (username entered)              │
   └───────────────────────┬──────────────────────────┘
                           ▼
   ┌──────────────────────────────────────────────────┐
   │ ②  🔓 AUTHENTICATION                             │
   │    "Prove it."                                   │
   │    → 🔑 Password "S3cure!23" checked             │
   │    → ✅ MATCH!                                    │
   └───────────────────────┬──────────────────────────┘
                           ▼
   ┌──────────────────────────────────────────────────┐
   │ ③  🔑 AUTHORIZATION                              │
   │    "What may you do?"                            │
   │    → 📋 Check ACL for report.txt                 │
   │    → "Avindu has READ ✅ (no write ❌)"           │
   │    → 🎯 ALLOW read                                │
   └───────────────────────┬──────────────────────────┘
                           ▼
   ┌──────────────────────────────────────────────────┐
   │ ④  📝 ACCOUNTABILITY                             │
   │    "Log the action."                             │
   │    → 💾 "14:30:05 | Avindu | READ | report.txt"  │
   └──────────────────────────────────────────────────┘

   👨‍💼 Avindu: "✏️ Edit කරන්නත් ඕන!"
                    │
                    └──▶ ③ Authorization එකේ ❌ NO WRITE
                         → 🛑 DENIED! (log එකේ record! 📝)
```

| Step | 🟢 Term | 🔴 ප්‍රශ්නය | උදාහරණය |
|---|---|---|---|
| **①** | 🆔 **Identification** | **"Who are you?"** | 👤 Username ලබා දෙනවා |
| **②** | 🔓 **Authentication** | **"Prove it."** | 🔑 Password / 👤 Biometric verify! |
| **③** | 🔑 **Authorization** | **"What may you do?"** | 📋 Permission check! |
| **④** | 📝 **Accountability** | **"Log the action."** | 💾 Audit log එකට record! |

> 🎓 **ඔබේ Lecture එකේ නිශ්චත වාකය:**
> 👉 **"Identify → authenticate → authorize, then hold the user accountable through logging."** ✅

---

# Part 4: 🔑 Authentication Factors

> ### 🟢 **"Something you know, something you have, something you are."**
> ### **3 ක්‍රමයක් — 3 වර්ග!** 🎓

```
   🔑 AUTHENTICATION FACTORS — 3 Categories
   ══════════════════════════════════════════════════════

   ┌──────────────────────────────────────────────────┐
   │ 🧠 SOMETHING YOU KNOW  (ඔබ දන්නා දේ)        │
   │ ─────────────────────────────────────────────    │
   │ 🔑 Password    │ 🔢 PIN    │ 💬 Security question│
   │                                                  │
   │ 👤 "මම දන්නවා — ඔබ දන්නවා!"                    │
   └──────────────────────────────────────────────────┘

   ┌──────────────────────────────────────────────────┐
   │ 🔐 SOMETHING YOU HAVE  (ඔබ තියෙන දේ)         │
   │ ─────────────────────────────────────────────    │
   │ 💳 Smart card  │ 🔑 Token  │ 📱 Phone            │
   │                                                  │
   │ 👤 "ඔබ තියෙන එක ඔබට ඕන — ඔබ ලඟම තියෙනවා!" │
   └──────────────────────────────────────────────────┘

   ┌──────────────────────────────────────────────────┐
   │ 👤 SOMETHING YOU ARE  (ඔබ මොකද කියනවා)      │
   │ ─────────────────────────────────────────────    │
   │ 👆 Fingerprint │ 😊 Face     │ 👁️ Iris          │
   │ 🗣️ Voice       │ 👤 Retinal  │ ✋ Palm print     │
   │                                                  │
   │ 👤 "ඔබම ඔබේම credential එක! ඔබ අනෙක් නැත්නම්    │
   │     ඔබට එය අනිත්කොට දෙන්න බැහැ!" 🧬           │
   └──────────────────────────────────────────────────┘
```

| Factor | අර්ථය | උදාහරණ | ✅ වාසි | ❌ අවබෝධ |
|---|---|---|---|---|
| 🧠 **Something you KNOW** | ඔබ දන්නා information | 🔑 Password, 🔢 PIN | 🟢 ලේසියි! ඕනෑතරම දේ | 🔴 **නැත්නම් someone දන්නවා** — sharing! 😱 |
| 🔐 **Something you HAVE** | ඔබ තියෙන physical object | 💳 Card, 🔑 Token, 📱 Phone | 🟢 ඔබ ළඟ නැත්නම් කවුරුත් **කරන්න බැතියි!** | 🔴 **අලුත් කරන්න පුළුවන්** (lost/stolen) — 😬 |
| 👤 **Something you ARE** | ඔබේ භෞතික ලක්ෂණ | 👆 Fingerprint, 😊 Face | 🟢 **ඔබට එය අනිත්කොට දෙන්න බැතියි!** 😄 | 🔴 **ලෝකය පුරාම ඔබමත්!** — fingerprint can be copied 😱 |

> 🟢 **ඔබේ ජීවිතයේත් — 3ම පාවිච්චි කරන උදාහරණ:**
> - 🧠 **University Portal** — 🔑 student ID + 🔢 PIN (**KNOW**)
> - 📱 **eZ Cash / Banking App** — 📱 phone + 🔑 password + 👆 fingerprint (**HAVE + KNOW + ARE** = 3! ✅)
> - 🏦 **Bank ATM** — 💳 card (**HAVE**) + 🔢 PIN (**KNOW**)
> - 🇱🇰 **මැතිගත්ත පත්‍රය (Voter ID)** — 👤 photo + 👆 signature/fingerprints

## 4.1 🔴 Multi-Factor Authentication (MFA)

> ### 🔴 **"Two or more factors: combine something you know, have, and/or are."**
> ### **"Factor **2ක් හෝ ඊට වඩා** — ඒකයි **MFA!**"**

> ⚠️ **🔴 Exam Trap — මේක පරීක්ෂණය කරනවා!**
>
> | Combination | එය **MFA ද?** | ඇයි? |
> |---|---|---|
> | 🔑 Password + 🔑 Password | ❌ **නැත!** | 😱 ඒක **එකම factor දෙකක්** (KNOW) — factor එකක් පමණයි! |
> | 🔑 Password + 🔢 PIN | ❌ **නැත!** | 😱 දෙකම **KNOW** category! |
> | 🔑 Password + 💳 Card | ✅ **ඔව්!** | 🧠 KNOW + 🔐 HAVE = **2 factors!** ✅ |
> | 🔢 PIN + 👆 Fingerprint | ✅ **ඔව්!** | 🧠 KNOW + 👤 ARE = **2 factors!** ✅ |
> | 🔑 Password + 📱 OTP code | ✅ **ඔව්!** | 🧠 KNOW + 🔐 HAVE (phone) = **2!** ✅ |
> | 👆 Fingerprint + 😊 Face | ⚠️ **අරෙක්** | 👤 ARE + 👤 ARE — **සමාන category එකක්** නිසා බරක් නැත (strict reading වලදී **එකක factor එකක්** ලෙස count!) |

### 🏦 Example 1 — Banking (ඔබේ Lecture එකේ Example!)

```
   🏦 BANKING MFA
   ═══════════════════════════════════════════
   🔑 Password          ──▶ 🧠 SOMETHING YOU KNOW  (Factor 1)
   📱 One-time code     ──▶ 🔐 SOMETHING YOU HAVE  (Factor 2)
                              (phone එකට SMS එන OTP!)
   ═══════════════════════════════════════════
   ✅ Password + OTP = **2 FACTORS = MFA!** 🎉
```

### 📱 Example 2 — Phone Unlock (ඔබේ Lecture එකේ Example!)

```
   📱 PHONE MFA
   ═══════════════════════════════════════════
   🔢 PIN / pattern        ──▶ 🧠 SOMETHING YOU KNOW  (Factor 1)
   👆 Fingerprint / 😊 Face ─▶ 👤 SOMETHING YOU ARE  (Factor 2)
   ═══════════════════════════════════════════
   ✅ PIN + Fingerprint = **2 FACTORS = MFA!** 🎉
```

### 📊 Example 3 — Adaptive MFA (ඔබේ Lecture එකේ Example!)

```
   📊 ADAPTIVE MFA — "step up checks for risky logins"
   ══════════════════════════════════════════════════════════

   🟢 LOGIN A — Normal
   ────────────────────────────────────────────────────
   📍 Location: ඔබේ ගෙදර 🏠  |  📱 Device: ඔබේ phone
   → 🔑 Password පමණක් ඉල්ලනවා (1 factor)
   → ✅ ALLOW! (risk 🟢 Low)

   🔴 LOGIN B — Risky!
   ────────────────────────────────────────────────────
   📍 Location: රුසියාව! 🇷🇺   |  📱 Device: අලුත් laptop 💻
   → 🔑 Password පමණක් ඉල්ලනවා
   → 🛑 DENY until STEP UP! (risk 🔴 High)
        │
        └──▶ 📱 **SMS OTP / Push notification** එවනවා!
             📧 Email confirmation
             👤 Biometric re-check
             ⏰ Timeout (මිනිත්තු 5 ඇතුළත complete කරන්න ඕන!)
   → ✅ Verify කළොත් ALLOW / ❌ නොකළොත් DENY
```

> 🎓 **ඔබේ Lecture එකේ ප්‍රශ්නයට පිළිතුර — "Why does MFA matter?"**
> ### 🔴 **"A stolen password alone is no longer enough to get in!"**
> ### **"ඔබේ password එක **කවුරුත් ගෙනගත්තත්** — MFA තියෙන **ඔබට ඇතුළු වෙන්න බැරියි!**"** 🛡️

> 🟢 **ප්‍රසිද්ධ උදාහරණ:**
> 😈 Attacker කෙනෙකුගේ **password එක ගෙනගත්තත්** (phishing / breach එකකින්):
> - ❌ **Password පමණක්:** → 😈 **ඇතුළු! ඔබේ account එක ඔහුගේ!**
> - ✅ **Password + OTP:** → 🛑 **ඔබගේ phone එකේ OTP** එනවා — ඔහුට **ඒක නැත!** (ඔබ එය **reject** කරනවා)
> - ✅ **Password + Biometrics:** → 🛑 **ඔබළඟ** ඇඟිල්ල ඕන — ඔහුට **නැත!**
>
> 🟢 **ඔබගේ ජීවිතයේ:** 🏦 **Bank app** (OTP) | 📧 **Gmail** (2-step) | 💻 **Windows Hello** (PIN + fingerprint) | 🐦 **Twitter/X** (2FA) | ₿ **Crypto exchanges** (app + hardware key)

---

# Part 5: 📝 Accountability — Logging & Auditing

> ### 🔴 **"Audit trails: record who did what, to which resource, and when."**
> ### **"කවුරු, මොකද, කුමන සම්පතට, කවදා — **4ක්** record කරනවා!"**

## 5.1 🟢 Audit Trail එකක අන්තර්ගතය

```
   📝 AUDIT TRAIL — කුමන fields ඕනද?
   ══════════════════════════════════════════════════════

   ┌──────────────────────────────────────────────────────┐
   │ 14:30:05 | 👤 Avindu | 📖 READ   | 📄 report.txt     │ ✅
   │ 14:31:12 | 👤 Avindu | ✏️ WRITE  | 📄 report.txt     │ ✅
   │ 14:33:47 | 👤 Nimal  | 🗑️ DELETE | 📄 old.txt        │ 🚨 !!
   │ 02:14:09 | 👤 SYSTEM | 🔓 LOGIN  | 🖥️ server-01      │ 🚨 !!
   └──────────────────────────────────────────────────────┘
     │         │          │            │
     ▼         ▼          ▼            ▼
   🕐 WHEN   👤 WHO    ⚡ WHAT      📦 WHICH RESOURCE

   🎯 මේක ඔබට කියනවා: "**කවුරුද, මොකද කළේ, කුමන දේටද, කවදාද!**" 🎓
```

> 🔴 **ඉතාමත් වැදගත්:**
> ### 🕐 **"Timestamps are essential for reconstructing events after an incident."**
> ### **"Incident එකකට **පසුව** මොකද **වුණේ** කියලා ප්‍රතිනිර්මාණය කරන්න **timestamps අනවශ්‍යයි!**"**

## 5.2 🔴 Monitoring — SIEM

> ### 🔵 **"Monitoring: SIEM tools collect and correlate logs across many systems."**
> ### **SIEM = Security Information and Event Management** 🔵

```
   🔍 SIEM — LOGS COLLECT කරලා CORRELATE කරනවා
   ══════════════════════════════════════════════════════════════

   🖥️ Server A ─┐
   🖥️ Server B ─┼──▶ 💾 Central Log Server ──▶ 📊 SIEM
   💻 Workstations┤                              (correlate!)
   🌐 Firewall ──┤
   📱 Mobile ────┘

              "14:30 login failed 5x from 3 different IPs
               + then SUCCESS + then 500 files downloaded
               + ... එකම attacker ගේ pattern! 😱"
                        │
                        ▼
                  🚨 ALERT!
```

| 🟢 මෙනු | කුමක්ද |
|---|---|
| 📝 **Audit trail** | කවුරු, මොකද, කුමන සම්පතට, කවදා — record කරන record |
| 🕐 **Timestamps** | 🕐 **කවදා** කියන evidence — incident **reconstruct** කරන්න අනවශ්‍යයි! |
| 🔍 **Monitoring** | 👀 Systems **වාර්තා** කිරීම — SIEM tools logs **collect + correlate** කරනවා |
| ✍️ **Non-repudiation** | 🆔 ශක්තිමත් identity → කරපු action එක **පසුව නොසිදුන්න** බැහැ! ("**මම කළේ නැත!**" කියන්න **බැහැ!") |

## 5.3 🔴 Logs ආරක්ෂා කරන්න ඕන — ඇයි?

> ### 🔴 **"Protect the logs: attackers try to erase them — keep them tamper-evident."**
> ### **"Attacker ට log එක **මැකෙන්න** පුළුවන් — ඒ නිසා log එක **tamper-evident** තියාගන්න!"**

```
   😈 ATTACKER'S COVER-UP
   ═══════════════════════════════════════════════════

   😈 Attacker ඔබේ system එකට hack වුණේ!
        │
        ▼
   🧹 ඒක **cover up** කරන්න try කරනවා:
        ├── 🗑️ Log files DELETE කරනවා!
        ├── 🔄 System clock පරණ කරනවා!
        ├── 🚫 Audit trail එක disable කරනවා!
        └── 😈 "මම කිසිවක් කළේ නැත!" කියනවා!

   🛡️ DEFENSE — TAMPER-EVIDENT LOGGING
   ═══════════════════════════════════════════════════
   ✅ Write-once logs (WORM storage)
   ✅ Centralised log server (attacker ට local logs වෙනස් කරන්න බැහැ!)
   ✅ Cryptographic signing / hashing (log එකක් change කරනවාද කියලා **දැනගන්න පුළුවන්**)
   ✅ Restricted log access (admin ටවත් read-only!)
   ✅ Off-site / remote log backup
   ✅ Time synchronisation (NTP) — නැත්නම් timestamps බොරු වෙනවා!
```

> 🟢 **ප්‍රසිද්ධ උදාහරණ:**
> - 🏦 **Bank එකක fraud** — audit log එකෙන් **කවුරුද, කවදා, කොහොමද** transaction එක කළේ කියලා **prove** කරනවා! (Non-repudiation!)
> - 🇱🇰 **Police case** — logs නැත්නම් court එකේ **prove කරන්න බැහැ!** 😱
> - 🦠 **Ransomware incident** — log එක නැත්නම් attacker ගේ **initial access vector** හොයන්න **බැහැ!** (MTTR ඉතාම වැඩි! 😱)

---

# Part 6: 🏛️ Access Control Models — මුළු Overview

> ### 🟢 **Access control ක්‍රම ඇති 4ක් — ඒවායේ එකට පේන්නේ එකම ප්‍රශ්නයයි!**
> ### **"කවුරු ද ඒ තීරණය ගන්නේ? — Owner, System, Role, නැත්නම් Attributes!"**

```
   🏛️ ACCESS CONTROL MODELS — 4ක්
   ══════════════════════════════════════════════════════════════

   📋 "කවුරු තමයි තීරණය ගන්නේ?" කියන ප්‍රශ්නයට පිළිතුර 4ක්:

   ┌────────────────────────────────────────────────────────────┐
   │ ①  📂 DAC — Discretionary Access Control                  │
   │    👤 "ඔබ OWNER — ඔබම decide කරනවා!"                       │
   │    "the owner decides"                                    │
   │    → ප්‍රතිඵලය: 🔓 flexible, නමුත් 🔴 අනතුරුකම් ගොඩක්         │
   └────────────────────────────────────────────────────────────┘

   ┌────────────────────────────────────────────────────────────┐
   │ ②  🏷️ MAC — Mandatory Access Control                     │
   │    🖥️ "SYSTEM ම labels තීරණය ගන්නවා — owner override      │
   │        කරන්න බැහැ!"                                      │
   │    "system labels decide"                                 │
   │    → ප්‍රතිඵලය: 🔒 rigid, නමුත් 🛡️ military-grade!        │
   └────────────────────────────────────────────────────────────┘

   ┌────────────────────────────────────────────────────────────┐
   │ ③  👥 RBAC — Role-Based Access Control                    │
   │    👔 "ROLES decide — person කෙනෙකු නොවේ!"                  │
   │    "roles decide"                                         │
   │    → ප්‍රතිඵලය: 📈 scalable, enterprises වලට #1!        │
   └────────────────────────────────────────────────────────────┘

   ┌────────────────────────────────────────────────────────────┐
   │ ④  🏷️ ABAC — Attribute-Based Access Control               │
   │    🧬 "ATTRIBUTES decide — user, resource, action,        │
   │        context!"                                          │
   │    "attributes decide"                                    │
   │    → ප්‍රතිඵලය: 🎯 dynamic, most flexible + complex!     │
   └────────────────────────────────────────────────────────────┘
```

| Model | කවුරු ද decide කරයි? | 🔴 Key word | භාවිතය |
|---|---|---|---|
| 📂 **DAC** | 👤 **Resource owner** | "the **owner** decides" | File sharing, Windows/Linux |
| 🏷️ **MAC** | 🖥️ **System (labels)** | "**system labels** decide" | Military, SELinux |
| 👥 **RBAC** | 👔 **Role** | "**roles** decide" | Enterprises, hospitals |
| 🏷️ **ABAC** | 🧬 **Attributes** | "**attributes** decide" | Large dynamic systems |

---

# Part 7: 📂 DAC — Discretionary Access Control

> ### 🔴 **"Owner control: the resource owner grants and revokes access at will."**
> ### **"Resource **owner** ම **ඕන කරපට ඕන කර දෙනවා!**"** 🔓

```
   📂 DAC — DISCRETIONARY (තෝරා ගන්නා ලෙස)
   ══════════════════════════════════════════════════════════

   👤 Avindu ඔබේ file එකක OWNER කියලා දන්නවා!
                    │
                    ├──▶ 🔓 ඔහුට **permission දෙන්න** පුළුවන්!
                    ├──▶ 🔒 ඔහුට **permission ගන්න** පුළුවන්!
                    ├──▶ ✏️ ඔහුට **වෙනස් කරන්න** පුළුවන්!
                    └──▶ ❌ ඔහු **ඕනෑතරම** කරන්න බැරියි!
                          (system enforce කරනවා!)

   📋 ACLs (Access-Control Lists):
   මේ permissions **එක් object එකකට** store කරනවා
   ┌─────────────────────────────────────┐
   │ 📄 report.txt — ACL:               │
   │   👤 Avindu  → Read, Write   ✅    │
   │   👤 Nimal   → Read          ✅    │
   │   👤 Kamala  → (no access)   ❌    │
   └─────────────────────────────────────┘
```

| 🟢 ගුණ | විස්තරය |
|---|---|
| 👤 **Owner control** | 👤 Resource owner ම **grants සහ revokes** කරන්න **ඕන ට**! |
| 📋 **ACLs** | 🔵 Permissions **එක් object එකකට (per object)** store කරනවා — **access-control lists** |
| 🖥️ **Familiar** | 🟢 **Windows NTFS, Linux, shared file systems** වල **දැනටමත්** DAC භාවිතය! |
| 🔴 **Risk** | 🔴 Users **අනවශ්‍ය permissions mis-grant** කරන්න පුළුවන්! Malware එකට **user ගේ rights inherit** වෙනවා! |

## 7.1 🔴 DAC Example — Linux File Permissions (ඔබේ Lecture එකේ Example!)

> ### 🔴 **"In DAC, every file carries its own permissions — shown here in Linux style."**
> ### **DAC එකේ — එක් object එකකටම **ඒකගේම permissions** තියෙනවා!"**

```
   🔴 THE rwx FORMAT — rwx r-x r--  →  report.txt
   ═══════════════════════════════════════════════════════

   -rwxr-xr--  1  avindu  staff  2048  Sep 29 10:30  report.txt
    └─┬─┘└┬┘└┬┘
      │   │   └── 📂 OTHERS  → r--  (read only)
      │   └────── 👥 GROUP   → r-x  (read, execute)
      └────────── 👤 OWNER   → rwx  (read, write, execute)

   📊 THE THREE GROUPS
   ┌──────────┬───┬───┬───────┬──────────────────────────────────┐
   │ Position  │ r │ w │ x     │ අර්ථය                             │
   ├──────────┼───┼───┼───────┼──────────────────────────────────┤
   │ 👤 OWNER  │ r │ w │ x     │ read · write · execute          │
   │ 👥 GROUP  │ r │ - │ x     │ read · execute                  │
   │ 👥 OTHERS │ r │ - │ -     │ read only                       │
   └──────────┴───┴───┴───────┴──────────────────────────────────┘

   ✅ r = read    (කියවන්න පුළුවන්)
   ✅ w = write   (වෙනස් කරන්න / save කරන්න)
   ✅ x = execute (run කරන්න / script එකක් ඉදිරියට execute කරන්න)
   ✅ - = NO permission! 🛑
```

> 🎓 **ඔබේ Lecture එකේ නිශ්චත වාකය:**
> ### 🔴 **"The owner sets these bits — access decided by the resource owner: the essence of DAC."**
> ### **"ඒ bits **owner** ම set කරනවා — access decide කරන්නේ **resource owner** — ඒකයි **DAC ගේ essence**!"**

### 🧪 ප්‍රසිද්ධ උදාහරණ — එක එක් කෙනාට මොකද පුළුවන්?

```
   📄 report.txt  →  rwx  r-x  r--  (👤 avindu ගේ file එක)

   👤 avindu  (Owner)
   └──▶ rwx = ✅ කියවන්න පුළුවන් + ✏️ වෙනස් කරන්න පුළුවන් + ▶️ execute කරන්න පුළුවන්

   👥 staff  (Group)
   └──▶ r-x = ✅ කියවන්න පුළුවන් + ▶️ execute කරන්න පුළුවන්, ❌ වෙනස් කරන්න **බැහැ!**

   👥 ඕනෑකුත් (Others)
   └──▶ r-- = ✅ කියවන්න **පමණයි!** ❌ වෙනස් කරන්න බැහැ, ❌ execute කරන්න බැහැ
```

### 💻 chmod Command (ඔබටත් practical භාවිත කරන්න පුළුවන්!)

```
   🔧 chmod — ඔබ permissions change කරන command එක!

   chmod 750 report.txt
         │││
         ││└── 👥 OTHERS = 0  →  ---  (NO permission!) 🛑
         │└──── 👥 GROUP  = 5  →  r-x  (read + execute) ✅
         └───── 👤 OWNER  = 7  →  rwx  (read+write+execute) ✅

   📊 Numbers → Letters
   ┌─────┬──────────┐
   │  4  │  r (2)   │
   │  2  │  w (1)   │  r=4, w=2, x=1
   │  1  │  x (1)   │  7 = 4+2+1 = rwx
   │  0  │  ---     │  5 = 4+1   = r-x
   └─────┴──────────┘  0        = ---
   ```

| chmod | Letters | අර්ථය |
|---|---|---|
| `chmod 700` | `rwx------` | 👤 **Owner විතරයි** — ඔබ ළඟම කියවන්න පුළුවන්! 🔒 |
| `chmod 640` | `rw-r-----` | 👤 read/write, 👥 group read, 🚫 others **නැත** |
| `chmod 644` | `rw-r--r--` | 👤 read/write, ඔක්කොමටම read |
| `chmod 755` | `rwxr-xr-x` | 👤 සියල්ලම, 👥/others read+execute — 📁 **directories සඳහා සාමාන්‍යයෙන්!** |
| `chmod 600` | `rw-------` | 🔒👤 ඔබ ළඟම — ඔබ **විතරක්!** (SSH keys වලට!) |

## 7.2 🔴 DAC ගේ අනතුරුකම් (Risks)

```
   🔴 WHY DAC IS RISKY
   ═══════════════════════════════════════════════════════

   😈 RISK 1: Mis-granted permissions
   ───────────────────────────────────────────────────
   👤 Avindu: "Nimal ට read access දෙන්නම්... ඒත්
               group එකටම දුන්නම ඔක්කොමටම! 😱"
        │
        └──▶ 😈 ඔහුගේ මුළු group එකටම access → 🕳️ **LEAK!**

   😈 RISK 2: Malware inherits user rights
   ───────────────────────────────────────────────────
   👨‍💼 Avindu (admin rights) → ඔහු malware එකක් run කරනවා
        │
        └──▶ 🦠 Malware එක **Avindu ගේ ALL rights** inherit!
             → 😱 "Only you can delete files"
                  නමුත් malware එකටත් **ඒක delete කරන්න පුළුවන්!"
```

> 🟢 **ඔබේ ජීවිතයේ ප්‍රසිද්ධ උදාහරණ:**
> - 🖥️ **Windows NTFS** — folder එකක right-click → **Properties** → **Sharing** tab → කවුරු ඒකට access දෙන්න **ඕනද?** (DAC!)
> - 🐧 **Linux** — `ls -l` දාලා permissions බලන්න, `chmod` කරන්න
> - 🌐 **Google Drive / OneDrive** — folder එක share කරලා ඒකට access දෙනවා (DAC!)

---

# Part 8: 🏷️ MAC — Mandatory Access Control

> ### 🔴 **"Access is set by security labels: users get a clearance, data gets a classification."**
> ### **"Users ට **clearance**, data ට **classification** — තීරණය ගන්නේ **SYSTEM**!"**

```
   🏷️ MAC — MANDATORY (අනිවස්තමය)
   ══════════════════════════════════════════════════════════════

   🔑 MAC එකේ ප්‍රධාන අදහස: LABELS! 🏷️
   ──────────────────────────────────────────────────────────
   👤 USERS ට ලැබෙන එක:  CLEARANCE   (ඔවුන්ගේ ප්‍රවේශ මට්ටම)
   📦 DATA ට ලැබෙන එක:  CLASSIFICATION (දත්ත සංගෝජන මට්ටම)

   🔒 SYSTEM ම decide කරනවා — labels අනුව!
   👤 Owner **override** කරන්න **බැහැ!**

   ══════════════════════════════════════════════════════
   📊 CLASSIFICATION LEVELS (ඉහිනි අතට ගොඩක් ලොකු!)

            🔴 Top Secret
             ▲
             │  🚫 Subject කෙනෙකුට මේක කියවන්න බැරියි! (no read-up)
             │
            🟠 Secret
             ▲
             │  ✅ Subject ට මේක කියවන්න පුළුවන්
             │  🛑 මේකට data write කරන්න බැරියි! (no write-down)
             │
            🟡 Confidential
             ▲
             │  ✅ මේකත් කියවන්න පුළුවන්
             │
            🟢 Unclassified
             ▲
             │  ✅ ඔක්කොමටම කියවන්න පුළුවන්
            ───────────────────────────────────────────
             🟢 ඉහතින් යන්න ගත තුතුරු රඳවා ගනී!
```

## 8.1 🛡️ MAC vs DAC — ප්‍රධාන වෙනස

| | 📂 **DAC** | 🏷️ **MAC** |
|---|---|---|
| **තීරණය ගන්නේ** | 👤 **Owner** | 🖥️ **System (labels)** |
| **User override** | ✅ **පුළුවන්!** | ❌ **බැහැ!** 🛑 |
| **ආරක්ෂාව** | 🔒 object එකකට ගත්තම | 🛡️ **System-wide, enforced** |
| **ඇයි** | Flexibility! | 🛡️ **Confidentiality ආරක්ෂා කරනවා** |
| **භාවිතය** | 📂 file sharing | 🏛️ **Government, military** |

## 8.2 🔴 Bell–LaPadula Rule (ඔබේ Lecture එකේ Red Point!)

> ### 🔴 **"A subject cleared to Secret may: read Secret and below, NOT read Top Secret (no read-up), NOT write to lower levels (no write-down)."**
> ### 🎯 **අරමුණ: "Purpose: protect confidentiality."** 🎯

```
   🛡️ BELL–LAPADULA RULE — Secret-cleared subject එකකට
   ════════════════════════════════════════════════════════════

   👤 Subject clearance = 🟠 SECRET
   📦 Data levels: 🟢 Unclassified, 🟡 Confidential, 🟠 Secret, 🔴 Top Secret

   ───────────────────────────────────────────────────────────
   📖 READ operations
   ───────────────────────────────────────────────────────────

   📦 🟢 Unclassified
      └──▶ 👤🟠 ට ✅ READ කරන්න **පුළුවන්!** (පහළ classification නිසා)
              ▲
              │  "read DOWN" ✅ = no read-up violation
   📦 🟡 Confidential
      └──▶ 👤🟠 ට ✅ READ කරන්න **පුළුවන්!** (පහළ classification නිසා)
              ▲
              │  "read DOWN" ✅
   📦 🟠 Secret
      └──▶ 👤🟠 ට ✅ READ කරන්න **පුළුවන්!** (එය ඔහුගේම level!)
              ▲
              │  Same level ✅
   📦 🔴 Top Secret
      └──▶ 👤🟠 ට 🚫❌ READ කරන්න **බැරියි!**
              ▲
              └── 🚫🚫 "NO READ-UP"!!! 🚫🚫

   ───────────────────────────────────────────────────────────
   ✏️ WRITE operations
   ───────────────────────────────────────────────────────────

   👤🟠 ──write──▶ 📦 🟠 Secret        ✅ ඔව්! (same level)
   👤🟠 ──write──▶ 📦 🔴 Top Secret   ✅ ඔව්! (UPWARD — allowed!)
   👤🟠 ──write──▶ 📦 🟡 Confidential ──▶ 🚫❌ "NO WRITE-DOWN"!!! 🚫❌
   👤🟠 ──write──▶ 📦 🟢 Unclassified ─▶ 🚫❌ "NO WRITE-DOWN"!!! 🚫❌
```

> ### 🔴 **විශේෂ වැදගත් — ඇයි "no write-down"?**
> 🎓 **නම්නේ Secret-cleared කෙනෙකු Unclassified ට write කළොත් — ඔහුගේ Secret data එක ලෝකයටම leak!**
> 😱 Imagine — ඔබ **Top Secret** පෙන්වන email එකක් **gossip website** එකකට copy කරනවා! ඒක disaster! 💥
> 🛡️ **Bell–LaPadula** ඒක **prevent** කරනවා — "**sensitive → less sensitive**" දිශාවට write කරන්න **බැරියි!**

```
   🎓 QUICK MEMORY AID
   ══════════════════════════════════════════
   🛡️ BELL-LAPADULA = Confidentiality
      📖 සීරහන කියවන්න පුළුවන්වා! ("read-down" = safe)
      ✏️ ලීර මට්ටමට ලියන්න බැරියි! ("write-down" = leak!)
   ══════════════════════════════════════════
```

## 8.3 🟢 MAC in Practice (ඔබේ Lecture එකේ Examples!)

```
   🟢 MAC IN PRACTICE
   ══════════════════════════════════════════════════════

   ① 🏛️ GOVERNMENT & MILITARY
   ───────────────────────────────────────────────────
   🔴 Top Secret / 🟠 Secret / 🟡 Confidential / 🟢 Unclassified
   → ජාතික ආරක්ෂාව! 🏛️

   ② 🐧 SELINUX & APPARMOR
   ───────────────────────────────────────────────────
   🐧 SELinux = Security-Enhanced Linux
   📌 Mandatory policies on PROCESSES බලාගෙන යනවා!
   🔴 System process එකකට අවශ්‍ය files වලට පමණක් access!

   ③ 📱 MOBILE SANDBOXES
   ───────────────────────────────────────────────────
   🍎 iOS සහ 🤖 Android — 📲 apps සෑමයිම!
   🔒 System policy එකකින් app එකක් CONFINED!
   😱 ඔබගේ Calculator app එකට ඔබගේ Photos බලන්න **බැහැ!**
   ══════════════════════════════════════════════════════
```

| 🟢 උදාහරණ | විස්තරය |
|---|---|
| 🏛️ **Government & military** | 🔴 Top Secret / 🟠 Secret / 🟡 Confidential **classifications** — ජාතික ආරක්ෂාව! |
| 🐧 **SELinux & AppArmor** | 🐧 **Linux** mandatory policies **processes** වලට **enforce** කරනවා! |
| 📱 **Mobile sandboxes** | 🍎 **iOS**, 🤖 **Android** — එක්තර app එකක් system policy එකකින් **confine** කරනවා! |

| ✅ Strengths | ❌ Trade-offs |
|---|---|
| 🛡️ **Users cannot override** — rules බලහතුයි! | 🔴 **Rigid** — ඕනෑතරම ඔබ කරන්න බැරියි! |
| ✅ **High-security sites** වලට **ideal!** (military, government) | 🔴 **Admin-heavy** — සෑම rule එකක්ම admin ට manage කරන්න ඕන! |
| ✅ **Confidentiality guaranteed** — Bell–LaPadula! | ❌ **Less flexible** everyday business සඳහා! 😕 |

---

# Part 9: 👥 RBAC — Role-Based Access Control

> ### 🔴 **"Users are assigned roles; roles carry permissions — so admin scales."**
> ### **"Users ට **roles** assign කරනවා — permissions **roles** carry කරනවා!"** 📈

```
   👥 RBAC — THE FLOW (ඔබේ Lecture එකේ Diagram!)
   ══════════════════════════════════════════════════════════════

        👤👤👤 USERS              👔👔 ROLES              🔑🔑🔑 PERMISSIONS
     (Alice, Bob,        ──assign──▶  (Manager,      ──grant──▶  (Approve,
      Carol)                            Clerk)                      Edit,
        │                                 │                        View)
        │                                 │                          │
        └─────────permissions follow───────┘                          │
                     the ROLE, not the                                 │
                     individual! 🎯                                    │
   ══════════════════════════════════════════════════════════════════

   🎯 "Assign a person to a role ONCE — permissions follow
       the role, not the individual!"
       "කෙනෙකුට role එකක් **එක පාරක** assign කරන්න — permissions
        **role** එකට අල්ලාගෙන යනවා, person ට පමණක් නොවේ!"
```

## 9.1 🧮 RBAC — Real Example (ඔබේ Lecture එකේ Example!)

```
   🏥 HOSPITAL EXAMPLE — ඔබේ Lecture එකේ Example!
   ═══════════════════════════════════════════════════════════

   👥 USERS
   ┌────────┬──────────────────┐
   │ 👤     │ ASSIGNED ROLE    │
   ├────────┼──────────────────┤
   │ Alice  │ 👨‍⚕️ Doctor        │
   │ Bob    │ 👨‍⚕️ Doctor        │
   │ Carol  │ 👩‍⚕️ Nurse         │
   │ David  │ 🧑‍💼 Receptionist  │
   │ Eve    │ 🧑‍💼 Receptionist  │
   └────────┴──────────────────┘

   👔 ROLES                🔑 PERMISSIONS
   ┌──────────┬────────────────────────┐
   │ 👨‍⚕️ Doctor │ Prescribe medicine   │ ← 💊
   │          │ Read/Edit patient     │ ← 📝
   │          │ View test results     │ ← 🔬
   ├──────────┼────────────────────────┤
   │ 👩‍⚕️ Nurse  │ Give medication      │ ← 💊
   │          │ Read patient records  │ ← 📋
   │          │ (NO prescribing!)     │ ← ❌
   ├──────────┼────────────────────────┤
   │ 🧑‍💼 Receptionist │ Schedule       │ ← 📅
   │          │ Register patients     │ ← ➕
   │          │ (NO records access)   │ ← ❌
   └──────────┴────────────────────────┘

   🎓 "Each role carries DIFFERENT rights!" — Receptionist
      ට patient records බලන්න **බැහැ!** 🛑
```

## 9.2 🟢 RBAC in Practice — ඔබේ Lecture එකේ Key Points

```
   🟢 RBAC IN PRACTICE
   ══════════════════════════════════════════════════════

   ①  🏥 HOSPITAL: 'Doctor', 'Nurse', 'Receptionist' each carry
       different rights.
   ②  👑 ROLE HIERARCHY: senior roles INHERIT the permissions
       of junior ones!
   ③  🚪 JML: Joiners, Movers, Leavers — change a ROLE,
       not dozens of individual permissions!
   ④  🔒 LEAST PRIVILEGE: each role bundles ONLY the access
       a job actually needs!
   ⑤  🏆 MOST COMMON: the dominant access-control model in
       enterprises today!
   ══════════════════════════════════════════════════════
```

### ① 👑 Role Hierarchy — Senior roles inherit junior permissions

```
   👑 ROLE HIERARCHY
   ══════════════════════════════════════════════════════

                    👑👑👑 Director
                    ├── 📖 View all reports
                    ├── ✏️ Edit all reports
                    ├── 💰 Approve budgets
                    └── 🔄 inherits everything below! ⬇️
                          │
                    👔👔👔 Manager
                    ├── 📖 View team reports
                    ├── ✏️ Edit team reports
                    └── 🔄 inherits below! ⬇️
                          │
                    👤👤👤 Clerk
                    ├── 📖 View own reports
                    └── ✏️ Edit own reports

   📌 "Senior roles INHERIT the permissions of junior ones!"

   👑 Director ට 👤 Clerk ගේ permissions **automatic** ලෙස ලැබේ!
   🔄 ඒත් 👤 Clerk ට 👑 Director ගේ permissions **නැත!**
```

### ② 🚪 JML — Joiners, Movers, Leavers

```
   🚪 JOINERS, MOVERS, LEAVERS (JML)
   ══════════════════════════════════════════════════════

   🚪 JOINER — නව අයගේ join වීම
   ┌──────────────────────────────────────────────────┐
   │ 👤 Nimal joins as 👤 Sales Clerk                 │
   │ → 🎯 **ONLY assign ONE role!** = 👤 Sales Clerk   │
   │ ✅ පමණක්! (12 individual permissions අලුත්                     │
   │    කරන්න ඕන නැත! 😄)                              │
   └──────────────────────────────────────────────────┘

   🔄 MOVER — අයගේ role එක change වීම
   ┌──────────────────────────────────────────────────┐
   │ 👤 Nimal: 👤 Sales Clerk → 👔 Sales Manager      │
   │ → 🎯 **ONLY change the ROLE!**                    │
   │ ✅ Old permissions අලුත් කරන්න ඕන නැත!                │
   │ ❌ නැත්නම් 😱 **PRIVILEGE CREEP** problem!         │
   └──────────────────────────────────────────────────┘

   🚪 LEAVER — අයගේ ඉවත්වීම (resign/termination)
   ┌──────────────────────────────────────────────────┐
   │ 👤 Nimal leaves the company                      │
   │ → 🔒 **REMOVE the ROLE** → ඔහුගේ සියලු permissions      │
   │   **automatically** නැති වෙනවා! ✅                       │
   │ 📌 ඒත් ACCOUNTS off කරන්න **තාමත් ඕන!**               │
   └──────────────────────────────────────────────────┘
```

### ③ 🔒 Least Privilege in RBAC

```
   🔒 LEAST PRIVILEGE — "each role bundles ONLY what the job needs"
   ══════════════════════════════════════════════════════

   👩‍⚕️ NURSE
   ├── ✅ Give medication         ← ඔහුගේ job එකට ඕන!
   ├── ✅ Read patient records    ← ඔහුගේ job එකට ඕන!
   ├── ❌ Prescribe medicine      ← 🚫 job එකට ඕන නැත!
   └── ❌ Delete patient records  ← 🚫 job එකට ඕන නැත!

   🔒 "ONLY what the job ACTUALLY needs — ඒකයි least privilege!"

   🎓 ඔබේ Lecture එකේ කියනවා: RBAC එකේ **most common model in
      enterprises today!** 🏆
```

---

# Part 10: 🧬 ABAC — Attribute-Based Access Control

> ### 🔴 **"Attributes: decisions use attributes of the user, resource, action, and context."**
> ### **"තීරණයට — user, resource, action, context යන **attributes 4** බලයි!"**

```
   🧬 ABAC — ATTRIBUTE-BASED (ගුණ මත පදනම්)
   ══════════════════════════════════════════════════════════════

   🧬 ඔබට ROLE එකක් තියන්න ඕන නැත — **ගුණ (attributes)** තීරණය! 🎯

   ┌──────────────────────────────────────────────────────┐
   │                    🧬 POLICY ENGINE                  │
   │        "IF all attributes match → ALLOW"            │
   └────────────┬─────────────────────────────────────────┘
                │
   👤 USER ─────┤  🏥 හැටි?
   │  • Job: Cardiologist         👩‍⚕️
   │  • Dept: Cardiology          🏥
   │  • On-shift: TRUE            ⏰ YES
   │  • Location: Teaching Hosp   📍
   │  • Clearance: Doctor         🆔
   │                                             TOTAL: 5 ✅
   📦 RESOURCE ─┤
   │  • Type: Heart-patient record  📄
   │  • Patient dept: Cardiology    🏥
   │  • Sensitivity: High           🔴
   │                                             TOTAL: 3 ✅
   ⚡ ACTION ───┤
   │  • Action: READ                📖
   │                                             TOTAL: 1 ✅
   🌍 CONTEXT ──┤
   │  • Time: 14:30 (on shift)      ⏰
   │  • Device: Hospital terminal   🖥️
   │  • Network: Internal (VPN)     🔒
   │                                             TOTAL: 3 ✅
   ══════════════════════════════════════════════════════

   🎯 RESULT: "cardiologists may read heart-patient records
               ON SHIFT" → ✅ ALLOW!
```

## 10.1 🟢 Policy Example (ඔබේ Lecture එකේ Example!)

```
   🏥 POLICY (ඔබේ Lecture එකේ exact example!)
   ══════════════════════════════════════════════════════

   ┌──────────────────────────────────────────────────────┐
   │  📜 POLICY: "Cardiologists may read heart-patient     │
   │               records ON SHIFT."                     │
   └──────────────────────────────────────────────────────┘
                          │
                          ▼
   👨‍⚕️ Dr. Nimal (Cardiologist) — 🕐 ON SHIFT
   📄 Patient "Kamal" — Heart patient record
        │
        └──▶ ✅ ALL ATTRIBUTES MATCH → **ALLOW!** ✅

   👨‍⚕️ Dr. Nimal (Cardiologist) — 🕐 OFF SHIFT (7pm)
   📄 Patient "Kamal" — Heart patient record
        │
        └──▶ ❌ ON SHIFT = FALSE → **DENY!** 🛑
             (Same doctor! Same record! But TIME attribute fails!)

   👩‍⚕️ Dr. Saman (Orthopedic surgeon) — 🕐 ON SHIFT
   📄 Patient "Kamal" — Heart patient record
        │
        └──▶ ❌ SPECIALITY ≠ Cardiologist → **DENY!** 🛑
```

## 10.2 🧬 ABAC ගුණ 3ක්

| 🟢 ගුණ | අර්ථය (Source අනුව) | උදාහරණය |
|---|---|---|
| 🌍 **Context-aware** | ⏰ **time**, 📍 **location**, 📱 **device** — ඒවාද factor කරන්න පුළුවන්! | "🕐 **රාත්‍රී 10ට** සහ **ඔබේම device** එකෙන් **office** එකේ ඉඳන් පමණක් access!" 🏢 |
| 🎯 **Fine-grained** | 🔬 **ඉතාමත් නිර්තර** rules — හැම attribute එකක්ම check! | "Cardiologist + Heart record + On-shift + Hospital device" — **4ම** check! |
| 📈 **Scalable** | 📊 **ලොකු පද්ධති වලට** පුළුවන් — rules ලියන්න පමණයි! | 📈 1M users — permission 1Mක් manage කරන්න ඕන නැත, **policies** manage කරන්න ඕන! |
| ⚠️ **Complex** | 😰 **අමාරුයි manage කරන්න!** | 😱 කොටස් policies සමඟ conflict — ඒක පරීක්ෂණය කරන්න ඕන! |

> 🟢 **ඔබේ Lecture එකේ නිශ්චත වාකය:**
> ### 🔴 **"Fine-grained: the MOST FLEXIBLE and SCALABLE model — but COMPLEX to manage."**
> ### **"ඉතාමත් **flexible** සහ **scalable** — නමුත් manage කරන්න **complex**!"**

> 🟣 **ප්‍රසිද්ධ උදාහරණ — ඔබේ ජීවිතයේ:**
> - 🏥 **Hospital** — "cardiologists may read heart-patient records on shift"
> - 🏦 **Bank** — "loans > 500,000 ට approval ඕන නම් **දෙවන level manager** ගේ approval ඕන!"
> - 🏢 **Corporate** — "IP address එක **Sri Lanka** විතරක් නම් confidential data access කරන්න **බැහැ!**"
> - ☁️ **AWS** — IAM policies! "resource tag එක = `prod` නම් **delete** කරන්න බැහැ!"

---

# Part 11: 🎯 Choosing a Model

> ### 🟢 **"DAC flexible — file sharing. MAC high-assurance — military. RBAC scalable — enterprises. ABAC dynamic — large systems."**

| Model | 🟢 එක වාක්‍යයෙන් | භාවිතය |
|---|---|---|
| 📂 **DAC** | **"flexible — file sharing"** | 📂 Shared folders, file permissions |
| 🏷️ **MAC** | **"high-assurance — military"** | 🏛️ Government, military, high-security |
| 👥 **RBAC** | **"scalable — enterprises"** | 🏢 Companies, hospitals (most common!) |
| 🧬 **ABAC** | **"dynamic — large systems"** | ☁️ Cloud, IoT, large dynamic systems |

```
   🎯 WHICH MODEL SHOULD YOU CHOOSE?
   ══════════════════════════════════════════════════════

   ❓ ඔබට flexibility ඕනද?           ──▶ 📂 DAC
   ❓ ඔබට maximum security ඕනද?        ──▶ 🏷️ MAC
   ❓ ඔබට scaling ඕනද?                ──▶ 👥 RBAC
   ❓ ඔබට dynamic rules ඕනද?          ──▶ 🧬 ABAC

   ══════════════════════════════════════════════════════
   🟣 REALITY: Real systems COMBINE these! 🏭
   ────────────────────────────────────────────────────
   🏦 Bank එකක:  👥 RBAC (employees) + 🏷️ MAC (sensitive data)
                  + 🧬 ABAC (location/time) + 📂 DAC (files)
   ══════════════════════════════════════════════════════
```

---

# Part 12: 📊 Access-Control Matrix & ACLs vs Capabilities

> ### 🔴 **"An access-control matrix records which subjects may do what to which objects."**
> ### **"Access-control matrix එකකින් දැනගන්න පුළුවන් — **කවුරු ද, මොකද, කුමන object එකටද!**"**

```
   📊 ACCESS-CONTROL MATRIX (ඔබේ Lecture එකේ Table!)
   ══════════════════════════════════════════════════════════════

              📦 OBJECTS
              ├── File A ────┬── File B ────┬── Printer
   👥 SUBJECTS │
              │  📖 Read    │  📖 Read     │  🖨️ Print
   ───────────┼──────────────┼──────────────┼──────────
   👤 Alice    │  ✏️ Write    │  —           │  ✅
   ───────────┼──────────────┼──────────────┼──────────
   👤 Bob      │  📖 Read     │  📖 Read     │  —
              │              │  ✏️ Write    │

   ══════════════════════════════════════════════════════════════
   🔴 RED ROW  = Alice's **CAPABILITY LIST**   (subject-centric!)
   🟢 GREEN COLUMN = File A's **ACL**          (object-centric!)
   ══════════════════════════════════════════════════════════════
```

| | 🔴 **Capability List** | 🟢 **Access Control List (ACL)** |
|---|---|---|
| **කොටස** | 👤 **Subject-centric** (row) | 📦 **Object-centric** (column) |
| **මොකද තියෙනවා** | 👤 **කවුරු ද** මොකද කරන්න පුළුවන්ද | 📦 **එක object එකක** කවුරුද access දෙන්නේ |
| **උදාහරණය** | 👤 **Alice** ට File A (R/W), Printer (Print) | 📄 **File A** ට Alice (R/W), Bob (R) |
| **ප්‍රශ්නය අහන්නේ** | "**මට** මොකද කරන්න **පුළුවන්?**" | "මේ **දේට** කවුරු **පුළුවන්?**" |
| **ප්‍රමාණය** | 👤 **අයගේ ගණනකඊ** | 📦 **දත්ත ගණනකඊ** |
| **පහසු පැතිකරුව** | 👤 එක අයගේ permissions **හැමදාම දන්න** ඕන | 📦 එක දත්තයක permissions **හැමදාම දන්න** ඕන |

```
   🟢 EXAMPLE — File A's ACL (column read)
   ══════════════════════════════════════════
   ┌──────────────────────────────────────┐
   │ 📄 File A — ACL:                    │
   │   👤 Alice  → Read, Write   ✅       │
   │   👤 Bob    → Read          ✅       │
   │   👤 Carol  → (none)        ❌       │
   └──────────────────────────────────────┘

   🔴 EXAMPLE — Alice's Capability List (row read)
   ══════════════════════════════════════════
   ┌──────────────────────────────────────┐
   │ 👤 Alice — Capabilities:            │
   │   📄 File A   → Read, Write  ✅      │
   │   📄 File B   → —            ❌      │
   │   🖨️ Printer  → Print         ✅      │
   └──────────────────────────────────────┘
```

> 🟢 **ඔබේ Lecture එකේ exact wording:**
> 🔴 **"red row = Alice's capability list"**
> 🟢 **"green column = File A's access-control list (ACL)"**

> 🟢 **ඔබේ ජීවිතයේත් — ACL පාවිච්චි කරන තැන්!**
> - 🖥️ **Windows NTFS** — එක file එකකට **ACL** එකක්: Properties → Security tab
> - 🐧 **Linux** — `getfacl file` (ACL බලන්න) | `setfacl -m user:nimal:rw file` (ACL set කරන්න)
> - 🌐 **Windows** — `icacls file` command එකෙන් ACL
> - 📱 **Android** — app එකකට system **ACL** (camera, mic, contacts) — Android 9+ 🔒

## 12.1 🟢 Access Matrix — කාලය අනුවත් වෙනස් වේ!

```
   🕐 ACCESS MATRIX — TIME-DEPENDENT!
   ══════════════════════════════════════════════════════

   👤 Nimal — Monday 9am vs Monday 9pm
   ┌────────────────────┬──────────┬──────────┐
   │                    │ 🕐 9:00am│ 🕐 9:00pm│
   ├────────────────────┼──────────┼──────────┤
   │ 📄 payroll.xlsx    │ ✅ Edit  │ 🚫 None  │ ← 🧬 ABAC (time!)
   │ 📄 public.pdf      │ ✅ Read  │ ✅ Read  │ ← always
   └────────────────────┴──────────┴──────────┘
   🎯 ඒකක් ABAC approach එකයි — time attribute එක බලනවා!
```

---

# Part 13: 📜 Core Security Principles

> ### 🔴 **Access control අවසන් වෙන්නේම 4 principles වලට!**

```
   📜 CORE SECURITY PRINCIPLES — 4ක්
   ══════════════════════════════════════════════════════════════

   ┌────────────────────────────────────────────────────────────┐
   │ ① 🔒 LEAST PRIVILEGE                                     │
   │    "only what is needed"                                 │
   │    👤 ඔබගේ job එකට **ඕන** පමණයි!                        │
   ├────────────────────────────────────────────────────────────┤
   │ ② 👥↔️ SEPARATION OF DUTIES                               │
   │    "split critical tasks"                                 │
   │    👤 එක කෙනෙකුට **ඔක්කොම** කරන්න **එපා!**                │
   ├────────────────────────────────────────────────────────────┤
   │ ③ 🧠 NEED TO KNOW                                       │
   │    "access by relevance"                                 │
   │    📋 ඔබගේ job එකට **අදාළ** දේ විතරයි!                  │
   ├────────────────────────────────────────────────────────────┤
   │ ④ 🛡️🛡️🛡️ DEFENCE IN DEPTH                              │
   │    "layer the controls"                                  │
   │    🔒 Controls **එකක් පමණක් නොවේ — **ලේයර් ගොඩක්**!        │
   └────────────────────────────────────────────────────────────┘
```

| Principle | අර්ථය | 🟢 ප්‍රසිද්ධ උදාහරණය |
|---|---|---|
| 🔒 **Least privilege** | **"only what is needed"** — ඔබගේ job එකට ඕන පමණයි! | 👨‍💼 Manager ට payroll **view** කරන්න ඕන, **delete** කරන්න **ඕන නැත!** 🛑 |
| 👥 **Separation of duties** | **"split critical tasks"** — critical tasks **බෙනවර**! | 💰 එකම කෙනෙකුට **request** කරන්නත් **approve** කරන්නත් **බැහැ!** 2 කෙනා ඕන! |
| 🧠 **Need to know** | **"access by relevance"** — ඔබගේ job එකට අදාළ දේ විතරයි! | 🏥 Nurse ට patient **records** බලන්න පුළුවන්, ඒත් **salary records** බලන්න **බැහැ!** |
| 🛡️ **Defence in depth** | **"layer the controls"** — එකක් පමණක් නොවේ! | 🏦 Bank: 🚪 door lock + 👤 badge + 📋 CCTV + 💻 MFA + 🔥 alarm — **5ක් එකට!** |

> 🟢 **ප්‍රසිද්ධ උදාහරණ — Separation of Duties:**
> 💳 **Bank transaction** — 👨‍💼 **Teller** ගේ කොටස ගන්නවා (ඔබ ට දීලා යනවා) | 👩‍💼 **Supervisor** ගේ කොටස **approve** කරනවා!
> 😈 **ඇයි?** එකම කෙනෙකුට දෙකම කරන්න පුළුවන් නම් — 😱 **ඔහුට steal කරන්න පුළුවන්, සොරම ඒක හොයන්න බැහැ!** (Fraud triangle: ඔහුට ඒක **ලේසියි!)

> 🟢 **ප්‍රසිද්ධ උදාහරණ — Defence in Depth:**
> 🏛️ **White House** එකක් ආරක්ෂා කරන **layers**:
> ```
>    🌍 Perimeter fence     ──▶ layer 1
>    🚪 Security checkpoints ──▶ layer 2
>    🔒 Metal detectors      ──▶ layer 3
>    👤 Badge / credentials   ──▶ layer 4
>    🔐 Vault door            ──▶ layer 5
>    💰 Inside another vault   ──▶ layer 6
> ```
> 😈 **එකක් පමණක් පමණක් පාර කරපු attacker කෙනෙක්ට ඇතුළු වෙන්න බැරියි!** 🛡️🛡️🛡️

---

# Part 14: ⚠️ Pitfalls & Attacks

> ### 🔴 **ඔබේ Lecture එකේ ඉතාමත් වැදගත් — මේවා EXAM එකේ එනවා!**

```
   ⚠️ PITFALLS & ATTACKS
   ══════════════════════════════════════════════════════════════

   😈 ① PRIVILEGE ESCALATION
   ───────────────────────────────────────────────────────────
   👤 Avindu (normal user) → 😈 Attacker exploit කරයි
   🔓 Attacker → 👑 **ROOT / Admin rights!**
   🐧 Linux: $ sudo exploit → $ whoami → **root** 😱

   😈 ② BROKEN ACCESS CONTROL
   ───────────────────────────────────────────────────────────
   🔴 "The #1 WEB RISK (OWASP)" — **missing SERVER-SIDE checks!** 😱
   👤 Client side check (JavaScript) තියෙනවා — ඒත් SERVER එකේ
      check **නැත්නම්** 😈 ඕනෑකුත්තෙක්ට **bypass** කරන්න පුළුවන්!

   😈 ③ PRIVILEGE CREEP
   ───────────────────────────────────────────────────────────
   ⏰ Over TIME: permissions **pile up** ගොඩකනවා!
   2020: Nimal = Clerk → 📋 Read only
   2022: → Manager → 📋 + Edit
   2024: → Temp. Manager → 📋 + Approve
   2026: 🚨 ඔහුට **මුළු අයිටම** permissions — **ඒත් ඔහු Clerk!** 😱
   ❌ **NEVER remove** permissions — role change **කරන්න**!

   😈 ④ EXCESSIVE ACCESS
   ───────────────────────────────────────────────────────────
   🔓 Over-broad rights → 💥 **BLAST RADIUS** ලොකු වෙනවා!
   😈 Breach එකක් වුණොත් — attacker ට access ගත්ත **සියල්ලම** steal! 😱
```

## 14.1 🔴 Broken Access Control — OWASP #1 Risk (ඉතාමත් වැදගත්!)

```
   🔴 BROKEN ACCESS CONTROL — "the #1 WEB RISK (OWASP)"
   ══════════════════════════════════════════════════════════════

   ❌ WRONG (Server-side check නැත!)
   ────────────────────────────────────────────────────────
   📱 Client: "මම admin ද?" කියලා JavaScript එකෙන් check!
      <script>if (user == "admin") showSecretPanel()</script>
   😈 ඒත් SERVER එකේ check කිසිවක් නැත්නම්...
      👤 ඕනෑකුත් කෙනෙක්ට URL එකට යලා secret
         data එක **කියවන්න පුළුවන්!** 💥

   ✅ RIGHT (Server-side check — EVERY request!)
   ────────────────────────────────────────────────────────
   🖥️ Server: if (user.role == "admin") return data;
              else return 403 Forbidden; 🛑
   📋 Every single request එකටම check කරනවා!
   ✅ JavaScript UI එකට කියන්න **පුළුවන්** ඔබට admin ද කියලා — ඒක
      **security** නොවේ! Security **SERVER** එකේ! 🖥️🔒
```

> 🔴 **"Missing server-side checks"** කියන්නේ — **access control decisions ගන්නකොට client side** ඕනෑතරම තබාගැනීම! ඒක **fatal flaw** එකක්!

## 14.2 ✅ Fixes (ඔබේ Lecture එකේ දීලා තිබුණු එක!)

```
   ✅ FIXES — 4ක්!
   ══════════════════════════════════════════════════════

   ① 🔒 ENFORCE LEAST PRIVILEGE
   ───────────────────────────────────────────
   👤 "ඔබට job එකට **ඕන** පමණයි**" — ඒකට වඩා ලැබෙන **එපා!**

   ② 🔍 REVIEW ACCESS REGULARLY
   ───────────────────────────────────────────
   📅 Quarterly access review! 👀
   📋 අලුත් employees ට ඕන අනවශ්‍ය access කවදාද?
   🗑️ leavers ගේ accounts **තාමත්** තියෙනවාද?

   ③ 🚫 DENY BY DEFAULT
   ───────────────────────────────────────────
   🛑 **ඔක්කොම DENY**! ඊට පසුව අවශ්‍ය **ALLOW** කරන්න!
   ❌ "Default ALLOW" = 😱 **සියලුම අයට ඔක්කොම!**
   ✅ "Default DENY"  = 🛡️ **අවශ්‍ය අයට විතරයි!**
      (Whitelist model — ලෝකයේ බොහෝ modern systems මේකයි!)

   ④ 👥↔️ SEPARATION OF DUTIES (4ක් ඇතුළට!)
   ───────────────────────────────────────────
   👤 එකම කෙනෙකුට සම්පූර්ණ **එකම** control එක දෙන්න එපා!
```

> 🟢 **ඔබේ Lecture එකේ exact list:**
> 🔴 **"Fixes: enforce least privilege, review access regularly, deny by default."** ✅

## 14.3 🟢 Privilege Creep — Real Example (ඔබේ ජීවිතයේත්!)

```
   📅 PRIVILEGE CREEP SCENARIO
   ══════════════════════════════════════════════════════

   👤 Nimal ආරමණය වූ "Nimal" — ඔහු role changes වීම නිසා

   ┌────────┬─────────────────┬────────────────────────┐
   │ අවුරුදු │ Role            │ Accumulated permissions │
   ├────────┼─────────────────┼────────────────────────┤
   │ 2020   │ 👤 Clerk        │ 📖 Read own            │
   │ 2022   │ 👔 Manager     │ + ✏️ Edit team         │
   │ 2024   │ 👔 Temp. Mgr   │ + 💰 Approve (temp)    │
   │ 2026   │ 👔 Analyst     │ + 💾 Export all        │
   │        │ (back to clerk)│    ← ⚠️ OLD REMAINS!    │
   └────────┴─────────────────┴────────────────────────┘

   😱 ඔහු **Analyst** — ඒත් **Manager-level** permissions තියෙනවා!
   🔓 Least privilege **VIOLATED!** 🚨

   ✅ CORRECT APPROACH:
   ┌────────┬─────────────────┬────────────────────────┐
   │ 2024   │ 👔 Temp. Mgr   │ ONLY temp permissions  │
   │ 2026   │ 👤 Analyst     │ ONLY analyst perms      │
   │        │ (back to clerk)│ ← 🔒 OLD REMOVED!      │
   └────────┴─────────────────┴────────────────────────┘
```

---

# 🔑 ප්‍රධාන අවබෝධ (Key Takeaways)

| # | අවබෝධය (Source අනුව) |
|---|---|
| **1** | 🔴 **"Access control decides who may do what to which resource."** — 👤 subject, 📦 object, ⚡ operation, 🛡️ **reference monitor** (gatekeeper) |
| **2** | 🧱 **"IAAA: identify, authenticate, authorize, then hold accountable."** — ඛණ්ඩ ප්‍රශ්න: "Who are you?" → "Prove it." → "What may you do?" → "Log the action." |
| **3** | 🔑 **Authentication factors 3ක්** — 🧠 **know**, 🔐 **have**, 👤 **are**; 🔴 **MFA = 2+ different categories** (password + PIN **නොවේ**!) |
| **4** | 📝 **Accountability** — audit trails (who/what/which/when) + 🕐 timestamps + 🔍 SIEM monitoring + 🛡️ **tamper-evident logs** |
| **5** | 🏛️ **Models 4ක්** — 📂 **DAC** (owner decides, flexible 🔓), 🏷️ **MAC** (system labels, 🛡️ Bell–LaPadula), 👥 **RBAC** (roles decide, 📈 enterprise #1), 🧬 **ABAC** (attributes decide, 🎯 dynamic) |
| **6** | 📊 **Access-control matrix** — 🔴 row = **capability list** (subject-centric), 🟢 column = **ACL** (object-centric) |
| **7** | 📜 **Principles 4ක්** — 🔒 least privilege, 👥 separation of duties, 🧠 need to know, 🛡️ defence in depth |
| **8** | ⚠️ **Pitfalls** — 😈 privilege escalation, 🔴 **broken access control (OWASP #1 — missing SERVER-side checks!)**, 😈 privilege creep, 🔓 excessive access → 💥 **blast radius** |
| **9** | ✅ **Fixes** — least privilege enforce, 🔍 regular access review, 🚫 **deny by default** |

---

# 📚 References & Further Reading (ඔබේ Lecture එකේ)

| Reference | Publisher |
|---|---|
| 📗 **Whitman & Mattord: Principles of Information Security** | Cengage |
| 📘 **Stallings: Computer Security: Principles and Practice** | Pearson |
| 📙 **Bishop: Computer Security: Art and Science** | Addison-Wesley |
| 🏛️ **NIST: SP 800-162 (ABAC) and SP 800-53 (AC controls)** | NIST |
| 📕 **Sandhu et al.: Role-Based Access Control Models** | IEEE Computer |

---

# 📝 ස්වයං පරීක්ෂණ ප්‍රශ්න (Self-Check)

| # | ප්‍රශ්නය |
|---|---|
| **Q1** | 🚪 **Access control** කියන්නේ මොකක්ද? 👤 **Subject**, 📦 **Object**, ⚡ **Operation** යන 3කට අර්ථය ලියන්න |
| **Q2** | 🛡️ **Reference monitor** කියන්නේ මොකක්ද? ඒක ඇයි ඉතාමත් වැදගත්? |
| **Q3** | 🔓 **Authentication** සහ 🔑 **Authorization** අතර වෙනස මොකක්ද? **Order** ඇයි important? |
| **Q4** | 🧱 **IAAA** යනු කුමක්ද? එක් එක් අකුරට අර්ථය සහ උදාහරණය ලියන්න |
| **Q5** | 🔑 **Authentication factors 3ක්** නම් කරන්න. ඒවායේ අඩුකම මොකක්ද එක් එක් එකට? |
| **Q6** | 🔴 **MFA** කියන්නේ මොකක්ද? 🔑 Password + 🔢 PIN එකට **MFA ද?** ඇයි? |
| **Q7** | 🏦 **Banking** සහ 📱 **Phone** සඳහා MFA examples ලියන්න. **Adaptive MFA** කොහොමද ක්‍රියා කරයි? |
| **Q8** | 📝 **Audit trail** එකක අන්තර්ගත වුණුපු 4 කුමක්ද? **SIEM** කියන්නේ මොකක්ද? |
| **Q9** | 🔴 Logs **ආරක්ෂා කරන්න** ඇයි? "**Tamper-evident**" කියන්නේ මොකක්ද? |
| **Q10** | 🏛️ **Access control models 4ක්** නම් කරන්න. එක් එක් model එක කවුරු ද decide කරයි? |
| **Q11** | 📂 **DAC** ගේ ගුණ 3ක් සහ අනතුරුකම් 2ක් ලියන්න |
| **Q12** | 🐧 `rwx r-x r--` කියන Linux permission එකේ එක් එක් letter එකේ අර්ථය ලියන්න. `chmod 750` එකේ අර්ථය මොකක්ද? |
| **Q13** | 🏷️ **MAC** එකේ **clearance** සහ **classification** අතර වෙනස මොකක්ද? |
| **Q14** | 🔴 **Bell–LaPadula rule** එක **එක වාක්‍යයෙන්** ලියන්න. "**No read-up**" සහ "**no write-down**" අර්ථ කරන්න |
| **Q15** | 🟢 **MAC in practice** examples 3ක් ලියන්න. MAC ගේ strength සහ trade-off මොකක්ද? |
| **Q16** | 👥 **RBAC** එකේ "users → roles → permissions" flow එක diagram එකකින් අඳින්න. ඇයි RBAC **scalable**? |
| **Q17** | 🏥 **Hospital** example එකෙන් RBAC පෙන්වන්න. **Role hierarchy** එකේ අර්ථය මොකක්ද? |
| **Q18** | 🚪 **JML (Joiners, Movers, Leavers)** කියන්නේ මොකක්ද? RBAC එකට ඒක ඇයි important? |
| **Q19** | 🧬 **ABAC** එකේ decision එකට බලන **attributes 4ක්** නම් කරන්න. Policy example එකක් ලියන්න |
| **Q20** | 🎯 එක් model එකක් **තෝරන්නේ කොහොමද?** DAC/MAC/RBAC/ABAC එක් එක් එකක භාවිතය ලියන්න |
| **Q21** | 📊 **Access-control matrix** එකේ **capability list** සහ **ACL** අතර වෙනස මොකක්ද? |
| **Q22** | 📜 **Core security principles 4ක්** නම් කරන්න. ඒවායේ practical උදාහරණ එකක් එකක් ලියන්න |
| **Q23** | 😈 **Privilege escalation**, 🔴 **broken access control**, 😈 **privilege creep**, 🔓 **excessive access** — 4ක් අර්ථ කරන්න |
| **Q24** | 🔴 **Broken access control** OWASP **#1 risk** ඇයි? **Server-side checks** ඇයි ඉතාමත් වැදගත්? |
| **Q25** | ✅ **Fixes 3ක්** නම් කරන්න. "**Deny by default**" කියන්නේ මොකක්ද? |

---

# ✅ පිළිතුරු (Self-Check Answers)

## A1. Access Control + Subject/Object/Operation

> **අර්ථය:** Access control කියන්නේ **resource එකකට කවුරු ද කුමන action එකක්ද කරන්න පුළුවන්ද යන තීරණය ගැනීමයි.**

| 🟢 පර්යාය | අර්ථය | උදාහරණ |
|---|---|---|
| 👤 **Subject** | **Active entity** — request එකක් යවන කෙනා/දේ | 👨‍💼 user, ⚙️ process, 📱 device |
| 📦 **Object** | **Protected resource** | 📄 file, 🗄️ database, 🚪 room, 🖥️ device |
| ⚡ **Operation** | **ඉල්ලන action** | 📖 read, ✏️ write, ▶️ execute, 🗑️ delete |
| 🛡️ **Reference monitor** | **Gatekeeper** — හැම request එකක්ම check කරන එක | 🚪 Access control mechanism එකේ මඟ එක |

> 🎯 **Goal:** *"Give the right people the right access — and stop everyone else."*

## A2. Reference Monitor

> **අර්ථය:** 🛡️ Access control mechanism එකේ **central gatekeeper** — subject එකකින් object එකට **ගිය** හැම request එකක්ම **පරීක්ෂණය** කරන කොටස.

> 🔴 **ඇයි ඉතාමත් වැදගත්?** මොකද ඒක —
> 1. 🛡️ **සම්පූර්ණයෙන්ම mediate** කරනවා — subject → object **කියන හැම path එකක්ම** ඒක හරහා යන්න ඕන!
> 2. 🚫 **Bypass කරන්න බැහැ!**
> 3. 🧪 **Testable / Verifiable**
> 4. 🔒 **Always invoked** — හැම request එකකටම!

## A3. Authentication vs Authorization

| | 🔓 **Authentication** | 🔑 **Authorization** |
|---|---|---|
| **ප්‍රශ්නය** | **WHO are you?** | **WHAT may you do?** |
| **අර්ථය** | 🆔 අනන්‍යතාවය ඔප්පු කිරීම | 🎯 අනුමත ක්‍රියා ලබාදීම |
| **✈️ උදාහරණ** | **Passport** පෙන්වනවා (check-in) | **Boarding pass** — Seat 24A විතරයි! |
| **ක්‍රම** | 🔑 Password, 👤 Biometrics, 📱 OTP | 📋 ACL, 👥 Role, 🏷️ Policy |

> 🔴 **Order ඇයි important?** — *"You authenticate FIRST, then the system authorizes each action."* 🔓 → 🔑 → 📝
> 🔴 **Common mix-up:** *"A valid login does not automatically mean full access!"* — ✅ login valid ද? **ඒත්** ඒකෙන් **ඕනෑකුත්** resource එකකට යන්න **බැති** වෙන්න පුළුවන්! (Passport valid, ඒත් ඔබට **Business Class** seat එකට යන්න **බැහැ**!)

## A4. IAAA — Identification, Authentication, Authorization, Accountability

| # | Letter | Term | අර්ථය | උදාහරණය |
|---|---|---|---|---|
| 1 | 🆔 **I** | **Identification** | **අනන්‍යතාවයක් claim කිරීම** | 👤 "මම **Avindu**" කියලා username type කරනවා |
| 2 | 🔓 **A** | **Authentication** | **ඒ identity එක ඔප්පු කිරීම** | 🔑 Password / 👤 fingerprint / 📱 OTP |
| 3 | 🔑 **A** | **Authorization** | **අනුමත ක්‍රියා ලබාදීම** | 📋 "payroll edit කරන්න **පුළුවන්!**" |
| 4 | 📝 **A** | **Accountability** | **කළ දේ log කිරීම** | 💾 "Avindu 14:30 ට payroll කළේ" |

> 🎓 **Sequence:** **Identify → authenticate → authorize, then hold the user accountable through logging.**
> 🟣 **Identification vs Authentication:** Identification = 🗣️ **claim** කිරීම ("මම Avindu" කියනවා) | Authentication = 🔒 **prove** කිරීම (password/OTP දාලා **ඔප්පු** කරනවා)

## A5. Authentication Factors 3ක් + අඩුකම්

| Factor | අර්ථය | උදාහරණ | ❌ අඩුකම |
|---|---|---|---|
| 🧠 **Something you KNOW** | ඔබ දන්නා දේ | 🔑 Password, 🔢 PIN | 🔴 **අනිත්කොට දන්නා වෙන්න පුළුවන්!** (sharing, guessing, phishing) |
| 🔐 **Something you HAVE** | ඔබ තියෙන දේ | 💳 Card, 🔑 Token, 📱 Phone | 🔴 **අලුත් කරන්න පුළුවන්!** (lost / stolen 😬) |
| 👤 **Something you ARE** | ඔබ මොකද කියනවා | 👆 Fingerprint, 😊 Face | 🔴 **ලෝකය පුරාම ඔබමත්!** — fingerprint එක copy කරන්න පුළුවන් 😱 |

> 🔴 **ඒ නිසාම** 🔴 **MFA** ඕන — **factor 2ක් හෝ ඊට වඩා** එකට combine කරනවා!

## A6. MFA — Password + PIN එකට MFA ද?

> ### 🔴 **"Two or more factors: combine something you know, have, and/or are."**
> ### **MFA = 2+ *different categories*!**

| Combination | MFA ද? | ඇයි? |
|---|---|---|
| 🔑 Password + 🔢 PIN | ❌ **නැත!** | 😱 දෙකම **🧠 KNOW** category — factor එකක් පමණයි! |
| 🔑 Password + 🔑 Password | ❌ **නැත!** | 😱 එකම factor දෙකක්! |
| 🔑 Password + 💳 Card | ✅ **ඔව්!** | 🧠 KNOW + 🔐 HAVE = **2 factors!** |
| 🔑 Password + 📱 OTP | ✅ **ඔව්!** | 🧠 KNOW + 🔐 HAVE (phone) = **2!** |
| 🔢 PIN + 👆 Fingerprint | ✅ **ඔව්!** | 🧠 KNOW + 👤 ARE = **2!** |
| 👆 Fingerprint + 😊 Face | ⚠️ **අරෙක්** | 👤 ARE + 👤 ARE — **සමාන category** → strict reading වලදී එකක් ලෙස count! |

> 🔴 **ඇයි important?** — *"A stolen password alone is no longer enough to get in!"* 😈 password එක ගෙනගත්තත් **ඔබගේ phone/ඇඟිල්ල** නැත්නමුත් **ඇතුළු වෙන්න බැරියි!** 🛡️

## A7. MFA Examples + Adaptive MFA

| Context | Factor 1 | Factor 2 | Result |
|---|---|---|---|
| 🏦 **Banking** | 🔑 Password (KNOW) | 📱 **OTP** sent to phone (HAVE) | ✅ **MFA!** |
| 📱 **Phone unlock** | 🔢 PIN / pattern (KNOW) | 👆 Fingerprint / 😊 Face (ARE) | ✅ **MFA!** |
| 📊 **Adaptive** | 🔑 Password | 📍 **location** + 📱 **device** check | ✅ Risk-based! |

> ### 📊 **Adaptive MFA = "step up checks for risky logins"**
>
> | Login Scenario | Risk | Action |
> |---|---|---|
> | 🏠 ගෙදර + 📱 ඔබේ phone | 🟢 **Low** | 🔑 Password පමණක් → ✅ **ALLOW** |
> | 🇷🇺 රුසියාව + 💻 අලුත් laptop | 🔴 **High** | 🛑 **Step-up!** 📱 OTP / 📧 Email / 👤 Biometric / ⏰ Timeout |
>
> 🎯 **ඇයි important?** එකම password එක — ගෙදර ඉඳන් ඉල්ලනකොට පමණක් ද? 😈 රුසියාවෙන් ඉල්ලනකොට **අනතුරුකම් check** කරනවා!

## A8. Audit Trail + SIEM

### 📝 Audit trail එකක අන්තර්ගතය 4ක්:
| # | Field | ප්‍රශ්නය |
|---|---|---|
| 1 | 👤 **Who** | කවුරුද කළේ? |
| 2 | ⚡ **What** | මොකද කළේ? (read/write/delete) |
| 3 | 📦 **Which resource** | කුමන දේටද? |
| 4 | 🕐 **When** | කවදාද? (**timestamp** — අනවශ්‍යයි!) |

> 🔴 **"Timestamps are essential for reconstructing events after an incident."** — incident එකකට **පසුව** මොකද **වුණේ** කියලා **ප්‍රතිනිර්මාණය** කරන්න timestamps **අනවශ්‍යයි!**

### 🔍 **SIEM** කියන්නේ මොකක්ද?
**SIEM = Security Information and Event Management** — logs **collect** කරලා **correlate** කරන tools සටහනයි! 🖥️ server logs + 🌐 firewall logs + 📱 device logs → 📊 SIEM → 🚨 correlated alerts!

> 🟢 **Non-repudiation:** 🆔 ශක්තිමත් identity එකක් → කරපු action එක **පසුව නොසිදුන්න** බැහැ! ("**මම කළේ නැත!**" කියන්න **බැහැ!**) ✍️

## A9. Logs ආරක්ෂා කරන්න — Tamper-Evident

> ### 🔴 **"Protect the logs: attackers try to erase them — keep them tamper-evident."**
> **Attacker ට log එක **මැකීම** / **වෙනස් කිරීම** පුළුවන් — ඒ නිසා log එක **ඔබට වෙනස් කිරීම දැනගත හැකි** ලෙස තියාගන්න!**

**🛡️ Defenses:**
| # | Defense | විස්තරය |
|---|---|---|
| 1 | 📝 **WORM storage** | Write-Once-Read-Many — **ලියන්න පුළුවන්, වෙනස් කරන්න බැතියි!** |
| 2 | 🖥️ **Centralised logs** | Attacker ට **local** logs වෙනස් කරන්න **බැරියි!** |
| 3 | 🔐 **Cryptographic signing** | #️⃣ log එක **hash/sign** කරනවා — change කළොත් **දැනගන්න පුළුවන්!** |
| 4 | 🚫 **Restricted access** | Admin ටවත් **read-only!** |
| 5 | 🌐 **Off-site backup** | 🔥 Local logs නැති උනත් remote copy එකක් තියෙනවා! |
| 6 | 🕐 **NTP time sync** | ⏰ timestamps **බොරු වෙන්න එපා!** (clock එක වෙනස් කළොත් evidence **අනවර්යයි!**) |

## A10. Access Control Models 4ක්

| Model | කවුරු ද decide කරයි? | එක වාක්‍යයෙන් |
|---|---|---|
| 📂 **DAC** | 👤 **Resource owner** | *"the **owner** decides"* — owner grants/revokes **at will** |
| 🏷️ **MAC** | 🖥️ **System (security labels)** | *"**system labels** decide"* — user clearance + data classification |
| 👥 **RBAC** | 👔 **Role** | *"**roles** decide"* — users assigned roles, roles carry permissions |
| 🧬 **ABAC** | 🧬 **Attributes** | *"**attributes** decide"* — user, resource, action, context |

## A11. DAC — ගුණ 3ක් + අනතුරුකම් 2ක්

### ✅ ගුණ 3ක්:
| # | ගුණ | විස්තරය |
|---|---|---|
| 1 | 👤 **Owner control** | 👤 Resource owner ම **grants සහ revokes** කරන්න **ඕන ට**! |
| 2 | 📋 **ACLs** | 🔵 Permissions **per object** store කරනවා — **access-control lists** |
| 3 | 🖥️ **Familiar** | 🟢 **Windows NTFS, Linux, shared file systems** වල දැනටමත්! |

### 🔴 අනතුරුකම් 2ක්:
| # | Risk | විස්තරය |
|---|---|---|
| 1 | 🕳️ **Mis-grant** | 🔴 Users **අනවශ්‍ය permissions** දෙන්න පුළුවන් — **ඔවුන් දුන්නේ නොදනන** permission! |
| 2 | 🦠 **Malware inherits rights** | 🔴 Malware එකක් user ගේ account එකෙන් run කළොත් — ඒකට **user ගේ සියලු rights** inherit වෙනවා! 😱 |

## A12. Linux Permissions — `rwx r-x r--` + chmod 750

### 📊 `rwx r-x r--  →  report.txt`
| Position | අකුර් | අර්ථය | report.txt |
|---|---|---|---|
| 👤 **OWNER** | `rwx` | read · write · execute | ✅ කියවන්න, ✏️ වෙනස් කරන්න, ▶️ run කරන්න **පුළුවන්** |
| 👥 **GROUP** | `r-x` | read · execute | ✅ කියවන්න, ▶️ run කරන්න **පුළුවන්** — ❌ write **බැහැ!** |
| 👥 **OTHERS** | `r--` | read only | ✅ කියවන්න **පමණයි!** ❌ write/execute **බැතියි!** |

### 🔢 `chmod 750 report.txt` = ?
| Digit | අර්ථය | Letters |
|---|---|---|
| **7** | 👤 OWNER = 4+2+1 | `rwx` ✅ read+write+execute |
| **5** | 👥 GROUP = 4+1 | `r-x` ✅ read+execute (no write) |
| **0** | 👥 OTHERS | `---` 🚫 **කිසිවකටත් access නැත!** |

> 🔢 **Formula:** `r = 4`, `w = 2`, `x = 1`, `rwx = 7`, `r-x = 5`, `--- = 0`
> 🔴 **"The owner sets these bits — the essence of DAC!"** — owner ම set කරනවා!

## A13. MAC — Clearance vs Classification

| | 👤 **Clearance** | 📦 **Classification** |
|---|---|---|
| **කවඔරුටද?** | 👤 **User/Subject** ට | 📦 **Data/Object** ට |
| **අර්ථය** | 🆔 ඔහුට **කොච්චර access දෙන්නේ** | 🏷️ දත්ත **කොච්චර සංගෝජනයි** |
| **උදාහරණ** | 👤 Nimal = 🟠 **Secret** clearance | 📄 payroll = 🔴 **Top Secret** classification |
| **Levels** | 🟢 Unclassified, 🟡 Confidential, 🟠 Secret, 🔴 Top Secret | (එකම levels!) |

> 🔴 **ඒවා මඟ කරන්නේ SYSTEM ම!** 👤 User **override** කරන්න **බැරියි!** 🛑

## A14. Bell–LaPadula Rule

> ### 🔴 **"A subject cleared to Secret may: read Secret and below, NOT read Top Secret (no read-up), NOT write to lower levels (no write-down)."**
> ### 🎯 **Purpose: "protect confidentiality"!**

### 📖 READ operations (👤 Secret-cleared subject එකකට):
| Data level | Result | නිසා? |
|---|---|---|
| 🟢 Unclassified | ✅ **READ කරන්න පුළුවන්** | "**read down**" ✅ — පහළ classification! |
| 🟡 Confidential | ✅ **READ කරන්න පුළුවන්** | "**read down**" ✅ |
| 🟠 Secret | ✅ **READ කරන්න පුළුවන්** | Same level ✅ |
| 🔴 **Top Secret** | 🚫 **READ කරන්න බැරියි!** | 🚫🚫 **"NO READ-UP"!!!** |

### ✏️ WRITE operations (👤 Secret-cleared subject එකකින්):
| Data level | Result | නිසා? |
|---|---|---|
| 🔴 Top Secret | ✅ **WRITE කරන්න පුළුවන්** | Upward — ✅ allowed |
| 🟠 Secret | ✅ **WRITE කරන්න පුළුවන්** | Same level ✅ |
| 🟡 Confidential | 🚫 **WRITE කරන්න බැරියි!** | 🚫🚫 **"NO WRITE-DOWN"!!!** |
| 🟢 Unclassified | 🚫 **WRITE කරන්න බැරියි!** | 🚫🚫 **"NO WRITE-DOWN"!!!** |

> 🎓 **ඇයි "no write-down"?** Secret කෙනෙකු Unclassified ට write කළොත් — 😱 ඔහුගේ **Secret data ලෝකයටම leak!** 🛡️ ඒක **prevent** කරනවා — "**sensitive → less sensitive**" දිශාවට write කරන්න **බැහැ!"**

## A15. MAC in Practice — Examples 3ක් + Strength/Trade-off

| # | Example | විස්තධය |
|---|---|---|
| 1 | 🏛️ **Government & military** | 🔴 Top Secret / 🟠 Secret / 🟡 Confidential **classifications** — ජාතික ආරක්ෂාව! |
| 2 | 🐧 **SELinux & AppArmor** | 🐧 **Linux** mandatory policies **processes** වලට **enforce** කරනවා! |
| 3 | 📱 **Mobile sandboxes** | 🍎 **iOS**, 🤖 **Android** — එක්තර app එකක් system policy එකකින් **confine** කරනවා! |

| ✅ **Strengths** | ❌ **Trade-offs** |
|---|---|
| 🛡️ **Users cannot override** — rules බලහතුයි! | 🔴 **Rigid** — ඕනෑතරම flexibility නැත! |
| 🛡️ **High-security sites** වලට **ideal!** | 🔴 **Admin-heavy** — සෑම rule එකක්ම manage කරන්න ඕන! |
| ✅ **Confidentiality guaranteed** | ❌ **Less flexible** everyday business සඳහා! 😕 |

## A16. RBAC Flow + ඇයි Scalable?

```
   👤👤👤 USERS  ──assign──▶  👔👔 ROLES  ──grant──▶  🔑🔑🔑 PERMISSIONS
   (Alice, Bob,      (Manager, Clerk)        (Approve, Edit,
    Carol)                                    View)

   🎯 "Assign a person to a role ONCE — permissions follow
       the ROLE, not the individual!"
```

> ### 🔴 **ඇයි RBAC ස්කේලීය? (ඔබේ Lecture එකේ exact wording)**
>
> | Without RBAC (DAC) 😱 | With RBAC ✅ |
> |---|---|
> | 👤 1,000 අයට **එක් object එකකට** ACL එකක 1,000 entries! | 👥 **Role 5ක්** define කරලා — ඒක **පමණයි!** |
> | 🔴 New employee කෙනෙකුට **permissions 50ක්** individually දෙන්න ඕන! | 🎯 **Role එකක්** assign කරන්න පමණයි — permissions **automatic**! |
> | 🔴 Role change උනොත් — **permissions 50ක්** manually update! | 🎯 **Role** එක change කරන්න පමණයි! |
> | 😱 **Inconsistent!** — කවුරුට කුමන permission ද **කවුරුටත් කියන්න බැහැ! | ✅ **Consistent** — role එකකට = permissions එකක්! |
>
> 🎓 *"Most common: the **dominant access-control model in enterprises today!**"* 🏆

## A17. Hospital Example + Role Hierarchy

### 🏥 Hospital RBAC:
| 👥 User | 👔 Role | 🔑 Permissions |
|---|---|---|
| 👨‍⚕️ Alice | **Doctor** | 💊 Prescribe, 📝 Edit records, 🔬 View tests |
| 👨‍⚕️ Bob | **Doctor** | 💊 Prescribe, 📝 Edit records, 🔬 View tests |
| 👩‍⚕️ Carol | **Nurse** | 💊 Give medication, 📋 Read records — ❌ **NO prescribing!** |
| 🧑‍💼 David | **Receptionist** | 📅 Schedule, ➕ Register — ❌ **NO records access!** |

> 🎓 *"Each role carries different rights!"* — Receptionist ට **patient records** බලන්න **බැහැ!** 🛑

### 👑 Role Hierarchy:
```
   👑👑👑 Director  ──▶ 📖 View all + ✏️ Edit all + 💰 Approve
        │  🔄 INHERITS everything below! ⬇️
   👔👔👔 Manager  ──▶ 📖 View team + ✏️ Edit team
        │  🔄 INHERITS below! ⬇️
   👤👤👤 Clerk    ──▶ 📖 View own + ✏️ Edit own
```
> 🔑 **"Senior roles INHERIT the permissions of junior ones."**
> ✅ 👑 Director ට 👤 Clerk ගේ permissions **automatic** | ❌ 👤 Clerk ට 👑 Director ගේ permissions **නැත!**

## A18. JML — Joiners, Movers, Leavers

> 🎓 *"Joiners, movers, leavers: **change a role, not dozens of individual permissions**!"*

| | අර්ථය | කරන දේ | ✅ වාසි |
|---|---|---|---|
| 🚪 **JOINER** | අලුත් අයගේ join වීම | 🎯 **Role එකක්** assign කරනවා | 1 action එකකින් **ඔක්කොම** ලැබේ! 😄 |
| 🔄 **MOVER** | Role change වීම | 🔄 **Role එක** change කරනවා | Old permissions **auto remove** — 😱 **privilege creep** නැත! |
| 🚪 **LEAVER** | ඉවත්වීම (resign/fired) | 🔒 **Role එක** remove කරනවා | සියලු permissions **automatic** නැති වෙනවා! |

> 🔴 **ඒත්!** 📌 **Accounts / tokens / badge access තාමත් off කරන්න ඕන!** Role remove කළට **system එකේ account එක ඉතිරි වුණොත්** 😱 — attacker ට **තාමත් access!** 🚨
> 🔴 **Privilege creep නොවීමට:** Mover වෙද්දී — ❌ **"දැනට permissions ටවත් **තියාගන්නම!**"** | ✅ **"Role එක වෙනස් කරන්න පමණයි — permissions ඔක්කොම automatically!"**

## A19. ABAC — Attributes 4ක් + Policy Example

### 🧬 Attributes 4ක්:
| Category | Attributes උදාහරණ | |
|---|---|---|
| 👤 **User** | 🆔 ID, 👔 Job/role, 🏥 Dept, 🎖️ Clearance | 👤 **මොකද** user ද |
| 📦 **Resource** | 📄 Type, 🏷️ Sensitivity, 📍 Location | 📦 **මොකද** object එක ද |
| ⚡ **Action** | 📖 Read, ✏️ Write, 🗑️ Delete | ⚡ **මොකද** කරයි ද |
| 🌍 **Context** | 🕐 Time, 📍 Location, 📱 Device, 🌐 Network | 🌍 **කවදා, කොහෙද, කොහොමද** |

### 📜 Policy Example (ඔබේ Lecture එකේ exact example!):
> **"Cardiologists may read heart-patient records on shift."**
>
> | Scenario | Result | කුමක් ද match නොවුණේ? |
> |---|---|---|
> | 👨‍⚕️ Cardiologist + 🕐 ON SHIFT + 📄 Heart record | ✅ **ALLOW** | — සියල්ල match! |
> | 👨‍⚕️ Cardiologist + 🕐 **OFF SHIFT** + 📄 Heart record | 🛑 **DENY** | 🕐 **ON SHIFT = FALSE** |
> | 👩‍⚕️ **Orthopedic** surgeon + 🕐 ON SHIFT | 🛑 **DENY** | 👔 **SPECIALTY ≠ Cardiologist** |
> | 👨‍⚕️ Cardiologist + 🕐 ON SHIFT + 📄 **Dental** record | 🛑 **DENY** | 📦 **Record type ≠ Heart** |

> 🔴 **"Fine-grained: the most flexible and scalable model — but complex to manage."** 🎯

## A20. Model එකක් තෝරන්නේ කොහොමද?

| Model | භාවිතය | තෝරන්නේ මෙතනද? |
|---|---|---|
| 📂 **DAC** | **"flexible — file sharing"** | 📂 Shared folders, file permissions වලට — ඔබට **flexibility** ඕන නම්! |
| 🏷️ **MAC** | **"high-assurance — military"** | 🏛️ **Government, military, high-security** සඳහා — maximum security ඕන නම්! |
| 👥 **RBAC** | **"scalable — enterprises"** | 🏢 **Companies, hospitals** (most common!) — roles clear නම්! |
| 🧬 **ABAC** | **"dynamic — large systems"** | ☁️ **Cloud, IoT, large dynamic** systems — complex rules ඕන නම්! |

> 🟣 **Reality:** 🏭 Real systems **මේ ක්‍රම එකතු** කරනවා!
> 🏦 **Bank එකක:** 👥 RBAC (employees) + 🏷️ MAC (sensitive data) + 🧬 ABAC (location/time) + 📂 DAC (files)

## A21. Capability List vs ACL

| | 🔴 **Capability List** | 🟢 **Access Control List (ACL)** |
|---|---|---|
| **කොටස** | 👤 **Subject-centric (ROW)** | 📦 **Object-centric (COLUMN)** |
| **මොකද තියෙනවා** | 👤 **කවුරු ද** මොකද කරන්න පුළුවන්ද | 📦 **එක object එකක** කවුරුද access දෙන්නේ |
| **උදාහරණ** | 👤 **Alice**: File A (R/W), Printer (Print) | 📄 **File A**: Alice (R/W), Bob (R) |
| **ප්‍රශ්නය** | "**මට** මොකද කරන්න **පුළුවන්?**" | "මේ **දේට** කවුරු **පුළුවන්?**" |
| **ප්‍රමාණය** | 👤 **අයගේ ගණනකඊ** | 📦 **දත්ත ගණනකඊ** |

> 🎓 **ඔබේ Lecture එකේ exact wording:**
> 🔴 *"red row = Alice's **capability list**"* | 🟢 *"green column = File A's **access-control list (ACL)**"*

> 🟢 **ඔබේ ජීවිතයේත්:** 🐧 Linux `getfacl` / `setfacl` | 🖥️ Windows `icacls` | NTFS Security tab | 📱 Android app permissions (9+)

## A22. Core Security Principles 4ක් + Examples

| Principle | එක වාක්‍යයෙන් | 🟢 Practical උදාහරණ |
|---|---|---|
| 🔒 **Least privilege** | **"only what is needed"** | 👨‍💼 Manager ට payroll **view** කරන්න ඕන, **delete** කරන්න **ඕන නැත!** |
| 👥 **Separation of duties** | **"split critical tasks"** | 💳 Teller ගේ **කොටස** + Supervisor ගේ **approve** — එකම කෙනෙකුට **දෙකම බැහැ!** |
| 🧠 **Need to know** | **"access by relevance"** | 🏥 Nurse ට **patient records** බලන්න පුළුවන්, **salary records** බලන්න **බැහැ!** |
| 🛡️ **Defence in depth** | **"layer the controls"** | 🏦 door lock + badge + CCTV + MFA + alarm — **5 layers!** 🛡️🛡️🛡️ |

> 🟢 **Separation of Duties — ඇයි? (Fraud triangle)**
> 💳 Bank එකක: 👨‍💼 Teller (ගන්නවා) + 👩‍💼 Supervisor (approve කරනවා)
> 😈 **ඇයි?** එකම කෙනෙකුට දෙකම කරන්න පුළුවන් නම් — 😱 ඔහුට **steal** කරන්න පුළුවන්, **සොරම ඒක හොයන්න බැහැ!**

> 🟢 **Defence in Depth — Layers:**
> ```
>    🌍 Perimeter fence      ──▶ layer 1
>    🚪 Security checkpoints ──▶ layer 2
>    🔒 Metal detectors      ──▶ layer 3
>    👤 Badge / credentials  ──▶ layer 4
>    🔐 Vault door           ──▶ layer 5
>    💰 Inside another vault  ──▶ layer 6
> ```
> 😈 **එකක් පමණක්** පාර කරපු attacker කෙනෙක්ට **ඇතුළු වෙන්න බැරියි!** 🛡️🛡️🛡️

## A23. Pitfalls 4ක්

| # | Pitfall | අර්ථය | උදාහරණ |
|---|---|---|---|
| 1 | 😈 **Privilege escalation** | 😈 Attacker ට flaws exploit කරලා **higher rights** ගන්නවා | 🐧 `$ sudo exploit` → `$ whoami` → **root** 😱 |
| 2 | 🔴 **Broken access control** | 🔴 **The #1 WEB RISK (OWASP)** — **missing server-side checks!** | 👤 Client එකේ JS check තියෙනවා, ඒත් **server එකේ නැත්නම්** ඕනෑකුත්තෙක්ට **bypass!** 💥 |
| 3 | 😈 **Privilege creep** | 😈 Permissions **කාලයත් එක්ක pile up** වීම | ⏰ 2020 Clerk (Read) → 2026 Analyst (**Manager-level තවමත්!**) 🚨 |
| 4 | 🔓 **Excessive access** | 🔓 Over-broad rights → 💥 **blast radius** ලොකු වෙනවා | 😈 Breach එකක් = attacker ට **ඔක්කොමම** steal! 😱 |

## A24. Broken Access Control — OWASP #1

> ### 🔴 **"Broken access control: the #1 web risk (OWASP)"** — **missing SERVER-side checks!**

**❌ WRONG:**
```
   📱 Client: "මම admin ද?" JavaScript එකෙන් check කරනවා!
      <script>if (user == "admin") showSecretPanel()</script>
   😈 Server එකේ check කිසිවක් නැත්නම් — ඕනෑකුත් කෙනෙක්ට URL එකට යලා
      secret data **කියවන්න පුළුවන්!** 💥
```

**✅ RIGHT:**
```
   🖥️ Server: if (user.role == "admin") return data;
              else return 403 Forbidden; 🛑
   📋 **EVERY SINGLE REQUEST** එකටම check කරනවා!
```

> 🔴 **ඇයි server-side checks ඉතාමත් important?**
> 🔓 **Client-side check කිසිවක් SECURITY නොවේ!** — ඔබට **UI එක** ඔබට **කියන්න** පුළුවන් ඔබ admin ද කියලා (ඒක **sanity check** එකක් විතරයි!) — ඒත් 😈 **attacker ට client එක **ඔහුටම වෙනස් කරන්න** පුළුවන්!** (DevTools, proxy tools)
> ✅ **Security decisions 100% SERVER side තියාගන්න** — client එකේ check ඒකට **supplement** එකක් විතරයි! 🖥️🔒

## A25. Fixes 3ක් + Deny by Default

| # | Fix | අර්ථය |
|---|---|---|
| 1 | 🔒 **Enforce least privilege** | 👤 ඔබට **job එකට ඕන** පමණයි — ඒකට වඩා **ලබාදෙනවා එපා!** |
| 2 | 🔍 **Review access regularly** | 📅 Quarterly access review — 👀 අලුත් employees ට access? 🗑️ leavers ගේ accounts **තවමත්**? |
| 3 | 🚫 **Deny by default** | 🛑 **ඔක්කොම DENY** → ඊට පසුව අවශ්‍ය **ALLOW** කරන්න! |

> ### 🔴 **"Deny by default" කියන්නේ මොකක්ද?**
>
> | Model | ක්‍රමය | අනතුරුකම |
> |---|---|---|
> | ❌ **Default ALLOW** | ඔක්කොමටම access දෙනවා, ඊට පසුව **අවශ්‍ය අයට පමණක් ගන්නවා** | 😱 **ආරක්ෂාව පරණයි!** access ලැබුණු **ඔක්කොමටම**! |
> | ✅ **Default DENY** | මුලින්ම **සියලුමටම DENY**! ඊට පසුව **අවශ්‍ය අයට විතරක්** allow කරනවා! | 🛡️ **Whitelist model** — ලෝකයේ **බොහෝ modern systems** මේකයි! |

> 🎓 **ඔබේ Lecture එකේ exact list:**
> 🔴 **"Fixes: enforce least privilege, review access regularly, deny by default."** ✅

---

# 📅 ඊළඟ සතිය — Week 5: Firewalls, IPS, IDS

> 📅 **Next lecture:** *"Firewall, IPS, IDS Technologies and Characteristics"* — 🔥 **Network layer protection!**
>
> | 🟢 Topic | ඉගෙනගන්න පුළුවන් දේ |
> |---|---|
> | 🔥 **Firewall** | 🧱 Network එකට **ඇතුළට එන attack filter** කරන device/soft/app! |
> | 🛡️ **IPS** | 🔍 Intrusion **Prevention** System — attack **වෙන එපා!** එපා කරනවා! |
> | 👁️ **IDS** | 🔔 Intrusion **Detection** System — attack **වුණාද?** කියලා **alert**! |
> | 📊 **Types** | Packet filter, stateful, application-level (proxy) |
> | 🔴 **Limitations** | 🛡️ **මේක alone ප්‍රමාණවත් නැත!** — ✔️ encryption attacks, novel attacks |

> 🎓 **ඔබ ඉගෙනගත්තා:** 🚪 **Access control = "කවුරුද, ඒකට මොකද පුළුවන් ද"** — **inside** ආරක්ෂාව
> 🎓 **ඊළඟට ඉගෙනගන්නේ:** 🔥 **Firewalls = "ලෝකයේ කවුරුත් ඇතුළට **එන්න එපා!**"** — **perimeter** ආරක්ෂාව
> 🔒 **ඒ ක්‍රමයෙන්ම 🔑 cryptography ඕන වෙනවා!** — Protocol එකත් Week 8 එකේ! (IPSec, SSL/TLS, PGP) 🐍

---

# 📊 Course Progress

| Week | Topic (PDF filename අනුව) | තත්තිය |
|---|---|---|
| 01 | Introduction to Information Security | ✅ සම්පූර්ණයි! |
| 02 | Physical Security | ✅ සම්පූර්ණයි! |
| 03 | Cryptography Concepts | ✅ සම්පූර්ණයි! |
| **04** | **Access Control Mechanisms** | ✅ **සම්පූර්ණයි!** |
| 05 | Firewalls, IPS, IDS Technologies and Characteristics | 🔜 |
| 06 | Malicious Software & Mitigation | 🔜 |
| 07 | Network Attacks & Mitigation | 🔜 |
| 08.1 | Network Security Solutions | 🔜 |
| 08.2 | Network Security Solutions | 🔜 |
| 09 | Virtual Private Networks | 🔜 |
| 10 | Endpoint Protection Solutions | 🔜 |
| 11 | Endpoint Vulnerability Assessment | 🔜 |
