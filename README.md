# 📊 Projet Lias-BI — Business Intelligence & Analyse de données

![Formation](https://img.shields.io/badge/Formation-BUT%20Science%20des%20données-blue)
![Semestre](https://img.shields.io/badge/Semestre-S3%20VCOD-green)
![PowerBI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=mysql&logoColor=white)

**Auteur** : Alexan RAVONNEAUX
**Formation** : BUT Science des données – IUT de Niort – Université de Poitiers
**Parcours** : VCOD (Valorisation et Conception des Outils Décisionnels)
**Semestre** : Semestre 3 – BUT 2 (2025-2026)

---

## 📋 Description

Projet complet de Business Intelligence réalisé pour **Lias-BI**. L'objectif est de concevoir un système décisionnel de A à Z : modélisation de la base de données, pipeline de transformation des données, et création d'un tableau de bord interactif Power BI permettant de piloter l'activité et d'analyser les performances.

## 🎯 Objectifs pédagogiques

- Concevoir une architecture de données décisionnelle adaptée à la BI
- Modéliser et implémenter une base de données relationnelle (schéma en étoile/flocon)
- Créer des rapports et tableaux de bord interactifs avec Power BI
- Calculer des indicateurs clés de performance (KPI) via des mesures DAX
- Interpréter et communiquer des insights data à un public non technique

## 🔧 Technologies utilisées

| Outil | Rôle |
|-------|------|
| Power BI Desktop | Tableaux de bord et visualisations interactives |
| SQL / MySQL | Modélisation et interrogation de la base de données |
| DAX | Calcul de mesures, KPI et indicateurs |
| Excel | Source de données et prétraitement initial |

## 📂 Structure du projet

`
Projet_LiasBi_PowerBI_SQL/
├── README.md
└── Lias-Bi-projet/       # Contenu principal du projet
    ├── dashboard/        # Fichiers Power BI (.pbix)
    ├── sql/              # Scripts SQL (schéma, requêtes)
    ├── data/             # Jeux de données sources
    └── rapport/          # Documentation et rapport final
`

## 🚀 Comment utiliser ce projet

1. **Base de données** : Exécuter les scripts SQL du dossier sql/ pour créer et alimenter la base
2. **Power BI** : Ouvrir le fichier .pbix avec Power BI Desktop (version 2023+)
3. **Connexion** : Reconfigurer la source de données vers votre instance MySQL locale
4. **Exploration** : Utiliser les filtres et slicers du dashboard pour l'analyse

## 📊 Résultats / Points clés

- Modèle de données en étoile optimisé pour les requêtes analytiques
- Dashboard interactif avec filtres dynamiques (période, région, catégorie)
- KPI principaux : chiffre d'affaires, évolution mensuelle, répartition des ventes
- Rapport final avec analyses et recommandations stratégiques
