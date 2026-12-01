# Parts and Sourcing

The full bill of materials is [`hardware/fab/PocketOBD-BOM.csv`](https://github.com/Ryanwires/PocketOBD/blob/main/hardware/fab/PocketOBD-BOM.csv).
Every part lists alternates that fit the same pads.

## Parts list (one dongle)

| Ref | Part | Package | Drop-in alternates |
|---|---|---|---|
| U3 | Seeed Studio XIAO ESP32-C5 (Digi-Key: Seeed 100010048) | Module on headers | none |
| U1 | RECOM R-78K5.0-0.5, 5 V 0.5 A, 6.5–36 V in | SIP-3, 7805 pin-out | Mornsun K7805-500R3, Murata OKI-78SR-5/1.5-W36-C |
| U2 | Microchip MCP2562-E/SN CAN transceiver | SOIC-8 | NXP TJA1042T/3 |
| D4 | TI ESD2CAN24DBZRQ1 CAN ESD protection | SOT-23 | onsemi NUP2105LT1G, Nexperia PESD2CAN |
| D2 | Vishay SMBJ22CA-E3/52 bidirectional TVS | SMB | any **SMBJ22CA** (Bourns, Diodes SMBJ22CA-13-F, ST SMBJ22CA-TR, Littelfuse) |
| D1 | onsemi SS14 Schottky, 40 V 1 A | SMA | any 40 V ≥1 A SMA Schottky (SS14, SS34, B140) |
| D3 | Diodes Inc. 1N5819HW-7-F Schottky | SOD-123 | B5819W, MBR0540 |
| F1 | Bourns MF-MSMF030-2 PTC, 0.3 A hold | 1812 | any 1812 PTC, 0.2–0.5 A hold, ≥16 V |
| C1 | Panasonic EEE-FK1H470P, 47 µF 50 V | SMD can, 6.3 mm | any 47 µF ≥50 V 6.3 mm SMD electrolytic |
| C2 | Samsung CL31B105KBHNNNE, 1 µF 50 V X7R | 1206 | any 1 µF ≥50 V X7R/X5R 1206 |
| C3 | Samsung CL31A226KPHNNNE, 22 µF 10 V X5R | 1206 | any 22 µF ≥10 V 1206 |
| C4, C5, C6 | Samsung CL21B104KBCNNNC, 100 nF 50 V X7R | 0805 | any 100 nF 0805 |
| R1 | Yageo RC0805FR-07100KL, 100 kΩ 1 % | 0805 | any 1 % 0805 |
| R2 | Yageo RC0805FR-0722KL, 22 kΩ 1 % | 0805 | any 1 % 0805 |
| R3 | Yageo RC0805FR-0710KL, 10 kΩ | 0805 | any 0805 |
| J1 | OBD-II 16-pin **male** to open-wire pigtail cable | Wire pads | search "OBD2 16 pin male pigtail open end" |
| — | 2 × Sullins PPTC071LFBN-RC (1×7 female header) | 2.54 mm | optional; lets the XIAO plug in and out |
| — | Sullins PRPC040SAAN-RC (1×40 male header, snap off 7s) | 2.54 mm | if your XIAO came without headers |

### Rules for swapping parts
- **D2 must be bidirectional:** the part number ends in **CA**, not just **A**.
- **U1 must accept at least 36 V** and have the 7805 pin-out (1 IN, 2 GND, 3 OUT). The RECOM
  R-78E5.0-0.5 looks similar but only takes 28 V, so it isn't safe here.
- **U2 needs a VIO pin (pin 5) and a standby pin (pin 8).** Plain TJA1051T or SN65HVD230
  have different pin-outs.
- **D4 needs pins 1 and 2 as the I/O lines and pin 3 as ground** (SOT-23).

## Buying from Digi-Key

[`hardware/fab/PocketOBD-DigiKey-5kits.csv`](https://github.com/Ryanwires/PocketOBD/blob/main/hardware/fab/PocketOBD-DigiKey-5kits.csv)
is a ready-to-upload cart for **5 dongles** (resistors and ceramic capacitors rounded up to
10s, since spares cost cents). It doesn't include the OBD pigtail cables.

1. Sign in at digikey.com.
2. Use **upload a list** in the search bar (more reliable than the cart page's upload button).
3. Map columns: Part Number → *Manufacturer Part Number*, Quantity → *Quantity*,
   Customer Reference → *Customer Reference*.
4. If a line says *Quantity not available in Tape & Reel*, pick **Cut Tape**.
5. If a line is out of stock, swap in an alternate from the table above.

Need a different number of kits? Run `KITS=3 ./hardware/build.sh` and it writes
`PocketOBD-DigiKey-3kits.csv`.

## Saving money
- **Regulator:** the Mornsun K7805-500R3 is about $1 at LCSC versus about $3 for the RECOM at
  Digi-Key. It's the same footprint and voltage range.
- **XIAO:** Seeed's own store is usually a little cheaper than distributors.
- **Headers:** skip the female sockets and solder the XIAO straight onto the board. You just
  can't remove it later.
- **LCSC** carries nearly the whole BOM for less than Digi-Key, but ships from China.
