# Week 03 — Sensors & Actuators (උපාංගයක හඬසු සහ මස්)

> **කොර්ස:** ITE3733 — Internet of Things
> **මූලික දත්ත:** Week 3 – Lecture Note.pdf, Week 3 – Sensors & Actuators.pdf
> මේ සතියේ අපි **දෙවන සතියේ කතා කළ "device එකක ගෘහය" ඇතුළටම** බසිමු.

---

## 🎯 මෙම සතියේ අරමුණු ලකුණු

| # | අරමුණු ලකුණ |
|---|---|
| 1 | **Sensors සහ actuators** physical ↔ digital ලෝක එකතු කරන ආකාරය |
| 2 | එකක් **කියවීමක් අර්ථ කිරීම** — resolution, accuracy, limits |
| 3 | කියවීමක් **අංකයකට හරවන ආකාරය (ADC)** සහ code එක ඒක කියවන ආකාරය |
| 4 | Actuators **safe ලෙස drive කරන** ආකාරය සහ **PWM** මගින් control කිරීම |
| 5 | අවසානයකට පරිපූර්ණ **closed control loop** එකක් හදන ආකාරය |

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
   ▶ ඔබ මෙහි — Week 3: **උපාංගයේ edge එක** — ලෝකය
     කියවන ආකාරය (sensors) සහ වෙනස් කරන ආකාරය (actuators)
```

### 🟣 CS Lens (මේක programmer කෙනෙකුගේ බලයි)

> මේක **Computer Scientist කෙනෙකුගේ hardware බලයි**.
> **අරමුණ: circuits සෑදීම නොවේ.**
> ඒතලා **programmer කෙනෙකුට** තේරුම්ගත යුතු දේ:
> - එක් reading එකකට **අර්ථය කුමක්ද?**
> - Code එක **භෞතික ලෝකය කියවන සහ ලියන** ආකාරය කුමක්ද?
> - **Driver එකක් සහ bus එකක්** ඇයි තිබේ?
>
> 🔮 Circuit internals → **Week 5**

---

# Part 1: Sensors — උපාංගය ලෝකය කියවන ආකාරය

## 1.1 උපාංගයේ Edge එක: IN සහ OUT

උපාංගය ලෝකය සමඟ **හරියටම දිශා 2කින්** සම්බන්ධ වේ:

```
   ┌──────────────┐                              ┌──────────────┐
   │   SENSORS    │  ────  IN  ────▶   ┌─────┐   │  ACTUATORS   │
   │              │                    │     │   │              │
   │ temperature  │                    │ MCU │   │ motors       │
   │ light        │                    │     │   │ valves       │
   │ motion       │                    │decide│   │ heaters      │
   │ distance     │                    │     │   │ LEDs         │
   │ gas          │                    └─────┘   │ buzzers      │
   └──────────────┘                              └──────────────┘
                                                ────  OUT  ────▶
```

### 🔴 Key Idea

> **Sensors සහ actuators දෙකම transducers යනවා.**
> ඒවා **physical energy සහ electrical signals අතර** convert කරයි.
> ### **Sensors IN · Actuators OUT**

🟢 **ඔබේ ඇඟේ analogy එක:**
- 👁️ **ඇස් / ස්පර්ෂය** = Sensors (ලෝකයෙන් තොරතුරු **ඇතුළට**)
- 🖐️ **අත් / පාද** = Actuators (තීරණ **පිටතට** යවයි)
- 🧠 **මොළය** = MCU (අතරින් තීරණ ගන්නවා)

---

## 1.2 Sensor යනු කුමක්ද?

> **Sensor එකක් = Transducer එකක්** — එය භෞතික ප්‍රමාණයක් **විද්‍යුත් සංඥාවකට** පරිවර්තනය කරයි, එය ඉන්පසු **ඔබේ code එක කියවන අංකයකට** හරවයි.

```
Physical          Sensing        Electrical        ADC        Number
quantity          element        signal                        in code
────────►         element  ──►   signal      ──►   ADC  ──►   ─────────
(භෞතික ප්‍රමාණය)              (විද්‍යුත් සංඥාව)   (අනලිකයක)   (code එකේ අංකය)
```

### 🟢 Easy Example: Thermistor එකක්

- 🌡️ **ලෝකයේ** උෂ්ණත්වය **27.4°C**
- 🔌 **Thermistor** එකක **ප්‍රතිරෝධය (resistance) උෂ්ණත්වය සමඟ වෙනස් වේ**
- ⚡ කුඩා circuit එකක් ඒ resistance එක → **voltage එකකට** හරවයි
- 🔢 MCU එකේ **ADC** → voltage එක → **අංකයකට** හරවයි
- 💻 ඔබේ code එකට ලැබේ: **`27.4`** 🎯

### 🟣 CS Lens

> Programmer කෙනෙකුට **ලැබෙන්නේ අංකය පමණයි.**
> ඔබේ කාර්යය circuit එක **හදන්නේ නැහැ** — ඒත් ඒ **අංකයට කොච්චර විශ්වාසය තිබේද** දැනගඐනීම සහ ඒකට **අනුකූල වන code** ලියන එකයි.

---

## 1.3 🔴 Reading එකකට විශ්වාස කරන්න කියන ගුණ 6

> **සෑම reading එකක්ම පුරාතම ඇත්ත නොවේ — එය ඇත්තත්ත කියන ආකාරයටම ආසන්ග මිනිත්තුක් (estimate) පමණයි.**

| # | ගුණය | ඉංග්‍රීසියෙන් | කුමක්ද? | 🟢 Easy Example |
|---|---|---|---|---|
| 1 | **Range** | මනින හැකි පරාසය | එය measure කරන්නේ **කොච්චර ද** පරාසයක් ද? | උදා: **−40°C සිට 125°C** දක්වා. −50°C කියලා **අනතක්සේරණය කළ නොහැක** |
| 2 | **Resolution** | අවම වෙනස පිළිබඳවීම | එය **කුඩාම කුමන වෙනසක්** දකින්න පුළුවන්? | Resolution 0.5°C නම්: 24.5 සහ 25.0 **වෙනස්**. 0.1°C නම්: 24.5 සහ 24.6ත් වෙනස් |
| 3 | **Accuracy** | ඇත්තටම එකට ආසන්ගතාවය | reading එක **සත්‍යයට ආසන්ගද?** | True 25.0°C, sensor **25.5°C** කිව්වොත් → accuracy අඩුයි |
| 4 | **Precision** | නැවත නැවත කියවීමේ සමානතාවය | readings **එකිනෙකට** කොච්චරයන්ද ආසන්ගද? | Sensor එකක් **10 පාරක්** එකම නිශ්චිත අගය දුන්නොත් → precision ඉතා ඉහළ |
| 5 | **Noise** | සංඥාවේ අහංකාර චලිතය | signal එක මත **නියම නියම** කැඩුණු error | නිශක්ත උෂ්ණත්වයක: 24.8, 25.2, 24.9, 25.1 |
| 6 | **Drift** | කාලය සමඟ මන්දගත වෙනස | එය **කාලය අනුව / උෂ්ණත්වය අනුව** මන්දගතව වෙනස් වේ | හිරවි දිනට sensor එකේ accuracy වෙනස්; ඒකටම **calibration** ඕන |

---

## 1.4 ⚠️ Accuracy vs Precision — ඉතාමත්ම අපැහැදිලියි!

> මේ දෙක **නිතරම ප්‍රතිවිරෝධ වේ** (confused) — නමුත් ඒවා **ස්වාධීන (independent)** ගුණයන්!

- **Accuracy** = ඇත්තට **ආසන්ගතාව** (true value ට ආසන්ගද?)
- **Precision** = **එකිනෙකට** ආසන්ගතාව (readings එකිනෙකට ආසන්ගද?)

### 🟢 පැහැදිලි කිරීම (Target Crosshair එකකට සමානයි)

```
   (A) Accurate + Precise          (B) Precise, NOT Accurate
       ●  ●  ●  ●                     ●    ●    ●
        ●  ●                            ●    ●
          🎯  (target)                 ●    ●
                                        🎯  (target)

   (C) Accurate, NOT Precise        (D) Neither
       ●       ●     ●                ●     ●
            ●          ●
       ●          ●                      🎯  (target)
              🎯  (target)

   🎯 = true value (ඇත්ත)   ● = sensor readings
```

| | Accurate? | Precise? |
|---|---|---|
| **(A)** | ✅ | ✅ |
| **(B)** | ❌ | ✅ |
| **(C)** | ✅ | ❌ |
| **(D)** | ❌ | ❌ |

### 💡 ප්‍රශ්නයට පිළිතුර: **Precision තිබුණත්, Accuracy නොමැතුව පුළුවන්ද?**

> ### ✅ **ඔව්, පුළුවන්!** → diagram **(B)** බලන්න
> Readings **ඉතාමත් tightly repeatable (precise)** විය හැකිය — නමුත් **නිතරම true value එකට off** (inaccurate) විය හැකිය.
>
> 🟢 **Real Example:** Thermometer එකක් **ඔබ ඇති කාමරය අඩුව කරලා තියෙනවා**. එය කියන්නේ **25°C** ට ආසන්ගයි. ඒත් **ඇත්තේ 28°C**! → Readings ඔක්කොම 25°C-ish → precise ✅, accurate ❌
>
> 🎓 **ඇයි මේක වැරදි?** ඔබ sensor එකට **calibrate කරන්න ඕන** — ඒකම **offset correction** එකයි!

### 🔴 Key Idea — **හොඳ IoT code එකක්**

> **කිසිදු smart code එකක් එක් reading එකකට ඇදොත් විශ්වාස කරයි නැහැ.**
> එය:
> - 📊 **Averages** ගන්නවා (noise පරිධාරය කරන්න)
> - 🔽 **Filters** යොදයි
> - ✅ **Sanity-checks** කරයි — sensor එකක range සහ limits එක්ක **පරීක්ෂා කරයි**

### 🟢 Code Easy Example

```cpp
// ❌ නියැදයක code එකක් — එක් reading එකකට විශ්වාසය
temp = analogRead(SENSOR);
if (temp > 50) { alarm(); }   // 😱 එකක් noise → අනවශ්‍ය alarm!

// ✅ හොඳ code — filter + sanity check + average
int raw[10];
for (int i = 0; i < 10; i++) {
    raw[i] = analogRead(SENSOR);
    if (raw[i] < 0 || raw[i] > 1023) raw[i] = -1;  // 🛡️ out-of-range අලුණු කරන්න
    sleep(50);   // ටික කාලයකට samples 10ක් ගන්න
}
sort(raw);                       // 📊 sort කරලා median ගන්න
int median = raw[5];             // 🔽 noise පරිධාරය කළ median
if (median > 50) { alarm(); }    // ✅ දැන් විශ්වාසදායකයි
```

---

## 1.5 Sensor Types — සම්පූර්ණ මාසනය

ලෝකයේ සෑම phenomenon එකටම ඇති sensor කිරීමක් තිබේ:

| මොකදැනිද මනිනවා? | උදාහරණ sensors | 🟢 Easy Example |
|---|---|---|
| 🌡️ **Temperature** (උෂ්ණත්වය) | LM35, DS18B20, DHT22 | 🏠 Fridge thermometer — milk එක කීයද බලනවා |
| 💧 **Humidity** (ආර්දතාවය) | DHT22, SHT31 | 🌡️ Weather station — අද ආර්දතාවය 70% ද? |
| 🏃 **Motion / inertial** (චලිතිය) | PIR, MEMS accelerometer & gyroscope | 📱 Phone එකකට්කපමද ද දන්නවා කියලා accelerometer කියනවා |
| 📏 **Distance** (දුරත) | ultrasonic, IR, time-of-flight (ToF) | 🚗 Reverse parking sensor — *"Beep... beep... beep beeeep!"* |
| 💡 **Light** (ආලෝකය) | LDR, photodiode, camera | 🌞 Garden light — රාත්‍රිය අඳුරු වුණාට පසු ON වෙයි |
| 🌫️ **Gas / air** (ගාස සහ ගලාසුණු) | MQ-series, CO₂, PM2.5 | 🔥 Gas leak detector — LPG ගඳ හඳුනාගන්නවා |
| 💨 **Pressure** (පීඩනය) | BMP280, load cells | ⚖️ Smart scale — weight බර |
| 📍 **Location** (පිහිටය) | GPS / GNSS | 🗺️ Google Maps ඔබ ඉන්න තැන කියනවා |

### 🟢 කුමක්ද මොකක්ද කියලා තේරුම්ගන්න — 2ක් classifications හරහා:

| Classification | එය මොකද බලන්නේ? | 🟢 Easy Example |
|---|---|---|
| **Analog vs Digital** | Analog → **ඔබම digitise කරන්න** ඕන. Digital → **bus එක මගින් clean value එකක් ලැබේ** | 🔌 **Analog:** Thermistor → ඔබ ADC read කරලා formula එකෙන් convert කරන්න ඕන. 📦 **Digital:** DHT22 → `readHumidity()` කියලා call කරන්න පමණයි! |
| **Active vs Passive** | Active → **signal එකක් emit කරලා echo එක measure** කරයි. Passive → **පමණක් receive** කරයි | 📡 **Active:** Ultrasonic sensor (sound යවලා bounce එක අසයි), Radar. 👁️ **Passive:** PIR motion sensor (එය ඔබේ **උෂ්ණත්වය** දකියා, ඔබ **ආලෝකය** නොයවයි), Camera |

> 🟣 **සලකා බලන්න:** "active/passive" යන යනත්තක **වෙනත් අර්ථයකින්** (sensor එකට excitation supply ඕනද කියලා) භාවිත වෙයි. **මේ කොර්සමේ emit-vs-receive අර්ථය භාවිත කරමු.**

---

# Part 2: Signal එකෙන් අංකයකට

## 2.1 🔴 ADC — Programmers සඳහා

> **ADC (Analog-to-Digital Converter)** එකක් voltage එකක් **sample** කරලා **අංකයකඊ** හරවයි.

```
        Vin
  ────────┤
          │
   ┌──────┴──────┐
   │    ADC     │  ──▶  code = 2ⁿ discrete levels
   └──────┬──────┘
          │
        Vref
```

Programmer කෙනෙකුට දැනගත යුතු අදහස **3ක්** ඇත:

### 🟢 (1) Resolution — ඔබට කොච්චර fine detail ද?

> **n-bit ADC එකකට levels 2ⁿ ක් ඇත.**

| ADC | Levels (2ⁿ) | භාවිතය |
|---|---|---|
| **8-bit** | 256 | ඉතා අඩු — සාමාන්‍යයෙන් නොප්‍රයෝජනවත් |
| **10-bit** | 1,024 | Arduino හි සාමාන්‍යයි |
| **12-bit** | **4,096** | ESP32, බොහෝ modern MCUs |
| **16-bit** | 65,536 | ඉතා ඉහළ precision ඕන අයට |

**1 step (1 LSB) = Vref / 2ⁿ**
උදා: 12-bit ADC, Vref = 3.3V → **3.3 / 4096 ≈ 0.806 mV** (≈ 0.8 mV)

### 🟢 (2) Reference (Vref) — ඔබේ scale එක නිවැරදිද?

> **Vref එක full scale එක සකසයි.** Conversion formula එක:

```
         Vin
code = ─────── × (2ⁿ − 1)
         Vref
```

🟢 **ඇයි මේක වැරදිටයි?**
Vref **වැරදි** නම් ඔබගේ **මුළු scale එකම වැරදි වේ!**
🎓 Arduino හි default Vref = **5V** නමුත් ඔබගේ board එක **3.3V** නම් — ඔබ **~52% off** readings ලබාගනී!

### 🟢 (3) Sampling (Nyquist) — ඉක්මමද ගන්නද?

> **Nyquist rule:** ඔබට අවශ්‍ය **ඉහළම frequency එකෙන් අඩි 2 ගණනක් හෝ වැඩි වශයෙන්** sample කරන්න.

🟢 **Easy Example:**
- ඔබට **මිනිත්තුවට 30 පාරක්** (0.5 Hz) උෂ්ණත්වය මනින්න ඕන
- Nyquist: **තත්පරයකට 1 sample** (30 × 2) — ඒක ප්‍රමාණවත් ✅
- නමුත් **තත්පරයට 0.2 samples** (තත්පර 5කට 1) ගත්තොත් → 😱 **Aliasing!** ඒ signal එක **අනෙකුරු කුඩා signal එකක්** ලෙසම පෙනේ!

### 🔴 ඉතාමත් වැරදිටයි: Aliasing ගැන

> **Aliasing = වේගවත් signal එකක් මන්දගත (slow) signal එකක් ලෙසම පෙනෙන එක.**
> 😱 **එය පසුව නිරුමය කරන්න බැරි ආකාරයේම දත්තය වැරදි වේ.** — "garbage in, garbage out"

### 🔴 Key Idea — ADC එකේ තුන්කතුව

> ### **More bits = finer detail**
> ### **Right Vref = correct scale**
> ### **Fast-enough sampling = no aliasing**

> 📅 Circuit details (signal conditioning, ADC internals) → **Week 5**

---

### 🟢 Worked Example: Analog Value එකක් කියවීම

> **තත්ත්තාව:** 10-bit ADC (2¹⁰ = **1024** levels), Vref = **5 V**, Vin = **1.5 V**

**පියවර 1 — ගණනය කරන්න:**

```
code = (Vin / Vref) × (2ⁿ − 1)
     = (1.5 / 5) × (1024 − 1)
     = 0.3 × 1023
     ≈ 307
```

**පියවර 2 — කුඩාම step එක ගණනය කරන්න:**

```
1 LSB = Vref / 2ⁿ = 5 / 1024 ≈ 4.9 mV
```

එබැවින් **කිසිදු reading එකක් 4.9 mV ට වඩා fine නැත** — එය මේ sensor එකේ **භෞතික මවටාව** (physical limit)!

### 💡 Key Insight

> **Program එකට ලැබෙන්නේ integer `307` පමණයි** — එකම බහුතයයි.
> 🎓 **ඔබේ code එකට ඒක ආපසු volts (ඉන්පසු real units) බවට හරවන්න ඕන** — Vref සහ sensor එකේ formula භාවිතයෙන්!

```cpp
// මේක තමයි ඔබගේ code එකේ කරන දේ
float volts  = (analogRead(A0) * 5.0) / 1023.0;   // 307 → 1.5 V
float celsius = volts * 100.0;                      // LM35 සඳහා (10mV/°C)
```

---

## 2.2 Code එකෙන් Sensor එකක් කියවීම

Programmer කෙනෙකුගේ බසින් දේ කොහොමද පෙනේද:

| ක්‍රමය | කුමක්ද? | 🟢 Easy Example |
|---|---|---|
| 📈 **Analog sensor** | Raw ADC value එකක් කියවලා, **formula එකකින් convert** කරයි | `analogRead(A0)` → 307 → formula එකෙන් 25.3°C |
| 📦 **Digital sensor** | Library/driver එකක් **I²C / SPI / UART** මගින් ready-made value එකක් ලබා දේ | `dht.readHumidity()` → **62.5%** කියලා කෙළින්ම! |
| 🎯 **Calibrate** | raw → real units map කරයි; known reference එකක් එක්ක **offset සහ scale correct** කරයි | Sensor එක **0°C දී 0.5°C off** නම් → ඒකට 0.5 subtract කරන්න |
| 🔽 **Filter** | Samples කිහිපයක් **average** කරයා හෝ moving filter එකක් යොදයි (noise නිවා) | 10 readings ගන්න → ඒවායේ **මධ්‍යනය (median)** ගන්න → noise අඩු වේ |

### 🟣 CS Lens

> **Digital sensor එකක් + එහි library එක = electronics ඒක hide කරයි.** ඔබ function එකක් **call** කරලා value එකක් ගන්නවා — **ඒක clean abstraction එකක්**.
>
> **Analog sensor එකක් = conversion සහ calibration ඔබේ කලවන්න පුනවනවා.**
>
> 🎓 **මේ trade-off එක (convenience vs control & cost) ඔබ නිතරම ගන්නා design decision එකක්.**

---

# Part 3: Actuators සහ Control

## 3.1 Actuator යනු කුමක්ද?

> **Actuator එකක් = Sensor එකට ප්‍රතිපාරයි** — MCU එකෙන් ලැබෙන electrical command එකක් **භෞතික ක්‍රියාවකඊ** හරවන transducer එකක්.

```
Number ──▶  DRIVER  ──▶  Electrical  ──▶  Actuator  ──▶  Physical
in code     (අලුත්     power                  (motor)      action
             block!)
```

### ⚠️ Sensor එකකට නොවේ, අලුත් block එකක් ඇත්තින්ම!

> 🔴 **හියවන්න බැරි කරදැයි:** Sensor එකකට අතිරිත block එකක් නැත — **ඒක කියවනවා**, ඒක ක්‍රියා කරන්නේ නැත.
> Actuator එකකට **driver එකක් අතුරත් ඕන** — මොකද **MCU pin එකටම ඒ බලය supply කරන්න බැරි** බවට!

### 🔴 Key Idea

> ### **Sensors ඔබට data දෙනවා කියවන්න.**
> ### **Actuators ඔබගෙන් command ගන්නවා — සහ act කරන්න power ඕන!**

---

## 3.2 Actuator වර්ග — සම්පූර්ණ ලැයිස්තුව

| Actuator | කුමක්ද කරයි? | 🟢 Easy Example |
|---|---|---|
| ⚙️ **DC motor** | **Continuous spin** — නිතරම එක දිශාවට ගමන් කරයි | 🌀 Fan, 🚗 RC car wheels, 🥤 Pump |
| 🎯 **Servo motor** | **නිශ්චිත කෝණය** (0–180°) — pulse එකකින් set කරයි | 🦾 Robot arm එක 45° ට යන්න කියන්න, ඒක **ඇත්තටම** 45° ටම යනවා! |
| 🔩 **Stepper motor** | **නිශ්චිත steps** (උදා: 1.8°) | 🖨️ 3D printer, 🏭 CNC machine — paper එක **මීටරයකටම** නිශ්චිතව මාරියයි |
| 🔘 **Relay** | **කුඩා signal** එකකින් **විශාල load** එකක් switch කරයි | 💡 MCU එකක 3V signal → **230V bulb එකක්** ON! |
| 🚰 **Solenoid / valve** | **ද්‍රව්‍ය සහ ගල් ගලන** පාලකයනය කරයි | 🚿 Smart shower, 🏭 Water valve |
| 💡 **LED / display** | **Visual output සහ indication** | 📟 Notification එකක් — රතු LED = recording |
| 🔥 **Heater / cooler** | **උෂ්ණත්වය** වෙනස් කිරීම | 🔥 Heater, ❄️ AC, 🧊 Fridge compressor |
| 🔊 **Buzzer / speaker** | **ශ්‍රව්‍ය alert** සහ sound | 🚨 Burglar alarm, 🔔 Doorbell |

### 🔴 Key Idea

> **Motors IoT actuation එකේ ආධික වේ.** 🏆
> **Servos සහ steppers ඔබට position control දෙනවා** — ඒකයි **program එකකට නිශ්චිතව command කරන්න පුළුවන්** ආකාරය.

---

## 3.3 🔴 ඇයි Pin එකකින් Drive කරන්න **බැරිද?**

> **මේක තමයි එකම electronics knowledge එක — programmer කෙනෙකු අනිවස්සරයටත් respect කළ යුතුයි!**

```
   MCU Pin        Driver              Motor          Power Supply
   ~20–40 mA   ──▶  transistor /    ──▶  the real   ──▶ high-current
   (CONTROL     │   MOSFET /        │   load        │    power
    ONLY)       │   module          │                │
   ◄───────────┘   ◄────────────────┘                │
       control          switches power        flyback diode
                      ◄──────────────────────┘
```

### ⚠️ ගැටලුව

> **MCU pin එකකට ලබාගත හැකි ධාරය: ~20–40 mA පමණයි**
> **Motor එකකට ඕන: ඒකට වඩා ගොඩක්**
> 😱 **එකම coil එකක් switch කිරීම pin එකටම damage කරයි!**

### 🟢 විසඳුම් 4

| # | විසඳුම | කුමක්ද කරයි? | 🟢 Easy Example |
|---|---|---|---|
| 1 | 🔌 **Driver එකක් භාවිතය** (pin එකක් නොවේ) | **Transistor / MOSFET / driver module** එකක් **real power එක switch** කරයි. **Pin එක ඒකට පමණක් control** කරයි | 🚪 Doorbell එකක: pin එක 5mA → driver module → **buzzer එක 200mA** |
| 2 | ↔️ **H-bridge (දිශාව සඳහා)** | Driver chip එකක් (උදා: **L298, DRV8833**) motor එකේ current direction එක **ප්‍රතිගැටවයි** — ඔබට **කිසිවක් කරන්න ඕන pin 2ක් තියන්න** | 🚗 Robot car එකකට: pin එක HIGH, LOW නම් ඉදිරියට, reverse කළොත් පිටුපසට! |
| 3 | ⚡ **Flyback diode (coils සඳහා)** | Motors, relays, solenoids **off කරන විට voltage spike එකක් kick back** කරයි. Diode එකක් ඒක **ආරක්ෂා** කරයි | 🛡️ Relay එක click වුණාට පසු "pop" spike — diode නැතිනම් **MCU එකට damage!** |
| 4 | 🔒 **Relays / opto-isolators** | MCU එක **high-voltage හෝ mains loads** ගෙන් **කලින් කපා** හදයි — **ආරක්ෂාව** සඳහා | 🏠 230V lamp switch කරන **එකම** ක්‍රමය බයගතයි! Opto-isolator එකක් ඔබව **ලෝහ සමඟ electrical contact** එකකින් කලින් තබයි |

### 🟣 CS Lens

> **ඔබ මේ circuits design කරන්නේ නැහැ.** ඔබ **ready-made driver module** එකක් භාවිත කරයි, ඒත් **ඒක ඇයි තිබේ** දැනගන්නවා.
>
> 🎓 **Driver එකක් යනු hardware adapter එකක්** — weak control signal එකක් සහ powerful load එකක් අතර **පාලමයි**. මේක **API එකක් සහ heavy back-end එකක් අතර software adapter** එකකට සමානයි!

---

## 3.4 Code එකෙන් Actuators Control කිරීම

Program එකක් කරන **ආකාරය 3ක්** — ඔබ ගණනය කරන **ආකාරය 3ක්** ආවරණය කරයි:

| ක්‍රමය | Arduino Call | කුමක්ද? | 🟢 Easy Example |
|---|---|---|---|
| ⚡ **On / Off** | `digitalWrite(pin, HIGH/LOW)` | **සම්පූර්ණයෙන්ම ON** හෝ **සම්පූර්ණයෙන්ම OFF** | 🔘 Relay, 💡 LED, 🚰 Valve |
| 📊 **PWM (proportional)** | `analogWrite(pin, duty)` | **වේගවත් on/off pulses** — ඒවායේ **average එක** motor speed හෝ LED brightness **නිර්චය** කරයි | 🌀 Fan speed 0–255, 💡 LED දීප්තිය |
| 🎯 **Position** | `servo.write(angle)` | **Timed pulse** එකක් servo angle එක **set** කරයි. **Step pulses** stepper එක **ගමන්** කරයි | 🦾 Servo 90°, 🔩 Stepper 1.8°/step |

### 🔴 PWM කොහොමද ක්‍රියා කරයි?

```
        PWM signal (digital, but average is analog)
        │
    100%├ ████      ████      ████      ████   ← duty cycle 100%
        │ ████      ████      ████      ████      (always ON)
     50%├ ████  ░░░░░░░  ████  ░░░░░░░  ████  ← duty cycle 50%
        │ ████      ....    ████      ....      (average ½)
        │ ████             ████
      0%├                 ████
        │                      ....                 (always OFF)
        └────────────────────────────────────────► time
                one period = ████ + ░░░░░░░

   🔑 LOW duty cycle = LOW average power (උදා: 20% duty → උණුසුමේ power එකෙන් 20%)
```

### 🔴 Key Idea — PWM යනු Workhorse

> ### **PWM: එක digital pin එකක්, වේගවත්වයෙන් switch කිරීම, power එකට smooth, analog-like control එකක් දෙයි — analog output hardware කිසිවක් නැතුව!**

🎓 **ඇයි මේක ලොකුව?**
**ඔබට අලුතේ analog output pin එකක් / DAC එකක් ගත කිරීමට මිල ගණනක් ගැනීම ඕනද?** PWM එක **දැනටමත් ඇති pin** එකකින් ඒ **සියල්ල** කරනවා!

---

## 3.5 🟢 Programmer ගේ Interface: Buses

Code එක sensors සහ actuators වලට **සම්බන්ධ වන** ආකාරය:

| Bus | එය කුමක්ද? | සාමාන්‍ය භාවිතය | 🟢 Easy Example |
|---|---|---|---|
| 📌 **GPIO** | **Single digital pins** — on/off in or out, **සහ PWM** | Buttons, LEDs, relays | 🔴 Button press = එක pin HIGH; 💡 LED එකක් PWM කරලා fade කරන්න |
| 🔗 **I²C** | **2 wires**, **බොහෝ devices share** කරනවා (addresses මගින්) | **බොහෝ කුඩා sensors** | 🌡️📊 DHT22 (0x44) + BMP280 (0x76) + MPU6050 (0x68) → **තුනම එකම 2 wires එකේ!** ඒත් එකිනෙකාගේ **address** එක වෙනස් |
| ⚡ **SPI** | **ඉක්මමගතයි, 4 wires**, device එකකට **එක select line එකක්** | displays, memory, **fast ADCs** | 🖥️ SD card එකක data ගන්න — I²C ට වඩා ඉක්මමයි |
| 📟 **UART** | **සරල 2-wire serial, point-to-point** | GPS, කිහිප modules | 📡 GPS module එකට එක direction එකකට data යවනවා, අනිත් අතට ගන්නවා |

### 🟢 Bus Selection Cheat Sheet

| ඔබට ඕන… | තෝරන්නේ |
|---|---|
| එක button, එක LED | 📌 **GPIO** |
| කුඩා sensors 5ක් එකපාර | 🔗 **I²C** (2 wires, share කරනවා) |
| Camera frame / SD card / fast display | ⚡ **SPI** (speed ඕන) |
| GPS, debug console | 📟 **UART** (point-to-point) |

### 🔴 Key Idea

> **Library එකක් බොහෝ විට bus එක ඔබට නොපෙනුම කරයි** — ඒත් device එක **කුමන bus එකද** දැනගන්නවා ඔබට **ඒක කොහොමද wire කරන්න** සහ **කොහොමද read කරන්න** දැනගඐනීමට උදව් වේ!

---

## 3.6 🔴 Sensors + Actuators = Control (Closed Loop)

Sensor එකක් + **ඔබේ code** + Actuator එකක් **එකට තබලා** → **closed control loop එකක්** — **automation එකම හදවත.**

```
    ┌──────┐     ┌───────┐     ┌──────┐
    │SENSE │────▶│DECIDE │────▶│ ACT  │
    │30°C   │     │target │     │A/C ON│
    │කියවයි │     │24°C   │     │      │
    └───▲───┘     │ඕරවා!  │     └───┬──┘
        │         └───────┘         │
        │                           ▼
        │                     ┌────────────┐
        │                     │   WORLD    │
        │                     │කාමරය සීතුවේ│
        │                     └─────┬──────┘
        │                           │
        └──── feedback: අලුත් temp ──┘
              නැවත sense කරනු ලැබේ
              🔁 cycle එක නැවත නැවතත් වේ
```

### 🔴 Key Idea

> ### **Feedback එක තමයි උපාංගයට ලෝකය ස්වයංක්‍රීයවම පාලනය කරන්න ඉඩ දෙන්නේ.**
> ### "Sense → decide → act" — **නිසිනම, අවසන් නොවනාත්තාවටත්.**

---

## 3.7 🟢 Worked Example: Smart Thermostat (මුළු කොර්ස එකක පොඩි code එකක!)

අදට ඉගෙනගත් **building blocks ඔක්කොම** — කුඩා code එකක:

```cpp
loop forever:                          // 🔁 නිතරමම නැවත නැවත
    temp = readSensor();               // 👁️ SENSE  — උෂ්ණත්වය කියවයි

    if temp > target + 1:              // 🧠 DECIDE — තීරණය
        setRelay(AC, ON)               // ⚡ ACT    — A/C ON
    elif temp < target - 1:
        setRelay(AC, OFF)              // ⚡ ACT    — A/C OFF

    sleep(60)                          // 😴 බලය save කරයි
```

| Code කොටස | කුමක්ද? |
|---|---|
| `readSensor()` | 👁️ **sense** පියවර |
| `if / elif` | 🧠 **decide** පියවර |
| `setRelay()` | ⚡ **act** පියවර |
| `sleep(60)` | 😴 **energy save** |

### 💡 ඒ ±1° band එක කුමක්ද?

> **Dead-band** එක: target එක වටේ **±1°C** band එකක්
> **එය relay එක chattering නවත්වයි** — උෂ්ණත්වය target එක ළඟ **ඉඳගෙන** ON/OFF වීම.

### 💡 `sleep(60)` කුමක්ද?

> 😴 **බලය save කරයි!** Checks අතරින් **idle** වීමයි — full speed එකෙන් loop කරන්නේ නැතුව.
> 🔋 Battery device එකකට මේක **ජීවිතරය** — ඔබ මිනිත්තුවට 1000 වතාවක් check කරනවට, 1 වතාවක් check කරලා **මිනිත්තුවක් sleep** කළොත් → **බලය 1000 ගණනක් අඩුයි!**

### 🔴 Key Idea — මුළු Course එකේ මූලික රටාව!

> ### **Read → decide → act → sleep → repeat**
> ### **එයම ඔබේ smart device එකයි** — හැමදාම මේ loop එකේ කිසිදු version එකක්.
>
> 🏠 Thermostat → 🚗 Car → 🏭 Factory line → 🌾 Irrigation → ⌚ Watch
> **මේ pattern එකම!** 🎓

---

## 3.8 🟢 Sensor & Actuator තෝරන ආකාරය

Part එක job එකට **ගැලපීම** — මේ අනුපිළිවෙලට බලන්න:

| අනුපිළිවෙල | ප්‍රශ්නය | 🟢 Easy Example |
|---|---|---|
| **1** | **මොනවද measure / do** කරන්න ඕනේද? ඔබට ඇත්තටම ඕන physical quantity එක / action එක | ඔබට **උෂ්ණත්වය** ඕනද? නැත්නම් **ගලන ලෝකය** ඕනද? |
| **2** | **Range & resolution** — ඔබේ values cover කරනවද, අවශ්‍යත්ව තරමට fine ද? | කාමර උෂ්ණත්වය **20–30°C** → **±100°C range** sensor එකක් overkill! ±1°C resolution මදි |
| **3** | **අවශ්‍ය accuracy** — **good-enough beats expensive overkill** | ගෙදර thermometer එකකට ±2°C ප්‍රමාණවත්. **±0.01°C** මිල අධික sensor එකක් නොතියන්න |
| **4** | **Interface** — Analog ද, නැත්නම් clean digital bus (I²C/SPI) ද? | ඔබට sensors 5ක් ඕන → **I²C** (2 wires පමණක්) |
| **5** | **Power & voltage** — ඔබේ battery budget එකට සහ logic level එකට ගැ෽පෙනවද? | 3.3V board එකකට **5V sensor** එකක් ගැ෽පෙන්නේ නැත! (level shifter ඕන හෝ 3.3V sensor එකක් ගන්න) |
| **6** | **Cost & libraries** — unit price කොච්චරද, **driver support** තියෙනවද? | Sensor එක ₹100 කියලා library එකක් නැතිනම් → **ඔබම library එකක් ලියන්න ඕන, කාලය අඩු වියදමක්** |

---

# 🔑 ප්‍රධාන අවබෝධ (Key Takeaways)

| # | අවබෝධය |
|---|---|
| **1** | **Sensors සහ actuators transducers යනවා.** ඒවා physical ↔ digital bridge කරයි — **sensors IN, actuators OUT** |
| **2** | **සෑම reading එකක්ම ඇත්තක් නොවේ — estimate එකක්.** එහි range, resolution, accuracy, noise දනන්න; **filter කරලා calibrate කරන්න** |
| **3** | **Reading එකක් තමයි අංකයක්.** ADC එක Vref එකකදී **2ⁿ levels** දෙයි; **Nyquist rule** අනුව ඉක්මමට sample ගන්න |
| **4** | **Actuators ට driver එකක් ඕන.** Pin එකට power supply කළ නොහැක — **driver module එකක්** යොදයි; **PWM** මගින් control කරයි |
| **5** | **මේ සියල්ල එකතුව එක loop එකක් තුළ බිඳ වැටෙනවා.** Sense → decide → act → feedback — **එය ඔබේ හැම smart device එකකම මූලික රටාව** |

---

# 📝 ස්වයං පරීක්ෂණ ප්‍රශ්න (Self-Check)

| # | ප්‍රශ්නය |
|---|---|
| **Q1** | එක් වාක්‍යයකින් sensor එකක් කරන දේ, actuator එකක් කරන දේ කියන්න. **දෙකටම** ගැලපෙන **එක් පදය** කුමක්ද? |
| **Q2** | Reading එකකට විශ්වාස කරන්න කියන **ගුණ 6** නම් කරන්න |
| **Q3** | **Accuracy vs Precision** වෙනස පැහැදිලි කරන්න. Reading එකක් **precise නමුත් inaccurate** වෙන්න පුළුවන්ද? |
| **Q4** | භෞතික ප්‍රමාණය code එකට කියවන අංකයකට පත් වන ක්‍රමයේ පියවර ලියන්න |
| **Q5** | n-bit ADC එකකට **levels කොච්චරද**? Vin → code conversion formula එක කුමක්ද? |
| **Q6** | 12-bit ADC, Vref = 3.3V. **එක් step (1 LSB) එකක ප්‍රමාණය** කොච්චරද? |
| **Q7** | 10-bit ADC, Vref = 5V, Vin = 2.0V. Program එකට ලැබෙන **integer code** එක කුමක්ද? |
| **Q8** | **Nyquist rule** එක කියන්න. ඉතා මන්දගතව ගත්තොත් මොකද වෙනවා? |
| **Q9** | Programmer කෙනෙකුගේ බලයෙන් — analog sensor එකක් කියවනවා නම් digital sensor එකක් කියවනවා නම් **practical වෙනස කුමක්ද**? |
| **Q10** | MCU pin එකකින් motor එකක් drive කරන්න **ඇයි බැරිද**? ඒකට මොක්ද භාවිත කරන්නේ? |
| **Q11** | **H-bridge** එකකට මොකද කරන්න පුළුවන්? Coil එකක් switch කරනකොට **flyback diode** ඇයි ඕන? |
| **Q12** | DC motor එකක **speed එක smoothly set** කරන්න කුමන control pattern එකද (Arduino call එක ඇතුළත්)? ඇයි? |
| **Q13** | **GPIO, I²C, SPI, UART** — එක් එකට සුදුසු typical use එක match කරන්න |
| **Q14** | Smart-thermostat loop එකේ **±1° band** එකේ සහ **sleep(60)** එකේ භේදය මොකක්ද? |

---

# ✅ පිළිතුරු (Self-Check Answers)

## A1. Sensor vs Actuator — එක් පදය

- **Sensor:** භෞතික ප්‍රමාණයක් → විද්‍යුත් සංඥාවකට (ඉන්පසු අංකයකට) — **information IN** කරයි
- **Actuator:** විද්‍යුත් command එකක් → භෞතික ක්‍රියාවකඊ — **effect OUT** කරයි

🎓 **දෙකම = Transducers**

## A2. ගුණ 6

**Range, Resolution, Accuracy, Precision, Noise, Drift** 🎯

## A3. Accuracy vs Precision

- **Accuracy** = ඇත්තට **true value** ට ආසන්ගතාවය
- **Precision** = **එකිනෙකා එකට** ආසන්ගතාවය (readings නැවත නැවත ගන්නා ලෙස)

**ඒවා independent** — ✅ **ඔව්, පුළුවන්!** reading එකක් **ඉතාමත් tightly repeatable (precise)** විය හැකිය, නමුත් **නිතරම true value එකට off (inaccurate)** විය හැකිය.

## A4. Stages

```
Physical quantity → Sensing element → Electrical signal → ADC → Number in code
```

## A5. ADC ගණනය

**n-bit ADC එකකට levels = 2ⁿ ක්**

```
code = (Vin / Vref) × (2ⁿ − 1)
```

## A6. 12-bit ADC, Vref = 3.3V — එක් step එක

```
Step (1 LSB) = Vref / 2ⁿ
             = 3.3 / 4096
             ≈ 0.806 mV
```

🎯 **පිළිතුර: ≈ 0.8 mV**

## A7. 10-bit ADC, Vref = 5V, Vin = 2.0V

```
code = (2.0 / 5) × (1024 − 1)
     = 0.4 × 1023
     ≈ 409
```

🎯 **පිළිතුර: 409**

## A8. Nyquist Rule

> **ඔබට අවශ්‍ය ඉහළම frequency එකෙන් අඩි 2 ගණනක් හෝ වැඩි** sample කරන්න.

ඉතා මන්දගතව ගත්තොත් → 😱 **Aliasing**: වේගවත් signal එකක් **මන්දගත signal එකක් ලෙසම** පෙනේ, එය පසුව **නිරුමය කළ නොහැකි** ආකාධයේම දත්තය වැරදි වේ.

## A9. Analog vs Digital (programmer ලෝකයේ)

| | කරන දේ |
|---|---|
| 📈 **Analog** | **Raw voltage** එකක් දෙයි → ඔබම **ADC read කරලා convert/calibrate** කරනවා |
| 📦 **Digital** | Library/driver එක **I²C/SPI/UART** මගින් **ready value** එකක් දෙයි, **electronics hide** කරයි |

## A10. Pin එකකින් Motor Drive කළ නොහැක්කේ ඇයි?

**MCU pin එකකට ලබාගත හැකි ධාරය: ~20–40 mA** — motor එකකට ඕන එයට වඩා ගොඩක් ප්‍රමාණයයි. (මෙනොවා, coil එකක් switch කිරීම pin එකටම damage කළ හැක.)

✅ **විසඳුම:** **Driver එකක්** — transistor, MOSFET හෝ driver module එකක් — **real power එක switch කරයි**, pin එක **ඒක control කරයි** පමණයි.

## A11. H-bridge සහ Flyback Diode

**H-bridge:** Motor එක හරහා ගලන current එක **ප්‍රතිගැටවන බැවින්** motor එක **දෙදියකටම** run කළ හැක. (ඔබට **කිසිවක් කරන්න ඕන pin 2ක් පමණයි set කරන්න.)

**Flyback diode:** Coil එකක් (motor, relay, solenoid) **off කරන විට එයට විද්‍යුත් voltage spike එකක් ඇති කරයි** (coil එක energy store කරන බැවින්). Diode එක **ඒ spike එක safely absorb** කරලා **circuit එක ආරක්ෂා** කරයි.

## A12. Motor speed smoothly set කිරීම

### ✅ **PWM — `analogWrite(duty)`**

**ඇයි:** **වේගවත් on/off pulses** ඒවායේ **average එක** delivered power එක තීරණය කරයි → **එක digital pin එකකින්** smooth speed control එකක් ලබා දෙයි.

🎓 **අලුතේ: analog output hardware කිසිවක් අවශ්‍ය නැත!**

## A13. Bus matching

| Bus | Typical use |
|---|---|
| 📌 **GPIO** | buttons, LEDs, relays — single on/off pins, plus PWM |
| 🔗 **I²C** | බොහෝ කුඩා sensors — **2 shared wires, addressed** |
| ⚡ **SPI** | displays, memory, fast ADCs — **faster, one select line per device** |
| 📟 **UART** | GPS සහ කිහිප modules — **simple point-to-point serial** |

## A14. ±1° band සහ sleep(60)

**±1° dead-band:** උෂ්ණත්වය target එක ළඟ ඉඳගෙන තිබූ විට relay එක **chatter** කරන (on/off/on/off) එය නවත්වයි.

**`sleep(60)`:** Checks **අතරින් idle** වීමෙන් **බලය save** කරයි — full speed එකෙන් loop කරන්නේ නැතුව. 🔋

---

# 🧠 ඔබට දැනටමත්ම තේරන Gadget එකක් (Reflect Task)

> 📅 **ඔබ අයිතිය කරගෙන ඇති gadget එකක් ගන්න.** පහත ප්‍රශ්න පිළිතුරු කරන්න:

| ප්‍රශ්නය | ඔබේ උත්තරය |
|---|---|
| 👁️ **එය sense කරන්නේ මොකක්ද?** | (ඔබගේ sensors ලියන්න) |
| ⚡ **එන actuate කරන්නේ මොකක්ද?** | (ඔබේ actuators ලියන්න) |
| 🔄 **එහි control loop එක මොකක්ද?** | (Sense → Decide → Act → Feedback ඔබගේ උපාංගයේ විදියට) |

### 🟢 Example Answer: ඔබේ Smart Watch ⌚

| ප්‍රශ්නය | පිළිතුර |
|---|---|
| 👁️ **Sensors** | accelerometer, gyroscope, **heart-rate (PPG)**, GPS, temperature, barometer |
| ⚡ **Actuators** | 🔊 **Haptic motor** (vibration), 💡 **LED**, 🖥️ **AMOLED display**, 🔊 Speaker |
| 🔄 **Control loop** | 🫀 **Heart-rate alert:** HR sensor එක → *"ඔබේ අඩු නිදිනයි → Haptic විසින්වත් 😮‍💨 දිනගන්න!"* — ඔබ නිදගත් පසු vibration **OFF** |
| 🛡️ **Dead-band** | Vibration එක **"Buzzy"** (chattering) නොවන්න threshold එකක් — නැත්නම් sleep කරන්නේ නැතුව vibration off/on වී **නිදිනය කෙලවර වෙයි** 😫 |
| ⚡ **PWM** | **Vibration strength** 3 levels — light / medium / strong (haptic motor pulse width මගින්) |
| 😴 **sleep()** | Watch එකට **ඉතාමත් ඕන** — motion detect නොවන බවක් (raise to wake) නම් LED, accelerometer, GPS **සියල්ලම off** |

---

# 📅 ඊළඟ සතිය — Week 4: Microcontrollers & Power

> 📅 අපි **හඬසු** සහ **මස්** දැන් දැනගත්තා. ඊළඟ සතියේ අපි ඒවා **ධාවනය කරන මොළය** ගැන ඉගෙන ගමු:
> - Microcontroller එකේ **cores, memory**
> - **Real-time behaviour**
> - එය **කොහොමද power අඩුව පරිභාවිත කරන්නේ** (sipping power)

---

# 📊 ඇසිල්ලට (Assessment)

| ඇසිල්ල | සතිය | බර |
|---|---|---|
| **🎯 Quiz 1** | **Week 4** | **7.5%** |
| | | *Week 1–3 යන: vision, architecture, මේ sensors & actuators* |
| Quiz 2 | Week 8 | 7.5% |
| Mid-Term | Week 12 | 15% |


