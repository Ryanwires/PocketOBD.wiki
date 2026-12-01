# Troubleshooting

## The app can't find the dongle
- **Is it asleep?** A parked dongle wakes on CAN activity (unlock the car or turn the ignition
  on) and checks in every 30 seconds. Turning the ignition on is the quickest way to wake it.
- **Bluetooth permission:** iOS Settings → PocketOBD → Bluetooth must be on. On a Mac: System
  Settings → Privacy & Security → Bluetooth.
- **Power:** while awake with no phone connected, the XIAO's user LED gives a short blink every
  3 seconds. If it's mostly on with short dark blips instead, set `LED_ACTIVE_LOW` to `false`
  in `config.h`. No activity at all means no power: check the fuse (F1), the wiring, and that
  OBD pin 16 has 12 V.

## Pairing fails or keeps asking for the passkey
- The passkey is the number in `firmware/PocketOBD/secrets.h`, or `123456` if you never
  created that file.
- If you re-flashed the dongle, the old pairing is stale. Forget **PocketOBD** in iOS Settings →
  Bluetooth (or macOS Bluetooth settings), then connect again.

## "The car isn't answering"
- The ignition must be **on**. Some cars only answer OBD with the engine running.
- **Older or non-CAN cars:** PocketOBD only speaks CAN (US 2008+, most EU 2006+). K-line and
  J1850 cars won't answer.
- **Check the wiring:** CAN high must go to OBD pin 6 and CAN low to pin 14. Swapped CAN lines
  are the most common mistake.
- Try **Settings → Re-detect car protocol**, or force a protocol from the console with
  `PROTO 6` (most common), `PROTO 7`, `PROTO 8` or `PROTO 9`.

## Codes won't clear
- The dongle refuses to clear codes while the engine is running. Turn the engine off and leave
  the ignition on.
- Permanent codes can't be cleared by any scan tool; the car clears them after it re-tests
  the system.
- If the fault is still there, the code comes straight back.

## Battery voltage reads wrong
Compare against a multimeter at the OBD port, then adjust `VBAT_DIODE_DROP` in `config.h`
(default 0.30 V). The reading uses 1 % resistors, so it should be within about 2 %.

## A part is out of stock
Every part has drop-in alternates listed in [[Parts and Sourcing]].

## The firmware won't compile
- You need the esp32 Arduino core **3.3.5 or newer**, with board **XIAO_ESP32C5** selected.
- A warning about the default passkey just means you haven't created `secrets.h` yet.

## Talking to the dongle directly
Use the app's **Settings → Raw console**, or the Arduino serial monitor at 115200 baud, and try
`HELLO`, `CONNECT`, `REQ 0100`. See [[BLE Protocol]].
