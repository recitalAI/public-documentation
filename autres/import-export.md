---
description: Transférer des configurations entre environnements et vérifier leurs dépendances.
---

# Exporter et importer des configurations

Exportez puis importez des configurations pour les transférer entre deux organisations ou environnements, par exemple de la recette vers la production.

Un transfert ne remplace pas la préparation de l'environnement cible : vérifiez les droits, fournisseurs, connexions, Ressources et secrets nécessaires avant d'activer la configuration importée.

## Transférer un Workflow avec ses dépendances depuis l'interface

Vous devez disposer de droits d'administration dans l'organisation source pour exporter le ZIP et dans l'organisation cible pour l'importer.

Le bundle est une archive ZIP qui regroupe le Workflow et ses dépendances.

### Exporter le bundle

1. Ouvrez la liste des Workflows.
2. Dans les actions du Workflow à transférer, choisissez **Exporter avec les dépendances**.
3. Dans **Workflows inclus**, vérifiez le Workflow principal et les sous-Workflows détectés.
4. Dans **Dépendances détectées**, contrôlez les Agents, modèles, files de revue, fournisseurs et Ressources affichés, ainsi que leur champ **Utilisé par**.
5. Lisez tous les **Avertissements**. Une cible calculée par une expression, par exemple, n'est pas ajoutée automatiquement.
6. Dans **Objets supplémentaires**, ajoutez les objets ou Ressources nécessaires mais non détectables automatiquement : Agent appelé depuis du Code personnalisé, Ressource dont le chemin est construit à l'exécution, etc.
7. Cliquez sur **Exporter** pour télécharger l'archive ZIP.

La détection parcourt récursivement les étapes **Workflow** et analyse les références configurées dans les étapes. Pour les étapes Python, elle détecte les chemins de Ressources écrits explicitement et les modules Python importés, y compris leurs propres dépendances. Elle ne peut pas déterminer une référence calculée à l'exécution : traitez l'avertissement et ajoutez manuellement l'objet concerné.

### Importer le bundle

1. Dans la liste des Workflows de l'environnement cible, cliquez sur **Importer un workflow**.
2. Dans **Import**, choisissez **Workflow + dépendances (.zip)**.
3. Renseignez **Nom du workflow**. Sans mise à jour, choisissez un nom qui n'est pas déjà utilisé dans l'organisation cible.
4. Avant de choisir le ZIP, décidez si vous souhaitez **Mettre à jour les workflows et objets existants**. Laissez l'option décochée pour réutiliser les dépendances de même nom sans les modifier. Si vous la cochez, certains objets partagés peuvent être modifiés dès l'import, sans attendre l'activation du Workflow. Consultez la section **Résolution des références et collisions** avant de continuer.
5. Cliquez sur **Sélectionner le fichier (.zip)** et choisissez l'archive. La sélection du ZIP peut lancer l'import sans confirmation supplémentaire.
6. Dans le rapport **Workflow importé avec ses dépendances**, contrôlez les sections **Créés**, **Mis à jour**, **Réutilisés (le même nom existe déjà)** et **Avertissements**.
7. Ouvrez le Workflow importé, corrigez les références ou configurations signalées, puis activez sa version brouillon après vos tests.

Le Workflow principal est importé comme brouillon. Un sous-Workflow nouvellement créé est actif s'il est valide ; un Workflow invalide reste en brouillon et apparaît dans les avertissements.

## Contenu d'un bundle de Workflow

| Élément | Comportement |
| --- | --- |
| Workflow principal et sous-Workflows | Les étapes, transitions et configurations sont exportées. Les sous-Workflows référencés sont parcourus récursivement. |
| Agents d'extraction | La configuration et les modèles d'extraction associés sont inclus, sans les documents de l'Agent. |
| Agents de classification | La configuration et, pour un Agent classique, son modèle sont inclus. |
| Modèles de classification | Les modèles directement utilisés par une étape de classification sont inclus. |
| Files de revue | Les paramètres, le layout et les maturités sont inclus. Les documents, valeurs, temps de traitement et préférences utilisateur ne le sont pas. Une file d'escalade est également ajoutée lorsqu'elle est trouvée. |
| Ressources | Les fichiers détectés dans les étapes Python et les fichiers ajoutés dans **Objets supplémentaires** sont inclus. |
| Fournisseurs OCR et LLM | Ils sont référencés par leur nom afin d'être recherchés dans l'organisation cible. Leur configuration et leurs identifiants ne sont pas exportés. |

Le bundle n'inclut pas les fichiers ou documents traités, les jobs, ni les secrets des fournisseurs. Avant de partager le ZIP, vérifiez que le code et les Ressources incluses ne contiennent pas de secrets. Il ne détecte pas automatiquement les connexions ou références construites à l'exécution. Vérifiez donc aussi les connexions de boîtes mail, URL externes, jetons et autres paramètres propres à l'environnement cible.

Ni l'export JSON du Workflow ni le bundle ZIP n'exportent les variables d'organisation, ordinaires ou secrètes. Le code Python est transféré tel quel : les noms qu'il contient restent visibles et ne sont pas remappés. L'import ne crée ni ne remplace de variable, même avec la mise à jour des objets existants. Avant d'activer le Workflow, [configurez les variables d'environnement nécessaires dans l'organisation cible](../workflow/modules/code-personnalise.md#configurer-les-variables-denvironnement).

## Résolution des références et collisions

Lors de l'import, reciTAL raccorde les références prises en charge aux objets importés ou trouvés dans la cible. Le Workflow principal ne peut pas porter le même nom qu'un sous-Workflow de l'archive, même si la mise à jour est activée. Sans mise à jour, son nom doit aussi être distinct de celui des Workflows actifs ou en brouillon dans la cible.

### Sans mise à jour

- le nom du Workflow principal doit être libre ; sinon l'API renvoie `409` et l'interface demande un autre nom ou l'activation de la mise à jour ;
- un sous-Workflow actif de même nom est réutilisé sans modification ;
- un Agent, modèle ou une file de même nom est réutilisé sans modification ;
- une Ressource absente est créée ;
- une Ressource identique au même chemin est réutilisée ;
- une Ressource différente au même chemin est conservée dans sa version cible et génère un avertissement.

### Avec **Mettre à jour les workflows et objets existants**

- chaque Workflow de même nom reçoit une nouvelle version brouillon ; la version active reste active jusqu'à votre validation ;
- un brouillon déjà en cours pour ce Workflow est remplacé par le brouillon importé ;
- les Agents et files de même nom sont mis à jour sur place, sauf notamment un Agent d'extraction verrouillé, qui est conservé avec un avertissement ;
- un modèle de classification de même nom et de mêmes poids est réutilisé ; si les poids diffèrent, un nouveau modèle est créé au lieu d'écraser l'existant ;
- une Ressource différente au même chemin est remplacée par celle du bundle ;
- un élément importé sous un nouveau nom est créé.

Les fournisseurs OCR et LLM personnalisés sont résolus par nom. S'ils sont absents, l'import peut conserver le Workflow en brouillon, retirer une référence facultative ou utiliser les paramètres OCR par défaut selon le cas. Le rapport d'import indique le comportement appliqué : ne l'ignorez pas.

## Transférer un Agent depuis l'interface

### Agent d'extraction

Dans la liste des Agents d'extraction, utilisez :

- **Télécharger (config seulement)** pour préparer une archive sans documents ;
- **Télécharger (tout)** pour inclure les fichiers de l'Agent ;
- **Importer l'agent d'extraction** dans l'environnement cible pour charger l'archive sous le nom saisi.

La préparation de l'archive est asynchrone. Attendez la notification indiquant qu'elle est prête avant de la télécharger.

### Agent de classification

Dans la liste des Agents de classification, utilisez l'action **Télécharger**, puis **Importer** dans l'environnement cible. Vérifiez après import le modèle, le fournisseur OCR et le fournisseur LLM éventuel.

Pour contrôler explicitement la réutilisation ou la mise à jour par nom, utilisez les routes de transfert ci-dessous ou le bundle d'un Workflow. Les routes indépendantes des modèles de classification et des files de revue sont également disponibles par API.

## Automatiser le transfert d'un Workflow avec l'API

Utilisez un jeton autorisé à administrer les Workflows dans l'organisation où vous effectuez l'opération (voir [Authentification](../integration-api/authentification.md)). Dans les routes ci-dessous, `{workflow_id}` est l'identifiant numérique d'une version du Workflow, et non son UUID.

| Méthode et route | Paramètres et réponse |
| --- | --- |
| `GET /workflows/api/v1/workflows/bundle/{workflow_id}/dependencies/` | Renvoie `workflows`, `objects`, `references`, `resources` et `warnings`. |
| `GET /workflows/api/v1/workflows/bundle/resources/` | Liste les chemins de Ressources exportables. `name_filter` est facultatif ; `limit` vaut `100` et `offset` vaut `0` par défaut. Le total est fourni dans `X-Total-Count`. |
| `POST /workflows/api/v1/workflows/bundle/{workflow_id}/export/` | Corps JSON facultatif : `extra`, liste d'objets `{ "type", "id" }`, et `resources`, liste de chemins supplémentaires. `callback_url` est un paramètre de requête facultatif. Réponse `202` : `{ "export_id": "…" }`. |
| `GET /workflows/api/v1/workflows/bundle/exports/{export_id}/` | Télécharge le ZIP lorsqu'il est prêt. Renvoie `404` si le ZIP n'est pas disponible, notamment pendant sa préparation, et `400` avec la cause si l'export a échoué. Le téléchargement ne peut être effectué qu'une fois. |
| `POST /workflows/api/v1/workflows/bundle/import/` | Multipart : `bundle_file` obligatoire, `name` facultatif et `update=false` par défaut. Réponse `201` avec `workflow`, `workflows`, `objects`, `resources` et `warnings`. Renvoie notamment `409` en cas de collision du Workflow principal sans mise à jour. |

Les valeurs acceptées dans `extra[].type` sont `extraction_agent`, `classification_agent`, `classification_model` et `review_queue`. Ajoutez les Ressources séparément dans `resources` avec leur chemin relatif.

## Contrats API des transferts indépendants

Les imports ci-dessous renvoient `id`, `name`, `created`, `updated` et `warnings`. Classify et Revue renvoient `200` ; l'import d'un Agent d'extraction renvoie `202` avant la fin du traitement.

### API de transfert d'un Agent d'extraction

Pour importer, utilisez un jeton autorisé à administrer les Agents d'extraction. Indiquez `extraction_agent_id` ou `existing_name` (nom de l'Agent actif) pour mettre à jour un Agent. Pour en créer un, indiquez `document_type_name` ou omettez les trois sélecteurs pour reprendre le nom de l'archive. Un nom déjà pris en création renvoie `409` ; plusieurs sélecteurs renvoient `422`. Attendez la fin de l'import avant d'utiliser l'Agent : la réponse `202` ne confirme pas qu'il est prêt.

| Méthode et route | Contrat |
| --- | --- |
| `GET /extract/api/v1/system_2/document_type/prepare/{document_type_id}/` | `with_files` est un booléen de requête obligatoire. `send_notification=true` par défaut et `callback_url` est facultatif. La réponse `200` contient `filename` et lance la préparation. |
| `GET /extract/api/v1/system_2/document_type/download/{document_type_id}/` | Télécharge le ZIP préparé. Renvoie `404` tant qu'il n'est pas disponible ; l'archive stockée est supprimée après téléchargement. |
| `POST /extract/api/v1/system_2/document_type/import` | Multipart : `zipfile` obligatoire. Fournissez au plus un de `extraction_agent_id`, `existing_name` ou `document_type_name`. `references` accepte une chaîne JSON pour les références par nom ; `send_notification` est un paramètre de requête. Réponse `202` : l'Agent est créé ou sélectionné immédiatement, puis rempli de façon asynchrone. |

### API de transfert d'un Agent ou modèle de classification

| Méthode et route | Contrat |
| --- | --- |
| `GET /classify/api/v1/classification-agents/{agent_id}/download` | Télécharge l'archive ZIP de l'Agent et de son modèle classique éventuel. |
| `POST /classify/api/v1/classification-agents/import-transfer/` | Multipart : `zipfile` obligatoire, `name` facultatif, `update=false` par défaut. Sans mise à jour, un Agent de même nom est réutilisé ; avec mise à jour, il est modifié sur place. Les fournisseurs OCR et LLM personnalisés sont résolus par nom. |
| `GET /classify/api/v1/classification-models/{model_id}/export/` | Télécharge l'archive ZIP du modèle. |
| `POST /classify/api/v1/classification-models/import-transfer/` | Multipart : `zipfile` obligatoire, `name` facultatif, `update=false` par défaut. Un modèle existant n'est jamais écrasé ; avec `update=true`, des poids différents entraînent la création d'un nouveau modèle. |

### API de transfert d'une file de revue

Utilisez un jeton autorisé à administrer l'organisation pour ces deux opérations. Sans mise à jour, une file de même nom est réutilisée sans modification.

| Méthode et route | Contrat |
| --- | --- |
| `GET /extract-review/api/v1/queues/{queue_id}/export/` | Renvoie la configuration JSON, sans documents ni valeurs. `queue_version_id` permet de choisir une version ; sans ce paramètre, l'export utilise la version active ou, à défaut, la plus récente. |
| `POST /extract-review/api/v1/queues/import/` | Corps JSON : `data` obligatoire, `name` facultatif et `update=false` par défaut. Avec mise à jour, les paramètres, le layout et les maturités sont remplacés ; les documents en cours conservent leur version. |

## Contrôler l'environnement cible

Avant d'activer ou d'utiliser la configuration importée :

1. examinez toutes les sections du rapport et tous les avertissements ;
2. ouvrez chaque Workflow resté en brouillon et vérifiez sa validité ;
3. confirmez que les fournisseurs OCR et LLM attendus existent sous le même nom et utilisent les bons identifiants ;
4. vérifiez les connexions, URL, boîtes mail et secrets propres à la cible ;
5. contrôlez les Ressources créées, conservées ou remplacées, en particulier les fichiers de configuration ;
6. vérifiez les Agents, modèles, files de revue et sous-Workflows réutilisés ou mis à jour ;
7. exécutez un test avec des documents représentatifs avant l'activation et avant toute utilisation en production.

Si l'import échoue, des Agents, modèles ou files de revue peuvent déjà avoir été créés ou mis à jour. Contrôlez-les dans l'organisation cible avant de relancer l'import.

Pour distribuer une configuration réutilisable depuis un dépôt plutôt que pour réaliser un transfert ponctuel, consultez [Blueprints](../guide-utilisateur/design/blueprints.md).
