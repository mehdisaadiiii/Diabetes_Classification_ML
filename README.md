# Classification du diabète par apprentissage automatique

Projet de Machine Learning (EFREI M1 – BDML2) : prédiction de la présence de diabète à partir de paramètres de santé (dataset Pima Indians Diabetes).

**Auteur :** Mehdi SAADI

---

## Objectifs

- Déterminer si un patient est diabétique à partir de variables médicales.
- Analyser le jeu de données, prétraiter les données, entraîner des modèles de classification et évaluer leurs performances.

## Dataset

- **Source :** Pima Indians Diabetes (disponible sur Kaggle ou ressources classiques).
- **Fichier :** `diabetes.csv`
- **Variables :**
  - **Entrées :** Pregnancies, Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction, Age
  - **Cible :** Outcome (0 = absence de diabète, 1 = présence de diabète)
- **Taille :** 768 observations, 8 features + 1 variable cible

## Structure du projet

```
.
├── diabetes.csv                                    # Données
├── Project_Diabetes_classification_ML_Mehdi_SAADI_BDML2.ipynb   # Notebook principal
├── project_diabetes_classification_ml_mehdi_saadi_bdml2.py     # Script Python (export du notebook)
├── Rapport_Mehdi_SAADI_BDML2.pdf                   # Rapport du projet
└── README.md
```

## Déroulement de l’analyse

1. **Prétraitement (EDA)**  
   Chargement des données, description des variables, distribution des classes, histogrammes, matrice de corrélation, détection des valeurs manquantes et des outliers.

2. **Sélection de variables**  
   Utilisation des corrélations avec `Outcome` et de l’analyse des redondances pour retenir les variables les plus pertinentes (Glucose, BMI, Age, Pregnancies, DiabetesPedigreeFunction).

3. **Réduction de dimensionnalité (PCA)**  
   Application d’une PCA avec StandardScaler ; choix de 3 composantes principales (critère du coude, ~76 % de variance expliquée).

4. **Modèles de classification**  
   Comparaison de 4 algorithmes :
   - Arbre de décision  
   - Random Forest  
   - Régression logistique  
   - SVM (noyau RBF)

5. **Évaluation**  
   Métriques : exactitude (accuracy), précision, rappel, F1-score, matrices de confusion. Meilleur modèle en exactitude : **Régression logistique** (≈ 0,75).

## Prérequis

- Python 3
- Bibliothèques : `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`

Installation des dépendances :

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Utilisation

1. Cloner le dépôt et se placer dans le dossier du projet.
2. S’assurer que `diabetes.csv` est dans le même répertoire que le notebook ou le script.
3. Lancer le notebook Jupyter ou le script Python :

```bash
jupyter notebook Project_Diabetes_classification_ML_Mehdi_SAADI_BDML2.ipynb
```

ou

```bash
python project_diabetes_classification_ml_mehdi_saadi_bdml2.py
```

## Références

- Dataset : [Pima Indians Diabetes Database](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database) (Kaggle / UCI).
- Rapport détaillé : voir `Rapport_Mehdi_SAADI_BDML2.pdf`.
