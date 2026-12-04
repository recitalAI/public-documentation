# Structure des résultats d'extraction

## Où trouver ces données

Dans un Workflow, lisez `data.<clé de sortie>.result` dans la [notification de réussite](../workflow/structure-des-resultats-du-workflow.md). `doctype` et `job`, à côté de `result`, identifient l'Agent et le job d'extraction ; `job.id` à la racine de la notification identifie, lui, le job du Workflow.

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

`polyvore_reference` est la référence du document utilisable par les étapes qui attendent ce type de référence. `custom_metadata` correspond aux métadonnées fournies pour l'extraction, si présentes ; ce n'est pas le `job.custom_metadata` du Workflow.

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

Dans l'objet `value`, `value` est le texte brut, `normalized_value` la valeur normalisée et `valid_value` la valeur validée, si renseignée. Une valeur normalisée peut être d'un autre type que le texte brut. L'objet `value` du champ peut être `null` si le résultat ne contient pas de valeur.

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

## Objets

`objects` contient les résultats de la détection d'objets, par exemple une signature si l'Agent est configuré pour les détecter. Extrait d'un élément de `objects` :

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
