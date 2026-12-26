# Phase 0: Apple N1 Wi-Fi sensing

**Rust read both RSSI channels directly on the physical MacBook, but the readings did not track repeated hand sweeps.** In 30 seconds the pair changed three times during movement and six times with the keyboard clear. Keep IOReport as a baseline and test other sources for live control. Antenna mapping, hand sensitivity and access to channel state information (CSI) remain open.

## What the owner observed on macOS 27.3.1

The owner ran the read-only checks below on the 2026 M5 Pro MacBook Pro with Apple N1 and shared only the counts. The SDK and command checks on the Ethernet-only virtual Mac and the independent Linux test are separate evidence.

| Check | Reported result | Interpretation |
| --- | --- | --- |
| Registry | `legends=420 RSSI=1 core0=1 core1=1` | One registry legend matched RSSI and included both numbered labels. These are names, not live values. |
| Previous 30 minutes of logs | `pairs=358 numeric=358` | All 358 matching lines had two visible negative integers. The check did not validate their physical meaning. |
| CSI messages in the same window | `configs=0 effective1=0 WiFiCSI=0` | No matching configuration or tagged messages. With no configuration record, the effective setting is unknown. |
| IOReport registry formats | `core0 format=1`, `core1 format=1`, `matches=2` | Each label appeared once and advertised a single integer. This does not establish units or read access. |

A follow-up query covered the preceding 30 minutes at the time it ran. It also returned 358 pairs. The windows may overlap, so this is not an independent replication.

| Follow-up result | What it tells us |
| --- | --- |
| 53 distinct pairs, 341 unequal pairs, 14 distinct signed differences | The fields weren’t identical or separated by a fixed offset. The number of differences does not tell us their range or what caused them. |
| 215 changes in 357 transitions | At least one field changed in 60.2% of transitions. Repeated values do not prove stale measurements. |
| 355 gaps at 4.5–5.5 s, 2 other gaps, none at or below 100 ms, none out of order | 99.4% of gaps were near five seconds. The median falls in that interval. The two other gaps could be shorter or longer. |

An entire three-second hand hold could fall between log entries. Use the log for background observations or longer holds. Its timing does not establish the N1’s internal update rate, IOReport’s update rate or the delay from a hand movement to a reading. No hand positions were labeled in this check.

## Two receive chains have been measured on an M5 Pro

The [Aurora Linux T6050 hardware test](https://github.com/aurora-silicon/linux/pull/3946) reports `-39 [-43, -45]` and `-40 [-44, -45]` dBm on a 14-inch M5 Pro (J714s). The brackets contain the two receive-chain readings. The value outside them is a separate station reading. It is not their arithmetic mean.

The [T6050 driver](https://github.com/aurora-silicon/linux/blob/3651200f6df438bb0ccd8cf36b25fa018b7f4927/drivers/net/wireless/apple/centauri/t6050/centauri_wifi.c#L4373-L4442) selects a band-specific block of ten records, averages valid signal readings separately for each chain and combines valid noise estimates. Its [one-second refresh limit](https://github.com/aurora-silicon/linux/blob/3651200f6df438bb0ccd8cf36b25fa018b7f4927/drivers/net/wireless/apple/centauri/t6050/centauri_wifi.c#L4694-L4717) is a Linux driver policy. It says nothing about the N1’s internal measurement rate or macOS latency. The ten records are not ten frequency bins.

Two signal levels could let us compare how differently the two receive paths respond to a hand. They do not identify left and right antennas or provide channel state information (CSI). Even the term “core” needs care: the Linux parser distinguishes band-specific cores from chains within each core. The meaning of Apple’s numbered fields needs independent confirmation.

## macOS names CSI report fields, but access is unverified

On macOS 27.3.1 (26C91), I inspected framework metadata without activating sensing. `otool -L` shows that `AppleCentauriAlpha` weakly links `AppleWLANPrime`, which links `WLANACIAdapter`. I matched driver messages to their individual frameworks using the Mach-O `__TEXT` sections in the DriverKit shared cache. I checked the separate private `CoreWiFi` framework with `dyld_info`.

| Component | Evidence in the installed software | What remains unknown |
| --- | --- | --- |
| `AppleWLANPrime` | A CSI configuration message distinguishes platform support, device configuration and the effective setting. | Which setting applies to this MacBook. A weak link does not prove the component ran. |
| `WLANACIAdapter` | Links to `CentauriAlpha`. Contains `AciEventCsiReport`, `getFirmwareCSIStats` and `getPerCoreRssiAndNoise`. | Whether the firmware delivers reports. Packet counters alone cannot recover a channel response. |
| `IO80211DriverKit` | Contains `Core 0 RSSI value`, `Core 1 RSSI value` and an RSSI-change message with `Core0Rssi` and `Core1Rssi`. | How these fields map to receive paths and whether they can be read live with low latency. |
| Private `CoreWiFi` framework | `dyld_info` lists `CWFSensingResult` and keys for timestamp, tone count, bandwidth, receive cores, streams, gain, RSSI, buffer length and buffer. | No verified sample, complex-number encoding, subcarrier order or supported application access. The public CoreWLAN headers lack these fields. |

The keys `SENSING_RESULTS_DATA_INFO_NUM_TONES`, `SENSING_RESULTS_DATA_INFO_NUM_RX_CORES` and `SENSING_RESULTS_DATA_BUFFER` suggest a result with frequency and receiver dimensions. A field name cannot prove what the buffer contains. This check used no private calls, boot changes, firmware modifications or security overrides.

## Check the physical Mac without sharing diagnostics

While connected to the home router, run this block in Terminal. It reads existing telemetry labels and the last 30 minutes of local logs. It prints only counts. No `sudo`, logging changes or capture files are needed. If either command reports an error, treat that check as inconclusive.

```sh
/usr/sbin/ioreg -r -k IOReportLegend -d 1 -l -w0 | /usr/bin/awk '
/"IOReportLegend" =/ {n++; s=tolower($0); if (s ~ /rssi/) r++; if (s ~ /core 0 rssi value/) a++; if (s ~ /core 1 rssi value/) b++}
END {printf "legends=%d RSSI=%d core0=%d core1=%d\n",n,r,a,b}'

/usr/bin/log show --last 30m --info --debug --style compact --predicate '
(process == "kernel" OR process CONTAINS[c] "Centauri" OR senderImagePath CONTAINS "IO80211DriverKit" OR senderImagePath CONTAINS "AppleWLANPrime" OR senderImagePath CONTAINS "WLANACIAdapter") AND
(eventMessage CONTAINS "Core0Rssi:" OR eventMessage CONTAINS "CSI sensing final config:" OR eventMessage CONTAINS "[WiFiCSI]")' | /usr/bin/awk '
/Core0Rssi:.*Core1Rssi:/ {p++}
/Core0Rssi:-[0-9]+ Core1Rssi:-[0-9]+/ {v++}
/CSI sensing final config: platform=/ {c++; if (/effective=1([^0-9]|$)/) e++}
/\[WiFiCSI\]/ {w++}
END {printf "pairs=%d numeric=%d configs=%d effective1=%d WiFiCSI=%d\n",p,v,c,e,w}'
```

`core0` and `core1` count registry entries advertising those labels. `pairs` counts matching log lines and `numeric` counts those with two visible negative integers. `configs` counts configuration messages, `effective1` counts those reporting that flag as 1, and `WiFiCSI` counts tagged messages including errors. None counts CSI samples. Zeros can reflect log retention, redaction, a different sender or an inactive feature.

## Do the pairs vary, and how far apart are the log entries?

This follow-up summarizes the most recent 30 minutes, which may differ from the original window. It uses UTC log timestamps and prints no raw messages. The gap counts cover successive numeric lines, including duplicates. A read error or zero pairs gives no timing result.

```sh
/usr/bin/log show --last 30m --info --debug --style compact --timezone UTC --predicate '
(process == "kernel" OR process CONTAINS[c] "Centauri" OR senderImagePath CONTAINS "IO80211DriverKit" OR senderImagePath CONTAINS "AppleWLANPrime" OR senderImagePath CONTAINS "WLANACIAdapter") AND eventMessage CONTAINS "Core0Rssi:"' | /usr/bin/awk '
match($0,/Core0Rssi:-[0-9]+ Core1Rssi:-[0-9]+/) {
  split(substr($0,RSTART,RLENGTH),v,/[ :]/); a=v[2]+0; b=v[4]+0
  split($2,t,/[:.]/); ms=((t[1]*60+t[2])*60+t[3])*1000+t[4]
  if(n) {
    gap=ms-prev+86400000*($1!=day)
    if(gap<0) bad++; else if(gap<=100) fast++; else if(gap>=4500 && gap<=5500) five++; else other++
    if(a!=x || b!=y) changes++
  }
  n++; prev=ms; day=$1; x=a; y=b; if(a!=b) unequal++
  if(!seen[a,b]++) distinct++; if(!diff[a-b]++) deltas++
}
END {
  printf "pairs=%d distinct=%d unequal=%d changes=%d distinct_deltas=%d\n",n,distinct,unequal,changes,deltas
  printf "gaps: <=100ms=%d 4.5-5.5s=%d other=%d out_of_order=%d\n",fast,five,other,bad
}'
```

`unequal` counts pairs whose two values differ. `changes` counts changes from the preceding pair. `distinct_deltas` counts distinct values of core 0 minus core 1. A constant difference adds little information even if both fields vary. If the difference varies, compare it with aggregate RSSI on the same held-out trials. A changing difference alone cannot establish hand sensitivity.

## Can IOReport provide individual readings?

On the virtual Mac, the macOS 27.3 SDK’s `libIOReport.tbd` lists channel discovery, subscription and sampling functions. The SDK’s `DriverKit/IOReportTypes.h` defines the first byte of the channel type as its format. The check below reads that byte from the registry’s packed type on Apple silicon. It only prints the core number, format code and match count. It does not sample the radio.

```sh
/usr/sbin/ioreg -r -k IOReportLegend -d 1 -l -w0 | /usr/bin/perl -ne '
next unless /"IOReportLegend" =/;
while (/\(\d+,\s*(\d+),\s*"\s*Core ([01]) RSSI value\s*"\)/ig) {
  printf "core%s format=%d\n", $2, $1 & 255; $n++
}
END {print "matches=", 0+$n, "\n"}'
```

Both labels on the physical MacBook returned `kIOReportFormatSimple` (1). The SDK defines a signed 64-bit integer for this format and reserves `INT64_MIN` for invalid data. The format alone cannot establish whether the values are in dBm, cached, averaged or identical to the logged fields. Neither channel describes a per-subcarrier CSI matrix.

### Direct reads succeeded, but changes were sparse

A standalone Rust diagnostic uses the undocumented `libIOReport` interface, following the [macmon bindings](https://github.com/vladkens/macmon/blob/main/src/sources.rs). On the Ethernet-only virtual Mac running 27.3.1, it found neither RSSI channel. As a control, substituting two memory counters from the same provider yielded 51 complete pairs in 3.04 seconds without `sudo`. This verifies the subscription and sampling code for those counters only.

On the physical MacBook, the diagnostic found exactly one match each for `Core 0 RSSI value` and `Core 1 RSSI value` and subscribed to both. It requested a read every 50 ms. The owner reported these results:

Check 6A called for sweeping a palm between 5 and 20 cm above G and H once per two-second cycle. Check 6B followed with the keyboard clear and the owner still. The diagnostic summarized each run without recording individual movement times.

| Measurement | 5: Baseline | 6A: Sweeps | 6B: Still |
| --- | ---: | ---: | ---: |
| Duration | 30.00 s | 30.04 s | 30.00 s |
| Complete pairs | 559 | 556 | 556 |
| Core 0 raw range | −58 to −57 | −59 only | −59 to −56 |
| Core 1 raw range | −62 to −59 | −61 to −60 | −62 to −59 |
| Changes on core 0 / core 1 | 3 / 3 | 0 / 3 | 5 / 5 |
| Distinct pairs / distinct signed differences | 6 / 4 | 2 / 2 | 5 / 5 |
| Pair changes | 6 | 3 | 6 |
| Gaps between changes | 5 | 2 | 5 |
| Median gap | 5,033.7 ms | 5,003.1 ms | 5,025.0 ms |

All 1,671 reads returned two negative integers. None of the 12 within-run gaps between changes was one second or less. The medians resemble the log spacing, but the log check counted every entry, including repeats. The sweep median summarizes only two gaps. These timings cannot establish caching, radio refresh rate or movement latency.

At the requested pace, roughly 15 cycles would have taken place during 6A. Three changes cannot trace those cycles. One run per condition cannot establish that movement reduced variation or rule out a hand effect. Next, compare CoreWLAN polls and link-quality events at idle and with steady local traffic before testing height. Keep IOReport for comparison.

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

## Test freshness before height in a controlled run

1. On the MacBook, record the OS build, Wi-Fi firmware revision if visible, band, channel, width, lid angle and approximate router position. Keep the Mac connected normally. Use no administrator privileges, network scans or router changes.
2. As a pilot, request 1, 5 and 20 polls per second for 30 seconds each, first at idle, then with steady light traffic to the home router if it responds. Record link-quality events alongside polls. Repeat a timed hand sweep every five seconds. Keep trials with channel changes separate.
3. Report requested versus completed polls, median and 95th-percentile read duration, missing values, event counts and intervals between value changes. Identical readings can be fresh but quantized. Without source timestamps or counters, report freshness as unknown. A 20 Hz poll loop alone cannot establish 50 ms sensor updates.
4. At the lowest rate that preserves observed changes, randomize empty keyboard, stationary palm at 5 cm, stationary palm at 20 cm and arm movement beside the laptop. Use five rounds and score the middle two seconds of each three-second hold. If updates are too sparse, extend holds for the research test and flag the original timing target as unverified.
5. Freeze the decision rule before a second session. Compare whole holds, not adjacent samples from the same hold. Report misses and false positives by condition. If static separation repeats, proceed to the four-height and continuous control tests in the PRD. If only motion repeats, test direction separately. If no effect repeats, report the tested setup and limits.

If an N1 diagnostic export becomes available, inspect its field names and dimensions locally before writing a decoder. Keep raw diagnostics and packet captures private. The next decision depends on measured signal quality, not on whether the Mac negotiated Wi-Fi 7.
