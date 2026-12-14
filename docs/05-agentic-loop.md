# 05 — Boucle agentique avec analyse et mémorisation

Ce document spécifie l'architecture de la boucle d'exécution autonome utilisée pour les tâches complexes ou multi-étapes, implémentée dans [`.agents/skills/agentic-loop/SKILL.md`](../.agents/skills/agentic-loop/SKILL.md).

## 1. Architecture générale

Le système étend la boucle *ReAct* classique en y ajoutant une **analyse déclenchée par jalons** et une **mémoire de travail structurée par écrasement** :

```text
  ┌──────────────────────────────────────────────────────┐
  │                                                      ▼
[Objectif + DoD] ──► [Exécution] ──► [Observation] ──► [Jalon atteint ?]
                                                          │         │
                                              Non ────────┘         │ Oui
                                               │                    ▼
                                               │           [Analyse Critique]
                                               │           (Actor vs Critic)
                                               │                    │
                                               │                    ▼
                                               │        [Mémorisation structurée]
                                               │          (.agents/state.md)
                                               │                    │
                                               │                    ▼
                                               └────────► [Circuit Breaker / Fin ?]
                                                                    │
                                                            Oui ────┘
                                                             ▼
                                                  [Promotion + Purge]
```

## 2. Déclenchement adaptatif de l'analyse

Pour éviter la latence et la consommation inutile de tokens, l'étape **Analyse + Mémorisation** n'est pas exécutée après chaque micro-action, mais uniquement sur ces **jalons** :
1. **Échec** : une commande, un test, un build ou un linter échoue.
2. **Fin de sous-tâche** : une étape du plan est terminée et doit être validée avant de passer à la suivante.
3. **Stagnation** : 2 tentatives consécutives n'ont pas fait progresser la tâche.
4. **Changement de phase** : passage de l'exploration à l'implémentation, ou de l'implémentation à la vérification.

## 3. Séparation Exécuteur / Critique (*Actor vs Critic*)

Lors d'un jalon d'analyse, l'agent (ou un sous-agent vérificateur dédié) adopte une posture critique neutre :
* Confronte les **preuves réelles** (sortie terminal, diff, tests) aux **critères de succès (*Definition of Done*)** fixés au départ.
* Identifie la **cause racine** en cas d'échec plutôt que de retenter la même correction.

## 4. Mémoire de travail par écrasement (`.agents/state.md`)

Plutôt qu'un journal chronologique qui sature le contexte, la mémoire de session est maintenue dans `.agents/state.md` (ignoré par Git) selon **4 sections fixes mises à jour par remplacement** :

1. **Objectif & critères de validation (*DoD*)** : ancre anti-dérive.
2. **Faits vérifiés** : ce qui est prouvé dans le code ou l'environnement.
3. **Impasses identifiées** : piste testée + cause racine (*interdiction de retenter à l'identique*).
4. **Prochaine action ciblée** : l'étape suivante précise.

## 5. Garde-fous (*Circuit Breakers*)

* **Seuil d'échec** : après **3 échecs** sur une même cause racine, interdiction de refaire une tentative similaire → pivot de stratégie ou escalade vers l'utilisateur.
* **Budget d'itérations** : limite explicite de cycles avant point d'étape obligatoire.

## 6. Cycle de promotion et purge

En fin de boucle :
* **Mémoire éphémère** : `.agents/state.md` est purgé (ou réinitialisé).
* **Mémoire durable** : les enseignements réutilisables (piège du dépôt, convention, procédure) sont promus dans `.agents/rules/` ou `.agents/skills/`.
