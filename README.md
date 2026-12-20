# Labelwerk for Home Assistant

A label editor for Brother QL label printers as a Home Assistant app: design labels with text, pictures, barcodes and
QR codes, print them, and label your Home Assistant devices.

[![Add the repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FZ30-Z30%2Flabelwerk-ha-app)

## Install

1. In Home Assistant open **Settings → Apps → App store → ⋮ → Repositories** and add
   `https://github.com/Z30-Z30/labelwerk-ha-app` (or use the button above).
2. Install **Labelwerk**, start it and turn on **Show in sidebar**.

Needs Home Assistant OS or Supervised (amd64 or aarch64).

## What it does

- Opens inside Home Assistant; Home Assistant checks the sign-in.
- Device labels: pick a device or an entity and get a label with its name, IP and MAC address and a QR code. Reads from
  Home Assistant only, never changes anything, needs no token.
- Prints on a Brother QL plugged into the Home Assistant device, or passes print jobs on to another installation that
  has the printer (option **Print server**).
- Scanner for existing codes, 35 templates, saved labels in tabs.
- German, English, French, Italian, Spanish, Portuguese, Dutch and Japanese.

Details: [labelwerk/DOCS.md](labelwerk/DOCS.md). Source, issues and the Docker/Unraid variants:
https://github.com/Z30-Z30/labelwerk

Not affiliated with Brother Industries.

## Licence

[MIT](LICENSE)
