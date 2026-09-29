# Week 02 — Physical Security (භෞතික ආරක්ෂාව)

> **කොර්ස:** ITE3143 — Information Security
> **මූලික දත්ත:** Week 2 - Physical Security.pdf
> **මතන:** Dr. Sunimal Rathnayake
> 🎯 **මේක "තාත්තා සලකුණ"** — අනිත් controls ඔක්කොම මේක මත **රඳා තිබේ!**

---

## 📅 මේ ලැක්චර් එකේ දොරට

```
1. 🔁 Lecture 1 recap — CIA triad, authentication, non-repudiation
2. 🧱 පදනම — Physical security කියන්නේ මොකක්ද?
3. ⚠️ තත්තික — human, environmental, technical
4. 🛡️ Controls — deterrence, access control, biometrics, surveillance
5. 🏢 Data centre — facilities සහ media ආරක්ෂා කිරීම
6. 🎯 Wrap-up — case study, best practices, key takeaways
```

---

# 🔁 Part 1: Lecture 1 Recap (කෙටි මතක් කිරීම)

> 🔴 **පුනරුත් ආරක්ෂා කරගන්න** — මේ කරුණු Week 1 එකේ ඉගෙනගත් එකම දේ.

| Concept | කෙටියෙන් මතක තබාගන්න |
|---|---|
| 🔒 **C**onfidentiality | අනවස්ථතව සිටින අය පමණක් තොරතුරු කියවනවා |
| ✅ **I**ntegrity | අනවස්ථතව පමණක් අනවස්ථතව වෙනස් කරයි |
| 💡 **A**vailability | අවශ්‍ය විට තොරතුරු/පද්ධති ලබාගත හැක |
| 🔑 **Authentication** | "ඔබ ඇත්තටම ඔබද?" කියලා ඔප්පු කරයි |
| ✍️ **Non-repudiation** | "මම ඒක කළේ නැත" කියලා ප්‍රතිකැඩගන්න බැරියි |

> 💡 **මතක තබාගන්න:** 🔺 **CIA Triad** = අනිත් **සෑම control එකක්ම** ආරක්ෂා කරන **එකම ඉලක්කයයි** — ✅ ඔබ "ඔවුන්ට ඉලක්ක විදියට ආරක්ෂා කරනවද" කියලා **හැම control එකක්ම test කරන්න පුළුවන්!**

---

# Part 2: 🧱 Physical Security කියන්නේ මොකක්ද?

> ### 🟢 **නිර්තරය:**
> ### **මිනිසුන්, hardware, data සහ networks යන දේ භෞතික හානියකින් ආරක්ෂා කිරීම.**

### 🔴 3ක ඉතාමත් වැදගත් කරුණු

| # | කරුණ | විස්තරය |
|---|---|---|
| **1** | 🧱 **First layer** (පළමු පෙනහල) | **Defence එකේ පදනම** — network හෝ software control කිසිදුක් **පෙර** ආරක්ෂාව ලැබෙනවා |
| **2** | 🔑 **Physical = Access** | **Machine එක මත ස්පර්ශය කළ විට**, ඔබට **බොහෝ logical controls bypass කරන්න පුළුවන්!** |
| **3** | 😴 **Often overlooked** | "Technical නොවන දේක්" ලෙස **මග හැර යයි** — නමුත් **අනිත් controls ඔක්කොම** මේක මත **රඳා තිබේ!** |

### 🟣 ඇයි මේක එකම පාරටම වැදගත්ද? — පැහැදිලි කිරීම

> 🎓 **අලංකුරයක් මතක තබාගන්න:**
>
> ```
>   🧱 Physical Security  =  ගෙයේ පදනම  🔷
>
>        ╔═══════════════════╗
>        ║  🧱 Physical  🔷  ║  ← මේක නැත්නම් පහල ටිකම ගොඩක් නෑ!
>        ║  ┌─────────────┐  ║
>        ║  │ 🌐 Network  │  ║  ← Firewall, IDS
>        ║  ├─────────────┤  ║
>        ║  │ 💻 Software │  ║  ← Antivirus, Patch
>        ║  ├─────────────┤  ║
>        ║  │ 👤 User     │  ║  ← Password, Awareness
>        ║  └─────────────┘  ║
>        ╚═══════════════════╝
> ```
>
> 🚨 **ඔබේ house එකේ දොර දොරක් නැත්නම්, ඔබේ ඇතුළට කවුද හරි ඇතුළු වෙනවා!** ඉතින් ඒකට ඔබ **Alaram** ගහනවා (software) කියලා කරන්නම් බැහැ — **මුලින්ම දොර lock කරගන්න!** 🚪🔒

### 🔴 ප්‍රශ්නය: "නමුත් Software ආරක්ෂාව ඇති නේද?"

> ### 💡 **නැහැ — නමුත් ඒක *ප්‍රමාණවත්* නොවේ!**
>
> | Scenario | Software control කියන්නේ | Physical security කියන්නේ |
> |---|---|---|
> | 😈 Attacker: *"ඔයාගේ server එක root password එක දෙන්න!"* | 🛑 **Password එක block** කරයි | 🚪 **ඔයාගේ කාමරයටම එන්න බැරි වෙනවා** (මුලින්ම!) |
> | 🔥 **Fire** එකකින් server එක ගිලීම | ❌ කිසිම software එකක් **ආරක්ෂා කරන්න බැරියි!** | 🔥 **Fire suppression system** එකක් ඕන! |
> | 🦠 **Worms** සමග **USB** එකක් මග **physical access** එකෙන් | ⚠️ Software එක detect කරයි (නමුත් පසුව පමණයි) | 🚫 **USB එකට physical access නැතුව කරන්න නොහැකි කරයි** |

---

## 2.1 🔴 Physical Security එක CIA Triad එකට කොහොමද බලපා දෙයි?

> ### **එක් physical breach එකකින් තුනම අංශ එකපාර කඩකරන්න පුළුවන්!**

| CIA | Physical breach එකකින් කොහොමද බලපා දෙයි? | 🟢 පැහැදිලි උදාහරණය |
|---|---|---|
| 🔒 **Confidentiality** | 💻 **උදාකාරයක්** — ඔබේ laptop එක **කෙනෙක්ගේ අතට** යනවා! 👁️ **Shoulder-surfing** — ඔබේ password එක පිටිපසු කෙනෙකු **ඇස් පියවනවා!** | 😱 **Firewall එකක් කිසිදු උදව්වක් නැත!** — මොකද data එක **පිටිපසුමත් ගිය දැනටමත්!** |
| ✅ **Integrity** | 🔧 **Physical access එක තියෙනකොට**, attacker ට **hardware, firmware හෝ media** ව **tamper** කරන්න පුළුවන්! | 😈 Hacker කෙනෙක් ඔබේ router එකේ **firmware** එක secretly වෙනස් කරලා **backdoor** එකක් දානවා! ඔබේ data **නිවැරදිද?** කියලා **කවුරුත් දන්නේ නැත!** |
| 💡 **Availability** | 🔥 **Fire** • 🌊 **Flood** • ⚡ **Power loss** • 🔓 **Theft** — ඔක්කොම **systems offline** කරයි! | 🏥 රෝහලක server room එකට **ගිලින්නවා** → **රෝගීන්ගේ records ලබාගත නොහැක!** 🚑 |

> ### 🚨 **එකම අනතුරුවද? තුනම එකපාරට!**
>
> 🧑‍💻 Attacker කෙනෙක් ඔබේ **office එකට physical access** ලබාගන්නවා:
>
> ```
>   🚪 ඔබේ කාමරයට ඇතුළු වුණා (Physical Breach)
>         │
>         ├──▶ 💻 Server එකගේ hard disk එක ගලවලා ගත්තා
>         │        ├── 🔒 C කඩකරයි — ඒක ඔබගේ pocket එකේ!
>         │        ├── ✅ I කඩකරයි — ඔබ නොදැන data ගැනීමක්වත් දන්නේ නැත!
>         │        └── 💡 A කඩකරයි — Server එක offline!
>         │
>         └──▶ 💥 **එකම පහරකින් CIA Triad එක මුළුමනින්ම කඩකරයි!**
> ```

---

# Part 3: ⚠️ Physical Threats — කුමන ආකාරයද?

> 🟢 **මේවා ඔබේ exam එකේ definitely එනවා!**

```
                 ⚠️ PHYSICAL THREATS
                         │
    ┌────────────┬───────┴───────┬────────────┐
    │            │               │            │
┌───▼────┐  ┌────▼─────┐  ┌──────▼─────┐  ┌───▼────┐
│INTENTIONAL│  │ACCIDENTAL│  │ENVIRONMENTAL│ │TECHNICAL│
│  🎯      │  │   🤦     │  │    🌡️      │  │   ⚡   │
│අරමිතයා│  │අනවිධාන│  │පරිසරයානුගත│  │ක්‍රමණික│
│දික්අතිත|  │ දෝෂ     │  │  බලපෑම  │  │ දෝෂ    │
└────────┘  └──────────┘  └────────────┘  └────────┘
                              ┌──────────┐
                              │  🌍      │
                              │ NATURAL  │
                              │ස්වභාවික  │  ← 🟣 Off-topic නමුත් අත්පරමකං අවශ්‍ය!
                              └──────────┘
```

| # | කුමන ආකාරයද? | 🟢 උදාහරණ | අනතුරුව කොච්චරද? |
|---|---|---|---|
| **1** | 🎯 **Intentional** (අරමිතයා යොදන) | **Theft** (උපකරණ ගැනීම), **Tailgating**, **Sabotage** (විනාශ කිරීම), **Insiders** (ඇතුළත් අය) | 🔴 **ඉතාම ලොකු** — මොකද ඔබගේ අනතුරු කරන්නේ **ඔබගේම staff කෙනෙක්!** 😰 |
| **2** | 🤦 **Accidental** (අනවිධාන දෝෂ) | **Mistakes** (පොඩි දෝෂ), **Spills** (ජලය ගොඩනැති කිරීම), **Mishandling** (නොසැලකිලිමත් භාවිතය) | 🟡 **මධ්‍යම** — නමුත් **ලොකුම** ගණනක් incidents මේකයි! 🎲 |
| **3** | 🌡️ **Environmental** (පරිසරයානුගත) | **Fire** (ගිලීම), **Water** (ජලය), **Heat** (උංසුණුව), **Humidity** (ආරෝණතාව), **Dust** (දූවුලි) | 🔴 **ඉතාම ලොකු** — data centre එකකට ජලය = catastrophe 💧 |
| **4** | 🌍 **Natural** (ස්වභාවික — 🟣 off-topic නමුත් අවශ්‍ය) | **Earthquake** (භූමිකමතනය), **Flood** (ගංවුර), **Storm** (කාලගුර) | 🔴 **ඉතාම ලොකු** — ඒකට **පුරෝකථනය** (planning) ඕන! |
| **5** | ⚡ **Technical** (ක්‍රමණික) | **Power** (බලය), **Cooling** (සීතලනය), **EMI** (කාලගුර උපදේශක බවරණය), **Comms** (සන්නේෂ) | 🔴 **ඉතාම ලොකු** — ඔබේ server room එක **මිනිත්තු කිහිපයකින්ම** overheat! 🔥 |

> 🎓 **ඉතාමත් වැදගත් කරුණ:**
> ### 👉 **Threat එකක් intentional ද accidental ද කියලා තමක් නොවේ — ඒකට ඕන controls වෙනස්!**
> - 🎯 **Intentional** → ඉතාමත්ම **strong + layered controls** (multiple layers ඕන)
> - 🤦 **Accidental** → **training + simple processes** (procedure එකක් follow කරන්න ඉගෙනගන්න ඕන)
> - 🌡️ **Environmental/Natural** → **engineering controls** (UPS, HVAC, flood barriers)
> - ⚡ **Technical** → **redundancy + monitoring**

---

## 3.1 👤 Human Threats (මිනිස් තත්තික) — 🔴 ඉතාමත් වැදගත්

| Threat | 🟢 අර්ථය | 🟢 ප්‍රසිද්ධ උදාහරණය |
|---|---|---|
| 🔓 **Theft** (උපකරණ ගැනීම) | Devices, media, හෝ **මුළු servers** ගැනීම. **Laptops ප්‍රධාන ඉලක්ක**! | 💻 ඔබගේ office එකෙන් laptop එකක් ගෙන ගියොත් — ඒකේ **customer database** එක මුළුමනින්ම ඇත! 😱 |
| 🚶 **Tailgating** (පිටුපසු ඇතුළු වීම) | **Authorized කෙනෙකුගේ පිටුපසු** අනුගමනය කරලා secure door එකකින් ඇතුළු වීම | 🚪 ඔබ card එකෙන් door එක **hold** කරලා, පිටුපස ඉඳන් **ඔබ ඇතුළු වුණාම කියලා ඔබටත් කියන්න බැරියි!** ඊළඟට ඔබ ආපසු බැලුවොත් — **ඔබ විතරක් නෙමයි!** 😱 |
| 🎭 **Social engineering** (සමාජ ඉංජිනේරු) | Staff, couriers, හෝ contractors **ලෙස බව හැඟීම** මගින් ඇතුළු වීම | 🕵️ "මම **IT department** එකෙන්. ඔබේ router එක **repair** කරන්න ඕන. Password එක **කියන්න**!" — ඔබ **නොදැනුවත් කියනවා!** 😈 |
| 🕵️ **Insider threat** (ඇතුළත් තත්තික) | Staff සහ contractors **දැනටමත් legitimate access** තියෙනවා! | 😰 **ඔබගේම employee කෙනෙක්** customer database එක **ඔහුගේ personal email** එකට copy කරයි! ඔබට **අනතුරුව දැනගන්නේ නැත** — මොකද ඔහුට **legitimate access** තිබෙනවා! 🚨 |
| 💥 **Vandalism & sabotage** (විනාශකාරී ක්‍රියා) | Equipment හෝ infrastructure එක **උරහිසම නාඳා ගඐනීම** මගින් විනාශ කිරීම | 🔧 ඔබේ competitor කෙනෙකු server room එකට **ගියා network cables කපා දැම්මා!** |

> ### 🔴 **ඉතාමත්ම මතක තබාගන්න!**
> ### 👉 **"Most breaches exploit human behaviour, not broken locks."**
> ### **බොහෝකරුණු data breaches කියවෙන්නේ broken locks නෙමයි — මිනිස් හැසිරීම නිසායි!** 👤

> 🟢 **තවත් ප්‍රසිද්ධ උදාහරණ:**
> 🎓 **ඔබේ University එකේ** "exam hall එකට ගිය ඔබ" කියලා log එකක් තියෙනවා — ඒක **access log එකක්!**
> එතකොට examiner කෙනෙක් ප්‍රශ්නයක් අහයි — "ඔබ ඇත්තටම ආවේ ඔබද?" කියලා verify කරයි = **physical access control!** ✅
> 🏧 **ATM එකක** — ඔබ **card + PIN** දෙකම ඕන = **two-factor** (physical + knowledge)! 🟣 ඔබට **එකම card එකක්** ගෙනයනවා කියලා ඔබට **කියන්න බැරියි** = **non-repudiation!** ✅

---

## 3.2 🌡️ Environmental & Natural Threats

| Threat | 🔴 එය කරන දේ | 🟢 ප්‍රසිද්ධ උදාහරණය |
|---|---|---|
| 🔥 **Fire** (ගිලීම) | Equipment **මුළුමනින්ම විනාශ** කරයි! ඊට අමතරව **smoke සහ heat** electronics **corrode** (කකුළු ලා ගන්න) කරයි | 😱 ඔබේ **hard disk** fire එකකදී overheat වුණොත් **magnet එකේ data ම නැති වේ!** ඒකට **"Backup"** එකක් තියෙනවා නම් ඔබ survive! 💾 |
| 💧 **Water** (ජලය) | **Leaks** (කාණි විලාගැනීම), **floods** (ගංවුර), සහ **sprinkler discharge** (ගිලන නිසා spray වීම) → systems **short-circuit** වේ! | 🌊 **Ceiling එකේ කාණි විලාගියොත්** ඔබේ server එක **short-circuit** වෙනවා! — ඒකට server room එක **ඉහළම බිම** තියෙන්න ඕන! 🏢 |
| 🌡️ **Temperature & Humidity** | **Overheating** (අධික උංසුණුව) සහ **condensation** (ඝන්කනය) → failures ඇති කරයි | 🌡️ Sri Lanka එකේ **Colombo** = 32–35°C. Server room එකක **AC නැත්නම්** servers **minutes කිහිපයකින්ම overheat** → **shutdown**! 🔥 |
| 🗑️ **Dust & contaminants** | **Fans සහ cooling systems clog** කරයි | 🌀 Fan එකට **dust** ගොඩ වුණොත් → සීතලනය **අඩු** → server **overheat**! |
| 🌍 **Natural disasters** | **පිහිටුම ඔබට plan කරන්න ඕන!** — **Location** සහ **redundancy** | 🏗️ **Flood zone** එකක data centre එකක් තියෙනවා නම් — ගංවුරක් ආවොත් **මුළු building එකම ගිලීම!** 🌊 |

> ### 🟣 **ඉතාමත් වැදගත් (Practical):**
> 🎓 **Sri Lanka එකේ** — 🌊 **ගංවුර** (flood) සහ 🏚️ **landslides** ඉතාම පොදු සංදර්දයක්! Data centre **ගංවුර බිමම තියෙන්න එපා!** 🧙
> 🏢 ඒකට **Colombo ගංවුර ඇතුළට යන තැන්** තමයි servers තියෙන්නේ — "location planning" එක physical security එකේ **ඉතාමත් වැදගත්** control එකක්! 📍

---

## 3.3 ⚡ Utility & Technical Threats

| Threat | 🔴 එය කරන දේ | 🟢 ප්‍රසිද්ධ උදාහරණය |
|---|---|---|
| ⚡ **Power** (බලය) | **Outages** (බලය නැති වීම), **spikes** (අනතුරුකම් පරිප්තිනය), **brownouts** (බලය අඩු වීම), **surges** (අධික කිරීම) → **data සහ hardware දෙකම corrupt** කරයි | ⚡ ඔබේ hard disk එකට **sudden power cut** එකක් වුණොත් → **files කඩකරයි!** 😱 ඒකට **UPS** ඕන! 🔋 |
| ❄️ **Cooling (HVAC) failure** | **Server room එකක් මිනිත්තු කිහිපයකින්ම** overheat විය හැකිය! | 🌡️ AC එක **fail** වුණොත්, servers **hot aisles** වල තිබෙනවා → **මිනිත්තු 10 කින්ම** shutdown! 🔥 ඒකට **temperature monitoring alarms** ඕන! |
| 📡 **EMI & static** (කාලගුර බවරණය සහ ස්ථාතික) | **Interference** නිසා **signals සහ data corrupt** වේ | 📻 Server room එකේ **ලොකු motor** එකක් run කරනවා නම් → **EMI** → **data ලැයිස්තුව** විනාශ වේ! 🧲 |
| 🔌 **Loss of comms** (සන්දේශ අලුත් වීම) | Systems **isolate** වී **availability ට ප්‍රතිකූලව බලපා දෙයි** | 📡 **Optical fibre cut** වුණොත් → ඔබේ office **ලෝකයෙන් කපා ගැටෙනවා!** = **Availability කඩකරයි!** ✂️ |

> ### 🎓 **ඉතාමත් වැදගත්:**
> ### 👉 **"Power" කියන්නේ "outage එකක් පමණක්" නොවේ!**
>
> | Type | අර්ථය | බලපාදෙයිද? |
> |---|---|---|
> | 💀 **Outage** | බලය **සම්පූර්ණයෙන්ම** නැත | 🔴 **System off!** |
> | ⚡ **Spike** | කෙටි කාලයකට **අධික voltage** | 🔴 **Hardware ගැටලු!** |
> | 📉 **Brownout** | බලය **අඩු** වීම (voltage drop) | 🟡 **Data corrupt** විය හැකියි |
> | 💥 **Surge** | ඉතාමත් **දැඩි** සහ කෙටි spike එකක් | 🔴 **Permanent damage!** |
>
> 🛡️ **සියලුමටම එකම විසඳුම:** **UPS (Uninterruptible Power Supply)** + **Surge protector** ⚡🛡️

---

# Part 4: 🛡️ Defence in Depth — The Four D's

> 🔴 **ඉතාමත්මත් වැදගත්!** ඔබේ exam එකේ **guaranteed** එනකම්!

```
        🧱 DEFENCE IN DEPTH — ආරක්ෂක පෙනහල 4ක්!
                          │
              ┌───────────┼───────────┐
              │           │           │
          ┌───▼───┐   ┌───▼───┐   ┌───▼───┐   ┌─────▼─────┐
          │ DETER │──▶│DETECT │──▶│ DELAY │──▶│  RESPOND  │
          │  🛑   │   │  👁️   │   │  ⏳   │   │  🚨       │
          │       │   │       │   │       │   │           │
          │ නවත්වනවා│   │හඳුනාගනවා│   │පිවායනවා │ සන්දන්නයි  │
          └───────┘   └───────┘   └───────┘   └───────────┘
              │         │         │              │
          Attack එකක්   Alarm    Attacker ට   ඔබගේ team
          පටන් ගන්නම්     එබයි!    time ලැබේ!   දයානනවා!
          කරන්නම් බැහැ    (අඩු)    (දිගු)
              └─────────┴─────────┴──────────────┘
                        🔄 එකටම සම්බන්ධ = ඔබට අවස්ථාව!
```

## 4.1 Four D's — විස්තර සහ උදාහරණ

| | D | 🔴 අර්ථය | 🟢 Controls / උදාහරණ | 🎯 අරමුණ |
|---|---|---|---|---|
| **1** | 🛑 **DETER** (නවත්වනවා) | අනතුරුකරන්න **බය කරනවා** — ඔබ ඒකට **ප්‍රවේශ නොකරයි!** | **Fences** (ඉණ, වටේ), **Lighting** (එළිය — ඔබ ගෙනොත් බය!), **Signage** ("ඔබ ගියත් ඔබ arrested" ⚠️), **Guards** (ආරක්ෂකයා), **Cameras** (📹 "මම record කරනවා" කියලා බය) | **Attack එක **පටන් ගන්නම් කරන්න බැහැ** |
| **2** | 👁️ **DETECT** (හඳුනාගනවා) | Attack එක **සිදු වෙනවා** කියලා **ඉක්මනින් දන්නවා!** | **Motion sensors**, **CCTV**, **Alarms** (එක්කරු කථක හඬ!), **Guards**, **Logs** (audit trails) | **Alarm එබයි!** — ගත වෙන කාලය **අඩු කරයි** ⏱️ |
| **3** | ⏳ **DELAY** (පිවායනවා) | Attacker ට **ඉතාමත් වෙලාව** ලැබේ — ඔහුට **ඉක්මනට යන්න බැරියි!** | **Locks** (🔒 දොර්), **Mantraps** (🚪 දෙම දොරක් — එකම විටකට **එක් අයින්ගේ** පමණක්!), **Barriers** (🚧), **Safes** (🔐) | **අනතුරුකරන්න කලින්ම** stop කරයි! |
| **4** | 🚨 **RESPOND** (ප්‍රතිචාර දක්වයි) | Attack එකට **ඉක්මනට** ප්‍රතිචාර දක්වනවා! | **Guards**, **Written procedures** (අනුගමන ක්‍රමවේදය!), **Incident response team**, **Police** 🚔 | **Damage එක **අඩු කරයි**, recover කරයි! |

### 🟣 ඇයි Four D's එකටම ඕනද? — ප්‍රසිද්ධයි!

> 🎓 **අලංකුරයක් මතක තබාගන්න — 🏦 Bank එකක්:**
>
> | Layer | Control | කවුරුත් කරන්න හදන්න බැරිද? |
> |---|---|---|
> | 🛑 **DETER** | "🚫 Bank එකට **ගියත්** bank robber **කියලා බය!** ඉදිරියේ **Guards + Cameras**" | 😰 **ඉතාම අමාරුයි** — කවුරුත් ඇතුළු වීමට **කලින්ම** stop කරයි! |
> | 👁️ **DETECT** | "🚨 **Motion sensor** එක **අඩුවයි!**" | 😰 ඒත් **ඔබේ alarm එකත් ක්‍රියා නොකරයි නම්?** |
> | ⏳ **DELAY** | "🚪 **Safe door** එකක්! **වැඩි වෙලාව!**" | 🟡 **ඔබට time ලැබෙනවා** — ඒත් attacker ගේ **මධ්‍යම ඉලක්කය ඉක්මනට hit කරන්න පුළුවන්!** 😰 |
> | 🚨 **RESPOND** | "🚔 **පොලිස්** වෙනවා! **ඔබේ team** respond කරයි!" | 🟡 ඔබේ **plan එක** නොවුණොත් — **කවුරුත් දන්නේ නැතෙයි!** |
>
> 🎓 **ඉතින්:** 🛡️ **එක් layer එකක්** පමණක් **ප්‍රමාණවත් නැත** — ඔබට **සියල්ලම** ඕන!

> ### 💡 **Four D's + ඔබේ ජීවිතය — Practical:**
> - 🏫 **ඔබේ University** — 🚧 **Fence** (DETER) → 🚪 **Security gate + card** (DELAY) → 📹 **CCTV + security officer** (DETECT) → 📞 **Incident procedure** (RESPOND) — **ඔක්කොම තියෙනවා!** ✅
> - 🏠 **ඔබේ Home** — 🌊 **ගංවුර බිම නැත** (DETER) → 🔒 **දොර් lock** (DELAY) → 💡 **එළිය + sensors** (DETECT) → 📞 **බල්ල එකට call** (RESPOND) 🏡

---

## 4.2 🛑 Deterrence & Perimeter Controls (පිටතන ආරක්ෂක පද්ධති)

> 🟢 **Perimeter** = **ඔබේ ආරක්ෂිත ප්‍රදේශයේ සීමාව** — ඒකෙන් **පිටතට** යන්න ඕන!

| Control | 🔴 එය කරන දේ | 🟢 ප්‍රසිද්ධ උදාහරණය |
|---|---|---|
| 🚧 **Fences, gates, bollards, walls** | **Boundary එක define** කරයි — "ඇතුළට එන්න බැහැ" කියලා **පැහැදිලි** කරයි | 🧱 **Boundary wall** එකක් + 🚧 **Bollards** (පට්ටි තැන් ඉදිරිපිට ඇති ලෝහ කටු) — ඒවා **කාර නාත්තනයක්** නවත්වයි! 🚗 |
| 💡 **Lighting** (එළිය) | **Hiding places ඉවත් කරයි!** ඒත් camera coverage එකටත් **සහාය** වේ | 🌙 ඔබේ **පිටුපස පල්ලි පිටුපස** "මම එහි ඉඳගෙන බලනවා" කියලා **කවුරුත් නොදනී!** — ඒත් **එළිය තිබුණොත්** ඔබ **නොපෙනෙයි!** 💡 ඒකට **someone hiding කරන්න අමාරුයි!** |
| 🪧 **Signage** (සලකුණු) | **Expectations set** කරයි + **legal notice** දෙයි! | ⚠️ **"⚠️ මේ ප්‍රදේශය ආරක්ෂිතයි! CCTV recording සිදු කරයි!"** කියලා ලියන ලෙස = 🔴 ඔබ **lawful authority** ලබාගන්නවා! ඒත් signage **බොරු** නම් = **liability!** 😱 |
| 👮 **Guards** (ආරක්ෂකයා) | **Adaptive** (තත්ත්තියට ගැලපෙන) + **judgement calls** ගන්න පුළුවන් | 👮 ඔබේ campus එකේ **security guard** කෙනෙකු — ඔබ unknown කෙනෙක්ව දැක්කොත් **ප්‍රශ්න අහයි**! එතකොට **ඔබේ judgement** මත තීරණය ගන්නවා! = **Machine එකකට බැරි දේ!** 🤖❌ |
| 🐕 **Patrols & dogs** (විතරම් පරීක්ෂණ) | **විශාල sites** සඳහා **coverage එක extend** කරයි! | 🐕 Guard කෙනෙක් ලොකු **ground එකක්** තනියම පරිපථය කරන්න බැරියි — ඒත් **patrol + dog** එකක් නම් → **සම්පූර්ණ coverage!** 🐕💨 |

> 🟣 **ඇයි lighting ඉතාමත්ම වැදගත්?** — ඔබේ **University එකේ campus** එකක නම්: 🌙 **රාත්‍රී පිටුපස** ඔබ ඇවිදගෙන යනවා — **වටේ එළිය නැත්නම්** ඔබටම **අනතුරක් තියෙනවා!** 😰

---

# Part 5: 🚪 Access Control — Physical Barriers

> 🔴 **ඉතාමත්මත් වැදගත්** — මේක **Week 4 (Access Control)** එකටත් **foundation** එක!

## 5.1 Physical Barriers — සම්පූර්ණ සම්මතය

| Control | 🟢 භාණ්ඩය (Factor) | 🟢 ප්‍රසිද්ධ උදාහරණය | ✅ ප්‍රතිලෝභය |
|---|---|---|---|
| 🔒 **Locks** | 🟣 **Something you have** (key) | 🔑 **Mechanical lock** (ලෝහ යතුරු) → **Combination lock** (කේත එකක් ඇතුළත් කරයි කරනවා, යතුරු නැත) → **Electronic lock** (badge එකක් / code එකක් දැම්මොත් ඇතුළු වෙනවා) | ✅ **ඇතුළත් කරයි!** 🔑✅ |
| 💳 **Badges & RFID** | ✅ **Something you HAVE** | 🚶 **ID card** එකක් — 📍 "ඔබ **කොහෙන් ඇතුළු වුණේද, කවදාද** කියලා **log කරයි!"** 📝 | ✅ **ඉක්මනටම **revoke** කරන්න පුළුවන් (employee ලාංචින් වුණොත් card එක disable කරනවා!) 🔒❌ |
| 🔢 **PIN keypads** | ✅ **Something you KNOW** | 🔢 **4-6 digit code** එකක් ඇතුළත් කරයි | 🔴 **Pro:** කවුරුත් ඔබේ card එක **අලුත් කරන්නේ නැත!** 🔒 **Con:** ඔබගේ PIN එක **guess** කරන්න පුළුවන්! 🤦 |
| 🚪 **Turnstiles & mantraps** | ✅ **Something you ARE** (physically present — one at a time) | 🚪 **Mantrap** = දොරක් ඇතුළට **ගියාම** ඊට පිටුපස දොර **lock** වේ! | 🛑 **Tailgating STOP!** ඔබ විතරක් ඇතුළු වෙන්න පුළුවන්! ✅ |

> ### 🔴 **CRITICAL — ඔබේ Exam එකටම!**
> ### 👉 **PIN keypad එකක් පමණක් = ONE factor පමණයි!**
>
> ```
>   🔢 PIN keypads  →  🟣 ඔබට "ඔබ **මොනවද දන්නේ** කියන එක" පමණයි (knowledge)
>   💳 Badges/RFID   →  ✅ ඔබට "ඔබ **මොකද තියෙන්නේ** කියන එක" පමණයි (possession)
>
>   🟢 ඒවා **දෙකම ඒකත් pair කරන්න** = **Two-Factor Authentication (2FA)!** 🔒🔢
>   🛑 "ඔබ card එක ගැනීම තාත්තලා ගත්තත්, PIN එකත් attacker ට **නොදනී!**"
> ```
>
> 🟢 **ප්‍රසිද්ධ උදාහරණ:**
> - 🏧 **ATM එක** = 💳 **Card** (something you have) + 🔢 **PIN** (something you know) = **2FA!** ✅
> - 🏢 **ඔබේ office** = 💳 **Badge** + 🔢 **PIN** = **2FA!** ✅
> - 🏠 **ඔබේ ගෙදර** = 🔑 **Key** (something you have) + 🔢 **Code** (something you know) = **2FA!** ✅

> ### 🔴 **Mantrap ගැන ඉතාමත්මත් ඉතාමත් වැදගත්!**
>
> ```
>   🚪 දොරට ඔබ card එක පෙන්වයි ✅
>         │
>   🚪 දොර **ඇතුළට** යයි
>         │
>   🔒 පිටුපස දොර **LOCK** වේ! ← 🛑 දැන් ඔබ විතරක් ඇතුළෙන්!
>         │
>   🔎 ඔබගේ **retina / fingerprint** scan කරයි! 👁️
>         │
>   ✅ ඔබ **ඇත්තටම authorized** නම් → පිටුපස දොර **ඇරේ!**
>   ❌ නොකරයි → alarm! 🚨 (අනිත්ගෙන් ඒ මොහොතේම ගලවනවා!)
> ```
>
> 🟢 **ඔබේ ATM එකේත්** මේක තියෙනවා! ඒකට එන්නේ **ඔබ** පමණයි! 🏧

---

## 5.2 👤 Access Control: Biometrics (ජෛව මානසික පිහිටුම්)

> ### 🟢 **අර්ථය:** **"Something you ARE"** — ඔබගේ **ඇත්ත ලක්ෂණ**, ඒකත් **පරිපූර්ණයෙන්මම** ඔබටයි!

## 🟢 Biometrics වර්ග — ඔබව දකින 6 ක්

```
   🧬 BIOMETRIC TYPES (ජෛව මානසික වර්ග)
          │
   ┌──────┼──────┬──────────┬──────────┬──────────┐
   │      │      │          │          │          │
 👆      👁️     👤        🗣️         🖐️        🩸
Finger  Iris    Face     Voice      Palm      Vein
print  scan   recog.  recog.      print    pattern
   │      │      │          │          │          │
   ▼      ▼      ▼          ▼          ▼          ▼
ඇඟිලි ගැටළු ඇස් මුහුණ  හඬ ඇඟිලි තරි ලියන කණ්ඩි ලයිස් රූප
        scan              pattern     pattern
```

| Type | 🟢 කොහෙද බලනවා | 📊 Accuracy | 🟢 Real-world example |
|---|---|---|---|
| 👆 **Fingerprint** | **ඇඟිලි රටාව** | 🟢 ඉතාම ඉහළ | 📱 **Phone unlock**, 🏧 **ATM**, 🚪 **Office door** |
| 👁️ **Iris scan** | **ඇස් පිටුපස iris** රටාව | 🟢 **ඉතාමත්ම ඉහළ** (සියල්ලටම unique) | 🏛️ **Military bases**, 🔐 **Ultra-secure data centres** |
| 👤 **Face recognition** | **මුහුණේ** අකුරු රටාව | 🟡 ඉහළ (නමුත් lighting මත රඳා පවතී) | 📱 **Face unlock** (iPhone), 🛂 **Passport control (e-gates)** |
| 🗣️ **Voice** | **හඬේ** රටාව, pitch | 🟡 මධ්‍යම (ගොඩනැති නම් ප්‍රශ්නවලට) | 📞 **Telephone banking** ("ඔබගේ voice print") |
| 🖐️ **Palm print** | **ඇඟිලි තරි** රටාව | 🟢 ඉතාම ඉහළ | 🏢 **Building access**, 🏥 **Hospitals** |
| 🩸 **Vein pattern** | **ඇඟිලි ඇතුළත ලියන කණ්ඩි රටාව** | 🟢 **ඉතාමත්ම ඉහළ** + 🛡️ **ඉතාම ආරක්ෂිතයි!** | 🏧 **Some ATMs** (blood flow නිසා = **spoof කරන්න අමාරුයි!**) |

## 🔴 Biometrics ගේ ප්‍රතිලෝභ (Strengths) සහ අඩුකම් (Considerations)

| ✅ ප්‍රතිලෝභය | 🟡 අඩුකම / සලකාබැලිය යුතු දේ | 🟣 **Spoofing risk** |
|---|---|---|
| 🟢 **බෙන්න හෝ අහිමි කරන්න ඉතාමත් අමාරුයි!** | 💰 **Cost** — scanners මතික ලොකුයි! | 😈 **Attacker ට ඔබේ fingerprint එක copy කරන්න** (silicone mould!) පුළුවන්! |
| 🟢 **Share කරන්න බැරියි** — ඔබේ password එකක් ඔබට **කියන්න** පුළුවන්, ඔබේ **ඇස්** නම් **නැත!** | 🔒 **Privacy** — ඔබේ biometric data **ගොඩනැති වුණොත්?** ඒක ඔබ **සදාකාලිකව** අගයක්! ඔබට **password reset** කරන්න බැරි වෙන්න පුළුවන්! 😱 | 😈 **Face spoofing** — ඔබගේ **ඡායාරයක්** (photo) scanner ට **පෙන්වන්න** පුළුවන්! 📸 |
| 🟢 **🛡️ High-security areas සඳහා ඉතාම ශක්තිමත්!** | 🧼 **Hygiene** — **common scanners තොරු** (toilets තුළ!) තිබෙන එක = සෞඛ්‍ය ගැටලු! 🦠 | 😈 **Voice spoofing** — ඔබේ voice එක **record** කරලා replay කරන්න පුළුවන්! 🎙️ |

## 🔴 FAR, FRR, CER — ඔබේ Exam එකටම! (ඉතාමත් වැදගත්)

> ### 🎓 **මේක පරීක්ෂණය කරන්න ඉගෙනගන්න — කොන්සෙල් definitions ටික!**

```
   🎯 Biometric System එකකට කෙනෙකුගේ ඇඟිලි scan කරයි...

   ✅ ඔබ AUTHORIZED user කෙනෙක් (ඔබ පමණයි!)
        │
        ├──▶ 😈 IMPOSTOR කෙනෙක් එනවා (ඔබ නොවේ)
        │        │
        │        ├──▶ ඔහුගේ ඇඟිලි හමු නොවේ → system **ඇතුළට ගනී** (Security risk! 🚨)
        │        │      │
        │        │      └──▶ 🔴 **FAR** (False Accept Rate)
        │        │
        │        └──▶ ඔහු පිටුපස බලාගෙන ඉන්නවා → system **ඇතුළට ගනී** (Security risk! 🚨)
        │               │
        │               └──▶ 🔴 **FAR** (False Accept Rate)
        │
        └──▶ ✅ ඔබ AUTHORIZED user කෙනෙක් (ඔබ පමණයි!)
                 │
                 ├──▶ ඔබේ ඇඟිලි scan කරයි → ගැලපෙනවා! → ඇතුළට ගනී ✅ (හරියටයි)
                 │      └──▶ ✅ නිවැරදිද! (System නිවැරදියි!)
                 │
                 └──▶ ඔබේ ඇඟිලි නිවැරදියි, නමුත් **fingerprint reader එක අඩුවයි** (cut/තෙතමනය)
                        → system **ඇතුළට ගන්නේ නැත** ❌ (ඔබට හරි කරදැයක් නැත! 😤)
                        │
                        └──▶ 🔴 **FRR** (False Reject Rate)
```

| Term | කෙටියෙන් අර්ථය | ⚠️ මොකකට අනතුරුද? | අරමුණ |
|---|---|---|---|
| 🔴 **FAR**<br>**False Accept Rate** | **Impostor කෙනෙකුව වැරදියටත් accept** කරයි! 🚨 | **Security risk!** — අනවස්ථතව ඇතුළට යනවා! | 🔒 **ආරක්ෂාව** (Security) |
| 🟡 **FRR**<br>**False Reject Rate** | **Valid user කෙනෙකුව වැරදියටත් reject** කරයි! 😤 | **Usability problem!** — ඔබ තමයි ඔබේ office එකට ගියේ කියලා **ඔබටම පිටවන්න බැරියි!** | 👤 **පහසුකම** (Usability) |
| 🎯 **CER**<br>**Crossover Error Rate** | **FAR = FRR වන** crossover point එක! | **දෙකම balance කරන** sweet spot එක! | ⚖️ **දෙකම balance කරයි** |

> ### 🎓 **ඉතාමත් වැදගත්:**
> ### 👉 **CER අඩු වෙනහොත් (lower CER is better) system එක "better"!**
>
> | Scenario | CER | ප්‍රතිඵලය |
> |---|---|---|
> | 🏆 **System A** — CER = 0.5% | 🟢 **ඉතාමත් ප්‍රහසිකයි** — FAR/FRR දෙකම **අඩු** | ✅ **විශාල වූදකථාව බයගතයි!** |
> | 🏆 **System B** — CER = 8% | 🔴 **දුර්වලයි** — **බොරු වැඩියි** (impostor ට ඇතුළට යන්න පුළුවන්!) | 😰 ඒක **ආරක්ෂාවක් නොවේ!** |
> | ⚖️ **CER ඉතාම ඉහළ = 0.5%** | 🔴 **Too strict** → **FRR ඉතාම ඉහළ** → නිවැරදි අයවත් පමණක් reject! | 😤 ඔබට **පුරවන්නත් බැරියි!** |

> ### 🟢 **ප්‍රසිද්ධ උදාහරණ:**
> 🎓 **ඔබේ පාසලේ canteen එකේ** **fingerprint payment system** එකක් තියෙනවා (school meal ගත්තට ගෙවීමට):
> - 😤 **FRR ඉහළ නම්** — ඔබගේ ඇඟිලි **පිහිටුමක් ඇති** කෙනෙක්ට **ගෙවන්න බැරියි** (ඔහුට **unfair!** 😞)
> - 🚨 **FAR ඉහළ නම්** — **ඔබේ නමට** බව රැවීම් ගන්න කවුරුත් පුළුවන්! (unfair in reverse!) 😡
> - ✅ **CER අඩු = දෙකම අඩු = සියල්ලටම යෝග්‍යයි!**

> 💡 **තවත් වැදගත් කරුණ:**
> 🎓 Biometric data ඔබගේ **"biometric template"** එකක් ලෙස store කරයි — **ඔබේ ඇඟිලි හෝ ඇස්ද නොවේ!** (ඒකට තමයි "biometric යනු **one-way hash** එකක් ලෙස store කරන්න පුළුවන්!" 🟣) — ඔබට ඒක **තේරෙනවද?**

---

# Part 6: 👁️ Surveillance & Detection (අධික්ෂණය සහ පිහිටුම)

> 🟢 **Surveillance** = අනිත් අය ඔබේ activity නිරීක්ෂණය කිරීම!

| Control | 🔴 එය කරන දේ | 🟢 ප්‍රසිද්ධ උදාහරණය |
|---|---|---|
| 📹 **CCTV / IP cameras** | **Intruders නවත්වයි (deter)** සහ **evidence** ලබා දෙයි! | 🏬 **Colombo city හි CCTV** — robber කෙනෙක්ට **ඔහුගේ මුහුණ** පේනවා = **ඔහු commit කරන්නේ නැත!** 😨 ඇත්තටම කළොත් = **Police ට evidence!** 👮 |
| 📡 **Sensors** (අන්තර්ගේටෝර) | **Motion** (චලනය), **door-contact** (දොර ස්පර්ශය), **glass-break** (කැඩුණු වීදුරු) → **alarms trigger** කරයි! | 🚪 ඔබේ ගෙදර **දොර විවෘත** වුණොත් **sensor** එක **beep** කරයි! 🔔 = ඔබට **දැනම** දැනෙනවා intruder එකක් ඇතුළු වෙනවා කියලා! |
| 🚨 **Alarms** | **Intrusion detection** — **local** (එකම ගෙදර ඇසෙන) සහ **monitored** (**control room** එකකින් නිරීක්ෂණය කරයි!) | 🏦 **Bank robbery** — **Police ට call කරන alarm system** එකක් = **monitored!** 🚔 එතකොට ඔබ **ඔබේ office එකේ ඉඳගෙනත්** alarm එක **අසනවා!** |
| 📝 **Logs & audit trails** | **කවුද, කොහෙද, කවදාද** ඇතුළු වුණේ කියලා **record** කරයි — **non-repudiation** ට **උදව්වක්!** | 🏫 **ඔබේ University** — "ඔබ **දින 3** පොළොව පරීක්ෂණයට **gate log එකේ** ඔබ ඇතුළු වුණා කියලා **record** කරලා තියෙනවා!" = ඔබට **ඊට පසුව** ඒකට **ප්‍රතික්ෂේප** කරන්න **බැරියි!** ✅ |
| 👮 + 💻 **Guards + Technology** | 👨‍💼 **මිනිසුන් interpret කරයි** + 🤖 **Machines නිවන නොනැතිව බලයි!** | 🤖 **CCTV 24/7 record කරයි** (ඔබ නිදගියත් ඔබේ office එකේ!) 👮 නමුත් **"ඔබ ඇත්තටම suspicious ද?" කියලා **judge** කරන්න **ඕන** — machine එකට **බැරි!** |

> ### 🎓 **"Human + Machine" යන යුක්තිය!**
>
> | | 🤖 **Machine (Technology)** | 👤 **Human (Guards)** |
> |---|---|---|
> | **වෙලාව** | 🟢 **24/7 නිවන නොනැතිව** බලයි! | 🟡 **වෙලාවකට විතරයි** (shift) |
> | **ආක්‍රමණයක් පෙනුණොත්?** | 🟢 **කලින්ම detect කරයි!** | 🟡 **ඔබ නිදගත්තම දැනගන්නේ නැත!** 😴 |
> | **අර්ථ තේරුම** | ❌ **බැරියි** — "මේක attack එකක්ද නැත්තද කියලා කියන්න **බැරියි!**" | 🟢 **පුළුවන්!** — "ඒක නිවැරදි delivery boy කෙනෙක් ය!" 🚚 |
> | **නිරීක්ෂණය** | 🟢 **සියල්ල** record | 🟡 **ප්‍රධාන දේ** පමණක් බලයි |
>
> 🎓 **ඉතින් ඔබට දෙකම ඕන!** එකක් විතරක් = **අඩු ආරක්ෂාව!**

# Part 7: 🏢 Securing the Data Centre (දත්ත කේන්ද්‍රය ආරක්ෂා කිරීම)

> 🔴 **ඔබේ University, Bank, හෝ Telecom company** එකක data centre එක මෙහි **පටන් ගන්නවා!**

## 7.1 🏗️ ආරක්ෂේර් 5කින් ආරක්ෂා කිරීම

```
   🏢 DATA CENTRE — ආරක්ෂේර් 5 ක් (Layers)!
   ═══════════════════════════════════════════════
        ┌───────────────────────────────────┐
        │  ⑤ FIRE      🔥 ගිලීම ආරක්ෂාව │  ← ඉතාම ඉහළ layer
        │  ┌─────────────────────────────┐  │
        │  │  ④ ENVIRONMENT 🌡️ HVAC     │  │  ← Temperature/Humidity
        │  │  ┌───────────────────────┐  │  │
        │  │  │  ③ LAYERED ACCESS 🚪  │  │  │  ← Office ටත් තදක්කින් දරුණු!
        │  │  │  ┌─────────────────┐  │  │  │
        │  │  │  │ ② STRUCTURE 🧱 │  │  │  │  ← Solid walls, raised floor
        │  │  │  │  ┌───────────┐  │  │  │  │
        │  │  │  │  │ ① LOCATION📍│  │  │  │  │  ← පදනම! වැරදි තැනක් නම් කිසිම control එකක් වැදගත් නැත!
        │  │  │  │  └───────────┘  │  │  │  │
        │  │  │  └─────────────────┘  │  │  │
        │  │  └─────────────────────────────┘  │
        └───────────────────────────────────┘
```

| Layer | 🟢 Control ක්‍රම | 🟢 ප්‍රසිද්ධ උදාහරණය |
|---|---|---|
| **①** | 📍 **Location** — **external walls, flood zones සහ public access එකෙන් ඈතින්** තිබෙන්න ඕන! | 🗺️ Colombo එකේ **flood risk zone** එකක data centre එකක් = **ගංවුරක් ආවොත් කියලා අලුත් ඉලක්කක්!** 🌊 ඒකට **දුරින්, නිහඬයට ආඩුවෙන** තැනක data centre ගන්නවා! 🏙️ |
| **②** | 🧱 **Structure** — **Solid floor-to-ceiling walls** සහ **secure raised floor**! | 🧱 **බිත්ති floor ඉඳන් ceiling දක්වා යන** ඝරයක් ඕන — ඒහෙම නැත්නම් **fibre optic cables** එක **ceiling එකෙන්** කඩාටා ඇතුළු වෙනවා! 🕳️ ඒකට **raised floor** එකක් ඕන — **පහල පාරම ඇතුළට ගියොත්** ඒකේ ඉඳලා cables බලන්න **බැරියි!** ✅ |
| **③** | 🚪 **Layered access** — **Office එකටත් තදක්කින් දරුණු, වෙන්මම controls!** | 🏢 **Office** එකට **card එකක්** මදි — ඒත් **Server room** එකට **card + PIN + biometric + mantrap** ඕන! 🚪🔒👆 = **ලොකුම ආරක්ෂාව** |
| **④** | 🌡️ **Environmental** — **Precision HVAC** + **temperature & humidity monitoring**! | ❄️ **Precision cooling** — ඒක **normal AC එකක් නොවේ**! ඊට ඕන **temperature ±1°C** ක් **පමණක්** වෙනස් වීම! 🌡️ ඒක monitor නොකළොත් **alarm** එබයි! 🚨 |
| **⑤** | 🔥 **Fire** — **smoke detection** + **clean-agent (gas) suppression**! | 💨 **Clean agent fire suppression** — 🔥 **සාමාන්‍යයෙන් ගිලනවල් නවා (water)** servers ට **short-circuit** කරයි! ඒකට **ගැලවෙන ගැස්** (Halon, FM-200, Novec 1230) භාවිතා කරයි — **ඒකම ජලයටත් කිරීමට හෝ පරිඹුරට හානි කරන්නේ නැත!** 🫧 |

> ### 🎓 **ඉතාමත් වැදගත් — Clean Agent ගැන:**
>
> | System | ගිලන් නිවීම කොහොමද? | Servers ට බලපාද? |
> |---|---|---|
> | 💧 **Water sprinkler** | ජලය (H₂O) | 🔴 **ඔව්** — ඔබේ servers ට කථා කරනවා! short-circuit! |
> | 💨 **Clean agent (gas)** | ගැලවෙන **ගැස්** | 🟢 **නැත!** — ඒකට ඒකක් ගොඩගෙන **සුළඟට වියදම් කරයි!** 🌀 |

---

## 7.2 ⚡ Data Centre: Power & Resilience (බලය සහ ප්‍රතිරේඛිතාව)

> 🔴 **ඔබේ data centre එක 24/7 ලබාගත විය යුතුයි — ඒකට මේ 5ක් ඕන!**

| Control | 🟢 අර්ථය | 🟢 ප්‍රසිද්ධ උදාහරණය |
|---|---|---|
| 🔋 **UPS** (Uninterruptible Power Supply) | **කෙටි outages පසු කරයි** සහ **ආව incoming power condition එක** (voltage) **පිහිටම කරයි!** | ⚡ ඔබේ **grid power cut** වුණොත් UPS එක **instant** battery එකෙන් **servers ට බලය ලබාදෙයි!** ඒක **"Grace period"** එකක්! ⏱️ ඔබට **generator එක start කරන්න** වෙලාව ලඐබේ! 🏃 |
| 🛢️ **Generators** (ජනනකරණ) | **දිගු outages** සඳහා — **fuel** සහ **testing plans** සමඟ! | 🛢️ **Diesel generator** එකක් — ඔබ **grid power** ගොඩක් වෙලා ගියත් **ඔබේ data centre එක නොනැතිව ලබාගත වේ!** නමුත් 🔴 **Fuel එක කවදාද පරීක්ෂා කළේ?** හිස් නම් — **generator එක run වෙන්නේ නැත!** 🚨 |
| 🔁 **Redundancy: N+1** | **Power, cooling, සහ network paths** සඳහා! | 🔌 **N+1** = "**N** systems ඕන + **1** extra backup!" උදා: **3 servers** ඕන නම් → **4ක්** ගහනවා — එකක් fail වුණත් **ඔබට service නැති වෙන්නේ නැත!** ✅ **ඒකම cooling සහ network ටත්!** 🌐 |
| 🏷️ **Cabling** (managed සහ labelled) | **Integrity සහ availability** ආරක්ෂා කරයි! | 🏷️ **Cables label** කළොත් — ඔබට **කුමන cable එක** කැඩුණේද යන්න **ඉක්මනට හොයන්න** පුළුවන්! = **Downtime අඩු කරයි!** 🐛 ඒකට **cable trays** + **colour coding** (🔴 Red = power, 🟡 Yellow = data, 🟢 Green = network) + **no spaghetti!** 🍝❌ |
| ✅ **Testing** | 🔴 **"An untested backup is NOT a backup!"** | 💾 ඔබේ **backup** එක 6 මාස කර තිබෙලා **කවදාවත් restore test කළේ නැත්නම්?** — 🔴 **එතකොට server එක crash වුණොත්!** 😱 ඔබට **ඔබ ඇත්තටම backup එකක් තියෙනවද** කියලා **කිසිවෙකුට නොදනී!** 🚨 |

> ### 🎓 **ඔබේ exam එකටම ඒක!**
> ### 👉 **"An untested backup is not a backup."** — මේ **quote** එක ඔබ ලියන්න! ✅
>
> 🟢 **ප්‍රසිද්ධ උදාහරණ:**
> 🏥 රෝහලක **patient records** backup එකක් තියෙනවා — නමුත් **ඒක restore කරලා බලන්නේ නැත!** — එවිට **fire එකකින්** රෝහල **ගිලුණොත්:**
> - 😱 **Backup drive එකත් fire එකෙන් destroy** වුණා!
> - 😱 **Restore test කරලා නැත** නිසා data **කොහොමද recover කරන්නේ** කියලා **කිසිවෙකුට කියන්න බැරියි!**
> - 💥 **ඒ නිසා ඔබේ backups ඔබේ building එකට ඈතින්** තියෙන්න ඕන — **off-site backup!** 🏢➡️🏢
>
> 🎓 **ඔබගේ ජීවිතයේත්** — 📱 **ඔබේ phone එකේ photos** Google Photos එකට sync කරනවද? ඒකත් **off-site backup!** 😄

---

## 7.3 💾 Protecting Media & Equipment (මාධ්‍ය සහ උපකරණ ආරක්ෂා කිරීම)

| Control | 🟢 අර්ථය | 🟢 ප්‍රසිද්ධ උදාහරණය |
|---|---|---|
| 📋 **Inventory** (සම්පත් ලැයිස්තුව) | **Asset tracking** — **ඔබගේ මොනවද, කොහෙද** යන්න **දන්න ඕන!** | 🏫 **ඔබේ University** — "ඒ laptop එක **කවුරුගේ?** ඒක **කොහේද?**" කියලා **register එකක්** තියෙනවා! ඒක නැත්නම් **උපකරණය අලුත් කරන්නත් බැරියි** (ඒක කොච්චරද කියලා **කියන්නත් බැරියි!**), 🔒 **පැතිරන වගාවක් ලබාගන්නත් බැරියි!** 😱 |
| 🔒 **Physical locks** | **Cable locks**, **locked cabinets**, **secure storage** | 🔐 **Laptop එකක cable lock** — ඔබ පුරුදුදකට office එකේ **අත වැටුණොත්** 🔒 **cable එකකින් table එකට බැඳගෙන** — **උපකරණය අලුත් කරන්න බැරියි!** 🔗 |
| 🧹 **Clean desk** (පිරිසිදු මේස) | **Sensitive material හෝ passwords view එකේ තියන්නේ නැත!** | 🔴 **ඔබගේ office desk** — "ඔබේ **ID card** එක, **password notebook**, confidential files** desk එකේ තියෙනවා" → **ඔබ office එකෙන් ගියාම** visitor කෙනෙක් **ඒවා photograph ගහනවා!** 📸 = **Confidentiality breach!** 🔴 |
| 🗑️ **Secure disposal** | **Shredding**, **degaussing** (චාලක කිරීම), සහ **drive destruction**! | 📄 **Shredder** එකක් නැතුව ඔබ **confidential document** එකක් **dustbin** එකට දැම්මොත් — 😱 **ඒකෙන් ගොඩනැති data!** ඒක **reconstruct** කරන්න පුළුවන්! ඒකට **shredding** ඕන! 🗑️✂️ |
| 🧲 **Degaussing** | 🔴 **ඔබේ මතකය ඇතුළේ** magnetic data **සම්පූර්ණයෙන්ම** මැකෙයි! | පරණ hard disk එකක් **degauss** කරනවා = ඒකේ තිබුණු **ඔක්කොම data මතකය අතුරුදායකයි!** (format කරන්න පමණක් නොවේ!) 😱 |

> ### 🔴 **ඉතාමත්ම වැදගත් — Exam එකටම!**
> ### 👉 **"Beware: data remains on discarded drives — deletion is not destruction!"**
>
> ```
>   💾 ඔබ පරණ hard disk එක **FORMAT** කළා!
>            │
>            ├──▶ 😃 ඔබට ඄ිතෙනවා "Data ම ගැටුණා!"
>            │
>            ▼
>   ⚠️ නමුත් **Format කිරීම = DELETION පමණයි, DESTRUCTION නොවේ!!**
>            │
>            ▼
>   😱 **File recovery tools** භාවිතා කරලා **ඔබේ ඔක්කොම data ආපසු ගන්න පුළුවන්!!!**
>
>   🛡️ ඒ නිසා ඔබට ඕන:
>        • ✂️ SHREDDING (documents සඳහා)
>        • 🧲 DEGAUSSING (magnetic media සඳහා)
>        • 💥 PHYSICAL DESTRUCTION (drives සඳහා — hammer එකකින් කඩන්න! 🔨)
> ```
>
> 🟢 **ප්‍රසිද්ධ උදාහරණ:**
> 💼 **ඔබ office එකෙන් පරණ laptop එක recycle bin** එකට දැම්මා — නමුත් **ඒකේ ඔබේ company ගෙනන් customer database!** 😱
> 🚫 **Format කරලා බඩි එකට දැම්මොත්** — **recycle buyer කෙනෙකුට** ඒකෙන් **ඔබේ ගොඩක් customer records** ලබාගත හැකියි! 😡
> ✅ **හරියටම:** 🧲 **Degauss** කරන්න හෝ 💥 **Physically destroy** කරන්න — **පසුව certificate** එකක් ගන්නවා! 📜

# Part 8: 🎬 Case Study — Stuxnet & the Air Gap

> 🔴 **මේක REAL incident එකක්! ඔබේ exam එකේ නිශ්කලනය කළ ගැන අහන්න පුළුවන්!**

```
   🎬 STUXNET — 2010
   ═══════════════════════════════════════════════════
   🌍 Target: Iran රටේ **Natanz nuclear enrichment plant** එක
   🏭 ~1,000 **centrifuges** (යුරේනියම වෙන්දායත යන්ත්‍ර)
   💣 Attack type: **worm** (ඔහුගේම ක්‍රමයෙන්ම ප්‍රතිබිම් පද්ධති වලට ප්‍රතිබිම් පද්ධති)
   💥 Result: **Centrifuges sabotage** කළා — නමුත් **normal readings පෙන්වුවා!!** 🤥
   ```

## 8.1 📖 Case Study එක පුරාම

| Step | මොකද වුණේද? | 🔑 ඉගෙනගන්න ඕන පාඩම |
|---|---|---|
| **1** | 🏭 **Target:** **ඉතාමත්මත් secure** industrial control network එකක් — **air-gapped!** 🚫🌐 | **Air gap** කියන්නේ **Internet එකකට connect කර නැති** පද්ධතියක්! |
| **2** | 🤔 **"No internet"** — ඒ නිසා **logical isolation පමණක් ඇති** කියලා සිතුවා! | 🟣 **මෙය තමයි ඒ අනිත් අයගේ වැරදි අදහස!** — ඔබේ **security එක Internet එකක් නැත්නම් 100% secure** කියලා **විශ්වාස කරන්න බැහැ!** ❌ |
| **3** | 💾 **Entry:** **Insiders** ඔබගේ **infected USB drives** ගෙන එයට **ඇතුළු කළා!** 🦠 | 🔴 **ඒකයි Physical security failure!** — USB drive = **physical object** = **air gap breach!** 🔓 |
| **4** | 💥 **Impact:** **~1,000 centrifuges sabotage** කළා — නමුත් **normal readings පෙන්වුවා!** 🤥📊 | 🎭 **Integrity කඩකරයි!** — ඔබට **ඇත්ත කියන්නේ නැත!** Operator ට **හිතෙනවා "සියල්ල හරියයි!"** 😱 |
| **5** | 📖 **Lesson:** **"An air gap is only as strong as its physical discipline."** | 🔴 **ඔබේ KEY TAKEAWAY එක!** පහලට බලන්න! |

## 8.2 🔴 Lesson — ඔබ ඉගෙනගන්න ඕන **ප්‍රධාන** දේ

> ### ⚠️ **"An air gap is only as strong as its physical discipline."**
> ### **"Air gap එකක ශක්තිය ඒකේ භෞතික පාලනයේ ප්‍රතිලෝභය තරමයි."**

```
   🧠 මේක ඇයි important?
   ═══════════════

   👤 ඔබේ කර්තුව:  "අපේ network එකට Internet එක connect කරන්නේ නැත. ඒ නිසා අපි 100% safe! ✅"
                                    │
   😱 Stuxnet ඒක ඔබට **කියනවා:**   "ඒක ප්‍රතිය නැත — මොකද **ඒ අයට ඒ තැනට ගෙන යන නිර්තරය මත!** 💾"
                                    │
   💡 ඔබේ කර්තුව:  "අපි air-gapped, ඒ නිසා secure!"
   🎯 ඔබේ නිවැරදි කර්තුව: "අපි air-gapped, **ඒත් physical access discipline තියෙනවා!** 🔒🚫📇"
```

> ### 🎓 **ඔබේ ඇත්තටම ජීවිතයේත්!**
>
> 🏫 **ඔබේ University exam hall:**
> - 🚫 **Internet ban** කරලා තියෙනවා (air gap!)
> - 😱 **නමුත්** ඔබට **phone** එකක් ගෙන යන්න **පුළුවන්** (physical breach!) 📱
> - 💀 ඒකෙන් **malware / photos** එන්න **පුළුවන්!** — ඒකට **air gap එක පමණක් නොවේ, physical controls ඕන!** 📦📷

> 🛡️ **Stuxnet එකෙන් ඉගෙනගත්තු:**
>
> | # | පාඩම | ඔබට ලබා දෙන්නේ |
> |---|---|---|
> | **1** | 🛡️ **Defence in depth** | එක් control එකකට වඩා **multiple layers** ඕන! |
> | **2** | 👤 **Insider risk ඉතාමත්** | ඔබගේම අය **ප්‍රධාන අනතුරු කරන්න පුළුවන්** — **අනුගමන ක්‍රමවේදය ඕන!** |
> | **3** | 💾 **Removable media ban** | 🔒 **USB drives බාධක කරන්න** (critical!) |
> | **4** | 🔍 **Integrity monitoring** | Normal ලෙස **පෙනුම් කිරීම** detect කරන්න ඕන! |
> | **5** | 🧠 **Physical = Logical** | **physical security weakness එකක්** → **logical breach එකකට** යනවා! |

---

# Part 9: ✅ Physical Security Best Practices

> 🟢 **ඉතාමත්මත් practical! ඔබේ notes එකේ මේක highlight කරගන්න!**

| මූලික මූලධර්මය | 🔴 අරමුණ | 🟢 ප්‍රසිද්ධ උදාහරණය |
|---|---|---|
| 🛡️ **DEPTH** (ගැඹුර) | 🛑 **deter** → 👁️ **detect** → ⏳ **delay** → 🚨 **respond** | 🚧 Fence → 📹 Camera → 🔒 Lock → 👮 Guard — **ඒකට ඔබට කාලය ලැබේ!** |
| 🚪 **ACCESS** (ප්‍රවේශය) | 📝 **එක් එක් entry එකත් log කරන්න**; 🔒 **least access** පමණක්! | 🏢 ඔබට **ඔබට ඕන තරම්** පමණක් ඇතුළට යන්න ඕන — ඔබට ඒකට **වඩා** එපා! |
| 🌡️ **ENVIRONMENT** (පරිසරය) | ⚡ **power**, ❄️ **cooling**, 🔥 **fire** | 🔋 UPS + 🛢️ Generator + ❄️ HVAC + 🔥 Clean agent |
| 💾 **MEDIA** (මාධ්‍ය) | 🔒 **උපකරණ lock කරන්න**; 💥 **data destroy කරන්න** | 🔐 Cable lock + 🧲 Degauss / 🔨 Destroy |
| 👤 **PEOPLE** (මිනිසුන්) | 🎓 **Staff ට training දෙන්න** — **ඔවුන් තමයි weakest link!** | 😰 ඔබේ **ලොකුම ආරක්ෂකයා ඔබගේ employee කෙනෙක්!** — ඔහුට **training නොදුන්නම්** ඔබ ඔහුගේ **පරිපූර්ණ ආරක්ෂකයෙක් කරන්න බැරියි!** |

> ### 🔴 **ඉතාමත් වැදගත් එකම quote එක:**
> ### 👉 **"People + layers: trained people beat any single technology."**
> ### **"පුහුණුගැනුම ලබාගත් මිනිසුන් + පෙනහල — ඕනෑකම single technology එකකට වඩා ප්‍රතිලෝභ වේ!"** 👤
>
> 🟢 **ප්‍රසිද්ධ උදාහරණ:**
> 🏢 **ඔබේ office එකේ** ₹100,000 worth ගෙවන **fingerprint door lock** එකක් තියෙනවා — නමුත් **employee කෙනෙකු** එය **unauthorized person එකකට** PIN එක **කියනවා! 😱**
> 👤 **ඔබ training දුන්නම්** (උදා: "අනවස්ථතව කවුරුගේත් PIN එක කියන්න එපා!") = 🛡️ **ඔබේ අඩුම ආරක්ෂකයාත් ඒක තියෙනවා!**
> 🎓 **ඉතින්:** 🔒 Lock එක (technology) + 👤 Trained staff (people) = **ලොකුම ආරක්ෂාව!** 💪

---

# 🔑 ප්‍රධාන අවබෝධ (Key Takeaways)

| # | අවබෝධය |
|---|---|
| **1** | 🧱 **Foundation:** Physical security කියන්නේ information security ගේ **පදනමයි** — අනිත් ඔක්කොම controls මේක මත රඳා තිබේ! |
| **2** | 🔺 **Protects CIA:** එකම physical breach එකකින් **Confidentiality, Integrity, Availability** තුනම එකපාරට කඩකරන්න පුළුවන්! |
| **3** | ⚠️ **Plan for all threats:** 👤 **Human** (theft, tailgating, insider) + 🌡️ **Environmental** (fire, water) + 🌍 **Natural** (quake, flood) + ⚡ **Technical** (power, cooling, EMI) — **සියල්ලම!** |
| **4** | 🛡️ **The Four D's:** **D**eter → **D**etect → **D**elay → **R**espond — **Defence in Depth!** |
| **5** | 👤🔬 **People + layers:** 🟡 **පුහුණුගැනුම ලබාගත් මිනිසුන්** 🟢 **ඕනෑකම single technology එකකට** වඩා ප්‍රතිලෝභ වේ! |
| **6** | 🎬 **Stuxnet:** **Air gap එකක් ඇති** = **secure** නොවේ! — **USB එකක්** ඇතිව **ඒක break වුණා!** |
| **7** | 💥 **"An untested backup is not a backup"** — backups **test කරන්න** ඕන! |

---

# 📝 ස්වයං පරීක්ෂණ ප්‍රශ්න (Self-Check)

| # | ප්‍රශ්නය |
|---|---|
| **Q1** | 🧱 **Physical security** කියන්නේ මොකක්ද? ඒක **"first layer"** ලෙස කියන්නේ ඇයි? |
| **Q2** | 🔒 Physical security එක **CIA Triad** එකේ එක් එක් අංශයට කොහොමද බලපා දෙයි? **උදාහරණයක්** එක් එක් අංශයට ලියන්න |
| **Q3** | ⚠️ Physical threats **5 කුමන කාණ්ඩද?** එක් එක් කාණ්ඩයට **උදාහරණ 2ක්** ලියන්න |
| **Q4** | 🚶 **Tailgating** කියන්නේ මොකක්ද? ඒක **prevent** කරන control එක **කුමක්ද?** |
| **Q5** | 🕵️ **Insider threat** එකක **අපහසුතාව** මොකක්ද? ඔබ **Access log** එකෙන් ඒක **detect** කරන්න පුළුවන්ද? |
| **Q6** | ⚡ **Power threats** 4 ක් ලියන්න (outage, spike, brownout, surge) සහ ඒවාට **එකම විසඳුම** |
| **Q7** | 🛡️ **The Four D's** ලියන්න — එක් එක් **D** ට **control 2ක් සහ උදාහරණයක්** ලියන්න |
| **Q8** | 🚧 **Perimeter controls** 5 ක් ලියන්න. ඒවායේ **lighting** ගොඩනග්ගේ **කාරය** මොකක්ද? |
| **Q9** | 🔢 **PIN keypads** එකක් පමණක් **one factor** ද? **Two-factor** කරන්න **කොහොමද?** |
| **Q10** | 🔒 **Mantrap** කියන්නේ මොකක්ද? ඒක **මොනවද prevent** කරන්නේ? |
| **Q11** | 👆 **Biometrics** ගේ **strengths 2ක්** සහ **considerations 3ක්** ලියන්න |
| **Q12** | 🔴 **FAR** සහ 🟡 **FRR** අතර **වෙනස මොකක්ද?** එක් එක් **security risk** හෝ **usability problem** එකක් ලියන්න |
| **Q13** | 🎯 **CER** කියන්නේ මොකක්ද? **CER අඩු වෙනහොත්** ඒකට කුමන **අරමුණක්** ලැබේ? |
| **Q14** | 🏢 **Data centre** එකකට **location** කරන්න මොනවද **consider** කරන්න ඕන? එකක් **තෝරන්න** කරලා **ඇයි** කියන්න |
| **Q15** | 🔥 **Fire suppression** සඳහා **water sprinkler** වෙනුවට **clean agent** භාවිතා කරන්නේ **ඇයි?** |
| **Q16** | 🔋 **UPS** සහ 🛢️ **Generators** අතර **වෙනස මොකක්ද?** **N+1 redundancy** කියන්නේ මොකක්ද? |
| **Q17** | 💾 **"An untested backup is not a backup"** — මේක **ඇයි** කියනවා? ඔබේ **university project** එකට මේක කොහොමද apply කරනවාද? |
| **Q18** | 🗑️ **Secure disposal** සඳහා **4ක් methods** ලියන්න. **"Deletion is not destruction"** කියන්නේ මොකක්ද? |
| **Q19** | 🎬 **Stuxnet** attack එක **කොහොමද** ආරමණය වුණේ? ඒක **air gap** එකක් **කොහොමද** breach කළේ? |
| **Q20** | 🎓 **"Trained people beat any single technology"** කියන කරුණ **ඔබේ University** එකට කොහොමද apply වෙනවාද? |

---

# ✅ පිළිතුරු (Self-Check Answers)

## A1. Physical Security කියන්නේ මොකක්ද?

> ### **මිනිසුන්, hardware, data සහ networks යන දේ භෞතික හානියකින් ආරක්ෂා කරීමේ පුරුදුව.**

**"First layer" ලෙස ඇයි?** — මොකද network හෝ software control කිසිදුක් ලබාගන්න **පෙර** ආරක්ෂාව ලැබෙනවා. ඒත් **machine එකට physically touch** කළොත්, **බොහෝ logical controls bypass** කරන්න පුළුවන්! 🔑

## A2. CIA Triad ට බලපා දෙන ආකාරය

| CIA | Physical breach එකකින් | උදාහරණය |
|---|---|---|
| 🔒 **C** | 💻 Stolen laptop → ඒකේ data **පිටඔනවා!** Shoulder-surfing → password **ලැබේ!** | 😱 **Firewall එකකට** මොකක් හරි **කරන්න බැරියි** — data එක දැනටමත් **පිටුපස** ගියා! |
| ✅ **I** | 🔧 Physical access → **hardware, firmware, media** ව **tamper** කරන්න පුළුවන්! | 😈 Router firmware එක **backdoor** දානවා → data **නිවැරදිද** කියලා **කිසිවෙකුට නොදනී!** |
| 💡 **A** | 🔥 **Fire** • 🌊 **Flood** • ⚡ **Power loss** • 🔓 **Theft** → systems **offline!** | 🏥 රෝහලක server room ගිලින්නවා → **රෝගීන්ගේ records** ලබාගත නොහැක! |

> 🎓 **එකම breach එකකින් තුනම එකපාරට කඩකරන්න පුළුවන්!**

## A3. Physical Threats 5 කුමන කාණ්ඩද?

| # | කාණ්ඩය | උදාහරණ 2ක් |
|---|---|---|
| **1** | 🎯 **Intentional** | 🔓 Device theft (laptop) • 🎭 Social engineering (IT staff ලෙස බව හැඟීම) |
| **2** | 🤦 **Accidental** | ☕ Coffee spill එකකින් laptop එක destroy වීම • 📋 Password අනවශ්‍ය වශයෙන් දා ඇති කිරීම |
| **3** | 🌡️ **Environmental** | 🔥 Fire (equipment විනාශ) • 💧 Water leak (short-circuit) • 🌡️ Overheating |
| **4** | 🌍 **Natural** | 🌊 Flood (ගංවුර) • 🏚️ Earthquake (භූමිකමතනය) • ⛈️ Storm |
| **5** | ⚡ **Technical** | ⚡ Power outage / surge • ❄️ HVAC cooling failure • 📡 EMI / static |

## A4. Tailgating සහ එය prevent කරන control

> **Tailgating** = **Authorized කෙනෙකුගේ පිටුපසින්** follow කරලා secure door එකකින් **ඇතුළු වීම**.

🛑 **Prevent කරන controls:**
- 🚪 **Turnstiles / Mantraps** — **එක් අයින්ගේ** පමණක් ඇතුළු වෙන්න ඉඩ දෙයි! (පිටුපස ඉඳන් ආපු කෙනාට ඇතුළු විය නොහැක!)
- 🔒 **Door closes automatically** — card එක ගැනීමෙන් **තත්පර** කිහිපයක් තුළම ඇතුළු විය යුතුයි
- 📹 **CCTV** — entry record එකේ **පිටුපස අය දකින්න බැරි නොවන** ලෙස ඇතුළට යන අය පෙන්වයි
- 👮 **Guards** — door එකේ ඉඳලා **බලයි**

## A5. Insider threat එකේ අපහසුතාව

> 🔴 **අපහසුතාව කුමක්ද?** ඔහුට **දැනටමත් legitimate access** තිබේ — ඒ නිසා **logs එකේ ඔහුගේ activity normal ලෙස පෙනේ!** 🔓

**Access log එකෙන් detect කරන්න පුළුවන්ද?** 🟡 **අර්ධව පමණයි!**

| 🟢 කළ හැකි දේ | 🔴 අමාරු දේ |
|---|---|
| 📋 **Unusual hours** (රාත්‍රි 3ට access) නිරීක්ෂණය කිරීම | 🔴 ඔහු **normal hours** වලදීම ඔහුගේ **normal access** භාවිතය කරයි |
| 📊 **Unusual data download** volumes (bulk transfer!) | 🔴 ඔහු **නොබලන data** ගන්නවා නම් — log එකේ **කිසිවක්** නැත! |
| 🗺️ **Access pattern** අවලංගුකම (rare areas) | 🔴 මතඔත් **access privileges** එක අඩු කරන්න ඕන! (Least privilege) |

> 🎓 **ඒ නිසා:** Insider threats **prevent** කරන්න **technical controls** පමණක් මදි — 👤 **Least privilege** + 🎓 **Training** + 📋 **Auditing** තුනම ඕන! ✅

## A6. Power Threats 4ක් + ඒවාට විසඳුම

| # | Threat | අර්ථය | බලපාද? |
|---|---|---|---|
| **1** | 💀 **Outage** | බලය **සම්පූර්ණයෙන්ම** නැත | 🔴 System off! |
| **2** | ⚡ **Spike** | කෙටි කාලයකට **අධික voltage** | 🔴 Hardware damage! |
| **3** | 📉 **Brownout** | බලය **අඩු** වීම (voltage drop) | 🟡 Data corrupt විය හැකියි |
| **4** | 💥 **Surge** | ඉතාමත් **දැඩි, කෙටි spike එකක්** | 🔴 **Permanent damage!** |

> ### 🛡️ ඒවාට **විසඳුම:**
> - 🔋 **UPS** — outages පසු කරයි + voltage **condition** කරයි
> - 🛡️ **Surge protector** — spikes/surges පසු කරයි
> - 🛢️ **Generator** — දිගු outages සඳහා
> - ⚡ **Conditioned power** — grid power එකට **direct connect** නොකර බලය ලබාදෙයි!

## A7. The Four D's

| | D | 🔴 Control 2ක් + උදාහරණය |
|---|---|---|
| **1** | 🛑 **DETER** | 🚧 **Fences** — campus එක වටේ ඉණ 🌵 + 💡 **Lighting** — රාත්‍රී ඔබ **අඳුරේ** නොපෙනේ = attacker ට **බය!** |
| **2** | 👁️ **DETECT** | 📡 **Motion sensor** — කෙනෙකු ඉන්නවා ද කියලා **alarm** එබයි! + 📹 **CCTV** — ඔබ නොපෙනුණු **record** එකක් තියෙනවා! |
| **3** | ⏳ **DELAY** | 🔒 **Lock** — safe එක ඇරීමට **time** ගතවේ! + 🚪 **Mantrap** — පිටුපස ඉඳගෙන බලනවා, **ඇතුළට යන්න බැරියි!** |
| **4** | 🚨 **RESPOND** | 👮 **Guards** — alarm අහලා **කඩා එනවා!** + 📞 **Incident procedure** — අනුගමන **ක්‍රමවේදයක්!** |

## A8. Perimeter Controls 5ක්

| Control | කාරය |
|---|---|
| 🚧 **Fences, gates, bollards, walls** | Boundary එක **define** කරයි! |
| 💡 **Lighting** | **Hiding places ඉවත්** කරයි + camera coverage ට **සහාය**! |
| 🪧 **Signage** | Expectations set කරයි + **legal notice** දෙයි! |
| 👮 **Guards** | **Adaptive** + judgement calls! |
| 🐕 **Patrols & dogs** | විශාල sites වලට **coverage extend**! |

> 🎓 **Lighting ගේ කාරය:** ඒක **deterrent control** එකක්! — ඔබ **ඔබේ පිටුපස පාරක** ඉඳගෙන කවුරුත් **ඔබව නොදනී!** — ඒක අනිත් අයට ඔබ මත **attack** කිරීම **අමාරු** කරයි! 💡🔒

## A9. PIN keypad එකක් one factor ද? Two-factor කරන්නේ කොහොමද?

> ### 🔴 **නැත! PIN keypad එකක් = ONE factor පමණයි!**
> ඒක "**Something you KNOW**" එක පමණයි (knowledge factor). 🧠

**Two-factor කරන්නේ කොහොමද?**
1. 🟢 **Something you HAVE** (possession) → 💳 **Badges / RFID card** / 🔑 Key
2. 🟢 **Something you KNOW** (knowledge) → 🔢 **PIN**
3. 🟢 **Something you ARE** (biometric) → 👆 Fingerprint / 👁️ Iris

> ✅ **PIN (know) + Badge (have)** = **2FA!**
> ✅ **PIN (know) + Fingerprint (are)** = **2FA!**
> 🏧 **ATM එක** = 💳 Card + 🔢 PIN = **2FA!**
> 🏢 **Data centre** එක = 💳 Badge + 🔢 PIN + 👆 Biometric = **3FA!**

## A10. Mantrap කියන්නේ මොකක්ද?

> **Mantrap** = දොරක් ඇතුළට **ගියාම ඊට පිටුපස දොර lock වෙන** යාන්ත්‍රයක්! 🚪🔒

```
   🚪 පිටත →  [ DOOR 1 ] → 🚪 ඇතුළට  [ SPACE ] →  [ DOOR 2 ] 🚪 පිටත
                                    │
                          🚪 Door 2 LOCKS here! 🔒
                                    │
                  👮 Camera / 👆 Biometric / 🔢 PIN
                                    │
                  ✅ ඔබ authorized නම් → Door 2 opens!
```

> 🛑 **ඒක prevent කරන දේ:** 🔴 **TAILGATING!** — ඔබ විතරක් ඇතුළු වෙන්න පුළුවන්! ඔබගේ පිටුපස ඉඳන් එන කෙනෙකුට **ඇතුළු විය නොහැක**! ✅

## A11. Biometrics — Strengths 2ක්, Considerations 3ක්

### ✅ Strengths 2ක්
1. 🟢 **බෙන්න හෝ අහිමි කරන්න ඉතාමත් අමාරුයි!** — ඔබට password එකක් කියන්න පුළුවන්, ඒත් ඔබේ **ඇස්** නැත!
2. 🟢 **Share කරන්න බැරියි** — ඔබේ ඇගිලි print එක copy කරලා යන්න තවත් අමාරුයි!
3. 🟢 **High-security areas සඳහා ඉතාම ශක්තිමත්!**

### 🟡 Considerations 3ක්
1. 💰 **Cost** — scanners මතික ලොකුයි! (fingerprint scanners = ₹50,000+)
2. 🔒 **Privacy** — ඔබේ biometric data **ගොඩනැති වුණොත්?** ඒක **සදාකාලිකයි!** ඔබට **password reset** කරන්න **බැරි වෙන්න** පුළුවන්! 😱
3. 🧼 **Hygiene** — **common scanners** (toilets තුළ!) = 🦠 සෞඛ්‍ය ගැටලු!

> 🟣 **Spoofing risk:** 😈 **Silicone fingerprint moulds**, 📸 **ඔබේ face ඡායාරය**, 🎙️ **voice recording** — මේවා භාවිතා කරලා **biometric bypass** කරන්න පුළුවන්! 🛡️

## A12. FAR vs FRR

| | 🔴 **FAR** (False Accept Rate) | 🟡 **FRR** (False Reject Rate) |
|---|---|---|
| **අර්ථය** | **Impostor කෙනෙකුව වැරදියටත් ACCEPT** කරයි! | **Valid user කෙනෙකුව වැරදියටත් REJECT** කරයි! |
| **උදාහරණ** | 😈 Thief කෙනෙකුගේ fingerprint **ඔබේ එකට similar** → **system එකට ඇතුළු වේ!** 🚨 | 😤 **ඔබ පමණක් authorized!** ඔබේ ඇඟිලි නිවැරදියි, නමුත් reader එක අඩුවයි → **ඔබටම reject!** |
| **ප්‍රතිඵලය** | 🚨 **Security risk!** | 😞 **Usability problem!** |
| **අරමුණ** | 🔒 **ආරක්ෂාව** | 👤 **පහසුකම** |

## A13. CER කියන්නේ මොකක්ද?

> **CER (Crossover Error Rate)** = **FAR = FRR** වන **crossover point** එකක්! ⚖️ ඒක දෙකම **එකම අගයකට** ගෙන එන තැන!

**CER අඩු වෙනහොත් ලැබෙන අරමුණ:** ✅ **Better security සහ better usability!**

| System | CER | ප්‍රතිඵලය |
|---|---|---|
| 🏆 **System A** | **0.5%** | 🟢 **ඉතාමත් ප්‍රහසිකයි!** FAR/FRR දෙකම **අඩු** — impostor ට ඇතුළු විය නොහැක, නිවැරදි අයට reject වෙනවා නැත! ✅ |
| 🏆 **System B** | **8%** | 🔴 **දුර්වලයි!** — impostor ට ඇතුළු විය හැකි! |

> 🎓 **සාරාංශය:** 📉 **CER අඩු = Better system!** ඒක ඔබේ **exam** එකටම **remember** කරන්න!

## A14. Data Centre Location සඳහා මොනවද consider කරන්න ඕන?

| අංශය | අවශ්‍යතාව |
|---|---|
| 🧱 **බිත්ති දුරින්** | External walls සඳහා ආරක්ෂාව ඕන! |
| 🌊 **Flood zones ඉන්දී** | 🟢 **කිසිවක් නොවේ** — ගංවුර අනතුරුකමක්! |
| 🏙️ **Public access ඉන්දී නොවේ** | අනවශ්‍ය කරන්නක් නැති තැනක data centre නොවේ! |

**එකක් තෝරන්න — Colombo නොවන තැනක data centre:**
> 🟢 **ඇයි?** මොකද (1) Colombo එකේ **ගංවුරක් ආවොත් data centre එකට ජලය නැති වේ!** (2) Colombo **ලොකුම ගංවුර අනතුරු ඇති නගරය** — (3) **dense population** නිසා **physical threats වැඩියි!** (4) **අඩු බලය ලැබෙන** ප්‍රදේශ අඩුයි!
> ✅ **ඒ නිසා නිල් පැහැති ප්‍රදේශයක** (නමුත් **flood-free, high-altitude, low-population**) data centre එකක් ආරක්ෂිතයි! 🏔️

## A15. Clean Agent භාවිතා කරන්නේ ඇයි?

> 🔴 **සාමාන්‍යයෙන් ගිලන් නිවීම = WATER!** ඒත්:

| | Water-based 🚰 | Clean agent (gas) 💨 |
|---|---|---|
| **Servers ට** | 🔴 **CATASTROPHIC!** — water = short-circuit, corrosion! | 🟢 **SAFE!** — data centres සඳහාම සුදුසුයි! |
| **පරිසරයට** | 🟡 සමහර දත්ත නාළුගත වේ | 🟢 ගැලවෙන — අතට ආපසු **වියදම්** කරයි! |
| **කාලය** | 🔴 **සුමත** — fire සඳහා එකම විසඳුම නැත | 🟢 ඉතාමත් වේගවත්! |

> 💨 **ඔබ use කරන්න පුළුවන් ගැස්:** Halon, **FM-200**, **Novec 1230**
> 🎓 **ඉතාමත් වැදගත්:** **fire detection** (smoke/heat) ඉක්මනින් trigger වී, ඊට පසු **gas discharge** වී, ඊට පසු **doors seal** වේ (ඒකට oxygen cut off කරයි, ඒක **extinguish** කරයි!) 🚪🔒

## A16. UPS vs Generators + N+1

| | 🔋 **UPS** | 🛢️ **Generator** |
|---|---|---|
| **කාලය** | ⏱️ **තත්පර කිහිපයක් – මිනිත්තු කිහිපයක්** | ⏱️ **පැය ගණනක් – දින ගණනක්** |
| **ක්‍රමය** | Battery (instant) | Fuel combustion (ලබාගැනීමට කාලය) |
| **භාවිතය** | Generator එක start කරන **කාලය** ලබාදීම! | UPS dead උපකරණයට බලය ලබාදීම! |
| **විසඳුම** | **Condition incoming power** (voltage stabilize) | Extended outages |

### 🔁 **N+1 Redundancy කියන්නේ මොකක්ද?

> **"අවශ්‍යතාවයට අඩු (N) කුමනවත් system ක් + එයට අමතරව 1ක් = (N+1)!"**

**ප්‍රසිද්ධ උදාහරණ:**
```
   🔌 Power:     N = 2 → N+1 = 3 generators! 🛢️🛢️🛢️
   ❄️ Cooling:   N = 2 → N+1 = 3 cooling units! 
   🖥️ Servers:   N = 3 → N+1 = 4 servers!
   🌐 Network:   N = 1 → N+1 = 2 network paths!
```

> 🎓 **ඇයි N+1?**
> - ඔබට අවශ්‍යතාවට **අඩු** කියලා දන්නවා (N).
> - ඒත් **ඒකක් fail වුණොත්** — ඔබට **අඩුම system එකක්** තාත්තලා ගන්න පුළුවන්! (1 fail වුණත් ඔබ **1 නැති කරන්න ඕන!**)
> - ✅ ඒක **"Single Point of Failure"** ඉවත් කරයි! 🚨 එක් system එකක් පමණක් fail වුණොත් **ඔබේ service එක නැති වෙන්නේ නැත!**

## A17. "An untested backup is not a backup"

> ### 🎓 **ඇයි ඒක කියනවා?**
> **Backup එකක් restore කරන්න **test** කරලා නැත්නම්, ඔබට **ඔබ ඇත්තටම backup එකක් තියෙනවද** කියලා කිසිවෙකුට නොදනී!** 😱

**ඔබේ University project එකට කොහොමද apply කරනවාද?**
```
   📂 ඔබේ project folder: "Week01-Project.zip" කියලා Google Drive එකට upload කළා! ✅
                              │
                              ├──▶ 😱 නමුත් **DRIVE එකත් hack වුණොත්?** ransomware attack එකක් ආවොත්?
                              │
                              ├──▶ 😱 **Local backup එකක්** ඔබේ laptop එකේ තියෙනවා නම් — ඒකත් delete වුණා!
                              │
                              ├──▶ 😱 **DESTROY වුණොත්** — ඔබ **අවුරුදු ගණනක් කරපු work**!
                              │
                              ▼
   🎓 SOLUTION:
   ✅ Cloud backup (Google Drive, GitHub) — ඒක REAL backup එකක්!
   ✅ **Regularly RESTORE කරලා test කරන්න** — උදා: සතියට එකපාරක්
   ✅ **Version history** බලන්න (Drive එකේ තියෙනවා!)
   ✅ ඒ files ඒ files මුලින්ම **PERSONAL DATA** නැති ද check කරන්න!
```
> 💡 **ඒ නිසා ඔබ "**backup එකක් තියෙනවා**" කියන්නේ ඒක **WORKING** කියලා **prove කරපු එකක්!** 🎯

## A18. Secure Disposal 4ක් methods

| # | Method | භාවිතය | 🟢 උදාහරණය |
|---|---|---|---|
| **1** | ✂️ **Shredding** | 📄 **Paper documents!** | 🏦 ඔබේ bank statement එකක් — **shredder** එකෙන් **කඩන්න!** 🗑️✂️ |
| **2** | 🧲 **Degaussing** | 💾 **Magnetic media!** (HDD, tape) | 🧲 ඔබේ පරණ hard disk එක **magnetic field** එකකින් **සම්පූර්ණයෙන්ම** wipe! |
| **3** | 💥 **Drive destruction** | 💾 **Physical destruction!** | 🔨 HDD එකක් **hammer එකකින් කඩන්න** හෝ **ගල් තුළට දාන්න!** (SSD සඳහා **ඉතාම වැදගත්!** — flash memory!) |
| **4** | 🗑️ **Hard drive wipe** | 💾 **Sanitization කිරීම** | 🖥️ **"DoD 5220.22"** (7-pass overwrite!) හෝ **Crypto erase** (cloud data) |

> ### 🔴 **"Deletion is not destruction" කියන්නේ මොකක්ද?**
>
> | | 🗑️ **Deletion (Format)** | 💥 **Destruction** |
> |---|---|---|
> | **කරන දේ** | Data **ලියන entry එක** පමණක් ඉවත් කරයි | Data **ගත්ත** **ඉතාමත්ම තුරනොමැති** කරයි! |
> | **ආපසු ගත හැකිද?** | 😱 **ඔව්!** — **File recovery tools** එක්ක ආපසු ගන්න පුළුවන්! | 🟢 **නැත!** කවදාවත් ආපසු ගත නොහැක! |
> | **යොදන්නේ** | Quick කිරීමට, **cloud** වලට | 🚨 **අනවස්ථතව confidential** data වලට! **OFF-SITE!** |
>
> 🎓 **ඔබේ ඔක්කොම rules:**
> - **Cloud data** (photos, Drive) → 🧹 **Delete + Empty trash** = 🔴 **ඒත් cloud copies (servers) තවමත් තිබේ!** ඒ නිසා **Crypto erase** ඕන!
> - **Photos app එකෙන් delete** කරලා → ඒක **"Recently Deleted"** එකේ! 🗑️ **Empty** කරන්න! 😱

## A19. Stuxnet — කොහොමද ආරමණය වුණේ?

| Step | කොහොමද? |
|---|---|
| **1** | 🎯 **Target** = ඉතාමත්මත් secure, **air-gapped** industrial control network එකක්! |
| **2** | 😱 **"No internet = safe"** කියලා **විශ්වාස කළා!** — ඒක **තරමක අනතුරුකමක්!** ❌ |
| **3** | 💾 **Insiders ඔබගේ infected USB drives** ගෙන **ඇතුළු කළා!** 🦠 |
| **4** | 💥 **~1,000 centrifuges sabotage** කළා — නමුත් **normal readings** පෙන්වුවා! 🤥 |
| **5** | 📖 **Air gap breach** = **Physical security** failure එකක්! |

## A20. "Trained people beat any single technology" — ඔබේ University

> 🎓 **ඔබේ University එකට කොහොමද apply වෙන්නේ?**

| Layer | Technology (උපකරණය) | 👤 People (මිනිසුන්) | ඒකට **training** ඕනද? |
|---|---|---|---|
| **1** | 🔒 Access control system (card) | 👤 **Security guard** (judgement ගන්න) | 🟢 **ඔව්** — ඔහුට suspicious අය දකින්න **ඉගෙනගන්න** ඕන! |
| **2** | 📹 CCTV cameras | 👤 **Security staff** (footage බලන) | 🟢 **ඔව්** — ඔහුට **"මොනවද suspicious?"** කියලා ඉගෙනගන්න ඕන! |
| **3** | 🔑 Password policy | 👤 **ඔබේම** (strong password තෝරනවා) | 🟢 **ඔව්** — *"UniversityEmail@2026!"* වගේ password එකක් **ඔබම** තෝරන්න ඕන! |
| **4** | 💻 Antivirus software | 👤 **ඔබ** (unknown emails open කරන්නේ නැත!) | 🟢 **ඔව්** — 🦠 **Phishing emails** ගැන ඔබ **දැනගන්න ඕන!** |

> 🎓 **ඉතින්:** 🔒 Technology (Password, CCTV, Antivirus) පමණක් **අඩු** — 👤 **Trained people** ඒකට **ආරක්ෂාව** එකතු කරනවා!
> 👤 **ඔබටම** ඒක ඉගෙනගන්න ඕන — ඔබ **ඔබේ University එකේ weakest link!** 🔗 ඒත් ඔබ **trained** නම් — ඔබ **strongest** link! 💪

---

# 📅 ඊළඟ සතිය — Week 3: Cryptographic Concepts

> 📅 **Next week** අපි **"Math මගින් data protect කරන"** ඉගෙනගමු!
> - 🔐 **Encryption** — data ගොඩනගනවා (කවුරුත් කියවන්න බැහැ!)
> - 🔑 **Keys** — කවුරුත් key එකක් ඇතුළේ **නැතුව** කරන්න බැරියි!
> - #️⃣ **Hashing** — one-way function (ආපසු යන්න බැරියි!)
> - ✍️ **Digital signatures** — ඒක ඔබම කළේ කියලා ඔප්පු කරයි!
> - 🤝 **Public-key cryptography** — ඔබගේ **public key** එක ලෝකයටම දෙන්න පුළුවන්!

> 🎓 **ඉතාමත් වැදගත්:** **Physical security** = ඔබේ ආරක්ෂක **පදනම** 🔒. ඒත් දැන් අපි **ඊටත් පෙර තියන layer** එක බලන්නම් — **Math!** 🔢

---

# 📊 Course Progress

| Week | Topic (PDF filename අනුව) | තත්තිය |
|---|---|---|
| 01 | Introduction to Information Security | ✅ සම්පූර්ණයි! |
| **02** | **Physical Security** | ✅ **සම්පූර්ණයි!** |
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

