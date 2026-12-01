# AI Content Generator

🇺🇸 English · 🇧🇷 [Leia em português](README.pt-BR.md)

A YouTube content automation system using **n8n**, **OpenAI (GPT-4o)** and **Notion** as the central hub. It generates
video ideas aligned with the creator's editorial strategy and turns approved ideas into complete scripts,
automatically.

The AI researches, structures and drafts. The creator reviews, personalizes and publishes. The system does not replace
creativity; it removes the heavy lifting.

> The prompts and the detailed guides in `docs/` are written in Brazilian Portuguese.

## The problem

Video creators face a repetitive cycle: coming up with ideas, checking them against the channel's positioning, writing
scripts and preparing publishing metadata. This operational work eats hours that could go into recording and
connecting with the audience.

## The solution

An automated workflow that:

1. **Generates ideas** aligned with the channel's philosophy, content pillars and voice
2. **Avoids repetition** by checking ideas already in Notion
3. **Writes scripts automatically** for ideas the creator approved
4. **Delivers complete scripts** with production cues, thumbnail suggestions, tags and description

The creator keeps full creative control: the AI only moves forward when an idea is manually set to "Aprovada"
(Approved).

## How it works

```
                    ┌─────────────────────────────────────────────┐
                    │          MAIN WORKFLOW (YouTube)             │
                    │                                              │
                    │  ┌──────────────┐    ┌───────────────────┐  │
 Webhook ──────────►│  │    Idea      │    │     Automatic     │  │
 (manual/weekly)    │  │  generator   │    │   script writer   │  │
                    │  │              │    │                   │  │
                    │  │ 5 ideas/run  │    │ Every 30 min      │  │
                    │  │ GPT-4o       │    │ checks approved   │  │
                    │  └──────┬───────┘    └───────┬───────────┘  │
                    │         │                    │               │
                    │         ▼                    ▼               │
                    │     ┌────────────────────────────┐          │
                    │     │     Notion (central hub)    │          │
                    │     │  Idea → Approved →          │          │
                    │     │  Scripted → Filmed →        │          │
                    │     │  Published                  │          │
                    │     └────────────────────────────┘          │
                    └─────────────────────────────────────────────┘

                    ┌─────────────────────────────────────────────┐
                    │        COMPLEMENTARY WORKFLOWS               │
                    │                                              │
                    │  Newsletter ──► Instagram                   │
                    │       │                                      │
                    │       └──────► LinkedIn                     │
                    │                                              │
                    │  Optional. Derive content from a             │
                    │  central newsletter.                         │
                    └─────────────────────────────────────────────┘
```

## Flow 1: idea generator

Triggered by a webhook (manual or scheduled). Generates 5 video ideas and saves them to Notion.

```
Webhook
  ↓
Notion: fetch existing ideas (avoid repetition)
  ↓
Build prompt: channel philosophy, content pillars,
  reference channels and voice rules
  ↓
OpenAI GPT-4o: generate 5 ideas (temperature 0.85)
  ↓
Split ideas: break the JSON into individual items
  ↓
Notion: save each idea with status "Ideia"
  (title, format, inspiration, audience,
   hook, keywords, viral potential)
```

Each idea includes a title, core insight, suggested format, target audience, a hook for the first 30 seconds, keywords
and viral potential.

## Flow 2: automatic script writer

Runs every 30 minutes. When it finds ideas with status "Aprovada", it writes complete scripts.

```
Schedule trigger (every 30 min)
  ↓
Notion API: fetch ideas with status "Aprovada"
  ↓
Build prompt: script context with production cues
  ↓
OpenAI GPT-4o: write the full script (temperature 0.75)
  ↓
Format script: structure it as Markdown
  ↓
Notion: update properties (status → "Roteirizada")
  ↓
Notion: append the full script to the page
```

**Script structure:**

1. **Hook** (0:00-0:30): the first seconds that grab attention
2. **Intro** (0:30-1:30): context and a personal story
3. **Body** (1:30-8:00): 3-4 blocks with production cues
4. **Climax** (8:00-9:00): the main insight
5. **CTA** (9:00-9:30): subscribe, newsletter, comments
6. **Outro** (9:30-10:00): personal sign-off

**Extras:** 3 title options (A/B test), 3 thumbnail ideas, 10-15 YouTube tags and a description with timestamps.

### Production cues in the script

| Cue | Meaning |
|----------|-------------|
| `[INSERIR HISTORIA PESSOAL: ...]` | Where the creator adds their own story |
| `[NOTA DE PRODUCAO: ...]` | B-roll, graphics and transition suggestions |
| `[GANCHO VISUAL: ...]` | Moments that need visual emphasis |
| `[PAUSA DRAMATICA]` | Intentional silence |
| `[MUDANCA DE ENERGIA]` | When the tone should shift |

## Content pipeline in Notion

```
Idea ──► Approved ──► Scripted ──► Filmed ──► Published
  │          │            │            │           │
  │    (manual, by    (automatic,   (manual)    (manual)
  │     the creator)   via n8n)
  │
  └── Rejected (discarded)
```

## What you need to adapt

Before using the system, customize these parts of the n8n prompts:

| What to adapt | Where in n8n | Reference |
|--------------|-------------|------------|
| Creator identity | `systemPrompt` in the `Preparar Prompt: YouTube` node | [`docs/prompts.md`](docs/prompts.md) |
| Content pillars | `systemPrompt` in the `Preparar Prompt: YouTube` node | [`docs/prompts.md`](docs/prompts.md) |
| Voice and title rules | `userPrompt` in the `Preparar Prompt: YouTube` node | [`docs/prompts.md`](docs/prompts.md) |
| Reference channels | `systemPrompt` in the `Preparar Prompt: YouTube` node | [`docs/prompts.md`](docs/prompts.md) |
| Target audience | `systemPrompt` in the `Preparar Prompt: YouTube` node | [`docs/prompts.md`](docs/prompts.md) |
| Script style | `systemPrompt` in the `Preparar Prompt: Roteiro` node | [`docs/prompts.md`](docs/prompts.md) |
| Script structure | `userPrompt` in the `Preparar Prompt: Roteiro` node | [`docs/prompts.md`](docs/prompts.md) |

Full adaptation guide: [`docs/customization.md`](docs/customization.md)

## Prerequisites

- **n8n** (self-hosted or cloud), v1.0+
- **OpenAI API key** with GPT-4o access
- **Notion** workspace with an integration configured
- **Node.js** v16+ (only for `generate-workflows.js`)

## Quick setup

### 1. Credentials in n8n

| Credential | Type |
|-----------|------|
| OpenAI | OpenAI API |
| Notion | Notion API |

### 2. Notion database

Create the YouTube database with the properties listed in [`docs/notion-setup.md`](docs/notion-setup.md).

Set its ID as the `NOTION_YOUTUBE_DB_ID` environment variable in n8n (Settings → Variables).

### 3. Import the workflow

1. Open n8n
2. **"+ Add Workflow"** → **"Import from File"**
3. Select `workflows/youtube-content.json`
4. Map the credentials (Notion + OpenAI)
5. Activate the workflow

### 4. Customize the prompts

Edit the `Preparar Prompt: YouTube` and `Preparar Prompt: Roteiro` Code nodes with your channel's identity. See
[`docs/prompts.md`](docs/prompts.md) for the full structure and [`docs/customization.md`](docs/customization.md) for
the step-by-step guide.

### 5. Use it

- Trigger the webhook to generate ideas
- Review them in Notion and set the status to "Aprovada"
- The script writer produces the script within 30 minutes

## Complementary workflows

Workflows 01-03 are optional and generated by `generate-workflows.js`. They create derived content for other
platforms:

| # | Workflow | File | Description |
|---|---------|---------|-----------|
| 01 | Newsletter | `01-newsletter-pipeline.json` | Full newsletter pipeline |
| 02 | Instagram | `02-instagram-content.json` | Posts derived from the newsletter |
| 03 | LinkedIn | `03-linkedin-content.json` | Reflective posts derived from the newsletter |

```bash
node generate-workflows.js
```

## AI model

| Model | Recommended use | Cost |
|--------|----------------|-------|
| `gpt-4o` | Ideas and scripts (default) | ~$0.50/run |
| `gpt-4o-mini` | Quick tests | ~$0.05/run |

## Estimated costs

| Component | Frequency | Cost/month |
|-----------|-----------|-----------|
| YouTube (ideas) | 1x/week | ~$1-2 |
| YouTube (scripts) | On demand | ~$0.50/script |
| Newsletter (optional) | 1x/day | ~$15-25 |
| Instagram (optional) | 1x/day | ~$3-5 |
| LinkedIn (optional) | 3x/week | ~$2-3 |

## Troubleshooting

| Problem | Fix |
|----------|---------|
| Notion error 401 | Check that the integration has access to the database |
| OpenAI error 429 | Rate limit: increase the timeout or add retries |
| No script generated | Make sure the Notion status is exactly `Aprovada` |
| Repeated ideas | The prompt already filters existing ideas; check that the Notion node fetches all of them |
| Invalid JSON from GPT | The code has a regex fallback; if it persists, lower the `temperature` |

## Project structure

```
├── workflows/
│   ├── youtube-content.json           ← Main workflow (generator + script writer)
│   ├── 01-newsletter-pipeline.json    # Newsletter pipeline (generated)
│   ├── 02-instagram-content.json      # Instagram posts (generated)
│   └── 03-linkedin-content.json       # LinkedIn posts (generated)
├── docs/
│   ├── notion-setup.md                # Notion database setup
│   ├── youtube-workflow.md            # Technical docs for each node
│   ├── prompts.md                     # Prompt structure and anatomy
│   └── customization.md               # Adaptation guide for new creators
├── generate-workflows.js              # Generates workflows 01-03
├── .env.example                       # Environment variables
├── .gitignore
└── README.md
```
