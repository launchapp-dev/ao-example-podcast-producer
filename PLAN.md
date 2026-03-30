# Podcast Producer — Example Plan

## Overview
An autonomous podcast production pipeline that researches topics, writes episode scripts, generates show notes, creates social media promotion posts, and produces SEO metadata — all without human intervention. Demonstrates AO as a media production system with workflow composition (a promotion sub-workflow), scheduled weekly cadence, and post-success hooks.

## Agents

| Agent | Model | Role |
|---|---|---|
| **topic-researcher** | `claude-haiku-4-5` | Discovers trending topics, researches guest angles, gathers source material, produces episode brief |
| **scriptwriter** | `claude-opus-4-6` | Writes the full episode script — intro, segments, transitions, outro, host talking points |
| **show-notes-writer** | `claude-sonnet-4-6` | Creates structured show notes, timestamps, resource links, key takeaways |
| **content-reviewer** | `claude-sonnet-4-6` | Reviews script and show notes for quality, accuracy, flow; verdicts: advance/rework |
| **social-media-manager** | `claude-haiku-4-5` | Creates platform-specific promotional posts, audiogram text, newsletter blurb |
| **seo-producer** | `claude-haiku-4-5` | Generates episode metadata — titles, descriptions, tags, transcript SEO, RSS feed entry |

**Models used:** 3 different models (haiku for fast/formulaic tasks, sonnet for analytical review, opus for creative writing).

## Phase Pipeline

```
topic-research → scriptwriting → show-notes → content-review → promote
                                    ↑              |
                                    └──────────────┘  (rework loop on review failure)

promote (sub-workflow):
  social-media → seo-metadata
```

### Phases

1. **topic-research** (agent: topic-researcher)
   - Input: episode topic from task description OR discover trending topics
   - Research current discourse, find interesting angles, identify potential guest talking points
   - Gather 5-10 source links for reference
   - Output: `output/episode-brief.md` — topic, angle, key talking points, source links, target audience

2. **scriptwriting** (agent: scriptwriter)
   - Read episode brief and config/podcast-config.yaml
   - Write complete episode script with:
     - Cold open / hook (30 sec)
     - Intro with episode context (2 min)
     - 3-4 main segments with transitions
     - Listener Q&A or discussion prompts
     - Outro with CTA and next episode teaser
   - Target: 30-45 minute episode (~4500-6000 words)
   - Output: `output/script.md`

3. **show-notes** (agent: show-notes-writer)
   - Read script and episode brief
   - Create structured show notes:
     - Episode summary (2-3 sentences)
     - Key takeaways (bulleted)
     - Timestamps for each segment
     - Links to all resources mentioned
     - Guest bio (if applicable)
   - Output: `output/show-notes.md`

4. **content-review** (agent: content-reviewer) — DECISION CONTRACT
   - Read script, show notes, and episode brief
   - Check: narrative flow, factual accuracy, audience engagement, segment balance, show notes completeness
   - Verdict: `advance` (ready for promotion) or `rework` (with feedback to `output/review-feedback.md`)
   - On rework: sends back to `scriptwriting` (writer revises script, show-notes-writer re-runs)
   - Max 2 rework attempts before advancing

5. **social-media** (agent: social-media-manager) — part of promote sub-workflow
   - Read script and show notes
   - Generate platform-specific promo content:
     - Twitter/X thread (3-5 tweets)
     - LinkedIn post (professional angle)
     - Instagram caption (with hashtags)
     - Newsletter blurb (for email list)
     - Audiogram quote cards (3 best quotes from script)
   - Output: `output/social-posts.md`

6. **seo-metadata** (agent: seo-producer) — part of promote sub-workflow
   - Read script and show notes
   - Generate:
     - Episode title (SEO-optimized, compelling)
     - Episode description (150 chars for podcast apps + 500 chars for website)
     - Tags/categories
     - Transcript-optimized summary (for search indexing)
     - RSS feed entry fields
   - Output: `output/metadata.yaml`, `output/episode-package.md`

## Workflow Routing

```yaml
# Main workflow: produce-episode
phases:
  - topic-research
  - scriptwriting
  - show-notes
  - content-review:
      on_verdict:
        rework:
          target: scriptwriting
        advance:
          target: promote    # triggers sub-workflow
  - promote               # sub-workflow reference

# Sub-workflow: promote
phases:
  - social-media
  - seo-metadata
```

**Workflow composition:** The `promote` phase references a sub-workflow containing `social-media` and `seo-metadata`. This demonstrates AO's ability to compose workflows — the promotion steps are reusable independently (e.g., re-promote an old episode).

## MCP Servers

| Server | Package | Purpose |
|---|---|---|
| **filesystem** | `@modelcontextprotocol/server-filesystem` | Read/write all content files in output/, config/, templates/ |
| **sequential-thinking** | `@modelcontextprotocol/server-sequential-thinking` | Structured reasoning for topic research and content review |

## Supporting Files

- `config/podcast-config.yaml` — Podcast settings (show name, host, format, tone, episode length, target audience)
- `config/style-guide.md` — Script style guide (conversational tone, pacing, segment structure)
- `templates/script-template.md` — Markdown template for episode scripts
- `templates/show-notes-template.md` — Template for show notes format
- `output/` — Directory where all generated content lives

## AO Features Demonstrated

1. **Multi-agent pipeline** — 6 agents with distinct roles across the production lifecycle
2. **Workflow composition** — Promotion is a reusable sub-workflow (social-media + seo-metadata)
3. **Phase routing / rework loop** — Content review sends back to scriptwriting on failure
4. **Decision contracts** — Reviewer uses structured verdict (advance/rework)
5. **Scheduled workflows** — Weekly episode production via cron (every Wednesday)
6. **Post-success hooks** — After successful production, run notification commands
7. **Multi-model routing** — haiku for fast tasks, sonnet for review, opus for creative scripting
8. **Output contracts** — Structured metadata output in YAML format

## Schedule

```yaml
# Weekly episode production — every Wednesday at 10am
- id: weekly-episode
  cron: "0 10 * * 3"
  workflow_ref: produce-episode

# Re-promote popular episodes — first of each month
- id: monthly-repromote
  cron: "0 14 1 * *"
  workflow_ref: promote
```

## Post-Success Hooks

```yaml
post_success:
  - command: echo "Episode ready! Script: output/script.md | Show notes: output/show-notes.md"
  - command: ls -la output/
  - command: wc -w output/script.md  # word count check
```

## README Outline

1. One-line description
2. What it does (paragraph)
3. Workflow diagram (ASCII) — showing main workflow + sub-workflow composition
4. Quick start instructions
5. Agents table
6. AO features demonstrated (highlighting workflow composition)
7. Directory structure
8. Configuration
9. Schedules (weekly production + monthly re-promotion)
10. Requirements
