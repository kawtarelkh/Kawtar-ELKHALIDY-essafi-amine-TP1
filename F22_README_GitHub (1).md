# F22 — Anticipations d’inflation
## Prévision à un mois par régression linéaire multiple

**Projet de science des données appliquée à la finance**  
**Module :** BD & DS — S7 FIN & CI — ENCG Settat  
**Année universitaire :** 2026–2027  
**Sujet :** F22 — Anticipations d’inflation  
**Réalisé par :** Amine Essafi et Kawtar Elkhalidy  
**Encadrant indiqué dans le notebook :** A. Larhlimi

[![Python](https://img.shields.io/badge/Python-3.x-blue)](https://www.python.org/) [![Notebook](https://img.shields.io/badge/Notebook-Jupyter%20%2F%20Colab-orange)](https://colab.research.google.com/) [![Sujet](https://img.shields.io/badge/Sujet-F22-informational)](https://fred.stlouisfed.org/series/MICH)

---

## 1. Présentation et identification

| Élément | Information |
|---|---|
| Intitulé | F22 — Anticipations d’inflation |
| Membres du groupe | **Amine Essafi** et **Kawtar Elkhalidy** |
| Établissement | ENCG Settat |
| Module | BD & DS — S7 FIN & CI |
| Encadrant | A. Larhlimi |
| Domaine | Finance / économie — séries temporelles |
| Dépôt GitHub | [elkhalidykawtar8_grp2fin_23009452](https://github.com/kawtarelkh/elkhalidykawtar8_grp2fin_23009452) |

## 2. Résumé du projet

Ce projet porte sur la prévision à un mois de l’indicateur d’anticipations d’inflation des consommateurs américains, identifié par le code **MICH**. Cette série mesure la variation médiane des prix que les consommateurs s’attendent à observer au cours des douze prochains mois. Elle est produite dans le cadre des *Surveys of Consumers* de l’Université du Michigan et diffusée par la Federal Reserve Bank of St. Louis sur FRED.

La question étudiée est la suivante : **dans quelle mesure les valeurs passées des anticipations d’inflation permettent-elles de prévoir leur niveau le mois suivant ?**

Le notebook construit une cible décalée d’un mois et cinq variables explicatives correspondant aux valeurs retardées de 1, 2, 3, 6 et 12 mois. Une régression linéaire multiple est entraînée sur les premières observations chronologiques, puis comparée à une prévision naïve qui reprend la dernière valeur connue. Les deux approches sont évaluées avec la MAE, la RMSE et le coefficient de détermination R².

## 3. Cahier des charges et objectifs

Le travail vise à :

1. sélectionner et documenter une série économique mensuelle issue d’une source identifiable ;
2. importer, inspecter et nettoyer les observations ;
3. décrire la série à l’aide de statistiques descriptives et de visualisations ;
4. créer des variables retardées et une cible à l’horizon d’un mois ;
5. préserver l’ordre temporel afin d’éviter la fuite d’information entre entraînement et test ;
6. construire une régression linéaire multiple ;
7. établir une référence naïve de persistance ;
8. comparer les performances et interpréter les résultats ;
9. documenter le code, les sources et les conditions de reproduction.

Le livrable technique décrit dans le notebook est un **projet d’analyse et de prévision exécuté dans un notebook Python**. Il ne comprend pas de serveur, d’API, d’application web autonome, de conteneur Docker ou de déploiement cloud.

## 4. Problématique et intérêt économique

Les anticipations d’inflation représentent les perceptions des ménages concernant l’évolution future des prix. Elles peuvent influencer les décisions de consommation, d’épargne et d’investissement et sont suivies par les analystes économiques et les autorités monétaires.

L’indicateur MICH ne mesure pas l’inflation effectivement observée : il mesure une anticipation déclarée par les consommateurs. L’objectif du projet est donc de prévoir l’évolution de cette perception, et non de prévoir directement l’indice des prix à la consommation.

La prévision à un mois permet d’étudier la persistance de la série et de déterminer si plusieurs valeurs historiques apportent une information supplémentaire par rapport à la dernière observation connue.

## 5. Données utilisées

### 5.1 Source et caractéristiques

| Élément | Description |
|---|---|
| Nom de la série | University of Michigan: Inflation Expectation |
| Code FRED | `MICH` |
| Producteur | University of Michigan — *Surveys of Consumers* |
| Diffuseur | Federal Reserve Bank of St. Louis — FRED |
| URL de la série | https://fred.stlouisfed.org/series/MICH |
| Fichier de données utilisé par le notebook | https://fred.stlouisfed.org/graph/fredgraph.csv?id=MICH |
| Nature | Série temporelle univariée |
| Fréquence | Mensuelle |
| Unité | Pourcentage (%) |
| Ajustement saisonnier | Non désaisonnalisée |
| Période disponible indiquée par FRED lors de la vérification | Janvier 1978 – octobre 2026 |
| Nombre de périodes mensuelles dans cet intervalle | 586 |

La série est actualisée par son diffuseur. Le notebook télécharge les données au moment de l’exécution ; la date de dernière observation et les dimensions réellement chargées peuvent donc évoluer. La page FRED indiquait une dernière mise à jour au 20 novembre 2026 et une dernière observation datée d’octobre 2026 lors de la vérification de la documentation.

### 5.2 Variable et dictionnaire

| Variable | Rôle | Description | Unité |
|---|---|---|---|
| `date` | Index temporel | Mois de l’observation | Date mensuelle |
| `anticipation_inflation` | Série observée | Anticipation médiane de la variation des prix sur les douze prochains mois | % |
| `lag_1` | Variable explicative | Valeur observée un mois auparavant | % |
| `lag_2` | Variable explicative | Valeur observée deux mois auparavant | % |
| `lag_3` | Variable explicative | Valeur observée trois mois auparavant | % |
| `lag_6` | Variable explicative | Valeur observée six mois auparavant | % |
| `lag_12` | Variable explicative | Valeur observée douze mois auparavant | % |
| `target_t_plus_1` | Cible | Valeur de l’indicateur au mois suivant | % |

Le fichier brut comporte une date et une variable quantitative. Après création des retards, le modèle utilise cinq variables explicatives et une cible quantitative.

### 5.3 Prétraitement réalisé dans le notebook

Le code effectue les opérations suivantes :

- téléchargement du CSV depuis FRED avec `pandas` ;
- renommage des colonnes en `date` et `anticipation_inflation` ;
- conversion de la date au format datetime et de la série au format numérique ;
- suppression des lignes dont la date ou la valeur est manquante ;
- tri chronologique et suppression des dates dupliquées ;
- mise en fréquence mensuelle ;
- création des retards de 1, 2, 3, 6 et 12 mois ;
- création de la cible du mois suivant ;
- suppression des lignes qui ne disposent pas de toutes les valeurs nécessaires.

Aucune interpolation des valeurs manquantes n’est appliquée. Les variables explicatives sont construites à partir des observations passées disponibles à la date de prévision.

## 6. Démarche d’analyse et de modélisation

### 6.1 Analyse exploratoire

Le notebook prévoit trois visualisations descriptives :

1. **Évolution historique de MICH :** représentation de la série mensuelle pour repérer les phases de hausse, de baisse et les épisodes de volatilité.
2. **Distribution des anticipations :** histogramme permettant d’observer la concentration des valeurs et leur dispersion.
3. **Moyenne mobile sur douze mois :** comparaison de la série mensuelle avec une tendance lissée.

Ces graphiques sont descriptifs. La moyenne mobile n’est pas utilisée comme variable explicative du modèle.

### 6.2 Construction de la cible et des variables

À la date *t*, le modèle utilise les observations historiques `lag_1`, `lag_2`, `lag_3`, `lag_6` et `lag_12` pour estimer `target_t_plus_1`, qui correspond à la valeur de MICH au mois *t+1*.

### 6.3 Découpage temporel

Les observations ne sont pas mélangées aléatoirement. Le notebook utilise les premières 80 % des observations disponibles pour l’entraînement et les 20 % les plus récentes pour le test. Cette organisation simule une prévision sur une période postérieure à celle utilisée pour estimer le modèle et limite la fuite de données.

### 6.4 Modèle principal : régression linéaire multiple

Le modèle est une régression linéaire multiple estimée avec `LinearRegression` de scikit-learn :

\[
\widehat{Y}_{t+1}=\beta_0+\beta_1 lag_1+\beta_2 lag_2+\beta_3 lag_3+\beta_4 lag_6+\beta_5 lag_{12}
\]

La méthode est adaptée à une cible quantitative et reste interprétable grâce à ses coefficients. Les retards retenus sont fixés dans le notebook ; aucun réglage d’hyperparamètres de régularisation n’est effectué.

### 6.5 Modèle de référence : persistance naïve

La référence suppose que la valeur du mois suivant sera égale à la dernière valeur connue. La prédiction naïve correspond donc à `lag_1`. Le modèle linéaire et la référence sont évalués sur les mêmes dates de test.

### 6.6 Métriques

| Métrique | Signification | Sens d’interprétation |
|---|---|---|
| MAE | Erreur absolue moyenne | Plus la valeur est faible, plus les prévisions sont proches en moyenne |
| RMSE | Racine de l’erreur quadratique moyenne | Plus la valeur est faible ; les erreurs importantes sont davantage pénalisées |
| R² | Coefficient de détermination | Mesure la part de variance expliquée ; il peut être négatif sur l’échantillon test |

Les valeurs numériques sont produites automatiquement par le notebook lors de son exécution. Elles ne sont pas inscrites ici sous forme de résultats définitifs, car le fichier notebook fourni ne contient pas de sorties d’exécution enregistrées. Il serait incorrect d’inventer des scores ou de conclure qu’un modèle est supérieur sans ces sorties. Après exécution, le tableau de comparaison est enregistré dans `rapport/comparaison_modeles.csv` et la synthèse dans `rapport/synthese_resultats.md`.

## 7. Résultats et interprétation attendue

Le notebook génère une comparaison entre les valeurs réelles, les prévisions de la régression et la référence naïve. Il produit également un nuage de points entre valeurs réelles et valeurs prédites, ainsi qu’un tableau des erreurs récentes.

La conclusion empirique doit s’appuyer sur les métriques effectivement calculées :

- si la MAE et la RMSE de la régression sont inférieures à celles de la référence, le modèle linéaire améliore les deux critères sur la période testée ;
- si seule la MAE est inférieure, il réduit l’erreur absolue moyenne sans nécessairement réduire les erreurs les plus importantes ;
- si la MAE de la régression est supérieure ou égale, la référence naïve reste plus performante selon le critère principal.

Cette règle d’interprétation est également codée dans la cellule de conclusion du notebook. Aucune conclusion chiffrée n’est avancée sans exécution du calcul.

## 8. Architecture et outils

| Étape | Outils |
|---|---|
| Téléchargement et manipulation | Python, pandas, NumPy |
| Visualisation | Matplotlib |
| Modélisation | scikit-learn — `LinearRegression` |
| Évaluation | MAE, RMSE, R² via scikit-learn et NumPy |
| Environnement | Jupyter Notebook ou Google Colab |
| Source externe | FRED — téléchargement CSV de MICH |

**Flux de traitement :** FRED/MICH → importation → nettoyage → analyse exploratoire → création des retards et de la cible → découpage chronologique → régression et référence naïve → évaluation → interprétation et export.

## 9. Structure du dépôt

```text
elkhalidykawtar8_grp2fin_23009452/
├── README.md
├── requirements.txt
├── .gitignore
├── DECLARATION_IA.md
├── data/
│   └── README.md
├── figures/
│   └── README.md
├── notebooks/
│   └── projet_F22_Anticipations_Inflation.ipynb
└── rapport/
    └── rapport_projet_F22.md
```

Les données MICH sont téléchargées depuis FRED à l’exécution. Le fichier brut n’est pas inclus dans le dépôt. Les graphiques et fichiers de résultats sont générés par le notebook dans les répertoires prévus.

## 10. Installation et reproduction

### Prérequis

- Python 3.10 ou version ultérieure ;
- connexion Internet pour télécharger la série MICH ;
- Jupyter Notebook ou Google Colab.

### Installation locale

```bash
git clone https://github.com/kawtarelkh/elkhalidykawtar8_grp2fin_23009452.git
cd elkhalidykawtar8_grp2fin_23009452
pip install -r requirements.txt
```

Ouvrir ensuite `notebooks/projet_F22_Anticipations_Inflation.ipynb` et exécuter les cellules dans l’ordre. Le notebook crée les répertoires de sortie, télécharge la série, effectue les traitements, entraîne les modèles, calcule les métriques et exporte les tableaux et graphiques.

## 11. Limites et pistes d’amélioration

Les limites de la démarche sont les suivantes :

- le modèle repose uniquement sur l’historique de la série MICH ;
- aucune variable macroéconomique complémentaire (inflation réalisée, chômage, taux directeurs ou prix de l’énergie) n’est intégrée ;
- une relation linéaire peut ne pas représenter toutes les dynamiques de la série ;
- des chocs économiques et des ruptures structurelles peuvent modifier les comportements ;
- une bonne performance historique ne garantit pas une bonne prévision future ;
- l’indicateur est une anticipation déclarée, et non une mesure de l’inflation réalisée.

Des prolongements possibles seraient d’ajouter des variables macroéconomiques, de comparer d’autres modèles autorisés dans le cadre du cours et d’utiliser une validation temporelle glissante. Ces pistes ne sont pas présentées comme des fonctionnalités déjà implémentées.

## 12. Sources et références

1. University of Michigan, *Surveys of Consumers*, série d’anticipations d’inflation MICH, diffusée par FRED : https://fred.stlouisfed.org/series/MICH
2. FRED, tableau de données de la série MICH : https://fred.stlouisfed.org/data/MICH
3. scikit-learn, documentation de `LinearRegression` : https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html
4. scikit-learn, documentation des métriques : https://scikit-learn.org/stable/modules/model_evaluation.html
5. pandas : https://pandas.pydata.org/docs/
6. NumPy : https://numpy.org/doc/
7. Matplotlib : https://matplotlib.org/stable/

La série MICH est protégée par les droits de l’Université du Michigan. La source et la mention de copyright doivent être conservées lors de toute réutilisation ou redistribution des données, conformément aux conditions indiquées sur la page FRED.

## 13. Déclaration relative à l’assistance par IA

Une assistance de ChatGPT a été utilisée pour améliorer la structuration et la rédaction de la documentation à partir du notebook du projet. Le code, les choix méthodologiques et les résultats doivent être vérifiés et compris par les membres du groupe avant la remise. Cette déclaration est fournie pour assurer la transparence de l’aide rédactionnelle et doit être cohérente avec les consignes de l’enseignant.

---

**Projet F22 — Amine Essafi & Kawtar Elkhalidy — ENCG Settat**
