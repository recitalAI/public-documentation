---
description: Partager et réutiliser des configurations reciTAL entre environnements.
---

# Blueprints

Un Blueprint regroupe des configurations reciTAL que vous pouvez publier dans un dépôt, puis installer dans une autre organisation. Par exemple, publiez un Workflow de recette pour installer sa configuration en production. Vous pouvez ensuite publier de nouvelles versions du même Blueprint. Contrairement à un export ponctuel de Workflow, le Blueprint reste consultable et réutilisable depuis son dépôt.

## Prérequis et droits

L'entrée **Blueprints** est accessible aux administrateurs de l'organisation.

Choisissez le dépôt selon votre objectif :

- **Installer une configuration** : un dépôt en lecture seule permet de consulter, de synchroniser et d'installer les Blueprints.
- **Partager vos propres configurations** : utilisez un dépôt dont les identifiants autorisent l'écriture pour publier, modifier ou supprimer des Blueprints.

La plateforme détecte si les identifiants du dépôt autorisent l'écriture. S'ils ne l'autorisent pas, le dépôt affiche **Lecture seule** et ne propose pas les actions de publication, de modification ou de suppression. Les dépôts en lecture seule fournis avec l'environnement ne permettent pas non plus de modifier leurs paramètres de connexion.

Selon la configuration de l'environnement, reciTAL fournit un dépôt par défaut en lecture seule. Ce dépôt permet à reciTAL de partager des configurations prêtes à l'emploi, dites « sur étagère », par exemple des modèles, des Agents et des Workflows. Son contenu peut varier selon l'environnement : consultez le dépôt dans l'onglet **Dépôts**, puis ouvrez un Blueprint pour vérifier les objets qu'il contient. Vous pouvez synchroniser ce dépôt et installer ses Blueprints, mais pas y publier, modifier ou supprimer un Blueprint.

## Objets pris en charge

Un Blueprint peut contenir un ou plusieurs objets parmi les types suivants :

- **Dataset de documents** ;
- **Agent d'extraction** ;
- **Modèle d'extraction** ;
- **Agent de classification** ;
- **Modèle de classification** ;
- **Workflow**.

La liste de sélection ne propose que les objets utilisables : par exemple, les Workflows et Agents d'extraction actifs, les modèles d'extraction qui possèdent une version et les modèles de classification entraînés.

Lorsqu'un Workflow est ajouté, la fenêtre de dépendances présente les Workflows enfants, Agents, modèles, files de revue et Ressources détectés. Vous pouvez aussi ajouter des objets ou Ressources qui ne sont pas détectables automatiquement, par exemple lorsqu'ils sont appelés depuis du code Python ou construits dynamiquement.

Les fournisseurs OCR et LLM ne sont pas exportés avec leurs identifiants ou leurs clés. Un fournisseur portant le même nom doit exister dans l'organisation de destination. Examinez également les avertissements concernant les références calculées par expression ou les objets introuvables.

## Configurer un dépôt

Munissez-vous de l'adresse du registre OCI qui héberge le dépôt et des identifiants nécessaires pour y accéder. Dans le menu latéral, ouvrez **Blueprints**, puis l'onglet **Dépôts**.

1. Cliquez sur **Créer un dépôt de blueprints**.
2. Saisissez un **Nom** pour identifier le dépôt dans la plateforme.
3. Dans **Connexion**, renseignez l'**Hôte**, le **Port** si nécessaire et le **Chemin** du registre OCI.
4. Dans **Identifiants**, renseignez le **Nom d'utilisateur** et le **Mot de passe** du registre.
5. Cliquez sur **Créer**.

La synchronisation du dépôt démarre après sa création. Son état passe notamment par **Synchronisation**, puis **Actif** lorsque la connexion aboutit. En cas d'échec, vérifiez les paramètres de connexion et utilisez **Synchroniser**. L'action **Tout synchroniser** relance la synchronisation de tous les dépôts.

Pour modifier une connexion existante, utilisez **Modifier les paramètres de connexion** sur la ligne du dépôt. Le nom d'un dépôt doit être unique dans l'organisation.

## Créer et publier un Blueprint

1. Dans **Blueprints**, cliquez sur **Créer un blueprint**.
2. À l'étape **Dépôt**, choisissez **Utiliser l'existant** ou **Créer un dépôt**. Seuls les dépôts accessibles en écriture sont proposés comme destinations existantes.
3. À l'étape **Objets**, donnez un nom au Blueprint et sélectionnez au moins un objet dans les différents onglets.
4. Pour chaque Workflow sélectionné, examinez les dépendances détectées, les avertissements et les objets supplémentaires à inclure.
5. À l'étape **Révision**, contrôlez le dépôt, le nom du Blueprint et tous les objets sélectionnés. Le champ **Nouveau nom pour cet objet (facultatif)** définit le nom utilisé lors de l'installation.
6. Cliquez sur **Pousser le blueprint**.

La publication est asynchrone : le message **Envoi du blueprint démarré.** confirme son lancement. Attendez la notification de fin, puis synchronisez le dépôt si la nouvelle entrée n'apparaît pas encore.

La première publication utilise la version `1.0.0`.

{% hint style="warning" %}
Si vous laissez **Nouveau nom pour cet objet (facultatif)** vide, l'objet installé reçoit un nom technique généré, et non nécessairement son nom d'origine. Saisissez un nom explicite et disponible dans l'organisation de destination si ce nom doit être reconnaissable.
{% endhint %}

## Consulter et installer un Blueprint

L'onglet **Blueprints** affiche les Blueprints de tous les dépôts. Vous pouvez aussi ouvrir un dépôt depuis l'onglet **Dépôts** pour limiter la liste à son contenu.

Cliquez sur le nom d'un Blueprint pour ouvrir **Détails du blueprint**. Cette fenêtre présente son contenu par type et par nom, ainsi que sa version, sa taille, son chemin et sa date de création.

Pour installer un Blueprint :

1. Vérifiez son contenu dans **Détails du blueprint**.
2. Ouvrez les actions de sa ligne et cliquez sur **Installer**.
3. Confirmez avec **Installer** dans la fenêtre **Installer le blueprint**.
4. Attendez la notification de fin, puis vérifiez dans chaque produit que les objets attendus sont présents avant de les utiliser. La notification ne garantit pas que tous les objets ont été créés.

L'installation est possible depuis un dépôt en lecture seule. Elle n'écrase pas automatiquement un objet portant déjà le nom demandé : l'objet en conflit est ignoré et l'installation continue avec les autres éléments. Choisissez donc des noms uniques et contrôlez tous les objets après l'installation.

Avant d'utiliser les configurations importées en production, vérifiez les fournisseurs OCR et LLM, les connexions, les Ressources, les secrets propres à l'environnement et les avertissements du Workflow. Testez ensuite le Workflow avec des documents représentatifs.

## Modifier et versionner un Blueprint

Dans un dépôt accessible en écriture, ouvrez les actions du Blueprint et cliquez sur **Modifier**.

1. Ajoutez ou retirez les objets voulus.
2. Vérifiez à nouveau les dépendances des Workflows.
3. Cliquez sur **Pousser une nouvelle version**.

Chaque modification publie une nouvelle version du même Blueprint. Après `1.0.0`, les versions générées sont `1.1.0`, `1.2.0`, etc. Les installations suivantes utilisent la dernière version affichée dans les détails du Blueprint ; elles ne mettent pas automatiquement à jour les objets déjà installés.

## Supprimer un Blueprint

Dans un dépôt accessible en écriture, utilisez **Supprimer** sur sa ligne, puis confirmez. La suppression s'effectue en arrière-plan. Elle retire le Blueprint et toutes ses versions du registre pour tous les utilisateurs de ce dépôt. Elle ne supprime pas les objets déjà installés dans les organisations.

## Blueprint ou transfert de Workflow ?

Utilisez un **Blueprint** lorsque vous voulez conserver dans un dépôt un ensemble réutilisable, éventuellement composé de plusieurs types d'objets, et en publier de nouvelles versions.

Pour un échange ponctuel sous forme de fichier ZIP, suivez le [guide de transfert d'un Workflow avec ses dépendances](../../autres/import-export.md#transferer-un-workflow-avec-ses-dependances-depuis-linterface).

## Intégration API

Les contrats de création, de consultation, de modification et de suppression de Blueprints sont décrits dans les [évolutions de l'API 26.12.x](../../changelogs/version-26.12.x.md#migrations-api).
