# BLE Protocol

The dongle is a simple text-in, JSON-out device. You can write your own client, script or
dashboard against it: the same commands also work over the USB serial port at 115200 baud.

## GATT service

| | UUID | Properties |
|---|---|---|
| Service | `4F42D001-7C1A-4B8E-9E2D-5A6B7C8D9E0F` | advertised |
| RX (phone → dongle) | `4F42D002-7C1A-4B8E-9E2D-5A6B7C8D9E0F` | write, write without response (needs pairing) |
| TX (dongle → phone) | `4F42D003-7C1A-4B8E-9E2D-5A6B7C8D9E0F` | notify |

- The device advertises as **PocketOBD**.
- Write commands to RX, each ending in `\n`.
- Replies arrive on TX as JSON objects, one per line, split into chunks of up to 180 bytes.
  Buffer the notifications and split on `\n`.
- Writes need an authenticated link: pair with the passkey set in `secrets.h`.

## Commands

| Command | What it does |
|---|---|
| `HELLO` | Replies with `hello`, then `status` |
| `STATUS` | Replies with `status` |
| `CONNECT` | Re-detect the car's protocol |
| `PROTO <n>` | `0` = auto, `6`–`9` = force a protocol (ELM327 numbering: 6 = 11-bit/500k, 7 = 29-bit/500k, 8 = 11-bit/250k, 9 = 29-bit/250k) |
| `PIDS` | List the mode 01 PIDs the car supports |
| `WATCH <hex,hex,…> [ms]` | Poll these PIDs continuously, every `ms` (default 250, minimum 50) |
| `STOP` | Stop polling |
| `REQ <hex>` | Send a raw OBD request (1–7 bytes), e.g. `REQ 03`, `REQ 0902`, `REQ 020C00` |
| `CLEAR` | Same as `REQ 04` (clear codes). Refused while the engine runs |
| `SLEEP` | Deep sleep now |
| `RESET` | Reboot |

Only services 01–07, 09 and 0A are accepted by `REQ`.

## Messages

**hello**
```json
{"t":"hello","name":"PocketOBD","fw":"1.0.0","hw":"XIAO-ESP32C5"}
```

**status**: sent on request and every 2 s while a phone is connected
```json
{"t":"status","st":"ready","pn":6,"proto":"ISO 15765-4 CAN (11 bit, 500 kbps)","vb":14.12,"wake":"can","ecus":["7E8","7E9"]}
```
`st` is `idle`, `detecting`, `ready` or `nocar`. `vb` is the battery voltage at the OBD port.
`wake` is why the dongle last woke: `power-on`, `timer` or `can`.

**sup**: supported mode 01 PIDs (decimal)
```json
{"t":"sup","pids":[1,3,4,5,6,7,11,12,13,14,15,16,17]}
```

**live**: one line per polling pass. Keys are the PID in hex; values are the data bytes after
`41 xx`, in hex.
```json
{"t":"live","ms":123456,"d":{"0C":"1AF8","0D":"3C","05":"7B"}}
```

**drop**: a PID stopped answering while others did, so it was removed from the watch list
```json
{"t":"drop","p":"0C"}
```

**resp**: answers to `REQ`, one entry per ECU. `d` is the full payload, starting with the
response service byte.
```json
{"t":"resp","q":"03","r":[{"e":"7E8","d":"430203010420"}]}
```

**err**
```json
{"t":"err","msg":"Turn the engine off (ignition on) before clearing codes"}
```

## Decoding hints

- Mode 01 formulas follow SAE J1979. For example, RPM = (256·A + B) / 4, coolant = A − 40 °C.
  The app's [`PIDs.swift`](https://github.com/Ryanwires/PocketOBD/blob/main/ios/PocketOBD/Model/PIDs.swift)
  has about 80 of them.
- Trouble codes (`43`, `47`, `4A` responses): on CAN the byte after the service byte is the code
  count; then each code is two bytes. The top two bits pick the letter (P, C, B, U).
- VIN (`49 02 01 …`): ASCII after the first three bytes.
