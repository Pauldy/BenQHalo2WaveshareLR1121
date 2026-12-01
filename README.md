# BenQ ScreenBar Halo 2 bridge for Home Assistant

![The finished case screwed to the underside of a wooden desk, with the USB cable plugged in](images/case-mounted.jpg)

*Mounted under my desk, here with the SMA base. The red glow is the board's power LED showing through the lid.*

Control a BenQ ScreenBar Halo 2 monitor light from Home Assistant. A small Waveshare ESP32-S3-LR1121-HF board
running ESPHome talks to the lamp over its own 2.4 GHz radio link, so nothing inside the lamp is modified and the
original controller keeps working. Home Assistant also picks up changes made with the controller.

I have mine mounted underneath my desk and it is working perfectly.

**What's in this repo**

- **3D-printable case:** a snap-fit two-part case for the board, its USB-C adapter and the ribbon cable. It has screw
  ears for under-desk mounting, RESET and BOOT keys in the lid, and a choice of closed or SMA base.
- **ESPHome config:** one file to paste into ESPHome Device Builder that finds your lamp and adds its controls to Home Assistant.
- **This guide:** parts, printing, wiring, firmware, pairing and mounting.

**What you control:** power, brightness and color temperature, front and back lights separately, auto brightness and
the presence sensor timeout. See [the full list](#what-home-assistant-gets).

No soldering is needed.

1. [Get the parts](#1-get-the-parts)
2. [Print the case](#2-print-the-case)
3. [Connect the hardware](#3-connect-the-hardware)
4. [Set up the firmware](#4-set-up-the-firmware)
5. [Add it to Home Assistant](#5-add-it-to-home-assistant)
6. [Pair it with your lamp](#6-pair-it-with-your-lamp)
7. [Close the case and mount it](#7-close-the-case-and-mount-it)

## 1. Get the parts

| Part | Notes |
|---|---|
| [Waveshare ESP32-S3-LR1121-HF with USB-C adapter board and FFC cable](https://link.amazon/B01ehQjBc) (affiliate link) | Get the **HF** version, with the USB adapter and cable |
| [BenQ ScreenBar Halo 2](https://link.amazon/B08RZklK8) (affiliate link) | With its original controller, which you need for pairing |
| USB-C data cable and USB power | A charge-only cable won't flash the board |

You also need Home Assistant with the ESPHome Device Builder app.

*As an Amazon Associate I earn from qualifying purchases. The two links above marked "affiliate link" are
affiliate links: I may earn a commission if you buy through them, at no extra cost to you.*

## 2. Print the case

Print **one base and one lid**.

![Printed cases: the SMA version closed with its lid on, and the closed-end base empty](images/cases.jpg)

*Top: SMA base with the lid on. Bottom: closed-end base.*

| File | Use |
|---|---|
| [`case/base-closed.stl`](case/base-closed.stl) | Base with a closed end, for antennas inside the case. Use this one for the Halo 2 |
| [`case/base-sma.stl`](case/base-sma.stl) | Base with a 6.6 mm hole for an SMA bulkhead connector |
| [`case/lid.stl`](case/lid.stl) | Lid, fits either base |

- PETG, 0.2 mm layers, 3-4 walls, no supports. Parts are already oriented (the lid's outer face is on the bed).
- Outside size is 95.5 x 31 x 18.7 mm, or 62 mm wide across the screw ears.
- Four screw ears, each 4 mm thick, with a 4.5 mm hole and a 9 mm countersink. Hole spacing is 36 mm along the case
  and 48 mm across.
- The lid has RESET and BOOT keys and two thumb ledges for opening it.

Board outlines come from Waveshare's dimension drawing; a few component heights are estimates.

## 3. Connect the hardware

Do this with the power disconnected. The RF board must **not** have header pins soldered.

1. Connect the USB adapter to the RF board with the FFC ribbon cable.
2. Connect a 2.4 GHz antenna to the **Wi-Fi** connector, beside the ribbon connector. It's needed to reach Home Assistant.
3. Connect the other 2.4 GHz antenna to the connector labelled **2.4G**. It's needed to talk to the lamp.
4. The connector labelled **LoRa** isn't used by this firmware and can stay empty. Reattach its antenna before
   installing any firmware that uses that band.

Keep both 2.4 GHz antennas connected whenever the board is powered.

![Open case and lid, with the RF board, ribbon cable, USB adapter and antennas inside](images/case-open.jpg)

*How everything fits, with the ribbon not yet folded down. One strip antenna is on Wi-Fi (beside pins 0 and 1, at the
ribbon end) and the other is on 2.4G (beside pin 12). This is the SMA base, so the SMA lead is on LoRa (beside pin R),
which this firmware doesn't use.*

## 4. Set up the firmware

This uses the **ESPHome Device Builder** app in Home Assistant, version **2026.11.0 or newer**. You copy and paste one
file, and there's nothing to download.

1. In Home Assistant, install **ESPHome Device Builder** if you don't have it, and open it. Check that its Secrets
   contain `wifi_ssid` and `wifi_password`.
2. Choose **Create new project** and select **Generic ESP32-S3 Board**. Name the device `screenbar-halo2`, and skip
   the install for now.
3. Open the new device's configuration and copy the API encryption key, the `key:` value under `api:`.
4. Replace everything in the editor with the contents of
   [`esphome/screenbar-halo2.yaml`](esphome/screenbar-halo2.yaml). GitHub's **Copy raw file** button copies it.
5. Near the top, paste your key into `api_key` and choose a `recovery_password` of at least 8 characters. If Builder
   didn't make a key, you can generate one on the [ESPHome API page](https://esphome.io/components/api.html).
6. Save, plug in the board and choose **Install**. The first install must be over USB; later ones can use Wi-Fi.

> **Asked to "Select matching board"?** This happens if you started from **Empty Configuration**, which Builder sets up
> for a plain ESP32. Pick **Generic ESP32-S3 Board** and continue. The pasted file sets the rest of the board options.

For the USB install, either plug the board into the Home Assistant machine, or plug it into your computer and use
Chrome or Edge (this needs Home Assistant over HTTPS). You can also let Builder download the firmware and install it at
[web.esphome.io](https://web.esphome.io). If the board isn't detected, hold BOOT, tap RESET, release BOOT and try again.

Lamp discovery is already on. If you know your lamp's address and channel, you can uncomment and fill in those two
lines in the `halo2:` section instead.

ESPHome downloads the `halo2` component from
[NickCao/benq-screenbar-halo2-esphome](https://github.com/NickCao/benq-screenbar-halo2-esphome) when it builds, pinned
to commit
[`284182a`](https://github.com/NickCao/benq-screenbar-halo2-esphome/commit/284182ace9491ad00c842727d48f1f659e628cb2).

## 5. Add it to Home Assistant

Accept the discovered ESPHome device, or go to **Settings > Devices & services > Add integration > ESPHome** and
enter `screenbar-halo2.local` (or the IP address), port `6053` and the API key from step 4.

If the board can't join your Wi-Fi, it starts a hotspot called **Halo2 recovery**, using your
`recovery_password`.

## 6. Pair it with your lamp

1. Keep the original Halo 2 controller near the board and adjust the brightness repeatedly.
2. Wait until **Radio status** reports that the address was discovered and **Radio address** fills in.
   It scans three channels and needs three good captures, so allow some time.
3. Try the **ScreenBar** light in Home Assistant.

The address is saved across restarts. Use **Discover lamp address** to pair with a different lamp. Home
Assistant commands are blocked while it's scanning.

## 7. Close the case and mount it

1. Seat the USB board on its pins and the RF board in its corner cradles, with the ribbon connectors facing each other.
2. Fold the ribbon in a loose S over the RF board, toward the BOOT side. The lid's posts come down on the RESET side.
3. Leave the strip antennas free-floating inside the case. I left the adhesive backing on and didn't stick them to
   anything. Keep them clear of the lid posts and avoid sharp bends in the leads.
4. Start the lid at the USB end, then press down the other end until it clicks. If it resists, check for a
   trapped ribbon or antenna lead.
5. Hold the base flat under the desk and drive in four #6 or #8 flat-head screws. The holes are 4.5 mm and the ears
   are 4 mm thick, so check the screw length against your desk. Drill pilot holes and tighten by hand.

To open it, lift both thumb ledges at the end opposite the USB connector.

## What Home Assistant gets

| Entity | What it does |
|---|---|
| ScreenBar | On/off, brightness and color temperature |
| Lighting mode | Front, back or both |
| Front brightness, Back brightness | Level of each section |
| Auto brightness | Starts the lamp's automatic adjustment |
| Ultrasonic sensor | Presence detection and its timeout |
| Radio status, Radio address | Diagnostics |
| Discover lamp address | Starts a new pairing scan |
| Resend current state, Restart | Troubleshooting |

## Credits

- **[Vyacheslav (Termina1)](https://github.com/Termina1/benq-screenbar-halo2-esphome)**: original ESPHome
  integration for the ScreenBar Halo 2 (MIT).
- **[NickCao](https://github.com/NickCao/benq-screenbar-halo2-esphome)**: fork with the Waveshare LR1121 support
  and the `halo2` component used here (MIT). The ESPHome config, pairing steps and antenna notes are based on it.
- **[kuzmin-no](https://github.com/kuzmin-no/BenQ_ScreenBar_HALO_2_HA_integration)**: earlier Halo 2 work that
  NickCao's project credits for its radio research.
- **[Waveshare](https://www.waveshare.com/esp32-s3-lr1121.htm)**: dimension drawing used to design the case.

## License

[MIT](LICENSE). The ESPHome config is based on MIT-licensed work by others; see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

This is an unofficial project, not affiliated with or endorsed by BenQ, Waveshare or Amazon.
