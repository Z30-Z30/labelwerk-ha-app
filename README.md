# Labelwerk for Home Assistant

A label editor for Brother QL label printers as a Home Assistant app: design labels with text, pictures, barcodes and
QR codes, print them, and label your Home Assistant devices.

[![Add the repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FZ30-Z30%2Flabelwerk-ha-app)

![The editor with a Wi-Fi label](https://raw.githubusercontent.com/Z30-Z30/labelwerk/main/docs/screenshots/editor.png)

| Device labels from Home Assistant | Templates |
|---|---|
| ![Pick a device, tick the details, get a label with a QR code](https://raw.githubusercontent.com/Z30-Z30/labelwerk/main/docs/screenshots/device-labels.png) | ![Template gallery](https://raw.githubusercontent.com/Z30-Z30/labelwerk/main/docs/screenshots/templates.png) |

On a phone, also inside the Home Assistant app:

| Editor | Properties | Tools |
|---|---|---|
| ![Editor on a phone](https://raw.githubusercontent.com/Z30-Z30/labelwerk/main/docs/screenshots/phone-editor.png) | ![Properties panel on a phone](https://raw.githubusercontent.com/Z30-Z30/labelwerk/main/docs/screenshots/phone-properties.png) | ![Tools panel on a phone](https://raw.githubusercontent.com/Z30-Z30/labelwerk/main/docs/screenshots/phone-tools.png) |

The screenshots show sample data.

## What it does

- Opens inside Home Assistant from the sidebar; Home Assistant checks the sign-in.
- **Device labels:** pick a device or an entity and get a label with its name, IP and MAC address and a QR code. Reads
  from Home Assistant only, never changes anything, needs no token.
- **Prints** on a Brother QL plugged into the Home Assistant device, on a network printer (LAN / Wi-Fi), or passes
  print jobs on to another installation that has the printer (option **Print server**).
- **18 printer models** from the QL-500 to the QL-1115NWB:
  [list of printers and rolls](https://github.com/Z30-Z30/labelwerk/blob/main/docs/printers.md).
- 35 templates, saved labels in tabs, more than 80 code types, a scanner for existing codes.
- Sets the printer's auto power-off time, so it stays reachable.
- German, English, French, Italian, Spanish, Portuguese, Dutch and Japanese.

## Install

Needs Home Assistant OS or Supervised (amd64 or aarch64).

1. In Home Assistant open **Settings → Apps → App store → ⋮ → Repositories** and add
   `https://github.com/Z30-Z30/labelwerk-ha-app` (or use the button above).
2. Find **Labelwerk** in the store and choose **Install**. If it is not listed yet: **⋮ → Check for updates**.
3. On the app's page turn on **Show in sidebar**, then **Start**.
4. Open **Labelwerk** in the sidebar.

## The printer

**Plugged into the Home Assistant device:** nothing to set up. Switch it on, choose the roll that is in the printer
under **Label** in the editor, and print.

**In the network** (a model with LAN or Wi-Fi): no cable is needed. In the editor open **Settings → Printer**, enter
the printer's address under **Network printer (LAN / Wi-Fi)** and choose its model. To offer printers to everybody,
list them under **Configuration → Network printers**.

**Plugged into another machine** (a NAS, an Unraid server, a Raspberry Pi):

1. Run Labelwerk there as a container
   ([Docker and Unraid steps](https://github.com/Z30-Z30/labelwerk/blob/main/docs/installation.md)) and check that it
   prints from its own page.
2. In Home Assistant open the app's **Configuration** tab and enter that address under **Print server**, for example
   `http://192.168.1.20:8080`.
3. Save and restart the app.

![Printer settings: the server's printers, a network printer by its address, the model](https://raw.githubusercontent.com/Z30-Z30/labelwerk/main/docs/screenshots/printer-settings.png)

A QL printer switches itself off after an hour without a job. **Settings → Printer → Auto power-off** in the editor
changes that time or switches it off; the value is stored in the printer (over USB only).

## More

- Everything in detail, options and troubleshooting: [labelwerk/DOCS.md](labelwerk/DOCS.md) (in Home Assistant: the
  app's **Documentation** tab).
- Changes: [labelwerk/CHANGELOG.md](labelwerk/CHANGELOG.md).
- Source, issues and the Docker and Unraid variants: https://github.com/Z30-Z30/labelwerk

Developed and tested with a QL-700. The other 17 QL models get the print job their documentation asks for, but nobody
has printed on them with Labelwerk yet; reports are welcome.
Not affiliated with Brother Industries.

## Licence

[MIT](LICENSE)
