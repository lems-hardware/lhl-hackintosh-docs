# USB and power evidence

**Platform:** Framework Laptop 13 Pro, macOS Sequoia 15.8.3 `24H241`, Darwin 24.6.0 and OpenCore DEBUG 1.0.8.

**Coverage:** Attempts 104-109, November 18-19, 2026. This report groups confirmed port, receiver and battery observations. The [attempt log](attempt-log.md) preserves the individual runs, and [technical findings](../TECHNICAL-FINDINGS.md) provide subsystem context. Raw captures remain private, with serial numbers, MAC addresses and unrelated registry data omitted. No Apple kernel collection or reconstructed driver binary is published here.

## Contents

- [Current result and limits](#current-result-and-limits)
- [USB mapping and enumeration](#usb-mapping-and-enumeration)
- [Receiver reconnect timing](#receiver-reconnect-timing)
- [Battery and charger reporting](#battery-and-charger-reporting)
- [Validation and evidence limits](#validation-and-evidence-limits)
- [Capture checksums](#capture-checksums)
- [Credits](#credits)

## Current Result and Limits

| Area | Confirmed evidence | Boundary |
| --- | --- | --- |
| USB mapping | Explicit map publishes all 12 XHCI and five TXHC ports. | Connector metadata, other physical ports and Type-C orientation need qualification. |
| External devices | SD storage enumerates at 5 Gb/s. Logitech M330 buttons, scrolling and reconnect work on top-right XHCI HS02. | Tested configuration, not broad USB compatibility. |
| Reconnect | Latest six captures reached HID startup in 0.52-0.54 s. | An earlier trial required one retry. Driver timestamps exclude physical insertion and first input. |
| Battery | SMCBatteryManager publishes one battery and adapter, with AC/battery/AC transitions. | Cold-boot capture, not restart reliability, capacity calibration or long-run accuracy. |
| Power management | Battery state changes are visible in the captured phases. | These results do not establish sleep/wake or CPU power efficiency. |

## USB Mapping and Enumeration

Attempts 104-105 identified missing port creation and added USBToolBox 1.2.0 with an explicit Framework map. All 17 ports published, the Logitech receiver worked, and the webcam and fingerprint device enumerated. Enumeration alone does not qualify webcam video or fingerprint operation. Storage and receiver tests exercised different device classes, so a working flash drive alone had not established HID support.

## Receiver Reconnect Timing

Time is measured from the driver connection-handler entry to successful HID event-driver startup, not from physical insertion or the first input report.

| Attempt | Prompted trial intervals | Null reset results | Notes |
| --- | --- | --- | --- |
| 106 | 0.248, 8.177, 8.189 s | 0, 6, 6 | Another unprompted cycle took 8.166 s with six null results. |
| 107 | 1.951, 0.502, 0.546 s | 1, 0, 0 | Minimum 350 ms window scoped to HS02 at 14200000. |
| 108 | 0.531, 0.542, 0.517, 0.529, 0.523, 0.540 s | 0 in all six | Same policy, with additional status tracing. The host trace limit was reached before trial 6, but reset/enumeration and HID logs continued. |

Attempt 108 human insertion-to-pointer marks ranged from 0.985 to 1.552 s and include reaction time. Successful captured host creation used status 0x1102. Zero failures in one six-trial run does not invalidate the occasional failure in Attempt 107 or establish general USB stability.

The scoped reset window improved the tested receiver path without establishing a general controller timing policy. Keep driver-relative startup timing separate from the manually observed insertion-to-pointer interval.

## Battery and Charger Reporting

### Captured AC/battery/AC transitions

| Phase | pmset | External power | Charging | Voltage |
| --- | --- | --- | --- | --- |
| Connected | 30%, AC Power | Yes | Yes | 15.742 V |
| Unplugged | 32%, Battery Power | No | No | 15.337 V |
| Reconnected | 33%, AC Power | Yes | Yes | 15.964 V |

SMCBatteryManager 1.3.8 found one battery and one adapter. Full capacity was 4514 mAh, design capacity 4640 mAh and cycle count 42. The withdrawn frozen-status report is not recorded as a confirmed defect. Driver source defines quick/normal polling of 1/60 seconds plus notifications. UI latency was not measured. Sleep/wake, CPU power efficiency and measurement accuracy were not established.

The percentage changed across the capture rather than remaining fixed. These phase observations establish charger-state publication, not the accuracy of the reported charge or capacity. A battery-service match, a visible UI percentage and completed system sleep are separate qualifications.

## Validation and Evidence Limits

All staged EFIs passed matching OpenCore 1.0.8 validation and file-reference checks. Mounted-file matches were recorded for Attempts 104-105, but were not independently captured for Attempts 106-109. Staging validation is distinct from proof of deployed bytes. Attempts 106-109 include explicit active-mode and successful hook/plugin evidence in the boot captures.

Battery polling intervals are source-defined behavior, while the actual UI response latency was not measured. No persistent power-setting change was requested by the battery collector. Restart behavior, charge-limit and full-charge boundaries, sleep/wake and long-run reporting require separate evidence.

## Capture Checksums

<details>
<summary>Expand original private capture digests</summary>

These SHA-256 values identify the private source captures used for the journal and technical report.

| Attempt | Archive | SHA-256 |
| --- | --- | --- |
| 104 | `attempt-104-20261118-151951-823.tgz` | `8e890125020c766d602657cfa82784ae5e5ead1f82fe709938045c0af2b0f099` |
| 105 | `attempt-105-20261118-224601-664.tgz` | `d138cda7f82f66faeaec00480dd80d36e04c40254e89a0d98a49980f35b37792` |
| 106 | `attempt-106-20261119-095529-725.tgz` | `d1b793dc8f2f7aa78571faf90299e6b1db844802e542126282be5658d23e30f7` |
| 107 | `attempt-107-20261119-101146-670.tgz` | `3d94e26e728b602548e3d3d58bdc5d1a39f5ff5dd0095cafdb28dfa416fba5b4` |
| 108 | `attempt-108-20261119-102959-755.tgz` | `619d23ba15a9547e6f1b89568f9aac30b457c2743d9e58c74a1b7766e9f5dd30` |
| 109 | `attempt-109-20261119-104839-669.tgz` | `2cee2e504cc2928524c8c525be96db561f7329c49e7e86f6d1525655a241c479` |

</details>

## Credits

[USBToolBox](https://github.com/USBToolBox/kext), Lilu and DebugEnhancer supplied the mapping and tracing foundations. VirtualSMC and SMCBatteryManager supplied battery publication. The Framework map and reset-window experiment were derived from this machine's captures and the exact installed kernel collection. See the [full credits and references](../TECHNICAL-FINDINGS.md#credits-and-references).
