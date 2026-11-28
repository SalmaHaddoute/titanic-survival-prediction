# Titanic – Prédire la probabilité de survie d'un passager

**Auteure : Salma Haddoute**

## Le besoin

Lors du naufrage du Titanic, tous les passagers n'ont pas eu les mêmes chances de survie.
**Ce projet cherche à estimer la probabilité de survie d'un passager à partir de ce que l'on sait de lui** : sexe, âge, classe du billet, famille à bord, prix payé, port d'embarquement.

| | |
|---|---|
| **Type de problème** | Classification binaire (`Survived` : 1 = survivant, 0 = décédé) |
| **Livrable** | Un modèle qui renvoie une **probabilité de survie** pour n'importe quel profil |
| **Mesures** | Accuracy, F1-score, ROC-AUC |
| **Point de comparaison** | Prédire « décédé » pour tous donne déjà 61,7 % d'accuracy |

**Notebook : [`Titanic_Prediction_Survie.ipynb`](Titanic_Prediction_Survie.ipynb)** (exécuté, avec une interprétation après chaque étape)

##  Démarche

![Démarche](attachment:schema_demarche.png)

##  Résultats

**Validation croisée (5 plis, sur 712 passagers d'entraînement)**

| Modèle | Accuracy | F1 | ROC-AUC |
|---|---|---|---|
| Référence (tout le monde décède) | 0,617 | 0,000 | 0,500 |
| Régression logistique | 0,827 | 0,771 | 0,870 |
| Random Forest | 0,822 | 0,765 | 0,876 |
| **Gradient Boosting** | **0,831** | **0,771** | **0,898** |

**Test final (179 passagers jamais vus)**

| Modèle | Accuracy | ROC-AUC |
|---|---|---|
| Référence (tout le monde décède) | 0,615 | 0,500 |
| Régression logistique | 0,832 | 0,875 |
| Gradient Boosting réglé | 0,799 | 0,850 |

> ⚠️ Le Gradient Boosting est le meilleur en validation croisée, mais sur ce petit test la régression logistique fait aussi bien, voire mieux (≈ 6 passagers d'écart sur 179). Un test aussi petit est trop bruité pour départager les deux : **les modèles sont de niveau comparable**, et la régression logistique reste une alternative simple et explicable.

## Principaux enseignements

### Qui a survécu ?
![Exploration](attachment:exploration.png)

- **Sexe** : 74 % des femmes ont survécu contre 19 % des hommes.
- **Classe** : 63 % (1ʳᵉ), 47 % (2ᵉ), 24 % (3ᵉ).
- **Sexe × classe** : une femme de 1ʳᵉ classe survit à 97 %, un homme de 3ᵉ classe à 14 % : les facteurs se combinent.
- **Âge** : 58 % de survie chez les 0-12 ans, 23 % chez les plus de 60 ans.

### Famille et cabine
![Famille et cabine](attachment:exploration_famille_cabine.png)

- Taille de la famille : seul 30 %, en groupe de 2 à 4 personnes 55-72 %, puis effondrement au-delà. L'effet n'est pas linéaire.
- La cabine **non renseignée** est un signal (30 % de survie contre 67 % si elle est connue) : exploité avec la variable `HasCabin`.

##  Méthode

**1. Découpage sans fuite de données**

![Découpage](attachment:schema_decoupage.png)

**2. Pipeline scikit-learn**

![Pipeline](attachment:schema_pipeline.png)

**3. Comparaison de modèles**

![Comparaison](attachment:comparaison_modeles.png)

**4. Évaluation finale**

![Évaluation](attachment:evaluation_finale.png)

Rappel des survivants : 0,70, soit environ 3 survivants sur 10 non détectés.

**5. Variables les plus importantes**

![Importance](attachment:importance_variables.png)

`Title` domine (il résume sexe, âge et statut), puis la classe, la taille de la famille et le prix par personne. `Sex` paraît faible car son information est déjà dans `Title`.

##  Exemples de prédictions

![Exemples](attachment:exemples_predictions.png)

| Profil | Probabilité de survie |
|---|---|
| Femme, 1ʳᵉ classe, 29 ans, seule | 94 % |
| Femme, 2ᵉ classe, 35 ans, avec 3 proches | 81 % |
| Garçon, 3ᵉ classe, 6 ans, famille de 4 | 66 % |
| Homme, 1ʳᵉ classe, 45 ans, seul | 40 % |
| Homme, 3ᵉ classe, 25 ans, seul | 10 % |

Ce sont des probabilités statistiques tirées d'un événement historique, pas des certitudes individuelles.

##  Limites et pistes

- Petit jeu de données (891 passagers) : les écarts de quelques points ne sont pas fiables.
- Répéter la validation croisée avec plusieurs graines pour départager plus sûrement les modèles.
- Imputer l'âge par la médiane du titre ; essayer XGBoost / LightGBM.
- Ajuster le seuil de décision pour mieux détecter les survivants.
- Sauvegarder le modèle (`joblib`) et créer une application Streamlit.

##  Exécuter le projet

```bash
git clone https://github.com/<votre-pseudo>/<nom-du-repo>.git
cd <nom-du-repo>
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook Titanic_Prediction_Survie.ipynb
```

Les données sont téléchargées automatiquement depuis [datasciencedojo/datasets](https://github.com/datasciencedojo/datasets) (connexion internet requise).
Les schémas (`attachment:schema_*.png`) sont des fichiers fixes ; les autres figures sont régénérées à chaque exécution du notebook.

## Structure

```
.
├── Titanic_Prediction_Survie.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── images/          # schémas et figures
```

**Technologies** : Python · pandas · scikit-learn · matplotlib · seaborn · Jupyter
