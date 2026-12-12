# 2026 renders, made with approximations

122 images and clips, copied unchanged from how they were posted. All were rendered before Verdigray traced these effects (main 4575c26, pull requests #18 to #20), so read them as approximations. The images kept in the repository have [their own index](https://github.com/perplexistential/Verdigray/tree/main/docs/archive-2026).

Source scenes come from the render scripts, the captions and the commit messages. Nothing was re-rendered to confirm them.

## 2026

| Image | Source scene | Where shown |
|---|---|---|
| [blender-bridge.png](archive-2026/2026/blender-bridge.png) | tools/blender/test_room.blend via export_verdigray.py (left half is Blender Cycles) | [Feature-From-Blender](Feature-From-Blender), [Features](Features) |
| [bloom.png](archive-2026/2026/bloom.png) | scenes/daves_eye.ray, mirror/floor Phong off (tools/bloom_sheet.sh); none \| --bloom 0.4 --bloom-threshold 2 \| + --glare 0.35 --glare-streaks 6 | [Feature-Bloom-and-glare](Feature-Bloom-and-glare), [Features](Features) |
| [caustics.png](archive-2026/2026/caustics.png) | scenes/caustics_wine.ray (hero, off, on); off panel: caustic_photons 0; 960x720, n 6, 12M photons | [Feature-Caustics](Feature-Caustics), [Features](Features) |
| [cel-bust-2007.png](archive-2026/2026/cel-bust-2007.png) | scenes/cel_bust.ray | [Feature-Cel-shading-and-ink-lines](Feature-Cel-shading-and-ink-lines) |
| [cel-bust.png](archive-2026/2026/cel-bust.png) | scenes/cel_bust.ray | [Feature-Cel-shading-and-ink-lines](Feature-Cel-shading-and-ink-lines), [Features](Features) |
| [cel-gpu-sheet.jpg](archive-2026/2026/cel-gpu-sheet.jpg) | scenes/cel_shading.ray, cel_bust.ray (tools/gpu-sheet.sh); --seed 1 --sampling fixed; CPU and --gpu | [Feature-Cel-shading-and-ink-lines](Feature-Cel-shading-and-ink-lines) |
| [cel-spheres-2007.png](archive-2026/2026/cel-spheres-2007.png) | scenes/tone_shading.ray | [Feature-Cel-shading-and-ink-lines](Feature-Cel-shading-and-ink-lines) |
| [cel-spheres.png](archive-2026/2026/cel-spheres.png) | scenes/cel_shading.ray | [Feature-Cel-shading-and-ink-lines](Feature-Cel-shading-and-ink-lines) |
| [cheetah-concepts.png](archive-2026/2026/cheetah-concepts.png) | scenes/cheetah_{a,b,c,d}.ray (make_cheetah.py; tools/cheetah_sheet.sh); --sampling fixed | [Feature-The-cheetah](Feature-The-cheetah) |
| [cheetah.png](archive-2026/2026/cheetah.png) | scenes/cheetah_hero.ray (make_cheetah.py hero; tools/cheetah_hero.sh); --sampling fixed --seed 1 | [Feature-The-cheetah](Feature-The-cheetah), [Features](Features) |
| [daves_eye.png](archive-2026/2026/daves_eye.png) | scenes/daves_eye.ray | [Feature-Daves-eye-in-the-mirrors](Feature-Daves-eye-in-the-mirrors), [Features](Features) |
| [daves_eye_showcase_720p.webp](archive-2026/2026/daves_eye_showcase_720p.webp) | scenes/movie_daves_eye_showcase.ray (movie.py, then tools/showcase_encode.sh); 4K frames | [Features](Features), [Home](Home) |
| [daves_mirrors_2007.png](archive-2026/2026/daves_mirrors_2007.png) | scenes/mirror.ray | [Feature-Daves-eye-in-the-mirrors](Feature-Daves-eye-in-the-mirrors) |
| [depth-of-field.png](archive-2026/2026/depth-of-field.png) | scenes/depth_of_field.ray + depth_of_field_copper.ray; pinhole \| aperture 0.22, 6 blades | [Feature-Depth-of-field](Feature-Depth-of-field), [Features](Features) |
| [dispersion-gem.png](archive-2026/2026/dispersion-gem.png) | scenes/dispersion_gem.ray | [Feature-Dispersion](Feature-Dispersion) |
| [dispersion-prism.png](archive-2026/2026/dispersion-prism.png) | scenes/dispersion_prism.ray | [Feature-Dispersion](Feature-Dispersion), [Features](Features) |
| [dispersion-wine.png](archive-2026/2026/dispersion-wine.png) | scenes/caustics_wine_dispersion.ray | [Feature-Dispersion](Feature-Dispersion) |
| [fire-campfire-loop.gif](archive-2026/2026/fire-campfire-loop.gif) | scenes/movie_campfire.ray (tools/fire_gif.sh) | [Feature-Fire](Feature-Fire) |
| [fire-campfire.png](archive-2026/2026/fire-campfire.png) | scenes/fire_campfire.ray | [Feature-Fire](Feature-Fire) |
| [fire-candle-loop.gif](archive-2026/2026/fire-candle-loop.gif) | scenes/movie_candle.ray (tools/candle_gif.sh) | [Feature-Fire](Feature-Fire) |
| [fire-candle.png](archive-2026/2026/fire-candle.png) | scenes/fire_candle.ray; --sampling fixed | [Feature-Fire](Feature-Fire), [Features](Features) |
| [fire-vs-ref.png](archive-2026/2026/fire-vs-ref.png) | old vs new fire_campfire.ray beside reference photos | [Feature-Fire](Feature-Fire) |
| [fire.png](archive-2026/2026/fire.png) | scenes/fire_campfire.ray + fire_candle.ray (tools/fire_sheet.sh); candle panel --sampling fixed | [Feature-Fire](Feature-Fire) |
| [fog.png](archive-2026/2026/fog.png) | scenes/penumbra_wine.ray \| same plus fog; right: fog density 0.015, fog_color 1 0.85 0.6, fog_g 0.5 | [Feature-Fog](Feature-Fog), [Features](Features) |
| [hair-fur-creature.png](archive-2026/2026/hair-fur-creature.png) | scenes/fur_creature.ray | [Feature-Hair-and-fur](Feature-Hair-and-fur) |
| [hair-furball.png](archive-2026/2026/hair-furball.png) | scenes/hair_furball.ray | [Feature-Hair-and-fur](Feature-Hair-and-fur), [Features](Features) |
| [hair-rug.png](archive-2026/2026/hair-rug.png) | scenes/hair_rug.ray | [Feature-Hair-and-fur](Feature-Hair-and-fur) |
| [hair-swatches.png](archive-2026/2026/hair-swatches.png) | scenes/hair_swatches.ray | [Feature-Hair-and-fur](Feature-Hair-and-fur) |
| [hdr-env.png](archive-2026/2026/hdr-env.png) | scenes/metals_path, metals_studio, metals_sky, caustics_studio (first is inferred); 960 px, 36 spp | [Feature-Studio-and-sky-lighting](Feature-Studio-and-sky-lighting), [Features](Features) |
| [iridescence-bubbles.png](archive-2026/2026/iridescence-bubbles.png) | scenes/iridescence_bubbles.ray | [Feature-Iridescence](Feature-Iridescence), [Features](Features) |
| [iridescence-coat.png](archive-2026/2026/iridescence-coat.png) | scenes/iridescence_coat.ray | [Feature-Iridescence](Feature-Iridescence) |
| [iridescence-oil.png](archive-2026/2026/iridescence-oil.png) | scenes/iridescence_oil.ray | [Feature-Iridescence](Feature-Iridescence) |
| [layered-materials.png](archive-2026/2026/layered-materials.png) | scenes/layered_1..5 (tools/layered_sheet.sh) | [Feature-Clearcoat-sheen-and-soft-plastics](Feature-Clearcoat-sheen-and-soft-plastics), [Features](Features) |
| [lens-bokeh-crop.png](archive-2026/2026/lens-bokeh-crop.png) | 3x crop of lens-wine.png | [Feature-Lens-character](Feature-Lens-character) |
| [lens-fringe-crop.png](archive-2026/2026/lens-fringe-crop.png) | 3x crop of lens-wine.png | [Feature-Lens-character](Feature-Lens-character) |
| [lens-wine-clean.png](archive-2026/2026/lens-wine-clean.png) | scenes/lens_wine.ray via make_lens.py --clean | [Feature-Lens-character](Feature-Lens-character) |
| [lens-wine.png](archive-2026/2026/lens-wine.png) | scenes/lens_wine.ray; --sampling fixed | [Feature-Lens-character](Feature-Lens-character), [Features](Features) |
| [marble-bust-first.png](archive-2026/2026/marble-bust-first.png) | scenes/marble_bust.ray | [Feature-OBJ-meshes](Feature-OBJ-meshes), [Features](Features) |
| [marble_bust_engraving.png](archive-2026/2026/marble_bust_engraving.png) | scenes/marble_bust_engraving.ray | [Feature-The-marble-bust](Feature-The-marble-bust), [Home](Home) |
| [marble_bust_hero.png](archive-2026/2026/marble_bust_hero.png) | scenes/marble_bust_hero.ray | [Feature-The-marble-bust](Feature-The-marble-bust), [Features](Features), [Home](Home) |
| [marble_bust_stipple.png](archive-2026/2026/marble_bust_stipple.png) | scenes/marble_bust_stipple.ray | [Feature-The-marble-bust](Feature-The-marble-bust), [Home](Home) |
| [motion-blur.png](archive-2026/2026/motion-blur.png) | scenes/movie_propeller.ray, movie_daves_eye.ray (tools/motion_blur_sheet.sh); movie.py --still 0 --shutter 0, 0.5, 12 | [Feature-Motion-blur](Feature-Motion-blur) |
| [movie_copper_orbit.gif](archive-2026/2026/movie_copper_orbit.gif) | scenes/movie_copper_orbit.ray (movie.py) | [Feature-Movies](Feature-Movies) |
| [movie_copper_orbit.mp4](archive-2026/2026/movie_copper_orbit.mp4) | scenes/movie_copper_orbit.ray (movie.py) | [Feature-Movies](Feature-Movies) |
| [movie_copper_orbit_still.png](archive-2026/2026/movie_copper_orbit_still.png) | scenes/movie_copper_orbit.ray (movie.py) | [Feature-Movies](Feature-Movies), [Features](Features) |
| [movie_daves_eye.mp4](archive-2026/2026/movie_daves_eye.mp4) | scenes/movie_daves_eye.ray (movie.py) | [Feature-Daves-eye-in-the-mirrors](Feature-Daves-eye-in-the-mirrors) |
| [movie_daves_eye_loop.gif](archive-2026/2026/movie_daves_eye_loop.gif) | scenes/movie_daves_eye.ray (movie.py) | [Feature-Daves-eye-in-the-mirrors](Feature-Daves-eye-in-the-mirrors) |
| [path-tracing.png](archive-2026/2026/path-tracing.png) | scenes/cornell_box.ray, still_life.ray; whitted \| path, tonemap none \| path, agx; 480 px | [Feature-Path-tracing-and-filmic-tone](Feature-Path-tracing-and-filmic-tone), [Features](Features) |
| [penumbra.png](archive-2026/2026/penumbra.png) | scenes/penumbra_wine.ray + light-size strip; point, 0.4x0.25, 1x0.6, 2.5x1.5 | [Feature-Penumbra-showcase](Feature-Penumbra-showcase), [Features](Features) |
| [soft-shadows.png](archive-2026/2026/soft-shadows.png) | scenes/soft_shadows, soft_shadows_copper, block_corners_soft (third is inferred); hard \| soft | [Feature-Soft-shadows](Feature-Soft-shadows), [Features](Features) |
| [spectral-didy-daylight.png](archive-2026/2026/spectral-didy-daylight.png) | scenes/spectral_didy_daylight.ray; --sampling fixed | [Feature-Absorption-and-mixing-paints](Feature-Absorption-and-mixing-paints) |
| [spectral-didy-sodium.png](archive-2026/2026/spectral-didy-sodium.png) | scenes/spectral_didy_sodium.ray; --sampling fixed | [Feature-Absorption-and-mixing-paints](Feature-Absorption-and-mixing-paints) |
| [spectral-didy-tungsten.png](archive-2026/2026/spectral-didy-tungsten.png) | scenes/spectral_didy_incandescent.ray; --sampling fixed | [Feature-Absorption-and-mixing-paints](Feature-Absorption-and-mixing-paints) |
| [spectral-fluor-day.png](archive-2026/2026/spectral-fluor-day.png) | scenes/spectral_fluor_day.ray; --sampling fixed | [Feature-Fluorescence](Feature-Fluorescence) |
| [spectral-fluor-uv.png](archive-2026/2026/spectral-fluor-uv.png) | scenes/spectral_fluor_uv.ray; --sampling fixed | [Feature-Fluorescence](Feature-Fluorescence), [Features](Features) |
| [spectral-lamp-candle.png](archive-2026/2026/spectral-lamp-candle.png) | scenes/spectral_lamp_candle.ray; --sampling fixed | [Feature-Lamps-with-real-spectra](Feature-Lamps-with-real-spectra) |
| [spectral-lamp-daylight.png](archive-2026/2026/spectral-lamp-daylight.png) | scenes/spectral_lamp_daylight.ray; --sampling fixed | [Feature-Lamps-with-real-spectra](Feature-Lamps-with-real-spectra) |
| [spectral-lamp-fluorescent.png](archive-2026/2026/spectral-lamp-fluorescent.png) | scenes/spectral_lamp_fluorescent.ray; --sampling fixed | [Feature-Lamps-with-real-spectra](Feature-Lamps-with-real-spectra) |
| [spectral-lamp-sodium.png](archive-2026/2026/spectral-lamp-sodium.png) | scenes/spectral_lamp_sodium.ray; --sampling fixed | [Feature-Lamps-with-real-spectra](Feature-Lamps-with-real-spectra), [Features](Features) |
| [spectral-meta-daylight.png](archive-2026/2026/spectral-meta-daylight.png) | scenes/spectral_meta_daylight.ray; --sampling fixed | [Feature-Metamerism](Feature-Metamerism) |
| [spectral-meta-sodium.png](archive-2026/2026/spectral-meta-sodium.png) | scenes/spectral_meta_sodium.ray; --sampling fixed | [Feature-Metamerism](Feature-Metamerism) |
| [spectral-meta-tungsten.png](archive-2026/2026/spectral-meta-tungsten.png) | scenes/spectral_meta_incandescent.ray; --sampling fixed | [Feature-Metamerism](Feature-Metamerism), [Features](Features) |
| [spectral-paints.png](archive-2026/2026/spectral-paints.png) | scenes/spectral_paints.ray; --sampling fixed | [Feature-Absorption-and-mixing-paints](Feature-Absorption-and-mixing-paints) |
| [spectral-water.png](archive-2026/2026/spectral-water.png) | scenes/spectral_water.ray; --sampling fixed | [Feature-Absorption-and-mixing-paints](Feature-Absorption-and-mixing-paints), [Features](Features) |
| [stippling.png](archive-2026/2026/stippling.png) | scenes/stipple_copper.ray (hatched and stippled), stipple.ray | [Feature-Stippling](Feature-Stippling), [Features](Features) |
| [subsurface.png](archive-2026/2026/subsurface.png) | scenes/subsurface.ray; plain \| marble \| jade materials | [Feature-Subsurface-scattering](Feature-Subsurface-scattering), [Features](Features) |
| [surface-relief-bark.png](archive-2026/2026/surface-relief-bark.png) | scenes/relief_bark.ray | [Feature-Surface-relief](Feature-Surface-relief) |
| [surface-relief-brick.png](archive-2026/2026/surface-relief-brick.png) | scenes/relief_brick_{flat,normal,displace}.ray | [Feature-Surface-relief](Feature-Surface-relief), [Features](Features) |
| [surface-relief-copper.png](archive-2026/2026/surface-relief-copper.png) | scenes/relief_copper_{plain,hammered}.ray | [Feature-Surface-relief](Feature-Surface-relief) |
| [texture-filter-dolly.gif](archive-2026/2026/texture-filter-dolly.gif) | scenes/texture_filter_dolly.ray (movie.py); --texture-filter off \| default | [Feature-Texture-filtering](Feature-Texture-filtering) |
| [texture-filter-dolly.mp4](archive-2026/2026/texture-filter-dolly.mp4) | scenes/texture_filter_dolly.ray (movie.py); --texture-filter off \| default | [Feature-Texture-filtering](Feature-Texture-filtering) |
| [texture-filter-spheres.png](archive-2026/2026/texture-filter-spheres.png) | scenes/texture_filter_spheres.ray; --texture-filter off \| default | [Feature-Texture-filtering](Feature-Texture-filtering) |
| [texture-filter-zoom.png](archive-2026/2026/texture-filter-zoom.png) | scenes/texture_filter_dolly.ray, one frame, close-up; --texture-filter off \| default | [Feature-Texture-filtering](Feature-Texture-filtering), [Features](Features) |
| [volumes-cloud.png](archive-2026/2026/volumes-cloud.png) | scenes/volumes_cloud.ray | [Feature-Smoke-steam-and-light-shafts](Feature-Smoke-steam-and-light-shafts) |
| [volumes-shafts.png](archive-2026/2026/volumes-shafts.png) | scenes/volumes_shafts.ray; --sampling fixed | [Feature-Smoke-steam-and-light-shafts](Feature-Smoke-steam-and-light-shafts) |
| [volumes-spot.png](archive-2026/2026/volumes-spot.png) | scenes/volumes_spot.ray; --sampling fixed | [Feature-Smoke-steam-and-light-shafts](Feature-Smoke-steam-and-light-shafts) |
| [volumes-steam.png](archive-2026/2026/volumes-steam.png) | scenes/volumes_steam.ray | [Feature-Smoke-steam-and-light-shafts](Feature-Smoke-steam-and-light-shafts), [Features](Features) |
| [walker-contact.jpg](archive-2026/2026/walker-contact.jpg) | walker scene.ray (make_walker.py, export --animation); movie.py --gpu, 9 frames | [Feature-Animated-characters](Feature-Animated-characters), [Features](Features) |
| [walker-gpu-sheet.jpg](archive-2026/2026/walker-gpu-sheet.jpg) | walker scene.ray (tools/blender/make_walker.py, export --animation; tools/gpu-sheet.sh); --seed 1 --sampling fixed; CPU and --gpu | [Feature-Animated-characters](Feature-Animated-characters) |
| [walker.gif](archive-2026/2026/walker.gif) | walker scene.ray (make_walker.py, export --animation); movie.py --gpu | [Feature-Animated-characters](Feature-Animated-characters) |
| [walker.mp4](archive-2026/2026/walker.mp4) | walker scene.ray (make_walker.py, export --animation); movie.py --gpu | [Feature-Animated-characters](Feature-Animated-characters) |

## 2007

| Image | Source scene | Where shown |
|---|---|---|
| [hard_shadows.png](archive-2026/2007/hard_shadows.png) | scenes/soft_shadows.ray without the light radius; 700x525 | [Feature-Hard-shadows](Feature-Hard-shadows), [Features](Features) |
| [part1_flat.png](archive-2026/2007/part1_flat.png) | scenes/part1.ray; 600 px | [Feature-Phong-lighting-and-shading](Feature-Phong-lighting-and-shading), [Feature-Rays-and-camera](Feature-Rays-and-camera), [Features](Features) |
| [refr_clear.png](archive-2026/2007/refr_clear.png) | scenes/ass3_original.ray without blur; 500 px | [Feature-Frosted-refraction](Feature-Frosted-refraction) |
| [refr_frosted.png](archive-2026/2007/refr_frosted.png) | scenes/ass3_original.ray plus blur 0.8; 500 px | [Feature-Frosted-refraction](Feature-Frosted-refraction), [Features](Features) |

## new

| Image | Source scene | Where shown |
|---|---|---|
| [ass4_refract.png](archive-2026/new/ass4_refract.png) | scenes/ass4_refract.ray (make gallery-render) | [Feature-Copperplate-engraving](Feature-Copperplate-engraving), [Features](Features), [New-renders-2026](New-renders-2026) |
| [desert_1_1000px.png](archive-2026/new/desert_1_1000px.png) | scenes/desert_1_1000px.ray (make gallery-render) | [New-renders-2026](New-renders-2026) |
| [engraved_city.png](archive-2026/new/engraved_city.png) | scenes/engraved_city.ray (make gallery-render) | [New-renders-2026](New-renders-2026) |
| [heavy_field_900px.png](archive-2026/new/heavy_field_900px.png) | scenes/heavy_field.ray (make gallery-render); xres 900 | [Feature-Speed](Feature-Speed), [Features](Features), [New-renders-2026](New-renders-2026) |
| [pyramid.png](archive-2026/new/pyramid.png) | scenes/pyramid.ray (make gallery-render) | [New-renders-2026](New-renders-2026) |
| [triforce.png](archive-2026/new/triforce.png) | scenes/triforce.ray (make gallery-render) | [New-renders-2026](New-renders-2026) |

## copper

| Image | Source scene | Where shown |
|---|---|---|
| [ass4_refract_leister_copperink.png](archive-2026/copper/ass4_refract_leister_copperink.png) | scenes/copper/ass4_refract_leister_copperink.ray; 800 px | [Copper-looks](Copper-looks) |
| [ass4_refract_leister_negative.png](archive-2026/copper/ass4_refract_leister_negative.png) | scenes/copper/ass4_refract_leister_negative.ray; 800 px | [Copper-looks](Copper-looks) |
| [ass4_refract_leister_plate.png](archive-2026/copper/ass4_refract_leister_plate.png) | scenes/copper/ass4_refract_leister_plate.ray; 800 px | [Copper-looks](Copper-looks) |
| [ass4_refract_leister_rosegilt.png](archive-2026/copper/ass4_refract_leister_rosegilt.png) | scenes/copper/ass4_refract_leister_rosegilt.ray; 800 px | [Copper-looks](Copper-looks) |
| [ass4_refract_leister_sepia.png](archive-2026/copper/ass4_refract_leister_sepia.png) | scenes/copper/ass4_refract_leister_sepia.ray; 800 px | [Copper-looks](Copper-looks) |
| [ass4_refract_leister_verdigris.png](archive-2026/copper/ass4_refract_leister_verdigris.png) | scenes/copper/ass4_refract_leister_verdigris.ray; 800 px | [Copper-looks](Copper-looks) |
| [engraved_city_copperink.png](archive-2026/copper/engraved_city_copperink.png) | engraved_city look, generated by make_copper_looks.py; 1000 px | [Copper-looks](Copper-looks) |
| [engraved_city_negative.png](archive-2026/copper/engraved_city_negative.png) | engraved_city look, generated by make_copper_looks.py; 1000 px | [Copper-looks](Copper-looks) |
| [engraved_city_plate.png](archive-2026/copper/engraved_city_plate.png) | engraved_city look, generated by make_copper_looks.py; 1000 px | [Copper-looks](Copper-looks) |
| [engraved_city_rosegilt.png](archive-2026/copper/engraved_city_rosegilt.png) | engraved_city look, generated by make_copper_looks.py; 1000 px | [Copper-looks](Copper-looks) |
| [engraved_city_sepia.png](archive-2026/copper/engraved_city_sepia.png) | engraved_city look, generated by make_copper_looks.py; 1000 px | [Copper-looks](Copper-looks) |
| [engraved_city_verdigris.png](archive-2026/copper/engraved_city_verdigris.png) | engraved_city look, generated by make_copper_looks.py; 1000 px | [Copper-looks](Copper-looks) |
| [leister_crosshatch_copperink.png](archive-2026/copper/leister_crosshatch_copperink.png) | scenes/copper/leister_crosshatch_copperink.ray; 800 px | [Copper-looks](Copper-looks), [Feature-Copper-colours](Feature-Copper-colours) |
| [leister_crosshatch_negative.png](archive-2026/copper/leister_crosshatch_negative.png) | scenes/copper/leister_crosshatch_negative.ray; 800 px | [Copper-looks](Copper-looks), [Feature-Copper-colours](Feature-Copper-colours) |
| [leister_crosshatch_plate.png](archive-2026/copper/leister_crosshatch_plate.png) | scenes/copper/leister_crosshatch_plate.ray; 800 px | [Copper-looks](Copper-looks), [Copperplate-engraving-Leister](Copperplate-engraving-Leister), [Feature-Copper-colours](Feature-Copper-colours) |
| [leister_crosshatch_rosegilt.png](archive-2026/copper/leister_crosshatch_rosegilt.png) | scenes/copper/leister_crosshatch_rosegilt.ray; 800 px | [Copper-looks](Copper-looks), [Feature-Copper-colours](Feature-Copper-colours) |
| [leister_crosshatch_sepia.png](archive-2026/copper/leister_crosshatch_sepia.png) | scenes/copper/leister_crosshatch_sepia.ray; 800 px | [Copper-looks](Copper-looks), [Copperplate-engraving-Leister](Copperplate-engraving-Leister), [Feature-Copper-colours](Feature-Copper-colours) |
| [leister_crosshatch_verdigris.png](archive-2026/copper/leister_crosshatch_verdigris.png) | scenes/copper/leister_crosshatch_verdigris.ray; 800 px | [Copper-looks](Copper-looks), [Copperplate-engraving-Leister](Copperplate-engraving-Leister), [Feature-Copper-colours](Feature-Copper-colours), [Features](Features) |

## leister

| Image | Source scene | Where shown |
|---|---|---|
| [crosshatch-after.png](archive-2026/leister/crosshatch-after.png) | scenes/leister_crosshatch.ray | [Copperplate-engraving-Leister](Copperplate-engraving-Leister), [Feature-Leister-check-and-fixes](Feature-Leister-check-and-fixes), [Features](Features) |
| [leister-check-side-by-side.png](archive-2026/leister/leister-check-side-by-side.png) | Leister scenes, code before vs after the fix | [Copperplate-engraving-Leister](Copperplate-engraving-Leister) |
| [leister-fix-side-by-side.png](archive-2026/leister/leister-fix-side-by-side.png) | Leister scenes, code before vs after the fix | [Copperplate-engraving-Leister](Copperplate-engraving-Leister), [Feature-Leister-check-and-fixes](Feature-Leister-check-and-fixes) |

## thumbs

| Image | Source scene | Where shown |
|---|---|---|
| [copper.png](archive-2026/thumbs/copper.png) | crop of copper/engraved_city_plate.png | [Home](Home) |
| [features.png](archive-2026/thumbs/features.png) | collage of four feature images | [Home](Home) |
| [leister.png](archive-2026/thumbs/leister.png) | leister cross-hatch sphere crop | [Home](Home) |
| [new.png](archive-2026/thumbs/new.png) | crop of new/engraved_city.png | [Feature-Render-the-gallery](Feature-Render-the-gallery), [Features](Features), [Home](Home) |
| [speed.png](archive-2026/thumbs/speed.png) | resize of new/ass4_refract.png | [Home](Home) |

## historic/rerender

| Image | Source scene | Where shown |
|---|---|---|
| [a4_5_2026.png](archive-2026/historic/rerender/a4_5_2026.png) | scenes/block_corners.ray; 600 px | [Historic-Reflection-and-refraction](Historic-Reflection-and-refraction) |
| [assignment_3_2026.png](archive-2026/historic/rerender/assignment_3_2026.png) | scenes/ass3_original.ray; 600 px | [Feature-Glossy-reflection](Feature-Glossy-reflection), [Features](Features), [Historic-Reflection-and-refraction](Historic-Reflection-and-refraction) |
| [daves_mirror_400x400_2026.png](archive-2026/historic/rerender/daves_mirror_400x400_2026.png) | scenes/mirror.ray; 800 px | [Historic-Reflection-and-refraction](Historic-Reflection-and-refraction) |
| [sp_2026.png](archive-2026/historic/rerender/sp_2026.png) | scenes/sp.ray; 600 px | [Historic-Early-versions](Historic-Early-versions) |

## video

| Image | Source scene | Where shown |
|---|---|---|
| [daves_eye_showcase_1080p.mp4](archive-2026/video/daves_eye_showcase_1080p.mp4) | scenes/movie_daves_eye_showcase.ray (movie.py, then tools/showcase_encode.sh); 4K frames | [Features](Features), [Home](Home), [repo: README.md](https://github.com/perplexistential/Verdigray/blob/main/README.md) |
