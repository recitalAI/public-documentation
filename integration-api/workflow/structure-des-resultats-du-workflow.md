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

### Enveloppe de notification

Les propriétés ci-dessous décrivent les notifications configurées lors de la [création du job](envoyer-des-documents-dans-un-workflow.md).

| Propriété | Type | Signification |
| --- | --- | --- |
| `event` | chaîne | `start` (démarrage), `success` (réussite), `failure` (échec) ou `state:change` (changement d'état métier). |
| `organization`, `service` | entier, chaîne | Identifiant de l'organisation et service émetteur (`workflows`). |
| `workflow` | objet | Définition utilisée : `id` (identifiant numérique de version), `name` et `uuid` (chaînes). |
| `job.id`, `job.is_test`, `job.parent_id` | entier, booléen, entier ou `null` | Identifiant de l'exécution, indicateur de test et éventuel identifiant du job parent. |
| `job.custom_metadata` | chaîne ou `null` | Métadonnées fournies pour le job à sa création, indépendantes des sorties de ses étapes. |
| `job.state`, `job.status` | chaînes ou `null` | État métier et statut d'exécution. Voir [Statut d'exécution et état métier](../../workflow/jobs.md#statut-dexecution-et-etat-metier). |
| `job.created_at`, `job.started_at`, `job.success_at`, `job.failure_at` | chaînes de date ou `null` pour les dates non renseignées | Dates de création, démarrage, réussite et échec du job. La date de création est toujours renseignée. |
| `step` | objet ou `null` | Étape associée à l'événement, si présente : `id` (entier), `name` (chaîne ou `null`), `action_type` et `action` (chaînes). |
| `data` | dépend de l'événement | Pour `success`, données du job. Pour `state:change`, données transmises par l'étape de changement d'état, pas nécessairement le résultat final. Absent pour `start` et `failure`. |

## Structure d'une étape

Les données d'un Workflow peuvent regrouper les sorties de plusieurs étapes successives. Par exemple, avec les clés de sortie `classify`, `split-pdf` et `extract`, `data` peut contenir les sorties de classification, de découpage et d'extraction. Ces clés sont configurables. Le contenu de chaque sortie dépend du module : tous les modules n'utilisent pas une propriété `result`.

Dans l'exemple, `data.extract.doctype` identifie l'Agent d'extraction et `data.extract.job` le job d'extraction. `data.extract.result` contient le [résultat d'extraction](../extraction/structure-des-resultats-dextraction.md), notamment les champs `values`, `groups` et `objects`, omis dans l'extrait. Un module de classification place de même son [résultat de classification](../classification/structure-des-resultats-de-classification.md) dans `result` sous sa propre clé de sortie.

## Structure des étapes du Workflow

Voir [Les modules Workflow](../../workflow/les-modules-workflow.md).
