# Smart Pill Reminder & Medicine Dispenser using ESP32

**Student:** Rahul Pokhariyal  
**Roll No.:** 2601730090  
**Programme:** B.Tech CSE (AI & ML), K.R. Mangalam University  
**Project guide:** Mr. Ritesh Kumar  
**Project type:** Individual project  
**Project month:** November 2026

## Overview
A student-built pill reminder prototype with a circular seven-compartment tray, ESP32 controller, servo motor, 16x2 I2C LCD, buzzer, three push buttons, buck converter, breadboard and jumper wires. Blynk is used for remote status monitoring and event notifications.

## Hardware and firmware notes
- Buzzer: GPIO18
- Servo signal: GPIO19
- SET / UP / DOWN buttons: GPIO25 / GPIO26 / GPIO27
- LCD: 16x2 I2C, address 0x27, SDA GPIO21, SCL GPIO22
- Blynk V0: slots remaining; V1: status; V2: current time; V3: next dose; V4: reset
- Supplied firmware snapshot configures three daily dose records and servo positions 20, 90 and 160 degrees. It does not yet implement independent seven-position indexing for the seven-compartment physical tray.

## Safety and scope
This is an educational prototype, not a certified medical device. It does not verify medicine identity, dosage, or ingestion. Do not rely on it as the only safeguard for critical medication. Test mechanical movement empty and under supervision.

## Project report
The PDF and editable DOCX report files are available as deliverables in the associated project submission.

## Security
Never commit Wi-Fi passwords or Blynk authentication tokens. Use placeholders and rotate any credentials that may have been exposed.
