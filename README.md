# Higgsfield Playbook — a Claude skill

A hands-on Higgsfield assistant for Claude (Claude Code, Claude.ai, the Agent SDK). It is built from 73 tutorials on the [Higgsfield AI YouTube channel](https://www.youtube.com/@HiggsfieldAI) (December 2026).

It works in five modes:
1. **Advise:** which model or tool to use and how, with limits and prices as shown in the videos (Seedance, Kling, Soul / Soul Cinema / Soul ID, Seedream, Nano Banana, GPT Image, HappyWan, Cinema Studio, Elements, Marketing Studio, Vibe Motion, Supercomputer…).
2. **Write prompts:** ready-to-paste start frames, character and product sheets, location plates, image edits, and video prompts per model (Seedance, Kling, HappyWan, Cinema Studio), including fights, dance, dialogue, creatures and prompts built from Blender blocking. Recipes come with verbatim examples from the videos.
3. **Plan projects:** ads, short films, AI dramas, UGC, faceless YouTube, motion graphics, brands and VFX on real footage. It goes from beats to assets to a shot list to a credit budget, drawing on about 60 real cases.
4. **Run them through the Higgsfield MCP:** a step-by-step procedure (assets → elements → drafts → finals) that always shows a price and waits for your yes before spending credits.
5. **Fix failed takes:** symptom → cause → the cheapest fix.

It also covers monetization, client pricing, and the Claude/ChatGPT patterns and skills shown on the channel.

Sources are Higgsfield only: the channel's tutorials plus the platform's own model list, prices and guides. Every point cites its source video; see `references/sources.md`.

## Install

**Claude Code**
```bash
git clone https://github.com/RamonHitramon/higgsfield-playbook ~/.claude/skills/higgsfield-playbook
```
Restart Claude Code. The skill loads when you ask about Higgsfield.

**Claude.ai**: zip the folder, then go to Settings → Capabilities → Skills → Upload.

## Notes
- The skill advises; it never starts paid generations on its own and asks before spending credits.
- Higgsfield changes fast. Prices, versions and limits are snapshots from the videos, so check the platform before you generate.

## Disclaimer
Unofficial and not affiliated with Higgsfield AI. These are independent summaries of public videos, with links to the originals. All product names belong to their owners.

## License
MIT. See `LICENSE`.
