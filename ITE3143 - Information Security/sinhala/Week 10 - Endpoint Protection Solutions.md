# Week 10 - Endpoint Protection Solutions (අන්ත්‍ය උපාංග ආරක්ෂිතකරණය)

> **ITE3143 – Information Security** | Lecture 10: Endpoint Protection | **Dr. Sunimal Rathnayake** | 20 slides

---

## 🎨 Color Coding (ඔබේ Lecture එකේ භාවිත වූ නිර්තර කරන ආකාරය)

| ඉරිතාරය | අර්ථය | මේ Notes එකේ |
|---|---|---|
| 🔴 **RED** | ඉතා වැදගත් කරුණු | 🔴 must-memorize |
| 🔵 **BLUE** | highlight කළ යුතු, එච්චම නොවේ | 🔵 අවශ්‍ය |
| 🟢 **GREEN** | terminology (terms) | 🟢 ඔබට කියන්න **ඕන** |
| 🟣 **PURPLE** | off-topic, නමුත් අවශ්‍ය | 🟣 real-world අතිරේක |

---

## 📋 Today's Lecture (අද Lecture එකේ Plan)

| # | 🟢 කොටස | 🔴 අන්තර්ගතය |
|---|---|---|
| 1 | 🔁 **Recap** | VPNs and network security solutions |
| 2 | 💻 **Endpoints** | why laptops, phones, and servers are **prime targets** |
| 3 | 🛡️ **Protection layers** | antivirus, **host firewall**, and **EDR** |
| 4 | 🔒 **Controls** | **application control, device control, and encryption** |
| 5 | ⚙️ **Management** | **patching, MDM, and hardening** |
| 6 | 🎯 **Wrap-up** | best practices and key takeaways |

> 🟣 **🔗 Weeks 1–9 → Week 10 connection:**
> ```
│
│    📅 W5:  🔥 Firewalls (protect the NETWORK)
│    📅 W6:  🦠 Malicious software (the THREAT on devices!)
│    📅 W7:  😈 Network attacks (how attackers get IN)
│    📅 W8.1: 🛡️ Network security solutions
│    📅 W8.2: 💻 AV → EDR → XDR (first look!) + Zero Trust
│    📅 W9:  🌍 VPNs (protect traffic BETWEEN sites)
│    📅 W10: 🛡️ PROTECT THE DEVICE ITSELF! 🎯
│
│    🔴 "W5 ඔබේ network එකට firewall එකක් දැම්මා.
│       W10 ඔබේ DEVICES ටම protection දානවා!
│       🔥 Network perimeter → 💻 Endpoint = දෙකම ඕන!" 💻🔥
│
│    🧠 "Perimeter එක දුරින් තියෙනවා — ඒත් data එක DEVICES ළඟයි!
│       ඒ නිසා endpoint එකම ඇත්තටම අවසන් ආරක්ෂක රේඛාව!"
│   ═══════════════════════════════════════════════════════════════════
> ```

---

# Part 1: 💻 What Is an Endpoint?

> ### 🔴 **"Definition: ANY device that connects to the network — laptop, phone, server, or IoT."**
> ### 🔴 **"THE NEW PERIMETER: with remote work, endpoints are the REAL network edge."**
> ### 🔴 **"WEAKEST LINK: one compromised device can breach the WHOLE network."**

## 1.1 🔴 The Definition

```
   💻 WHAT IS AN ENDPOINT? — THE SIMPLEST DEFINITION
   ═══════════════════════════════════════════════════════════════════

   🔴 "ANY DEVICE THAT CONNECTS TO THE NETWORK!"
│
│                      🌍 THE NETWORK
│                          │
│      ┌───────────────────┼───────────────────┐
│      │                   │                   │
│   💻 LAPTOP          📱 PHONE           🖥️ SERVER
│      │                   │                   │
│      └───────────────────┼───────────────────┘
│                          │
│                      🏠 IoT DEVICE
│                   (smart TV, camera, fridge)
│
│   ═══════════════════════════════════════════════════════════════════
│   🔴 Laptop, phone, server, OR IoT — ALL are endpoints!
│   ═══════════════════════════════════════════════════════════════════
> ```

```
   💻 4 KEY CHARACTERISTICS — EXACTLY AS THE LECTURE SAYS
   ═══════════════════════════════════════════════════════════════════

   ① 👤 USER-OPERATED
      🔵 "Most endpoints are used DIRECTLY BY PEOPLE"
│
│   ② 🔄 THE NEW PERIMETER
      🔴 "With REMOTE WORK, endpoints are the REAL NETWORK EDGE"
│
│   ③ 🎲 MANY AND VARIED
      🔵 "Different OSes, OWNERS, and LOCATIONS to secure"
│
│   ④ 💣 WEAKEST LINK
      🔴 "ONE compromised device can breach the WHOLE network"
│
│   ═══════════════════════════════════════════════════════════════════
> ```

## 1.2 🔴 ② The New Perimeter — මොකක්ද මේක?

> ### 🔴 **"With remote work, endpoints are the REAL network edge."**

```
   🔄 THE PERIMETER HAS MOVED! 🔄
   ═══════════════════════════════════════════════════════════════════

   ❌ OLD WORLD (pre-2020):  the office WAS the perimeter
   ═══════════════════════════════════════════════════════════════════

              🌍 INTERNET
                 │
            🔥 Firewall  ← perimeter INSIDE the office
                 │
   ┌─────────────┴─────────────┐
   │ 🏢 OFFICE                 │
   │  💻💻💻💻💻  all endpoints  │
   │  🔒 controlled network     │
   └───────────────────────────┘
│
│   😌 "Everyone inside was 'trusted' — the firewall protected them"
│
│
   ✅ NEW WORLD (post-2020):  the perimeter is EVERYWHERE
   ═══════════════════════════════════════════════════════════════════

              🌍 INTERNET
                 │
        ┌────────┼────────┬────────┐
        │        │        │        │
     💻 home  📱 café  💻 hotel  📱 field
        │        │        │        │
     🏠🏠    ☕☕    🏨🏨    🚗🚗
   (remote) (untrusted) (travel) (mobile)
│
│   😱 "Now the EDGE is every device, everywhere!"
│   💻 "The laptop in a hotel room IS the network boundary now!" 🏨
│
│
   🎯 CONSEQUENCE:
   ┌────────────────────────────────────────────────────────────┐
   │ 🔥 A NETWORK firewall can no longer protect what is         │
   │    PHYSICALLY OUTSIDE the office!                          │
   │                                                            │
   │ 💡 Only endpoint controls can follow the device out! 🛡️    │
   └────────────────────────────────────────────────────────────┘
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🟣 **🧒 ඔබටම මේක explain කරන්න (exam answer!):**
> ```
│
│    ❓ "What is the new perimeter?" කියලා අහලා ඉඳලා:
│
│    🏢 BEFORE: the OFFICE was the perimeter.
│       🔥 Firewall sat between the internet and the office.
│       💻 All endpoints were safely INSIDE that boundary.
│
│    🌍 NOW: the PERIMETER IS EACH DEVICE.
│       👥 Staff work from home, hotels, cafés, airports.
│       💻 Their devices sit directly on the public internet.
│       🔥 Network controls can't reach them.
│       🛡️ Only controls ON the device (or managing it) can protect it.
│
│    🔴 "Therefore, endpoint protection IS network security now." 💻
│   ═══════════════════════════════════════════════════════════════════
> ```

## 1.3 🔴 ④ Weakest Link — ඇයි මේක so important?

```
   💣 WEAKEST LINK — ONE DEVICE = WHOLE NETWORK AT RISK
   ═══════════════════════════════════════════════════════════════════

   😈 THE SCENARIO:
   ┌────────────────────────────────────────────────────────────┐
   │ 💻 One finance laptop gets infected (phishing attachment)   │
   │         ↓                                                  │
   │ 😈 Attacker logs in with the employee's credentials         │
   │         ↓                                                  │
   │ 🏢 Now INSIDE the corporate network                         │
   │         ↓                                                  │
   │ 😈 Lateral movement (W7!):                                 │
   │    ├── 🗄️ steals the customer database                     │
   │    ├── 💰 finds payment systems                            │
   │    ├── 👤 creates admin accounts                            │
   │    └── 💸 ransomware: encrypts the FILE SERVER (everything!) │
   │                                                            │
   │ 😱 ONE LAPTOP → WHOLE COMPANY DOWN                         │
   └────────────────────────────────────────────────────────────┘
│
│   🔴 "ONE compromised device can breach the WHOLE network!"
│
│
│   🧠 WHY? Because of TRUST + CREDENTIALS:
│   ┌────────────────────────────────────────────────────────────┐
│   │ 📋 The endpoint holds the user's ACCESS:                  │
│   │    ├── 🔑 username & password (phished!)                  │
│   │    ├── 🎫 VPN access (W9! 🌐)                             │
│   │    ├── 🗄️ database permissions                            │
│   │    ├── 💳 payment approvals                               │
│   │    └── 📁 access to shared drives                         │
│   │                                                            │
│   │ 😈 "Steal the device's IDENTITY → get everything it has!" │
│   └────────────────────────────────────────────────────────────┘
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🧒 **🧒 Chain analogy (W1 security principles!):**
> ```
│
│    ⛓️ SECURITY IS A CHAIN! (W1)
│
│    💻 laptop ─┐
│    📱 phone  ─┤
│    🖥️ server ─┼──▶ 🔒 The whole chain
│    🖧 printer─┤     is only as strong as
│    🏠 router ─┘     its WEAKEST LINK! 💣
│
│    🔴 "A 1000-link chain with ONE weak link
│       is as weak as that link!" ⛓️💥
│
│    🧠 "That's why ONE unprotected laptop can
│       undo all your firewall work!" 🔥💻
│   ═══════════════════════════════════════════════════════════════════
> ```

## 1.4 🎲 ③ Many and Varied — ඇයි අමාරුද?

```
   🎲 MANY AND VARIED — WHY ENDPOINTS ARE HARD
   ═══════════════════════════════════════════════════════════════════

   🟢 "Different OSes, OWNERS, and LOCATIONS to secure"
│
│   📊 THE VARIATION PROBLEM:
   ┌────────────────────────────────────────────────────────────┐
│   │ 💻 Laptops:   Windows 🪟, macOS 🍎, Linux 🐧                │
│   │ 📱 Phones:    Android 🤖, iOS 🍎                          │
│   │ 🖥️ Servers:   Windows Server, Linux                        │
│   │ 🏠 IoT:       cameras 📷, TVs 📺, routers, smart plugs 🔌  │
│   │                                                            │
│   │ 👤 OWNERS vary:                                            │
│   │    ├── 🏢 corporate-owned (IT controls it)                │
│   │    └── 🏠 BYOD personal (user controls it!)               │
│   │                                                            │
│   │ 📍 LOCATIONS vary:                                        │
│   │    ├── 🏢 office desk (controlled)                        │
│   │    ├── 🏠 home (partially controlled)                     │
│   │    └── ☕ café (NOT controlled at all!)                   │
│   │                                                            │
│   │ 😰 "No two endpoints are the same — one policy won't fit!" │
│   └────────────────────────────────────────────────────────────┘
│
│   🎯 THE MANAGEMENT CHALLENGE:
│   ┌────────────────────────────────────────────────────────────┐
│   │ ❓ "How do you patch 5,000 DIFFERENT devices,             │
│   │    in DIFFERENT countries, owned by DIFFERENT people,     │
│   │    running DIFFERENT operating systems?"                  │
│   │                                                            │
│   │ 💡 ANSWER: Layered controls + Central management           │
│   │    (EDR + MDM + patching — Parts 9, 11, 14, 15!) 💻⚙️   │
│   └────────────────────────────────────────────────────────────┘
│   ═══════════════════════════════════════════════════════════════════
> ```

> 🎓 **🔴 Key points — EXACT source wording (slide 3):**
> 🔴 *"**Definition**: any device that connects to the network — **laptop, phone, server, or IoT**."*
> 🔵 *"**User-operated**: most endpoints are used **directly by people**."*
> 🔴 *"**The new perimeter**: with **remote work**, endpoints are the **real network edge**."*
> 🔵 *"**Many and varied**: different **OSes, owners, and locations** to secure."*
> 🔴 *"**Weakest link**: one compromised device can breach the **whole network**."*

<!-- APPEND-W10-P1 -->
