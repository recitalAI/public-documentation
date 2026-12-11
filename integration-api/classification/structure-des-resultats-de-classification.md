# Structure des résultats de classification

Dans un Workflow, lisez `data.<clé de sortie>.result` dans la [notification de réussite](../workflow/structure-des-resultats-du-workflow.md). Les exemples ci-dessous sont des extraits de `result`, sans les informations de revue.

## Classification simple

```json
{
  "document": {"id": 71, "type_": "doc", "agent_id": 9},
  "prediction": {
    "filename": "facture-42.pdf",
    "label": "Facture",
    "probabilities": {"Facture": 0.96, "Avoir": 0.04}
  }
}
```

Lisez `prediction.label` pour déterminer la catégorie retenue, plutôt que de la recalculer à partir des scores. Pour un modèle entraîné avec un seuil configuré, le classifieur peut renvoyer `Unknown` si le seuil n'est pas atteint. Les scores du modèle peuvent néanmoins être présents.

## Déliassage (Classification page à page)

Lisez `prediction.pages` pour associer chaque prédiction à son numéro de page. Vérifiez `discarded` avant d'utiliser la catégorie d'une page.

```json
{
  "document": {"id": 72, "type_": "doc", "agent_id": 9},
  "prediction": {
    "filename": "courrier-42.pdf",
    "pages": [
      {
        "page_number": 1,
        "discarded": false,
        "discard_reason": null,
        "label": "Facture",
        "probabilities": {"Facture": 0.96, "Avoir": 0.04}
      },
      {
        "page_number": 2,
        "discarded": false,
        "discard_reason": null,
        "label": "Avoir",
        "probabilities": {"Facture": 0.05, "Avoir": 0.95}
      }
    ]
  }
}
```

## Propriétés du résultat

| Propriété | Type | Signification |
| --- | --- | --- |
| `status` | chaîne | Statut du document de classification : `in_progress`, `finished` ou `error`. Ce n'est pas le statut du job Workflow. |
| `correction_external_link` | chaîne ou `null` | Lien de correction externe lorsqu'il a été généré. Traitez ce lien comme une donnée sensible. |
| `token` | chaîne ou `null` | Jeton de notification lorsqu'il est configuré. Ne le journalisez pas et ne l'utilisez pas pour interpréter le résultat. |
| `document.id`, `document.org_id` | entiers | Identifiants du document de classification et de son organisation. |
| `document.type_` | chaîne | Type `doc` pour le résultat de document décrit ici. |
| `document.agent_id` | entier ou `null` | Identifiant de l'Agent lorsqu'il est associé au document. |
| `prediction.filename`, `prediction.model` | chaînes ; `model` peut être `null` | Nom du fichier et nom du modèle associé, s'il y en a un. |
| `prediction.discarded`, `prediction.discard_reason` | booléen, chaîne ou `null` pour le motif | Indiquent si le document a été écarté et pour quelle raison. |
| `prediction.label`, `prediction.probabilities` | chaîne et objet catégorie → nombre, en classification simple | Catégorie retenue et scores associés au document. En mode page à page, l'objet `prediction.probabilities` est une représentation historique indexée par numéro de page ; préférez `pages[].probabilities`. |
| `prediction.pages` | tableau d'objets | `page_number` (entier), `discarded` (booléen) et `discard_reason` (chaîne ou `null`). En mode page à page, chaque objet contient aussi `label` et `probabilities`. En classification simple, ne cherchez pas de prédiction par page. |
| `prediction.labels` | tableau de chaînes, en mode page à page | Liste historique des catégories par page ; elle contient `discarded` pour les pages écartées. Préférez `pages` pour associer catégorie, numéro et motif. |

### Informations de revue

| Propriété dans `review_details` | Type | Signification |
| --- | --- | --- |
| `verified_by_id`, `verified_by` | entier ou `null`, chaîne | Identifiant de l'opérateur et son adresse lorsqu'elle est connue. La chaîne peut être `unknown` ou `anonymous` selon le contexte. |
| `verified_at`, `opened_at` | chaînes ISO 8601 ou `null` | Dates de vérification et d'ouverture lorsqu'elles sont renseignées. |
| `manual_corrections` | entier | Décompte des écarts de catégorie relevés lors de la sérialisation, par page en déliassage ; ce n'est pas un journal des modifications. |
| `reviewer_comment` | chaîne ou `null` | Commentaire de revue, s'il est renseigné dans le résultat. |
