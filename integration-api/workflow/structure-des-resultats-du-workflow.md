# Workflow callback

Une notification de job indique l'événement dans `event` et identifie l'exécution dans `job`. Les métadonnées personnalisées fournies à la création du job sont dans `job.custom_metadata`.

## Structure du Workflow

Extrait d'une notification `success` pour un Workflow qui extrait des données d'une facture :

```json
{
  "event": "success",
  "job": {
    "id": 123,
    "status": "success",
    "custom_metadata": "commande-0042"
  },
  "data": {
    "extract": {
      "doctype": 18,
      "job": 261,
      "result": {
        "id": 261,
        "name": "facture-42.pdf",
        "number_of_pages": 1,
        "document_type_id": 18,
        "custom_metadata": null
      }
    }
  }
}
```

Les notifications `start` et `failure` ne contiennent pas `data`. Pour `state:change`, `data` contient les données transmises par l'étape de changement d'état, pas nécessairement le résultat final.

## Structure d'une étape

Dans `data`, chaque **Clé de sortie** configurée donne accès à la sortie correspondante. Dans l'exemple, `data.extract.doctype` identifie l'Agent d'extraction et `data.extract.job` le job d'extraction ; `data.extract.result` contient le [résultat d'extraction](../extraction/structure-des-resultats-dextraction.md). Un module de classification place de même son [résultat de classification](../classification/structure-des-resultats-de-classification.md) dans `result` sous sa propre clé de sortie.

## Structure des étapes du Workflow

Voir [Les modules Workflow](../../workflow/les-modules-workflow.md).
