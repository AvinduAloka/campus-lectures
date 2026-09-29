# Week 04 — Microcontrollers & Power (මයික්‍රොකර්ටලර් සහ බලය)

> **කොර්ස:** ITE3733 — Internet of Things
> **මූලික දත්ත:** Week 4 – Lecture Note.pdf, Week 4 – Microcontrollers & Power.pdf
> 🧠 **උපාංගයක මොළය සහ බැටරිය** — මේ සතියේ අපි Week 3 එකේ හඳුන්වාපු හඬසු සහ මස් **ධාවනය කරන** කොටස බලමු.

---

## 🎯 මෙම සතියේ අරමුණු ලකුණු

| # | අරමුණු ලකුණ |
|---|---|
| 1 | MCU එකක් **ඇතුළේ මොකද** ඇති ආකාරය සහ එහි firmware **කොහොමද run වෙන** ආකාරය |
| 2 | Core families සහ SoCs හඳුනාගැනීම — **Cortex-M, SAM, Nordic nRF** |
| 3 | Memory limits, **real-time behaviour**, peripherals ගැන තර්ක කිරීම |
| 4 | **Energy budget** ගණනය කර **sleep states** මගින් battery life දිගු කිරීම |
| 5 | **Capability, power සහ cost** balance කරමින් MCU එකක් තෝරාගැනීම |

### 🟣 CS Lens — මේක "අලුත්" කර්ස පොඩි කරදැයි?

> මේක ඔබේ **programmer computer** එකමයි — නමුත් **අලුත් එකක්!**
> ### 😳 ඔබේ instincts **ප්‍රතිගැටවයි**:
>
> | PC / Server (සාමාන්‍ය programming) | MCU (embedded) |
> |---|---|
> | Gigabytes of RAM | **Kilobytes** of RAM |
> | Speed ඕන, average optimise කරනවා | **Real-time deadlines** — worst case බලනවා |
> | ඔබ plug එකක් ගැහැණියි අඩුම දේ | **අවුරුදු ගණනක්** battery එකක් පවතින්න ඕන |
> | Throwaway memory, OS ගැටලු බරක් නොවේ | **එක මුලිල් memory leak** = crash |
>
> 🎓 **Skills ටික transfer වෙනවා** — නමුත් **constraints ඔබේ instincts flip කරනවා.**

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
   ▶ ඔබ මෙහි — Week 4: **මයික්‍රොකර්ටලර්** (senses & muscles ධාවනය
     කරන controller) **සහ ඒක ජීවත් කරගෙන යන power**
```

### 📅 මේ සතියේ Roadmap (6 parts)

```
1. 🔲 The microcontroller      — a whole computer on a chip
2. 🔲 Firmware & cores         — how software runs; ARM Cortex-M
3. 🔲 Real chips & SoCs        — SAM, Nordic nRF, trade-offs
4. 🔲 Memory & real-time       — tiny limits, strict timing
5. 🔲 Power & energy           — battery එක නිසා design එක decide කරයි
6. 🔲 Selecting an MCU         — capability, power & cost balance
```

---

# Part 1: Microcontroller එක සහ එහි Firmware

## 1.1 🟢 Chip එකක ඇති Computer එකක් (A Computer on a Chip)

> **MCU එකක් එකම chip එකක** CPU, memory සහ peripherals **integrate කරයි** — ඒය **control කිරීමට** හදා, general computing වලට නොවේ.

### 🔴 MCU vs MPU — සම්පූර්ණ වෙනස්කම

| | **Microcontroller (MCU)** | **Microprocessor (MPU)** |
|---|---|---|
| **Integration** | CPU + memory + peripherals **on-chip** | CPU only; external RAM & storage |
| **Memory** | **kilobytes** of RAM | **gigabytes** of RAM |
| **Software** | bare-metal / RTOS (**no OS**) | **full OS (Linux)** |
| **Power** | **microamps–milliamps** | **watts** |
| **Best for** | sensing & control (**අපගේ focus**) | gateways, vision, heavy compute |

🟢 **Easy Examples:**
- **MCU** = 🧠 ඔබේ ගල් අඩු sensor node / 🪥 Toothbrush motor controller / ⌚ Smartwatch chip
- **MPU** = 📱 Phone එකේ chip, 🍓 **Raspberry Pi** එක

### 🔴 Key Idea

> **MCU = self-contained සහ frugal (අඩු පරිභාවිත).**
> **MPU = powerful නමුත් hungry (බලය ගොඩක් අයිමයි).**
> ### 🔋 **Battery sensor node එකකට MCU එක ජයගනීමයි!**

---

## 1.2 MCU එකක් ඇතුළේ මොකද?

සියලුම blocks **එකම silicon කටුපාඩයක** ඇත — **internal bus එකකින්** එකට connect:

```
                         ┌──────────────────────────────┐
                         │        internal bus          │
   ┌───────────┐   ┌───────────┐   ┌───────────┐   ┌───────────┐
   │ CPU core  │   │   Flash   │   │   SRAM    │   │   Clock   │
   └─────┬─────┘   └───────────┘   └───────────┘   └───────────┘
         │
   ┌─────┴─────┬───────────┬────────────┬──────────┬──────────┐
   │   GPIO    │ Timers/PWM│  ADC/DAC   │ UART/SPI │   I²C    │
   └───────────┴───────────┴────────────┴──────────┴──────────┘
```

| Block | කුමක්ද? |
|---|---|
| **CPU core** | ඇත්තටම **තීරණ ගන්නා** කොටස — logic run කරයි |
| **Flash** | **මවටාව (program) store** කරන storage |
| **SRAM** | **Variables, stack, heap** තබන storage |
| **Clock** | සියලුම දේ **කොච්චරද ඉක්මමට** කරන බලය |
| **GPIO** | ලෝකයට **pin** (Week 3) |
| **Timers / PWM** | කාලංගතය + PWM (Week 3) |
| **ADC / DAC** | Analog ↔ Digital හරවීම |
| **UART / SPI / I²C** | Serial buses (Week 3) |

### 🔴 Key Idea

> **එකම chip එකක** තිබීම = **අඩු cost, අඩු power, සරල board** ✅
> නමුත් = **resources ඉතා කුඩා:** **kilobytes, gigabytes නොවේ!** 😬

---

## 1.3 🟢 Embedded Firmware

> **Firmware** = MCU එකේ **flash එක තුළ ගබඩා වන** උපාංගය ධාවනය කරන program එක.

ක්‍රම ප්‍රධාන 2ක් ඇත:

### 🅰️ Bare-metal (super-loop) — **ඉතා සරල**

```cpp
setup();                    // එක පාරක් පමණක්: initialize
while (1) {                 // ♾️ අනතරත ලූපය
    read_sensors();         // 👁️ sense
    process();              // 🧠 decide
    drive_actuators();      // ⚡ act
}
```
- ✅ **සරල, කුඩා, predictable**
- 📨 **Urgent events සඳහා interrupts** භාවිත කරයි
- 🟢 **Easy Example:** Microwave oven එකක කාලය — ඔබ තවමත් button press නොකරනකොට timer run කරයි, ඒත් door එක open කළොත් **ක්‍රමයක් නිවැරදියෙන් නවතියි** = interrupt!

### 🅱️ RTOS (Real-Time OS) — **උදා: FreeRTOS, Zephyr**

```
   ┌──────────┐  high  ┌──────────┐  low  ┌──────────┐
   │ Task A   │◀───────│ Task B   │◀───────│ Task C   │
   │(sensor)  │        │(control) │        │(comms)   │
   └──────────┘        └──────────┘        └──────────┘
          │                   │                   │
          └───────────────────┴───────────────────┘
                       ⏰ Scheduler
              (priority අනුව අතරුරු මාරු කරයි)
```

- 🎯 **Priorities සහිත multiple tasks**
- ⏰ **Scheduler** ඒවා අතර **switch** කරයි
- 🧰 Services: **timers, queues, mutexes**
- ✅ **Complex, concurrent apps** සඳහා පහසු
- ❌ **RAM කිහිපයක් වැය කරයි** (overhead)

🟢 **Easy Example:**
- **Bare-metal** 🍳 = Chef **එකක්** — එක කම්කරුවෙක්, එකම plan එක, **tightly controlled** timing
- **RTOS** 🏨 = **Restaurant kitchen** — Chefs කිහිප දෙනෙක් (tasks), **ඇණවුම් අනුපිළිවෙල** (priorities), **ඇණවුම් pass කරන** queue — නමුත් **ලොකු කාමරයක්** (RAM) ඕන!

### 🔴 Key Idea

> ### **Classic trade-off:**
> **Bare-metal** → simplicity සහ **කුඩා footprint** ට
> **RTOS** → **complexity overhead එක justify කරන විට**

---

## 1.4 🟢 Firmware Toolchain

ඔබේ code **ඔබ ලියන යන්නේ තනියම යන්නේ නැති** machine එකක — ඒකම **workflow එක හැටි කරයි:**

```
  ① Write              ② Compile        ③ Link          ④ Flash        ⑤ Debug
  ───────              ─────────        ──────          ──────         ──────
  C / C++     ──▶   cross-compiler  ──▶ one binary  ──▶ into the MCU ──▶ JTAG / SWD
  (source code)      (target: MCU CPU)  (.hex / .bin)    (program ලියනවා)  (hardware link)
```

🟢 **Easy Example:**
ඔබ **ඔබේ PC එකේ** (Intel x86 CPU) **C++** ලියනවා, නමුත් **ESP32 (Xtensa CPU)** එකේ run කරනවා. ඒකට **cross-compiler** ඕන — target CPU එකටම translate කරන්න!

### 🔴 Key Idea — "Embedded" යනු මොකක්ද?

> **"Embedded" කියන්නේ ඔබේ code වෙනත් machine එකක ධාවනය වෙන බවයි.**
> - ඒකට **cross-compiler** එකක් ඕන (MCU එකේ CPU target කරයි)
> - **chip එකේ terminal එකක් නැත** → binary එක **flash** කරලා, **JTAG/SWD** මගින් debug කරයි

### 🟣 Firmware Layering

```
┌──────────────────────────────────────────────┐
│         your application ඔබේ code           │  ← 👤 ඔබ
├──────────────────────────────────────────────┤
│   libraries  /  RTOS  (FreeRTOS, Zephyr)     │
├──────────────────────────────────────────────┤
│        HAL  /  drivers  (drivers)            │
├──────────────────────────────────────────────┤
│              hardware (silicon)              │  ← ⚙️ silicon
└──────────────────────────────────────────────┘
```

> 🎓 **මේක separation of concerns එකක්** — ඔබ දැනටමත් දන්න app එකක **layers** ඉන්නවා කියලා! ඒක **silicon දක්වා** push කරලා තියෙන්නේ මේකයි. 🧅

---

# Part 2: Cores, Chips, Memory & Real-Time

## 2.1 🟢 ARM Cortex-M Family

> නවීන MCUs ගොඩක් **ARM Cortex-M core එකක් license කරගන්නවා** — ඒකක් නිසා **tools, code, skills vendors අතර එකම යනවා!**

| Core | ගුණය |
|---|---|
| **Cortex-M0 / M0+** | **ඉතාමත් කුඩා, අඩුම power** — ARM cores අතුළේ **ඉතාමත් efficient** |
| **Cortex-M3** | **Balanced**; full Thumb-2, වැඩි peripherals සහ performance |
| **Cortex-M4** | **DSP instructions** සහ **optional FPU** එකක් (signal processing) |
| **Cortex-M7** | Caches සහිත **ඉහළ performance** — demanding edge workloads සඳහා |

### 🔴 Key Idea — "Learn one, learn them all"

> **සියලු Cortex-M cores ම share කරන දේ:**
> - 🟢 **Thumb-2 ISA** (instruction set)
> - 🟢 **NVIC** — interrupt controller
> - 🟢 **SysTick** timer
>
> 🎓 **ඒක නිසා:** code එකක් ඉගෙනගත්තම ඔබට **vendor change කරන්න පුළුවන්** — මුළු ARM ecosystem එකටම skills carry!

🟢 **Easy Example:**
Programming **language** එකක් ඉගෙනගත්තාට Java සහ Kotlin දෙකටම පුළුවන් — **syntax වෙනස්, concept එකම**. Cortex-M එකත් එහෙමයි — **ASM/C කොටස පමණක් වෙනස්**, peripherals/register maps විතරයි!

---

## 2.2 🔴 System-on-Chip (SoC)

> **SoC එකක් MCU එකට radio එකක් සහ analog blocks එකක් එකතු කරයි** — **කුඩා, ලාබ, අඩු power wireless IoT හැටිදයි.**

```
            WIRELESS SoC  —  ONE DIE (එකම chip එකක)
   ┌────────────────────────────────────────────┐
   │  MCU core  │  Flash + RAM  │  Radio       │
   │            │               │ (BLE / Wi-Fi) │
   │            │  ADC / timers                 │
   └────────────────────────────────────────────┘
      📦 Smaller    💰 Cheaper     🔋 Lower power
```

| ප්‍රතිලබ්ධ | ඇයි?
|---|---|---|
| **Smaller** | board එකේ **parts කිහිපයක් අවමයි**
| **Cheaper** | **bill of materials (BOM) අඩුයි**
| **Lower power** | **tight integration** නිසා
| **Examples** | **Nordic nRF**, **Espressif ESP32**

### 🔴 Key Idea

> ### **SoC යනු modern wireless IoT එක අතිකාලීන කරන එකයි** — radio එකක් සහිත **පුළුර්ණ computer එකක් කුඩා die එකක!**

🟢 **Easy Example:**
- **Old school:** MCU chip එකක් + **තවත්** radio module එකක් = 2 parts, ලොකු board එකක්, ලොකු power
- **Modern SoC:** **එකම** chip එකක = 1 part, කුඩා board, අඩු power ✅

---

## 2.3 🟢 Real Families: SAM සහ Nordic nRF

**නම් දන්න ඕන Cortex-M families 2ක්:**

| Atmel / Microchip **SAM** | Nordic **nRF** (BLE on a chip) |
|---|---|
| **SAMD21** — Cortex-M0+, **Arduino Zero chip** | **nRF51822** — Cortex-M0, 16 MHz, 256/32 KB, **BLE** |
| **SAM L** — **ultra-low-power** line | **nRF52 / nRF53** — Cortex-M4F, **BLE 5**, වැඩි memory |
| **SAM 3 / 4 / E** — M3 / M4 / M7, වැඩි performance | **SoftDevice** — Nordic ගේ **pre-qualified BLE stack** |

> 🔴 **Key Idea:** **දෙකම Cortex-M** → **ARM tools සහ ඔබේ code මුළු range එකටම carry වේ!**

🟢 **Easy Example:** **SoftDevice** එක = Bluetooth **ක්‍රමය කරන vendor කෙනෙක්ගේ certified, tested එකක්** — ඔබටම implement කරන්න ඕන නැහැ! (ඔබගේ app code කුඩායි, reliability ඉහළයි)

---

## 2.4 🔴 ඔබගේ ඇස් ඉවත් කරන්න! මෙච්චර කුඩාද?

| Device | Core | Clock | Flash / RAM | Wireless |
|---|---|---|---|---|
| **ATmega328P** | AVR **8-bit** | 16 MHz | 32 KB / **2 KB** | — |
| **SAMD21** | Cortex-M0+ | 48 MHz | 256 KB / 32 KB | — |
| **nRF51822** | Cortex-M0 | 16 MHz | 256 KB / 32 KB | **BLE** |
| **STM32F4** | Cortex-M4F | 168 MHz | **1 MB** / 192 KB | — |
| **ESP32** | Xtensa **dual** | 240 MHz | 4 MB / 520 KB | **Wi-Fi + BLE** |

### 🔴 Key Idea — මෙතන බලන්න ඇති **පරිමාතය!**

> **RAM කිලිග්‍රෑම කිහිපයක්** — **megahertz clocks**
> ### 🎓 PC එකකට **දක්වා ගණනක්** කුඩායි!
>
> 🟢 **ATmega328P RAM = 2 KB.** ඔබගේ **laptop එකේ RAM = 8–64 GB.**
> 8 GB = 8,000,000 KB → **ඔබගේ Arduino එකට වඩා පුරාතම 4,000,000 ගණනක් කුඩා!**

> 🤯 **ඔබේ laptop එකේ ධනවත් program එකක් (`Chrome`) Arduino එකකට දැම්මනම් → memory මදි! ඒක ඔබේ "resources ඉතාමත් කුඩා" බව පෙන්වයි!**

---

## 2.5 🟢 Memory: ඉතාමත්ම කුඩා සහ Mapped

| Memory | වර්ගය | මොකද තියෙන්නේ? | Power off කළොත් |
|---|---|---|---|
| **Flash** | **Non-volatile** | firmware & constants | ✅ **ඉනිලි පවතී** |
| **SRAM** | **Volatile** | variables, **stack & heap** | ❌ **අතුරුදහන් වේ** |

### 🔴 Memory-Mapped I/O — ඉතාමත් වැරදිටයි

> **CPU එකට memory සහ peripherals දෙකම එකම address space එකකින් පෙනෙනවා!**
> ### **Register එකකට write කිරීම = pin එකකඊ set කිරීම!**

```
   Peripherals   SRAM   Flash   Vectors
   ┌─────────┬───────┬───────┬──────────┐
   │ 0x4000… │0x2000…│0x0000…│ 0x0000…  │
   └─────────┴───────┴───────┴──────────┘
   ▲         ▲       ▲       ▲
   │         │       │       └── interrupt vector table
   │         │       └────────── firmware code
   │         └────────────────── variables
   └──────────────────────────── peripherals
        ↑ එක address space — memory-mapped I/O!
```

🟢 **Easy Example:**
```c
// Peripheral එකක register එකකට literal address එකක් write කිරීම
*(volatile uint32_t *)0x40021000 = 0x55;   // GPIO port එක set කරයි!
// 💡 මේක function call එකක් නොවේ — ඒක **ඇත්තටම memory එකකට write කිරීමක්!**
```

### 🔴 Watch Out! Stack Overflow

> **කුඩා MCU එකක memory protection නැත** — ඒකකගේ **runaway stack** ඔබේ variables **නිහඬව කැඩගන්න** පුළුවන්.
>
> 😱 **දැනුම් error එකක් නැත:**
> - **Segfault නැත** ❌
> - **Warning නැත** ❌
> - සරලව **අන්ධ වෙනස් හැසිරීම** විතරයි 😵‍💫 (කිසිදු bug එකක් නැති මෙන්!)
>
> 🟢 **සැබෑ ජීවිත උදාහරණය:** ඔබේ smart device එක **සතියකට එක පාරක්** "mysteriously" reboot වෙනවා — හේතුව: **stack overflow** (ඔබට crash වුණු එක නොදන්නා!) 🔄
>
> ### 🛡️ **ආරක්ෂාව:** **recursion** සහ **ලොකු local arrays** (e.g. `int buf[4096]`) ප්‍රවේශමත්තයි!

---

## 2.6 🔴 Real-Time Behaviour

> **IoT tasks ගොඩක් real-time:** පිළිතුර **නිවැරදි කාලයට** එන්න ඕන — **හැම වතාවකම!**

### 🟢 අදහස 4ක්

| අදහස | අර්ථය | 🟢 Easy Example |
|---|---|---|
| **🎯 Determinism** | **එකම input එකට එකම predictable, bounded time** | 🎰 Lottery machine එක: button ඔබලා ඇතුළට number එක **සැමවිටම 5 තත්පරයකින්** එනවා — random **නැත** (ඒත් winning number random! 🎲) |
| **⏱️ Latency** | event එකෙන් response එකට **delay** — **bounded** | 🏎️ Reaction time: brake ගන්න button ඔබලා car නවතින තරමට reaction time. **ඒක bound එකක් නොවේ = අනතුරුදායකයි!** |
| **🐌 WCET** | **Worst-Case Execution Time** — **අඩුම (slowest) path එකට plan කරන්න** | 🏗️ Bridge එකක ඉන්න **අඩුම වේගය** එක ගණනයට ගන්නවා — **traffic එක වැඩි වෙනකොට!** |
| **🔴 Hard vs Soft** | **Hard:** deadline miss = **failure**. **Soft:** පමණක් **degraded** | 🎮 Airbag = **HARD** (මිනිස් ජීවිතය!). 🎬 YouTube buffering = **SOFT** (අඩු හොඳකමක් 😕) |

### 🟣 CS Lens — මේක normal programming **ට පටහන් යනවා!**

> ### 🔄 **ඔබේ instinct INVERT වෙනවා:**
> | Normal programming | Real-time programming |
> |---|---|
> | **Average case** optimise කරනවා | **Worst case (WCET)** බලනවා |
> | "බොහෝ විට වේගවත් ඇති" | "**සෑම විටම** සීමාවෙන් ඇතුළට" |
> | Raw speed වැදගත් | ### **Predictability > Speed** 🏆 |
>
> **RTOS එකක් දෙන්නේ:** **preemptive, priority-based scheduling** — ඒකින් **ඉතාම ප්‍රමුඛ task එක පළමුව run වෙනවා!**

---

## 2.7 🟢 Interrupts සහ NVIC

> **Polling** නොකර, **interrupt** එකක් භාවිතයෙන් hardware එක **event එක සිදුවන මොහොතම** CPU එකට signal කරනවා — **ඉක්මමග සහ power-saving!**

```
   Event                      NVIC                  ISR                 Resume
   (pin, timer,  ──▶   ranks by priority  ──▶  short handler  ──▶  back to main
    UART, ...)                   (Cortex-M)                        loop
        ▲
        │  "මන්දගතව poll කරලා
        │   බලාගෙන ඉන්නේ නැත!
        │   Event එක ආවම signal!"
        └──────────────── interrupt ────────────────
```

### 🟢 NVIC = Nested Vectored Interrupt Controller

> **Cortex-M cores සියල්ලම තුළ built-in!** එය:
> - 🏅 Interrupts ට **priority අනුව rank** කරයි
> - 🔀 **Nesting** support කරයි (ඉතාම ප්‍රමුඛ interrupt එකක් තුළ **අඩු ප්‍රමුඛ interrupt එකක්** run කරන්න පුළුවන්)

### 🔴 Key Rule — ISR කෙටියුත් තබන්න!

> ISR එක **අවම කරන දේ** කරයි, **flag එකක් set** කරයි, ඒකට **පසු** අනිත් දේ main loop එකේ කරයි:
>
> ```cpp
> volatile bool rx_ready = false;   // 🔴 volatile! නැතිනම් compiler optimize කරලා flag එක මකයි!
>
> void UART_ISR() {
>     rx_byte = UDR;      // ⚡ ඉක්මමටම: byte එක ගන්න (hardware register එක ක්‍රියායත් කළ යුතුයි!)
>     rx_ready = true;    // ⚡ ඉක්මමටම: flag set කරයි (ඔක්කොම!)
> }
>
> while (1) {
>     if (rx_ready) {             // 🔽 පටවා පසු දිගු කාලගත කාර්ය මෙතන
>         process(rx_byte);      //    (මෙහි දිගු code run කරනවා නම්
>         rx_ready = false;       //     high-priority events
>     }                           //     delay වෙනවා!)
> }
> ```
> 😱 **ඇයි?** ඔබගේ ISR ඉතා දිගු නම් **ඉතාම ප්‍රමුඛ event** (උදා: 🚨 emergency button) **ප්‍රතිචාරයක් ලබාදෙන්නේ නැත!**

### 🔴 Key Idea

> **Interrupts මගින් power ද save කරනවා:** CPU එක **sleep** වෙන්න පුළුවන්, **interrupt එකක් සිදුවන විටම** wake වෙන්න! 😴 ➜️

🟢 **Easy Example:** **ඔබේ alarm clock** 🔔 — ඔබ **නිදිලා තියෙනවා** (CPU asleep), alarm ring **කියවලා** (interrupt) ඔබ **අවදානයි!** (wake) — ඒ නිසා ඔබ **නිදගත් තත්පර ගණන අඩුයි** = battery එක save! 🔋

---

## 2.8 🟢 On-Chip Peripherals

> **Peripherals** = CPU එකට **එකවර කාර්ය කරන** dedicated hardware blocks — **මේක MCU එකක ඇති ඇත්ත බලය!**

| Peripheral | කුමක්ද කරයි? | 🟢 Easy Example |
|---|---|---|
| **GPIO** | digital pins | 🔴 Button, 💡 LED |
| **ADC / DAC** | analog I/O | 🌡️ Temperature, 🔊 Audio out |
| **Timers / PWM** | timing, motor drive | 🌀 Motor speed, LED dimming |
| **UART/SPI/I²C** | serial buses | 📡 GPS, SD card, sensors |
| **DMA** | **data මාරු කරයි, CPU නොවේ!** | 🚚 ඔබගේ data පටුව **delivery van** එකෙන් යනවා (courier!) — ඔබ ඒක ලියනවා නැත 🚀 |
| **RTC** | clock & **wake-up** | ⏰ RTC alarm එකක් = "මිනිත්තුවට එක පාරක් අවදානයි" |
| **Watchdog** | **hung program එකක් reset** කරයි | 🐕 Watchdog: ඔබ ගොඩන් නැතිනම් (program hang) watchdog එක **bite** කරලා system එක **restart** කරයි! |
| **Crypto / RNG** | security | 🔐 Encryption, secure boot |

### 🔴 Key Idea — මේක MCU එකක **ඇති ඇත්ත බලය!**

> ### **CPU ට ඉඩ දෙන්න — peripherals සහ radio ට කරන්න ඉඩ දෙන්න.**
> ඒවා කොහොමද කරන්නේ:
> - ✅ **ඉක්මමට අවසන් කරයි** (shorter active time)
> - ✅ **Energy save කරයි** (CPU sleep වෙලා ඉන්න පුළුවන්!)

🟢 **Easy Example:** 📸 **Camera photo ගන්න**
- ❌ **CPU:** photo එක memory එකට **byte by byte copy** කරයි — **CPU 100% busy** = ලොකු power
- ✅ **DMA:** camera එකම **කෙළින්ම memory එකට** ලියයි, **CPU නිදගස්** යයි (idle) — අඩු power ✅

---

# Part 3: Power, Energy & Selection

## 3.1 🔴 ඇයි Power තමයි අතික්‍රම අමාරු Constraint එක?

> IoT devices ගොඩක් **කුඩා battery එකකින්** ධාවනය වෙනවා (හෝ **energy harvest** කරනවා) — **මාස ගණනක් හෝ අවුරුදු ගණනක්** කිසිදු recharge නොකර.
> ### 🔋 **Speed නොවේ, POWER එක තමයි design එක decide කරන්නේ!**

| හේතුව | විස්තරය |
|---|---|
| 🔋 **Battery life is king** | **recharge කරන්න node එකකට යන්න ඕන නම්, ඒක එහි අරමුණ අසාර්ථකයි!** |
| 🪙 **Tiny budgets** | **coin cell එකක් ≈ 225 mAh විතරයි** — ඒක ප්‍රඥාවන්දායකව භාවිත කරන්න |
| 🌡️ **Heat & size** | අඩු power = **කුඩා, සීතල, ලාබ** devices |
| ☀️ **Harvesting** | **solar / RF** එකෙන් **microwatts විතරයි** — **එක μA ක්වත් important!** |

🟢 **Easy Example:**
- 🚗 **GPS tracker** — අයිරට **car එකේ socket** එකේ plug කරන්න පුළුවන් (ලොකු battery එකක් ඕන නැත)
- 🏔️ **Mountain weather station** 📡 — කඩේ **කොයිතරද බලය?** → **Solar + battery** හෝ **energy harvest** — **වසර ගණනක්** එකක් battery charge කරන්න නැහැ!

---

## 3.2 🔴 Power vs Energy — Fundamentals

| | සමීකරණය | එකක් | අර්ථය |
|---|---|---|---|
| ⚡ **POWER** | **P = V × I** | **watts** | **භාවිත කිරීමේ rate එක** (කොච්චර fast ද?) |
| 🔋 **ENERGY** | **E = P × t** | **joules** හෝ **mAh** | **මුළු ප්‍රමාණය** (කොච්චර දිගටද?) |
| ⚡ **DYNAMIC** | **P ∝ C V² f** | — | **switching වලදී** — voltage සහ clock |

### 🟢 Dynamic vs Static Power

| | කුමක්ද කරයි? | ඉතාමත් වැදගත් වෙන්නේ |
|---|---|---|
| **Dynamic power** | transistors **switch** කිරීමෙන් burn වෙන. **V²** සහ **f** ට scale | **Active** (ඔබ run කරන විට) |
| **Static (leakage) power** | **Idle ඉන්නවත් leak** වෙනවා (μA / nA) | **Deep sleep** (ඒකට මදිද!) |

### 🔴 Key Idea — කුමන strategy එක කොච්චර powerful ද?

> ### 🔋 **ඔබගේ instinct අනුව:**
> | Action | Effect |
> |---|---|
> | ⬇️ **Voltage අඩු කරනවා** | **වඩාත්ම powerful!** (squared ලෙස!) 🏆 |
> | ⬇️ **Clock අඩු කරනවා** | **linearly** උදව් කරයි |
> | ✂️ **Leakage කපනවා** (sleep) | **Sleep වලට ජයගනීම!** 🏆 |

### 🟢 Worked Example: Dynamic Power එක V² එකට ආසන්ගයි

> **තත්ත්තාව:** supply voltage **3.3V → 1.8V** (same clock)

```
   ratio = (1.8 / 3.3)²
        = 0.545²
        ≈ 0.30
```

### 💡 Key Insight

> **~45% ක voltage cut එකක් dynamic power එකට ~30% දක්වාම කඩකරයි!**
> 🎓 **මේකයි Dynamic Voltage/Frequency Scaling (DVFS) ඉතාමත් effective කරන එකට හේතුව!**
>
> 🟢 **Easy Example:** **"45% අඩුකම ලැබුණා, 70% ඉතිරියි!"** — discounts වල **squared වාසිය**! 📉

---

## 3.3 🔴 Duty-Cycle Principle — Low-Power IoT ගේ Core Trick

> **ඉතාමත් වැඩි කාලය deep sleep** තුළ, **කෙටි active bursts** සඳහා **අවදානයම්** කරන්න.

```
   current
   mA  │      ▄▄▄          ▄▄▄          ▄▄▄          ▄▄▄
       │      ███          ███          ███          ███  ← active bursts
       │      ███          ███          ███          ███
   μA  │▁▁▁▁▁▁▁███▁▁▁▁▁▁▁▁▁███▁▁▁▁▁▁▁▁▁▁███▁▁▁▁▁▁▁▁▁▁▁███▁▁
       └──────────────────────────────────────────────────────▶ time
          sleep (μA)      sleep      sleep         sleep
              ↑                    ↑
       🔋 ඔබ ඉතාමත් වැඩි කාලය මෙතනම (μA level)

   💡 පරාසයක් = එකක active burst (sense + transmit) + deep sleep
   🔑 Active burst ඉතාමත් කෙටි නම් → sleep current එක average dominate කරයි → battery දිගු!
```

### 🔴 Key Idea

> ### **Active burst එක ඉතාමත් කෙටි නම්, කුඩා sleep current එක average එක dominate කරයි — සහ battery දිගු කරයි!**

🟢 **Easy Example:** 🐜 **ant colony** එකක්
- 🐜 **1% time** එකට දිගායන ලෙස **ගණනගත ලෙසම** කිරීම් කරයි
- 🐜 **99% time** එක **නිදිගෙන** energy save කරයි
- 🔋 ඒ **කුඩා කුඩා energy** එකකින් **අවුරුදු ගණනක්** colony එකක් ජීවත් කරයි!

---

## 3.4 🔴 Sleep States

> **ගැඹුරට sleep කරනවා → වැඩිපුරු ඉතිරීම** — නමුත් **ඉක්මමට wake වෙන්නේ නැත** සහ **අඩු දේ දියත්**!

| Sleep State | කුමක් වියදමද? | Current |
|---|---|---|
| **Run / Active** | **CPU + ඔක්කොම on** | **mA** |
| **Sleep / Idle** | **CPU off**, peripherals **on** | **~mA** |
| **Deep sleep / Stop** | **ගොඩක් off**, **RAM තබයි** | **~μA** |
| **Standby / Shutdown** | **almost all off** | **nA–μA** |

### 🔴 Key Idea — Wake Sources!

> ### **RTC alarm, GPIO edge, හෝ watchdog** → chip එක **අවශ්‍යතාවට** ආයෙත් ජීවමානය කරයි!

🟢 **Easy Example:**
| State | Analogy |
|---|---|
| **Run** | 🏃 ඔබ ධාවනය කරනවා (ඔක්කොම වැඩ කරනවා) |
| **Sleep** | 📖 ඔබ ඉඳගෙන **කියවනවා** (ඔබට ඕන දේ තාම ඇස තියෙනවා) |
| **Deep sleep** | 😴 ඔබ **නිදොස්** — RAM (ඔබේ thoughts) ඉන්නවා, alarm එකට wake වෙනවා |
| **Standby** | 🧊 ඔබ **deep freeze** — almost everything off, RTC clock පමණක් run වෙනවා |

🟢 **Easy Example (Watch):** ⌚
- **Run:** screen ON, GPS on, HR measuring
- **Sleep:** screen OFF, GPS on
- **Deep sleep:** screen OFF, GPS off, HR off — **ඒත් accelerometer ON** (raise-to-wake check කරන්න)
- **Standby:** **ඔක්කොම off** — ඔබ ඔබේ wrist **අතට** lift කරනකම් (GPIO edge) — wake!

---

## 3.5 🟢 Worked Example: Energy Budget (ඇත්තටම ගණනය!)

> **තත්ත්තාව:** CR2032 **coin cell** (≈ **225 mAh**) එකක sensor node එකක්
> - **මිනිත්තුවට එක පාරක්** — **0.1 s, 20 mA** ක් active
> - ඉතිරි time — **3 μA** sleep

### පියවර 1: Active charge / min

```
   20 mA × 0.1 s = 2.0 mA·s
```

### පියවර 2: Sleep charge / min

```
   0.003 mA × 59.9 s ≈ 0.18 mA·s
```

### පියවර 3: Average current

```
   I_avg = 2.18 mA·s ÷ 60 s ≈ 0.036 mA = 36 μA
```

### පියවර 4: Battery life

```
   225 mAh ÷ 0.036 mA ≈ 6250 hours ≈ 260 days (≈ 8.5 months)
```

### 🔴 දැන් බලන්න — **Sleep නොකළොත්:**

```
   225 mAh ÷ 20 mA ≈ 11 hours   😱 (පමණක් 11 පැය!)
```

### 💡 Key Insight

> ### ⏰ **Sleep නොකළොත්:** 11 hours 😱
> ### ⏰ **Sleep කළොත්:** 260 days (~8.5 months) ✅
> ### **Sleep එක තමයි "අනායෝජයක" node එකක් සහ "ප්‍රයෝජනවත්" node එකක් අතර වෙනස!**
> 🎓 **ඒක නිසා duty-cycling low-power IoT එකට **පුළුවන් කරයි!**

---

## 3.6 🔴 Energy Optimisation Strategies (6ක්)

| # | Strategy | ඇයි වැඩ කරයි? | 🟢 Easy Example |
|---|---|---|---|
| **1** | 😴 **Sleep aggressively** | **idle කාලයේ දීම්කම** deep sleep; events වලට පමණක් wake. **ලොකුම win!** 🏆 | 🚪 අයිරට නැති කාමරයක **lights off** — **අවශ්‍යයි නම් පමණක් on** |
| **2** | 🐢 **Minimise clock rate** | dynamic power **∝ frequency** — නමුත් slower clock = **දිගට** ගත වෙයි | 🚗 ගමන් කරන්න ඉතා මන්දගතව යන්න (slow drive) = **petrol save**, නමුත් trip **දිගට** |
| **3** | 🏃💨 **Race to sleep** | **ඉක්මමට වැඩ අවසන් කරලා deep sleep** — **ඉතා අඩු sleep current ජයගනීම!** | 🧹 "ඉක්මමට බඩ ගණනක් **ඉක්මමට** ගලවන්න" — **පරිපූර්ණය වෙන තරමට** work කරලා off වෙනවා (energy ගැනීම) |
| **4** | ⬇️ **Lower the voltage** | dynamic power **∝ V²** — කුඩා අඩු කිරීමක් ලොකු ඉතිරීමක්! (**DVFS**) | 📉 **Squared discount** — 45% අඩුකම → 70% power save! |
| **5** | 🔀 **Use parallelism** | **peripherals & DMA** වැඩ කරනකොට **CPU sleep** | 🤝 ඔබ office එකේ ඉඳගෙන **ඔබේ colleague ට අනෙක් අයිතිය දෙනවා** — ඔබ සහකාර කරනවා නැත (⚡save) |
| **6** | 📡 **Transmit less** | **radio එක ගොඩක් drain කරයි!** — **අඩුට එකපාරට, කුඩා දත්ත** | 📱 WhatsApp එකේ **"ok"** එකක් ගත්තොත් data අඩුයි — **ඔබ **data වියදමක්** save කරයි! |

### 🟣 CS Lens — "Race to Sleep" එක පුදුමයි!

> **මේක පුදුමයි** — ඔබ **faster** වැඩ කරන්නේ (more **instantaneous** power) **less total energy** භාවිත කරනවා!
>
> **ඇයි?** Chip එක **ඉක්මමට near-zero sleep current** එකට **ආපහු** යනවා!
> ### 🎓 **ඔබ optimize කරන්නේ speed නොවේ, ENERGY ට!**
>
> 🟢 **නිදහස් කාලයක් ඔබ ඔබේ rent එක ගන්නවා** (pay-per-use)
> - 🏠 ඔබ ඉන්නේ නැති වෙලාවක **ඉඳගෙන ගෙවන්න ඕන නැහැ!**
> - ⏱️ ඒත් **ඔබ ඉක්මමට ආපහු එන්න** ඕන — **දිගට ඉඳගෙන ඉන්න එපා!**

---

## 3.7 🔴 Microcontroller එකක් තෝරන ආකාරය

මේ අනුපිළිවෙලට ඔබේ **task එකට අනුව** සලකන්න:

| අනුපිළිවෙල | ප්‍රශ්නය | 🟢 Easy Example |
|---|---|---|
| **1** | **Compute & memory** — core, clock, flash/RAM | 🎮 ඔබට **games ගහන්න** ඕනද (ඔබේ phone), නැත්නම් **calculator** ඕනද? |
| **2** | **Peripherals & I/O** — ඔබට ඕන ADCs, buses, timers | 🔌 ඔබට **ADC 3ක් සහ I²C 1ක්** ඕනද? |
| **3** | **Power & energy** — **sleep currents, modes, battery target** | 🔋 ඔබගේ device එක **අවුරුදු 2කට** යන්න ඕනද? |
| **4** | **Connectivity** — **built-in radio (SoC)** ද **external** ද? | 📡 Radio එක chip එකේ **තියෙනවා** ද (SoC) නැත්නම් **වෙනත් එකක්** ගැලපෙනවද? |
| **5** | **Real-time needs** — determinism, interrupts, RTOS ඕනද? | ⏱️ ඔබේ task එකට **hard deadlines** තියනවද? |
| **6** | **Cost & ecosystem** — unit cost, tools, community, supply | 💰 ඔබට **10,000 units** ගන්න ඕනද? ඒකට **tooling සහ community** ඕන! |

---

## 3.8 🟢 Worked Example: Wireless Sensor Tag එකක් තෝරන්න

> **Task:** coin-cell **BLE tag** එකක් — **මිනිත්තුවට එක පාරක්** temperature read කරයි — **අවුරුදු 1කට වඩා** පවතින්න ඕන. කුමක්ද?

| Device | Verdict |
|---|---|
| ❌ **ATmega328P** | **radio නැත**, 8-bit, **sleep current ඉහළ** — battery BLE සඳහා හදන්න **නොයුතුයි** |
| ⚠️ **STM32F4 + radio** | **powerful නමුත් power-hungry** + **වෙනත් radio එකක්** ඕන — **overkill** |
| ⚠️ **ESP32** | **Wi-Fi/BLE සහ ඉක්මමගතයි**, නමුත් **active power ඉහළ** — **mains-powered** දේවලට හොඳයි |
| ✅ **nRF52 SoC** | **Cortex-M4F + BLE 5 එකම chip එකේ**, **deep-sleep μA level** — coin-cell BLE tag එකකට **ideal!** 🏆 |

### 💡 Key Insight

> ### **ජයගරුව සියලුමගෙන් ප්‍රබලම chip එක නොවේ —**
> ### **ඒක ඔහුගේ integration සහ sleep current එක **ඔබේ job එකට ගැලපෙන** chip එකයි!**
>
> 🎓 **Fit beats raw power.** ඔබේ job එකට **ගැලපෙන** එක තෝරන්න!

---

# 🔑 ප්‍රධාන අවබෝධ (Key Takeaways)

| # | අවබෝධය |
|---|---|
| **1** | **MCU එකක් තමයි chip එකක computer එකක්.** CPU, memory, peripherals — **control කිරීමට** හදා, general computing වලට නොවේ |
| **2** | **Firmware metal එකට කියළා ඇති.** Bare-metal හෝ RTOS; **ARM Cortex-M family** යනවා core dominance එක |
| **3** | **Resources ඉතාමත් කුඩා.** **Kilobytes of RAM** සහ **strict real-time deadlines** — **දෙකටම ගරු කරන්න** |
| **4** | **Peripherals වැඩ කරයි.** **DMA, timers, radios** වලට offload කරලා CPU ට **sleep** කරන්න ඉඩ දෙන්න |
| **5** | **Power තමයි design එක decide කරන්නේ.** ගැඹුරට sleep, energy budget — **battery එක පැය නොවේ, අවුරුදු ගණනක් පවතිනවා** |

---

# 📝 ස්වයං පරීක්ෂණ ප්‍රශ්න (Self-Check)

| # | ප්‍රශ්නය |
|---|---|
| **Q1** | MCU එකක් සහ MPU එකක් අතර **වෙනස්කම 3ක්** ලියන්න |
| **Q2** | MCU එකක් ඇතුළේ ඇති **block වර්ග 4ක්** නම් කරන්න (ඔක්කොම internal bus එකෙන් එකට) |
| **Q3** | **Firmware** කුමක්ද? **Bare-metal super-loop** සහ **RTOS** අතර වෙනස පැහැදිලි කරන්න |
| **Q4** | ඇයි embedded development ට **cross-compiler** එකක් සහ **hardware debug link (JTAG/SWD)** එකක් අවශ්‍යද? |
| **Q5** | **ARM Cortex-M** cores ඔක්කොම **share කරන** දේ මොකක්ද? එය developer කෙනෙකුට ඇයි important? |
| **Q6** | **SoC** එකක් MCU එකට **මොකද එකතු** කරයි? Wireless IoT වලට ඇයි ඒක මධ්‍යයි? |
| **Q7** | **Flash** සහ **SRAM** වෙනස පැහැදිලි කරන්න. **කුමක්ද scarcest resource**? කුඩා MCU එකක **stack overflow** ඇයි dangerous? |
| **Q8** | **Determinism, Latency, WCET** define කරන්න. **Hard vs Soft** real-time deadline අතර වෙනස කුමක්ද? |
| **Q9** | **Interrupt** එකක් කුමක්ද, **NVIC** එකක් කුමක්ද, **ISR කෙටියුත් තබන්න** ඇයි? |
| **Q10** | **Power** සහ **Energy** formula ලියන්න. Dynamic power **voltage** සහ **clock** එකට කොහොමද කොච්චරටද වෙනස් වෙන්නේ? |
| **Q11** | **Duty-cycle principle** එක පැහැදිලි කරන්න. Battery-powered IoT ට ඇයි එය පුළුවන් කරයි? |
| **Q12** | මේ sleep states **ඉහළ current සිට පහළට** order කරන්න: **Deep sleep, Run/Active, Standby, Sleep/Idle** |
| **Q13** | 225 mAh cell එකක node එකක් මිනිත්තුවට එක පාරක් 0.1 s ක් 20 mA දීමට අවදානය වී, 3 μA දී **sleep** කරයි. **එහි average current** සහ **battery life** ගණනය කරන්න. **Sleep නොකළොත්** කොච්චරද? |
| **Q14** | Coin-cell BLE tag එකක් අවුරුදු 1කට වඩා **පවතින්න** ඕන — **nRF52 SoC** ඇයි **ESP32** හෝ **ATmega328P**ට වඩා හොඳ? |

---

# ✅ පිළිතුරු (Self-Check Answers)

## A1. MCU vs MPU — වෙනස්කම 3ක්

1. **Integration:** MCU = CPU + memory + peripherals **on-chip** / MPU = **CPU only**, external RAM & storage
2. **Memory:** MCU = **kilobytes** of RAM / MPU = **gigabytes** of RAM
3. **Software & Power:** MCU = **bare-metal/RTOS (no OS)**, **μA–mA** / MPU = **full OS (Linux)**, **watts**

🎓 MCU → **sensing & control** / MPU → **heavy compute, gateways**

## A2. MCU ඇතුළේ block 4ක්

**CPU core, Flash, SRAM, Clock, GPIO, Timers/PWM, ADC/DAC, UART/SPI/I²C** — ඕනෑම 4ක්.
🔑 සියල්ලම **එකම die එකක**, **internal bus එකෙන්** එකට එකතු වේ.

## A3. Firmware, Bare-metal සහ RTOS

**Firmware** = MCU එකේ **flash එක ඇතුළේ** ගබඩාව උපාංගය ධාවනය කරන program එක.

| | **Bare-metal** | **RTOS** (FreeRTOS, Zephyr) |
|---|---|---|
| ආකෘතිය | `setup()` + `while(1)` super-loop | **Multiple prioritised tasks** + **scheduler** |
| Services | Interrupts | **Timers, queues, mutexes** |
| වාසි | **කුඩා, predictable** | **Complex concurrent apps ලේසියි** |
| අවලාප | — | **RAM කිහිපයක් වැය** |

## A4. ඇයි Cross-compiler සහ JTAG/SWD?

ඔබේ code එක **build කරන machine එකට වඩා වෙනත් machine එකක** ධාවනය වෙනවා නිසා:
- **cross-compiler** → MCU එකේ CPU target කරයි
- **chip එකේ terminal එකක් නැත** → binary එක **flash** කරලා, **JTAG/SWD** hardware link එකකින් inspect කරයි

## A5. Cortex-M ඔක්කොම share කරන දේ

**Thumb-2 ISA, NVIC interrupt controller, SysTick timer** 🎯

🎓 **ඇයි important?** **Tools, code, skills vendors අතර carry වෙනවා** — **එකක් ඉගෙනගත්තම ඔක්කොමම ඉඳලා!**

## A6. SoC එකක්

MCU එකට **radio (BLE/Wi-Fi)** සහ **analog blocks** **එකම die එකේ** එකතු කරයි.

🎓 **ඇයි wireless IoT වලට මධ්‍යයි?** ඒක නිසා devices **කුඩා, ලාබ, අඩු power** වෙනවා — ඒකම wireless IoT ට ඕන (උදා: Nordic nRF, ESP32).

## A7. Flash vs SRAM, සහ Stack Overflow

| | **Flash** | **SRAM** |
|---|---|---|
| වර්ගය | **Non-volatile** | **Volatile** |
| තියෙන දේ | firmware & constants | **variables, stack & heap** |
| Power off | ✅ ඉනිලි | ❌ අතුරුදහන් |

😱 **SRAM = scarcest resource!**
කුඩා MCU එකක **memory protection නැත** → runaway stack එකක් **නිහඬව variables කැඩගන්න** පුළුවන් — **crash එකක් නැත, warning එකක් නැත, අන්ධ වෙනස් behaviour එකක් විතරයි!**

## A8. Determinism, Latency, WCET, Hard vs Soft

- **Determinism:** එකම input එකට **හැම වතාවකම** predictable, **bounded** time
- **Latency:** event → response **delay** (bounded විය යුතුයි)
- **WCET:** **Worst-Case Execution Time** — **අඩුම (slowest) path** එකට plan කරන්න
- **Hard deadline missed = failure** (🎮 airbag) / **Soft missed = mere degradation** (🎬 YouTube buffering)

## A9. Interrupt, NVIC, ISR කෙටි තබන්නේ ඇයි

- **Interrupt:** hardware එක **event එක සිදුවන මොහොතම** CPU එකට signal කරයි (constant polling එකට වඩා)
- **NVIC:** Cortex-M cores සියල්ලටම **built-in**; interrupts ට **priority අනුව rank** කරයි, **nesting** support කරයි
- 🟢 **ISR කෙටි තබන්න:** **අවම කරදේ** කරලා **flag set** කරයි, ඉතිරි **main loop එකේ** කරයි — එතකොට **high-priority events delay වෙන්නේ නැත!**

## A10. Power, Energy සහ Dynamic Power

```
POWER  : P = V × I     (watts — rate එක)
ENERGY : E = P × t     (joules, or mAh of charge)
DYNAMIC: P ∝ C · V² · f
```

🎓 **Voltage එකේ square එකට** සෘජුවම කොච්චර අඩුවත්තු වෙනවා! / **Clock frequency එකට** **linearly**!

## A11. Duty-Cycle Principle

> **Deep sleep (μA) තුළ ඉතාමත් වැඩි කාලය** ගත කරලා, **කෙටි active bursts (mA)** වලට **sense/transmit** කරනවා.

💡 **Active burst එක කෙටි නම්**, කුඩා sleep current එක **average එක dominate** කරයි → කුඩා battery එකකින් **මාස ගණනක් හෝ අවුරුදු ගණනක්** පවතිනවා!

## A12. Sleep states — current ඉහළ → පහළ

```
   Run/Active  (mA)
       ▓
   Sleep/Idle  (~mA)
       ▓
   Deep sleep  (~μA)
       ▓
   Standby/Shutdown  (nA–μA)
```

🎯 **පිළිතුර: Run/Active > Sleep/Idle > Deep sleep > Standby**

## A13. Energy Budget — ගණනය

```
   Active  : 20 mA × 0.1 s   = 2.00 mA·s / min
   Sleep   : 0.003 mA × 59.9 s ≈ 0.18 mA·s / min
   ─────────────────────────────────────────────
   I_avg = 2.18 ÷ 60 ≈ 0.036 mA = 36 μA
   Life  = 225 mAh ÷ 0.036 mA ≈ 6250 h ≈ 260 days (~8.5 months)
```

**Sleep නොකළොත්:** `225 mAh ÷ 20 mA ≈ 11 hours` 😱
🎯 **11 hours → 260 days.** එකම difference එක: **SLEEP!**

## A14. nRF52 ඇයි හොඳ?

| | **nRF52** ✅ | **ESP32** ❌ | **ATmega328P** ❌ |
|---|---|---|---|
| Radio | **BLE 5 on-chip** | Wi-Fi + BLE | ❌ **නැත** |
| Core | **Cortex-M4F** | Xtensa dual | 8-bit AVR |
| Deep sleep | **~μA** (coin cell සඳහා හදා) | **ඉහළ** active power | **ඉහළ** sleep current |
| Verdict | 🏆 **Ideal coin-cell BLE tag** | ✅ Mains-powered වලට හොඳයි | ❌ Battery BLE සඳහා නොයුතුයි |

🎓 **Fit beats raw power** — ඒකයි ඇත්ත ජයගරුව තීරණය කරන එක!

---

# 🧠 Reflect Task — ඔබේ Battery Device එක

> 📅 **ඔබට ඇති battery device එකක් ගන්න.** පහත ගණනය කරන්න:

| ප්‍රශ්නය | ඔබේ උත්තරය |
|---|---|
| 🔋 **Capacity කීයද?** | (mAh ලෙස) |
| ⚡ **Average current කීයද?** | (ඔබේ estimate — කොහොමද ගණනය කරනවා?) |
| ⏰ **එය add up කරනවද?** | ඔබට ලැබුණු battery life add up කරනවද? |

### 🟢 Example Answer: Wireless Earbuds 🎧

| පියවර | ගණනය |
|---|---|
| 🔋 **Battery capacity** | 50 mAh (earbud) |
| ⚡ **Active** (playing + BT) | ~20 mA |
| 😴 **Sleep** (in case, not worn) | ~2 μA |
| 📊 **Duty cycle** | පැයකට **~30 පාරක්** playing, ඉතිරි **sleep** |
| ⏰ **Estimated life** | මෙන්න ඔබටම ගණනය කරන්න! (පහත බලන්න) |

**🟢 ඔබගේ ගණනය (duty-cycle එකක් කරන්න):**

```
   පැයකට active:  20 mA × 30 s = 600 mA·s
   පැයකට sleep : 0.002 mA × 3570 s ≈ 7.1 mA·s
   ──────────────────────────────────────────
   I_avg ≈ 607 mA·s ÷ 3600 s ≈ 0.17 mA = 170 μA
   Life  = 50 mAh ÷ 0.17 mA ≈ 294 h ≈ 3.75 days
```

> 💡 **ඉතාමත්ම ඵලදායි ප්‍රශ්නය:** ඔබගේ **duty cycle එක ඇත්තටම කුමක්ද** — ඔබට ලැබුණු **නිෂ්ක්‍රිය (chip off) වෙලාව කොච්චරද**? ඒක **ඔබේ ගණනයට ප්‍රතිභේදකයි!**
>
> 🎓 **ඉතාමත් වැදගත්:** ඔබ **code එක නිවැරදිද** කියලා පමණක් බලන්න එපා — **ඔබගේ firmware එක **ඉතාමත්ම smart** ද** කියලා බලන්න (sleep states!) ඒක තමයි battery life decide කරන්නේ!

---

# 📅 ඊළඟ සතිය — Week 5: Circuits & Physical Interfaces

> 📅 **අපි Device layer එක අවසන් කරමු!** Programmer කෙනෙකුට තේරුම්ගත යුතු electronics:
> - **Voltage levels** (logic levels)
> - **ADC/DAC in practice**
> - **Signal conditioning**
> - **Batteries සහ regulators**

---

# 📊 ඇසිල්ලට (Assessment)

| ඇසිල්ල | සතිය | බර |
|---|---|---|
| **🎯 Quiz 1** | **මේ සතියම** | **7.5%** |
| | | *Week 1–3: vision, architecture, sensors & actuators* |
| Quiz 2 | Week 8 | 7.5% |
| Mid-Term | Week 12 | 15% |

