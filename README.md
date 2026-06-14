# Gaming PC Optimization Guide
### ASUS ROG Strix X670E‑F · Ryzen 9 7950X3D · RTX 4090 · 64 GB · 3440×1440

This guide is tailored to **PC‑NOVO2** based on your system report (14 Jun 2026). It is ordered **most‑impactful first**. Each item explains *what* to change, *why it matters*, and *how* to do it.

A few of the biggest wins are listed as **"verify, then fix"** because Windows' System Information doesn't expose the actual value (memory speed, Resizable BAR, current power plan). Those checks take 30 seconds each and are often where the largest gains hide.

> **Golden rule:** change **one thing at a time**, then test (a real game session + a quick benchmark). If something regresses or becomes unstable, you'll know exactly what caused it.

---

## Your hardware at a glance

| Component | Detail | Notes |
|---|---|---|
| CPU | Ryzen 9 7950X3D (16C/32T, dual‑CCD, 3D V‑Cache) | Needs special handling — see #4 |
| GPU | NVIDIA RTX 4090 (driver 32.0.16.1047) | Top‑tier; pair with high refresh |
| Board | ASUS ROG Strix X670E‑F Gaming WiFi, BIOS **3513 (28 Jan 2026)** | Newer BIOS exists — see #11 |
| RAM | 64 GB (speed not shown in report) | **Verify EXPO is on** — see #2 |
| OS drive (C:) | Seagate ZP2000GM30004 = **FireCuda 530, 2 TB, PCIe 4.0** (~7,300 MB/s) | Fast — keep games here |
| Drive (D:) | Samsung 970 EVO 500 GB, **PCIe 3.0** (~3,500 MB/s) | Slower; nearly empty |
| Display | **3440×1440 @ 59 Hz** | ⚠️ Almost certainly misconfigured — see #1 |
| Audio | Logitech G560 speakers + PRO X 2 LIGHTSPEED headset | |
| Input | Razer Huntsman V3 Pro TKL (Hall‑effect) + Naga V2 Pro | Tunable — see #12 |
| Cooling | NZXT AIO (CAM software) | Tune pump/fan curve — see #10 |

---

## Quick‑wins checklist

- [ ] **#1** Set monitor to its real max refresh rate (it's running at 59 Hz) + enable G‑SYNC
- [ ] **#2** Confirm **EXPO** is enabled in BIOS (otherwise RAM is at slow JEDEC 4800)
- [ ] **#3** Confirm **Resizable BAR** = On (BIOS + NVIDIA panel)
- [ ] **#4** Use **Balanced** power plan + keep **Game Mode/Game Bar** on (required for the X3D)
- [ ] **#5** Turn off **Memory Integrity / VBS** (security trade‑off — read first)
- [ ] **#6** Update GPU driver; set NVIDIA Control Panel + HAGS correctly
- [ ] **#7** Apply a conservative **PBO Curve Optimizer** undervolt
- [ ] **#9** Trim startup bloat (Razer/CAM/Overwolf/OneDrive)

---

# Tier 1 — Biggest gains, do these first

## 1. Fix the monitor refresh rate (running at 59 Hz) + enable G‑SYNC
**What:** Your display is reported at **3440×1440 @ 59 Hz**. A 3440×1440 ultrawide paired with a 4090 is almost always a 100/120/144/165/175/240 Hz panel. Running at 60 Hz throws away most of the smoothness your hardware can deliver — and it's free to fix.

**Why it matters:** This is likely your single largest *perceived* improvement. The 4090 can push hundreds of frames in many titles; at 59 Hz you only ever *see* 59 of them. Going from 60 → 144/165 Hz is a night‑and‑day difference in motion clarity and input feel.

**How to do it:**
1. **Settings → System → Display → Advanced display → "Choose a refresh rate"** → pick the highest value offered.
2. If the highest option is still 60 Hz, the cause is almost always the cable/port:
   - Use a **DisplayPort 1.4** cable into one of the GPU's DP ports (or the **HDMI 2.1** port). Avoid old/cheap HDMI cables and any monitor‑bundled mini‑DP adapters.
   - Check the monitor's **on‑screen menu (OSD)** for a setting like *"DisplayPort 1.4 / DP Stream"* or *"Overclock"* and enable the higher‑bandwidth mode.
3. Enable variable refresh (eliminates tearing, smooths frame pacing):
   - **NVIDIA Control Panel → Display → Set up G‑SYNC →** enable for your display.
   - Also turn on **Settings → System → Display → Graphics → Variable refresh rate**.
4. For lowest latency, cap your frame rate **~3 fps below your refresh** (e.g., 141 for a 144 Hz panel) — see #6.

> If it genuinely is a 60 Hz panel, this is a monitor limitation, not a settings issue — but please verify first, because 59 Hz on this setup is a classic "stuck on default" symptom.

---

## 2. Verify EXPO is enabled (RAM may be running at JEDEC 4800)
**What:** The report can't show memory speed, but if **EXPO** isn't enabled in BIOS, your 64 GB kit is running at the JEDEC fallback (typically **DDR5‑4800**) instead of its rated speed.

**Why it matters:** The 7950X3D scales strongly with memory bandwidth and latency. Going from 4800 to a proper **DDR5‑6000 CL30** profile can be a meaningful gaming uplift (often high‑single‑digit % in CPU‑bound titles), and it's effectively free performance you already paid for.

**How to check current speed:** Open **Task Manager → Performance → Memory** and read "Speed". 4800 MT/s means EXPO is **off**. (CPU‑Z's *Memory* tab also shows it.)

**How to do it:**
1. Reboot, press **Del** to enter BIOS, switch to **Advanced Mode (F7)**.
2. **Ai Tweaker → Ai Overclock Tuner → EXPO I** (or *EXPO II / Tweaked* if your kit lists it). Pick **EXPO I** for best stability.
3. For best results on this CPU, also set **FCLK Frequency = 2000 MHz** (Ai Tweaker). DDR5‑6000 with FCLK 2000 keeps the memory controller in the efficient **1:1** mode.
4. Save & exit (**F10**), boot into Windows, confirm the new speed in Task Manager.
5. **Stability test:** run **OCCT** memory test (~30 min) or **TestMem5**. If it's unstable, drop to EXPO defaults without the manual FCLK, or use **DDR5‑6000** which is the proven sweet spot for the X3D even if your kit is rated higher.

> **The sweet spot for the 7950X3D is DDR5‑6000 CL30.** Kits rated higher (6400/7200) often *lose* performance on AM5 because the controller drops to a 2:1 ratio. If your kit is rated above 6000, set it to 6000 manually for the best real‑world result.

---

## 3. Confirm Resizable BAR is enabled
**What:** Resizable BAR (ReBAR / "Smart Access Memory") lets the CPU address the GPU's full 24 GB of VRAM at once. Your report's memory map only shows small GPU apertures, which *suggests* ReBAR may be off — worth confirming.

**Why it matters:** On a 4090, ReBAR gives a small but free uplift (commonly low‑single‑digit %, more in a few titles). There's no downside for gaming.

**How to check:** **NVIDIA Control Panel → Help → System Information →** look for **"Resizable BAR: Yes/No"**.

**How to do it (if No):**
1. In BIOS **Advanced Mode**, make sure **CSM (Compatibility Support Module) is Disabled** (Boot menu). ReBAR requires CSM off / UEFI‑only.
2. Enable **"Above 4G Decoding"** and **"Re‑Size BAR Support" = Enabled/Auto** (usually under *Advanced → PCI Subsystem Settings*).
3. Save, reboot, and re‑check in the NVIDIA panel that it now reads **Yes**.

---

## 4. Make sure games actually use the V‑Cache CCD (critical for the 7950X3D)
**What:** Your CPU has two 8‑core dies — one with the big **3D V‑Cache** (best for games) and one that clocks higher (best for all‑core work). Windows steers games onto the cache die using the **AMD 3D V‑Cache Performance Optimizer** driver together with the **Xbox Game Bar / Game Mode**. Your report shows the optimizer driver and services are running — good — but the **power plan and Game Mode settings can still break it.**

**Why it matters:** If the non‑cache die isn't allowed to "park," games can spill onto the wrong cores and you lose the entire point of an X3D chip — potentially **10–20%** in cache‑sensitive titles. This is the most important *configuration* item for your specific CPU.

**How to do it:**
1. **Use the Balanced power plan** (counter‑intuitive, but correct here): **Settings → System → Power & battery → Power mode = Balanced**.
   - **Do NOT use "High performance" or "Ultimate Performance."** Those disable core parking, which is exactly the mechanism that keeps games on the cache die.
2. **Game Mode ON:** **Settings → Gaming → Game Mode → On.**
3. **Keep Xbox Game Bar enabled** (it's how the optimizer detects foreground games). You can still disable background *recording* (see #13) — just don't remove Game Bar itself.
4. **Keep the AMD chipset driver current** (it contains the optimizer). Get it from ASUS's X670E‑F support page or AMD's site, and reinstall after major Windows updates.
5. *(Advanced, optional)* For guaranteed control, install **Process Lasso** and pin specific game executables to the 8 V‑Cache cores. Use **Ryzen Master** or CPU‑Z to identify which physical cores belong to the cache die on your chip, then set "CPU affinity" for those games. This removes any guesswork about which die a game lands on.

---

## 5. Disable Memory Integrity / VBS  *(security trade‑off — read this)*
**What:** Your report shows **Virtualization‑Based Security (VBS)** active with **Hypervisor‑enforced Code Integrity (Memory Integrity)** running. These are security features that add CPU overhead.

**Why it matters:** Turning Memory Integrity/VBS off typically recovers a few percent up to ~10% in CPU‑bound games, and can improve frame‑time consistency.

**⚠️ Trade‑off (be honest with yourself here):** VBS/Memory Integrity protect against certain driver‑level and kernel exploits. Disabling them lowers that protection. For a **gaming‑only** machine many people accept this; if you also store anything sensitive or are security‑conscious, you may prefer to leave it on. A handful of anti‑cheat systems also expect it — if a game complains after disabling, just turn it back on.

**How to do it:**
1. **Simple method:** **Settings → Privacy & security → Windows Security → Device security → Core isolation details → Memory integrity → Off**, then **restart**.
2. **Verify it fully disabled:** reopen `msinfo32` and check that **"Virtualization‑based security"** reads **Not enabled** (or "Not running"). If it still shows running, also:
   - **Turn off Windows features** that pull in the hypervisor if you don't use VMs: **"Virtual Machine Platform"**, **"Hyper‑V"**, and **"Windows Hypervisor Platform"** (Control Panel → Programs → *Turn Windows features on or off*).
   - Reboot and re‑check `msinfo32`.

> **Note:** Your report also shows **Secure Boot = Off** and an **App Control for Business** policy enforced. Those are separate (see #15) and don't need to change for this step.

---

# Tier 2 — Strong gains & good hygiene

## 6. GPU driver currency + NVIDIA Control Panel settings
**What:** Keep the GPU driver current and set a few panel options that favor latency/consistency.

**Why it matters:** Game Ready drivers add per‑title optimizations; correct panel settings reduce input lag and stop clock dips.

**How to do it:**
1. **Update via the NVIDIA app** (already installed) → *Drivers* → install the latest **Game Ready Driver**. If you've had odd issues, do a **clean install** (the app offers "perform a clean installation"; for stubborn cases use **DDU** in Safe Mode, then reinstall).
2. In **NVIDIA Control Panel → Manage 3D settings → Global**:
   - **Low Latency Mode:** *On* (or *Ultra*). In titles with **NVIDIA Reflex**, enable Reflex in‑game instead and leave this at *On*.
   - **Power management mode:** *Prefer maximum performance* if you notice clock dips or play competitive titles (slightly higher idle power/heat as a trade‑off; otherwise *Normal* is fine).
   - **Vertical sync:** *On* **at the driver level** when using G‑SYNC, **plus** a frame cap (next point). This combo gives tear‑free + low‑latency.
   - **Max Frame Rate:** set to **~3 fps below your refresh** (e.g., 141 for 144 Hz) to keep G‑SYNC engaged and latency low.
3. **Hardware‑accelerated GPU scheduling (HAGS):** **Settings → System → Display → Graphics → Advanced graphics settings → On.** Recommended on a 4090 and required for some latency/frame‑gen features. (Reboot after toggling.)

---

## 7. PBO + Curve Optimizer (safe, zero‑risk tuning)
**What:** The 7950X3D's cache die can't be multiplier‑overclocked, but you can **undervolt** it with **Precision Boost Overdrive's Curve Optimizer**. A negative curve makes the chip run cooler and hold higher boost clocks longer — *more* performance at *less* heat. Done conservatively and stability‑tested, this does **not** put your hardware at risk (it stays within AMD's voltage/thermal limits).

**Why it matters:** Lower temps → higher sustained boost → better 1% lows and a quieter system. It's the safe enthusiast win on X3D.

**How to do it:**
1. BIOS **Advanced Mode → Ai Tweaker → Precision Boost Overdrive → PBO = Advanced**.
2. Leave **PPT/TDC/EDC limits** at *Auto* (the X3D is already efficient; you don't need to raise power limits).
3. **Curve Optimizer → All Cores → Negative**, start at **‑10**. If you can set **per‑CCD** values, the high‑clock (non‑cache) die usually tolerates more (‑15 to ‑30) than the cache die (‑10 to ‑20).
4. *(Optional)* **Max CPU Boost Clock Override = +50 to +100 MHz** for a small extra boost ceiling.
5. **Stability‑test thoroughly** — Curve Optimizer instability often shows up at **idle / light single‑core load**, not just under stress:
   - Heavy: **OCCT** CPU test and/or **Cinebench 2024** multi‑core (30–60 min).
   - Light/idle: leave the PC idle and run **OCCT "Core Cycler"**‑style single‑core sweeps; watch for any app crash or WHEA error.
   - Real‑world: play for a few sessions.
6. If you get a crash/freeze/WHEA, make the offset **less aggressive** (e.g., ‑20 → ‑10) and retest. The goal is the largest negative offset that's **100% stable**, then back off one notch for headroom.

---

## 8. Keep actively‑played games on the fast NVMe (C:)
**What:** Your **C:** drive is the **FireCuda 530 (PCIe 4.0, ~7,300 MB/s)**; your **D:** drive is the older **970 EVO (PCIe 3.0, ~3,500 MB/s)** and is nearly empty.

**Why it matters:** Many gamers reflexively move games *off* the OS drive — but here the secondary drive is the **slower** one. For fast level loads and especially **DirectStorage** titles, the FireCuda is the better home. Both drives have plenty of free space (C: ~873 GB free, D: ~453 GB free), so capacity isn't forcing your hand.

**How to do it:**
1. Install/keep your **most load‑sensitive and DirectStorage games on C:** (the FireCuda).
2. Use **D:** for overflow, recordings, or games you play less often.
3. Keep each SSD **below ~85–90% full** so it can sustain full speed and wear‑level properly.
4. **Don't defragment** SSDs — Windows already runs the correct **TRIM** ("Optimize Drives") automatically. Leave that scheduled task on.

---

## 9. Trim startup & background bloat
**What:** Your process list is busy. The heaviest offenders for a gaming‑only box: **Razer Synapse** (≈20 `razerappengine.exe` processes), **NZXT CAM** (several large instances), **Overwolf**, **OneDrive** (syncing), plus **Discord**, **GOG Galaxy**, **EA**, and **Steam** helpers.

**Why it matters:** These consume RAM and trickle CPU/disk in the background and during play. Cutting the ones you don't need frees resources and reduces stutter‑causing background activity.

**How to do it:** **Task Manager → Startup apps** (or **Settings → Apps → Startup**), then decide per app:
1. **OneDrive** — for a gaming PC, **pause sync** or remove it from startup (it actively watches/uploads files). Right‑click the tray icon → *Settings → disable "Start OneDrive when I sign in to Windows."*
2. **Razer Synapse** — configure your keyboard/mouse, **save profiles to onboard memory**, then you can disable Synapse from startup if you don't rely on live features. (Re‑open it only when you want to change settings/lighting.)
3. **Overwolf** — this is a game‑overlay/companion platform that's often installed alongside other apps and is fairly heavy. If you don't actively use an Overwolf overlay, remove it from startup or uninstall.
4. **Game launchers (Steam/EA/GOG/Discord)** — let them **start on demand** rather than at boot; remove from startup and launch when you actually play/chat.
5. **NZXT CAM — keep it, but be aware:** it controls your **AIO pump/fan curve and RGB**. Don't blindly kill it. If you want it lighter, set a good fan/pump curve (see #10); the controller retains the last applied settings, but closing CAM can revert some control on certain coolers — test before relying on it.
6. After trimming, reboot and confirm the apps you removed are gone from the tray.

---

## 10. Cooling: tune the NZXT AIO pump & fan curve
**What:** The X3D chip rewards staying cool with higher sustained boost. Make sure the AIO and case airflow aren't holding it back.

**Why it matters:** Lower temps directly enable longer/higher boost (and pair perfectly with the undervolt in #7). It also keeps the system quieter under load.

**How to do it (NZXT CAM):**
1. Set the **pump** to a **performance/high** profile (X3D benefits from a steady, high pump speed).
2. Build a sensible **radiator fan curve** — quiet at idle, ramping firmly past ~60–70 °C. Avoid "silent everywhere," which lets temps climb.
3. Verify overall case airflow (intake vs exhaust balance) and that the radiator fans are oriented/mounted correctly.
4. Watch CPU temps during a game or stress test; the X3D thermal ceiling is around **89 °C** — comfortably under that means you have headroom for the Curve Optimizer.

---

# Tier 3 — Optional, situational & advanced

## 11. BIOS update (optional, with care)
**What:** You're on **BIOS 3513 (28 Jan 2026)**. ASUS has shipped newer AGESA firmware across the X670E Strix line since then — for example the sibling **X670E‑A** reached **version 3602 with AGESA ComboAM5 PI 1.3.0.0a (late Feb 2026)**, with notes about *additional stability margin during high‑frequency DDR5 training* and *Ryzen stability fixes*. Equivalent updates are typically released for the **X670E‑F**.

**Why it matters:** Newer AGESA can improve **memory training/stability** (helps #2) and general Ryzen reliability. It's usually a stability/compatibility win more than a raw‑FPS one.

**How to do it (only if you want it):**
1. Go to the **official ASUS ROG Strix X670E‑F Gaming WiFi support page → BIOS & Firmware** and note the **latest version and its changelog**. Only update if the notes are relevant to you (memory stability, your CPU, a bug you have).
2. Update with **EZ Flash** (in BIOS) or **BIOS FlashBack** (rear‑I/O button) using the file from ASUS. **Rename the file with ASUS's BIOSRenamer** if using FlashBack.
3. ⚠️ **Do not interrupt power during the flash.** After flashing, **re‑apply EXPO, ReBAR, PBO, and any other settings** (a BIOS update resets them to defaults).

> If your system is already stable and memory runs at full EXPO speed, updating the BIOS is optional. "If it isn't broken…" applies — flash only with a reason.

---

## 12. Peripheral tuning (Huntsman V3 Pro, Naga V2 Pro, headset)
**Keyboard — Razer Huntsman V3 Pro TKL (Hall‑effect/analog):**
- In **Synapse**, enable **Rapid Trigger** and lower the **actuation point** (e.g., ~1.0–1.5 mm) for faster repeated key presses in competitive titles. Tune per‑game if you like.
- **Polling rate:** the board supports up to **8000 Hz**, but very high polling **increases CPU overhead** with diminishing returns. **1000 Hz** is the sensible default; **2000–4000 Hz** is fine given your CPU's headroom if you want it. Reserve 8000 Hz for testing — it's rarely worth the CPU cost.
- Save profiles to **onboard memory** so settings persist even with Synapse closed.

**Mouse — Razer Naga V2 Pro:**
- Set your preferred **DPI/sensitivity** and map the side buttons; same polling‑rate guidance as above.

**Audio — G560 vs PRO X 2 LIGHTSPEED:**
- Use the **PRO X 2 headset** for competitive play (positional audio + mic). In Windows Sound settings, set the playback device's sample rate consistently (e.g., 48 kHz) and avoid running multiple audio enhancement stacks at once.

---

## 13. Reduce overlays & background recording
**What:** You have background capture features running (NVIDIA **ShadowPlay/Instant Replay** via the NVIDIA app; Windows **Game Bar captures**).

**Why it matters:** Continuous "instant replay" buffering uses GPU/CPU/disk. If you don't use it, turning it off frees resources and trims frame‑time spikes.

**How to do it:**
1. **NVIDIA app → Overlay/Capture:** turn off **Instant Replay** if you don't use it (keep the overlay only if you want the performance stats/Reflex tools).
2. **Windows captures:** **Settings → Gaming → Captures → turn off "Record in the background."** *(Leave Game Bar/Game Mode enabled — #4 depends on it.)*
3. Keep only **one** overlay active where possible (NVIDIA, Discord, Steam, Overwolf overlays can conflict and add latency if stacked).

---

## 14. Networking — stay wired
**What:** You have both the **Intel I225‑V 2.5 GbE** (currently connected — `192.168.10.145`) and **MediaTek Wi‑Fi 6E**.

**Why it matters:** Wired Ethernet gives lower, more consistent latency than Wi‑Fi. You're already on it — good. Optionally, disabling the Wi‑Fi adapter when unused removes a background radio and avoids the OS occasionally preferring it.

**How to do it (optional):** **Device Manager → Network adapters →** right‑click the **MediaTek Wi‑Fi** adapter → **Disable** (only if you never use Wi‑Fi). Leave the Intel I225‑V enabled.

---

## 15. Secure Boot & App Control (compatibility, not speed)
**What:** Your report shows **Secure Boot = Off** and an **App Control for Business** policy *Enforced*. Neither is a performance lever.
- **Secure Boot:** some modern games/anti‑cheat now *require* it. Enabling it on a Windows 11 UEFI/GPT install is generally safe, but **first back up any BitLocker/device‑encryption recovery key** (Settings → check Device encryption status) so a firmware change can't lock you out. Enable via **BIOS → Boot → Secure Boot → Standard/Enabled** (CSM must be off).
- **App Control / Smart App Control:** this can **block unsigned game tools or mods**. If you ever can't install a mod or utility, this policy is a likely culprit — that's where to look.

---

## 16. Page file (minor)
**What:** A fixed **4 GB** page file is set. With **64 GB** of RAM you'll rarely touch it.
**How to do it:** Leave it **System‑managed** (Control Panel → System → Advanced system settings → Performance *Settings* → Advanced → Virtual memory). Only enlarge it if a specific game reports an out‑of‑memory error or during heavy shader compilation.

---

## 17. Routine maintenance
- **Restart periodically** (your uptime spans several days) to clear memory and apply updates.
- **Keep Windows current** — you're on build **26200 (Windows 11 25H2)**, which is fine; just let updates install.
- **Keep GPU/chipset drivers current**, especially after big Windows updates (re‑confirm the AMD V‑Cache optimizer is present — #4).
- **Leave SSD "Optimize Drives" (TRIM) on**; never manually defrag the NVMe drives.

---

## Suggested order of operations (one sitting)

1. **In Windows now:** fix refresh rate (#1) → set Balanced power + Game Mode (#4) → toggle Memory Integrity off (#5) → HAGS + NVIDIA panel (#6) → trim startup apps (#9).
2. **Reboot into BIOS:** enable EXPO (+FCLK) (#2) → confirm/enable ReBAR & CSM‑off (#3) → set PBO Curve Optimizer (#7). Save, boot.
3. **Verify:** Task Manager shows correct RAM speed; NVIDIA panel shows *Resizable BAR: Yes*; `msinfo32` shows VBS *Not enabled*; display shows full refresh.
4. **Stability‑test** memory and CPU (#2, #7), then play. If anything misbehaves, walk back the **last** change only.

---

## If you want to undo something later
- **EXPO / ReBAR / PBO:** re‑enter BIOS and set back to **Auto/Default** (or *Load Optimized Defaults*).
- **Memory Integrity / VBS:** turn it back **On** in Windows Security and re‑enable any Windows features you disabled.
- **Curve Optimizer crash:** reduce the negative offset (less aggressive) and retest.
- **Driver issues:** clean‑install the previous Game Ready Driver.

*Everything here is reversible. Change one item at a time, keep notes of what you set, and you'll always be able to trace and undo a regression.*
