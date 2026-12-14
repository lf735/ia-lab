# 03 — Règles (`rules`) et Compétences (`skills`)

Bien distinguer une **rule** d'un **skill** permet de garder le contexte léger tout en guidant précisément l'agent.

## 1. Quand utiliser une Rule vs un Skill

| Critère | Rule (`.agents/rules/*.md`) | Skill (`.agents/skills/<nom>/SKILL.md`) |
| :--- | :--- | :--- |
| **Objectif** | Contrainte continue ou convention (« toujours faire X ») | Procédure ou runbook (« comment faire Y étape par étape ») |
| **Chargement** | Souvent actif (`always_on`) ou contextuel | À la demande (*progressive disclosure*) |
| **Taille idéale** | Courte (quelques règles ciblées) | Détaillée (étapes, exemples, scripts associés) |
| **Exemples** | Style de code, interdictions, sécurité | Déploiement, revue de PR, migration, génération de spec |

## 2. Format d'une Rule

Un fichier Markdown dans `.agents/rules/<nom>.md` avec un frontmatter YAML minimal :

```markdown
---
trigger: always_on
description: Description courte de la règle
---

# Titre de la règle

- Consigne claire et actionnable.
```

* `trigger: always_on` : appliqué à chaque session.
* `trigger: model_decision` : activé uniquement lorsque la `description` correspond à la tâche en cours.

## 3. Format d'un Skill (`SKILL.md`)

Chaque skill vit dans son propre dossier `.agents/skills/<nom>/SKILL.md` (en minuscules avec tirets) :

```markdown
---
name: mon-skill
description: Quand et pourquoi l'agent doit utiliser ce skill.
---

# Mon Skill

## Quand l'utiliser
- Condition 1

## Étapes
1. Lire les fichiers concernés.
2. Appliquer la transformation.
3. Vérifier le résultat.
```

> **Astuce** : le champ `description` sert de déclencheur. Rédigez-le de façon précise pour que l'agent sache exactement quand activer le skill.
