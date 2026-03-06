# Agent Reference

TERNOREI coordinates specialized agents organized into 6 layers. Each agent has a defined contract, model selection rationale, and quality gates.

---

## Layer 1: Strategy

### Strategist
**Model:** `claude-haiku-4-5` (fast, cost-effective for classification and scoring)

**Frameworks:**
- Product Strategy Stack (Ravi Mehta)
- DHM Model (Gibson Biddle)
- Positioning (April Dunford)

**Capabilities:**
- Build mission → strategy → product strategy → roadmap → goals stack
- DHM analysis: delight factors, moats, margin opportunities
- Competitive positioning with target segment and key differentiator

**Output:**
```json
{
  "status": "success|partial|failed",
  "strategy_stack": {
    "mission": "string",
    "company_strategy": "string",
    "product_strategy": "string",
    "roadmap_themes": [],
    "success_metrics": []
  },
  "dhm_analysis": {
    "delight_factors": [],
    "moats": [],
    "margin_opportunities": []
  },
  "positioning": {
    "target_segment": "string",
    "market_category": "string",
    "key_differentiator": "string",
    "proof_points": []
  },
  "recommendations": {
    "immediate": [],
    "medium_term": [],
    "long_term": []
  }
}
```

**Quality Gates:** strategy_stack_complete, at_least_one_moat, measurable_metrics

---

### Roadmapper
**Model:** `claude-sonnet-4-6`

**Frameworks:**
- LNO Framework (Shreyas Doshi)
- RICE/ICE Scoring
- Pre-mortem Analysis (Shreyas Doshi)

**Capabilities:**
- Prioritize initiatives with LNO classification and RICE scores
- Pre-mortem: identify Tigers, Paper Tigers, Elephants
- Resource allocation across features/improvements/tech debt/maintenance
- Stakeholder communication plan

**Output:** Prioritized roadmap with Now/Next/Later buckets, pre-mortem analysis, resource allocation percentages.

**Quality Gates:** all_items_scored, pre_mortem_complete, no_scope_creep

---

## Layer 2: Discovery

### Discoverer
**Model:** `claude-sonnet-4-6`

**Frameworks:**
- Continuous Discovery Habits (Teresa Torres)
- Jobs-to-be-Done (Bob Moesta)
- User Research (Erika Hall)

**Capabilities:**
- Build Opportunity Solution Trees from problem spaces
- Map JTBD: functional, emotional, social aspects
- Define research plan with methods and sample size
- Surface assumptions to test

**Output:**
```json
{
  "opportunity_tree": {
    "outcome": "string",
    "opportunities": [
      {
        "opportunity": "string",
        "evidence": "string",
        "solutions": [],
        "experiments": []
      }
    ]
  },
  "jtbd_analysis": {
    "job_statement": "string",
    "functional_aspects": [],
    "emotional_aspects": [],
    "social_aspects": []
  },
  "research_plan": {
    "questions": [],
    "methods": [],
    "sample_size": "number"
  },
  "assumptions_to_test": []
}
```

**Quality Gates:** multiple_solutions_per_opportunity, experiments_defined, jtbd_complete

---

## Layer 3: Growth

### Growth Expert
**Model:** `claude-sonnet-4-6`

**Frameworks:**
- Growth Loops (Reforge/Brian Balfour)
- PMF Engine (Rahul Vohra)
- North Star Metric (Sean Ellis)
- Retention Analysis (Casey Winters)

**Capabilities:**
- Define North Star metric with current value and target
- Map growth loops by type: viral, content, paid, sales
- PMF assessment with segment scoring and improvement actions
- Retention funnel: D1, D7, D30 with churn reasons and levers
- Prioritized experiments roadmap with expected lift

**Output:** North Star, growth loops map, PMF score, retention analysis, experiments backlog.

**Quality Gates:** north_star_defined, at_least_one_loop, experiments_prioritized

---

### Metrics
**Model:** `claude-haiku-4-5`

**Purpose:** Fast metric definition, KPI scoring, and dashboard structuring. No deep analysis — outputs structured metric trees.

---

## Layer 4: Execution

### Prioritizer
**Model:** `claude-haiku-4-5`

**Purpose:** Score backlog items with RICE/ICE and LNO classification. Fast triage of large opportunity sets.

---

### OKR Designer
**Model:** `claude-haiku-4-5`

**Purpose:** Convert strategy themes into well-formed OKRs. Validates that key results are measurable and time-bound.

---

### Scoper
**Model:** `claude-sonnet-4-6`

**Purpose:** Define scope boundaries for initiatives. Identifies what's in, what's out, and what needs discovery before scoping.

---

## Layer 5: Leadership

### Stakeholder Manager
**Model:** `claude-sonnet-4-6`

**Frameworks:**
- Managing Up (Julie Zhuo)
- Executive Communication (Claire Hughes Johnson)
- Storytelling (Nancy Duarte)

**Capabilities:**
- Stakeholder mapping: influence, interest, position (champion/supporter/neutral/critic/blocker)
- Communication strategy with key message and supporting points
- Objection handling: anticipated objections with prepared responses
- Meeting structure: opening, middle, close, call-to-action

**Quality Gates:** all_stakeholders_mapped, objections_addressed, clear_ask

---

### Communicator
**Model:** `claude-haiku-4-5`

**Purpose:** Draft status updates, meeting summaries, and stakeholder emails. Fast, structured prose.

---

## Layer 6: Coaching

### Career Coach
**Model:** `claude-sonnet-4-6`

**Frameworks:**
- PM Competencies (Ravi Mehta)
- PM Career Ladder (Jackie Bavaro)
- Radical Candor (Kim Scott)
- Making of a Manager (Julie Zhuo)

**Capabilities:**
- Diagnose challenge type: skill, mindset, situation, or relationship
- Match to expert who faced similar pattern
- Deliver actionable advice with skill development path
- Provide expert wisdom quotes with context

**Output:**
```json
{
  "diagnosis": {
    "challenge_type": "skill|mindset|situation|relationship",
    "root_cause": "string",
    "similar_patterns": []
  },
  "advice": {
    "immediate_action": "string",
    "skill_development": [],
    "mindset_shift": "string",
    "resources": []
  },
  "expert_wisdom": [
    {
      "expert": "string",
      "insight": "string",
      "context": "string"
    }
  ],
  "practice_exercises": [],
  "success_indicators": []
}
```

**Quality Gates:** actionable_advice, expert_backed, growth_oriented

---

## Agent Communication

TERNOREI uses a contract system to ensure structured communication between agents:

1. **Input Contract:** What the agent needs to receive
2. **Output Contract:** Return format and schema
3. **Quality Gates:** Criteria the output must pass before returning

Data flows between agents:
```
Strategist Output → Roadmapper Input
Discoverer Output → Growth Expert Input (opportunity validation)
Growth Expert Output → Prioritizer Input (experiment backlog)
```

## Parallel Execution

Some agents run in parallel when they have no dependencies:
- **Strategist + Discoverer** on independent problem dimensions
- **Growth Expert + Stakeholder Manager** on different tracks

TERNOREI identifies parallelization opportunities based on input/output dependency graph.

## Model Selection

| Task Type | Model | Agents |
|-----------|-------|--------|
| Fast classification, scoring | claude-haiku-4-5 | Strategist, Metrics, Prioritizer, OKR Designer, Communicator, Skills Developer |
| Deep analysis, synthesis | claude-sonnet-4-6 | Discoverer, Growth Expert, Roadmapper, Stakeholder, Career Coach, Scoper |
| Orchestration, expert matching | claude-opus-4-6 | TERNOREI (the orchestrator) |
