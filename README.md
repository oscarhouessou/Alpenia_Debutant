# Alpenia Lakehouse — Niveau 1 (Débutant)

Projet du parcours **Data Engineer & AI** de l'Académie KPS Technologies (bloc Databricks, niveau 1 sur 4).

**Objectif :** construire la couche brute (*bronze*) du Lakehouse d'Alpenia Assurances, assureur habitation et auto fictif, en transformant six sources hétérogènes (CSV, JSON, Parquet) en tables Delta typées, interrogeables et rechargeables sans duplication.

> Alpenia Assurances est une entreprise fictive. Les données sources fournies par l'académie ne sont pas incluses dans ce dépôt.

## Environnement

- **Plateforme :** Databricks Free Edition (compute serverless)
- **Gouvernance :** Unity Catalog, catalogue `alpenia_dev`, schéma `bronze`, volume `alpenia_dev.bronze.landing`
- **Langages :** Python (PySpark) et SQL
- **Stockage :** tables Delta managées préfixées `brz_`

## Sources de données

| Source | Format | Lignes | Table Delta |
|---|---|---|---|
| Contrats | CSV (séparateur `;`, dates `dd/MM/yyyy`) | 4 000 | `brz_contracts` |
| Clients | CSV | 3 000 | `brz_clients` |
| Tarification | CSV | 6 | `brz_pricing` |
| Sinistres | Parquet (3 fichiers mensuels) | 24 000 | `brz_claims` |
| Interactions web | JSON Lines (structure imbriquée) | 90 000 | `brz_web_events` |
| Expertises | JSON multi-lignes | 450 | `brz_expertises` |

## Contenu du dépôt

```
Alpenia_Debutant/
├── Notebooks/
│   ├── 01_setup.ipynb              # Catalogue, schéma, volume, vérification du dépôt des fichiers
│   ├── 02_ingestion.ipynb          # Lecture des 6 sources, écriture Delta, contrôle d'idempotence
│   ├── 03_transformations.ipynb    # Typage, aplatissement, colonnes dérivées
│   └── 04_exploration.ipynb        # Questions métier SQL, DESCRIBE HISTORY, time travel
├── 1st execution.png               # Contrôle d'idempotence, 1re exécution
├── 2nd execution.png               # Contrôle d'idempotence, 2e exécution
├── schema.png                      # Capture du schéma bronze dans le Catalog Explorer
├── tables.png                      # Capture des tables brz_
└── Rapport Projet Alpenia Lakehouse.docx
```

## Démarche

1. **`01_setup`** : création idempotente (`IF NOT EXISTS`) de la structure Unity Catalog, puis contrôle de l'arborescence et des 10 fichiers déposés dans le volume.
2. **`02_ingestion`** : lecture de chaque format avec ses options propres, écriture en tables Delta managées en mode `overwrite`. Une cellule de contrôle compare le nombre de lignes attendu et obtenu.
3. **`03_transformations`** (DataFrame API uniquement) :
   - typage conforme au modèle cible (dates non ISO, timestamps ISO 8601 avec suffixe `Z`, décimaux) ;
   - aplatissement de la structure `quote` en `quote_product` et `quote_premium_eur` ;
   - colonnes dérivées : `settlement_days`, `items_count`, `is_open` ;
   - comptage des `NULL` avant et après conversion, et notebook ré-exécutable sans corruption.
4. **`04_exploration`** : cinq questions métier en SQL (contrats actifs, ratio de sinistralité, délais de règlement, abandons de devis, coût des expertises), métadonnées Delta et bonus (time travel, `OPTIMIZE`, `VACUUM`).

## Idempotence

Le mode `overwrite` remplace intégralement chaque table à chaque exécution : relancer `02_ingestion` donne exactement les mêmes volumétries, sans doublon.

| 1re exécution | 2e exécution |
|---|---|
| ![1re exécution](1st%20execution.png) | ![2e exécution](2nd%20execution.png) |

> Avec des fichiers quotidiens, il faudrait passer à un chargement incrémental (`COPY INTO` ou Auto Loader, avec `MERGE INTO` sur la clé métier).

## Catalogue

![Schéma bronze](schema.png)

![Tables brz_](tables.png)

## Compétences mobilisées

- Modèle serverless de Databricks et hiérarchie Unity Catalog (catalogue → schéma → table / volume)
- Lecture de CSV, JSON et Parquet, et écriture en Delta
- Différence entre fichier en volume, table managée et table externe
- Transformations PySpark : typage, renommage, aplatissement, colonnes dérivées
- Interrogation SQL depuis un notebook et depuis l'éditeur SQL
- Historique Delta (`DESCRIBE HISTORY`) et time travel

## Livrables

- Notebooks `.ipynb` exécutables de bout en bout dans l'ordre
- Six tables Delta typées dans `alpenia_dev.bronze`
- Preuve d'idempotence et captures du catalogue
- Rapport écrit : [`Rapport Projet Alpenia Lakehouse.docx`](Rapport%20Projet%20Alpenia%20Lakehouse.docx)

## Auteur

**Oscar Houessou** — [@oscarhouessou](https://github.com/oscarhouessou)

Projet réalisé dans le cadre du fil rouge Alpenia, Académie KPS Technologies (KPS Groupe).
