# Smart Motorcycle Crash Detection and Emergency Alert System

An IoT system that detects motorcycle crashes and falls in real time and sends the rider's GPS location to emergency contacts through the cloud and an Android app.

**Course:** Embedded Systems (composite experiment), Zhejiang University of Technology (ZJUT), 2025–2026
**Team:** Group leader (4 members), with **overall responsibility for planning, task allocation, integration and delivery**

## Demo videos

- [Crash test demo](https://drive.google.com/file/d/1jO8hjpd86XaDgnKtqu94UoEdupStiCNn/view?usp=sharing)
- [Full system workflow demo](https://drive.google.com/file/d/1A3lnwccHvP3d4Hw_5FSTh_TPHeprWcAa/view?usp=sharing)

## How it works

1. A **Raspberry Pi Pico W** reads the **MPU6050** accelerometer and gyroscope and the **NEO-6M GPS**.
2. A threshold-based detection algorithm with three detection cases decides whether a crash has happened.
3. An LCD, RGB LEDs, a buzzer and a status LED show the system state; push buttons power the system, acknowledge an alert and restart it.
4. On a crash, the device writes the alert to **Firebase Realtime Database** and fires **IFTTT** webhooks (email and notification), including Google Maps and Amap location links.
5. The **Android app** shows the alert in real time, keeps an alert history and manages emergency contacts.

Total hardware cost: about 125 RMB.

## Contents

```
firmware/       MicroPython for the Pico W (main loop, MPU6050, I2C LCD drivers)
android-app/    Android receiver app (Java)
docs/           Project report
```

## Running

**Firmware:** copy `firmware/secrets_example.py` to `secrets.py`, fill in your Wi-Fi, Firebase and IFTTT values, and upload all `firmware/*.py` files to the Pico W (for example with Thonny).

**Android app:** open `android-app/` in Android Studio, create a Firebase project, and place your own `google-services.json` in `android-app/app/`.

## Technologies

MicroPython, Raspberry Pi Pico W, MPU6050, NEO-6M GPS, I2C LCD, WS2812 LEDs, Firebase Realtime Database, IFTTT, Android (Java)

## Report

[docs/Report.pdf](docs/Report.pdf)
