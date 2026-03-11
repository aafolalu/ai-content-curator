# AI Content Curator

## What It Does

The AI Content Curator automatically generates professional thought leadership content for LinkedIn and internal newsletters by scanning AI news sources and identifying trending topics relevant to your industry.

**In simple terms:** It reads the latest AI news, finds what's trending, and writes polished content for you.

---

## Business Value

| Challenge | Solution |
|-----------|----------|
| Staying current with AI developments is time-consuming | Automatically monitors 25+ trusted sources daily |
| Writing engaging LinkedIn posts takes hours | Generates ready-to-publish posts in minutes |
| Newsletter content requires research and synthesis | Produces concise, well-cited summaries |
| Consistency in posting is difficult to maintain | Enables regular, scheduled content production |
| Risk of missing important industry developments | Keyword filtering ensures relevant topics surface |

---

## How It Works

```
┌─────────────────────────────────────────────────────────────────────┐
│                         AI CONTENT CURATOR                          │
└─────────────────────────────────────────────────────────────────────┘

    ┌──────────────┐
    │   INPUTS     │
    └──────┬───────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────────┐
│  1. RSS FEEDS (25+ sources) with PRIORITY RANKING                   │
│     • Priority 1: Google AI, Berkeley AI, arXiv, NVIDIA, Hugging Face│
│     • Priority 2: MIT Tech Review, TechCrunch, WIRED, VentureBeat   │
│     • Priority 3: NYT Tech, BBC Tech, Washington Post               │
└─────────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────────┐
│  2. KEYWORD FILTERING                                               │
│     Keeps articles about: AI, LLMs, GPT, Claude, safety,            │
│     governance, regulation, agents, enterprise adoption, etc.       │
└─────────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────────┐
│  3. SMART TOPIC SELECTION                                           │
│     • Auto-detects trending topic with best coverage                │
│     • OR validates your specified topic                             │
│     • Falls back to trending if your topic lacks coverage           │
└─────────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────────┐
│  4. ARTICLE CURATION (Priority-Weighted)                            │
│     Selects 5-10 best articles based on:                            │
│     • Source priority (1 > 2 > 3)                                   │
│     • Specificity & evidence                                        │
│     • Fresh perspectives                                            │
│     • Relevance to topic                                            │
│     • Recency                                                       │
└─────────────────────────────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────────┐
│  5. CONTENT GENERATION (GPT)                                        │
│     Creates two outputs tailored for different audiences            │
│     Using config-driven prompts for tone, audience, compliance      │
└─────────────────────────────────────────────────────────────────────┘
           │
           ▼
    ┌──────────────┐
    │   OUTPUTS    │
    └──────┬───────┘
           │
           ├────────────────────────────────────────┐
           ▼                                        ▼
┌─────────────────────────────┐    ┌─────────────────────────────────┐
│   LINKEDIN POST             │    │   NEWSLETTER ARTICLE            │
│                             │    │                                 │
│   • 1,300-1,600 characters  │    │   • 200-300 words               │
│   • Scroll-stopping hook    │    │   • Section header              │
│   • Personal voice ("I")    │    │   • Professional tone           │
│   • Specific evidence       │    │   • Key takeaways               │
│   • Engagement question     │    │   • Source citations            │
│   • 3-5 hashtags            │    │   • Scannable format            │
│   • Compliance-aligned      │    │   • Compliance-aligned          │
└─────────────────────────────┘    └─────────────────────────────────┘
```

---

## User Inputs

### Required
| Input | Description | Example |
|-------|-------------|---------|
| OpenAI API Key | Authentication for GPT | Set in `.env` file |

### Configurable (via Notebook or CLI)
| Input | Description | Default |
|-------|-------------|---------|
| Topic | Specific topic to write about | Auto-detected |
| Days Back | How far back to search for articles | 7 days |
| Config File | Path to config.yaml | config.yaml |
| Dry Run | Show cost estimate only | False |

### Notebook Settings (Cell 2)
```python
# --- USER SETTINGS (CHANGE THESE FOR NOTEBOOK RUNS) ---
notebook_topic = "Copilot and LLM Adoption in Enterprise"
notebook_days = "10"
notebook_config = "config.yaml"
is_dry_run = False
```

### CLI Usage
```bash
python ai_content_curator.py                           # Auto-detect topic
python ai_content_curator.py --topic "AI Safety"       # Specific topic
python ai_content_curator.py --topic "AI Agents" -d 14 # 14 days back
python ai_content_curator.py --dry-run                 # Cost estimate only
python ai_content_curator.py -c my_config.yaml         # Custom config
```

---

## Outputs

### Files Generated
```
content_output/
├── content_20250202_143022.json        # Full data archive
├── linkedin_post_20250202_143022.md    # LinkedIn post with sources
└── newsletter_20250202_143022.md       # Newsletter article with references
```

### LinkedIn Post Characteristics
- **Length:** 1,300-1,600 characters (optimal for LinkedIn)
- **Hook:** Provocative question, surprising stat, or bold claim
- **Voice:** Personal, uses "I" and "we", takes a definite stance
- **Evidence:** Cites specific sources with links (prioritises high-priority sources)
- **Engagement:** Ends with genuine, specific question
- **Compliance:** Includes disclaimer when appropriate
- **Hashtags:** 3-5 relevant, well-chosen tags

### Newsletter Article Characteristics
- **Length:** 200-300 words (one section of broader newsletter)
- **Format:** Markdown with headers, bold text, bullets
- **Tone:** Professional, accessible to technical and non-technical readers
- **Focus:** Why this matters to forensic/risk/compliance practice
- **Citations:** Hyperlinked source references

---

## Source Priority System

Articles are ranked by source credibility:

| Priority | Description | Examples |
|----------|-------------|----------|
| **1** | Primary sources (research labs, official blogs) | Google AI, arXiv, NVIDIA, Hugging Face |
| **2** | Quality journalism (established tech media) | MIT Tech Review, TechCrunch, WIRED |
| **3** | General news (broad coverage) | NYT Tech, BBC Tech |

Higher priority sources are favoured when selecting articles to cite.

---

## Config-Driven Prompts

All content generation settings are customisable in `config.yaml`:

```yaml
prompts:
  tone: "Enthusiastic tech storyteller - energetic, professional, with light humour"
  voice_guidelines:
    - "Lead with genuine excitement about developments"
    - "Include light-hearted observations or analogies where natural"
    - "Acknowledge risks honestly but maintain optimistic framing"
    - "Tell a story, not a report"
    - "Be memorable - one vivid example beats three generic points"
  
  target_audience: "Risk, internal audit, legal decision-makers"
  industries:
    - "Private equity"
    - "Healthcare"
    - "Manufacturing"
    - "Energy"
  
  linkedin:
    length: "1,300-1,600 characters"
    structure:
      - "Hook: Surprising fact, bold claim, or intriguing question"
      - "Story: What's happening and why it's fascinating"
      - "Twist: Counter-intuitive insight or honest risk acknowledgment"
      - "Takeaway: What this means (optimistic but grounded)"
    hashtags:
      - "#AIGovernance"
      - "#RiskManagement"
    
  newsletter:
    length: "200-300 words"
    section_header: "AI Update"
    
  compliance:
    disclaimer: "Views are my own and do not necessarily represent EY."
    guidelines:
      - "Never provide professional advice"
      - "Acknowledge risks honestly - no blind hype"
```

---

## LLM Architecture & System Prompts

### Overview

The system makes **4-5 GPT API calls** per run, each with a specific purpose and tailored system prompt:

```
┌─────────────────────────────────────────────────────────────────────┐
│                      LLM CALL ARCHITECTURE                          │
└─────────────────────────────────────────────────────────────────────┘

     ┌──────────────────┐
     │  COLLECTED       │
     │  ARTICLES        │
     │  (from RSS)      │
     └────────┬─────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────────────┐
│  LLM CALL 1: TOPIC VALIDATION (if user topic provided)              │
│  ─────────────────────────────────────────────────────              │
│  Purpose: Check if user's topic has sufficient article coverage     │
│                                                                     │
│  System: "You are an AI content analyst evaluating topic coverage   │
│           and LinkedIn engagement potential."                       │
│                                                                     │
│  Input:  User topic + all article summaries (JSON)                  │
│  Output: RELEVANT_COUNT, ENGAGEMENT_SCORE, RECOMMENDATION           │
│                                                                     │
│  Tokens: ~7,000 input, ~400 output                                  │
└─────────────────────────────────────────────────────────────────────┘
              │
              ▼ (if topic insufficient or no topic provided)
┌─────────────────────────────────────────────────────────────────────┐
│  LLM CALL 2: TOPIC DETECTION                                        │
│  ─────────────────────────────────────────────────────              │
│  Purpose: Auto-detect most compelling trending topic                │
│                                                                     │
│  System: "You are an expert AI industry analyst and LinkedIn        │
│           content strategist identifying topics with scroll-        │
│           stopping potential."                                      │
│                                                                     │
│  Input:  All article summaries (JSON)                               │
│  Output: TOPIC, RATIONALE, HOOK_EXAMPLES                            │
│                                                                     │
│  Tokens: ~7,500 input, ~400 output                                  │
└─────────────────────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────────────┐
│  LLM CALL 3: ARTICLE SELECTION                                      │
│  ─────────────────────────────────────────────────────              │
│  Purpose: Select 5-10 best articles for the chosen topic            │
│                                                                     │
│  System: "You are an expert content curator selecting high-quality  │
│           sources that enable scroll-stopping LinkedIn thought      │
│           leadership."                                              │
│                                                                     │
│  Input:  Topic + all article summaries (JSON)                       │
│  Output: SELECTED_INDICES, RATIONALE, SUGGESTED_HOOKS               │
│                                                                     │
│  Selection Criteria:                                                │
│    1. Specificity & evidence (concrete data, examples)              │
│    2. Fresh perspectives (contrarian, counter-intuitive)            │
│    3. Relevance to topic + priority ranking                         │
│    4. Storytelling support                                          │
│    5. Recency                                                       │
│                                                                     │
│  Tokens: ~7,000 input, ~500 output                                  │
└─────────────────────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────────────┐
│  LLM CALL 4: LINKEDIN POST GENERATION                               │
│  ─────────────────────────────────────────────────────              │
│  Purpose: Generate engaging LinkedIn thought leadership post        │
│                                                                     │
│  System: "You are an enthusiastic tech storyteller creating         │
│           engaging LinkedIn content. You blend excitement about     │
│           AI developments with honest risk acknowledgment. Your     │
│           writing is energetic and professional with occasional     │
│           light humour. You tell stories, not reports."             │
│                                                                     │
│  Input:  Topic + selected articles (full text excerpts)             │
│                                                                     │
│  Prompt Structure:                                                  │
│    • Target audience & industries                                   │
│    • Tone (from config)                                             │
│    • Voice guidelines (from config)                                 │
│    • Storytelling techniques                                        │
│    • Structure requirements                                         │
│    • Compliance guidelines                                          │
│                                                                     │
│  Output: Complete LinkedIn post (1,300-1,600 chars)                 │
│                                                                     │
│  Tokens: ~3,000 input, ~1,000 output                                │
└─────────────────────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────────────┐
│  LLM CALL 5: NEWSLETTER GENERATION                                  │
│  ─────────────────────────────────────────────────────              │
│  Purpose: Generate AI section for internal newsletter               │
│                                                                     │
│  System: "You are an enthusiastic newsletter writer creating the    │
│           AI section for internal communications. You blend         │
│           excitement about developments with honest risk            │
│           acknowledgment. Your writing is energetic and             │
│           professional."                                            │
│                                                                     │
│  Input:  Topic + selected articles (full text excerpts)             │
│                                                                     │
│  Prompt Structure:                                                  │
│    • Target audience & industries                                   │
│    • Section header (from config)                                   │
│    • Tone & storytelling guidelines                                 │
│    • Structure requirements                                         │
│    • Compliance guidelines                                          │
│                                                                     │
│  Output: Newsletter section (200-300 words, Markdown)               │
│                                                                     │
│  Tokens: ~4,000 input, ~1,200 output                                │
└─────────────────────────────────────────────────────────────────────┘
```

### System Prompt Design Principles

| Principle | Implementation |
|-----------|----------------|
| **Role definition** | Each call has a specific persona (analyst, curator, storyteller) |
| **Tone injection** | System prompt sets energy level; user prompt provides specifics |
| **Config-driven** | Tone, audience, guidelines pulled from `config.yaml` |
| **Structured output** | Clear format requirements (TOPIC:, RATIONALE:, etc.) |
| **Guardrails** | Compliance guidelines embedded in every content generation call |

### Prompt Composition

Each content generation prompt is built dynamically from config:

```python
# Example: LinkedIn prompt composition
prompts = ContentConfig.PROMPTS()

voice_guidelines = "\n• ".join(prompts.get('voice_guidelines', []))
linkedin_structure = "\n• ".join(prompts['linkedin'].get('structure', []))
compliance_guidelines = "\n• ".join(prompts['compliance'].get('guidelines', []))

prompt = f"""
TONE: {prompts.get('tone')}

VOICE & STORYTELLING:
• {voice_guidelines}

STRUCTURE:
• {linkedin_structure}

COMPLIANCE:
• {compliance_guidelines}
"""
```

### Token Budget Per Run

| Call | Input Tokens | Output Tokens | Estimated Cost (gpt-5.2) |
|------|--------------|---------------|--------------------------|
| Topic Validation | ~7,000 | ~400 | $0.13 |
| Topic Detection | ~7,500 | ~400 | $0.14 |
| Article Selection | ~7,000 | ~500 | $0.14 |
| LinkedIn Post | ~3,000 | ~1,000 | $0.11 |
| Newsletter | ~4,000 | ~1,200 | $0.13 |
| **TOTAL** | **~28,500** | **~3,500** | **~$0.65** |

### Temperature Settings

| Call | Temperature | Rationale |
|------|-------------|-----------|
| Topic Validation | 0.3 | Consistent analysis |
| Topic Detection | 0.3 | Balanced creativity + consistency |
| Article Selection | 0.3 | Reliable curation |
| LinkedIn Post | 0.3 | Creative but controlled |
| Newsletter | 0.3 | Professional consistency |

*Note: Temperature is configurable in `config.yaml` under `gpt.temperature`*

---

## Content Generation Brand Voice

### Current Tone Profile

| Attribute | Setting |
|-----------|---------|
| **Energy** | Enthusiastic, energetic |
| **Formality** | Professional (not casual) |
| **Humour** | Light-hearted observations where natural |
| **Risk stance** | Acknowledge honestly, maintain optimism |
| **Storytelling** | Tell stories, not reports |
| **Memorability** | One vivid example beats three generic points |

### Storytelling Techniques (LinkedIn)

The system prompts guide GPT to:

1. **Open with surprise** - Make readers stop scrolling
2. **Build tension** - "Here's what nobody's talking about..."
3. **Include a twist** - Counter-intuitive insight
4. **Use specifics** - Numbers and examples over vague claims
5. **Add light humour** - Analogies where natural (don't force)
6. **Acknowledge risks** - Builds credibility
7. **End optimistically** - Grounded but positive

### Example Output Difference

**Old tone (measured, professional):**
> AI governance isn't a compliance problem. It's a survival problem.
> 
> What I'm seeing across risk assessments: organisations rushing to deploy AI without basic guardrails...

**New tone (enthusiastic storyteller):**
> Three months ago, most boards couldn't spell "LLM." Now they're approving million-dollar AI budgets over lunch.
> 
> The speed is genuinely exciting - and slightly terrifying. Here's the twist nobody's talking about...

---

## Cost Transparency

The system provides cost estimates before making API calls:

### Pricing (per 1M tokens)

| Model | Input | Output |
|-------|-------|--------|
| gpt-5.2 | $15.00 | $60.00 |
| gpt-5 | $10.00 | $40.00 |
| gpt-4o | $2.50 | $10.00 |
| gpt-4o-mini | $0.15 | $0.60 |

### Example Cost Estimate
```
💰 PIPELINE COST ESTIMATE
======================================================================
Model: gpt-5.2
Articles: 45

Breakdown by step:
  • Topic Validation           7,250 in +   400 out = $0.13
  • Topic Detection            7,550 in +   400 out = $0.14
  • Article Selection          7,350 in +   500 out = $0.14
  • LinkedIn Post              3,000 in + 1,000 out = $0.10
  • Newsletter Article         4,000 in + 1,200 out = $0.13

  TOTAL: ~$0.64 per run
  Weekly (52x):   ~$33/year
======================================================================
```

---

## Cell Structure

| Cell | Name | Description |
|------|------|-------------|
| 1 | Imports and Dependencies | Load all required packages |
| 2 | Initialisation & Arguments | **Notebook/CLI argument handling** |
| 3 | Configuration Loading | Load config.yaml, ContentConfig class |
| 4 | Data Classes | ArticleData, ContentOutput definitions |
| 5 | Article Content Fetching | newspaper4k + trafilatura extraction |
| 6 | Date and Content Filtering | Recency, keyword, deduplication utilities |
| 7 | Article Collection Logic | RSS feed processing with priority |
| 8 | GPT-Powered Content Generation | Topic detection, article selection, prompts |
| 9 | Output and Saving Functions | JSON and Markdown file generation |
| 10 | Main Pipeline | Orchestrates all steps |
| 11 | RSS Feed Statistics | Optional analysis of collected articles |

---

## Compliance & Guardrails

The system is designed with Code of Conduct alignment:

| Guardrail | Implementation |
|-----------|----------------|
| No professional advice | Prompts explicitly prohibit advisory language |
| No client-hinting | Content avoids salesy or promotional tone |
| Personal views disclaimer | Configurable disclaimer text |
| Factual accuracy | Cites specific sources with dates |
| UK English | All content uses British spelling |
| No hype/speculation | Prompts enforce factual, evidence-based writing |

---

## Typical Workflow

1. **Configure Settings**
   - Edit `config.yaml` for sources, keywords, prompts
   - Or set notebook variables in Cell 2

2. **Run Pipeline**
   - Notebook: Execute all cells or call `main()`
   - CLI: `python ai_content_curator.py --topic "Your Topic"`

3. **Review Cost Estimate**
   - See token counts and estimated cost
   - Use `--dry-run` to check without API calls

4. **Content Generation**
   - System identifies trending topic (or validates your topic)
   - Selects best 5-10 supporting articles (priority-weighted)
   - Generates LinkedIn post and newsletter article

5. **Human Review**
   - Review generated content in output folder
   - Make any desired edits
   - Publish to LinkedIn / include in newsletter

---

## Summary

| Aspect | Details |
|--------|---------|
| **Time saved** | 2-4 hours per content piece |
| **Sources monitored** | 25+ RSS feeds (priority-ranked) |
| **Content produced** | LinkedIn post + newsletter article |
| **Cost per run** | ~$0.50-1.00 (gpt-5.2), ~$0.10 (gpt-4o) |
| **Compliance** | Code of Conduct aligned, configurable |
| **Customisation** | Topic, model, tone, audience, hashtags all configurable |
| **Modes** | Notebook (Cell 2 settings) or CLI arguments |
