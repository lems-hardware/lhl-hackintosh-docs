# Graphics evidence

**Platform:** Framework Laptop 13 Pro, Arc B390 `8086:B082` revision 04, macOS Sequoia 15.8.3 `24H241`, Darwin 24.6.0 and OpenCore DEBUG 1.0.8. Graphics, media and display IP are 30.00. The firmware framebuffer is 2880 by 1920 with a 22118400-byte allocation.

**Coverage:** Attempts 110-271, November 19-December 14, 2026. This report groups the evidence by the problem being tested. The [attempt log](attempt-log.md) preserves every run, including failed diagnostics. [Technical findings](../TECHNICAL-FINDINGS.md) explain the wider system investigation.

## Contents

- [Current result and limits](#current-result-and-limits)
- [GPU bring-up and accelerator attachment](#gpu-bring-up-and-accelerator-attachment)
- [Private Vulkan and Metal workloads](#private-vulkan-and-metal-workloads)
- [Memory ownership, asynchronous work and presentation](#memory-ownership-asynchronous-work-and-presentation)
- [Strict-host loading and public Metal](#strict-host-loading-and-public-metal)
- [Display timing and WindowServer](#display-timing-and-windowserver)
- [Synchronization correction and retirement](#synchronization-correction-and-retirement)
- [Build identities](#build-identities)
- [Detailed attempt index](#detailed-attempt-index)
- [Capture checksums](#capture-checksums)
- [Credits](#credits)

## Current result and limits

| Path | Confirmed evidence | Boundary |
| --- | --- | --- |
| GPU backend | Both GTs initialize, GuC runs, and six engines complete commands and GPU memory writes. | Initialization alone does not establish display acceleration. |
| Application rendering | Private Vulkan/Metal workloads and strict-host public Metal compute, exact offscreen output and twelve visibly changing presentation frames pass. | Bounded test applications, not general API compatibility or accelerated WindowServer. |
| Imported memory | Checked host imports, shared-surface IPC, native-task quotas and a short 2 GiB cumulative asynchronous run pass. | Pending-work termination required an engine reset in Attempt 198. General invalidation and extended stability remain open. |
| Display pipe | Attempt 258 matched all 147456 destination pixels through the inherited framebuffer. Actual WindowServer later completed 1074 head-4 copies in Attempt 263 with zero copy failures. | CPU copies to the firmware aperture, not native GPU scanout or independently checked output for every compositor frame. |
| WindowServer | Attempt 259 captured actual SkyLight/NVMTL Metal rendering and display-pipe presentation after the earlier bounded software trials. | Cursor trails, black regions and profile-shape defects remain. Later owner-budget import refusals, device loss and encoder recursion prevent stable accelerated desktop qualification. Actual Mesa failed-point selection was reproduced separately in Attempt 266. |
| Bind synchronization | Actual-runtime failed-point selection is confirmed in Attempt 266. The comparative-source correction passes 27 modeled cases, including native macOS qualification. | Exact deployed Mesa source and corrected native-runtime integration remain unqualified. Retirement models and static source-lineage checks do not establish deployed kernel quiescence. |
| Presentment selection | A genuine IONDRVFramebuffer subclass became sole boot-panel owner in Attempt 257 and was adopted as head 4 with vendor mask 16 in Attempt 258. | Inherited boot-panel operations, not native display modesetting or general runtime ABI qualification. |

A named-process public discovery result does not establish support for every application. A visible test window does not establish that WindowServer itself is accelerated. The current desktop still uses the firmware display path.

## GPU bring-up and accelerator attachment

### Initialization and SRCU, Attempts 110-130

The metadata candidate is 0x7c800000, spanning 5400 pages. Its PTE hash is 0xcb2cd07f1a70b5. Attempt 118 reports metadata-unchanged=1, pixel-verified=0 and post-bus result=1. The diagnostic text still says B0A0 because that upstream string was unchanged. The actual captured device is B082.

The stage-3 bus tree contains root0, pcib0, pci0, hostb0, vgapci0 and an unbound drmn0 child. The driver reports no IOMMU. It skips the generic stolen-memory probe with an older-than-gen11 message when B082 is absent from its classification tables. The independent GOP metadata probe found the candidate through MMIO. The later exact-binary review found xe using its newer GGC/DSM MMIO path, and Attempt 120 initialized without a generic classification patch. No blind B0A0 or older-generation identity substitution is justified by this message.

The exact installed system collection used in Attempt 113 has SHA-256 ad52d32857cefb2d6a8d6604f34953f5aac08db257fb5a709059f57b1dd0c974 and contains IOGraphicsFamily 599 UUID CA8B49BC-3655-312C-91AA-FB848251C78E. The MeowXE3 1.0.12 release core has 76 IOFramebuffer imports, all present there. This does not resolve their early availability to OpenCore or slot-level compatibility. MeowXE3's release Metal plugin targets macOS 26.0 minimum, so this package is not assumed to work on Sequoia.

The Attempt 119 stack was verified against all 16 XeGfx frames in the matching core. drm_dev_enter held drm_unplug_srcu while GGTT removal reached a fence wait. Its SRCU reader called ordinary RCU and pinned preemption, causing the blocking-with-preemption-disabled panic. Attempt 120 kept the core unchanged and added three exact-UUID/signature-checked Lilu routes for that DRM domain. Readers could sleep, while two reader epochs and serialized grace periods retained lifetime protection. Other domains used the original functions. This supports the diagnosis without qualifying general SRCU or hot-unplug behavior.

Attempt 120 reported two GTs, six engines, one MSI vector and GuC 70.72.1 running with submission enabled on both GTs. Attempt 121's six empty-batch fence completions had matching sequences and zero errors. Attempt 122's six distinct store values all matched CPU readback with zero errors. These writes used separate diagnostic allocations, not the panel buffer. Both tests finished idle with an empty environment, unchanged display metadata and a frame-counter advance of 12. The source and exact deployed store implementation differ, so stage 6 was reviewed from the binary rather than assumed from the older source.

Attempt 123 reused the exact Attempt 122 EFI and returned driver name xe, version 1.1.0 and description Intel Xe Graphics through command 0xc0406400. The native helper opened /dev/dri/renderD128, performed one VERSION ioctl and closed, with zero errors and exit status 0. It ran as root. The limited scan found IOAcceleratorFamily2 485.2 and IOGraphicsFamily 599, but no accelerator service in the queried classes or custom bundles in the scanned paths. Final display properties retained the stage-6 comparison, rather than a fresh hardware comparison after close.

Attempts 124-128 then established a 65536-byte WB buffer CPU roundtrip, VM/syncobj lifecycle, bind/unbind completion, width-1 render-queue execution and one checked GPU store. The private PPGTT store targeted VA 0x1000400 inside the buffer bound at 0x1000000, using PAT 2. Its initial 0xdeadbeef was replaced by 0x1280cafe, both guard words stayed zero and the five command dwords were unchanged. Queue BAN stayed zero and all explicit cleanup calls succeeded. The final properties retain the preceding stage-6 metadata check. This does not qualify general coherency, performance or graphics stability.

Attempt 129's source-built accelerator has SHA-256 445ac1eab9f471bb74c062b1411e83cd049a5f4e7b01894653cfdeae4d34ca6d and UUID D63BCE8E-236F-3178-BB25-D30D3502B8A1. It was built for a macOS 15.0 compile target without NM_TAHOE, with corrected named enums and no scheduled NVIDIA temperature reader on Intel. It was not loaded. OpenCore could not access the real graphics-family superclasses during early prelinking and rejected accelerator vtable patching with Invalid Parameter. The exact failed vtable is not identified. The core and SRCU route loaded, but the collector stopped at stage 0 with all results zero. Empty accelerator registry captures and the saved loaded-driver inventory corroborate the refusal. I reported all working.

At Attempt 129, Stage 7 remained untested because injection failed before initialization or claim. Its claim property alone is not an acceleration test. Later startup, attachment and Vulkan results are recorded below. The [technical findings](../TECHNICAL-FINDINGS.md#display-power-and-xe3-core-bring-up) explain the progression, and the [attempt journal](attempt-log.md) retains my observations and the initial missing-helper refusal.

I reported everything working after Attempt 117 and everything operational after Attempt 118. Both finished with running 0 and an empty environment. These are individual captured runs, not extended stability qualification. No installed graphics driver, kernel cache or internal boot configuration was modified by these EFI experiments. The older installed WTL 0.0.48 copy was not removed. Attempts 117-118 show it refused because the selected 0.0.47 build was already loaded.

### Collection loading and approval, Attempts 131-146

The standalone SRCU plugin preserved the verified GPU command path in Attempt 130. Attempts 131-135 isolated collection input selection, FAT32 ownership and diagnostic authentication failures. Attempts 136 and 138 successfully built uninstalled auxiliary collections against the exact installed BootKC and SystemKC, with Attempt 138 retaining all four existing entries plus XeGfxAccel 0.9. Attempt 137 preserved a verified copy of the original collection and confirmed matching dependency UUIDs. The installed collections remained unchanged. At that point runtime loading and stage-7 attachment were still unverified. Later captures below resolved attachment.

Attempt 130 loaded XeGfxSRCUFix UUID `478F6C94-E3F8-3280-9178-52D5822A10B6`. The Attempt 136 candidate SHA-256 is `5a0c8f980d41274ba206d1f9bc4c204e214f6806f18996527faabb46ea7b3ae6`. Attempt 138 candidate SHA-256 is `f8b0a6ff9a393c3d979238526563580964cb53462a23cfa675334afeefc1bfdf`. Both builds were uninstalled. Raw collection files and capture archives remain private.

Attempt 139 booted the Attempt 138 candidate and enumerated the accelerator UUID, but the start-only request returned 71. Attempt 140 confirmed original restoration and identified the missing bundle at the temporary build path. Attempt 141 showed that both the exact bundle and the linked entry were discoverable in explicit repository inspection. No startup was established.

Attempt 142 reproduced the normal approval prompt in two runs. The manager refused an automatic library rebuild pending user approval. Normal lookup found the experimental bundle, and both runs removed it and preserved the original collection hashes. Attempt 143 advanced to a system-generated collection UUID `CD497DA6-0EC5-D224-CD66-90579A5797F0`, SHA-256 `fc14f094735e82ba01778f2e2b8aca7f3d791f62c953c38f84bb2c03a7d3f0fc`, containing the expected accelerator UUID and three legacy entries. The daemon reported that a reboot was required. Separate diagnostic authentication errors persisted. The accelerator was never in the loaded inventory. Stage 0 remained idle.

After removal of the temporary bundle, my inventory showed a regenerated auxiliary collection UUID `5F92863E-7A74-89F9-95BC-3A030E33C5B7`, SHA-256 `adaf398a69e8f9c8c5bf3c51de58f3f8adf207cf7bc413aeb630096aba76eb52`. It contains all four original entries and the original executable UUIDs, with no accelerator. Attempt 144 subsequently verified its expected BootKC/SystemKC linkage and preserved the regenerated baseline. Its bytes still differ from the original backup. Recovery rollback copy and rename checks passed. Raw collections and approval logs remain private.

### Accelerator attachment, Attempts 147-149

Attempt 145 retained the verified accelerator at /Library/Extensions/XeGfxAccel.kext through normal approval and reboot. The resulting auxiliary collection has UUID 8BE70CE0-5B77-A3C0-321A-4A0BC4E254E5 and SHA-256 02bbdcf14c759091eb6805ca00e67e5abd41be704300a36c82093de605feccc2. It includes XeGfxAccel 0.9, both HighPoint drivers and AppleMobileDevice, with the expected collection linkage. My older installed Stage 2 core is omitted. The active core continues to come from EFI.

Attempt 146's explicit start-only request returned zero and loaded XeGfxAccel UUID D63BCE8E-236F-3178-BB25-D30D3502B8A1. The installed executable SHA-256 is 5a2c2711ceb77a5fb5dcadfe3d09cb0e19e8ae5971478ce65d77a19725af0056. This identifies the later installed artifact separately from the earlier Attempt 129 prelink candidate. Earlier manager lookup-table errors still appear, but did not prevent the explicit load.

Attempt 147 raised the manual ceiling to 7 while retaining automatic stage 0 and removed -nvoff. The old SRCU plugin rejected the new core UUID before any stage request. Attempt 148 added the exact core profile and retained independent header, offset and signature checks. Its rebuilt plugin UUID is AA00C4EA-0EC6-359F-9544-858415F15C1C. The collector passed stages 1-6, including the private userspace store, before requesting stage 7.

The final result array was [0, 1, 1, 1, 1, 1, 1, 1]. The core published its claim, NMXAccel started on B082, IOGraphicsAccelerator2::start returned 1 and all 32 user-client carriers became ready. The same accelerator remained registered, matched and active across ten samples. Attempt 149 opened client type 0x58474452, XGDR, and closed it successfully. The kernel independently logged client creation. No external method or ioctl was sent through that client in the open/close test.

## Private Vulkan and Metal workloads

### Vulkan transfer, compute and rendering, Attempts 150-154

Attempts 150-154 use the unchanged Attempt 148 EFI and unmodified libraries from MeowXE3 1.0.12, staged privately on FILES. The native helper preloads libdrm globally before loading the Intel ICD, preserving the original library install names. It calls the ICD interface directly and runs as my normal console user in a clean environment. These tests do not install a standard Vulkan loader or register a Metal plugin with macOS.

| Private library | SHA-256 |
| --- | --- |
| libdrm.2.dylib | 442f71fbd6d64a7f0cf36a4bb470a8dcd1288abaa15fdba49a576cac24893e82 |
| libvulkan_intel.dylib | 67954e43cb2b805ad6397b979c453bdedf5d5cb07a0302ae95917f2253e1f92f |

ICD interface negotiation succeeded at version 7. The driver enumerated one integrated Intel Arc B390 (PTL), 8086:b082, advertising API 1.4.363. That is an advertised property, not conformance certification. Attempt 151 reported three queue families with one queue each, selected family 0 and created a logical device with no optional features or extensions.

Attempt 152 allocated a 4096-byte buffer using host-visible coherent memory type 1, initialized a sentinel, submitted vkCmdFillBuffer and applied a transfer-to-host barrier. The five-second fence wait succeeded. All 1024 words matched 0x1280cafe. Attempt 153 created a compute shader and dispatched 16 workgroups of 64 threads. All 1024 words matched 0x1280cafe XOR (i multiplied by 0x01010101), with unsigned 32-bit arithmetic. The saved index 0, 1 and 1023 values were 0x1280cafe, 0x1381cbff and 0x1183c801.

Attempt 154 created a 64x64 optimal-tiled RGBA8 image and a vertex/fragment graphics pipeline. A red clear was replaced by the full-image checkerboard draw. Submission, fence completion and image-to-buffer copy succeeded, and all 4096 RGBA pixels matched, including opaque alpha. The helper saved the returned RGB bytes as a PPM. Independent parsing confirmed every RGB pixel and exactly 2048 green and 2048 magenta pixels. PPM does not retain alpha, so its alpha evidence comes from the helper's full RGBA comparison.

Explicit resource, device and instance cleanup completed in these successful runs. NMXAccel remained active, the core ended idle at stage 7 with an empty environment, installed collection hashes stayed unchanged and I reported display/input working. These are bounded workloads in captured runs, not arbitrary-shader, full-API, repeated-use or long-duration qualification. Those Vulkan captures did not test a display surface, swapchain, presentation, Metal or accelerated WindowServer. The firmware display remains in use.

### Offscreen rendering artifact

<img src="graphics-artifacts/attempt-154-render.png" alt="Attempt 154 GPU checkerboard readback" width="288" height="288">

This PNG is a lossless conversion of the actual 64x64 GPU readback saved in Attempt 154. It is not a CPU-generated reference image or a desktop screenshot. The original PPM SHA-256 is fbd1c466141bce0c727bf3e515fdbc5d02291f2f1e3932ca5ea3811a3e97b5ce. The private capture includes the original PPM, verification output and independent analysis.

### Metal and IOSurface import, Attempts 155-168

Attempts 157-162 used a source-built private NVMTLDriver targeting Sequoia. The plugin has SHA-256 cc873490b968d2213ed36bf8916721af6767469bcb89378cbd267f1ec16439d2 and UUID 5DEB2270-A748-3E2C-8650-2AF107B95BDE. Compiler-runtime components were preserved from the same original release archive. The plugin was loaded only in the helper process, not advertised globally. Transfer, source-compiled compute and offscreen graphics each passed their independent output/guard checks.

The IOSurface import failure was traced to the exact core's unsupported HMM population stub. Temporary wiring and SG/DMA probes qualified the real memory and helper ABI before the final implementation. The successful mapping plugin in Attempt 168 is XeGfxUserptrTrace 0.4.0, UUID 18B1BD0A-D6E7-3CC0-95F9-FBF84DC48A32. It retains page/SG/DMA ownership and writes only the binary-verified SG pointer and notifier sequence, with separate unmap and final-free paths.

The renderer imported 16384 bytes across four pages with host import enabled. HMM and all 20 logged binds returned zero. All 4096 texture pixels, 512 guard bytes and CPU-visible surface bytes matched. The saved BGRA surface and PPM were independently verified as exactly 2048 red and 2048 cyan pixels. The helper and separate CPU preview exited zero. DMA unmap and SG free returned, and USERPTR_FREED reported released=4 active=0 within the five-second cleanup snapshot. The collector's manual-results field was blank, but I confirmed alongside the archive that it worked and everything remained working.

At Attempt 168, the implementation was limited to 64 pages per mapping and 16 simultaneous mappings on the exact tested core. The runtime's private render image is copied into imported surface memory. This is not native cross-process image sharing or direct presentation. Larger imports and concurrency were tested later. General invalidation semantics and long-term stability remain unqualified. Installed collection hashes remained unchanged.

### Host-import rendering artifact

<img src="graphics-artifacts/attempt-168-render.png" alt="Attempt 168 verified IOSurface output" width="288" height="288">

Actual RGB readback from the successful host-import run, enlarged with nearest-neighbor scaling. This image and the separate AppKit CPU preview are evidence of checked output, not accelerated WindowServer.

## Memory ownership, asynchronous work and presentation

### Async lifetime and ungated stress, Attempts 169-180

The [technical findings](../TECHNICAL-FINDINGS.md#attempts-169-174---asynchronous-lifetime-controls-and-logging-latency) explain the control experiments, exact-core handoff race and verifier-lifetime correction. The [journal](attempt-log.md) preserves the original first-person entries through Attempt 240. The original timeouts and corrected harness failures remain in the log. These are bounded captures rather than qualification of every workload.

Attempt 180 checked all 802 job outputs and guards, then retired every resource. A separate reference reproduced all saved job hashes. Successful raw outputs were not archived. The exact 2 GiB total was cumulative over about 4.253 seconds, with peak useful payload 80756736 bytes. Kernel import accounting ended at zero after 360 mapping frees and 9884 page releases. The configured successful-bind trace logged only its 256-call prefix.

### Private-device presentation, Attempt 181

Attempt 181 separately confirmed that ordinary Metal discovery returned nil/zero devices. Explicit private-device loading nevertheless produced a visible twelve-frame CAMetalLayer window without a CPU preview fallback. All GPU completions, presented callbacks and worker returns passed. Both imported drawable mappings were freed with thirty-two page holds released. All presented timestamps were zero. Visibility was manually observed, without automated drawable pixel readback, and system-wide graphics acceleration remains unverified.

### Expanded imports and completed-work exit, Attempts 182-185

Attempt 182 signed the FILES bundle, but its inventory loop overwrote the prepared-path variable. The helper exited before attempting driver loading. Attempt 183 corrected the path and passed NSBundle load, exact class, initializer-selector and implementation-image checks with exit zero. Normal Objective-C class-load routines ran, but the helper did not initialize a device. Ordinary Metal discovery still returned nil and zero devices. Neither attempt installed or advertised a bundle.

Attempt 184 loaded XeGfxUserptrTrace 0.6.0, UUID FBC73E09-EF26-32D2-A22E-0EE089A4D277, with executable SHA-256 e01c7753ec52e65eed7a5faca3cf5e646d95e02a314f4abde24c645c8970a9e0. Its plugin-owned flat SG tables and admission budgets exceeded the old import and record limits. All 39 imports passed, including 5402 pages with 22118400 useful bytes plus 8192 guard bytes. A separate small-buffer group reached 32 kernel mappings. Every mapping was freed and all 6928 page holds released. The helper checked 28057600 useful bytes per direction and 319488 guard bytes.

Attempt 185 retained that exact EFI. Two processes each held sixteen mappings, with 32 active in total. A third process exited with sixteen live imports after its GPU commands completed. Kernel accounting returned to zero before a recovery client published four imports. All 52 mappings freed 208 page holds, with zero-active boundaries after phases of 32, 16 and 4 frees. All data/guards and 138 logged binds passed. The helper checked 425984 useful bytes per direction and 425984 guards.

Both memory captures ended with the core idle, NMXAccel active, matching before/after collection hashes and the manual note all working. Successful raw GPU buffers were not archived, so independent analysis checks saved reports and kernel accounting rather than rereading all outputs.

### Shared ownership, quotas and pending-work exit, Attempts 186-198

I qualified shared IOSurface IPC and broker retirement, per-owner and global byte/record limits, and allocation-failure unwind and retry. A compatibility-task alias initially merged independent owners. Native-task accounting corrected that defect before the global budget tests passed.

Attempt 198 terminated a process with GPU work pending. Accounting and a later GPU store recovered, but the kernel reported an engine reset and timeout diagnostics. That result does not qualify clean pending-work retirement. Completed-work process exit, allocation failure and pending-work cancellation are separate lifetime cases.

See the [detailed attempt index](#detailed-attempt-index) for the individual failures and bounds, and [technical findings](../TECHNICAL-FINDINGS.md#shared-memory-qualification-and-native-metal-integration) for the ownership analysis.

## Strict-host loading and public Metal

### First public discovery and failed compositor trial, Attempts 199-200

Attempt 199 obtained the B390 through the public default-device and enumeration APIs for a named process and passed GPU fill/copy. Attempt 200 registered a real head-4 display pipe but restarting WindowServer ended in a userspace-watchdog kernel panic, with zero confirmed transactions or frame copies. Later analysis identified rejection of the non-platform plugin in that host.

The [journal](attempt-log.md) contains the exact recorded wording. Attempt 200 uses capture attempt-200-20261129-135730.tgz and Kernel-2026-11-29-140332.panic. Original SHA-256 digests are recorded in [attempt-200-evidence.json](graphics-artifacts/attempt-200-evidence.json). The later-boot collector reset-free flag does not qualify the failed boot.

### Certificate-scoped loading and Vulkan, Attempts 201-218

Attempts 201-205 isolated WindowServer's platform-plugin loading rejection and removed a secondary JXA error-inspection crash from the diagnostic. Attempts 206-208 showed why SDK metadata affected signature registration without granting platform trust. Attempt 209 qualified a single project certificate anchor with an intact positive and unrelated/damaged negatives. Attempts 210-214 qualified signed actual-runtime copies and exact dependencies, including the documented copied Mesa libdrm pathname relocation.

Attempts 215-218 then qualified minimal instance creation, B390 discovery, logical-device/queue creation and one guarded transfer in strict Apple hosts. Attempt 218 independently verified all 4096 archived readback bytes, including 3968 payload bytes and two 64-byte guards, after successful fence completion. All fifty-six lifecycle checkpoints and cleanup passed. Its 626 file hashes and 158 commands verified, with controls, installed assets, kernel collections and desktop continuity preserved. Metal publication and AGDC stayed off.

These captures established strict-host image admission and Vulkan transfer. Shader and Metal qualification followed in the application tests below, without qualifying WindowServer. Attempt 198's reset during pending-work termination remains unresolved.

### Public discovery and application workloads, Attempts 219-233

I extended the certificate-scoped route from a Vulkan transfer to compute and offscreen rendering, then Metal construction, blit, source compute, rendering and small-window presentation. Attempt 224 stopped at a cache-dependent dependency-mapping expectation before the new rendering workload. The corrected check allowed rendering in 225 and presentation in 226. These remain bounded application tests, not API conformance or desktop acceleration.

I then qualified a signed installed-layout runtime candidate using temporary same-filesystem root exchanges with the original objects preserved. Attempts 228-230 exposed candidate restriction-bit changes and a stale transaction namespace in the collector. I retained those failed diagnostics in the journal. Attempt 231 passed both public discovery APIs with a denied-process control. Attempt 232 passed a public-device buffer fill. Attempt 233 passed source compute with all 992 output words and guards matched, offscreen rendering with all 4096 pixels and guards matched, and twelve visibly changing CAMetalLayer frames. The workload processes obtained their device through MTLCreateSystemDefaultDevice, retained strict host validation flags, and used no private constructor, private plugin load or environment override in the public branch. Original runtime restoration passed and WindowServer retained PID 161.

## Display timing and WindowServer

### Timing, protected Recovery and one copy, Attempts 234-238

I measured the fallback framebuffer as 2880 by 1920 with a reported refresh rate of zero and IOFB0Hz. Those interface values do not establish the physical panel's active refresh. The validated panel EDID supports a 60 Hz detailed timing at 370.82 MHz with totals 3040 by 2033. The selected timing is EDID-supported rather than a measurement of firmware scanout.

After launcher, Recovery-runtime and early graphics-dependency failures, Attempt 236 passed protected original restoration in a separate Recovery boot and registered head 4. A Lilu timing companion routed replies through the existing installed AGDC rather than adding its unavailable early BootKC dependency. Attempt 237 exposed a capture-path assumption: the existing crop diagnostic was inside the vblank-enabled branch, while the test deliberately disabled vblank. Attempt 238 added a separate default-off companion that invokes the existing capture after the single successful copy without enabling vblank or flips.

Attempt 238 passed backend stages 2-7, actual guarded timing replies, transaction completion, full source/padding integrity and exactly one head-4 copy. I independently matched all 147456 pixels in the 384 by 384 destination capture. There were zero copy failures, empty transactions, skips or flips, and WindowServer stayed PID 161. This proves one CPU framebuffer-copy and readback path. It does not prove GPU-rendered scanout, working display timestamps or accelerated WindowServer.

### Fresh compositor and repeated abort, Attempts 239-240

Attempt 239 sent one SIGTERM but all saved samples retained original WindowServer PID 161, with no project images or submitted frames. Recovery restored all 23 original content and stable metadata entries. Cleanup initially refused seven private objects that inherited gid 80 from their parent. A scoped repair changed only their group and completed cleanup. Attempt 240 explicitly assigned root:wheel before creating support files and used one SIGKILL to the verified original PID, following the earlier restart distinction from Attempt 200.

This time a fresh WindowServer loaded NVMTL, Mesa and libdrm. Its logs show direct renderD128 write/ioctl access denied by the sandbox, followed by a fallback client request of 0x4e4d5844 (NMXD). The kernel reports an unknown context type and family result 0xe00002c2. libdrm reports IOServiceOpen 0xe00002c7, then Vulkan enumerates zero physical devices and NVMTL declines to become the Metal device. The local SDK identifies 0xe00002c7 as unsupported. The preserved accelerator source handles a different custom DRM type, 0x58474452 (XGDR). That identified the interface mismatch investigated and corrected below. The log category named sandbox does not make every returned error a privilege failure.

All ten supplied WindowServer reports abort through __assert_rtn in CoreDisplay_CreateDisplayForCGXDisplayDevice at image offset 292206. The first four contain project images. Later six have the same assertion without those images after admission closure, while boot-local display registration remains active. That is not a fresh default-off control, and neither the exact assertion condition nor a complete causal fix is established. The one-second observer missed later short-lived compositor processes, so its single replacement PID understates the restart loop.

The K5 link and capability counters reached 11 each, but pipe submissions, head-4 copies, captures and flips stayed zero. The worker closed admission and withdrew publication without a second explicit signal or live runtime restoration. No kernel panic was reported. Built-in Recovery restored all three original runtime roots, with 23 independently matched original content/stable metadata entries including inodes. Fresh normal-boot cleanup passed all ten commands and removed the exact temporary jobs/support. The journal is restored with no pending marker. Accelerated WindowServer remains unqualified.

### Owned-descriptor transport and discovery, Attempts 241-246

I first verified the deployed XGDR contract rather than changing the client type alone. It carries three scalar inputs - the caller-owned descriptor minor, ioctl command and caller pointer - and one scalar driver-errno output. Both the console account and an isolated restricted account returned xe 1.1.0 with intact guards. Direct ioctls were denied in the restricted control, the old NMXD request remained rejected, and the wrong one-scalar request shape failed. That isolated account models selected restrictions, not the complete WindowServer sandbox.

The source-built libdrm adapter passed VERSION, but Mesa still found no devices in Attempt 243. Attempt 244 traced that earlier failure to device-node classification: the opened clone descriptor returned the correct B390 PCI metadata while the original classification rejected it before reaching that transport. Attempt 245 corrected clone-aware discovery and passed B390 enumeration, logical-device/queue creation, a 4096-byte GPU fill, fence completion and full readback of all 1024 words plus guards in both accounts. Attempt 246 repeated discovery and fill in the strict Apple host using the signed corrected library. The unrelated-certificate and damaged-image controls remained rejected, and the host validation flags were retained.

### December 3, 2026 - WindowServer breakthrough, Attempts 247-249

The corrected library then worked inside actual WindowServer. Attempt 247 enumerated the Arc B390, initialized Vulkan, created a render pipeline and completed SkyLight initialization. It advanced beyond the zero-device failure, then crashed in the software composition path with a null CPU fill destination. The kernel had logged a null aperture descriptor and failed CPU-access lock. Exact accelerator disassembly showed that registration level 3 left the descriptor gate closed, while level 4 enabled the existing backed-descriptor route.

Attempt 248 changed only registration from level 3 to 4. Replacement WindowServer PID 1335 survived all 34 samples of the 40-second observation with no captured crash. The interface appeared, but I observed severe keyboard/mouse lag and diamond-shaped profile-image corners. Attempt 249 retained that graphics configuration and replacement PID 1410 survived another complete 40-second observation. Both trials finished admission withdrawal, independent Recovery restoration and fresh-boot cleanup. These are bounded compositor-survival results, not extended stability or correct accelerated desktop qualification.

Attempt 249 also separated legacy panel copies from display-pipe transactions. Final counters recorded 625 CPU copies averaging 2.68 ms, with a 20.687 ms maximum and 627 skipped self-copies. During the 2.522-second sample envelope, 59 copies added 173675 microseconds, averaging 2.94 ms each. This measures copy cost, not CPU utilization, frame rate or the primary cause of the lag. The WindowServer sample directly showed CompositorSW and QuartzCore software scan conversion, texture sampling and rasterization. The instrumented display-pipe transaction path remained at zero. The 498 unsupported CoreDisplay copy-forward operations were separate from the legacy flip fallback.

### Presentment selection and inherited framebuffer ABI, Attempts 250-252

I next captured the exact Sequoia CoreDisplay image in a disposable process without calling its presentment decision or reading WindowServer memory. Attempt 250 recovered the decision and initializer. Attempt 251 decoded all 1265 constant strings and resolved 754 of 765 import records, including the calls that identify the classifier. CoreDisplay uses IOObjectCopyClass and searches the actual framebuffer class for Intel, AMD, AppleParavirt or NVDA. Unknown classes receive bit 1, which the initializer then removes. The decision requires a nonzero vendor mask and every detected vendor enabled.

Our sole recorded framebuffer is IONDRVFramebuffer named .Display_boot. It matches none of those vendor strings, leaving a zero mask that the recovered decision rejects. This is a concrete selection blocker for that captured topology, not a read of WindowServer's mutable decision state or proof that a cosmetic class/property change would implement presentation. The selection function was neither called nor patched, and the helper's own uninitialized globals are not compositor state.

Attempt 252 checked whether a genuine subclass could retain Apple's working boot-panel implementation. After two collector stops at absent standalone driver files, the final capture passed all 13 commands. The current SystemKC matched the preserved bytes, and its IONDRVSupport/IOGraphicsFamily UUIDs matched the loaded drivers. The native specimen compiled against macOS 26.2 SDK headers with a macOS 15.0 deployment minimum. Parent and subclass sizes were both 768 bytes, matching the installed parent. Independent static analysis matched all 391 inherited virtual-method slots examined, with all 417 imports externally defined in the preserved collections. The actual matching path remained display on IOPCIDevice, score 20000, in the IOFramebuffer category.

Attempts 250-252 kept WindowServer PID 161 and all checked graphics controls off. At that point the class-size and slot results supported an inherited framebuffer candidate, but no linked subclass had been loaded or booted. Early EFI injection still lacks the SystemKC superclass information, as the earlier dependency investigation established. The following experiments qualified matching, exclusive ownership, panel initialization and bounded presentation. The NVMTL visual-correctness lead remains a separate issue.

### Inherited boot-panel ownership and presentation, Attempts 253-258

I linked a genuine LHLIntelBootFramebuffer subclass against the exact installed collections, retaining Apple's IONDRVFramebuffer implementation rather than changing a registry name. Attempts 253-255 qualified linking, the final installed bundle path and a private APFS transaction rehearsal. The candidate preserved the existing collection members and BootKC/SystemKC dependencies. These preparatory runs did not load it or replace the installed collection.

Attempt 256 qualified both replacement and in-place-overwrite restoration paths on a private APFS image, with deliberate refusals for unknown collection content, changed bundle content and a populated ACL. The matching Recovery helper then verified the real target and backup read-only. Normal macOS installation and approval produced a six-member auxiliary collection. On its default-off boot the subclass declined its probe, leaving Apple’s framebuffer as sole owner. Display and input behaved normally. The actual installed framebuffer restoration has not been exercised in Recovery, so the private-image rehearsal and real read-only verification must remain distinct.

Attempt 257 enabled only the framebuffer opt-in. The genuine subclass completed inherited startup and became the sole .Display_boot owner, retaining the 22118400-byte aperture. The staged EFI passed OpenCore 1.0.8 validation, 97 file hashes and 69 file references, with a separate default-off rollback. Display, keyboard and touchpad remained normal. Attempt 258 then enabled the existing GPU backend and retained this owner as head 4, with vendor mask 16 and registration/pipe masks 16. A single patterned IOSurface completed the presentation path and all 147456 independently captured destination pixels matched. Timing replies described 2880 by 1920 at 60 Hz, not a measured physical clock or hardware modeset. The pattern appeared and input stayed responsive. This is inherited firmware-aperture ownership and CPU presentation, not native GPU scanout.

### December 4, 2026 - WindowServer Metal rendering and failure isolation, Attempts 259-261

Keeping the previously tested signed runtime, Attempt 259 restarted actual WindowServer with the inherited framebuffer. CoreDisplay reported `woke on GPU: Intel`. The measured compositor survived its roughly 40-second observation, and its sample entered SkyLight MetalContext update/commit/wait, NVMTL render encoding, indexed draws, Vulkan descriptor binding and texture allocation. The display pipe recorded 609 successful head-4 copies and no copy failures, while the legacy software-swap copy counter stayed zero. These are presentation-copy counts, not 609 independently verified GPU frames. I observed smoother pointer movement and a desktop wallpaper, alongside cursor trails, leftover pixels, black regions around the login clock and diamond-shaped profile corners. Actual compositor Metal execution is established, but correct or stable accelerated desktop output is not.

Two separately supplied crash reports showed that the successful observation did not cover the whole session. The measured compositor later faulted at a stack guard, with 254 RenderEncoder and 254 SetScissor frames alternating. A later compositor aborted in CoreDisplay after admission closed. Built-in Recovery restored all three original runtime roots, and fresh-boot cleanup passed. That runtime rollback does not establish that the separately installed framebuffer collection was restored.

Attempt 260 examined exact SkyLight code and the retained logs without activating graphics or reading WindowServer memory. Eight host-import refusals preceded a queue submission returning -4, VK_ERROR_DEVICE_LOST. The backend disabled itself, SkyLight received completion error 0x1, and later command-buffer creation returned nil. Exact code stores the nil render-encoder result, restores scissor state, then re-enters encoder creation, explaining the downstream recursion. The first import refusal predates the earliest inferred admission closure, so withdrawal cannot explain every refusal. The evidence does not establish why imports failed or whether they caused the device loss. The original allocation result and underlying DRM/IOKit error were not captured.

Attempt 261 therefore added a failure-only libdrm observer while preserving transport routing, retries and returned errno. Twelve local cases passed. The native ad hoc library and isolated invalid-descriptor probe built successfully, retained their exports and emitted the expected EBADF event without opening the GPU. After correcting a collector parser for an exact clock-warning prefix, a same-build recheck completed all 11 commands. The log sender UUID matched the original library, WindowServer stayed unchanged and all six controls stayed off. This qualifies the isolated observer only. Project-certificate signing, strict-host qualification and observation of the real compositor failure remain pending.

### Refused imports and missing bind dependencies, Attempts 262-266

Attempt 262 signed the exact DRM observer with the project certificate and qualified it in the strict Apple host. All 86 commands passed. The negative controls remained rejected, the host kept its validation flags, and the full 1024-word guarded GPU fill matched. Successful discovery still produced query errors 22, 19 and 22. Those events were not workload failures. Invalid-descriptor logging preserved EBADF and the exact sender identity.

Attempt 263 first stopped before activation because independently launched CLT Python 3.9.6 processes compared process-relative monotonic timestamps. Native clock probes reproduced the reference mismatch. Shared deadlines were corrected to use explicit system-wide CLOCK_MONOTONIC, without extending the guard timeout. The corrected five-minute compositor trial reached the login screen and then the desktop. I briefly moved the pointer before the desktop froze. Login retained cursor trails, the diamond profile image and the black clock region, while persistent trails were not observed in the brief desktop interval.

All 111 trial commands returned zero, but the compositor replaced itself after 57.35 seconds and the requested observation did not complete. The pipe counted 1074 successful CPU copies. Six VM_BINDs reached the driver through IOKit and returned ENOMEM before admission closed. Kernel diagnostics identify the native owner's 128 MiB userptr budget. At the first refusal, 132927488 bytes were live and the next request exceeded that limit by 94208 bytes. A later EXEC returned EINVAL, NVMTL reported device loss and downstream command-buffer refusals followed. The supplied crash report belongs to a later CoreDisplay abort after closure, so the measured compositor's stack is missing. Recovery restored all three original roots with all 23 saved native snapshots matching, and cleanup passed all ten commands.

Independent allocation-ledger reconstruction reconciled all saved admissions and releases. Six framebuffer-sized allocations were live at the first refusal, but equal size does not identify their surfaces. Global records and bytes reached zero before the replacement process imported anything. This rules out counter drift and permanent old-process retention in that capture, without deciding whether allocations could retire earlier within the original process.

Attempt 264 isolated the dependency behavior using two 4 KiB pages, a real task-scoped slot-allocation refusal and sync-only EXEC. Point 1 completed before and after refusal. Missing point 2 returned EINVAL. A successful retry at point 3 completed on the same VM and queue. Both imports were released and all 64 commands passed, with WindowServer unchanged. This test chose its own points rather than exercising Mesa allocation.

Attempt 265 then reviewed the exact deployed image against comparative upstream source pinned at 5074524788af6f390ce02f0f154f48a64104e70a. The source reserves a point before VM_BIND, unlocks without conditional publication and reads the last reserved point for later execution. Native execution of seven extracted unchanged functions reproduced failed-point selection through 26 modeled events, including both deterministic reader/retry orderings. The simulated backend supplied the missing-point error. The image embeds git-1e7a745f27, whose exact source remains unresolved. Comparative-source results do not qualify that deployed revision.

Attempt 266 closed the actual-runtime selection gap in a disposable process using the exact copied Mesa image. After A completed at timeline point 12, importing B reserved point 13 and the kernel refused it with ENOMEM. B returned VK_ERROR_OUT_OF_HOST_MEMORY with no memory handle. Resubmitting only valid A retained the same queue, batch address and binary output descriptor, but Mesa selected WAIT 13. No successful covering bind intervened. The real EXEC returned EINVAL and Vulkan QueueSubmit returned VK_ERROR_DEVICE_LOST. All 74 commands passed and all 86 boundary events were independently reviewed. This confirms the sequence in the actual runtime under the tested direct ioctl route.

The fault child retained backing until process exit to avoid the unmodified teardown wait. Both imported A pages across the two children were released, final allocation and task-reference counters were zero, and no new reset, timeout or hang marker appeared in the intact kernel interval. WindowServer remained PID 161 and controls ended at zero. The installed original Mesa, protected restoration state, quotas, framebuffer, kernel and security settings were retained. A prior collector identity refusal remains integrated into the same attempt.

The actual-runtime reproduction used a slot-allocation failure through direct ioctl. The compositor used an owner-budget refusal through XGDR. Its original descriptors remain unavailable. No production correction was made. Allocation lifetime, pending-work retirement, visual corruption and native scanout remain separate qualification boundaries.

## Synchronization correction and retirement

### Reserved and accepted dependencies, Attempts 267-268

The correction was developed separately from installed components in pinned comparative Mesa 5074524788af6f390ce02f0f154f48a64104e70a. The actual examined runtime embeds git-1e7a745f27, whose full source remains unresolved. The candidate is source-level work, not a qualified replacement dylib.

Attempt 267 separates reservation from accepted dependency publication under the existing mutex. Valid A no longer selects refused B's missing point. Nineteen of 22 modeled cases qualified, with out-of-order queues, actual retirement and counter exhaustion explicitly unresolved. The native capture completed all 94 commands and 88 case executions with matched identities and the same limits.

Attempt 268 adds an explicit predecessor wait before a new accepted signal and refuses reservation at UINT64_MAX without wrapping. All four audited producers preserve their result conventions, including positive performance descriptors and metrics temporary-sync cleanup. Actual unchanged comparative Mesa cleanup functions run against retained-reference and deliberately broken-reference models. All 27 new-candidate contracts pass, while the earlier candidate reproduces the ordering and wrap failures. Native macOS completed 114 commands and 108 executions, with 54 declared inputs, 57 staged files and 1646 paired calls independently checked. Both compiler names identify Apple Clang 17, one native compiler implementation. Local instrumented runs are separate evidence and disabled leak detection only in their subprocesses.

### Release preconditions and static callers, Attempts 269-270

The retained Trace 0.6.3 free hook releases pages when called and has no independent completion check. Attempt 269 combines unchanged retained release helpers and comparative core destruction functions with simulated fences, callbacks, workqueues and page holds. Native macOS completed 28 commands and 24 executions covering all twelve expected outcomes. Independent review checked 300 ordered events. Deferred work, release ordering, duplicate free and partial-construction cleanup match the models. Cases 6-8 deliberately violate caller assumptions and detect early release. They are synthetic negatives, not live kernel fault reproductions.

Attempt 270 statically enumerated three direct VMA-destroy calls, five unlocked-wrapper calls and seven VM-close call sites in the retained core. Successful bind processing passes its returned fence. VM close and the unlocked wrapper explicitly use NULL fences. GuC kill queues work, with finalization and VM-reference release continuing asynchronously. The reviewed locks do not explicitly wait for hardware completion. These facts identify the required caller-quiescence proof without establishing that a deployed early-release fault occurs. Error-signaled hardware fences and partial-acceptance paths retain separate qualification limits. The retained callback routine has no ENOMEM path, narrowing the earlier injected error control to a synthetic condition. Twenty-three static predicates corroborate the saved instructions and direct caller inventory, not whole-program concurrency correctness.

### Published-artifact continuity, Attempt 271

The archived original matches Git blob 83f6ebb55f8e8f7341ec6591aad8aaeae27e940f from Mubai revision 180a42fafd1e1b8116bdc1f0312dec54be3812c5. Its pinned recipe identifies the WTL fork and Linux/drm-kmod/FreeBSD inputs. Sixteen selected lifecycle bodies, addresses and lengths match the retained core byte for byte.

The native copied-file audit completed three successful commands with empty stderr. All eighteen declared inputs match staging, sixteen returned non-binary inputs match their snapshots and eleven fetched files match pinned Git blob identities. Native symbols confirm the sixteen addresses, and load headers and UUID inspection agree with the retained core. The returned analysis exactly matches the local comparison. The two copied binaries were not archived in the return, so their declared identities and function hashes were checked against retained workspace copies rather than independently returned binary bytes.

The source timeout handler contains a scheduling-disable wait before error signaling on covered paths. Final CPU-file-reference release is a different guarantee from GPU completion. A recipe, textual anchors and selected-code continuity do not establish all generated source or every cancellation/reset branch. No patch, build, GPU access, installed-runtime exchange or WindowServer action occurred in Attempts 269-271. Attempts 267-268 also stayed in the isolated source/model environment. Attempt 266 remains the latest actual GPU-runtime evidence. No corrected deployed runtime, complete kernel lifetime guarantee or connection to the login rendering defects is qualified.

## Build identities

These identities describe the named captures, not one universal current build. Signed installed executables and unsigned build outputs can share a UUID while having different hashes. Address and ABI claims apply only to their matched binary.

### Bind diagnosis runtime, Attempts 263-266

| Artifact | SHA-256 | Role |
| --- | --- | --- |
| Isolated/compositor candidate libvulkan_intel.dylib | 888ec9167cbaac38c033bcd04bf97de828d29b4b858eae009d44fc44dcca9c89 | Embedded Mesa 26.3.0-devel git-1e7a745f27, exact source unresolved |
| Signed observer libdrm.2.dylib | c4b7d781c8c33e1d66bf01cce671a4f01cc6eeb1805b87b68ede9c6f5506f441 | Unchanged signed observer used in the later isolated captures |
| Protected installed original Mesa | 67954e43cb2b805ad6397b979c453bdedf5d5cb07a0302ae95917f2253e1f92f | Separately checked original, not the relocated isolated image |

### Source-only qualification, Attempts 267-271

| Input | Identity | Qualification |
| --- | --- | --- |
| Comparative Mesa | 5074524788af6f390ce02f0f154f48a64104e70a | Separate source correction and simulated backend, not exact deployed-source qualification |
| Published original core | SHA-256 cc6dbfb14a9002f52a75955da428e4ce398044ef94d795ff683a3a25eff38972 | Git blob 83f6ebb55f8e8f7341ec6591aad8aaeae27e940f in Mubai's pinned repository |
| Retained adapted core | SHA-256 281e42700bf1321793856798d243f101c43daf95ade762255e025ffd8ede4f79 | UUID 711C3CE5-C9AE-5311-AFFC-4E6AE247F529, sixteen audited lifecycle bodies match the published artifact |
| Native host compiler | Apple Clang 17, clang-1700.6.4.2 | Both compiler names identify the same implementation |
| Build-recipe sources | WTL fork 5ffc79fb9e53eb820899edd644b83681bea3aa39 and Mubai 180a42fafd1e1b8116bdc1f0312dec54be3812c5 | Pinned source lineage, not full build reproduction |

### Core variants

Raw archives, Apple kernel collections, reconstructed analysis binaries, serial numbers and unrelated registry/network data are not published here. Digests identify the evidence retained privately.


Attempts 115 and 116 retain their original as-tested packages and capture filenames. Renumbering did not rewrite source evidence. Attempts 117 and 118 each passed matching OpenCore 1.0.8 validation, all 71 staged EFI hashes, file-reference checks and ZIP integrity checks. The loaded UUID establishes the selected core variant at runtime, while it is not an independent hash verification of every mounted EFI file.

| Variant | SHA-256 | Loaded UUID |
| --- | --- | --- |
| Original pinned core, Attempt 114 | cc6dbfb14a9002f52a75955da428e4ce398044ef94d795ff683a3a25eff38972 | 661198CF-750E-32FB-B003-ECF14B5AA72F |
| B082 metadata-only, cap 2, Attempt 117 | 62fb840fdf3243858bcb1ccb27d60545cbfb1922ce6922ac96ec750f6de46687 | 76FC245E-06C1-5D4B-B937-C288B79E8F8A |
| B082 metadata-only, cap 3, Attempt 118 | c1f5e9c2f68db636f6f4075b623b7a45b9a3a114d3938916bd384f70ee9fb728 | 85326386-D1AC-5183-AAEC-585AA9956CA5 |
| B082 metadata-only, cap 4, Attempt 119 | 48b1bd854375bef6e582e2629e2729b4b71e2062715412c333ea9c200f8232fa | 0F8CC02C-14D3-5CD4-A8B9-BF89EF5F09DD |
| B082 metadata-only, cap 4, Attempt 120 | 48b1bd854375bef6e582e2629e2729b4b71e2062715412c333ea9c200f8232fa | 0F8CC02C-14D3-5CD4-A8B9-BF89EF5F09DD |
| B082 metadata-only, cap 5, Attempt 121 | fe96d5bd6f3e8374f13a5402515a23a7c6ba2777b922e51c7b3fea0777a7b2b5 | 83DAB9A7-F358-5F5D-8E2A-C5ED1014E21E |
| B082 metadata-only, cap 6, Attempt 122 | 8d64ff7496decac61007bb9c39d057d093616332cf50d5440d862faa77fe97cb | 8EA9EA5B-85A3-5B73-A4B3-7B66E0BEA740 |
| B082 metadata-only, original cap 7, Attempt 129 | 3bdf09bf724a9a9824efbb7ba4c8066b33e195c6abd1eb9c1a1f6a0354a797ea | CC829CA0-00CE-581C-86D7-0AE03022A333 |
| B082 metadata-only, manual cap 7, Attempts 147-154 | 281e42700bf1321793856798d243f101c43daf95ade762255e025ffd8ede4f79 | 711C3CE5-C9AE-5311-AFFC-4E6AE247F529 |

The core derives from [InSnh-Gd/WTLIntelGfx 5ffc79fb9e53eb820899edd644b83681bea3aa39](https://github.com/InSnh-Gd/WTLIntelGfx/tree/5ffc79fb9e53eb820899edd644b83681bea3aa39), with [Mubai's changes at 180a42fafd1e1b8116bdc1f0312dec54be3812c5](https://github.com/yangyishuo1124/Mubai-s-Hackintosh-Logs/tree/180a42fafd1e1b8116bdc1f0312dec54be3812c5). It reports version 0.0.47 and policy ptl-worker-heartbeat-v24. The local variants are binary adaptations, not source rebuilds. The capped variants change two machine-code bytes from the original plus UUID and existing code-page hash metadata. Attempt 129 restores the original stage-7 ceiling, leaving one selector byte changed plus UUID and hash metadata. Both original ad-hoc code directories were refreshed and all 1750 page hashes verified. That consistency is not Apple signing trust or a qualified standalone installation.

The B082 branch selection changes the original B0A0 comparison at file offset 1868112. The manual stage ceiling changes the comparison at file offset 1857250. Both signatures were unique in the exact original binary and checked against disassembly. The first does not change any hardware ID. Attempt 120 retained the Attempt 119 core, and Attempt 123 retained the Attempt 122 core. The second adaptation retains the original bounds check, limiting requests progressively to 2, 3, 4, 5 and 6. Attempts 123-128 reuse the exact Attempt 122 EFI. Attempt 129 adds the accelerator, updates the boot marker and changes the core/SRCU accepted identity while keeping the SRCU algorithm unchanged. Automatic startup remained disabled at stage 0. Runtime OpenCore patch entries were removed after Attempts 115-116, and loaded UUID checks identified the adapted executable before each request.

### Compositor and framebuffer artifacts, Attempts 246-261

| Artifact | Identity | Scope |
| --- | --- | --- |
| Signed clone-aware libdrm | SHA-256 16e82d4a5fce98d77c24f2e92ab783d008a65cfc318393e84c6877c2b201c080 | Strict-host qualification and later compositor runtime |
| CoreDisplay | UUID 37573E08-0E1B-3981-988C-0AFBCA6C9AA7 | Exact 24H241 decision and constant/import analysis |
| IONDRVSupport 599 | UUID 658C49F6-D61A-3AEB-BC56-B8EF5D1A1424 | Preserved/current SystemKC and loaded inventory match |
| IOGraphicsFamily 599 | UUID CA8B49BC-3655-312C-91AA-FB848251C78E | Preserved/current SystemKC and loaded inventory match |
| Inheritance specimen object | SHA-256 bce7a5003d8348ae8742ba0b97a9f7c91c08f73d9be8ce19610a69aeb3811ca7 | Compile-only object, never linked or loaded as a kext |

| Signed inherited framebuffer 0.1.0 | UUID 142FE676-D892-326E-9FEC-DFFDD70E16DC, SHA-256 77dad0447e94516e4f4920979cb2ee7a684369a2e964a46a871b9e0d90ead5d7 | Linked in Attempt 253, booted default-off in 256 and opted in from 257 |
| Manager-produced six-member auxiliary collection | SHA-256 b2ebad6b6f8eab2c1668782aa575a86c4c4bba09309ebd88152dc3773b078487 | Attempt 256 approval and subsequent framebuffer boots |
| SkyLight | UUID 9E345008-24E3-32C8-9C57-81298BF2FA5F | Attempt 260 encoder/scissor analysis |
| NVMTL compositor executable | UUID 5DEB2270-A748-3E2C-8650-2AF107B95BDE, SHA-256 235cecf28ee68741c7d9470342c183bdd71399257f56be252eb26dc42e77ad08 | Exact Attempt 259 backend-down branch analysis |
| Ad hoc libdrm error observer | UUID E6A0AC09-2BB8-3966-8330-8CB462622F8C, SHA-256 b9e29049c164ba73998d3785c310573b84e2d47526ca58316789a84761ea7578 | Attempt 261 isolated probe only, not compositor-deployed |

### Async and userptr test components

| Component | Version | Loaded UUID | Executable SHA-256 |
| --- | --- | --- | --- |
| XeGfx core | 0.0.47 | 711C3CE5-C9AE-5311-AFFC-4E6AE247F529 | 281e42700bf1321793856798d243f101c43daf95ade762255e025ffd8ede4f79 |
| XeGfxAccel | 0.9 | D63BCE8E-236F-3178-BB25-D30D3502B8A1 | 5a2c2711ceb77a5fb5dcadfe3d09cb0e19e8ae5971478ce65d77a19725af0056 |
| XeGfxUserptrTrace, from Attempt 175 | 0.5.0 | CD4C9B4D-8121-3DEF-8741-607790E0F39B | 6eeba835e7bbef27938917ff36806ba335d5c42e95e66ad884b800e85f35d48d |
| XeGfxStageHandoffFix, from Attempt 178 | 0.1.0 | A73E31C0-C94F-3FF7-A298-D70C0CE4FC36 | 0efad57a2ac5a12b744469d48b95e64b3ae393c99a188ee50a8428154678b9a5 |

The private Metal driver used for the later tests has UUID 5DEB2270-A748-3E2C-8650-2AF107B95BDE and executable SHA-256 cc873490b968d2213ed36bf8916721af6767469bcb89378cbd267f1ec16439d2. At Attempts 175-181, dynamic import storage was limited to 64 pages per mapping and sixteen active mappings. The ordinary runtime render wait was retained, including during the ungated stress test. Removing artificial event gates did not disable its safeguards.

## Detailed attempt index

<details>
<summary>Expand the individual results and test boundaries through Attempt 200</summary>

| Attempt | Result | Boundary |
| --- | --- | --- |
| 110 | Lid events detected, full sleep rejected with .Display_boot preventing system sleep. | No completed hardware sleep/resume demonstrated. |
| 111 | Loaded display modules identified as version 599. Initial system collection exceeded collector cap. | Instruction bytes were not captured in this run. |
| 112 | MeowXE3 injection rejected during vtable patching after missing early graphics dependency. | Core did not load. No hardware initialization tested. |
| 113 | Installed system collection captured and verified. All 76 release-core IOFramebuffer imports exist. | Symbol availability does not establish ABI compatibility. |
| 114 | Corrected EFI loaded the separate pinned xe core, idle at stage 0. | Initial wrong-EFI capture preserved separately. No GPU initialization. |
| 115 | Local-symbol patch anchors not found. | Collector refused, no stage request. |
| 116 | Runtime byte signatures had zero replacements. | Collector refused, no stage request. Original filename still says 115. |
| 117 | Stages 1-2 returned 1. Metadata result 1, frame delta 13. | CPU pixel access blocked, pixels not verified. |
| 118 | Stages 1-3 returned 1. vgapci attached, drmn unbound, post-bus metadata result 1 and frame delta 12. | No stage-4 GPU driver registration or firmware/engine test. |
| 119 | Stage-4 panic during LRC/GGTT cleanup and a blocking fence wait. | Exact-binary follow-up identified a sleeping SRCU reader mapped to ordinary RCU. |
| 120 | Scoped DRM SRCU route installed, stages 1-4 passed, both GTs reported GuC 70.72.1 running with submission enabled. | No dedicated completion or memory-store test in this run. |
| 121 | Six empty batches completed with matching sequences, zero errors and 48 interrupts. | No shader or rendering workload. |
| 122 | Six GPU-written diagnostic values matched CPU readback, zero errors and 49 interrupts. | Separate diagnostic buffers, no panel pixel validation. |
| 123 | Root process opened the render node, queried xe 1.1.0 and closed successfully after stages 1-6. | Initial missing-helper refusal preserved. No userspace allocation, mapping or submission test. |
| 124 | 64 KiB native system-memory allocation and CPU mapping, two patterns with zero mismatches, cleanup passed. | CPU roundtrip, no userspace GPU execution yet. |
| 125 | Normal VM and binary syncobj create/destroy passed after buffer checks. | No VM binding or execution. |
| 126 | Bind/unbind of one buffer range completed through independent syncobjs, cleanup passed. | No execution queue or workload. |
| 127 | One empty userspace render batch completed, queue stayed unbanned and cleanup passed. | Completion signaling, no checked GPU data effect. |
| 128 | Private GPU store read back 0x1280cafe with both guards and batch words intact, queue health and cleanup passed. | Immediate store, no shader or rendering test. |
| 129 | Sequoia accelerator injection failed during vtable patching after missing BootKC graphics dependencies. Collector stopped at stage 0, I reported all working. | No initialization or stage-7 request in this run. Accelerator start was not reached. |
| 130 | Standalone SRCU fix, stages 1-6 and private GPU store passed. | One exact core profile tested. |
| 131-132 | Uninstalled build refused, exit 31. | No candidate produced. |
| 133 | Both diagnostic bundles failed FAT32 ownership and authentication. | Shared rejection, not an accelerator-specific diagnosis. |
| 134 | Invalid disk-image type stopped capture. | No diagnostic run. |
| 135 | Root-owned HFS+ image worked, authentication diagnostics still failed. | Ownership resolved, linking untested. |
| 136 | Uninstalled accelerator collection built and inspected. | No runtime load. |
| 137 | Collection linkage matches, original auxiliary copy verified. | Four existing entries identified. |
| 138 | Five-entry auxiliary candidate built and inspected, expected UUIDs retained. | No installation or attachment. |
| 139 | Candidate accepted at boot, exact accelerator UUID enumerated. Start-only returned code 71. | No accelerator loaded, stage 0 idle. |
| 140 | Original collection restored and missing recorded bundle path identified. | No load requested. |
| 141 | Explicit bundle and collection discovery both succeed. | Read-only image, installed hashes unchanged. |
| 142 | Two normal-repository runs reached approval prompt. | Rebuild refused pending approval, cleanup verified. |
| 143 | Approval generated accelerator collection, reboot required. | After removal original membership regenerated, new hash. Runtime startup untested. |
| 144 | Regenerated baseline membership and BootKC/SystemKC linkage verified. | Preserved separately from the byte-different original backup. |
| 145 | Normal approval and installed bundle discovery persisted across reboot. | Automatic module loading absent, manager lookup errors recorded. |
| 146 | Explicit start-only request returned zero and exact accelerator UUID loaded. | Stage 0 idle, no service attachment requested. |
| 147 | New core loaded, SRCU profile rejected its UUID. | Preflight stopped at stage 0, not a stage-7 failure. |
| 148 | Exact SRCU profile passed, all stages succeeded, NMXAccel attached. | Ten active-service observations, no rendering tested yet. |
| 149 | XGDR userspace client open and close returned zero. | Kernel independently confirmed client creation. |
| 150 | Private Intel ICD enumerated B390, advertised Vulkan 1.4.363. | Process-local loading, not API conformance. |
| 151 | Logical device and family 0 queue created, then destroyed. | No optional features or extensions enabled. |
| 152 | Vulkan buffer fill and fence completed, all 1024 words matched. | One 4 KiB transfer workload, no application shader. |
| 153 | Application compute shader passed all 1024 index-dependent outputs. | No graphics draw or presentation in this run. |
| 154 | Vertex/fragment draw passed all 4096 RGBA pixels and saved RGB image verification. | Offscreen rendering, no Metal, presentation or desktop acceleration. |
| 155 | Metal runtime and Vulkan host-import capability audit passed, CLT installation confirmed. | Capability queries, no Metal plugin load. |
| 156 | Private Metal plugin compilation stopped at omitted vulkan/vulkan.h. | Packaging failure, no binary produced. |
| 157 | Complete headers allowed a Sequoia-targeted plugin build, local signing and verification. | Build only, not loaded. |
| 158 | Exact private plugin loaded and registered its expected Objective-C classes. | No Metal device created yet. |
| 159 | Private Metal device initialized with registry identity matching NMXAccel. | No workload submitted. |
| 160 | Metal buffer fill matched all 4352 bytes including guards. | Transfer only, no application shader. |
| 161 | Metal source compilation and translated compute matched all 1024 outputs and guards. | Private compute workload, no presentation. |
| 162 | Metal vertex/fragment rendering matched all 4096 pixels, guards and saved RGB image. | Offscreen graphics, no presentation. |
| 163 | IOSurface host import failed at VM-bind errno 45, later submission failed. | Pixel checks not reached, preview skipped. |
| 164 | Disabling host import for the isolated comparison yielded matching surface/image pixels. | Diagnostic copy path, not the final fix. |
| 165 | Exact-core tracing linked renderer HMM -45 directly to VM-bind -45. | Missing population stub confirmed. |
| 166 | Actual four-page IOSurface range prepared, inspected and released successfully. | Temporary wiring only, original HMM error preserved. |
| 167 | Four real pages produced four SG/DMA entries covering 16384 bytes, ordered teardown returned. | No mapping published, original HMM error preserved. |
| 168 | Retained host import, exact texture/surface pixels and final four-page release to active=0 passed. | Bounded normal lifetime, direct presentation and broader stability unverified. |
| 169 | Four imported commits returned before gate release, then no callbacks within ten seconds. Cleanup released all sixteen pages. | No data verification reached. Timeout cause remains unresolved. |
| 170 | All eight ordinary/imported, one/two-queue and gated/ungated retained-reference controls passed, 32 commands total. | Small workloads with application references retained. |
| 171 | All eight retained/early-release controls passed, 32 commands with independent readback and imported-surface checks. | Extra GPU readback copy differs from Attempt 169. Original timeout not explained. |
| 172 | Ordinary retained fill-only case exited 142 before commit/gate checkpoints. | Alarm included initialization. No HMM calls, no useful worker sample. |
| 173 | Instrumented ordinary fill-only replay passed. Samples caught logger I/O during slow initialization. | Logging latency contribution, not proof of the earlier timeout causes. |
| 174 | All four log-destination controls passed. Local logging was faster in both comparisons. | Earlier timeouts remain causally unresolved. |
| 175 | Dynamic import storage passed sixteen early-release fill jobs, checked bytes/guards and all sixty-four page releases. | Storage device also changed. Bounds remain 64 pages/import and sixteen active mappings. |
| 176 | Sixteen asynchronous imported compute jobs passed, with all 63488 transformed words independently verified. | Default sizing, two queues, no general invalidation qualification. |
| 177 | Stage 5 returned EBUSY before rendering. Exact binary exposed a watchdog ownership retirement race. | Ownership flag not sampled at rejection. No after-collection hashes in this early-stop capture. |
| 178 | Scoped watchdog retirement handshake passed all stages. Sixteen queued frames passed pixel, guard and cleanup checks. | Original request called once, no watchdog bypass. Offscreen rendering only. |
| 179 | Initial eight ungated jobs made out-of-order callback progress, but verifier lifetime check stopped after one verified job. | Compiled verifier established autorelease-owner retention. Not a 2 GiB pass. |
| 180 | All 802 randomized ungated jobs passed exactly 2 GiB cumulative payload checks, with all 360 mappings freed. | 4.253-second scope, not 2 GiB simultaneous residency or extended stability. Independent reference hashes, successful raw outputs not archived. |
| 181 | Twelve CAMetalLayer frames rendered visibly through the explicit private device, with all callbacks and cleanup passing. | Native Metal discovery returned zero devices. Presented timestamps were zero. No accelerated WindowServer claim. |
| 182 | Signed FILES bundle seal passed, but a collector variable collision supplied the wrong path. | Helper exited before driver loading. |
| 183 | Correct FILES path, NSBundle load, exact NVMTLDevice class/selector and image checks passed. | No device initialization or native discovery fix. |
| 184 | Desktop-sized imported buffer and 32 active mappings passed data, guard and retirement checks. | Largest import was 22126592 bytes. Separate 32-buffer group used small allocations. |
| 185 | Two independent clients, completed-work abrupt exit and recovery passed. | Independent allocations, no shared-surface IPC or pending-GPU termination. |
| 186 | Helper compilation stopped before GPU work. | No shared-surface test. |
| 187 | Shared surface and surviving consumer passed. | Broker cleanup failed. |
| 188 | Collector hash check refused. | No GPU workload. |
| 189 | Shared IOSurface IPC and broker retirement passed. | Completed-work producer exit only. |
| 190 | 64 owner records, refusal, reuse and recovery passed. | Raw scope submitted no user GPU batches. |
| 191 | 64 MiB/import and 128 MiB/owner boundaries passed. | Raw scope submitted no user GPU batches. |
| 192 | Premature refusal at 128 MiB. | Compatibility owner alias suspected. |
| 193 | Diagnostic build confirmed cross-process quota alias. | Global byte budget not reached. |
| 194 | Native-task accounting reached 256 MiB globally. | Bounded test, not sustained contention. |
| 195 | 256 global records, refusal, reuse and recovery passed. | One-page imports. |
| 196 | Driver loaded, helper compilation failed. | No injection workload. |
| 197 | Four injected allocation failures unwound, retried and recovered. | One-page cases, not physical memory pressure. |
| 198 | Pending-work victim terminated, later GPU store passed. | Engine reset and timeout diagnostics, retirement safety unresolved. |
| 199 | Public default and enumeration APIs found B390, fill/copy passed. | Named-process policy, activation withdrawn. |
| 200 | Real head 4 pipe, replacement WindowServer, watchdog panic. | Four AGDC client-set calls, zero transactions/frame copies, underlying cause unresolved in this capture, loading rejection identified in Attempt 201. |

</details>

For Attempts 201-271, use the grouped sections above and the [complete attempt log](attempt-log.md). Diagnostic failures are retained there, rather than folded into a successful result.

## Capture checksums

Raw archives, Apple kernel collections, reconstructed binaries and unrelated registry/network data remain private. Attempts 115 and 116 retain their original filenames, so the second Attempt 115 archive is the renumbered Attempt 116. These SHA-256 values identify original private captures. They are provenance records, not additional hardware tests. Attempt 200 also has its separate [evidence manifest](graphics-artifacts/attempt-200-evidence.json). Not every later archive has a digest published here.

<details>
<summary>Expand archive and crash-report checksums</summary>

| Original capture | SHA-256 |
| --- | --- |
| attempt-110-20261119-122500-732.tgz | 0a5875258c4e0781873e8f2b92c8795e8a8b839b561bd6c702af8a158a0edc4c |
| attempt-111-20261119-124535-719.tgz | 9372b677ad3814accb43769510208d7f6599a82727fdd617079b18ecbad0e090 |
| attempt-112-20261119-132214-685.tgz | 1b1ef10d04668cc42163cdebf8d450d492dee003af631f1eae9e6151a23808e3 |
| attempt-113-20261119-133202-647.tgz | c4b1ddf422cdbd8fe541180546832292dbd7a7ea924b57d9cbb194c3b69a2c38 |
| attempt-114-20261119-134915-689.tgz | b3cb16bb1109f99f667ef4dd3cf19b7b7b00e9944e7d52389c04a9cc8eb98444 |
| attempt-114-20261119-150902-660.tgz | 5d28413fa4bab979cf1105e7b187fbe66226751fd92a813ada2e16c9a52038ee |
| attempt-115-20261119-154957-690.tgz | f44fc84996c3c9ad65fef7f31ea70b930f59a7bc0aaaab5e3738091a0191cdca |
| attempt-115-20261119-160603-671.tgz | bb54b4ee89b68247b7d2b9fc5f62f0a02818792f8a74f1a74d66dd7cfd896ef6 |
| attempt-117-20261120-075943-644.tgz | 1be04d396e0188624decfddf9ccc936b698772dda889e7c31c7461c4b2126524 |
| attempt-118-20261120-083011-684.tgz | 5c27638e68fca8a4dc20e8d4788e605e26a21f9ce980610a5fed45477d5d619c |
| attempt-119-20261120-085444-692.tar.gz | 1e7eb4f706a8f6e64fc7a46ee3d5f5f2de7ceb48794e578a1210538cab40d12a |
| attempt-120-20261120-092610-700.tgz | afc7517050244e936481d95e73b5c544a323c5afc8705d9f76bd103221072f0f |
| attempt-121-20261120-095011-696.tgz | b9960c791ea7528309cfe29d36dddf837344ab254e44d13a896f41de2aeafef8 |
| attempt-122-20261120-112706-674.tgz | e121c612ea5b6d40cf95d33fb9ffc58ebb0134fae98ba01bb6fa7cc114800de9 |
| attempt-123-20261120-114915-668.tgz | 48913886354378909e3d45651197810c921da76c0741cb0e6d5d35e70cad78ce |
| attempt-123-20261120-115423-650.tgz | 0cc9683fae434be1a8f52c82c59210deff4f0893299d9696871a78d1f96fa24b |
| attempt-124-20261120-131755-659.tgz | 6089cda6f63419dd53ee0386bd8eca0cbece34ea1095315ec22f82b1e6885f0d |
| attempt-125-20261120-133229-756.tgz | 9b0bca7061c451eaaff63796aa0dc6ee07ba0451488754c6724dd96885297e45 |
| attempt-126-20261120-140057-760.tgz | 85e8e7b198ba5099b6c831a266d8da4bca59e3f8538586ad93c36f92f047b4b2 |
| attempt-127-20261120-142616-680.tgz | 6407112aa9c4713f84734545782f445e6750ea535bae3759668b5d3453bd82bd |
| attempt-128-20261120-144626-670.tgz | da0d8e3e3d7f73ff29f0282ad4a8637ec27b2a328b6ca8bdecd2288ea96ffed8 |
| attempt-129-20261120-151303-679.tgz | 974b9c669790f0b5a6bb6f428609dcd1de1f2d34f17a645ce7e9595c04fdb407 |
| attempt-130-20261120-213522-989.tgz | 1291f84716b5f11fbcecb8c89151e91b5af92c41f7ee749757d39c12e3f31e49 |
| attempt-131-20261120-220224-656.tgz | aca15246460e7eb4a8fdbb1b1631e176090e4703461be2bd8548448a8d3b6e30 |
| attempt-132-20261121-123226-663.tgz | 6f688f075f525b827398c40bc069e722c1f4b6a6d877209eb06d3248a3b590bb |
| attempt-133-20261121-141217-659.tgz | f69b5a43569a10479526233f112b6e84bf0f08ff918e4510fa5b17e9734412ab |
| attempt-134-20261121-142830-681.tgz | 2be4b5751c84636968443bf57b061750847b3aaa71d961c9313d2dbb4cd6b669 |
| attempt-135-20261121-144421-644.tgz | bd23756c1ca2c652e2f5131b9821f0f9709208a475249e1b9b38599ac96e2952 |
| attempt-136-20261121-145740-686.tgz | 0aeb726e17be76d0671b0c62aaf84187cd898f0805c51a1fecf510a7c4b7a6df |
| attempt-137-20261121-151020-678.tgz | d23e6379f8e53ac3b7843ba8445a5e088c95d363fc201f318a52d6e1d64d8bae |
| attempt-138-20261121-154101-653.tgz | 2070c02058dcab4ba3e60f8cf66513d8cde67f383bc18fc17aae9aee3ac7ecb2 |
| attempt-139-20261121-224353-667.tgz | 255ffe020651cdbd34ccb9668f230aeebc3f2b133f04f4f7244a4c0f0bc8136a |
| attempt-140-20261121-225806-689.tgz | 72e802cc4343fe8506985553eb7ca8be7f5fde48dbd6dae503464cc9062f6a4c |
| attempt-141-20261121-231631-665.tgz | 3659cff1b68924ee33e206d9e357d15149d12ae0390ab2150c25a968ea0a07c7 |
| attempt-142-20261121-233126-662.tgz | 7a25aebf230e1d3075a6fda27d5388b910c6e1b9802746401786b80caa0c4dcb |
| attempt-142-20261121-233222-855.tgz | 90f9b8a97f9a63ef7e03353c22f05bc42f9fbe42ca346ccfe17f73dbed32914f |
| attempt-143-20261121-235858-681.tgz | 54e05e32839a1a1fbbdce3ea203b78257e6f3dccd48d6f9a0962854dffb7bd08 |
| attempt-144-20261122-124700-634.tgz | 94640c5c23b056f3eedccf60c37db641849dc6ec0201dae212e1e57858e6a0bd |
| attempt-145-postboot-20261122-130122-664.tgz | d8574a1feab7bf53a745890cb1558ab587cb6aacf8d8724b7af43c3853961a3a |
| attempt-145-prepare-20261122-125741-733.tgz | c7b3f654eb90d453e1837e8a69032cc8efe6bc42e4a8ba5e618256ae2f040ba4 |
| attempt-146-20261122-131341-675.tgz | fd8143c11bccf33e9d44fe67e2d67b9a7b5ee5645c65bedeac154a7d2841fb40 |
| attempt-147-20261122-135029-698.tgz | 8d5b0ad22a732c2ab92d406db9f6498180be8f39f73fc96dd9af95ddf94ab491 |
| attempt-147-20261122-135646-660.tgz | a17fabf0abd7aa9f916d102ff200d7cef6ec4c0ae0a986568d9eb647d0317290 |
| attempt-148-20261122-141736-673.tgz | 1535c2a2ea66848ea39e961b75ff3bbcb91c8f2e3e72a999a08c48c698106c7d |
| attempt-149-20261122-145550-677.tgz | 331178144ced1f4db49eeaf4cda7a659505a9d617d99180dd22083c381062aa2 |
| attempt-150-20261122-150759-672.tgz | a57c46675e5566639806458241d52316b150041b9d8579af1cbebc48ee7c04a2 |
| attempt-151-20261122-152040-746.tgz | de51d264b2a8749da6a88737b1125b611bc06b1befe6d8754a81c75fc534012a |
| attempt-152-20261122-153522-695.tgz | 055e4c52cb53cbe17e7cbca84554a78536e3e14bf9996acab70b0b913ba6e64b |
| attempt-153-20261122-154723-658.tgz | 51de88cd68e30c28fad3be75e6f7eefdb3726e3d091e3dc46636f46b3621b317 |
| attempt-154-20261122-160957-693.tgz | da73b02a8811fb9ce9eaf809d6d441ff3838957dade20add9e0ac5ec794191e6 |
| attempt-155-20261123-183929-659.tgz | 88fea788b3db90dd90e2f9a5da3fe0e3599b1900890ed9e1b0c3dff039dfa237 |
| attempt-156-20261123-203851-673.tgz | ecee858b8e22a370325266337d0132bebe4881944d4da46819ffb0cbdede0d6e |
| attempt-157-20261123-221759-645.tgz | febd5fed3e0718f70e2a733118cfcb64acb9d9c5c4a594c1b29b8913d9d0250e |
| attempt-158-20261123-223725-674.tgz | 969985756d990f3710cbadff3255ac5a1a74fbc7561da38be04d28b762f10218 |
| attempt-159-20261124-122043-682.tgz | 84cfc1155d56a382f8a297b23dd124ac1925774840ef5e1507fa6c1c1adbb51b |
| attempt-160-20261124-123550-676.tgz | a30c83f1e24c4474fdd6cc80a2e3201980bcaf5a21723d82a07a4e0fe3f7d2a2 |
| attempt-161-20261124-125001-688.tgz | 03121b3cca717b867f0ef5f66370c60b2ca4c6ad055746a769436b52de0072e3 |
| attempt-162-20261124-130158-674.tgz | 5c4e103aba419151d74a2c807d4b8be457e9b9a9594bfbe6994af8e80c696982 |
| attempt-163-20261124-131537-691.tgz | 2e2f5507ee17e9e6990f97b4ff10bee1a41354f9fbfc9b2344e5e9c6c476f682 |
| attempt-164-20261124-132708-654.tgz | 54d5feec41984ddf89dd6a202bf820b7c0cc075b00eff492a8379434027ad3c5 |
| attempt-165-20261124-161356-654.tgz | 0fcd3fff3affd444448c2cb1c0c5c63d409809cbaf0199e368cd74f5b8014e17 |
| attempt-166-20261124-164145-679.tgz | f5eb8ad4200d4eb260abe5efbe55b92f33e1020d5be10cb1e2276485979c87cc |
| attempt-167-20261124-181807-675.tgz | f23102a41397596dc453b38235ce45e9f7621b952214aa6bbfcb3e0df0f55c9f |
| attempt-168-20261124-183738-674.tgz | 1d0999ab8ab49a64cd9f5ba45593bfcba8ed941b6aa7c035b35f359a7948c908 |
| attempt-169-20261124-194650-662.tgz | 5d0083fec70bda8d0791d4b1e9195806fb8969ba2c029fda1727e24d1edc85fa |
| attempt-170-20261124-200353-685.tgz | ae1c245cc4369d463f4cf83d5e4e617ffbaef90f4950ed9aed3d85fed229492f |
| attempt-171-20261124-202533-677.tgz | e2a3449430495ec454722d688dd2555fd7b5c08ff05d8a157b97e95632356e11 |
| attempt-172-20261124-210413-659.tgz | 72b065b0f903fad43ab6b509228a8a92c079b72ffa3f7093a0edcbe046196e55 |
| attempt-173-20261124-214026-720.tgz | 2e2ca739a7cd4a92be64829378fdf47bb7ab128e976914f360f2039906fd43e7 |
| attempt-174-20261125-104619-678.tgz | d2c82e37917f05a17dcb4ccf093f2d648ce5a39ecd0315cbf5c81942fd24461c |
| attempt-175-20261125-115943-752.tgz | c0acf24a2ec8b4a96000fce50741b0d69bc278344ee4fe63e3d10bd094faa948 |
| attempt-176-20261125-122518-671.tgz | cd053da4c96a57e25435212b4a532d8429d91ad11edd6c3ceade1d58518c474f |
| attempt-177-20261125-132434-682.tgz | b754836a8cbebeddb82d1dad866efddee4dfa3d8c6e7212cc7a7f60514a8f078 |
| attempt-178-20261125-134151-641.tgz | 4325450777e7acf48309e83f43befc50979baa7b2e232e1b40e941ed3819c49a |
| attempt-179-20261125-223413-766.tgz | ab5640008b7afb4388367482825784cc24757704a4943b29a80ef665e1088fcb |
| attempt-180-20261125-224442-655.tgz | 0329f6fd9ac95c55ca5724e1ab459e322cc0da524fb354d2c51db1eda77c5318 |
| attempt-181-20261125-230943-673.tgz | ba03fc417f92b97657257f58356198f63084dbcac610a4e06115857548dd7499 |
| attempt-182-20261126-205800-692.tgz | c5fe91e361b874d950c9938c766b70760fd36918c92c69338db2c375ca8daea4 |
| attempt-183-20261126-215138-649.tgz | 7fc365bbcf9df001031ed95e6f4de4bd3fa794cbc055b2c2bacf67564d620b7d |
| attempt-184-20261126-221343-672.tgz | 37ee0a85f4c724b688c6667386fc62028e06c740abe84b8dec956f9d00688242 |
| attempt-185-20261126-222949-659.tgz | ce2c26bdc16b77626775f95e96e25a796c0cdbd47677ef5dafddd7a8159bea49 |
| attempt-201-20261129-150029-keiv53_8.tgz | dc6ec3a60a15d18cb97d5c514e7ae92402e78abcd26d335e24fee1d7fdb3a224 |
| attempt-202-20261129-190725-khbvovqi.tgz | b4c268a8528649870e68a9c4c7caa75d1aa17687d9bdde8baa9c422782ac2182 |
| attempt-203-20261129-192547-grw55o23.tgz | 883229f6665de2e74d1acaa2d4cdaef32977a91241cd644b104f28d6cbf1b1b4 |
| attempt-204-20261129-195842-t4u0nk89.tgz | b9177a0537e130b4b62d389c48dc57a2b81735f0851ae53f172845b78ab279e7 |
| attempt-204-crash-reports-20261129-200939-697.tgz | 9e21d9ec61281f9df1197d933f43fc9beef2798c22bb294eb3212a47a47ae3e8 |
| attempt-205-20261129-202134-680.tgz | a6261948e4b83db7d8e84e557cb3b257724eddf4bb7b82d7b556f53cd40f20ff |
| attempt-206-20261130-081227-700.tgz | a510ee4a5495b898102cca19b6fd1423b15cae9012c65b9110046b962a0d9e0c |
| attempt-207-20261130-083121-680.tgz | 4eaae72748a917fd0fc05456deed8d0272995e77fc049daf127cc80222d135c3 |
| attempt-208-20261130-092505-661.tgz | 328dd5c5b1a20e6fd9418df0ae8e97afe8a463f2e6099638035cd3a32f7a9eaa |
| attempt-209-20261130-095054-629.tgz | 974d0096316f96706fae0c4e80ba765ebc98425104bb3dc34d1111514ad3f7b4 |
| attempt-210-20261130-101404-678.tgz | 7d5cf1776d64eb865296c6bafc105150b3190fcd2bf5a5825e9b740a6745b087 |
| attempt-211-20261130-111613-769.tgz | 4a7e95220e0c9730f10d15e22ac894c82a38f09bba29d219f82fc8ddc7f136f1 |
| attempt-212-20261130-132030-712.tgz | 8b6b8060d125cbb091ee7621d908d63820f1ac4fbcf5aabb1321a4e4f1d95877 |
| attempt-213-20261130-133940-650.tgz | dba5d5bc8e8d8fabb4a535447cfb41b91698451e0abada23d4b2cf5e28c3bc5c |
| attempt-214-20261130-135036-663.tgz | 5f3f4a6dc9b122af5013292fbda6df0b1039c67af5e1cd3229fe7e28c38c32a5 |
| attempt-215-20261130-140704-679.tgz | b634abb2653ea73dd1db6e27ac2321c0709dbd352286e2fe46b7cc6f4a352148 |
| attempt-216-20261130-142625-680.tgz | 205f124867e582c254e950d609345547d6ef95ad26502d122fa041c1ea3af45d |
| attempt-217-20261130-144057-682.tgz | a8a2013f684daca211b3f0aa7f7025de2a57621d59d84b6e0f2b38b467e80517 |
| attempt-218-20261130-145545-663.tgz | e3a0e14ea357aa53a8407221a90ab842154e7d25b2b5ba7c9113d5d0fc472f96 |
| attempt-240-cleanup-20261202-215534-731.tgz | d60beb7554e84595680e19dc2dee43c570afa8a5ef58c236039ea2e2b8d808c6 |
| attempt-240-prepare-20261202-214838-697.tgz | b5a39a214963dbe72fe38e1aed90f11dc7e2f3f5b28e804230b84910dacded55 |
| attempt-240-recovery-20261203-035301-263.tgz | 3bf1dbbd1bac538ac0089c05f97cff3c9d4a5870eccc05a4da2aeb3a92d44e5c |
| attempt-240-trial-20261202-214909-1041.tgz | 50ea628c5a41f3d550713eb7f96f73040f9de5da325103071ac04a27c78dfce9 |
| WindowServer-2026-12-02-214930.ips | 1a002d93b2b065cd695606637429fb6409520cf16072627439cffca207ec6e52 |
| WindowServer-2026-12-02-214935.ips | 57665b41d6faf2264d3eeabdd082cbc82adac068869a81a95541d38b846b84b4 |
| WindowServer-2026-12-02-214946.ips | f963b00e6c50d056b44e995d89f47bc9844a9738d2926733a8d83c8d0f36ba46 |
| WindowServer-2026-12-02-214956.ips | 080e3c695df1fb03aa3fc3a06a5217e6f50d53df93b3c7283fbca19df000c90d |
| WindowServer-2026-12-02-215006.ips | a6ce53b9988299ce39631f092bfcd07178f5c49c22d60d82655f704216899804 |
| WindowServer-2026-12-02-215017.ips | 8272c241425c7e81da02eb97d71c3434672574fc86043d5ce51a862857a4e9a5 |
| WindowServer-2026-12-02-215027.ips | aa14f2791bd295b8d11b6a87560baa1f6dc8cb50e202c7922e4587b61991a2ea |
| WindowServer-2026-12-02-215037.ips | df8ab4aade2b0f409df62b79a5511e8cb67e2f486209b17d72116ddd853cde6d |
| WindowServer-2026-12-02-215048.ips | 00d8b3a8d56b853b9daa08827e198334ede98f5a9996f36ee4f44c6803c31a1b |
| WindowServer-2026-12-02-215058.ips | bf8ebaaa8c3186637d8e33b9d894dbad6a706bf82105b8c01ceda3d2fb0eb091 |
| attempt-241-20261203-063507-682.tgz | 3d054d2811cf62f4821c18b1f62b21b4d1cf97bc9fd2fbeda0546c548229c24d |
| attempt-242-20261203-070957-680.tgz | d92d73d42ef66f48778ad8c7fc2b49fed74fa0ee208bf9fc56005a7d34ee3fc6 |
| attempt-243-20261203-073147-678.tgz | 4d24a569a8d0cd01d548d89e553a1a3393a436af4b5cc000a2a9f343010169e1 |
| attempt-244-20261203-081534-706.tgz | 7c45dc49c9cd0ba9a72c0e5effa0943644abe8040e6db8604b085c83794b4e3a |
| attempt-245-20261203-085528-670.tgz | 512a10c56613fb47b68f796572a5e41937d28476fbd361aa4397fd9f680260cd |
| attempt-246-20261203-115340-745.tgz | 480e918d0659763c267da0f92448df2b3f55d3424799aeca589e3c6cfb6e76be |
| attempt-247-cleanup-20261203-122530-680.tgz | b6a77c84512f74d779d9e414905402e46779cacb4ee28caf0147de2c63206db1 |
| attempt-247-prepare-20261203-121910-693.tgz | 59c4a4008cf64354e6e4d988c969f1626ca35b87c8d99c7ced26a1c33180a631 |
| attempt-247-recovery-20261203-182400-266.tgz | 4d15b87a24791c15cf2714381ee3e0a6fb3279a18a2f3fbba9c9bf721e1a382b |
| attempt-247-trial-20261203-121941-1069.tgz | afceb5d45f630b819536630f8093e2cf0c686d72505d9108dea170eb4260e709 |
| attempt-248-cleanup-20261203-125957-673.tgz | 71298d423de61d24c87cc9116e104ce24dd792adfc67066fc57d4a11b192ad70 |
| attempt-248-prepare-20261203-125301-639.tgz | 674291945f111f8dfb8cff74dc7b268063a804985e6c915aef8111f47e40ef82 |
| attempt-248-recovery-20261203-185746-264.tgz | c0efe764432fb3d006eac0c1b8659299100e682cd3c191fb53ad5878e8878c7c |
| attempt-248-trial-20261203-125319-986.tgz | dc2f6268ddc7114779d6b819829cfc8e1a762555baf1ea1602b546450df44bdb |
| attempt-249-cleanup-20261203-132528-649.tgz | 990d4712adceb05edded39064f5b0421ccfbc0f07c0105f92e1dc4553476f319 |
| attempt-249-prepare-20261203-131911-665.tgz | 57c028ad84d624b25855f8a7ea315462e7e31974751120ad32f90ea32d7568a0 |
| attempt-249-recovery-20261203-192353-261.tgz | 23e4fc24e3df3d2fd3dfa75a319f4d71d17726e357f2ade4c0774344d2e7a366 |
| attempt-249-trial-20261203-132006-1074.tgz | 9dae714c0149a2a5d87a4b8f365a22716b4af6734b857554f6648c6148abf524 |
| attempt-250-20261203-141410-774.tgz | 4ae1b62597313d605ac0503cb697f4a543eedd57927997640895b803cc001bae |
| attempt-251-20261203-143129-680.tgz | 1bfe9654f7d31f150d044fad56c7b54681c42d722b564719756b27146fce2329 |
| attempt-252-20261203-163912-687.tgz | 7e1b382aa2cdbc92017dd90103f19b4588b0c49ea94f63331f844ffb8ccc4d60 |
| attempt-252-20261203-164656-655.tgz | 30b81272a0dd3ce4df63332bcca6c0b589270c2f9ce8ac1771bb86df2b04b499 |
| attempt-252-20261203-165856-646.tgz | 69015be2474c7bc6c6dfd8b31a697c4ddc6e5b2ec69236e35cbcd783e8593af7 |

| attempt-253-20261203-205920-683.tgz | 1c514893fd0cdcff2ab471a92d3622c4c61e19f23ec608a5bc886ebfd84b092e |
| attempt-254-20261203-212435-845.tgz | 6944d97bdd4bca87f6f01464f368ba9170feeb78811ffc10e211cce0762783ba |
| attempt-254-20261203-213144-636.tgz | f627b92391197ff71a01e6fa540281b3352fc6529da562867ce481bac31daf10 |
| attempt-254-recovery-20261204-035225-239.tgz | 85ead869ae91f96b49f474788d3b58d4fccd53c806b246bbb2a77febef5c50c5 |
| attempt-255-20261203-220833-749.tgz | efde319c6d7d20da9f525d92f0250be3bc84e0fde4dcf35c956192e7441d1de7 |
| attempt-255-20261203-222021-696.tgz | 6eb8b3786601a56a315a244e69355d72587329dccf5d785f1ce1402a55d01c46 |
| attempt-255-20261203-222736-650.tgz | c9cdb6c8336dd98e63268d90b4d17aa1e228e7b27249d1b6097495ba87dfb741 |
| attempt-256-install-20261203-232914-666.tgz | a99ef408cb7189c0ef126d09ea70d2e69f25e6fde16aaed2a9fe424a4a363f28 |
| attempt-256-postboot-20261203-233751-661.tgz | 7eabb1f296356b795e8f702a169df58e642c1551b5116eef25ea8f31685e907f |
| attempt-256-prepare-20261203-230027-692.tgz | 9eb018c4b97271df2d8b154a844904ac7162edc9cdbe9615007f2edab991f562 |
| attempt-256-prepare-20261203-230814-655.tgz | 6e98586f41521041d08502b3453fe66bcb46959e5eecff3d146bb1b142d98ef5 |
| attempt-256-recovery-verify-20261204-051554-239.tgz | bd1fbcf95e4a77370654da3549c07f8603f47864cd8604e7e1580a6e8d9dfa18 |
| attempt-257-20261204-001239-669.tgz | 930f1afa9276af353d66004e56593dc59abe0904c9a234ffa7d2e2f2168c3b77 |
| attempt-258-20261204-093729-716.tgz | 08562f275085caaa64cee984922dc171af38efa61c8189815fb5a8ce8784b9d9 |
| WindowServer-2026-12-04-100810.ips | 6679f26d7cf771c08dc12c247e1b47162eb69f07438c8193d5dafbfdd6ebba54 |
| WindowServer-2026-12-04-100826.ips | ada3a889ea272bafc3ce0c956a9a7b0d6ba68e38a4b741a778152be7d0413fbd |
| attempt-259-cleanup-20261204-101230-696.tgz | 2fbdae1ce41cac44d428207a6263a0b01a22ce8a9d93aa5ac37d26c88a926a89 |
| attempt-259-prepare-20261204-095444-669.tgz | 68158b42840694b66463a6199794a03cd5838b725f8768da07ec38ed78384052 |
| attempt-259-recovery-20261204-161059-264.tgz | 020ecb3951071612b1dde1d78498847823c85af3815ff59a4a9d65a7aacc97b3 |
| attempt-259-trial-20261204-100659-684.tgz | 4c28e8d6827b370f7779b158f56701ffd1f451f9a173802d658aef1128daad95 |
| attempt-260-20261204-103818-738.tgz | e25dcd808ead96c358ccf9b4c00caa8791afae5f2c792779aa9cab542a5cc7e2 |
| attempt-261-20261204-110006-734.tgz | a19cf071faa760a365ff7f0726c87b8cf5761791b404388882bf9f069ae22264 |
| attempt-261-20261204-111045-690.tgz | 536933612c6190b8a86177c45119c07e6d16df04d6dda59bfab4e81b10694e8c |
| attempt-262-20261204-151711-681.tgz | ef459996e1c975b7bb41b958166daf4cb366f3747fcca88cf1291b869db8bab8 |
| attempt-263-trial-20261204-160913-652.tgz | 2934c2b39ddf7c523933026d9d7f9829c2daee0d665b3f355b87742db69ce906 |
| attempt-263-recovery-20261204-221524-264.tgz | e7c65a78cdf075a7c5b9db3f13f35852fbc01fd3a5cc6c9bd1238cf999b55915 |
| attempt-263-cleanup-20261204-161821-763.tgz | 991d8bfec62afd03fbb6e4f101824aee058cd2ea250fec40d547516df034b0c6 |
| attempt-264-20261212-142202-666.tgz | 9926846dea162cf8de75440a43247cc0df17be165c8f7cb4f9af9986feb1f15d |
| attempt-265-20261212-145625-666.tgz | 675ed12e8cb8b9105705d38a7bb9a08ef2507ba1d276c49f239ec90a46eee7f5 |
| attempt-266-20261212-153052-635.tgz | e86af1a8936c33ac20918789a3974c05c08b3326d07f68fac2e59c6a56b67e0c |
| attempt-267-source-regression-20261213-144727-667.tgz | d7dfc991c58510671207cf8d52a19b5995d557d329937340890c360ba2398c9a |
| attempt-268-source-regression-20261213-153842-687.tgz | dfcbf88c38d670cdc099363b7783ab013721a43fed14e87c925b2a5837795f28 |
| attempt-269-lifetime-contract-20261213-232010-667.tgz | 9572385d5b65397f31265a3a9e7b681f070d037626a21b1ec2c12770dd78622f |
| attempt-271-source-audit-20261214-004553-671.tgz | f585b3e5c042264207adc4bd39b4182435ff222fd8f6ad2388de5a4454f941af |

</details>

## Credits

The local sleepable SRCU compatibility route uses Lilu and DebugEnhancer. The core and diagnostic groundwork belongs to watchthelight, InSnh-Gd, Mubai and upstream contributors. NullMoth provides the shared accelerator foundation, and NVIDIA open-gpu-kernel-modules supplies build headers. [MeowXE3](https://github.com/cuadra8998/MeowXE3) supplied the original 1.0.12 packaged Intel Vulkan ICD and libdrm used unchanged here, with credit to Mesa/ANV, Intel, libdrm and the NullMoth port contributors. Khronos supplies the Vulkan headers, glslang and SPIR-V validation tools used in my helpers. [ericek111's virtualized Xe3 work](https://github.com/ericek111/vibe-nullmoth-xe3-qemu) informed comparison research. [Mubai's pinned userptr work](https://github.com/yangyishuo1124/Mubai-s-Hackintosh-Logs/tree/f7164ac366a74dfcc641c2098c9908affd26a462) informed the later dynamic ownership comparison. Apple documents [CAMetalLayer](https://developer.apple.com/documentation/QuartzCore/CAMetalLayer), used for the presentation helper. Their different hardware and deployment results are not transferred to this Framework. See the [full credits](../TECHNICAL-FINDINGS.md#credits-and-references). The comparative synchronization source is credited to [Mesa contributors](https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/5074524788af6f390ce02f0f154f48a64104e70a/src/intel/common/intel_bind_timeline.h). [Mubai's pinned build recipe](https://github.com/yangyishuo1124/Mubai-s-Hackintosh-Logs/blob/180a42fafd1e1b8116bdc1f0312dec54be3812c5/.github/workflows/xe-build.yml) records the WTL fork, Linux and FreeBSD source lineage examined in the retirement audit. Third-party licenses remain with their respective projects.
