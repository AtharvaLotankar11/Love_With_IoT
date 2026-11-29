<div align="center">

# 💡 Love With IoT

### *A friendly, all-in-one companion for **Fundamentals of IoT**, Semester 4 · Information Technology*

[![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=Arduino&logoColor=white)](https://www.arduino.cc/)
[![ESP8266](https://img.shields.io/badge/ESP8266-E7352C?style=for-the-badge&logo=espressif&logoColor=white)](https://www.espressif.com/)
[![ThingSpeak](https://img.shields.io/badge/ThingSpeak-1F6FB2?style=for-the-badge)](https://thingspeak.com/)
[![Blynk](https://img.shields.io/badge/Blynk-23C48E?style=for-the-badge)](https://blynk.io/)
[![Node-RED](https://img.shields.io/badge/Node--RED-8F0000?style=for-the-badge&logo=nodered&logoColor=white)](https://nodered.org/)

**8 code sketches · 9 lab experiments · 2 CA projects**.

</div>

---

## 👋 Who is this for?

You're a **Sem 4 IT student** starting **Fundamentals of IoT**, and you've just been handed an Arduino, a NodeMCU and a bag of sensors. 😅

This repo is everything one batch made across the whole semester, organised so **you can follow along from your very first blinking LED to a cloud-connected home-security design**. No prior electronics knowledge assumed.

> [!NOTE]
> **What is IoT, anyway?** The *Internet of Things* simply means everyday objects that can **sense** something (heat, motion, distance), **think** a little (a small chip runs your code), and **share** it over the internet (to a website, an app, or another device). A smart doorbell, a fitness band, an automatic street light: all IoT.

---

## 🗂️ What's inside

<table>
<tr>
<td width="33%" valign="top">

### 🔌 [Arduino_Codes](Arduino_Codes/README.md)
**The programs.**

8 ready-to-upload sketches: LEDs, distance, temperature, motion, and two cloud dashboards.

Each one is explained line-by-line, with wiring tables and fixes for common errors.

</td>
<td width="33%" valign="top">

### 🧪 [IoT_Experiments](IoT_Experiments/README.md)
**The theory.**

9 lab write-ups (PDF) with Aim, Apparatus, Theory, Code, Output and Conclusion.

Covers Arduino, NodeMCU, sensors, ThingSpeak, Blynk, Node-RED + MQTT and IoT design.

</td>
<td width="33%" valign="top">

### 🏆 [IoT_CAs](IoT_CAs/README.md)
**The projects.**

2 Continuous Assessment reports and a presentation:

🌡️ **CA-1:** Wi-Fi weather web server
🏠 **CA-2:** Home Intrusion Detection System

</td>
</tr>
</table>

```text
Love_With_IoT/
├── 📄 README.md                  ← you are here
├── 🔌 Arduino_Codes/
│   ├── Sketch1_Internal_LED_Activation/
│   ├── Sketch2_External_LED_Blinking/
│   ├── Sketch3_Ultrasonic_Sensor/
│   ├── Sketch4_Node_MCU_Led/
│   ├── Sketch5_DHT_Sensor/
│   ├── Sketch6_Pir_Sensor/
│   ├── Sketch7_ThingsSpeak/
│   └── Sketch8_BlynkApp/
├── 🧪 IoT_Experiments/           ← Experiment 1 … 9 (PDF)
└── 🏆 IoT_CAs/                   ← CA-1 report, CA-2 report, CA-2 slides
```

---

## 🧭 Your learning path

Follow it top to bottom. Each stop adds **one** new idea.

```mermaid
graph TD
    A["💡 <b>Stage 1: Make something happen</b><br/>Blink an LED · Exp 1 · Sketch 1, 2"]
    B["📏 <b>Stage 2: Sense the world</b><br/>Distance · Exp 2 · Sketch 3"]
    C["📶 <b>Stage 3: Meet the Wi-Fi board</b><br/>NodeMCU setup · Exp 3 · Sketch 4"]
    D["🌡️ <b>Stage 4: More sensors</b><br/>Temp, humidity, motion · Exp 4, 5 · Sketch 5, 6"]
    E["☁️ <b>Stage 5: Go online</b><br/>ThingSpeak & Blynk · Exp 6, 7 · Sketch 7, 8"]
    F["💬 <b>Stage 6: Devices talking to devices</b><br/>Node-RED + MQTT · Exp 8"]
    G["🏗️ <b>Stage 7: Design a full system</b><br/>Home Intrusion Detection · Exp 9 · CA-2"]
    H["🌐 <b>Bonus: Your own web page</b><br/>Weather web server · CA-1"]
    A --> B --> C --> D --> E --> F --> G
    D --> H
```

### ✅ Track your progress

Copy this into your own notes and tick off as you go:

- [ ] Blinked the built-in LED (Sketch 1)
- [ ] Blinked an LED on a breadboard (Sketch 2)
- [ ] Measured distance with sound (Sketch 3)
- [ ] Uploaded my first program to NodeMCU (Sketch 4)
- [ ] Read the room's temperature & humidity (Sketch 5)
- [ ] Detected motion with a PIR sensor (Sketch 6)
- [ ] Saw my readings as a live graph on ThingSpeak (Sketch 7)
- [ ] Saw my readings on my phone via Blynk (Sketch 8)
- [ ] Sent a message through MQTT in Node-RED (Exp 8)
- [ ] Designed an IoT system using the 7/8-step method (Exp 9 / CA-2)

---

## 🧰 Shopping list

Everything used across the semester. Most college IoT labs already have these.

| Part | What it does | Used in |
|------|--------------|---------|
| 🟦 **Arduino UNO** + USB-B cable | The beginner board (no Wi-Fi) | Sketch 1, 2, 3, 6 |
| 🟥 **NodeMCU ESP8266** + micro-USB cable | A board **with Wi-Fi** | Sketch 4, 5, 7, 8 · CA-1 |
| 💡 LEDs + 220 Ω / 330 Ω resistors | Lights that show something happened | Sketch 2, 6 · CA-1 |
| 📏 **HC-SR04** ultrasonic sensor | Measures distance using sound | Sketch 3 |
| 🌡️ **DHT11** sensor | Measures temperature & humidity | Sketch 5, 7, 8 · CA-1 |
| 👁️ **PIR (HC-SR501)** sensor | Detects people moving | Sketch 6 · CA-2 |
| 🍞 Breadboard + jumper wires | Connect things without soldering | Everywhere |

**Software (all free):** [Arduino IDE](https://www.arduino.cc/en/software) · [ThingSpeak](https://thingspeak.com/) account · [Blynk](https://blynk.io/) account + phone app · [Node.js](https://nodejs.org/) + [Node-RED](https://nodered.org/) + [Mosquitto](https://mosquitto.org/download/)

---

## 🚀 Get started in 5 minutes

<details open>
<summary><b>Step-by-step</b></summary>

<br>

**1. Download this repo**
```bash
git clone https://github.com/AtharvaLotankar11/Love_With_IoT.git
```
*(or click the green **Code → Download ZIP** button above)*

**2. Install the [Arduino IDE](https://www.arduino.cc/en/software)**

**3. Teach it about the NodeMCU.** In *File → Preferences*, paste this into **Additional Boards Manager URLs**:
```
http://arduino.esp8266.com/stable/package_esp8266com_index.json
```
Then *Tools → Board → Boards Manager* → search **esp8266** → **Install**.

**4. Install libraries** via *Sketch → Include Library → Manage Libraries*:
| Library | Needed for |
|---------|------------|
| `DHT sensor library` (Adafruit) + `Adafruit Unified Sensor` | Sketch 5, 7, 8 |
| `Blynk` (Volodymyr Shymanskyy) | Sketch 8 |

**5. Upload!** Open `Arduino_Codes/Sketch1_Internal_LED_Activation/Sketch1_Internal_LED_Activation.ino`, choose **Tools → Board → Arduino Uno** and the right **Port**, then click **Upload ➡️**. Watch the light blink. 🎉

</details>

> [!IMPORTANT]
> Sketches 7 and 8 contain **placeholders** like `"wifi-name"`, `"API-from-ThingSpeak"` and `"auth-token-blynk"`. Replace them with your own before uploading. And never post your real ones online.

---

## 📖 Mini dictionary

<details>
<summary><b>Click for the 12 words that confuse everyone in week 1</b></summary>

<br>

| Word | Plain meaning |
|------|---------------|
| **Microcontroller** | A tiny computer on a single chip. It runs one program, forever. |
| **Sketch** | Arduino's word for a program (`.ino` file). |
| **Sensor** | Something that *measures* (heat, light, distance, motion). |
| **Actuator** | Something that *does* (LED, motor, buzzer, relay). |
| **GPIO / Pin** | The connection points on the board where wires go. |
| **Digital vs Analog** | Digital = only ON/OFF. Analog = any value in between. |
| **Serial Monitor** | A window on your PC where the board can print messages. |
| **Baud rate** | Speed of that conversation. Must match on both sides (9600 or 115200 here). |
| **Cloud** | Someone else's computer on the internet that stores your data. |
| **API key / Token** | A password your device uses to talk to a cloud service. |
| **MQTT** | A lightweight "group chat" for devices: publish to a topic, subscribe to receive. |
| **IoT Level (1 to 6)** | How a system is spread out: from "everything on one device" (Level 1) to "many devices + cloud + smart analysis" (higher levels). |

</details>

---

## 🆘 Stuck?

| Symptom | Try this |
|---------|----------|
| 🔌 Board not detected | Use a **data** USB cable; install the **CH340/CP2102** driver for NodeMCU |
| 🔤 Gibberish on Serial Monitor | Match the **baud rate** to `Serial.begin(...)` in the code |
| 🌡️ Sensor says `nan` | Check the DATA wire is on the pin the code expects |
| 📶 NodeMCU won't join Wi-Fi | ESP8266 only supports **2.4 GHz** networks; check name/password |
| 📊 ThingSpeak graph has gaps | Free accounts allow **1 update per 15 s**; use a longer `delay` |

More detailed fixes are inside each folder's README.

---

## 👥 The team

<div align="center">

**D10C · Batch B · Department of Information Technology**
**Vivekanand Education Society's Institute of Technology (VESIT), Chembur, Mumbai**
Even Semester, 2025 · Guided by **Mrs. Anushree Prabhu**

<table>
  <tr>
    <td align="center"><a href="https://github.com/AtharvaLotankar11"><img src="https://github.com/AtharvaLotankar11.png?size=100" width="100" alt="Atharva Lotankar"/></a></td>
    <td align="center"><a href="https://github.com/harshmd7"><img src="https://github.com/harshmd7.png?size=100" width="100" alt="Harsh Duggar"/></a></td>
    <td align="center"><a href="https://github.com/Manaswi-01"><img src="https://github.com/Manaswi-01.png?size=100" width="100" alt="Manaswi Kabadi"/></a></td>
    <td align="center"><a href="https://github.com/saniyakadam07"><img src="https://github.com/saniyakadam07.png?size=100" width="100" alt="Saniya Kadam"/></a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/AtharvaLotankar11"><b>Atharva Lotankar</b></a></td>
    <td align="center"><a href="https://github.com/harshmd7"><b>Harsh Duggar</b></a></td>
    <td align="center"><a href="https://github.com/Manaswi-01"><b>Manaswi Kabadi</b></a></td>
    <td align="center"><a href="https://github.com/saniyakadam07"><b>Saniya Kadam</b></a></td>
  </tr>
</table>

</div>

---

## 🤝 Use it, share it, improve it

- ⭐ **Star** the repo if it helped you get through a practical.
- 🐛 Found a mistake or a better way? Open an **issue** or a **pull request**.
- 📚 This material is shared for **learning**. Use it as a guide and write your own journals and reports in your own words.

<div align="center">

<br>

### 💬 Questions? Find us on GitHub: [@AtharvaLotankar11](https://github.com/AtharvaLotankar11)

**Made with ❤️, a lot of jumper wires, and too much ☕**

</div>
