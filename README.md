# Arduino Motion Alert

A PIR sensor on an Arduino detects motion; a Python script on the connected computer records a
10-second webcam clip and sends it through Gmail to a phone's email-to-SMS gateway.

A personal hardware project from 2025.

## How it works

```
PIR sensor → Arduino (Motion_Sensor.ino) ── serial "START_VIDEO" ──▶ security.py
                                                    webcam clip (OpenCV) → Gmail SMTP → phone
```

The Arduino calibrates the sensor for 15 seconds, then signals at most once every 10 minutes.

## Hardware

- Arduino board (the sketch uses pins 13 and 31)
- PIR motion sensor on pin 13
- LED on pin 31 (optional)
- A computer with a webcam, connected over USB

## Setup

1. Upload `Motion_Sensor.ino` with the Arduino IDE.
2. `pip install -r requirements.txt`
3. `cp .env.example .env` and fill it in.
4. Set the serial port in `security.py` to your Arduino's, then run `python security.py`.

## Also here

`hand_recognition.py` is a separate experiment: it counts raised fingers with MediaPipe and sends
the count to an Arduino over serial.

## Limitations

- The serial port is hardcoded.
- Carrier email-to-SMS gateways are limited and may reject video attachments.
- No automated tests, and the code has not been run against hardware since these fixes.
