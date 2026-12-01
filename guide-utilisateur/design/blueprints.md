---
description: Partager et réutiliser des configurations reciTAL entre environnements.
---

# Blueprints

Disponible à partir de la série 26.12.x.

Un Blueprint est un ensemble de configurations reciTAL que vous pouvez publier dans un dépôt, puis réutiliser dans un autre environnement. Il peut réunir des Workflows, des Agents d'extraction ou de classification et leurs modèles. Vous évitez ainsi de recréer manuellement les objets nécessaires à un traitement.

## Choisir un dépôt

Un dépôt regroupe les Blueprints auxquels vous avez accès. Un dépôt en lecture seule permet de consulter et de réutiliser son contenu ; pour créer ou modifier un Blueprint, choisissez un dépôt accessible en écriture. Vérifiez que vous êtes autorisé à partager les configurations concernées avec les utilisateurs du dépôt.

## Créer et publier un Blueprint

1. Choisissez le dépôt de destination.
2. Sélectionnez les objets à inclure dans le Blueprint. Vérifiez les Agents et les modèles nécessaires au fonctionnement des Workflows sélectionnés.
3. Donnez au Blueprint un nom explicite, puis publiez-le.
4. Consultez le détail du Blueprint dans le dépôt et vérifiez la liste des composants.

## Réutiliser un Blueprint

Dans l'environnement de destination, ouvrez le dépôt contenant le Blueprint et consultez la liste de ses composants avant de lancer son installation. Vérifiez en particulier les références aux Agents, aux modèles et aux fournisseurs de l'environnement cible.

Avant d'utiliser les configurations importées en production, vérifiez les connexions et les ressources nécessaires, ainsi que les secrets propres à cet environnement. Testez le Workflow avec des documents représentatifs. Ne présumez pas que toutes les données d'exploitation ou tous les secrets sont transférés avec la configuration.

## Modifier ou supprimer un Blueprint

Dans un dépôt accessible en écriture, vous pouvez modifier un Blueprint ou le supprimer. Vérifiez les objets sélectionnés avant de publier une nouvelle version. Avant une suppression, assurez-vous que les autres utilisateurs du dépôt n'ont plus besoin de retrouver cette configuration.

## Blueprint ou transfert de Workflow ?

Utilisez un Blueprint pour distribuer une configuration réutilisable depuis un dépôt. Pour un transfert ponctuel d'un Workflow et de ses dépendances, utilisez plutôt l'import/export de Workflow décrit dans les [notes de version 26.12.x](../../changelogs/version-26.12.x.md#blueprints-et-transferts-de-configuration).

## Intégration API

Les contrats de création, de consultation, de modification et de suppression de Blueprints sont décrits dans les [évolutions de l'API 26.12.x](../../changelogs/version-26.12.x.md#migrations-api).
