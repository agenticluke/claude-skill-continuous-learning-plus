# claude-skill-continuous-learning-plus

![hero](assets/hero.png)

[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE) [![Claude Code](https://img.shields.io/badge/works_with-Claude_Code-orange)](https://docs.anthropic.com/en/docs/claude-code) [![Skill](https://img.shields.io/badge/skill-v1.0-blue)](SKILL.md) [![GitHub stars](https://img.shields.io/github/stars/your-org/claude-skill-continuous-learning-plus?color=orange)](https://github.com/your-org/claude-skill-continuous-learning-plus/stargazers)

> **Built on [affaan-m/ECC](https://github.com/affaan-m/ECC)** by @affaan-m (238,988 stars, MIT). All credit for the original idea to them. This fork improves and repackages it; upstream license preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).

**A safe historical reference skill that prevents deprecated continuous-learning v1 from being installed or recommended, and redirects every relevant request to `continuous-learning-v2`.**

For Claude Code users maintaining older skill installations, migration guides, or project policies that need an explicit v1 boundary.

## 🧠 Why

The old v1 design evaluated a session only at the end through a `Stop` hook.

That can lose tool-level context, mix unrelated decisions, and create global knowledge pollution.

This package makes the deprecation operational: do not invoke, install, modify, or recommend v1 for continuous learning.

It keeps the historical configuration documented so existing installations can be audited safely.

## ⚡ Install

```bash
mkdir -p ~/.claude/skills/continuous-learning-plus && curl -fsSL https://raw.githubusercontent.com/your-org/claude-skill-continuous-learning-plus/main/SKILL.md -o ~/.claude/skills/continuous-learning-plus/SKILL.md
```

## 🚀 Usage

Ask Claude Code for continuous learning in a project:

```text
Configura aprendizaje continuo para este proyecto.
```

Expected behavior:

```text
Usar continuous-learning-v2.
No añadir un hook Stop de v1.
```

The skill redirects requests involving session learning, pattern extraction, observation hooks, learned-knowledge review, promotion, and modern learning alternatives to `continuous-learning-v2`.

## 🔒 Historical safeguards

v1 remains reference-only. Its historical flow checked session length, looked for reusable patterns, filtered weak evidence, and could propose learned skills under `~/.claude/skills/learned/`.

Before retaining any legacy v1 hook, verify that:

- The referenced script exists and only reads data provided by its environment.
- No skill is overwritten without explicit human approval.
- Secrets, personal data, and sensitive content are excluded.
- A single occurrence is not treated as reusable knowledge.
- Project-specific knowledge does not automatically become global.

For the current design, see `docs/continuous-learning-v2-spec.md`.

## 🛠️ What we changed vs upstream

- Refuerza la obsolescencia: prohíbe explícitamente invocar, instalar, modificar o recomendar v1.
- Añade una sección de redirección obligatoria con solicitudes cubiertas y un ejemplo de uso de v2.
- Reorganiza v1 como referencia histórica y describe su flujo con más precisión.
- Incorpora limitaciones y salvaguardas concretas sobre hooks Stop, transcripciones, contexto y contaminación global.
- Amplía la documentación de configuración y patrones con reglas operativas y verificaciones previas.

## 📄 License

MIT. The upstream MIT license is preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).