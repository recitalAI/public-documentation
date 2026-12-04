# Workflow callback

Une notification de job indique l'événement dans `event` et identifie l'exécution dans `job`. Les métadonnées personnalisées sont dans `job.custom_metadata`. Pour une notification `success`, lisez les sorties des étapes dans `data`. Les notifications `start` et `failure` n'incluent pas `data`.

Extrait d'une notification de réussite (les autres propriétés sont omises) :

```json
{
  "event": "success",
  "job": {
    "id": 123,
    "status": "success",
    "custom_metadata": "commande-0042"
  },
  "data": {}
}
```

## Structure du Workflow

Les données du Workflows vont être constituées de l'ensemble des étapes successives de ce dernier. Prenons par exemple le Workflow suivant :

<figure><img src="../../.gitbook/assets/image (3).png" alt="Exemple de Workflow"><figcaption></figcaption></figure>

Chaque étape que l'on rajoute dans le Workflow possède un paramètre "Clé de sortie", qui correspond à la clé JSON des données du Workflow.

<figure><img src="../../.gitbook/assets/image (128).png" alt="Paramètre Clé de sortie d&#x27;une étape du Workflow"><figcaption></figcaption></figure>

Voici un schéma annoté des données du Workflow après ces étapes. Les accolades contenant `...` représentent des résultats omis ; ce bloc n'est pas un document JSON à copier.

```text
{
  "classify": {...}, // Les résultats de l'étape de classification
  "split-pdf": {...}, // Les résultats de l'étape de déliassage
  "extract": {...} // Les résultats de l'étape d'extraction
}
```

## Structure d'une étape

Le contenu d'une clé de sortie n'est pas directement le résultat du module : celui-ci est encapsulé, à côté des identifiants de l'Agent et du job qui l'ont produit. Pour une étape d'extraction, le schéma annoté est le suivant :

```text
{
  "extract": {          // La clé de sortie de l'étape
    "doctype": 2028,    // Identifiant de l'Agent d'extraction
    "job": 2840990,     // Identifiant du job d'extraction
    "result": {         // Le résultat d'extraction lui-même
      "id": 2840990,
      "name": "document.pdf",
      "status": "in_workflow",
      "number_of_pages": 42,
      "values": [...],
      "groups": [...],
      "objects": [...]
    }
  }
}
```

{% hint style="warning" %}
Lors de l'intégration, pensez à descendre jusqu'à `result` pour retrouver les structures décrites dans [Structure des résultats d'extraction](../extraction/structure-des-resultats-dextraction.md) et [Structure des résultats de classification](../classification/structure-des-resultats-de-classification.md).
{% endhint %}

## Structure des étapes du Workflow

Voir [Les modules Workflow](../../workflow/les-modules-workflow.md)
