# lowend-complock-test: notes

> **TEST config.** It trades looks for FPS everywhere it can without hiding gameplay information or breaking mods.
> If it proves out, it gets renamed `lowend-complock`.

**What it is:** `apex-complock` pushed as far as it goes for PCs that run Deadlock at low FPS (roughly 4-8 GB of VRAM, a 4-6 core CPU,
16 GB of RAM or less), meant to run with **every FPS option in the CompLock app turned on**. Built 2026-12-20 against
build 6916. `tools/lint.py` finds 0 dead lines, and Valve's stock ConVars block is unchanged since 6905.

Every line that differs from `apex-complock` is tagged `[low]` in `gameinfo.gi` and `video.txt`.

**Not measured yet.** The changes follow known mechanisms (less VRAM held, cheaper texture filtering, lower render
scale), but nobody has benchmarked this file on a low-end PC. Log results below.

## Install (order matters)

1. Close Deadlock. In the CompLock app, turn on:
   - Sound stack update cap, Particle Pruning, Low detail map, Brighter lighting
   - Cloth simulation off, Ragdolls off, Health tick lines off
   - HUD++ with **Cumulative damage** (Hidden damage gives a bit more, +5.4% 1% low in CompLock's numbers, but it hides
     damage numbers. Your call.)
   - Particle Pruning: **Stock tracers** keeps tracers readable. Reduced tracers gives about 1.5% more average and 1% more 1% low, by CompLock's numbers.
2. Click **Install**. CompLock writes its own `gameinfo.gi` and, with Recommended Video Settings on, edits `video.txt`.
3. Copy this `gameinfo.gi` over `game/citadel/gameinfo.gi`. From CompLock's source (`src/install.rs`): once
   `gameinfo.gi` is not the file it last wrote, the app treats it as external and stops writing it, even on
   **Update all**. That is why the gameinfo lines of CompLock's options are repeated in this file.
4. Copy over your own `VendorID`, `DeviceID`, `cpu_level`, `mem_level`, `gpu_mem_level`, `gpu_level`, `defaultres` and
   `defaultresheight` into this `video.txt`, then copy it over
   `Steam/userdata/<your id>/1422450/local/cfg/video.txt`. Do this **after** step 2, or CompLock's Recommended Video
   Settings undo the upscaler and texture lines.
5. Launch options: `-novid +fps_max 0 +fps_max_ui 0`.
6. After a Valve patch: update the pack in CompLock, then copy this `gameinfo.gi` in again.

**Mod warning:** CompLock's Cloth simulation off pak replaces hero models, so it clashes with skin mods that replace
the same heroes (CompLock's own warning). If you run skins through DMM, leave that one option off. This `gameinfo.gi`
still sets `cloth_update false`, which is safe with any mod.

## What changed from apex-complock

| Line | apex-complock | lowend | Why |
|---|---|---|---|
| `MinStreamingPoolSizeMB` | 2048 | 1024 (Valve) | A 2 GB minimum texture pool overcommits small cards. Overcommit shows up as 1% low spikes, not average FPS. |
| `IndexBufferPoolSizeMB` | 128 | 32 (Valve) | Less VRAM held up front. |
| `VulkanStagingPMBSizeLimitMB` | 768 | 384 (Valve) | Same. |
| `r_texturefilteringquality` | 5 (16x aniso) | 0 (bilinear) | Cheapest texture sampling; matters most on old GPUs and iGPUs. Cost: floors blur at angles and far textures shimmer. Delete the line for Valve's trilinear. |
| `r_late_particle_job_sync` | `[test]` | 1 | Particle jobs are collected later in the frame, so the main thread waits on them less. In Sqooky, OptiLock and ghempy53. Comment it out on any crash. |
| `citadel_npc_ticks_per_anim_update` | `[test]` | 3 | Troopers animate every 3rd tick instead of every 2nd. Replicated, so the server may ignore it. |
| `engine_max_ticks_to_simulate` | 2 | 3 | At 2 the client drops ticks whenever a frame takes more than 2 ticks (below ~32 FPS), which rubber-bands. 3 holds down to ~21 FPS and still stops the catch-up spiral. |
| `fx_drawmetalspark` | not set | false | From CompLock's file. No sparks on metal hits. |
| `sc_instanced_mesh_motion_vectors` | not set | 0 | From CompLock's file. Only safe without a temporal upscaler: delete it if you use DLSS, FSR2 or FSR3. |
| `cl_disable_ragdolls` | not set | true | CompLock's Ragdolls off option. Doorman's ult can make players fade. |
| `citadel_unit_status_breakpoint_line_small_amt` | not set | 1000000 | CompLock's Health tick lines off option. Health bars lose their tick marks. |
| video `r_citadel_upscaling` | 4 (DLSS) | 1 (FSR 1) | Works on every GPU, and its cost is tiny. |
| video `r_citadel_antialiasing` | 1 (FXAA) | 0 | One less full-screen pass. Edges stair-step a little. |
| video `r_citadel_fsr_enable_mip_bias` | true | false | Otherwise FSR sharpens textures back up, which costs bandwidth. |
| video `mat_viewportscale` | 0.58 | 0.67 | 1080p renders at 720p. Raise to 0.77 if it looks too soft. |
| video `r_texture_stream_mip_bias` | 2 | 4 | Two steps below the menu's Low (liv's compylock value). Less VRAM and bandwidth. Never above 4 (Sinner's Sacrifice lights break). |
| video `r_dlss_preset` | 10 | 6 | Only used if you switch to DLSS: the CNN model is cheaper than Transformer on RTX 20/30/40. |

Kept on purpose:
- `panorama_min_comp_layer_cache_cost 0` and `panorama_comp_layer_lru_lifetime 4`: they save CPU, and CompLock measured
  HUD++ with them. They cost about 300 MB of VRAM, so on a 4 GB card or less, delete both lines.
- All of apex-complock's CPU-side lines. On a low-end PC the CPU is usually the limit in fights, and those lines
  are what lift the 1% lows.

Still left out, like apex-complock: `r_farz`/`r_mapextents 7000` (distant players pop in), `citadel_boss_glow_disabled`,
damage indicator size and `audio_viewing_damage_*` lines (they hide information).

## If you have an NVIDIA RTX card

Use DLSS instead of FSR 1: in `video.txt` set `r_citadel_upscaling 4`, `r_citadel_dlss_settings_mode 1` (2x) or
`2` (1.7x), `mat_viewportscale 0.5` or `0.58`, and keep `r_dlss_preset 6`. Then delete the
`sc_instanced_mesh_motion_vectors` line from `gameinfo.gi`.

## Next things to try (one at a time)

The remaining `[test]` lines (`r_particle_max_detail_level 2`, the threaded physics lines) matter most on a weak CPU.
`r_particle_max_detail_level` stays off because it can drop parts of ability effects, and `panorama_worldpanel_update_culling`
stays off because far health bars can show stale numbers. Try them one per session and compare 1% lows.

## Results log

| Date | PC (CPU / GPU / VRAM) | Map | Minutes | Avg FPS | 1% low |
|---|---|---|---|---|---|
