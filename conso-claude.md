Il y a plusieurs façons de mesurer ta consommation, selon le niveau de détail voulu.

### 1. Dans la session (le plus rapide)

- **`/cost`** : tokens et coût estimé de la session en cours. C'est surtout utile en facturation API ; avec un abonnement Pro/Max, l'info est moins parlante.
- **`/context`** : ce qui occupe la fenêtre de contexte actuelle (system prompt, outils, MCP, mémoire, messages). Pratique pour repérer ce qui coûte à chaque tour, comme les serveurs MCP ou un CLAUDE.md trop long.
- **`/usage`** (abonnement) : où tu en es par rapport aux limites de ton plan.
- **Status line** : tu peux afficher en permanence les tokens ou le coût en bas du terminal. Configure-la avec `/statusline`.

### 2. En mode headless, pour mesurer un prompt précis

```bash
claude -p "ta question" --output-format json
```

Le JSON renvoyé contient `usage` (`input_tokens`, `output_tokens`, `cache_creation_input_tokens`, `cache_read_input_tokens`) et `total_cost_usd`. C'est la méthode la plus fiable pour comparer deux variantes, par exemple une skill avec ou sans modification : lance chaque variante N fois et compare les moyennes.

### 3. Les transcripts locaux, pour l'historique

Chaque session est enregistrée en JSONL dans :

```
C:\Users\Loïc BODOLEC\.claude\projects\c--Users-Lo-c-BODOLEC-Desktop-smart4qube-training-app\
```

Chaque message de l'assistant contient un champ `message.usage`. Pour additionner les tokens d'une session :

```bash
jq -s '[.[] | .message.usage? // empty] | {
  input: map(.input_tokens) | add,
  output: map(.output_tokens) | add,
  cache_read: map(.cache_read_input_tokens // 0) | add,
  cache_write: map(.cache_creation_input_tokens // 0) | add
}' <session>.jsonl
```

L'outil communautaire **`npx ccusage`** fait ce travail pour toi et produit des rapports par jour, par session ou par bloc de 5 h.

### 4. Pour une équipe : OpenTelemetry

Définis `CLAUDE_CODE_ENABLE_TELEMETRY=1` et configure un exporteur OTLP. Claude Code envoie alors des métriques de tokens et de coût (par modèle, par type : input, output, cache) vers ton backend, par exemple Grafana ou Datadog.

**Conseil :** quand tu compares des tokens, regarde séparément `cache_read` et `input`. Les tokens lus depuis le cache coûtent environ 10× moins cher, donc un total brut peut induire en erreur.
