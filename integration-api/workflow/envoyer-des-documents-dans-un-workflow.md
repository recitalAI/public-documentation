# Envoyer des documents dans un Workflow

## Créer un nouveau Job

La route `POST /workflows/api/v1/jobs/` crée un job et accepte un corps JSON ou `multipart/form-data`. Elle nécessite un jeton valide et autorisé (voir [Authentification](../authentification.md)). Avec un jeton utilisateur, le compte doit avoir le rôle d'administrateur d'organisation ou d'administrateur système.

Vous devez identifier le Workflow avec **un seul** des paramètres de requête suivants :

| Paramètre | Type | Effet |
| --- | --- | --- |
| `workflow_uuid` | Chaîne | UUID du Workflow, stable entre ses versions. La version active correspondante est utilisée. |
| `workflow_id` | Entier | Identifiant d'une version précise du Workflow. |
| `workflow_name` | Chaîne | Nom exact du Workflow dans l'organisation. Sélectionne sa version active. |

L'absence d'identifiant ou l'utilisation simultanée de plusieurs identifiants renvoie une erreur `422`. Si le sélecteur ne trouve aucune version, l'API renvoie `404`. Si la version trouvée ne peut pas être instanciée (`Workflow is not instantiatable.`), l'API renvoie `412`. Une version archivée est un exemple de version non instanciable.

### Exemple minimal avec un fichier

L'exemple suivant envoie un PDF dans la collection `file`. Le nom de la partie multipart devient le nom de la collection dans le job. Si le Workflow comporte des étapes **Sources**, il doit comporter une source **API** pour démarrer depuis cet appel.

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
| `delay` | Entier, en secondes | Non | Aucun | Retarde la tâche d'exécution lorsque `start=true`. Le statut passe à `running` et la notification `start`, si elle est configurée et retenue par le filtre, est tentée avant ce délai. Avec `start=false`, la valeur n'est pas conservée : transmettez de nouveau `delay` lors de l'appel à `/start`. |
| `custom_metadata` | Chaîne de 512 caractères au maximum | Non | `null` | Associe une valeur libre au job ; elle figure aussi dans les notifications du job. |
| `is_test` | Booléen | Non | `false` | Marque le job comme job de test. Cette valeur figure dans les réponses, les notifications et les traces, et elle est transmise aux éventuels sous-Workflows. |

Les paramètres `parent_id` et `source` sont réservés aux mécanismes internes, notamment aux sous-Workflows et à l'identification du point d'entrée. Ne les définissez pas dans une intégration cliente.

### Données initiales et fichiers

Le format du corps détermine la manière de transmettre les données initiales et les fichiers :

| Encodage | Données initiales | Fichiers |
| --- | --- | --- |
| `application/json` | Le corps complet doit être un objet JSON. Un corps absent ou vide produit `{}`. Un tableau, une chaîne ou une autre valeur JSON est refusé. | Aucun fichier dans cet appel. |
| `multipart/form-data` | Partie facultative nommée `data`, avec un nom de fichier et le type de contenu `application/json`. Son contenu doit être un objet JSON. | Toutes les autres parties doivent avoir un nom de fichier. Le nom de la partie devient la collection ; plusieurs fichiers peuvent utiliser le même nom de collection. |

Placez les paramètres de création dans la chaîne de requête. L'API renvoie `422` si les données initiales ne sont pas un objet JSON valide. Elle renvoie `400` notamment pour une partie fichier non vide sans nom de fichier ou pour un nom de fichier refusé, par exemple `../document.pdf`. Un rejet du multipart peut laisser un job créé sans le démarrer. Vérifiez les jobs avant de renvoyer la requête.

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
| `webhook_extra_headers` | Chaîne contenant un objet JSON | `null` | En-têtes HTTP supplémentaires de la notification. |
| `webhook_extra_params` | Chaîne contenant un objet JSON | `null` | Paramètres de requête supplémentaires de la notification. |

Sérialisez un objet JSON pour chacun de ces deux paramètres. Une chaîne qui ne peut pas être décodée en JSON est ignorée. Un tableau JSON, par exemple `[]`, est décodable mais n'est pas un objet et n'est pas accepté. Pour les en-têtes HTTP, utilisez des valeurs textuelles.

Les événements émis pour un job sont :

- `start` : démarrage du job ;
- `state:change` : changement d'état produit par une étape d'état ;
- `success` : réussite du job ;
- `failure` : échec du job.

Par exemple, `webhook_events=success,failure` limite les notifications aux deux événements de fin. Le filtre concerne uniquement le job créé, pas la configuration du Workflow dans l'interface.

Les paramètres étant placés dans l'URL de création, traitez `webhook_token` et les valeurs sensibles avec les précautions adaptées aux journaux et outils intermédiaires de votre environnement. Les en-têtes HTTP de l'appel API (`headers` dans les exemples) authentifient l'appel à reciTAL ; les paramètres `webhook_*` configurent l'appel sortant vers votre service.

### Exemple : créer un job avec des notifications personnalisées

Cet exemple transmet des données initiales et joint deux PDF dans la collection `pieces_jointes`. Il demande une notification à la fin du traitement, que le job réussisse ou échoue. Adaptez le nom de la collection et l'URL de réception à votre intégration.

```python
import json
import os
from pathlib import Path

import requests

URL_SERVER = "https://extract.workflows.recital.ai/workflows/api/v1"
headers = {"Authorization": f"Bearer {os.environ['RECITAL_API_TOKEN']}"}
invoice_path = Path("facture.pdf")
appendix_path = Path("annexe.pdf")

params = {
    # Utilisez exactement un identifiant de Workflow.
    "workflow_uuid": "UUID_DU_WORKFLOW",
    "start": True,
    "delay": 10,
    "custom_metadata": "commande-2026-0042",
    "is_test": False,
    "webhook_url": "https://integration.example/callbacks",
    "webhook_events": "success,failure",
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

with invoice_path.open("rb") as invoice, appendix_path.open("rb") as appendix:
    files = [
        ("data", ("data.json", json.dumps(initial_data), "application/json")),
        ("pieces_jointes", (invoice_path.name, invoice, "application/pdf")),
        ("pieces_jointes", (appendix_path.name, appendix, "application/pdf")),
    ]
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

Une réponse HTTP `200` confirme la création du job, pas la réussite du traitement. Relevez son `id` pour le retrouver dans l'onglet [Jobs](../../workflow/jobs.md) du Workflow et consultez `status` pour connaître son statut d'exécution. La réponse contient aussi les dates, le Workflow, l'étape courante, `parent_id`, `custom_metadata`, `is_test`, `state` et les données initiales dans `data`.

Avec `start=true`, l'API crée le job, enregistre ses fichiers et tente de le démarrer avant de répondre. Les étapes s'exécutent de façon asynchrone. Si l'envoi de la notification `start` déclenche une exception avant la mise en file, le job passe en `failure` et les étapes ne démarrent pas. Avant de renvoyer une requête après une erreur, consultez les jobs : l'appel peut avoir créé un job. Les notifications `success` et `failure` permettent de suivre le résultat du traitement.

<a id="envoyer-des-fichiers-a-un-job-existant"></a>

Avec `start=false`, la réponse contient un job au statut `created`, avec `step_id` et `started_at` à `null`. Vous pouvez ensuite le démarrer avec `POST /workflows/api/v1/jobs/{job_id}/start` ; le paramètre de requête facultatif `delay` applique alors le délai de démarrage. Pour joindre des fichiers dans l'appel de création, utilisez le [corps multipart](#donnees-initiales-et-fichiers).

Consultez la [structure des résultats du Workflow](structure-des-resultats-du-workflow.md) pour interpréter le contenu des notifications.

## Référence API

Retrouvez le schéma de la route dans le [Swagger Workflow](https://extract.workflows.recital.ai/workflows/docs#/). Le schéma multipart montre quelques noms de collection à titre d'exemple ; l'API accepte aussi les noms de collection de votre Workflow.
