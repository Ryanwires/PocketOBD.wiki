# Firmware

The firmware is an Arduino sketch in
[`firmware/PocketOBD/`](https://github.com/Ryanwires/PocketOBD/tree/main/firmware/PocketOBD).
It runs on the Seeed Studio XIAO ESP32-C5.

## Flashing it

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. In **Boards Manager**, install **esp32 by Espressif Systems**, version **3.3.5 or newer**
   (tested with 3.3.12).
3. Open `firmware/PocketOBD/PocketOBD.ino`.
4. **Set your passkey:** copy `secrets.example.h` to `secrets.h` in the same folder and change
   the 6-digit `BLE_PASSKEY`. `secrets.h` is git-ignored, so it stays private. Without it the
   build warns you and falls back to `123456`.
5. Select the board **XIAO_ESP32C5** and its USB port, then click **Upload**.

From the command line:

```bash
arduino-cli compile --fqbn esp32:esp32:XIAO_ESP32C5 firmware/PocketOBD
```
```bash
arduino-cli upload --fqbn esp32:esp32:XIAO_ESP32C5 -p /dev/cu.usbmodem* firmware/PocketOBD
```

If the upload won't start, hold the XIAO's **BOOT** button while plugging in USB.

## Settings (`config.h`)

| Setting | Default | What it does |
|---|---|---|
| `BLE_REQUIRE_PASSKEY` | `1` | Require passkey pairing. Set to `0` only for bench testing |
| `ENABLE_AUTO_SLEEP` | `1` | Deep-sleep when parked |
| `ENGINE_RUNNING_V` | 13.2 V | Above this the alternator is charging, so the engine is running |
| `LOW_BATTERY_V` | 11.8 V | Below this, sleep longer and ignore CAN wake-ups |
| `IDLE_BEFORE_SLEEP_MS` | 120 s | Idle time before sleeping |
| `SLEEP_CHECK_INTERVAL_S` | 30 s | How often a sleeping dongle checks the battery |
| `VBAT_DIODE_DROP` | 0.30 V | Added to the battery reading; tweak to calibrate against a multimeter |
| `OBD_TIMEOUT_MS` | 200 ms | How long to wait for the first ECU to answer |

## How it's organised

| File | Job |
|---|---|
| `PocketOBD.ino` | Command handling, live-data polling loop, LED |
| `can_bus.cpp/.h` | ESP32-C5 TWAI (CAN) controller using ESP-IDF's `esp_twai` driver; transceiver standby control |
| `obd.cpp/.h` | Protocol auto-detection, ISO-TP (multi-frame) reassembly for several ECUs at once, supported-PID discovery |
| `ble_link.cpp/.h` | BLE GATT service, passkey security, line framing |
| `power.cpp/.h` | Battery voltage, deep sleep, wake on CAN activity |
| `config.h` | Pins and tunables |

### Protocol detection
The dongle sends an `01 00` ("which PIDs do you support?") request on each CAN variant in turn,
starting with the one that worked last: 11-bit 500 kbps, 29-bit 500 kbps, 11-bit 250 kbps,
29-bit 250 kbps. That's what ELM327 adapters do too. It doesn't sniff the bus in listen-only
mode, because Espressif documents that mode as unreliable on the ESP32-C5 when other nodes are
ACKing each other.

### Safety
- Only standard OBD-II services **01–07, 09 and 0A** are forwarded. Mode **08** (on-board
  actuator tests) and all manufacturer / UDS services are refused, so a stray command can't
  poke at the car.
- **Clear codes (mode 04) is refused while the engine is running** (RPM above 0).
- BLE writes need an authenticated (passkey-paired) link.

## Bench testing over USB

Open the serial monitor at **115200 baud** and type the same commands the app sends, for example
`HELLO`, `CONNECT`, `PIDS`, `REQ 0902` or `WATCH 0C,0D 500`. See [[BLE Protocol]] for the full
list. Each reply is one JSON line.
