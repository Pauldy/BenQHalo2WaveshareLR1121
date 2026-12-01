# Snap-fit case for the Waveshare ESP32-S3-LR1121-HF

A 3D-printable, two-part case for the Waveshare ESP32-S3-LR1121-HF board, its USB Type-C adapter board
(Tiny-Adapter-A) and the 15 cm FFC ribbon cable. It has screw ears for mounting under a desk.

- Size: 95.5 x 31 x 18.7 mm (62 mm wide across the ears, 34.6 mm across the lid's thumb ledges)
- Snap-fit lid with thumb catches, no fasteners
- USB-C exposed, with a recess for the plug body
- Flexing RESET and BOOT keys in the lid
- Two bases: closed end for internal antennas, or with an SMA connector hole

## Files

| File | Use |
|---|---|
| `case/base-closed.stl` | Base with a closed end, for internal antennas |
| `case/base-sma.stl` | Base with a 6.6 mm hole for an SMA bulkhead connector |
| `case/lid.stl` | Lid, fits either base |

Print one base and one lid.

## Printing

PETG recommended, 0.2 mm layers, 3-4 walls, no supports. All parts are already oriented (the lid's outer
face is on the bed). Board outlines come from Waveshare's dimension drawing; a few component heights are
estimates.

## Assembly

1. Connect the ribbon and antenna leads. The RF board must not have header pins soldered.
2. Seat the USB board on its pins and the RF board in its cradles, ribbon connectors facing each other.
3. Fold the ribbon in a loose S over the RF board, toward the BOOT side.
4. Close the lid from the USB end and press down the other end.
5. Mount with four #6 or #8 flat-head wood screws, checking the length against the desk thickness.

Do not transmit on a radio port that has no antenna connected.

## ESPHome / Home Assistant

`esphome/screenbar-halo2.yaml` configures the board as a BenQ ScreenBar Halo 2 bridge for Home Assistant.
It uses the `halo2` component from
[NickCao/benq-screenbar-halo2-esphome](https://github.com/NickCao/benq-screenbar-halo2-esphome) (MIT), which
the config loads from a local `components` folder next to it. Copy that project's `components/halo2` there.

1. Add the entries in `esphome/secrets.example.yaml` to your ESPHome `secrets.yaml`.
2. Replace the `0x00` values in `radio_address` with your lamp's address, or follow the comment above them to
   discover it.
