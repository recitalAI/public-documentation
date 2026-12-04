---
description: Rendez-vous dans l'onglet "Extracteurs".
---

# Configurer les extracteurs d'un Agent

{% hint style="info" %}
Si l'Agent a été créé à partir d'un modèle existant (custom ou sur étagère), tous les labels du modèle sont créés comme des champs uniques.
{% endhint %}

## Créer un nouveau champs unique

### Création

Un champ unique, comme son nom l'indique, ne sera extrait qu'une seule fois dans un document. Par exemple, sur une facture : la date d'émission, le montant HT ou le n° de facture.

<figure><img src="../../.gitbook/assets/image (32).png" alt="Création d&#x27;un champ unique"><figcaption></figcaption></figure>

Ajoutez un Datapoint, donnez un nom à votre nouveau champ, puis enregistrez.

### Configuration

<figure><img src="../../.gitbook/assets/image (33).png" alt="Configuration d&#x27;un champ unique"><figcaption></figcaption></figure>

#### Type de valeur (Value type)

Le type de valeur normalise le champ extrait. Il se choisit dans une liste déroulante :

<figure><img src="../../.gitbook/assets/datapoint_value_type.png" alt="Liste des types de valeur"><figcaption><p>Les types de valeur disponibles pour un datapoint.</p></figcaption></figure>

| Value type        | Détail                                                                                                                                                                    | Exemples                                                    |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| **Any** (Tout)    | N'importe quelle chaîne de caractères — valeur par défaut.                                                                                                                | Nom, Prénom, Désignation                                    |
| **Date and time** | Une date accompagnée d'une heure.                                                                                                                                         | Date et heure de dépôt, horodatage d'un accusé de réception |
| **Date**          | Une date, normalisée au format `YYYY-MM-DD`.                                                                                                                              | Date d'émission, date d'échéance                            |
| **Time**          | Une heure seule.                                                                                                                                                          | Heure de rendez-vous, heure de passage                      |
| **Integer**       | Un nombre entier.                                                                                                                                                         | Nombre d'unités, quantité                                   |
| **Float**         | Un nombre décimal.                                                                                                                                                        | Montant HT, pourcentage                                     |
| **Regex**         | Normalise la valeur avec une expression régulière et, si besoin, un remplacement. Les groupes capturés peuvent être réutilisés dans le remplacement (voir ci-dessous). | N° de téléphone, référence client, code-barres              |

#### Normaliser une valeur avec une expression régulière

Dans l'onglet **Extracteurs**, créez ou modifiez un champ, puis choisissez **Regex** dans **Type de valeur**. Saisissez le motif dans le champ **Regex**. Pour remplacer chaque correspondance, activez **Remplacez la valeur par :** et saisissez le texte de remplacement.

Les parenthèses capturantes du motif définissent des groupes numérotés à partir de 1. Dans le remplacement, utilisez `\g<1>`, `\g<2>`, etc. pour réinsérer les groupes dans l'ordre souhaité. Chaque référence doit correspondre à un groupe capturé existant. Par exemple, `\g<2>-\g<1>` inverse les deux groupes en les séparant par un tiret.

##### Exemple : supprimer les points tout en conservant les lettres

Pour transformer `C.N.R.A.C.L` en `CNRACL` :

1. Choisissez **Regex** comme **Type de valeur**.
2. Dans **Regex**, saisissez `([A-Za-z])\.`. Les parenthèses capturent chaque lettre et `\.` correspond à un point littéral.
3. Activez **Remplacez la valeur par :** et saisissez `\g<1>` pour réinsérer la lettre capturée sans le point.
4. La valeur normalisée obtenue est `CNRACL`.

Le remplacement s'applique à toutes les correspondances du motif. Dans l'interface, laisser le champ de remplacement vide n'envoie pas de remplacement : la valeur normalisée correspond alors à la première correspondance trouvée par le motif. Cela ne supprime donc pas les correspondances. Pour retirer des caractères tout en conservant une partie du texte, capturez cette partie et réinsérez-la dans le remplacement, comme dans l'exemple ci-dessus.

#### **Méthode d'extraction**

C'est la façon dont le champ sera extrait dans le document.

La méthode par défaut est **Model** : sélectionnez le modèle entraîné et sa version, puis le label du modèle correspondant.

{% hint style="info" %}
À noter que plusieurs modèles peuvent être utilisés pour des champs différents. Cela permet, par exemple, d'associer 2 labels à un même mot (ce qui est impossible avec un seul modèle). Cependant, lors d'une prédiction, chaque modèle sera appelé, ce qui augmentera le temps de traitement.

Par exemple, configurer un premier extracteur "Adresse", qui capture une adresse entière, et un deuxième extracteur "Code Postal" depuis un autre modèle. Ainsi, dans le document, le code postal aura à la fois le label "Code Postal" et "Adresse".
{% endhint %}

Il est également possible d'utiliser les expressions régulières (**Rules**) pour extraire un champ : saisissez la regex, puis, en option, délimitez une zone du document où chercher l'expression.

{% hint style="info" %}
Il est aussi possible de sélectionner **Generative** comme méthode d'extraction.

En mode génératif, le nom et la description du datapoint servent de consigne au LLM pour extraire la valeur. Une description peut aussi être renseignée au niveau de l'Agent d'extraction.
{% endhint %}

## Créer un nouveau groupe de champs

### Création

Lorsqu’il s’agit de lignes d’un tableau par exemple, il convient de les mettre sous forme de groupe. Si vous avez créé un Agent depuis un modèle, supprimez les champs concernés de la partie "Data point" et créez un groupe d’étiquettes.

<figure><img src="../../.gitbook/assets/image (34).png" alt="Création d&#x27;un groupe de champs"><figcaption></figcaption></figure>

Rentrez le nom du groupe et choisissez le modèle d'extraction utilisé pour ce groupe.

### Configuration

#### Méthode d'agrégation

* **Ligne** : Les éléments sur une même ligne sont rassemblés en un groupe. Par exemple avec les factures pour rassembler dans un même groupe la désignation, le prix, la quantité, etc.
* **Ligne divisée** : Identique à ligne, mais permet d'avoir 2 groupes différents si 2 tableaux sont côte à côte sur la même ligne par exemple.
* **Colonne** : Les éléments sur une même colonne sont rassemblés en un groupe.
* **Bloc** : Les éléments successifs dans un document sont rassemblés en un groupe sans contrainte de ligne ou de colonne (seul l'ordre de lecture compte). Un nouveau groupe est créé à chaque nouvelle itération.
* **Cluster** : Permet de rapprocher des champs par proximité dans le document, sans tenir compte d'un alignement vertical ou horizontal. Par exemple pour les adresses (rue, code postal, ville)
* **Ligne de tableau** : Utilisation de la détection de tableau requis. Identique à LIGNE mais se base sur la reconnaissance de tableau.
* **Cellule de tableau** : Utilisation de la détection de tableau requis. Identique à COLONNE mais se base sur la reconnaissance de tableau.

<figure><img src="../../.gitbook/assets/image (34).png" alt="Configuration d&#x27;un groupe de champs"><figcaption></figcaption></figure>

**Conserver les valeurs des X meilleurs pages :** Par défaut dans un groupe, toutes les occurrences du groupe (sous-groupe) seront extraites, mais il est possible de limiter les extractions seulement aux "meilleures" pages. Particulièrement utile si on sait par exemple que l'information n'est que sur 1 page. Si l'option est activée, alors on peut exclure lors du calcul des meilleures pages les pages contenant une valeur spécifique.

**Créer des sous-groupes vides pour les étiquettes primaires sans valeur :** Utilisation avancée des groupes, permettant de créer autant de sous-groupe qu'il existe de champs primaires.

**Afficher les étiquettes primaires sans valeur** : Par défaut les champs d'un sous-groupe non-extrait n'apparaissent pas dans les résultats. Si cette option est activée, ils apparaitront avec la valeur "N/A". Cela permet d'avoir un squelette de JSON fixe lors de l'envoie des résultats.

**Afficher les groupes à valeur unique** : Par défaut un sous-groupe est créé si 2 champs ou plus sont présents. Si cette option est activée, un groupe est créé même avec 1 seul champ, si ce dernier est primaire.

#### Ajouter les champs à extraire dans le groupe

Ajoutez un par un les champs provenant du modèle à ajouter dans le groupe. Pour chaque champ, vous pouvez configurer un type de valeur (voir "[Créer un nouveau champ unique](configurer-les-extracteurs-dun-agent.md#creer-un-nouveau-champs-unique)"), et désigner si ce dernier est primaire ou non. Un champ primaire autorise la création d'un sous-groupe s'il est extrait. Le sous-groupe n'est pas créé si aucun champ primaire n'est extrait.

## Datapoint génératif <a href="#datapoint-generatif" id="datapoint-generatif"></a>

Au-delà des méthodes basées sur un modèle entraîné, des règles ou un groupe, un datapoint peut être configuré pour extraire la valeur via un **LLM** (Large Language Model). C'est le **datapoint génératif**.

### Activer le mode génératif

Dans la configuration d'un datapoint (créé via **Add → Single data point**), sélectionner **Extraction method → Generative**.

<figure><img src="../../.gitbook/assets/demarrage_datapoint_methods.png" alt="Choix de la méthode d&#x27;extraction"><figcaption><p>Les 4 méthodes : Model, Rules, Group, Generative.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/demarrage_datapoint_generative_selected.png" alt="Méthode générative sélectionnée"><figcaption><p>Méthode Generative active. Un avertissement rappelle que les données sont partagées avec le fournisseur LLM.</p></figcaption></figure>

### Cas d'usage

* **Champs non structurés** : résumé, analyse de sentiment, classification libre — là où une expression régulière ou un modèle entraîné classique ne suffit pas
* **Démarrage rapide** : pas de Dataset à constituer ni à annoter, le prompt suffit
* **Champs rares** : valeurs présentes dans peu de documents, où un modèle entraîné manquerait de données

{% hint style="info" %}
Un datapoint génératif transmet le contenu du document au fournisseur LLM configuré dans l'organisation.
{% endhint %}

### Cross-refs

* [Créer un Agent génératif](../../demarrage-rapide/creer-un-agent-generatif.md) — tutoriel de démarrage
* [Configurer les paramètres d'un Agent](configurer-les-parametres-dun-agent.md) — paramètres avancés et configuration LLM côté organisation
