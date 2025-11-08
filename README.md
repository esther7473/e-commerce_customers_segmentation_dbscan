🛍️ Segmentation des Clients E-commerce – RFM & Clustering (K-Means & DBSCAN)
🎯 Objectif du projet

Ce projet vise à analyser le comportement des clients d’un site e-commerce afin d’identifier des groupes homogènes (segments) partageant des caractéristiques similaires.
L’objectif est d’aider les équipes marketing et produit à mieux comprendre la clientèle, cibler les campagnes et optimiser la fidélisation.

### 🧠 Contexte et enjeux

Dans un environnement e-commerce très compétitif, il est essentiel de :

* Identifier les clients à forte valeur (High Value) ;

* Détecter les clients standards ou inactifs ;

* Repérer les comportements atypiques ou à risque ;

* Adapter les actions marketing (fidélisation, retargeting, offres personnalisées).

### 📂 Description du dataset


* **Customer_ID	Identifiant** : unique du client - Catégoriel
* **recency_days**: 	Jours depuis le dernier achat	RFM - R
* **frequency** : 	Nombre d’achats (identique pour tous ici)	RFM - F
* **Total_Amount**	Montant total dépensé	RFM - M
* **avg_order_value**:	Panier moyen du client - Numérique
* **avg_quantity**:	Quantité moyenne par commande - Numérique
* **avg_unit_price**	Prix moyen unitaire	- Numérique
* **avg_discount**:	Remise moyenne appliquée	- Numérique
* **avg_session_min**:	Durée moyenne des sessions	- Numérique
* **avg_rating**:	Note moyenne donnée par le client - Numérique
* **avg_delivery_days**:	Délai moyen de livraison - Numérique
* **first_order_date / last_order_date**:	Dates des achats 

📦 **Taille de l’échantillon** : 5 000 clients
📅 **Période** : Janvier 2023 – Mars 2024





### 📊 Visualisations clés

Le notebook inclut plusieurs graphiques pour interpréter les résultats :

* Distribution des variables RFM avant/après winsorisation

* Heatmap des moyennes par cluster

* Scatter plots (Total_Amount vs Recency) colorés par cluster

* Répartition des segments (%)


### Graphiques Power BI final :

Dashboard interactif affichant :

* Les proportions des segments

* Les dépenses moyennes par cluster

* L’évolution du montant total dans le temps

### 🧭 Résultats & insights
| Segment         | % Clients | Montant moyen | Récence moyenne | Profil                                      |
|-----------------|------------|----------------|------------------|---------------------------------------------|
| High Value      | ~0.8 %     | 2249 €         | 62 jours         | Fidèles, récents, panier élevé              |
| Standard Value  | ~97 %      | 651 €          | 224 jours        | Clients moyens, inactifs récents            |
| Outliers        | ~2 %       | 1525 €         | 223 jours        | Comportement atypique, remises élevées      |


Recommandations :

* Fidéliser les High Value (programmes VIP, exclusivités).

* Réactiver les Standard Value (campagnes ciblées).

* Analyser les Outliers pour détecter d’éventuelles anomalies (fraude, retours).



🛠️ **Stack technique**

**Langage** : Python 3

**Librairies principales :**

pandas, numpy – Préparation des données

matplotlib, seaborn – Visualisations

scikit-learn – Clustering (K-Means, DBSCAN)

scipy – Winsorisation

**Outil de visualisation :** Power BI

