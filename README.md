# Baphomet

<img src="assets/baphomet-banner.svg" alt="Baphomet emblem" width="100%" />

> ESP32 Marauder mobile controller

Marauder Mobile is a native Kotlin / Jetpack Compose app that turns an Android phone into a full control surface for an ESP32 running Marauder firmware.

Control the board entirely over USB — no PC, no server, no extra hardware.

## Overview

The app mirrors the firmware menu structure with a clean mobile interface:

- WiFi → Sniffers / Scanners / Attacks / General
- Bluetooth → Sniffers / Attacks
- GPS
- Device

Every command opens a dedicated live view for results, lists, and analyzer output.

## Features

- 📡 Full WiFi suite with sniffers, scanners, and attacks
- 🔵 Bluetooth tools for sniffing, AirTag detection, and BLE spam
- 🛰️ GPS data, NMEA stream, trackers, and points of interest
- 📈 Live analyzers for channel and Bluetooth activity
- 🗂️ Structured device lists parsed directly from firmware output
- 🖥️ Raw serial console for unsupported commands
- 🎨 Light and dark themes with persistent preference
- 🔌 Auto-detect and auto-connect on USB attach

## Requirements

- Android 8.0+ (API 26+)
- USB Host / OTG support
- USB-C / USB-OTG cable
- ESP32 running Marauder firmware
- Supported serial bridges: CP210x, CH340/CH9102, FTDI, PL2303, or native USB-CDC

## Quick Start

1. Flash your ESP32 with a Marauder build that includes the JSON serial interface.
2. Connect the board to your phone using a USB-OTG cable.
3. Open the app and allow USB permission when prompted.
4. Browse the menus and launch commands directly from your phone.

## Usage Notes

The app opens the serial port at 115200 8N1, waits for the board to settle, then performs the initial handshake with `jsoninfo` and polls `jsonstatus`.

This gives you:

- live board and firmware status
- capability detection
- scan mode information
- device and network data views
- real-time analyzer output

## Responsible Use

⚠️ Attack and spam features are intended for authorized testing only.

Use them only on devices and networks you own or have explicit permission to test.

## Firmware

- Upstream Marauder: https://github.com/justcallmekoko/ESP32Marauder
- Until the interface is merged upstream, use the compatible fork build from the project maintainer.

## Credits

- Built by: ra1haney
- GitHub: https://github.com/ra1haney
- Repository: https://github.com/0xsys/ESP32-Marauder-Mobile
- ESP32 Marauder firmware by justcallmekoko
