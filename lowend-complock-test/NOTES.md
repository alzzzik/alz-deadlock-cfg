# lowend-complock-test: notes

> **TEST config.** It gives up looks for FPS wherever it can, as long as no gameplay information is hidden and mods
> keep working. If it proves out, it will be renamed `lowend-complock`.

**What it is:** `apex-complock` pushed as far as it goes for PCs that run Deadlock at low FPS (roughly 4-8 GB of VRAM,
a 4-6 core CPU, an old GPU or an iGPU). It's meant to run with **every FPS option in the CompLock app turned on**. Built
2026-12-20 against build 6916. `tools/lint.py` finds 0 dead lines, and Valve's stock ConVars block hasn't changed since 6905.

Every line that differs from `apex-complock` is tagged `[low]` in `gameinfo.gi` and `video.txt`.

**Not measured yet.** Each change follows a known mechanism: less VRAM reserved, cheaper texture sampling, fewer
pixels drawn. But nobody has benchmarked this file on a low-end PC. Log results below.

## Install

### Through DCM

Pick `lowend-complock-test` under alz, then apply it. DCM keeps your own VendorID, DeviceID, resolution and window mode.
DCM replaces the whole `gameinfo.gi`, so open Deadlock Mod Manager afterwards and let it re-sync its mods.
Do the CompLock steps below first.

### By hand (order matters)

1. Close Deadlock. In the CompLock app, turn on:
   - Sound stack update cap, Particle Pruning, Low detail map, Brighter lighting
   - Cloth simulation off, Ragdolls off, Health tick lines off
   - HUD++ with **Cumulative damage**. Hidden damage gives a bit more (+5.4% 1% low in CompLock's numbers), but it
     hides damage numbers, so the choice is yours.
   - Particle Pruning: **Stock tracers** keeps tracers readable. By CompLock's numbers, Reduced tracers adds about
     1.5% average FPS and 1% to the 1% low.
   - Turn **off** Recommended Video Settings. CompLock applies it on every Install, Apply and Update all, and each
     time it resets the upscaler, render scale and texture lines in this `video.txt` (`src/install.rs`). If it was
     on, turn it off and click Apply.
2. Click **Install**.
3. Copy this `gameinfo.gi` over `game/citadel/gameinfo.gi`. CompLock's source (`src/install.rs`) shows what happens
   next: once `gameinfo.gi` is no longer the file CompLock last wrote, the app treats it as external and stops writing
   it, even on **Update all**. That is why the gameinfo lines for CompLock's options are repeated in this file.
   If you ever **Remove** CompLock and install it again, copy this file in again afterwards.
4. Put your own `VendorID`, `DeviceID`, `defaultres` and `defaultresheight` into this `video.txt`. Then copy it over
   `Steam/userdata/<your id>/1422450/local/cfg/video.txt`.
5. Launch options: `-novid +fps_max 0 +fps_max_ui 0`.
6. After a Valve patch, update the pack in CompLock, then copy this `gameinfo.gi` in again.

**Mods:**
- CompLock's Cloth simulation off pak replaces the models of the heroes who have cloth, so it clashes with skin mods
  for those heroes (CompLock's own warning). If you run skins through Deadlock Mod Manager, leave that one option off.
  Cloth moves normally by default (`cloth_update false` is commented out). To freeze capes and coats without touching
  models, uncomment that line or use the "Moving cloth" switch in Deadlock Config Manager. That is safe with any mod.
- CompLock moves its paks to free `pakNN` slots if Deadlock Mod Manager already uses them. It never overwrites
  another mod's pak.

## What changed from apex-complock

| Line | apex-complock | test | Why |
|---|---|---|---|
| `MinStreamingPoolSizeMB` | 2048 | 1024 (Valve) | Frees VRAM up front on small cards. Unmeasured. |
| `IndexBufferPoolSizeMB` | 128 | 32 (Valve) | Same. |
| `VulkanStagingPMBSizeLimitMB` | 768 | 384 (Valve) | Same. |
| `panorama_min_comp_layer_cache_cost` + `..._lru_lifetime` | on | commented out | The UI layer cache costs about 300 MB of VRAM (Sqooky), which is too much for a 4-6 GB card. With 8 GB or more, turn both back on: they save UI CPU time, and CompLock measured HUD++ with them on. |
| `r_texturefilteringquality` | 5 (16x aniso) | 0 (bilinear) | The cheapest texture sampling. It matters most on old GPUs and iGPUs. Cost: floors blur at an angle and far textures shimmer. Delete the line to get Valve's trilinear. |
| `engine_max_ticks_to_simulate` | 2 | 3 | At 2, the game simulation slows against real time below ~32 FPS (64 tick). At 3 that only happens below ~21 FPS, and the cap still prevents the catch-up spiral. |
| `r_late_particle_job_sync` | `[test]` | 1 | Particle jobs are synced later in the frame, so the main thread waits on them less. Sqooky, OptiLock and ghempy53 all ship it. ghempy53's crash bisect never cleared it, so comment it out if the game crashes. |
| `citadel_npc_ticks_per_anim_update` | `[test]` | 3 | Troopers animate every 3rd tick instead of every 2nd. It's replicated, so online the server's value probably wins. |
| `fx_drawmetalspark` | not set | false | From CompLock's file. Removes sparks on metal hits. |
| `sc_instanced_mesh_motion_vectors` | not set | 0 | From CompLock's file. Safe with Stretch or FSR 1. Delete it if you use DLSS, FSR2 or FSR3. |
| `cl_disable_ragdolls` | not set | true | CompLock's Ragdolls off option. Known bug: players caught in Doorman's ult can fade out. |
| `citadel_unit_status_breakpoint_line_small_amt` | not set | 1000000 | CompLock's Health tick lines off option. The 250 HP tick marks disappear; the 1000 HP marks stay. |
| video `r_citadel_upscaling` | 4 (DLSS) | 0 (Stretch) | Same as Valve's Low preset, and the cheapest on any GPU. FSR 1 (1) looks sharper but adds two full-screen passes. |
| video `mat_viewportscale` | 0.58 | 0.67 | 1080p renders at 720p. Use 0.77 if it looks too soft, or 0.5 on an iGPU. |
| video `r_texture_stream_mip_bias` | 2 | 4 | Two steps below the menu's Low (liv's compylock value). Uses less VRAM and bandwidth. Never go above 4: Sinner's Sacrifice lights break. |
| video `r_citadel_fsr_enable_mip_bias` | true | false | Only matters if you switch to FSR. It stops FSR from sharpening textures back up. |
| video `r_dlss_preset` | 10 | 6 | Only matters if you switch to DLSS. The CNN model is cheaper than the Transformer model on RTX 20/30/40 cards. |

Kept on purpose:
- FXAA (`r_citadel_antialiasing 1`). At 720p it's about the cheapest pass there is, and without it the stretched
  image shimmers.
- All of apex-complock's CPU-side lines. On a low-end PC the CPU is usually the limit in fights, and those lines lift
  the 1% lows.

Left out because they hide information: `r_farz`/`r_mapextents 7000` (distant players pop in), a higher
`r_size_cull_threshold` (crates and trooper bars vanish at range), `citadel_boss_glow_disabled`, the damage
indicator size lines, `audio_viewing_damage_*`, `r_particle_max_detail_level 2` (parts of ability effects can drop),
and `panorama_worldpanel_update_culling` (far health bars show stale numbers).

## If you have an NVIDIA RTX card

Use DLSS instead. In `video.txt`, set `r_citadel_upscaling 4`, `r_citadel_dlss_settings_mode 1` (2x) and
`mat_viewportscale 0.5`, and keep `r_dlss_preset 6`. Then delete the `sc_instanced_mesh_motion_vectors` line from
`gameinfo.gi`.

## Next things to try (one at a time)

The threaded physics `[test]` lines inherited from apex-complock (`phys_threaded_*`, `ragdoll_parallel_pose_control`)
move work off one thread. They carry a crash risk, so try them one per session and compare 1% lows.

## Results log

| Date | PC (CPU / GPU / VRAM) | Map | Minutes | Avg FPS | 1% low |
|---|---|---|---|---|---|
