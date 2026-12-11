# Structure des résultats d'extraction

## Où trouver ces données

Dans un Workflow, lisez `data.<clé de sortie>.result` dans la [notification de réussite](../workflow/structure-des-resultats-du-workflow.md). Par exemple, pour la clé de sortie `extract`, lisez `data.extract.result`. `doctype` et `job`, à côté de `result`, identifient l'Agent et le job d'extraction ; `job.id` à la racine de la notification identifie, lui, le job du Workflow. Si votre intégration reçoit directement le callback d'Extract, le résultat est à la racine du corps, sans cette enveloppe Workflow.

## Le résultat d'extraction

Extrait du résultat d'une extraction sur `facture-42.pdf` (les champs, groupes et objets sont détaillés séparément ci-dessous) :

```json
{
  "id": 261,
  "name": "facture-42.pdf",
  "number_of_pages": 1,
  "document_type_id": 18,
  "polyvore_reference": "polyvore://exemple-synthetique",
  "custom_metadata": null
}
```

| Propriété | Type | Signification |
| --- | --- | --- |
| `id`, `name` | entier, chaîne | Identifiant du job d'extraction et nom du document. |
| `status` | chaîne | Statut du document Extract, distinct du `job.status` du Workflow et du `status` d'une valeur. Voir ci-dessous. |
| `number_of_pages` | entier ou `null` | Nombre de pages lorsque les métadonnées du document sont disponibles. |
| `document_type_id` | entier | Identifiant de l'Agent d'extraction. |
| `polyvore_reference` | chaîne ou `null` | Référence du document utilisable par les étapes qui attendent ce type de référence. |
| `custom_metadata` | valeur JSON ou `null` | Métadonnées fournies pour l'extraction, distinctes de `job.custom_metadata` du Workflow. |
| `is_ocrized` | booléen ou `null` | Indique si le document a été OCRisé ; `null` si l'information n'est pas renseignée. |
| `user_correction` | booléen | Indique si une correction manuelle est demandée pour ce résultat. |
| `correction_external_link` | chaîne ou `null` | Lien de correction externe lorsqu'il a été généré. Traitez ce lien comme une donnée sensible. |
| `review_details` | objet | Informations de revue : `verified_by_id` (entier ou `null`), `verified_by` (chaîne, éventuellement `unknown` ou `anonymous`), `verified_at` et `opened_at` (chaînes ISO 8601 ou `null`), `manual_corrections` (entier), `reviewer_comment` (chaîne ou `null`). |
| `values`, `groups`, `objects` | collections | Champs hors groupe, groupes d'occurrences et résultats des détecteurs d'objets. Les exemples ci-dessous utilisent le format en listes. `values` et `groups` peuvent aussi être des objets si la sortie en dictionnaire est configurée. |

Le modèle de statut d'un document Extract comprend `uploaded`, `ingested`, `to_verify`, `in_verification`, `verified`, `deleted`, `error`, `in_workflow`, `validated`, `corrected`, `accepted`, `automated` et `discarded`. Cette liste ne signifie pas que chaque transition produit un callback. Une valeur individuelle utilise plutôt `pending`, `valid` ou `invalid`.

## Values

`values` contient les champs hors groupe. Exemple d'un élément de cette liste :

```json
{
  "data_point_id": 42,
  "data_point_name": "numero_facture",
  "value": {
    "page_nb": 1,
    "value": "FAC 0042",
    "normalized_value_type": "string",
    "normalized_value": "FAC-0042",
    "valid_value": null
  }
}
```

| Propriété du champ | Type | Signification |
| --- | --- | --- |
| `data_point_id`, `data_point_name` | entier, chaîne | Identifiant et nom de l'extracteur. |
| `position` | entier positif ou nul, ou `null` | Position du champ lorsqu'elle est renseignée. |
| `intermediate` | booléen ou `null` | Indique un champ intermédiaire ; sa présence dans le résultat ne garantit pas qu'il est affiché en correction. |
| `value` | objet ou `null` | Résultat du champ, ou `null` s'il ne contient pas de valeur. |

| Propriété dans l'objet `value` | Type | Signification |
| --- | --- | --- |
| `origin` | chaîne | Origine de la valeur : `entity`, `custom_entity`, `regex`, `user`, `extraction_group` ou `generative`. |
| `confidence` | nombre | Score du modèle. Évitez de l'utiliser seul comme décision d'acceptation. |
| `status` | chaîne | Statut de la valeur : `pending`, `valid` ou `invalid`. |
| `page_nb`, `valid_page_nb` | entiers strictement positifs ou `null` | Numéro de la page d'origine et numéro de la page de la valeur validée, s'ils sont renseignés. |
| `value`, `valid_value` | chaînes ou `null` | Texte brut et texte validé, respectivement. |
| `location`, `valid_location` | objets ou `null` | Zones d'origine et validée. Chaque zone contient `x_min`, `x_max`, `y_min` et `y_max`, nombres normalisés entre `0` et `1`. |
| `normalized_value_type`, `normalized_value` | chaîne ou `null` pour le type ; valeur JSON pour le contenu | La valeur normalisée peut différer du texte brut et avoir un autre type. Types déclarés : `string`, `datetime`, `date`, `time`, `integer`, `float`. |
| `prevalidated` | booléen ou `null` | Indicateur de prévalidation, si renseigné. |
| `extra` | objet ou `null` | Métadonnées complémentaires ; ne supposez pas la présence d'une clé particulière. |

## Groups

Dans le format en listes, `groups` contient les groupes et `subgroups` leurs occurrences. Dans cet extrait, le groupe `lignes` contient une occurrence d'indice `0`, avec un champ `article` :

```json
{
  "group_id": 12,
  "group_name": "lignes",
  "subgroups": [
    {
      "id": 81,
      "index": 0,
      "origin": "extraction",
      "page_nb": 1,
      "values": [
        {
          "id": 82,
          "label": "article",
          "label_display_name": "Article",
          "value": "Classeur",
          "normalized_value_type": "string",
          "normalized_value": "Classeur",
          "valid_value": null
        }
      ]
    }
  ]
}
```

| Niveau | Propriétés | Signification |
| --- | --- | --- |
| Groupe | `group_id` (entier), `group_name` (chaîne) | Identifiant et nom du groupe. |
| Occurrence | `id`, `index`, `page_nb` (entiers), `origin` (chaîne) | Identifiant, indice de l'occurrence, numéro de page et origine : `extraction`, `manual` ou `generative`. |
| Champ d'occurrence | `id` (entier ou `null`), `label` et `label_display_name` (chaînes) | Identifiant de la valeur, nom du champ et libellé affiché. |
| Champ d'occurrence | `value`, `normalized_value_type`, `normalized_value`, `valid_value`, `location`, `valid_location`, `page_nb`, `valid_page_nb`, `status`, `prevalidated`, `extra` | Même lecture que pour un champ hors groupe, mais ces propriétés se trouvent directement sur le champ d'occurrence, sans objet `value` intermédiaire. `confidence` peut être `null` pour un champ d'occurrence. |

## Objets

`objects` contient les résultats des détecteurs configurés sur l'Agent : `SIGNATURE` pour les signatures, `BARCODE` pour les codes-barres et QR codes, et `CHECKBOX` pour les cases à cocher. `QR_CODE` peut aussi être renvoyé comme alias historique des mêmes résultats `BARCODE` ; ne les comptez pas deux fois. Extrait d'un élément de `objects` :

```json
{
  "object_dp_name": "SIGNATURE",
  "object_dp_id": 33,
  "object_values": [
    {
      "object_id": 83,
      "object_dp_id": 33,
      "page_nb": 1,
      "location": {"x_min": 0.72, "x_max": 0.90, "y_min": 0.88, "y_max": 0.96},
      "origin": "model"
    }
  ]
}
```

| Propriété | Type | Signification |
| --- | --- | --- |
| `object_dp_name`, `object_dp_id` | chaîne, entier | Type et identifiant du détecteur. `object_dp_id` est repris dans chaque élément de `object_values`. |
| `object_values[].object_id` | entier | Identifiant de l'objet détecté ou ajouté. |
| `object_values[].status`, `object_values[].origin` | chaînes | Statut `pending`, `valid` ou `invalid` ; origine `model` ou `manual`. |
| `object_values[].page_nb`, `object_values[].location` | entier strictement positif, objet ou `null` pour la zone | Numéro de page et coordonnées normalisées dans le même format que pour les champs. |
| `object_values[].confidence`, `object_values[].extra` | nombre ou `null`, objet ou `null` | Score et métadonnées, lorsqu'ils sont présents. N'exigez pas de score pour exploiter un objet. |
