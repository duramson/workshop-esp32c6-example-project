# ESP32-C6 PlatformIO Arduino Template 🚀

A ready-to-use PlatformIO boilerplate for the **Seeed Studio XIAO ESP32-C6** using the Arduino framework.

## Why this template?

Currently, the PlatformIO project wizard does not fully support the Arduino framework for the ESP32-C6 out of the box (it defaults to ESP-IDF). This template uses the [pioarduino](https://github.com/pioarduino/platform-espressif32) fork in the `platformio.ini` to force the download of the latest Arduino Core 3.x.

This gives you a clean, working Arduino environment without dealing with missing board definitions or compiler errors.

## Quick Start

1. Clone this repository:
   ```bash
   git clone <your-repo-url>
   Open the cloned folder in VS Code (requires the PlatformIO extension).
   ```

Click the Build (✓) button in the bottom status bar.

Note: The first build will take a bit longer as PlatformIO downloads the correct C++ toolchain and Arduino framework in the background.

Start coding in src/main.cpp!

Configuration Details
Board: Seeed Studio XIAO ESP32-C6

Framework: Arduino

Serial Monitor: 115200 baud
