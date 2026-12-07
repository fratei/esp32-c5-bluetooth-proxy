# About

This firmware turns an ESP32-C5 board into a [Bluetooth proxy](https://esphome.io/components/bluetooth_proxy/) for Home Assistant, extending its Bluetooth range. It's built with [ESPHome](https://esphome.io) from [fratei/esp32-c5-bluetooth-proxy](https://github.com/fratei/esp32-c5-bluetooth-proxy).

# Installation

Plug the board into this computer by USB and click Install. This needs Chrome or Edge on a desktop computer.

<esp-web-install-button manifest="firmware/esp32-c5-bluetooth-proxy.manifest.json"></esp-web-install-button>

When the installer offers it, set up Wi‑Fi. Home Assistant then discovers the proxy: add it under **Settings → Devices & services**. Home Assistant sets the encryption key itself, and offers firmware updates when a new release is published.

<script type="module" src="https://unpkg.com/esp-web-tools@10/dist/web/install-button.js?module"></script>
