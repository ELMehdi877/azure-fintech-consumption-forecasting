# ⚡ Pipeline End-to-End de Prévision de la Consommation Énergétique sur Microsoft Azure

[![Azure Data Factory](https://img.shields.io/badge/Azure-Data%20Factory-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![ADLS Gen2](https://img.shields.io/badge/Azure-Data%20Lake%20Gen2-0089D6?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![Azure Machine Learning](https://img.shields.io/badge/Azure-Machine%20Learning-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![RGPD Compliant](https://img.shields.io/badge/Gouvernance-RGPD%20OK-2ea44f)](https://gdpr.eu/)

## 📋 Contexte du Projet

Dans le cadre d'un projet Data & Machine Learning au sein d'une entreprise du secteur **fintech**, ce dépôt présente la conception et la mise en œuvre d'un pipeline complet (*end-to-end*) sur **Microsoft Azure** destiné à prévoir la consommation électrique horaire (**`PJME_MW`**).

L'architecture couvre l'ensemble du cycle de vie de la donnée et du modèle :
1. **Ingestion et orchestration** automatisées via **Azure Data Factory**.
2. **Stockage hiérarchique immuable** sur **Azure Data Lake Storage Gen2** (`/raw/YYYY/MM/DD/`).
3. **Catalogage, traçabilité et conformité RGPD** dans **Azure Machine Learning**.
4. **Prétraitement, Feature Engineering et entraînement** sur **Azure ML Designer** avec calcul élastique (*Autoscale*).
5. **Enregistrement en production** et **pipeline d'inférence temps réel**.

---

## 🏗️ Architecture du Système

```text
[Source CSV (PJME_hourly)]
        │
        ▼  (Azure Data Factory : Copy Data)
[ADLS Gen2 : stfintechmehdi] ──► /datalake/raw/YYYY/MM/DD/data.txt
        │
        ▼  (Datastore : ds_fintech_datalake)
[Azure ML Data Asset : pjme-raw-data (v1)] ──► Tags: Stage=Raw | RGPD=Anonymise_OK
        │
        ▼  (Azure ML Designer - Compute: Standard_DS11_v2, Autoscale 0-1)
┌─────────────────────────────────────────────────────────────────────────┐
│  1. Prétraitement & Feature Engineering (exp-pjme-preprocessing)        │
│     Summarize Data ─► Clean Missing ─► Remove Duplicates ─► Edit Meta   │
│     ─► Execute Python Script (hour, dayofweek, month, year, quarter...) │
└─────────────────────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  2. Entraînement & Évaluation (exp-pjme-training)                       │
│     Select Columns ─► Split Data (80/20 chronologique)                  │
│     ─► Boosted Decision Tree Regression ─► Train ─► Score ─► Evaluate   │
└─────────────────────────────────────────────────────────────────────────┘
        │
        ▼  (Model Registry)
[Modèle Enregistré : forecastingmodelv1:1] ──► Tag: Stage=Production
        │
        ▼  (Real-time Inference Pipeline)
[Pipeline d'Inférence : exp-pjme-inference] ──► Score Model ─► Web Service Output
```

---

## ⚙️ Spécifications des Ressources Azure

| Composant | Nom de la Ressource | Configuration & Paramètres Clés |
| :--- | :--- | :--- |
| **Storage Account (ADLS Gen2)** | `stfintechmehdi` | Hierarchical Namespace activé, Conteneur `datalake`, Accès `Hot` |
| **Data Factory** | `adf-fintech-mehdi` | Activité `Copy Data` (`Copy_7nr`), `AutoResolveIntegrationRuntime` |
| **Azure ML Workspace** | `mlw-fintech-mehdi-02` | Région `North Europe` / `West Europe`, Datastore `ds_fintech_datalake` |
| **Compute Cluster** | `cluster-fintech-mehdi` | CPU `Standard_DS11_v2` (2 vCPU, 14 Go RAM), **Autoscale : 0 à 1 nœud** |
| **Data Asset Brut** | `pjme-raw-data` (v1) | Type `Tabular (mltable)`, 145 366 lignes (4,57 MiB) |
| **Modèle Enregistré** | `forecastingmodelv1` (v1) | Algorithme *Boosted Decision Tree Regression*, Tag `Stage : Production` |

---

## 🛠️ Pipeline de Prétraitement & Feature Engineering

Le nettoyage et l'enrichissement des séries temporelles sont orchestrés dans **Azure ML Designer** :

1. **`Summarize Data` :** Calcul des statistiques descriptives (moyenne, écart-type, quartiles, valeurs manquantes).
2. **`Clean Missing Data` :** Imputation / nettoyage des valeurs manquantes sur `Datetime` et `PJME_MW`.
3. **`Remove Duplicate Rows` :** Dédoublonnage strict sur la clé primaire temporelle `Datetime`.
4. **`Edit Metadata` :** Typage explicite de la colonne `Datetime` en format `DateTime`.
5. **`Execute Python Script` :** Tri chronologique croissant et extraction de 6 variables calendaires explicatives :

```python
import pandas as pd

def azureml_main(dataframe1 = None, dataframe2 = None):
    df = dataframe1.copy()
    df['Datetime'] = pd.to_datetime(df['Datetime'])
    df = df.sort_values('Datetime').reset_index(drop=True)

    # Création des variables temporelles (Feature Engineering)
    df['hour'] = df['Datetime'].dt.hour
    df['dayofweek'] = df['Datetime'].dt.dayofweek
    df['month'] = df['Datetime'].dt.month
    df['year'] = df['Datetime'].dt.year
    df['quarter'] = df['Datetime'].dt.quarter
    df['dayofyear'] = df['Datetime'].dt.dayofyear

    return df,
```

---

## 📈 Entraînement, Découpage Temporel et Résultats

* **Sélection des variables (`Select Columns in Dataset`) :** Conservation exclusive de la cible `PJME_MW` et des 6 variables numériques temporelles (`hour`, `dayofweek`, `month`, `year`, `quarter`, `dayofyear`).
* **Découpage des données (`Split Data`) :** Split strictement chronologique (**80 % Train / 20 % Test** avec `Randomized split = False`) pour prévenir toute fuite de données (*data leakage*).
* **Algorithme :** `Boosted Decision Tree Regression`.

### Métriques de Performance (`Evaluate Model`)

| Métrique d'Évaluation | Valeur Obtenue | Interprétation |
| :--- | :---: | :--- |
| **Coefficient of Determination ($R^2$)** | **`0.5835`** | 58,35 % de la variance expliquée par les seules variables calendaires |
| **Mean Absolute Error ($\text{MAE}$)** | **`3 138.13 MW`** | Écart moyen d'environ 3,14 GW sur une charge réseau de 30–35 GW |
| **Root Mean Squared Error ($\text{RMSE}$)** | **`4 187.27 MW`** | Sensibilité aux pics de consommation liés aux événements climatiques |
| **Relative Absolute Error ($\text{RAE}$)** | **`0.6227`** | Gain de ~38 % par rapport à une prédiction naïve par la moyenne |
| **Relative Squared Error ($\text{RSE}$)** | **`0.4165`** | Cohérent avec $1 - R^2$ |

---

## 🔒 Gouvernance des Données, Conformité RGPD & FinOps

* **Zone Raw Immuable :** Partitionnement horodaté `/raw/YYYY/MM/DD/` dans ADLS Gen2 assurant l'auditabilité complète des données ingérées.
* **Catalogage & Métadonnées :** Enregistrement des actifs dans Azure ML avec documentation détaillée et balises de gouvernance (`Stage : Raw`, `Stage : Processed`, `RGPD : Anonymise_OK`).
* **Conformité RGPD :** Jeu de données agrégé à l'échelle du réseau électrique régional ne contenant aucune donnée à caractère personnel (PII).
* **Optimisation FinOps :** Configuration du cluster `Standard_DS11_v2` avec `Min nodes = 0` et extinction automatique après 120 secondes d'inactivité afin d'éviter toute facturation au repos.

---

## 📂 Structure du Dépôt

```text
├── rapport_projet_azure_ml.pdf   # Rapport technique complet avec captures d'exécution
└── README.md                     # Documentation générale du projet et de l'architecture
```

---

## 🚀 Perspectives d'Amélioration

* **Enrichissement exogène :** Intégration de données météorologiques horaires (température, humidité, nébulosité) fortement corrélées à la demande de chauffage et de climatisation.
* **Variables retardées (*Lag Features*) :** Ajout de la consommation observée à $J-1$ ($t-24\text{h}$) et $J-7$ ($t-168\text{h}$) ainsi que de moyennes mobiles pour viser un $R^2 > 0,85$.
* **Déploiement CI/CD :** Exposition du pipeline d'inférence temps réel sur un *Managed Online Endpoint* avec surveillance de la dérive des données (*Data Drift*).

---

**Auteur :** El Mehdi Lahrach  
**Technologies :** Microsoft Azure Data Factory • Azure Data Lake Storage Gen2 • Azure Machine Learning Designer • Python (Pandas)