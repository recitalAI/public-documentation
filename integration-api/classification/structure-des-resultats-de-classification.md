# Structure des résultats de classification

{% hint style="info" %}
Les structures ci-dessous sont celles renvoyées par l'API de classification. Appelée depuis une étape de Workflow, la même structure est encapsulée sous la clé de sortie de l'étape — voir [Structure des résultats du Workflow](../workflow/structure-des-resultats-du-workflow.md).
{% endhint %}

## Classification simple

`prediction.label` contient la catégorie retenue par le classifieur ; `prediction.probabilities` contient les scores par catégorie. Pour un modèle entraîné avec un seuil configuré, le classifieur peut renvoyer `Unknown` si le seuil n'est pas atteint. Utilisez `label` pour connaître le résultat plutôt que de le recalculer à partir des scores.

La structure annotée ci-dessous est illustrative ; ce n'est pas un document JSON à copier.

```text
{
    "correction_external_link": null // URL public vers la revue de classification si activée
    "token": null,
    "status": "finished",
    "prediction": {
        "filename": "....",
        "model": "...", // Le nom du modèle utilisé
        "discarded": false, // Utile pour la review de classification
        "discard_reason": null, // Utile pour la review de classification
        "probabilities": { // Les probabilités pour chaque catégorie
            "Label1": 0.08173,
            "Label2": 0.01386,
            "Label3": 0.90441
        },
        "pages": [...], // Ne pas utiliser
        "label": "Label3" // La catégorie prédite par le modèle
    },
    "document": {
        "id": int, // Identifiant de la classification
        "type_": "doc",
        "org_id": int, // Identifiant de l'organisation
        "agent_id": int // Identifiant de l'agent de classification
    },
    "review_details": { // Utile pour la revue de classification
        "verified_by_id": null,
        "verified_by": "unknown",
        "verified_at": null,
        "opened_at": null,
        "manual_corrections": 0,
        "reviewer_comment": null
    }
}
```

## Déliassage (Classification page à page)

Structure annotée (non exécutable) :

```text
{
    "correction_external_link": null // URL public vers la revue de classification si activée
    "token": null,
    "status": "finished",
    "prediction": {
        "filename": "....",
        "model": "...", // Le nom du modèle utilisé
        "discarded": false, // Utile pour la review de classification
        "discard_reason": null, // Utile pour la review de classification
        "probabilities": {}, // Ne pas utiliser
        "pages": [
        {
            "page_number": 1,
            "discarded": false, // Utile pour la review de classification
            "discard_reason": null, // Utile pour la review de classification
            "label": "Label3", // La catégorie de la page prédite par le modèle de classification
            "probabilities": { // Les probabilités pour chaque catégorie
                "Label1": 0.08173,
                "Label2": 0.01386,
                "Label3": 0.90145,
            }
        },
        {
             "page_number": 2,
             ....
        }
        ],
        "labels": ["Label3", "Label1", "Label2"] // Les catégories de chaque page prédites par le modèle
    },
    "document": {
        "id": int, // Identifiant de la classification
        "type_": "doc",
        "org_id": int, // Identifiant de l'organisation
        "agent_id": int // Identifiant de l'agent de classification
    },
    "review_details": { // Utile pour la revue de classification
        "verified_by_id": null,
        "verified_by": "unknown",
        "verified_at": null,
        "opened_at": null,
        "manual_corrections": 0,
        "reviewer_comment": null
    }
}
```



