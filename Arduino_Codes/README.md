<div align="center">

# 🔌 Arduino Codes

### *Eight ready-to-upload sketches, from a blinking light to a live phone dashboard*

![Sketches](https://img.shields.io/badge/Sketches-8-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Boards](https://img.shields.io/badge/Boards-Arduino%20UNO%20%7C%20NodeMCU-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner%20→%20Cloud-4CAF50?style=for-the-badge)

[⬅️ Back to main page](../README.md) · [🧪 Matching lab write-ups](../IoT_Experiments/README.md) · [🏆 CA projects](../IoT_CAs/README.md)

</div>

---

## 🤔 What is in this folder?

A **sketch** is simply the name Arduino gives to a program. Each folder below holds one sketch (a `.ino` file). Open it in the Arduino IDE, plug in your board, press **Upload**, and it runs.

The sketches are numbered in the order you should try them. Each one adds **one new idea** on top of the previous one.

```mermaid
graph LR
    S1["💡 1<br/>Built-in LED"] --> S2["🔴 2<br/>External LED"]
    S2 --> S3["📏 3<br/>Distance sensor"]
    S3 --> S4["📶 4<br/>NodeMCU LED"]
    S4 --> S5["🌡️ 5<br/>Temp & humidity"]
    S5 --> S6["👁️ 6<br/>Motion sensor"]
    S6 --> S7["📊 7<br/>ThingSpeak cloud"]
    S7 --> S8["📱 8<br/>Blynk phone app"]
```

---

## 🗂️ Quick overview

| # | Sketch | Board | What you will see | Needs Wi-Fi? | Lab write-up |
|:-:|--------|:-----:|-------------------|:------------:|:------------:|
| 1 | [Internal LED Activation](Sketch1_Internal_LED_Activation/Sketch1_Internal_LED_Activation.ino) | UNO | The tiny LED on the board blinks | ❌ | [Exp 1](../IoT_Experiments/Experiment%201%20-%20Arduino%20Pin%20Config%20+%20LED.pdf) |
| 2 | [External LED Blinking](Sketch2_External_LED_Blinking/Sketch2_External_LED_Blinking.ino) | UNO | An LED on your breadboard blinks | ❌ | [Exp 1](../IoT_Experiments/Experiment%201%20-%20Arduino%20Pin%20Config%20+%20LED.pdf) |
| 3 | [Ultrasonic Sensor](Sketch3_Ultrasonic_Sensor/Sketch3_Ultrasonic_Sensor.ino) | UNO | Distance (in cm) printed on screen | ❌ | [Exp 2](../IoT_Experiments/Experiment%202%20-%20Application%20of%20Ultrasonic%20Sensor%20with%20Arduino.pdf) |
| 4 | [NodeMCU LED](Sketch4_Node_MCU_Led/Sketch4_Node_MCU_Led.ino) | NodeMCU | The NodeMCU's own LED blinks | ❌ | [Exp 3](../IoT_Experiments/Experiment%203%20-%20Setting%20Up%20and%20Programming%20NodeMCU%20ESP8266%20Using%20Arduino%20IDE.pdf) |
| 5 | [DHT Sensor](Sketch5_DHT_Sensor/Sketch5_DHT_Sensor.ino) | NodeMCU | Temperature and humidity on screen | ❌ | [Exp 4](../IoT_Experiments/Experiment%204%20-%20IoT-based%20DHT%20Sensor%20for%20Temperature%20and%20Humidity%20Measurement.pdf) |
| 6 | [PIR Sensor](Sketch6_Pir_Sensor/Sketch6_Pir_Sensor.ino) | UNO | LED lights up when someone moves | ❌ | [Exp 5](../IoT_Experiments/Experiment%205%20-%20Interfacing%20PIR%20Sensor%20with%20Arduino.pdf) |
| 7 | [ThingSpeak](Sketch7_ThingsSpeak/Sketch7_ThingsSpeak.ino) | NodeMCU | Live graphs on a website | ✅ | [Exp 6](../IoT_Experiments/Experiment%206%20-%20Data%20Logging%20Using%20Thingspeak.pdf) |
| 8 | [Blynk App](Sketch8_BlynkApp/Sketch8_BlynkApp.ino) | NodeMCU | Live readings in a phone app | ✅ | [Exp 7](../IoT_Experiments/Experiment%207%20-%20Fast%20Tracking%20with%20BlynkIoT.pdf) |

> [!NOTE]
> **UNO or NodeMCU?** The *Arduino UNO* is a simple board with no internet. The *NodeMCU* (built around the ESP8266 chip) looks similar but has **Wi-Fi built in**, which is what lets sketches 7 and 8 send data online.

---

## 📖 Plain-English glossary

<details>
<summary><b>Click to open: words you will keep seeing</b></summary>

<br>

| Word | What it actually means |
|------|------------------------|
| **Pin** | One of the little metal holes/legs on the board. You plug wires into them. |
| **`setup()`** | Code that runs **once** when the board turns on. |
| **`loop()`** | Code that runs **again and again forever** after `setup()`. |
| **`HIGH` / `LOW`** | Turn a pin **on** (sends voltage) / **off** (no voltage). |
| **`delay(1000)`** | Pause for 1000 milliseconds = **1 second**. |
| **Serial Monitor** | A small window in Arduino IDE (🔍 icon, top-right) where the board can "print" text to your computer. |
| **Baud rate** | How fast the board talks to the Serial Monitor. The number in `Serial.begin(...)` **must match** the dropdown in the Serial Monitor, or you'll see gibberish. |
| **Library** | Ready-made code someone else wrote, so you don't have to. Installed from *Sketch → Include Library → Manage Libraries*. |
| **GPIO** | "General Purpose Input/Output". Just the chip's own number for a pin. On NodeMCU, `D2` printed on the board = GPIO `4` in code. |
| **API key / Auth token** | A password that tells a cloud website "this data is from *my* device". |

</details>

---

## 🔍 Each sketch explained

<details>
<summary><h3>💡 Sketch 1: Internal LED Activation</h3></summary>

**In one line:** make the LED that is already soldered onto the Arduino UNO blink.

**You need:** Arduino UNO + USB cable. No wiring at all.

**How it works:**
1. `pinMode(LED_BUILTIN, OUTPUT)` says: "the built-in LED pin (pin 13) is something I will *control*."
2. In the loop it turns the LED **on for 0.5 s**, then **off for 2 s**, forever.

**Try this:** change `500` and `2000` to other numbers and re-upload. Can you make it blink like a heartbeat?

> [!TIP]
> The code comments say "wait for a second", but the actual values are 0.5 s and 2 s. Always trust the number, not the comment!

</details>

<details>
<summary><h3>🔴 Sketch 2: External LED Blinking</h3></summary>

**In one line:** same blink, but with your own LED on a breadboard.

**You need:** UNO, 1 LED, 1 resistor (220 Ω or 330 Ω), breadboard, 2 jumper wires.

**Wiring:**

| From | To |
|------|----|
| UNO **pin 12** | Resistor → LED **long leg** (+) |
| LED **short leg** (−) | UNO **GND** |

**How it works:** pin 12 is switched on for 1 s and off for 1 s.

> [!WARNING]
> Never skip the resistor. Without it, too much current flows and the LED (or the pin) can burn out. If the LED doesn't light, try flipping it around; LEDs only work one way.

</details>

<details>
<summary><h3>📏 Sketch 3: Ultrasonic Sensor (HC-SR04)</h3></summary>

**In one line:** measure how far away an object is, like a bat using echoes.

**You need:** UNO, HC-SR04 sensor, 4 jumper wires.

**Wiring:**

| HC-SR04 pin | UNO pin |
|-------------|---------|
| VCC | 5V |
| Trig | 6 |
| Echo | 7 |
| GND | GND |

**How it works:**
1. The **Trig** pin is switched on for 10 microseconds, which makes the sensor shout a sound too high for humans to hear.
2. The **Echo** pin tells us how long the sound took to bounce back (`pulseIn`).
3. Sound travels ≈ **0.034 cm per microsecond**. It goes *there and back*, so we divide by 2:

   ```
   distance (cm) = time × 0.034 ÷ 2
   ```
4. The result is printed on the Serial Monitor at **9600** baud.

**Try this:** move your hand closer and farther from the sensor and watch the number change.

> [!TIP]
> The readings scroll very fast because there's no pause in the loop. Add `delay(500);` as the last line of `loop()` to make them easier to read.

</details>

<details>
<summary><h3>📶 Sketch 4: NodeMCU LED</h3></summary>

**In one line:** your first program on the Wi-Fi board (NodeMCU ESP8266).

**You need:** NodeMCU + micro-USB cable. No wiring (uses the on-board LED on pin `D4`).

**How it works:** pin `D4` is switched on for 3 s, off for 3 s.

> [!NOTE]
> On the NodeMCU the built-in LED is "upside-down": it lights up when the pin is **LOW** and goes dark when **HIGH**. So don't worry if the timing looks reversed.

**First time using NodeMCU?** Follow the board setup in the [Getting Started](#-getting-started) section below first.

</details>

<details>
<summary><h3>🌡️ Sketch 5: DHT11 Temperature & Humidity</h3></summary>

**In one line:** read the room's temperature (°C and °F) and humidity (%) every 2 seconds.

**You need:** NodeMCU, DHT11 sensor, 3 jumper wires.
**Library:** *DHT sensor library* by Adafruit (it will ask to install *Adafruit Unified Sensor* too; say yes).

**Wiring:**

| DHT11 pin | NodeMCU pin |
|-----------|-------------|
| VCC (+) | 3V3 |
| DATA (out) | **D2** (= GPIO 4 in code) |
| GND (−) | GND |

**How it works:** `dht.readTemperature()` and `dht.readHumidity()` ask the sensor for values, then `Serial.print` shows them, for example:

```
Temp: 29.50 C, 85.10 F, Hum: 62.00%
```

Open the Serial Monitor at **9600** baud.

> [!TIP]
> Seeing `nan`? That means "not a number": the sensor didn't answer. Check the DATA wire is really on D2.

</details>

<details>
<summary><h3>👁️ Sketch 6: PIR Motion Sensor</h3></summary>

**In one line:** an LED turns on whenever someone walks past, like an automatic corridor light.

**You need:** UNO, PIR sensor (HC-SR501), optional LED, jumper wires.

**Wiring:**

| PIR pin | UNO pin |
|---------|---------|
| VCC | 5V |
| OUT | **3** |
| GND | GND |
| *(LED + resistor)* | **13** (or just watch the built-in LED) |

**How it works:**
1. **Warm-up (30 s):** a PIR sensor needs time to learn what the "empty room" looks like. You'll see dots printing: `calibrating sensor ......`
2. When it sees body heat moving, the LED turns on and it prints `motion detected at 42 sec`.
3. If nothing moves for **5 seconds**, it prints `motion ended at ... sec`.

**Try this:** the orange knobs on the PIR sensor change its **range** and **how long it stays on**. Twist them and compare.

</details>

<details>
<summary><h3>📊 Sketch 7: ThingSpeak Cloud Logging</h3></summary>

**In one line:** send temperature and humidity to the internet and see them as live graphs on [ThingSpeak.com](https://thingspeak.com/).

**You need:** NodeMCU, DHT11, Wi-Fi, a free ThingSpeak account.

**Wiring:** DHT11 DATA → **D3** (= GPIO 0 in code), VCC → 3V3, GND → GND.

**Before uploading, fill in 3 things at the top of the file:**

```cpp
String apiKey = "API-from-ThingSpeak";   // ← your channel's Write API Key
const char *ssid = "wifi-name";          // ← your Wi-Fi name
const char *pass = "wifi-password";      // ← your Wi-Fi password
```

**Setting up ThingSpeak:**
- [ ] Sign up at [thingspeak.com](https://thingspeak.com/)
- [ ] **Channels → New Channel**, tick **Field 1** (Temperature) and **Field 2** (Humidity), save
- [ ] Open the **API Keys** tab and copy the **Write API Key** into the sketch
- [ ] Upload, open Serial Monitor at **115200** baud, then watch the **Private View** tab fill up

**How it works:** the board joins your Wi-Fi, reads the sensor, then sends a small web message to `api.thingspeak.com` with `field1 = temperature` and `field2 = humidity`.

> [!IMPORTANT]
> A free ThingSpeak account only accepts **one update every 15 seconds**. The sketch currently waits only 1 second (`delay(1000)`), so most updates get ignored. Change the last line to `delay(15000);` for a clean graph.

</details>

<details>
<summary><h3>📱 Sketch 8: Blynk Phone App</h3></summary>

**In one line:** see live temperature and humidity on gauges in the Blynk app on your phone.

**You need:** NodeMCU, DHT11, Wi-Fi, a free [Blynk](https://blynk.io/) account, and the *Blynk IoT* app (Play Store / App Store).
**Libraries:** *Blynk* by Volodymyr Shymanskyy + *DHT sensor library* by Adafruit.

**Wiring:** DHT11 DATA → **D4** (= GPIO 2 in code), VCC → 3V3, GND → GND.

**Setting up Blynk:**
- [ ] On [blynk.cloud](https://blynk.cloud/), create a **Template** (hardware: ESP8266, connection: Wi-Fi)
- [ ] Add two **Datastreams**: `V0` = Temperature, `V1` = Humidity
- [ ] Create a **Device** from that template and copy the three lines it gives you (`BLYNK_TEMPLATE_ID`, `BLYNK_TEMPLATE_NAME`, `BLYNK_AUTH_TOKEN`)
- [ ] Paste them over the top three lines of the sketch, and fill in your Wi-Fi name and password
- [ ] In the phone app, add two **Gauge** widgets linked to V0 and V1
- [ ] Upload, open Serial Monitor at **115200** baud

**How it works:** a timer calls `sendSensor()` repeatedly. That function reads the DHT11 and pushes the values to Blynk with `Blynk.virtualWrite(V0, t)` and `Blynk.virtualWrite(V1, h)`. A **virtual pin** (V0, V1…) isn't a real pin; it's just a labelled "mailbox" in the cloud that the app reads from.

> [!IMPORTANT]
> The timer is set to `100L` (every 0.1 s), but Blynk asks for **no more than 10 values per second**, and this sends 20. Change it to `timer.setInterval(2000L, sendSensor);` (every 2 s). The DHT11 can't refresh faster than that anyway.

</details>

---

## 🚀 Getting Started

<details open>
<summary><b>Step-by-step setup (do this once)</b></summary>

<br>

1. **Install the Arduino IDE** from [arduino.cc/en/software](https://www.arduino.cc/en/software).
2. **Add NodeMCU support** (only needed for sketches 4, 5, 7, 8):
   - *File → Preferences →* paste this into **Additional Boards Manager URLs**:
     ```
     http://arduino.esp8266.com/stable/package_esp8266com_index.json
     ```
   - *Tools → Board → Boards Manager*, search **esp8266**, click **Install**.
3. **Install libraries** (*Sketch → Include Library → Manage Libraries*):
   - `DHT sensor library` by Adafruit (+ `Adafruit Unified Sensor`) for sketches 5, 7, 8
   - `Blynk` by Volodymyr Shymanskyy for sketch 8
4. **Pick your board** under *Tools → Board*:
   - Arduino UNO → **Arduino Uno**
   - NodeMCU → **NodeMCU 1.0 (ESP-12E Module)**
5. **Pick your port** under *Tools → Port* (the one that appears when you plug in the board).
6. Open a `.ino` file and click **Upload ➡️**.

</details>

---

## 🛠️ Something not working?

| Problem | Most likely fix |
|---------|-----------------|
| No port shows up | Try another USB cable (some only charge, no data). NodeMCU may need the **CH340** or **CP2102** USB driver. |
| Serial Monitor shows `⸮⸮⸮` gibberish | Set the baud rate dropdown to match `Serial.begin(...)` in the code (9600 or 115200). |
| Sensor shows `nan` or `Failed to read from DHT sensor!` | Check the DATA wire is on the right pin, and that VCC/GND aren't swapped. |
| Stuck printing `.....` forever (sketch 7/8) | Wrong Wi-Fi name/password, or a 5 GHz network. The ESP8266 only supports **2.4 GHz**. |
| `DHT.h: No such file or directory` | Install the DHT library (step 3 above). |
| Upload fails on NodeMCU | Hold the **FLASH** button on the board while it says *Connecting…*. |

> [!CAUTION]
> Never share a screenshot or upload of your code with your **real** Wi-Fi password, API key, or Blynk token in it. The sketches here use placeholders like `"wifi-password"` for that reason.

---

<div align="center">

**Next:** read the matching theory in [🧪 IoT_Experiments](../IoT_Experiments/README.md), or see how it all comes together in [🏆 IoT_CAs](../IoT_CAs/README.md)

</div>
