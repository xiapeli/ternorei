# Contributing to TERNOREI

Thank you for your interest in contributing to TERNOREI. This document provides guidelines for contributing to the project.

## How to Contribute

### Reporting Issues

- Use GitHub Issues to report bugs or suggest features
- Include clear steps to reproduce for bugs
- Describe expected vs. actual behavior

### Submitting Changes

1. **Fork** the repository
2. **Create a branch** from `main`: `git checkout -b feature/your-feature`
3. **Make your changes** following the guidelines below
4. **Test** your changes with Claude Code (run `/ternorei help` to verify the skill loads)
5. **Commit** with a clear message: `feat: add new framework for X`
6. **Push** to your fork and open a **Pull Request**

### Commit Message Format

```
<type>: <description>

<optional body>
```

Types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`

---

## What You Can Contribute

### New Expert Knowledge

Add a new expert by:

1. Adding them to the appropriate section in `ternorei.md` under `BASE DE CONHECIMENTO`
2. Including their key frameworks and insights
3. Adding a quote under `SABEDORIA DOS EXPERTS` if they have a standout insight
4. Updating the expert count in the file header if the total changes

### New Frameworks

Add a new framework by:

1. Defining it in `ternorei.md` under `FRAMEWORKS INTEGRADOS` with a YAML schema
2. Documenting it in detail in `docs/frameworks.md`
3. Referencing it in the appropriate agent contract

### New Agents

Add a new specialist agent by:

1. Defining a JSON contract in `ternorei.md` under `CONTRATOS DE AGENTES`
2. Specifying: agent name, model, role, frameworks, input/output contracts, quality gates
3. Documenting the agent in `docs/agents.md`

Example contract structure:
```json
{
  "agent": "your-agent",
  "model": "claude-haiku-4-5",
  "role": "Description of the agent's expertise",
  "frameworks": ["Framework Name (Author)"],
  "input_contract": {
    "required": ["field1"],
    "optional": ["field2"]
  },
  "output_contract": {
    "format": "json",
    "schema": {}
  },
  "quality_gates": {
    "gate_name": true
  }
}
```

### Improved Contracts

- Tighter output schemas for existing agents
- Better quality gate definitions
- More precise expert matching logic

### Documentation

- Clearer framework explanations in `docs/frameworks.md`
- New usage examples
- Translations (keep English/Portuguese as primary)

---

## Guidelines

- Keep `ternorei.md` as the single source of truth for the skill
- All agent contracts must include `quality_gates`
- Every framework must cite its source expert
- Document new additions in both `ternorei.md` and the appropriate `docs/` file
- Use English for code and documentation; Portuguese is acceptable in comments
- Keep the expert-first, framework-first philosophy — no generic opinions

## Philosophy

TERNOREI's value comes from grounding every output in named expertise and proven frameworks. When adding content, always ask:

- *Which expert said this?*
- *Which framework applies?*
- *What are the quality gates?*

## Questions?

Open an issue or start a discussion. We are happy to help.
