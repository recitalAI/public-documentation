---
description: Transférer des configurations entre environnements et vérifier leurs dépendances.
---

# Exporter et importer des configurations

Les fonctionnalités de transfert décrites sur cette page correspondent à la série 26.12.x. Vous pouvez réutiliser une configuration entre deux organisations ou environnements, par exemple pour préparer le passage de la recette à la production.

## Préparer le transfert

- Identifiez les objets à transférer et vérifiez que vous disposez des accès nécessaires dans les deux environnements.
- Recensez les dépendances : Agents, modèles, sous-Workflows, files de Review et Ressources utilisés par la configuration.
- Vérifiez les fournisseurs OCR et LLM, connexions, URL et secrets propres à la destination. Ne présumez pas qu'un transfert de configuration les configure à votre place.
- Conservez une copie des configurations existantes avant d'autoriser une mise à jour.

## Exporter et importer un Workflow avec ses dépendances

L'export avec dépendances permet de réunir dans une archive ZIP le Workflow et les objets associés. Examinez la liste des dépendances, références, ressources et avertissements avant de lancer l'export. Sélectionnez les ressources supplémentaires nécessaires au traitement, puis récupérez l'archive lorsqu'elle est prête.

Dans l'environnement de destination, importez l'archive. Vérifiez le nom du Workflow cible et les objets qui pourraient être mis à jour. Si le Workflow principal existe déjà, n'autorisez la mise à jour qu'après avoir examiné les conséquences pour les configurations partagées.

Vérifiez les avertissements après l'import et testez le Workflow avant son utilisation en production.

### Automatiser le transfert avec l'API

Authentifiez-vous comme indiqué dans [Authentification](../../integration-api/authentification.md). Les opérations suivantes sont relatives au préfixe `/workflows/api/v1`.

| Méthode et route | Utilisation |
| --- | --- |
| `GET /workflows/bundle/{workflow_id}/dependencies/` | Examiner les dépendances, références, ressources et avertissements. |
| `GET /workflows/bundle/resources/` | Lister les chemins exportables ; `name_filter`, `limit` (100) et `offset` (0) sont facultatifs. |
| `POST /workflows/bundle/{workflow_id}/export/` | Lancer l'export. Corps JSON facultatif : `extra` (objets avec `type` et `id`) et `resources` (chemins). `callback_url` est facultatif en requête. La réponse `202` contient `export_id`. |
| `GET /workflows/bundle/exports/{export_id}/` | Télécharger l'archive ZIP. Une réponse `404` peut indiquer qu'elle n'est pas encore prête. |
| `POST /workflows/bundle/import/` | Importer l'archive en multipart : `bundle_file` obligatoire, `name` facultatif, `update` à `false` par défaut. Réponse `201`, ou `409` si le Workflow principal existe et que `update=false`. |

Ne considérez pas l'acceptation de la demande d'export comme la fin de la génération du ZIP. Avant d'utiliser `update=true`, contrôlez les objets de destination.

## Transférer une configuration indépendamment d'un Workflow

| Objet | Points d'attention |
| --- | --- |
| Agent d'extraction | Lors de la préparation de l'export par API, indiquez `with_files=true` pour inclure les fichiers ou `false` pour n'exporter que la configuration. Vérifiez le modèle et les fournisseurs dans la destination. |
| Agent de classification | Vérifiez les références aux fournisseurs et les conséquences d'une mise à jour d'un Agent existant du même nom. |
| Modèle de classification | Un modèle existant n'est pas écrasé ; lors d'une mise à jour avec des poids différents, un nouveau modèle est importé. |
| File de Review | L'export contient la configuration, sans les documents ni leurs valeurs. Vérifiez la configuration de la file après import. |

Les paramètres et les routes de ces transferts figurent dans les [notes de version 26.12.x](../../changelogs/version-26.12.x.md#transferts-ressources-et-entretien) et les [Swaggers](../../integration-api/swaggers.md).

## Vérifier le résultat

Dans l'environnement cible, vérifiez que les objets attendus sont présents, que les références sont résolues, que les ressources et connexions sont disponibles et que les avertissements ont été traités. Lancez un test avec des documents représentatifs avant de publier ou d'utiliser le Workflow en production.

Pour distribuer une configuration réutilisable depuis un dépôt plutôt que pour réaliser un transfert ponctuel, consultez [Blueprints](blueprints.md).
