
# Optimisation de portefeuille – Markowitz et Sharpe

Projet universitaire de gestion de portefeuille réalisé sous Microsoft Excel.

## 1. Objectifs du projet

L'objectif de ce projet est de construire et de comparer deux portefeuilles d'actions britanniques en utilisant :

- Le modèle moyenne-variance de Markowitz.
- Le modèle de marché de Sharpe.
- Le FTSE 100 comme indice de référence.

## 2. Présentation des données

- **Univers d'investissement :** 10 actions britanniques.
- **Indice de référence :** FTSE 100.
- **Période historique :** janvier 2015 – août 2024.
- **Nombre d'observations par régression :** 2 441.
- **Capital initial simulé :** 1 000 000 €.
- **Période d'évaluation :** mars 2026.

## 3. Méthodologie

### 3.1. Préparation des données

- Traitement des données financières.
- Conversion des devises.
- Calcul des rendements journaliers.
- Calcul des statistiques descriptives.
- Construction de la matrice de variance-covariance.

### 3.2. Modèle de Markowitz

Le modèle de Markowitz permet d'étudier le couple rendement-risque d'un portefeuille.


**Rendement espéré du portefeuille :**

E(Rₚ) = wᵀμ

**Variance du portefeuille :**

σₚ² = wᵀΣw

### 3.3. Modèle de marché de Sharpe

Le modèle de Sharpe permet d'analyser la relation entre le rendement d'un actif et celui du marché.

Rᵢ = αᵢ + βᵢRₘ + εᵢ


- Estimation des coefficients alpha et bêta.
- Régressions linéaires.
- Analyse du risque systématique et spécifique.
- Construction du portefeuille.

## 4. Résultats

### 4.1. Comparaison des performances

Les résultats préliminaires enregistrés dans le classeur Excel sont les suivants :

| Portefeuille | Valeur finale | Performance |
|---|---:|---:|
| Markowitz | 1 015 505 € | +1,55 % |
| Sharpe | 996 892 € | -0,31 % |
| FTSE 100 | 945 735 € | -5,43 % |

![Comparaison des performances](figures/performance_mars.png)

### 4.2. Allocation des portefeuilles

![Allocation des portefeuilles](figures/allocations.png)

## 5. Limites du projet

- Sensibilité aux données historiques.
- Présence de pondérations négatives correspondant à des positions vendeuses.
- Vérification nécessaire de la conversion GBP/EUR.
- Période d'évaluation limitée à un mois.
- Prise en compte des coûts de transaction et de financement à approfondir.

## 6. Compétences mobilisées

- Microsoft Excel
- Gestion quantitative de portefeuille
- Optimisation financière
- Statistiques financières
- Régressions linéaires
- Analyse du risque de marché
- Analyse des performances financières

## 7. Outils utilisés

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

## 8. Cadre académique

Projet universitaire réalisé dans le cadre d'une formation en ingénierie financière et modélisation.

Ce projet est réalisé à des fins pédagogiques et ne constitue pas une recommandation d'investissement.
