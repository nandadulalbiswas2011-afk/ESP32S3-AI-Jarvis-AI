# ESP32S3-Jarvis-AI
This is a AI made with ESP32S3.It works with Hermes AI.This needs a 2.4 inch touch screen and a ESP32 S3.Other things are below.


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
    pServer = BLEDevice::createServer();
    pServer->setCallbacks(new BLECallbacks());
    BLEService *pService = pServer->createService(SERVICE_UUID);
    BLECharacteristic *pChar = pService->createCharacteristic(
                                 CHARACTERISTIC_UUID,
                                 BLECharacteristic::PROPERTY_READ | BLECharacteristic::PROPERTY_WRITE
                               );
    pService->start();
    BLEDevice::getAdvertising()->start();
  }
}

void setup() {
  Serial.begin(115200);

  pinMode(TFT_BL, OUTPUT);
  digitalWrite(TFT_BL, HIGH);

  tft.init();
  tft.setRotation(0);

  uint16_t calData[5] = { 275, 3620, 264, 3532, 1 };
  tft.setTouch(calData);

  initWiFi();
  drawUI();
}

void loop() {
  uint16_t t_x = 0, t_y = 0;
  bool pressed = tft.getTouch(&t_x, &t_y);

  if (pressed) {
    if (t_y >= 215 && t_y <= 255 && t_x >= 15 && t_x <= 225) {
      if (currentMode == MODE_WIFI) {
        currentMode = MODE_BLE;
        initBLE();
      } else {
        currentMode = MODE_WIFI;
        initWiFi();
      }
      drawUI();
      delay(300);
    }

    if (t_y >= 265 && t_y <= 305 && t_x >= 15 && t_x <= 225) {
      tailscaleEnabled = !tailscaleEnabled;
      if (currentMode == MODE_WIFI && tailscaleEnabled) {
        tailscale.begin(TAILSCALE_AUTH_KEY);
      }
      drawUI();
      delay(300);
    }
  }

  delay(50);
}


HOW TO USE THIS:

1. **Run the Local Model & Hermes on Your Computer:** Start your local model runtime (such as `llama.cpp` server or Ollama), install **Hermes Agent** in your Linux, macOS, or WSL2 terminal (`curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash` and `source ~/.bashrc`), configure it with `hermes model` and `hermes setup`, and test `hermes` locally before connecting hardware.
2. **Start the Computer Bridge & Note Your IP:** Run a lightweight listener/bridge script on your computer (for example, on port `5000`) that receives prompts from the ESP32-S3, sends them to Hermes, and returns replies; allow the port in your firewall and check your computer's local IP (`ipconfig` on Windows or `hostname -I` / `ip a` on Linux/WSL2).
3. **Configure & Flash the ESP32-S3 Firmware:** Install `TFT_eSPI` (configured for `ILI9341` and `TOUCH_CS` on `GPIO 16`), the ESP32 `Tailscale` library, and built-in `WiFi.h`, `BLEDevice.h`, `BLEServer.h`, `BLEUtils.h`, and `SPI.h`; set your Wi-Fi `ssid`, `password`, computer bridge URL, and `TAILSCALE_AUTH_KEY`, connect the 2.4-inch touchscreen (`MOSI: GPIO 11`, `MISO: GPIO 13`, `SCK: GPIO 12`, `TFT_CS: GPIO 10`, `TFT_DC: GPIO 9`, `TFT_RST: GPIO 3`, `TFT_BL: GPIO 4`, `T_CS: GPIO 16`, `3.3V` / `GND`), and flash the firmware while monitoring Serial at `115200` baud.
4. **Use Local Wi-Fi Mode:** Power on the ESP32-S3 on the same Wi-Fi network as your computer so it shows its local IP and `Mode: Local Wi-Fi` on the 2.4-inch screen and exchanges messages with your computer bridge.
5. **Use Bluetooth LE (BLE) Backup Mode:** If Wi-Fi is down—or when you tap `SWITCH TO BLE` on the touchscreen—the ESP32-S3 disables Wi-Fi and advertises as `Jarvis-ESP32S3` (Service `4fa0c43a-16a1-4ca7-a924-d6573bda7720`, Characteristic `beb5483e-36e1-4688-b7f5-ea07361b26a8`), allowing a BLE script on your computer (such as one using `bleak`) to send and receive messages with Hermes; tap `SWITCH TO WI-FI` to switch back.
6. **Use Tailscale Remote Mode:** Sign in to Tailscale on your computer to get its `100.x.x.x` Tailscale IP or MagicDNS hostname, point your ESP32-S3 target address to it, and when connected to Wi-Fi, tap `TAILSCALE: OFF` to toggle `TAILSCALE: ON` so you can reach your home Hermes bridge from outside networks.
