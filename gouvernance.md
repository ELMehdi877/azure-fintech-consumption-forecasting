# Gouvernance des Données et Conformité RGPD

## 1. Traçabilité et Architecture des Données
* **Source :** Fichier brut `data.csv` (145 366 enregistrements horaires de consommation énergétique)[cite: 1].
* **Stockage brut (Data Lake Gen2) :** Ingestion automatisée via Azure Data Factory dans l'arborescence horodatée `/raw/YYYY/MM/DD/` sans altération des données d'origine.
* **Qualité et Intégrité :** 
  * Suppression des doublons sur l'horodatage (`Datetime`).
  * Gestion des valeurs manquantes par interpolation linéaire pour préserver la continuité temporelle.
  * Tri chronologique strict avant la séparation entraînement/test (80% / 20%).

## 2. Catalogue de Données (Dictionnaire)

### Données brutes (Entrée)
| Nom de la colonne | Type | Description | Donnée personnelle (RGPD) |
| :--- | :--- | :--- | :--- |
| `Datetime` | DateTime (`YYYY-MM-DD HH:MM:SS`) | Date et heure exactes de la mesure de consommation[cite: 1] | Non |
| `PJME_MW` | Float (`float64`) | Consommation électrique enregistrée en mégawatts (Variable cible)[cite: 1] | Non |

### Variables créées (Feature Engineering)
| Nom de la colonne | Type | Description | Source |
| :--- | :--- | :--- | :--- |
| `Hour` | Integer | Heure de la journée (0 à 23)[cite: 3] | Extraite de `Datetime`[cite: 3] |
| `Daysofweek` | Integer | Jour de la semaine (0 = Lundi à 6 = Dimanche)[cite: 3] | Extraite de `Datetime`[cite: 3] |
| `Month` | Integer | Mois de l'année (1 à 12)[cite: 3] | Extraite de `Datetime`[cite: 3] |
| `Quarter` | Integer | Trimestre (1 à 4)[cite: 3] | Extraite de `Datetime`[cite: 3] |
| `Year` | Integer | Année de la mesure[cite: 3] | Extraite de `Datetime`[cite: 3] |
| `Dayofyear` | Integer | Numéro du jour dans l'année (1 à 366)[cite: 3] | Extraite de `Datetime`[cite: 3] |

## 3. Conformité RGPD et Sécurité
* **Minimisation et Anonymisation :** Le jeu de données contient uniquement des mesures agrégées de consommation électrique[cite: 1]. Aucune donnée à caractère personnel (nom, identifiant client, adresse ou donnée bancaire) n'est collectée ni traitée[cite: 1].
* **Souveraineté des données :** L'ensemble des ressources (Storage, Data Factory, Azure ML) est hébergé exclusivement dans la région **North Europe** afin de respecter la réglementation européenne sur la localisation des données.
* **Contrôle d'accès :** L'accès au Data Lake Storage Gen2 depuis Azure Machine Learning est sécurisé via un *Datastore* dédié avec gestion des droits d'accès (RBAC) et chiffrement des données au repos et en transit.