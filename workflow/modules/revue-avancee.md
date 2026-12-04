---
description: Créer une revue avancée dans une file d'attente Extract Review depuis un Workflow.
---

# Module Workflow : Revue avancée

Le module **Revue avancée** crée un document dans une file d'attente de revue puis suspend le Workflow jusqu'à sa validation ou son recyclage. Pour le fonctionnement des files, consultez [Revue avancée](../../autres/review-avancee.md).

## Relier Extraction à Revue avancée

Pour envoyer un résultat d'extraction en revue, placez **Revue avancée** après une étape **Extraction**, puis choisissez la **File d'attente** de destination. Avec la **Clé de sortie** `extract`, conservez la valeur par défaut `result['extract']` dans **Résultat d'extraction** : le module récupère alors automatiquement la référence et le nom du document, puis convertit les champs simples et les groupes au format de la revue.

### Distinguer les deux formats

Extraction transmet un résultat à convertir ; **Résultats personnalisés** utilise directement le format de la revue décrit dans [Format attendu en entrée](#format-attendu-en-entree).

### Exemple de conversion d'un champ extrait

Après la fin d'Extraction, `result['extract']` contient une enveloppe dont la clé `result` porte le résultat Extract :

```json
{
  "result": {
    "name": "piece-identite-42.pdf",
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

Vous n'avez pas à convertir manuellement la sortie d'Extraction dans ce parcours. La [structure des résultats d'Extraction](../../integration-api/extraction/structure-des-resultats-dextraction.md) reste utile pour construire des personnalisations.

## Préparer des résultats personnalisés {#preparer-des-resultats-personnalises-2612x}

**Résultats personnalisés** accepte une expression qui renvoie un objet. La fusion avec le **Résultat d'extraction** se fait au premier niveau : si les deux objets contiennent la même propriété, la valeur personnalisée la remplace en entier. Les objets imbriqués et les listes ne sont pas fusionnés. Vous pouvez le construire dans une étape [Code personnalisé](code-personnalise.md#preparer-une-revue-avancee-depuis-le-code-personnalise).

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

la liste `values` personnalisée remplace entièrement la conversion automatique des valeurs Extract. Incluez donc toutes les valeurs extraites que vous souhaitez conserver. Si la propriété `values` est absente ou vaut `null`, la conversion automatique reste utilisée. Une liste vide `[]` désactive cette conversion ; les champs sont alors initialisés par le layout, avec leur valeur par défaut ou sans valeur.

### Exemple complet avec Code personnalisé

Utilisez un document et un Agent qui produisent le champ `date_naissance`. Configurez les étapes dans cet ordre :

| Étape | Réglages |
| --- | --- |
| **Extraction** | Réglez la **Clé de sortie** sur `extract`. |
| **Code personnalisé** | Réglez **Expression d'entrée** sur `data['extract']['result']`, sans itération. Utilisez le code ci-dessous. |
| **Revue avancée** | Sélectionnez une file contenant le champ `date_naissance`. Réglez **Résultat d'extraction** sur `result['extract']` et **Résultats personnalisés** sur `result['review_personnalisee']`. |

```python
def execute_action(job, input):
    date_naissance = next(
        value for value in input["values"]
        if value["data_point_name"] == "date_naissance"
    )
    extracted_value = date_naissance["value"]
    value = extracted_value.get("normalized_value")
    if value is None:
        value = extracted_value.get("value")

    return StepActionType.done, {
        "review_personnalisee": {
            "external_id": f"workflow-job-{job.id}",
            "values": [
                {
                    "data_point_config_name": "date_naissance",
                    "value": value,
                    "page_nb": extracted_value.get("page_nb"),
                    **(extracted_value.get("location") or {}),
                    "require_review": True,
                    "review_message": "Vérifier la date sur la pièce d’identité.",
                    "color": "#3366CC",
                }
            ],
        }
    }
```

Le résultat Extraction fournit la référence et le nom du document. L'objet personnalisé ajoute `external_id` et sa propriété `values` remplace la conversion automatique. Les autres champs du layout restent présents, mais leurs valeurs extraites ne sont pas conservées : ajoutez-les à `values` si nécessaire.

Si vous devez seulement transmettre Extraction sans personnalisation, supprimez l'étape Code personnalisé et laissez **Résultats personnalisés** vide.

Testez le Workflow, puis ouvrez le document dans la file. Vérifiez la référence du document, l'identifiant externe de la forme `workflow-job-<id>`, la date et la consigne de vérification.

## Format attendu en entrée

### Référence du document et identifiant externe

La référence Polyvore identifie le document stocké à afficher dans la revue. Avec l'entrée Extraction par défaut, elle provient de `result['extract']['result']['polyvore_reference']`. Le nom de fichier provient de `result['extract']['result']['name']`.

Vous pouvez aussi fournir les propriétés suivantes dans les résultats personnalisés :

| Propriété | Utilisation |
| --- | --- |
| `polyvore_reference` | Référence d'un document déjà stocké et accessible dans l'organisation. N'utilisez pas un chemin local ni une URL de téléchargement. |
| `filename` | Nom facultatif affiché pour le document. Sans nom personnalisé, le module reprend le nom du résultat d'extraction ; si aucun nom n'est transmis à la revue, celle-ci utilise le nom du fichier stocké. |
| `external_id` | Identifiant métier facultatif du document dans Extract Review. |
| `due_date` | Échéance facultative au format ISO 8601, par exemple `2026-11-10T16:00:00+00:00`. |

Sans étape **Extraction**, définissez **Résultat d'extraction** sur `None` et faites renvoyer un objet à **Résultats personnalisés**. Cet objet peut fournir `polyvore_reference`. Si vous fournissez la référence uniquement avec l'expression dédiée décrite dans [Paramètres](#parametres), renvoyez au minimum `{}` dans **Résultats personnalisés**.

### Valeurs simples et groupes

Chaque élément de `values` désigne un champ du layout par `data_point_config_name`. Le `data_type` configuré dans le layout détermine la conversion et le rendu de `value`.

#### Types de valeur

Utilisez les formats canoniques suivants :

| `data_type` du layout | Format JSON recommandé et exemple valide | Conversion et rendu |
| --- | --- | --- |
| `string` | Chaîne : `"FA-0042"` | Conservée comme texte. Le layout peut l'afficher dans une zone de texte ou dans une liste de sélection. |
| `integer` | Entier JSON : `120` | Converti en entier. Le champ accepte la saisie et les calculs numériques dans l'interface. |
| `float` | Nombre JSON avec un point décimal : `120.5` | Converti en nombre décimal. N'ajoutez ni séparateur de milliers, ni symbole monétaire, ni unité. |
| `date` | Date ISO 8601 : `"2026-11-10"` | Convertie en timestamp Unix en secondes, puis affichée dans un sélecteur de date au format `AAAA-MM-JJ`. Une date-heure ISO 8601 ou un timestamp Unix en secondes sont aussi acceptés. |
| `boolean` | Booléen JSON : `true` ou `false` | Converti en booléen. Le layout peut l'afficher comme case à cocher ou interrupteur. |

Le schéma d'entrée tolère aussi plusieurs conversions génériques : chaînes numériques pour `integer` et `float`, chaînes `true`, `1`, `yes`, `false`, `0` ou `no` pour `boolean`, et timestamps numériques pour `date`. Cette tolérance ne constitue pas un format recommandé : la conversion est non stricte et une valeur non convertible peut être conservée telle quelle au lieu d'être refusée. Utilisez le type JSON canonique du tableau et validez le résultat dans la file.

Le `input_type` du layout choisit le composant d'interface ; il ne crée pas de type de donnée supplémentaire :

- `text` : saisie textuelle, ou sélecteur de date lorsque `data_type` vaut `date` ;
- `select` : liste d'options ; `value` contient la clé de l'option, pas son libellé ;
- `checkbox` et `toggle` : contrôles booléens, à utiliser avec `true` ou `false`.

Pour tous les types :

- `"value": null` fournit explicitement une valeur vide ;
- si `value` est absent de l'élément, il vaut également `null` ;
- si l'élément du champ est absent de `values`, le layout initialise ce champ avec sa valeur par défaut ou sans valeur. Un champ `date` omis et sans valeur par défaut est initialisé au timestamp Unix `0`, affiché comme `1970-01-01`. Fournissez explicitement `"value": null` pour laisser une date vide.

Un objet JSON n'est pas une valeur simple prise en charge. Une liste dans `value` représente un groupe, selon le format ci-dessous.

#### Propriétés d'une valeur

Les propriétés facultatives sont :

- `page_nb` : numéro de page entier à partir de **1** ;
- `x_min`, `x_max`, `y_min`, `y_max` : coordonnées entre **0 et 1**, directement dans l'élément. Chaque minimum doit être inférieur ou égal au maximum correspondant. Pour afficher une zone exploitable, fournissez les quatre coordonnées avec `page_nb` ;
- `index` : indice d'occurrence entier, **0** par défaut. Utilisez des indices positifs ou nuls ;
- `require_review` : demande une vérification manuelle lorsqu'il vaut `true` ;
- `review_message` : consigne affichée pour cette vérification. Sans `require_review: true`, le message est conservé mais la vérification n'est pas activée ;
- `color` : couleur de cellule au format hexadécimal `#RRGGBB` ;
- `callback_metadata` : objet de métadonnées renvoyé avec la valeur ;
- `options` : objet d'options dynamiques, par exemple `{"Y": "Oui", "N": "Non"}`. Pour une liste de sélection, `value` doit alors être une clé comme `"Y"`.

#### Groupes et indices

Lorsque le module convertit les groupes issus d'Extraction, il numérote les occurrences à partir de `0` dans chaque groupe. L'ordre est celui de la première zone localisée de chaque occurrence : page, puis haut, puis gauche. Les occurrences sans zone localisée viennent en dernier.

Pour une occurrence de groupe, fournissez un élément parent dont `value` contient les champs enfants. Utilisez le nom du groupe sur le parent, un parent par occurrence et un `index` distinct. L'indice du parent est appliqué à tous ses enfants :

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
          "value": 120.5,
          "require_review": true,
          "review_message": "Comparer le montant au contrat."
        }
      ]
    },
    {
      "data_point_config_name": "lignes",
      "index": 1,
      "value": [
        {
          "data_point_config_name": "designation",
          "value": "Support"
        },
        {
          "data_point_config_name": "montant",
          "value": 40
        }
      ]
    }
  ]
}
```

Adaptez les noms et les types au layout de la file. Un champ simple inconnu n'est pas créé et génère un avertissement sur le document. Une référence inexistante, une valeur refusée par le schéma, une couleur invalide ou des coordonnées incohérentes peuvent empêcher la création ou l'initialisation de la revue.

### Couleurs et vérification manuelle

Avec `require_review: true`, la vérification reste en attente tant que la valeur est identique à sa valeur initiale. Lorsque la valeur diffère, la vérification est indiquée comme traitée. La consigne `review_message` reste consultable dans l'infobulle.

La couleur personnalisée est utilisée seulement lorsqu'aucun état visuel prioritaire ne s'applique. Les erreurs de règles, les avertissements et une vérification manuelle encore en attente prennent donc le dessus sur `color`.

## Paramètres

| Paramètre | Explication et exemple |
| --- | --- |
| File d'attente | File Extract Review dont le layout définit les champs à revoir. |
| Résultat d'extraction | Entrée principale. Par défaut : `result['extract']`. |
| Itérer sur l'entrée | Crée une revue pour chaque objet de la liste d'entrée. Pour personnaliser chaque revue, préparez ces propriétés dans l'objet correspondant et laissez **Résultats personnalisés** vide : ce réglage ne fusionne pas un objet avec chacun des éléments de la liste. |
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
