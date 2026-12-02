
# ESP32-S3 Jarvis AI Pet Display

An interactive, pocket-sized Jarvis AI companion powered by an **ESP32-S3** microcontroller and a **2.4-inch SPI TFT Touchscreen (ILI9341 + XPT2046)**.

This project features a custom visual UI, local network Wi-Fi control, automatic Bluetooth Low Energy (BLE) failover, and optional **Tailscale VPN** integration to communicate with your local Hermes AI agent server from anywhere.

---



## Hardware Requirements

* **Microcontroller:** ESP32-S3 (with 8MB PSRAM / 16MB Flash recommended)
* **Display & Touch:** 2.4-inch SPI TFT LCD (ILI9341 Driver, 240x320 resolution) with XPT2046 Resistive Touch Controller
* **Power Source:** 5V USB-C or 3.7V LiPo battery circuit

---



## Pin Mapping (ESP32-S3 to ILI9341 & XPT2046)

Both the display driver and touch controller share the primary hardware SPI bus on the ESP32-S3.

| Component | Pin Function | ESP32-S3 GPIO |
| :--- | :--- | :--- |
| **Display & Touch** | SPI MOSI (SDI / T_DIN) | `GPIO 11` |
| **Display & Touch** | SPI MISO (SDO / T_DO) | `GPIO 13` |
| **Display & Touch** | SPI SCK (CLK / T_CLK) | `GPIO 12` |
| **ILI9341 Display** | Chip Select (`TFT_CS`) | `GPIO 10` |
| **ILI9341 Display** | Data/Command (`TFT_DC`) | `GPIO 9` |
| **ILI9341 Display** | Reset (`TFT_RST`) | `GPIO 3` |
| **ILI9341 Display** | Backlight (`TFT_BL`) | `GPIO 4` |
| **XPT2046 Touch** | Touch CS (`T_CS`) | `GPIO 16` |
| **Power** | VCC / GND | `3.3V / GND` |

---



## Features

* **Dual Connection Modes:** Primary connection to local Wi-Fi with automatic fallback to **Bluetooth LE (BLE)** when out of router range.
* **Tailscale VPN Integration:** Encrypted WireGuard overlay tunnel allowing external Wi-Fi access back to your home AI server.
* **Touch-Enabled UI:** Dynamic mode switching (Wi-Fi and BLE) and Tailscale toggle directly from the 2.4-inch touchscreen interface.
* **Visual Mascot UI:** Animated status indicator and live system feedback on an ILI9341 color display.

---



## Libraries

Make sure you have the following libraries installed in your Arduino IDE or PlatformIO:

1. **[TFT_eSPI](https://github.com/Bodmer/TFT_eSPI)** by Bodmer
2. **[Tailscale-ESP32](https://github.com/tailscale/tailscale)** Library
3. Built-in ESP32 libraries (`WiFi.h`, `BLEDevice.h`, `SPI.h`)

---



## Source Code

```cpp
#include <SPI.h>
#include <TFT_eSPI.h>
#include <WiFi.h>
#include <BLEDevice.h>
#include <BLEUtils.h>
#include <BLEServer.h>
#include <Tailscale.h>

TFT_eSPI tft = TFT_eSPI();

#define TFT_BL 4

enum ConnectionMode { MODE_WIFI, MODE_BLE };
ConnectionMode currentMode = MODE_WIFI;

const char* ssid               = "YOUR_WIFI_SSID";
const char* password           = "YOUR_WIFI_PASSWORD";
const char* TAILSCALE_AUTH_KEY = "tskey-auth-xxxxxx-xxxxxxxxCNTRL";

bool tailscaleEnabled = false;
Tailscale tailscale;

#define SERVICE_UUID        "4fa0c43a-16a1-4ca7-a924-d6573bda7720"
#define CHARACTERISTIC_UUID "beb5483e-36e1-4688-b7f5-ea07361b26a8"
BLEServer* pServer = nullptr;
bool bleConnected = false;

class BLECallbacks: public BLEServerCallbacks {
    void onConnect(BLEServer* pServer) override { bleConnected = true; }
    void onDisconnect(BLEServer* pServer) override { bleConnected = false; }
};

void drawUI() {
  tft.fillScreen(TFT_BLACK);

  tft.fillRect(0, 0, 240, 40, (currentMode == MODE_WIFI) ? TFT_NAVY : TFT_DARKGREEN);
  tft.setTextColor(TFT_WHITE, (currentMode == MODE_WIFI) ? TFT_NAVY : TFT_DARKGREEN);
  tft.setTextDatum(MC_DATUM);
  tft.drawString("JARVIS AI PET", 120, 20, 4);

  tft.fillCircle(120, 115, 35, (currentMode == MODE_WIFI) ? TFT_BLUE : TFT_GREEN);
  tft.fillCircle(120, 115, 25, TFT_BLACK);
  tft.fillCircle(120, 115, 10, (currentMode == MODE_WIFI) ? TFT_BLUE : TFT_GREEN);

  tft.setTextColor(TFT_WHITE, TFT_BLACK);
  if (currentMode == MODE_WIFI) {
    tft.drawString("Mode: Local Wi-Fi", 120, 170, 2);
    tft.setTextColor(TFT_GREEN, TFT_BLACK);
    tft.drawString(WiFi.localIP().toString(), 120, 190, 2);
  } else {
    tft.drawString("Mode: Bluetooth LE", 120, 170, 2);
    tft.setTextColor(bleConnected ? TFT_GREEN : TFT_YELLOW, TFT_BLACK);
    tft.drawString(bleConnected ? "Host Paired" : "BLE Advertising", 120, 190, 2);
  }

  tft.drawRoundRect(15, 215, 210, 40, 6, TFT_CYAN);
  tft.setTextColor(TFT_CYAN, TFT_BLACK);
  tft.drawString("SWITCH TO " + String((currentMode == MODE_WIFI) ? "BLE" : "WI-FI"), 120, 235, 2);

  uint16_t tsColor = tailscaleEnabled ? TFT_GREEN : TFT_RED;
  tft.drawRoundRect(15, 265, 210, 40, 6, tsColor);
  tft.setTextColor(tsColor, TFT_BLACK);
  tft.drawString("TAILSCALE: " + String(tailscaleEnabled ? "ON" : "OFF"), 120, 285, 2);
}

void initWiFi() {
  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);

  int attempts = 0;
  while (WiFi.status() != WL_CONNECTED && attempts < 10) {
    delay(500);
    attempts++;
  }

  if (WiFi.status() != WL_CONNECTED) {
    currentMode = MODE_BLE;
    initBLE();
  } else if (tailscaleEnabled) {
    tailscale.begin(TAILSCALE_AUTH_KEY);
  }
}

void initBLE() {
  WiFi.disconnect(true);
  WiFi.mode(WIFI_OFF);

  if (!pServer) {
    BLEDevice::init("Jarvis-ESP32S3");
    pServer 
