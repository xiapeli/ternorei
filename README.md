# TERNOREI — Product Mastery Orchestrator

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blue)](https://github.com/anthropics/claude-code)
[![Powered by Lenny's](https://img.shields.io/badge/Powered%20by-299%20Lenny's%20Transcripts-orange)](https://www.lennyspodcast.com/)
[![Version](https://img.shields.io/badge/version-2.0.0-green)](CHANGELOG.md)

```
████████╗███████╗██████╗ ███╗   ██╗ ██████╗ ██████╗ ███████╗██╗
╚══██╔══╝██╔════╝██╔══██╗████╗  ██║██╔═══██╗██╔══██╗██╔════╝██║
   ██║   █████╗  ██████╔╝██╔██╗ ██║██║   ██║██████╔╝█████╗  ██║
   ██║   ██╔══╝  ██╔══██╗██║╚██╗██║██║   ██║██╔══██╗██╔══╝  ██║
   ██║   ███████╗██║  ██║██║ ╚████║╚██████╔╝██║  ██║███████╗██║
   ╚═╝   ╚══════╝╚═╝  ╚═╝╚═╝  ╚═══╝ ╚═════╝ ╚═╝  ╚═╝╚══════╝╚═╝

   "The idea is just the start. The real work is discovering the solution."
                                                       — Marty Cagan
```

---

## The Origin

**TERNOREI is named in honor of [Terno Rei](https://open.spotify.com/artist/7eBqSVxrzFZCQLpWuGITMm)**, a Brazilian indie band from São Paulo. Their music — delicate, honest, precise — was the soundtrack to a decision to start building again in 2026.

Just as Terno Rei distills raw emotion into refined songs, TERNOREI distills the voices of 299 world-class product leaders into clear, actionable decisions.

*Building great products requires the same courage as making great art: knowing what to cut, what to amplify, and when to ship.*

---

## What is TERNOREI?

TERNOREI is a multi-agent orchestrator specialized in Product Management that synthesizes collective knowledge from 299 interviews on Lenny's Podcast — the world's leading product podcast.

Unlike generic AI assistants, TERNOREI applies **proven frameworks** and cites **real expert wisdom** from people like Marty Cagan, Shreyas Doshi, Julie Zhuo, Gibson Biddle, Elena Verna, and hundreds of other product leaders from Stripe, Meta, Netflix, Airbnb, Figma, and Linear.

**Core principle:** You don't get opinions. You get frameworks, applied rigorously, backed by expert evidence.

---

## Installation

```bash
# Copy to your Claude Code commands directory
cp ternorei.md ~/.claude/commands/

# Verify installation
/ternorei help
```

---

## Commands

| Command | Description |
|---------|-------------|
| `/ternorei strategy <context>` | Build a complete product strategy |
| `/ternorei discovery <problem>` | Run structured product discovery |
| `/ternorei growth <context>` | Analyze and optimize growth |
| `/ternorei roadmap <opportunities>` | Create a prioritized roadmap |
| `/ternorei metrics <context>` | Define metrics and KPIs |
| `/ternorei coaching <challenge>` | Personalized PM coaching |
| `/ternorei analyze <product>` | Analyze an existing product |
| `/ternorei debug <problem>` | Debug a product problem |

---

## Examples

### Product Strategy
```bash
/ternorei strategy "B2B SaaS analytics tool competing with Amplitude"
```

### Product Discovery
```bash
/ternorei discovery "Users churn after 30 days — why?"
```

### Growth Analysis
```bash
/ternorei growth "Fitness app, 100k MAU, D7 retention at 15%"
```

### PM Coaching
```bash
/ternorei coaching "How do I influence senior stakeholders who push for specific features?"
```

### Pre-mortem Before Launch
```bash
/ternorei debug "We're launching in 2 weeks and I'm not confident — what could go wrong?"
```

---

## Integrated Frameworks

### Strategy
- **Product Strategy Stack** (Ravi Mehta) — Mission → Strategy → Product Strategy → Roadmap → Goals
- **DHM Model** (Gibson Biddle) — Delight, Hard-to-copy, Margin-enhancing
- **Positioning** (April Dunford) — Obviously Awesome framework

### Discovery
- **Continuous Discovery** (Teresa Torres) — Opportunity Solution Trees
- **Jobs-to-be-Done** (Bob Moesta) — Functional, emotional, social aspects
- **Empowered Teams** (Marty Cagan) — Feature teams vs. Product teams

### Growth
- **PMF Engine** (Rahul Vohra) — 40% very disappointed threshold
- **Growth Loops** (Reforge/Brian Balfour) — Viral, content, paid, sales
- **Four Fits** (Brian Balfour) — Market-Product, Product-Channel, Channel-Model, Model-Market

### Prioritization
- **LNO Framework** (Shreyas Doshi) — Leverage, Neutral, Overhead
- **Pre-mortem** (Shreyas Doshi) — Tigers, Paper Tigers, Elephants
- **RICE / ICE Scoring**

### Leadership
- **Making of a Manager** (Julie Zhuo)
- **Radical Candor** (Kim Scott)
- **Scaling People** (Claire Hughes Johnson)

---

## Expert Knowledge Base

TERNOREI synthesizes 299 transcripts from Lenny's Podcast. Key experts:

| Domain | Experts |
|--------|---------|
| Strategy & Vision | Marty Cagan, Gibson Biddle, Shreyas Doshi, Ravi Mehta |
| Growth & Metrics | Sean Ellis, Elena Verna, Casey Winters, Brian Balfour |
| Discovery & UX | Teresa Torres, Julie Zhuo, Bob Moesta, Erika Hall |
| Startups & PMF | Rahul Vohra, Eric Ries, Nikita Bier, Dylan Field |
| Pricing | Madhavan Ramanujam, Patrick Campbell, April Dunford |
| Leadership | Claire Hughes Johnson, Kim Scott, Will Larson |

Full list of 299 experts in [ternorei.md](ternorei.md#appendix).

---

## Architecture

```
TERNOREI (claude-opus-4-6)
    │
    ├── Layer 1: Strategy
    │   ├── Strategist (claude-haiku-4-5)
    │   └── Roadmapper (claude-sonnet-4-6)
    │
    ├── Layer 2: Discovery
    │   ├── Discoverer (claude-sonnet-4-6)
    │   ├── User Researcher (claude-sonnet-4-6)
    │   └── Prototyper (claude-haiku-4-5)
    │
    ├── Layer 3: Growth
    │   ├── Growth Expert (claude-sonnet-4-6)
    │   ├── Metrics (claude-haiku-4-5)
    │   └── Experimenter (claude-sonnet-4-6)
    │
    ├── Layer 4: Execution
    │   ├── Prioritizer (claude-haiku-4-5)
    │   ├── OKR Designer (claude-haiku-4-5)
    │   └── Scoper (claude-sonnet-4-6)
    │
    ├── Layer 5: Leadership
    │   ├── Stakeholder Manager (claude-sonnet-4-6)
    │   ├── Communicator (claude-haiku-4-5)
    │   └── Team Builder (claude-sonnet-4-6)
    │
    └── Layer 6: Coaching
        ├── Career Coach (claude-sonnet-4-6)
        ├── Skills Developer (claude-haiku-4-5)
        └── Interview Prep (claude-sonnet-4-6)
```

**Model selection rationale:**
- `claude-haiku-4-5` — Fast tasks: quick analysis, scoring, categorization
- `claude-sonnet-4-6` — Complex tasks: deep discovery, growth loops, stakeholder maps
- `claude-opus-4-6` — Orchestration: synthesis, strategic decisions, expert matching

---

## What Makes TERNOREI Different

| Feature | Generic AI | TERNOREI |
|---------|-----------|----------|
| Source of wisdom | Training data | 299 named expert transcripts |
| Response style | Opinion-based | Framework-first |
| Citations | None | Expert + framework named for each insight |
| Outputs | Prose | Structured JSON with quality gates |
| Validation | None | Quality gates on every output |
| Agent coordination | Single model | 6-layer multi-agent orchestration |

---

## PRD Loop Mode

For autonomous, long-running product work, use the PRD loop:

```bash
# Create your prd.json (see prd-loop/prd.json.example)
cp prd-loop/prd.json.example prd-loop/prd.json

# Edit prd.json with your user stories
# Then run the loop (up to 10 iterations by default)
./prd-loop/ternorei-loop.sh

# Or specify max iterations
./prd-loop/ternorei-loop.sh 5
```

See [prd-loop/](prd-loop/) for full documentation.

---

## Documentation

- [docs/frameworks.md](docs/frameworks.md) — Deep dive into all 10 integrated frameworks
- [docs/agents.md](docs/agents.md) — Agent reference with contracts and schemas
- [CONTRIBUTING.md](CONTRIBUTING.md) — How to contribute
- [CHANGELOG.md](CHANGELOG.md) — Version history

---

## Contributing

Contributions welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

MIT — see [LICENSE](LICENSE).

---

*"The idea is just the start. The real work is discovering the solution." — Marty Cagan*

*Named for [Terno Rei](https://open.spotify.com/artist/7eBqSVxrzFZCQLpWuGITMm) — the music that made building feel like art again.*
