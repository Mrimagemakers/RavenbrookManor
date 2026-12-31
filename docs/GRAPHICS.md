# Ravenbrook Manor: graphics notes

Updated December 30, 2026. This file records what the renderer does, what changed in the next-gen pass, how it was tested, and which parts of the AAA brief don't apply to a browser and Quest game.

![Before and after](graphics-before-after.jpg)

## What the renderer does now

| Area | What's in the game | Presets |
|---|---|---|
| Lighting | Warm moon key light, cool fill, camera-relative rim light; HDRI image-based lighting (Poly Haven "Moonless Golf", CC0); soft shadows that follow the player (4096 maps on Ultra and Cinematic) | All; shadows off in VR |
| Materials | Triplanar PBR on stone, wall, wood, roof, bark, path and ground (colour, normal, AO, roughness, height), macro variation to break up tiling | All |
| Wet streets | Puddles, darker wet stone and mirror-like roughness that follow the weather; animated raindrop ripples in puddles while it rains | All (ripples on desktop) |
| Weather (new) | Rain streaks animated on the GPU, splashes on the ground near the player, rain sound bed, lightning only in Storm; Weather setting: Storm, Rain or Clear night | Rain density scales with preset; less in VR |
| Wind (new) | Bare trees sway with gusts; falling autumn leaves | Balanced and up |
| Light shafts (new) | Volumetric cones under street and ballroom lamps that flicker with their lamp; skipped where a lamp sits on a pillar or wall | Balanced and up |
| Post | Screen-space AO, moon light shafts from the depth buffer (new), depth of field (new), bloom, ACES grade with split-tone, SMAA | High, Ultra, Cinematic on desktop; never in VR or Cardboard |
| Depth of field (new) | Title screen focuses on the hero lineup; Cinematic preset adds a gentle autofocus during play | High and up (title), Cinematic (play) |
| Characters | Rigged Meshy and Tripo/Mixamo models with idle, walk and run; title lineup now held facing the player while the idle plays (new) | All |
| Models (new) | Character files compressed with meshopt: 24 MB to 15 MB (38% smaller), decoded in the browser | All |
| Resolution (new) | Adaptive resolution on desktop: drops to 60% render scale when frames run slower than about 42 fps and climbs back when there's headroom; waits 6 s after load | Not Cinematic, not VR |
| VR | Fixed foveated rendering, automatic quality cap when the headset falls behind, no post or shadows | Quest |

## Graphics presets

| Preset | Meant for | Render scale | Shadows | Post |
|---|---|---|---|---|
| Performance | Phones, Quest 2 | 1× | Every 4th frame | Off |
| Balanced | Quest 3 and 3S, laptops | up to 1.25× | Every 4th frame | Off |
| High | Desktop browsers | up to 1.75× | Every 2nd frame | AO off, bloom, shafts, grade, SMAA |
| Ultra | Gaming PCs | up to 2× | Every frame, 4096 | Everything |
| Cinematic | Trailers and screenshots | 1.5× to 2.5× (supersampled) | Every frame, 4096 | Everything plus gameplay depth of field; adaptive resolution off |

First launch picks Performance on Quest 2 and phones, Balanced on Quest 3, 3S and Pro, and Ultra on desktop. Players can change it any time in Settings.

## How it was tested

- Six fixed camera views rendered before and after at 1280×720 on the Ultra preset, using the frame-stepped capture harness (`docs/graphics-before-after.jpg`).
- Render time per frame on Chrome's software renderer (relative numbers only; a real GPU is many times faster):

| View | Before | After |
|---|---|---|
| Title gate | 1225 ms | 1323 ms |
| Manor | 1376 ms | 1368 ms |
| Cemetery | 1583 ms | 1568 ms |
| Performance preset, three views (average) | 592 ms | 573 ms |

- Regression tests passed: rigged characters and companion animation, HUD, radar, map, character switching, pause, escape rooms, timed escape run, bosses, and the Performance/High/Ultra presets on desktop and mobile emulation. No page errors.
- Not yet tested on a real Meta Quest. Check frame rate in the Cemetery and Masquerade boards on Quest 2 (Performance) and Quest 3 (Balanced) before resubmitting the Meta build.

## Assets and licences

- HDRI: Poly Haven "Moonless Golf", CC0 (via the three.js repository).
- three.js r128 and its add-ons, including `lib/libs/meshopt_decoder.js` (MIT; meshoptimizer by Arseny Kapoulkine). Licence in `lib/LICENSE-three.js.txt`.
- Character models: Meshy and Tripo, rigged with Meshy and Mixamo, generated for PenGame Publishing.
- Rain, leaves, splashes, light shafts, ripples and the PBR texture sets are procedural and made for this game; no third-party files.

## Parts of the brief that don't apply here

| Brief item | Why it isn't in the game |
|---|---|
| Real-time global illumination, ray-traced or screen-space reflections | Not practical in WebGL 1/2 at playable frame rates, and unusable on Quest. Wet streets use HDRI reflections instead. |
| 8K textures | Too much memory for Quest and phones; textures stay at 1K to 2K. |
| KTX2/Basis textures | Needs a WebAssembly transcoder and re-exporting every texture; meshopt was the bigger win for download size. A candidate for a later pass. |
| Motion blur and auto exposure | Left out for VR comfort and to keep the night look consistent. |
| Google Photorealistic 3D Tiles, Cesium terrain, satellite data | Ravenbrook is a fictional town. |
| Quixel Megascans and Fab assets | Need an Unreal or paid licence, and their file sizes don't suit a streamed web game. |
| Snow and day-night cycle | The story takes place in one stormy night stuck at 11:59. |
