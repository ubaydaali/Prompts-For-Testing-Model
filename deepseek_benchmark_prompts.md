# برومبتات اختبار نموذج DeepSeek-V4.1-Flash

مجموعة من أربعة برومبتات متقدمة لاختبار قدرات البرمجة والرسوميات ثلاثية الأبعاد والصوتيات في نموذج **DeepSeek-V4.1-Flash** (أو أي نموذج برمجة متقدم). صُمم كل برومبت ليُنتج **ملف HTML واحدًا متكاملًا** يعمل مباشرة في المتصفح دون أي صور أو ملفات خارجية.

> **ملاحظة:** يمكنك نسخ كل برومبت على حدة بضغطة واحدة عبر زر النسخ الموجود أعلى يمين كل صندوق نصي على GitHub.

## 1. لعبة تصويب ثلاثية الأبعاد بأسلوب Call of Duty (Sunlit Citadel)

**شرح الاختبار:** يختبر قدرة النموذج على بناء لعبة FPS ثلاثية الأبعاد كاملة ببيئة معمارية واقعية (ساحة حجرية وبرج ساعة متضرر)، مع خامات PBR مولّدة برمجيًا، وسلاح ثلاثي الأبعاد مع تصويب ADS وارتداد وتبديل ذخيرة، وذكاء اصطناعي للأعداء يحتمي خلف الحواجز، وخريطة رادار مصغرة، ومؤثرات صوتية عبر Web Audio API.

````text
Build a complete, production-grade 3D tactical first-person shooter ("SUNLIT CITADEL") inspired by modern *Call of Duty* urban combat, delivered as ONE single, self-contained HTML file (`index.html`) that runs immediately when opened in a modern desktop browser.

### 1. Strict Single-File & Execution Constraints
- Output **one** complete `<!DOCTYPE html>` file containing all HTML, CSS, and ES-module JavaScript inline.
- Load Three.js **only** via a pinned ES module import map from a reliable CDN (`https://unpkg.com/three@0.169.0/build/three.module.js`). Do not load external `.glb`, `.obj`, `.png`, `.jpg`, `.hdr`, `.wav`, or `.mp3` files—every texture, normal/roughness map, environment reflection map, 3D mesh, and sound effect must be procedurally synthesized in code.
- Zero placeholders, zero `// TODO` comments, zero stubbed functions, zero truncated blocks, and zero runtime console errors.
- Clamp frame delta time (`dt = Math.min(clock.getDelta(), 0.05)`) to prevent physics tunneling on tab switches. Handle window resizing cleanly.

### 2. Realistic Architectural Environment & Procedural PBR Materials
Construct a playable, multi-lane **sunlit Mediterranean / Middle Eastern stone courtyard and ruined clock-tower plaza** (~70m × 70m bounded combat arena) with clear sightlines, flanking alleys, and elevated vantage points. **Strictly NO neon colors, NO sci-fi glow, and NO flat untextured boxes.**
- **Procedural Canvas PBR Texture Suite**: Generate tileable offscreen `<canvas>` textures (minimum 512×512) producing paired **albedo (`map`)**, **bump/normal (`bumpMap` or tangent-space `normalMap`)**, and **roughness (`roughnessMap`)** textures for:
  1. Weathered sandstone ashlar blocks with mortar joints, surface pitting, and subtle warm ochre/limestone variation.
  2. Cracked sun-baked plaster and exposed concrete rubble.
  3. Cobblestone / flagstone plaza tiles with dusty crevices.
  4. Burlap sandbags with woven fabric grain and seam stitching.
  5. Stenciled military wooden supply crates with wood grain and dark metal corner brackets.
  6. Patinated bronze / oxidized iron for clock-tower hands, railings, and street lanterns.
- **Architectural Landmarks & Tactical Props**:
  - A central **ruined stone clock tower** (multi-tier masonry, damaged upper parapet, recessed clock face with Roman numerals and oxidized hands, ground-level pass-through arches).
  - Perimeter two-story sandstone courtyard buildings with **true recessed arched doorways** (constructed with architrave geometry/extruded archways, not painted rectangles), wooden shutters, colonnaded walkways, and roof parapets.
  - Tactical cover clusters distributed across lanes: curved sandbag emplacements, stacked wooden crates, low concrete Jersey barriers, stone fountain basin, and fallen masonry chunks.
- **Atmosphere & Photorealistic Daylight Lighting**:
  - Use `ACESFilmicToneMapping`, `SRGBColorSpace`, and `PCFSoftShadowMap` (2048×2048 directional shadow map tightly fitted to the plaza frustum with bias tuning to eliminate shadow acne).
  - Generate a procedural equirectangular golden-hour/hazy Mediterranean sky dome and feed it through `PMREMGenerator` for realistic ambient IBL reflections.
  - Combine a warm low-angle directional sun (`#FFE4B5`), cool sky/ground `HemisphereLight`, subtle warm distance `FogExp2`, and drifting **volumetric-style sunlit dust motes** (additive-blended soft procedural sprite particles drifting gently through light shafts).

### 3. First-Person Controller & Realistic 3D Tactical Rifle Viewmodel
- **Movement & Collision**: WASD movement, Shift to sprint (lowers weapon slightly), Space to jump, C or Ctrl to crouch (smooth camera height interpolation + tighter weapon spread). Implement solid **cylinder-vs-AABB** sliding collision against all walls, columns, crates, and barriers so the player never clips through cover or gets stuck on corners.
- **Detailed Multi-Part 3D Tactical Rifle Viewmodel** (attached to the camera rig with depth-clear or tight near-plane rendering so it never clips into walls):
  - Sculpted receiver, Picatinny top rail, handguard with vents, barrel with flash hider, angled magazine, stock, and crisp front/rear **iron sights** (ring + post aligned to screen center).
  - Metallic gunmetal PBR finish with procedural brushed-steel roughness map.
- **ADS (Aim Down Sights) & Weapon Mechanics**:
  - **Right-click (hold or toggle)** smoothly interpolates the rifle to center-screen iron-sight alignment, narrows camera FOV (e.g., 75° → 50°), lowers mouse sensitivity proportionally, and tightens ballistic spread.
  - **Left-click** fires automatic/burst rounds (e.g., 650 RPM) with procedural **recoil kickback** (pitch/yaw camera kick with smooth spring recovery + Z-axis weapon kick), a brief dynamic `PointLight` + 3D star-shaped **muzzle flash** mesh, bullet tracer streaks, surface impact sparks/dust puffs, and physically spinning **ejected brass shell casings** popping out of the ejection port with gravity and bounce.
  - **R to reload** (30-round magazine / 120 reserve): animated multi-stage reload (tilt rifle, drop magazine, insert fresh magazine, rack charging handle) with synced mechanical audio and ammo counter update.
  - Procedural weapon sway on mouse look and figure-8 walk/sprint bobbing.

### 4. Intelligent Tactical Enemy AI & Combat Loop
- **Articulated 3D Enemy Soldiers**: Multi-part humanoids (tactical helmet, torso vest, upper/lower limbs, held rifle) with procedural walk-cycle leg swing, aim-stance torso orientation, muzzle flash on fire, and death fall animation.
- **Finite-State Tactical AI** (using precomputed cover nodes around crates/walls/arches and raycast line-of-sight checks):
  - `PATROL`: Moves smoothly along plaza waypoints while scanning for the player.
  - `ADVANCE / FLANK`: Repositions toward mid-range cover nodes when alerted.
  - `TAKE_COVER`: Crouches behind the nearest wall/crate node that breaks player line-of-sight when taking fire or reloading.
  - `PEEK_AND_FIRE`: Steps/leans out from cover for controlled 3–5 round bursts with telegraphed muzzle flash and balanced accuracy, then ducks back behind cover.
- **Hit Detection & Feedback**:
  - Accurate raycast hitboxes distinguishing **headshots (2× damage, red X hit-marker + crisp helmet-dink SFX)** from **body shots (white X hit-marker + thud SFX)**.
  - Directional red **damage indicator arc** + radial blood/desaturation **health vignette** when hit, with delayed tactical health regeneration after staying out of fire.
- **Wave & Objective Progression**:
  - Escalating waves (e.g., Wave 1: 4 hostiles → Wave 2: 6 hostiles → Wave 3: 8 hostiles + armored squad leader) with a clear objective tracker ("Secure Clock-Tower Plaza — Hostiles Remaining: X"), wave-clear resupply bonus, score/headshot counter, and victory/defeat restart flow.

### 5. Procedural Web Audio API Sound Engine
Synthesize all audio dynamically on first user interaction (unlocking `AudioContext`) with zero external files:
- **Gunshots**: Layered high-energy filtered white/pink noise crack + punchy low-frequency pitch-dropped sine thump + short procedural convolution/delay courtyard slapback echo.
- **Enemy Gunfire**: Distance-attenuated, slightly darker acoustic profile so player and enemy fire are immediately distinguishable.
- **Shell Clink**: High-pitched metallic dual-sine ping delayed ~350ms after firing.
- **Reload Sequence**: Distinct mag-out click, mag-in thud, and bolt-rack metallic slide.
- **Footsteps**: Rhythmic low-pass noise bursts synced to walk/sprint stride phase.
- **Hit-Marker & Headshot**: Crisp transient tick for body hits; resonant metallic ping for headshots.

### 6. Military HUD, Radar Minimap & Pointer-Lock Menu
- **Clean Tactical HUD**: Dynamic crosshair (expands with movement/recoil, fades out seamlessly in ADS), bottom-right ammo/magazine counter + fire mode, bottom-left health bar, top-center wave/objective tracker & compass bearing strip, and a **top-left circular 2D Canvas radar minimap** showing plaza walls/cover, player facing cone, and enemy pings (revealed when firing or within radar range).
- **Start / Pause / Pointer-Lock Overlay**: Clean translucent military-briefing overlay with "DEPLOY / RESUME", mouse sensitivity slider, master volume slider, controls legend (`WASD`, `Mouse`, `RMB` ADS, `R` Reload, `Shift` Sprint, `C` Crouch, `ESC` Pause), and seamless pointer-lock re-entry without getting stuck on `ESC`.

Return ONLY the single complete HTML file inside a single ```html code block.
````

## 2. استوديو ساعة توربيون ميكانيكية ثلاثية الأبعاد (Chrono-Atelier: Calibre T-01)

**شرح الاختبار:** اختبار هندسي ورياضي غير مخصص للألعاب؛ يقيس دقة النموذج في بناء تروس متشابكة رياضيًا (Involute Gears)، وقفص توربيون دوّار، وميزان ونابض شعري يتحركان بتزامن حي مع صوت التكتكة الميكانيكية عبر Web Audio، مع شريط عرض مفكك (Exploded View) وتحكم بالسرعة البطيئة ولوحة قياسات حية.

````text
Build a complete, non-game, museum-grade **3D Interactive Mechanical Tourbillon Watch & Horology Physics Studio** ("CHRONO-ATELIER: CALIBRE T-01") delivered as ONE single, self-contained HTML file (`index.html`) that runs immediately when opened in a modern desktop browser. This is an elite 3D engineering, kinematics, and procedural PBR material showcase—NOT a game.

### 1. Strict Single-File & Execution Constraints
- Output **one** complete `<!DOCTYPE html>` file containing all HTML, CSS, and ES-module JavaScript inline.
- Load Three.js and `OrbitControls` **only** via a pinned ES module import map from a reliable CDN (`https://unpkg.com/three@0.169.0/build/three.module.js` and `https://unpkg.com/three@0.169.0/examples/jsm/controls/OrbitControls.js`). Do not reference any external textures, HDRIs, 3D models, fonts, or audio files.
- Zero placeholders, zero `// TODO` comments, zero stubbed functions, zero truncated code, and zero console errors.
- Clamp `dt = Math.min(clock.getDelta(), 0.05)` and handle viewport resizing cleanly.

### 2. Mathematically Accurate Horological Kinematics & Involute Gear Geometry
Every rotating and oscillating component must be governed by an explicit, deterministic kinematic solver—never arbitrary eyeballed rotation speeds:
- **True Procedural Involute Gear Generator**: Write a reusable `createInvoluteGear({ teeth, module, thickness, hubRadius, spokes, bevel })` builder that computes an exact 2D `THREE.Shape` using a **20° pressure angle** involute tooth profile (base circle, pitch circle r_p = (m * z) / 2, addendum r_a = r_p + m, dedendum r_d = r_p - 1.25m, root fillets, and skeletonized spoked cutouts) and extrudes it with subtle chamfers.
- **Exact Interlocking Gear Train Placement**: Place every meshing gear pair at exact center-to-center distance d = r_p1 + r_p2 (with a tiny realistic backlash clearance) and compute exact initial angular phase offsets so teeth interlock cleanly without overlapping or clipping. Include:
  1. **Mainspring Barrel** (ratchet wheel, click spring, visible coiled blued-steel mainspring inside openworked drum, e.g., z = 72).
  2. **Center Wheel & Pinion** (drives minute hand, 1 rev/hour).
  3. **Third Wheel & Pinion** (step-up stage).
  4. **Fixed Fourth Wheel** (stationary coaxial wheel around which the tourbillon's escape pinion orbits).
  5. **One-Minute Flying/Bridged Tourbillon Cage** (rotating at exactly **1 RPM** at `1.0x` real-time speed, sculpted skeletonized titanium/steel upper and lower carriage bridges with bevels and micro-screws).
- **Swiss Lever Escapement & Oscillating Balance Assembly** (mounted inside the rotating tourbillon cage):
  - **Escape Wheel**: 15 club-shaped horological teeth (custom procedural profile, not generic triangles) advancing in discrete impulses synchronized to the pallet fork.
  - **Swiss Lever Pallet Fork**: Pivoting Y-shaped steel anchor with two **translucent ruby pallet stones** (`MeshPhysicalMaterial` with crimson transmission/IOR) rocking cleanly between banking pins at each beat.
  - **Free-Sprung Balance Wheel**: Weighted gold rim with micro-poising timing screws oscillating harmonically at **21,600 vph (3 Hz = 6 beats/sec = 360 BPM)** at `1.0x` speed (with realistic ~270°–300° peak amplitude).
  - **Breathing Hairspring (Balance Spring)**: Multi-turn Archimedes spiral rendered as a smooth 3D metallic ribbon/tube whose radial coils dynamically expand and contract smoothly in phase with the balance wheel's angular displacement.
- **Skeletonized Watch Case, Dial & Hands**:
  - Polished 18k rose-gold or brushed grade-5 titanium round case with curved lugs, fluted winding crown (rotatable or animated), exhibition sapphire caseback, and front domed **sapphire crystal** (`MeshPhysicalMaterial` with subtle anti-reflective blue-violet sheen and low-opacity reflection that never obscures inspection).
  - Openworked chapter ring with applied metallic hour indices, blued-steel Breguet/dauphine hour & minute hands driven from the center wheel, and a subtle subsidiary seconds indicator on the tourbillon bridge.
  - Synthetic **ruby jewel bearings** set in gold chatons at every pivot, plus thermally blued slotted bridge screws.

### 3. Procedural PBR Metallic, Guilloché & Sapphire Materials
- Generate a procedural studio HDR-like environment map via offscreen `<canvas>` + `THREE.PMREMGenerator` (distinct softbox light strips and dark contrast cards so curved chamfers and polished bevels catch crisp specular highlights).
- Synthesize high-resolution offscreen `<canvas>` **roughness**, **bump/normal**, and **albedo** maps for:
  - **Côtes de Genève (Geneva Stripes)** on the mainplate and movement bridges.
  - **Perlage (circular graining)** on recessed lower plates.
  - **Sunburst radial brushing** on brass/gold wheels and barrel ratchet.
  - **Circular satin brushing** on the watch case bezel.
- Use `THREE.ACESFilmicToneMapping`, `SRGBColorSpace`, and soft shadows (`PCFSoftShadowMap`, 2048×2048) with micro-shadow bias suitable for millimeter-scale geometry.

### 4. Synchronized Procedural Horology Web Audio Engine
Synthesize authentic mechanical watch acoustics via Web Audio API (muted until user clicks an Audio toggle or interacts, with clean volume control):
- **Real-Time Beat Sync**: Trigger each **tick** and **tock** directly from the escapement kinematic state crossings (never an unsynced `setInterval`), so slowing time to `0.1x` or speeding to `4x` accurately stretches or accelerates the mechanical cadence.
- **Three-Part Acoustic Impulse per Beat**: Model the real Swiss lever escapement signature—(1) unlock click, (2) high-frequency metallic impulse transient (~4.5–8 kHz bandpass-filtered micro-burst), and (3) subtle pallet-stone drop resonance—with a faint harmonic distinction between alternating "tick" and "tock" beats.

### 5. Interactive Horology Studio Controls & Live Telemetry HUD
Design a sleek, understated Swiss-horology atelier interface (obsidian/champagne glassmorphism, crisp tabular monospace numerals, collapsible panel so the 3D movement remains the hero):
- **Exploded View Slider (`0%` to `100%`)**: Smoothly translates every coaxial assembly layer (sapphire crystal, hands, dial ring, upper bridges, tourbillon cage, balance wheel, pallet fork, escape wheel, gear train, barrel, mainplate, caseback) along the vertical Z-axis with subtle thin dashed alignment guide axes appearing as explosion increases, while all gears and the escapement continue running live.
- **Time-Scale / Slow-Motion Slider (`0.1x` to `4.0x`)** + **Play / Pause** toggle + **1.0x Real-Time Reset** button.
- **Lighting Presets** (live switching of PMREM studio environment, key/rim/fill light color temperatures, exposure, and backdrop gradient):
  1. `Warm Studio` (champagne key light, warm dark walnut/charcoal studio backdrop).
  2. `Daylight` (neutral 5600K watchmaker bench lighting, crisp high-key silver reflections).
  3. `Macro Inspection` (dramatic high-contrast dark-field jeweler's loupe rim lighting highlighting bevels, rubies, and escapement action).
- **Camera Focus Presets** (smooth damped interpolation of camera position & `OrbitControls` target, immediately yielding control if the user drags):
  1. `Full Dial`
  2. `Tourbillon Macro`
  3. `Escapement Close-up`
  4. `Back Case` (exhibition sapphire view of mainplate, Geneva stripes, and mainspring barrel)
- **Live Horology Telemetry HUD** (real-time tabular readouts updated smoothly from the physics engine):
  - **BPM** (live effective beats per minute scaled by simulation speed) & **Frequency** (`21,600 vph / 3.00 Hz` base).
  - **Gear Ratios** (exact displayed ratios from Barrel → Center → Third → Escape & Tourbillon 1:1 RPM).
  - **Torque & Power Reserve** (live mainspring torque in `mN·m`, remaining power reserve in hours out of 72h with an interactive "Wind Mainspring" button that animates the crown and barrel ratchet).
  - **Balance Amplitude** (degrees) and a compact live **Acoustic/Kinematic Beat Oscilloscope** canvas tracing the balance wheel's harmonic angle and escapement impulse spikes in real time.

Return ONLY the single complete HTML file inside a single ```html code block.
````

## 3. فيلم كرتوني مدته 15 ثانية بالأكواد داخل مشغل فيديو قابل للتكبير

**شرح الاختبار:** يختبر قدرات الرسم ثنائي الأبعاد والتحريك السينمائي (HTML5 Canvas 2D)؛ حيث يبني فيلمًا كرتونيًا من 3 لقطات قريبة جدًا من الكاميرا بألوان طبيعية دافئة وموسيقى متزامنة عبر Web Audio، داخل مشغل فيديو احترافي يدعم التكبير والتصغير السلس (حتى 3x) دون تشويش الخطوط المتجهة.

````text
You are tasked with building ONE complete, self-contained HTML file (`index.html`) containing a 15-second, pure-code animated cartoon short film rendered inside a professional interactive video player.

### 1. Strict Technical & Self-Containment Rules
- **Single-File, Zero-Dependency Architecture:** Output ONE complete `.html` file with all HTML, CSS, and vanilla JavaScript inline. Use **zero** external images, **zero** external videos, **zero** external audio files, **zero** base64-encoded media blobs, **zero** external fonts, and **zero** third-party libraries or CDNs.
- **Rendering Engine:** Use HTML5 Canvas 2D at an internal logical resolution of `1920x1080` (16:9), scaled responsively to fit any viewport while preserving exact aspect ratio and sharp HiDPI (`window.devicePixelRatio`) vector rendering.
- **Deterministic 60fps Animation Loop:** Drive playback with `requestAnimationFrame` targeting 60fps across a fixed `15.0`-second timeline (`0.000` to `15.000` seconds). Architecture must separate time-based scene evaluation (`renderScene(ctx, timeSec)`) from playback state so that scrubbing, pausing, replaying, zooming, and panning always render frame-exact, deterministic visuals immediately—even while paused.
- **Zero Placeholders or Bugs:** Every path, animation curve, UI handler, and audio synth node must be fully implemented and verified for zero runtime exceptions, zero memory leaks, and zero audio clicks or stuck oscillators.

### 2. Interactive Video Player UI & Vector-Sharp Zoom/Pan
Design a refined, dark-espresso/warm-charcoal cinema player interface that frames the 16:9 canvas cleanly without obscuring the artwork:
- **Transport Controls:**
  - **Play / Pause** button (also toggleable via `Space` key).
  - **Replay** button (resets timeline to `00:00.0` and starts playback from the beginning).
  - **Mute / Unmute** toggle button with clear visual state.
- **Timeline Scrubber:**
  - Live timecode display formatted strictly as `00:00.0 / 00:15.0` (updating smoothly at tenths of a second).
  - Interactive progress bar supporting both click-to-seek and smooth click-and-drag scrubbing.
  - Visible **shot markers** at `00:00.0` (Shot 1), `00:05.0` (Shot 2), and `00:10.0` (Shot 3) with subtle hover labels.
- **Real-Time Vector Zoom & Pan System:**
  - Dedicated **`+` (Zoom In)** and **`-` (Zoom Out)** buttons.
  - Continuous **Zoom Slider** spanning `1.0x` to `3.0x` with a live numeric readout (e.g., `1.75x`).
  - **Mouse-Wheel Zoom** over the canvas, smoothly zooming toward the mouse cursor position.
  - **Click-and-Drag Panning** whenever zoom `> 1.0x`, with smooth cursor feedback (`grab` / `grabbing`) and strict boundary clamping so the artwork can never be dragged off-screen.
  - **`Reset Zoom`** button that smoothly or immediately restores zoom to `1.0x` and pan offset to `(0, 0)`.
  - **CRITICAL VECTOR SHARPNESS REQUIREMENT:** Zoom and pan MUST be applied directly inside the Canvas 2D rendering pipeline via `ctx.translate(...)` and `ctx.scale(...)` *before* vector paths are drawn—**NEVER** via CSS `transform: scale()` on a rasterized bitmap. Vector ink lines, eyelashes, paper creases, and steam curves must remain razor-sharp at `3.0x` zoom both during live playback and while paused.

### 3. Art Direction & Natural Editorial Color Palette
Adopt a warm, painterly Studio Ghibli / Pixar-inspired storybook aesthetic with refined hand-inked charm:
- **Color Palette (Strict Adherence):**
  - **Morning Sunlight & Rim Light:** Warm Sunbeam Gold (`#F6D79A`), Honey-Amber Rim (`#E8A85A`), Soft Cream Highlight (`#FFF8E7`).
  - **Atmospheric Backgrounds & Paper:** Soft Cream Paper Sky (`#F5EFE2`), Warm Parchment (`#EADEC9`), Muted Dusty Mist (`#D9D2C5`).
  - **Natural Foliage & Wardrobe:** Muted Sage Green (`#7B9378`), Soft Olive Shadow (`#4B5F49`), Warm Linen (`#E5DCCB`).
  - **Craft & Workshop Materials:** Warm Terracotta Ceramic (`#C46D4E`), Kiln Clay Shadow (`#944832`), Sunlit Oak & Cedar Wood (`#A6754B`, `#6E4A2E`, `#4A3120`).
  - **Ink Outlines:** Warm Chestnut (`#3A2820`) and Soft Charcoal (`#261E1A`) with varied organic line weights—never harsh pure `#000000`.
  - **STRICT PROHIBITION:** Zero neon colors, zero electric cyan/magenta, zero oversaturated RGB primaries, and zero flat unshaded geometric primitives.
- **Painterly Craft Details:**
  - Use layered multi-stop linear/radial gradients for soft cel-shading, directional warm rim-light strokes along sunlit edges, and a subtle procedural watercolor-paper grain texture generated once on an offscreen canvas and composited lightly over the frame for 60fps performance.

### 4. Cinematic Close-Up Framing & Character Craft
All three shots must be composed as **intimate close-ups and medium close-ups** so the viewer feels inches away from the subject:
- **Generous Framing:** In character shots, the character's head, face, and shoulders occupy a large, commanding portion of the 1920x1080 frame (roughly 50%–65% of vertical height), with close-up foreground interactions.
- **Expressive Layered Eyes:** Construct eyes with distinct anatomical layers: soft-shaded sclera, warm multi-tone radial iris, responsive pupil, curved upper and lower eyelids with delicate lash strokes, natural asymmetric blinking (fast close, gentle ease-out open), subtle eye-tracking micro-movements, and dual warm specular catchlights that shimmer with the light source.
- **Living Secondary Motion:** Animate continuous gentle breathing (subtle shoulder/chest rise and head bob), damped harmonic sway in individual hair strands and the character's sage-green scarf, fine finger articulation during paper folding, and subtle ear/whisker twitches on the cat.
- **Optical Depth & Camera Motion:** Include layered foreground and background depth-of-field bokeh (soft warm golden light orbs, gently blurred foreground leaf silhouettes or workbench edges), subtle volumetric diagonal sunbeams with drifting illuminated dust motes, and smooth, continuous slow dolly push-ins / tracking pans (no static locked-off slides).

### 5. Cohesive 15-Second Storyboard: *"Morning in the Sunlit Workshop"*
Implement three seamless, emotionally connected shots with smooth cinematic transitions (`0.35s` warm cross-dissolves between shots) and continuous slow camera movement:

- **Shot 1 (`0.0s – 5.0s`): *Steaming Tea & Sleeping Tabby* (Extreme Close-Up + Rack Focus)**
  - **Composition:** Extreme close-up of a handcrafted terracotta ceramic teacup resting on a warm, grain-textured oak workbench in the lower-left foreground. Translucent, curling ribbons of steam rise gracefully into a diagonal golden morning sunbeam filled with softly floating dust motes.
  - **Motion & Rack Focus:** A slow, intimate lateral dolly drift runs across the entire shot. From `0.0s` to `2.2s`, the teacup rim, glazed specular highlight, and curling steam are in crisp focus while a curled-up ginger-tabby cat sleeping just behind the cup on the right sits in soft background warmth. Between `2.2s` and `3.2s`, perform a smooth cinematic rack-focus shift (softening the foreground cup rim while sharpening the cat's head, fur tufts, and whiskers). Between `3.0s` and `4.1s`, the sleeping cat's striped ear performs a charming two-stage twitch, its whiskers quiver lightly, and its flank rises and falls with a slow breath.

- **Shot 2 (`5.0s – 10.0s`): *Folding the Paper Bird* (Intimate Medium Close-Up)**
  - **Composition:** Smooth warm cross-dissolve into a close-up of a young illustrator (warm olive-tan skin, tousled chestnut hair catching honey-amber rim light, wearing a soft sage scarf over a cream linen shirt) filling the center-right of the frame, bathed in window sunlight with soft sunlit workshop bokeh behind them.
  - **Action & Performance:**
    - `5.0s – 7.3s`: The character looks downward with focused warmth as their articulated close-up hands in the lower foreground crease and fold the final crisp wing of a cream origami paper bird. Hair strands and scarf edges sway gently with subtle breathing.
    - `7.3s – 8.3s`: The character lifts the finished paper bird closer to their face, eyes tracking upward with a warm, proud smile and a natural, gentle blink.
    - `8.3s – 10.0s`: With a slight slow camera push-in, the character puckers softly and exhales a delicate stream of sunlit air (rendered as faint, painterly wind ribbons and swirling golden dust motes). The paper bird lifts off their open fingertips, its folded wings flexing as it glides upward and to the right into the bright sunbeam.

- **Shot 3 (`10.0s – 15.0s`): *Flight Into Morning Light* (Tracking Close-Up -> Emotional Reaction -> Warm Fade)**
  - **Composition & Action:**
    - `10.0s – 12.6s`: Intimate tracking close-up gliding smoothly alongside the cream origami bird as it banks and floats gracefully from left to right past soft-focus sage potted-plant leaves and warm sunlit wooden window mullions, casting subtle shifting shadows across its folded paper planes while golden bokeh orbs drift in parallax.
    - `12.4s – 14.3s`: Smooth camera ease-in to an intimate close-up of the young illustrator's upturned face watching the bird ascend toward the window light; a gentle morning breeze lifts a few chestnut hair strands and the sage scarf tail, while sparkling golden catchlights dance in their smiling eyes.
    - `14.3s – 15.0s`: Seamless warm golden-cream sunlit fade-out to a serene morning glow, concluding cleanly at `00:15.0`.

### 6. Synchronized Procedural Web Audio Soundtrack & Foley
Synthesize the entire 15-second audio experience purely with the **Web Audio API** (zero audio files), tightly locked to the exact timeline (`0.0s – 15.0s`):
- **Warm Acoustic Score:**
  - **Soft Rhodes / Kalimba Arpeggio:** Synthesize warm, bell-like plucked notes (layered fundamental sine + attenuated 2nd/3rd harmonics through a warm low-pass filter with soft attack and natural exponential decay) playing a gentle, nostalgic major-7th / pentatonic progression (e.g., Fmaj7 -> Dm9 -> Bbmaj7 -> C6add9) across the 15 seconds.
  - **Warm Analog Pad:** Layer a quiet, softly swelling warm pad (gently detuned low-passed triangle/sine voices) that breathes underneath the melody and resolves warmly at `14.5s–15.0s`.
- **Timeline-Locked Procedural Foley SFX:**
  - **Shot 1 (`~0.8s`):** A delicate, warm ceramic teacup clink (high-Q resonant bandpass sine partials with very short decay) plus an ultra-subtle warm morning room tone / soft steam hiss (heavily low-passed pink/white noise).
  - **Shot 2 (`~6.2s` & `~8.4s`):** A crisp, soft paper-fold rustle (short shaped bandpass noise burst) when the wing is creased, followed by a gentle breathy exhale and delicate paper wing-flutter (`8.4s–9.5s`) as the bird launches.
  - **Shot 3 (`~10.5s – 13.5s`):** A soft airy morning breeze swell and faint shimmering harmonic overtone as the bird glides past the window leaves.
- **Robust Audio Lifecycle & Sync:**
  - Automatically initialize/resume `AudioContext` on the user's first Play/Scrub interaction (compliant with browser autoplay policies).
  - Support instant **Mute/Unmute** via a master `GainNode` with short `0.02s` gain ramps to prevent clicks.
  - Support **Pause**, **Replay**, and **Scrub/Seek** accurately: when seeking to any timestamp `t`, cancel previously scheduled future notes cleanly and schedule only the remaining musical events and foley cues from `t` to `15.0s` with exact offset timing.

### 7. Final Output Requirements
- Deliver **ONLY** the complete, runnable, self-contained HTML file inside a single code block.
- Do not omit any drawing functions, easing helpers, UI bindings, zoom/pan math, or Web Audio synthesis routines.
- Ensure the page opens cleanly in any modern browser, immediately displays Frame `00:00.0` at crisp resolution (ready to inspect/zoom even before pressing Play), and runs smoothly at 60fps from `00:00.0` to `00:15.0`.
````

## 4. جزيرة ساحلية ثلاثية الأبعاد واقعية بستة بيوت وشاطئ وبحر

**شرح الاختبار:** يختبر قدرة النموذج على نحت التضاريس الطبيعية، وكتابة شيدر GLSL مخصص لمياه البحر والأمواج ورغوة الشاطئ، وبناء ستة بيوت مختلفة التفاصيل المعمارية دون طفو أو تداخل، مع شريط لتغيير وقت اليوم من الفجر حتى الليل وإضاءة النوافذ والفوانيس تلقائيًا.

````text
Build a photorealistic, interactive 3D coastal island diorama in a single, self-contained HTML file using Three.js (loaded via ES module CDN) with zero external textures, models, or audio files. Everything must be generated 100% procedurally in code (geometry, PBR canvas textures, normal/roughness maps, custom GLSL shaders, and subtle Web Audio ambient sound).

CORE SCENE & REALISM REQUIREMENTS:

1. Realistic Island Terrain & Golden Sandy Beach:
   - Sculpt a natural, asymmetric coastal island using multi-octave noise: a wide, gently sloping golden sandy beach curving around a calm bay, transitioning smoothly into elevated grassy hills, rocky coastal outcrops/cliffs on the back side, and a submerged sandy seabed visible beneath the shallow water.
   - Use smooth height- and slope-based material blending with procedural normal/roughness detail: dark wet sand right at the waterline, warm dry sand on the beach, coastal grass and wildflowers inland, and weathered limestone rock on steeper cliffs.
   - Add winding stone footpaths connecting all 6 houses down to the beach and a weathered wooden pier extending into the bay, with a small wooden boat gently bobbing in the shallow water next to the dock.

2. Realistic Sea & Shoreline (Custom GLSL Shader):
   - Create an expansive ocean surrounding the island with a custom GLSL water shader featuring multi-directional animated waves, realistic Fresnel sky reflections, shimmering sun specular highlights, depth-based color absorption (crystal-clear turquoise shallows showing the seabed underneath transitioning to deep navy-blue open sea), and animated white seafoam gently lapping along the beach shoreline and coastal rocks.

3. Exactly Six Distinct, Detailed Houses (No Simple Boxes):
   - Place 6 architecturally detailed Mediterranean/coastal-style houses naturally across the island (some near the beachfront, others stepped up the gentle hillside overlooking the sea).
   - Every house MUST sit firmly on a leveled stone foundation embedded into the terrain slope so zero corners float in mid-air and nothing overlaps.
   - Give each of the 6 houses unique variations in footprint, orientation, and proportions, built with rich architectural details: textured whitewashed/stone walls, pitched terracotta-tiled roofs with overhanging eaves, framed recessed windows with reflective glass (that emit warm interior light at dusk/night), wooden doors, balconies or stone porches, pergolas, chimneys, exterior staircases, and low stone courtyard walls.

4. Living Nature & Coastal Atmosphere:
   - Populate the island with natural foliage: gently swaying coastal palm trees, Mediterranean cypress/pine trees, low coastal shrubs, beach boulders, and warm outdoor pathway lanterns.
   - Add a physically inspired sky dome, drifting soft clouds, subtle horizon fog blending sea and sky, and flocks of distant animated seabirds gliding over the bay.
   - Render with ACES Filmic tone mapping, physically calibrated lighting, and real-time soft shadows (PCFSoftShadowMap).

5. Interactive Controls & Minimal Cinematic HUD:
   - Smooth OrbitControls with damping (preventing the camera from clipping underwater or below terrain).
   - A clean, collapsible glassmorphic control bar with:
     * 5 Camera Presets: "Aerial Island", "Beach & Sea", "Village Walk", "Wooden Pier", and "Free Orbit".
     * A smooth Time-of-Day slider (Morning, Bright Noon, Golden Sunset, Starry Night) that dynamically updates sun angle, sky colors, water reflections, shadow direction, and automatically turns on warm glowing windows and path lanterns at dusk/night.
     * An optional procedural Web Audio toggle for gentle rolling ocean waves and soft coastal wind.
     * A "Hide UI" button for a pure full-screen view.

TECHNICAL CONSTRAINTS:
- Output one complete, ready-to-run HTML file with clean, bug-free JavaScript and GLSL.
- Ensure high visual polish, natural realistic colors (no neon or plastic look), zero console errors, and smooth 60 FPS performance.
````
