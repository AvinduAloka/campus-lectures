# Week 01 — Introduction to Information Security (තොරතුරු ආරක්ෂක හැඳින්වීම)

> **කොර්ස:** ITE3143 — Information Security
> **මූලික දත්ත:** Week 1 - Introduction to Information Security.pdf
> **මතන:** Dr. Sunimal Rathnayake
> 🎯 මේක **මුළු Course එකටම පදනම** — මේ සතියේ ඉගෙනගන්න දක්වන සෑම මූලික පරිපූර්ණයක්ම ඊළඟ කොර්ස එකේ නැවත භාවිත වේ!

---

## 🎨 මේ Slides කොටස කියවන විදිය

| වර්ණය | අර්ථය |
|---|---|
| 🔴 **RED** | **ඉතාමත් වැදගත්** කරුණු — ඔබ ගන්න ඕන |
| 🔵 **BLUE** | Highlight කරන්න ඕන, නමුත් ඒකකට වඩා අඩු වැදගත්තාවක් |
| 🟢 **GREEN** | **පරිපූර්ණ නිර්වචන** (terminology) |
| 🟣 **PURPLE** | Topic එකට අදාළ නැති, නමුත් **අවශ්‍ය** |

---

## 📅 මේ සතියේ Roadmap

```
1. ❓ ඇයි information security වැදගත්ද?
2. 📖 "Information security" කියන්නේ මොකක්ද?
3. 🔺 CIA TRIAD — Confidentiality, Integrity, Availability
4. 🔤 පදනම් නිර්වචන — assets, threats, vulnerabilities, risk
5. ⚔️ Passive vs Active attacks
6. 🗺️ මේ කොර්ස එක කොතැනටද යනවා?
```

---

# Part 1: ඇයි Information Security වැදගත්ද?

> 😱 **ඇයිද?** ඒක කියන්නේ පරිපූර්ණයකටම — ඔබට **real incidents** 3ක් පමණක් මතක තිබුණොත් ප්‍රමාණවත්.

| # | හේතුව | විස්තරය | 🟢 පහසු උදාහරණය |
|---|---|---|---|
| **1** | 💰 **Financial Loss** (මූල්‍ය අලුත්ම) | Recovery, **fines** (දඬුවම්), ඔබගේ **අලුත් business එක අහිමියීම** නිසා සමාගීන්ට අබියර අනේ | 🏦 Bank එකකට hackers ලකුලු **Rs. 500 million** ගෙවන්න ඉණිමයක් වුණොත් — ඒක **ඒ ගොඩ පවා නැත** 😰 |
| **2** | 📉 **Reputational Damage** (නාමයට කීරිතින්) | Breach එක **public** වුණාම customers සහ partners **විශ්වාසය අහිමි කරයි** | ☁️ **ඔබේ email එක ක්‍රවකරණය වුණොත්** customers ඔබට passwords දෙන්නේ නැත — *"මේ company එකට මොකදද මට trust කරන්නේ!"* |
| **3** | ⚖️ **Legal & Personal Harm** (නීතිමය සහ පුද්ගලික හානි) | **Regulatory penalties** + **පුද්ගලික දත්ත** exposure — **මිනිසුන්ගේ ජීවිත ඇතත් බලපා දෙයි** | 🏥 Hospital එකක **patient records** ගොඩනැති කළොත් — patients ගේ **රෝගා තොරතුරු** ලීක්කි මතට යයි. ඒක **නීතිමය දඬුවම්** මෙන්ම **මිනිස් භය** ද ය! 😢 |

### 💡 Key Insight

> ### 🏆 **ඇයි මේක ඔබේ Study / Career එකටම ලොකු වාසියක්?**
>
> 🟢 **ප්‍රසිද්ධයි — හැම ක්ෂේත්‍රයකම information security ඕන:**
> - 🏥 **Hospitals** → patient records ආරක්ෂා කරන්න + medical data privacy (ඉතා සංඛීතර!)
> - 🏦 **Banks** → transactions ආරක්ෂා කරන්න
> - 🛒 **E-commerce** (Daraz, Amazon) → customer data ආරක්ෂා කරන්න
> - 🇱🇰 **Government** → national ID, elections, defence
> - 📱 **Telecom** → call records, user data
>
> 🎓 **ඔබ මේ Course එක pass කරලා, ඔබට Sri Lanka වල ලොකුම sectors වල රැකියුතු වැඩ ගන්න පුළුවන්!**

---

# Part 2: Information Security කියන්නේ මොකක්ද?

> 🟢 **නිර්තරය:**
> ### තොරතුරු සහ ඒවා **ගබඩා කරන, සකසනය කරන, යවන** පද්ධති **අනවශ්‍ය ප්‍රවේශයෙන්, ප්‍රකාශයෙන්, කම්පනයෙන්, හෝ විනාශයෙන් ආරක්ෂා කරන පුරුදුව.**

### 🟢 Sinhala වලින්:

> ### **තොරතුරු ආරක්ෂා කිරීම** = ඔබගේ **තොරතුරු** (data) + ඒක **ගබඩා කරන, සකසනය කරන, ගමන් කරන** පද්ධති — **අනවශ්‍යතාවයන්ගෙන් ආරක්ෂා කිරීම.

### 🟢 Easy Example: ඔබේ Bank Account එක

| ආරක්ෂා කරන දේ | ආරක්ෂා කරන ආකාරය |
|---|---|
| 🔒 **මුදල් / පුද්ගලික තොරතුරු** | **Confidentiality** — අනිත්ගෙන් ආරක්ෂායි |
| 💳 **ඔබගේ balance නිවැරදිද?** | **Integrity** — අනවස්ථතව වෙනස් නොවේ |
| 🏧 **ATM එක හදිසියේම ක්‍රියා කරයිද?** | **Availability** — අවශ්‍ය විට ලබා ගත හැක |

### 🟣 Why It Matters (ඇයි මේක අත්පරමකං කළ නොහැකියි?)

> **මතනක ඔබගේ තොරතුරු එකම:**
> - 💰 **මුදල්** — ඔබගේ **මිනිස් කාලය** අදාළයි
> - 🏥 **සෞඛ්‍ය තොරතුරු** — ඔබගේ **ජීවිතය** අදාළයි
> - ❤️ **පෞද්ගලික තොරතුරු** — ඔබගේ **පවුල** අදාළයි
>
> 🎓 **ඒ නිසාම** මේක "IT ක්ෂේත්‍රයක කොටසක්" පමණක් නොවේ — **ඔබ ගැනම** තීරණයක් ගන්න පුළුවන් කරුණක් යි.

---

# Part 3: 🔺 CIA TRIAD — Information Security ගේ මූලික තුන

> 🔴 **මේක මුළු Course එකටම ඉතාමත් වැදගත්!**
> ### **Information Security ගේ අරමුණ = CIA Triad**

```
              🔺  CIA TRIAD
                    /\
                   /  \
          ┌────────┐    ┌────────┐
          │   C    │    │   I    │    ┌────────┐
          │Confiden│    │Integra│    │   A    │
          │ tiality│    │  lity │    │ Availa-│
          └────────┘    └────────┘    │ bility │
                                     └────────┘
     පමණක් අදාළ කියන්නේ බො඄ෝ විට → C
     I පමණක් අදාළ → banking
     A පමණක් අදාළ → websites, hospitals
     තුනම → banking system එකක (ගොඩක් එකට!)
```

---

## 3.1 🔒 Confidentiality (රහස්‍යභාවය) — **C**

> ### 🟢 **අර්ථය:** **අනවස්ථතව සිටින අය පමණක්** තොරතුරුව ප්‍රවේශය කළ හැකි විය යුතුයි.

| | විස්තරය |
|---|---|
| 🟢 **EXAMPLE** | 🏥 **Hospital එකක** patient records **encrypt** කරයි — **පමණක් ප්‍රතිකාලික සේවකයින්** ඒවා **කියවන්න** පුළුවන් පමණයි! |
| 🔵 **TYPICAL CONTROLS** | **Encryption** • **Access control** • **Authentication** |

### 🟢 Easy Examples

| Situation | Confidentiality ආරක්ෂා කරන ආකාරය |
|---|---|
| 💬 **WhatsApp දීර්ශන** | End-to-end encryption — ඔබගේ message එක **සේවකයින්ටත්** කියවන්න බැති ලෙස encrypt! 🔐 |
| 🏥 **Hospital records** | ඔබගේ **රෝගා ඉතිහාසය** ඔබට හෝ ඔබේ doctor ට විතරක් පෙනේ |
| 📧 **Email** | ඔබගේ email එක **අනිත් අයට නොපෙනේ** (පුද්ගලික දුරකථන අංකයක් ඇතුළට එය) |
| 🏦 **Bank PIN** | ඔබ **PIN එක කවුරුත් දන්නේ නැත** (bank එකත් පුද්ගලිකයිගේ PIN **සම්පූර්ණයෙන්ම** නොදනී — ඒක **hashed** කර **salt** කරලා තියෙයි!) |

---

## 3.2 ✅ Integrity (සමගිකාතිතාවය) — **I**

> ### 🟢 **අර්ථය:** තොරතුරු **නිවැරදිද** පවතින්න **ඕන**, සහ **අනවස්ථතව පමණක්** වෙනස් කළ යුතුයි.

| | විස්තරය |
|---|---|
| 🟢 **EXAMPLE** | 🏦 **Bank system එකක** transaction එකක **amount එක secret ව මාර්ගයේදී වෙනස් කළොත්** (man-in-the-middle!) system එක **flag** එකක් දමයි! 🚩 |
| 🔵 **TYPICAL CONTROLS** | **Hashing** • **Digital signatures** • **Checksums** |

### 🟢 Easy Examples

| Situation | Integrity ආරක්ෂා කරන ආකාරය |
|---|---|
| 💸 **Bank transfer** | ඔබ Rs. 5,000 එකක් යවලා, hacker කෙනෙක් ඒක **Rs. 500,000** කරනවා → **hash එක mismatch** → **reject**! 🚫 |
| 📦 **Software download** | ඔබ download කරන file එක **checksum** එකට compare කරනවා — **hacker කෙනෙක් malware එකක් inject** කළොත් **අලුණු වේ**! 🛡️ |
| 📝 **Database record** | ඔබගේ GPA එක **5.0** ඉඳන් **5.5** කරන්න කවුරුත් නොහැක (auditing/logging නිසා!) |

### 💡 වැරදි තේරුම — ඉතාමත් වැදගත්!

> ### ❌ "Integrity = Data encryption කරන එක" **නොවේ!**
>
> | | **Confidentiality** | **Integrity** |
> |---|---|---|
> | **බලය යොදන්නේ** | අනිත්ගෙන් **කියවන්න** බැරි වීමට (**භාෂාව** ආරක්ෂා කිරීම) | අනවස්ථතව **වෙනස් කිරීමෙන් (**අලුත් කිරීමේ නිරවදය** වීමට) |
> | **උදා** | 🔒 **Encryption** | #️⃣ **Hashing, Digital signature** |
>
> 🎓 **සරලව මතක තබාගන්න:** **"C = Can't read"** (කියවන්න බැරියි) / **"I = Incorrect change"** (වෙනස් කරන්න බැරියි) 💡

---

## 3.3 💡 Availability (ලබාගැනීමේ හැකියාව) — **A**

> ### 🟢 **අර්ථය:** **අනවස්ථතව සිටින අය** තොරතුරු සහ පද්ධති **අවශ්‍ය වන විට පමණක්** ප්‍රවේශය කළ හැකි විය යුතුයි.

| | විස්තරය |
|---|---|
| 🟢 **EXAMPLE** | 🛒 **Online store** එකක් **New Year traffic surge** එකදීත් **ලබාගත හැකිද?** (ඒක **up** තියෙනවද?) |
| 🔵 **TYPICAL CONTROLS** | **Redundancy** • **Backups** • **DDoS protection** |

### 🟢 Easy Examples

| Situation | Availability ආරක්ෂා කරන ආකාරය |
|---|---|
| 🏧 **ATM එක** | Bank system එක down නම් **ATM එකත් නියම**! → **redundant servers** + **multiple branches** ඕන! |
| 🏥 **Hospital** | ICU එකේ **patient data** **හැම විටම** ලබාගත යුතුයි (power cut වලදීත්!) → **backup generators** + **UPS**! |
| 🌐 **Website** | DDoS attack එකකින් **website down** වුණොත් = **availability කඩකරයි!** |
| 💾 **Data** | Hard disk එක **fail** වුණොත් → **backups** (cloud) එකෙන් **ආපසු restore**! |

### 🟣 හිතන්න පුණුත් වෙන්න: "A" අත්හරින්න බැරියි

> 🏥 **ජීවිතයක් බලයක්** මත — patient වරයෙකුට ඔහුගේ **medical records** ලබාගත නොහැකි නම් = **ජීවිතයම අනතුරුදායකයි!**
> 🎓 **ඒ නිසා healthcare වල availability ඉතාමත් ඉතාම වැදගත්** (ඇත්තටම patient ට ICU එකේ "A" ඕන!)

---

# Part 4: Triad එකට පසු තවත් 2ක්

> 🔵 ඔබට ඇති **අතිරේක** ගුණ 2ක් — **ඔක්කොමම ඉතාමත්ම ප්‍රයෝජනවත්!**

## 4.1 🟢 Authenticity (නිර්තරාරගතිකතාව)

> ### **අර්ථය:** message එකක් හෝ user කෙනෙකු **ඇත්තටම ඔස්සු කරන පුද්ගලයිද** යන්න **ඔප්පු කරයි**.

🟢 **Easy Example:**
- 🔑 **Login** එකක් **ඇත්තටම account owner** ගෙන් ආවද කියලා verify කරනවා — **නැත්නම් impostor කෙනෙක්!** 😈
- 🎓 **Certificate + username/password** = "මේ login එක ඇත්තටම ඔබගේ" කියලා ඔප්පු කරයි

## 4.2 🟢 Non-repudiation (ප්‍රතිකැඩගැනීමේ නොහැකි බව)

> ### **අර්ථය:** යමෙකු **ඇත්තටම කළ action එක** කර **නොකර** හෝ **ප්‍රතික්ෂේප** කරන්න නොහැකි කරයි.

🟢 **Easy Example:**
- 🏦 **ඔබගේ bank transfer එක ඔබ approve කළද?** → **ඔබට ඒක deny කරන්න බැරියි!** (signed log එකක් තිබේ) — "ඔබ ඒක කළේ නැත" කියලා කියන්න **නොහැක!**
- ⚖️ **නීතිමය ආරක්ෂාව** — e-signatures, digital contracts මේ තුළ important!

---

# Part 5: 🔤 පදනම් නිර්වචන (Key Terms)

> 🟢 **මේ vocabulary එක මුළු semester එකම ඇසෙනවා — එය ප්‍රතික්ෂකයන් මෙන්ම ඔබ ඉගෙනගන්න ඕන!**

| නිර්වචනය | අර්ථය | 🟢 Easy Example |
|---|---|---|
| 🎯 **Asset** (සම්පත) | **ආරක්ෂා කිරීමට ගරිණ දෙයක්** | 💻 Laptop, 🏦 Bank account, 👤 ඔබගේ **පුද්ගලික තොරතුරු**, 💰 Money, 🔑 Passwords |
| ⚠️ **Vulnerability** (දුර්වලතාවය) | **භයංකරණය කළ හැකි දුර්වලතාවක්** | 🚪 දොරක් **දොරියෙන් තියෙනවා** = vulnerability! 🐛 **Patch නොකළ OS** = vulnerability! |
| ⚡ **Threat** (තත්තිකය) | **අනතුරු විය හැකි හේතුවක්** | 🦠 **Malware** එකක්, 🕴️ **Hacker** කෙනෙක්, 🌊 **ස්වභාවික අනතුරු** (ගංවුර) |
| 📊 **Risk** (අනතුරු කථාව) | **අනතුරු වීමේ සම්භාවිතිය × එහි බලපෑම** | 🎲 **සම්භාවිතිය ඉතා අඩු + බලපෑම ලොකු = Risk අඩු** / **සම්භාවිතිය ඉහළ + බලපෑම අඩු = Risk අඩු** / **දෙකම ඉහළ = Risk ඉතාම ඉහළ!** 🚨 |
| ⚔️ **Attack** (ආක්‍රමණය) | **Vulnerability එකක් exploit කිරීමට උත්සාහයක්** | 🔓 **Brute-force attack** (password උත්සාහ කරනවා), 🦠 **Virus injection** |

---

## 5.1 🔴 මේවා එකට කොහොමද සම්බන්ධ වෙන්නේ?

> ### **දුර්වලතාවයකින් ඇත්තටම ලෝකයට impact!**

```
   ┌─────────┐     exploits      ┌─────────┐  creates   ┌─────────┐
   │ THREAT  │ ────────────────▶ │ VULN-   │ ─────────▶ │  ATTACK │
   │ ⚡       │   (භයංකරණය       │ ERABILITY│  (සාදයි)  │ ⚔️       │
   │ අනතුරු │    කරයි)        │ ⚠️       │            │ උත්සාහය│
   │ විය හැකි හේතුව          │ දුර්වලතාවය │            │          │
   └─────────┘                   └─────────┘            └────┬────┘
                                                             │
                                            realized as     │ impacts
                                                             ▼
   ┌─────────┐                                    ┌─────────────┐
   │  ASSET  │ ◄─────────────────────────────── │    REAL     │
   │ 🎯      │         (එය කැඩිලා යයි)           │  WORLD      │
   │ ආරක්ෂා │                                    │  IMPACT     │
   │ කළ යුතු │                                    └─────────────┘
   │ දේ      │                                    💰 මුදල් නැතිවීම
   └─────────┘                                    📉 නාමයට කීරිතිතාවය
                                                  ⚖️ නීතිමය දඬුවම්
```

### 🟢 පැහැදිලි කිරීම — Real Example

> **🧑‍💻 ඔබගේ company එකේ firewall එකක් තියෙනවා (security control එකක්):**
>
> | Step | මොකද වුණේද? | Term |
> |---|---|---|
> | ⚡ **1** | **Hacker කෙනෙක්** පැමිණියි — ඔබේ network එකට attack කරන්න ඕන! | **THREAT** |
> | ⚠️ **2** | ඔබේ firewall එකේ **පරණ patch නොකළ hole** එකක් තිබේ! | **VULNERABILITY** |
> | ⚔️ **3** | Hacker එක **ඒ hole එක හරහා ඇතුළට** (exploit) එනවා! | **ATTACK** |
> | 🎯 **4** | **Customer database එක** එකම ආරක්ෂකයි! | **ASSET** |
> | 💥 **5** | **50,000 customers' data** ගොඩනැති කරයි = ලොකු **මූල්‍ය** අලුත්ම + **නාමයට** කීරිතිතාවය! | **IMPACT** |

### 🟣 CS Lens — මේක **ඉතාමත්ම important කරදැයි?**

> 🎓 **මතක තබාගන්න:**
>
> | Concept | ප්‍රශ්නයට පිළිතුර |
> |---|---|
> | **Threat** | "කවුද / මොනවද අනතුරුව පුරවයි?" |
> | **Vulnerability** | "**කොතන** නම් දුර්වලතාවක් තිබේ?" |
> | **Risk** | "එය **කොච්චරද** සම්භාවිතයි, **කොච්චරද** බලපනවා?" |
> | **Attack** | "**ඇත්තටම** exploit කරනලද?" |
>
> 🎓 **ඔබ forever ප්‍රශ්න පොඩි topic එකකට answer ලබාගන්න මේ 4 මත විතරක් classify කරන්න!**

---

# Part 6: ⚔️ Passive vs Active Attacks

> 🔴 **ඔබේ exam එකේ මේක definitely එනවා — මේක පරිපූර්ණයෙන්ම ඉගෙනගන්න!**

```
        ATTACKS
       ┌────┴────┐
       │         │
   ┌───▼───┐ ┌───▼───┐
   │ P     │ │   A   │
   │Passive│ │ Active│
   │       │ │       │
   │👂     │ │⚔️     │
   │බලනවා │ │වෙනස් කරයි│
   └───┬───┘ └───┬───┘
       │         │
   hard to    easy to
   detect     detect
   ❌          ✅
   නමුත්      නමුත්
   damage     damage
   අඩුයි!     real! 💥
```

## 6.1 🟢 Passive Attacks (ප්‍රක්‍රිය නොවන ආක්‍රමණ)

> ### **ඉලක්කය:** **තොරතුරු එකතු කිරීම (gather)** — **එය වෙනස් කිරීම නොවේ!**

| | උදාහරණ |
|---|---|
| 👂 | **Network traffic eavesdrop** කිරීම (wire tap / sniffing!) |
| 📈 | **කාලය තුළ දී traffic patterns විශ්ලේෂණය** කිරීම |
| 🎯 | **ඉලක්කය:** information එකතු කරනවා, **වෙනස් නොකරයි** |

⚠️ **ඉතාමත් hard to detect!** — මොකද **දත්ත කිසිදු වෙනස් කරන්නේ නැත!**

### 🟢 Easy Examples

| Example | කුමක්ද? |
|---|---|
| 👤 **කෙනෙකුගේ පුද්ගලික උත්තර** eavesdrop කිරීම | 🔑 "අන්ධ කාමරයක, ඔබ **කතා කරනවා**, ඔබේ **නම** ඔබට කියනවා, ඔබගේ **බැංකු ගිණුමේ PIN** එක" කියනවා — **ඒත් කිසිවෙකුට කියන්නේ නැත!** |
| 📡 **Traffic pattern analysis** | 🕐 "ඔබ උදේ 7ට නැගෙන, රාත්‍රි 11ට නිදගන්නවා, සතියට 2 පාරක් gym" කියලා **pattern එකක්** ගොඩනගයි — **ඔබේ communication කිසිදුව වෙනස් කරන්නේ නැත!** |
| 🏥 **Hospital records කියවීම** | ඔබ authorize **නැතුව** records බලනවා (breach!) — **ඔබ කිසිවක් වෙනස් කරන්නේ නැත!** |
| 🔑 **Password guessing** | Attacker කෙනෙක් login එකක් **උත්සාහ කරයි** — failed attempt! **ඔබේ data වෙනස් කරන්නේ නැත!** |

## 6.2 🔴 Active Attacks (ප්‍රක්‍රිය ආක්‍රමණ)

> ### **ඉලක්කය:** **පද්ධතියේ state හෝ behavior වෙනස් කිරීම!**

| | උදාහරණ |
|---|---|
| ✏️ | **Data modify** කිරීම හෝ **inject** කිරීම |
| 🎭 | **Impersonation** (ඔබ ලෙස කට කරනවා), **replay**, හෝ **denial of service** |

⚠️ **Easier to detect** — නමුත් **damage එක real!** 💥

### 🟢 Easy Examples

| Attack | 🟢 පැහැදිලි කිරීම |
|---|---|
| ✏️ **Man-in-the-Middle (MitM)** | 🌐 Attacker කෙනෙක් ඔබ සහ server **අතර** **නැගී ඉඳනවා** — ඔබගේ **මුදල්** Rs. 5,000 → Rs. 50,000 **වෙනස් කරලා** ඔබටත් දකින්නේ "ඔබ එයම යැවුණා" කියලා! 😱 |
| 🎭 **Impersonation** | 🕵️ Attacker කෙනෙක් **ඔබේ ID** එකට **login** වෙනවා (ඔබගේ ID එක **steal** කරලා!) — **ඔබේ system එක "ඔබම" action කළද** කියලා හිතනවා! |
| 🔁 **Replay attack** | 📨 ඔබ "Rs. 10,000 එකක් එවන්න" කියන authenticated message එක attacker ට්ට **ගොඩගෙන, පසුව 100 පාරක් ආයෙත් send** කරයි! ඔබගේ balance **එකම transaction එකෙන් නැති** වෙයි! |
| 💣 **Denial of Service (DoS)** | 🦠 **Millions of fake requests** server එකට යවනවා — server එක **මන්දගතව ගිලීම** — **ඔබේ website එක down!** එතකොට authorized users ට **access නැත** = **Availability කඩකරයි!** |

### 🔴 Key Comparison

| | **Passive** | **Active** |
|---|---|---|
| **Data වෙනස් කරයිද?** | ❌ **නැත** | ✅ **ඔව්** |
| **Goal** | 📥 **Gather information** | ✏️ **Change state** |
| **Detect කරන්න** | 😰 **Hard** | 😊 **Easier** |
| **Damage** | 😟 **ලොකු නොවුත්තම** | 💥 **Real සහ ලොකු!** |
| 🟢 **Easy Example** | 👤 ඔබ **ඇස් පියවනවා** (ඔබ **කිසිවක් කරන්නේ නැත**) | 👊 ඔබ **අතමය කරයි** (වෙනසක් ඇති කරයි!) |

> 🎓 **ඉතාමත්ම වැදගත් කරුණ:** **Passive attacks "hard to detect" නිසා ඒවා ඇත්තටම බයගතයි!** — attacker ට **නිශ්ශබ්දයක් ඇතිව හෝ බලපත් ගන්නා බවත් attacker ට **පෙනෙයි නැත!**

---

# Part 7: 🗺️ මේ කොර්ස එක කොතැනටද යනවා?

> 🟣 **මුළු Course එකේ Overview — ඔබට මුළුමනින්ම "මොකද්ද ඉගෙනගන්නේ" පෙනුම්!**

```
   ┌──────────────────────────────────────────────────┐
   │ 10  Legal, Ethical & Professional Issues          │  ⚖️
   │ 09  Security Risk Management                     │  📊
   │ 08  Security Solutions: IPSec, SSL, PGP          │  🔐
   │ 07  Network Attack & Defense                     │  🌐
   │ 06  Malicious Software & Software Security       │  🦠
   │ 05  Firewalls, IDS & IPS                         │  🔥
   │ 04  Access Control Mechanisms                    │  🚪
   │ 03  Cryptographic Concepts                       │  🔑
   │ 02  Physical Security                            │  🏢
   │ ▶ 01  INTRODUCTION                               │  👋  ◀── ඔබ මෙහි!
   └──────────────────────────────────────────────────┘
```

### 🟢 සෑම කොටසකටම ඔබට "ඇයි ඕනද" — පැහැදිලි කිරීම:

| Week | Topic (PDF filename අනුව) | 🟢 එකතු කරන්නේ මොකක්ද? |
|---|---|---|
| **01** | **Introduction to Information Security** ⬅️ ඔබ මෙහි | **පදනම** — CIA Triad, terms |
| **02** | 🔒 **Physical Security** | 🏢 Data centre එකක **door එක** ආරක්ෂා කිරීම! **Software** මතකයක් නැතුව **hardware** ආරක්ෂා කිරීම. |
| **03** | 🔑 **Cryptography Concepts** | 🟢 **Encryption, hashing, digital signatures** — math මගින් දත්ත protect කිරීම |
| **04** | 🚪 **Access Control Mechanisms** | 👤 **කවුද කොයි දේට access දෙන්නේ කියන** decision ගැන — **Permissions, ACLs, biometrics** |
| **05** | 🔥 **Firewalls, IPS, IDS** | 🧱 **Network එකට ඇතුළට එන attack filter** කරනවා! |
| **06** | 🦠 **Malicious Software & Mitigation** | 💀 **Virus, worm, trojan, ransomware** — **ඒවාට ඔබගේ system ආරක්ෂා කරන්නේ කොහොමද** |
| **07** | 🌐 **Network Attacks & Mitigation** | 🔥 **Network මත attacks** සහ ඒවාට **defense** |
| **08.1** | 🔐 **Network Security Solutions** | 🔐 **IPSec** — VPN/tunneling, security protocols |
| **08.2** | 🔐 **Network Security Solutions** | 🔐 **SSL/TLS, PGP** — real-world protocols |
| **09** | 🌐 **Virtual Private Networks** | 🛡️ **VPN tunneling, encryption, remote access** |
| **10** | 💻 **Endpoint Protection Solutions** | 🖥️ **Antivirus, EDR, host-based protection** |
| **11** | 🔍 **Endpoint Vulnerability Assessment** | 🧪 **Penetration testing, vulnerability scanning** |

> 📌 **සැපරීම:** ඉහත ASCII diagram එක **slides එකේ තිබුණු course outline** එකයි (10-week plan — Risk Management, Legal & Ethical ඇතුළුව). 🟢 ඔබ මතක තියාගන්න: ඒක **official outline** එකයි, නමුත් **ඔබට ලැබී ඇති lecture notes 12ක** ඇත්තටම **ඉහත table එකට** අනුව යනවා! (VPN — Week 9, Endpoint Protection — Week 10, Endpoint Vulnerability Assessment — Week 11) ✅

---

# 🔑 ප්‍රධාන අවබෝධ (Key Takeaways)

| # | අවබෝධය |
|---|---|
| **1** | **Information security ඇයි වැදගත්ද?** 💰 **මූල්‍ය අලුත්ම** + 📉 **නාමයට කීරිතිතාවය** + ⚖️ **නීතිමය සහ පුද්ගලික හානි** — තුනම **real people ගේ ජීවිත වලට** බලපා දෙයි |
| **2** | **Information security** = තොරතුරු + ඒවා ගබඩා/සකසනය කරන/යවන පද්ධති **අනවශ්‍ය ප්‍රවේශය, ප්‍රකාශය, කම්පනය, විනාශයෙන් ආරක්ෂා කිරීම** |
| **3** | 🔺 **CIA TRIAD** තමයි මුළු කොර්සම **අරමුණ** — **C**onfidentiality (කියවන්න බැරියි), **I**ntegrity (වෙනස් කරන්න බැරියි), **A**vailability (අවශ්‍ය විට ලබාගත හැක) |
| **4** | 🔤 **5 key terms** — **A**sset (ආරක්ෂා කළ යුතු දේ), **V**ulnerability (දුර්වලතාවය), **T**hreat (අනතුරු විය හැකි හේතුව), **R**isk (සම්භාවිතිය × බලපෑම), **A**ttack (exploit කිරීමට උත්සාහය) |
| **5** | ⚔️ **Passive** attacks = දත්ත **කියවනවා පමණයි** (hard to detect, නමුත් ඇත්තටම dangerous). **Active** attacks = **දත්ත/පද්ධතිය වෙනස් කරයි** (easy to detect, නමුත් damage real) |

---

# 📝 ස්වයං පරීක්ෂණ ප්‍රශ්න (Self-Check)

| # | ප්‍රශ්නය |
|---|---|
| **Q1** | **Information security දේකට වැදගත් බවට හේතු 3ක්** ලියන්න. ඒවා **real people ට** කොහොමද බලපා දෙනවාද? |
| **Q2** | "Information security" යන **එක වාක්‍යයකින්** නිර්තර කරන්න |
| **Q3** | 🔺 **CIA Triad** එකේ එක් එක් අංශයට **අර්ථය**, **ප්‍රසිද්ධ** උදාහරණයක්, **typical controls 2ක්** ලියන්න |
| **Q4** | 🔒 **Confidentiality** සහ ✅ **Integrity** අතර **ප්‍රධාන වෙනස මොකක්ද?** ඒවාට **යොදන** controls මොනවාද? |
| **Q5** | 🧘 **Non-repudiation** කියන්නේ මොකක්ද? ඔබේ **ජීවිතයේ** උදාහරණයක් දෙන්න |
| **Q6** | 🎯 **Asset, Vulnerability, Threat, Risk, Attack** — එක් එක් එකට **එක පරිපූර්ණ වාක්‍යයකින්** අර්ථ කරන්න |
| **Q7** | 🔗 **Threat → Vulnerability → Attack → Asset** මේ chain එක **සම්බන්ධ** වන්නේ කොහොමද? **පියවර 4ක්** ලියන්න |
| **Q8** | **Risk** එකක් **ලොකු / අඩු** වෙන්නේ **කොහොමද?** (සම්භාවිතිය + බලපෑම — 4 case combinations) |
| **Q9** | ⚔️ **Passive** සහ **Active** attacks අතර **වෙනස්කම 3ක්** ලියන්න (Goal, Detect කිරීම, Damage) |
| **Q10** | 🕵️ **Eavesdropping** එකකට **ප්‍රතිචාරයක්** ලියන්න — ඒක **Passive** ද **Active** ද? ඇයි? |
| **Q11** | 💣 **Denial of Service** attack එකක් **CIA Triad එකේ කුමන අංශයට** බලපා දෙයි? |
| **Q12** | 📚 මේ Course එකේ **10 topics** ලැයිස්තුව කරන්න. ඔබ දැන් **කුමන topic එකේ** ද? |

---

# ✅ පිළිතුරු (Self-Check Answers)

## A1. ඇයි වැදගත්ද — හේතු 3ක්

| # | හේතුව | මිනිසුන්ගේ බලපෑම |
|---|---|---|
| **1** | 💰 **Financial Loss** | ඔබගේ **මුදල්** + ඔබගේ **කාලය** නැති වේ; recovery කිරීමේ අයදම |
| **2** | 📉 **Reputational Damage** | ඔබගේ **විශ්වාසය ඔබගේ පවුලට / ඔබේ සම්පතට** — customers ඔබ එක්ක වැඩ කරන්නේ නැති වේ |
| **3** | ⚖️ **Legal & Personal Harm** | **පුද්ගලික තොරතුරු** ගොඩනැති වීම → **එකම පවුලක සැමටම** බලපා දෙයි; නීතිමය **දඬුවම්** දරයි |

## A2. එක වාක්‍යයෙන්

> ### **තොරතුරු සහ ඒවා ගබඩා කරන, සකසනය කරන, යවන පද්ධති අනවස්ථතව ප්‍රවේශයෙන්, ප්‍රකාශයෙන්, කම්පනයෙන් හෝ විනාශයෙන් ආරක්ෂා කිරීමේ පුරුදුව.**

## A3. CIA Triad — එක් එක් අංශය

### 🔒 C — Confidentiality
- **අර්ථය:** අනවස්ථතව සිටින අය පමණක් ප්‍රවේශය කළ හැකි විය යුතුයි
- **උදා:** 🏥 Hospital එකක patient records encrypt කරලා — **පමණක් ප්‍රතිකාලික සේවකයින්ට** කියවන්න පුළුවන්
- **Controls:** 🔐 Encryption • 🚪 Access control • 🔑 Authentication

### ✅ I — Integrity
- **අර්ථය:** තොරතුරු නිවැරදිද පවතින්නයි, අනවස්ථතව පමණක් වෙනස් වේ
- **උදා:** 🏦 Bank system එකක transaction එකක amount එක **secret ව වෙනස් කළොත්** flag කරයි
- **Controls:** #️⃣ Hashing • ✍️ Digital signatures • ✅ Checksums

### 💡 A — Availability
- **අර්ථය:** අනවස්ථතව සිටින අයට අවශ්‍ය විට පමණක් ප්‍රවේශය කළ හැකි විය යුතුයි
- **උදා:** 🛒 Online store එකක් **New Year traffic surge** එකදීත් **up** තිබිය යුතුයි
- **Controls:** 🔁 Redundancy • 💾 Backups • 🛡️ DDoS protection

## A4. Confidentiality vs Integrity

| | **Confidentiality (C)** | **Integrity (I)** |
|---|---|---|
| **අරමුණ** | 🔒 **කියවන්න** බැරි කිරීම | ✋ **වෙනස් කිරීම** බැරි කිරීම |
| **ආරක්ෂා කරන දේ** | අනිත්ගෙන් | අනවස්ථත වෙනස් කිරීමෙන් |
| **යොදන controls** | **Encryption, Access control, Authentication** | **Hashing, Digital signatures, Checksums** |
| **Memory trick** | **C = Can't read** 🚫👁️ | **I = Incorrect change** 🚫✏️ |

## A5. Non-repudiation

> **අර්ථය:** යමෙකු **ඇත්තටම කළ action එක කරන්නේ නැත** කියලා **ප්‍රතිකැඩගැනීමට** නොහැකි කරයි.

🟢 **ඔබේ ජීවිතයේ උදාහරණය:**
- 🏦 ඔබගේ **bank transfer** එකකඊ logged ඇතුළේ ඔබගේ **digital signature** එකයි. ඒ නිසා *"මම ඒක approve කළේ නැහැ!"* කියලා **ඔබට deny කරන්න බැරියි!** (ඔබ එකම ඒකක් කළ බව ඔප්පු කරනවා) ✅
- ⚖️ නීතිමය ආරක්ෂාව — e-signature එකක් judge ට **පෙන්නනවා** ඇත්තටම කවුද ඒක් sign කළේ කියලා!
- 🎓 ඔබ **online exam එකකඊ** submit කරන කාලය සහ ඔබේ ID එක system එකේ **cryptographically record** කරයි — ඔබට "මම submit කළේ නැහැ" කියන්න **නොහැක!**

## A6. 5 Key Terms

- **🎯 Asset** = **ආරක්ෂා කිරීමට ගරිණ දෙයක්** (උදා: customer database එකක්, laptop එකක්, ඔබේ password එක)
- **⚠️ Vulnerability** = **භයංකරණය කළ හැකි දුර්වලතාවක්** (උදා: patch නොකළ software එකක bug, දොරක් දොරියෙන් තිබීම)
- **⚡ Threat** = **අනතුරුව පුරවන හැකි සම්භාවිත හේතුවක්** (උදා: malware, hacker, ස්වභාවික ගලා බිඳීම)
- **📊 Risk** = **අනතුරු වීමේ සම්භාවිතිය × එහි බලපෑම** (උදා: 5% සම්භාවිතිය × Rs. 10M බලපෑම)
- **⚔️ Attack** = **vulnerability එකක් exploit කරන උත්සාහයක්** (උදා: brute-force password attack, SQL injection)

## A7. Chain එක — පියවර 4ක්

```
   ① THREAT  ⚡        → අනතුරු විය හැකි හේතුව
                        (🕵️ Hacker කෙනෙක් / 🦠 Malware)
        │
        │ exploits
        ▼
   ② VULNERABILITY  ⚠️ → එය භයංකරණය කළ හැකි දුර්වලතාව
                        (🚪 Patch නොකළ firewall එකේ hole එකක්)
        │
        │ creates
        ▼
   ③ ATTACK  ⚔️      → ඇත්තටම ඒ hole එක හරහා exploit කිරීම
                        (💻 ඇතුළට ඇතුළු වීම)
        │
        │ impacts
        ▼
   ④ ASSET  🎯        → ආරක්ෂා විය යුතු දේට බලපෑම
                        (💾 50,000 customer records ගොඩනැති වීම)
                        → REAL WORLD IMPACT: 💰 මුදල් • 📉 නාමය • ⚖️ නීතිය
```

## A8. Risk ලොකු / අඩු කොහොමද?

`Risk = සම්භාවිතිය × බලපෑම`

| | 🔽 **බලපෑම අඩු** | 🔼 **බලපෑම ලොකු** |
|---|---|---|
| **🔽 සම්භාවිතිය අඩු** | 🟢 **Risk අඩු** — අවදානම ඕන නැත | 🟡 **Risk මධ්‍යම** — අවදානම ඕන |
| **🔼 සම්භාවිතිය ඉහළ** | 🟡 **Risk මධ්‍යම** — අවදානම ඕන | 🔴 **Risk ඉතාම ඉහළ!** — **ඔබ ඔබාටම prioritize කරන්න ඕන!** 🚨 |

## A9. Passive vs Active — වෙනස්කම 3ක්

| | 🟢 **Passive** | 🔴 **Active** |
|---|---|---|
| **Goal** | 📥 **තොරතුරු එකතු කිරීම** (gather) | ✏️ **පද්ධතියේ state වෙනස් කිරීම** (change) |
| **Data වෙනස් කරයිද?** | ❌ **නැත** — කිසිවක් ස්පර්ෂණය කරන්නේ නැත | ✅ **ඔව්** — modify, inject, impersonate |
| **Detect කිරීම** | 😰 **Hard** — data එකක්ම වෙනස් නැත | 😊 **Easier** — වෙනස් වීම trace වේ |
| **Damage** | 😟 ලොකු නොවුත්තම | 💥 **Real සහ ලොකු** |
| **උදා** | 👤 **ඇස් පියවනවා** | 👊 **අතමය කරයි** |

## A10. Eavesdropping — Passive ද Active ද?

> ### ✅ **PASSIVE ATTACK** 🎯
>
> **ඇයි?** ඔබ **දත්ත කියවනවා පමණයි** — **කිසිවක් මොඩම වෙනස් කරන්නේ නැත!**
> ඒ නිසා: 🔴 **Detect කරන්න ඉතා අමාරුයි** — traffic log එකේ **දොරට කඩදාසියක් නැත**! ඔබට **කියන්නත් බැරියි** ඔබේ තොරතුරු කවුද අහනවාද! 😰
>
> 🟢 **ආරක්ෂා කරන ක්‍රම:** 🔐 **Encryption** (Tunneling / VPN) — ඔබට අනිත් කෙනාගේ ඇස ඉදිරියේ **අකුරු නොවන** දේ! 🔑

## A11. DoS attack බලපා දෙන්නේ CIA අංශයටද?

> ### 🔴 **A — AVAILABILITY ට බලපා දෙයි!**
>
> **ඇයි?** DoS attack එකක් server එකට **fake requests ලකුලු වැටෙනවා** → server එක **මන්දගත වේ / down වේ** → **අනවස්ථතව සිටින අයට ඔවුන්ගේ තොරතුරු සහ පද්ධති ලබාගත නොහැක!**
>
> 🟢 **Easy Example:** 🏥 රෝහලක **emergency department** එකට fake emergencies 100ක් එනවා — ඔබගේ ඇත්තරන් ගේ **ඇත්තරන් වරට** බලන්න යනවා = **system down!** 🚑
>
> 🎓 **නමුත්:** **DDoS** එකක් (Distributed) — එය **availability ට පමණක් නොවේ**! ඒක නිසා attackers ගොඩක් **compromised devices** එකතු කරනවා (ඒවාට **integrity/availability** impact) → ඒ නිසා **defense in depth** ඉතාම වැදගත්!

## A12. Course Topics

| Week | Topic (PDF filename අනුව) | ඔබගේ තත්ත්තිය |
|---|---|---|
| 01 | **Introduction to Information Security** ⬅️ | ✅ **ඔබ දැන් මෙහි!** |
| 02 | Physical Security | 🔜 |
| 03 | Cryptography Concepts | 🔜 |
| 04 | Access Control Mechanisms | 🔜 |
| 05 | Firewalls, IPS, IDS Technologies and Characteristics | 🔜 |
| 06 | Malicious Software & Mitigation | 🔜 |
| 07 | Network Attacks & Mitigation | 🔜 |
| 08.1 | Network Security Solutions | 🔜 |
| 08.2 | Network Security Solutions | 🔜 |
| 09 | Virtual Private Networks | 🔜 |
| 10 | Endpoint Protection Solutions | 🔜 |
| 11 | Endpoint Vulnerability Assessment | 🔜 |

> 📌 **සැපරීම:** Week 1 slides එකේ lecture outline එක **10-week plan** එකක් පෙන්වයි — ඒක **course outline** එක නිසා මේ notes එකේ **කළ යුතුයි**. නමුත් **actual lecture PDFs 12ක්** තිබේ — ඒවා **ඉහත table එකට** අනුව යනවා!

---

# 🧠 ඔබේ ජීවිතයෙන් Real Examples

> 📅 **ඔබගේම ජීවිතයෙන්** උදාහරණ 3ක් හොයන්න — මේක **ඔබට මතකත් කරගත හැකි පාඩමයි!**

| # | ප්‍රශ්නය | ඔබේ උත්තරය |
|---|---|---|
| 1 | 🏥 **රෝහලක** patient records — කුමන CIA අංශය **ප්‍රධානතම අනතුරුක්** ද? | |
| 2 | 📱 **ඔබේ phone** එකේ — ඔබට **Passive** attack එකකට මුහුණ දෙන්න පුළුවන් මොකක්ද? | |
| 3 | 💰 **Online banking** — ඔබට **Integrity** ආරක්ෂා කරන්න **කවුරුත්** ක්‍රමයක් දන්නවද? | |

### 🟢 Example Answers

| # | පිළිතුර |
|---|---|
| 1 | 🏥 රෝහලක **patient records** → **C (Confidentiality) + A (Availability)** ඉතා ඉතාම වැදගත් — රෝගීන්ගේ **රෝගා තොරතුරු** ලීක්කි යනවා = ඔවුන්ගේ **පුද්ගලික ජීවිතයම** අනතුරුදායකයි! ඔබට **වැරදි පරිපූර්ණයක් (I)** = අනවශ්‍ය! |
| 2 | 📱 **Public Wi-Fi (café airport)** එකක — ඔබගේ browsing එක **eavesdrop** කළ හැකියි (man-in-the-middle) — ඒක **Passive ආරමණයක් ලෙස** ආරමණය වෙන්න පුළුවන්! 👂 |
| 3 | 💰 Online banking → **OTP (One-Time Password)**, **SMS verification**, **Digital signature**, **HTTPS/TLS** — මේවා transaction එකක් **අනවස්ථතව වෙනස් කරන්නේ නැත** කියලා ඔප්පු කරයි! |

---

# 📅 ඊළඟ සතිය — Week 2: Physical Security

> 📅 **Next week** අපි **"Software මතකයක් නැතුව, hardware ආරක්ෂා කරන ආකාරය"** ඉගෙනගමු:
> - 🏢 Data centre එකක **door access** කොහොමද ආරක්ෂා කරනවාද?
> - 📹 **CCTV**, sensors
> - 🔥 **Fire protection**
> - 👤 **Biometric access**
> - 🌍 **Environmental controls** (temperature, humidity)

> 🎓 **ඉතාමත් වැදගත් කරුණ:** **"දඩුකම පටන් ගත්තොත්, Software security ට ඕන නැත!"** 🔒

---

# 📊 Course Progress

| Week | Topic (PDF filename අනුව) | තත්තිය |
|---|---|---|
| **01** | **Introduction to Information Security** | ✅ **සම්පූර්ණයි!** |
| 02 | Physical Security | 🔜 |
| 03 | Cryptography Concepts | 🔜 |
| 04 | Access Control Mechanisms | 🔜 |
| 05 | Firewalls, IPS, IDS Technologies and Characteristics | 🔜 |
| 06 | Malicious Software & Mitigation | 🔜 |
| 07 | Network Attacks & Mitigation | 🔜 |
| 08.1 | Network Security Solutions | 🔜 |
| 08.2 | Network Security Solutions | 🔜 |
| 09 | Virtual Private Networks | 🔜 |
| 10 | Endpoint Protection Solutions | 🔜 |
| 11 | Endpoint Vulnerability Assessment | 🔜 |

> ⚠️ **සැපරීම:** slides එකේ තිබුණු outline එක **10-week plan** එකක් පෙන්වයි (Risk Management, Legal & Ethical). ඒත් **actual lecture PDFs 12ක්** තිබෙන අතර ඒවා **ඉහත table එකට** අනුව යනවා! (VPN — Week 9, Endpoint Protection — Week 10, Endpoint Vulnerability Assessment — Week 11) ✅

