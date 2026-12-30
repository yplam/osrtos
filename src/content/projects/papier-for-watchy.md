---
title: Papier for Watchy
summary: Papier is a minimalist 200 × 200 monochrome watch face created for the open-source
  SQFMI Watchy e-paper smartwatch. Built using the Arduino and ESP-IDF frameworks
  over FreeRTOS, it targets both the original ESP32 Watchy v2.0 and ESP32-S3 Watchy
  V3. It features high-contrast serif typography, reads the real-time clock, and optimizes
  battery life through deep sleep between display updates.
slug: papier-for-watchy
codeUrl: https://github.com/Norulab/watchy-papier
siteUrl: https://norulab.com/en/watch-faces/#papier-watchy-v3
version: v1.0.1-watchy-v3-offline
lastUpdated: '2026-12-29'
licenses:
- GPL-3.0
image: /202612/watchy-papier_0.avif
rtos: freertos
topics:
- e-ink
- e-paper
- esp32
- esp32-projects
- sqfmi
- watch-faces
- watchface
- watchy
- watchy-faces
- watchy-v3
isShow: true
createdAt: '2026-12-30T01:05:32+00:00'
updatedAt: '2026-12-30T01:05:32+00:00'
---

## A Typographic E-Paper Watch Face

**Papier** is a clean, print-inspired watch face designed specifically for the 200 × 200 monochrome e-paper display of the SQFMI Watchy smartwatch. Rather than crowding the display with dense complications or constant metric readouts, Papier focuses on legible editorial typography. Prominent serif numerals display the 24-hour time above a delicate dividing rule, followed by the day of the week and the current date.

Because electronic paper maintains an image without drawing current, the watch face draws once per minute and lets the microcontroller sleep in between. The result is a sharp, low-power timepiece that feels closer to ink on paper than a backlit digital display.

## Hardware Support and Platform Variations

Papier is designed to run across multiple hardware iterations of the Watchy platform:

- **Watchy v2.0 (ESP32):** Built against the standard Watchy Arduino library and the PCF8563 real-time clock (RTC). In this configuration, the firmware wakes the ESP32 from deep sleep each minute, updates the display buffer, initiates a partial e-paper refresh, and immediately returns to low-power sleep.
- **Watchy V3 (ESP32-S3):** Tailored for the 8 MB ESP32-S3 revision. An offline preview firmware edition combines the ESP-IDF RTOS core with the Arduino component layer, GxEPD2, and Adafruit GFX. This offline build includes an on-device menu system (**Menu → Set Time**) that allows adjusting hours, minutes, and calendar values directly with the watch's physical side buttons without requiring Wi-Fi or smartphone synchronization.

## Technical Implementation

The project’s rendering pipeline isolates its drawing logic from display driver dependencies. Custom headline digit masks and layout routines reside in modular headers (`papier.h` and `headline.h`), making the visual assets portable.

To facilitate desktop development and visual testing without constantly wearing flash memory or waiting for e-paper refresh cycles, the repository includes a standalone QA rendering tool (`qa/apercu.cpp`). When compiled on a host machine with C++14, it generates native-resolution 1-bit bitmap previews directly from the core rendering masks. This decoupled design also simplifies embedding the drawing logic into alternative operating environments, such as ESPHome firmware configurations or CircuitPython experiments.
