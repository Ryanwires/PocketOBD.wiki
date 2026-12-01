# PocketOBD

**An open-source OBD-II dongle you can build yourself.** It plugs into your car's diagnostic
port, talks to the engine computer over CAN, and sends everything to an app on your iPhone
(or Apple-silicon Mac) over Bluetooth LE.

<p>
<img src="https://github.com/Ryanwires/PocketOBD/raw/main/docs/images/pcb-top.png" width="430" alt="PocketOBD board, top">
<img src="https://github.com/Ryanwires/PocketOBD/raw/main/docs/images/app-dashboard.png" width="200" alt="PocketOBD app dashboard">
</p>

## What it does

- **Live engine data:** RPM, speed, coolant, load, throttle, fuel level, intake and oil
  temperature, timing, fuel trims, O2 sensors, instant fuel economy and about 80 more standard
  sensors, with charts.
- **Trouble codes:** stored, pending and permanent codes with plain-English descriptions,
  the freeze-frame snapshot, and a guarded "clear codes" button.
- **Vehicle info:** VIN, engine computer name and calibration ID, and emissions readiness monitors
  (handy before an inspection).
- **Battery voltage** at the OBD port, even with the engine off.
- **Low drain:** the dongle deep-sleeps when you're parked and wakes when the car does.

## The three parts

| Part | What it is | Start here |
|---|---|---|
| Hardware | 58 × 32 mm two-layer PCB around a Seeed Studio XIAO ESP32-C5 | [[How It Works]], [[Parts and Sourcing]], [[Ordering the PCB]], [[Building the Dongle]] |
| Firmware | Arduino sketch: CAN + ISO-TP OBD stack, BLE link, power management | [[Firmware]], [[BLE Protocol]] |
| App | SwiftUI app for iPhone and Apple-silicon Macs, with a demo mode | [[iPhone and Mac App]] |

## Will it work with my car?

PocketOBD speaks **OBD-II over CAN (ISO 15765-4)**: 11- or 29-bit IDs at 500 or 250 kbps,
auto-detected. That covers:

- every car and light truck sold in the **US from model year 2008**,
- most **EU** cars from about **2006** (petrol 2001+ and diesel 2004+ are OBD/EOBD, but some
  early ones use K-line),
- most **Asian and Australian** cars from about the same years.

Older cars that only speak K-line (ISO 9141 / KWP2000) or J1850 aren't supported.

## Quick start

1. Order the board and parts: [[Ordering the PCB]] and [[Parts and Sourcing]].
2. Solder it and test the power stage: [[Building the Dongle]].
3. Set your passkey and flash the XIAO: [[Firmware]].
4. Build the app, plug in, turn the ignition on, and connect: [[iPhone and Mac App]].
5. Something not working? [[Troubleshooting]].

## License

Software (firmware, app, scripts) is MIT. Hardware design files are CERN-OHL-P v2. This wiki and
the docs are CC BY 4.0. Use it, change it, sell it; just keep the credit.
