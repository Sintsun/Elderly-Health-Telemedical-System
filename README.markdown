# Elderly healthcare telemedical system

An Arduino health station for elderly users. It measures heart rate, blood oxygen (SpO2), temperature and cuff pressure, shows the readings on a small OLED screen, and uploads them to ThingSpeak so that a doctor can look at them online. A user logs in by tapping an RFID card, and an e-paper display shows the last record stored for that card.

![The assembled system: Arduino Mega and Micro on a training board, RFID reader, e-paper display, blood pressure cuff with pump module, and two small sensor boards](images/overview.png)

> [!NOTE]
> This is a student project for academic purposes only. It is not a medical device. See [Limitations](#limitations) before you trust any reading.

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Hardware and wiring](#hardware-and-wiring)
- [Setup](#setup)
- [Usage](#usage)
- [Sensor processing](#sensor-processing)
- [Cloud data](#cloud-data)
- [Project structure](#project-structure)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)
- [References](#references)

## Features

- **OLED menu** with four tests, selected with the keys `1` to `4`. `Q` goes back to the menu.
- **Heart rate** as a number and a live trace
- **SpO2** from the red and infrared channels of a MAX3010x sensor
- **Temperature** from a serial infrared temperature module
- **Cuff pressure** measured with a pump and pressure sensor module
- **RFID login**, so users don't have to remember a password
- **Cloud storage** in ThingSpeak, with one channel per user and an upload every 60 seconds
- **E-paper summary** of the user's last stored record, driven by a second Arduino

![Five photos of the OLED screen: menu, heart rate trace with BPM, SpO2 value, blood pressure result, and the RFID message with the card number masked](images/oled_screens.jpg)

*OLED screens on the assembled system. The card number is masked in the RFID photo.*

## How it works

![A user taps a card and picks a test on the health station. Readings go to the OLED screen and to the ThingSpeak cloud, where a doctor can open them. The e-paper screen shows the last saved record](images/concept-overview.svg)

*The idea in one picture. Uploads only happen for the two registered cards.*

The Arduino Mega 2560 does almost everything: it reads the sensors, runs the menu, reads cards and talks to the cloud through an ESP8266 Wi-Fi module. The Arduino Micro only receives the last record over a serial line and draws it on the e-paper display.

```mermaid
flowchart LR
  subgraph S["Sensors"]
    pulse["Pulse sensor"]
    max["MAX3010x<br/>SpO2 sensor"]
    ir["Infrared<br/>temperature module"]
    bp["Pump and pressure<br/>sensor module"]
    card["MFRC522<br/>RFID reader"]
  end
  mega["Arduino Mega 2560<br/>ProjectWithUI.ino"]
  oled["OLED 128x64"]
  pc["PC serial monitor<br/>menu keys"]
  esp["ESP8266<br/>Wi-Fi module"]
  cloud[("ThingSpeak<br/>one channel per user")]
  micro["Arduino Micro<br/>Project_Micro.ino"]
  epaper["E-paper 200x200"]
  doctor["Doctor's browser"]

  pulse -->|"analog A2"| mega
  max -->|"I2C"| mega
  ir -->|"Serial2"| mega
  bp -->|"analog A0, A1"| mega
  card -->|"SPI"| mega
  pc -->|"USB serial"| mega
  mega -->|"I2C"| oled
  mega <-->|"Serial1"| esp
  esp <--> cloud
  cloud --> doctor
  mega -->|"software serial"| micro
  micro -->|"SPI"| epaper
```

### Menu states

The Mega checks for a card, uploads when 60 seconds have passed, and sends the last record to the Micro in every pass of the menu and of each test. It stops doing this only during the 10 second wait and on the blood pressure result screen.

```mermaid
stateDiagram-v2
  state "Setup: OLED, sensors, Wi-Fi, RFID" as Setup
  state "Heart rate" as HR
  state "Temperature" as TEMP
  state "SpO2" as OX
  state "Pumping" as PUMP
  state "Wait for 10 s" as WAIT
  state "Show BP result" as RESULT
  [*] --> Setup
  Setup --> Menu : sensor found, Wi-Fi connected
  Menu --> HR : 1
  Menu --> TEMP : 2
  Menu --> OX : 3
  Menu --> PUMP : 4
  HR --> Menu : Q
  TEMP --> Menu : Q
  OX --> Menu : Q
  PUMP --> WAIT : 130 mmHg reached
  WAIT --> RESULT : read the pressure once
  RESULT --> Menu : Q
```

### Tapping a card

```mermaid
sequenceDiagram
  actor U as User
  participant M as Mega
  participant T as ThingSpeak
  participant N as Micro
  U->>M: tap RFID card
  M->>M: show the UID on the OLED
  alt card is one of the two registered cards
    M->>T: read the time and fields 1 to 4
    T-->>M: last record
    M->>N: I, B, O, T and P values
    N->>N: redraw the "Last Record" page
  else unknown card
    M->>M: no cloud data, uploads are skipped
  end
```

## Hardware and wiring

| Part | Role |
| --- | --- |
| Arduino Mega 2560 | Main controller |
| Arduino Micro | E-paper controller |
| 0.96" OLED, 128x64, SSD1306, I2C address `0x3C` | Menu and live readings |
| 1.54" e-paper, 200x200, GDEH0154D67 | Last stored record |
| Analog pulse sensor | Heart rate |
| MAX3010x optical sensor (`MAX30105` class in the code) | SpO2 |
| Infrared temperature module with a serial output | Temperature |
| Pump control circuit with pressure sensor module and cuff | Cuff pressure |
| MFRC522 RFID reader | User login |
| ESP8266 module with AT firmware | Wi-Fi |

### Arduino Mega 2560 pins

| Pin | Connects to | Set in the code as |
| --- | --- | --- |
| A0 | `HB-o/p` of the pump circuit | `analogRead(A0)` |
| A1 | `BP-o/p` of the pressure sensor module | `analogRead(A1)` |
| A2 | Pulse sensor signal | `analogRead(2)` |
| D5 | MFRC522 RST | `RST_PIN` |
| D8 | Micro D10 | Software serial TX, 19200 baud |
| D9 | Not used for data. The Micro sends nothing back | Software serial RX |
| D12 | Pump control (see the note below) | `analogWrite(12, ...)` |
| D13 | Valve control (see the note below) | `analogWrite(13, 0)` |
| D16 (TX2), D17 (RX2) | Temperature module RX and TX, 9600 baud | `Serial2` |
| D18 (TX1), D19 (RX1) | ESP8266 RX and TX, 115200 baud | `Serial1` |
| D20 (SDA), D21 (SCL) | OLED and MAX3010x | I2C |
| D50, D51, D52 | MFRC522 MISO, MOSI, SCK | SPI |
| D53 | MFRC522 SDA (chip select) | `SS_PIN` |

In the automatic test, D12 drives the pump and D13 the valve. The comments in the sketches describe an older manual test, where D13 and D12 were buttons for recording the systolic and diastolic pressure.

### Arduino Micro pins

| Pin | Connects to |
| --- | --- |
| D10 | Mega D8 (software serial RX, 19200 baud) |
| D11 | Software serial TX, not used |
| A0 | E-paper CS |
| D7 | E-paper DC |
| D8 | E-paper RST |
| D9 | E-paper BUSY |
| MOSI, SCK | E-paper data and clock (SPI) |

Connect the grounds of both boards.

## Setup

### 1. Software

- [Arduino IDE](https://www.arduino.cc/en/software) 1.8 or newer
- The libraries in [`libraries/`](libraries). Copy the ones below into your Arduino `libraries` folder, or install the same versions with the Library Manager.

| Library folder | Version | Used for |
| --- | --- | --- |
| `Adafruit_SSD1306`, `Adafruit_GFX_Library`, `Adafruit_BusIO` | 2.5.7, 1.11.3, 1.14.1 | OLED |
| `MAX3010x_Sensor_Library` | 1.0.3 | SpO2 sensor |
| `MFRC522` | 1.4.10 | RFID |
| `WiFiEsp` | 2.2.2 | ESP8266 over AT commands |
| `ThingSpeak` | 2.0.1 | Cloud |
| `ArduinoJson` | 6.19.4 | Holds the current reading |
| `MySQL_Connector_Arduino` | 1.2.0 | Included by the main sketch |
| `GxEPD2`, `U8g2_for_Adafruit_GFX` | 1.4.9, 1.8.0 | E-paper (Micro) |

The other folders in `libraries/` are not needed by these sketches.

### 2. ThingSpeak

Create one channel per user in [ThingSpeak](https://thingspeak.com) with these fields, in this order:

| Field | Value |
| --- | --- |
| 1 | Heart rate (BPM) |
| 2 | SpO2 (%) |
| 3 | Temperature (°C) |
| 4 | Pressure (mmHg) |

### 3. Your own settings

Get the code:

```bash
git clone https://github.com/Sintsun/Elderly-Health-Telemedical-System.git
```

Then change these values in `Arduino mege 2560/ProjectWithUI/ProjectWithUI.ino`. Use your own network, channels, keys and cards, and do not commit them to a public repository.

The Wi-Fi, API key and MySQL values are placeholders that start with `YOUR_`, so you can find them with a search.

| Setting | What to enter |
| --- | --- |
| `ssid`, `pass` | Your Wi-Fi name and password |
| `myChannelNumber_Patient1`, `myChannelNumber_Patient2` | ThingSpeak channel numbers, as numbers without quotes |
| `myWriteAPIKey_Patient1`, `myWriteAPIKey_Patient2` | Write API key of each channel |
| Channel numbers and read keys inside `CloudReading()` | These are written directly in the function calls. Changing the `myReadAPIKey_...` constants has no effect |
| Card UIDs in `CloudUploading()` and `rfid()` | UID of each card: 8 hexadecimal digits in capitals, such as `<CARD1UID>` |

Enter the same card UIDs in `Communication()` in `Arduino micro/Project_Micro/Project_Micro.ino`, so that the e-paper shows the right one. The Mega prints the UID of every card you tap on the OLED, which is an easy way to find it.

### 4. Upload

1. Open `Arduino mege 2560/ProjectWithUI/ProjectWithUI.ino`, choose the board Arduino Mega 2560 and upload.
2. Open `Arduino micro/Project_Micro/Project_Micro.ino`, choose Arduino Micro and upload.

To test one sensor at a time, upload the small sketch for that sensor first. These sketches need no Wi-Fi and no RFID card.

| Test sketch | Shows |
| --- | --- |
| `Heart Rate Sensor` | Pulse trace and BPM on the OLED |
| `spO2 sensor` | SpO2 |
| `Temperature Sensor` | Temperature on the OLED, all module values on the serial monitor |
| `Pressure Sensor` | Cuff pressure. The comments at the top list the wiring |

## Usage

1. Connect the Mega by USB and open the serial monitor at 115200 baud. The menu keys are typed there.
2. Wait until the serial monitor prints `Connected`. The menu then appears on the OLED.
3. Tap a registered card. The OLED shows the UID and `Reading data from the cloud`, and the e-paper changes to that user's last record.
4. Send `1`, `2`, `3` or `4` to start a test:
   - `1` Heart rate: put a finger on the pulse sensor.
   - `2` Temperature: hold the module near the skin.
   - `3` SpO2: put a finger on the MAX3010x and keep still.
   - `4` Blood pressure: put on the cuff first. The pump runs until 130 mmHg, the screen shows `Wait for 10s`, then the result.
5. Send a capital `Q` to return to the menu.
6. Readings are uploaded to the logged-in user's channel every 60 seconds.

## Sensor processing

### Heart rate

The sketch reads A2 and draws each value on the OLED, moving one pixel to the right each time and clearing the screen after 128 pixels. A beat starts when the value goes above 550 and ends when it falls below 500. The BPM is 60000 divided by the milliseconds between two beat starts. Only values above 60 are stored for upload.

### SpO2

![Three steps: red and infrared light shine into a finger, the size of the pulse in each signal gives R, and a curve turns R into an SpO2 value](images/spo2-principle.svg)

*How the SpO2 value is made. The 1% and 2% are example numbers; the curve is the formula used in the sketch.*

```mermaid
flowchart TD
  raw["Red and IR samples<br/>400 per second"]
  finger{"Red above 10000<br/>for 500 ms?"}
  reset["Reset filters"]
  lp["Low-pass 5 Hz"]
  stat["Min, max, average<br/>of red and IR"]
  hp["High-pass 0.5 Hz,<br/>then differentiate red"]
  beat{"Beat found?"}
  calc["R, then SpO2"]
  out["Limit to 90-100,<br/>OLED and upload"]

  raw --> finger
  finger -->|"no"| reset
  finger -->|"yes"| lp
  lp --> stat
  lp --> hp --> beat
  beat -->|"yes"| calc
  stat --> calc --> out
```

A beat is counted when the slope changes from positive to negative and then drops below -2000, at least 300 ms after the previous beat. For each beat between 50 and 250 BPM:

```text
R    = ((red_max - red_min) / red_avg) / ((ir_max - ir_min) / ir_avg)
SpO2 = 1.5958422 * R² - 34.6596622 * R + 112.6898759
```

Results above 100 are shown as 99, and results below 90 are shown as 90.

### Temperature

The module sends frames that start with `0xA4 0x03`. The sketch checks the register, the length and the checksum, and then reads three temperatures and the emissivity, each stored as the value times 100. The first temperature (`to`) is shown and uploaded. The others go to the serial monitor.

### Cuff pressure

The sensor voltage on A1 is converted with the formula from the sensor's sensitivity chart, with a supply voltage of 5 V:

```text
pressure (mmHg) = 80.0064 * 5 * ADC / 1023 - 24.0019
```

The cuff is pumped to 130 mmHg. The sketch then waits 10 seconds and reads the pressure once. That single number is the result. The program does not work out systolic and diastolic pressure.

### Mega to Micro messages

The Mega sends one letter followed by a number for each value. The numbers come from the cloud record, not from the live sensors.

| Message | Meaning |
| --- | --- |
| `I1`, `I2` | Registered card 1 or 2 |
| `B72` | Heart rate |
| `O98.00` | SpO2 |
| `T36.50` | Temperature |
| `P110.00` | Pressure |

## Cloud data

A doctor can open the user's ThingSpeak channel in a browser to see the current values and the history. This repository has no website of its own.

![Four ThingSpeak charts for BPM, SpO2, temperature and blood pressure](images/thingspeak_charts.png)

*ThingSpeak channel page from a project test, cropped to the four field charts.*

## Project structure

```text
Elderly-Health-Telemedical-System/
├── Arduino mege 2560/
│   ├── ProjectWithUI/          Complete system: menu, sensors, RFID, cloud
│   │   ├── ProjectWithUI.ino
│   │   └── filters.h           Filters and statistics for the SpO2 signal
│   ├── Heart Rate Sensor/      Test sketch
│   ├── Pressure Sensor/        Test sketch
│   ├── Temperature Sensor/     Test sketch
│   └── spO2 sensor/            Test sketch
├── Arduino micro/
│   └── Project_Micro/          E-paper display
├── libraries/                  Third-party Arduino libraries
├── images/                     Photos for this README
└── README.markdown
```

There is no separate ESP8266 sketch. The module runs its AT firmware and the Mega controls it with the `WiFiEsp` library.

## Limitations

- **SpO2 below 90% is never shown.** Low results are replaced by 90, so the display can hide a dangerous value.
- **Cuff pressure is not a full blood pressure measurement.** See [Cuff pressure](#cuff-pressure).
- **A second blood pressure test may not pump.** The pump pin is switched with `analogWrite(12, HIGH)`, where `HIGH` is only 1 on a scale of 0 to 255, and the code then reads the same pin to decide whether the test is over. From reading the code, the first test after power-up should work, but a later one can jump straight to the result screen with the old number. Restart the board between tests, or control the pump with `digitalWrite` and a separate "finished" variable.
- **Heart rates of 60 BPM or lower are shown but not uploaded.**
- **Only two users.** Cards and channels are written into the code.
- **A card is needed before anything is uploaded.** The login stays active until another card is tapped.
- **The MySQL code is unfinished.** It sends an `INSERT` with unfilled placeholders, so nothing useful is stored. You can remove it.
- **Anyone holding a card can log in.** The card number is the only check.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| Stops after `Sensor not found` | The MAX3010x did not answer on I2C. Check SDA, SCL and power. The sketch does not continue without it |
| Keeps printing dots after `Attempting to connect to SSID` | Wrong Wi-Fi name or password, or the ESP8266 does not answer at 115200 baud. The menu only starts after a connection |
| `This patient is not in our database` | No card has been tapped yet, or its UID is not in the code |
| `Problem updating channel. HTTP error code ...` | Check the write API key and the channel fields |
| `Q` does nothing | Send a capital `Q`. During the blood pressure test it only works on the result screen |
| E-paper shows zeros | No card has been tapped since start-up, or the D8 to D10 wire or the ground wire is missing |

## References

- [Arduino reference](https://www.arduino.cc/reference/en/)
- [Heart rate tutorial](https://create.arduino.cc/projecthub/Techatronic/how-to-make-heart-rate-monitor-15c86b)
- [SpO2 and blood pressure tutorial](https://create.arduino.cc/projecthub/protocentral/measure-spo2-heart-rate-and-bp-trends-bptusing-arduino-bcc316)
- [RFID tutorial](https://create.arduino.cc/projecthub/Aritro/security-access-using-rfid-reader-f7c746)
- Technical Training II Manual
