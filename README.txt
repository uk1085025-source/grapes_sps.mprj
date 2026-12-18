GRAPES SPS — Dual-Box 144H Telemetry (DHT22 Only)
=================================================

Changes from the original dashboard:
- Removed HX711 / load cell, MASS, MASS LOSS, and TARE 0g button completely.
- Kept the exact original GRAPES SPS dark telemetry UI, layout, colors,
  fonts, timer bar, period filters, PNG chart gallery, and CSV export.
- Updated .channels-grid from 6 rows to 4 rows for:
  1) SMART BOX — HUMIDITY  (%RH)
  2) SMART BOX — TEMPERATURE (°C)
  3) CONTROL BOX — HUMIDITY (%RH)
  4) CONTROL BOX — TEMPERATURE (°C)
- Matched the ESP32 firmware directly to app.js:
  - mDNS hostname: http://grapes-sps.local
  - GET /api/telemetry
  - GET /api/cmd?c=START | PAUSE | RESET
- Real sensor readings only (disconnected sensors report null and show NO SIGNAL).

Package Contents:
1) esp32_grapes_sps/esp32_grapes_sps.ino
   - ESP32 Arduino firmware with short plain-English comments on every line.
2) website/index.html
3) website/style.css
4) website/app.js
5) README.txt

Pinout:
- SMART DHT22 : GPIO 4
- CTRL DHT22  : GPIO 18
- Relay       : GPIO 26 (mapped to cool_on; edit mist_on/fan_on if extra relays are wired)
- Status LED  : GPIO 2

Setup Instructions:
1) In Arduino IDE, install "DHT sensor library" (Adafruit) and "Adafruit Unified Sensor".
2) Open esp32_grapes_sps/esp32_grapes_sps.ino and upload it to your ESP32.
3) Open Serial Monitor at 115200 baud and note the printed IP address.
4) Connect your PC/phone to Wi-Fi network "Night" (2.4 GHz only).
5) Open website/index.html in a browser:
   - Default host: http://grapes-sps.local
   - If .local does not resolve on your device, open: index.html?ip=<ESP32-IP>
     (example: index.html?ip=192.168.1.50)

Notes:
- If your relay module is Active-LOW, swap HIGH and LOW on the digitalWrite(RELAY_PIN, ...) lines.
- Remove your Wi-Fi password before pushing to GitHub or sharing the code publicly.
