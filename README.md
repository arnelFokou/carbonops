# CarbonOps : suivi des émissions carbone avec Databricks

Plateforme de données de bout en bout qui calcule les émissions de CO₂e de 20 usines, les compare à leurs objectifs annuels et permet de les interroger en langage naturel avec un agent Genie.

## Contexte

CarbonOps est une entreprise technologique spécialisée dans l'ESG, qui aide les organisations à transformer leurs données de durabilité en résultats mesurables. Dans ce cas pratique, je joue le rôle d'un **Data & AI Engineer** chargé de construire sa plateforme de suivi carbone.

Le terrain d'étude est un réseau de 20 usines en Inde. Leurs données (électricité, carburants, production, objectifs) sont réparties dans plusieurs fichiers. Le but est de les réunir pour répondre à des questions simples : qui émet le plus, avec quelle efficacité, et qui dépasse son objectif ?

> Le réseau d'usines est fictif. Les données et les facteurs d'émission sont synthétiques et ne conviennent pas à un vrai reporting ESG.

## Exemple de question

> *Can you tell me which city has emitted the most carbon over the last 3 years?*

L'agent Genie écrit la requête SQL, donne la réponse et crée le graphique.

## Architecture

```mermaid
flowchart LR
    A[7 fichiers CSV<br/>GitHub] --> B[Volume<br/>Unity Catalog]
    B --> C[Bronze<br/>données brutes]
    C --> D[Silver<br/>nettoyage et enrichissement]
    D --> E[Gold<br/>émissions, intensité, objectifs]
    E --> F[Metric views<br/>et fonctions SQL]
    E --> G[Agent Genie]
    F --> G
```


### Orchestration avec Lakeflow Jobs

Les notebooks s'enchaînent automatiquement dans un job Lakeflow.

![Job Lakeflow du projet CarbonOps](images/job_lakeflow.png)

### Organisation dans Unity Catalog

Le catalogue `carbonops` contient trois schémas : `bronze`, `silver` et `gold`.

![Catalogue carbonops dans Unity Catalog](images/unity_catalog.png)

## Données

Environ 4 700 lignes, de janvier 2023 à octobre 2026 : consommation d'électricité et de carburants, production, facteurs d'émission, objectifs carbone et informations sur les usines.

## Étapes du pipeline

| Étape | Notebook | Rôle |
|---|---|---|
| 1. Préparation | [`data_setup_notebook`](data_setup_notebook.ipynb) | Crée le catalogue, les schémas et le volume, puis télécharge les fichiers |
| 2. Bronze | [`bronze_notebook`](bronze_notebook.ipynb) | Charge chaque CSV dans une table Delta |
| 3. Silver | [`silver_notebook`](silver_notebook.ipynb) | Déduplique, filtre les valeurs invalides, harmonise les unités (MWh → kWh, L → litre) et ajoute les informations des usines |
| 4. Gold | [`Gold Notebook`](Gold%20Notebook.ipynb) | Calcule les émissions, l'intensité carbone et le suivi des objectifs |
| 5. Analyses | [`parameterized_analytics`](parameterized_analytics.ipynb) | Produit des tables par ville, par État et par usine, avec des paramètres |

## Rendre l'agent Genie fiable

Un agent branché directement sur des tables doit deviner comment calculer chaque indicateur. Il peut alors donner deux réponses différentes à la même question. Les metric views et les fonctions SQL lui fournissent des règles déjà définies.

### Metric views : le vocabulaire métier

Elles définissent chaque indicateur **une seule fois**, avec son nom, sa formule et sa description. L'agent sait ainsi ce que signifie « émissions totales » et peut le calculer par ville, par usine, par secteur ou par année, toujours avec la même formule.

| Metric view | Ce qu'elle apporte à l'agent |
|---|---|
| [`emissions_metrics`](metric_views/Emissions%20metric%20View.ipynb) | Émissions totales, Scope 1, Scope 2, électricité consommée et nombre d'usines |
| [`carbon_intensity_metrics`](metric_views/carbon%20intensity%20metric%20view.ipynb) | Intensité carbone (kg CO₂e par unité produite), émissions totales et production. L'intensité est calculée sur les totaux, et non comme une moyenne des valeurs mensuelles |

*Exemples : « Quelles sont les émissions Scope 2 par État en 2025 ? », « Quelle usine émet le plus de CO₂e par unité produite ? »*

Les deux vues sont complémentaires : la première montre **qui émet le plus**, la seconde **qui produit le plus efficacement**. Une grande usine peut émettre beaucoup tout en étant efficace.

### Fonctions SQL : les réponses aux questions précises

Elles contiennent une **logique déjà écrite et testée**. L'agent n'a plus qu'à fournir les paramètres, au lieu de réécrire une requête complexe à chaque fois.

| Fonction | Ce qu'elle apporte à l'agent |
|---|---|
| [`get_facility_emissions(usine, année)`](functions%20sql/sql_functions.ipynb) | Le bilan Scope 1, Scope 2 et total d'une usine pour une année |
| [`get_target_breaches(année)`](functions%20sql/sql_functions.ipynb) | Les usines qui dépassent leur objectif annuel. Elle ne garde que le dernier mois disponible, pour ne pas additionner des cumuls |

*Exemple : « Quelles usines ont dépassé leur objectif en 2025 ? »*

**En résumé :** les metric views servent à explorer librement les indicateurs, les fonctions à répondre de façon sûre à une question récurrente.

## Indicateurs

| Indicateur | Calcul |
|---|---|
| Scope 1 (tCO₂e) | Σ (carburant × facteur d'émission) / 1000 |
| Scope 2 (tCO₂e) | Σ (électricité en kWh × facteur d'émission) / 1000 |
| Émissions totales (tCO₂e) | Scope 1 + Scope 2 |
| Intensité carbone (kg CO₂e / unité) | Émissions totales × 1000 / unités produites |
| Utilisation de l'objectif (%) | Émissions cumulées de l'année / objectif annuel × 100 |

## Tables gold principales

| Table | Contenu |
|---|---|
| `facility_emissions` | Émissions mensuelles par usine |
| `carbon_intensity` | Émissions rapportées à la production |
| `target_performance` | Cumul annuel, budget restant et statut par rapport à l'objectif |

## Stack

Databricks · Unity Catalog · Delta Lake · PySpark · SQL · Lakeflow Jobs · Metric views · Genie

## Auteur

**Kapoel Fokou**, Data Engineer junior
[LinkedIn](https://www.linkedin.com/in/kapoel-fokou) · [Portfolio](https://arnelfokou.github.io/portfolio/)