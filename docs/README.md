# Spécification — Usage et Structure IA (`ia-lab`)

Ce dossier définit les notions fondamentales, les conventions de fichiers et l'architecture minimaliste adoptées dans ce dépôt pour travailler efficacement avec les assistants et harnais IA de codage.

## Objectifs

1. **Clarté conceptuelle** : distinguer instructions persistantes, règles modulaires, compétences (*skills*) et outils (*MCP*).
2. **Minimalisme** : un seul format canonique par fonctionnalité, sans duplication.
3. **Portabilité multi-harnais** : fonctionner de manière cohérente sur les principaux harnais (Antigravity, Claude Code, Codex, OpenCode, Gemini CLI, Cursor, Windsurf, Copilot, etc.).

## Sommaire

| Document | Contenu |
| :--- | :--- |
| [01-concepts.md](./01-concepts.md) | Notions de base : contexte, harnais, disclosure progressive, agents et outils |
| [02-structure.md](./02-structure.md) | Arborescence standard (`AGENTS.md` + `.agents/`) et compatibilité multi-harnais |
| [03-rules-et-skills.md](./03-rules-et-skills.md) | Rédaction et fonctionnement des *rules* et des *skills* (`SKILL.md`) |
| [04-mcp-et-outils.md](./04-mcp-et-outils.md) | Configuration MCP (`.agents/mcp.json`), sécurité et bonnes pratiques |
| [05-agentic-loop.md](./05-agentic-loop.md) | Boucle agentique avec analyse critique, mémorisation et garde-fous |
