# Week 03 — Cryptography Concepts (ගුප්‍රායමික පරිපූර්ණ)

> **කොර්ස:** ITE3143 — Information Security
> **මූලික දත්ත:** Week 3 - Cryptography Concepts.pdf
> **මතන:** Dr. Sunimal Rathnayake
> 🎯 **මේක Week 2 එකේ පදනමට උඩට යන පෙනහල!** — Week 2 එකේ ඔබ "ඇතුළට යන්න බැරි කරන්න" ඉගෙනගත්තා. මේකෙන් ඔබට **ඇතුළට ගත්තත් data කියවන්න බැරි කරන** ක්‍රම! 🔐

---

## 📅 මේ ලැක්චර් එකේ දොරට

```
1. 🔁 Recap — CIA triad, authentication, non-repudiation, physical security
2. 🔐 Basics — Cryptography කියන්නේ මොකක්ද? අපි භාවිත කරන "භාෂාව"
3. 🔐 Encryption — Symmetric සහ Public-key encryption
4. ✅ Integrity — Hash functions සහ Digital signatures
5. 🤝 Trust — Certificates, PKI, සහ common attacks
6. 🎯 Wrap-up — Best practices සහ key takeaways
```

---

# 🔁 Part 1: Lecture 1 & 2 Recap

> 🔴 **ඉක්මනට මතක තබාගන්න!**

| Week | Concept | කෙටියෙන් |
|---|---|---|
| **1** | 🔒 **C**onfidentiality | අනවස්ථතව සිටින අය පමණක් කියවනවා |
| **1** | ✅ **I**ntegrity | අනවස්ථතව පමණක් වෙනස් වේ |
| **1** | 💡 **A**vailability | අවශ්‍ය විට ලබාගත හැක |
| **1** | 🔑 **Authentication** | "ඔබ ඇත්තටම ඔබද?" ඔප්පු කරයි |
| **1** | ✍️ **Non-repudiation** | "මම ඒක කළේ නැත" කියන්න නොහැක |
| **2** | 🧱 **Physical security** | අනිත් controls ඔක්කොම රඳා තිබෙන **පදනම!** |
| **2** | 🛡️ **Four D's** | Deter → Detect → Delay → Respond |
| **2** | 🎬 **Stuxnet** | Air gap එකක් ඇති = secure **නොවේ**! |

> 💡 **දැන්ම ප්‍රශ්නය මතක් කරගන්න:**
> ### **Week 2 එකේ control එකක් තියෙනවා, attacker ඒකට ඇතුළු වුණොත්?**
> **ඊට පසුව** ඔහු ඔබේ **data කියවන්නත් පුළුවන්!** 😰
> ### **ඒ නිසාම අපට Cryptography ඕන — "ඇතුළට ගියත් ඒක්ක කියවන්න බැරි වෙන්න ඕන!"** 🔐

---

# Part 2: 🔐 Cryptography කියන්නේ මොකක්ද?

> ### 🟢 **නිර්තරය:**
> ### **තොරතුරු transform කරලා (ගොඩනගලා) ආරක්ෂා කරන විද්‍යාව.**

```
   🔐 CRYPTOGRAPHY = "Secret Writing"
   ════════════════════════════════
   Greek: kryptos = hidden, graph = writing
   ඉල්ලා: ගැලවුණු ලියාගැනීම
```

## 2.1 🟢 පදනම් නිර්වචන 4ක් (මුළු Course එකටම ඕන!)

> 🔴 **මේ terms 4ක ඔබට exam එකේ නිර්තර කරන්න ඕන!**

| 🟢 Term | අර්ථය | ප්‍රසිද්ධ උදාහරණය |
|---|---|---|
| 🔐 **Encryption** | **Readable plaintext** එක **unreadable ciphertext** බවට හරවනවා! | 📝 "**මගේ pin එක 1234**" → 🔢 "**a8f3k2mz9q**"! |
| 🔓 **Decryption** | **Ciphertext** එකක් **key** එකක් අරගෙන **ආපසු plaintext** බවට! | 🔢 "**a8f3k2mz9q**" → 📝 "**මගේ pin එක 1234**"! (නිවැරදි key එක ඇතුළත්!) 🔑 |
| 🔑 **The Key** (යතුර) | Transformation එක **control** කරන **secret information**! | 🔑 **Key එක නැත්නම්** ciphertext එක **කියවන්න බැරියි!** 🚫 |
| 🔧 **Cipher** (සියුර) | Transformation එක **කරන algorithm** එක! | 🧩 **Cipher = Algorithm** (ක්‍රමය) / **Key = මුදල** (ප්‍රමාණය) |

> ### 🎓 **ඉතාමත් වැදගත් — Cipher vs Key!**
>
> ```
>   🧩 CIPHER  =  🔧 යන්ත්‍රය  (the LOCK එකම ක්‍රමය!)
>   🔑 KEY     =  🗝️ යතුර    (ඒ lock එක විවෘත කරන එක!)
> ```
>
> 🟢 **ප්‍රසිද්ධ උදාහරණ:**
> | | |
> |---|---|
> | 🧩 **Cipher** | "**මම door එකක් lock කරන්න ඉපදුණා**" — **ක්‍රමය!** (Lock එක **කවදාද** කියන්නේ නැත — **කවදාද** lock කරනවා කියලා පමණයි) |
> | 🔑 **Key** | "**ඒ lock එකට ගැනෙන key එක**" — එය **ගැනෙනවා!** |
>
> 🎓 **සාරාංශය:** 🔧 **Cipher = Algorithm** (ස්ථාවරයි!) | 🔑 **Key = වෙනස් වෙන්න පුළුවන්** (එකට එක් session එකකට වෙනස්!) | 🤫 **Cipher එක නිර්තර කරන්න ඕන, Key එක රැකගන්න!** — මේක **Kerckhoffs's principle** එකයි! (පහලට බලන්න 👇)

## 2.2 🔴 ඇයි අපි Cryptography භාවිත කරන්නේ?

> ### **Cryptography එකෙන් අපට 4ක් ලැබෙනවා — CIA Triad + Authentication!**

```
   🔐 CRYPTOGRAPHY
        │
   ┌────┴─────┬──────────┬──────────────┬─────────────────┐
   │          │          │              │                 │
   ▼          ▼          ▼              ▼
🔒 C        ✅ I        🔑 Auth      ✍️ Non-
Confidentiality Integrity entication   repudiation

   ▲          ▲          ▲              ▲
   │          │          │              │
   │     🟢 HASHING   🟢 DIGITAL     🟢 DIGITAL
   │                  SIGNATURES     SIGNATURES
   │
🟢 ENCRYPTION
(encrypt / decrypt)
```

| Goal | කරන්නේ කොහොමද? | 🟢 Crypto Technique | 🟢 ප්‍රසිද්ධ උදාහරණය |
|---|---|---|---|
| 🔒 **Confidentiality**<br>(data රහස්‍ය කරනවා) | Encryption | 🔐 **Encryption** | 📱 **WhatsApp E2E** — ඔබේ messages **අන්තර්ගේටෝර් මත** පමණක්! |
| ✅ **Integrity**<br>(tampering එක detect) | Hashing | #️⃣ **Hash** | 💾 File එකක **checksum** — එය **වෙනස් වීලා** නම් ඔබට **දැනෙනවා!** |
| 🔑 **Authentication**<br>(ඔබ කවුද කියලා ඔප්පු) | Digital Signatures | ✍️ **Signature** | 💌 Email එකක "**signed by** bank@xyz.lk" — **ඒක ඇත්තටම bank එකගේද** කියලා verify කරයි! |
| ✍️ **Non-repudiation**<br>(ක්‍රියාව deny කරන්න බැරි) | Digital Signatures | ✍️ **Signature** | 🏦 Bank transfer එක — "**මම approve කළේ නැත!**" කියලා ඔබට **කියන්න බැරියි!** |

> 💡 **ඉතාමත් වැදගත්:**
> 🔒 **Encryption එකක් පමණක්** → Confidentiality + Authentication (key එක ඇතුළත් කරයි)
> #️⃣ **Hash එකක් පමණක්** → Integrity (නමුත් **original data නැත!** — ඒ නිසා ඒක **confidentiality ආරක්ෂා කරන්නේ නැත!** 😱)
> ✍️ **Digital signature** → Integrity + Authentication + Non-repudiation **තුනම!** ✅

---

## 2.3 🔴 Encryption & Decryption — සම්පූර්ණ ක්‍රියාවලිය

> ### **Cryptography එක readable message එකක් transform කරනවා — ඒකක් කියවන්න පුළුවන් ඇයියේ නම් පමණයි!**

```
   ┌────────────────────────────────────────────────────────────────┐
   │                                                                │
   │  📝 PLAINTEXT          🔐 ENCRYPTION         🔢 CIPHERTEXT     │
   │  (කියවන්න පුළුවන්)     + 🔑 Key              (කියවන්න නොහැක)   │
   │                                                                │
   │  "Meet me at 5"  ──────────────▶   "xK9#mQ2$"                 │
   │                     ▲                                            │
   │                     └── 🔑 Secret Key = "Ab3"                  │
   │                                                                │
   │  ──────────────────── TRANSMITTED OVER NETWORK ──▶  🌐         │
   │                                                                │
   │  📝 PLAINTEXT          🔓 DECRYPTION                            │
   │  (ආපසු කියවන්න පුළුවන්)   + 🔑 Key                                              │
   │                                                                │
   │  "xK9#mQ2$"    ──────────────▶   "Meet me at 5"                │
   │                                                                │
   └────────────────────────────────────────────────────────────────┘

   🔑 **Key එක transformation එක control කරයි!**
   ⚠️ **Key එක නැත්නම් ciphertext එක UNREADABLE!**
```

> ### 🟢 **ඔබේ ජීවිතයේත් ප්‍රසිද්ධ උදාහරණ:**
>
> | Plaintext | → Key → | Ciphertext |
> |---|---|---|
> | 📝 **"password: myDog123"** | 🔑 key | 🔢 **"8f#k2$9mz"** — **කියවන්න බැරියි!** 🚫 |
> | 📝 **"Transfer Rs. 5000"** | 🔑 key | 🔢 **"Jk2#mQ9"** |
> | 📝 **"මගේ ලිපිනය: No.42"** | 🔑 key | 🔢 **"xK9#mQ2$"** |

## 2.4 🟡 Classical Ciphers (පරණ සියුර) — ඉතාරහස්තුතාවය

> 🟣 **මේක exam එකට ඕන, නමුත් real world එකේ භාවිත කරන්නේ නැත!**

| Type | 🔴 කරන දේ | 🟢 උදාහරණය |
|---|---|---|
| 🔤 **Substitution** (ආදාකරණය) | **Letter එකක් වෙන එකකට replace** කරයි! | 🟢 **Caesar cipher** — මේක පහලින් බලන්න! |
| 🔀 **Transposition** (ස්ථාන වෙනස් කිරීම) | **Letters වල අනුපසු අනුව නැවත සකසයි!** | 🔀 "**HELLO**" → "**LHELO**" (L ඉදිරිටම ගෙන ආවා) |
| 🤫 **Secret method** | පරණ ciphers **algorithm එක සඟවලා** තිබුණා — 🔴 **මෙය weakness එකක්!** | 🧩 "අපේ method එක secret!" — ඒත් **Kerckhoffs** කියනවා ඒක **අනතුරක්!** ❌ |
| 💥 **Easily broken** | 🔴 **Frequency analysis** සහ **brute force** වලට **ඉක්මනටම** break වෙනවා! | 📊 "E" ඉල්ලාට **ඉතා වැඩියි" — ඒ නිසා attacker **E එක guess** කරනවා! 😱 |

> ### 🎓 **ඇයි පරණ ciphers break වෙන්නේ?**
>
> | Attack | කොහොමද break කරයි? |
> |---|---|
> | 📊 **Frequency analysis** | ඉංග්‍රීසි අකුරු වල **E** ඉතා වැඩියි (~12.7%)! ඔබ **ciphertext** එකේ **E එකට** ගැනෙන තැන **බලන්න! |
> | 💪 **Brute force** | 🎯 **සියලුම keys try කරනවා!** (Caesar ට keys **තරම 25යි** පමණක් — ඒක seconds කිහිපයකින් break වෙනවා!) |
>
> 🟢 **ප්‍රසිද්ධ උදාහරණ:**
> 🔐 Caesar cipher, shift = 3: "**HELLO**" → "**KHOOR**" — 🎯 ඔබ **shift=1,2,3...25** ටම try කරන්න! **"KHOOR"** try කරන්න — "**JIPNN**"? "**QURRY**"? — 💡 "**HELLO**"! ✅ **ඔබට තත්පර 5ක් ඇති වුණා!** 😱

---

## 2.5 🔴 Caesar Cipher — Worked Example (සම්පූර්ණ ප්‍රශ්නයක්!)

> 🟢 **මේක classical substitution cipher එකක්** — **letter එකක් හැමදාම ස්ථාවර ලෙස fixed number එකකට shift** කරයි!

### 🔢 Alphabet එකේ Positions

```
   A  B  C  D  E  F  G  H  I  J  K  L  M  N  O  P  Q  R  S  T  U  V  W  X  Y  Z
   0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25
```

### 🔴 Encryption Formula

> ### **Cipher = (Plaintext + 3) mod 26**

### 🧮 "HELLO" එක Encrypt කරනවා (Shift = 3)

| Step | Letter | Position | + 3 | **Result** | (mod 26) |
|---|---|---|---|---|---|
| 1 | **H** | 7 | 7+3 = 10 | **K** | 10 ✅ |
| 2 | **E** | 4 | 4+3 = 7 | **H** | 7 ✅ |
| 3 | **L** | 11 | 11+3 = 14 | **O** | 14 ✅ |
| 4 | **L** | 11 | 11+3 = 14 | **O** | 14 ✅ |
| 5 | **O** | 14 | 14+3 = 17 | **R** | 17 ✅ |

```
   PLAIN              CIPHER
    H  ──▶  K          H  →  K     (7  → 10)
    E  ──▶  H          E  →  H     (4  →  7)
    L  ──▶  O    ⟹    L  →  O     (11 → 14)
    L  ──▶  O          L  →  O     (11 → 14)
    O  ──▶  R          O  →  R     (14 → 17)
```

### 🔓 Decryption (ආපසු කරන්නේ කොහොමද?)

> ### **Plain = (Cipher − 3) mod 26**

| Cipher | − 3 | Result | Plain |
|---|---|---|---|
| **K** (10) | 10−3 = 7 | **H** ✅ |
| **H** (7) | 7−3 = 4 | **E** ✅ |
| **O** (14) | 14−3 = 11 | **L** ✅ |
| **O** (14) | 14−3 = 11 | **L** ✅ |
| **R** (17) | 17−3 = 14 | **O** ✅ |

> ### **Cipher = (Plaintext + 3) mod 26 → "HELLO" becomes "KHOOR"** ✅

### 🟣 mod 26 කියන්නේ මොකක්ද? (Wrap around!)

> 🟢 **26 letters — ඒකට වඩා ගියොත්, ආපසු A එකට wrap වෙනවා!**
>
> ```
>    Z  = 25   →  25 + 3 = 28  →  28 mod 26 = 2  =  C
>    Y  = 24   →  24 + 3 = 27  →  27 mod 26 = 1  =  B
>    X  = 23   →  23 + 3 = 26  →  26 mod 26 = 0  =  A
>    W  = 22   →  22 + 3 = 25  →  25 mod 26 = 25 =  Z
> ```
>
> 🟢 **ඉතින්:** 🟢 "**WXYZ**" encrypt කරන්නේ → 🔢 "**ZABC**"! ✅

> ### 🔴 **මතක තබාගන්න — Caesar cipher අරමුණු 3ක්:**
> 1. 🟢 **Substitution එකක්** — letter replace කරනවා
> 2. 🔢 **Formula:** `Cipher = (Plain + shift) mod 26`
> 3. 🔴 **Extremely weak!** — කිසිදු විශාල ලෙස **භාවිත කරන්නේ නැත!** ❌ (Real crypto එකේ keys **ලෝකයේත්** අපි break කරන්න බැහැ! 🔢)

# Part 3: 🔐 Symmetric-Key Encryption (සමමිතික යතුරු ඝනය)

> ### 🔴 **Symmetric encryption කියන්නේ මොකක්ද?**
> ### **එකම shared secret key එකක් encrypt කරයි AND decrypt කරයි — දෙන්නම අතට එය තිබෙන්න ඕන!**

```
   🔑 SYMMETRIC ENCRYPTION (එකම යතුර!)
   ══════════════════════════════════════════════════════

   ┌─────────┐                            ┌─────────┐
   │  Alice  │                            │   Bob   │
   │  👩‍💻    │                            │  👨‍💻   │
   └────┬────┘                            └────┬────┘
        │                                       │
        │  📝 "Hello Bob"                      │
        │                                       │
        ▼                                       │
   ┌─────────────────┐                         │
   │ 🔐 ENCRYPT      │                         │
   │   + 🔑 Key  A   │ ← Secret key A         │
   │   (same!)       │                         │
   └────────┬────────┘                         │
            │                                  │
            │  🔢 "xK9#mQ2$"                   │
            │  ──────────────▶ 🌐 Network     │
            │                    │             │
            │                    │             │
            │                    ▼             │
            │         ┌─────────────────┐       │
            │         │ 🔓 DECRYPT      │       │
            │         │   + 🔑 Key  A   │ ← 🔑 SAME KEY!      │
            │         │   (same!)       │       │
            │         └────────┬────────┘       │
            │                  │                │
            │                  ▼                │
            │         📝 "Hello Bob"            │
            │                  │                │
            └──────────────────┴────────────────┘
```

## 3.1 ✅ Symmetric ගේ ප්‍රතිලෝභ සහ අඩුකම්

| | |
|---|---|
| ✅ **ප්‍රතිලෝභ (Advantages)** | 🔴 **අඩුකම් (Disadvantages)** |
| 🟢 **ඉතාමත් FAST & efficient!** — large amounts of data සඳහා හොඳයි! 🚀 | 🔴 **Key distribution එක hard part එක!** — secret key එක **safely share** කරන්න ඕන! |
| 🟢 **Computation cheap** — ලොකු files වේගවත්! | 🔴 **Scalable නොවේ** — අය 10,000 ක් ඉන්නවා නම් key **~50 million** ක්! 😱 |
| | 🔴 **Key එකක් leak වුණොත්** — ඒකෙන් encrypt කළ **ඔක්කොම** decrypt කරන්න පුළුවන්! 💥 |

> ### 🔴 **ඉතාමත් වැදගත්:**
> ### 👉 **"Key distribution එක තමයි symmetric crypto එකේ ලොකුම problem එක!"**
>
> 🎓 **ප්‍රසිද්ධ උදාහරණ:**
> 🏢 ඔබේ **office** එකේ employees **5,000** ක් ඉන්නවා — ඔක්කොමටම **confidential files encrypt** කරන්න ඕන!
> ```
>    👥 5,000 people → 🔑 key pairs needed!
>
>    n(n-1)/2 = 5000 × 4999 / 2 = 12,497,500 keys!! 😱
>
>    ඒක අපිට MANAGE කරන්න **බැරියි!!** 💥
> ```
> ### 👉 **මේකට තමයි Public-Key (Asymmetric) crypto එක ආවේ!** 🔑🔓 (Part 4 බලන්න!)

> 🟢 **ඔබේ ජීවිතයේ symmetric encryption:**
> - 📱 **ඔබගේ phone** එකේ **folder lock** — screen lock එකම key එකයි!
> - 🔐 **Windows BitLocker** — ඔබේ disk එකට password එකක් set කරනවා → encrypt/decrypt **එකම key** එකට!
> - 📡 **Wi-Fi WPA2-PSK** — ඔබ router එකට password එකක් දෙනවා → **ඒකම** encrypt සහ decrypt! 🔑

## 3.2 🟢 Symmetric Algorithms (භාවිත කරන algorithms)

| Algorithm | 🔴 තත්තිකය | Key Size | 🟢 තත්තිකය |
|---|---|---|---|
| 🏆 **AES**<br>(Advanced Encryption Standard) | ✅ **Modern standard!** 🟢 **Fast** සහ 🟢 **Strong**! | **128 / 192 / 256-bit** | 🟢 **දැනටත් භාවිත කරනවා!** ✅ WhatsApp, HTTPS, Wi-Fi ඔක්කොම AES! |
| 🕰️ **DES**<br>(Data Encryption Standard) | 🔴 **දැන් INSECURE!** — 56-bit key 🔓 | 56-bit | 🔴 **නරකයි!** Brute force කරන්න ඒක **අවිධාන කාලයක්** පමණයි! ⏰ |
| 🕰️ **3DES**<br>(Triple DES) | 🟡 **Legacy** (පරණ ක්‍රමය) | 112-bit | 🟡 **තාත්තනිකව** භාවිත කරයි — නමුත් **slow** + **vulnerable**! ⚠️ |

> ### 🟢 **මතක තබාගන්න — Key Size එක්කම ලොකු බලපෑම!**
>
> | Key | Combinations | Brute force කරන්න ගත වන කාලය (අවශ්‍යතාව) |
> |---|---|---|
> | 🔓 **56-bit** (DES) | 7 × 10¹⁶ | 🟡 දින **කිහිපයක්** |
> | 🔒 **128-bit** (AES) | 3 × 10³⁸ | 🟢 **ලෝකයේ පරිච්ඡේදය තරම් වැඩි!** 🌍∞ |
> | 🔒 **256-bit** (AES) | 1 × 10⁷⁷ | 🟢 **ඇත්තටම IMPOSSIBLE!** 😱 |
>
> 🎓 **ඉතාමත් වැදගත්:** "**ඔබ ලෝකයේ පරිච්ඡේදයත්** ගත වන්නේ නැති key එකක් ඇති **නිසා** තමයි 128-bit **enough**!" 😄

> ### 🎓 **ඔබේ exam එකටම මේක ලියන්න:**
> **Symmetric ගේ ගැටලුව කුමක්ද?** → **Key distribution problem!** 🔑
> **Symmetric ගේ ප්‍රතිලෝභය කුමක්ද?** → **Speed & efficiency!** 🚀
> **Modern standard එක කුමක්ද?** → **AES!** 🏆

# Part 4: 🔑 Public-Key (Asymmetric) Encryption

> ### 🔴 **මේක "ලෝකයේ" අරමුණයි! — Symmetric එකේ key distribution problem එකට විසඳුම!**

> ### 🟢 **නිර්තරය:** **Key pair එකක්** — **public key** එක encrypt කරයි, **ඒකට match වන private key** එක පමණක් decrypt කරයි!

```
   🔑 ASYMMETRIC / PUBLIC-KEY ENCRYPTION
   ══════════════════════════════════════════════════════

   🌍 BOB ගේ KEY PAIR (කවදාද generate කරනවා)
   ┌──────────────────────────────────────────┐
   │  🔑 BOB'S PUBLIC KEY                    │
   │  "වියන විටම ලෝකයටම බෙදාස්රීය කරන්න පුළුවන්!" │  🌍 EVERYONE can have this
   │  → 🔐 **ENCRYPT** කරයි                   │  🟢 SAFE to share
   └──────────────────────────────────────────┘
   ┌──────────────────────────────────────────┐
   │  🔓 BOB'S PRIVATE KEY                   │
   │  "මේක බොරුට තියාගන්න! එය කවදාවත් share නොකරයි!"│  🔒 ONLY BOB!
   │  → 🔓 **DECRYPT** කරයි                  │  🔴 SECRET!
   └──────────────────────────────────────────┘

   🔑 PUBLIC + 🔓 PRIVATE = 🔗 MATCHING KEY PAIR!
```

## 4.1 🔐 Asymmetric Encryption — කොහොමද ක්‍රියා කරයි?

```
   ┌─────────┐                                            ┌─────────┐
   │  Alice  │                                            │   Bob   │
   │  👩‍💻    │                                            │  👨‍💻   │
   └────┬────┘                                            └────┬────┘
        │                                                      │
        │  1️⃣  "Bob, ඔයාගේ public key එක ගෙනා!"              │
        │  📤 Bob's PUBLIC KEY (🌍 ලෝකයේ everyone ටම!)         │
        │  ◀──────────────                                  │
        │                                                      │
        │  2️⃣  "දැන් මම මගේ message එක encrypt කරනවා      │
        │      Bob ගේ PUBLIC KEY එකකින්!"                    │
        │                                                      │
        │      📝 "Meet me at 5"                              │
        │         + 🔑 Bob's PUBLIC KEY                        │
        │         ──🔐 ENCRYPT──▶                              │
        │         🔢 "xK9#mQ2$"                                │
        │                                                      │
        │  3️⃣  ──────────▶ 🌐 Network ──────────▶            │
        │                                                      │
        │      🔢 "xK9#mQ2$"                                  │
        │                      "මට decrypt කරන්න             │
        │                       බැරියි! private key          │
        │                       එක නැත නිසා! 😱"         │
        │                          │                           │
        │                          ▼                           │
        │                 ┌─────────────────┐                  │
        │                 │ 🔓 DECRYPT      │                  │
        │                 │  + 🔓 Bob's     │ ◀── 🔒 ONLY      │
        │                 │    PRIVATE KEY  │     BOB has this!│
        │                 └────────┬────────┘                  │
        │                          ▼                           │
        │                      📝 "Meet me at 5"               │
        └──────────────────────────────────────────────────────┘
```

> ### 🔴 **මේක ගොඩක් වැදගත්!**
>
> | Symmetric | Asymmetric |
> |---|---|
> | 🔑 **එකම key** දෙන්නටම ඕන | 🔑 **Public key** ඔක්කොමටම **ලබා දන්න පුළුවන්!** 🌍 |
> | 🔒 ඒකට **secret තියන්න** ඕන — share කරන්න **අමාරුයි!** | 🟢 **ඒක **සඟවන්න** ඕන නැත — **ලෝකයටම** දාන්න පුළුවන්! ✅ |
> | ❌ **Key distribution problem!** | ✅ **ඒක solve!** 🎉 |
> | 🟢 **Fast** 🚀 | 🔴 **Slow!** 🐌 (100x ඩා වෙනස්!) |

> 🟢 **ඔබේ ජීවිතයේ asymmetric encryption:**
> - 🌐 **HTTPS** — ඔබ website එකකට යනකොට server එක **ඔබගේ browser එකට public key** දෙයි → ඔබ **ඒකෙන්** encrypt කරයි! 🔐
> - 📱 **WhatsApp E2E encryption** — ඔබගේ friend ගේ **public key** ඔබට download කරනවා, ඒකෙන් encrypt කරයි! 📲
> - 💌 **Email encryption (PGP)** — ඔබගේ friend ගේ public key ඔබට ලැබීලා ඒකෙන් encrypt කරයි! ✉️

## 4.2 🟢 Asymmetric Algorithms (3ක්!)

| Algorithm | 🔴 කරන දේ | 🟢 ප්‍රසිද්ධ උදාහරණය |
|---|---|---|
| 🔑 **RSA** | 🔴 **Large numbers ට factors කරන කිරීම අමාරුයි** — ඒ නිසා secure! | 🌐 **HTTPS certificates!** Facebook, Google, Bank websites ඔක්කොම RSA! |
| 🤝 **Diffie–Hellman** | 🟢 **Open channel** එකකින්ම **safely shared key agree** කරනවා! | 📡 **TLS handshake** (HTTPS ආරමණය කරනකොට) — දෙන්නම key එක **නොදනමින්** agree කරගන්නවා! 🔑 |
| 📈 **ECC** (Elliptic Curve Cryptography) | 🟢 **Smaller keys භාවිතයෙන් strong security!** | 📱 **Mobile devices** — battery **බැරියි** ඒකට smaller keys ඕන! 🔋 |

> ### 🟢 **මතක තබාගන්න — Asymmetric 3ක එක් එක් පරිපූර්ණය!**
>
> | Algorithm | එක වාක්‍යයෙන් | Key size comparison |
> |---|---|---|
> | 🔑 **RSA** | "**Large numbers factor** කරන්න අමාරුයි" | 🔑 **2048–4096 bit** keys! |
> | 🤝 **Diffie–Hellman** | "**Safe shared key** එකක් agree කරනවා" | 🔑 **2048+ bit** |
> | 📈 **ECC** | "**Smaller key** එකකින් same security" | 🟢 **256-bit ECC ≈ 3072-bit RSA!** (much smaller! ✅) |
>
> 🟣 **RSA vs ECC ප්‍රසිද්ධ උදාහරණ:**
> 🏦 **Bank එකක** — ඔබේ account එකට **RSA 4096** ඕන? නැත්නම් **ECC 256** ද? — 🟢 **ECC** ඕන **බර** අඩු කිරීමට + **mobil ලට** ගැලපෙන නිසා! 📱
> 🟢 **Bitcoin** භාවිත කරන්නේ **ECC** (secp256k1)! ₿

> ### 🟡 **Asymmetric ගේ අඩුකම ඉතාමත්ම වැදගත්!**
> 🔴 **Slower** — ඔහු **bulk data** සඳහා භාවිත කරන්නේ **නැත!**
> 🟢 **භාවිත කරන්නේ:** 🔑 **Key exchange** + ✍️ **Signatures** සඳහා පමණයි!
>
> | Operation | Symmetric (AES) | Asymmetric (RSA) | වෙනස |
> |---|---|---|---|
> | 1 GB file encrypt | 🟢 **~10 තත්පර** 🚀 | 🔴 **~දින කිහිපයක්!** 🐌 | **1000x+** වෙනස්! |

## 4.3 🔴 Symmetric vs Asymmetric — සම්පූර්ණ සංසිද්ධය

> 🔴 **ඔබේ exam එකේ guaranteed!** මේක පරීක්ෂණය කරන්න!

| | 🔐 **Symmetric** | 🔑 **Asymmetric** |
|---|---|---|
| **Keys** | 🔑 **එකම shared secret key** දෙන්නටම | 🔑🔓 **Public + Private key pair** |
| **Speed** | 🟢 **ඉතාමත් FAST!** 🚀 | 🔴 **Slow!** 🐌 |
| **Best for** | 📦 **Bulk data** (large files, databases) — "**encrypting bulk data**" | ✍️ **Key exchange & signatures** (small data) |
| **Key distribution** | 🔴 **ගැටලුවක්!** safely share කරන්න ඕන | 🟢 **Solved!** public key ට ලෝකයටම share කරන්න පුළුවන්! |
| **Algorithms** | 🏆 **AES**, DES, 3DES | 🔑 **RSA**, ECC, Diffie–Hellman |
| **Scalability** | 🔴 **අඩුයි** — අය N ක් නම් keys N(N-1)/2! | 🟢 **හොඳයි** — අය N ක් නම් keys 2N! |
| **Use case** | 💾 **File encryption, disk encryption (BitLocker), database** | 🌐 **HTTPS, Email (PGP), Digital signatures, certificates** |

> ### 🧮 **Scalability Math — ඔබට තේරෙන්න ඕන!**
>
> | අයගේ ගණන | Symmetric keys (N(N-1)/2) | Asymmetric keys (2N) |
> |---|---|---|
> | 👤 **2** | 2 × 1 / 2 = **1** | **4** |
> | 👥 **10** | 10 × 9 / 2 = **45** | **20** |
> | 👥 **100** | 100 × 99 / 2 = **4,950** | **200** |
> | 👥 **1,000** | 1000 × 999 / 2 = **499,500** 😱 | **2,000** ✅ |
> | 👥 **10,000** | 10000 × 9999 / 2 = **49,995,000** 😱😱 | **20,000** ✅ |
>
> 🎓 **ඉතින්:** **1000+ people ඉඳන්** asymmetric තමයි **වැඩිපුරාම ප්‍රයෝජනවත්!** ✅ (ඒකට **hybrid encryption** එක භාවිත කරනවා — පහලට බලන්න!)

## 4.4 🏆 Hybrid Encryption — දෙකේම හොඳම! (Real world එකේ මේකයි!)

> ### 🔴 **මේක Real world එකේ HTTPS ඇතුළේ ක්‍රියා කරන ක්‍රමයයි!**

> ### 🟢 **"දෙකේ හොඳම!"** — Slow public-key crypto **එක පාරක්** පමණක් use කරලා, **fast symmetric key** එක share කරනවා!

```
   🏆 HYBRID ENCRYPTION — 3 Steps!
   ════════════════════════════════════════════════════

   ① SESSION KEY GENERATE
   ───────────────────────
   🎲 ඔබට random one-time key එකක් generate කරනවා!
      (මේක ඔබේ ACTUAL data key එක!)

        ┌──────────────────────────────────────┐
        │  🔑 SESSION KEY: "k8#mP2$xQ"       │
        └──────────────────────────────────────┘
                    │
                    ▼
   ② SHARE IT SAFELY (Asymmetric — SLOW but ONCE!)
   ─────────────────────────────────────────────────
   Bob ගේ PUBLIC KEY එකකින් session key එක "seal" කරයි!

        🔑 Session Key  ──🔐 RSA ENCRYPT──▶  🔒 "9z#Kq2$mR7"
                                                    │
                            ──────────────────────┘
                              🌐 Network එකෙන් යනවා!
                                                    │
                                                    ▼
                            Bob: 🔓 PRIVATE KEY ──🔓 DECRYPT──▶ 🔑 "k8#mP2$xQ" ✅
                            (Bob පමණක් කරන්න පුළුවන්!)

                    │
                    ▼
   ③ ENCRYPT DATA (Symmetric — FAST!)
   ─────────────────────────────────────
   දෙන්නම 🔑 "k8#mP2$xQ" session key එක භාවිතයෙන් data encrypt/decrypt!

        📝 "Hello" + 🔑 k8#mP2$xQ ──🔐 AES──▶ 🔢 "xK9#mQ"  🚀 ඉතාමත් වේගවත්!
```

> ### 🎓 **ඇයි මේක මේතරකටම වැදගත්?**
>
> | Problem | Solution |
> |---|---|
> | 🔴 Asymmetric **slow** | ✅ **එක පාරකට** පමණක් use කරයි (small data විතරයි!) |
> | 🔴 Symmetric ට key distribute කරන්න බැහැ | ✅ **Public key** එකෙන් share කරනවා! |
>
> ### 🔴 **"Asymmetric solves the key exchange; symmetric does the heavy lifting!"**
> ### **"Asymmetric key exchange එකට; symmetric තමයි ලොකු කොටස කරන්නේ!"** 🎯

> 🟢 **ඔබට මතක් කරන්න පුළුවන්ද මේක ඔබ දන්නවද? — "Key Envelope" pattern** කියන එක! 🔐✉️
> 🟢 **ප්‍රසිද්ධ උදාහරණ:** 🎁 **Christmas gift box** එකක් කියලා කිතනත්කරන්න!
> - 🎁 **Box** = Ciphertext
> - 📜 **Card** = Digital signature
> - 🔒 **Lock** = Bob ගේ public key
> - 🔑 **Key ඇතුළේ** = Session key
> - 🎀 **Ribbon** = Bob ගේ certificate!

> 🟢 **Real example:** 🌐 **HTTPS/TLS** connection එකක්!
> ```
>    🖥️ Browser          🌐 Network           🖥️ Server
>         │                   │                    │
>         │─ Request + Client Public Key ───────────▶│
>         │◀────── Server Certificate + Public Key ─│
>         │                   │                    │
>         │ 🤝 Shared secret (session key)          │
>         │    established! (hybrid!)                │
>         │◀═══════════ Encrypted data ═════════════▶│
>         │              (AES — FAST! 🚀)           │
> ```
> 🔴 **ඒ නිසා ඔබ ඔබට certificate ලැබුණා කියලා දන්නවා!** 🎉

# Part 5: #️⃣ Hash Functions (හැෂ් ක්‍රියා)

> ### 🔴 **මේක CONFIDENTIALITY ආරක්ෂා කරන්නේ නැත! — INTEGRITY පමණයි!**
> ### **මතක තබාගන්න!** 👇

> ### 🟢 **නිර්තරය:** **Hash එකක් කිසිදු input එකක් fixed-size "fingerprint" එකකට map කරයි — one-way සහ practically unique!**

```
   #️⃣ HASH FUNCTION
   ═══════════════════════════════════════════════

   📝 Input (variable size)         🔢 Output (FIXED size!)
   ┌──────────────────────┐         ┌────────────────────┐
   │                      │  ───▶   │                    │
   │   "Hello"            │  HASH   │  "2cf24dba5fb0"    │  64 chars
   │                      │  SHA-256│                    │  (256 bits)
   │   "Transfer $100"    │  ───▶   │  "a3f1c94b7e2d"    │  Always
   │                      │         │                    │  256 bits!
   │   "Transfer $900"    │  ───▶   │  "e07b429d15a8"    │  Always
   │                      │         │                    │  256 bits!
   └──────────────────────┘         └────────────────────┘

   🔴 ONE-WAY! ──▶ ආපසු යන්න **බැහැ!!** 🚫
   ✅ SAME input දීම SAME hash එකක් (deterministic)
   ✅ DIFFERENT input → COMPLETELY different hash (avalanche!)
```

## 5.1 🔴 Avalanche Effect — ඉතාමත් වැදගත්!

> ### 🟢 **"A one-character change gives a completely different digest"**
> ### **"අකුරක් විතරක් වෙනස් කළොත් — hash එක සම්පූර්ණයෙන්ම වෙනස් වේ!"**

```
   📝 "Transfer $100"  ──SHA-256──▶  🔢 a3f1c94b7e2d8f6a1b3c...
                                    │
                                    │  හැටි ඇතුම අකුරක් (1 → 9) විතරයි!
                                    ▼
   📝 "Transfer $900"  ──SHA-256──▶  🔢 e07b429d15a7c3b9e2f4d...
                                    │
                                    └──▶ 😱 **සම්පූර්ණයෙන්ම වෙනස්!**
                                         කිසිදු similarity නැත!
```

> 🟣 **ඇයි මේක important?**
> 🎓 **මතක තබාගන්න:** ඔබ **"Transfer $100"** කියලා කවුරු හරි hack කරලා **"Transfer $900"** කළොත් — 🔴 **hash එක මුළුමනින්ම mismatch** වේ → **tampering DETECT!** ✅
> 🔑 **ඒත් ඔබ** original message එකක් **ලබාගන්න බැහැ** (one-way!) — ඒ නිසා **hash එකක් පමණක් CONFIDENTIALITY ආරක්ෂා කරන්නේ නැත!** 😱

> 🔴 **ඉතාමත් වැදගත් — Exam trap!**
> | | Hash කරනවාද? | ඒකෙන් ආරක්ෂාද? |
> |---|---|---|
> | 📝 **Password** | ✅ **ඔව්** — hash කරනවා | 🔒 **ඔව්** — ඒත් 🔴 **original password එක one-way!** attacker ට **brute force** කරන්න පුළුවන්! |
> | 💾 **File** | ✅ **ඔව්** — checksum! | ✅ **ඔව්** — tampering detect! |
> | 📝 **Secret message** | ❌ **නැත!** | 🔴 **අමාරුයි** — hash එකෙන් message එක **ආපසු ගත නොහැක!** |

## 5.2 🟢 Good Hash Function එකක ගුණ 5ක්

> 🔴 **ඔබේ exam එකේ guaranteed — 5ක් මතක තියාගන්න!**

```
   🏆 GOOD HASH — 5 PROPERTIES
   ══════════════════════════════════

   ① ONE-WAY ◀───────┐
   │                  │
   ▼                  │
   🔒 Original ──────▶ #️⃣ Hash  ──X──▶ ❌ Original ලබාගත නොහැක!
      data              │                  (Mathematically!)
   │                   │
   │                   ▼
   ② FIXED SIZE ────────────  "Hello"  → 256 bits
   │                   │     "Hi"     → 256 bits  (එකම length!)
   ▼                   │     1 GB file → 256 bits!!
   📏 ALWAYS SAME LENGTH!

   ③ DETERMINISTIC ────────  hash("Hello") = ALWAYS
   │                              "2cf24dba..."
   ▼                              (එක පාරකට ඔබට same result!)
   🔄 SAME INPUT → SAME OUTPUT!

   ④ AVALANCHE ───────────── 🔄 "Hello"  → 2cf24dba...
   │                           "Hellp"  → 8b9a4f2c...
   ▼                           (1 char change = COMPLETELY different!)
   💥 TINY CHANGE → HUGE DIFFERENCE!

   ⑤ COLLISION-RESISTANT ───  hash(A) ≠ hash(B)
   │                           (වෙනස් inputs එකකට
   ▼                            SAME hash එකක්
   🚫 නැගිටෙයි! කවඔරුත්
   🤝 TWO DIFFERENT INPUTS
      CANNOT MATCH!
```

| # | 🟢 Property | 🔴 අර්ථය | 🟢 ප්‍රසිද්ධ උදාහරණය |
|---|---|---|---|
| **1** | 🔒 **One-way** | ❌ **Reverse කරන්න බැහැ!** | 📝 "Hello" → "2cf24dba..." — ඒකෙන් **"Hello"** එක ආපසු **ගත නොහැක!** 🚫 |
| **2** | 📏 **Fixed size** | ✅ **එකම length** output එකක් හැමදාම! | 📄 "Hi" → 256 bits | 💾 1 GB file → **එකම** 256 bits! |
| **3** | 🔄 **Deterministic** | ✅ **එකම input → එකම hash** | 📝 "Hello" → **හැම වෙලාවම** "2cf24dba..."! |
| **4** | 💥 **Avalanche** | ✅ **කුඩා වෙනස → ලොකු වෙනස** | 📝 "Hello" vs "Hellp" → **කිසිම similarity නැත!** 😱 |
| **5** | 🚫 **Collision-resistant** | ✅ **වෙනස් inputs එකකට match කරන්නේ නැත!** | 🟡 **නමුත්** 256-bit space එකේ "practically unique" පමණයි! 🟣 |

> 🟣 **Collision ගැන important note (exam එකට ලියන්න!):**
> 🔬 **Mathematically** විට collision **නිරන්තරය සුදුගත කරයි!** — 256-bit hash = 2²⁵⁶ possibilities. 🟢 ඒත් ඒක **ප්‍රායෝගිකව impossible!** (universe එකේ atoms වලටත් වඩා ලොකු!) 🌌
> 🔴 **ඒත්** computational limitations නිසා attacks කිහිපයක් තියෙනවා — 👉 **Birthday attack** එක **~2¹²⁸ tries** වලට collision **ගත හැකියි!** (ඒක තාත්තකාලීනයි!) 🎓
> 🟢 **ඒ නිසා** today **SHA-256** භාවිත කරනවා! (2005 එකේ SHA-1 broken! 💥)

## 5.3 🟢 Common Hash Algorithms

| Algorithm | 📏 Size | 🔴 තත්තිකය | 🟢 භාවිතය |
|---|---|---|---|
| 🔴 **MD5** | 128-bit | 🔴 **BROKEN!** — collisions ගොඩනැති! | ❌ **භාවිත කරන්න එපා!** 🚫 |
| 🔴 **SHA-1** | 160-bit | 🔴 **BROKEN!** (2017 දී SHAttered attack!) | ❌ **භාවිත කරන්න එපා!** 🚫 |
| 🏆 **SHA-256** | 256-bit | 🟢 **දැනටත් SECURE!** ✅ | 🟢 **දැනට standard!** WhatsApp, Git, Bitcoin භාවිත කරයි! |
| 🟢 **SHA-384 / SHA-512** | 384/512-bit | 🟢 **ඉතාමත් SECURE!** (slower, bigger) | 🟢 High-security applications සඳහා! |

> 🟢 **ඔබේ ජීවිතයේ SHA-256:**
> - 📁 **Git** — ඔබ code commit කරනවා → ඒක SHA-256 hash එකක් ලෙස! 💻
> - ₿ **Bitcoin** — transactions SHA-256 මගින් ආරක්ෂා! 🔗
> - 🔐 **Passwords** — websites **password hash** කරලා store කරයි (salt එක්කම!) 🧂
> - 💾 **File download** — ඔබ ISO file එකක් download කරනකොට **official SHA-256 checksum** එකක් ලබාගන්නවා, ඔබ **ඒකෙන් compare** කරනවා! ✅

---

# Part 6: ✍️ Digital Signatures (ඩිජිටල් අත්සන්)

> ### 🔴 **ඔබට **Integrity + Authentication + Non-repudiation** තුනම ලබා දෙන එකම ක්‍රමය — Digital Signature!** ✅✅✅

> ### 🟢 **නිර්තරය:** **ඔබගේ private key එකකින් sign කරයි — ඕනෑකෙකුත් ඔබගේ public key එකකින් verify කරන්න පුළුවන්!**

## 6.1 🔴 Digital Signature කොහොමද ක්‍රියා කරයි?

```
   ✍️ SIGNING PROCESS (ඔබ අත්සන ගන්නවා)
   ═══════════════════════════════════════════════════

   ┌─────────┐                                    ┌─────────┐
   │  Alice  │                                    │   Bob   │
   │  👩‍💻    │                                    │  👨‍💻   │
   └────┬────┘                                    └────┬────┘
        │                                              │
        │  📝 Message: "Transfer Rs.5000 to Ali"        │
        │                                              │
        ▼                                              │
   ┌──────────────────┐                                │
   │ ① MESSAGE HASH   │  → තොරතුරුව fixed-size     │
   │   (make a digest)│     digest එකකට!               │
   └────────┬─────────┘                                │
            │ #️⃣ "8b9a4f2c...d1e5" (256 bits)         │
            ▼                                          │
   ┌──────────────────┐                                │
   │ ② SIGN           │  → digest එක "encrypt" කරයි  │
   │   (encrypt digest)│    (private key මගින්!) 🔓   │
   │   + 🔓 PRIVATE KEY│                                │
   └────────┬─────────┘                                │
            │                                          │
            ▼                                          │
        ✍️ Signature = "k2#mQ9$xR"                    │
            │                                          │
            │  ┌───────────────────────────────────┐  │
            ├─▶│ 📝 Message + ✍️ Signature        │  │
            │  │    + 🔑 Alice's PUBLIC KEY     │  │  🌐 Network
            │  └───────────────────────────────────┘  │
            │                                              │
            │                   ┌───────────▶            │
            │                   │                         │
            │                   ▼                         │
            │         ┌──────────────────┐                 │
            │         │ 🔓 VERIFY       │                 │
            │         │ (decrypt sig with │                 │
            │         │  Alice's PUBLIC  │ ◀── 🌍 Public    │
            │         │  KEY!) 🔑        │     key ලෝකයේ!  │
            │         └────────┬─────────┘                 │
            │                  │                          │
            │                  │ Re-hash the message:      │
            │                  │ #️⃣ "8b9a4f2c...d1e5"     │
            │                  ▼                          │
            │         ┌──────────────────┐                 │
            │         │ ⚖️ COMPARE       │                 │
            │         │ Original  hash   │                 │
            │         │ Decrypted hash   │                 │
            │         └────────┬─────────┘                 │
            │                  │                          │
            │         MATCH? ────┴───▶ ✅ YES!             │
            │        Authentic! Unaltered!                │
            │        Undeniable! 🎉                      │
            └──────────────────────────────────────────────┘
```

> ### 🎓 **ඉතාමත් වැදගත් — ඇයි hash එකේ ඔක්කොම sign කරන්නේ නැත?**
>
> | දේ | Hash කරන්නේ | ඒක **ඇයි** |
> |---|---|---|
> | 🔴 **Message** | ❌ නැත | 🐌 **Slow** — 1 GB file sign කරන්න **ගත වේ!** |
> | 🟢 **Hash (digest)** | ✅ **ඔව්!** | 🚀 **Fixed size** (256 bits!) — කුඩයි! |
>
> 🟢 **ඒ නිසා:** "**1 GB file** එකක **256-bit hash** එකක් sign කරනවා = **milliseconds**! ⚡" (vs. signing 1 GB කරන්න තත්පර ගණනක්!)

## 6.2 ✅ Verification — ඔබ ඔයාටම දන්න ඕන!

> ### 🟢 Slides එකේ කියන ක්‍රමය:**
> **"Receiver decrypts the signature with your public key and re-hashes the message. If the two digests match, it is authentic, unaltered, and undeniable — integrity + authentication + non-repudiation."**

```
   👨‍💻 BOB VERIFYING ALICE'S SIGNATURE
   ════════════════════════════════════════════════════════

   ① 🔓 Alice's PUBLIC KEY එකකින් SIGNATURE එක DECRYPT කරයි!
      🔐 Signature: "k2#mQ9$xR"  🔓 Public Key  →  #️⃣ "8b9a4f2c...d1e5"

   ② 🔄 MESSAGE එක RE-HASH කරයි!
      📝 "Transfer Rs.5000"  →  #️⃣ "8b9a4f2c...d1e5"

   ③ ⚖️ COMPARE!
      Original hash:  "8b9a4f2c...d1e5"
      Decrypted hash: "8b9a4f2c...d1e5"
                              │
                              ▼
                    ✅ MATCH → ACCEPT!
                    ❌ NO MATCH → REJECT!
```

| Result | 🔴 අර්ථය | 🎯 ඔබට ලැබෙන ආරක්ෂාව |
|---|---|---|
| ✅ **Digests MATCH** | 📝 **Message එක නිරන්තරයෙන්ම ඔබගේයි!** Alice ගේ private key එකකින් sign කරපු එක! | ✅ **Authentic** + ✅ **Unaltered** + ✅ **Undeniable!** |
| ❌ **Digests DON'T match** | 🔴 **Hacker කෙනෙකු message එක CHANGE කරලා!** හෝ **වෙන කෙනෙක්ගේ key** එකකින් sign කළා! | 🛑 **REJECT! Attack detected!** 🚨 |

> ### 🟢 **ඇයි public key එකෙන් verify කරන්න පුළුවන්?**
> 🔓 **Public key** = encrypt සඳහා — 🔐 **Private key** = decrypt සඳහා!
> **Sign** = **private key** එකකින් encrypt කිරීම (digest එකට!)
> **Verify** = **public key** එකකින් decrypt කිරීම! 🔑➡️🔓 **සමමිතිකයි!** ✅

## 6.3 🟢 Digital Signature vs Encryption — වෙනස පැහැදිලිද?

> 🔴 **ඔබේ exam එකේ මේකෙන් students confuse වෙනවා — ප්‍රසිද්ධයි!**

| | 🔐 **Encryption** | ✍️ **Digital Signature** |
|---|---|---|
| **Purpose** | 🤫 **Confidentiality** (රහස්‍යභාවය) | ✅ **Integrity + Auth + Non-repudiation** |
| **Key කවදාද?** | 🔓 **Public key** → encrypt<br>🔐 **Private key** → decrypt | 🔐 **Private key** → sign<br>🔓 **Public key** → verify |
| **Data ට මොකද වෙනවා?** | 🔢 **සම්පූර්ණ message එකම** garbled! | ✍️ **Digest එකක්** (256 bits) sign කරයි — message එක **කියවන්න පුළුවන්!** 📝 |
| **Message කියවන්න පුළුවන්ද?** | 🔴 **නැත!** (ඒ නිසා ඒක encrypt කළේ!) | 🟢 **ඔව්!** — signature එක message එකට **ආරක්ෂාව** දෙනවා පමණයි! |
| **Result** | 🔢 Ciphertext | 📝 Message + ✍️ Signature |

> ### 🎓 **ප්‍රසිද්ධ උදාහරණ — ඔබේ ජීවිතයේ:**
>
> | අවශ්‍යතාවය | භාවිතා කරන එක | ඇයි? |
> |---|---|---|
> | 🤫 **කවුරුත් ඔබේ email එක කියවන්න එපා!** | 🔐 **Encryption** | රහස්‍යභාවය! |
> | ✅ **ඔබට දන්න ඕන message එක authentic ද?** | ✍️ **Digital Signature** | Integrity! |
> | 🚫 **"මම මේක නොකළේ!"** කියන්න **බැරියි!** | ✍️ **Digital Signature** | Non-repudiation! |

> ### 🟢 **Certificate එකක් (signed by CA) = real world signature එකකට example:**
> - 🏦 **Bank** එකේ **digital certificate** එකක් තියෙනවා — 🔒 **CA** එක sign කරලා!
> - 🌐 **ඒක verify කරලා** ඔබ දන්නවා **ඒක ඇත්තටම ඒ bank එකගේ** කියලා! ✅
> - 🔴 **Certificate එක invalid නම් / expired නම්** — 🔴 **VERIFY FAILED!** 🛑

> ### 🟣 **ඔබ ඇත්තටම digital signature එකක් භාවිත කරලා තියෙන දේ:**
> - 💌 **Email (S/MIME)** — ඔබගේ email එක signed!
> - 📄 **PDF e-signature** — ඔබ documents digitally sign කරයි! (Adobe Sign, DocuSign)
> - 💻 **Git commits** — code ඔබගේ **GPG key** එකකින් signed! 🔑
> - ₿ **Bitcoin transactions** — inputs **ECDSA** signature එකකින් signed! 🔗
> - 🪪 **Sri Lanka NIC / e-passport** — ජාතික අනන්‍යතාව digital signature එකකින් verify කරයි! 🏛️

# Part 7: 🤝 Certificates & PKI (සහතික සහ යතුරු මඟ පිහිටුම් පද්ධතිය)

> ### 🔴 **ඔබට ප්‍රශ්නයක්:**
> ### **"එක්තර ඔබට කවුරු හරිද කියලා දන්නවා — ඔබ ඒක TRUST කරනවද?"** 🤔
> ### **පිළිතුර: නැහැ! — ඒකට CA එකක් ඕන!**

## 7.1 🔴 Public Key එකට ඇයි තමක් විශ්වාස කරන්නේ නැත?

> ### 😰 **ප්‍රශ්නය (Problem):**
> 🌍 **Internet එකේ** ඔබ ඔබේ **Bank එකට** login වෙනවා. Bank එකට **public key** එකක් යවනවා. ඒක **ඇත්තටම Bank එකගේද?**
>
> ```
>    😈 MITM ATTACK (Man-in-the-Middle)!
>
>    👤 You          😈 Hacker              🏦 "Fake Bank"
>         │                │                       │
>         │─ login ───────▶│                       │
>         │                │─ "I'm the bank!" ───▶│
>         │◀─ Fake cert ───│◀─ Real cert ─────────│
>         │                │                       │
>         │─ PASSWORD ────▶│ 😱                     │
>         │       😱 ඔබේ password එක! ඔහුගේ අතට!  │
> ```
> 🔴 **ඔබට ඒක දැනගන්න බැරියි!** 😱

> ### ✅ **විසඳුම: Certificate Authority (CA) — තෙහස් නම තිබෙන තුන්දෙක්!**
> 🟢 **A trusted authority vouches for it.** — ඔහු "මේ public key එක ඇත්තටම Bank එකගේ" කියලා **ලියා දෙයි!**

## 7.2 🟢 PKI — කොහොමද ක්‍රියා කරයි?

```
   🤝 PKI (Public Key Infrastructure)
   ══════════════════════════════════════════════════════════

                    ┌──────────────────────┐
                    │  🏛️ CERTIFICATE      │
                    │     AUTHORITY (CA)   │
                    │  "තෙහස් නම තිබෙන"   │
                    │                      │
                    │  1️⃣ issues          │
                    │  2️⃣ signs           │
                    │  3️⃣ ඒක ඔක්කොමටම  │
                    │     දිනවා!          │
                    └──────┬───────────────┘
                           │
              ┌────────────┴────────────┐
              │                         │
              ▼                         ▼
   ┌────────────────────┐   ┌────────────────────┐
   │ 📜 DIGITAL         │   │ 👤 USER / BROWSER  │
   │    CERTIFICATE     │   │                    │
   │                    │   │ "CA එකට මම     │
   │ • Identity 👤      │   │  trust කරනවා,   │
   │ • Public key 🔑    │   │  ඒ නිසා මේ    │
   │ • Signed by CA ✍️  │   │  key එකටත්    │
   │                    │   │  trust!" ✅       │
   │ 🔒 TRUSTED!        │   │                    │
   └────────────────────┘   └────────────────────┘
```

| Step | 🔴 මොකද වෙන්නේ? | 🟢 ප්‍රසිද්ධ උදාහරණය |
|---|---|---|
| **1** | 🔑 **Bob** key pair එකක් **generate** කරයි | 🏦 Bank එක ඔවුන්ගේ **RSA key pair** එක හදයි! |
| **2** | 📝 **Bob** ඔහුගේ **identity** + **public key** CA එකට **යවයි** | 🏦 Bank එක "අපි Bank එක, මේක අපේ public key" කියලා කියයි! |
| **3** | 🏛️ **CA** verify කරලා, **certificate** එකක් **issue** කරයි! | 🏛️ CA එක Bank එකගේ documents **check** කරලා verify කරයි! |
| **4** | ✍️ **CA** ඒ certificate එක **ඔහුගේ private key** එකකින් **sign** කරයි! | ✍️ CA එකේ seal/stamp එක! 🏛️ |
| **5** | 📜 **Bob** ඒ certificate එක **website** එකේ **host** කරයි! | 🌐 Bank website එකේ **HTTPS** වෙනවා! |
| **6** | 🌍 **ලෝකයේ ඕනෑකුත් browser** එකකට ඒ certificate එක **trust** කරන්න පුළුවන්! | ✅ ඔබ ඔබේ browser එකේ 🔒 padlock එක **නොපෙන්න**! |

> ### 🔴 **ඔබේ exam එකට key sentence එක:**
> ### 👉 **"Certificates bind an identity to a public key — this trust framework is called PKI."**
> ### **"ඔබේ අනන්‍යතාව ඔබේ public key එකට bind කරයි — මේ trust framework එක PKI ලෙස හැඳින්වේ!"** 📜🔑

> 🟢 **ඔබේ ජීවිතයේත් — browser එකේ padlock!**
> - 🌐 ඔබ **https://www.bank.lk** (https ✅) යනවා
> - 🔒 Address bar එකේ **padlock** එක **දකිනවා!**
> - 🖱️ Padlock එක click කළොත් → **"Certificate is valid"** කියලා පෙනේ — **CA එක sign කරලා!**
> - 🔴 **HTTP** (https නැතුව) නම් → **padlock නැත / ⚠️ Warning!** — **ඔබේ data අනතුරුකම් පිටුවට!** 🚨
>
> 🟢 **ඔබට කියන්න පුළුවන්:** "මේ website එක **certificate එකක්** තියෙනවා කියලා කියන්නේ — **CA එකක්** ඒක **sign** කරලා තියෙනවා කියලා! ඒ නිසා ඒක **trustworthy** කියලා browser එකට කියන්න පුළුවන්!" ✅

## 7.3 🟡 Real World වල CAs (Sri Lanka + Global)

| 🟢 උදාහරණය | කුමක්ද |
|---|---|
| 🏛️ **Let's Encrypt** | 🌍 **Free** SSL certificates (millions ගණනක් issue කරලා!) — Wikipedia, blogs ඔක්කොම use කරනවා! |
| 💳 **DigiCert / GlobalSign / Comodo** | 🌍 **Commercial CAs** — Banks, Amazon වගේ ලොකු sites වලට! |
| 🏦 **ඔබේ Bank එක** | 🇱🇰 ඔබේ bank site එකේ certificate එක — **verify කරන්න** පුළුවන්! |
| 🏛️ **Sri Lanka CERT** | 🇱🇰 ජාතික computer emergency response team! |

---

# Part 8: ⚔️ Attacks on Cryptography & Kerckhoffs's Principle

> 🔴 **ඔබේ exam එකටම මේක ඉතාමත්මත් වැදගත්!**

## 8.1 💪 Brute Force Attack (බල්ලු ආක්‍රමණය)

```
   💪 BRUTE FORCE
   ════════════════════════════════════════════════

   🎯 Target: "xK9#mQ2$" (encrypted)
   🔑 Key space: 2^128 (AES-128)

   🔄 TRY EVERY POSSIBLE KEY:
      Key 1:     "aaaa" → ❌ nope
      Key 2:     "aaab" → ❌ nope
      Key 3:     "aaac" → ❌ nope
      ...
      ...
      Key 2^128: "🌟"     → ✅ MATCH!!!

   ⏱️ TIME: 😱 ලෝකය පුරාම ඒක try කරන්න ලෝක පරිච්ඡේදයත්
             ගත වෙන්නේ නැත!
```

> ### 🟢 **"Defeated by long keys!"** — Key **දිග** තමයි ඔබේ ප්‍රතිරාශය! 🔑

| Key Size | 🔢 Combinations (2ⁿ) | ⏱️ Brute force time (අවශ්‍යතාව) |
|---|---|---|
| 🔓 **56-bit** (DES) | 7 × 10¹⁶ | 🟡 දින **කිහිපයක්** — ඒත් **කරන්න පුළුවන්!** ❌ |
| 🔒 **64-bit** | 1.8 × 10¹⁹ | 🔴 අවුරුදු **ගණනක්** — තවත් අමාරුයි |
| 🔒 **128-bit** (AES) | 3.4 × 10³⁸ | 🟢 **ලෝකය පුරාම ඒක කරන්න බැරියි!** 🌍∞ |
| 🔒 **256-bit** (AES) | 1.2 × 10⁷⁷ | 🟢 **ඇත්තටම IMPOSSIBLE!** 😱 |

> ### 🔴 **"Key length matters: more bits mean exponentially more combinations!"**
> ### **"Key එකේ bits වැඩි කළොත් combinations EXPONENTIALLY (අපේක්ෂනවර්තීය ලෙස) වැඩි වේ!"** 📈
>
> 🎓 **කෙටි කියවීමක්:**
> | Bits වැඩි කිරීම | Attempts වැඩි වීම |
> |---|---|
> | 56 → 57 | **2×** |
> | 56 → 64 | **256×** |
> | 56 → 128 | **2⁷² ≈ 4.7 × 10²¹** 😱 |
> | 56 → 256 | **2²⁰⁰** 🤯 |

## 8.2 📖 Known-Plaintext Attack

```
   📖 KNOWN PLAINTEXT ATTACK
   ══════════════════════════════════════

   😈 Attacker ට **දන්නා** plain-cipher pairs තියෙනවා!

   📝 Known pairs (ඔබේ මතකයෙන්!):
   ┌──────────────────┬──────────────────┐
   │ PLAINTEXT        │ CIPHERTEXT       │
   ├──────────────────┼──────────────────┤
   │ "Attack at dawn" │ "xK9#mQ2$"       │  ← ඔබ කලින් කිව්වා!
   │ "Trust no one"   │ "pL4*vB8@"       │  ← ඔබ කලින් කිව්වා!
   │ "Hello world"    │ "a3f1c9#4b"      │  ← ඔබ කලින් කිව්වා!
   └──────────────────┴──────────────────┘
                    │
                    ▼
   🔑 ඒ patterns analyze කරලා **key එක recover** කරනවා!
   😱 Weak algorithms වලට මේක **ඉතාමත් පහසුයි!**

   💡 Caesar cipher එකට!
      "HELLO" → "KHOOR" දැනගත්තම ඔබ **shift=3** කියලා
      දන්නවා ඉක්මනටම! 😱
```

> 🟢 **ඔබේ ජීවිතයේත් ප්‍රසිද්ධ උදාහරණ:**
> 🌍 **Wikipedia** — text එකේ large sections ඔබ කලින්ම දන්නවා! ඒක **known plaintext**! ඒ නිසා old ciphers **quickly** break වෙනවා! 📖
> 🟢 **Modern crypto (AES, RSA)** වලට මේක **අමාරුයි** — ඒවා **designed** කරලා තියෙනවා මේට **resistant!** ✅

## 8.3 🏛️ Kerckhoffs's Principle (ඉතාමත්මත් වැදගත්!)

> ### 🔴 **"Security must rest on the key and its secrecy, not a secret algorithm."**
> ### **"ආරක්ෂාව **key** එකට සහ ඒකේ **රහස්‍යභාවයට** රඳා ගත යුතුයි — **secret algorithm** එකකට නෙමයි!"** 🔑

```
   🏛️ KERCKHOFFS'S PRINCIPLE
   ═════════════════════════════════════════════════════

   ❌ WRONG (පරණ ක්‍රමය):
   ┌──────────────────────────────────┐
   │  🔒 "අපේ algorithm SECRET!"       │
   │                                  │
   │  🤔 "ඔබ අපේ algorithm ටීටරියේ  │
   │      නැතනේ අපිට කොහොමද        │
   │      decrypt කරන්නේ? 😱"          │
   │                                  │
   │  😈 ATTACK: ඔබ ඒක try කරනවා!   │
   │     Algorithm ම ඔබට expose!      │
   │                                  │
   │  ❌ SECURITY එක **බිඳුණා!** 💔   │
   └──────────────────────────────────┘

   ✅ RIGHT (නිවැරදි ක්‍රමය):
   ┌──────────────────────────────────┐
   │  🌍 "Algorithm **ලෝකයේ පුරාම**   │
   │      public — ඔබට කියන්න ඕන!" │
   │                                  │
   │  🔒 "ඒත් **key** එක SECRET!"      │
   │                                  │
   │  ✅ ATTACK: Algorithm එක දන්නවා! │
   │     ඒත් key එක **නැත්නම්**     │
   │     decrypt කරන්න **බැහැ!** 🚫  │
   │                                  │
   │  🛡️ SECURITY INTACT! ✅           │
   └──────────────────────────────────┘
```

> 🎓 **ඔබේ exam එකටම මේ quote එක ලියන්න!**
> ### 🔴 **"Security must rest on the key and its secrecy, not a secret algorithm."**
> ✅ **ඔබේ exam answer:** "අපි AES algorithm එක **public** — ඒක ඔක්කොම දන්නවා. නමුත් **key** එක **secret** — ඒක **අප විතරයි!**"

> 🟢 **ප්‍රසිද්ධ උදාහරණ — ඔබගේ ඇත්තටම ජීවිතයේ!**
>
> | | Algorithm | Key | ඔබට ගැටලුවක් තියෙනවද? |
> |---|---|---|---|
> | 🚪 **ඔබේ ගෙදර lock** | Lock එක **design එක** ඔබට දන්නවා (Yale lock එක) — 🌍 **ලෝකයේ පුරාම!** | 🔑 **Key එක** — **ඒක තමයි** ඔබ ආරක්ෂා වෙන්නේ! 😄 |
>
> 🎓 **ඔබේ ආරක්ෂිත ගෙදරේ දොර** — ඔබට key එක තියෙනවා, ඒත් **key එක නැත්නම්** ඒත් lock එක open වෙන්නේ නැත! 🔑🚪 ඒක තමයි **Kerckhoffs** කියන්නේ! ✅

## 8.4 🔴 "Never DIY Crypto!" — ඉතාමත්මත් වැදගත්

> ### 🔴 **"Never DIY crypto: use well-tested, standard algorithms."**
> ### **"කවදාවත් crypto ඔබේම හදන්න එපා — well-tested, standard algorithms භාවිත කරන්න!"** 🛑

> 🎓 **ඇයි?**
>
> | Reason | විස්තරය |
> |---|---|
> | 🧮 **Math ඉතාම complex** | 😱 ඔබට **math error** එකක් ඇතිවුණොත් — **backdoor!** ඔබටත් කියන්න බැහැ! |
> | 🔄 **Security updates ඕන** | AES, RSA — cryptographers **ලෝකය පුරාම** attacks නොනැති කරනවා! **ඔබට ඒක කරන්න බැහැ!** 🔬 |
> | ✅ **Well-tested** | 🟢 ඒවා **years of research** එකෙන් ගත්තා! ඔබට **ඒකටත් කාලය නැත!** |
>
> 🟢 **ප්‍රසිද්ධ උදාහරණ:**
> 😈 **"අපේ SuperSecret123 encryption!"** කියලා ඔබ **ඔබේම** හදනවා — ඒක **ඔබටම** hack වෙනවා, ඒ නිසා ඔබට **අනිත් අයටත්** ආරක්ෂාව ලැබෙන්නේ නැත! 🤡

> 🟢 **ඔබ භාවිත කරන්න ඕන:**
> - 🔐 **OpenSSL** (libraries — TLS, HTTPS)
> - 🐍 **Python: cryptography** library
> - 🔒 **Let's Encrypt** (free certificates)
> - 🏛️ **NIST-approved algorithms**

# 🔑 ප්‍රධාන අවබෝධ (Key Takeaways)

| # | අවබෝධය |
|---|---|
| **1** | 🔐 **Encryption protects confidentiality** — 🔒 **symmetric is FAST** (AES — bulk data), 🔑 **asymmetric SHARES keys** (RSA, ECC — key exchange) |
| **2** | #️⃣ **Hashing protects integrity** — one-way "fingerprints" (SHA-256) අනවස්ථතව tamper කිරීම detect කරයි! |
| **3** | ✍️ **Signatures provide authentication and non-repudiation** — private key එකෙන් sign, public key එකෙන් verify! |
| **4** | 🤝 **PKI builds trust in public keys** — 🏛️ **CA** issues & signs certificates, binding identity → public key! |
| **5** | 🏆 **Hybrid encryption** = 🐌 Asymmetric එක පාරක් (key exchange) + 🚀 Symmetric (heavy lifting)! |
| **6** | 🏛️ **Kerckhoffs's principle** — security එක **key** එක මත, **secret algorithm** එක මත නොවේ! 🔑 |
| **7** | 🛑 **Never DIY crypto** — well-tested standard algorithms භාවිත කරන්න! |

---

# 📝 ස්වයං පරීක්ෂණ ප්‍රශ්න (Self-Check)

| # | ප්‍රශ්නය |
|---|---|
| **Q1** | 🔐 **Encryption, Decryption, Key, Cipher** — එක් එක් එකට අර්ථය හා උදාහරණයක් ලියන්න |
| **Q2** | 🔐 Cryptography එකෙන් **4ක් goals** ලබාදෙයි? ඒවායේ **කුමන technique** එක ද? |
| **Q3** | 🔤 **Substitution** සහ **Transposition** අතර **වෙනස මොකක්ද?** ඒවා **break** වෙන ක්‍රම 2ක් ලියන්න |
| **Q4** | 🔢 Caesar cipher එකක **formula** එක ලියන්න. **"HELLO"** (shift 3) encrypt කරන්න! පියවරෙන් පියවර පෙන්වන්න |
| **Q5** | 🔐 **Symmetric encryption** කියන්නේ මොකක්ද? ඒකේ **ප්‍රතිලෝභය** සහ **අඩුකම** ලියන්න |
| **Q6** | 🏆 **AES, DES, 3DES** අතර වෙනස මොකක්ද? දැනටත් **භාවිත කරන්න ඕන** එක කුමක්ද? ඇයි? |
| **Q7** | 🔑 **Public-key encryption** එකේ ක්‍රියාවලිය පියවර 5කින් ලියන්න. ඒක **symmetric එකේ key distribution problem එකට** විසඳුමක්ද? |
| **Q8** | 🔑 **RSA, Diffie–Hellman, ECC** එක් එක් එකට **එක වාක්‍යයකින්** අර්ථ කරන්න |
| **Q9** | ⚖️ **Symmetric vs Asymmetric** — table එකකින් **වෙනස 5ක්** ලියන්න. ඒවායේ **best use** මොනවාද? |
| **Q10** | 🏆 **Hybrid encryption** එකේ 3 steps ලියන්න. ඒක **ඇයි** best approach එක? |
| **Q11** | #️⃣ **Hash function** කියන්නේ මොකක්ද? ඒක **encryption** එකකට **සමානද?** ඇයි/නිසා නොවේද? |
| **Q12** | 💥 **Avalanche effect** කියන්නේ මොකක්ද? "$100" → "$900" hash example එකකින් explain කරන්න |
| **Q13** | 🏆 **Good hash** එකක ගුණ **5ක්** ලියන්න. **Fixed size** ගුණ ඇයි වැදගත්? |
| **Q14** | ✍️ **Digital signature** එක **කොහොමද** හදනවා (3 steps)? **Verify** කරන්නේ කොහොමද? |
| **Q15** | 🔐 **Encryption** සහ ✍️ **Digital signature** අතර **වෙනස 3ක්** ලියන්න (key usage, data, purpose) |
| **Q16** | 🤝 **PKI** කියන්නේ මොකක්ද? **Certificate** එකක තියෙන දේ **3ක්** ලියන්න |
| **Q17** | 😈 **MITM attack** එකක් CA නැතිව කරන්නේ **කොහොමද?** PKI ඒකට **කොහොමද** විසඳුමක්? |
| **Q18** | 💪 **Brute force attack** එකක් **ඇයි** **key length** එකට dependent? **128-bit** සහ **256-bit** සංසිද්ධය ලියන්න |
| **Q19** | 🏛️ **Kerckhoffs's principle** එක **එක වාක්‍යයෙන්** ලියන්න. ඒකට **ප්‍රසිද්ධ උදාහරණයක්** දෙන්න |
| **Q20** | 🛑 **"Never DIY crypto"** — ඔබගේ ජීවිතයේ **crypto DIY** කරන්න try කරලා fail වුණුපු උදාහරණයක් හෝ **library 3ක්** ලියන්න |

---

# ✅ පිළිතුරු (Self-Check Answers)

## A1. පදනම් නිර්වචන 4ක්

| Term | අර්ථය | ප්‍රසිද්ධ උදාහරණය |
|---|---|---|
| 🔐 **Encryption** | Readable **plaintext** → unreadable **ciphertext** බවට හරවනවා | 📝 "**my password**" → 🔢 "**8f#k2mz9**" |
| 🔓 **Decryption** | Ciphertext → **key** එකකින් ආපසු plaintext | 🔢 "**8f#k2mz9**" + 🔑 key → 📝 "**my password**" |
| 🔑 **Key** | Transformation එක **control** කරන secret information | 🔑 **Key නැත්නම්** ciphertext එක **කියවන්න බැරියි!** |
| 🔧 **Cipher** | Transformation එක **කරන algorithm** | 🧩 **AES** = algorithm එක (ස්ථාවරයි) |

> 🎓 **මතක තබාගන්න:** 🔧 **Cipher = Algorithm** | 🔑 **Key = Secret value**

## A2. Cryptography දෙන 4 Goals

| Goal | Technique | ප්‍රසිද්ධ උදාහරණය |
|---|---|---|
| 🔒 **Confidentiality** | 🔐 **Encryption** | 📱 WhatsApp E2E encryption |
| ✅ **Integrity** | #️⃣ **Hashing** | 💾 File checksum — tampering detect! |
| 🔑 **Authentication** | ✍️ **Digital signatures** | 💌 Signed email — "ඇත්තටම ඒ bank එකගේද?" |
| ✍️ **Non-repudiation** | ✍️ **Digital signatures** | 🏦 "**මම approve කළේ නැත!**" deny කරන්න **බැරියි!** |

## A3. Substitution vs Transposition + Breaking

| Type | කරන දේ | උදාහරණය |
|---|---|---|
| 🔤 **Substitution** | **Letter එකක් replace** කරයි | "HELLO" → "KHOOR" (Caesar) |
| 🔀 **Transposition** | **Letters අනුපසු අනුව** rearrange | "HELLO" → "LHELO" |

> 💥 **ඒවා break වෙන ක්‍රම 2ක්:**
> 1. 📊 **Frequency analysis** — ඉංග්‍රීසි අකුරු වල **E** ඉතා වැඩියි (~12.7%)! Ciphertext එකේ **E** → **X** කියලා දන්නවා!
> 2. 💪 **Brute force** — Caesar cipher ට **shift = 0 to 25** try කරනවා! ඒක **seconds කිහිපයකින්** break! 😱

> 🔴 **Secret method = weakness!** — පරණ ciphers **algorithm එකම** secret තිබුණා. Attacker ට **trial-and-error** කරන්න පුළුවන්! (Kerckhoffs's principle!)

## A4. Caesar Cipher — HELLO (Shift 3)

### 🔴 Formula
> ### **Cipher = (Plaintext + shift) mod 26**
> ### **Decrypt: Plaintext = (Cipher − shift) mod 26**

### 🧮 Step-by-step (Shift = 3)

| Step | Letter | Position | + 3 | Result | mod 26 |
|---|---|---|---|---|---|
| 1 | **H** | 7 | 7+3 = 10 | **K** | 10 ✅ |
| 2 | **E** | 4 | 4+3 = 7 | **H** | 7 ✅ |
| 3 | **L** | 11 | 11+3 = 14 | **O** | 14 ✅ |
| 4 | **L** | 11 | 11+3 = 14 | **O** | 14 ✅ |
| 5 | **O** | 14 | 14+3 = 17 | **R** | 17 ✅ |

```
   PLAIN    →    CIPHER
    H              K
    E              H
    L              O
    L              O
    O              R
   ─────────  ⟹  ──────
   "HELLO"       "KHOOR"  ✅
```

> 🎓 **Answer:** **"Cipher = (Plaintext + 3) mod 26 → HELLO becomes KHOOR"**
> 🔓 **Decrypt:** K(10)−3=7=H, H(7)−3=4=E, O(14)−3=11=L, O(14)−3=11=L, R(17)−3=14=O ✅

## A5. Symmetric Encryption — අර්ථය, ප්‍රතිලෝභ, අඩුකම්

> ### 🔴 **අර්ථය:** **එකම shared secret key එකක් encrypt සහ decrypt දෙකම කරයි — දෙන්නම අතට එය තිබෙන්න ඕන!**

| ✅ ප්‍රතිලෝභය | 🔴 අඩුකම් |
|---|---|
| 🟢 **ඉතාමත් FAST & efficient** 🚀 | 🔴 **Key distribution problem!** 🔑 |
| 🟢 **Large data** සඳහා හොඳයි (bulk data) | 🔴 **Scalable නොවේ** — 1,000 people = **499,500 keys!** 😱 |
| 🟢 **Computation cheap** | 🔴 **Key leak** → encrypt කළ ඔක්කොම decrypt! 💥 |

> 🟢 **ඉතාමත් වැදගත් — ඔබේ University:**
> 👥 **5,000 employees** ඉඳන් keys = 5,000 × 4,999 / 2 = **12,497,500!** 😱 **අපිට manage කරන්න බැහැ!** 👉 **Asymmetric encryption එකට යන්න ඕන!**

## A6. AES vs DES vs 3DES

| Algorithm | Key Size | තත්තිකය | භාවිත කරනවද? |
|---|---|---|---|
| 🕰️ **DES** | 56-bit | 🔴 **INSECURE!** ඉතාම කුඩයි, brute force කරන්න පුළුවන්! | ❌ **නැත** 🚫 |
| 🕰️ **3DES** | 112-bit | 🟡 **LEGACY** — තවමත් මෘදු, weak! | 🟡 දැනට අඩුයි |
| 🏆 **AES** | 128 / 192 / **256-bit** | 🟢 **Modern standard!** Fast + Strong! | ✅ **ඔව්!** WhatsApp, HTTPS, Wi-Fi ඔක්කොම! |

> ### 🎓 **ඇයි AES?**
> 1. 🟢 **128-bit minimum** = 2¹²⁸ combinations = **ලෝකයේ පරිච්ඡේදයත්** ඒක කරන්න බැහැ!
> 2. 🟢 **256-bit** = **ඇත්තටම IMPOSSIBLE!**
> 3. 🟢 **Hardware accelerated** (Intel AES-NI) — **ඇත්තටම වේගවත්!**
> 4. 🟢 **No known practical attacks!** ✅

## A7. Public-Key Encryption — පියවර 5

> ### 🟢 **එකම key pair එකක් — public key encrypt, matching private key decrypt!**

| Step | ක්‍රියාව |
|---|---|
| **1** | 🔑 **Bob** key pair generate කරයි (public + private)! |
| **2** | 🌍 **Bob** ඔහුගේ **public key** එක **ලෝකයටම** දෙයි — **ඒක safe!** ✅ |
| **3** | 📝 **Alice** ඔහුගේ message එක **Bob's public key** එකකින් encrypt කරයි! 🔐 |
| **4** | 🔢 Ciphertext network එක හරහා යනවා! 🌐 |
| **5** | 🔓 **Bob** පමණක් **ඔහුගේ private key** එකකින් decrypt කරයි! |

> ### ✅ **ඔව්, මේක symmetric එකේ key distribution problem එකට විසඳුමයි!**
>
> | | Symmetric | Asymmetric |
> |---|---|---|
> | **Key sharing** | 🔴 **Secret තියන්න ඕන** — අමාරුයි! | 🟢 **Public key ගත්තම** ලෝකයටම දෙන්න පුළුවන්! 🌍 |
> | **Problem** | 🔴 Key එක leak වුණොත් 💥 | 🟢 Private key එක **ඔබ ළඟම** තියෙනවා! 🔒 |
> | **Cost** | 🔴 **Slow** 🐌 | 🔴 **Slow** 🐌 (ඒක එකම අඩුකම!) |
>
> 🟢 **ඒත් එකම අඩුකම = SLOW** — ඒ නිසා **Hybrid encryption!** (A10 බලන්න!)

## A8. Asymmetric Algorithms 3ක්

| Algorithm | එක වාක්‍යයෙන් |
|---|---|
| 🔑 **RSA** | **Large numbers ට factors කරන්න අමාරුයි** — ඒ නිසා secure! (HTTPS certificates වලට භාවිත කරයි!) |
| 🤝 **Diffie–Hellman** | **Open (unsecure) channel එකකින්ම** safely **shared key agree** කරනවා! (TLS handshake වලට!) |
| 📈 **ECC** | **Smaller keys** භාවිතයෙන් **strong security** — mobile devices වලට පරිපූර්ණයි! (Bitcoin!) |

> 🟢 **සංසිද්ධය:** 🟢 **ECC 256-bit ≈ RSA 3072-bit** (ඒත් ECC key එක **ගොඩක් කුඩයි!** ඒනිසා mobile phones වලට/IoT devices වලට perfect!) 📱🔋

## A9. Symmetric vs Asymmetric — වෙනස 5ක්

| | 🔐 **Symmetric** | 🔑 **Asymmetric** |
|---|---|---|
| **1. Keys** | 🔑 **එකම shared secret** දෙන්නටම | 🔑🔓 **Public + Private pair** |
| **2. Speed** | 🟢 **ඉතාමත් FAST** 🚀 | 🔴 **Slower** 🐌 |
| **3. Key distribution** | 🔴 **ගැටලුවක්!** safely share කරන්න ඕන | 🟢 **Solved!** public key ලෝකයටම share කරන්න පුළුවන් |
| **4. Best for** | 📦 **Encrypting bulk data** (large files) | ✍️ **Key exchange & signatures** (small data) |
| **5. Algorithms** | 🏆 **AES**, DES, 3DES | 🔑 **RSA**, ECC, Diffie–Hellman |

## A10. Hybrid Encryption — 3 Steps සහ ඇයි

| Step | ක්‍රියාව | භාවිත කරන ක්‍රමය |
|---|---|---|
| **①** | 🎲 **Random one-time session key** generate කරනවා! | 🎲 Random generator |
| **②** | 🔐 **Bob's public key** එකකින් session key එක **"seal"** කරයි → **ඒකක්** send කරයි! | 🔑 **Asymmetric (RSA)** — 🐌 නමුත් **එක පාරකට** පමණක්! |
| **③** | 🔐 **Data** දෙන්නම **session key** එකකින් encrypt/decrypt! | 🔒 **Symmetric (AES)** — 🚀 ලොකු දත්ත සඳහා! |

> ### 🎓 **ඇයි මේක best approach එක?**
> | Problem | Solution |
> |---|---|
> | 🔴 Asymmetric **slow** බිමට ලොකු data | ✅ **එක පාරකට** පමණක් use කරයි (tiny session key විතරයි!) |
> | 🔴 Symmetric ට key distribute කරන්න බැහැ | ✅ **Public key** එකෙන් safely share කරයි! |
>
> 🎓 **Summary:** *"Asymmetric solves the key exchange; symmetric does the heavy lifting!"* 🎯
> 🌐 **Real example:** **HTTPS/TLS** connection එකක්! Browser + server hybrid encryption එකක් කරයි!

## A11. Hash Function — Encryption එකකට සමානද?

> ### 🟢 **අර්ථය:** **ඕනෑකුත් input එකක් fixed-size "fingerprint" එකකට map කරයා — one-way සහ practically unique!**

### 🔴 **නැත, hash එකක් encryption එකකට සමාන නැත!**

| | 🔐 **Encryption** | #️⃣ **Hashing** |
|---|---|---|
| **Reversible?** | 🟢 **ඔව්!** key එකකින් decrypt කරන්න පුළුවන් | 🔴 **නැත!** One-way — **ආපසු කරන්න බැහැ!** |
| **Purpose** | 🤫 **Confidentiality** (secret) | ✅ **Integrity** (tampering detect) |
| **Output** | Data **කියවන්න බැරි** garbled! | #️⃣ **කියවන්න පුළුවන්** digest! |
| **Key ඕනද?** | ✅ **ඔව්** | ❌ **නැත** (no key needed!) |
| **Original data?** | 🔴 **නැත** (decrypt කරන්න ඕන!) | 🔴 **නැත!** — hash එකෙන් **original message එක** ආපසු ගත නොහැක! |

> 🎓 **ඉතාමත් වැදගත්:**
> 🔴 **Hash එකකින් ඔබගේ secret message එකක් ආරක්ෂා කරන්න බැහැ!** මොකද hash එක **කියවන්න පුළුවන්** + **original එකට ආපසු යන්න බැහැ!** 😱
> 🟢 **ඒකට?** 🔐 **Encryption** භාවිත කරන්න! Hash එක **integrity** සඳහා **පමණයි!**

## A12. Avalanche Effect

> ### 🟢 **අර්ථය:** **එකකුරක වෙනසක් — hash එකේ COMPLETELY වෙනස් අගයක්!**

```
   📝 "Transfer $100"  ──SHA-256──▶  🔢 a3f1c94b7e2d8f6a1b3c...
                                    │
       හැටි ඇතුම අකුරක් (1 → 9) විතරයි!
                                    ▼
   📝 "Transfer $900"  ──SHA-256──▶  🔢 e07b429d15a7c3b9e2f4d...
```

> 🎓 **ඇයි මේක important?**
> 😈 Attacker කෙනෙකු **"Transfer $100"** එකක් **"$900"** කළොත් — 🔴 **hash එක මුළුමනින්ම mismatch** → **TAMPERING DETECTED!** ✅
> 🎓 **ඔබේ ජීවිතයේත්:** 📄 **PDF file එක download කරනකොට** ඒක **1 letter** වෙනස් කළොත් hash එක **සම්පූර්ණයෙන්ම** වෙනස්! ඒ නිසා **malware inject කළොත්** detect කරන්න පුළුවන්! 🦠

## A13. Good Hash එකක ගුණ 5ක්

| # | Property | අර්ථය | උදාහරණය |
|---|---|---|---|
| **1** | 🔒 **One-way** | Reverse කරන්න **බැහැ** | "Hello" → "2cf24dba..." → ❌ "Hello" ආපසු ගත නොහැක! |
| **2** | 📏 **Fixed size** | **එකම length** output හැමදාම | "Hi" → 256 bits \| 1 GB file → 256 bits! |
| **3** | 🔄 **Deterministic** | **එකම input → එකම hash** | "Hello" → **හැම වෙලාවම** "2cf24dba..." |
| **4** | 💥 **Avalanche** | **කුඩා change → ලොකු change** | "Hello" vs "Hellp" → **කිසිම similarity නැත!** |
| **5** | 🚫 **Collision-resistant** | **වෙනස් inputs match කරන්නේ නැත** | hash(A) ≠ hash(B) — practically |

> 🎓 **Fixed size ඇයි වැදගත්?**
> 🟢 ඒක **storage + performance** ට ගොඩක් වැදගත්!
> - 💾 **1 GB file** එකකට hash ගත්තම **256 bits** විතරයි (32 bytes) — **කුඩයි!**
> - 📁 **ලකුණු ගොඩක් files** — ඒකක් එකට **එකම size** → **පහසුවෙන් store + compare!** ⚡
> - ✍️ **Digital signature** එකේ — digest එක sign කරනවා! (ඒක small නිසා **fast**!) 🚀

## A14. Digital Signature — 3 Steps + Verify

### ✍️ SIGNING (3 steps):

| Step | ක්‍රියාව |
|---|---|
| **1** | 📝 **Message hash** කරයි — **digest** එකක් හදයි! (SHA-256) |
| **2** | 🔐 **Digest** එක **"encrypt"** කරයි — **ඔබේ private key** එකකින්! (signature එක) |
| **3** | 📤 **Message + signature + public key** send කරයි! |

### ✅ VERIFYING (Receiver):

| Step | ක්‍රියාව |
|---|---|
| **1** | 🔓 **Signature** එක **sender's public key** එකකින් decrypt කරයි! |
| **2** | 🔄 **Message** එක **re-hash** කරයි! |
| **3** | ⚖️ **Digests MATCH?** ✅ ඔව් = **authentic, unaltered, undeniable!** ❌ නැත = **REJECT!** |

> 🎓 **Result:** ✅ **Integrity + Authentication + Non-repudiation** — තුනම **එකපාරකට!** 🎉
> 🎓 **ඇයි hash එකේ sign කරන්නේ?** 🟢 මොකද hash එක **fixed size (256 bits)** — **ඉතාම කුඩයි!** 1 GB message එකකට **256 bits** sign කරනවා = **milliseconds!** ⚡ (vs. full file encrypt කරන්න තත්පර ගණනක්!)

## A15. Encryption vs Digital Signature — වෙනස 3ක්

| | 🔐 **Encryption** | ✍️ **Digital Signature** |
|---|---|---|
| **1. Key usage** | 🔓 **Public** → encrypt<br>🔐 **Private** → decrypt | 🔐 **Private** → **sign**<br>🔓 **Public** → **verify** |
| **2. Data** | 🔢 **සම්පූර්ණ message** එකම garbled! (කියවන්න බැරි!) | ✍️ **Digest** (256 bits) sign! **Message එක කියවන්න පුළුවන්!** 📝 |
| **3. Purpose** | 🤫 **Confidentiality** (රහස්‍යභාවය) | ✅ **Integrity + Authentication + Non-repudiation** |

> 🎓 **ප්‍රසිද්ධ උදාහරණ:** 📧 **ඔබට confidential email** එකක් යවන්න ඕන නම් → 🔐 **Encryption**. ඔබට **ඒ email එක authentic ද, ඔබම යවපු ද** කියලා **ඔප්පු කරගන්න** ඕන නම් → ✍️ **Digital Signature**! (Real world එකේ **දෙකම** එකපාරට පමණයි!)

## A16. PKI සහ Certificate එකක දේ 3ක්

> ### 🟢 **PKI** = **Public Key Infrastructure** — public keys වලට **තෙහස්** ගැනීමේ framework එක! 🤝

| 📜 Certificate එකක **තියෙන දේ 3ක්** |
|---|
| 👤 **1. Identity** (අනන්‍යතාව) — "මේක **Bank of Colombo** එකගේ කියලා ගෙනා" |
| 🔑 **2. Public key** — Bank එකගේ **public key** එක! |
| ✍️ **3. CA's signature** — 🏛️ **Certificate Authority** එකකින් **signed**! |

> 🎓 **PKI එකේ ක්‍රියාවලිය:**
> 1. 🔑 **Entity** key pair generate කරයි (e.g., bank)
> 2. 📝 **Identity + public key** → **CA** එකට යවයි
> 3. 🏛️ **CA** verify කරලා **certificate issue** කරයි
> 4. ✍️ **CA** ඒක **private key** එකකින් **sign** කරයි!
> 5. 🌍 **ඕනෑකුත්** ඒ certificate එකට **trust** කරන්න පුළුවන්!

## A17. MITM Attack + PKI විසඳුම

### 😈 CA නැතිව MITM attack:

```
   👤 You            😈 Hacker            🏦 "Fake Bank"
      │                  │                      │
      │─ login ─────────▶│                      │
      │                  │─ "I'm the real     ──▶│
      │◀── FAKE cert ────│◀── Real cert ───────│
      │                  │                      │
      │─ PASSWORD ──────▶│ 😱                  │
      │  😱 ඔබේ password එක! ඔහුගේ අතට!  │
```

### ✅ PKI ඒක **prevent** කරන්නේ කොහොමද?

| Step | Explanation |
|---|---|
| **1** | 🏛️ **CA** එක **real bank** එකේ **identity verify** කරලා certificate එකක් issue කරයි! |
| **2** | ✍️ ඒ certificate එක **CA ගේ private key** එකෙන් **signed!** |
| **3** | 🖥️ ඔබගේ **browser CA එකට trust** කරයි (pre-installed CA store!) |
| **4** | 🔍 Browser එක **fake certificate** එක **verify** කරයි → **FAIL!** ❌ |
| **5** | 🔴 **"Certificate not trusted!"** warning එක! 🚨 ඔබට කියනවා — **MITM detected!** |

> 🎓 **ඒ නිසා ඔබේ browser එකේ 🔒 padlock එක ඉතාමත්ම වැදගත්!** — ඒක **PKI වල** certificate එකක් validate කරලා! 🛡️

## A18. Brute Force + Key Length

> ### 💪 **Brute force** = **සියලුම possible keys try කරනවා!** ඒක **defeated by long keys!**

| Key Size | Combinations | ⏱️ අවශ්‍යතාව |
|---|---|---|
| 🔓 **56-bit** (DES) | 7 × 10¹⁶ | 🟡 දින **කිහිපයක්** — **බිඳ දැමිය හැක!** ❌ |
| 🔒 **128-bit** (AES) | 3.4 × 10³⁸ | 🟢 **ලෝකය පුරාම ඒක කරන්න බැරියි!** 🌍 |
| 🔒 **256-bit** (AES) | 1.2 × 10⁷⁷ | 🟢 **ඇත්තටම IMPOSSIBLE!** 😱 |

> ### 📈 **"More bits mean EXPONENTIALLY more combinations!"**
>
> | පරිවෘත්තිය | Attempts වැඩි වීම |
> |---|---|
> | 56 → 64 | **256×** |
> | 56 → 128 | **2⁷² ≈ 4.7 × 10²¹** 😱 |
> | 56 → 256 | **2²⁰⁰** 🤯 |
>
> 🎓 **ප්‍රසිද්ධ උදාහරණ:** 🔑 **ඔබේ key එක short නම්** (උදා `"1234"`) → 😱 **තත්පර කිහිපයකින්** බිඳේ! 🔑 **ඔබේ key එක 16+ random characters** නම් → 🟢 **ඒක break කරන්න ලෝකයට බැහැ!**

## A19. Kerckhoffs's Principle

> ### 🔴 **"Security must rest on the key and its secrecy, not a secret algorithm."**
> ### **"ආරක්ෂාව **යතුරුව** සහ ඒහි **රහස්‍යභාවය** මත රඳාගත විය යුතුයි — **රහස්‍ය algorithm** එකක් මත නොවේ!"** 🔑

> 🎓 **ප්‍රසිද්ධ උදාහරණ:**
>
> | | Algorithm | Key | ඔබට ගැටලුවක්? |
> |---|---|---|---|
> | 🚪 **ඔබේ ගෙදර lock** | Lock එකගේ design (Yale) ඔබට **දන්නවා** — 🌍 **ලෝකයේ පුරාම** ඒකයි! | 🔑 **Key එක** — **ඒකතමයි** ඔබේ security! 😄 |
>
> 🎓 **වඩාත් හොඳකම:**
> | | Algorithm | Key | ඔබට ගැටලුවක්? |
> |---|---|---|---|
> | 🏠 **ඔබේ ගෙදර** | "මේක **ගෙදරක්** බව කවුරුත් දන්නේ නැත" — **සියල්ලම** දන්නවා! 🌍 | 🔑 **ඔබේ key** — ඔබ **ළඟම** තියෙනවා! ඒක **අපුරුදු ගණනක්** අපි දන්නවා, ඒත් **කවුරුත් කලකට කලකට මතක තියාගන්න බැරි නැත!** ✅ |
>
> 😈 **Hacker ට:** ඔහුට **ඔබේ key** එක **නැත්නම්** — **ඔබේ ගෙදරට ඇතුළු විය නොහැක!** 🛑 **ඒත්** key එක **නැතුව** ඒ **වගාවක්** එක්ක **ඉඳගෙන** ඉන්න පුළුවන් — ඒ නිසා **ඔබ key එක පරිසිදු කරන්න!** 🧹

## A20. Never DIY Crypto

> ### 🔴 **ඔබේ crypto DIY කරලා fail වුණුපු උදාහරණ 3ක්:**

| # | ❌ DIY Attempt | 😱 මොකද වුණේ | ✅ හරියටම කරන ආකාරය |
|---|---|---|---|
| **1** | 🔤 **"මම ගෙදර එකම cipher එකක් හදන්නම්!"** (Custom substitution) | 😱 **ඒක frequency analysis** එකකට seconds කිහිපයකින් break! ඊට අමතරව **brute force** එකක් key space කුඩා නම් instant! | 🏆 **AES** භාවිත කරන්න! |
| **2** | 💾 **"මම ඔගේ file එක ZIP password එකකින් තබනවා, ඒක ලොකු ලෙස encode කරලා දැම්මා, ඒකට කවුරුත් බලන්න බැහැ!"** | 😱 **ZIP encode ≠ encryption!** ඔබට password එකක් දුන්නම **4,096ක keys try** කරලා **minutes** වලින් crack! 💥 | 🔐 **AES-256** (VeraCrypt, BitLocker, 7-Zip AES) භාවිත කරන්න! |
| **3** | 🌐 **"මම ඔගේ ආචාර කථාව HTTP එකෙන් යවනවා!"** | 😱 **HTTP එක plaintext!** ඔබේ ආචාර **network එකේ ඕනෑකුත් කෙනෙකුට** කියවන්න පුළුවන්! ඒ නිසා **ඔබේ ආචාර** ගත වේ! 🦊 | 🔒 **HTTPS (TLS)** — symmetric + **hybrid encryption!** |

> 🟢 **Library 3ක් භාවිත කරන්න:**
> - 🐍 **Python: `cryptography` library** — AES, RSA, secure!
> - 🔐 **OpenSSL** — TLS/SSL, general crypto
> - 🪟 **BitLocker** (Windows) / **FileVault** (macOS) — disk encryption

> ### 🛑 **එකම මතක තබාගන්න rule එක:**
> ### 👉 **"කවදාවත් security **අපි ඔබ නොගත්** tools වලින් නොවේ — well-tested, standard algorithms!**"**

---

# 📅 ඊළඟ සතිය — Week 4: Access Control Mechanisms

> 📅 **Next week** අපි **"කවුරු ද? ඒකට කුමක් කරන්න පුළුවන් ද?"** ඉගෙනගමු!
> - 👤 **Access control models** — BLP, RBAC, MAC, DAC
> - 🔑 **Authentication factors** — ඔබ කවුරුද? තුනක් ඇති (something you have, know, are)
> - 🗝️ **Passwords** — ශක්තිමත් passwords සහ policies
> - 🔐 **Access control matrices** සහ **ACLs**
> - 🏢 **Identity management** — organizations තුළ

> 🎓 **ඔබ ඉගෙනගත්තා:** 🔐 **Cryptography = දත්තම ආරක්ෂා කරනවා!**
> 🎓 **ඊළඟට ඉගෙනගන්නේ:** 🚪 **Access control = ඒක අයට කරන්න ඕන ද, නැත්නම් නොකරන ද?** — ඔබේ **Bank එකේ ඒකට models** තියෙනවා!

---

# 📊 Course Progress

| Week | Topic (PDF filename අනුව) | තත්තිය |
|---|---|---|
| 01 | Introduction to Information Security | ✅ සම්පූර්ණයි! |
| 02 | Physical Security | ✅ සම්පූර්ණයි! |
| **03** | **Cryptography Concepts** | ✅ **සම්පූර්ණයි!** |
| 04 | Access Control Mechanisms | 🔜 |
| 05 | Firewalls, IPS, IDS Technologies and Characteristics | 🔜 |
| 06 | Malicious Software & Mitigation | 🔜 |
| 07 | Network Attacks & Mitigation | 🔜 |
| 08.1 | Network Security Solutions | 🔜 |
| 08.2 | Network Security Solutions | 🔜 |
| 09 | Virtual Private Networks | 🔜 |
| 10 | Endpoint Protection Solutions | 🔜 |
| 11 | Endpoint Vulnerability Assessment | 🔜 |

> ⚠️ **සැපරීම:** Week 1 slides එකේ තිබුණු lecture outline එක **10-week plan** එකක් (Risk Management, Legal & Ethical) පෙන්වයි — ඒක **course outline එක** නිසා මේ notes එකේ **කළ යුතුයි**. නමුත් **actual lecture PDFs 12ක්** තිබෙන අතර, ඒවා **ඉහත table එකට** අනුව යනවා! (VPN — Week 9, Endpoint Protection — Week 10, Endpoint Vulnerability — Week 11) ✅

