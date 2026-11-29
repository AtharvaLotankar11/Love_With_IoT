<div align="center">

# 🧪 IoT Experiments

### *Nine lab write-ups: the "why" behind every circuit*

![Experiments](https://img.shields.io/badge/Experiments-9-6A1B9A?style=for-the-badge)
![Format](https://img.shields.io/badge/Format-PDF-D32F2F?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)
![Semester](https://img.shields.io/badge/Jan%20→%20Apr-2025-1976D2?style=for-the-badge)

[⬅️ Back to main page](../README.md) · [🔌 Code for these experiments](../Arduino_Codes/README.md) · [🏆 CA projects](../IoT_CAs/README.md)

</div>

---

## 🤔 What is in this folder?

These are the **lab journal write-ups** for the Internet of Things lab. Each PDF follows the same easy pattern:

| Section | What it gives you |
|---------|-------------------|
| 🎯 **Aim** | What the experiment is trying to do, in one sentence |
| 🧰 **Apparatus** | The exact list of parts you need |
| 📚 **Theory** | How the sensor/board/platform works |
| 💻 **Code** | The program used (also in [Arduino_Codes](../Arduino_Codes/README.md)) |
| 🖼️ **Output** | Photos and screenshots of it working |
| ✅ **Conclusion** | What we learned |

> [!TIP]
> Use these as a **reference** for the format and the theory, then build your own circuit and write your own observations. That's where the learning happens.

---

## 🗺️ The journey at a glance

```mermaid
graph TD
    subgraph A["🟢 Part 1: Talking to hardware"]
        E1["1 · Arduino UNO pins + LED"] --> E2["2 · Ultrasonic distance"]
    end
    subgraph B["🟡 Part 2: Wi-Fi board + sensors"]
        E3["3 · Set up NodeMCU"] --> E4["4 · DHT temp & humidity"] --> E5["5 · PIR motion"]
    end
    subgraph C["🔵 Part 3: Into the cloud"]
        E6["6 · ThingSpeak graphs"] --> E7["7 · Blynk phone app"] --> E8["8 · Node-RED + MQTT"]
    end
    subgraph D["🟣 Part 4: Designing a system"]
        E9["9 · Home Intrusion design"]
    end
    A --> B --> C --> D
```

---

## 📋 All experiments

| # | Experiment | Main idea | Hardware | Code |
|:-:|------------|-----------|----------|:----:|
| 1 | [Arduino Pin Config + LED](Experiment%201%20-%20Arduino%20Pin%20Config%20+%20LED.pdf) | What every pin on the UNO does, then blink LEDs | Arduino UNO, LED, resistor | [S1](../Arduino_Codes/Sketch1_Internal_LED_Activation/Sketch1_Internal_LED_Activation.ino), [S2](../Arduino_Codes/Sketch2_External_LED_Blinking/Sketch2_External_LED_Blinking.ino) |
| 2 | [Ultrasonic Sensor with Arduino](Experiment%202%20-%20Application%20of%20Ultrasonic%20Sensor%20with%20Arduino.pdf) | Measure distance using sound echoes | UNO, HC-SR04 | [S3](../Arduino_Codes/Sketch3_Ultrasonic_Sensor/Sketch3_Ultrasonic_Sensor.ino) |
| 3 | [Setting Up NodeMCU ESP8266](Experiment%203%20-%20Setting%20Up%20and%20Programming%20NodeMCU%20ESP8266%20Using%20Arduino%20IDE.pdf) | Get the Wi-Fi board working in Arduino IDE | NodeMCU | [S4](../Arduino_Codes/Sketch4_Node_MCU_Led/Sketch4_Node_MCU_Led.ino) |
| 4 | [DHT Sensor: Temperature & Humidity](Experiment%204%20-%20IoT-based%20DHT%20Sensor%20for%20Temperature%20and%20Humidity%20Measurement.pdf) | Read how hot and how humid the room is | NodeMCU, DHT11 | [S5](../Arduino_Codes/Sketch5_DHT_Sensor/Sketch5_DHT_Sensor.ino) |
| 5 | [Interfacing PIR Sensor](Experiment%205%20-%20Interfacing%20PIR%20Sensor%20with%20Arduino.pdf) | Detect a person moving and switch on an LED | UNO, PIR (HC-SR501), LED | [S6](../Arduino_Codes/Sketch6_Pir_Sensor/Sketch6_Pir_Sensor.ino) |
| 6 | [Data Logging Using ThingSpeak](Experiment%206%20-%20Data%20Logging%20Using%20Thingspeak.pdf) | Send readings to a website and see live graphs | NodeMCU, DHT11 | [S7](../Arduino_Codes/Sketch7_ThingsSpeak/Sketch7_ThingsSpeak.ino) |
| 7 | [Fast Tracking with Blynk IoT](Experiment%207%20-%20Fast%20Tracking%20with%20BlynkIoT.pdf) | Build a phone dashboard without writing an app | NodeMCU, DHT11, phone | [S8](../Arduino_Codes/Sketch8_BlynkApp/Sketch8_BlynkApp.ino) |
| 8 | [Node-RED and MQTT](Experiment%208%20-%20NodeRed%20and%20MQTT.pdf) | Pass messages between devices using drag-and-drop blocks | Just a PC | *No sketch* |
| 9 | [IoT Design Methodology of HIDS](Experiment%209%20-%20IoT%20Design%20Methodology%20of%20HIDS.pdf) | Plan a full home-security system on paper | None (design only) | *No sketch* |

---

## 🔍 Each experiment in plain words

<details>
<summary><b>1️⃣ Study of Arduino UNO + Pin Configuration + LED Blinking</b></summary>

<br>

**🎯 Aim:** Understand the Arduino UNO board and what each of its pins is for, then use that knowledge to blink the built-in LED and an external LED.

**🧰 You need:** Arduino UNO, USB cable, external LED, 220 Ω / 330 Ω resistor, breadboard, jumper wires.

**📚 What you'll learn:**
- The board's "brain" is a chip called the **ATmega328P**.
- **Digital pins (0–13)** can only be fully ON or fully OFF.
- **Analog pins (A0–A5)** can read *in-between* values, like how bright a room is.
- Some pins have extra talents for chatting with other chips (called **UART, I2C, SPI**; you just need to know they exist for now).
- An LED only lights when connected the right way round (**forward bias**). Flip it (**reverse bias**) and it stays dark.
- A **resistor** protects the LED from getting too much current.

**💡 Takeaway:** Arduino turns "read something → decide → do something" into a few lines of code.

</details>

<details>
<summary><b>2️⃣ Application of Ultrasonic Sensor with Arduino</b></summary>

<br>

**🎯 Aim:** Measure how far an object is using the HC-SR04 ultrasonic sensor.

**🧰 You need:** HC-SR04, Arduino UNO, 4 jumper wires, USB cable.

**📚 What you'll learn:**
- The sensor works like a **bat**: it sends out a high-pitched sound and listens for the echo.
- Longer echo time = farther object.
- `distance = time × speed of sound ÷ 2` (÷ 2 because the sound goes there *and* back).

**🌍 Real-life uses:** car parking sensors, robots that avoid walls, water-tank level meters.

</details>

<details>
<summary><b>3️⃣ Setting Up and Programming NodeMCU ESP8266</b></summary>

<br>

**🎯 Aim:** Get the NodeMCU (a cheap board with Wi-Fi built in) working in Arduino IDE and blink its LEDs.

**🧰 You need:** NodeMCU ESP8266, micro-USB cable, Arduino IDE, internet (to download the board package).

**📚 Steps covered in the PDF:**
1. Plug in the board and check **Device Manager** to see that the computer detects it.
2. Add the ESP8266 **board package URL** in Preferences.
3. Install **esp8266** from Boards Manager.
4. Select **NodeMCU 1.0 (ESP-12E Module)** and the right **COM port**.
5. Write, upload and test a blink program.

**💡 Takeaway:** once this works, every Wi-Fi project after this becomes possible.

</details>

<details>
<summary><b>4️⃣ IoT-based DHT Sensor for Temperature and Humidity</b></summary>

<br>

**🎯 Aim:** Learn how DHT sensors work and use one to measure temperature and humidity.

**🧰 You need:** DHT11, NodeMCU, micro-USB cable, jumper wires.

**📚 What you'll learn:**
- Inside the DHT11 is a **humidity-sensing part** and a **thermistor** (a part whose resistance changes with heat).
- It sends both readings down **a single wire**, which makes it very beginner-friendly.
- How to install the **Adafruit DHT library** and use its example sketch.

**⚖️ Honest limits:** the DHT11 is cheap but not super precise (about ±2 °C). Good for learning and room monitoring, not for science labs.

</details>

<details>
<summary><b>5️⃣ Interfacing PIR Sensor with Arduino</b></summary>

<br>

**🎯 Aim:** Detect movement with a PIR motion sensor and light an LED when it happens.

**🧰 You need:** Arduino UNO, PIR sensor (HC-SR501), LED, jumper wires, USB cable.

**📚 What you'll learn:**
- Everything warm gives off invisible **infrared** heat. Humans give off a lot.
- **PIR = Passive InfraRed.** "Passive" means it doesn't send anything out; it just watches for changes in heat.
- Why it needs a **calibration** (warm-up) time when first powered on.
- The two knobs on the sensor adjust **range** and **how long the output stays on**.

**🌍 Real-life uses:** automatic lights, burglar alarms, and the base of our [CA-2 project](../IoT_CAs/README.md).

</details>

<details>
<summary><b>6️⃣ Data Logging and Visualization Using ThingSpeak</b></summary>

<br>

**🎯 Aim:** Push live temperature and humidity readings to the **ThingSpeak** cloud and watch them as graphs.

**🧰 You need:** NodeMCU, DHT11, breadboard, jumper wires, ThingSpeak account, Wi-Fi.

**📚 What you'll learn:**
- **ThingSpeak** is a free website that stores your sensor readings and draws charts automatically.
- Data goes into a **channel** with up to 8 **fields** (we use Field 1 = temperature, Field 2 = humidity).
- Your device proves it's allowed to write using a **Write API Key**.

**💡 Takeaway:** your sensor is now visible from *anywhere in the world*, not just on your laptop. That's the "Internet" in IoT.

</details>

<details>
<summary><b>7️⃣ Fast-Tracking IoT Data with Blynk</b></summary>

<br>

**🎯 Aim:** Use **Blynk**, a low-code platform, to build a phone dashboard for your sensor without writing a mobile app.

**🧰 You need:** NodeMCU, DHT11, breadboard, jumper wires, Blynk account, Blynk IoT app on your phone, Wi-Fi.

**📚 What you'll learn:**
- **Low-code** = you drag-and-drop gauges and buttons instead of programming an app from scratch.
- **Templates, Datastreams and Virtual Pins**: how Blynk organises your data.
- Blynk only sends updates when needed, so it doesn't drown you in data.

**💡 Takeaway:** a working phone app in about 15 minutes.

</details>

<details>
<summary><b>8️⃣ Simplifying IoT with Node-RED and MQTT</b></summary>

<br>

**🎯 Aim:** Set up a message system between devices using **MQTT**, controlled visually through **Node-RED**.

**🧰 You need:** A PC with Node.js, Node-RED and the Mosquitto MQTT broker installed. No board needed!

**📚 The idea in plain words:**
- **MQTT** works like a **WhatsApp group** for devices. Devices *publish* (post) messages to a **topic** (the group name), and anyone *subscribed* to that topic receives them.
- The **broker** (Mosquitto) is the server that delivers the messages.
- **Node-RED** lets you wire up this whole flow by connecting boxes on screen.

**🔧 Flow built in the PDF:**

```mermaid
graph LR
    I["💉 Inject<br/>'Hello MQTT'"] --> O["📤 MQTT Out<br/>topic: test"]
    O -.-> B(("🏤 Mosquitto broker<br/>localhost:1883"))
    B -.-> N["📥 MQTT In<br/>topic: test"]
    N --> D["🐞 Debug<br/>shows message"]
```

**Quick install commands:**
```bash
npm install -g node-red     # install Node-RED (needs Node.js first)
node-red                    # start it, then open http://localhost:1880
mosquitto -v                # check the broker is running
```

</details>

<details>
<summary><b>9️⃣ IoT Design Methodology: Home Intrusion Detection System</b></summary>

<br>

**🎯 Aim:** Learn the step-by-step way engineers **plan** an IoT system before building it, using a home security system as the example.

**🧰 You need:** Just your brain and a notebook. This is a design experiment.

**📚 The design steps:**

| Step | Question it answers |
|------|---------------------|
| 1. Purpose & Requirements | *What should the system do?* Detect intruders in real time and alert the owner. |
| 2. Process Specification | *What happens, in order?* Collect data → check it → decide normal or not → raise alert. |
| 3. Domain Model | *Who and what is involved?* Homeowner, intruder, sensors, gateway, alert system, app. |
| 4. Information Model | *What does the data look like?* Sensor ID, time, motion true/false, door open/closed. |
| 5. Service Specifications | *What jobs does it do?* Monitoring, alerts, remote access, spotting patterns. |
| 6. Deployment Level | *How is it set up?* **IoT Level 4**: a home gateway does quick checks, the cloud does heavy lifting. |
| 7. Integrated Devices | *What else can plug in?* Cameras, sirens, smart locks, glass-break sensors. |
| 8. Application Level | *What does the user see?* Mobile app, web dashboard, voice alerts via Alexa/Google Home. |

**🧾 What one sensor "message" looks like (from the PDF):**

```json
{
  "sensor_id": "PIR_001",
  "status": "Motion Detected",
  "timestamp": "2025-04-07T14:30:00Z"
}
```

**🎬 Real-life scenario:** motion in the kitchen at 2:30 AM → gateway checks no one is supposed to be home → siren sounds + phone gets *"Warning: Motion in Kitchen at 2:30 AM!"* → owner checks the camera and taps *Call Security* or *Ignore* → event saved in the cloud for weekly reports.

**💡 Takeaway:** good IoT starts on paper. This experiment became the base of our [CA-2 project](../IoT_CAs/README.md).

</details>

---

## ✍️ Tips for writing your own lab journal

- [ ] Write the **Aim** in your own words, one sentence.
- [ ] List **every** component, including the USB cable and resistors.
- [ ] Draw or photograph your **actual wiring**; examiners love clear circuit photos.
- [ ] Paste a screenshot of the **Serial Monitor output**, not just the code.
- [ ] In the **Conclusion**, mention one real-world use and one limitation.

---

<div align="center">

**Next:** try the [🔌 code](../Arduino_Codes/README.md) yourself, or see the [🏆 CA projects](../IoT_CAs/README.md)

</div>
