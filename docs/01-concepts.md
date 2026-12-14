# 01 — Notions fondamentales de l'usage IA

Ce document pose le vocabulaire et les mécanismes de base des assistants IA orientés développement.

## 1. Le harnais (*Harness*)

Un **harnais** est l'application ou l'interface qui orchestre le modèle de langage (LLM) dans un environnement de travail :
* Il lit les fichiers de configuration du projet (`AGENTS.md`, `.agents/`).
* Il gère la fenêtre de contexte, les outils (lecture/écriture de fichiers, terminal, navigateur) et les permissions.
* Exemples : Antigravity, Claude Code, Codex CLI, OpenCode, Gemini CLI, Cursor, Windsurf.

## 2. La fenêtre de contexte (*Context Window*)

La fenêtre de contexte est la mémoire de travail immédiate du modèle lors d'une session. Elle contient :
* Les instructions système et projet.
* L'historique de la conversation.
* Les fichiers lus et les sorties de commandes.

> **Principe clé** : le contexte est une ressource limitée. Charger trop de règles ou de documentation en permanence dégrade la pertinence et consomme des tokens inutilement.

## 3. Disclosure progressive (*Progressive Disclosure*)

Pour éviter de saturer le contexte, les harnais modernes chargent les connaissances en deux temps :
1. **Toujours actif** : les instructions globales courtes (`AGENTS.md`, règles `always_on`) et uniquement le *nom + description* des skills disponibles.
2. **À la demande** : le contenu complet d'un skill (`SKILL.md`) ou d'une règle contextuelle n'est chargé que lorsque la tâche l'exige.

## 4. Prompt vs Instructions persistantes

| Type | Portée | Rôle |
| :--- | :--- | :--- |
| **Prompt utilisateur** | Ponctuel (un tour de conversation) | Décrit l'objectif immédiat (« crée tel composant », « corrige ce bug »). |
| **Instructions projet** (`AGENTS.md`) | Permanent (tout le dépôt) | Définit la stack, les commandes de build/test et les conventions durables. |
| **Règles** (`.agents/rules/`) | Modulaire / ciblée | Encadre un domaine précis (style, sécurité, architecture). |
| **Skills** (`.agents/skills/`) | À la demande | Décrit une procédure répétable étape par étape. |

## 5. Outils (*Tools*) et MCP

Un assistant ne se limite pas à générer du texte : il interagit avec l'environnement via des **outils** :
* **Outils natifs du harnais** : lecture/édition de fichiers, recherche de code, exécution shell.
* **Serveurs MCP (*Model Context Protocol*)** : protocole standard permettant de brancher des outils externes (GitHub, bases de données, API internes, navigateur, etc.) via une configuration déclarative.

## 6. Agents et sous-agents

* **Agent principal** : pilote la conversation et planifie les étapes.
* **Sous-agent** : instance isolée déléguée pour une tâche précise (exploration de code, test navigateur, revue), afin de garder le contexte principal propre.
