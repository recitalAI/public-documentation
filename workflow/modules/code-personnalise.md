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

Pour conserver le même **Code personnalisé** (Custom Code) entre vos organisations de développement et de production (DEV / PROD), séparez les valeurs propres à chaque environnement du code Python.

- Utilisez les **Variables** pour les paramètres individuels propres à chaque organisation, comme un seuil de confiance ou un identifiant non sensible.
- Utilisez les **Variables** avec l'option **Secret** pour les identifiants sensibles d'un service externe : jeton, clé API ou mot de passe.
- Utilisez les **Ressources** pour les fichiers de données structurées non sensibles, par exemple un référentiel de fournisseurs en JSON.
- Pour les appels aux API internes de reciTAL pris en charge par [librecital.Client](#utiliser-les-api-recital-avec-librecital), utilisez directement `Client()` : il gère l'authentification de l'organisation sans jeton ni adresse à renseigner.

### Configurer les variables d'environnement {#configurer-les-variables-denvironnement}

En tant qu'administrateur de l'organisation, ouvrez **Workflows > Variables**. Les variables sont partagées par toutes les étapes **Code personnalisé** de cette organisation, dans les jobs de test comme dans les autres jobs. Elles ne sont pas propres à un Workflow. Pour séparer DEV et PROD, créez les mêmes noms dans les deux organisations, avec les valeurs de chacune.

1. Cliquez sur **Créer** pour ouvrir **Nouvelle variable**.
2. Renseignez le **Nom** et une **Valeur** non vide, puis une **Description** si nécessaire. Le nom doit commencer par une lettre de `A` à `Z` et ne peut contenir que des majuscules, des chiffres et des tirets bas (`_`), sur 64 caractères au maximum. Il doit être unique dans l'organisation. Si le nom est réservé par la plateforme, choisissez un préfixe propre à votre intégration.
3. Pour une valeur sensible, activez **Secret**. Cliquez sur **Créer**.

La valeur d'une variable ordinaire reste lisible par les administrateurs. La valeur d'un secret est masquée à la saisie et n'est plus accessible depuis l'onglet **Variables** après l'enregistrement. Le code Python de l'organisation peut toutefois la lire. Ne l'affichez pas dans les journaux, ne la renvoyez pas dans les données du job et ne comptez pas sur le masquage pour intercepter toutes les fuites.

#### Modifier, remplacer ou supprimer une valeur

Dans le menu de la variable, cliquez sur **Modifier**, puis sur **Enregistrer** après vos changements. Vous pouvez modifier la valeur et la description, mais pas le nom. Pour remplacer un jeton secret, saisissez sa nouvelle valeur. Laissez le champ vide pour conserver la valeur actuelle. Vous pouvez convertir une variable ordinaire en secret, mais pas l'inverse.

La nouvelle valeur est prise en compte lors de la prochaine préparation d'une exécution de l'étape Python. Elle ne modifie pas une exécution déjà préparée. Avant de **Supprimer** une variable, vérifiez quels Workflows la lisent : sans cette variable, une lecture directe par son nom échoue.

### Utiliser les variables dans le code Python

Dans **Code personnalisé**, `os.environ["NOM_VARIABLE"]` renvoie une chaîne et lève `KeyError` si la variable manque. Pour une variable facultative, `os.environ.get("NOM_VARIABLE")` renvoie `None` si elle est absente. Pour une valeur obligatoire, arrêtez l'étape si elle manque plutôt que d'utiliser une valeur de production par défaut.

Pour vérifier la configuration d'un seuil de confiance et d'un jeton d'API externe, créez ces variables dans deux organisations de test représentant DEV et PROD. Les jetons ci-dessous sont fictifs.

| Nom | DEV | PROD | Secret |
| --- | --- | --- | --- |
| `CONFIDENCE_THRESHOLD` | `0.75` | `0.90` | Non |
| `EXTERNAL_API_TOKEN` | `jeton-fictif-dev` | `jeton-fictif-prod` | Oui |

Dans chaque organisation, réglez **Expression d'entrée** sur `None`, désactivez **Itérer sur l'entrée** et utilisez le même code dans un job de test. L'exemple ne fait aucun appel réseau :

```python
import os


def execute_action(job, input):
    try:
        seuil = float(os.environ["CONFIDENCE_THRESHOLD"])
        jeton = os.environ["EXTERNAL_API_TOKEN"]
    except (KeyError, ValueError):
        return StepActionType.error, {}

    if not (0 <= seuil <= 1) or not jeton.strip():
        return StepActionType.error, {}

    return StepActionType.done, {"seuil_confiance": seuil}
```

Le code convertit le seuil, fourni sous forme de chaîne, en nombre et vérifie qu'il est compris entre 0 et 1 inclus. L'étape renvoie un état d'erreur si le seuil manque, n'est pas numérique ou est hors de cet intervalle, ou si le jeton manque ou est vide. En cas de succès, vérifiez dans le résultat du job que `data['seuil_confiance']` vaut `0.75` en DEV et `0.9` en PROD. Le code n'affiche ni ne renvoie le jeton et ne vérifie pas sa validité auprès du service externe.

L'export du Workflow ne transfère pas ses variables d'organisation. Avant d'activer un Workflow importé, créez les variables manquantes dans l'organisation cible et vérifiez les valeurs déjà configurées. Voir [Exporter et importer des configurations](../../autres/import-export.md).

### Utiliser des Ressources pour les configurations non sensibles

Les **Ressources** appartiennent à leur organisation. Créez dans chaque organisation un référentiel au même chemin relatif, `referentiels/fournisseurs.json`, qui associe les codes fournisseurs à leurs libellés. Le [transfert avec dépendances](../../autres/import-export.md) peut inclure les Ressources détectées ou sélectionnées. À l'import, une Ressource différente au même chemin est conservée par défaut, ou remplacée si la mise à jour est activée : vérifiez que les valeurs de la destination restent appropriées.

En DEV, utilisez par exemple ce référentiel fictif :

```json
{"F001": "Papeterie Démo", "F099": "Fournisseur de test"}
```

En PROD, conservez le même chemin et adaptez les valeurs. Exemple fictif :

```json
{"F001": "Papeterie des Tilleuls", "F002": "Atelier des Érables"}
```

Le même code consulte le référentiel de l'organisation où le job s'exécute. Définissez **Expression d'entrée** sur `data['code_fournisseur']` et désactivez **Itérer sur l'entrée**. Comme dans [Lire une Ressource](#lire-une-ressource), le chemin dans le code commence par `resources/` :

```python
import json
from pathlib import Path


def execute_action(job, input):
    fichier = Path("resources/referentiels/fournisseurs.json")
    fournisseurs = json.loads(fichier.read_text(encoding="utf-8"))
    if input not in fournisseurs:
        return StepActionType.error, {}
    return StepActionType.done, {"libelle_fournisseur": fournisseurs[input]}
```

Avec la donnée d'entrée `{"code_fournisseur": "F001"}`, vérifiez que `data['libelle_fournisseur']` vaut `Papeterie Démo` en DEV et `Papeterie des Tilleuls` en PROD. Si le code fournisseur est absent du référentiel, par exemple `F999`, l'étape renvoie un état d'erreur sans libellé.

Pour actualiser périodiquement le référentiel, vous pouvez [planifier un Workflow par CRON](sources.md#cron) et y ajouter une étape qui [remplace la Ressource via son API](#remplacer-une-ressource-json). La planification déclenche le Workflow ; elle ne met pas à jour le fichier à elle seule.

Les **Ressources** restent des fichiers ordinaires consultables ou téléchargeables par les personnes autorisées à les gérer. Ne stockez pas de jeton, de clé API (API key), de `client_secret` ou d'autres secrets dans un fichier de Ressource, dans le code Python, dans les données renvoyées ou dans les sorties de `print()`. Utilisez les variables de type secret pour les identifiants d'API externes et [librecital.Client](#utiliser-les-api-recital-avec-librecital) pour l'authentification aux API internes prises en charge.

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

Dans une organisation de test, créez une Ressource dédiée `config/compteurs.json` avec l'objet JSON `{"executions": 0}`. Réglez **Expression d'entrée** sur `None` et désactivez l'itération.

Le client d'exécution dispose des permissions de gestion des Ressources de l'organisation. Limitez l'opération aux Workflows autorisés et évitez les exécutions simultanées : le `PUT` remplace le fichier partagé et peut écraser les modifications d'une autre exécution.

Cet exemple incrémente le compteur `executions` et enregistre le JSON en UTF-8 :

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
        if not isinstance(compteurs, dict) or type(compteurs.get("executions")) is not int:
            raise ValueError("La Ressource doit contenir un compteur 'executions' entier.")
        compteurs["executions"] += 1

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

Pour vérifier le résultat du test, ouvrez `config/compteurs.json` dans **Ressources** et contrôlez la valeur de `executions`. La copie locale dans `resources/` n'est pas actualisée par le `PUT`.

### Joindre au job un fichier généré par le code

Pour joindre un rapport texte au job courant, réglez **Expression d'entrée** sur `data['total']` et désactivez l'itération. Le code envoie le rapport avec un `POST` multipart vers l'API des fichiers du job, identifié par `job.id` :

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

Dans `files`, la clé `rapports` est la collection de destination ; le tuple contient le nom, le contenu binaire et le type MIME. La réponse est une liste de fichiers associés au job, avec notamment leur `id`, leur `collection` et leur `name`. Pour envoyer plusieurs fichiers dans la même collection, passez une liste de couples comme argument `files` de `client.post()` :

```python
files=[
    ("rapports", ("total.txt", contenu_total, "text/plain")),
    ("rapports", ("detail.txt", contenu_detail, "text/plain")),
]
```

#### Relire le rapport dans une étape suivante

Pour tester la lecture dans une autre étape **Code personnalisé**, réglez **Expression d'entrée** sur `[f.name for f in files['rapports']]` et activez **Itérer sur l'entrée**. Le code ci-dessous lit le fichier correspondant au nom qu'il reçoit :

```python
from pathlib import Path


def execute_action(job, input):
    contenu = (Path("files/rapports") / input).read_text(encoding="utf-8")
    return StepActionType.done, {"rapport_lu": {"nom": input, "contenu": contenu}}
```

Une erreur HTTP provoque une exception dans le code : consultez l'historique du job pour la diagnostiquer. Utilisez un job de test pour vérifier l'envoi et la lecture dans l'étape suivante avant de publier votre Workflow. Le fichier n'est pas conservé simplement parce que le code le crée localement : c'est l'appel API qui l'associe au job.

### Sélectionner les premières pages d'un PDF et les classer

Pour limiter le document transmis au module **Classification**, vous pouvez créer un PDF contenant uniquement les premières pages et l'associer au job dans une collection distincte. Le PDF original reste dans la collection `file`.

Cet exemple suppose un seul PDF lisible et non chiffré dans la collection `file`. Il conserve les cinq premières pages, ou toutes les pages si le document en contient moins.

#### Configurer le module Code personnalisé

- **Expression d'entrée** : `[f.name for f in files['file']]`
- **Itérer sur l'entrée** : désactivé.

Copiez ce code dans le module :

```python
from io import BytesIO
from time import perf_counter
from PyPDF2 import PdfReader, PdfWriter
from librecital import Client

NUMBER_OF_PAGES = 5


def execute_action(job, item):
    # Read the original PDF (one file per job).
    assert len(item) == 1
    started_at = perf_counter()
    reader = PdfReader("files/file/" + item[0])
    writer = PdfWriter()

    # Copy the first five pages, or all pages if there are fewer.
    for index in range(min(NUMBER_OF_PAGES, len(reader.pages))):
        writer.add_page(reader.pages[index])

    # Generate the new PDF in memory.
    buffer = BytesIO()
    writer.write(buffer)
    split_ms = round((perf_counter() - started_at) * 1000, 2)

    # Attach it to the job in a separate collection.
    started_at = perf_counter()
    with Client() as client:
        response = client.post(
            f"/workflows/api/v1/jobs/{job.id}/files/",
            files={
                "selected-pages": (
                    "first-5.pdf",
                    buffer.getvalue(),
                    "application/pdf",
                )
            },
        )
        response.raise_for_status()

    # Return diagnostic data for the workflow.
    return StepActionType.done, {
        "page_selection": {
            "original_pages": len(reader.pages),
            "kept_pages": len(writer.pages),
            "split_ms": split_ms,
            "upload_ms": round((perf_counter() - started_at) * 1000, 2),
        }
    }
```

Le PDF généré est rattaché à la collection `selected-pages` sous le nom `first-5.pdf`. Le dictionnaire `data['page_selection']` contient le nombre de pages avant et après découpage, ainsi que les temps mesurés dans le code, en millisecondes. Ces durées ne comprennent pas l'ensemble de l'orchestration du Workflow.

#### Configurer le module Classification suivant

Ajoutez le [module Classification](classification.md) après le Code personnalisé :

- **Expression d'entrée** : `files['selected-pages']`
- **Itérer sur l'entrée** : activé, pour transmettre un fichier à chaque exécution.
- **Agent de classification** : sélectionnez l'Agent adapté à vos documents.
- **Par page** : désactivé, pour classer le PDF réduit comme un document entier.
- **Clé de sortie** : `classify`, par exemple.

Ne sélectionnez pas `files['file']` dans cette étape si vous souhaitez classer uniquement le PDF réduit. Avec un job de test, vérifiez les deux collections, la réussite de la classification et la pertinence du résultat sur vos documents. La réduction du nombre de pages ne garantit ni un gain de temps proportionnel ni une qualité de classification identique.

## Préparer une Revue avancée depuis le Code personnalisé

**Revue avancée** convertit automatiquement la sortie d'Extraction. Ajoutez une étape **Code personnalisé** seulement pour construire des résultats personnalisés, par exemple pour remplacer des valeurs, demander une vérification, appliquer une couleur ou fournir un identifiant externe.

Consultez [Préparer des résultats personnalisés dans le module Revue avancée](revue-avancee.md#preparer-des-resultats-personnalises-2612x) pour l'exemple Python complet, les types de valeurs acceptés, les groupes et la priorité des expressions.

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

`api.example.com` est une adresse d'exemple, non un service reciTAL. Si le service est indisponible ou renvoie une erreur HTTP, l'étape échoue ; vérifiez l'accès réseau au référentiel concerné et adaptez le traitement de sa réponse. Pour les identifiants sensibles, utilisez les [variables d'environnement de type secret](#adapter-la-configuration-entre-plusieurs-environnements) ; ne les placez pas en clair dans le code ni dans les sorties de `print()`.

## Environnement Python et diagnostic

Pour les besoins courants, utilisez `requests` pour appeler des API HTTP externes (par exemple un référentiel de validation ou d'enrichissement), `pandas` pour les tableaux, `openpyxl` pour les classeurs Excel et `PyPDF2` pour les PDF, ainsi que `librecital` pour les API reciTAL. Importez seulement ce dont vous avez besoin, par exemple `import requests`. La connexion à un service externe dépend de l'accès réseau disponible vers ce service dans votre environnement ; ne présumez pas que tous les hôtes sont joignables. Le traitement dispose actuellement de **60 secondes** pour se terminer. Les fichiers locaux créés pendant l'exécution ne sont pas conservés entre les appels ou les jobs ; renvoyez les données à conserver dans le Workflow ou utilisez l'API appropriée pour persister une Ressource ou joindre un fichier au job.

### Python et bibliothèque standard

Le module **Code personnalisé** utilise **Python 3.11** en production. La [bibliothèque standard Python 3.11](https://docs.python.org/3.11/library/index.html) est disponible, notamment `json`, `csv`, `re`, `datetime` et `pathlib`. Pour analyser un message électronique au format binaire, vous pouvez par exemple utiliser `from email.parser import BytesParser`, sans bibliothèque tierce.

### Bibliothèques tierces {#reference-des-bibliotheques-tierces-v26.8.36}

Le tableau indique les versions exactes des bibliothèques tierces retenues pour **Code personnalisé** dans reciTAL **v26.8.36**. Ces versions proviennent des dépendances verrouillées de cette release ; elles ne sont pas garanties pour d’autres releases. En cas de problème de compatibilité, utilisez le [diagnostic des versions](#identifier-les-versions-sur-une-ancienne-version-de-recital) pour adapter votre code, y compris les exemples générés par IA, aux bibliothèques de votre environnement.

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

Le nom du paquet installé n'est pas toujours son nom d'import : Beautiful Soup est fourni par `beautifulsoup4` et s'importe avec `bs4`. Les documentations officielles liées peuvent décrire une autre version ; adaptez leurs exemples aux versions installées, sans supposer que les API plus récentes sont disponibles.

Cette sélection n'est pas exhaustive. La présence d'un paquet ne garantit pas la prise en charge de toutes ses interfaces. Les opérations dépendant de données, d'exécutables ou d'un service externe nécessitent que ces ressources soient accessibles depuis le module.

### Vérifier les versions des bibliothèques Python {#identifier-les-versions-sur-une-ancienne-version-de-recital}

Pour diagnostiquer un problème de compatibilité, relevez la version de Python et celle des bibliothèques utilisées. Dans un **job de test** du module **Code personnalisé**, réglez **Expression d'entrée** sur `None` et désactivez **Itérer sur l'entrée**, puis exécutez ce code :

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

Les résultats apparaissent dans l'**historique du job** : chaque paquet est indiqué avec sa version, ou comme `non installé` s'il est absent. Ce code ne renvoie aucune nouvelle donnée métier. Utilisez ce relevé pour choisir des exemples compatibles avec votre environnement.

La présence d'un paquet ne garantit pas que toutes ses interfaces sont officiellement prises en charge ; les [limites de `librecital.Client`](#utiliser-les-api-recital-avec-librecital) restent applicables. Ne supposez pas pouvoir installer un paquet supplémentaire ou mettre à niveau les bibliothèques du module : [contactez l'équipe reciTAL](../../contact/nous-contacter.md) pour vérifier la disponibilité et la prise en charge de votre besoin.

### Diagnostiquer un échec

Pour diagnostiquer un échec, consultez l'**historique du job** : les sorties de `print()` et les traces d'erreur Python y sont enregistrées. Une erreur de syntaxe, une exception pendant l'exécution ou un retour mal formé échouent ; un dépassement du délai de 60 secondes interrompt le traitement et produit un message d'erreur. `StepActionType.error` marque aussi l'étape et le job en échec. Corrigez le code ou les données d'entrée avant de relancer le job ; ne comptez pas sur une reprise automatique du code échoué. Évitez d'afficher des données sensibles avec `print()` puisque ses sorties sont conservées dans l'historique.

Pour plus d'aide, [contactez l'équipe reciTAL](../../contact/nous-contacter.md).
