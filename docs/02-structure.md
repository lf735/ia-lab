# 02 — Structure de fichiers et compatibilité multi-harnais

Ce dépôt applique le principe **Single Source of Truth** : **un seul format par fonctionnalité**, sans multiplier les fichiers propriétaires.

## 1. Arborescence canonique

```text
/
├── AGENTS.md                          # Instructions globales du projet
├── .gitignore                         # Exclusions système et secrets
├── .agents/
│   ├── mcp.json                       # Serveurs MCP (outils externes)
│   ├── rules/
│   │   └── project.md                 # Règles modulaires
│   └── skills/
│       └── <nom-du-skill>/
│           └── SKILL.md               # Compétence réutilisable (Agent Skills)
└── docs/                              # Documentation et spécifications
```

## 2. Rôle de chaque élément

| Élément | Rôle | Pourquoi ce choix |
| :--- | :--- | :--- |
| `AGENTS.md` | Point d'entrée unique pour les instructions du projet | Standard ouvert adopté par la majorité des harnais (Codex, OpenCode, Cursor, Windsurf, Copilot, Gemini CLI, Antigravity). |
| `.agents/rules/` | Règles transversales ou ciblées en Markdown | Sépare les contraintes détaillées du fichier racine sans dupliquer `AGENTS.md`. |
| `.agents/skills/` | Procédures et workflows à la demande (`SKILL.md`) | Format ouvert *Agent Skills* compatible inter-harnais. |
| `.agents/mcp.json` | Déclaration des serveurs MCP | Centralise les outils externes au format JSON standard `{ "mcpServers": {} }`. |

## 3. Règles d'or de maintenance

* **Ne pas dupliquer** : si une information est dans `AGENTS.md`, ne la recopiez pas dans `.agents/rules/project.md` (référencez-la).
* **Rester concis** : chaque ligne dans `AGENTS.md` est chargée dans le contexte de chaque session.
* **Éviter les fichiers propriétaires redondants** : ne pas ajouter de variantes spécifiques (`.cursorrules`, `.clinerules`, `.mdc`, etc.) tant que le format ouvert suffit.
