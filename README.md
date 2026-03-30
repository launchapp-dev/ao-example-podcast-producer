# Podcast Producer

Autonomous podcast production pipeline — researches topics, writes episode scripts, generates show notes, creates platform-specific social media posts, and produces SEO metadata with zero human effort.

## What It Does

The Podcast Producer takes a topic (or discovers one autonomously) and runs it through a 6-agent production pipeline. A topic researcher gathers source material and produces an episode brief. A scriptwriter crafts a full 30-45 minute episode script. A show-notes writer structures the content for listeners to reference later. A content reviewer checks quality — and sends the script back for revision if it doesn't meet the bar. Once approved, a reusable promotion sub-workflow generates social media posts for every platform and SEO-optimized metadata for podcast directories and RSS feeds.

## Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                     PRODUCE-EPISODE WORKFLOW                        │
│                                                                     │
│  topic-research → scriptwriting → show-notes → content-review      │
│  [topic-researcher] [scriptwriter]  [show-notes-writer] [reviewer] │
│        │                  ↑                               │         │
│        │                  └───── rework (max 2x) ─────────┘         │
│        │                                                   │ advance │
│        ▼                                                   ▼         │
│  output/episode-brief.md                          ┌──────────────┐  │
│  output/script.md                                 │   PROMOTE    │  │
│  output/show-notes.md                             │  sub-workflow│  │
│                                                   └──────────────┘  │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│                  PROMOTE SUB-WORKFLOW                │
│                                                     │
│  social-media → seo-metadata → package-ready        │
│  [social-media-  [seo-producer]  [command phase]    │
│   manager]                                          │
│       │               │                │            │
│       ▼               ▼                ▼            │
│  social-posts.md  metadata.yaml  verify + report    │
│                   episode-        (word counts)     │
│                   package.md                        │
└─────────────────────────────────────────────────────┘

Schedules:
  Every Wednesday 10am → produce-episode (weekly episode)
  1st of month 2pm     → promote (re-promote best past episode)
```

## Quick Start

```bash
cd examples/podcast-producer
ao daemon start

# Trigger a new episode on a specific topic
ao task create --title "The Future of Remote Work" \
  --workflow produce-episode

# Or let the researcher discover the topic
ao task create --title "weekly-episode" \
  --workflow produce-episode

# Re-run just the promotion workflow on an existing episode
ao task create --title "repromote" --workflow promote
```

## Agents

| Agent | Model | Role |
|---|---|---|
| **topic-researcher** | `claude-haiku-4-5` | Discovers trending topics, gathers source material, writes episode brief |
| **scriptwriter** | `claude-opus-4-6` | Writes the full 4,500-6,000 word episode script with timed segments |
| **show-notes-writer** | `claude-sonnet-4-6` | Creates structured show notes with timestamps, links, and takeaways |
| **content-reviewer** | `claude-sonnet-4-6` | Reviews quality and routes: advance to promotion or rework |
| **social-media-manager** | `claude-haiku-4-5` | Generates Twitter thread, LinkedIn post, Instagram caption, newsletter blurb |
| **seo-producer** | `claude-haiku-4-5` | Produces episode titles, descriptions, tags, and RSS feed entries |

## AO Features Demonstrated

| Feature | Where |
|---|---|
| **Multi-agent pipeline** | 6 agents with distinct roles across the production lifecycle |
| **Workflow composition** | `promote` is a reusable sub-workflow triggered from `produce-episode` |
| **Rework loop** | Content review sends back to scriptwriting on failure (max 2x) |
| **Decision contracts** | Reviewer emits structured `advance` or `rework` verdicts |
| **Scheduled workflows** | Weekly episode production + monthly re-promotion via cron |
| **Post-success hooks** | File verification and word count checks after completion |
| **Multi-model routing** | Haiku for speed, Opus for creative writing, Sonnet for review |
| **Output contracts** | Structured YAML metadata output with required field validation |
| **Command phases** | `package-ready` phase runs shell commands to verify file inventory |

## Directory Structure

```
podcast-producer/
├── .ao/workflows/
│   ├── agents.yaml         # 6 agent profiles
│   ├── phases.yaml         # 7 phase definitions
│   ├── workflows.yaml      # produce-episode + promote sub-workflow
│   ├── mcp-servers.yaml    # filesystem + sequential-thinking
│   └── schedules.yaml      # weekly + monthly cron
├── config/
│   ├── podcast-config.yaml # Show settings (name, host, format, audience)
│   └── style-guide.md      # Script and content style standards
├── templates/
│   ├── script-template.md  # Episode script structure template
│   └── show-notes-template.md  # Show notes format template
├── output/                 # All generated content lands here
│   ├── episode-brief.md
│   ├── script.md
│   ├── show-notes.md
│   ├── review-feedback.md  # Written on rework only
│   ├── social-posts.md
│   ├── metadata.yaml
│   └── episode-package.md
└── README.md
```

## Configuration

Edit `config/podcast-config.yaml` to customize the show:

```yaml
show:
  name: "Your Show Name"
  host: "Your Name"
  tagline: "Your show tagline"
  vertical: "technology"           # topic area
  audience: "startup founders"     # target listener
  tone: "conversational"           # formal | conversational | comedy
  episode_length_minutes: 35       # target episode length
  language: "en"
```

## Schedules

The pipeline runs automatically on two schedules:

- **Weekly production** — Every Wednesday at 10am, the full `produce-episode` workflow runs. The topic researcher autonomously discovers the most relevant topic for the week.
- **Monthly re-promotion** — On the 1st of each month at 2pm, the `promote` sub-workflow regenerates fresh social media content and SEO metadata for a past episode with updated angles for current platform trends.

## Requirements

**MCP Servers:**
- `@modelcontextprotocol/server-filesystem` — file read/write
- `@modelcontextprotocol/server-sequential-thinking` — reasoning chains

**API Keys:**
- Anthropic API key (for Claude Haiku, Sonnet, and Opus)

**No external APIs required** — the pipeline works entirely from your provided topic or the model's knowledge. Add a web-search MCP server to enable live topic research from real-time sources.
