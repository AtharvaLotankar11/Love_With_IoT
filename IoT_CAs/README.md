<div align="center">

# 🏆 IoT CAs

### *Two Continuous Assessment projects: a live weather web page and a smart home-security design*

![CA-1](https://img.shields.io/badge/CA--1-Weather%20Web%20Server-0288D1?style=for-the-badge)
![CA-2](https://img.shields.io/badge/CA--2-Home%20Intrusion%20Detection-C62828?style=for-the-badge)

[⬅️ Back to main page](../README.md) · [🔌 Arduino Codes](../Arduino_Codes/README.md) · [🧪 Lab write-ups](../IoT_Experiments/README.md)

</div>

---

## 🤔 What is in this folder?

**CA = Continuous Assessment.** These are the two graded mini-projects of the semester, where everything from the lab is combined into something bigger.

| File | Type | What it is |
|------|:----:|------------|
| 📄 [IoT CA-1 Report.pdf](IoT%20CA-1%20Report.pdf) | Report | **ESP8266 NodeMCU Web Server in Wi-Fi Station Mode:** Remote Monitoring of Temperature and Humidity Sensors |
| 📄 [IoT CA-2 Report.pdf](IoT%20CA-2%20Report.pdf) | Report | **Home Automation:** Home Intrusion Detection System (HIDS) |
| 📊 [CA 2 - Home Intrusion Detection IoT.pptx](CA%202%20-%20Home%20Intrusion%20Detection%20IoT.pptx) | Slides | 9-slide presentation for CA-2 *(download to view; GitHub can't preview `.pptx`)* |

Both reports follow the same layout: **Abstract → Introduction → Methodology → Analysis → Conclusion → Appendices → References**. That's a handy template for your own CA.

---

## 🌡️ CA-1: Weather Station You Can Open in a Browser

> **Full title:** *ESP8266 NodeMCU Web Server in Wi-Fi Station Mode: Remote Monitoring of Temperature and Humidity Sensors* · February 2025

### 💭 The idea in one sentence

The NodeMCU joins your home Wi-Fi, reads the temperature and humidity from a DHT11 sensor, and **hosts its own little web page**. Anyone on the same Wi-Fi can type its address into a phone or laptop browser and see the live readings.

### 🧠 Jargon, decoded

| Term in the report | What it means |
|--------------------|---------------|
| **Station (STA) mode** | The board connects *to* your existing Wi-Fi router, just like your phone does. (The opposite, *Access Point mode*, is when the board creates its *own* Wi-Fi hotspot.) |
| **Web server** | A program that hands out a web page when a browser asks for it. Here, the tiny board itself is the server! |
| **IP address** | The board's "house number" on your Wi-Fi, e.g. `192.168.1.20`. It's printed on the Serial Monitor after it connects. |
| **Port 80** | The standard "door" that web browsers knock on. |
| **404 Not Found** | What the board replies if you ask for a page that doesn't exist. |

### 🔄 How it works

```mermaid
sequenceDiagram
    participant D as 🌡️ DHT11
    participant N as 📶 NodeMCU
    participant R as 📡 Wi-Fi Router
    participant P as 📱 Phone / 💻 Laptop
    N->>R: Join Wi-Fi (SSID + password)
    R-->>N: Your IP is 192.168.1.20
    P->>N: Open http://192.168.1.20
    N->>D: Read temperature & humidity
    D-->>N: 29 °C, 62 %
    N-->>P: Web page with readings 🌤️
```

### 🔧 Hardware & wiring

| Part | Connects to (NodeMCU) |
|------|-----------------------|
| DHT11 **VCC** | 3V3 |
| DHT11 **DATA** | **D1** |
| DHT11 **GND** | GND |
| LED **long leg** (+) | **D5** (blinks every second, so you know the board is alive) |
| LED **short leg** (−) | GND |

**Libraries used:** `ESP8266WiFi.h` (join Wi-Fi), `ESP8266WebServer.h` (serve the page), `DHT.h` (read the sensor).

### 🗂️ What the report covers

<details>
<summary><b>Click to see the section-by-section summary</b></summary>

<br>

| Section | What you'll find |
|---------|------------------|
| **Abstract** | Why the ESP8266 is great for IoT: cheap, Wi-Fi built in, programmable from Arduino IDE. Uses in greenhouses and server rooms. |
| **Introduction** | The three Wi-Fi modes (Station, Access Point, both), the objective, and the parts list. |
| **Methodology** | Putting your Wi-Fi name/password in the code, wiring the DHT11, installing libraries, and opening the IP address in a browser. Screenshots **via laptop** and **via mobile**. |
| **Analysis** | Line-by-line walk-through of the code: `setup()`, `loop()`, `handle_OnConnect()`, `handle_NotFound()` and `SendHTML()` (which builds the web page with a weather icon). Plus how to read the Serial Monitor output. |
| **Conclusion** | Works well for home automation and weather monitoring. Suggests adding MQTT/cloud for access from *outside* the home network. |
| **Appendix A** | NodeMCU pinout: 30 pins, 17 GPIO, about 11 actually usable. |
| **Appendix B** | **DHT11 vs BME280** comparison (see below). |
| **References** | 6 research papers on ESP8266 weather monitoring. |

</details>

### ⚖️ DHT11 vs BME280 (from Appendix B)

| | DHT11 🟦 | BME280 🟩 |
|---|---|---|
| Measures | Temperature, Humidity | Temperature, Humidity, **Pressure** |
| Temperature range | 0 to 50 °C | −40 to 85 °C |
| Temperature accuracy | ±2 °C | ±0.5 to 1 °C |
| Humidity range | 20 to 80 % | 0 to 100 % |
| Cost | 💰 Low | 💰💰 Moderate |
| Best for | Learning & simple projects | Projects that need accuracy |

> [!NOTE]
> The CA-1 report explains the code but the `.ino` file itself isn't in this repo. It builds on [Sketch 5 (DHT sensor)](../Arduino_Codes/Sketch5_DHT_Sensor/Sketch5_DHT_Sensor.ino), so start there and add the `ESP8266WebServer` part from the report.

### 🛠️ Common problems (from the report's troubleshooting section)

- **Won't connect?** Double-check the Wi-Fi name and password; they're case-sensitive.
- **No readings?** Check all three DHT11 wires are firmly in.
- **Can't find the IP?** Open the Serial Monitor at **9600** baud and press the board's **RST** button.
- **Page won't open on phone?** The phone must be on the **same Wi-Fi** as the board.

---

## 🏠 CA-2: Home Intrusion Detection System (HIDS)

> **Full title:** *Home Automation: Home Intrusion Detection System* · March 2025 · Report + Presentation

### 💭 The idea in one sentence

A home-security system that uses **motion sensors in every room** and **door sensors on every door** to spot intruders, then **sounds an alarm, snaps a photo, and pings your phone**, even when you're miles away.

### 🧩 The five features

| | Feature | What happens |
|:-:|---------|--------------|
| 👁️ | **PIR Activation** | A motion sensor notices body heat moving in a room |
| 📸 | **Camera Capture** | A camera takes a photo/video of whoever triggered it |
| 📲 | **Mobile Alert** | Your phone gets an instant notification |
| 🖥️ | **Remote Monitor** | You can watch live from your phone or PC, anywhere |
| 🚨 | **Relay Trigger** | A switch turns on lights or a siren to scare the intruder away |

### 🔄 How an alert travels

```mermaid
graph LR
    subgraph HOME["🏠 Inside the house"]
        P["👁️ PIR sensors<br/>(each room)"] --> G
        DS["🚪 Door sensors<br/>(each door)"] --> G
        G["🧠 IoT device<br/>checks locally"]
        G --> RL["🚨 Relay<br/>alarm / lights"]
        G --> C["📸 Camera"]
    end
    G -- "REST API" --> CL["☁️ Cloud"]
    CL --> M["📱 Mobile alert"]
    CL --> PC["💻 PC dashboard"]
```

> [!TIP]
> **Why check locally *and* use the cloud?** Checking on the home device means the alarm works instantly, even if the internet goes down. The cloud is only needed to reach *you* when you're away. This mix is what the report calls **IoT Level 4**.

### 📐 The 7-step design method

This is the heart of the report: a standard recipe for planning *any* IoT system. Each step is one slide in the presentation.

<details>
<summary><b>1. Purpose & Requirements: <i>what must it do?</i></b></summary>

<br>

- Detect intrusions using PIR motion sensors and door sensors.
- Raise alerts on unexpected movement or door openings.
- Analyse data **on the device itself** for real-time detection.
- Run locally, but stay **reachable remotely**.

</details>

<details>
<summary><b>2. Process Specification: <i>what happens, step by step?</i></b></summary>

<br>

Sensors are checked every few seconds → an event is compared against normal behaviour (e.g. *"no motion expected between 1 AM and 6 AM"*) → if it's unusual, raise an alert → go back to watching.
If many sensors fire at once, a **door opening is treated as more serious** than small movement in a room.

</details>

<details>
<summary><b>3. Domain Model: <i>who and what is involved?</i></b></summary>

<br>

- **User** (homeowner) gets alerts and can send commands back like *"Activate camera"* or *"Silence alarm"*.
- **Physical things**: Rooms (each with a PIR) and Doors (each with a door sensor).
- Linking them is powerful: *front door opens → motion in hallway a moment later* = likely intruder path.

</details>

<details>
<summary><b>4. Information Model: <i>what does the data look like?</i></b></summary>

<br>

- PIR sensor → **Detected / Not detected**
- Door sensor → **Open / Closed**
- Every reading gets a **time** and a **location** tag, e.g. *"PIR Sensor, Bedroom, 03:15 AM"*.

</details>

<details>
<summary><b>5. Service Specifications: <i>what jobs does it perform?</i></b></summary>

<br>

- **Motion Detection**: input *Detected/Not Detected* → output *alert*
- **Door Monitoring**: input *Open/Closed* → output *alert*
- **Alert Delivery**: input *anomaly* → output *notification sent*

Each job is separate, so the system can watch one room while handling a door somewhere else.

</details>

<details>
<summary><b>6. Deployment: <i>where does everything run?</i></b></summary>

<br>

**IoT Level 4**: local device for detection, cloud for storage and remote access, connected using **REST** (simple web requests such as `POST /alert`).

</details>

<details>
<summary><b>7. Application: <i>what does the user actually get?</i></b></summary>

<br>

The five features: PIR activation, camera capture, mobile alert, remote monitor, relay trigger.

</details>

### 🔩 Parts and their specs (from Appendix A)

| Part | Key facts |
|------|-----------|
| 👁️ **PIR motion sensor** | Sees 5 to 7 m away, 120° wide, runs on 3.3 to 5 V, adjustable on-time 0.5 to 200 s |
| 🚪 **Door sensor** | Magnetic reed switch: a magnet on the door, a switch on the frame, triggers when they're 1 to 2 cm apart |
| 📸 **Camera** | 1080p, night vision, saves locally or to the cloud |
| 🔌 **Relay module** | An electric switch the board can flip to power a siren or lights |

### 🚀 Ideas for taking it further (from the conclusion)

- 🤖 **Smarter filtering with AI**, so your cat doesn't set off the alarm
- 🔋 **Low-power modes / solar power** for battery sensors
- 🗣️ **Voice commands** ("Alexa, arm the alarm")
- 🧪 **Real-world testing** to tune sensor accuracy

### 🔗 Connects to

- 🧪 [Experiment 5: PIR Sensor](../IoT_Experiments/Experiment%205%20-%20Interfacing%20PIR%20Sensor%20with%20Arduino.pdf) + [Sketch 6](../Arduino_Codes/Sketch6_Pir_Sensor/Sketch6_Pir_Sensor.ino): the motion-sensing building block
- 🧪 [Experiment 9: Design Methodology of HIDS](../IoT_Experiments/Experiment%209%20-%20IoT%20Design%20Methodology%20of%20HIDS.pdf): the lab version of this design

---

## ✍️ Planning your own CA? A checklist

- [ ] Pick a **real problem** (security, plants, energy, health…)
- [ ] Write the **Purpose & Requirements** first, before touching hardware
- [ ] Draw a **block diagram**: sensors → board → network → cloud → user
- [ ] Decide the **IoT level** and explain *why*
- [ ] Include **photos/screenshots** of it working (or of the design)
- [ ] Add a **comparison table** (like DHT11 vs BME280), since it shows you researched alternatives
- [ ] End with **limitations** and **future ideas**
- [ ] Cite **references** properly (IEEE format is used in both reports)

---

<div align="center">

**Built by D10C, Batch B** · Submitted to **Mrs. Anushree Prabhu** · VESIT, Chembur

</div>
