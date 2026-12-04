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
