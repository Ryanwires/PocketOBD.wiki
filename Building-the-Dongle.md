# Building the Dongle

You'll need a fine-tip soldering iron, flux, tweezers, a multimeter, and ideally a 12 V bench
supply. Everything is 0805 or larger, so it's very doable by hand.

## 1. Solder the surface-mount parts

Smallest and lowest parts first:

1. **U2** (SOIC-8). It's mounted rotated, so **pin 1 is at the bottom right** (next to the
   silkscreen marker). The dot or bevel on the chip marks pin 1.
2. **D4** (SOT-23).
3. **R1–R3, C2–C6.**
4. **D1, D3**: the line on the body is the cathode; match the line on the silkscreen.
   **D2** is bidirectional, so it can go either way round.
5. **F1.**
6. **C1**: the stripe and the "+" marking on the silkscreen must match. On SMD
   electrolytics the **black bar marks the negative side**.

## 2. Fit the regulator

**U1** goes in the three holes marked U1. **Pin 1 (input) is the square pad, on the left.**
Line the module up with its outline on the silkscreen. All three supported regulators
(RECOM R-78K, Mornsun K7805, Murata OKI-78SR) use the same order: IN, GND, OUT.

## 3. Test the power stage, before the XIAO goes on

Connect a bench supply (12 V, current limit about 100 mA) to the **+12V** and **CGND** pads:

| Measure between | Expect |
|---|---|
| U1 pin 3 and ground | 4.9–5.1 V |
| The XIAO **5V** hole and ground | 4.6–5.0 V (after D3) |
| The XIAO **D0** hole and ground | about 2.1 V at 12 V in (the battery-sense divider) |
| Current from the supply | a few mA with no XIAO fitted |

Reverse the supply leads briefly: nothing should happen (D1 blocks it).

## 4. Fit the XIAO

- Solder the male headers to the XIAO first.
- Either solder two 1×7 **female** headers to the board and plug the XIAO in, or solder the
  XIAO directly.
- **The USB-C port points off the right-hand edge of the board.** Pin 1 (D0) is the square
  pad at the top right, marked with a line on the silkscreen.

## 5. Wire the OBD pigtail

The five pads on the left edge are labelled on the back of the board:

| Pad | OBD-II pin | Signal |
|---|---|---|
| 1 (square) | 14 | CAN low |
| 2 | 6 | CAN high |
| 3 | 5 | Signal ground |
| 4 | 4 | Chassis ground |
| 5 | 16 | +12 V battery |

> ⚠️ **Wire colours on pigtail cables aren't standard.** Beep out each wire against the pin
> numbers molded into the connector before you solder. A miswired cable won't talk to the car,
> and +12 V on a ground pad can damage the board.

The pin numbers are molded into the plug's face, tiny, next to the pins. Use those, not a
diagram: it's easy to read a drawing of the connector mirrored.

## 6. Finish

- Add strain relief: hot glue over the wire pads, or a zip tie.
- Heat-shrink the board or 3D-print a case. Keep the XIAO's antenna clear of metal.
- Route the cable so it **can't reach the pedals.**

Now flash it: [[Firmware]].
