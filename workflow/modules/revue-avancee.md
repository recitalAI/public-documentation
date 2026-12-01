---
description: Créer une revue avancée dans une file d'attente Extract Review depuis un Workflow.
---

# Module Workflow : Revue avancée

**Dépendance produit : Extract Review.** Le module **Revue avancée** crée un document dans une file d'attente de revue puis suspend le Workflow jusqu'à sa validation ou son recyclage. Pour le fonctionnement des files, consultez [Revue avancée](../../autres/review-avancee.md).

## Relier Extraction à Revue avancée

Dans la série 26.12.x, placez normalement **Revue avancée** après une étape **Extraction**. Avec la **Clé de sortie** `extract`, conservez la valeur par défaut `result['extract']` dans **Résultat d'extraction** : le module récupère alors automatiquement la référence et le nom du document, puis convertit les champs simples et les groupes au format de la revue.

### Distinguer les deux formats

Extraction transmet un résultat à convertir ; **Résultats personnalisés** utilise directement le format de la revue décrit dans [Format attendu en entrée](#format-attendu-en-entree).

### Exemple de conversion d'un champ extrait

Après la fin d'Extraction, `result['extract']` contient une enveloppe dont la clé `result` porte le résultat Extract :

```json
{
  "result": {
    "name": "facture-42.pdf",
    "polyvore_reference": "REFERENCE_DOCUMENT_EXISTANT",
    "values": [
      {
        "data_point_name": "date_naissance",
        "value": {"value": "02/01/1980", "normalized_value": "1980-01-02"}
      }
    ],
    "groups": []
  }
}
```

La revue reçoit la valeur normalisée `1980-01-02` pour le champ `date_naissance`. La conversion automatique :

- utilise la valeur normalisée d'un champ simple lorsqu'elle existe, sinon sa valeur brute ;
- conserve la page et les coordonnées disponibles ;
- convertit chaque champ d'une occurrence de groupe et lui attribue un même `index` ;
- ordonne les occurrences de chaque groupe d'après la première zone trouvée, par page puis de haut en bas et de gauche à droite. Les occurrences sans zone sont placées après les autres.

Vous n'avez donc plus à convertir manuellement la sortie native d'Extraction pour le cas courant. La [structure des résultats d'Extraction](../../integration-api/extraction/structure-des-resultats-dextraction.md) reste utile pour construire des personnalisations.

## Préparer des résultats personnalisés (26.12.x)

**Résultats personnalisés** accepte une expression qui renvoie un objet. Cet objet est fusionné avec le **Résultat d'extraction** ; ses propriétés sont prioritaires. Pour préparer cet objet dans une étape Python, consultez [Préparer une Revue avancée depuis le Code personnalisé](code-personnalise.md#preparer-une-revue-avancee-depuis-le-code-personnalise).

Par exemple, si Code personnalisé renvoie une clé `review_personnalisee`, configurez :

- **Résultat d'extraction** : `result['extract']` ;
- **Résultats personnalisés** : `result['review_personnalisee']`.

Avec ce résultat personnalisé :

```json
{
  "values": [
    {
      "data_point_config_name": "date_naissance",
      "value": "1980-01-02",
      "require_review": true,
      "review_message": "Vérifier la date sur la pièce d’identité.",
      "color": "#3366CC"
    }
  ],
  "external_id": "DOSSIER-0042"
}
```

la liste `values` personnalisée remplace entièrement la conversion automatique des valeurs Extract. Incluez donc tous les champs que vous souhaitez initialiser. Si la propriété `values` est absente ou vaut `null`, la conversion automatique reste utilisée ; une liste vide `[]` demande au contraire de n'envoyer aucune valeur initiale.

## Format attendu en entrée

### Référence du document et identifiant externe

La référence Polyvore identifie le document stocké à afficher dans la revue. Avec l'entrée Extraction par défaut, elle provient de `result['extract']['result']['polyvore_reference']`. Le nom de fichier provient de `result['extract']['result']['name']`.

Vous pouvez aussi fournir les propriétés suivantes dans les résultats personnalisés :

| Propriété | Utilisation |
| --- | --- |
| `polyvore_reference` | Référence d'un document déjà stocké et accessible dans l'organisation. N'utilisez pas un chemin local ni une URL de téléchargement. |
| `filename` | Nom facultatif affiché pour le document. Sans nom, Extract Review utilise `document_<référence>`. |
| `external_id` | Identifiant métier facultatif du document dans Extract Review. |
| `due_date` | Échéance facultative au format ISO 8601, par exemple `2026-11-10T16:00:00+00:00`. |

Sans entrée Extraction, **Résultats personnalisés** doit au minimum fournir une référence exploitable, directement avec `polyvore_reference` ou au moyen de l'expression dédiée décrite dans [Paramètres](#parametres).

### Valeurs simples et groupes

Chaque élément de `values` désigne un champ du layout par `data_point_config_name`. Pour un champ simple, `value` accepte une chaîne, un nombre, un booléen, une date ISO 8601 ou `null`.

Les propriétés facultatives d'une valeur sont :

- `page_nb` : numéro de page entier à partir de **1** ;
- `x_min`, `x_max`, `y_min`, `y_max` : coordonnées entre **0 et 1**, directement dans l'élément ;
- `index` : indice d'occurrence, **0** par défaut ;
- `require_review` : demande une vérification manuelle lorsqu'il vaut `true` ;
- `review_message` : consigne affichée pendant cette vérification ;
- `color` : couleur de cellule au format hexadécimal `#RRGGBB` ;
- `callback_metadata` et `options` : métadonnées facultatives.

Pour une occurrence de groupe, fournissez un élément parent dont `value` contient les champs enfants. Utilisez un parent par occurrence et un `index` distinct :

```json
{
  "values": [
    {
      "data_point_config_name": "lignes",
      "index": 0,
      "value": [
        {
          "data_point_config_name": "designation",
          "value": "Abonnement"
        },
        {
          "data_point_config_name": "montant",
          "value": 120,
          "require_review": true,
          "review_message": "Comparer le montant au contrat."
        }
      ]
    }
  ]
}
```

Adaptez les noms au layout de la file. Un champ simple inconnu n'est pas créé et génère un avertissement sur le document. Une référence inexistante, un type incompatible, une couleur invalide ou des coordonnées incohérentes peuvent empêcher la création ou l'initialisation de la revue.

### Couleurs et vérification manuelle

`require_review: true` place la valeur en attente de vérification et affiche `review_message` dans l'infobulle. Après modification de la valeur par un opérateur, cette vérification est considérée comme traitée.

La couleur personnalisée est utilisée seulement lorsqu'aucun état visuel prioritaire ne s'applique. Les erreurs de règles, les avertissements et une vérification manuelle encore en attente prennent donc le dessus sur `color`.

## Paramètres

| Paramètre | Explication et exemple |
| --- | --- |
| File d'attente | File Extract Review dont le layout définit les champs à revoir. |
| Résultat d'extraction | Entrée principale. Par défaut : `result['extract']`. |
| Itérer sur l'entrée | Crée une revue pour chaque objet lorsque l'expression renvoie une liste. |
| Résultats personnalisés | Objet fusionné avec l'entrée principale ; ses propriétés sont prioritaires, par exemple `result['review_personnalisee']`. |
| Polyvore reference expression | Remplace la référence issue des objets fusionnés. |
| Values expression | Remplace entièrement leur propriété `values`. |
| Expression de la date d'échéance | Remplace leur propriété `due_date`. |
| Expression de l'identifiant externe | Remplace leur propriété `external_id`. |
| Clé de sortie | Par défaut `advanced-review` : une étape suivante accède au retour avec `data['advanced-review']`. |

L'ordre de priorité est le suivant :

1. le **Résultat d'extraction** fournit l'objet de base ;
2. les **Résultats personnalisés** remplacent ses propriétés de même nom ;
3. les expressions dédiées remplacent à leur tour la référence, les valeurs, l'échéance ou l'identifiant externe.

Les listes de valeurs ne sont jamais fusionnées élément par élément.

## Résultat

Pendant l'attente, la sortie conserve l'objet fusionné dans `input` et utilise `null` pour `result`. À la fin de la revue, la **Clé de sortie** contient le payload renvoyé par Extract Review dans `result`.

Pour un document validé, la structure est notamment la suivante :

```json
{
  "advanced-review": {
    "result": {
      "message": "Document validated in Extract Review",
      "timestamp": "2026-07-24T15:42:10.123456",
      "document": {
        "id": 42,
        "filename": "facture-42.pdf",
        "status": "VALIDATED",
        "queue_id": 7,
        "external_id": "DOSSIER-0042",
        "worker_id": 12
      },
      "review_details": {
        "opened_at": "2026-07-24T15:30:00+00:00",
        "verified_at": "2026-07-24T15:42:10+00:00"
      },
      "values": []
    }
  }
}
```

Pour un document recyclé, `document.status` vaut `RECYCLED` et le payload contient `recycle_data` à la place de `values`. Une transition ou une étape suivante peut lire, par exemple, `data['advanced-review']['result']['document']['status']`.
