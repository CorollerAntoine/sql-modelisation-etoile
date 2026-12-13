# SQL Star Schema Modeling

SQL learning exercises as part of upskilling toward a Data Analyst/Engineer role.

## Contents

| File | Description |
| --- | --- |
| `sql/01_schema_oltp.sql` | Normalized relational model (OLTP) and analytical queries |
| `sql/02_modelisation_etoile.sql` | Star schema model (OLAP) built from the normalized model |

## `boutique` Database — Normalized Model

Two tables linked by a foreign key: `clients` and `commandes`.
Integrity constraints: `NOT NULL`, `UNIQUE` on email, and a foreign key ensuring no order is orphaned.

Queries covering joins, aggregations (`GROUP BY`, `HAVING`), CTEs, and window functions (`ROW_NUMBER`, `LAG`, running totals).

## `boutique` Database — Star Schema Model

Transformation of the normalized model into a decision-support schema: one fact table `fait_ventes` surrounded by three dimensions (`dim_client`, `dim_produit`, `dim_date`).

Loading the fact table resolves dimension keys from the business keys of the source system — the core step of an ETL pipeline.
The scripts are idempotent: they can be re-run without errors.

## Stack

PostgreSQL 17, DBeaver, Git


# SQL Modélisation en Etoile

Exercices d'apprentissage en SQL, dans le cadre d'une montée
en compétences vers un poste de Data Analyst/Engineer.

## Contenu

| Fichier | Description |
|---|---|
| `sql/01_schema_oltp.sql` | Modèle relationnel normalisé (OLTP) et requêtes d'analyse |
| `sql/02_modelisation_etoile.sql` | Modèle en étoile (OLAP) construit à partir du modèle normalisé |

## Base `boutique` — modèle normalisé

Deux tables liées par une clé étrangère : `clients` et `commandes`.
Contraintes d'intégrité : `NOT NULL`, `UNIQUE` sur l'email, clé étrangère
garantissant qu'aucune commande n'est orpheline.

Requêtes couvrant les jointures, les agrégations (`GROUP BY`, `HAVING`),
les CTE et les fonctions fenêtre (`ROW_NUMBER`, `LAG`, cumuls).

## Base `boutique` — modèle en étoile

Transformation du modèle normalisé en schéma décisionnel :
une table de faits `fait_ventes` entourée de trois dimensions
(`dim_client`, `dim_produit`, `dim_date`).

Le chargement de la table de faits résout les clés de dimension à partir
des clés métier du système source — l'étape centrale d'un ETL.
Les scripts sont idempotents : ils peuvent être rejoués sans erreur.

## Stack

PostgreSQL 17, DBeaver, Git
