# Iteration log — project memory

Every run gets an entry here (append-only). This file survives across sessions
and agents — it's how we avoid re-learning the same dead ends.

Format (VM rig, from 2026-10-20):
```
## run-NNN[-label]  YYYY-MM-DD
- kernel: v7.2.10 + vm/patches (list) [+ uncommitted change]
- cmd: vm/run.sh --passthrough --test ... [--append/--modparams ...]
- result: verdict; key lines (res=, register values, errors)
- host: AMD-Vi / AER / vfio lines from host dmesg, or "clean"
- next: what to change next
```

Findings: `reference/findings.md`. Entries before "restructure 2026-10-20" are
bare-metal 7.1.3 runs, and several of their conclusions turned out wrong.

---

## project bootstrap  2026-07-15
- v7.1.3 cloned; patch 0001 (ca0132 AE7DBG) applies clean.
- Built minimal defconfig bzImage, booted card-absent in QEMU → SUCCESS.
- Confirms patch→build→boot→capture pipeline.

## MAJOR PIVOT  2026-07-16  (blacklist test)
- Blacklisting BOTH ca0132 AND snd_hda_intel → boot STILL hangs.
- Disproved "hang is in the audio driver" → it's earlier (PCI enumeration / boot).
- Led to the PCI-param investigation (nommconf, aspm, etc.) — see archive/.

## Plymouth found  2026-07-16
- Removing `splash` + adding debug-visibility params → **boots to login**.
- Plymouth (`splash`) was conflicting with the bridge during early KMS.
- FIX #1: drop `splash` permanently.

## snd_hda_intel isolation  2026-07-16
- Blacklist ca0132 only, allow snd_hda_intel → HANGS.
- The HDA **controller** driver hangs, not the codec.
- Module params tested blind (enable_msi, single_cmd, polling_mode, probe_mask).
  All failed — but blind (no instrumentation).

## Instrumented kernel built + booted  2026-07-16
- Built full CachyOS-config kernel `7.1.3-dirty` with patches 0001-0003
  (HDACTRLDBG prints across intel.c, controller.c, core/controller.c).
- Booted via limine `linux-ae7dbg` entry.
- Hang definitively at `pci_alloc_irq_vectors(PCI_IRQ_MSI)`.
- FIX #2: `snd_hda_intel.enable_msi=0` → past MSI, IRQ acquired.

## Concurrent-probe lockup found  2026-07-16
- AE-7 has TWO PCI functions (14:00.0 + 14:00.1), probed concurrently via async
  workqueue → hard CPU lockup (`clocksource: Watchdog remote CPU read timed out`).
- FIX #3: serialize `azx_probe_continue` with `azx_probe_serialize_mutex`.
- After fix: no more lockup; both functions probe sequentially.

## res=0x0 (UNSOLVED)  2026-07-16
- With MSI + serialization fixed, controller probes, but `probe_codec(addr=1)`
  returns `res=0x0` — codec never responds to vendor-ID query via CORB/RIRB.
- Tried: 32-bit DMA override, snoop-off (uncached buffers). `res=0x0` persists.
- AE-7's active probing destabilizes the PCIe bus (AHCI 16:00.0 dies → emergency
  mode because RAID root can't mount).
- Card works in Windows → hardware capable; Linux bridge init differs.

## NOT YET RUN: single_cmd=1  (the key remaining experiment)
- `snd_hda_intel.single_cmd=1` bypasses CORB/RIRB DMA, uses PIO immediate
  registers (controller MMIO — which the bridge DOES forward).
- Never tested WITH serialization + enable_msi=0 (the three blockers that foiled
  the early blind test are now fixed).
- If `res` becomes non-zero → PIO works, path to host audio.
- If `res=0x0` again → bridge can't forward HDA verbs at all → VFIO to Windows.

## current working state
- kernel/ tree has: patches 0001-0004 applied + serialization mutex + DMA/snoop
  bridge override + bulletproof bridge-detection logging.
- Host cmdline: `quiet nowatchdog rw root=UUID=... amd_iommu=on iommu=pt
  loglevel=8 ignore_loglevel snd_hda_intel.enable_msi=0` (no splash)
- snd_hda_intel currently BLACKLISTED on the host (bootable, safe state).
- linux-ae7dbg limine entry exists for instrumented-kernel testing.

## restructure  2026-10-20
- Moved to a VM rig. QEMU direct-boots a linux-stable v7.2.10 guest (vm/linux,
  series in vm/patches) with the card on vfio-pci. Guest root = host / read-only
  over virtio-9p. Output goes to logs/run-NNN[-label]/. No host reboot per change.
- Host: vfio-pci claims 1102:0010 at boot (host/setup.sh), replacing the global
  snd_hda_intel blacklist. pcie_acs_override=downstream,multifunction planned,
  to split IOMMU group 23 (all of chipset 2).
- Corrections (details in reference/findings.md):
  - The "PCI-ID collision" root cause was false. 1102:0010 under CTHDA is the
    correct upstream CA0132 entry. The CTHDA->GENERIC override (patch 0004 and
    the runtime override) removed caps the card needs.
  - So fix #2 (MSI hang) was self-inflicted: the stock driver never uses MSI.
    Fix #3 (concurrent-probe mutex) is unverified: no 14:00.1 ever showed in
    lspci.
  - Root is NVMe RAID0 (nvme0 on CPU lanes + nvme2 behind chipset 1), not SATA.
    The cause of the emergency-mode boot is unknown.
  - err=0 res=0x0 does not prove that RIRB DMA was lost. It also results when
    azx_send_cmd() fails and nothing is queued (probe_codec ignores the error).
  - host/isolate-card.sh searched a subsystem ID with lspci -d.
- Deleted (still in git history at 80f4339): PLAN.md,
  reference/complete-findings.md, reference/ae7-code-anchors.md,
  reference/archive/, patches/ (0001-0004, for 7.1.3), host/isolate-card.sh,
  host/blacklist-ca0132.conf, host/enable-iommu.md. kernel/ and build/ were
  already gone.
- The host may still have /lib/modules/7.1.3-dirty, /boot/*linux-ae7dbg* and the
  linux-ae7dbg limine entry. Unused; the user can remove them.
- next: user runs host/setup.sh + reboot; host/capture.sh; then
  vm/experiments.md from the top (emulated rig check first).

## research + flush patches  2026-10-20
- reference/research.md: three independent 2026 AE-7/AE-9 efforts (AffSeda,
  verzic/sb-ae9, bug 221614) find the ASM1083 rev 03 wedges after ~18 posted
  MMIO writes with no read between them; one read-back cures it.
- vm/patches/0002 (hdac bus flag flush_writes, auto-on for CTHDA,
  snd_hda_intel.flush_writes=0/1) and 0003 (ca0132 region 2 writes flushed).
  Emulated probe/play PASS with flush_writes=1 (run-026, run-027).
- run.sh --passthrough now traps BAR access by default (x-no-mmap=on);
  --mmap opts into real timing. hda-mmio.py reads back after each write.
- next: card in, host/setup.sh + ACS override, then the fast path in
  vm/experiments.md (w0-w4).

## card seated + w0-pio  2026-10-20
- host: setup.sh applied, pcie_acs_override active. bind.sh --check OK:
  14:00.0 on vfio-pci, IOMMU group 38 = bridge 13:00.0 + card only.
  Upstream port 0d:0a.0 (chipset 2). Link 2.5GT/s x1, ASPM off.
- capture-20261020-211211: only function 0 (no 14:00.1). Controller
  subsystem 1102:0081. Card caps: PM only (D2), no MSI. reset_method
  "pm bus". Bridge DevSta NonFatalErr+ already at boot.
- run-030-w0-pio (passthrough, trapped BARs, no driver): PASS.
  STATESTS 0x0002; IC verb codec 1 vendor 0x11020011 rev 0x00100918;
  AFG nid 0x01 subsystem 0x11020081, 23 widgets, power D0.
  Host dmesg: vfio enable/reset only. No AER, no IO_PAGE_FAULT.
- next: w1 (driver + flush patch, trapped BARs).

## w1-flush-trapped  2026-10-20
- run-031 (passthrough, trapped BARs, patches 0001-0003, ae7_debug=1):
  PASS. "Flush each register write" on; GCAP 0x6401 (64OK, ISS 4,
  OSS 6), driver_type 15 (CTHDA), caps 0x0085120f, msi 0, snoop 0.
- CORB/RIRB DMA works: CORB WP/RP 1/1, RIRB WP 1,
  RIRB[1] = 11020011:00000001. INTx irq 20.
- ca0132: "picked fixup Sound Blaster AE-7 for PCI SSID 1102:0081",
  "ca0132 DSP downloaded and running" (ctefx.bin). PCMs: CA0132 Analog,
  Digital, What U Hear.
- Host dmesg: vfio reset lines only.
- next: w3 (--mmap, flush on) = real timing. w2 (stock, trapped) held
  back: if the wedge is count-based it reproduces the bare-metal crash.

## w3-flush-mmap + w4-play  2026-10-20
- run-032 (--mmap = direct BAR access, real timing, flush on): PASS.
  AE-7 fixup picked, "ca0132 DSP downloaded and running".
- run-033 (--mmap, play): PASS. speaker-test plughw:0,0, 48 kHz S16 2ch,
  440 Hz sine, Front Left + Front Right. No IO_PAGE_FAULT, no xrun.
- Host dmesg for both: vfio reset lines only.
- Conclusion: patches 0002/0003 fix the probe at real timing in the VM.
  Audible output not yet confirmed by the user.

## w5-sweep + w6-headphone  2026-10-20
- New test vm/guest/tests/sweep.sh (TEST_ARGS "SECONDS [all|speakers|
  headphone]"): sets Output Select, Surround Channel Config, auto
  detect off, Master 60%, plays speaker-test -t wav.
- run-035 (--mmap, 30s Speakers 5.1 + 30s Headphone): PASS.
- run-037 (--mmap, 60s Headphone): PASS, 21 L/R cycles, no errors.
  Host dmesg: vfio resets only for both.
- Audible output: waiting for user report.

## no audible output: diagnosis  2026-10-20
- User hears nothing from any jack (headphones) in run-035/run-037.
- run-039 outdiag (new test: play + record What U Hear, dyndbg ca0132):
  loopback peak 25202 rms 13390 -> HDA stream reaches the DSP mix.
  PCM RUNNING, hw_ptr advances, converter 0x02 stream=5. Mixer puts all
  rc 0. select_out speaker -> hp path runs with no error.
- Codec pins (hp mode): 0x0b/0x0f/0x10 Pin-ctls 0x00, 0x11 0x40 OUT.
  AE-7 out_pins: 0x0b line out, 0x11 rear headphone, 0x10 C/LFE, 0x0f
  rear surround.
- run-040 with patch 0004 (log ca0113 reads): every ca0113 command gets
  handshake 0x210=0xaa, 0x860=1, 0x840=1. HP preset 30/2e=3f 30/30=3f
  48/0d=00 48/19=02 30/32=00; gain 48/11..14 = ff 2c f5 32.
- So: stream, DSP, pins, ca0113 commands all look right. Break is after
  the DSP (DAC/amp/relay) or in the jack used. Researching jack map.

## first audible output  2026-10-20
- run-043 w9-gpio-vol90 (--mmap, sweep "30 all 90", patch: AE-7 headphone
  mode also sets ca0113 GPIO 7 and 4): user HEARS Front Left/Right (no
  Center) on the 2nd-to-last rear jack (left to right), until the end.
- BAR2 GPIO: speakers 0x300=0x03 0x320=0x100; headphone 0x300=0x93
  0x320=0x104 (matches Kira's working end state). 0x100=0x600, 0x304=0xff.
- Open: which phase was audible (speakers/upstream vs headphone/GPIO).

## both outputs audible  2026-10-20
- run-045 w10-voice-vs-tone (sweep "30 all 90"): Speakers phase (voice,
  5.1) heard "Front Left / Front Right" on the 3rd-to-last rear jack
  (left to right) = Front out. Headphone phase (440 Hz tone) heard L/R on
  the 2nd-to-last rear jack = Headphone out.
- Kept the GPIO change as vm/patches/0005 (AE-7 headphone preset sets
  ca0113 GPIO 0, 7, 4). Not yet shown which of GPIO patch / Master 90
  made the headphone jack work; Front out worked on the upstream path
  once Master was 90 (earlier runs used 59-60 = about -40 dB twice).
- Rear and Center/Sub jacks not checked.

## microphone  2026-10-20
- New test vm/guest/tests/mictest.sh: beep, record rear mic N s, double
  beep, play the take back on Headphone. TEST_ARGS "SECS MASTER BOOST".
- run-047 w11-mic (mic in the rightmost rear jack, boost 0 dB, capture
  0 dB): user heard own voice on playback. Level low: peak 409, rms
  36-70 per second (speech about 2x floor). Rightmost jack = Mic/Line in.
- run-048 w12-mic-boost20 (Mic Boost 20 dB): PASS. peak 5423 (about
  -16 dBFS), speech rms up to 925, floor 240. Boost 20 dB is a sane
  default for this mic.

## patch 0005 not needed  2026-10-20
- run-049 w13-hp-no-0005 (series 0001-0004 only, sweep "20 headphone
  90"): user hears the L/R tone on the Headphone jack. BAR2 GPIO
  0x300=0x03 (GPIO 4 and 7 low), 0x320=0x100.
- So the earlier silence was the volume (Master 59-60 applied to both
  DAC amp and DSP). Dropped 0005 (AE-7 headphone preset GPIO {0,7,4})
  from vm/patches; recreate from this note if ever needed.
- Fix for the host = 0002 + 0003 only (0001/0004 are debug, inert).

## host DKMS package  2026-10-20
- Series reordered so the fix (0002, 0003) applies without the debug
  patches (flush_writes param moved after ctl_dev_id). Guest unchanged.
- host/dkms/mkdkms.sh: linux-stable v<base> + 0002 + 0003 ->
  vm/build/dkms/ae7-hda-<base>/ (core, common, controllers/intel,
  codecs/ca0132 + patched include/sound/hdaudio.h via NOSTDINC_FLAGS).
  Test build vs 7.2.10-1-cachyos headers (LLVM=1): OK, vermagic match.
- host/dkms/install.sh (root): dkms add/build/install to updates/dkms,
  guarded /etc/modprobe.d/ae7-vfio.conf (vfio-pci claims the card only
  when no DKMS snd-hda-intel exists for the running kernel), initramfs
  check. --uninstall restores the plain claim via host/setup.sh.

## host boot with DKMS  2026-10-20
- Boot OK; 14:00.0 on snd_hda_intel (card 2 "Creative"), "Flush each
  register write", "ca0132 DSP downloaded and running". No AER, no
  ahci/nvme/xhci errors. ("picked fixup  for PCI SSID" name is empty on
  the host only because SND_DEBUG_VERBOSE is off.)
- 43 x AMD-Vi IO_PAGE_FAULT, 14:00.0, address 0xfff40000, read, in
  ~6 s bursts, one per 0.683 s = 32768 frames at 48 kHz: the controller
  reads past the PCM ring end at each wrap; host IOMMU is in translated
  mode (no iommu=pt). VM never faulted (all guest RAM mapped).
- 70.2 s: azx_get_response timeout -> polling -> single_cmd (last cmd
  0x1161c0c0, DSP node 0x16), during a fault burst.
- power_save=0, runtime PM on: not PM.
- Proposed: host cmdline iommu=pt; driver-side ring padding = fallback.

## WORKING ON THE HOST  2026-10-20
- Host cmdline + iommu=pt (IOMMU default domain: Passthrough). DKMS
  ae7-hda 7.2.10 (0002 + 0003). User has sound (headphones) and mic.
- After ~220 s of use: 0 IO_PAGE_FAULT, no azx_get_response timeout, no
  single_cmd fallback, no AER/ahci/nvme/xhci errors.
- Host needs: DKMS modules, iommu=pt (the controller reads past the PCM
  ring end; translated IOMMU faults on it), mixer Master >= 90, Output
  Select per jack, Mic Boost 20 dB. pcie_acs_override is only for VFIO.

## final cleanup  2026-10-20
- ACS override not needed in host mode; user removes it from
  /etc/default/limine (only VM mode needs it).
- host/setup.sh keeps the guarded claim of host/dkms/install.sh;
  host/bind.sh --bind loads vfio-pci with --ignore-install; install.sh
  --uninstall removes the guarded file before restoring the plain one.
- Docs rewritten to the final state: README, AGENTS.md (host mode / VM
  mode), reference/findings.md (result, evidence), experiments.md
  (results table), ae7-outputs.md (outcome on this card).

## PipeWire resets Output Select  2026-10-21
- After a reboot: mic works, no headphone sound. Kernel side clean
  (DKMS driver, DSP loaded, iommu=pt, no faults). asound.state has
  Output Select = Headphone, live value = Speakers.
- Cause: ACP port options map to Output Select; headphones port "not
  available" (Line Out Front Jack off, jack 3 empty), speaker port
  "unknown". WirePlumber never saves/restores unavailable routes, so it
  selects output-speaker at login and writes Speakers.
- api.alsa.soft-mixer = true: still reset. api.alsa.disable-mixer-path
  = true: Output Select stays Headphone across wireplumber and full
  pipewire restarts and a stream start; sink volume still drives Master.
- Rule in host/wireplumber/51-ae7.conf; README install step added.

## kernel 7.3.4: card silent, DKMS rebuilds itself now  2026-11-15
- 2026-11-14 update 7.2.10 -> 7.3.4: 71-dkms-remove removed
  ae7-hda/7.2.10 with the old kernel (last kernel -> deleted from the
  DKMS tree); BUILD_EXCLUSIVE_KERNEL ^7.2.10- kept the install hook from
  building it for 7.3.4. Guarded claim worked: card on vfio-pci, no
  driver, no relay click at boot.
- 0002 + 0003 apply on v7.3.4 and v6.18.60; hdac_bus bitfields still
  fit (13 -> 14 bits, no layout change). 7.3 adds
  access_sdnctl_in_dword (Hygon) only.
- New package ae7-hda/<date>: host/dkms/ae7-build.sh is the DKMS MAKE
  step. Sparse partial clone of github.com/gregkh/linux at v<base>
  (3 s, 15 MB; git.kernel.org ignores --filter: 296 MB, 60 s), commit
  checked against git.kernel.org ls-remote, git apply patches, upstream
  Makefiles with obj-m cut to the one module. The Arch dkms hook builds
  every /usr/src package for a new kernel; dkms build re-adds a package
  that was deleted from the tree.
- Test builds as user OK for 7.3.4-1-cachyos and 6.18.60-2-cachyos-lts.
- First install.sh run: no sound. 7.3.4: dkms appends LLVM=1 to MAKE
  for clang kernels, ae7-build.sh took 2 args only -> "usage" error.
  6.18: dkms installed snd-hda-intel + ca0132 only. snd-hda-core and
  snd-hda-codec have the stock srcversion (0002 changes only
  hdaudio.h; srcversion sums only .c files in the module dir), and
  dkms install without --force skips "already installed" modules.
  The old install.sh used --force; the pacman hook does not. Guarded
  claim saw snd-hda-intel and stood down: 6.18 had patched intel on
  a stock core (no flush in init_cmd_io). Not booted.
- Fix: ae7-build.sh passes VAR=VALUE args to make and adds ae7-tag.c
  (MODULE_INFO ae7_hda) to each module, so srcversion differs; checks
  the tag. mkdkms.sh test build passes LLVM=1 like dkms and fails on
  a stock srcversion. Claim needs all four modules in updates/dkms.
  install.sh checks all four (updates/, tag, flush_writes) and runs
  dkms uninstall for a kernel that fails. Test builds OK on both.

## host on SbAe9-Drv 0.13.0 (test)  2026-11-28
- 7.3.6 / 6.18.65 update: the dkms hook ran ae7-build.sh, git clone of
  github.com failed ("Failed to connect ... after 0 ms"). No ae7-hda for
  the new kernels; cause not found (systemd-resolved restarted 45 s
  before). install.sh rerun by hand: OK on both.
- SbAe9-Drv 0.13.0 (github.com/3xHelix/SbAe9-Drv): own PCI driver for
  AE-9/AE-7. posted_flush = our flush_writes (auto behind ASMedia), plus
  dma_pad: 64 KB after every DMA buffer, so the bridge read-ahead stays
  mapped (no iommu=pt). AE-7 start-up, DAC (ES9018K2M) and Direct Mode
  from Windows captures. Firmware: AE-9 image from AECMDMasterInstaller.
- Installed from source (DKMS, /usr/local/bin tools), ae9-ae7-enable.
  ae7-hda DKMS stays as the fallback (all four modules, 7.3.6/6.18.65).
- First boot: ca0132 still had the card. libkmod ignores the install
  command of a module with a softdep: our "softdep snd_hda_intel pre:
  vfio-pci" stopped their "install snd_hda_intel" hook (driver_override
  before load), and their udev rule lost the race. Softdep now
  commented out in /etc/modprobe.d/ae7-vfio.conf.
- Second boot: their driver has the card. posted_flush on, 64 KB pad,
  BAR2+0x4 0x00810009, 0x1c 0x00880680 (as Windows), 536 + 278 verbs
  and 64 SCP msgs, 0 errors, DAC unmuted after read-back. Host clean.
- iommu=pt removed: "DMA: 32-bit mask, through the IOMMU", no
  IO_PAGE_FAULT at boot. Without pt the ae7-hda fallback stops playing
  after a few seconds (IO_PAGE_FAULT at the ring end). Longer test
  (rates, mic, suspend) pending.
- Back to ae7-hda: ae9-ae7-enable --disable --stock, softdep back,
  WirePlumber 51-ae7.conf back, iommu=pt back.

## SbAe9-Drv: mic freeze on capture FIFO error, patched  2026-11-29
- Mic (SD0, 48 kHz S32, 8192-frame buffer) froze 3 times in one evening
  after 10-40 min (Discord, often with a game): the same buffer loops
  (100 % equal at +8192 frames), LPIB moves at 48 kHz, no xrun, no log.
- Frozen SD0 0x80 = 0x28100006 (STS FIFOE), after reopen 0x20100006.
  CTL = RUN|IOCE, FEIE off. IRQ 41 at 46/s frozen (playback only), 93/s
  good: while FIFOE is set the input DMA stops its writes and IOC.
- Test: W1C of FIFOE only (debugfs cmd "w0 80 08100006", rb 0x20100006)
  -> live audio at once, 93/s, same trigger_time. No restart needed.
  The in-tree driver sets FEIE and clears SD_STS, so ae7-hda was safe.
- v3 (FEIE on SD0-SD3, count in debugfs state, W1C only), srcversion
  446853DDB0AA8686BF01BF3, iommu=pt off: boot SD0 0x2010000e. Under
  stress-ng + fio on nvme2: 1 FIFO error at 829 s, cleared, no freeze,
  but the mic stuttered: splices at phases 940 and 1023 of each
  1024-frame period (9x mean step). DMA writes ~83 frames behind LPIB
  after the error. Reopen under the same load: splices gone.
- v4 (~/ae7-backup/sbae9-capture-fifo-error.diff): v3 + snd_pcm_stop_xrun
  on FIFOE, so the prepare resets the stream (SRST, BDL). srcversion
  BDC14C24ED660BB6A75B349, tree ~/src/sbae9-ae9-driver-0.13.0-fifo.
  Upstream report: ~/ae7-backup/sbae9-capture-fifo-issue.md.
- v3 kept, iommu=pt back on: 0 FIFO errors in 80 min (stress-ng + fio
  and normal use), mic-check ok throughout. Without pt: 4 errors in
  ~2 h. Inference: IOMMU translation latency overflows the 256-byte
  input FIFO. Game + Discord sessions with pt still to check.

## SbAe9-Drv 0.13.1 test build e8f03c2  2026-11-30
- From the maintainers (tarball, srcversion FAF52EF6CA6F5439DA475EC):
  INTCTL off under chip->lock before the shutdown power-down (our IRQ
  fix), every running stream stopped at shutdown, extractor install.
  No mic diff (no FEIE). Host runs it, iommu=pt on.
- Shutdown "irq 41: nobody cared" storm gone (reboots, power-off).
- Mic: 2 freezes in 6 h with iommu=pt (without pt: about 1 per 30 min).
  iommu=pt makes FIFO errors rarer, but does not stop them: the driver
  must handle FIFOE (v4 diff).

## back to ae7-hda; boot relay clicks, patches 0005 + 0006  2026-11-30
- SbAe9-Drv dropped: the mic freezes on a capture FIFO error (FEIE off),
  and it has no clear advantage over ae7-hda for this host.
- Relay click at boot on ae7-hda: ON -> OFF -> ON; SbAe9: ON only.
  Cause (source review, not traced): init selects Headphone (auto
  detect on, ACM jack sensed). alsactl restore then writes
  "HP/Speaker Auto Detect" = off before "Output Select" = Headphone.
  Auto detect off selects the stale out_enum_val (0 = Speakers): the
  switch chip regs 0x2e/0x30 go 3f -> 00 -> 3f. SbAe9 skips an
  unchanged output write.
- 0005: auto detect off keeps the output that auto detect selected
  (out_enum_val = cur_out_type, notify Output Select). In FIX_PATCHES.
  Applies on v7.2.10/ae7, v7.3.6, v6.18.65; mkdkms test builds OK for
  7.3.6 and 6.18.65. Not committed on vm/linux ae7 yet.
- Switched back (SbAe9 removed, install.sh, 51-ae7.conf), booted 7.3.6
  with iommu=pt: snd_hda_intel + flush_writes, DSP running, no AER /
  IO_PAGE_FAULT. Output Select = Headphone, EQ Band5 = 24, stored.
- Warm reboot with 0005: 2 clicks at boot (was 3). Guess, by source:
  ca0132_alt_init() (AE-7) sets 0x30:0x32 = 0x3f before the DSP
  download, select_out sets 0x00 (headphones) after it. SbAe9: 0x32 =
  FPHPCenterLFE_SelPin; Windows writes only the selected output's
  value; Kira skips it.
- 0006: no 0x32 write in ca0132_alt_init() for the AE-7. In
  FIX_PATCHES; mkdkms test builds OK for 7.3.6 and 6.18.65.
- 0005 + 0006 (ca0132 srcversion 879BE34438D53D7D206DA96): DSP
  running, Headphone, no AER / IO_PAGE_FAULT. Cold boot after power
  off: OK. Warm reboot: 0 clicks at teardown, 2 at boot, as with 0005
  alone. So 0006 gives no change that can be heard on a warm reboot.
- Inference: ca0132 leaves the relays on at shutdown. On a warm
  reboot the card reset drops them (click), then select_out sets
  Headphone (click). SbAe9 turns the outputs off at shutdown
  (run.c:903-908): 1 click there, 1 at boot.
- Confirm at boot: snd_hda_codec_ca0132.dyndbg=+p, then journalctl -k
  shows the select_out / switch_put / output_select order.

## DKMS fetch failure of 2026-11-28: retries  2026-11-30
- make.log (from the 11-28 session): git clone of github.com "Failed to
  connect to github.com:443 after 0 ms: Could not connect to server" at
  19:50:58. The journal of 11-28 is rotated out.
- 0 ms with "Could not connect" = connect() failed at once (no route or
  refused), not DNS ("Could not resolve host") and not a timeout. Same
  text with a closed local port.
- pacman.log: 19:50:11 cachyos-settings post_upgrade restarted
  systemd-resolved (Discord still connected at 19:50:20: not the cause).
  19:50:55 35-systemd-udev-reload.hook: udevadm trigger -c change on all
  devices; udevd applies .link files again (10-wol-enp8s0.link,
  WakeOnLan=magic, r8169). 19:50:58 dkms hook: fetch fails.
- Guess, not confirmed: the udev trigger reset enp8s0 for some seconds.
  Test (user, attended): sudo udevadm trigger -c change -s net, watch
  ip monitor link / journalctl -kf for "Link is Down".
- ae7-build.sh: clone, sparse-checkout (blob fetch) and ls-remote run up
  to 6 times, 10 s apart (50 s). Tested: normal mkdkms build OK; with a
  closed mirror port 6 tries, then "cannot fetch", exit 1.
