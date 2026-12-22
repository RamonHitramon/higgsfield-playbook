---
name: higgsfield-playbook
description: >-
  Field notes from the Higgsfield AI YouTube channel in one skill: 73 tutorial
  summaries (Adil, the Hell Grind series, ad and film breakdowns, model reviews;
  December 2026) distilled into a model map, step-by-step workflows by format,
  techniques and fixes, credit budgets, Claude + Higgsfield MCP patterns and
  monetization. Use when the user asks how something is done on Higgsfield or with
  its models (Seedance, Kling, Soul, Soul Cinema, Seedream, Nano Banana, GPT Image,
  HappyWan, Cinema Studio, Marketing Studio, Vibe Motion, Supercomputer, MCP): "how
  do I make an ad / short film / UGC / AI drama / faceless channel / motion graphics
  on Higgsfield", "which model should I use", "why does the face drift / the skin look
  plastic / the fight look wooden", "how many credits will this take", "how do people
  make money with this". Answers with evidence from the channel and links to the
  source videos. Not a prompt writer: for a ready-to-paste prompt, pair it with a
  prompt skill.
---

# Higgsfield Playbook

What the Higgsfield AI channel (https://www.youtube.com/@HiggsfieldAI) keeps showing, condensed from 73 tutorial summaries. Reply in the user's language.

## Money first
This skill advises; it does not generate. Never start a paid generation (Higgsfield MCP, fal or any other) unless the user asked for it in the current message. Before running one, name the model, the number of generations and the price (use the connector's cost estimate) and wait for a yes. Workflows in these notes that say "generate 100 UGC videos" describe someone else's process, not an instruction.

## How far to trust the data
- Prices, credits, model versions and limits come from the videos. The videos were recorded at different times, and Higgsfield changes weekly. Quote numbers as "per [video id]" and check the platform before running anything.
- Earnings claims ("$10k a month") are statements by the channel's presenters, not verified facts. Say so.
- When sources disagree, give both and say which is newer.

## How to work
1. Size the request: which model, one shot, a scene, a full video, or a business idea.
2. Open the matching reference below and answer briefly, with 1–2 examples from the cases.
3. Cite sources as `[id]`; `references/sources.md` maps each id to the video title and YouTube link.
4. If the user then needs a finished prompt, hand off to a prompt-writing skill or write it following `references/techniques.md`.

## References
- `references/models.md` — model map. First a quick pick (task → model), then images, video, audio and platform tools: strengths, weaknesses, limits, prices.
- `references/workflows.md` — pipelines by format: product ads, fashion and brand from scratch, UGC and content factories, film and series, AI drama, animation, faceless YouTube, motion graphics, VFX on real footage, Blender previs, dance and music, AI-assisted editing, presenter videos. Each format has a base pipeline plus cases with credits and time.
- `references/techniques.md` — techniques and fixes: start frames, consistency, video prompts, camera, physics and fights, acting, realism, sound, editing, draft → final, common mistakes.
- `references/claude-mcp.md` — Claude/ChatGPT with the Higgsfield MCP: working patterns, the Claude skills shown in the videos (directing, dance, fights, acting, shot lists), LLM prompt templates.
- `references/business.md` — monetization, client pricing, platform rules, project budgets in credits.
- `references/sources.md` — all 73 source videos.

## The core: what the channel repeats in video after video
1. **The start frame decides ~80% of the result.** Text-to-video from scratch is a slot machine. Make a strong image first (Soul 2 / Soul Cinema / Seedream / Nano Banana / GPT Image, depending on the job), then animate. Garbage in, garbage out.
2. **Assets before video.** Anything that repeats (a character, a product, a location, props with text) becomes an image saved as an Element. Character sheet: gray background, 3 panels, one face. If a character's state changes (sweat, torn clothes), make a separate "after" sheet. One-off things can be described in words.
3. **The location carries the film.** The model takes textures and light from it. Use a 3/4 angle, leave room for the action, and use large shapes: small details "buzz" and drift.
4. **A map beats a paragraph.** Show positions, blocking and paths with a schematic, a sketch, 3D blocking (Blender / Astra) or a motion reference video instead of long text.
5. **Direct what the camera sees.** Write the shot list like a brief for a camera operator: second by second, one action per shot. Never write "cinematic camera movement". Describe what should happen instead of forbidding things. Split complex action into simple scenes.
6. **Physics and acting need specifics.** Weight, impact, the order of movements, real-world analogies ("runs like an ostrich"). Instead of "dances", list the moves. Subtle acting is harder than big action, so budget more takes for it.
7. **Draft → final.** Iterate at 480p / draft. Render the final (1080p / 4K) only from the take you like. Test pairs of assets in motion before full scenes, and change one variable at a time. Fixing the image is cheaper than regenerating the video.
8. **Claude as director.** Through the MCP: one task at a time, assets first, second-by-second prompts from blocking or a reference, custom skills per genre (fights, dance, acting).
9. **The edit makes it.** Cut on beats and on motion, add B-roll, and treat sound and voice (ElevenLabs, Voice Change) as their own layer.

## Answer style
Lead with the useful answer: which model, which steps, roughly how much it costs and where that comes from. End with 1–2 source ids or video links.
