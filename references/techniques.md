# Higgsfield techniques and fixes

A merged, de-duplicated summary of the "Techniques and fixes" sections from the Higgsfield AI channel notes (December 2026). Numbers are as given in the sources. Each point ends with the IDs of its source notes. English templates are quoted verbatim.

## 1. Start frame and images

- The start frame is 80% of the result (garbage in, garbage out). Text-to-video from scratch is a slot machine; image-to-video is more reliable; start/end frames act as anchors. A strong frame with a simple prompt beats a perfect prompt with a weak image. [adil-five-mistakes-ai-video-fixes] [adil-kling-3-multishot-physics-camera-review]
- Prompt images like a photographer: lens, aperture, grain, film stock, halation, bokeh, light, not "photorealistic, cinematic, high quality". Build optics (anamorphic flares) into the frame; Kling 3.0 carries them forward. [hell-grind-28-tips-ultra-realistic-ai-video-seedance] [adil-kling-3-multishot-physics-camera-review]
- Images are much cheaper than video, so generate lots; ask Claude for the keyframe prompt: [adil-hell-grind-feature-film-day4-scenes-workflow] [adil-luxury-perfume-commercial-cinema-studio-workflow]
  - `give me a detailed prompt to generate a keyframe. I want a [simple description of the frame]`
- Animation prompt via an LLM: image plus a plain-language description, then adjust. For Gemini, end with `DO NOT GENERATE, JUST GIVE ME THE PROMPT`. [adil-five-mistakes-ai-video-fixes]
- Style in Soul Cinema: 1–2 phrases. Soul 2: give a direction (aesthetic, fashion terms, a cultural reference) and leave the decisions to the model. [adil-ai-animated-short-film-8-styles-seedance-soul-cinema-workflow] [adil-soul-2-fashion-campaign-world-building]
- Color 60/30/10 (dominant/secondary/accent); palette via Color Transfer or color codes from Claude. [hell-grind-28-tips-ultra-realistic-ai-video-seedance] [adil-car-commercial-claude-seedance-workflow]

### Locations
- The location "carries the film" (~70% of quality): the video's light and textures come from it, and a plastic-looking one can't be rescued by the prompt. Location and angle first, then the character. [adil-seedance-25-wedding-love-story-workflow] [adil-luxury-perfume-commercial-cinema-studio-workflow]
- Always 3/4 (or a high corner angle like CCTV), never head-on; Seedance loses depth. No people or cars. [hell-grind-28-tips-ultra-realistic-ai-video-seedance] [ai-beginners-guide-first-ad]
- Generate a batch and pick: room for the action, a clean center, no color cast (yellow will "leak" into every scene). [adil-seedance-25-wedding-love-story-workflow]
- Location prompt: details → light → feeling. [adil-luxury-perfume-commercial-cinema-studio-workflow]
  - `a Gatsby style mansion lobby, grand twin staircases, and glossy marble floor under warm golden lights. An elegant yet slightly ominous atmosphere of a secret late-night rendezvous.`
- "Clean the plate": text, clutter, distant cars (they turn into clones). Small background details create noise → use large shapes; a big location drifts → make it circular. [adil-car-commercial-claude-seedance-workflow] [below-the-surface-ai-animation-scene-breakdown]
- Don't keep editing the same image in circles; edit the previous version. If the model loses the space, write a full prompt from scratch without a reference. [adil-hell-grind-feature-film-day4-scenes-workflow]
- Set lighting in the prompt, not in the asset; per scene you can override the light from the style prefix. [animation-passport-rush-blender-previs-car-sequence] [adil-three-step-ultra-realistic-ai-ads-claude-skill-seedance-workflow]
- One 8K location generation in NB3 → 1080p crops, instead of matching separate images. [nano-banana-3-use-cases-review]

### Image edits
- Edit formula: what to change + what to keep. [ai-beginners-guide-first-ad]
  - `Replace the man's face in image one with my face from image two. Keep everything else the same.`
- Number the reference roles ("face from image 1 onto the cap from image 2"). A prop won't appear from text alone; paste it into the reference image. [nano-banana-pro-20-use-cases] [adil-hell-grind-feature-film-day4-scenes-workflow]
- Logos and text: edit the SVG/code, don't regenerate. [clothing-brand-with-ai-happywan] [claude-fable-52-motion-graphics-workflow]

## 2. Consistency

### Character sheet
- A sheet is mandatory for multiple shots; tag the character. Not needed for one simple shot; 20+ views cause contradictions and slop. [adil-five-mistakes-ai-video-fixes] [ai-beginners-guide-first-ad]
- Format: gray background, 3 panels (face close-up, full body front, back), soft flat light, no hard shadows or highlights. [adil-three-step-ultra-realistic-ai-ads-claude-skill-seedance-workflow] [adil-santiago-football-drama-short-film-seedance-4k-workflow]
- ONE face per sheet, otherwise by scene 5 the hero is a stranger. A plastic face from a wide shot: cut it out and supply it as a separate reference. [adil-viral-short-film-seedance-4k-claude-workflow] [hell-grind-28-tips-ultra-realistic-ai-video-seedance]
  - `erase the face from the full body shot on the right panel`
- A real face: using the whole photo yields a "lookalike actor". Use the body from a Seedream sheet + the real photo for the head. [adil-seedance-25-wedding-love-story-workflow]
- State anchor details explicitly: "Details anchor characters. Generic prompts drift." [zephyr-kpop-action-series-seedance-workflow]
- Every edit lowers quality: use a mask to restore skin and face from the original. The emotion on the sheet carries into the performance. [adil-three-step-ultra-realistic-ai-ads-claude-skill-seedance-workflow] [claude-toothpaste-commercial-3-prompts-workflow]
- A change of state (sweat, injuries): a separate "after" sheet; organize assets on the canvas by state. [chatgpt-60m-view-ai-drama-workflow] [hell-grind-28-tips-ultra-realistic-ai-video-seedance]
- Clothing is a separate asset, the full outfit; thin stripes → slop. [adil-animals-short-film-credit-saving-workflow] [claude-toothpaste-commercial-3-prompts-workflow]

### Video sheets and Elements
- Video elements instead of images mean fewer warped faces. A video sheet of yourself: 180° or 360° turn, face uncovered, even light. [adam-realistic-ai-short-film-seedance-fights-acting-workflow] [erikdoesvfx-ai-vs-traditional-vfx]
- A set of interior views: a video walkthrough from Seedance → screenshots → Elements. [adil-car-commercial-claude-seedance-workflow]
- Extras: 10 different faces on gray → one "crew" Element. [adil-seedance-25-wedding-love-story-workflow]

### Product and props
- Always use the product as a reference: [adil-marketing-studio-beauty-brand-10-ads-1-hour-workflow]
  - `Preserve their shape, design, and proportions. Do not redesign them.`
- Product/prop sheet for recurring items; one-off items in words. [adil-three-step-ultra-realistic-ai-ads-claude-skill-seedance-workflow] [adil-santiago-football-drama-short-film-seedance-4k-workflow]
  - `Make a product sheet with front and 3/4 perspective views of the headphones from image one`
- Props drift → separate assets + `lock moka cream and mug cream as exact references`. [adil-three-step-ultra-realistic-ai-ads-claude-skill-seedance-workflow]
- A detail breaks: check the reference first (steering wheel on the right → the driver gets out on the passenger side). [claude-toothpaste-commercial-3-prompts-workflow]

### Location and style
- New locations: use the previous one as a reference; attach a screenshot of the last scene. [claude-toothpaste-commercial-3-prompts-workflow] [adil-luxury-perfume-commercial-cinema-studio-workflow]
- A second angle of the location is mandatory; in dialogue, both sides of the room. [adil-hell-grind-fight-scene-rebuild] [adil-viral-short-film-seedance-4k-claude-workflow]
- Style prefix in every prompt; set the palette when the location changes. [adil-hell-grind-feature-film-day4-scenes-workflow] [adil-santiago-football-drama-short-film-seedance-4k-workflow]
- Shooting style without the content (Muse Video 2): [meta-muse-video-2-review]
  - `take from the reference images only the way they're photographed and graded. The place and everything in it are new and come from this text.`
- Test the character + location pair in motion (5 s, 1 generation) before the scenes. [adil-top-up-soda-football-robots-commercial-claude-seedance-workflow]

## 3. Video prompt

### Structure
- Five things: who, where, what, camera, mood. A scene: elements → framing → camera → timing → light, sound, performance. [adil-five-mistakes-ai-video-fixes] [adam-realistic-ai-short-film-seedance-fights-acting-workflow]
- Skill for adherence: one idea, one action, one camera strategy per shot; the model follows frame coordinates ("20% on X and 30% on Y"). [hell-grind-28-tips-ultra-realistic-ai-video-seedance]
- One main action + 1–2 secondary ones; but one action won't fill 15 s. [adil-five-mistakes-ai-video-fixes] [adil-hell-grind-feature-film-day4-scenes-workflow]
- Single shot: by the second; multi-shot: for action and dialogue, a continuous story. [hell-grind-28-tips-ultra-realistic-ai-video-seedance] [adil-kling-3-multishot-physics-camera-review]
- State hard limits directly: `exactly five shots and four cuts, no extra inserts`. [adil-car-commercial-claude-seedance-workflow]
- Describe the object in words first, then give the reference; this "anchors" the model. [adil-personal-short-film-soul-id-own-voice-workflow]

### What to write and what not to
- Not "cinematic": optics and a shot list, like briefing a cinematographer. [adil-five-mistakes-ai-video-fixes] [blender-plugin-claude-seedance-credit-saving-blocking-workflow]
- No negatives: not "he isn't crying" but "an anxious look". Exceptions: "no cuts, no zooms", "no 3D, no cartoon, no VFX", "no music". [adil-santiago-football-drama-short-film-seedance-4k-workflow] [seedance-20-five-viral-formats-breakdown]
- Less is more where the model knows the genre: "Just a dynamic fight.", for a dance: "K-pop". [adil-kling-3-realism-camera-emotion-tests] [zephyr-kpop-action-series-seedance-workflow]
  - `The less they control, the better it performs.`
- Spell out the scene's state from the start and every action; a disappearing object should be written as a landing. [adil-top-up-soda-football-robots-commercial-claude-seedance-workflow] [adil-car-commercial-claude-seedance-workflow]
- VFX: the moment of change, a long keep-list; effect color and sizes in meters stated explicitly. [adil-seedance-4k-ai-vfx-real-footage-workflow] [erikdoesvfx-ai-vs-traditional-vfx]
- Kling: don't overload with events, up to 12 s. [adil-kling-3-realism-camera-emotion-tests]

### Templates
- Hyper Motion: [adil-marketing-studio-beauty-brand-10-ads-1-hour-workflow]
  - `Flowers bloom and reveal a floating face cream jar. Camera orbits, slow-mo hero shot. No cuts, one continuous motion.`
- UGC: [adil-marketing-studio-beauty-brand-10-ads-1-hour-workflow]
  - `Just a cozy home setting. As the woman removes the cap, she says, "Okay, I finally got it."`
- Fast-cut in a single generation: [adil-three-step-ultra-realistic-ai-ads-claude-skill-seedance-workflow]
  - `Turn the coffee into a fast cut montage. High angle close-up. Straight down on the moka. A worm's eye from the burner looking up as the flame catches. Tight on the pour, the sip. Cut fast.`

## 4. Camera and movement

- Direct "what the camera sees"; give the intent: from where, to where, where it stops. [adil-top-up-soda-football-robots-commercial-claude-seedance-workflow] [adil-three-heroes-commercial-72-hours-workflow]
- Numbers instead of "dramatically": orbit radius 8→4 m, height 3→2 m. [adil-hell-grind-fight-scene-rebuild]
- Kling 3.0: moves in order + acceleration + the moment it stops; Seedance: a chain with "→". [adil-kling-3-realism-camera-emotion-tests] [adil-seedance-15-vs-kling-26-veo-31-audio-visual-test]
- Fly-around in one shot: [claude-fashion-commercial-hills-72-hours]
  - `Start right on [X]'s lens and pull back straight away. Move around [action] to the right, then go lower and look up towards the chandelier. One smooth shot with a wide lens, no cuts or zooms… Slow motion, warm light, nobody looking at us.`
- Snorricam: [adil-three-step-ultra-realistic-ai-ads-claude-skill-seedance-workflow]
  - `single body rig Snorricam locked on the right ear cup. Camera bolted to his body. The headphones lock solidly dead center. Everything behind him ripping past in motion blur`
- One shot with no cuts (per-second timings provoke cuts): [adil-hell-grind-feature-film-day4-scenes-workflow]
  - `It needs to be one continuous shot. Don't split it or define different beats`
- POV: "no cuts, no zooms" + natural head movement. [seedance-20-five-viral-formats-breakdown]
- An emotional moment: a single move (push). Flat camera → change the height; too smooth → subtle handheld. [adil-hell-grind-feature-film-day4-scenes-workflow] [adil-hell-grind-fight-scene-rebuild]
- Multi-shot: 50 mm orbit, 24 mm low, 85 mm close-up, 35 mm wide. [adil-hell-grind-fight-scene-rebuild]
- Dialogue: static camera, 180° rule. [adil-viral-short-film-seedance-4k-claude-workflow]
- Fast motion morphs → slow-mo + speed-up; can't get it with words → Motion Control or your own clip. [adil-five-mistakes-ai-video-fixes] [adil-three-heroes-commercial-72-hours-workflow]

### Space and blocking
- "A map beats a paragraph": a top-down map from Claude → a positioning prefix. [hell-grind-28-tips-ultra-realistic-ai-video-seedance] [ai-delivery-commercial-30s-seedance-workflow]
- Space breaks → a hand-drawn shot sketch → Element. [adil-seedance-25-wedding-love-story-workflow]
- Positions don't hold → a wide establishing shot at the start. [adil-santiago-football-drama-short-film-seedance-4k-workflow]
- Previs is for complex movement; choreography in text. [animation-passport-rush-blender-previs-car-sequence] [astra-blender-blocking-workflow]
  - `Write a 30-second Seedance prompt based on this video blocking. Read the input video and write out the prompt second by second to match the camera moves in the clip.`

## 5. Physics, fights, action

- A punch is not a caption to a picture ("Mech punches the monster") but body weight, recoil (hair flung back, arms tense) and a visible result; a heavy mech doesn't jump, the ground sinks under its step. [zephyr-kpop-action-series-seedance-workflow]
- Weight and destruction: [adil-top-up-soda-football-robots-commercial-claude-seedance-workflow]
  - `the robot should fall with real weight and a hard impact… armor should break into heavy metal pieces. No smooth breaks… real metal snapping under pressure`
- A fight point by point: who stands where, where each foot goes, how each one falls; medium shots for movement, close-ups for contact; shrink the area to ~2 m; Claude writes the choreography beat by beat; give a complex fight a set number of shots (6). [adam-realistic-ai-short-film-seedance-fights-acting-workflow] [hell-grind-28-tips-ultra-realistic-ai-video-seedance]
- Fight cheat sheet: environment (fog, visibility in m), camera in numbers, action by the second, distances in m/cm, impact physics, match cut lock, affirmative phrasing only. Action in half-second steps (0.5 s hand, 1.5 s helmet, 3 s full body); transformation strictly 0.4 s + "a weapon deploying, not a magical sequence". [adil-hell-grind-fight-scene-rebuild]
- Action and acting as separate prompts (otherwise the fight is softer and faces are flat). Contact hits break most often; plan for extra takes. [adil-seedance-25-wedding-love-story-workflow] [erikdoesvfx-ai-vs-traditional-vfx]
- Coverage: a take in Claude, "repeat the same choreography from other camera positions"; Extend if a take cut off. [adam-realistic-ai-short-film-seedance-fights-acting-workflow]
- Crowds: give every background character a "mid-action" action; three layers of extras give a clean ~40 soldiers; fog with 20 m visibility: "fog is the cheapest cleanup". [adil-seedance-25-wedding-love-story-workflow] [adil-hell-grind-fight-scene-rebuild]
- Contact between characters as mechanics (shoulders bump, momentum carries them half a step): "when the collision is physics, the romance comes out natural". [adil-seedance-25-wedding-love-story-workflow] [adil-three-heroes-commercial-72-hours-workflow]
- A living analogy: "runs like an ostrich": the leg takes the weight, the body settles, the head and tail catch up with a delay. [ai-vs-vfx-dinosaur-chase-claude-seedance-workflow]
- Cut what can't be solved from the script (intersections, FPV over traffic, overtaking, numbers on the dashboard); the tighter the frame, the less slop (1 of 4 generations worked). [adil-car-commercial-claude-seedance-workflow]

## 6. Acting, emotions, dialogue, lip sync

- Emotion = context + the anatomy of the reaction: not "Rocco watches the monster take Lulu away" but a lunge, arm outstretched, jaw dropped, "no tears, no time for tears". [hell-grind-28-tips-ultra-realistic-ai-video-seedance]
- Write the emotion, its cause and a micro-detail: [adil-hell-grind-feature-film-day4-scenes-workflow]
  - `Roco is very upset, his lower lip trembles`
- Performance comes from what the character wants and how they go after it; direct the performance first, then pick the voice. A second of hesitation (glance down, slow blink) separates a character from an NPC. [adil-animals-short-film-credit-saving-workflow] [adil-car-commercial-claude-seedance-workflow]
- Precise notes instead of general ones: "reduce the smirk", "mild shock, pressed into the seat". Face breaks → "Natural smile. Alive eyes. No color change." [adil-car-commercial-claude-seedance-workflow] [adil-top-up-soda-football-robots-commercial-claude-seedance-workflow]
- Subtle acting (the "performance gap") is harder than large-scale action; more tests. Describe the listener's reaction (blinking, head movement), otherwise they freeze. [animation-passport-rush-blender-previs-car-sequence] [below-the-surface-ai-animation-scene-breakdown]
- Lines word for word, with tone and room for pauses; difficult words in phonetic spelling. 4 lines can come out as one shot. [adam-realistic-ai-short-film-seedance-fights-acting-workflow] [hell-grind-28-tips-ultra-realistic-ai-video-seedance]
  - `says in a deep sarcastic tone` / `answers very dryly`
- Start dialogue with an establishing shot (all characters and the location); for a 30 s continuation, repeat the last line of the previous generation as overlap; if a character speaks before the camera turns, the line will repeat. [hell-grind-28-tips-ultra-realistic-ai-video-seedance] [adam-realistic-ai-short-film-seedance-fights-acting-workflow]
- Complex intonation → a separate shot just for the voice (tone, micro-pauses, a trembling voice) → put the audio on the scene. [adil-santiago-football-drama-short-film-seedance-4k-workflow]
- AI presenter: the request in 2 sections, (1) look and sound, (2) only the spoken words; "start immediately, finish the line, clean pause at the end"; on the first take check lips, eyes and product-name pronunciation. [adil-gpt6-astra-ai-presenter-tutorial-video-workflow]
- Music video lip sync: the song unchanged, a specific track rather than a generated one; in Kling check lips, face, background. [astra-blender-blocking-workflow] [adil-seedance-15-vs-kling-26-veo-31-audio-visual-test]

## 7. Realism

- "Boring photo": on-camera flash, gray background, hard shadow, no epic light or fog; "the stranger the creature, the more boring the photo". [ai-realistic-creatures-clay-soul-seedream-seedance]
- Creatures via clay in Soul 2: one task per image, a material → body part map, textures from real materials ("feathers from here, skin from here"). [ai-realistic-creatures-clay-soul-seedream-seedance] [ai-vs-vfx-dinosaur-chase-claude-seedance-workflow]
  - `a real black bear, photographed like a wildlife shot. Use Soul 2.`
- Plastic look: light atmospheric haze, film grain, crush the blacks, cool tones; light "from nowhere" = plastic → "practical light only" (only light sources in the frame); plastic monster → "no 3D, no cartoon, no VFX". [adil-hell-grind-feature-film-day4-scenes-workflow] [hell-grind-28-tips-ultra-realistic-ai-video-seedance]
- An overexposed forehead in the asset → plastic skin up close; "very white teeth" → glowing teeth (fix: "whiter without glow"). [claude-toothpaste-commercial-3-prompts-workflow]
- Realism through the "capture device": dashcam/body cam, shaky handheld at knee height: [adil-personal-short-film-soul-id-own-voice-workflow] [happywan-45-second-videos-review]
  - `Interior police cruiser daytime, slight DVR body cam / dash cam look, soft overexposed sunlight through the windshield, handheld vibration … Natural police radio ambience, slight engine vibration, casual patrol energy.`
- A distant object is small and slightly blurred; dense texture on a moving prop = "a PNG on geometry"; move the texture into the environment. [ai-vs-vfx-dinosaur-chase-claude-seedance-workflow] [animation-passport-rush-blender-previs-car-sequence]
- 4K: review on a big screen and on pauses; smoke and sunsets need high bitrate/10-bit; try 21:9 for wides; compare VFX with the original for side changes. [adil-seedance-4k-cinema-animation-cgi-games-ads-review]

## 8. Sound, voice, music

- In video prompts: `no music, environmental sound effects only`; add music in the edit. [adil-top-up-soda-football-robots-commercial-claude-seedance-workflow] [adil-seedance-15-vs-kling-26-veo-31-audio-visual-test]
- Audio reference (a hummed voice memo or a track): without it the model invents a new melody on every take. [adil-seedance-25-wedding-love-story-workflow]
- Voices: record yourself/friends for natural intonation; try them through the cheap Voice Change. Voices in ElevenLabs first, then the scene with audio as input; no fixed duration (it rushes); pauses in [brackets]. [adam-realistic-ai-short-film-seedance-fights-acting-workflow] [adil-animals-short-film-credit-saving-workflow]
- Describe an accent by its sound ("soft uvular R"); a voice description for every character, in every scene. [chatgpt-60m-view-ai-drama-workflow]
- Faceless voiceover: direct tone, pace, pauses, stressed words; a typical "AI voice" can cost you monetization. [faceless-youtube-channel-claude-fable-content-factory]
- Sound of the new place comes before the picture (L-cut); level the loudness of generations, listen to the joins on headphones. [ai-delivery-commercial-30s-seedance-workflow] [adil-gpt6-astra-ai-presenter-tutorial-video-workflow]

## 9. Editing and pacing

- Edit with the music from the start; take the best pieces from different takes: "the final = the best 3 seconds out of 100 attempts"; 1–2 s pieces are enough. [adil-hell-grind-feature-film-day4-scenes-workflow] [adil-top-up-soda-football-robots-commercial-claude-seedance-workflow]
- Chaining: last frame → start of the next; a good piece as a 4 s clip for a video reference; a screenshot of a good angle from a multi-shot as the start frame of the next line. [adil-luxury-perfume-commercial-cinema-studio-workflow] [below-the-surface-ai-animation-scene-breakdown]
- Match cut: the pose at the end of shot 1 = the start of shot 2, the face in the same place in frame, hide the cut behind a back. [adil-three-step-ultra-realistic-ai-ads-claude-skill-seedance-workflow] [adil-hell-grind-fight-scene-rebuild]
- Watch the joins (shot size, walking speed, side of entry); missing a bridge, generate one. Cut an extra action rather than remaking the key frame. [adil-hell-grind-feature-film-day4-scenes-workflow] [adil-personal-short-film-soul-id-own-voice-workflow]
- Pack shot: one 4 s move, then a hold (so the label can be read). Ads: establishing at the start, pack shot at the end. [ai-delivery-commercial-30s-seedance-workflow] [claude-toothpaste-commercial-3-prompts-workflow]
- Split: an overstuffed 15 s shot into two; a 30 s scene into three 15 s prompts ("splitting lets the scene breathe"). [adil-santiago-football-drama-short-film-seedance-4k-workflow] [adil-seedance-25-wedding-love-story-workflow]
- Give the editing agent notes in a batch with timecodes. Typical flaws: wrong side of the table, cuts off the beat, shots too fast, clicks at the joins. [adil-gpt6-astra-davinci-resolve-ai-editing-workflow]
- Low FPS (24 claimed, can be 18 or lower): `the video must be 24 fps` + remove duplicate frames frame by frame. [adil-hell-grind-feature-film-day4-scenes-workflow] [hell-grind-28-tips-ultra-realistic-ai-video-seedance]
- Pacing: YouTube, a new visual every 5–10 s (5 min ≈ 30 clips); Shorts, a re-hook ~every 10 s, ≥61 s; an ad's hook, the first 3 s; drama, an emotional swing every 20–30 s. [adil-claude-fable-5-faceless-youtube-10min-explainer-workflow] [claude-viral-ai-animation-shorts]

## 10. Draft → final and saving credits

- Drafts at 480p → final at 1080p/4K for selected takes only; going straight to 1080p is a mistake. [adam-realistic-ai-short-film-seedance-fights-acting-workflow] [ai-beginners-guide-first-ad]
- Prompt or reroll: the same errors, or the whole batch failed, means fix the prompt; some near-misses means push volume (3–4 batches). Don't judge by one generation; batch of 4. [adil-hell-grind-feature-film-day4-scenes-workflow] [adil-hell-grind-fight-scene-rebuild]
- The first batch barely works: if you liked the first 5 s of 15, change only the last 10 s. [hell-grind-28-tips-ultra-realistic-ai-video-seedance]
- Fix by editing, not regenerating (Inpaint, Kling O1 Edit, "don't change anything else"); frame from the video → fix the detail in Seedream → feed it back as a reference. [adil-animals-short-film-credit-saving-workflow] [claude-toothpaste-commercial-3-prompts-workflow]
- Prices: a grid in Cinema Studio = the price of one generation; Soul Cinema 4 gens = 0.5 credits; two HappyWan attempts cost less than one Seedance 2.5. [adil-cinema-studio-2-multishot-3d-mode-workflow] [adil-ai-animated-short-film-8-styles-seedance-soul-cinema-workflow]
- Fix before generating: without blocking ~5000 credits were wasted; a script without details burned thousands of credits; a b/w storyboard in Seedream before video. [blender-plugin-claude-seedance-credit-saving-blocking-workflow] [faceless-youtube-channel-claude-fable-content-factory]
- Claude: don't proofread long prompts, generate and ask for fixes; update the shot list only where changed (~80% of tokens); for a bloated prompt: `scrap the whole prompt and start from scratch`. [adil-hell-grind-feature-film-day4-scenes-workflow] [hell-grind-28-tips-ultra-realistic-ai-video-seedance]
- MCP: test the connection with a short sample before a big order. [adil-gpt6-astra-ai-presenter-tutorial-video-workflow] [short-drama-studio-monetization]
- Budget for culling (many times more takes than shots); a "slop director" decides before release. [zephyr-kpop-action-series-seedance-workflow] [hell-grind-28-tips-ultra-realistic-ai-video-seedance]

## 11. Common mistakes → fix

- Face drifts from scene to scene: one face per sheet, gray background, video sheet. [adil-viral-short-film-seedance-4k-claude-workflow] [erikdoesvfx-ai-vs-traditional-vfx]
- A "lookalike actor" instead of the real face: hybrid of a Seedream sheet and the photo for the head. [adil-seedance-25-wedding-love-story-workflow]
- "Wrong skin": assets by state on the canvas. [hell-grind-28-tips-ultra-realistic-ai-video-seedance]
- Characters "teleporting": a scene map, anchors, establishing shot at the start. [hell-grind-28-tips-ultra-realistic-ai-video-seedance] [adil-santiago-football-drama-short-film-seedance-4k-workflow]
- Props drift: a separate asset + "lock … as exact references". [adil-three-step-ultra-realistic-ai-ads-claude-skill-seedance-workflow]
- Scribbles instead of text: text as a separate asset, or edit the frame in Seedream. [adil-three-heroes-commercial-72-hours-workflow] [claude-toothpaste-commercial-3-prompts-workflow]
- Plastic skin: haze, grain, practical light, "boring photo". [hell-grind-28-tips-ultra-realistic-ai-video-seedance] [ai-realistic-creatures-clay-soul-seedream-seedance]
- Cloned cars and "mush" at the edges: a clean plate before the video. [adil-car-commercial-claude-seedance-workflow]
- Unwanted cuts: "one continuous shot" without per-second beats. [adil-hell-grind-feature-film-day4-scenes-workflow]
- Morphing on fast motion: slow-mo and speed-up in the edit. [adil-five-mistakes-ai-video-fixes]
- Wooden movement from blocking: remove the limbs, choreography in text. [astra-blender-blocking-workflow]
- "Video game cutscene" look: light and textures instead of prohibitions + 4 hard cuts. [adil-hell-grind-fight-scene-rebuild]
- NPC crowd: give each extra a "mid-action" action. [adil-seedance-25-wedding-love-story-workflow]
- Unwanted speech in Kling 2.6: write that nobody speaks. [adil-kling-26-vs-veo-31-wan-sora-comparison]
- Low FPS: "must be 24 fps" and remove duplicate frames. [adil-hell-grind-feature-film-day4-scenes-workflow]
