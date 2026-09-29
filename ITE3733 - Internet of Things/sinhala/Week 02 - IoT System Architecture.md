# Week 02 — IoT System Architecture & Building Blocks (පද්ධති ගෘහය සහ ගොඩකරුණු)

> **කොර්ස:** ITE3733 — Internet of Things
> **මූලික දත්ත:** Week 2 – Lecture Note.pdf, Week 2 – Building Blocks & End-to-End Data Flow.pdf
> ඊට පෙර **Week 1** දී අපි "ඇයි IoT හදන්නේ?" කියලා දැනුම්දුම් ලබුණා. මේ සතියේ **ඒ architecture එක විවෘධ කරමු**.

---

## 🎯 මෙම සතියේ අරමුණු ලකුණු

| # | අරමුණු ලකුණ |
|---|---|
| 1 | IoT පද්ධතියක **layered architecture එක** විස්තර කිරීම |
| 2 | **devices, sensors, actuators, gateways, edge, cloud** හි භේදය |
| 3 | **දත්තය ඉහළට යන** ආකාරය සහ **control පහළට යන** ආකාරය |
| 4 | **Processing කොතනද?** — edge ද, cloud ද — යන්න තීරණ ගැන තර්ක කිරීම |

### 🗺️ ඔබ ඉන්නේ කොතනද?

```
┌─────────────────────────────────────────────────────────┐
│  Application & Intelligence                    Week 11,13,14│
├─────────────────────────────────────────────────────────┤
│  Cloud & Data                                 Week 10      │
├─────────────────────────────────────────────────────────┤
│  Connectivity & Networking                    Week 6–9     │
├─────────────────────────────────────────────────────────┤
│  The Device                                   Week 2–5     │
└─────────────────────────────────────────────────────────┘
   ▶ ඔබ මෙහි — Week 2 යනු **සියලුම layers වැටගැනීමේ architecture එකයි**
   Week 3 සිට අපි device එකට ඇතුළට බසිමු
```

---

# Part 1: Architecture එක

## 1.1 Vision එකෙන් System එකට

**Week 1:** `sense → connect → process → act` — මේක **ඉතා ඉහළ මට්ටමේ (high-level) අදහසක්** පමණයි.

**Week 2:** අපි ඒ loop එක **විවෘධ කරමු** — එක් එක් පියවර ඇතුළේ තාත්තාන්ත engineering බලමු.

> 🎯 මෙම සතියේ අරමුණ: **තනි component එකක් ගැන නොහොත් නිර්මාණය නොකරමු.** අපි පසුක සති සියල්ල ගොඩ බඳන **මුළු සංජ්ලේභය (mental map) එකක්** තනය කරමු.

---

## 1.2 🧅 Layering ක්‍රමය — ඉතාමත් වැරදිටයි

ලොකු පද්ධතියක් තේරුම්ගැනීමට **තට්ටු කොටස් වලට බෙදාගැනීම** — ඔබ දැනටමත්ම මේක දන්නවා: **Networking stack** (physical, link, network, transport, application). IoT **හරියටමම** එකම අදහස භාවිත කරයි.

### Layer එකක කාර්යය

```
┌─────────────────────────────────────────┐
│  Layer N  ← පිටතට clean service එකක් ලබා දෙයි        │
│  ┌───────────────────────────────────┐  │
│  │  Layer N-1                         │  │
│  │  ┌─────────────────────────────┐  │  │
│  │  │  Layer N-2                   │  │  │
│  │  │   (මේ ස්ථරයේ අපි දන්නේ නැත) │  │  │
│  │  └─────────────────────────────┘  │  │
│  └───────────────────────────────────┘  │
└─────────────────────────────────────────┘
   එක් එක් කොටස එකම කාර්යයක් කරයි,
   ඉහළ ස්ථරයට clean service එකක් ලබා දෙයි,
   එයින් තම ඇතුළේ messy දේ සැඟවීයි (hides)
```

### 🟣 CS Lens

**Layered model එක = hardware + software සඳහා යොදන Separation of Concerns.**

🟢 **Easy Analogy:**
- **Dashboard එක ලියන කෙනාට** ඒ sensor එක කුමන radio එකද කියන්න **ඕනු නැහැ**.
- **Web developer ට** Ethernet frames කොහොමද wire එකට clock කරනවද කියන්න **ඕනු නැහැ**.

> 🎓 **මේක තමයි ලොකු IoT පද්ධති "වෙන් වෙන් teams වලින් ගොඩගැනීමට" ඉඩ දෙන්නේ.**

---

## 1.3 🔴 විශාල චිත්‍රය: Layered View එක

මේක තමයි **ඉතාමත්ම ප්‍රයෝජනවත් model එක.**

```
    ┌───────────────────────────────────────────────┐
    │         APPLICATION                           │
    │   dashboards, business logic, user apps        │  ▲
    ├───────────────────────────────────────────────┤  │ CONTROL
    │      PROCESSING  (edge + cloud)                │  │ flows
    │   storage, analytics, ML, device management    │  ▼ DOWN
    ├───────────────────────────────────────────────┤
    │      NETWORK / CONNECTIVITY                   │  ▲
    │   protocols, gateways, the internet           │  │ DATA
    ├───────────────────────────────────────────────┤  │ flows
    │      PERCEPTION / DEVICE                      │  ▼ UP
    │   sensors, actuators, microcontrollers        │
    └───────────────────────────────────────────────┘
```

### 🔴 Key Idea — **මේක තමයි ඔබට මතක තබාගන්න ඕන එකම වාක්‍යය**

> ## 🟢 DATA UP ↑ — CONTROL DOWN ↓
> **ඉහළට දත්ත, පහළට control.**
>
> IoT architecture ගැන ඔබට **එකම වාක්‍යයක් මතක තබන්නේ** නම්, ඒක මේකයි.

### මේක කොහොමද ක්‍රියා කරයි?

- **Raw measurements** → පහළ තුළ (physical world) උපත් වී, **ඉහළට** නැගේ.
- එක්තරයකට එක්තරයකම එය **වඩාත්ම refine සහ meaningful** වේ.
- **Decisions** → ඉහළ ස්ථරයේදී ගන්නා ලද, **commands ලෙස පහළට** යනවා.
- අවසානයේ **ලෝකය වෙනස් කළ හැකි යන්ත්‍රයකට** (actuator) ලැබේ.

> **මේ ද්විදිශ චලිතය (data ↑, control ↓) තමයි IoT පද්ධතිය ඇත්තටම ක්‍රියා කරන ආකාරය.**

---

## 1.4 උත්ප්‍රම යොදුක්ත Models

**කොච්චර layers ද?** එකක් පමණක්!

⚠️ **තත්‍යය:** කිසිදු **නිල තරම්ක ප්‍රමිති නැහැ** — විවිධ ආයතන වෙනස් ලෙස stack එක කඩයි.

### Model A: 3-Layer Model (පරණ academic view)

```
┌──────────────────────────────┐
│   APPLICATION               │  → services & user ට ලබාදෙනවා
├──────────────────────────────┤
│   NETWORK                    │  → දත්ත transmit සහ route කරයි
├──────────────────────────────┤
│   PERCEPTION                 │  → ලෝකය sense කරයි (සහ act කරයි)
└──────────────────────────────┘
```

### Model B: 5-Layer Model (සැබෑ deployments සඳහා වඩා විස්තර)

```
┌──────────────────────────────┐
│   BUSINESS                  │  ▲ එකතු කරන ලද ලකුණ
├──────────────────────────────┤
│   APPLICATION               │
├──────────────────────────────┤
│   PROCESSING / MIDDLEWARE   │  → store සහ analyse
├──────────────────────────────┤
│   TRANSPORT                 │  → bits ගෙනයාම
├──────────────────────────────┤
│   PERCEPTION                │
└──────────────────────────────┘
```

5-layer එක **Transport (bits ගෙනයාම)** සහ **Processing/Middleware (ගබඩා කිරීම සහ විශ්ලේෂණය)** වෙන් වෙන් කරයි, ඉහළ නව Business layer එකක් එකතු කරයි.

### 🔴 ඉතාමත් වැරදිටයි: Layer ගණන **මතක තබාගන්න එපා!**

> **Layers යනු හිතීමට භාවිත කරන tool එකක්.**
> වඩාත්ම වැරදිටයි **කුමන ක්‍රියාකාරීකම් 4ක් වෙන් කිරීමයි:**
>
> | ක්‍රියාව | කුමක්ද |
> |---|---|
> | **Sensing** | ලෝකය measure කිරීම |
> | **Moving** | දත්ත ගෙනයාම |
> | **Processing** | ගබඩා කිරීම සහ විශ්ලේෂණය |
> | **Using** | දත්ත භාවිතය (services) |
>
> **ඔබ 3 boxes ඇඳුවත්, 5 boxes ඇඳුවත් — ඒක්කොයන් ක්‍රියාකාරිම් 4 තිබේ.**

---

## 1.5 අපගේ ක්‍රියාත්මක කරන ආකෘතිය: පියවර 4ක්

අපේ සටහන් පසු අපි **ප්‍රායෝජික 4-stage pipeline එකක්** භාවිත කරමු:

```
   දත්ත ▲ ඉහළට ─────────────────────────────
   ┌────────────────────────────────────────┐
   │  4. APPLICATION                       │  dashboards, apps, business value
   ├────────────────────────────────────────┤
   │  3. EDGE & CLOUD                      │  processing, storage, ML
   ├────────────────────────────────────────┤
   │  2. CONNECTIVITY                      │  protocols, gateways, network
   ├────────────────────────────────────────┤
   │  1. PERCEPTION                        │  sensors, actuators, devices
   └────────────────────────────────────────┘
   ◄────────────── control පහළට ───────────
```

| # | පියවර | ඇතුළත් දේ | කුඩා ප්‍රශ්නය |
|---|---|---|---|
| **1** | **Perception** | sensors, actuators, devices | **the things** — දේවල් |
| **2** | **Connectivity** | protocols, gateways, network | ඒවා එකිනෙකාට කතා කරන්නේ කොහොමද? |
| **3** | **Edge & Cloud** | processing, storage, analytics, ML | තීරණ ගන්නේ කොහේද? |
| **4** | **Application** | dashboards, apps, business value | මිනිස්සු මොනවද කරන්නේ? |

> 🔑 **දත්ත පහළ සිට ඉහළට නැගේ. Control commands ඉහළ සිට පහළට බසිමු.** අපි **පහළ සිට ඉහළට** ගමන් කරමු.

---

# Part 2: Device ඇතුළට — Perception Layer

## 2.1 Stage 1: Perception Layer එක

මේක **digital පද්ධතිය physical reality හමුවෙන** තැනයි. **කොටස 3ක්** එකට ක්‍රියා කරයි:

```
   ┌──────────┐        ┌──────────────┐        ┌──────────┐
   │  INPUT   │        │    BRAIN     │        │  OUTPUT  │
   │          │ ─────► │              │ ─────► │          │
   │ SENSORS  │ signals│  DEVICE      │commands│ ACTUATORS│
   │          │        │  (MCU)       │        │          │
   └──────────┘        └──────────────┘        └──────────┘
   ලෝකය measure       sensor කියවීම,          command එකක්
   කර දත්තයකරයි     logic ධාවනය,          physical බලපෑමකට
                      output drive කිරීම
```

| කොටස | නම | කුමක්ද |
|---|---|---|
| 📥 **Input** | **Sensors** | Physical quantities කියවී, electrical/digital signal ලෙස ගන්නවා |
| 🧠 **Brain** | **Device (MCU)** | Sensors කියවීම, logic ධාවනය, outputs drive කිරීම |
| 📤 **Output** | **Actuators** | Commands එකක් physical effect එකකඊ හරවයි |

### 🔴 Key Idea

**Perception layer එක = මුළු IoT loop එකම miniature version එකක්** — sense, decide, act — **එකම කුඩා computer එකක** ධාවනය වේ, එය **power සහ cost යටත තදින මුල් කරයි**.

---

## 2.2 IoT Device එකක ගෘහය — Blocks 6

ඔබ ඕනෑම "thing" එකක් විවෘධ කළොත්, **central brain එකක් වටේ blocks 6ක්** ඇත:

```
                    ┌─────────────────┐
                    │      POWER      │  battery / energy harvesting
                    └────────┬────────┘
        ┌───────────┐        │        ┌───────────┐
        │  SENSORS  │        │        │ ACTUATORS │
        │ ලෝකය      │        │        │ ලෝකය     │
        │ measure   │        │        │ වෙනස් කරයි│
        └─────┬─────┘        │        └─────┬─────┘
              │              │              │
        ┌─────┴─────┐   ┌────┴─────┐   ┌────┴─────┐
        │ CONNECT-  │   │   MCU    │   │ MEMORY   │
        │ IVITY     │   │  / SoC   │   │ data &   │
        │ radio/    │   │          │   │ firmware │
        │ network   │   │ CPU +    │   └──────────┘
        └───────────┘   │ memory   │   ┌───────────┐
                        └────┬─────┘   │ I/O &     │
                             │         │ buses     │
                             └────────▶│ GPIO,I²C, │
                                       │ SPI,UART  │
                                       └───────────┘
```

| # | Block | ඉංග්‍රීසියෙන් | විස්තර |
|---|---|---|---|
| 1 | **MCU / SoC** | CPU + memory | 🧠 **මොළය** — ඔක්කම පාලනය කරයි |
| 2 | **Sensors** | measure the world | ලෝකය measure කරයි |
| 3 | **Actuators** | change the world | ලෝකය වෙනස් කරයි |
| 4 | **Connectivity** | radio / network | අනිත් ඒවාට කතා කරයි |
| 5 | **Power** | battery / harvesting | 🔋 ශක්ති මූලාසම්තුව |
| 6 | **Memory** | data & firmware | දත්ත සහ firmware ගබඩා කිරීම |
| 7 | **I/O & buses** | GPIO, I²C, SPI, UART | සියල්ල එකට **සම්බන්ධ කරන** මාර්ග |

### 🔴 මතක තබාගන්න Bus නම් 3

| Bus | ලක්ෂණය | භාවිතය | 🟢 Easy Example |
|---|---|---|---|
| **I²C** (I-squared-C) | **2 wires** පමණයි (SDA + SCL) | **ගොඩක් මන්දග ගමන් sensors** එකට | 🌡️ Temp sensor + humidity sensor + pressure sensor → **ඉතා ඉතා ටික** wires 3කට සම්බන්ධ! |
| **SPI** (Serial Peripheral Interface) | **වේගවත්** | displays, external memory | 🖥️ 0.96" LCD display, SD card |
| **UART** (Universal Async RX/TX) | **සරල serial** | GPS modules, debug | 📡 GPS module → ඔබට ඔබේ කොපම ගමන් කරන ලකුණු ලබාගන්න |

> 📅 මේ bus ගැන **Week 4–5** දී ගැඹුරටම ඉගෙන ගනිනවා.

---

## 2.3 🔴 MCU vs MPU — ඉතාමත් වැරදිටයි

උපාංග "brains" **හැම එකක්ම එකම නොවේ**. මේ තේරීම **cost, power සහ capability** තීරණය කරයි.

| ගුණය | **Microcontroller (MCU)** | **Microprocessor (MPU)** |
|---|---|---|
| 💻 **Software** | bare-metal / RTOS (**සම්පූර්ණ OS නැත**) | full OS (උදා: **Linux**) |
| 🧠 **Memory** | **kilobytes** RAM | **gigabytes** RAM |
| ⚡ **Speed** | **megahertz** | **gigahertz**, multi-core |
| 🔋 **Power** | **milliwatts** — battery මත ධාවනය | **watts** — විද්‍යුත් බලය ඕන |
| 🎯 **හොඳම** | sense & react, real-time | gateways, vision, **edge ML** |

### 🔴 මතක තබාගන්න නියමය (Rule of Thumb)

> ### "Sensor එකක් කියවලා react කරන එක" → **MCU**
> ### "OS run කරන, video process කරන, gateway වගේ ක්‍රියා කරන එක" → **MPU**

🟢 **ඔබ දන්න උපාංග යුද්ධය:**

| Device | Type |
|---|---|
| 🟢 **ESP32** | MCU |
| 🟢 **Raspberry Pi** | MPU |

---

### 🟢 Worked Example: Brain එකක් තෝරන ආකාරය

#### Scenario A: Soil-Moisture Node (Battery) 🥾

**අවශ්‍යතාවය:**
- ක්ෂේතියේ දුරින් (remote field) soil moisture node එකක්
- Sensor එකක් **මිනිත්තු 15ට පාරක්** කියවයි
- ඉතිරි කාලය **sleep** වේ
- **Coin cell battery එකකින් වසර 2ක්** යන්න ඕන

**තෝරන්නේ: MCU ✅**

| හේතුව | පැහැදිලි කිරීම |
|---|---|
| **microamps මට්ටමින් sleep** කර ඉක්මනින් wake වීමට | **අඩු battery drain** |
| MPU (Linux) කළොත් | 😱 **Battery එක දින කිහිපයකින් flat** වීමට පුළුවන් |

> 🎓 **ඉතාමත්ම lesson:** බලය ඔබේ **ඉතාමත් ලක්ෂ්ම සම්පතය** බව මතක තබාගන්න!

#### Scenario B: Factory Camera 🏭

**අවශ්‍යතාවය:**
- තොහස් conveyor belt එකක **අරගුරිත භාණ්ඩ** හඳුනාගැනීම
- **එක් frame එකක neural network** run කිරීම

**තෝරන්නේ: MPU ✅** (හෝ **AI accelerator එකක් සහිත MCU**)

| හේතුව | පැහැදිලි කිරීම |
|---|---|
| **Video + neural network** ට | operating system එකක් ඕන |
| **Real memory** ඕන | Frame data RAM එකේ තිබිය යුතුයි |
| **තරපර ගණනක ගණනය කිරීම** ඕන | Serious computing power ඕන |

### 💡 Key Insight

**ඔබ capability එකට වෙනස් කරමින් power සහ cost ගනුළු දෙයි.**
> **Brain එක job එකට පමණයි size කරන්න — කුඩා නොවේ, විශාල නොවේ.** (`no smaller, no larger`)

---

## 2.4 Sensors: ලෝකය කියවීම

### 🟢 Transducer කියනුයේ කුමක්ද?

> **Transducer = ශක්තියේ එක් ආකාරයකින් වෙනි ආකාරයකට පරිවර්තනය කරන උපාංගයක්.**

**Sensor = එක් දිශාදියේ වඩා ක්‍රියාකරන transducer එකක්:**

```
Physical quantity          Transducer          Electrical signal      ADC       Digital value
(භෞතික ප්‍රමාණය)      (Sensor)           (විද්‍යුත් සංඥාව)              (අනලිකයක)   (ඩිජිටල් අගය)
─────────────────────────────────►  ──────────►  ──────────────────►  ─────►  ───────────►
උෂ්ණත්වය 25°C                                                     0–1023
ආලෝකය                                          voltage         ඩිජිටල්
චලිතිය                                          එකක්         අගයක්
```

### 🟢 Easy Example: Temperature Sensor

- 🌡️ **ලෝකයේ** උෂ්ණත්වය = 25°C (physical quantity)
- 🔌 **Thermistor** එකක් → අඛණ්ඩ **voltage එකකට** වඩනයි (transducer)
- 🔢 **ADC** (Analog-to-Digital Converter) → **ඩිජිටල් අගයක්** බවට හරවයි (උදා: 512)
- 💻 MCU → lookup table එකෙන් → **"25.3°C"** කියලා කියයි

### 🔴 ඉතාමත් වැරදිටයි: කියවීමක් **පරිපූර්ණ ඇත්තක් නොවේ!**

> **සෑම reading එකක්ම පුරාතම ඇත්ත නොවේ — එය ඇත්තත්ත කියන ආකාරයටම ආසන්ග මිනිත්තුක් (estimate) පමණයි.**

Sensor එකක **ගුණ 4ක්** ඇත — ඔබට ඒවා ගණනය කරන්න ඕන:

| ගුණය | ඉංග්‍රීසියෙන් | කුමක්ද? | 🟢 Easy Example |
|---|---|---|---|
| **Range** | මනින හැකි පරාසය | එය මනින්නේ **කොච්චර ද** පරාසයක් ද? | DHT22 temp sensor: **-40°C සිට +80°C** දක්වා මනිනවා. එය 200°C දක්වා යන්නේ නැත! |
| **Resolution** | අවම වෙනස පිළිබඳවීම | එය **කුඩාම කුමන වෙනසක්** දකින්න පුළුවන්? | 0.5°C resolution → 24.5 සහ 25.0 **වෙනස්** ලෙස කියනවා. 0.1°C නම් 24.5 සහ 24.6ත් වෙනස් බව කියයි |
| **Accuracy** | ඇත්තටම එකට ආසන්ගතාවය | reading එක **ඇත්තට කොච්චරයන්ද ආසන්ග**? | True 25.0°C, sensor 25.5°C කිව්වොත් → error 0.5°C |
| **Noise** | සංඥාවේ අහංකාර දෝෂය | signal එක මත **නියම නියම** කැඩුණු errors | නිශක්තව 24.8, 25.2, 24.9, 25.1 කියනවා → එකම උෂ්ණත්වයක්, වෙනස් අගයක් |

> 📅 **Sensor types, signal conditioning සහ ADC ගැන ගැඹුරටම Week 3 යනවා.** මෙහි අපට ඕන දේ එකම බවයි: **sensor එකකින් එන අගය පරිපූර්ණ නොවේ.**

---

## 2.5 Actuators: ලෝකය වෙනස් කිරීම

> **Actuator = Sensor එකට ප්‍රතිපාරයයි** — electrical command එකක් physical action එකකඊ හරවන transducer එකක්.

| Actuator පවුල | භාවිතය | 🟢 Easy Example |
|---|---|---|
| ⚙️ **Motors** (DC, servo, stepper) | චලිතිය සහ positioning | 🚗 RC car wheels, 🦾 Robot arm rotate, 🖨️ Printer paper |
| 🔘 **Relays & switches** | කුඩා signal එකකින් **විශාල load එකක්** control කිරීම | 💡 3V signal එකකින් 230V **bulb එකක්** on කිරීම! MCU එකට ඒකට load දෙන්න බැරි බැවින් relay එකක් ඕන |
| 🚰 **Valves & solenoids** | ද්‍රව්‍ය සහ ගල් ගලන පාලකයනය | 🚿 Smart shower — උණුසුම ප්‍රමාණය valve එකෙන් control |
| 🔥 **Heaters & coolers** | උෂ්ණත්වය වෙනස් කිරීම | 🔥 Heater on, ❄️ A/C on |
| 💡 **LEDs & displays** | visual output සහ indicator | 🚦 Traffic light — රතු/කහ/කොළ |
| 🔊 **Buzzers & speakers** | audible alerts | 🚨 Burglar alarm — beep beep! |

### 🔴 Key Idea: **උපාංග layer එකක Symmetry**

> ### Sensors → ලෝකය **දත්තයක් ලෙස** ඇතුළට ගන්නවා
> ### Actuators → තීරණ **භෞතික වෙනසක්** ලෙස පිටතට දමයි

---

## 2.6 🔴 Sensors + Actuators = Control (Closed Loop)

Sensor එකක් + controller එකක් + actuator එකක් **එකට තබන්න** → **closed control loop එකක්** ලැබේ — **මුළු automation එකම පද්ධතියේ හදවත.**

```
      ┌─────────┐     ┌───────────┐     ┌──────────┐
      │ SENSOR  │────►│ CONTROLLER│────►│ ACTUATOR │
      │ 30°C    │     │ target 24 │     │ A/C ON   │
      │ කියවයි  │     │ ඕරවා!    │     │          │
      └────▲────┘     └───────────┘     └────┬─────┘
           │                                 │
           │                                 ▼
           │                          ┌─────────────┐
           │                          │ ENVIRONMENT │
           │                          │ කාමරය සීතුවේ  │
           │                          └──────┬──────┘
           │                                 │
           └──── feedback: අලුත් temp ─────┘
                 නැවත sense කරනු ලැබේ
```

### 🟢 Worked Example: Thermostat Loop (සම්පූර්ණ)

**කල්ල:** කාමරය **30°C** | Set-point (ඉලක්කය) **24°C** | **Dead-band: ±1°C**

| පියවර | කරන දේ |
|---|---|
| **1** | Sensor එක 30°C කියයි. Controller එක error එක ගණනය කරයි: **30 − 24 = 6°C > 0** → කාමරය **උණුසුමයි** |
| **2** | Controller එක Actuator එකට command එකක් දෙයි: **A/C ON** ❄️ |
| **3** | කාමරය සීතුවේ. Sensor එක **≤ 23°C** (set-point − dead-band) කියවූ විට, controller එක **A/C OFF** කරයි |
| **4** | උණුසුම **ආපසු** ගලනවා, උෂ්ණත්වය **25°C ට වඩා** ඉහළ යනවා, **cycle එක නැවත නැවතත් වේ** 🔁 |

### 💡 Key Insight: **Dead-band ඇයි ඉතාමත්ම වැරදිටයි?**

> **Dead-band** එක A/C එක **තත්පරයකට ඔන්නත් off කරනවද** ("chattering") එය නවත්වයි.

**ඇයිද?** Dead-band නොමැතිව, 24°C ඉක්මම **ඉතා කුඩා noise** නිසා actuator එක **නිතරම** on/off වීමට පුළුවන්. එය **සැබෑ නිර්මාණ ගැටලුවක්** — විස්තරාත්මක කුඩා දෙයක් නොවේ!

---

# Part 3: Connectivity, Edge, Cloud සහ අවසානයටම Data Flow

## 3.1 Stage 2: Device Connectivity

> ### සෑම wireless technology එකක්ම **දේ 4ක් අතර trade-off එකකින්** යනවා:
> ### 🔴 Range · 🔋 Power · 📊 Bandwidth · 💰 Cost
> **කිසිදු technology එකක් ඒ සියල්ලමම දිනාගන්න බැරි නැහැ — එබැවින් job එකට ගැළපෙන එක තෝරනවා.**

| පවුල | උදාහරණ | ගුණය |
|---|---|---|
| 📶 **Short-range** | Wi-Fi, BLE, Zigbee, Z-Wave, NFC, RFID | **ඉතා ඉහළ data rate, අඩු power**, නමුත් **මීටර කිහිපයක්** පමණයි |
| 📡 **LPWAN** (Low Power Wide Area Network) | LoRaWAN, NB-IoT, LTE-M, Sigfox | **ඉතා කුඩා data, ඉතා අඩු power**, **කිලෝමීටර** range |
| 🛰️ **Cellular / Wide-area** | 4G LTE, 5G, satellite | **ඉතා ඉහළ bandwidth, mobile**, නමුත් **ඉහළ power සහ cost** |

### 🟢 Easy Comparison

| අවශ්‍යතාවය | තෝරන්නේ මොකක්ද? | ඇයි? |
|---|---|---|
| 🌾 **Remote field sensor** — දිනකට bytes කිහිපයක් | **LPWAN** (LoRaWAN) | Kilometres away, ඒත් data ඉතා කුඩා, battery වසර ගණනක් යන්න ඕන |
| 📹 **Security camera** — video stream | **Wi-Fi හෝ 5G** | ඉතාමත් bandwidth ඕන, එතකොට mains power ගන්න පුළුවන් |

> 🎓 **එකම ප්‍රශ්නය, වෙනස් පිළිතුර.**
> 📅 මේ communication technologies ගැන **Week 6–7** දී ගැඹුරටම.

---

## 3.2 Gateways: භාවිතාකාරී මාරුවතුන්

> **උපාංග cloud එකට කෙළින්ම කතා කරයි ද?** ඔබටම පරිස්සනය කරන්න: **නැහැ!** ඒවා **කෙටි, මිලගත, සරල protocols** (BLE, Zigbee, Modbus) භාවිත කරයි. ඒවා අතරින් **Gateway** එකක් තිබේ.

### Gateway එකක කාර්ය 4

| # | කාර්යය | කුමද? | 🟢 Easy Example |
|---|---|---|---|
| 1 | **Protocol translation** (පරිවාහත පරිවර්තනය) | BLE / Zigbee / Modbus traffic එක **IP සහ MQTT** බවට convert කරයි | 🏠 ගෙදර devices 10ක් BLE භාවිත කරයි. Internet ටත් IP ඕන. Gateway එක BLE → IP කරයි |
| 2 | **Aggregation & filtering** | බොහෝ streams එකතු කරලා, data **අඩු කරලා** යවයි | 🌡️ 100 sensor එකකින් තත්පරයකට 100 values. "උෂ්ණත්වය 20°C ට වඩා නැති නම් පමණක් යවන්න" යන්න filter කරයි |
| 3 | **Local buffering** (පෙර ගබඩා කිරීම) | Link එක cut වුණොත් readings **store** කරයි | 🌧️ Wi-Fi ගියොත් ඒ දවසේ readings කිසිවක් **අහිමි නොවේ** — පසුව sync කරයි |
| 4 | **Security** (ආරක්ෂාව) | දුර්වල devices වෙනුවෙනුවෙන් encryption සහ authentication එකතු කරයි | 🔒 ඔබේ sensor එකට security නැත. Gateway එක ඒ වෙනුවෙන් **VPN එකක්** ලබා දෙයි |

### 🔴 Key Idea

> **Gateway එකක් = භාවිතාකාරියක් + traffic controller එකක් + security guard එකක්**
> ඒකට filter කරලා, **local මටහට ප්‍රතිචාර දක්වන මගින් — ඒක compute කරයි!** එයම **Edge** වෙත යාමයි.

---

## 3.3 Stage 3a: Edge Computing

> **Edge computing = දත්ත එකතුව වූ ඉතා ආසන්නපිටිතලයේදීමම process කිරීම** — device එකේදී, gateway එකේදී, හෝ ආසන්න local server එකක මිනිනවා — **දුරින් ඇති data centre එකකට සියල්ල එවන්නේ නැතුව**.

### Edge වලට යන්නේ ඇයි? — හේතු 4

| # | හේතුව | පැහැදිලි කිරීම | 🟢 Easy Example |
|---|---|---|---|
| 1 | ⚡ **Low latency** (අඩු ප්‍රමාණික කාලය) | **මිලි තත්පර වලින්** react කිරීම — **ආරක්ෂාව සහ real-time control** සඳහා vital | 🚗 Collision avoidance — Brake කරන්න තත්පර 2ක් ගත වුණොත් එය **මිනිහෙක් මත ජීවත්** කෙනෙකුටම අනතුරක් ලබාදෙයි |
| 2 | 📊 **Less bandwidth** | **summaries** යවන්න, raw streams නොවේ | 💰 Cheaper + less congestion. Cloud bill එක අඩු වේ |
| 3 | 🔒 **Privacy** (රහස්‍යභාවය) | sensitive data (video, medical) **ඒම premises එකේදීම** රඳවාගත හැක | 🏥 රෝහලක patient monitor — video එක හරිතෙන් රෝහල තුළම රඳවාගන්න, cloud එකට **පමණක් summary** |
| 4 | 🛡️ **Reliability** (විශ්වාසදායකතාවය) | internet link එක cut වුණත් පද්ධතිය ක්‍රියාත්මකයි | 🏭 Factory එකක internet ගියත් **production line එක නවතින්නේ නැත** |

### 🟢 Key Easy Example: Smart Camera

> 📹 කුමක්ද cloud එකට **පැය ගණනක් raw video** එවනව෯? 😱 ඒක **අනායත මිල අධිකයි** + රහස්‍යභාවය ගැටලුවක්!
>
> ✅ **විසඳුම:** Camera එකම **device එක මත object detection run කරයි**, cloud එකට
> ### **"14:32 ට පුද්ගලයෙක් හමු විය"** කියලා **කුඩා message එකක්** පමණක් යවයි.

> 🎓 **මේක "raw data → summary" කරන තැන තෝරන එක = edge computing එක.**

---

## 3.4 Stage 3b: The Cloud

Cloud එක උපාංග දත්ත ගඟට සඳහා **ඵලදායිතව අසීම ගබඩා බිමයි සහ compute බලයයි.** එය **කාර්ය 6ක්** කරයි:

| # | කාර්යය | කුමක්ද? | 🟢 Easy Example |
|---|---|---|---|
| 1 | **Ingestion** (දත්ත ගැනීම) | ඉහළ පරිමාණ දත්ත **ගන්නවා** (MQTT, HTTP) | 🚚 Fleet එකක vehicle 1000කගේ තොරතුරු දසහානය තුළට ගන්නවා |
| 2 | **Storage** (ගබඩා කිරීම) | time-series සහ big-data stores | 🕐 Sensor reading එකකට කාලය එක්ක **ගබඩා** කරනවා — අලුත් මුලද data එකත් ඉන්නවා |
| 3 | **Analytics & ML** | patterns සොයනවා, models පුරනවා | 📈 පසු ඔබට කියන්න පුළුවන්: *"සෑම සතියකම සෙනසුරාධින බැගින් 20% ක ගණනක් ආයත්ත ඇත"* |
| 4 | **Device management** | provision, monitor, **OTA firmware updates** | 🔄 දසහානයක devices 1000කට bug fix එකක් **automatic ලෙස යවනවා** (එකින් එක manually යන්න බැරි) |
| 5 | **Visualisation** | dashboards, reports, alerts | 📊 Manager ට **chart එකක්** — "අරුතුපතා වායුගෝල උෂ්ණත්වය trend එක" |
| 6 | **APIs & integration** | business apps සහ external services feed කරයි | 🔗 දත්ත alert එකක් ආවොත් → **ක්‍රමයෙන්ම email/SMS** යවයි |

### 🔴 Key Idea: **කුමක් කරන දේද වෙන් කිරීම (Division of Labour)**

| | Edge එක | Cloud එක |
|---|---|---|
| **වේගය** | ⚡ වේගවත් | 🐢 ටිකක් මන්දගතයි |
| **ප්‍රමාණය** | අඩු | 🌊 අනරාධ |
| **කාලය** | දැන් (real-time) | කාලය පුරාම (historical) |
| **උපකරණය** | කුඩා තීරණ | 🧠 ගැඹුරු විශ්ලේෂණය, ML පුරාවීම |

> **Edge** → වේගවත්, local, real-time කාර්ය
> **Cloud** → තරපර, ලොකු, කාලය පුරාම කාර්ය + **intelligence train කරලා edge එකටම push කරයි**

---

## 3.5 🔴 The Edge–Cloud Continuum

> ### මේක "edge vs cloud" යන වචනයක් **නොවේ**!

නවීන පද්ධති **processing එක continuum එකක පුරාම බෙදා හදයි:**

```
  Device          Edge/Gateway      Fog            Cloud
  MCU මත          local node        regional       data centre
  ────────         ────────────      ────────       ──────────
  ⚡ instant        ~milliseconds    low latency    higher latency
  🐜 tiny capacity  📉 low capacity   📊 medium      🌊 HUGE
  🔒 most private  🔒 private        ⚖️ balanced    🌍 public scale

  ◄────── වේගවත්, private, real-time ──────│────── storage, power, scale ──────►
```

| තැන | කුමක්ද | 🟢 Easy Example |
|---|---|---|
| **Device** (MCU මත) | MCU එකේදීම logic | 🚨 Smoke detector — sensor එක කියලා buzzer එක ON, network එකක් නොමැතුවම |
| **Edge / Gateway** | local node | 🏠 ගෙදර gateway එකේදීම motion detect කරලා පමණක් notification |
| **Fog** | regional layer | 🏢 එක ගොඩනඐගීමක් තුළම devices 100ක එකට analyze |
| **Cloud** | data centre | 🌍 ලෝකය පුරා සියලුම ගොඩනැගීම්ගේ අනුපිළිවෙලවත්ම දත්ත — වසර 5ක ඉතිහාසය |

### 🔴 Key Idea

> **කිසිදු කෙළවරක "හොඳ" නැත!**
> **සෑම task එකක්ම නිවැරදි තැනට තබන්න:**
> - 🛡️ **ඉක්මන් safety checks** → device අලුතට
> - 🧠 **ගැඹුරු analytics** → cloud එකට

---

## 3.6 🔴 End-to-End Data Flow

දැන් අපි **එක reading එකක සම්පූර්ණ journey එක** බලමු — physical world එකෙන් application එකටම, ඉන්පසු command එකක් ලෙස ආපසු:

```
  🌿 Physical  ──►  🌡️Sensor  ──►  🧠MCU  ──►  📶Gateway  ──►  🏠Edge
  world              measure        digitise     translate/    process
                                                                locally
     ▲                                                    │
     │                                                    ▼
  🔵 App  ◄── 📊 Dashboard  ◄────────────── ☁️ Cloud  ◄──┘
  decide   ◄──────────────────────────────── analyze/store
     │
     ▼
  🔧 COMMAND flows back DOWN
     ▼
  🚿 Actuator  "irrigation valve එක OPEN කරන්න"
```

### 🔴 Key Idea

> **සෑම hop එකකම value එකක් එකතු වේ, නමුත් සෑම hop එකකම latency එකක් එකතු වේ.**
> හොඳ architecture එකක් කියන්නේ **කුමන layer එකේ මොකක්ද වෙන්නේ** යන තීරණය ගැන ගන්න නිර්මාණ කිරීමයි.

### ⚖️ Latency ගැන Quick Comparison

| මාර්ගය | ආසන්න Latency | භාවිතය |
|---|---|---|
| MCU ඇතුළට දැනහිලිය | **~කුලෝජ පරිමාණික තත්පර** | ආරක්ෂාව අරක් සඳහා |
| Gateway දක්මා | **~මිලි තත්පර** | Real-time තීරණ සඳහා |
| Cloud දක්මා (අනිත් රටකට) | **~දහස් පරිමාණික ms** | ඵලදායිතතාවය, ලොකු ගණනගෙනි විශ්ලේෂණය |

---

## 3.7 🟢 Worked Example: Smart Irrigation (අවසානයටම)

**එක farm scenario එකක්** මගින් මේ සතියේ **building blocks ඔක්කම** practice කරමු.

| Layer | කුමද? |
|---|---|
| 👁️ **Perception** | Soil-moisture sensor එක **18%** කියයි — MCU එක ඒක **digitise** කරයි |
| 📡 **Connectivity** | Reading එක **LoRaWAN** මගින් farm house gateway එකට, ඉන්පසු cloud එකට යනවා |
| 🏠 **Edge** | Gateway එක readings **buffer** කරයි, **20% ට අඩු** නම් **ක්‍රමයෙන්ම flag** කරයි — internet ගියත්! |
| ☁️ **Cloud** | Analytics ඔබගේ **soil data + weather forecast** එකතු කරයි — *"පැයකට පසු ගොස් වැස්ස එනවා... ඒකට ජල දෙන්න එපා!"* |
| 📊 **Application** | Dashboard එකේ **alert** එකක් නැගේ, command එකක් **ආපසු පහළට** යනවා — irrigation **valve එක විවෘධ කිරීම** (actuator) |

### 💡 Key Insight

> **ඔබට layered model එක මතක තිබුණොත්, ඔබටක෮ ඕනෑම IoT පද්ධතියක් මෙහෙම විශ්ලේෂණය කළ හැක:**
> 1. **සෑම layer එකක්ම නම් කරන්න** (name each layer)
> 2. **සෑම component එකක්ම නම් කරන්න** (name each component)
> 3. **දත්ත ඉහළට** trace කරන්න + **control පහළට** trace කරන්න

---

# 🔑 ප්‍රධාන අවබෝධ (Key Takeaways)

| # | අවබෝධය |
|---|---|
| **1** | **IoT layered යනවා.** Perception → connectivity → edge & cloud → application. **ඉහළට data, පහළට control.** |
| **2** | **Devices යනු constrained computers යනවා.** MCU එක tight limits යටත sensing, compute, radio, power balance කරයි. |
| **3** | **Sensors සහ actuators transducers යනවා.** ඒවා physical සහ digital **ද්විදිශව** වඩා අතර පාලමයනවා. |
| **4** | **Connectivity යනු trade-off එකක්.** Range, power, bandwidth, cost — universal best නැත; job එකට ගැළපෙන එක තෝරන්න. |
| **5** | **Processing continuum එකක්.** edge vs cloud තීරණය **latency, bandwidth, privacy, reliability** මත ගන්න. |

---

# 📝 ස්වයං පරීක්ෂණ ප්‍රශ්න (Self-Check)

| # | ප්‍රශ්නය |
|---|---|
| **Q1** | එක් වාක්‍යයකින් "data flows up" සහ "control flows down" යනින් මොනවද කියන්නේ |
| **Q2** | 3-layer model එකේ layers 3 නම් කරන්න, සෑමෙකකටම කුඩා වශයෙන් කුමක්ද කරයි කියලා කිරීම |
| **Q3** | Layer ගණනට "නිල තරම්ක ප්‍රමිතියක් නැත" කියන්නේ ඇයි? ඇත්තටම වැරදිටයි මොකක්ද? |
| **Q4** | IoT device එකක තිබෙන functional blocks 6 ලියන්න (MCU වටේ) |
| **Q5** | MCU ද MPU ද තෝරන **rule of thumb** එක දෙන්න. එක් එක් එකට උදාහරණ device එකක් |
| **Q6** | Transducer අර්ථ දක්වන්න. sensor සහ actuator **දෙකම** transducers ඇයි? |
| **Q7** | Datasheet එකේ range, resolution, accuracy, noise තිබේ. එක් එක් එකක් ඔබේ වචනවලින් පැහැදිලි කරන්න |
| **Q8** | කාමරයේ heater එකක් සඳහා closed control loop එකක් **ඇඳ ලියන්න/ඵලංකුර කරන්න** — sensor, controller, actuator, feedback label කරන්න |
| **Q9** | (a) දුරින් ක්ෂේතියේ battery soil sensor දිනකට bytes කිහිපයක් යවනවා, (b) video stream කරන security camera — එක් එකට කුමන connectivity family ද සහ ඇයි? |
| **Q10** | cloud එකට නොගොන් **edge** එකේ දත්ත process කිරීමට හේතු 4 කිරීම |
| **Q11** | **"edge–cloud continuum"** යන වාක්‍යය පැහැදිලි කරන්න. edge vs cloud ලෙස සිතීම ඇයි **වැරදිටයි**? |
| **Q12** | Smart-irrigation example එකේ soil-moisture reading එකක් trace කරලා, සෑම hop එකේදීම layer එක නම් කරන්න. Control command අවසානයේ කොතනද යොදනවා? |

---

# ✅ පිළිතුරු (Self-Check Answers)

<details open>
<summary><b>A1. Data up / Control down</b></summary>

- **Data flows up:** device එකේදී නිර්මාණය වූ raw measurements stack එක ඉහළට නැගේ, එක්තරයකට එක්තරයකම **වඩාත්ම refine සහ meaningful** වෙමින්.
- **Control flows down:** ඉහළ ස්ථරයේදී ගන්නා ලද decisions, **commands** ලෙස පහළට ගමන් කරලා, අවසානයේ **ලෝකය වෙනස් කරන actuator** එකට ලැබේ.
</details>

<details open>
<summary><b>A2. 3-Layer Model</b></summary>

| Layer | කුමක්ද කරයි |
|---|---|
| **Perception** | භෞතික ලෝකය sense කරයි (සහ එය මත act කරයි) |
| **Network** | දත්ත transmit සහ route කරයි |
| **Application** | user ට services ලබාදෙනවා |
</details>

<details open>
<summary><b>A3. ඇයි නිල ප්‍රමිති නැත?</b></summary>

**විවිධ standards bodies stack එක වෙනස් ලෙස කඩයි** (3 layers, 5 layers, වෙනත්) — එබැවින් කිසිදු ගණනක් "නිල" නොවේ.

**ඇත්තටම වැරදිටයි** — **ක්‍රියා 4ක් වෙන් කිරීම** බවයි:
1. **Sensing** (ලෝකය measure කිරීම)
2. **Moving** (දත්ත ගෙනයාම)
3. **Processing** (ගබඩා කිරීම සහ විශ්ලේෂණය)
4. **Using** (දත්තය භාවිතය)
</details>

<details open>
<summary><b>A4. Device එකේ Blocks 6</b></summary>

Central MCU වටේ: **MCU/SoC (මොළය), sensors, actuators, connectivity (radio), power, memory/storage** — සහ ඒවා සම්බන්ධ කරන **I/O & buses**.
</details>

<details open>
<summary><b>A5. MCU vs MPU Rule of Thumb</b></summary>

| අවශ්‍යතාවය | තෝරන්නේ | උදාහරණ |
|---|---|---|
| "Sensor එකක් කියවලා react කරන එක" | **MCU** | **ESP32** |
| "OS run කරන, video process කරන, gateway වගේ කරන එක" | **MPU** | **Raspberry Pi** |
</details>

<details open>
<summary><b>A6. Transducer යනු කුමක්ද?</b></summary>

**Transducer එකක් = ශක්තියේ එක් ආකාරයකින් වෙනි ආකාරයකට පරිවර්තනය කරන උපාංගයක්.**

- **Sensor:** භෞතික ප්‍රමාණය → විද්‍යුත් සංඥාව **(ලෝකය → දත්ත)**
- **Actuator:** විද්‍යුත් command → භෞතික ක්‍රියාව **(දත්ත → ලෝකය)**

**දෙකම ඁන්තර ආකාර අතර conversion කරන බැවින් දෙකම transducers යනවා** — නමුත් **පටහැදිලි ප්‍රතිපාර දිශාවන්** දෙකම කරයි.
</details>

<details open>
<summary><b>A7. Sensor ගුණ 4</b></summary>

| ගුණය | ඔබට කියන දේ |
|---|---|
| **Range** | එය මනින්නේ කොච්චර ද පරාසයක් ද? |
| **Resolution** | එය කුඩාම කුමන වෙනසක් දකින්න පුළුවන්? |
| **Accuracy** | reading එක ඇත්තට කොච්චරයන්ද ආසන්ගයි? |
| **Noise** | signal එක මත රැඳුණු අහංකාර error ගණනක් |

🎓 **ඔක්කොයන් එකටම ඔබට කියන්නේ:** *ඒ අංකයට කොච්චර විශ්වාස කරන්න ඕනද?* යන්නයි.
</details>

<details open>
<summary><b>A8. Room Heater Control Loop</b></summary>

**Loop:** Sensor (කාමර උෂ්ණත්වය කියවයි) → Controller (set-point එක් සමඟ සුදුසුද කර තීරණය ගන්නවා) → Actuator (heater ON/OFF) → Environment (කාමරය උණුසුමයි/සීතුමයි) → **Feedback** sensor ට ආපසු — loop එක වැහැමී.

🛡️ **Set-point එක වටේ dead-band එකක්** heater එක **chatter** කිරීම නවත්වයි.
</details>

<details open>
<summary><b>A9. Connectivity තෝරීම</b></summary>

**(a) Battery soil sensor, bytes/day → LPWAN (LoRaWAN / NB-IoT)**
ඇයි: ඉතා කුඩා data, ඉතා අඩු power, **කිලෝමීටර** range — දිනකට bytes කිහිපයක් යවන battery node එකකට පරිපූර්ණයි.

**(b) Security camera streaming video → Wi-Fi හෝ 5G**
ඇයි: video streaming ට **ඉතා ඉහළ bandwidth** ඕන, එතකොට camera එකට **mains power** ගන්න පුළුවන් — එබැවින් ඉහළ power cost එක **පිළිගැනීමට යුතුයි**.
</details>

<details open>
<summary><b>A10. Edge වලට යන්නේ ඇයි — හේතු 4</b></summary>

1. ⚡ **Low latency** — මිලි තත්පර වලින් react කිරීම
2. 📊 **Less bandwidth** — summaries යවන්න, raw streams නොවේ
3. 🔒 **Privacy** — sensitive data local තිබිය යුතුයි
4. 🛡️ **Reliability** — internet cut වුණත් ක්‍රියාත්මකයි
</details>

<details open>
<summary><b>A11. Edge–Cloud Continuum</b></summary>

**Processing එක continuum එකක පුරාම බෙදා හදයි** — device, edge/gateway, fog, cloud — එයින් **latency සහ privacy (device ආසන්නයේ)** ↔ **storage සහ scale (cloud එකේ)** අතර trade-off කරයි.

**"edge ද cloud ද" ලෙස සිතීම වැරදිටයි** මොකද **සැබෑ පද්ධති සියලු දේ එකට තෝරන්නේ නැත** — සෑම task එකක්ම **ඉතාමත් සුදුසු තැනට** තබයි.
</details>

<details open>
<summary><b>A12. Smart Irrigation Trace</b></summary>

| Hop | Layer | කරන දේ |
|---|---|---|
| 1 | 👁️ **Perception** | Soil sensor එක 18% කියයි, MCU එක ඒක **digitise** කරයි |
| 2 | 📡 **Connectivity** | **LoRaWAN** මගින් farm house gateway එකට, ඉන්පසු cloud එකට |
| 3 | 🏠 **Edge** | Gateway එක buffer කරයි, **sub-20% values** local ව flag කරයි |
| 4 | ☁️ **Cloud** | Analytics soil data එක weather forecast එක් එකතු කරයි |
| 5 | 📊 **Application** | Dashboard එක alert එකක් නගයි, command එකක් පහළට යනවා |

🔧 **Control command අවසානයේ යොදන්නේ: irrigation valve එක (actuator)** — එය **විවෘධ වී**, ක්ෂේතියට ජලය ලබා දෙයි.
</details>

---

# 🧠 ඔබට දැනටමත්ම තේරන "උපාංගයක්" Model එකට ගෙන යන්න (Reflect Task)

> 📅 **ඔබ අයිතිය කරගෙන ඇති connected device එකක් ගන්න, ඒක අද model එකට map කරන්න.**

පහත ප්‍රශ්න පිළිතුරු කරන්න:

1. 📥 **ඒකේ Sensors මොනවද?** ඒවා මොනවද measure කරයි?
2. 🧠 **ඒකේ Brain එක මොකක්ද?** MCU ද, MPU ද? ඇයි?
3. 📶 **ඒක connected කරන්නේ කොහොමද?** කුමන bus එකද? කුමන protocol එකද?
4. ☁️ **ඒකේ දත්ත process කරන්නේ කොහේද?** — **edge ද, cloud ද?** ඇයි?
5. 🔧 **ඒකට Actuators තියෙනවද?** ඒවා මොනවද කරයි?

### 🟢 Example Answer: ඔබේ Smart Watch

| ප්‍රශ්නය | පිළිතුර |
|---|---|
| Sensors | accelerometer, gyroscope, heart-rate (PPG), GPS, temperature |
| Brain | **MCU (SoC)** — බොහෝ watches low-power MCU class chips භාවිත කරයි |
| Connectivity | **BLE** මගින් phone එකට → ඉන්පසු cloud එකට (cellular models වලට SIM/eSIM) |
| Processing | **දෙකම!** — Step counting සහ HRV analysis **device එක මතදීම** (edge); long-term trends සහ ML-based sleep staging **cloud එකේ** |
| Actuators | 🔊 Haptic motor (vibration), 💡 LED, 🖥️ AMOLED display |

> 🎓 **මෙය ඔබට පෙන්වයි:** එකම device එකක **edge සහ cloud දෙකම භාවිත වෙයි** — continuum එක පුරාම!

---

# 📅 ඊළඟ සතිය — Week 3: Sensors & Actuators in Depth

> 📅 **Week 3** දී අපි **ඉතාමත්ම physical layer** ඇතුළට බසිමු:
> - Sensor **characteristics සහ selection**
> - **Interfacing සහ signal conditioning**
> - **ADC / DAC in practice**
> - **Actuators drive කිරීම**

---

# 📊 ඇසිල්ලට (Assessment)

| ඇසිල්ල | සතිය | බර |
|---|---|---|
| **Quiz 1** | Week 4 | **7.5%** |
| | | *Week 1–3 යන: vision, මේ architecture, sensors & actuators* |
| Quiz 2 | Week 8 | 7.5% |
| Mid-Term | Week 12 | 15% |
