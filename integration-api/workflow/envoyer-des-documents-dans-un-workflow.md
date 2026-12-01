# Envoyer des documents dans un Workflow

## Créer un nouveau Job

La route `POST /workflows/api/v1/jobs/` crée un job et accepte un corps JSON ou `multipart/form-data`. Elle nécessite un jeton valide et autorisé (voir [Authentification](../authentification.md)). Avec un jeton utilisateur, le compte doit avoir le rôle d'administrateur d'organisation ou d'administrateur système.

Vous devez identifier le Workflow avec **un seul** des paramètres de requête suivants :

| Paramètre | Type | Effet |
| --- | --- | --- |
| `workflow_uuid` | Chaîne | UUID du Workflow, stable entre ses versions. La version active correspondante est utilisée. |
| `workflow_id` | Entier | Identifiant d'une version précise du Workflow. |
| `workflow_name` | Chaîne | Nom exact du Workflow dans l'organisation. |

L'absence d'identifiant ou l'utilisation simultanée de plusieurs identifiants renvoie une erreur `422`. Un Workflow introuvable renvoie `404` ; un Workflow qui ne peut pas être instancié renvoie `412`.

### Exemple minimal avec un fichier

L'exemple suivant envoie un PDF dans la collection `file`. Le nom de la partie multipart devient le nom de la collection dans le job.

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

Comme `start` vaut `true` par défaut, le job démarre après la création et l'enregistrement du fichier.

## Paramètres de création

Tous les paramètres du tableau suivant se transmettent dans la chaîne de requête, pour un corps JSON comme pour un corps multipart.

| Paramètre | Type | Obligatoire | Défaut | Effet et interactions |
| --- | --- | --- | --- | --- |
| `workflow_id`, `workflow_uuid` ou `workflow_name` | Entier ou chaîne | Oui, exactement un | Aucun | Sélectionne le Workflow comme décrit ci-dessus. |
| `start` | Booléen | Non | `true` | `true` démarre le job ; `false` crée le job sans l'exécuter. Démarrez-le ensuite avec `POST /workflows/api/v1/jobs/{job_id}/start`. |
| `delay` | Entier, en secondes | Non | Aucun | Retarde la tâche d'exécution lorsque `start=true`. Le job passe néanmoins à l'état démarré et l'événement `start` est envoyé avant ce délai. Avec `start=false`, la valeur n'est pas conservée : transmettez de nouveau `delay` lors de l'appel à `/start`. |
| `custom_metadata` | Chaîne de 512 caractères au maximum | Non | `null` | Associe une valeur libre au job ; elle figure aussi dans les notifications du job. |
| `is_test` | Booléen | Non | `false` | Marque le job comme job de test. Cette valeur figure dans les réponses, les notifications et les traces, et elle est transmise aux éventuels sous-Workflows. |
| `parent_id` | Entier | Non | `null` | Rattache le job à un job parent. Ce paramètre sert notamment aux sous-Workflows ; ne l'utilisez que si vous gérez cette relation. |
| `references` | Chaîne contenant un tableau JSON | Non | `null` | Ajoute des fichiers déjà présents dans le stockage, sans renvoyer leurs octets. Chaque objet contient `collection` et `reference`. Ce paramètre peut être combiné avec des fichiers multipart. |

Le handler accepte aussi le paramètre de requête `source` (`api`, `cron` ou `imap`), avec `api` par défaut, mais le masque du schéma OpenAPI. Il s'agit d'un paramètre interne de sélection du point d'entrée : ne le définissez pas dans une intégration cliente.

### Données initiales et fichiers

Le format du corps détermine la manière de transmettre les données initiales et les fichiers :

| Encodage | Données initiales | Fichiers |
| --- | --- | --- |
| `application/json` | Le corps complet doit être un objet JSON. Un corps absent ou vide produit `{}`. Un tableau, une chaîne ou une autre valeur JSON est refusé. | Aucun fichier dans cet appel. |
| `multipart/form-data` | Partie facultative nommée `data`, avec un nom de fichier et le type de contenu `application/json`. Son contenu doit être un objet JSON. | Toutes les autres parties doivent avoir un nom de fichier. Le nom de la partie devient la collection ; plusieurs fichiers peuvent utiliser le même nom de collection. |

Les champs multipart simples sans nom de fichier ne sont pas acceptés : placez les paramètres de création dans la chaîne de requête. Les noms de fichiers contenant notamment un chemin comme `../document.pdf` sont refusés.

Le schéma OpenAPI multipart affiche seulement les collections génériques `file`, `email` et `attachments`, ainsi que `data`. Le handler accepte pourtant n'importe quel nom de collection pour les parties contenant un fichier. Le schéma est donc illustratif et non exhaustif sur ce point.

## Configurer les notifications du job

Les paramètres de notification sont facultatifs et se transmettent également dans la chaîne de requête. Sans `webhook_url`, aucune notification d'exécution n'est envoyée, même si les autres paramètres `webhook_*` sont présents.

| Paramètre | Type | Défaut | Effet et interactions |
| --- | --- | --- | --- |
| `webhook_url` | Chaîne | `null` | URL appelée en `POST` pour les événements du job. |
| `webhook_events` | Chaîne | `null` | Liste séparée par des virgules. Absent ou vide : tous les événements sont envoyés. La comparaison est exacte ; utilisez les valeurs ci-dessous sans espaces. |
| `webhook_token` | Chaîne | `null` | Jeton ajouté à la notification selon `webhook_auth_type`. |
| `webhook_auth_type` | `bearer`, `header` ou `param` | `bearer` | `bearer` envoie `Bearer <jeton>` dans l'en-tête choisi ; `header` envoie le jeton brut dans cet en-tête ; `param` l'ajoute à la chaîne de requête. |
| `webhook_auth_header` | Chaîne | `Authorization` | Nom de l'en-tête utilisé avec `bearer` ou `header`. Sans effet avec `param`. |
| `webhook_auth_param` | Chaîne | `token` | Nom du paramètre de requête utilisé avec `param`. Sans effet avec `bearer` ou `header`. |
| `webhook_extra_headers` | Chaîne contenant un objet JSON | `null` | En-têtes HTTP supplémentaires de la notification. Un JSON invalide est ignoré sans erreur de validation. |
| `webhook_extra_params` | Chaîne contenant un objet JSON | `null` | Paramètres de requête supplémentaires de la notification. Un JSON invalide est ignoré sans erreur de validation. |

Les événements émis pour un job sont :

- `start` : démarrage du job ;
- `state:change` : changement d'état produit par une étape d'état ;
- `success` : réussite du job ;
- `failure` : échec du job.

Par exemple, `webhook_events=success,failure` limite les notifications aux deux événements de fin. Le filtre concerne uniquement le job créé, pas la configuration du Workflow dans l'interface.

Les paramètres étant placés dans l'URL de création, traitez `webhook_token` et les valeurs sensibles avec les précautions adaptées aux journaux et outils intermédiaires de votre environnement. Les en-têtes HTTP de l'appel API (`headers` dans les exemples) authentifient l'appel à reciTAL ; les paramètres `webhook_*` configurent l'appel sortant vers votre service.

### Exemple : créer un job avec des notifications personnalisées

Cet exemple complet combine les données initiales, plusieurs fichiers, une référence de fichier existante, les options d'exécution et une notification authentifiée par paramètre de requête. Remplacez ou retirez `parent_id` et `references` s'ils ne correspondent pas à votre scénario.

```python
import json
import os
from contextlib import ExitStack
from pathlib import Path

import requests

URL_SERVER = "https://extract.workflows.recital.ai/workflows/api/v1"
headers = {"Authorization": f"Bearer {os.environ['RECITAL_API_TOKEN']}"}
paths = [Path("facture.pdf"), Path("annexe.pdf")]

params = {
    # Utilisez exactement un identifiant de Workflow.
    "workflow_uuid": "UUID_DU_WORKFLOW",
    "start": True,
    "delay": 10,
    "custom_metadata": "commande-2026-0042",
    "is_test": False,
    "parent_id": 123,
    "references": json.dumps(
        [{"collection": "pieces_jointes", "reference": "REFERENCE_EXISTANTE"}]
    ),
    "webhook_url": "https://integration.example/callbacks",
    "webhook_events": "start,state:change,success,failure",
    "webhook_token": os.environ["WEBHOOK_TOKEN"],
    "webhook_auth_type": "param",
    "webhook_auth_param": "callback_token",
    "webhook_extra_headers": json.dumps({"X-Integration": "recital"}),
    "webhook_extra_params": json.dumps({"source": "workflow"}),
}
initial_data = {
    "customer_id": "client-42",
    "priority": "high",
}

with ExitStack() as stack:
    files = [
        (
            "data",
            ("data.json", json.dumps(initial_data), "application/json"),
        )
    ]
    files.extend(
        (
            "pieces_jointes",
            (path.name, stack.enter_context(path.open("rb")), "application/pdf"),
        )
        for path in paths
    )
    response = requests.post(
        f"{URL_SERVER}/jobs/",
        params=params,
        files=files,
        headers=headers,
        timeout=60,
    )

response.raise_for_status()
print(response.json())
```

Pour authentifier la notification dans un en-tête plutôt que dans l'URL, utilisez par exemple `webhook_auth_type="header"` et `webhook_auth_header="X-Webhook-Token"`. Avec le type par défaut `bearer`, l'en-tête vaut par défaut `Authorization: Bearer <webhook_token>`.

## Réponse et démarrage effectif

Une création acceptée renvoie HTTP `200` avec le job, notamment son `id`, ses dates, le Workflow, l'étape courante, `parent_id`, `custom_metadata`, `is_test`, `state`, `status` et les données initiales dans `data`.

Avec `start=true`, le handler crée d'abord le job et ses fichiers, puis appelle son démarrage avant de répondre. Le travail des étapes reste asynchrone. Une réponse `200` confirme donc la création du job, pas la réussite de son traitement ; vérifiez `status` et suivez le job dans l'onglet [Jobs](../../workflow/jobs.md) du Workflow. Les notifications `success` et `failure` permettent aussi de suivre son résultat.

Avec `start=false`, la réponse contient un job sans étape ni état d'exécution. Après vos éventuels envois de fichiers, démarrez-le explicitement :

```python
response = requests.post(
    f"{URL_SERVER}/jobs/{job_id}/start",
    params={"delay": 10},  # Facultatif.
    headers=headers,
    timeout=60,
)
response.raise_for_status()
```

## Envoyer des fichiers à un job existant

La route `POST /workflows/api/v1/jobs/{job_id}/files/` accepte uniquement `multipart/form-data`. Comme lors de la création, le nom de chaque partie indique la collection et chaque partie doit avoir un nom de fichier. La réponse HTTP `200` contient la liste des fichiers ajoutés.

```python
from pathlib import Path

file_path = Path("document.pdf")
job_id = 123

with file_path.open("rb") as file:
    response = requests.post(
        f"{URL_SERVER}/jobs/{job_id}/files/",
        files={"file": (file_path.name, file, "application/pdf")},
        headers=headers,
        timeout=60,
    )
response.raise_for_status()
print(response.json())
```

Pour garantir que les fichiers sont disponibles dès la première étape, créez le job avec `start=false`, envoyez les fichiers, puis appelez `/jobs/{job_id}/start`. Si le job est déjà démarré, les fichiers sont bien ajoutés, mais leur disponibilité pour une étape en cours dépend du moment de l'envoi.

Pour consulter la structure des notifications, voir [Workflow callback](structure-des-resultats-du-workflow.md).

## Référence API

Retrouvez le schéma de la route dans le [Swagger Workflow](https://extract.workflows.recital.ai/workflows/docs#/). Sur la version 26.12.8 inspectée, le schéma multipart ne reflète pas les noms de collection arbitraires acceptés par le handler et le paramètre interne `source` est volontairement absent du schéma.
