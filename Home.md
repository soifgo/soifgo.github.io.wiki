Welcome to the soifgo.github.io wiki!
# Soifgo Documentation (مستندات سویفگو)

Welcome to the official documentation for **Soifgo** — a lightweight ecosystem for designing and running offline HTML apps and integrating them with embedded hardware.

## 🧭 Table of Contents
1. [Overview](#1-overview)
2. [Key Features](#2-key-features)
3. [Hardware & Architecture](#3-hardware--architecture)
4. [Software & WebView Bridge](#4-software--webview-bridge)
5. [Quick Start Guide](#5-quick-start-guide)

---

## 1. Overview
**Soifgo** is designed to bridge the gap between custom web-based user interfaces and microcontrollers. It allows developers to run interactive, offline HTML applications inside an Android container while communicating seamlessly with embedded hardware.

## 2. Key Features
* **100% Offline Capable:** Run interactive HTML/JS apps without needing an external cloud server.
* **Embedded Hardware Control:** Optimized for ARM Cortex-M microcontrollers (specifically STM32 series).
* **Non-Volatile Data Storage:** Integrated support for external I2C EEPROM (such as the 24c04 chip) to safely store user settings, color parameters, and configuration data across system resets.
* **Smart Lighting & Effects:** Tailored for managing addressable LED strips (ریسه) and custom pixel color parameters using sequential-write / reverse-read memory architectures.

## 3. Hardware & Architecture
* **Microcontroller:** 32-pin `STM32F030K6Tx` (ARM Cortex-M0).
* **I2C EEPROM Connection:** Connected via pins **PB6 (SCL)** and **PB7 (SDA)** for reliable data logging.
* **Development Environment:** Configured and compiled using **STM32CubeIDE** with standard HAL libraries.

## 4. Software & WebView Bridge
Soifgo utilizes a robust WebView architecture with a native JavaScript bridge (`window.soifgo.CallSub`) allowing HTML interfaces to directly exchange data with Bluetooth, MQTT, local APIs, and phone sensors.

## 5. Quick Start Guide
1. Install the Soifgo Android application.
2. Create a project folder and a new page via the app design menu.
3. Add a WebView button, link it to your local HTML file, and start designing your custom dashboards!

For more details, visit the [Official Repository](https://github.com/soifgo/soifgo.github.io).