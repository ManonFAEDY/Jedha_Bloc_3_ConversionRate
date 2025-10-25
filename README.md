# 📧 Conversion Rate Prediction Challenge

Machine Learning model designed to predict user subscription to the **datascienceweekly.org** newsletter. The goal is to maximize the F1-score for the competition and provide actionable insights for improving the conversion rate.

## 📋 Table of Contents
* [🎯 Context](#-context)
* [🚀 Project Objective](#-project-objective)
* [📊 Data & Features](#-data--features)
* [🛠️ Technologies](#-technologies)
* [📁 Project Structure](#-project-structure)
* [🔬 Methodology](#-methodology)
* [📈 Model Assessment](#-model-assessment)
* [💻 Installation & Execution](#-installation--execution)
* [👤 Author](#-author)

---

## 🎯 Context

Datascienceweekly.org, a popular newsletter, seeks to better understand user behavior on its website. The ability to predict user subscription (conversion) is key to optimizing website design, marketing efforts, and ultimately, boosting the conversion rate.

**Mission:** Develop, optimize, and interpret a classification model to predict user subscription (**conversion**) and submit final predictions to the competition leaderboard.

---

## 🚀 Project Objective

This project aims to deliver a high-performing and interpretable classification model, structured around the competition's requirements and the exploration of different model types:

1.  **Data Preprocessing & EDA:** Prepare data for classification, handle the class imbalance (low conversion rate), and perform necessary transformations.
2.  **Baseline & Model Exploration:** Establish **Logistic Regression** as a baseline, and explore advanced models like **Random Forest** and the best performer, **XGBoost**.
3.  **Advanced Optimization & Submission:** Utilize techniques like **Optuna** for hyperparameter tuning, focusing on maximizing the **F1-score**, and generate the final predictions file (`data_test.csv`).
4.  **Interpretability & Recommendations:** Analyze the feature importance of the best model (XGBoost) to extract levers for action and formulate business recommendations.

---

## 📊 Data & Features

| Type | Columns (Examples) | Role |
| :--- | :--- | :--- |
| **Target (Y)** | `conversion` | Binary variable to predict (**1=Subscribed**, **0=Not Subscribed**). |
| **Numerical (X)** | `age`, `total_pages_visited` | User demographics and engagement metrics. |
| **Categorical (X)** | `new_user`, `source`, `country` | User status and traffic origin. |

---

## 🛠️ Technologies

The project was developed in Python within a Jupyter Notebook environment.

### Languages & Libraries

| Category | Tool/Library | Role |
| :--- | :--- | :--- |
| **Data Handling/Visualization** | `pandas`, `numpy`, `matplotlib`, `seaborn` | Data preparation and exploratory analysis (EDA). |
| **Modeling** | `sklearn`, `xgboost` | Classification Models (Logistic, Random Forest, **XGBoost**). |
| **Optimization** | `optuna` | Hyperparameter Optimization (Tuning). |

---

## 📁 Project Structure
conversion-rate-challenge/ │
├── 🖼️ img/                              # Folder for exported charts and graphs
├── 📓 conversion_rate_analysis.ipynb     # Notebook principal (EDA, Modélisation, Optimisation, Analyse)
├── 📊 data_train.csv                     # Dataset d'entraînement labellisé
├── 📊 data_test.csv                      # Dataset de test non labellisé pour la soumission
├── 📤 predictions_submission.csv         # Fichier de prédictions final (Soumission)
└── 📝 README.md                          # Ce fichier

---

## 🔬 Methodology

### Part 1: Data Preparation & Baseline
* **EDA:** Observation du déséquilibre de classe.
* **Preprocessing:** Création d'un `ColumnTransformer` pour l'**Encodage One-Hot** (catégorielles) et la **Standardisation** (numériques).
* **Baseline:** Entraînement et évaluation d'une **Régression Logistique Multiple**.

### Part 2: Model Optimization
* **Exploration:** Test des modèles **Random Forest** et **XGBoost**.
* **Tuning Avancé:** Utilisation d'**Optuna** pour optimiser le **XGBoost Classifier** en recherchant les meilleurs `learning_rate`, `max_depth` et autres paramètres pour un **F1-score maximal**.

### Part 3 & 4: Finalisation
* **Submission:** Prédictions générées par le modèle **XGBoost optimal** sur `data_test.csv`.
* **Interprétation:** Analyse des `feature_importances_` du XGBoost pour identifier les facteurs clés influençant la conversion (`total_pages_visited`, `country`, etc.) et formulation de recommandations stratégiques.

---

## 📈 Model Assessment

### Metric
L'évaluation officielle de la compétition est basée sur le **F1-Score**.


---

## 💻 Installation & Execution

Pour exécuter le projet, un environnement Python avec les dépendances listées est requis.

1.  **Cloner le dépôt :**
    ```bash
    git clone [[https://github.com/YourUsername/conversion-rate-challenge.git](https://github.com/YourUsername/conversion-rate-challenge.git)]
    cd conversion-rate-challenge
    ```

2.  **Installer les dépendances :**
    ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn xgboost optuna
    ```

3.  **Ouvrir le Notebook :**
    ```bash
    jupyter notebook conversion_rate_analysis.ipynb
    ```

4.  **Exécuter :** Lancer les cellules séquentiellement pour voir l'analyse, l'entraînement et les résultats.

---

## 👤 Author
**[Manon FAEDY]**

  - 🐙 [GitHub](https://github.com/ManonFAEDY)

<div align="center">
  <strong>⭐ N'oubliez pas de mettre une étoile au dépôt si l'analyse vous a été utile ! ⭐</strong>
</div>
