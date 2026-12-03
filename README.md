# Pilotage de la Performance Supply Chain au Maroc

**Analyse Supply Chain | Import Chine → Maroc | SQL · Python · pandas · Power BI**

\<sub>Projet personnel en cours de développement — Données synthétiques\</sub>

## 1. Présentation du projet

Ce projet consiste à concevoir une solution d'analyse et de pilotage de la performance Supply Chain pour un importateur marocain spécialisé dans le matériel électrique et l'éclairage LED, dont les approvisionnements proviennent principalement de Chine.

L'objectif est de construire une chaîne analytique permettant de suivre les coûts d'importation, la rentabilité des produits, la performance des fournisseurs, les niveaux de stock et le comportement commercial des clients.

Le projet s'appuie sur un jeu de données synthétiques inspiré d'un contexte réaliste d'importation et de distribution au Maroc.

**Stack technique :**

- **SQL :** modélisation des données, transformations et analyses.
- **Python :** préparation, traitement et automatisation des données.
- **pandas :** nettoyage, transformation et analyse exploratoire.
- **Power BI :** visualisation des indicateurs et pilotage de la performance.

## 2. Contexte métier

L'entreprise étudiée importe du matériel électrique et des produits d'éclairage LED depuis la Chine pour les commercialiser sur le marché marocain.

Le processus Supply Chain étudié couvre plusieurs étapes :

1. Approvisionnement auprès de fournisseurs internationaux.
2. Transport international et importation.
3. Passage en douane et frais associés.
4. Réception et stockage des marchandises.
5. Distribution et commercialisation au Maroc.
6. Analyse des ventes et de la rentabilité par produit et par ville.

L'enjeu est de transformer les données opérationnelles et commerciales en indicateurs utiles à la prise de décision.

## 3. Objectifs analytiques

### 3.1. Analyse du coût de revient débarqué

Calculer le coût total d'importation des marchandises depuis la Chine jusqu'à leur mise à disposition au Maroc.

Éléments étudiés :

- Valeur d'achat des marchandises.
- Coût du transport international.
- Droits de douane.
- TVA à l'importation.
- Frais de transit et de dédouanement.
- Autres frais liés à l'importation, selon les données disponibles.

**Indicateurs prévus :**

- Coût total d'importation.
- Coût de revient débarqué par produit.
- Coût moyen par unité.
- Répartition des coûts par catégorie.
- Comparaison des coûts entre produits et commandes.

Les taux et règles fiscales seront paramétrables et devront être validés selon la réglementation applicable à chaque produit et opération. La TVA récupérable devra être distinguée du coût économique lorsque cela est pertinent.

### 3.2. Analyse de la marge par produit

Évaluer la rentabilité des produits commercialisés.

**Indicateurs prévus :**

- Chiffre d'affaires par produit.
- Coût de revient unitaire.
- Marge brute par produit.
- Taux de marge.
- Contribution de chaque produit à la marge totale.
- Classement des produits selon leur rentabilité.

### 3.3. Performance des fournisseurs

Analyser la fiabilité des fournisseurs internationaux et leur respect des délais d'approvisionnement.

**Indicateurs prévus :**

- Nombre de commandes par fournisseur.
- Délai moyen d'approvisionnement.
- Retard moyen par rapport à la date prévue.
- Taux de commandes livrées à temps.
- Nombre de commandes en retard.
- Comparaison de la performance entre fournisseurs.

### 3.4. Gestion et couverture des stocks

Évaluer les niveaux de stock et identifier les risques de rupture ou de surstock.

**Indicateurs prévus :**

- Stock disponible par produit.
- Quantité vendue sur une période.
- Consommation moyenne.
- Couverture de stock en jours.
- Produits en risque de rupture.
- Alertes de réapprovisionnement.
- Identification des produits à faible rotation.

### 3.5. Classification ABC

Segmenter les produits selon leur contribution à la valeur des ventes ou à la consommation annuelle.

La classification permettra de distinguer :

| Classe | Interprétation                                                         |
| ------ | ---------------------------------------------------------------------- |
| A      | Produits représentant la part la plus importante de la valeur analysée |
| B      | Produits ayant une contribution intermédiaire                          |
| C      | Produits ayant une contribution plus faible                            |

L'objectif est de faciliter la priorisation des contrôles de stock et des décisions d'approvisionnement.

### 3.6. Analyse clients — RFM

Étudier le comportement des clients selon trois dimensions :

- **Récence (Recency) :** temps écoulé depuis leur dernier achat.
- **Fréquence (Frequency) :** nombre d'achats effectués.
- **Montant (Monetary) :** valeur totale des achats.

L'analyse RFM permettra de segmenter les clients et de comparer leur contribution commerciale selon les villes marocaines.

## 4. Modélisation des données

Le modèle de données sera organisé autour de tables relationnelles permettant de relier les approvisionnements, les produits, les fournisseurs, les stocks, les ventes et les clients.

### Tables envisagées

| Table               | Description                    |
| ------------------- | ------------------------------ |
| `dim_products`      | Référentiel des produits       |
| `dim_suppliers`     | Référentiel des fournisseurs   |
| `dim_customers`     | Référentiel des clients        |
| `dim_cities`        | Villes de commercialisation    |
| `dim_dates`         | Calendrier d'analyse           |
| `fact_purchases`    | Commandes d'achat              |
| `fact_import_costs` | Frais et coûts d'importation   |
| `fact_inventory`    | Mouvements et niveaux de stock |
| `fact_sales`        | Transactions commerciales      |

Cette structure sera ajustée au fur et à mesure de la construction du jeu de données et de la définition des règles métier.

### Exemples de relations

```text
dim_products
     |
     +------ fact_purchases
     |
     +------ fact_inventory
     |
     +------ fact_sales

dim_suppliers
     |
     +------ fact_purchases

dim_customers
     |
     +------ fact_sales

dim_cities
     |
     +------ dim_customers
```

## 5. Analyses SQL prévues

Les requêtes SQL permettront de construire les indicateurs et de préparer les données destinées à Python et Power BI.

Les fonctionnalités SQL étudiées incluent :

- `CASE WHEN` : catégorisation et règles métier.
- `GROUP BY` : agrégation des indicateurs.
- `CTE` : organisation des requêtes analytiques.
- `ROW_NUMBER()` : classement et déduplication.
- `LAG()` et `LEAD()` : comparaison temporelle.
- `SUM() OVER()` : calculs cumulés.
- `NTILE()` : segmentation et classification.
- Fonctions d'agrégation : calcul des coûts, marges et volumes.

### Exemple — classement des produits selon leur chiffre d'affaires

```sql
SELECT
    product_id,
    SUM(quantity * unit_price) AS revenue,
    NTILE(3) OVER (
        ORDER BY SUM(quantity * unit_price) DESC
    ) AS revenue_segment
FROM fact_sales
GROUP BY product_id;
```

### Exemple — suivi des retards fournisseurs

```sql
SELECT
    supplier_id,
    COUNT(*) AS total_orders,
    AVG(
        CASE
            WHEN actual_delivery_date > expected_delivery_date
            THEN DATEDIFF(
                actual_delivery_date,
                expected_delivery_date
            )
            ELSE 0
        END
    ) AS average_delay_days
FROM fact_purchases
GROUP BY supplier_id;
```

*Ces requêtes sont des exemples de logique analytique. Elles seront adaptées aux noms de colonnes et à la structure définitive de la base.*

## 6. Traitement des données avec Python et pandas

Python et pandas seront utilisés pour préparer et analyser les données avant leur exploitation dans Power BI.

Étapes prévues :

1. Chargement des données depuis les sources.
2. Contrôle de la structure et des types de données.
3. Détection et traitement des valeurs manquantes.
4. Détection des doublons et incohérences.
5. Conversion des dates et standardisation des formats.
6. Calcul des indicateurs métier.
7. Préparation des tables analytiques.
8. Vérification de la qualité des données.

L'objectif est de construire un processus reproductible et documenté.

## 7. Tableau de bord Power BI

Le rapport Power BI sera développé en français et organisé autour de plusieurs pages analytiques.

### Page 1 — Vue générale Supply Chain

- Chiffre d'affaires.
- Coût total des importations.
- Marge brute.
- Valeur du stock.
- Nombre de commandes.
- Évolution mensuelle de l'activité.

### Page 2 — Coûts d'importation

- Coût de revient débarqué.
- Répartition des frais d'importation.
- Comparaison des coûts par produit.
- Analyse des coûts par commande.

### Page 3 — Performance fournisseurs

- Délais moyens d'approvisionnement.
- Taux de livraison à temps.
- Retards par fournisseur.
- Évolution des délais.

### Page 4 — Gestion des stocks

- Niveau de stock par produit.
- Couverture en jours.
- Produits à risque de rupture.
- Alertes de réapprovisionnement.
- Classification ABC.

### Page 5 — Performance commerciale

- Chiffre d'affaires par produit.
- Marge par produit.
- Répartition des ventes par ville.
- Segmentation clients RFM.

## 8. Structure prévisionnelle du dépôt

```text
Pilotage-de-la-Performance-Supply-Chain-au-Maroc/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── sql/
│   ├── 01_create_tables.sql
│   ├── 02_data_quality.sql
│   ├── 03_import_cost_analysis.sql
│   ├── 04_supplier_performance.sql
│   ├── 05_inventory_analysis.sql
│   ├── 06_abc_analysis.sql
│   └── 07_rfm_analysis.sql
│
├── python/
│   ├── data_generation.py
│   ├── data_cleaning.py
│   └── supply_chain_analysis.ipynb
│
├── powerbi/
│   └── dashboard/
│
├── docs/
│   └── data_dictionary.md
│
└── README.md
```

*Cette arborescence représente l'organisation cible et sera mise à jour à mesure que les composants seront développés.*

## 9. Avancement du projet

\<sub>Projet en cours de développement — les éléments ci-dessous constituent le périmètre de travail prévu, et non une liste de fonctionnalités déjà finalisées.\</sub>

- [x] Définition du modèle de données.
- [x] Génération du jeu de données synthétiques.
- [x] Création des tables SQL.
- [ ] Contrôles de qualité et nettoyage des données.
- [ ] Calcul du coût de revient débarqué.
- [ ] Analyse des marges par produit.
- [ ] Analyse de la performance fournisseurs.
- [ ] Analyse de la couverture des stocks.
- [ ] Classification ABC.
- [ ] Segmentation clients RFM.
- [ ] Développement du notebook Python.
- [ ] Création du rapport Power BI.
- [ ] Documentation des résultats et des règles métier.

## 10. Résultat attendu

À terme, ce projet doit fournir une solution analytique permettant de :

- Comprendre la structure des coûts d'importation.
- Identifier les produits les plus rentables.
- Évaluer la fiabilité des fournisseurs.
- Anticiper les risques de rupture de stock.
- Prioriser les produits selon leur contribution économique.
- Mieux comprendre la performance commerciale par ville et par segment client.

**Finalité :** transformer les données Supply Chain en indicateurs fiables pour améliorer la visibilité opérationnelle et soutenir la prise de décision.

---

**Technologies :** SQL · Python · pandas · Power BI

**Nature des données :** données synthétiques à vocation pédagogique et analytique.

**Statut :** En cours de développement.
