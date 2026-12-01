# Envoyer des documents dans un Workflow

## Créer un nouveau Job

Pour envoyer un document dans un Workflow via l'API, vous avez besoin :

- d'un jeton valide (voir [Authentification](../authentification.md)) ;
- de l'identifiant du Workflow : `workflow_uuid` (chaîne, stable entre les versions) ou `workflow_id` (entier, propre à une version) ;
- du fichier à transmettre et du nom de la collection de destination.

L'exemple suivant envoie un PDF dans la collection `file` via `POST /workflows/api/v1/jobs/`. Adaptez l'adresse à votre environnement.

```python
import os
from pathlib import Path

import requests

URL_SERVER = "https://extract.workflows.recital.ai/workflows/api/v1"
headers = {"Authorization": f"Bearer {os.environ['RECITAL_API_TOKEN']}"}
workflow_uuid = "UUID_DU_WORKFLOW"
file_path = Path("document.pdf")

with file_path.open("rb") as file:
    response = requests.post(
        f"{URL_SERVER}/jobs/",
        params={"workflow_uuid": workflow_uuid},
        files={"file": (file_path.name, file, "application/pdf")},
        headers=headers,
        timeout=60,
    )
response.raise_for_status()
print(response.json())
```

La réponse contient l'identifiant du job. Vous pouvez suivre son traitement dans l'onglet [Jobs](../../workflow/jobs.md) du Workflow. La réussite de l'appel ne garantit pas la réussite du traitement lui-même.

## Configurer les notifications du job

Le filtrage par événement décrit ci-dessous est disponible à partir de la série 26.12.x. Les paramètres de notification se transmettent dans la chaîne de requête de `POST /workflows/api/v1/jobs/`, en complément de l'identifiant du Workflow.

| Paramètre | Type | Utilisation |
| --- | --- | --- |
| `webhook_url` | URL | Adresse du service qui reçoit les notifications. |
| `webhook_events` | Chaîne facultative | Événements à recevoir, séparés par des virgules sans espaces. Absent ou vide : pas de filtrage. |
| `webhook_extra_headers` | Objet JSON sérialisé, facultatif | En-têtes HTTP supplémentaires envoyés avec la notification. |
| `webhook_extra_params` | Objet JSON sérialisé, facultatif | Paramètres de requête supplémentaires envoyés avec la notification. |

Les événements de job disponibles sont :

- `start` : démarrage ;
- `state:change` : changement d'état par une étape d'état ;
- `success` : réussite ;
- `failure` : échec.

Pour recevoir uniquement les notifications de réussite et d'échec, transmettez `webhook_events=success,failure`. Le filtre concerne le job créé, pas la configuration du Workflow dans l'interface.

### Exemple : créer un job avec des notifications personnalisées

Cet exemple crée un job avec un corps JSON vide et configure les notifications. Il illustre aussi la sérialisation des paramètres supplémentaires avec `json.dumps` ; `requests` se charge de l'encodage dans l'URL.

```python
import json
import os

import requests

URL_SERVER = "https://extract.workflows.recital.ai/workflows/api/v1"
headers = {"Authorization": f"Bearer {os.environ['RECITAL_API_TOKEN']}"}

params = {
    "workflow_id": 42,
    "webhook_url": "https://integration.example/callbacks",
    "webhook_events": "success,failure",
    "webhook_extra_headers": json.dumps({"X-Integration": "recital"}),
    "webhook_extra_params": json.dumps({"source": "workflow"}),
}

response = requests.post(
    f"{URL_SERVER}/jobs/",
    params=params,
    json={},
    headers=headers,
    timeout=60,
)
response.raise_for_status()
print(response.json())
```

Remplacez `42` par l'identifiant réel de la version de Workflow et l'adresse de notification par celle de votre intégration. Évitez de transmettre des secrets dans des paramètres de requête susceptibles d'être journalisés. Les en-têtes HTTP de l'appel API (`headers`) servent à authentifier cet appel ; les en-têtes de notification (`webhook_extra_headers`) sont destinés à votre service de réception.

Pour consulter la structure des données renvoyées, voir [Workflow callback](structure-des-resultats-du-workflow.md).

## Envoyer des fichiers à un job existant

Vous pouvez envoyer des fichiers séparément via `POST /workflows/api/v1/jobs/{job_id}/files/`. Utilisez l'identifiant du job déjà créé. Le nom de chaque partie multipart indique la collection de destination.

```python
# Réutilisez URL_SERVER et headers de l'exemple précédent.
job_id = 123  # Remplacer par l'identifiant réel du job.

with open("document.pdf", "rb") as file:
    response = requests.post(
        f"{URL_SERVER}/jobs/{job_id}/files/",
        files={"file": ("document.pdf", file, "application/pdf")},
        headers=headers,
        timeout=60,
    )
response.raise_for_status()
print(response.json())
```

Cet appel ne configure pas les notifications et ne remplace pas l'appel de création du job. Vérifiez le moment de l'envoi en fonction du cycle de vie de votre Workflow.

## Référence API

Retrouvez le schéma de la route de création de job, notamment les types et les paramètres pris en charge dans votre environnement, dans le [Swagger Workflow](https://extract.workflows.recital.ai/workflows/docs#/).
