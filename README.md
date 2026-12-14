# lhl-hackintosh-docs

The current research platform is a **Framework Laptop 13 Pro** featuring Intel's Panther Lake architecture.

**Platform:** Framework Laptop 13 Pro, Intel Panther Lake.

**Coverage:** Hardware bring-up and macOS Sequoia experiments through Attempt 271, December 14, 2026.

## Contents

- [Platform](#platform)
- [Current result and limits](#current-result-and-limits)
- [Research milestones](#research-milestones)
- [Documentation and evidence](#documentation-and-evidence)
- [Research priorities](#research-priorities)
- [Project scope](#project-scope)
- [License](#license)
- [Related repositories](#related-repositories)
- [Credits](#credits)

## Platform

| Component                    | Hardware                        |
| --- | --- |
| Laptop                       | Framework Laptop 13 Pro         |
| Processor                    | Intel Core Ultra X7 358H        |
| Integrated graphics          | Intel Arc B390 (Xe3)            |
| GPU PCI ID                   | `8086:B082`                     |
| Wireless                     | Intel BE211 Wi-Fi 7 (CNVio3)    |
| Installed experimental OS    | macOS Sequoia 15.8.3 (`24H241`) |
| Initial Recovery environment | macOS Sequoia 15.4.1            |
| Bootloader                   | OpenCore (external USB EFI)     |

This hardware is not officially supported by macOS. Significant compatibility work is required to initialize the operating system and its hardware drivers, along with most of my sanity.

## Current result and limits

**Research status: Experimental. Major WindowServer breakthrough on December 3, 2026 - the compositor now initializes the B390 and survives bounded trials. On December 4, its Metal rendering path was confirmed. On December 12, an isolated actual-runtime trace confirmed failed-bind dependency selection leading to device loss. A comparative-source synchronization correction passes isolated host tests, while deployed source correspondence and kernel lifetime guarantees remain unresolved. Visual corruption and device loss still prevent stable accelerated desktop qualification.**

| Component                       | Status                  | Notes                                                                                                                                                                                                                   |
| --- | --- | --- |
| OpenCore boot                   | Working                 | Boots Sequoia Recovery and the installed system                                                                                                                                                                         |
| macOS Recovery | Working | Recovery and Terminal work, including built-in Sequoia 15.8.3 Recovery used for rollback. |
| macOS installation              | Working                 | Sequoia 15.8.3 installed offline to a dedicated internal APFS partition                                                                                                                                                 |
| Installed desktop               | Working                 | Setup completed, desktop and System Settings reached                                                                                                                                                                    |
| CPU compatibility               | Partial                 | Boots with CPUID spoofing and custom ACPI, macOS reports an unknown CPU                                                                                                                                                 |
| Integrated graphics/display | Partial | Inherited firmware panel retained. WindowServer uses the Metal rendering path and display-pipe copies, but visual corruption and later device loss remain. |
| Internal keyboard               | Working                 | VoodooPS2                                                                                                                                                                                                               |
| Touchpad                        | Working                 | Gestures, scrolling, and Trackpad settings work                                                                                                                                                                         |
| USB controllers | Working in tested configuration | USBToolBox and an explicit map create all 12 XHCI and five TXHC ports. Connector types remain provisional, with other ports and Type-C orientation unverified. |
| External USB storage | Working in tested setup | The SD Expansion Card enumerates at 5 Gb/s and FILES is writable. Broader device coverage and sleep/wake remain unverified. |
| External USB mouse | Working on tested port | Logitech M330 receiver buttons, scrolling and reconnect work on top-right XHCI HS02. Six latest reconnects reached HID startup in 0.52-0.54 s with a scoped 350 ms reset window. |
| Native I²C touchpad             | Working                 | VoodooI2CHID and VoodooInput attach in polling mode for touch reports, appears to be reliable throughout experiments                                                                                                    |
| Wi-Fi | Partial | Safari HTTPS, hours-long open 2.4 GHz use and reconnect confirmed. Secured networks and other bands remain unresolved. |
| GPU acceleration | Experimental | Public Metal workloads pass. Actual WindowServer executes Metal rendering, but correct and stable accelerated desktop compositing remains unqualified. |
| Onboard audio | Working in tested functions | ALC285 microphone, speakers, wired headphones, volume/mute and automatic jack switching work, including across restarts. Extended stability and sleep/wake remain unverified. |
| Webcam | Enumerated | The internal webcam appears in USB and Camera inventories. Video capture has not been tested. |
| Bluetooth | Not yet verified | Installed-system functional testing pending. |
| Battery and charger reporting | Working in captured cold boot | SMCBatteryManager 1.3.8 publishes battery data and correctly reports AC/battery/AC transitions. Restart behavior and long-run accuracy remain unverified. |
| Sleep/wake and CPU power management | Not yet verified | Battery publication and lid events are confirmed. The boot framebuffer blocks full system sleep. CPU power efficiency remains unverified. |

These statuses may be hardware specific to this configuration or potentially even to this laptop only.

## Research milestones

- **Recovery and installation, Attempts 33-49:** Reached graphical Recovery, opened Terminal and installed Sequoia 15.8.3 on a dedicated APFS partition.
- **Native touchpad, Attempt 59:** Freed I2C5's interrupt from AppleHPET, enabling gestures, scrolling and Trackpad settings.
- **Wi-Fi internet, Attempts 100-101:** Loaded Safari HTTPS over BE211 on an open network, held the connection for hours and reconnected after an overnight lid close.
- **Audio and USB, Attempts 103-108:** Verified speakers, microphone, headphones, jack switching and the external mouse, with receiver reconnect reduced to about half a second.
- **GPU execution, Attempts 120-154:** Fixed the sleepable SRCU defect, initialized both GTs, verified all six engines and rendered an exact Vulkan checkerboard.
- **Metal and imported memory, Attempts 168-198:** Enabled IOSurface imports, visible private-device presentation and a short 2 GiB cumulative async test. Pending-work termination still required an engine reset.
- **Public Metal, Attempts 209-233:** Qualified certificate-scoped runtime loading, public discovery, compute, offscreen rendering and twelve visibly changing frames in strict Apple hosts.
- **WindowServer breakthrough, December 3, 2026, Attempts 238-252:** Verified panel copying, corrected compositor DRM transport and framebuffer backing, then kept WindowServer running through two 40-second trials. Identified the boot framebuffer's presentment-selection blocker and verified a subclass interface. Desktop acceleration remains unqualified.
- **Compositor Metal path, December 4, 2026, Attempts 253-261:** Booted a genuine inherited framebuffer, verified its presentation path and captured actual WindowServer Metal rendering with 609 successful display-pipe copies. Traced a later failure to host-import refusals, device loss and downstream encoder recursion. Visual correctness and stability remain unresolved.

- **Bind failure and source correction, Attempts 262-271:** Reproduced actual Mesa selecting an unsubmitted bind point after allocation refusal. A separate comparative-source correction passes 27 modeled cases, including native macOS tests. Kernel retirement and source-lineage audits retain their limits. No corrected production runtime is qualified.

The [attempt log](logs/attempt-log.md) retains every intermediate test and failure. The [graphics evidence](logs/graphics-evidence.md) separates application rendering from display and compositor qualification.

## Documentation and evidence

- [Attempt log](logs/attempt-log.md) - the complete first-person record through Attempt 271.
- [Technical findings](TECHNICAL-FINDINGS.md) - subsystem analysis, configurations and remaining limits.
- [Graphics evidence](logs/graphics-evidence.md) - rendering, memory, display and WindowServer results, with identities and capture digests.
- [USB and power evidence](logs/usb-power-evidence.md) - port mapping, reconnect and battery/lid findings.
- [Boot photographs](logs/boot-photos/) - original screen and hardware observations.

## Research priorities

1. **Graphics:** Investigate synchronization bookkeeping after refused host imports, while separately resolving working-set demand and visual corruption in the actual compositor path. Correct desktop rendering, native scanout and pending-work retirement remain open.
2. **Power:** Qualify battery reporting across restarts, full sleep/resume and CPU power efficiency.
3. **USB:** Test other ports, Type-C orientations and sleep/wake, and correct provisional connector metadata.
4. **Wireless (paused):** Extend BE211 support to secured networks, other bands and more reconnect scenarios.

## Project scope

This repository primarily contains research documentation, observations, and visual evidence.

It is **not currently a complete Hackintosh installation guide or a production-ready EFI distribution**. A public EFI release is not provided here as it is unknown how stable it is in its current form.

Experimental results may be hardware-specific, incomplete, or subject to revision as additional evidence becomes available.

## License

Original documentation and research materials are licensed under the [Creative Commons Attribution 4.0 International License](LICENSE), unless otherwise stated.

Third-party code, software, and other materials retain their respective licenses.

## Related repositories

- [lhl-be211-wireless](https://github.com/lems-hardware/lhl-be211-wireless) - experimental BE211 wireless driver and developer-preview documentation.
- [lhl-srcu-patch](https://github.com/lems-hardware/lhl-srcu-patch) - the standalone sleepable SRCU compatibility patch.
- [lhl-userptr-patch](https://github.com/lems-hardware/lhl-userptr-patch) - host-import and userptr ownership work, with source, artifacts and provenance.

## Credits

- [Acidanthera](https://github.com/acidanthera) for OpenCore, Lilu, VirtualSMC, VoodooPS2 and AppleALC. The ALC285 layout 66 profile is credited upstream to R-a-s-c-a-l in the [codec resources](https://github.com/acidanthera/AppleALC/blob/1.9.8/Resources/ALC285/Info.plist).
- [VoodooI2C contributors](https://github.com/VoodooI2C/VoodooI2C) and [VoodooInput contributors](https://github.com/acidanthera/VoodooInput) for the native touchpad stack.
- [OpenIntelWireless](https://github.com/OpenIntelWireless/itlwm) and [Ersiter's AirportItlwm-BE200 fork](https://github.com/Ersiter/AirportItlwm-BE200) for the wireless driver foundation. Intel supplies the firmware under its separate redistribution terms. My BE211 changes and build provenance are in [lhl-be211-wireless](https://github.com/lems-hardware/lhl-be211-wireless).
- [yangyishuo1124 / Mubai](https://github.com/yangyishuo1124/Mubai-s-Hackintosh-Logs/blob/5f0de92f42b3655d6539b91fe3a630b8262096f3/HARDWARE_FOLLOWUP_2026-11-13.md) for documenting the Panther Lake audio controller compatibility-ID experiment that informed Attempt 103. That record also cites [VedCloud's Meteor Lake work](https://github.com/VedCloud/Meteor-Lake-Xe-LPG-Metal-Graphics) as an earlier `51CA` compatibility reference. I retained my Framework's ALC285 layout and verified the result on this machine.
- [USBToolBox / Dhinak G. and contributors](https://github.com/USBToolBox/kext/tree/1.2.0) for runtime ACPI port-description bypass and map injection. The Framework map and reset-window experiment were derived from this machine's captures and exact installed kernel collection.
- lvs1974 and DebugEnhancer contributors for the tracing foundation, and usrsse2 and VirtualSMC contributors for SMCBatteryManager.
- [watchthelight](https://github.com/watchthelight-labs/WTLIntelGfx), [InSnh-Gd](https://github.com/InSnh-Gd/WTLIntelGfx) and [Mubai](https://github.com/yangyishuo1124/Mubai-s-Hackintosh-Logs) for the xe core, Panther Lake port and metadata-only diagnostics used in Attempts 114-129. NullMoth supplied the shared accelerator foundation, and [NVIDIA open-gpu-kernel-modules](https://github.com/NVIDIA/open-gpu-kernel-modules/tree/615.78.08) supplied required build headers. [cuadra8998 / MeowXE3](https://github.com/cuadra8998/MeowXE3), [ericek111 / NullMoth Xe3 VF work](https://github.com/ericek111/vibe-nullmoth-xe3-qemu), and their upstream contributors informed the comparison research. Their reported acceleration is not presented as a Framework result.
- [corpnewt / gibMacOS](https://github.com/corpnewt/gibMacOS), [MacKernelSDK](https://github.com/acidanthera/MacKernelSDK) and [cctools-port](https://github.com/tpoechtrager/cctools-port) for installer retrieval and build tooling. Apple and the upstream operating-system projects retain credit and rights for their software and driver sources.
- [cuadra8998 / MeowXE3 1.0.12](https://github.com/cuadra8998/MeowXE3) for the packaged Intel Vulkan ICD and libdrm used unchanged in the private userspace tests, together with the Mesa/ANV, Intel, libdrm and NullMoth port contributors. [Khronos](https://github.com/KhronosGroup) supplies the Vulkan headers, glslang and SPIR-V validation tools used by the test helpers. Those upstream projects retain their original licenses.
- Intel's [Linux Xe HMM implementation](https://github.com/torvalds/linux/blob/v6.14/drivers/gpu/drm/xe/xe_hmm.c) and [FreeBSD LinuxKPI](https://github.com/freebsd/freebsd-src/tree/main/sys/compat/linuxkpi) for mapping-lifecycle references. The host-import implementation was derived from the exact deployed core and verified on this Framework. NullMoth and the pinned WTL/MeowXE3 contributors supplied the Metal plugin foundation, with LLVM and Zstandard runtime components retaining their own notices.

[AMFIAnchor](https://github.com/b00t0x/AMFIAnchor) for the certificate-scoped image-admission foundation used in the later strict-host tests.
