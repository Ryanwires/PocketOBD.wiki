# iPhone and Mac App

The app is a SwiftUI project in
[`ios/`](https://github.com/Ryanwires/PocketOBD/tree/main/ios). It runs on iOS 17+ and on
Apple-silicon Macs ("Designed for iPhone").

<p>
<img src="https://github.com/Ryanwires/PocketOBD/raw/main/docs/images/app-dashboard.png" width="200" alt="Dashboard">
<img src="https://github.com/Ryanwires/PocketOBD/raw/main/docs/images/app-live.png" width="200" alt="Live data">
<img src="https://github.com/Ryanwires/PocketOBD/raw/main/docs/images/app-codes.png" width="200" alt="Trouble codes">
<img src="https://github.com/Ryanwires/PocketOBD/raw/main/docs/images/app-vehicle.png" width="200" alt="Vehicle info">
</p>

## Building it

1. Open `ios/PocketOBD.xcodeproj` in **Xcode 16 or newer**.
2. Create `ios/Config/Local.xcconfig` with your Apple team (this file is git-ignored):
   ```
   DEVELOPMENT_TEAM = ABCDE12345
   PRODUCT_BUNDLE_IDENTIFIER = com.yourname.pocketobd
   ```
   Your team ID is in Xcode → Settings → Accounts. A free Apple ID works for running on your own
   devices (apps signed this way expire after 7 days).
3. Pick a run destination and press **Run**:
   - **Your iPhone.** Turn on Developer Mode on the phone the first time (Settings → Privacy &
     Security).
   - **My Mac (Designed for iPhone)**, on Apple-silicon Macs. Or run `ios/run-on-mac.sh` from a
     terminal; it builds, signs and launches the app.
   - **iOS Simulator.** Bluetooth doesn't work there, so use demo mode.

## Demo mode

Tap **Try demo mode** on the connect screen (or launch with the `-demo` argument, e.g.
`ios/run-on-mac.sh -demo`). A simulated car streams live data and has a couple of trouble
codes, so you can try every screen without hardware.

## Connecting

1. Plug in the dongle and turn the ignition on. The engine can stay off for reading codes.
2. Open the app. It scans for PocketOBD dongles and lists the ones it finds; tap yours.
3. The first time, iOS or macOS asks for the **passkey**: the number in your `secrets.h`.
4. After that the app reconnects by itself whenever the dongle is in range and awake.

## Screens

| Tab | What's there |
|---|---|
| **Dashboard** | RPM and speed gauges, coolant, load, throttle, fuel level, intake air, oil temperature, manifold pressure, timing, battery voltage and instant fuel economy, with sparklines. A check-engine card appears when codes are stored |
| **Live Data** | Every sensor the car supports. Pin extras to stream them; tap one for a chart with min, max and average |
| **Codes** | Stored, pending and permanent codes with descriptions, a web look-up link, the freeze frame, and **Clear codes** (with a warning first) |
| **Vehicle** | VIN, ECU name, calibration ID, OBD standard, fuel type, distance and time since codes were cleared, and emissions readiness monitors |
| **Settings** (gear icon) | Metric or US units, re-detect protocol, disconnect or forget the dongle, and a raw console for sending commands |

## Code layout

| Folder | What's in it |
|---|---|
| `App/` | App entry point, tab layout, banner messages |
| `BLE/` | CoreBluetooth transport, the demo transport |
| `Model/` | `VehicleStore` (connection flow, requests, codes, info), PID decoders, DTC database, message types |
| `Views/` | One file per screen |
