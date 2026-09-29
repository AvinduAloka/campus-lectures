# Week 01 — IoT විෂය: Vision සහ Origins (දෘෂ්ටිය සහ මුල් ඉතිහාසය)

> **කොර්ස:** ITE3733 — Internet of Things
> **මූලික දත්ත:** Week 1 – Lecture Note.pdf, Week 1 – Vision & Origins.pdf
> **ඉලක්කය (LO-1):** IoT පිළිබඳ අරමුණ, කාලය අනුගමනය සහ ප්‍රතිප්‍රෝපනය තේරුම්ගැනීම

---

## 🎯 මෙම සතියේ අරමුණු ලකුණු

මෙම සතිය **ප්‍රශ්න දෙන සතියයි** — "ඇයි මේක හදන්නේ?" යන ප්‍රශ්නයට පිළිතුර. මෙහි **code කිසිවක් නොමැත**. Week 2 සිට නිවැරදිම ඉංජිනේරුන් කොටස පටන් ගන්නවා.

### ඔබට මේ සතිය අවසානයේ කරන්න පුළුවන් වෙන්නම්

1. **Internet of Things එක නිශ්මතවම නිර්඀ාදනය** කර සෑම කොටසකටම අර්ථ දීම
2. IoT **ආරම්භය සහ කාලය අනුගමනය**, ubiquitous computing යන සංකල්පය ඇතුළත් කිරීම
3. IoT පද්ධතියක **හත අත්‍රිත අංග තහවුරු** කිරීම, සහ IoT සහ embedded system අතර වෙනස අවබෝධ කිරීම
4. IoT **අගය නිර්මාණය කරන ආකාරය**, එහි **යොදුක්ත ක්ෂේත්‍ර** සහ **ප්‍රධාන අභියෝග** පැහැදිලි කිරීම

---

## 🗺️ ඔබ ඉන්නේ කොතනද? — Course Map එක

මුළු කොර්සම **IoT stack එක පිළිබඳව** ගොඩකරමින් යනවා. සතිය සතියට එක් කොටසක් ගැන ගොඩකරනවා.

```
┌─────────────────────────────────────────────────────────┐
│  Application & Intelligence                              │
│  analytics, ML, dashboards, case studies   → Week 11,13,14│
├─────────────────────────────────────────────────────────┤
│  Cloud & Data                                           │
│  storage, processing, platforms            → Week 10     │
├─────────────────────────────────────────────────────────┤
│  Connectivity & Networking                              │
│  protocols, gateways, the edge             → Week 6–9    │
├─────────────────────────────────────────────────────────┤
│  The Device (sensors · actuators · MCU · power)          │
│  how a "thing" senses, acts, computes & is powered      │
│                                            → Week 2–5    │
└─────────────────────────────────────────────────────────┘
              ▲
        ▶ ඔබ මෙහි ඉන්නවා  (Week 1: the vision)
```

**කෙටියෙන්:** Device එකකින් ආරම්භකරමින් (Week 2–5) → පසුව Connectivity (Week 6–9) → Cloud (Week 10) → ඉහළට Application & AI (Week 11, 13, 14).

---

# Part 1: Vision එක සහ IoT ආරම්භය

## 1.1 ලෝක දෙකක් සහ ඒවා අතර පාලම

ගණනන් ඉතිහාසය පුරාම ලෝක **දෙකක්** තිබුණි. ඒවා එකිනෙකට වට්ටුව නොගැනීමයි:

| ලෝකය | එහි ඇති දේ | ගුණය |
|---|---|---|
| **Physical world (භෞතික ලෝකය)** | උෂ්ණත්වය, චලිතිය, යන්ත්‍ර, බෝග, මිනිසුන්ගේ ඇඟ | analog, නියම, අවිශ්කූල, තාත්තාන්ත |
| **Digital world (ඩිජිටල් ලෝකය)** | computation, storage, network, software, cloud, AI | වේගවත්, පරිමාණික ලෙස පුළුවන්, කවදාත් නොනවතී |

### 🔴 පරණ පාලම: මිනිසා

මුලින්ම physical world එකේ දෙයක් computer එකට ගෙන යාමට **මිනිසෙකුගේ ඇඟ** ඕනු විය — type කිරීම, කිරීම, barcode scan කිරීම. ඒ මිනිසා **පාලම** විය.

### 🌉 IoT ඇත්තටම පාලමයි

**IoT යනු එම පාලමයි** — ඒත් ඒක **මිනිසෙකුගේ ඇඟ නොමැත** එම පාලම.

```
Physical World                         Digital World
──────────────                         ─────────────
දේවල් කියනවා                    ──►    දත්ත ඇති වෙනවා
(sense)   ▲                                   │
          │                                   │ decision
          │                                   ▼
දේවල් කරනවා   ◄────────────────────    තීරණ ගන්නවා
(act)          IoT Bridge
```

### 🟢 Easy Example: Smart Bulb එකක්

- **පරය ක්‍රමය (Sense):** Bulb එකට sensor එකක් දමා ඇත — උදෑසන තිබේද? කවුරුද? (Light sensor + motion sensor)
- **පරිපථය (Connect):** sensor එකෙන් Wi-Fi/Bluetooth මගිනු phone එකට දත්ත යනවා
- **තීරණය (Process):** phone app එකේ / cloud එකේ logic එක තීරණය ගන්නවා
- **ක්‍රියාව (Act):** තීරණය **ආපසු** bulb එකට යනවා — on හෝ off

👤 මැදින් **කිසිවෙකුම නොමැත**. මේක තමයි IoT එක.

---

## 1.2 IoT ආරම්භය — පියවර 5ක්

⚠️ **වැරදි පුරාතමය:** IoT නිර්මාණය කරන්නේ එක අනුවිද්ධ ප්‍රකාශයක් නොවේ. එය **සන්ධාන වසර 40ක පරික්ෂාවක්** අවසානයේ තීරණයක් (tipping point) කරයි.

| වසර | කුමක් සිදු වුණුයේ | දැඩි වුණු බව |
|---|---|---|
| **1982** | **Carnegie Mellon විශ්වවිද්‍යාලයේ Coca-Cola drinks machine එකක්** ආරම්භක internet එකට connect කරන ලදී. එය පළමු "connected appliance" එක ලෙස සැලකීමයි | **පළමු දේ object එකක්** online විය. ඒකට **සන්ධාන නම් (stock)** කියන්න පුළුවන් විය, **බිම සීතද?** කියන්නත්. එකම දේට නිවස ලකුණක් ඇති බවද කියන්නත් පුළුවන් විය. එනම් ඔබට **නියමයටම බලන්න ඕන** "sense → report → decide" |
| **1991** | **Mark Weiser** ඔබේ *"The Computer for the 21st Century"* ලියීයේ කථා කළේ **ubiquitous computing (ubicomp)** ගැන | **ප්‍රතිප්‍රෝපක බීජය එක තුළට පියවරක්.** නම පසුව ආවත් **අදහස කලින් ආවා** |
| **1999** | **Kevin Ashton** **"Internet of Things"** යන ඡන්දය භාවිත කළේ RFID supply-chain tags ගැන කොටුවක | **ක්ෂේත්‍රයට නම** ලැබුණු |
| **2008–09** | Internet එකේ **connected devices පළමුවන්ට පෙනෙන් පුදුම විය** | Internet එක මිනිසුන්ගේ නොව, **දේ ගැන** බැලුණු බවට පත් වුණි |
| **2010s+** | මිලගත sensor + wireless + cloud + smartphone **එකට එකට එකතු** විය | IoT **බිලියන පහතට පහත** විය |

### 🟢 ලොකු සංඛ්‍යා දත්ත

- **2024 අවසානයේ:** ආසන්න වශයෙන් **18.8 බිලියන** connected IoT devices
- **2030 සඳහා ඇත්ත්තකරණය:** ආසන්න **39 බිලියන**
- මිනිසුන්ගෙන් **10 ගණනක් පමණ** වැඩි "දේ" — සහ අයිතිය

> 💡 **ඉංජිනේරු ගැන සිතුරුයි:** මුල් මූලාසම්තූති එකතු ගණනන් "device එකක්" කුමක්ද යන්න අර්ථ කරන ආකාරය වෙනස් බැවින් වෙනස් අගයක් දෙනවා. ඉලක්කම මතක තබාගන්න: **අගය මෙන්න නිමයිකරණය වන කුමක් ද? — relentless, compounding growth.**

### ඇයි මේ නම? — Kevin Ashton ගේ අදහස

Ashton ගේ ප්‍රධාන අදහස (1999):

> Computers ඒ කාලයේ **real world ගැන "data-starved"** විය — ඔවුන්ට දන්නා දේ මිනිසුන් type කළ දේ පමණයි.

එබවින්ද?

- **අතින් කරන data entry එකෙන් නිදහස්** වීම — දේම ඒවාගේම state එක sense කර වාර්තා කරයි
- **Computer එකට ප්‍රතික්‍රිය විය හැකි බවට පත් වීම** — අවසන් වශයෙන් ලෝකය "දෙන බව අසන්න, ඇසන්න, තේරුම්ගන්න"
- **Network එකම කියන කොටස** — බලය එක් smart object එකකට නොව, **මිලියන ගණන් network කළ object** වලටයි

---

## 1.3 Ubiquitous Computing (සියල්ලම පවතින computing)

**1991 — Mark Weiser:**

> *"The most profound technologies are those that disappear — they weave themselves into the fabric of everyday life until they are indistinguishable from it."*
>
> (ඉතා ගැඹුරු ක්‍රමයක් ක්‍රමයක් අතුරුදහන් වන එකයි — ඒවා ජීවිතයේ වයනා තෙත් වපටය තරහින් තම තුළටම ලියා ගනී.)

### 🟢 Simple Example: විදුලිය (Electricity)

ඔබේ කාමරය බලන්න — විදුලිය තියෙනවා. ඒත් ඔබ **එය ගැන සිතන්නේ නැහැ**. ඔබ ඒක පාලකතිකයක් ලෙසත් නොදනී. ඒක **disappear වී** ඇත.

එහිමත් **ලියීම (Writing)** එකත් එසේය — ඒක එච්ච වැඩියක් ජීවත් කරන උපකරණයක් වුණද, අප එය "technology" කියලා කියන්නේ නැහැ.

### 🔴 Key Idea

**IoT යනු Weiser ගේ අදහසේ engineering realization එකයි** — computing එක desktop එකෙන් ගලා ලෝකය පුරා දිගා වැටෙන එක.

---

## 1.4 Computing යන යුග්ධ 3ක් (Three Eras of Computing)

මෙය Computer Science students සඳහා **ඉතාමත් ප්‍රයෝජනවත්** lens එකක්. සෑම යුගයකම computers ගණන : මිනිසුන් ගණන අනුපාතය මගින් නිර්වචනය කරයි.

| යුගය | කාලය | අනුපාතය | ගුණය |
|---|---|---|---|
| **Mainframe era** | 1960s–70s | **1 computer : many people** (බහු සඳහා 1) | අතිරල, centralized, මිල අධික |
| **Personal computer era** | 1980s+ | **1 computer : 1 person** (1ට 1) | පුද්ගලික, වැඩි, PC / phone |
| **Ubiquitous / IoT era** | දැන් | **many computers : 1 person** (1ට බහු) | එකමත් සහ නොපෙනෙන |

### 🔴 Key Idea

චාපය: **අතිරල සහ බෙදාගැනීම → පුද්ගලික → එකමත් සහ නොපෙනෙන.**
**IoT යනු ඒ තෙත් යුගයට දුන් නම විය.**

### 🟢 Easy Comparison

- **Mainframe:** පාසලේ library room එකේ **එක computer** එක තිබුණා — 80 දෙනෙක් එකට queue උණ. ⏳
- **PC:** ඔබේ desk එකේ **ඔබේම computer** එක තිබුණා — ඔබට පමණයි. 🖥️
- **IoT:** ඔබ **ඔබ වටේ දේ ගණනක්** සමඟ යනවා — phone, watch, TV, fridge, doorbell, AC, car. 📱⌚📺🚗

---

# Part 2: IoT යනු කුමක්ද, සහ එය කොහොමද ක්‍රියා කරයි

## 2.1 නිශ්මත නිර්වාදය (A Precise Definition)

> ### 🔴 Internet of Things යනු:
> **sensors, software සහ connectivity යටත් කරගත් physical "things" ගණනක network එකක් බවද**, ඒවා **දත්ත රැස් කරමින්, network එක හරහා එකිනෙකා හුවමාරු කරමින්, ඒක මත ක්‍රියා කරයි** — බොහෝ විට **මිනිසුන්ගේ මැදින් කලක්සිනවරයි හෝ මුහුණදායක නැතුවම.**

### එම සෑම කොටසකටම අර්ථය

| කොටස | අර්ථය | ඇයි මෙය වැරදිටයි |
|---|---|---|
| **physical "things"** | තාත්තාන්ත, ස්පර්ෂණීය වස්ථු — pure software නොවේ | Software-only system (app එකක්) IoT **නොවේ** |
| **sensors, software, connectivity** | ඒවා **දකිය හැක (perceive), ගණනය කර හැක (compute), කතාබර කළ හැක (communicate)** | sensor එකක් තබාගැනීම පමණක් අපිසුණු — එය "බලන" කාණ්ඩයයි |
| **collect, exchange, act** | **active cycle** එකක් — එක වතාවක measurement එකක් නොවේ | එක පාරක measurement එකක් කරන දේ IoT කුමක්ද නොවේ |
| **little or no human intervention** | **autonomy** — එයයි එය බලගතු කරයි | මිනිසෙකු හැටි දක්වා යන ක්‍රියාවක් IoT නොවේ |

---

## 2.2 IoT හි අත්‍රිත අංග 7 (Seven Essential Elements)

ඔබේ නිර්වාදය **පරීක්ෂා කළ හැකි (testable)** කිරීමට, කොයිද කියන ප්‍රශ්නයට අපි මෙම අංග 7 බිඳ දමමු:

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  1. THINGS   │───►│  2. IDENTITY  │───►│  3. SENSING  │───►│ 4. CONNECT-  │
│  දේවල්       │    │  අනන්‍ය     │    │  ලෝකය මනින │    │   IVITY සම්බන්ධතා│
│  (objects)   │    │  ID          │    │  (measure)   │    │  (communi-   │
│              │    │              │    │              │    │   cate)      │
└──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
                                                                 │
                          ┌──────────────────────────────────────┘
                          ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│ 7. ACTION    │◄───│ 6. INTELLI-  │◄───│  5. DATA     │
│  ලෝකයට බලපෑම │    │  GENCE       │    │  දත්ත ගලා   │
│  (act)       │    │  තීරණ ගැනීම │    │  (flow)      │
└──────────────┘    └──────────────┘    └──────────────┘
```

| # | අංගය | ඉංග්‍රීසියෙන් | කුමක්ද |
|---|---|---|---|
| 1 | **Things** | දේවල් | සැබෑ, ස්පර්ෂණීය වඃකර |
| 2 | **Identity** | අනන්‍ය ID | එය වෙන්දෙයි කියන හඳුන්වීමක් / address එකක් |
| 3 | **Sensing** | ලෝකය මනිනවා | sensor මගින් දත්ත ලැබීම |
| 4 | **Connectivity** | කතාබර කිරීම | network එකට යාම |
| 5 | **Data** | දත්ත ගලා යාම | data එක device එකෙන් පිටතට ගොඩනගන එක |
| 6 | **Intelligence** | තීරණ ගැනීම | analyze කිරීම, තීරණ ගැනීම |
| 7 | **Action** | ලෝකය මත බලපෑම | ඇත්තටම යමක් කිරීම |

### 🔴 ඉතාමත්ම වැරදිටයි: "Network එකම කරයි"

**Connectivity + Data නොමැති උපාංගයක් = IoT නොවේ, Embedded System පමණයි.**

### 🟢 Worked Example: එය IoT ද?

ප්‍රශ්නය: **"දත්ත උපාංගයෙන් පිටතට යනවාද? ආපසු තීරණයක් ගලනවාද?"**

| උපාංගය | විස්තර | පරීක්ෂණය | ප්‍රතිඵලය |
|---|---|---|---|
| **(a) පරණ bimetallic thermostat** (ලෝහ දියණ උෂ්ණත්ව පාලකය) | උෂ්ණත්වය measure කරයි, heater on/off කරයි. **Network නැත, data loop නැත** | 3, 7 පමණයි. 4, 5, 6 (networked) නැත | ❌ **Embedded system පමණයි. IoT නොවේ** |
| **(b) Smart thermostat** (Nest වගේ) | උෂ්ණත්වය measure කරයි, phone app + cloud එකට යනවා, ඔබේ schedule ඉගෙන ගන්නවා, remote කලයන | **අංග 7 ම පවතිනවා** | ✅ **IoT නිවැරදියි** |

### 💡 Key Insight

**Hardware එක දෙකකම පෙනහැලිලා එකම ය.** IoT කරන්නේ **sensor එක හෝ actuator එක නොවේ** — **network එක සහ data loop එකයි.**

### 🟣 CS Lens (Computer Science Perspective)

*"Network එකම කරයි"* යන්නේ **distributed systems** ගැන කතාවකි. එයක් සමඟ device එකක් data share කරන මොහොතට පසු, ඔබට **classical distributed problems ඔක්කොම** ලැබේ:

- **Naming and identity** (නම් දීම / අනන්‍යතාවය)
- **Unreliable links** (විශ්වාසදායක නොවන links)
- **Latency** (ප්‍රමාණික කාලය)
- **Consistency** (එකම දත්ත ගැන තාත්තාන්ත තීරණ)
- **Security** (ආරක්ෂාව)

> 🎓 මුළු මේ කොර්සම **ඉතා මිල අඩු, කුඩා hardware මත මේ ගැටලු පාලනය කිරීම** ගැනයි.

---

## 2.3 Smart "Thing" එකක ගෘහය (Anatomy)

ගෝලීය network එකෙන් **එක් device එකකට** zoom in කරමු. පොඩි brain එකක් වටේ **හැකියාව 6ක්** තිබෙනවා:

```
                    ┌───────────┐
                    │   POWER   │  ← සාමාන්‍යයෙන් battery
                    └─────┬─────┘
        ┌───────────┐    │    ┌───────────┐
        │  SENSING  │    │    │ ACTUATION │
        │ ලෝකය මනින │    │    │ යමක්   │
        └─────┬─────┘    │    │ කරයි     │
              │          │    └─────┬─────┘
        ┌─────┴─────┐    │          │
        │ IDENTITY  │    │    ┌─────┴─────┐
        │ unique ID │    │    │CONNECTIVITY│
        └─────┬─────┘    │    │ radio/    │
              │          │    │ network   │
        ┌─────┴──────────┴────┴─────┬─────┐
        │      PROCESSING           │     │
        │   තාලික ලෝජික් ධාවනය  │     │
        │      THE DEVICE           │     │
        │   (a tiny computer)       │     │
        └───────────────────────────┴─────┘
```

| # | හැකියාව | ඉංග්‍රීසියෙන් | විස්තර |
|---|---|---|---|
| 1 | **Sensing** | ලෝකය මනිනවා | Physical world එක පිළිබඳ මත කරයි |
| 2 | **Identity** | අනන්‍ය address | එය අනිත් ඒවාට වෙනස් කර හැකි ID එකක් |
| 3 | **Processing** | තාලිකයෙන් ලෝජික් ධාවනය | microcontroller එක device එකේදීම තීරණ ගන්නවා |
| 4 | **Connectivity** | radio / network interface | Wi-Fi, BLE, LoRa, cellular… |
| 5 | **Actuation** | භෞතික දෙයක් කරයි | Motor, relay, servo ආදි |
| 6 | **Power** | ශක්ති මූලාසම්තුව | බොහෝ විට **battery** |

### 🔴 Key Idea: "Shrunken laptop එකක් නොවේ!"

Smart device එකක් **කුඩා කරන ලැප්ටෝප් එකක් නොවේ**. එය **තද්දි යටතීම් යටත සිදුගන්නාදී සමතුලයක් (balancing act):**

- 🔋 **ඉතා අඩු Power** — වසර ගණනක් battery එකකින්
- 🧠 **ඉතා අඩු Memory** (KB කිහිපයක්, GB නොවේ)
| ⚙️ **ඉතා අඩු Compute**
- 💰 **ඉතා අඩු Cost** — ඔබ ඒවා **දිය දහසක් හෝ මිලියන ගණනක්** deploy කරයි

> 🎓 **ඉතාමත්ම වැරදිටයි:** ඉතාමත් මිල අඩු, කුඩා, ඉබ්බීම අඩු පරිගණකයකින් **ප්‍රයෝජනවත් හැසිරීමක් ගන්නට සිටියේ කෙසේද** යන්න තමයි **IoT engineering යන නිශ්මත කූලක්**. Week 4–5 වලදී ඔබ **මේ සීමාවෙන් ජීවත් වේ**.

---

## 2.4 IoT ක්‍රියා කරන ආකාරය: **The Loop**

දත්තයක් **එක** පරාවක් ගමන් කරන ආකාරය බලමු:

```
   ┌──────┐   ┌───────┐   ┌─────────┐   ┌──────┐
   │ 1.   │──►│ 2.    │──►│  3.     │──►│ 4.   │
   │SENSE │   │CONNECT│   │ PROCESS │   │ ACT  │
   │ලෝකය │   │දත්ත  │   │තීරණය │   │ලෝකය│
   │කිරීම│   │ යැවීම│   │ ගැනීම│   │වෙනස්│
   └──────┘   └───────┘   └─────────┘   └───┬──┘
      ▲        network    edge/cloud          │
      │                        ▲              │
      │        FEEDBACK         └──────────────┘
      └────────────── බලපෑම නැවත මනිනු ලැබේ
                  (closed loop)
```

| පියවර | නම | කවදාද? |
|---|---|---|
| 1 | **Sense** | ලෝකය කියවීම — sensor එක මත කරයි |
| 2 | **Connect** | network එක මගින් දත්ත යැවීම |
| 3 | **Process** | තීරණය — **Edge** (device එකේදීම) හෝ **Cloud** එකේදීම |
| 4 | **Act** | ලෝකය වෙනස් කිරීම (actuator) |

### 🔴 ඉතාමත් වැරදිටයි: **Feedback එක (වඩාත්ම වැරදිටයි)**

**Sense → connect → process → act**, ඉන්පසු ප්‍රතිඵලය **නැවතත් sense කරනු ලැබේ**.

මේක **one-way reading** එකක් නොවේ — එය **loop එකක්** බවට පත් කර **ලෝකය ස්වයංක්‍රීයවම පාලනය කිරීමට** හැකි වේ. මේ අර්ථයෙන් **මිනිසෙකුගේ ඇඟ ඕනු නොවේ**.

### 🟢 Easy Example: Smart Thermostat Loop

| පියවර | කරන දේ |
|---|---|
| 1. **Sense** | Thermostat එක උෂ්ණත්වය **19°C** බව කියවයි |
| 2. **Connect** | ඒක phone app එකට + cloud එකට යනවා |
| 3. **Process** | Cloud එකේ AI: *"ඔබ නිදින නිදාගන්නවා, 21°C නම් හොඳයි"* → **ඉලක්කය = 21°C** |
| 4. **Act** | Heater ON (උණුසුම දෙයි) |
| ↺ **Feedback** | 5 මිනිත්තුවකට උෂ්ණත්වය **21.2°C** බවට නැගේ → Heater OFF |

🔁 **Loop එක closed කරන ලදී.** මිනිසෙකු ඒකට ඇතුළු නොවුණුයි.

> 📅 Week 2 දී අපි මේ **loop එක layer by layer විවෘධ කරයි**.

---

## 2.5 ඇයි දැන්ද? — Enabling Forces (යතුරුතු කළ බලයන්)

Vision එක **සන්ධානගත බවට** තිබුණි. IoT අනුගමනය කරන්නේ **ඉතා කෙටි කාලයකදි** ඇයි?

**එක බිඳුමක් නොවේ — බහු තාක්ෂණික චත්‍ර එකට එකතු වුණු එකයි!**

| බලය | විස්තර | කළ දේ |
|---|---|---|
| 💰 **මිලගත sensors** | **MEMS fabrication** sensor එකක ප්‍රතිලෝභය (cost) සහ ප්‍රමාණය (size) ගොඩකර බිඳ දැමීය | sensor එකක් **ඩොලර් ගණනක්** නොවේ, **සහට ගණනක් (cents)** |
| 🔋 **මිලගත low-power chips** | සහක්ෂීය microcontrollers | කිසි සහට ගණනක microcontroller එකක් — **වසර ගණනක් battery එකකින්** |
| 📶 **පුරාලිත wireless** | Wi-Fi, cellular, low-power radios (BLE, LoRa) | ගෙදර තුළම, නගරය පුරාම connectivity කොහේ වත් තිබේ |
| ☁️ **Cloud computing** | කැගිල්ලකින් කලත් storage සහ compute | සීමාකමක් නොවන, **පැයට කිරීම (rent by the hour)** |
| 🤖 **Big data & ML** | සංඛ්‍යානයක දත්තය තීරණ වෙන්න | raw ගලන දත්ත → **යෝග්‍ය තීරණ** |
| 📱 **Smartphone economies of scale** | ලොාව පුරා ජනපති නිෂ්පාදනය | radios, sensors, batteries **ඉතාමත් මිල අඩු කළේ** |
| 🌐 **සාධාර ඇති ලිපින** | **IPv6** | එක්කෝපයකට **එක් දේකට** අනන්‍ය address එකක් ලබාදීම |
| 🛠️ **මිලගත hardware** | Arduino, Raspberry Pi, SoC | **මේවා ඕනෑම කෙනෙකුට** ලබාගත හැක |

### 🔴 Key Idea

**IoT යනු එක නිර්මාණයක් නොවේ — එය බොහෝ trends එකට එකතු වීමකි.**
අදහස **සන්ධාන ගණනක්** ඔබේ **ආර්ථිකය ඒකට එන්න බලඏරින්** බව ඔබ ඇසුමින් ඉඳුම්.

---

# Part 3: ලෝකයේ IoT සහ එහි අභියෝග

## 3.1 IoT ඇයි වැරදිටයි? — අගය මතු වන ඉතිරි

IoT පුරාණ, නිශ්මත ආකාරයකින් අගයක් නිර්මාණය කරයි:

| අගයේ ආකාරය | අර්ථය | Easy Example |
|---|---|---|
| 👁️ **Monitoring (පරීක්ෂිතභාවය)** | පෙර නොදැක තිබුණු දේ දැන් දකින එක | කියන්නේ ඔබට කතුලේ තිබුණු පුද්ගලයෙකුගේ කණ්ඩනය (heart rate) දැනගන්න පුළුවන් ද? |
| ⚡ **Efficiency (කාර්යක්ෂමතාව)** | energy, water, කාලය, ද්‍රව්‍ය අපතිතිය කඩවීම | Smart meter එකක් — කොල්ල ඉතිරි පැය ගණනක් කඩවයි |
| 🤖 **Automation (ස්වයංක්‍රීයකරණය)** | loop එක වැහැමිලා පද්ධතියටම ක්‍රියා කරන්න දීම | නිදින රාත්‍රියේ auto-ON, හැටි නැති නම් auto-OFF AC |
| 🔮 **Prediction (පුරෝකථනය)** | අනතුර ඇති වීමට **පෙර** හඳුනාගැනීම | **Predictive maintenance** — bearing එක කඩකන්නට පෙරම අනාවත්තුව කරනවා |
| 💰 **New business models** | භාණ්ඩයක් service එකක් ලෙස විකුණන එක | **"Power by the hour"** — bulb එකක් ගණන් නොකර පැයට ගෙවන්න |
| 🎯 **Better decisions** | අනුමානය දත්ත වලින් ප්‍රතිංචාර කිරීම | අලුත් commodity ගණනන් ගැන "ඇත්තටම ඒක ගොඩනගයි ද?" යන්න දත්ත අනුව තීරණය |

> 🔴 **"You can't manage what you can't measure"** — McKinsey ඇගයීමට අනුව, IoT **2030 වැන්දට අගයක් $5.5 – 12.6 ට්‍රිලියනයක්** නිර්මාණය කළ හැකිය.

---

### 🟢 Worked Example: **එක Scenario එකක අගය**

**තත්ත්තාසථයක යන්ත්‍රයකට (motor) මිලගත vibration sensor එකක් එකතු කරමු.**

```
පියවර │ අගයේ ආකාරය   │ කුමද?
────────┼────────────────┼──────────────────────────────────────
  1    │  Monitoring     │ Engineers ට දැන් remote වශයෙන් motor එකේ
       │                 │ ගුණය දකින්න පුළුවන්
  2    │  Prediction     │ Vibration pattern එක ඉහළට ගියොත්
       │                 │ ⚠️ bearing එක ප්‍රතිණාවදයි කියා අනාවත්තු වේ
  3    │  Automation     │ ස්වයංක්‍රීයව වැඩකරුවෝ (work order)
       │                 │ ලියමින් පවතී
  4    │  ✅ VALUE       │ Bearing එක **planned downtime** එකේදී
       │                 │ ප්‍රතිචාරණය කරයි — **මිල අධික,
       │                 │ සැපිරුම් නොහැති stoppage** එකක් නොවේ!
```

### 💡 Key Insight

**එක් sensor එකක් + data loop එකක් = සහචිත, මිල අඩු නියම් ක්‍රියාවක් භාවිතය කරයි.**
මේක තමයි **මුළු IoT value story එකම කුඩා කැටිකරණයක්.**

---

## 3.2 යොදුක්ත ක්ෂේත්‍ර (Application Domains)

IoT යනු **horizontal** — එය එක ක්ෂේත්‍රයක් නොවේ, **සියලු ක්ෂේත්‍ර මත ඇති හැකියාවක් (capability)** බවට පත් කරයි.

```
        ┌───────────────────────────────────────┐
        │  එකම loop: sense → connect → process → act  │
        │  එකම building blocks                    │
        └───────────────────────────────────────┘
            ▲          ▲        ▲        ▲      ▲
            │          │        │        │      │
   ┌────────┴──┐ ┌─────┴───┐ ┌──┴─────┐ ┌┴─────┐ ┌┴───────┐
   │Smart Home │ │Wearables│ │Smart   │ │Agri- │ │Indus-  │
   │& Wearables│ │& Health │ │Cities  │ │culture│ │trial   │
   └───────────┘ └─────────┘ └────────┘ └──────┘ └────────┘
                                        ┌────────┐ ┌────────┐
                                        │Health- │ │Energy &│
                                        │care    │ │Transport│
                                        └────────┘ └────────┘
```

### 🟢 Easy Examples එක එකක් පන්තියක්

| ක්ෂේත්‍රය | භාවිත උදාහරණ |
|---|---|
| 🏠 **Smart Homes & Wearables** | Bill කඩවන thermostats, smart locks & cameras, voice assistants (Alexa/Siri), tariff අනුව යොදන උපකරණ |
| ⌚ **Wearables & Health** | Step/sleep/heart tracking, ECG & glucose, **fall detection** — ජීවිත බේරාගත් අංක |
| 🏙️ **Smart Cities** | Smart parking, adaptive traffic signals, ඇඳුම් නැති වුණුත් අඳුරු වන street lights, air-quality sensing |
| 🌾 **Precision Agriculture** | Soil-moisture මගින් ජල පුරවීම, livestock tracking, microclimate sensing, survey drones |
| 🏭 **Industrial IoT (IIoT)** | Industry 4.0 එකේ **backbone**, predictive maintenance, condition monitoring, **digital twins** |
| 🏥 **Healthcare** | රොහොතුන් ගෙදර ඉඳන් remote monitoring, smart pumps/inhalers/implants, medication reminders |

### 🎓 ප්‍රතිඵල

> **එකම loop** — sense, connect, process, act — භාවිත කරනවා: **බෝග, ගමන් කරන පුද්ගලයා, රෝගීන් සහ යන්ත්‍ර**.
> එය **එක පාරක් ඉගෙන ගන්න** — **ඕනෑම තැනක යොදන්න** පුළුවන්.

> 📅 Week 14 දී මේ **ක්ෂේත්‍රවලට සම්පූර්ණ case studies** ලබා දේ.

---

## 3.3 අභියෝග (Challenges) — අවංක පැතිපෙන

IoT බලගතු ය — නමුත් **ඇත්තටම අභියෝගගතයි**:

| අභියෝගය | ගැටලුව | කුමක් නිසාද? | කුමක් ඉගෙන ගන්නේද |
|---|---|---|---|
| 🔐 **Security (ආරක්ෂාව)** | බිලියනගොණක **මිලගත, update කිරීමට අත්රෙදු** උපාංග = **විශාල attack surface** | ඔබ ඒවා "වැටල්ලා" patch කරන්නේ නැත | **Week 12** |
| 🕵️ **Privacy (රහස්‍යභාවය)** | sensors **මිනිසුන් සහ තැන් ගැන සංවේදී data** එකතු කරයි | කවුරුද ඒක track කරනවද? | **Week 12** |
| 🔀 **Interoperability (අනුයෝගතාවය)** | **බොහෝ තරඟයට පවතින standards සහ protocols** එකට ක්‍රියා කළ යුතුයි | Vendor A ගේ device, Vendor B ගේ cloud | **Week 7–9** |
| 📈 **Scale (පරිමාණය)** | දහස් ගණනක් devices **provision, monitor, update** කිරීම | Manual ක්‍රම වැඩ කරන්නේ නැත | **Week 10** |
| 🔋 **Power (බලය)** | උපාංග ගොඩකඊ **වසර ගණනක්** battery එකකින් යන යුතුයි | Energy harvesting / duty cycling ඕන | **Week 5–7** |
| 🌊 **Data deluge (දත්ත ගඟට)** | අනරාධ ගලන දත්තයක් **ප්‍රයෝජනවත්, විශ්වාසදායක** තොරතුරු බවට | Storage + processing cost | **Week 10** |

### 🔴 ඉතාමත් වැරදිටයි

> **IoT අගය්‍ය කරන ගුණ** — බොහෝ මිලගත උපාංග, එකමත් තැන, සෑම විටම connected — **ඒකමයි security, privacy සහ scale ඉතාමත් අභියෝගගත කරයි.**
> **අගයද අභියෝගයද — දෙකම එකම මුලදයින් ඇත.** (Value and difficulty share the same root.)

---

# 🔑 ප්‍රධාන අවබෝධ (Key Takeaways)

| # | අවබෝධය |
|---|---|
| **1** | **IoT physical සහ digital ලෝක වටවා.** දේවල් sense කරයි, connect කරයි, process කරයි, act කරයි — **බොහෝ විට මිනිසෙකුගේ මැදින් නොමැතුවම.** |
| **2** | **අදහස සන්ධානගතයි** (ubiquitous computing 1991; නම 1999) — නමුත් sensors, connectivity, cloud මිලගත වූ **පසු** ප්‍රායෝගික විය. |
| **3** | **අංග 7ක්** IoT නිර්වාදය කරයි. **Network එක සහ data loop එක** IoT ව vs plain embedded system අතර වෙනස. |
| **4** | **Smart thing එකක් constrained computer එකක්** — shrunken laptop එකක් නොවේ. Sensing, compute, radio, power — tight cost limits යටත balance කරයි. |
| **5** | IoT **efficiency, decisions, automation, safety, sustainability, new models** හරහා අගය නිර්මාණය කරයි — නමුත් **security, privacy, scale** ගැඹුරු අභියෝග මතු පවතී. |

---

# 💡 IoT අගයේ 6 ඉණ්ඩ (6 Value Levers)

කිසිදුක් සාර්ථක IoT deployment එකක් **මේ 6න් එකක් හෝ කිහිපයක්** අල්ලයි:

| Lever | උදාහරණ |
|---|---|
| 🎯 **Operational efficiency** | predictive maintenance, asset tracking, automation |
| 📊 **Better decisions** | real-time data & analytics → guesswork ප්‍රතිංචාරය |
| 💵 **New revenue models** | product-as-a-service, usage-based pricing |
| 😊 **Enhanced experience** | personalisation, convenience, responsiveness |
| 🛡️ **Safety & risk reduction** | continuous monitoring, early warning |
| 🌱 **Sustainability** | energy, water, materials optimise කිරීම |

> 💡 **ඕනෑම IoT project එකක් සඳහා මේ ප්‍රශ්නය අසන්න:** *"මේක මොන lever එකද pull කරන්නේ?"*
> **එකක් නම් නොකළ නම්, ඒකට ඇත්තටම නිර්තාපනය කිරීමට හේතුවක් නැත.**

### අගය ගත්තේ කාටද?

| ප්‍රධානිය | අගය | උදාහරණ |
|---|---|---|
| 👤 **Individuals** | පහසුතාවය, පුද්ගලික සෞඛ්‍ය තොරතුරු, ආරක්ෂාව, මුදල් ඉතිරි කිරීම | smartwatch, thermostat, camera |
| 🏢 **Business & Industry** | efficiency, නව revenue, data-driven decisions, automation | predictive factory, logistics |
| 🏛️ **Society & Government** | ජීවනීය ගම්, sustainability, පොදු ආරක්ෂාව, healthcare | smart grids, traffic, environment |

> 🔴 **හොඳම IoT solutions එකටත් වඩා එකකට වඩා මට්ටමක අගයක් නිර්මාණය කරයි.**

---

# 📝 ස්වයං පරීක්ෂණ ප්‍රශ්න (Self-Check)

පහත ප්‍රශ්න **පුරවන්න** — පසුව පිළිතුරු **වෙනම** බත්‍රයේ තිබේ, එබැවින් ඔබට **නිර්තාකාරීව පරීක්ෂා කළ හැක**.

### ❓ ප්‍රශ්න

| # | ප්‍රශ්නය |
|---|---|
| **Q1** | IoT එක ගැන **එක වාක්‍ය නිර්වාදයක්** දෙන්න, ඉන්පසු ඔබේ නිර්වාදයේ එක්තරය එකක් එකක අර්ථය කිරීම |
| **Q2** | **ubiquitous computing** යනු ඔබේ වචනවලින් කුමක්ද? එය IoT ගේ "ප්‍රතිප්‍රෝපක බීජය" ඇයි? |
| **Q3** | මේ milestone 3 **නිවැරදි අනුපිළිවෙලට** තබන්න: Kevin Ashton ඡන්දය; CMU drinks machine; Mark Weiser ගේ අදහස. එක් එකකට එකට කුමක් දුන්නේද? |
| **Q4** | "Computing යුග 3" (many:one, one:one, one:many) පැහැදිලි කරන්න, අද **කුමක්ද** ඉන්නේ කියන්න |
| **Q5** | IoT පද්ධතියක **අත්‍රිත අංග 7** ලියන්න |
| **Q6** | ඔබේ යාච්ඤියේ පරණ thermostat එකක් උෂ්ණත්වය measure කර heater එක on කරයි. **එය IoT ද?** අංග 7 test එක මගින් justify කරන්න |
| **Q7** | Smart "thing" එකක ඇති **හැකියාව 6** ලියන්න |
| **Q8** | **"A smart device is not a shrunken laptop"** යන ප්‍රකාශය පැහැදිලි කරන්න. එය **ඇයි වැරදිටයි?** |
| **Q9** | IoT loop එක **draw** කරලා / ලියා විස්තර කරන්න — පියවර 4 කලින්ම නම් + feedback path එක |
| **Q10** | IoT vision එක සන්ධානගතයි. **ඇයි ඉතිරි කාලයේද?** ඉතාමත් තුනක් කිරීම |
| **Q11** | IoT අගයක් නිර්මාණය කරන **ආකාරය 4ක්** ලියන්න, එක් එකට එක පේළියක උදාහරණයක් සමඟ |
| **Q12** | **ඇයි security, privacy සහ scale** IoT සඳහා එතරම අමාරු ගැටලුවක්ද?** ඔබේ පිළිතුර IoT අගය වන දේ සමඟ යා කරන්න |

---

# ✅ පිළිතුරු (Self-Check Answers)

<details open>
<summary><b>A1. IoT නිර්වාදය</b></summary>

**IoT යනු sensors, software සහ connectivity යටත් කරගත් physical "things" ගණනක network එකක් බවද, ඒවා දත්ත රැස් කරමින්, network එක හරහා එකිනෙකා හුවමාරු කරමින් ඒක මත ක්‍රියා කරයි — බොහෝ විට මිනිසුන්ගේ මැදින් කලක්සිනවරයි හෝ මුහුණදායක නැතුවම.**

| එක් එක් කොටස | අර්ථය |
|---|---|
| physical things | pure software නොවේ, සැබෑ දේවල් |
| sensors/software/connectivity | perceive, compute, communicate කරයි |
| collect/exchange/act | active cycle එකක් |
| little human intervention | autonomy |
</details>

<details open>
<summary><b>A2. Ubiquitous computing</b></summary>

Computers **පසුබිමට ගිය යුතුය, ඔබගේ desk එක මත ඉඳගෙන නොසිට සියල්ලත් තැනක තිබිය යුතුය** යන අදහස. එය IoT ගේ බීජය ඇයි? IoT යනු ඒකමයි — computing එක ජීවිතයේ දේවල් සහ පරිසරය තුළට ප්‍රසාරණය වීම.
</details>

<details open>
<summary><b>A3. Milestones අනුපිළිවෙල</b></summary>

1. **1982** — CMU drinks machine: ආරම්භක connected "thing" එකක්, එයට එකේ දේවල් කියන්න පුළුවන්.
2. **1991** — Mark Weiser ගේ ubiquitous computing අදහස: මතරණා කරන ප්‍රධාන අදහස.
3. **1999** — Kevin Ashton **"Internet of Things"** යන ඡන්දය භාවිත කළේ, ක්ෂේත්‍රයට නම ලබා දුන්නේ.
</details>

<details open>
<summary><b>A4. Computing යුග 3</b></summary>

- **Mainframe era** = many:one (බහු දෙනෙක් එක් ලොකු computer එකක් බෙදාගන්නවා)
- **PC era** = one:one (එක් අයෙකුට එක් computer එකක්)
- **Ubiquitous era** = one:many (එක් අයෙකුට බොහෝ devices)

**දැන් ඔබ one:many era එකේ ඉන්නවා — ඒක IoT era එකයි.**
</details>

<details open>
<summary><b>A5. අංග 7</b></summary>

**Things, Identity, Sensing, Connectivity, Data, Intelligence, Action** — මේ **7 මම** ඉන්නවා නම් ඒක IoT නිවැරදියි.
</details>

<details open>
<summary><b>A6. පරණ thermostat එක IoT ද?</b></summary>

**නොවේ.** එය embedded system එකක් පමණයි.

එය sense කරයි සහ act කරයි, නමුත්:
- ❌ connectivity නැත
- ❌ data loop එකක් නැත (උපාංගයෙන් කිසිවක් එකට යන්නේ නැත)
- ❌ network කළ intelligence එකක් නැත (දුරස්ථ තීරණයක් ආපුසුණු නැත)

එබැවින් ඒක **අංග 7 test එක අපාහරණය කරයි.** **Network එක තමයි** ඒක IoT කරන්නේ.
</details>

<details open>
<summary><b>A7. හැකියාව 6</b></summary>

**Sensing, Identity, Processing, Connectivity, Actuation, Power**
</details>

<details open>
<summary><b>A8. "Shrunken laptop එකක් නොවේ"</b></summary>

එයින් අදහම් කරන්නේ smart device එකක් **කුඩා general-purpose computer එකක් නොවේ** කියලයි — එය power, memory, compute, cost යටත **ඉතාමත් මුල් සීමා** තුළ ධාවනය කරයි, සහ **ඉතාමත් විශාල ගණනක්** වියෙක් දෙනවා.

**එය වැරදිටයි** මොකද — ඒ සීමාවන් සඳහා engineering කිරීම, unlimited resources ඇති server එකකට software ලියන ක්‍රමයට වඩා **වෙනස් ක්ෂයක්**. එය මේ කොර්සමේ **ඉතිරි කොටස මුළුමනින්ම** shape කරයි.
</details>

<details open>
<summary><b>A9. The Loop</b></summary>

**Sense** (ලෝකය කියවීම) → **Connect** (දත්ත යැවීම) → **Process** (තීරණය — edge හෝ cloud එකේදී) → **Act** (ලෝකය වෙනස් කිරීම) → **Feedback**: බලපෑම **නැවතත් sense කරනු ලැබීම** — loop එක වැහැමිලා.
</details>

<details open>
<summary><b>A10. ඇයි දැන්ද?</b></summary>

මේවායින් **ඕනෑම තුනක්**:

1. මිලගත **MEMS sensors**
2. මිලගත **low-power microcontrollers**
3. පුරාලිත **wireless connectivity**
4. **කැගිල්ලක** storage සහ compute
5. **Big data සහ machine learning** tools
6. **Smartphone-driven economies of scale**

> 🎓 අදහස **ආර්ථිකය ඒකට එන්න බලඏරින්** බව ඇසුමින් ඉඳුම්.
</details>

<details open>
<summary><b>A11. අගයක් නිර්මාණය කරන ආකාරය 4ක්</b></summary>

| ආකාරය | උදාහරණ |
|---|---|
| 👁️ **Monitoring** | කියන්නේ remote pump එකක ගුණය දකින්න පුළුවන් |
| ⚡ **Efficiency** | energy / water waste කඩවීම |
| 🤖 **Automation** | control loop එකක් ස්වයංක්‍රීයව close කිරීම |
| 🔮 **Prediction** | bearing එක කඩන්නට **පෙර** අනාවත්තු කිරීම |
| 💰 **New business models** | "power by the hour" විකුණනවා |
| 🎯 **Better decisions** | guesswork එක data වලින් ප්‍රතිංචාරතාගමනය කිරීම |
</details>

<details open>
<summary><b>A12. ඇයි Security/Privacy/Scale අමාරුද?</b></summary>

**මොකද IoT අගය්‍ය කරන ගුණයම ඒවාට අමාරු කරයි.** ඒවා — **බොහෝ, මිලගත, එකමත් තැන, සෑම විටම connected** උපාංග — යනවා.

- බොහෝ මිලගත, **අඩුවින් update කරන** උපාංග = **විශාල attack surface**
- **පුරාලිත sensing** = මිනිසුන් ගැන **පුරාලිත data**
- ලොකු ගම්ම **අභියෝගගත ලෙස** provision, monitor සහ update කිරීමට අමාරුයි

> 🔴 **අගය සහ අභියෝගය එකම මුලදයින් ඇත.**
</details>

---

# 🧠 ඔබට දැනටමත්ම තේරන "උපාංග" ගණනන් කරන්න (Reflect Task)

> 📅 **ඔබගේ ප්‍රස්ථරය වටේ ඇති connected devices ගණනන් කරන්න.**

එයින් පසු එක් එක් එක සඳහා:

1. එය **මොනවද sense කරන්නේ?**
2. ඒ **දත්තය කරයි?**
3. එය connected ද? **කොහොමද?**

### 🟢 Example Answer Table

| උපාංගය | මොනවද sense කරන්නේ? | එය connected ද? | දත්තය කරයි? |
|---|---|---|---|
| 📱 Phone | location, accelerometer | ✅ (4G/WiFi/cloud) | cloud එකට sync කරයි |
| ⌚ Smartwatch | heart rate, steps | ✅ | phone එකට යනවා |
| 🚗 Car | speed, engine temp, GPS | ✅ (OBD/GPS) | mechanic ට alerts යනවා |
| 🔌 Smart plug | power consumption | ✅ (Wi-Fi) | app එකේ usage පෙන්වයි |
| 🚪 Video doorbell | motion, face | ✅ (Wi-Fi) | phone එකට මුල් පරය නිශ්ශබ්දය |

---

# 📅 ඊළඟ සතිය — Week 2: IoT System Architecture & Building Blocks

> 📅 **Week 2** දී අපි **"sense → connect → process → act"** loop එක විවෘධ කරමු, ඒකේ තාත්තාන්ත කොටස්:
> - **Devices** (උපාංග)
> - **Gateways** (දොරටවල්)
> - **The Edge** (දුරකථන පැත්ත)
> - **The Cloud** (බලාගැනීම්)
> - **End-to-end data flow** (අවසානයේ දක්වා දත්ත ගලා යාම)

---

# 📊 ඇසිල්ලට (Assessment)

| ඇසිල්ල | සතිය | බර |
|---|---|---|
| Quiz 1 | Week 4 | 7.5% |
| Quiz 2 | Week 8 | 7.5% |
| **Mid-Term** | Week 12 | **15%** |
| | | *(මේ සතියේ material එක fair game)* |
