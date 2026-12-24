# Stride V17 preview credits and licensing

Stride is an independent, modified treadmill controller. It has no affiliation with or endorsement from NordicTrack, iFIT, or the upstream projects.

## Original controller

Thank you to **Valera Lavrov (neverlva)** for the [original iFit/NordicTrack Bluetooth device manager](https://github.com/neverlva/neverlva.github.io) and its browser-based approach. The upstream revision used was [45ae94f](https://github.com/neverlva/neverlva.github.io/tree/45ae94fd0ad8e80fdd714dcc66153cedc5f452d4). Its [LGPL version 2.1 license](LICENSES/LGPL-2.1.txt) is included for provenance.

## T Series 5 protocol

Thank you to **Roberto Viola (cagnulein) and the QZ contributors**. The [QZ / qdomyos-zwift treadmill driver](https://github.com/cagnulein/qdomyos-zwift/blob/master/src/devices/proformtreadmill/proformtreadmill.cpp) supplied T Series 5 initialization and polling data and informed the speed, incline, checksum, and telemetry handling. The reference file had Git blob ID `59083769d744f461b6074ba9a71fc7ed3a70d2b2`. QZ distributes its code under [GPL version 3](https://github.com/cagnulein/qdomyos-zwift/blob/master/LICENSE).

## Modified distribution

This distribution uses the [GNU General Public License version 3](LICENSE) (SPDX `GPL-3.0-only`). For material derived from the LGPL 2.1 controller, this copy uses the option in section 3 of that license to apply GPL version 3. The original project retains its own license.

Modified December 18–19, 2026. Stride replaces the original interface and control implementation with a landscape dashboard, a T Series 5 connection sequence, response verification, workout editing and automation, manual overrides, heart rate support, local storage and diagnostic tools. It omits the original analytics, donation links and remote start and stop commands.

Modified December 19, 2026. Added inferred console overrides, configurable double taps and optional extended first-interval transitions.

Modified December 19, 2026. V14 uses direct targets throughout workouts and continues verification across interval boundaries.

Modified December 24, 2026. V15 adds release-to-apply sliders, configurable single and double taps, live session and workout charts, and workout elapsed time.

Modified December 24, 2026. V16 adds blue incline buttons, improves dark Settings contrast and preserves workout interruption details in diagnostic reports.

Modified December 24, 2026. V17 adds session elevation gain and estimated calories to the Run screen.

The complete, editable source and running application are both in [index.html](index.html). There is no build step. Keep the credits, license and modification notices with redistributed copies. Mark subsequent modifications and their dates. Provided without warranty, as detailed in the license.
