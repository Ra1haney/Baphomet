# Baphomet Mobile

A native Android controller for [ESP32 Marauder](https://github.com/justcallmekoko/ESP32Marauder) firmware.

Use your phone as a control interface over USB-OTG, without requiring a PC, server, or additional hardware.

## What It Does

Baphomet Mobile connects directly to an ESP32 running compatible Marauder firmware and communicates through its JSON serial interface.

The application allows users to:

- Browse WiFi and Bluetooth menus
- Perform wireless network discovery and security analysis
- Monitor Bluetooth and BLE devices
- Stream device lists and analyzer output in real time
- Access an advanced serial console for firmware interaction

The interface follows the Marauder menu structure, making it easier to manage compatible ESP32 devices from an Android phone.

## Requirements

- ESP32 running compatible Marauder firmware with JSON serial support
- Android 8.0+ (API 26+)
- USB host / OTG support
- USB-C or USB-OTG cable

**Supported serial bridges:** `CP210x`, `CH340/CH9102`, `FTDI`, `PL2303`, and native ESP32 `USB-CDC`.

## Quick Start

1. Install compatible ESP32 Marauder firmware with JSON serial support.
2. Connect the board to your phone using USB-OTG.
3. Open the app and grant USB access when prompted.
4. The app connects at `115200 8N1` and begins polling device status.
5. Browse the available menus and device information.

> **Disclaimer:** Use this application only with devices and networks you own or have explicit authorization to test.

## Features

- WiFi network discovery and monitoring
- Wireless security assessment tools
- Bluetooth and BLE device analysis
- GPS data support
- Live analyzers and channel summaries
- Structured device lists from firmware output
- Advanced serial console
- Light and dark themes
- Automatic USB device detection and connection

## Protocol

The app uses the Marauder JSON serial protocol:

- **App to device:** Standard firmware commands and JSON helper commands such as `jsoninfo`, `jsonstatus`, `jsonmode`, `jsonlist`, and `analyzer`.
- **Device to app:** Machine-readable lines tagged with `@J` and JSON payloads.

This interface is used for structured communication between the application and compatible firmware.

## Firmware

This application relies on compatible Marauder firmware with JSON serial support.

- **Upstream project:** https://github.com/justcallmekoko/ESP32Marauder

## Credits

- **ra1haney** — GitHub: https://github.com/ra1haney
- **Original project:** https://github.com/0xsys/ESP32-Marauder-Mobile
- **ESP32 Marauder firmware** by justcallmekoko

## License

Released under the MIT License.
