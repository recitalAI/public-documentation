# Créer un Workflow

Un Workflow orchestre plusieurs étapes (extraction, classification, post-traitement, actions) appliquées aux documents qui le traversent. Il se construit visuellement dans l'éditeur.

## 1. Créer le Workflow

Dans le menu latéral, cliquez sur **Workflows**, puis sur **Create workflow**.

<figure><img src="../.gitbook/assets/demarrage_workflows_list.png" alt="Liste des Workflows"><figcaption>Liste des Workflows existants. Bouton de création en haut à droite.</figcaption></figure>

Saisissez le nom, puis cliquez sur **Save** pour ouvrir l’éditeur.

<figure><img src="../.gitbook/assets/demarrage_workflow_create_form.png" alt="Formulaire de création"><figcaption>Étape unique &#x2014; un nom et Save.</figcaption></figure>

## 2. L'éditeur de Workflow

Le canvas s'ouvre en mode **Draft** avec deux étapes par défaut : **Start** (entrée) et **Done** (sortie). Aucune transition n'est définie — la liste de validation à gauche signale les erreurs structurelles à corriger avant publication.

<figure><img src="../.gitbook/assets/demarrage_workflow_canvas_empty.png" alt="Éditeur du Workflow en brouillon avec les étapes Start et Done"><figcaption>Canvas avec Start et Done par défaut. Le panneau de gauche liste les erreurs de configuration.</figcaption></figure>

## 3. Ajouter des étapes

Cliquez sur **Add step** pour ouvrir la **Steps Library** : un catalogue de modules filtrables par 16 étiquettes (Action, AI agent, Archive, Automation, Classification, Code, Document, Email, Extraction, Generation, Input, Output, Post-processing, Review, State, Validation).

<figure><img src="../.gitbook/assets/demarrage_workflow_steps_library.png" alt="Steps Library"><figcaption>Steps Library &#x2014; modules filtrables par étiquette ; le champ de recherche filtre par nom. Le nombre de modules par catégorie dépend des Agents et modèles de votre organisation.</figcaption></figure>

Cliquez sur un module pour l’ajouter au canvas. Reliez ensuite **Start**, vos étapes et **Done** en ajoutant des transitions.

Pour choisir les étapes à ajouter, consultez le [catalogue des modules Workflow](../workflow/les-modules-workflow.md).

## 4. Tester et publier

Une fois les transitions définies, utilisez **Test workflow** pour exécuter le brouillon sur un document de test, sans le publier. Les modules s'exécutent réellement : vérifiez leurs destinations avant de lancer le test. Quand le résultat est correct, cliquez sur **Publish version**, puis vérifiez que la version est active. Si elle reste publiée mais inactive, cliquez sur **Activate**. Consultez le [guide de test d'un Workflow](../workflow/creer-un-workflow.md#tester-un-workflow) pour en savoir plus.

## Pour aller plus loin

- [Connexion boîte mail](../workflow/connexion-boite-mail.md) — déclencher le Workflow sur les mails entrants
- [Les jobs](../workflow/jobs.md) — suivre les exécutions
- [Intégration API > Workflow](../integration-api/workflow/README.md) — appeler le Workflow depuis vos applications
