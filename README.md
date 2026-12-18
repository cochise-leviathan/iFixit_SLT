# FixHub Desktop


Hey you! Yes, you! With the open mouth and confused look on your face, jaw slack. Did you mortgage your house to buy an iFixit soldering iron? Oh, you bought the entire kit. Look at Mr. Fancy Pants over here racking up the debt! Are you tired of carrying around that giant fancy battery pack so you can change the temperature on your soldering iron? Me too! I have just the tool for you!

FixHub Desktop is an independent, native macOS utility for monitoring and configuring an iFixit FixHub Smart Soldering Iron over USB. It operates locally without a browser, cloud service, account, telemetry, or third-party runtime dependencies.

> [!IMPORTANT]
> This is an independent project developed by some dingus with a clanker and outdated coding skills. It is not affiliated with, endorsed by, or supported by iFixit. FixHub and iFixit are trademarks of their respective owner.

<!-- Optional badges. Replace OWNER and REPOSITORY after publishing. -->
<!--
[![Release](https://img.shields.io/github/v/release/OWNER/REPOSITORY)](https://github.com/OWNER/REPOSITORY/releases)
[![macOS](https://img.shields.io/badge/macOS-13%2B-blue)](#requirements)
[![Swift](https://img.shields.io/badge/Swift-5.9%2B-orange)](#requirements)
-->

## Current status

Version 0.1.1 is an early local-native release. The app has been compiled and tested on Apple silicon, but real-device behavior may vary between firmware revisions.

The app deliberately has a narrow scope:

- Monitor temperatures and heater state.
- Display the stored working temperature and requested heater demand.
- Change only the working temperature.
- Require the physical heater switch to be off before a temperature write.
- Read the new value back after writing and verify it.

It does not turn the heater on or off, update firmware, change calibration, or modify idle and sleep settings.

## Features

- Native SwiftUI interface for macOS.
- Automatic discovery of supported FixHub USB serial devices.
- Celsius and Fahrenheit display modes.
- Live filtered tip temperature and rolling temperature history.
- Clear heater-state indicator:
  - **ON** in red when the heater or physical switch is active.
  - **OFF** in green when the heater is inactive.
- Requested heater demand displayed separately from measured power.
- Stored working, idle, and active setpoint temperatures.
- Read-only firmware, sleep, idle, and USB Power Delivery diagnostics.
- Explicit confirmation before writing a working temperature.
- Readback verification after every write.
- In-memory serial log with explicit copy and clear controls.
- Demo mode that never opens a hardware device.
- No network access, analytics, accounts, or automatic updates.

<!-- Add a screenshot under docs/ and uncomment this section. -->
<!--
## Screenshot

![FixHub Desktop workbench](docs/fixhub-desktop.png)
-->

## Safety

A soldering iron can cause burns, fire, and property damage. Keep the tip in a suitable stand and follow the manufacturer’s safety guidance.

- Treat the physical switch as the authoritative heater control.
- Do not use this app as an emergency cutoff.
- Keep the physical heater switch **off** while changing the working temperature.
- The app does not guarantee that disconnecting USB turns the heater off.
- Confirm the displayed state on the physical tool before touching or storing it.
- Initial real-device testing should be performed with the tip secured in its stand.

The displayed **Heater demand** value is firmware-requested output, not a measurement of wall power or USB input power. Some iron firmware reports zero USB current while actively heating, so FixHub Desktop does not present that reading as measured input wattage.

## Requirements

- macOS 13 Ventura or later.
- Apple silicon for the provided prebuilt application.
- Xcode or Apple Command Line Tools with Swift 5.9 or later to build from source.
- A data-capable USB-C cable.
- iFixit FixHub Smart Soldering Iron with USB VID `0x346c` and PID `0x1f01`.

No third-party Swift packages are required.

## Install a release

1. Download the latest ZIP from the GitHub Releases page.
2. Extract `FixHub Desktop.app`.
3. Move the app into `/Applications`.
4. Open the app.

The current development build is ad-hoc signed rather than Developer ID signed and notarized. Depending on how the file was transferred, macOS may ask you to confirm that you want to open it. Do not disable Gatekeeper globally.

<!-- Replace the paragraph above if you later distribute a notarized build. -->

## Build from source

Clone the repository and run the packaging script:

```sh
git clone https://github.com/OWNER/REPOSITORY.git
cd REPOSITORY
./build.sh
```

The script:

1. Runs the Swift protocol tests.
2. Builds the optimized `FixHubDesktop` executable.
3. Creates `dist/FixHub Desktop.app`.
4. Generates the application icon.
5. Applies a local ad-hoc signature.
6. Verifies the resulting bundle.

Build and open the app in one step:

```sh
./build.sh --open
```

You can also build the Swift package directly:

```sh
swift test
swift build -c release --product FixHubDesktop
```

If the compiler reports that the SDK is unsupported, update Xcode or the Command Line Tools so the Swift compiler and macOS SDK come from the same release.

## Try demo mode

Demo mode is the safest way to explore the interface:

1. Launch the app.
2. Select **Demo**.
3. Change the draft working temperature.
4. Select **Apply temperature** and confirm the write.
5. Enable **Simulate heating** to see the heater state, requested demand, temperature, and chart update.

All demo readings are simulated. Demo mode does not open a serial device or control physical hardware.

## Connect a real iron

1. Put the tip in a safe stand.
2. Turn the iron’s physical heater switch **off**.
3. Close the official web console and any other serial application using the iron.
4. Connect the iron directly to the Mac with a data-capable USB-C cable.
5. Approve the USB accessory if macOS asks.
6. Select the detected serial port and choose **Connect**.
7. Confirm the displayed temperature, switch state, and firmware information.

Connection performs read-only queries. The app writes only when you explicitly confirm a working-temperature change.

## Change the working temperature

1. Confirm that the physical heater switch is **off**.
2. Select a preset, use the slider, or use the plus and minus controls.
3. Choose **Apply temperature**.
4. Review the confirmation and choose **Save and verify**.
5. Wait for the app to read the setting back and report **Verified**.

If the write result cannot be confirmed, keep the switch off, reconnect, and read the stored value again.

## Diagnostics and serial log

The Diagnostics view contains read-only settings, firmware information, and the USB Power Delivery status captured when the app connects.

The Serial log is kept in memory only. It may contain firmware build details, device identifiers, and local diagnostics. Review it before sharing. The app copies the log only when you select **Copy log**.

## Project structure

```text
FixHubDesktop/
├── Package.swift
├── Info.plist
├── build.sh
├── assets/
│   └── icon.png
├── Sources/
│   ├── CSerial/            POSIX serial transport and IOKit discovery
│   ├── FixHubProtocol/     Parsing, validation, session, and demo logic
│   └── FixHubDesktop/      SwiftUI application and view model
├── Tests/
│   ├── FixHubProtocolTests/
│   └── transport/
└── research/
    └── protocol.md
```

## Tests

Run the Swift protocol and session tests:

```sh
swift test
```

Run the native C serial-transport integration tests:

```sh
python3 Tests/transport/test_transport.py
```

The test suites cover:

- Heater telemetry parsing.
- Temperature-unit conversion.
- Unsafe-state and range rejection.
- Write readback verification.
- Demo-session behavior.
- Power-response parsing.
- Serial synchronization and fragmented responses.
- Timeouts, disconnects, oversized responses, and command-injection rejection.

Hardware-in-the-loop tests are not included.

## Privacy

FixHub Desktop is designed for local operation:

- No network requests.
- No analytics or telemetry.
- No user account.
- No cloud storage.
- No automatic log upload.
- No bundled third-party dependencies.

## Known limitations

- Only Apple silicon release builds have been validated.
- Real-device behavior has been tested with a limited set of firmware and hardware.
- Working-temperature persistence may vary by firmware.
- USB current telemetry can report zero while the heater is active.
- Heater demand is requested output, not independently measured power.
- Idle and sleep settings are read-only.
- Calibration and firmware updates are out of scope.
- The app supports only one connected iron at a time.

## Contributing

Issues and pull requests are welcome, especially for:

- Additional firmware response fixtures.
- Hardware validation reports with sensitive identifiers removed.
- Accessibility and localization improvements.
- Intel Mac build verification.
- Packaging and notarization improvements.

When reporting a device issue, include the relevant Serial log excerpt and firmware version. Remove serial numbers or other identifiers before posting publicly.

## Protocol research

The protocol implementation is based on the public FixHub CLI documentation and community configurator. See [`research/protocol.md`](research/protocol.md) for command references, assumptions, and validation notes.

No proprietary application bundles were copied or analyzed for this project.

## License

<!-- Choose a license before publishing and replace this section. Common options include MIT, Apache-2.0, and GPL-3.0. -->

No license has been selected yet. Until a license file is added, standard copyright rules apply and others do not automatically have permission to copy, modify, or redistribute the code.

## Acknowledgements

- [iFixit FixHub public CLI documentation](https://github.com/iFixit/FixHub)
- Contributors to the public FixHub community configurator
- Apple Swift, SwiftUI, Charts, IOKit, and Core Foundation

## Disclaimer

This software is provided without a warranty. You are responsible for verifying readings and operating the soldering iron safely. The authors and contributors are not responsible for injury, fire, equipment damage, data loss, or other consequences resulting from use of this software.
