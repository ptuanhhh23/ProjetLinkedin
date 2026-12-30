# Classification des offres d'emploi LinkedIn selon le niveau d'expérience

Projet réalisé dans le cadre du cours de Python en Master 1 ISADS
(Ingénierie Statistique, Actuariat et Data Science)
à l'Université Paris-Saclay et l'Université de Versailles Saint-Quentin-en-Yvelines

**Auteures** : Tu Anh PHAM et Oumou KABA  
**Enseignant** : M. Bechir Trabelsi
**Année universitaire** : 2026-2027

## 1. Objectif du projet

Lors d'une recherche d'emploi, il peut être difficile pour un débutant
d'identifier les offres correspondant à son niveau d'expérience.

On cherche donc à répondre à la question suivante :

**Peut-on identifier les offres d'emploi destinées aux débutants
à partir des caractéristiques des offres publiées sur LinkedIn ?**

Pour répondre à cette question, on construit un modèle de
classification binaire.

## 2. Données

On utilise le jeu de données [LinkedIn Job Postings (2023-2024)](https://www.kaggle.com/datasets/arshkon/linkedin-job-postings), disponible sur Kaggle.

Le fichier `postings.csv` contient initialement 123 849 offres d'emploi.

On construit une variable cible binaire à partir du niveau
d'expérience renseigné.

| Classe | Niveau d'expérience |
|---|---|
| 1 – Débutant | Internship, Entry level |
| 0 – Expérimenté | Mid-Senior level, Director, Executive |

Les offres de niveau Associate et celles dont le niveau d'expérience
n'est pas renseigné sont exclues de l'étude.

Après cette sélection, on conserve **84 614 observations**.

## 3. Méthodologie

Les principales étapes du projet sont les suivantes :

- Exploration et nettoyage des données.
- Construction de la variable cible.
- Séparation des données en ensembles d'entraînement (80 %) et de test (20 %).
- Traitement des valeurs manquantes, encodage et standardisation.
- Entraînement et comparaison des modèles.
- Sélection des hyperparamètres par validation croisée à cinq plis.
- Évaluation sur l'ensemble de test et analyse des erreurs.

On compare trois approches :

- Un modèle de référence prédisant systématiquement la classe majoritaire.
- La régression logistique.
- Les K plus proches voisins (KNN).

On privilégie le rappel de la classe des débutants afin de limiter
le nombre d'offres pertinentes qui ne seraient pas détectées.

## 4. Résultats principaux

On obtient les résultats suivants sur les 16 923 offres de l'ensemble de test.

| Modèle | Accuracy | Précision | Rappel | F1-score |
|---|---:|---:|---:|---:|
| Baseline | 54,91 % | 0 % | 0 % | 0 % |
| Régression logistique | 67,79 % | 63,77 % | 66,16 % | 64,94 % |
| KNN | 69,61 % | 65,55 % | 68,72 % | 67,10 % |

La précision, le rappel et le F1-score sont calculés pour la classe
des débutants.

Le KNN obtient les meilleurs résultats parmi les modèles étudiés.
Il permet d'identifier 68,72 % des offres destinées aux débutants,
contre 66,16 % pour la régression logistique.

Toutefois, près d'une offre sur trois destinée aux débutants
reste mal classée.
## 5. Organisation du dépôt

Le projet est organisé en quatre notebooks, à exécuter dans l'ordre suivant.

| Notebook | Contenu |
|---|---|
| 01_exploration.ipynb | Exploration des données et construction de la cible |
| 02_Nettoyage et KNN.ipynb | Nettoyage, préparation des données et modélisation KNN |
| 03_RegLog.ipynb | Analyse complémentaire, baseline et régression logistique |
| 04_Comparaison&Conclusion.ipynb | Comparaison des modèles, analyse des erreurs et conclusion |

## 6. Installation et exécution

### Installation des bibliothèques

Le projet a été réalisé avec Python 3.12.

Depuis la racine du projet, installer les bibliothèques nécessaires avec la commande suivante.

```bash
python -m pip install -r requirements.txt
```

### Préparation des données

1. Télécharger le jeu de données depuis Kaggle.
2. Extraire le fichier `postings.csv`.
3. Créer les dossiers `data/raw/` et `data/processed/` à la racine du projet.
4. Placer le fichier `postings.csv` dans `data/raw/`.

### Exécution des notebooks

Exécuter les quatre notebooks dans l'ordre indiqué précédemment,
depuis le dossier `notebooks/`.

Les données préparées et les modèles entraînés sont générés
automatiquement lors de l'exécution des notebooks.

Les fichiers de données et les modèles entraînés ne sont pas
inclus dans le dépôt GitHub.

## 7. Répartition du travail

| Membre | Contributions |
|---|---|
| Tu Anh PHAM | Exploration des données, construction de la cible, baseline et régression logistique |
| Oumou KABA | Nettoyage, préparation des données et modélisation KNN |

La comparaison des modèles, l'analyse des erreurs et la conclusion
ont été réalisées en commun.