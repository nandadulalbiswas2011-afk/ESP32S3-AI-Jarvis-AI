# ESP32-S3 Jarvis AI Pet Display

An interactive, pocket-sized Jarvis AI companion powered by an **ESP32-S3** microcontroller and a **2.4-inch SPI TFT Touchscreen (ILI9341 + XPT2046)**.

This project features a status and touch interface, local Wi-Fi communication, automatic Bluetooth Low Energy (BLE) failover, and embedded Tailscale connectivity via **TailTiny** (`tailtiny`), allowing the device to join a Tailscale network directly and communicate with a host computer running the Hermes AI agent.

---

## Components

* **Microcontroller:** ESP32-S3 (8MB PSRAM / 16MB Flash recommended)
* **Display & Touch:** 2.4-inch SPI TFT LCD (ILI9341 Driver, 240x320 resolution) with XPT2046 Resistive Touch Controller
* **Power Source:** 5V USB-C or 3.7V LiPo battery circuit

---

## Pin Mapping (ESP32-S3 to ILI9341 & XPT2046)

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

## How to Use It

> **Compile Note:** Compile this project only in an IDE—specifically an **ESP-IDF** (or PlatformIO ESP-IDF) environment. Standard Arduino IDE does not natively support **TailTiny**, which is built as an ESP-IDF component.

1. **Set Up Hermes Agent & Host Bridge:** Run your local model runtime and Hermes Agent on your host machine, and start a listener endpoint (default port `5000`) that accepts prompt requests and returns responses.
2. **Generate a Tailscale Auth Key:** Open your Tailscale Admin Console, go to **Settings > Personal Access Tokens / Auth Keys**, and generate an auth key (`tskey-auth-...`).
3. **Replace Placeholders in the Source Code:** Before compiling in your IDE, update the placeholder constants in the source code:
   - Replace `"YOUR_WIFI_SSID"` and `"YOUR_WIFI_PASSWORD"` with your Wi-Fi network name and password.
   - Replace `"YOUR_TAILSCALE_AUTH_KEY"` with your Tailscale auth key (`tskey-auth-...`).
   - Replace `"100.X.Y.Z"` in `HERMES_SERVER_IP` with your host machine's Tailscale IP address.
4. **Build and Flash:** Open the project in your IDE, configure the display/touch and `tailtiny` component dependencies, build the firmware, and flash it to your ESP32-S3 at `115200` baud.
5. **Operate Modes & Toggles:**
   - **Wi-Fi & TailTiny:** Connects over Wi-Fi and uses `tailtiny` to reach your Hermes host over Tailscale.
   - **BLE Failover / Mode Toggle:** Falls back to BLE (`Jarvis-ESP32S3`) if Wi-Fi fails to connect, or switches modes when tapping the mode button on screen.
   - **Tailscale Toggle:** Toggles Tailscale state on or off using the on-screen Tailscale button.

---

## Source Code

```cpp
#include <stdio.h>
#include <string.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "esp_system.h"
#include "esp_wifi.h"
#include "esp_event.h"
#include "esp_log.h"
#include "nvs_flash.h"

#include <SPI.h>
#include <TFT_eSPI.h>
#include <WiFi.h>
#include <HTTPClient.h>
#include <BLEDevice.h>
#include <BLEUtils.h>
#include <BLEServer.h>

#include "tailtiny.h"

TFT_eSPI tft = TFT_eSPI();

#define TFT_BL 4

enum ConnectionMode { MODE_WIFI, MODE_BLE };
ConnectionMode currentMode = MODE_WIFI;

const char* ssid               = "YOUR_WIFI_SSID";
const char* password           = "YOUR_WIFI_PASSWORD";
const char* TAILSCALE_AUTH_KEY = "YOUR_TAILSCALE_AUTH_KEY";
const char* HERMES_SERVER_IP   = "100.X.Y.Z";
const int   HERMES_SERVER_PORT = 5000;

bool tailscaleEnabled = true;
bool tailscaleConnected = false;

#define SERVICE_UUID        "4fa0c43a-16a1-4ca7-a924-d6573bda7720"
#define CHARACTERISTIC_UUID "beb5483e-36e1-4688-b7f5-ea07361b26a8"
BLEServer* pServer = nullptr;
BLECharacteristic* pCharacteristic = nullptr;
bool bleConnected = false;
String lastResponse = "Ready";

class BLECallbacks: public BLEServerCallbacks {
    void onConnect(BLEServer* pServer) override { bleConnected = true; }
    void onDisconnect(BLEServer* pServer) override { bleConnected = false; }
};

class CharacteristicCallbacks: public BLECharacteristicCallbacks {
    void onWrite(BLECharacteristic *pChar) override {
        String rxValue = pChar->getValue().c_str();
        if (rxValue.length() > 0) {
            lastResponse = rxValue;
        }
    }
};

void drawUI() {
  tft.fillScreen(TFT_BLACK);

  tft.fillRect(0, 0, 240, 40, (currentMode == MODE_WIFI) ? TFT_NAVY : TFT_DARKGREEN);
  tft.setTextColor(TFT_WHITE, (currentMode == MODE_WIFI) ? TFT_NAVY : TFT_DARKGREEN);
  tft.setTextDatum(MC_DATUM);
  tft.drawString("JARVIS AI PET", 120, 20, 4);

  tft.fillCircle(120, 100, 30, (currentMode == MODE_WIFI) ? TFT_BLUE : TFT_GREEN);
  tft.fillCircle(120, 100, 20, TFT_BLACK);
  tft.fillCircle(120, 100, 8, (currentMode == MODE_WIFI) ? TFT_BLUE : TFT_GREEN);

  tft.setTextColor(TFT_WHITE, TFT_BLACK);
  if (currentMode == MODE_WIFI) {
    tft.drawString("Mode: Wi-Fi (TailTiny)", 120, 145, 2);
    tft.setTextColor(TFT_GREEN, TFT_BLACK);
    tft.drawString(WiFi.localIP().toString(), 120, 165, 2);
  } else {
    tft.drawString("Mode: Bluetooth LE", 120, 145, 2);
    tft.setTextColor(bleConnected ? TFT_GREEN : TFT_YELLOW, TFT_BLACK);
    tft.drawString(bleConnected ? "Host Paired" : "BLE Advertising", 120, 165, 2);
  }

  tft.setTextColor(TFT_WHITE, TFT_BLACK);
  tft.drawString("Status: " + lastResponse.substring(0, 20), 120, 190, 2);

  tft.drawRoundRect(15, 215, 210, 40, 6, TFT_CYAN);
  tft.setTextColor(TFT_CYAN, TFT_BLACK);
  tft.drawString("SWITCH TO " + String((currentMode == MODE_WIFI) ? "BLE" : "WI-FI"), 120, 235, 2);

  uint16_t tsColor = (tailscaleEnabled && tailscaleConnected) ? TFT_GREEN : TFT_RED;
  tft.drawRoundRect(15, 265, 210, 40, 6, tsColor);
  tft.setTextColor(tsColor, TFT_BLACK);
  tft.drawString("TAILSCALE: " + String(tailscaleEnabled ? "ON" : "OFF"), 120, 285, 2);
}

void initTailTiny() {
  if (tailscaleEnabled && WiFi.status() == WL_CONNECTED) {
    struct tailtiny_config config = {
      .authkey = TAILSCALE_AUTH_KEY,
      .hostname = "jarvis-esp32s3"
    };
    if (tailtiny_start(&config) == 0) {
      tailscaleConnected = true;
    } else {
      tailscaleConnected = false;
    }
  }
}

void sendHermesMessage(String payload) {
  if (WiFi.status() == WL_CONNECTED) {
    HTTPClient http;
    String url = "http://" + String(HERMES_SERVER_IP) + ":" + String(HERMES_SERVER_PORT) + "/chat";
    http.begin(url);
    http.addHeader("Content-Type", "application/json");

    int httpResponseCode = http.POST("{\"prompt\":\"" + payload + "\"}");
    if (httpResponseCode > 0) {
      lastResponse = http.getString();
    } else {
      lastResponse = "Err: " + String(httpResponseCode);
    }
    http.end();
  }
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
  } else {
    initTailTiny();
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
    pCharacteristic = pService->createCharacteristic(
                        CHARACTERISTIC_UUID,
                        BLECharacteristic::PROPERTY_READ |
                        BLECharacteristic::PROPERTY_WRITE |
                        BLECharacteristic::PROPERTY_NOTIFY
                      );
    pCharacteristic->setCallbacks(new CharacteristicCallbacks());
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
      if (tailscaleEnabled && currentMode == MODE_WIFI) {
        initTailTiny();
      } else {
        tailscaleConnected = false;
      }
      drawUI();
      delay(300);
    }
  }

  delay(50);
}

Thank you