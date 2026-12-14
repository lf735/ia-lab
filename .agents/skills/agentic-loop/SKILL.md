---
name: agentic-loop
description: Execute complex or multi-step tasks using an event-driven agentic loop with neutral critique, overwrite-only working memory (.agents/state.md), circuit breakers, and long-term learning promotion. Use for multi-step debugging, refactors, or tasks requiring iterative verification.
---

# Agentic Loop (Analyse & Mémorisation)

Protocole d'exécution autonome décrit dans [docs/05-agentic-loop.md](../../../docs/05-agentic-loop.md).

## 1. Initialisation

Avant d'agir, créer ou réinitialiser `.agents/state.md` avec les 4 sections fixes suivantes :

```markdown
# Working State

## 1. Objectif & Critères de validation (DoD)
- Objectif : <résumé clair>
- Critères : <tests, lint, comportement attendu>

## 2. Faits vérifiés
- <aucun pour l'instant>

## 3. Impasses identifiées
- <aucune pour l'instant>

## 4. Prochaine action ciblée
- <première action concrète>
```

Définir un budget maximal d'itérations (par défaut : **10 cycles**).

## 2. Boucle d'exécution

À chaque cycle :
1. **Exécuter** la prochaine action ciblée.
2. **Observer** la sortie réelle (code lu, diff, sortie de test/build).
3. **Vérifier si un jalon d'analyse est déclenché** :
   - Échec d'un test, build, linter ou commande.
   - Fin d'une sous-tâche.
   - 2 tentatives consécutives sans progression.
   - Changement de phase (exploration → édition → vérification).

> Ne pas lancer d'analyse lourde après une simple lecture de fichier réussie.

## 3. Analyse Critique & Mémorisation (aux jalons)

Lorsqu'un jalon est atteint :
1. **Posture Critique (Actor vs Critic)** : comparer le résultat réel aux critères du *DoD* sans biais de confirmation (ou déléguer la vérification à un sous-agent).
2. **Mettre à jour `.agents/state.md` par écrasement** (remplacer le contenu des 4 sections, ne jamais empiler un historique chronologique) :
   - Ajouter uniquement les nouveaux faits prouvés dans *Faits vérifiés*.
   - Consigner toute piste infructueuse + sa cause racine dans *Impasses identifiées*.
   - Définir l'unique *Prochaine action ciblée*.

## 4. Garde-fous (*Circuit Breakers*)

- **Règle des 3 échecs** : si une même cause échoue **3 fois**, **interdiction** de retenter une variante similaire. Pivoter vers une autre architecture ou demander l'arbitrage de l'utilisateur.
- **Budget atteint** : si le budget de cycles est épuisé, s'arrêter et présenter un bilan clair à l'utilisateur à partir de `.agents/state.md`.

## 5. Clôture : Promotion & Purge

Une fois tous les critères du *DoD* vérifiés :
1. **Promouvoir** uniquement les apprentissages durables et réutilisables (règle projet → `.agents/rules/`, procédure répétable → `.agents/skills/`).
2. **Purger** `.agents/state.md` (supprimer le fichier éphémère).
3. **Rendre compte** de manière concise avec les preuves de vérification.
