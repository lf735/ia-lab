# 04 — MCP, Outils et Sécurité

## 1. Le protocole MCP (*Model Context Protocol*)

MCP standardise la connexion entre un harnais IA et des sources de données ou outils externes (API, bases de données, dépôts, navigateurs, services cloud).

Dans ce dépôt, la configuration est centralisée dans [`.agents/mcp.json`](../.agents/mcp.json) :

```json
{
  "mcpServers": {
    "exemple-stdio": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "."]
    }
  }
}
```

## 2. Bonnes pratiques de sécurité

1. **Aucun secret en clair** : ne jamais écrire de clé API, token ou mot de passe dans `AGENTS.md`, `.agents/rules/`, `.agents/skills/` ou `.agents/mcp.json`.
2. **Variables d'environnement** : référencer les secrets via des variables d'environnement (ex. `${MON_TOKEN}`) injectées par le harnais ou le système.
3. **Principe du moindre privilège** : n'activer que les serveurs MCP nécessaires au projet et limiter leurs droits (lecture seule quand l'écriture n'est pas requise).
4. **Hygiène Git** : maintenir `.gitignore` à jour pour exclure les fichiers locaux, caches et fichiers `.env`.
