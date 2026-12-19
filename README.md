# Stride

A single-file Web Bluetooth console for the **NordicTrack T Series 5**. Plan intervals by pace, follow live treadmill readings, pair a Bluetooth heart rate sensor and adjust speed and incline from a phone, tablet or computer.

**V14 · Local test preview** · [Credits and license](NOTICE.md) · [Publish your own copy](PUBLISH.md)

## Before using Stride

Stride sends real speed and incline commands. Follow your [treadmill manual](https://cdn.fitshop.co.uk/files/nordictrack/treadmills/NT-NTL17624-INT/NordicTrack-T-Series-5-Treadmill-User-Manual.pdf), use the safety key and keep the physical controls accessible. Verify compatibility with your own hardware and firmware. Do not rely on the browser for emergency stopping.

**Only the treadmill starts and stops the belt.** Ending a workout, leaving Run, disconnecting or closing the tab can leave the belt moving at its last setting. A command already sent can still take effect. Use physical Stop to end your run.

## Connect

1. Open the hosted HTTPS page, or download the original `index.html` file and open it directly in a [Web Bluetooth capable browser](https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API). The local file was tested with Edge on Windows. Bluetooth hardware alone does not guarantee browser support.
2. Select **Settings**, press iFIT Sync on the console, tap **Connect** and choose **I_TL**.
3. When prompted, press physical **Start** on the treadmill. Once the belt moves, tap **Continue setup**. The console light may stay off until setup begins.
4. Allow about 16 seconds for setup. Wait for live readings and check them against the console. If the connection times out, disconnect and repeat the sequence.
5. Keep the tab visible. Check the screen-awake indicator. The OS may revoke the wake lock. Hiding the page ends live monitoring.

Pair an optional Bluetooth LE heart rate sensor in Settings before starting a workout. Use landscape orientation for the Run screen.

## Workouts

Create, save, import or export a plan under **Workouts**. The visual editor takes seconds, minutes per mile and incline percent. The following text example gives five rounds of five minutes at 7:00 per mile and one minute at 10:00 per mile.

```text
5X(p7 d5m p10 d1m)
```

| Command | Meaning |
| --- | --- |
| `p7:30` | Pace of 7 minutes 30 seconds per mile |
| `s2` | Speed of 2 mph |
| `i0.5` | Incline of 0.5% |
| `d30s`, `d5m` | Step duration in seconds or minutes |

Apply text edits before saving. Speed and incline carry forward until changed. Rehearse offline first. A plan can exceed live limits even if it is valid in the editor. Higher limits are optional and can be remembered in **Settings → Preferences**.

**Load on Run** previews the plan. **Start workout** enables automatic adjustments. **Return to manual** cancels automation. Single taps change speed by 0.1 mph or incline by 0.5 percentage points. Two taps within 350 ms default to 1 mph or 1 percentage point. Customize each under **Settings → Running controls**. The defaults can exceed the initial caps. An out-of-range double tap sends nothing.

During a workout, adjust one setting at a time using Stride or the physical console. Wait until the previous adjustment is confirmed. Stride infers console changes from three steady readings and holds that setting until its next planned change. The clock continues. Simultaneous changes, changes outside limits, unstable readings or conflicts with a sent command can cancel automation.

The chart shows planned speed in green, reported speed in blue and planned incline in gold. Reported speed can lead physical belt motion. Pace and distance are estimates.

## Scope and limitations

V14 sends one direct request per changed setting in every interval, within the configured caps. When both change, speed decreases or incline reductions come before increases. Stride verifies two matching readings and waits for steady telemetry before sending the next target. Verification can continue into the next interval. Short intervals may finish before both targets are reached.

On one T Series 5, automatic tests covered 1 ↔ 2 and 1 ↔ 2.5 mph on flat, and 0 ↔ 3% and 0 ↔ 4% at 1 mph. Larger changes, other combinations, machines and firmware remain unverified. Review the entire plan before starting.

A lost connection, stale telemetry or unexpected readings can cancel automation. Check the console before reconnecting. Settings includes advanced tests that can move the equipment. Keep the belt unoccupied during diagnostic tests.

## Privacy and source

No backend, analytics, external scripts or installation. Workouts, preferences and recent sessions use browser-local storage where available. Export plans before switching browsers, moving files or changing site addresses. Local file and hosted storage may differ. Diagnostic reports can contain device names, browser information and raw data. Review them before sharing.

Based on [Valera Lavrov’s original controller](https://github.com/neverlva/neverlva.github.io) with protocol data from [QZ](https://github.com/cagnulein/qdomyos-zwift). See [NOTICE.md](NOTICE.md) and [GPL version 3](LICENSE). Independent software, supplied without warranty.
