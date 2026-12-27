# Insova: a glove that measures hand tremor

A wearable prototype for people with Parkinson's disease. Tremor makes everyday things hard, starting with eating and drinking: a full cup or a spoon is difficult to hold steady. The glove senses hand motion, separates tremor from normal movement, and reports the tremor so the user or a carer can see it.

**Award:** 2nd place, Healthcare track, Smart Healthcare Hackathon, Benha University, February 2026. Team project.

## What it is

- An ESP32 microcontroller and an MPU6050 six-axis motion sensor (accelerometer + gyroscope) mounted on a glove.
- Firmware that samples the sensor, looks at the signal in the frequency domain, and finds the tremor component.
- A companion app that receives the result and shows it to the user.
- Built as a working prototype and demonstrated at the hackathon and at the Al-Azhar Engineering Applications Expo 2026.

## How it works

1. The MPU6050 streams acceleration and rotation data to the ESP32 over I2C.
2. The ESP32 keeps a short window of samples and runs an FFT over it.
3. It looks for a dominant oscillation in the tremor band and measures its amplitude.

## What it demonstrates

- Sensor integration on a microcontroller: I2C, sampling rate, timing.
- Frequency-domain signal processing on a small device instead of a simple threshold on raw values.
- A full path from sensor to app, not a bench demo that stops at the serial monitor.
- Problem framing: a clinical need (tremor during eating and drinking) turned into a device.

## Hardware

- ESP32 board
- MPU6050 module
- Glove, wiring, power supply

## How to run

1. Flash the ESP32 from the Arduino IDE and open the serial monitor.
2. Shake the glove by hand; the app should show the oscillation frequency.

## Results

- Working prototype.
- No accuracy figure measured against a clinical reference.

## Limitations

- This is a prototype, not a validated medical device. It has not been tested on patients, not compared to a reference sensor, and not reviewed by a clinician.
- Tremor was reproduced by hand movement, not by recording real patients.

## Next steps

- Compare the reading against a phone accelerometer or a commercial reference.
- Record real sessions and check the frequency against a neurologist's rating.
