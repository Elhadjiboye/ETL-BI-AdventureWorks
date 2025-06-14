# Projet ETL et Business Intelligence avec Apache Spark et Power BI

**Année académique** : 2024–2025  
**Université** : Université Gaston Berger (UGB)  
**Institut** : Institut Polytechnique de Saint-Louis (IPSL)  
**Classe** : GeIT 3  
**Cours** : Data Engineering / Analytics  

---

##  Contexte du projet

Ce projet a été réalisé dans le cadre du cours de Data Engineering / Analytics. Il vise à mettre en œuvre une chaîne complète de traitement de données (ETL) à partir de la base AdventureWorks (fournie via un conteneur MSSQL), puis à charger les données nettoyées dans PostgreSQL et à en tirer des indicateurs clés via Power BI.

---

##  Travail effectué

### 1. Extraction des données (E)

- Connexion JDBC de Spark à la base de données MSSQL contenue dans un conteneur Docker.
- Extraction des tables pertinentes :
  - Clients : `Sales.Customer`, `Person.Person`
  - Produits : `Production.Product`, `Production.ProductCategory`
  - Ventes : `Sales.SalesOrderHeader`, `Sales.SalesOrderDetail`
  - Géographie : `Person.Address`, `Person.StateProvince`

### 2. Transformation des données (T)

- Nettoyage :
  - Suppression des valeurs nulles et des doublons
  - Uniformisation des types et des formats
- Enrichissement :
  - Jointure des différentes tables pour obtenir une vue métier unifiée
  - Création de colonnes : date formatée, libellés catégories, etc.
- Agrégation :
  - Calcul du chiffre d’affaires par catégorie, date, région, etc.

### 3. Chargement des données (L)

- Modélisation en étoile dans PostgreSQL avec :
  - Dimensions : `DimCustomer`, `DimProduct`, `DimGeography`, `DimDate`
  - Table de faits : `FactCustomSales` avec les clés étrangères et les mesures
- Utilisation de Spark pour insérer les données transformées dans PostgreSQL via JDBC

### 4. Analyse BI avec Power BI

- Connexion à PostgreSQL depuis Power BI Desktop
- Création de rapports dynamiques interactifs :
  - Évolution des ventes (année, trimestre, mois, jour)
  - Chiffre d'affaires par catégorie, segment client, région
  - Fidélité client
  - Taux de croissance et comparaison inter-période

---

## 📁 Structure du projet

```
etl-bi-adventureworks/
├── etl/
│   └── etl_adventureworks.scala     # Script Spark d’ETL complet
├── sql/
│   └── schema_postgres.sql         # Script SQL de création du modèle en étoile
├── powerbi/
│   └── dashboard.pbix              # Fichier Power BI avec visualisations
├── README.md                       # Ce fichier de documentation
```
## 🔧 Lancer le projet localement

###  Prérequis

- Docker avec images **MSSQL** et **PostgreSQL**
- Apache Spark installé localement (**Scala** ou **PySpark**)
- Power BI Desktop (ou **Tableau** comme alternative)

###  Étapes

1. **Cloner ce dépôt** :
   ```bash
   git clone git@github.com:Elhadjiboye/etl-bi-adventureworks.git
   cd etl-bi-adventureworks
   ```

2. **Lancer MSSQL et PostgreSQL**  
   - Soit via un fichier `docker-compose.yml` (si présent)  
   - Soit manuellement avec `docker run` (images MSSQL & PostgreSQL)

3. **Exécuter le script ETL avec Spark** :
   ```bash
   spark-submit etl/etl_adventureworks.scala
   ```

4. **Créer les tables PostgreSQL** :  
   - Ouvrir le fichier `sql/schema_postgres.sql` dans **pgAdmin** ou exécuter via `psql`.

5. **Ouvrir Power BI et charger le fichier** :
   - Ouvrir `powerbi/dashboard.pbix` pour visualiser les tableaux de bord.

---

## Livrables

**Code ETL avec Apache Spark**  
`etl/etl_adventureworks.scala`

**Modèle de données PostgreSQL (étoile)**  
`sql/schema_postgres.sql`

**Tableau de bord Power BI**  
`powerbi/dashboard.pbix`

**Documentation complète**  
`README.md`


