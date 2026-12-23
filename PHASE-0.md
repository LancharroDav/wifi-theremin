# Phase 0: Apple N1 Wi-Fi sensing

**Build the Rust measurement API around CoreWLAN first.** I found no verified way for a stock macOS 27.3.1 app to read raw channel state information (CSI) from the N1. The first experiment should measure how quickly the accessible signals respond and whether a stationary hand leaves a repeatable signature.

This is an access finding, not a limit on the radio. The target is a 2026 M5 Pro MacBook Pro with an ordinary home router. The SDK and Rust checks below ran on a virtual Mac without Wi-Fi. No hand measurements or physical N1 captures have been made.

## Where the signal becomes visible

[Apple lists](https://support.apple.com/guide/deployment/wi-fi-ethernet-specifications-apple-devices-dep268652e6c/web) Wi-Fi 7, two spatial streams and up to 160 MHz channel width for this model. Those are link capabilities. They do not imply that an app receives two antenna readings, a frequency response or a distance measurement.

[Independent N1 research on an M6 Mac mini](https://almamatertech.com/notes/n1-1-meet-n1) describes the Wi-Fi function as a separate PCIe device managed by AppleCentauriAlpha. CoreWLAN requests go through macOS’s Wi-Fi service, `airportd`. I confirmed that the 27.3.1 system image includes the driver’s station interface declaration (`AppleWLANInterfaceSTA`) and the service registration (`com.apple.corewlan-xpc`). Neither declaration specifies an app-readable CSI format.

| Candidate | What the evidence supports | Decision |
| --- | --- | --- |
| [CoreWLAN](https://developer.apple.com/documentation/corewlan/cwinterface) | Live aggregate RSSI and noise in dBm, transmit rate in Mbps, channel, band, width and PHY mode. Link-quality events carry RSSI and rate. No sample clock or per-subcarrier data in the inspected headers. | Start here as a normal user. Compare polling with change events. |
| Wireless Diagnostics and `wdutil` | Snapshots and diagnostic archives. On the test OS, `wdutil info` requested sudo despite the manual’s example. No verified CSI schema. | Optional local inspection only. Keep privileged commands out of the recorder. |
| Sniffer and [radiotap](https://www.radiotap.org/fields/defined) | A capture may include per-frame signal, noise and antenna index. Standard fields do not specify a complex channel matrix. [M5 Pro users reported capture issues on macOS 26](https://developer.apple.com/forums/thread/818603); status on 27.3.1 is unverified. | Secondary offline experiment if aggregate readings are slow. Monitor mode can interrupt the link, changing the experiment. |
| NetworkingDriverKit and WiFiAware | The inspected public driver headers expose packet queues, with no N1 channel estimate interface found. The 27.3 SDK marks `WAPerformanceReport` unavailable on macOS. | Neither supplies a documented CSI source for this setup. |
| [Nexmon CSI](https://github.com/seemoo-lab/nexmon_csi) and [csiread](https://github.com/citysu/csiread) | Nexmon extracts complex values on specific Broadcom firmware. The parser reads existing formats. Neither lists an N1 extraction backend. | Use their formats as references. A parser alone cannot acquire samples. |

**What would change the CSI finding?** A documented N1 export or repeatable local sample with identifiable subcarrier indices, complex values (real and imaginary, or magnitude and phase), channel width, frame association and any available receive-chain or stream mapping. Verify the layout across frames and widths where available. Keep partial measurements such as magnitude-only data explicitly labeled. An unfamiliar vendor field or a changing RSSI series is insufficient.

## Rust can reach CoreWLAN directly

On macOS 27.3.1 (26C91), Xcode 27.3, SDK 27.3 and Cargo 1.100.1, a disposable Rust probe compiled and linked [objc2-core-wlan 0.3.2](https://docs.rs/objc2-core-wlan/0.3.2/). It called `CWWiFiClient::sharedWiFiClient()` and `interface()` and reported `no interface`, consistent with the Ethernet-only `VirtualMac2,1`. The measurement getters compiled but did not execute. No Swift helper was needed.

Two details affect the API design:

- `CWInterface.h` documents zero for RSSI, noise and rate on error or when unassociated. Store missing values, never a 0 dBm spike. Report denial or disconnection only with independent evidence. Otherwise preserve an unknown reason. [Location privileges can limit Wi-Fi fields](https://developer.apple.com/forums/thread/813891); omit SSIDs, BSSIDs and addresses entirely.
- `CoreWLANTypes.h` declares `kCWPHYMode11be = 7`, while the tested Rust bindings name modes only through 11ax. Preserve raw numeric values alongside recognized names. An unfamiliar mode must not discard the sample.

The proposed `wifi-sensor` API lists capabilities and streams observations to the terminal recorder. Each observation carries its source, monotonic read start and end, optional source timestamp, field values and availability. Keep event arrivals distinct from polls. Record gaps, OS build and channel changes for replay. Do not imply simultaneous sampling across separate getters. Compute derived quantities such as signal minus noise only from valid inputs and outside the acquisition layer.

## The first physical run should test freshness before height

1. On the MacBook, record the OS build, Wi-Fi firmware revision if visible, band, channel, width, lid angle and approximate router position. Keep the Mac connected normally. Use no administrator privileges, network scans or router changes.
2. As a pilot, request 1, 5 and 20 polls per second for 30 seconds each, first at idle, then with steady light traffic to the home router if it responds. Record link-quality events alongside polls. Repeat a timed hand sweep every five seconds. Keep trials with channel changes separate.
3. Report requested versus completed polls, median and 95th-percentile read duration, missing values, event counts and intervals between value changes. Identical readings can be fresh but quantized. Without source timestamps or counters, report freshness as unknown. A 20 Hz poll loop alone cannot establish 50 ms sensor updates.
4. At the lowest rate that preserves observed changes, randomize empty keyboard, stationary palm at 5 cm, stationary palm at 20 cm and arm movement beside the laptop. Use five rounds and score the middle two seconds of each three-second hold. If updates are too sparse, extend holds for the research test and flag the original timing target as unverified.
5. Freeze the decision rule before a second session. Compare whole holds, not adjacent samples from the same hold. Report misses and false positives by condition. If static separation repeats, proceed to the four-height and continuous control tests in the PRD. If only motion repeats, test direction separately. If no effect repeats, report the tested setup and limits.

If an N1 diagnostic export becomes available, inspect its field names and dimensions locally before writing a decoder. Keep raw diagnostics and packet captures private. The next decision depends on measured signal quality, not on whether the Mac negotiated Wi-Fi 7.
