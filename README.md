# ESP32-C5 Bluetooth Proxy

[ESPHome](https://esphome.io) firmware that turns an ESP32-C5 board into a [Bluetooth proxy](https://esphome.io/components/bluetooth_proxy/) for Home Assistant.

ESPHome's ready-made Bluetooth proxy firmware covers the ESP32, ESP32-C3, ESP32-C6 and ESP32-S3, but not the ESP32-C5. This repository provides the same proxy for the C5, built and published by GitHub Actions so that devices update themselves from Home Assistant.

It's tested on an ESP32-C5HF4 board (revision 1.0, 4 MB flash, no PSRAM) with Home Assistant 2026.12.

## Install

1. Open the [installer page](https://fratei.github.io/esp32-c5-bluetooth-proxy/) in Chrome or Edge on a desktop computer.
2. Plug the board in by USB and click **Install**.
3. When the installer offers it, set up Wi-Fi.
4. In Home Assistant, go to **Settings → Devices & services** and add the discovered **Bluetooth Proxy xxxxxx**.

To change the Wi-Fi network later, plug the board in by USB, open [web.esphome.io](https://web.esphome.io), click **Connect** and choose **Configure Wi-Fi**.

## How it differs from ESPHome's ready-made proxy

The Bluetooth setup is the same: an active proxy with three connection slots and active scanning. The differences are:

- **Encryption:** the firmware contains no key. Home Assistant sets one on the device when you add it, and the device keeps it across updates.
- **Updates:** Home Assistant shows a **Firmware** update when a new release is published here. The device downloads it over HTTPS from this repository's GitHub Pages. ESPHome's network upload (`ota: platform: esphome`) is left out, because a public build can't carry the key that would protect it. To install anything else, flash the board by USB.
- **Extras:** a Wi-Fi signal sensor, which helps when choosing where to put the proxy.

## Files

- `esp32-c5-bluetooth-proxy.yaml`: the device configuration.
- `esp32-c5-bluetooth-proxy.factory.yaml`: adds the project version, Wi-Fi setup over USB (Improv) and updates. CI builds this file.
- `static/`: the installer page.

## Release a new version

1. Change the configuration, or raise `esphome-version` in `.github/workflows/build.yml`, and merge it into `main`.
2. **Release Drafter** drafts the next release (CalVer `YY.M.N`) and **Build** attaches the firmware to it.
3. When the draft no longer says "DO NOT PUBLISH THIS RELEASE YET", run the **Release** workflow. **Publish Pages** then updates the installer page and the update manifest.

This repository started from [esphome/esphome-project-template](https://github.com/esphome/esphome-project-template) and is licensed under the Apache License 2.0.
