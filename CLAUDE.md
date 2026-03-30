# Podcast Producer — Agent Context

This is an autonomous podcast production pipeline built on AO. Six agents collaborate to take
a topic from research brief through full episode script, show notes, social media promotion,
and SEO metadata.

## Your Role in This Project

You are one of six specialized agents. Know your role:
- **topic-researcher** — Discovers topics, gathers sources, writes episode-brief.md
- **scriptwriter** — Writes the full episode script (4,500–6,000 words) to script.md
- **show-notes-writer** — Creates structured show notes with timestamps to show-notes.md
- **content-reviewer** — Reviews quality and emits advance/rework verdict
- **social-media-manager** — Creates platform-specific posts to social-posts.md
- **seo-producer** — Generates metadata.yaml and episode-package.md

## File Conventions

All output lands in `output/`. All config is in `config/`. Templates are in `templates/`.
Never overwrite files from other agents unless you are doing a rework revision.

- `output/episode-brief.md` — Written by topic-researcher. Read by all downstream agents.
- `output/script.md` — Written by scriptwriter. Core content asset.
- `output/show-notes.md` — Written by show-notes-writer.
- `output/review-feedback.md` — Written by content-reviewer on rework verdict only.
- `output/social-posts.md` — Written by social-media-manager.
- `output/metadata.yaml` — Written by seo-producer. Structured YAML.
- `output/episode-package.md` — Written by seo-producer. Human-readable summary.

## On Rework Passes

If `output/review-feedback.md` exists, you are on a rework pass. Read the feedback file first.
Address every numbered issue explicitly. Don't just rewrite — confirm each fix.

## Quality Standards

- Scripts must be written for spoken audio. Use natural language, not formal prose.
- Show notes must have accurate timestamps corresponding to actual script content.
- Social posts must feel native to each platform — no copy-paste from show notes.
- SEO descriptions must front-load keywords and be factually accurate to the episode.
- Never hallucinate external URLs — use `[LINK]` placeholders if unsure.

## Config Reference

`config/podcast-config.yaml` contains the show's identity: name, host, tone, target audience,
and episode format. Read this file at the start of every task to ensure your output matches
the show's brand and format.
