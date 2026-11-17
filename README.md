# Baphomet Mobile

A native Android controller for the ESP32 Marauder firmware.

Use your phone as a full control surface over USB-OTG: no PC, no server, no extra hardware.

## What it does

Baphomet Mobile connects directly to an ESP32 running Marauder firmware and communicates over the JSON serial interface. That allows the app to:

- browse WiFi and Bluetooth menus
- run live scans, sniffers, and attacks
- stream device lists and analyzer output in real time
- use a raw serial console for commands not exposed in the UI

The interface mirrors the Marauder menu structure, making it easier to control the device from a phone without the original screen.

## Requirements

- ESP32 running Marauder firmware with JSON serial support
- Android 8.0+ (API 26+)
- USB host / OTG support
- USB-C or USB-OTG cable

Supported serial bridges include CP210x, CH340/CH9102, FTDI, PL2303, and native ESP32 USB-CDC.

## Quick start

1. Flash an ESP32 Marauder build with JSON serial support.
2. Connect the board to your phone via USB-OTG.
3. Open the app and allow USB access if prompted.
4. The app connects at 115200 8N1 and begins polling device status.
5. Browse the menus and run commands from the phone.

> Attack and spam features should only be used on networks and devices you own or have explicit permission to test.

## Features

- WiFi sniffers, scanners, and attacks
- Bluetooth sniffers and BLE tools
- GPS data and tracking
- Live analyzers and channel summaries
- Structured device lists from firmware output
- Raw serial console
- Light and dark themes
- Auto-detect and auto-connect on USB attach

## Protocol

The app uses the Marauder JSON serial protocol:

- App -> device: standard firmware commands plus JSON helper commands such as `jsoninfo`, `jsonstatus`, `jsonmode`, `jsonlist`, and `analyzer`
- Device -> app: machine-readable lines tagged with `@J` and JSON payloads

This is the preferred interface for structured data over the serial connection.

## Building

Requirements:

- JDK 21
- Android SDK
- Gradle wrapper included in the project

Set `sdk.dir` in `local.properties`:

```properties
sdk.dir=/path/to/Android/sdk
```

Debug build and tests:

```bash
./gradlew :app:assembleDebug :app:testDebugUnitTest
```

Release build:

```bash
./gradlew :app:assembleRelease
```

## Release signing

Optional signing is supported with a root-level `keystore.properties` file:

```properties
storeFile=marauder-release.jks
storePassword=your-store-password
keyAlias=marauder
keyPassword=your-key-password
```

Keep the keystore and passwords private and do not commit them to the repo.

## Project layout

```text
app/src/main/java/com/marauder/mobile/
├── data/
├── protocol/
├── usb/
├── vm/
├── ui/
└── MainActivity.kt
```

## Firmware

This app relies on Marauder firmware that includes JSON serial support. The compatible firmware is available from the project fork linked below.

- Firmware fork: https://github.com/0xsys/ESP32Marauder
- Upstream project: https://github.com/justcallmekoko/ESP32Marauder

## Credits

- Mohammed Ali — GitHub: https://github.com/0xsys
- Repository: https://github.com/0xsys/ESP32-Marauder-Mobile
- ESP32 Marauder firmware by justcallmekoko

## License

Released under the MIT License.
