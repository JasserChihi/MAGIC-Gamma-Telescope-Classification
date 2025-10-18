# Classification MAGIC (Gamma Telescope)

Ce dépôt contient un notebook d'exemple pour la classification des évènements détectés par le télescope MAGIC (jeu de données "MAGIC Gamma Telescope"), avec exploration des données, prétraitement, équilibrage, et essais de classifieurs (k-NN, Naive Bayes, etc.).

## Table des matières

- [Présentation](#présentation)
- [Fonctionnalités](#fonctionnalités)
- [Technologies utilisées](#technologies-utilisées)
- [Installation](#installation)
- [Préparation des données](#préparation-des-données)
- [Utilisation](#utilisation)
- [Résultats et métriques](#résultats-et-métriques)
- [Améliorations possibles](#améliorations-possibles)

## Présentation

Le notebook `MAGIC_example.ipynb` illustre un pipeline de classification supervisée sur le dataset MAGIC (disponible via l'UCI Machine Learning Repository). L'objectif est de distinguer les évènements gamma des hadrons à partir de 10 descripteurs (fLength, fWidth, fSize, fConc, fConc1, fAsym, fM3Long, fM3Trans, fAlpha, fDist).

Le notebook couvre : chargement des données, visualisations (histogrammes par classe), normalisation, ré-échantillonnage (oversampling), séparation train/validation/test, entraînement et évaluation de classifieurs simples (k-NN, Naive Bayes) et affichage des rapports de classification.

## Fonctionnalités

- Chargement du fichier raw `magic04.data` et assignation des noms de colonnes.
- Conversion de la cible en binaire (g → 1 pour gamma, autre → 0).
- Visualisations de distributions par classe pour chaque attribut.
- Partitionnement aléatoire en ensembles train / validation / test.
- Standardisation des features (StandardScaler).
- Ré-équilibrage optionnel par RandomOverSampler (imbalanced-learn).
- Entraînement et évaluation de modèles de classification (k-NN, Naive Bayes).
- Calcul et affichage des métriques de classification (precision, recall, f1-score, accuracy).

## Technologies utilisées

- Python 3.x
- pandas, numpy (manipulation des données)
- matplotlib (visualisation)
- scikit-learn (prétraitement, k-NN, metrics)
- imbalanced-learn (RandomOverSampler)
- Jupyter Notebook / Google Colab

## Installation

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/JasserChihi/MAGIC-Gamma-Telescope-Classification.git
   cd MAGIC-Gamma-Telescope-Classification
   ```

2. (Optionnel) Créer et activer un environnement virtuel :
   ```bash
   python -m venv venv
   source venv/bin/activate  # macOS / Linux
   venv\Scripts\activate     # Windows
   ```

3. Installer les dépendances :
   - Si un fichier requirements.txt est présent :
     ```bash
     pip install -r requirements.txt
     ```
   - Sinon installer manuellement :
     ```bash
     pip install pandas numpy matplotlib scikit-learn imbalanced-learn jupyter
     ```

## Préparation des données

1. Télécharger le fichier `magic04.data` (UCI ML Repository : MAGIC Gamma Telescope dataset) et placer le fichier à la racine du projet (même dossier que le notebook) ou ajuster le chemin dans le notebook.
2. Le notebook attend les colonnes suivantes (dans cet ordre) :
   - fLength, fWidth, fSize, fConc, fConc1, fAsym, fM3Long, fM3Trans, fAlpha, fDist, class
3. Le notebook convertit la colonne `class` en binaire : `class = (class == 'g').astype(int)` (1 = gamma, 0 = hadron).

## Utilisation

- Ouvrir et exécuter le notebook localement :
  ```bash
  jupyter notebook MAGIC_example.ipynb
  ```
  Exécuter les cellules (Shift+Enter) de haut en bas.

- OU ouvrir dans Google Colab :
  1. Aller sur https://colab.research.google.com/
  2. File → Open notebook → GitHub → collez l'URL du dépôt ou du fichier `MAGIC_example.ipynb`.
  3. Charger `magic04.data` dans l'environnement Colab (upload direct ou via Google Drive).

## Résultats et métriques

Le notebook affiche, pour les modèles testés :
- Rapports de classification (precision, recall, f1-score, support) pour chaque classe.
- Exemple de résultats observés (extrait du notebook) :
  - k-NN (n_neighbors=5) → accuracy ≈ 0.82 (précisions et recalls séparés pour les deux classes)
  - Naive Bayes → rapport imprimé après la prédiction

Les histogrammes par attribut aident à visualiser les différences de distribution entre gammas et hadrons.

## Améliorations possibles

- Tester d'autres classifieurs (RandomForest, SVM, XGBoost, réseaux de neurones).
- Grid search / Randomized search pour optimiser les hyperparamètres.
- Utiliser une validation croisée stratifiée.
- Essayer d'autres méthodes d'équilibrage (SMOTE) ou de pondération de classe.
- Feature engineering (interactions, réduction de dimension via PCA).
- Sauvegarder et versionner les modèles (joblib / pickle) et automatiser l'évaluation.

---

Auteur : Jasser Chihi  
Pour toute question, suggestion ou bug, ouvrez une issue sur le dépôt ou contactez-moi directement.
