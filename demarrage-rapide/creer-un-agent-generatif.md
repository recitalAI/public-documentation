# Créer un Agent génératif

Un Agent génératif utilise un **LLM** (Large Language Model) pour extraire l'information à partir d'un prompt, sans nécessiter de Dataset annoté ni de modèle entraîné.

## 1. Créer l'Agent

Dans le menu latéral, cliquez sur **Agents**, puis sur **Create extraction agent**.

<figure><img src="../.gitbook/assets/demarrage_agents_list.png" alt="Liste des Agents d'extraction"><figcaption>Liste des Agents d'extraction. Bouton de création en haut à droite.</figcaption></figure>

L’assistant de création comporte quatre étapes :

### Étape 1 — Configuration

Renseignez le nom de l’Agent, puis choisissez les langues prises en charge et la configuration OCR. La configuration par défaut de l'organisation est utilisée si rien n'est précisé.

<figure><img src="../.gitbook/assets/demarrage_agent_step1_config.png" alt="Étape Configuration"><figcaption>Étape 1 — langues + OCR.</figcaption></figure>

### Étapes 2 et 3 — Imports (optionnels)

L'étape 2 permet de reprendre des extracteurs depuis un autre Agent. L’étape 3 permet d’attacher un modèle d’extraction entraîné dans Studio. Pour un Agent purement génératif, ces deux étapes peuvent être ignorées.

<figure><img src="../.gitbook/assets/demarrage_agent_step2_agents.png" alt="Étape Extraction agents"><figcaption>Étape 2 — reprise depuis un autre Agent (optionnel).</figcaption></figure>

<figure><img src="../.gitbook/assets/demarrage_agent_step3_models.png" alt="Étape Extraction models"><figcaption>Étape 3 — sélection d'un modèle entraîné (optionnel).</figcaption></figure>

### Étape 4 — Custom extractors

Cliquez sur **Save** pour créer l’Agent, puis sur **Continue to extractors** pour ouvrir la page des extracteurs.

<figure><img src="../.gitbook/assets/demarrage_agent_step4_extractors.png" alt="Étape Custom extractors"><figcaption>Étape 4 — Save pour finaliser, puis Continue to extractors.</figcaption></figure>

## 2. Ajouter un datapoint génératif

Sur la page des extracteurs, cliquez sur **Add**, puis sur **Single data point**.

<figure><img src="../.gitbook/assets/demarrage_extractor_add_menu.png" alt="Menu Add extractor"><figcaption>Menu Add &#x2014; trois types : Single data point, Label Group, Extractors.</figcaption></figure>

Nommez le datapoint, puis sélectionnez **Extraction method → Generative** dans le formulaire de configuration.

<figure><img src="../.gitbook/assets/demarrage_datapoint_methods.png" alt="Choix de la méthode d'extraction"><figcaption>Méthodes d'extraction disponibles : Model (par défaut), Rules, Group, et Generative.</figcaption></figure>

<figure><img src="../.gitbook/assets/demarrage_datapoint_generative_selected.png" alt="Méthode générative sélectionnée"><figcaption>Méthode Generative sélectionnée. La plateforme rappelle que les données sont transmises au fournisseur LLM.</figcaption></figure>

{% hint style="info" %}
Un datapoint génératif transmet le contenu du document au fournisseur LLM configuré dans l'organisation.
{% endhint %}

Pour définir le prompt et régler les paramètres avancés, consultez la [configuration d’un datapoint génératif](../extraction/configurer-un-agent-dextraction/configurer-les-extracteurs-dun-agent.md#datapoint-generatif).

## Pour aller plus loin

- [Configurer les paramètres de l'Agent](../extraction/configurer-un-agent-dextraction/configurer-les-parametres-dun-agent.md) — règles métier, post-traitement, OCR avancé
- [Valider un Agent](../extraction/valider-un-agent/README.md) — charger des documents test et valider la qualité d'extraction
- [Intégration API](../integration-api/authentification.md) — appeler l'Agent depuis vos applications
