# NT36672 (Novatek) panel off/on — what failed, why, and what works

2026-12-14. Gemini PDA 4G unit with the Novatek NT36672 panel + NT36772 TDDI touch
(LK lcm `aeon_nt36672_fhd_dsi_vdo_x600_xinli`). Goal: let it suspend. Until now
gemini-suspend-prep refused, because geminipda-drm panel-pm only knew the SSD2092 panel.

## Summary

**What failed:** two attempts that did *not* follow the vendor's way of driving this
panel:

| attempt | branch / commit | what it did | result on glass |
|---|---|---|---|
| Plan A | `novatek-panel-pm-a` 015de82 | off: 0x28/0x10 + bias off; on: bias on + 0x11/0x29, no reset, no init table (hoped the panel keeps its registers) | pale lavender/white screen, thin blue line |
| Plan B | `novatek-panel-pm-b` 46b6111, ca966ec | on: reset + the vendor table **minus the 17-byte gamma packets** (they do not fit the 16-byte VM_CMD slot), sent through VM_CMD in video mode | identical white screen |

The driver reported success both times (every VM_CMD_DONE, err 0), so the bias stayed on
behind a white screen for minutes. Afterwards the panel showed **image retention** and
washed-out colours once; a USB charging-mode boot brought the colours back, but some
retention remains.

**Why:** losing VSP/VSN resets the NT36672's registers. This module's MTP carries no usable
gamma, so the vendor's tuned gamma (the 17-byte `B0..BB` packets on pages 0x20/0x21) is
*required*. And the vendor never sends this panel's commands through VM_CMD: resume,
suspend and the 2 s ESD check all stop video and use the **DSI command queue in command
mode**, which carries packets of any size.

**What works:** do exactly what the vendor does (branch `novatek-stage2`, f630c99):

- off: backlight off; command-mode window (video stopped, MODE 0): 0x28, 50 ms, 0x10,
  120 ms; video back; 10 ms; ENN/ENP low (reset left released, as stock)
- on: window: RESET low, ENP/ENN, 20 ms, lp3101 VPOS/VNEG (read back), RESET 1/0/1, the
  **full 183-packet vendor table incl. gamma**, 11 + 120 ms, 29 + 10 ms
- **gate** before video restarts: 0x0A must be 0x9C, and gamma/CMD2 registers read back
  must equal the table; otherwise bias off and reset held at once, so a wrongly
  initialised panel is never shown or left biased
- touch as the vendor nvt_ts_suspend/resume: deep sleep (`50 11` @ 0x01) before, and
  bootloader reset (`00 69` @ 0x62) + rebind after (for now in gemini-suspend-prep)

Proven step by step, each with the user's OK (see Results below): 0x0A read via the window
(0x9C); 0x28/0x29 via the window; gate on the live panel; 5 manual off/on cycles; 2
lid-close SPM suspends. Every gate PASS, on in ~250 ms, image, colours and touch normal.

Lessons for this driver:
1. On a new panel, reproduce the vendor sequence 1:1 *including the transport* (command
   mode vs VM_CMD) before shortening anything.
2. Never trust "commands acknowledged". Read the panel back, and drop to the safe state
   within about a second when it is wrong.
3. Test reversible things first (reads, then 0x28/0x29, then power).

## Branches (pushed as they are, including the failed attempts)

- `gemini-touch-autodetect` 800f382: both touch nodes enabled (base for all below)
- `novatek-panel-pm-a` 015de82: Plan A (failed)
- `novatek-panel-pm-b` 46b6111, ca966ec: Plan B (failed)
- `novatek-cmdq-read` d227006, e0678d7: stage 0/1 on the pre-Plan-A driver (window read,
  0x28/0x29)
- `novatek-stage2`: stage 0/1 + Plan A's detection (cherry-pick) + f630c99 stage 2 (the
  working sequence) + this document

## gemini-suspend-prep change (gemini-debian rootfs, installed on the test unit)

```diff
@@ -16,6 +16,12 @@
 #     send are gone: the driver does the full sequence.
 #   - Touch: reset + re-init after resume (driver rebind), else ghost touches
 #     after the lid was shut.
+#   - Novatek NT36672 + NT36772 TDDI units (2026-12-14): the kernel cycles this
+#     panel only with geminipda_drm nt36672_suspend=1 (command-mode stock
+#     sequence with read-back gate). Touch as the vendor nvt_ts_suspend/resume:
+#     deep sleep (50 11 @ fw address 0x01) last thing before sleep; after
+#     resume (panel already re-initialised by the kernel) bootloader reset
+#     (00 69 @ 0x62), then driver rebind.
 #   - USB port power off while asleep (~15 mA, gemini-nixos docs/spm-sleep.md
 #     "Off-SoC split"): GPIO 94 usb1-drvvbus, 72 sw7226-en, 70 fusb301a-sw-en,
 #     107 otg-drvvbus go low (the stock default; our DT hogs them high), and
@@ -39,6 +45,8 @@
 fail() { log "refusing suspend: $*"; exit 1; }
 
 l0() { busybox devmem 0x1400b02c 32; }	# OVL0 layer 0 enable
+NVT=/sys/bus/i2c/drivers/novatek-nt36xxx
+NVT_DEV=4-0062
 PP=/sys/module/geminipda_drm/parameters
 dpms() {	# every active session that runs a Wayland compositor
 	# (by its socket, not logind's Type: a Plasma started from greetd's
@@ -84,6 +92,9 @@
 	[ "$(cat /sys/class/power_supply/bq25890-charger-0/online 2>/dev/null)" = 0 ] || fail "on external power"
 	[ "$(cat $PP/panel_suspend 2>/dev/null)" = Y ] || fail "kernel panel power-off not active (geminipda_drm panel_suspend)"
 	[ "$(cat $PP/panel 2>/dev/null)" = on ] || fail "panel-pm state is '$(cat $PP/panel 2>/dev/null)', not on"
+	if [ -e $NVT/$NVT_DEV ]; then
+		[ "$(cat $PP/nt36672_suspend 2>/dev/null)" = Y ] || fail "NT36672 panel power-off not enabled (geminipda_drm nt36672_suspend)"
+	fi
 
 	echo ff > /sys/devices/virtual/workqueue/cpumask
 	for c in 9 8; do echo 0 > /sys/devices/system/cpu/cpu$c/online 2>/dev/null; done
@@ -116,6 +127,9 @@
 		fail "display layer still on (L0 $(l0); login screen?)"
 	fi
 	usb_off
+	if [ -e $NVT/$NVT_DEV ]; then
+		busybox i2ctransfer -f -a -y 4 w2@0x01 0x50 0x11 && touch $S/nvt-sleep || log "touch deep sleep failed"
+	fi
 	touch $S/active
 	BAT=/sys/class/power_supply/mt6351-battery
 	log "ready: A72s off, $conn (wifi was $(cat $S/wifi), bt $(cat $S/bt)), display off, usb $([ -e $S/usb ] && echo off || echo on); battery $(cat $BAT/capacity 2>/dev/null)% $(cat $BAT/charge_now 2>/dev/null) uAh"
@@ -128,6 +142,13 @@
 	# recalibrates against the keyboard when the lid is shut -> ghost touches
 	# after opening. Rebind = the probe's reset + init (fresh baseline).
 	# (Driver has no PM ops yet; proper fix = ssd2092 resume.)
+	if [ -e $S/nvt-sleep ] || [ -e $NVT/$NVT_DEV ]; then
+		rm -f $S/nvt-sleep
+		busybox i2ctransfer -f -y 4 w2@0x62 0x00 0x69 || log "touch bootloader reset failed"
+		sleep 1
+		[ -e $NVT/$NVT_DEV ] && echo $NVT_DEV > $NVT/unbind
+		echo $NVT_DEV > $NVT/bind || log "novatek touch rebind failed"
+	fi
 	if [ -e /sys/bus/i2c/drivers/ssd2092/4-0053 ]; then
 		echo 4-0053 > /sys/bus/i2c/drivers/ssd2092/unbind
 		echo 4-0053 > /sys/bus/i2c/drivers/ssd2092/bind || log "touch rebind failed"
```

Also on the test unit: `/etc/modprobe.d/geminipda-drm.conf` gained
`options geminipda-drm nt36672_suspend=1`.

## Open items

- Move the touch deep-sleep/reset into the nt36xxx driver (PM ops) instead of the script.
- Drop the test-only parameters (`panel_dcs_read`, `panel_dcs_test`, `panel_nt_verify`)
  or keep them as debug.
- Retention on the test unit: watch whether it fades.

---

# Appendix A — init-sequence review (written before Plan B)


2026-12-14. Read-only review for Plan B (stock panel power-off/on on the Novatek
NT36672 + NT36772-TDDI unit). Nothing was built, flashed or changed on the phone.

## Inputs

- Vendor 3.18 LCM driver `aeon_nt36672_fhd_dsi_vdo_x600_xinli` (`novatek/k318-lcm.c`);
  LK copy `novatek/lk-lcm.c` — the live `init_setting[]` is byte-identical (diffed).
- Port: `geminipda-drm.c` panel-pm (`geminipda_panel_send/on/off`), `geminipda-ssd2092-init.h`.
- Vendor 3.18 `video/mt6797/dispsys/ddp_dsi.c` (`DSI_set_cmdq_V2`), `videox/primary_display.c`
  (`primary_display_resume`), from `~/src/k318` in WSL.
- Mainline: `panel-novatek-nt36672a.c`, `panel-novatek-nt36672e.c` (torvalds/master),
  `mediatek/mtk_dsi.c` (v6.6.57).

## 1. What the table is

Live `init_setting[]` (the `#if 1` branch): 183 packets + 2 delays.

| packet size | count | what |
|---|---|---|
| 2 bytes (cmd + 1 param) | 159 | page selects `FF xx`/`FB 01`, CMD2 single-byte registers (pages 0x20, 0x24, 0x25, 0x26, 0x27), `51/53/55`, `36 03`, `11 00`, `29 00` |
| 13 bytes (cmd + 12) | 6 | gamma `B3`, `B7`, `BB` on pages 0x20 and 0x21 |
| 17 bytes (cmd + 16) | 18 | gamma `B0 B1 B2 B4 B5 B6 B8 B9 BA` on pages 0x20 and 0x21 |

The 24 gamma packets are one contiguous block: `FF 20, FB 01, B0..BB` (R/G/B positive),
`FF 21, FB 01, B0..BB` (R/G/B negative). Page 0x21 repeats page 0x20's values exactly.
Everything else is 2 bytes and already fits the VM_CMD slot.

(Not gamma: the `B3/B4/B5` 1-param writes on page 0x24 are GOA settings, keep them.)

## 2. Which commands are needed after a full power-off vs. only at cold boot

- **No cold-boot-only commands exist in the table.** There is no MTP/OTP programming
  sequence, no ID read, nothing conditional. LK runs the whole table at cold boot and the
  stock kernel runs the *same* whole table on every resume (`lcm_resume` = `lcm_poweron` +
  `lcm_init`), so stock never relies on anything persisting.
- **After a reset pulse every CMD2 register reverts to its MTP/IC default.** Stock resume
  pulses reset (1/0/1), so on the stock path all 159 short writes are required: page
  0x20/0x24/0x25/0x26/0x27 are power, GOA timing and source settings specific to this
  module; skipping them is not an option. `36 03` (MADCTL: flip) is also required — the
  older vendor table (`#else`) lacks it, so without it the picture would come up mirrored.
- **Only the gamma block is a candidate for omission** — see §3.

## 3. Does the NT36672 keep a usable gamma if the gamma writes are skipped?

Evidence that the panel carries its own gamma in MTP and that the writes are a tuning overlay:

1. **The vendor's own older table has no gamma at all.** The `#else` branch of the same file
   (dead code, an earlier revision of this exact module's init) is the live table *minus*
   the whole gamma block and minus `36 03`; it ends `51/53/55`, `11`, 120 ms, `29`, 200 ms.
   So this module was brought up and displayed without any gamma writes; the gamma block was
   added later by the module maker (xinli) as tuning.
2. **Mainline `panel-novatek-nt36672a.c` (Tianma FHD, Poco F1)** sends no gamma registers
   at all: only page-select and 1-byte register writes; the panel shows correct colours from
   its MTP gamma. (`panel-novatek-nt36672e.c`, by contrast, writes a full `B0..BB` set on
   pages 0x20/0x21 exactly like ours — same register layout, so the register map matches.)
3. **`FB 01` after each `FF xx`** is Novatek's "don't reload this page from MTP" switch
   (mainline nt36672e names it `nt36672e_enable_reload_cmds()`; Novatek vendor tables
   commonly comment it "don't reload MTP"). Its existence means each CMD2 page has an MTP
   image that the IC loads after reset; registers not written keep that MTP value.

What we can *not* know without measuring: whether this module's MTP gamma equals the table.
Module makers often burn the same curve into MTP and also send it in the init code; or the
MTP holds the IC's generic default and the tuned curve exists only in the table. If they
differ, skipping the block gives a slightly different tone curve (brightness/contrast/colour
balance), not a broken picture — the curve is monotonic 10-bit data either way.

**Test to decide (cheap):** Plan B with gamma skipped, then compare against a cold boot on
the same test image (grey ramp + R/G/B ramps, photo under fixed exposure, or just the user's
eye). If indistinguishable, ship without gamma. A DCS read-back of `B0..BB` on pages 0x20/0x21
right after cold boot (needs a BTA read, i.e. command mode — §5) would settle it exactly.

## 4. Can a 16-param gamma register be written in two packets?

- **No offset/continue mechanism is known for Novatek CMD2 registers.** Unlike SSD2092's
  `0xC3` (first param = start offset, which is how the port split it), NT36672 `B0..BB`
  take the values positionally from param 1. DCS `0x3C` (write_memory_continue) applies to
  frame memory only. No public NT36672 datasheet; no driver (mainline nt36672a/e, nt36523,
  vendor tables) ever splits these registers.
- **Short write (cmd + 15 params = 16 bytes):** DDICs latch params as they arrive, so this
  would most likely set the first 15 bytes and leave byte 16 (the low byte of the 8th 10-bit
  point of each register) at its MTP value. That is a silent partial overlay of unknown result
  — worse than either full gamma or no gamma. Not recommended.
- Writing only the 13-byte `B3/B7/BB` (they fit) without `B0..B2` etc. would mix tuned and
  MTP points within one curve — also not recommended. Either all 24 gamma packets or none.

## 5. Can the DSI carry 17 bytes?

### VM_CMD slot: no (hardware)
`DSI_VM_CMD_DATA` is 0x134–0x143 = 16 bytes; 0x144 is `DSI_CKSM_OUT`. The vendor
`DSI_set_cmdq_V2` video branch has **no length check** and would scribble past 0x143 for a
17-byte packet — the vendor simply never sends long packets in video mode. The port already
proved on SSD2092 that oversize VM_CMD packets come out cut short (hue shift).

### How stock does it: command mode
`primary_display_resume()` calls `disp_lcm_resume()` **before** `dpmgr_path_start()`, i.e.
with DSI just powered and `DSI_MODE_CTRL.MODE == 0` (command mode). `DSI_set_cmdq_V2` then
takes the cmd-mode branch: header word + payload into `DSI_CMDQ` (DSI0 base + 0x200),
`DSI_CMDQ_SIZE` = 2 + count/4, trigger via `DSI_START`. The command queue holds far more
than 17 bytes. Only after the whole table is sent does stock set video mode and start.

### Doing the same in geminipda-drm (option "CMDQ")
Mainline `mtk_dsi_host_transfer()` shows the minimal sequence on a running video stream:
`DSI_START = 0` → `DSI_MODE_CTRL = 0` → wait `VM_DONE` (INTSTA bit 3, ≤500 ms) →
`wait_for_idle` → write CMDQ (0x200…), `DSI_CMDQ_SIZE` (0x60) → `DSI_START` 0→1 →
wait `CMD_DONE` (INTSTA bit 1) → restore `DSI_MODE_CTRL` → `DSI_START` 0→1.

What it touches / risks:
- It stops and restarts LK's video stream (the port has so far only ever *added* VM_CMD
  packets to a running stream). RDMA0 keeps fetching; while DSI is in command mode RDMA
  may flag underflow — harmless while the panel is in reset/sleep, but it must come back
  cleanly. The restore must write back LK's exact `DSI_MODE_CTRL` (Plan A: 1 *or* 3).
- Best shape: do the switch **once per resume**, send the whole init table (or only the
  gamma block) in command mode while the panel is dark, restore video before `0x11`/`0x29`
  (or before 0x29 at the latest). That is stock's order and avoids 24 mode flips.
- New code path in a driver whose rule is "LK's DSI setup kept"; needs a fresh user OK
  (CORE RULE 5 exception covers targeted panel writes, not DSI mode changes), the same
  safety rules (timeouts on every wait, safe state on any error, video restored on every
  exit path), and a test that video comes back after an aborted sequence.
- It would also enable DCS *reads* (BTA), which §3's exact read-back test needs.

## 6. A cheaper Plan B variant worth testing first: bias off without reset

The NT36672's registers live in its digital core, powered from VDDI (VIO18 1.8 V, shared
with touch, never switched by Linux). Stock asserts reset only on the way back up
(`lcm_poweron`: `SET_RESET_PIN(0)` first, then the 1/0/1 pulse) — its suspend itself only
does `28`, `10`, and bias off. If resume skips the reset pulse:

    suspend: 28, 50 ms, 10, 130 ms, ENN low, ENP low           (reset NOT asserted)
    resume:  ENP/ENN high, 20 ms, lp3101 VPOS/VNEG (read back), 11, 120 ms, 29

then CMD2 state (including gamma and `36 03`) may survive and no init table is needed at all
— all packets ≤ 2 bytes. Unverified: whether the IC tolerates AVDD/AVEE loss without a reset
(Novatek power-off sequences normally put reset low *after* sleep-in and bias off, but that
is to save leakage, not a register-retention requirement). Failure mode is visible (wrong
or no image) and recoverable by the full path. This is a test, not a recommendation to ship
without checking.

## 7. Touch caveat for any variant with reset or bias-off

The touch is the NT36772 TDDI at i2c4 0x62, **in the same chip** as the display driver.
The port's `novatek-nt36xxx` driver has no suspend/resume handling and attaches only to a
chip LK already started. A display reset (and possibly bias loss) restarts the touch MCU;
the vendor touch driver does `nvt_bootloader_reset()` + `nvt_check_fw_reset_state()` after
LCD resume. Plan B therefore likely needs a touch resume step (or at least a check that
touch still reports after a cycle). Test touch after every Plan B cycle.

> Update 2026-12-14: the parent session's revised **Plan A** is exactly this variant
> (mt6797-suspend's `bias_check` refuses SPM sleep with the bias on, so sleep-in alone
> cannot suspend). Its on-device result decides whether Plan B (§8 steps 2-3) is needed.

## 8. Recommendation (order to try)

1. **B-noreset** (§6): bias off/on, no reset, `11`/`29` only. Smallest change, no long packets.
2. **B-nogamma**: full stock power sequence with the reset pulse and the table minus the gamma
   block (`FF 20/FB 01 + 12 regs`, `FF 21/FB 01 + 12 regs` removed: 183 → 155 packets, all
   2 bytes). Compare picture against cold boot (§3 test).
3. **B-cmdq** (§5): only if 2 shows a visible difference — command-mode window for the gamma
   block (or the whole table), needs a separate user OK for touching DSI mode.

In all cases: keep `36 03`, keep `51/53/55`, test touch (§7).

---

# Appendix B — stock-faithful design, staged tests and results


Status: design only. Nothing here has been built or run. The phone is back on the in-tree
module (panel-pm "unavailable" for NT36672), as before Plan A.

## What went wrong (Plan A and Plan B, 2026-12-14)

| | driver result | screen |
|---|---|---|
| Plan A: 28/10 + bias off; bias on + 11/29 | all VM_CMD_DONE, 192 ms, err 0 | pale lavender/white, thin blue line, painted slowly |
| Plan B: same off; reset 1/0/1 + 155-packet table | all VM_CMD_DONE, 2110 ms, err 0 | identical |
| touch MCU bootloader reset (00 69 @ i2c4 0x62) on that screen | — | no change |

Both screens stayed on for minutes with the bias up. After that: washed-out colours, bright
corners and a failed boot on the next forced reboot. A USB charging-mode boot brought the
colours mostly back. Image retention remains (fading, permanence unknown).

**Leading hypothesis** (not proven): with DSI0 in **burst** video mode (MODE 3, VFP only
10 lines; SSD2092 used MODE 1 with VFP 76), VM_CMD packets raise VM_CMD_DONE but never reach
the panel correctly. That explains why both plans look identical. It also means that in
Plan A the 0x28/0x10 never arrived, so the bias was cut on a panel still in display-on.
The vendor **never** sends lcm commands through VM_CMD on this panel: resume, suspend and
its ESD check all use command mode.

**Second lesson:** the driver could not tell that the panel was broken. "Success" left the
bias on with a white, undriven-looking screen for minutes. The new design must *read the
panel back* and drop to the safe state within about a second if the answer is wrong.

## What stock does (vendor 3.18, mt6797, this lcm)

Suspend (`primary_display_suspend`):
1. touch: `nvt_ts_suspend` — I2C `50 11` to fw address 0x01 (deep sleep), irq off, 50 ms
   (WAKEUP_GESTURE = 0)
2. `dpmgr_path_stop` → `ddp_dsi_stop`: **DSI_MODE_CTRL = 0 (command mode)**, wait
   INTSTA.BUSY (bit 31) clear
3. `dpmgr_path_reset`
4. `disp_lcm_suspend` → lcm_suspend **in command mode** (DSI_CMDQ @ +0x200):
   28, 50 ms, 10, 120 ms, 10 ms, ENN low, ENP low (reset not touched)
5. `dpmgr_path_power_off` → DSI HS off, ULPS, clocks off

Resume (`primary_display_resume`):
1. `dpmgr_path_power_on`, `dpmgr_path_reset`, path config — DSI stays in **command mode**
2. `disp_lcm_resume` → lcm_resume in command mode: RESET 0, ENP 1, ENN 1, 20 ms,
   lp3101 VPOS/VNEG, RESET 1/10 ms/0/10 ms/1/20 ms, **the full 183-packet table including
   the 17-byte gamma**, 11 + 120 ms, 29 + 10 ms
3. `dpmgr_path_start` → DSI_MODE_CTRL = burst (3), start; `dpmgr_path_trigger`
4. touch: `nvt_ts_resume` — "make sure display RESX and mipi dsi cmds sent before this":
   bootloader reset (`00 69` @ 0x62), wait for RESET_STATE_REK, irq on

ESD check (every 2 s in stock, `esd_check_enable = 1`, table: reg 0x0A, expect 0x9C), in
video mode (`disp_recovery.c _esd_check_config_handle_vdo`): wait RDMA0 EOF → **stop video
mode** → command-mode DCS read 0x0A → **start video mode** → retrigger the path. So stock
already stops and restarts this panel's video stream about every 2 seconds for a read.
That gives a stock-blessed primitive to build on.

## Design

All panel traffic moves from VM_CMD to the **command queue** (DSI_CMDQ +0x200, CMDQ_SIZE
+0x60, CMD_DONE = INTSTA bit 1) inside a **command-mode window**. That is the same sequence
as stock's ddp_dsi_stop/start and mainline `mtk_dsi_host_transfer`:

    wait for frame end (RDMA0 EOF or line counter past VACT)
    DSI_START = 0; MODE_CTRL = 0; wait INTSTA.BUSY clear (timeout)
    ... commands (write CMDQ, CMDQ_SIZE, START 0->1, wait CMD_DONE, timeout each) ...
    MODE_CTRL = LK's value (3); DSI_START = 1

Long packets up to the CMDQ size (far above 17 bytes), so **the full stock table with
gamma** goes out unchanged. A DCS read (BTA, RX_DATA regs) is possible in the same window.

New safety rule (on top of the existing six):
7. **Readback gate.** After "on", read 0x0A in a command-mode window. Anything other than
   0x9C → immediate safe state (reset held, bias off, backlight off), PANEL_FAILED. Bias is
   never left on behind an unverified panel for more than about 1 s. The same read runs
   before "off" and in probe (read-only, the stock ESD primitive). If the read itself fails
   → panel-pm stays unavailable.

Off (stock order): touch deep sleep (50 11) → backlight off → window: 28, 50 ms, 10,
120 ms → leave the window (video restarts into a sleeping panel; stock powers DSI off
instead, see open questions) → 10 ms → ENN low, ENP low.

On: window opened first → RESET 0, ENP/ENN 1, 20 ms, VPOS/VNEG (read back), RESET 1/0/1,
full 183-packet table, 11 + 120 ms, 29 + 10 ms → 0x0A read must be 0x9C → leave the window
(video starts) → touch bootloader reset + wait REK → backlight on.

## Staged tests: each one needs the user's OK, the earlier stage must pass first

0. **Read only, no panel state change:** probe-time 0x0A read via the window (what stock ESD
   does every 2 s). Expect 0x9C, video comes back, nothing visible. Proves the window and
   the CMDQ/BTA path. Also log what VM_CMD gives for comparison (nothing to read there).
1. **Reversible, no power change:** 28 (display off) via the window, 2 s, 29. The screen must
   blank and return. This also tests the burst-mode VM_CMD hypothesis directly: if needed,
   repeat 28/29 via VM_CMD and see whether the screen reacts.
2. **Full off/on by hand** (panel param), with the readback gate armed, short hold.
3. Several cycles, then panel_suspend=1 with a real lid-close suspend.

The dark/retention risk is covered by the gate. At stage 2 the worst case is now about 1 s
of a wrong image before power is cut, instead of minutes.

## Open questions

- Off leaves DSI running video into a sleeping, unbiased panel, where stock powers DSI off
  (ULPS, clocks). Is it safer to stay in command mode/idle while off and restart video
  only on "on"? (Probably yes: no HS traffic into an unpowered panel.)
- Wait-for-frame-end source: RDMA0 EOF irq status vs. polling the DSI line counter.
- Touch driver: needs real suspend/resume ops (deep sleep / bootloader reset + REK), ordered
  after the panel. Today it only polls and has none.
- 0x0A read in command mode needs max-return-size (0x37 0x01 0x00) first, as stock does.

## Results

- **Stage 0 passed (2026-12-14 03:04).** Module d227006 (base 800f382 + panel_dcs_read).
  `reg 0x0a ret 0 rx0 0x1e009c21 (type 0x21 val 0x9c) window 17945 us; after: MODE 0x3
  START 0x1 vblanks +6/100ms`. The panel answered 0x9C (the vendor ESD value: sleep-out,
  display on, normal). The command-mode window took one frame (18 ms), video came back, and
  the user saw nothing wrong on screen. The CMDQ/BTA path and stop/restart of burst video
  both work.
- **Stage 1 passed (03:09, module e0678d7).** "cmd": 0x28 via the window → 0x0A = 0x98
  (display off), 2 s dark (backlight on), 0x29 → 0x9C; windows 3–15 ms; video restored.
- **VM_CMD comparison (03:10): VM_CMD does reach the panel in burst mode.** 0x28 through
  the VM_CMD slot blanked the screen. The burst-mode hypothesis is wrong. (Bug: the VM_CMD
  send left DSI_START bit 16 set, so the window refused to open and 0x29 was not sent. The
  user ran the "cmd" test again after clearing START to 0x1 by devmem, and the screen came
  back with 0x0A = 0x9C. Fix: clear bit 16 on window entry, or after every VM_CMD send.)

## Revised hypothesis after stage 1

If VM_CMD reaches the panel, Plan A and Plan B probably *did* deliver their packets. One
explanation fits both identical white screens:

- Losing VSP/VSN resets the NT36672's registers by itself (internal power-on reset),
  reset pin or not. **Plan A** (no table) → all registers at default → white.
- **Plan B** wrote everything except gamma. If this module's MTP gamma is empty or default
  (the tuned curve exists only in the init code), all grey levels drive the same → a pale,
  uniform screen → white again.

So the vendor's full table, **with the 17-byte gamma**, is probably essential. That needs
the command-mode window (now proven). A 0x0A gate alone would *not* catch this failure: a
panel with no gamma still reports 0x9C. Stage 2 must also read back registers it wrote
(page 0x20 B0 first bytes, a page 0x24 register) and treat a mismatch as a failure → safe
state within about 1 s.
- **Stage 2a passed (03:19, module f630c99).** Gate on the LK-initialised panel:
  `PASS (7520 us): 0A 9c, p20/b0 00aa00b600c800d9, p21/b8 00000034006c0092, p24/01 1c,
  p25/0b cd`. All read-backs equal the table, so CMD2 page select + DCS read of gamma
  registers works. The gate can tell whether the table landed.
- **Stage 2b passed (03:20, module f630c99): first successful NT36672 power cycle.**
  Touch deep sleep (i2c 50 11 @0x01) → `panel off (nt36672)` → 5 s with the bias off → `on`:
  gate `0A 9c, p20/b0 00aa00b600c800d9, p21/b8 00000034006c0092, p24/01 1c, p25/0b cd`
  → `panel on (nt36672, 253 ms)` → touch bootloader reset (00 69 @0x62). The user saw a
  normal image, normal colours, and working touch. So the full stock table *with* gamma,
  sent through the command-mode window, is what Plans A/B were missing.
- **Stage 2b repeats (03:22): 4 more manual cycles** (5 this boot), every gate identical,
  on 251–255 ms, err 0; the user saw nothing wrong.
- **Stage 3: first real lid-close suspend on the NT36672 unit (03:24), passed.** Patched
  gemini-suspend-prep (backup `.bak-20261214`), nt36672_suspend=1 set via sysfs, on battery.
  `panel off (nt36672)` → mt6797-suspend `LCD bias before sleep: ENP 0 ENN 0` → SPM sleep
  ~28 s → lid opened → gate PASS → `panel on (nt36672, 254 ms)` → touch bootloader reset +
  rebind (`chip already running`) → `resumed`. The user saw a normal image and touch.
  Bug: busybox i2ctransfer refuses address 0x01 without `-a`, so the touch deep sleep
  (50 11 @0x01) did *not* run, here or in the stage-2 cycles. Fixed in the script (`-f -a`).
  Also seen: keys (space, #/*) registered while the lid was closing, before sleep. That is
  the keyboard under the lid, not the panel.
- **Stage 3 again with the fixed script (03:27), passed.** Touch deep sleep ran (no
  "deep sleep failed"), SPM sleep ~22 s, gate PASS, `panel on (nt36672, 264 ms)`, touch
  rebind, resumed. The user saw a normal image and touch. 7 cycles this boot, err 0.
