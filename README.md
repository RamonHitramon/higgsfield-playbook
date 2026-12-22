# Higgsfield Playbook — a Claude skill

A knowledge skill for Claude (Claude Code, Claude.ai, the Agent SDK) that answers **"how is this done on Higgsfield?"** with evidence. It is built from 73 tutorial summaries from the [Higgsfield AI YouTube channel](https://www.youtube.com/@HiggsfieldAI) (December 2026).

What's inside:
- **Model map:** a quick pick (task → model) for images, video, audio and platform tools (Seedance, Kling, Soul / Soul Cinema / Soul ID, Seedream, Nano Banana, GPT Image, HappyWan, Cinema Studio, Marketing Studio, Vibe Motion, Supercomputer, MCP…), with strengths, limits and prices as shown in the videos.
- **Workflows by format:** product ads, fashion and brands, UGC and content factories, short films and series, AI dramas, animation, faceless YouTube, motion graphics, VFX on real footage, Blender previs, dance, AI-assisted editing. About 60 cases with credit and time budgets.
- **Techniques and fixes:** consistency, camera, fights and physics, acting, realism, sound, draft → final, common mistakes. Includes prompt templates quoted from the videos.
- **Claude + Higgsfield MCP:** working patterns and the Claude skills shown on the channel.
- **Business:** monetization models, client pricing and project budgets (as claimed in the videos).

Every point cites its source video; see `references/sources.md`.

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
- Pair it with a prompt-writing skill if you want ready-to-paste prompts.

## Disclaimer
Unofficial and not affiliated with Higgsfield AI. These are independent summaries of public videos, with links to the originals. All product names belong to their owners.

## License
MIT. See `LICENSE`.
