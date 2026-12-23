# Wi-Fi Theremin PRD

Find out what the **built-in Wi-Fi on a 2026 M5 Pro MacBook Pro** can detect about one hand above the keyboard. A reproducible finding that the Mac can detect movement but cannot distinguish stationary heights would count as success. The 432 Hz theremin is the stretch goal.

Build our own **local Rust Wi-Fi sensing API** even if Apple provides no public CSI API. Deliver a terminal tool that uses it, a repeatable experiment and a short report on what worked, what failed and what remains unknown. Use one desk and an ordinary home router as it is. Require no router administration, special firmware or particular Wi-Fi generation. No external receiver, camera, microphone, firmware changes or reduced macOS security in this phase. No measurements have been taken yet.

## First establish what the Apple N1 exposes

[Apple’s specifications](https://support.apple.com/guide/deployment/wi-fi-ethernet-specifications-apple-devices-dep268652e6c/web) confirm the N1 radio and Wi-Fi 7. That tells us which hardware to investigate. It doesn’t establish that apps can read channel state information (CSI), the amplitude and phase measurements across individual Wi-Fi frequencies. [Nexmon CSI](https://github.com/seemoo-lab/nexmon_csi) targets specific Broadcom chips and doesn’t list the N1.

The baseline is [macOS 27.3.1](https://developer.apple.com/news/releases?id=08172026j). Record the actual OS build, permissions and available connection details with each session. Flag band or channel changes during a trial and recheck signal availability after OS updates.

## The Rust API must work without CSI

The first milestone is complete when the terminal tool can use `wifi-sensor` to list available measurements, record a labeled session and replay it with the same values, timing offsets and gaps. The API must distinguish an unsupported measurement from denied permission, a disconnected radio or a missing sample. Keep derived estimates such as hand height separate from radio readings.

- [ ] Investigate how to obtain N1 measurements without a ready-made CSI API. Check macOS frameworks, driver documentation and local diagnostic exports. For each source, document the data format, required permissions and whether Rust can read it live or only after capture.
- [ ] Establish a baseline with [CoreWLAN](https://developer.apple.com/documentation/corewlan/cwinterface) signal strength (RSSI), noise and transmit rate. Log timestamps, band, channel, missing values and gaps locally. Distinguish polling frequency from confirmed fresh readings. Mark freshness unknown if the source provides no way to verify it.
- [ ] Verify any candidate CSI source against its documented format or sample evidence. Expose timestamped per-subcarrier measurements and channel metadata if verified. Otherwise report CSI as unavailable through the tested sources and continue with aggregate measurements. Never label RSSI as CSI.

## Test motion, presence and height separately

Use timed prompts so typing doesn’t reveal which trial is running. Keep the desk, lid angle, router position and posture fixed. Measure from the key tops to the underside of a flat palm above G and H with a ruler. Shuffle trial order and use a separate session to test rules chosen during calibration.

| Question | Comparison | What to report |
| --- | --- | --- |
| Can it detect motion? | Sweep over the keys, sit still, then move an arm beside the laptop | Missed sweeps and false triggers for each control |
| Can it tell approach from retreat? | Randomize upward and downward sweeps over the same range | Correct direction calls and missed sweeps by direction |
| Can it detect a stationary hand? | Hold at 5 cm versus an empty keyboard, excluding arrivals and departures | Correct detections and false positives |
| Can it tell near from far? | Hold at 5 versus 20 cm | Accuracy against a 50% baseline with equal trials |
| Can it order four heights? | Hold at 5, 10, 15 and 20 cm | Correctly ordered rounds and which heights overlap |
| Can it track continuously? | Lower and raise the hand slowly, pausing between marked heights | Reversals, drift and response delay |

Start with five shuffled rounds of three-second holds per condition, scoring only the middle two seconds. Count each hold as one trial. Run ten sweeps in each direction and one minute of empty-keyboard observation. Report raw counts and repeat promising results in a fresh session before claiming they hold up. Compare idle Wi-Fi with steady traffic to the local router, then compare available bands one at a time where possible.

Keep labeled readings and a replay procedure so the same trials can test different approaches. The report should distinguish **data unavailable**, **data too slow**, and **no repeatable effect under these conditions**. None establishes what the N1 could do with different access.

## Build the instrument only if height tracking holds up

Proposed targets for the second session: correctly order at least four of five rounds with adjacent median levels at least 15 percentage points apart. During each scored hold, keep 95% of scheduled readings within five percentage points of its median, counting gaps as misses. At least nine of ten sweeps each way should have no reversal larger than ten percentage points. The empty keyboard must stay silent for a minute.

If those targets hold, play a **432 Hz sine wave**. Keep the pitch fixed within 1 Hz. Set amplitude to zero at 20 cm or farther, one-third at 15 cm, two-thirds at 10 cm and the adjustable maximum at 5 cm or closer. Interpolate smoothly. Start muted, cap output conservatively and leave system volume unchanged.

Provide a live level meter, mute, recalibrate and quit. Target an audible response within 100 ms for nine of ten abrupt movements. Fade to silence within 250 ms if the hand leaves or reliable input stops. If tracking falls short, finish with the strongest reproducible sensing result and its limits.
