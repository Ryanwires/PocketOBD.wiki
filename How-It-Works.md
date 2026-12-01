# How It Works

## Block diagram

```
OBD pin 16 (+12 V, always on)
   └─ F1 0.3 A PTC fuse
        └─ D1 SS14 Schottky (reverse-polarity protection)
             └─ VBAT_P ─┬─ D2 SMBJ22CA TVS to ground (load-dump / spike clamp)
                        ├─ C1 47 µF + C2 1 µF
                        ├─ R1/R2 100k/22k divider ─ XIAO D0 (battery voltage, ADC)
                        └─ U1 R-78K5.0-0.5 5 V buck
                              └─ +5V ─┬─ U2 MCP2562 VDD (CAN bus side)
                                      └─ D3 1N5819HW ─ XIAO 5V pin

XIAO 3V3 pin ─ U2 VIO (logic side), R3 STBY pull-up

OBD pin 6 (CAN-H) ─┬─ D4 ESD2CAN24 ─┬─ U2 MCP2562 ─ RXD → XIAO D1
OBD pin 14 (CAN-L) ┘                │              TXD ← XIAO D4
                                    │              STBY ← XIAO D5
OBD pins 4 + 5 ─ ground
```

<img src="https://github.com/Ryanwires/PocketOBD/raw/main/docs/images/schematic.png" alt="Schematic">

## Design decisions

### Power
- **OBD pin 16 is live all the time**, even with the car off and locked. Everything downstream
  is designed around not draining the battery (see *Sleep* below).
- **F1 (PTC fuse)** limits current if something shorts. It resets itself once it cools.
- **D1** stops anything bad happening if the supply is ever reversed (a miswired pigtail, for
  example).
- **D2 (TVS)** clamps spikes. A car's 12 V rail sees transients when big loads switch off
  ("load dump"); modern cars clamp those centrally to roughly 35 V. D2 starts conducting at
  24.4 V and clamps to 35.5 V at its full rated pulse. It's bidirectional, so it can't be
  fitted backwards.
- **U1** is a SIP-3 switching regulator with the classic 7805 pin-out. It accepts 6.5–36 V,
  so it rides through cranking dips and clamped spikes. A switcher runs cool. A linear 7805
  would burn about 0.7 W here.
- **D3** sits between the regulator and the XIAO's 5V pin. It stops the XIAO's USB port from
  back-feeding the car side when you plug in a laptop with the dongle installed.

### CAN
- **U2 (MCP2562)** is a CAN transceiver with a 5 V bus side and a separate VIO pin, so its
  logic pins run at the ESP32's 3.3 V. Its STBY pin puts it in a micro-amp standby mode that
  still watches the bus and pulls RXD low when traffic appears. That's how the dongle wakes up
  when you unlock the car.
- **R3** holds STBY high (standby) whenever the ESP32 isn't driving it, including in deep sleep.
- **D4** is a two-line ESD/transient protector made for CAN.
- **No 120 Ω terminator.** The car's bus is already terminated at both ends; adding a third
  terminator would load it.

### Battery sense
- **R1/R2** divide the battery voltage by 5.55: 16 V becomes 2.89 V at XIAO D0, inside the
  ESP32-C5 ADC's range. The firmware adds D1's ~0.3 V drop back on.

### The XIAO ESP32-C5
| XIAO pad | ESP32-C5 GPIO | Used for |
|---|---|---|
| D0 | GPIO1 | Battery sense (ADC) |
| D1 | GPIO0 | CAN RXD. A low-power GPIO, so it can wake the chip from deep sleep |
| D4 | GPIO23 | CAN TXD |
| D5 | GPIO24 | Transceiver STBY |
| 5V / GND / 3V3 | | Power |
| (LED) | GPIO27 | On-board user LED (status) |

The UART pins (D6/D7) are deliberately avoided: the ESP32 bootloader prints on UART0 TX at
reset, which would put junk on the car's bus.

## Sleep

| Situation | What the dongle does |
|---|---|
| Phone connected, or battery ≥ 13.2 V (engine running) | Stays awake |
| No phone and engine off for 2 minutes | Deep sleep, transceiver in standby |
| Asleep | Wakes every 30 s for a quick battery check (well under a second). Wakes fully on CAN activity (door unlock, ignition on) or when the engine starts |
| Battery below 11.8 V | Sleeps 10 minutes between checks and ignores CAN wake-ups |
| The bus keeps chattering with the engine off | After 3 CAN wake-ups in a row with no phone, it stops waking on CAN until the engine runs |
| Powered from USB only (bench) | Never sleeps |

If you'll park for weeks, unplug it anyway.

## The board

<p>
<img src="https://github.com/Ryanwires/PocketOBD/raw/main/docs/images/pcb-top.png" width="420" alt="Top">
<img src="https://github.com/Ryanwires/PocketOBD/raw/main/docs/images/pcb-bottom.png" width="420" alt="Bottom">
</p>

- 58 × 32 mm, 2 layers, 1.6 mm, all parts on top.
- Ground pour on both layers; the bottom is an almost unbroken ground plane.
- The XIAO sits on 2.54 mm headers at the right edge with its USB-C port facing out.
- The back silkscreen labels each pigtail pad with its OBD pin.
