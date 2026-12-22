# Prompt-writing cookbook for Higgsfield

How to write ready-to-paste prompts for Higgsfield models. Built only from the other files in this folder (`techniques.md`, `models.md`, `claude-mcp.md`, `workflows.md`), which summarize Higgsfield AI channel videos from December 2026. Models change fast; check the platform before relying on a limit.

How to read it:
- `[id]` after a point is the source note id, as in the other reference files. One id is given per point; the other files may list more.
- Inside code blocks, `[UPPERCASE SLOTS]` are fill-in slots, not citations.
- "Verbatim" examples are quoted exactly, including placeholders like `[X]` that the sources themselves use.
- Skeletons are generalizations; every line traces to a cited rule in the same section. Where the sources are silent, this file says so.
- Model picks follow `models.md`; its ratings come mostly from the channel's own hosts.

---

## 1. How to write any prompt

When: always. Every recipe below specializes this. Models: any.

Rules:
- Five things: who, where, what, camera, mood. A scene in order: elements → framing → camera → timing → light, sound, performance. [adam-realistic-ai-short-film-seedance-fights-acting-workflow]
- One idea, one action, one camera strategy per shot; one main action + 1–2 secondary ones (but one action won't fill 15 s). For images: one task per image. [hell-grind-28-tips-ultra-realistic-ai-video-seedance] [ai-realistic-creatures-clay-soul-seedream-seedance]
- Describe what should happen: not "he isn't crying" but "an anxious look". Short locks that do work: "no cuts, no zooms", "no 3D, no cartoon, no VFX", "no music". [adil-santiago-football-drama-short-film-seedance-4k-workflow]
- Not "cinematic, photorealistic, high quality": optics and a shot list, like briefing a cinematographer. [adil-five-mistakes-ai-video-fixes]
- Numbers instead of adverbs ("orbit radius 8→4 m, height 3→2 m"); frame coordinates ("20% on X and 30% on Y") are followed. [adil-hell-grind-fight-scene-rebuild]
- "Details anchor characters. Generic prompts drift." Describe the object in words first, then give the reference. [zephyr-kpop-action-series-seedance-workflow] [adil-personal-short-film-soul-id-own-voice-workflow]
- "Anything you don't write, the model decides for you"; the first ~20% of the prompt has the strongest influence. [animation-passport-rush-blender-previs-car-sequence]
- Where the model knows the genre, less is more: "The less they control, the better it performs." [zephyr-kpop-action-series-seedance-workflow]
- Style prefix in every prompt of a project, changed once for all; palette 60/30/10 (dominant / secondary / accent). [adil-hell-grind-feature-film-day4-scenes-workflow] [hell-grind-28-tips-ultra-realistic-ai-video-seedance]
- Refer to references by their Element name (@tag) and number their roles; reference order = order of mentions. [nano-banana-pro-20-use-cases] [adil-hell-grind-feature-film-day4-scenes-workflow]
- Write known failure modes into the prompt ("don't let the Polaroid drift"). Pick the format (16:9, 9:16, 21:9) before writing. [adil-hell-grind-feature-film-day4-scenes-workflow] [adil-ai-models-tier-list-platform-guide]

Shared skeleton:

```
[STYLE PREFIX: look, palette 60/30/10, lens / film stock, light rule]
[SUBJECT: who + 2–3 anchor details; @ELEMENT NAME]
[LOCATION: details → light → feeling]
[ACTION: one main action + 1–2 secondary, as what happens]
[CAMERA: lens, height, from where to where, where it stops]
[MOOD/LIGHT: practical sources, time of day, atmosphere]
[LOCKS: short affirmative constraints]
```

Verbatim (details → light → feeling): [adil-luxury-perfume-commercial-cinema-studio-workflow]

```
a Gatsby style mansion lobby, grand twin staircases, and glossy marble floor under warm golden lights. An elegant yet slightly ominous atmosphere of a secret late-night rendezvous.
```

Pitfalls:
- Overloaded prompt → "If this is too much for one prompt, split it in two". [adil-car-commercial-claude-seedance-workflow]
- Proofreading long prompts by hand → generate, then ask for targeted fixes; bloated → `scrap the whole prompt and start from scratch`. [hell-grind-28-tips-ultra-realistic-ai-video-seedance]

---

## 2. Start frame / keyframe image

When: before almost every video. "The start frame is 80% of the result"; text-to-video from scratch is a slot machine, image-to-video is more reliable; a strong frame with a simple prompt beats a perfect prompt with a weak image. Images are cheaper than video, so generate many. [adil-five-mistakes-ai-video-fixes] [adil-hell-grind-feature-film-day4-scenes-workflow]

Models:
- Soul Cinema: photorealism, people, start frames for Seedance; style in 1–2 phrases; keep the enhancer on. [adil-seedance-4k-cinema-animation-cgi-games-ads-review] [adil-ai-animated-short-film-8-styles-seedance-soul-cinema-workflow]
- Soul 2: simple prompt + enhancer + your Soul ID; give a direction (aesthetic, fashion terms, a cultural reference) and let it decide. [adil-five-mistakes-ai-video-fixes] [adil-soul-2-fashion-campaign-world-building]
- GPT Image 2: text, motion, storyboards. Nano Banana Pro: keyframe 4K, 21:9, 4 variants (Christmas case). [adil-seedance-4k-cinema-animation-cgi-games-ads-review] [christmas-ad-nano-banana-pro-kling-26-workflow]
- Cinema Studio V2 Image: pick camera body, lens, focal length, aperture from the list (more precise than words), mood via genre; a grid for the price of one generation. [adil-cinema-studio-2-multishot-3d-mode-workflow]

### 2a. Photoreal cinematic frame
- Prompt like a photographer: lens, aperture, grain, film stock, halation, bokeh, light; build optics (anamorphic flares) into the frame, Kling 3.0 carries them forward. [adil-kling-3-multishot-physics-camera-review]
- Light "from nowhere" = plastic → "practical light only"; against plastic: light haze, film grain, crushed blacks, cool tones. [hell-grind-28-tips-ultra-realistic-ai-video-seedance]

```
[SUBJECT + anchor details] in [LOCATION, 3/4 angle], [ONE ACTION OR POSE].
Shot on [LENS mm], [APERTURE], [FILM STOCK / grain], [halation / bokeh / anamorphic flares].
Practical light only: [SOURCES VISIBLE IN FRAME]. [Light haze], [crushed blacks], [TONE].
[MOOD in 1–2 phrases].
```

Verbatim LLM request: [adil-luxury-perfume-commercial-cinema-studio-workflow]

```
give me a detailed prompt to generate a keyframe. I want a [simple description of the frame]
```

### 2b. "Boring flash photo" realism
- On-camera flash, gray background, hard shadow, no epic light or fog; "the stranger the creature, the more boring the photo". [ai-realistic-creatures-clay-soul-seedream-seedance]

```
[SUBJECT], photographed like a [REAL PHOTO GENRE]. On-camera flash, plain gray background, one hard shadow.
```

Verbatim: [ai-realistic-creatures-clay-soul-seedream-seedance]

```
a real black bear, photographed like a wildlife shot. Use Soul 2.
```

### 2c. Capture-device look
The sources get realism from the "capture device": dashcam/body cam, shaky handheld at knee height. A phone-camera look is not covered separately; the documented approach is to name the device and its artifacts. [happywan-45-second-videos-review]

```
[INT/EXT] [PLACE] [TIME], [DEVICE] look, [EXPOSURE ARTIFACT], [CAMERA SHAKE] … [AMBIENT SOUND], [ENERGY].
```

Verbatim: [adil-personal-short-film-soul-id-own-voice-workflow]

```
Interior police cruiser daytime, slight DVR body cam / dash cam look, soft overexposed sunlight through the windshield, handheld vibration … Natural police radio ambience, slight engine vibration, casual patrol energy.
```

### 2d. 3/4 location framing
- Location and angle first, then the character; 3/4 or a high corner angle (CCTV), never head-on (Seedance loses depth). CCTV variant: the empty room from different angles first, then the hero. [hell-grind-28-tips-ultra-realistic-ai-video-seedance] [adil-luxury-perfume-commercial-cinema-studio-workflow]

Pitfalls:
- Overexposed forehead in the asset → plastic skin up close. [claude-toothpaste-commercial-3-prompts-workflow]
- Soul Cinema: no character-sheet input (swap the face later in Nano Banana Pro / Seedance 2.0); logos on items come out wrong. [adil-car-commercial-claude-seedance-workflow]
- Soul 2: reference and text not at the same time. Nano Banana Pro: "too perfect" faces, pastes a city reference into the frame. GPT Image 2.6: cheap look, "GPT texture". [ai-beginners-guide-first-ad]

---

## 3. Character sheet

When: mandatory for multiple shots; not needed for one simple shot; 20+ views cause contradictions and slop. [ai-beginners-guide-first-ad]

Models: new character Soul 2; supporting cast AI Cast; real person Soul ID (20+ photos); the sheet and textures Seedream 5.0 Pro / 5.5. Also used: GPT Image 2.0, Nano Banana Pro (sheet from a finished image), Soul Cinema 16:9 2K. Seedream holds fabric better, Nano Banana Pro holds faces better: compare. [claude-fashion-commercial-hills-72-hours] [adil-seedance-25-wedding-love-story-workflow] [ai-realistic-creatures-clay-soul-seedream-seedance]

### 3a. Standard 3-panel sheet
- Gray background, 3 panels (face close-up, full body front, back), soft flat light, no hard shadows or highlights. [adil-three-step-ultra-realistic-ai-ads-claude-skill-seedance-workflow]
- ONE face per sheet, otherwise by scene 5 the hero is a stranger; erase the face from the full-body panel. [adil-viral-short-film-seedance-4k-claude-workflow]
- The emotion on the sheet carries into the performance (fight sheet: "exhausted, in severe pain"). [adil-hell-grind-fight-scene-rebuild]
- Clothing is a separate asset, the full outfit; thin stripes → slop. [claude-toothpaste-commercial-3-prompts-workflow]

```
Character sheet of [NAME] from image 1: [AGE, BUILD, 2–3 ANCHOR DETAILS], wearing [FULL OUTFIT].
Three panels on a plain gray background: face close-up; full body from the front; full body from the back.
Soft flat light, no hard shadows or highlights. Expression: [EMOTION FOR THE PERFORMANCE].
One face only, in the close-up panel.
```

Verbatim:
- Soul Cinema from your own photos (16:9, 2K, enhancer ON): [adil-top-up-soda-football-robots-commercial-claude-seedance-workflow]

```
give me a character sheet, two panels, left full body and right close up of the face
```

- Soul 2.0 cast request: [clothing-brand-with-ai-happywan]

```
…with Soul 2.0, a woman around 25. For each one I need a close-up, a full body from the front and a full body from the back, on a grey background.
```

- Double-face fix: [hell-grind-28-tips-ultra-realistic-ai-video-seedance]

```
erase the face from the full body shot on the right panel
```

### 3b. Real face / multi-source sheet
- A whole real photo yields a "lookalike actor": body from a Seedream sheet, real photo for the head (erase the head, insert the photo); the real face goes into the portrait panel. [adil-seedance-25-wedding-love-story-workflow]
- Face + look merged in Nano Banana Pro → master reference. [zephyr-kpop-action-series-seedance-workflow]
- Texture finishing: sheet + hair/skin/fabric references, state what to take and what not to change. [adam-realistic-ai-short-film-seedance-fights-acting-workflow]

```
Use the body, outfit and pose from image 1 (sheet) and the face from image 2 (real photo) on every panel.
From image [3] take only the [hair / skin / fabric] texture. Keep everything else in image 1 the same.
```

### 3c. "After" state sheet
- Sweat, injuries: a separate "after" sheet; organize assets on the canvas by state (fixes "wrong skin"). [chatgpt-60m-view-ai-drama-workflow]

```
Same sheet as image 1, same face, panels and gray background. Change only: [STATE CHANGE]. Keep everything else the same.
```

### 3d. Video sheet (180° / 360°)
- Video elements mean fewer warped faces; a video sheet of yourself: 180° or 360° turn, face uncovered, even light; a video element also carries expression and voice. [adam-realistic-ai-short-film-seedance-fights-acting-workflow]
- No verbatim prompt for a generated video sheet in the sources; from the rules:

```
@[CHARACTER] stands still on a plain gray background, face uncovered, even soft light.
The camera orbits [180° / 360°] around them at chest height. One continuous shot, no cuts, no zooms.
```

### 3e. Extras
- 10 different faces on gray → one "crew" Element; Nano Banana Pro makes 12 faces in one prompt ugly. [adil-seedance-25-wedding-love-story-workflow] [ai-beginners-guide-first-ad]

Pitfalls:
- Every edit lowers quality: mask back skin and face from the original. [adil-three-step-ultra-realistic-ai-ads-claude-skill-seedance-workflow]
- GPT Image 2.6 after a face swap: head slightly too big; GPT Image softens skin. [claude-toothpaste-commercial-3-prompts-workflow]

---

## 4. Product sheet and props

When: any product ad, any recurring prop; one-off items in words. [adil-santiago-football-drama-short-film-seedance-4k-workflow]

Models: GPT Image 2.0 (product sheets and edits); Seedream 5.5 (objects, prop sheets, keeping a logo on clothing); text/logo: Nano Banana Pro or GPT Image 2.6; vector: Recraft; Midjourney 3.0 also named for prop sheets. [adil-three-step-ultra-realistic-ai-ads-claude-skill-seedance-workflow] [nano-banana-pro-brand-kit-from-scratch]

Rules:
- Always the product as a reference, with "Do not redesign them". [adil-marketing-studio-beauty-brand-10-ads-1-hour-workflow]
- A prop won't appear from text alone; paste it into the reference image. [adil-hell-grind-feature-film-day4-scenes-workflow]
- Props drift → separate assets + a lock line. Name assets with real size: "Ball prop (regular football, 22 cm)". [adil-santiago-football-drama-short-film-seedance-4k-workflow]
- Logos and text: edit the SVG/code, don't regenerate; scribbles → text as a separate asset or edit in Seedream. [clothing-brand-with-ai-happywan]
- Variants by edit: change X, keep Y (flavors: only the liquid changes). [nano-banana-pro-brand-kit-from-scratch]

```
Make a product sheet with [VIEWS] views of the [PRODUCT] from image one, plain gray background, soft flat light.
Preserve their shape, design, and proportions. Do not redesign them.
```

```
Place the logo from image 1 on the [SURFACE] of the [OBJECT] in image 2, [SIZE / POSITION]. Change nothing else.
```

```
Change only [X]. Keep [bottle, label, logo, light, background] exactly the same.
```

Verbatim: [adil-three-step-ultra-realistic-ai-ads-claude-skill-seedance-workflow] [adil-marketing-studio-beauty-brand-10-ads-1-hour-workflow]

```
Make a product sheet with front and 3/4 perspective views of the headphones from image one
```

```
Preserve their shape, design, and proportions. Do not redesign them.
```

```
lock moka cream and mug cream as exact references
```

Pitfalls:
- Seedance 2.5 without references: products drift, text on clothing distorts. [ai-beginners-guide-first-ad]
- Dense texture on a moving prop = "a PNG on geometry"; move texture into the environment. [animation-passport-rush-blender-previs-car-sequence]
- A detail breaks in video: check the reference first (steering wheel on the right → driver exits on the passenger side). [claude-toothpaste-commercial-3-prompts-workflow]

---

## 5. Location plate

When: every multi-shot project; the location "carries the film" (~70% of quality) and a plastic one can't be rescued by the prompt. [adil-seedance-25-wedding-love-story-workflow]

Models: Soul Cinema ("the best model for locations right now"; no look in mind → short request, big batch); Nano Banana 3 (one 8K generation → 1080p crops; 4 new angles from one frame); Seedream 5.5 (adding things into a location); Seedance 2.5 orbit around a location image for new views; Cinema Studio 3D mode to "photograph" an angle. [adil-hell-grind-feature-film-day4-scenes-workflow] [nano-banana-3-use-cases-review] [adil-gpt-astra-6-blender-5-cinematic-scenes-workflow]

Rules:
- Empty: no people, no cars, no product; 3/4 or high corner, never head-on. [hell-grind-28-tips-ultra-realistic-ai-video-seedance]
- Order: details → light → feeling. [adil-luxury-perfume-commercial-cinema-studio-workflow]
- Pick from a batch: room for the action, a clean center, no color cast (yellow "leaks" into every scene). [adil-seedance-25-wedding-love-story-workflow]
- Clean the plate (text, clutter, distant cars → clones); large shapes over small noisy details; a big location drifts → make it circular. [below-the-surface-ai-animation-scene-breakdown]
- Light in the prompt, not baked into the asset. [animation-passport-rush-blender-previs-car-sequence]
- A second angle is mandatory; in dialogue, both sides of the room. [adil-viral-short-film-seedance-4k-claude-workflow]
- New locations: the previous one as a reference. Name assets descriptively: "City location (deserted NYC Avenue, midday sun)". [claude-toothpaste-commercial-3-prompts-workflow] [adil-santiago-football-drama-short-film-seedance-4k-workflow]

```
[PLACE] from a 3/4 angle [or high corner, like CCTV], empty, no people, no cars.
[2–4 LARGE SHAPES, MATERIALS], open space in the center for [ACTION].
[LIGHT: practical sources, time of day, no color cast]. [FEELING in one sentence].
```

```
The same [PLACE] as image 1, seen from the opposite side of the room, 3/4 angle, same light and materials. Empty.
```

Shooting style without content (Muse Video 2 prefix), verbatim: [meta-muse-video-2-review]

```
take from the reference images only the way they're photographed and graded. The place and everything in it are new and come from this text.
```

Verbatim lazy start that worked (then Color Transfer and detailing with Claude): "car commercial look interior of a car dealership". [adil-car-commercial-claude-seedance-workflow]

### Schematic / map
- "A map beats a paragraph": a top-down map from Claude → a positioning prefix. The blocking skill writes a staging-map prompt; hand-drawn sketches work as Elements (geometry from the drawing, story from the text). [hell-grind-28-tips-ultra-realistic-ai-video-seedance] [adil-seedance-25-wedding-love-story-workflow]
- No verbatim map prompt in the sources; a request built from these rules:

```
Draw a simple top-down map of [LOCATION]: [CHARACTERS] and [PROPS] with positions and distances in meters, camera position(s), movement paths as arrows.
Then write a positioning prefix for every video prompt of this scene.
```

Pitfalls:
- Editing in circles: edit the previous version; if the model loses the space, write a full prompt without a reference. [adil-hell-grind-feature-film-day4-scenes-workflow]
- Seedream scenes from scratch are "too smooth". [adil-car-commercial-claude-seedance-workflow]
- Test character + location in motion (5 s, 1 generation) before the scenes. [adil-top-up-soda-football-robots-commercial-claude-seedance-workflow]

---

## 6. Image edits

When: change one thing instead of regenerating. "Fix by editing, not regenerating." [adil-animals-short-film-credit-saving-workflow]

Models: Nano Banana 3 for spot edits (<0.1% stray pixels vs 20.8% GPT Image 2.6, 25.8% NB Pro); Seedream 5.5 for face/clothing from references, "face from 1 + body from 2", "shape marker"; GPT Image 2 for product/location; Nano Banana Pro "changes only what you specify". [nano-banana-3-use-cases-review] [ai-beginners-guide-first-ad] [nano-banana-pro-20-use-cases]

Edit formula: what to change + what to keep; number the reference roles. [ai-beginners-guide-first-ad]

```
[Replace / Add / Remove / Recolor] [WHAT] in image [N] [with WHAT from image M]. Keep everything else the same.
```

### 6a. Face replace
Verbatim: [ai-beginners-guide-first-ad]

```
Replace the man's face in image one with my face from image two. Keep everything else the same.
```

### 6b. Shape-marker trick
- `models.md` lists "layout and 'shape marker'" among Seedream 5.5 uses without mechanics or a verbatim prompt; VFX fixes also use "drawings/layout". A skeleton from the edit formula: [below-the-surface-ai-animation-scene-breakdown] [erikdoesvfx-ai-vs-traditional-vfx]

```
In image 1, replace the area marked with the [COLOR] [SHAPE] with [WHAT]. Remove the marker. Keep everything else the same.
```

### 6c. Outfit variations
- Clothing as its own asset; Seedream 5.5 for outfit changes; a second outfit from the existing sheet. [ai-beginners-guide-first-ad]

```
Dress the character from image 1 in the full outfit from image 2. Keep face, hair, body, pose, background and light from image 1.
```

### 6d. Finishing
- Frame from the video → fix the detail in Seedream → back as a reference. [claude-toothpaste-commercial-3-prompts-workflow]
- "Very white teeth" → glowing teeth; fix: "whiter without glow". [claude-toothpaste-commercial-3-prompts-workflow]
- Verbatim: "Make these photos look professionally shot. Change nothing. Use Seedream for regeneration. Then make a 3D tour with Seedance 3.5." (Seedance 3.5 appears only here, version as spoken.) [iman-gadzhi-5-ai-side-hustles-2026-higgsfield-claude]

Pitfalls:
- Every edit lowers quality; don't edit in circles. [adil-hell-grind-feature-film-day4-scenes-workflow]
- Regenerating a logo instead of editing the SVG. [clothing-brand-with-ai-happywan]

---

## 7. Video prompt: structure and model notes

Rules:
- Single shot: by the second. Multi-shot: a continuous story for action and dialogue. [hell-grind-28-tips-ultra-realistic-ai-video-seedance]
- State hard limits: `exactly five shots and four cuts, no extra inserts`. [adil-car-commercial-claude-seedance-workflow]
- Spell out the starting state and every action; a disappearing object is written as a landing. [adil-top-up-soda-football-robots-commercial-claude-seedance-workflow]
- Camera: "what the camera sees", from where, to where, where it stops; numbers. Multi-shot lenses used: 50 mm orbit, 24 mm low, 85 mm close-up, 35 mm wide. [adil-three-heroes-commercial-72-hours-workflow] [adil-hell-grind-fight-scene-rebuild]
- Emotional moment: a single push. Flat camera → change height; too smooth → subtle handheld. [adil-hell-grind-fight-scene-rebuild]
- Acting: emotion + cause + micro-detail (`Roco is very upset, his lower lip trembles`). [adil-hell-grind-feature-film-day4-scenes-workflow]
- Sound: `no music, environmental sound effects only`; music in the edit. [adil-top-up-soda-football-robots-commercial-claude-seedance-workflow]
- VFX on footage: the moment of change, a long keep-list, effect color and sizes in meters. [adil-seedance-4k-ai-vfx-real-footage-workflow]

5-block template (team system prompt): 1) scene context and style; 2) active references as a call sheet + "characters, environments and props 100% match the reference"; 3) hard cuts, timed beats; 4) locks: "no music, SFX only"; 5) the 12 principles of animation. [animation-passport-rush-blender-previs-car-sequence]

Second-by-second skeleton:

```
[STYLE PREFIX]
References: @[CHARACTER], @[LOCATION], @[PROP]. Characters, environments and props 100% match the reference.
[POSITIONING PREFIX: who stands where, distances in m]
Start state: [EVERYTHING VISIBLE AT 0 s].
0–[X] s: [SHOT SIZE, LENS]. [ACTION]. Camera [MOVE A → B, numbers], stops at [FRAMING].
[X]–[Y] s: Hard cut to [...]. [ACTION + weight, recoil, result]. [EMOTION + cause + micro-detail].
Exactly [N] shots and [N-1] cuts, no extra inserts.
Sound: "[LINE]" in a [TONE] tone; [AMBIENT SFX]. No music, environmental sound effects only.
```

One continuous shot (per-second timings provoke cuts), verbatim lock: [adil-hell-grind-feature-film-day4-scenes-workflow]

```
[ONE FLOWING DESCRIPTION, ONE CAMERA PATH]
It needs to be one continuous shot. Don't split it or define different beats
```

Verbatim camera examples: [claude-fashion-commercial-hills-72-hours] [adil-three-step-ultra-realistic-ai-ads-claude-skill-seedance-workflow]

```
Start right on [X]'s lens and pull back straight away. Move around [action] to the right, then go lower and look up towards the chandelier. One smooth shot with a wide lens, no cuts or zooms… Slow motion, warm light, nobody looking at us.
```

```
single body rig Snorricam locked on the right ear cup. Camera bolted to his body. The headphones lock solidly dead center. Everything behind him ripping past in motion blur
```

### Model notes
- **Seedance 2.5:** up to 30 s, 1080p, 16:9/21:9, up to 6 references, Elements by name; music, vocals and lines in one request; with an audio reference it hits the notes. Camera as a chain with "→". Split 30 s into three 15 s prompts. Length = blocking length. Weak: drift without references, changes words when overloaded, "plastic" monsters. [adil-seedance-25-wedding-love-story-workflow] [adil-seedance-15-vs-kling-26-veo-31-audio-visual-test] [happywan-45-second-videos-review]
- **Seedance 2.0 / 4K:** 15 s, several angles, a 6-shot fight in one generation, holds POV ("no cuts, no zooms" + natural head movement). Cuts between angles by default, likes to add music, negative prompts don't work, objects "teleport" without anchors; ~3000 characters at launch. 4K: VFX on real footage, 21:9 for wides. Hell Grind wrote its prompts in Chinese (one production's choice). [seedance-20-five-viral-formats-breakdown] [adil-hell-grind-fight-scene-rebuild] [adil-hell-grind-feature-film-day4-scenes-workflow]
- **Seedance 1.5:** stronger at emotion, acting, lip sync than Kling 2.6 / Veo 3.1; 720p; weak with aggressive camera moves. [adil-seedance-15-vs-kling-26-veo-31-audio-visual-test]
- **Kling 3.0:** up to 15 s, better ≤12, don't overload; multi-shot up to 6 cuts, face reference, start/end frame. Camera: moves in order + acceleration + the moment it stops. Weak: weather disappears, morphing in crashes. [adil-kling-3-realism-camera-emotion-tests] [adil-kling-3-multishot-physics-camera-review]

```
[START FRAME]. [ONE MAIN EVENT]. Camera first [MOVE 1], accelerating into [MOVE 2], stops on [FRAMING] at about [N] s. [EMOTION + micro-detail].
```

- **Kling 2.6:** I2V only, good price/quality with sound; no end frame; unwanted speech → write that nobody speaks; Christmas case ran i2v without sound + enhancer. [adil-kling-26-vs-veo-31-wan-sora-comparison] [christmas-ad-nano-banana-pro-kling-26-workflow]
- **HappyWan / Prime:** up to 45 s with sound and lip sync; directs 17–24 cuts on its own; strong at fights, creatures, dance, anime; 360° product turns; copies stiff movement from blocking, crowds loop. Since it cuts by itself, give it story beats, not a shot grid. [happywan-45-second-videos-review] [astra-blender-blocking-workflow]
- **Cinema Studio:** multishot up to 6 scenes / 12 s with camera, emotion, genre per scene, speed ramp; manual split (5+7=12 s); start+end transition. Loop: grid → keyframe → multishot → last frame → single shot + new reference. Start/end twist: start frame reaching for the bottle, end frame a hand with a gun. [adil-cinema-studio-2-multishot-3d-mode-workflow] [adil-luxury-perfume-commercial-cinema-studio-workflow]

```
Start frame: [A]. End frame: [B]. [ONE ACTION BETWEEN], camera from A's framing to B's.
```

- **Veo 3.1:** best at speech and whisper, up to 8 s. **Muse Video 2:** up to 30 s, 720p, shots and music from one phrase. [adil-kling-26-vs-veo-31-wan-sora-comparison] [meta-muse-video-2-review]
- MAGI and other models: not covered in these sources.

Pitfalls:
- Overstuffed 15 s shot → split. [adil-santiago-football-drama-short-film-seedance-4k-workflow]
- Fast motion morphs → slow-mo, speed up in the edit; can't get it in words → Motion Control or your own clip. [adil-five-mistakes-ai-video-fixes]

---

## 8. Specialized recipes

### 8a. Fights and action
Models: Seedance 2.5 (fights take half the generations of 2.0), Seedance 2.0, HappyWan. [adil-animals-short-film-credit-saving-workflow]

- A punch is body weight, recoil (hair flung back, arms tense) and a visible result; a heavy mech doesn't jump, the ground sinks under its step. [zephyr-kpop-action-series-seedance-workflow]
- Who stands where, where each foot goes, how each falls; medium shots for movement, close-ups for contact; area ~2 m; a complex fight gets a set number of shots (6). [adam-realistic-ai-short-film-seedance-fights-acting-workflow]
- Fog (visibility in m), camera in numbers, half-second steps (0.5 s hand, 1.5 s helmet, 3 s full body), distances in m/cm, match cut lock, affirmative phrasing; transformation 0.4 s + "a weapon deploying, not a magical sequence". [adil-hell-grind-fight-scene-rebuild]
- Action and acting in separate prompts; contact hits break most often. [adil-seedance-25-wedding-love-story-workflow]
- Extras "mid-action"; "fog is the cheapest cleanup". Known genre: "Just a dynamic fight." [adil-hell-grind-fight-scene-rebuild] [adil-kling-3-realism-camera-emotion-tests]

Fight skill 4-part structure (anchors / space / movement / hard rules): [adil-hell-grind-fight-scene-rebuild]

```
1) Anchors: @[A], @[B], @[LOCATION]. Fog, visibility [N] m.
2) Space: A at [X%, Y%], B at [X%, Y%], [N] m apart, area about 2 m. Camera [LENS], [HEIGHT m], [DISTANCE m].
3) Movement: 0.0–0.5 s [hand ...]; 0.5–1.5 s [...]; 1.5–3.0 s [weight shifts, hit lands on WHERE, B's head snaps back, hair flung back, B falls HOW].
   Exactly [6] shots: medium for movement, close-ups for contact.
4) Rules: every hit has weight and a visible result. [Match cut: end pose = next start.] No music, environmental sound effects only.
```

Verbatim: [adil-top-up-soda-football-robots-commercial-claude-seedance-workflow]

```
the robot should fall with real weight and a hard impact… armor should break into heavy metal pieces. No smooth breaks… real metal snapping under pressure
```

Pitfalls: "video game cutscene" look → light and textures + 4 hard cuts; coverage → "repeat the same choreography from other camera positions". [adil-hell-grind-fight-scene-rebuild] [adam-realistic-ai-short-film-seedance-fights-acting-workflow]

### 8b. Dance and music sync
Models: Seedance 2.0 (choreography to a track element), 2.5 (hits the notes with an audio reference), HappyWan (30 s dance in one generation). [zephyr-kpop-action-series-seedance-workflow] [clothing-brand-with-ai-happywan]

- Track first; track + lyrics as an element. Without an audio reference the model invents a new melody each take. [adil-seedance-25-wedding-love-story-workflow]
- Specific moves instead of "make her dance", or just the genre ("K-pop"). [adil-three-heroes-commercial-72-hours-workflow]
- Lip sync: the song unchanged, a specific track. Big formations via blocking (1 singer + 66 dancers in rings of 10/20/36). [astra-blender-blocking-workflow] [adil-gpt-astra-6-blender-5-cinematic-scenes-workflow]

```
@[DANCER] in @[LOCATION], dancing to @[TRACK with lyrics]. [GENRE] choreography: [MOVE 1] on [beat], [MOVE 2], [MOVE 3]. [CAMERA path]. [Lip sync if singing.]
```

### 8c. Dialogue and lip sync
Models: Veo 3.1 (speech, whisper), Seedance 1.5 (emotion), Kling 3.0 (acting, multi-shot), HappyWan (continuous speech across cuts). [adil-kling-26-vs-veo-31-wan-sora-comparison]

- Lines word for word with tone and room for pauses; difficult words phonetically. [hell-grind-28-tips-ultra-realistic-ai-video-seedance]
- Static camera, 180° rule; open with an establishing shot of everyone. Kling 3.0: medium on the speaker → reverse OTS → OTS. [adil-viral-short-film-seedance-4k-claude-workflow] [adil-kling-3-multishot-physics-camera-review]
- Describe the listener (blinks, head movement), or they freeze. Accent by sound ("soft uvular R"); a voice description per character in every scene. [below-the-surface-ai-animation-scene-breakdown] [chatgpt-60m-view-ai-drama-workflow]
- 30 s continuation: repeat the previous last line as overlap; speaking before the camera turns makes the line repeat. Complex intonation → a separate voice-only shot. [adam-realistic-ai-short-film-seedance-fights-acting-workflow] [adil-santiago-football-drama-short-film-seedance-4k-workflow]
- AI presenter: (1) look and sound, (2) only the spoken words; "start immediately, finish the line, clean pause at the end". [adil-gpt6-astra-ai-presenter-tutorial-video-workflow]

```
Establishing: @[A] and @[B] at [POSITIONS] in @[LOCATION]. Static camera, 180° rule.
Shot 1, medium on @[A]: @[A] ([VOICE]) says in a [TONE] tone: "[LINE]". @[B] listens, blinks, tilts head.
Shot 2, reverse over-the-shoulder: @[B] answers [TONE]: "[LINE]" … "[LINE]".
Shot 3, over-the-shoulder: [REACTION micro-detail]. No music, environmental sound effects only.
```

Verbatim: `says in a deep sarcastic tone` / `answers very dryly` [adam-realistic-ai-short-film-seedance-fights-acting-workflow]; UGC: [adil-marketing-studio-beauty-brand-10-ads-1-hour-workflow]

```
Just a cozy home setting. As the woman removes the cap, she says, "Okay, I finally got it."
```

### 8d. Creatures
Models: gray clay bust (Seedream 5.5 / Recraft 4.1 / Soul 2) → materials assembled in Seedream → Seedance 2.5 480p drafts → "Finalize in 4K"; HappyWan strong at creatures. Soul 2 creatures look like toys; Seedream from scratch is "mush". [ai-realistic-creatures-clay-soul-seedream-seedance]

- One task per image; a material → body-part map from real materials; assemble as a "makeup test on a film set". [ai-realistic-creatures-clay-soul-seedream-seedance]
- Motion by living analogy: "runs like an ostrich": the leg takes the weight, the body settles, head and tail lag. Distant = small and slightly blurred. Plastic → "no 3D, no cartoon, no VFX". [ai-vs-vfx-dinosaur-chase-claude-seedance-workflow]

```
Image: Apply to the gray clay bust in image 1: [PART] – [MATERIAL] from image 2, [PART] – [MATERIAL] from image 3. Keep the shape. Photographed as a makeup test on a film set: on-camera flash, gray background, hard shadow.
Video: @[CREATURE] [MOVES] like a [REAL ANIMAL]: [weight on the leg, body settles, head and tail lag]. [CAMERA]. No 3D, no cartoon, no VFX.
```

### 8e. Motion reference / Blender blocking → prompt
Models: Blender plugin + Astra/Claude → Seedance 2.5 or HappyWan; 3D Jutsu; Kling Motion Control. [astra-blender-blocking-workflow]

- Previs only for complex shots; choreography stays in text; simple shapes, no limbs (else wooden motion). [animation-passport-rush-blender-previs-car-sequence]
- Play Blast 1920×1080, 24 fps, MPEG-4, ~15 s → video reference → per-second prompt → check against previs. [blender-plugin-claude-seedance-credit-saving-blocking-workflow]

Verbatim: [astra-blender-blocking-workflow]

```
Write a 30-second Seedance prompt based on this video blocking. Read the input video and write out the prompt second by second to match the camera moves in the clip.
```

### 8f. Fast-cut montage
- List angles and tight details in order, end with "Cut fast"; add an exact shot/cut count if needed. [adil-three-step-ultra-realistic-ai-ads-claude-skill-seedance-workflow]

```
Turn the [SUBJECT] into a fast cut montage. [ANGLE 1]. [ANGLE 2]. [UNUSUAL ANGLE]. Tight on [DETAIL 1], [DETAIL 2]. Cut fast.
```

Verbatim: [adil-three-step-ultra-realistic-ai-ads-claude-skill-seedance-workflow]

```
Turn the coffee into a fast cut montage. High angle close-up. Straight down on the moka. A worm's eye from the burner looking up as the flame catches. Tight on the pour, the sip. Cut fast.
```

### 8g. Product hero shots
Models: Marketing Studio Hyper Motion (product + Soul Cinema location), Seedance 2.5, HappyWan (360° turns). [adil-marketing-studio-beauty-brand-10-ads-1-hour-workflow]

- Pack shot: one 4 s move, then a hold so the label reads; establishing at the start, pack shot at the end. Bring the product back (empty can, macro of a bite). [ai-delivery-commercial-30s-seedance-workflow] [christmas-ad-nano-banana-pro-kling-26-workflow]

```
[REVEAL EVENT] reveals [PRODUCT from image 1]. Camera [ONE MOVE], slow-mo hero shot, then holds on the label. No cuts, one continuous motion. Do not redesign it.
```

Verbatim: [adil-marketing-studio-beauty-brand-10-ads-1-hour-workflow]

```
Flowers bloom and reveal a floating face cream jar. Camera orbits, slow-mo hero shot. No cuts, one continuous motion.
```

---

## 9. Fixing a failed take

First: the same errors, or the whole batch failed → fix the prompt; some near-misses → more volume (3–4 batches); judge a batch of 4, not one take. Name the error, have Claude fix only that, rerun. [adil-hell-grind-fight-scene-rebuild]

- Face drifts → one face per sheet, gray background, video sheet. [erikdoesvfx-ai-vs-traditional-vfx]
- "Lookalike actor" → Seedream sheet body + real photo head. [adil-seedance-25-wedding-love-story-workflow]
- Face breaks → "Natural smile. Alive eyes. No color change." [adil-top-up-soda-football-robots-commercial-claude-seedance-workflow]
- "Wrong skin" → an "after" sheet, assets by state. [hell-grind-28-tips-ultra-realistic-ai-video-seedance]
- Teleporting characters → scene map, anchors, establishing shot first. [adil-santiago-football-drama-short-film-seedance-4k-workflow]
- Props drift → separate asset + "lock … as exact references". [adil-three-step-ultra-realistic-ai-ads-claude-skill-seedance-workflow]
- Scribbled text → text as a separate asset, or edit in Seedream. [adil-three-heroes-commercial-72-hours-workflow]
- Plastic skin → haze, grain, practical light, "boring photo"; plastic monster → "no 3D, no cartoon, no VFX". [hell-grind-28-tips-ultra-realistic-ai-video-seedance]
- Cloned cars, "mush" at the edges → clean plate. [adil-car-commercial-claude-seedance-workflow]
- Unwanted cuts → "one continuous shot" without per-second beats; extra inserts → exact shot/cut count. [adil-hell-grind-feature-film-day4-scenes-workflow]
- Morphing on fast motion → slow-mo + speed-up in the edit. [adil-five-mistakes-ai-video-fixes]
- Wooden motion from blocking → remove limbs, choreography in text. [astra-blender-blocking-workflow]
- "Video game cutscene" → light and textures instead of prohibitions + 4 hard cuts. [adil-hell-grind-fight-scene-rebuild]
- NPC crowd → each extra "mid-action". Frozen listener → blinks, head movement. [adil-seedance-25-wedding-love-story-workflow] [below-the-surface-ai-animation-scene-breakdown]
- Flat emotion → emotion + cause + micro-detail; precise notes ("reduce the smirk", "mild shock, pressed into the seat"); a second of hesitation. [adil-car-commercial-claude-seedance-workflow]
- Unwanted speech (Kling 2.6) → write that nobody speaks; added music → `no music, environmental sound effects only`; new melody each take → audio reference. [adil-kling-26-vs-veo-31-wan-sora-comparison] [adil-seedance-25-wedding-love-story-workflow]
- Flat camera → change height; too smooth → subtle handheld. [adil-hell-grind-fight-scene-rebuild]
- Low FPS → `the video must be 24 fps` + remove duplicate frames. [adil-hell-grind-feature-film-day4-scenes-workflow]
- Glowing teeth → "whiter without glow". [claude-toothpaste-commercial-3-prompts-workflow]
- First 5 s of 15 good → change only the last 10 s; take cut off → Extend. [hell-grind-28-tips-ultra-realistic-ai-video-seedance] [adam-realistic-ai-short-film-seedance-fights-acting-workflow]
- One wrong detail → edit (Inpaint, Kling O1 Edit, "don't change anything else"), not regenerate. [adil-animals-short-film-credit-saving-workflow]
- NSFW refusal → "the prompt threw an NSFW error, fix the prompt"; a refusal after a passed IP check means the prompt is to blame. [adil-hell-grind-feature-film-day4-scenes-workflow]

---

## 10. LLM meta-prompts

Verbatim prompts to give Claude / ChatGPT / Gemini, from `claude-mcp.md` (`…` marks cuts already in the source).

Before using them: call the skill once at the start of the chat; assets first, then prompts; the same asset names in Elements and in the chat; fix by targeted notes ("for prompt 21A …", "Edit prompt 1A, do this") and update the shot list as a delta. [adil-hell-grind-feature-film-day4-scenes-workflow] [adil-three-heroes-commercial-72-hours-workflow] [hell-grind-28-tips-ultra-realistic-ai-video-seedance]

Images and assets:
- "Give me a prompt to replace the face in the first image with the face from the second image" [adil-car-commercial-claude-seedance-workflow]
- "Write a Seedream 5.5 prompt to make a character sheet from this portrait…"; "Write a Soul Cinema prompt for…" [ai-beginners-guide-first-ad]
- "I just need a one view image". After an error: "the prompt threw an NSFW error, fix the prompt" [adil-hell-grind-feature-film-day4-scenes-workflow]
- "Give me a prompt for a logo for a fashion brand called Higgs. Accent color, flat vector, and minimal. Make sure to keep your logo memorable, not clever or complicated." [adil-marketing-studio-clothing-brand-higgs-from-scratch-workflow]
- "HF brand book: assemble a brand book based on the logo and the icon. Black on grey, cold, pale tones, plain grotesque headlines." [clothing-brand-with-ai-happywan]
- "Now make the whole line: 100 images in total, one piece per image. Cover everything from socks all the way to jackets. Play with the colors, but keep them in the same tone…" [clothing-brand-with-ai-happywan]
- Prefix for 10 location prompts (Muse Video 2): "take from the reference images only the way they're photographed and graded…" [meta-muse-video-2-review]

Improving a rough prompt:
- "Improve this prompt. Interior of a police car dashboard camera angle looks like cheap surveillance footage bright sunlight suburban neighborhood outside." [adil-personal-short-film-soul-id-own-voice-workflow]
- "Enhance this prompt. The pink-haired girl turns into a monster, eats the girl running by, and turns back into herself, and continues eating the burger." [seedance-20-five-viral-formats-breakdown]

Shot lists and beats:
- "change the style prefix for the whole shot list… Apply to every prompt" [adil-three-step-ultra-realistic-ai-ads-claude-skill-seedance-workflow]
- "The match is won. I want to add a funny little beat… Give me some options." → "Write me a prompt for it." [adil-top-up-soda-football-robots-commercial-claude-seedance-workflow]
- "If this is too much for one prompt, split it in two" [adil-car-commercial-claude-seedance-workflow]
- Locking variants: "keep option three as horse", "<what>-final", "save the update as HILLS final" [claude-fashion-commercial-hills-72-hours]
- "Keep the transition and save the code and fixes as our lens transition VFX skill" [claude-fashion-commercial-hills-72-hours]

Whole pieces in one request:
- "Make a 45-second vertical short drama. [location]. Everyone's an adult. [plot with lines]. Uses a carton from this picture. All lines in Korean, no music." [short-drama-studio-monetization]
- "viral UGC video with my avatar and this product" [adil-marketing-studio-clothing-brand-higgs-from-scratch-workflow]
- "…with Soul 2.0, a woman around 25. For each one I need a close-up, a full body from the front and a full body from the back, on a grey background." [clothing-brand-with-ai-happywan]
- "…Use 30 product sheets from our collection as inputs. Two models… An empty grey-green backdrop, soft light, one piece per shot, and only the framing changes. Wide, medium, close-up, macro, slow motion, cuts on the beat, and the HIGZ logo at the end." [clothing-brand-with-ai-happywan]
- "Build an online store… pick 7 pieces, make a turning video of each one… with HappyWan, and cut it into frames, so the piece turns when I drag it… It's a demo store, so nothing is charged…" [clothing-brand-with-ai-happywan]
- "Make me video ads for roofing business, each in a completely different style. Cinematic before and after, funny, customer testimonials, problem-focused, and premium brand vibe. … Every ad needs a strong hook in the first 3 seconds and clear call to action at the end." [adil-claude-ai-ad-agency-24-hours-workflow]
- "make two more five-minute videos on the other two topics from your research" [faceless-youtube-channel-claude-fable-content-factory]
- "It's Monday. Go through every client profile and generate three fresh ad variations for each. Prepare a delivery email for every client." [adil-claude-ai-ad-agency-24-hours-workflow]

Research:
- "Act as a B2B positioning expert, which service niches spend big money on traditional ads, but have the lowest digital ad quality?" [adil-claude-ai-ad-agency-24-hours-workflow]
- "Which faceless channels consistently get 10M+ views, and what do they have in common?" (translated from Russian in the source notes) [claude-viral-ai-animation-shorts]

Mood into cinematographer language: Claude expands a mood ("eerie warmth", golden-hour haze); a folder of photos + the vibe in one sentence → a Muse Video 2 prompt. [zephyr-kpop-action-series-seedance-workflow] [meta-muse-video-2-review]

Also from `techniques.md`: `give me a detailed prompt to generate a keyframe. I want a [simple description of the frame]`; for Gemini end with `DO NOT GENERATE, JUST GIVE ME THE PROMPT`; the blocking prompt in 8e. [adil-luxury-perfume-commercial-cinema-studio-workflow] [adil-five-mistakes-ai-video-fixes]
