---
description: Écrire, exécuter et diagnostiquer un traitement Python dans un Workflow.
---

# Module Workflow : Code personnalisé

**Code personnalisé** exécute une fonction Python pour un traitement propre à votre Workflow : calcul, transformation ou contrôle qui ne se configure pas simplement avec un module standard. Préférez un [module Workflow dédié](../les-modules-workflow.md) lorsqu'il répond déjà au besoin, par exemple pour extraire ou classer un document.

## Écrire la fonction

Le code doit définir `execute_action(job, input)` et renvoyer **deux valeurs** : un état `StepActionType` et un dictionnaire de données. Exemple minimal à copier dans l'éditeur du module :

```python
def execute_action(job, input):
    return StepActionType.done, {}
```

La fonction s'exécute de façon synchrone : elle doit finir et renvoyer son résultat pendant l'exécution du module. `StepActionType.done` termine l'étape et laisse suivre les transitions automatiques. `StepActionType.error` met l'étape et le job en échec ; utilisez-le pour un contrôle métier bloquant :

```python
def execute_action(job, input):
    if input is None:
        return StepActionType.error, {}
    return StepActionType.done, {"valide": True}
```

Ne modifiez pas `job.data` pour transmettre des données : `job` est une vue de l'état du job au moment de l'appel ; seules les valeurs renvoyées sont propagées au Workflow.

## Utiliser `job` et `input`

### Choisir la valeur de `input`

**Expression d'entrée** choisit une valeur qui est transmise à la fonction Python dans l'argument `input`. Les noms ci-dessous sont disponibles **dans cette expression**, pas automatiquement comme variables dans `execute_action(job, input)` :

| Dans Expression d'entrée | Ce que cela représente et quand l'utiliser | Dans la fonction Python |
| --- | --- | --- |
| `data` | Données courantes du Workflow, enrichies par les étapes précédentes. Utilisez `data['completude_dossier']` pour transmettre une valeur déjà produite. | `job.data` (dictionnaire, ou `None` si aucune donnée n'a encore été produite). |
| `custom_metadata` | Métadonnées personnalisées associées au job : contexte fourni par l'appelant, à garder distinct des données produites par le Workflow. Sélectionnez `custom_metadata` si le code doit exploiter ce contexte. | `job.custom_metadata` (texte, ou `None`). |
| `files` | Références des fichiers du job, regroupées par collection. Utilisez `[f.name for f in files['file']]` pour sélectionner les noms des documents de la collection `file`. | Pas d'attribut `job.files` documenté : transmettez les noms par `input`, puis lisez les fichiers comme indiqué plus bas. |

`job` est une vue du job disponible directement dans la fonction Python ; `job.state` donne son état courant et `job.id` son identifiant. L'expression, elle, est évaluée **avant** l'appel : son résultat devient `input`. Sans **Itérer sur l'entrée**, la fonction reçoit ce résultat en une seule fois ; avec cette option, si l'expression sélectionne une liste, chaque appel reçoit séparément un élément dans `input`. L'expression peut aussi être `None` pour transmettre la valeur `None`. Une clé absente dans une expression avec `[...]` provoque une erreur ; choisissez une expression adaptée aux données du job.

Sans itération, transmettez généralement un seul objet, souvent un dictionnaire comme `data['donnees_financieres']`. Avec itération, sélectionnez généralement une liste, par exemple les noms des documents avec `[f.name for f in files['file']]` ; chaque appel recevra un nom. Il s'agit de conseils de configuration, pas de restrictions de type : sans itération, le code peut aussi recevoir un nombre ou une liste entière. L'itération s'applique aux listes ; l'association de deux séquences avec `zip(...)` est expliquée plus bas.

| Paramètre | Utilisation |
| --- | --- |
| Expression d'entrée | Choisit la valeur transmise à `input`, par exemple `data['completude_dossier']`. |
| Itérer sur l'entrée | Appelle séparément la fonction pour chaque élément d'une liste sélectionnée par l'expression. Sans cette option, la liste entière est transmise à un seul appel. |

Dans une expression, chaque référence de `files['file']` porte notamment `collection` (ici `file`) et `name` (le nom du fichier). La référence brute n'est **pas** le contenu du fichier et ne fournit pas un objet fichier utilisable tel quel dans la fonction : transmettez son nom par l'expression, puis ouvrez le fichier comme indiqué dans [Lire les fichiers du job](#lire-les-fichiers-du-job).

### Distinguer un job de test avec `job.is_test`

Dans `execute_action(job, input)`, `job.is_test` est un booléen Python : `True` pour un job de test, `False` pour un job de production. Cette valeur correspond à la distinction **Live / Test** de l'[onglet Jobs](../jobs.md#consulter-les-jobs) et reste celle du job pendant son exécution. Vous pouvez l'utiliser dans une condition pour adapter le traitement, par exemple renvoyer un résultat différent selon le mode :

```python
def execute_action(job, input):
    if job.is_test:
        return StepActionType.done, {"mode": "test"}
    return StepActionType.done, {"mode": "live"}
```

## Renvoyer des données au Workflow

Le dictionnaire renvoyé en deuxième position est fusionné dans `job.data`. Les dictionnaires imbriqués sont fusionnés récursivement ; les listes et les valeurs simples remplacent les valeurs précédentes de même clé. Une étape ultérieure accède au résultat avec, par exemple, `data['score']`. Ce module n'a pas de **Clé de sortie** ordinaire : choisissez vous-même les clés du dictionnaire renvoyé.

Par exemple, si `job.data` contient `{"client": {"nom": "Ada", "score": 1}, "tags": ["ancien"]}`, le retour `(StepActionType.done, {"client": {"score": 2}, "tags": ["nouveau"]})` conserve `client.nom`, remplace `client.score` par `2` et remplace la liste `tags`.

Avec **Itérer sur l'entrée**, les dictionnaires des appels réussis sont regroupés par clé en listes ordonnées. Pour une liste de deux éléments, deux retours `{"total": 12}` et `{"total": 18}` donnent `data['total'] == [12, 18]`. Renvoyez les mêmes clés à chaque itération pour obtenir des listes cohérentes.

### Exemple : calculer une décision

**Expression d'entrée** : `data['donnees_financieres']` (dictionnaire contenant `montant` et `seuil`). Sans itération :

```python
def execute_action(job, input):
    montant = float(input["montant"])
    seuil = float(input["seuil"])
    return StepActionType.done, {"decision": {"revision_requise": montant > seuil}}
```

Une étape suivante peut exploiter `data['decision']['revision_requise']` dans sa configuration ou une transition. Adaptez les noms des champs à vos données.

### Exemple : examiner chaque document PDF

Pour analyser séparément des PDF de la collection `file`, définissez **Expression d'entrée** sur `[f.name for f in files['file']]` et activez **Itérer sur l'entrée**. Chaque appel reçoit dans `input` le nom d'un PDF ; le code lit le document et repère les pages contenant une expression à contrôler :

```python
from pathlib import Path
from PyPDF2 import PdfReader


def execute_action(job, input):
    fichier = Path("files/file") / input
    pdf = PdfReader(str(fichier))
    pages_a_controler = [
        numero for numero, page in enumerate(pdf.pages, start=1)
        if "signature" in (page.extract_text() or "").lower()
    ]
    return StepActionType.done, {
        "analyse_pdf": {"nom": input, "pages": len(pdf.pages), "pages_a_controler": pages_a_controler}
    }
```

`data['analyse_pdf']` devient une liste de résultats, dans l'ordre des fichiers sélectionnés. Utilisez l'itération lorsqu'un élément demande un traitement significatif ; pour des transformations rapides d'une simple liste Python, traitez plutôt la liste en un seul appel lorsque c'est possible.

### Associer chaque fichier à ses données

Pour rechercher une expression différente dans chaque PDF, définissez **Expression d'entrée** sur `zip([f.name for f in files['file']], data['documents'])` et activez **Itérer sur l'entrée**. `zip(...)` associe les éléments de même position ; chaque appel reçoit un couple `(nom_du_fichier, données)`. Les deux listes doivent correspondre dans le même ordre : `zip(...)` s'arrête à la plus courte. Ici chaque élément de `data['documents']` contient un champ `terme_a_verifier` :

```python
from pathlib import Path
from PyPDF2 import PdfReader


def execute_action(job, input):
    nom_du_fichier, donnees = input
    pdf = PdfReader(str(Path("files/file") / nom_du_fichier))
    terme = donnees["terme_a_verifier"].lower()
    pages = [
        numero for numero, page in enumerate(pdf.pages, start=1)
        if terme in (page.extract_text() or "").lower()
    ]
    return StepActionType.done, {"verification": {"nom": nom_du_fichier, "pages": pages}}
```

Une expression `zip(files['file'], data['documents'])` peut être évaluée, mais la référence de fichier brute n'arrive pas comme objet fichier exploitable dans le code Python. Sélectionnez `f.name` dans l'expression comme ci-dessus, puis ouvrez le document par son nom.

## Lire les fichiers du job

Les fichiers du job sont accessibles en lecture pendant l'exécution sous `files/<collection>/<nom du fichier>`. La collection `file` contient par exemple les documents fournis à l'entrée du job ; d'autres modules peuvent produire d'autres collections. `files['file']` dans **Expression d'entrée** sélectionne des références, pas un chemin à ouvrir directement. Pour un traitement de la collection `file`, sélectionnez `None` comme expression et parcourez les fichiers disponibles :

```python
from pathlib import Path


def execute_action(job, input):
    noms = []
    for fichier in sorted(Path("files/file").iterdir()):
        if fichier.is_file():
            contenu = fichier.read_bytes()
            noms.append({"nom": fichier.name, "octets": len(contenu)})
    return StepActionType.done, {"fichiers_analyses": noms}
```

Ce code suppose qu'une collection `file` existe ; adaptez-la à la collection utilisée par votre Workflow. Pour de gros fichiers, lisez progressivement plutôt que de charger tout le contenu avec `read_bytes()`. Les fichiers que votre code crée localement sont temporaires : ils ne deviennent pas automatiquement des fichiers du job. Utilisez l'[API des fichiers du job](#utiliser-les-api-recital-avec-librecital) pour joindre un fichier produit au job.

## Lire une Ressource

Les **Ressources** sont des fichiers mis à disposition dans l'espace **Ressources** de reciTAL. Utilisez leur chemin relatif, dossiers et nom compris, sous `resources/`. Par exemple, après avoir ajouté une Ressource nommée `regles/seuil.txt` contenant un nombre :

```python
from pathlib import Path


def execute_action(job, input):
    seuil = float(Path("resources/regles/seuil.txt").read_text(encoding="utf-8").strip())
    montant = float(input)
    return StepActionType.done, {"depasse_seuil": montant > seuil}
```

Définissez **Expression d'entrée** sur `data['montant']`. Respectez la casse et les dossiers du nom de la Ressource ; si le fichier manque ou ne contient pas un nombre, la fonction échoue et l'erreur apparaît dans l'historique du job. La lecture n'altère pas la Ressource d'origine.

## Adapter la configuration entre plusieurs environnements

Pour garder le même **Code personnalisé** (Custom Code) entre un environnement de développement et un environnement de production (dev / prod), séparez du code les valeurs de configuration **non sensibles** : UUID du Workflow cible, adresse d'une API externe ou seuil de traitement. Les **Ressources** appartiennent à leur organisation. Créez dans chacune une Ressource au même chemin relatif, `config/environnement.json`, avec des valeurs différentes. Le [transfert avec dépendances](../../autres/import-export.md) peut inclure les Ressources détectées ou sélectionnées. À l'import, une Ressource différente au même chemin est conservée par défaut, ou remplacée si la mise à jour est activée : vérifiez que les valeurs de la destination restent appropriées.

Par exemple, dans l'organisation de développement, le contenu de `config/environnement.json` peut être :

```json
{"target_workflow_uuid": "11111111-1111-4111-8111-111111111111", "api_base_url": "https://api-dev.example.com", "seuil": 50}
```

Dans l'organisation de production, conservez le même chemin avec un contenu propre à la production :

```json
{"target_workflow_uuid": "22222222-2222-4222-8222-222222222222", "api_base_url": "https://api-prod.example.com", "seuil": 80}
```

Le même code lit alors la Ressource de l'organisation où le job s'exécute. Définissez **Expression d'entrée** sur `data['montant']`, sans activer **Itérer sur l'entrée** :

```python
import json
from pathlib import Path


def execute_action(job, input):
    config = json.loads(Path("resources/config/environnement.json").read_text(encoding="utf-8"))
    return StepActionType.done, {
        "depasse_seuil": float(input) > config["seuil"],
        "workflow_cible": config["target_workflow_uuid"],
        "api_base_url": config["api_base_url"],
    }
```

Les valeurs ci-dessus sont fictives et non sensibles. Vérifiez que la Ressource existe dans chaque organisation avant d'exécuter le Workflow ; les données renvoyées seront visibles dans le job. Pour la lecture des fichiers, voir [Lire une Ressource](#lire-une-ressource).

**Identifiants (credentials) et secrets :** ne confondez pas cette configuration avec un coffre à secrets. Une Ressource est un fichier ordinaire : son contenu peut être consulté ou téléchargé par les personnes autorisées à gérer les Ressources de l'organisation et lu par le Code personnalisé. Il n'est pas masqué comme un secret. Pour un appel avec `requests` à une API externe exigeant un token, une clé API (API key) ou un `client_id` / `client_secret`, ne mettez pas ces identifiants dans cette Ressource de configuration ni en clair dans le code ou les sorties de `print()`. Le module ne propose pas de gestion client de variables d'environnement arbitraires ni de secrets masqués. Si votre intégration nécessite des identifiants, [contactez l'équipe reciTAL](../../contact/nous-contacter.md) pour définir une solution adaptée avant de la déployer ; une Ressource contenant des identifiants reste un fichier consultable, pas un stockage de secrets dédié.

Pour l'authentification aux API reciTAL, utilisez [librecital.Client](#utiliser-les-api-recital-avec-librecital). Il prend en charge les appels vers les services Authentification, Extract et Workflows. Ne codez pas de jeton ou d'adresse interne reciTAL en dur.

## Utiliser les API reciTAL avec `librecital`

Dans le module **Code personnalisé**, `librecital.Client` permet d'appeler les API reciTAL avec l'authentification de l'organisation, sans renseigner vous-même une adresse, un jeton ou un en-tête `Authorization`. Instanciez-le avec `Client()` : ne fournissez pas de `base_url` pour ces appels internes.

Le client sélectionne automatiquement le service d'après le début du chemin : utilisez les routes canoniques `/auth/api/...` pour l'authentification, `/extract/api/...` pour Extract et `/workflows/api/...` pour Workflows. Il reprend les opérations usuelles de `httpx.Client`, notamment `get()`, `post()` et `put()` ; vérifiez toujours la réponse avec `raise_for_status()`.

### Remplacer une Ressource JSON

Le dossier local `resources/` est une copie préparée pour l'exécution en cours. Modifier cette copie avec `Path.write_text()` ne modifie pas la Ressource persistante. Pour qu'une modification soit visible dans l'espace **Ressources** et lors des futures exécutions, utilisez l'API des Ressources :

| Opération | Méthode et route | Contenu |
| --- | --- | --- |
| Lire | `GET /auth/api/v1/resources/files/content/` avec le paramètre `path` | Contenu de la Ressource. |
| Créer | `POST /auth/api/v1/resources/files/` avec le paramètre facultatif `folder` | Multipart dont le champ fichier est `file_in`. La création échoue si le chemin existe déjà. |
| Remplacer | `PUT /auth/api/v1/resources/files/` avec le paramètre `path` | Nouveau contenu binaire (`application/octet-stream`). Le remplacement échoue si le chemin n'existe pas. |

Cet exemple lit `config/compteurs.json`, incrémente le compteur `executions`, puis remplace la Ressource en encodant explicitement le JSON en UTF-8 :

```python
import json

from librecital import Client


CHEMIN_RESSOURCE = "config/compteurs.json"


def execute_action(job, input):
    with Client() as client:
        response = client.get(
            "/auth/api/v1/resources/files/content/",
            params={"path": CHEMIN_RESSOURCE},
        )
        response.raise_for_status()
        compteurs = json.loads(response.content.decode("utf-8"))
        compteurs["executions"] = int(compteurs.get("executions", 0)) + 1

        texte = json.dumps(compteurs, ensure_ascii=False, indent=2) + "\n"
        contenu = texte.encode("utf-8")
        response = client.put(
            "/auth/api/v1/resources/files/",
            params={"path": CHEMIN_RESSOURCE},
            content=contenu,
            headers={"Content-Type": "application/octet-stream"},
        )
        response.raise_for_status()

    return StepActionType.done, {"compteur_executions": compteurs["executions"]}
```

Définissez **Expression d'entrée** sur `None` et désactivez l'itération. Créez d'abord la Ressource `config/compteurs.json` avec un objet JSON tel que `{"executions": 0}`. Le client d'exécution dispose des permissions de gestion des Ressources de l'organisation : ce code remplace un fichier partagé et persistant, pas seulement une copie locale. Limitez cette opération aux Workflows autorisés et évitez des exécutions simultanées qui pourraient lire la même valeur puis écraser leurs modifications respectives. La copie déjà présente dans `resources/` pendant l'exécution courante n'est pas actualisée après le `PUT` ; les exécutions suivantes reçoivent la version persistée.

### Joindre au job un fichier généré par le code

Pour joindre un fichier texte au job courant, faites un `POST` multipart vers l'API des fichiers du job avec son identifiant `job.id` :

```python
from librecital import Client


def execute_action(job, input):
    contenu = f"Total : {float(input):.2f}\n".encode("utf-8")
    with Client() as client:
        response = client.post(
            f"/workflows/api/v1/jobs/{job.id}/files/",
            files={"rapports": ("total.txt", contenu, "text/plain")},
        )
        response.raise_for_status()
        fichiers = response.json()
    return StepActionType.done, {
        "rapport_genere": {"id": fichiers[0]["id"], "nom": fichiers[0]["name"]}
    }
```

Définissez **Expression d'entrée** sur `data['total']` et désactivez l'itération. Dans `files`, la clé `rapports` est la collection de destination ; le tuple contient le nom, le contenu binaire et le type MIME. La réponse est une liste de fichiers associés au job, avec notamment leur `id`, leur `collection` et leur `name`. Pour envoyer plusieurs fichiers dans la même collection, utilisez une liste de couples :

```python
files=[
    ("rapports", ("total.txt", contenu_total, "text/plain")),
    ("rapports", ("detail.txt", contenu_detail, "text/plain")),
]
```

Après le succès du `POST`, une étape suivante peut sélectionner `files['rapports']`. Dans un autre module **Code personnalisé**, les fichiers sont disponibles sous `files/rapports/` ; par exemple, l'expression `[f.name for f in files['rapports']]`, avec l'itération activée, transmet chaque nom à ce code :

```python
from pathlib import Path


def execute_action(job, input):
    contenu = (Path("files/rapports") / input).read_text(encoding="utf-8")
    return StepActionType.done, {"rapport_lu": {"nom": input, "contenu": contenu}}
```

Une erreur HTTP provoque une exception dans le code : consultez l'historique du job pour la diagnostiquer. Utilisez un job de test pour vérifier l'envoi et la lecture dans l'étape suivante avant de publier votre Workflow. Le fichier n'est pas conservé simplement parce que le code le crée localement : c'est l'appel API qui l'associe au job.

## Préparer une Revue avancée depuis le Code personnalisé

Dans la série 26.12.x, **Revue avancée** convertit automatiquement la sortie d'Extraction. Ajoutez une étape **Code personnalisé** entre Extraction et Revue avancée seulement si vous devez remplacer des valeurs, demander une vérification, appliquer une couleur ou fournir un identifiant externe.

### Exemple : demander la vérification d'une date

Cet exemple suppose que l'étape **Extraction** utilise la **Clé de sortie** `extract` et que la file de revue contient un champ `date_naissance`. Dans **Code personnalisé**, définissez **Expression d'entrée** sur `data['extract']['result']`, sans itération :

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

Configurez ensuite **Revue avancée** ainsi :

| Paramètre | Expression |
| --- | --- |
| Résultat d'extraction | `result['extract']` |
| Résultats personnalisés | `result['review_personnalisee']` |

Le résultat Extraction fournit la référence et le nom du document. L'objet personnalisé est fusionné par-dessus : ici, `external_id` est ajouté et `values` remplace toute la conversion automatique. Cet exemple convient donc à un layout limité à `date_naissance`. Pour conserver d'autres champs simples ou des groupes, ajoutez-les aussi à `values` au [format attendu par Revue avancée](revue-avancee.md#valeurs-simples-et-groupes).

`require_review: True` affiche la consigne tant que la valeur n'a pas été modifiée. Une erreur, un avertissement ou cette vérification en attente prend le dessus sur la couleur personnalisée. Si vous devez seulement transmettre Extraction sans personnalisation, supprimez l'étape Code personnalisé et laissez **Résultats personnalisés** vide.

Testez le Workflow, ouvrez le document dans la file et vérifiez la référence, l'identifiant externe, la valeur et la consigne. Consultez le [module Revue avancée](revue-avancee.md) pour la priorité des expressions, les groupes et la sortie après validation ou recyclage.

## Interroger un référentiel externe avec `requests`

Pour enrichir les données du Workflow avec un service HTTP externe accessible depuis votre environnement, définissez **Expression d'entrée** sur `data['reference']` (un dictionnaire contenant `code`) et adaptez l'adresse et la structure de la réponse à votre référentiel :

```python
import requests


def execute_action(job, input):
    response = requests.get(
        "https://api.example.com/references",
        params={"code": input["code"]},
        timeout=10,
    )
    response.raise_for_status()
    return StepActionType.done, {"reference_verifiee": response.json()}
```

`api.example.com` est une adresse d'exemple, non un service reciTAL. Si le service est indisponible ou renvoie une erreur HTTP, l'étape échoue ; vérifiez l'accès réseau au référentiel concerné et adaptez le traitement de sa réponse. Ne placez pas d'identifiants sensibles en clair dans le code ni dans les sorties de `print()`.

## Environnement Python et diagnostic

Pour les besoins courants, utilisez `requests` pour appeler des API HTTP externes (par exemple un référentiel de validation ou d'enrichissement), `pandas` pour les tableaux, `openpyxl` pour les classeurs Excel et `PyPDF2` pour les PDF, ainsi que `librecital` pour les API reciTAL. Importez seulement ce dont vous avez besoin, par exemple `import requests`. La connexion à un service externe dépend de l'accès réseau disponible vers ce service dans votre environnement ; ne présumez pas que tous les hôtes sont joignables. Le traitement dispose actuellement de **60 secondes** pour se terminer. Les fichiers locaux créés pendant l'exécution ne sont pas conservés entre les appels ou les jobs ; renvoyez les données à conserver dans le Workflow ou utilisez l'API appropriée pour persister une Ressource ou joindre un fichier au job.

### Python et bibliothèque standard

Le module **Code personnalisé** utilise **Python 3.11** en production. La [bibliothèque standard Python 3.11](https://docs.python.org/3.11/library/index.html) est disponible, notamment `json`, `csv`, `re`, `datetime` et `pathlib`. Pour analyser un message électronique au format binaire, vous pouvez par exemple utiliser `from email.parser import BytesParser`, sans bibliothèque tierce.

### Référence des bibliothèques tierces — v26.8.36

Cette référence concerne le module **Code personnalisé** en production avec reciTAL **v26.8.36**. Le tableau indique les versions issues des dépendances verrouillées de cette version de production. Elles peuvent changer lors des mises à jour, notamment de sécurité : ne les considérez pas comme des garanties permanentes ni comme une référence pour un autre environnement. Pour diagnostiquer un écart, utilisez le [diagnostic des versions](#identifier-les-versions-sur-une-ancienne-version-de-recital).

| Paquet — documentation officielle | Import Python | Version de référence | Usage courant |
| --- | --- | --- | --- |
| [Jinja2](https://jinja.palletsprojects.com/en/stable/) | `jinja2` | `3.1.2` | Produire du texte à partir de modèles. |
| [Pillow](https://pillow.readthedocs.io/en/stable/) | `PIL` | `10.2.0` | Lire et transformer des images. |
| [PyPDF2](https://pypdf2.readthedocs.io/en/3.x/) | `PyPDF2` | `2.10.6` | Lire des PDF et extraire leur texte, comme dans les exemples ci-dessus. |
| [Shapely](https://shapely.readthedocs.io/en/maint-1.8/manual.html) | `shapely` | `1.7.1` | Manipuler des géométries et leurs intersections. |
| [beautifulsoup4 (Beautiful Soup)](https://www.crummy.com/software/BeautifulSoup/bs4/doc/) | `bs4` | `4.11.2` | Extraire des informations d'un document HTML. |
| [cryptography](https://cryptography.io/en/42.0.7/) | `cryptography` | `42.0.7` | Utiliser des primitives cryptographiques. |
| [numpy](https://numpy.org/doc/1.24/) | `numpy` | `1.24.4` | Calculer sur des tableaux numériques. |
| [opencv-python-headless](https://docs.opencv.org/4.7.0/) | `cv2` | `4.7.0.72` | Traiter des images sans interface graphique. |
| [openpyxl](https://openpyxl.readthedocs.io/en/3.1.2/) | `openpyxl` | `3.1.2` | Lire et écrire des classeurs Excel `.xlsx`. |
| [pandas](https://pandas.pydata.org/pandas-docs/version/2.0.3/) | `pandas` | `2.0.3` | Transformer et rapprocher des données tabulaires. |
| [pikepdf](https://pikepdf.readthedocs.io/en/stable/) | `pikepdf` | `8.15.1` | Manipuler la structure et les pages d'un PDF. |
| [pyarrow](https://arrow.apache.org/docs/15.0/python/) | `pyarrow` | `15.0.2` | Lire et écrire des données au format Parquet ou Arrow. |
| [rapidfuzz](https://rapidfuzz.github.io/RapidFuzz/) | `rapidfuzz` | `3.9.7` | Comparer des textes par similarité. |
| [requests](https://requests.readthedocs.io/en/latest/) | `requests` | `2.31.0` | Appeler un service HTTP externe. |
| [scikit-image](https://scikit-image.org/docs/0.19.x/) | `skimage` | `0.19.3` | Analyser et transformer des images. |
| [scikit-learn](https://scikit-learn.org/1.7/) | `sklearn` | `1.7.2` | Appliquer des traitements statistiques et des modèles d'apprentissage. |
| [scipy](https://docs.scipy.org/doc/scipy-1.9.3/) | `scipy` | `1.9.3` | Effectuer des calculs scientifiques et statistiques. |
| [xlrd](https://xlrd.readthedocs.io/en/latest/) | `xlrd` | `2.0.1` | Lire les anciens classeurs Excel `.xls`, pas les `.xlsx`. |

Le nom du paquet installé n'est pas toujours son nom d'import : Beautiful Soup est fourni par `beautifulsoup4` et s'importe avec `bs4`. Les documentations officielles liées peuvent décrire une autre version ; adaptez leurs exemples à la version de référence, sans supposer que les API plus récentes sont disponibles.

Cette sélection ne rend pas toutes les dépendances installées ni toutes leurs interfaces officiellement prises en charge. Les opérations dépendant de données, d'exécutables ou d'un service externe nécessitent que ces ressources soient accessibles depuis le module.

### Identifier les versions sur une ancienne version de reciTAL

Le tableau ci-dessus est la référence officielle pour la version reciTAL indiquée dans cette documentation. Si votre environnement utilise une version antérieure, les bibliothèques disponibles et leurs versions peuvent différer. Vous pouvez alors utiliser ce **diagnostic facultatif** pour relever la version de Python et celle de quelques paquets. Exécutez-le dans un **job de test** du module **Code personnalisé** de votre environnement, avec **Expression d'entrée** à `None` et sans **Itérer sur l'entrée** :

```python
import sys
from importlib.metadata import PackageNotFoundError, version


def execute_action(job, input):
    print("Python :", sys.version)
    for paquet in ("requests", "pandas", "openpyxl", "PyPDF2", "librecital"):
        try:
            print(f"{paquet}=={version(paquet)}")
        except PackageNotFoundError:
            print(f"{paquet} : non installé")
    return StepActionType.done, {}
```

Les résultats apparaissent dans l'**historique du job** : chaque paquet est indiqué avec sa version, ou comme `non installé` s'il est absent. Ce code ne renvoie aucune nouvelle donnée métier. Vous pouvez transmettre ce relevé à votre assistant de génération de code pour adapter ses exemples à votre ancienne version de reciTAL.

La présence d'un paquet ne garantit pas que toutes ses interfaces sont officiellement prises en charge ; les [limites de `librecital.Client`](#utiliser-les-api-recital-avec-librecital) restent applicables. Ne supposez pas pouvoir installer un paquet supplémentaire ou mettre à niveau les bibliothèques du module : [contactez l'équipe reciTAL](../../contact/nous-contacter.md) pour vérifier la disponibilité et la prise en charge de votre besoin.

### Diagnostiquer un échec

Pour diagnostiquer un échec, consultez l'**historique du job** : les sorties de `print()` et les traces d'erreur Python y sont enregistrées. Une erreur de syntaxe, une exception pendant l'exécution ou un retour mal formé échouent ; un dépassement du délai de 60 secondes interrompt le traitement et produit un message d'erreur. `StepActionType.error` marque aussi l'étape et le job en échec. Corrigez le code ou les données d'entrée avant de relancer le job ; ne comptez pas sur une reprise automatique du code échoué. Évitez d'afficher des données sensibles avec `print()` puisque ses sorties sont conservées dans l'historique.

Pour plus d'aide, [contactez l'équipe reciTAL](../../contact/nous-contacter.md).
