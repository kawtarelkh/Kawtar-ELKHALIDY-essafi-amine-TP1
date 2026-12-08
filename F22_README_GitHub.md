# F22 — Anticipations d'inflation
## Prévision à un mois par régression linéaire multiple

> **Projet de Science des Données appliquée à la Finance**  
> Module : BD & DS — S7 FIN & CI — ENCG Settat  
> Année universitaire : 2026–2027  
> Sujet : F22 — Anticipations d'inflation

[![Python](https://img.shields.io/badge/Python-3.x-blue)](https://www.python.org/)
[![Notebook](https://img.shields.io/badge/Notebook-Google%20Colab-orange)](https://colab.research.google.com/)
[![Status](https://img.shields.io/badge/Statut-à%20finaliser-yellow)](#-état-du-projet-et-transparence)

---

## 0. Identification du projet

| Élément | Information |
|---|---|
| Titre | F22 — Anticipations d'inflation |
| Groupe | **À compléter** |
| Membre 1 | Nom, prénom et code Apogée : **à compléter** |
| Membre 2 | Nom, prénom et code Apogée : **à compléter** |
| Membre 3 | Nom, prénom et code Apogée : **à compléter** |
| Encadrant | A. Larhlimi |
| Domaine | Données tabulaires / séries temporelles |
| Dépôt GitHub | https://github.com/kawtarelkh/elkhalidykawtar8_grp2fin_23009452 |

---

## Résumé

Ce projet étudie la prévision à un mois de l'indicateur d'anticipations d'inflation des consommateurs américains publié dans la série **MICH**. Les données proviennent de l'enquête *Surveys of Consumers* de l'Université du Michigan et sont diffusées par la Federal Reserve Bank of St. Louis via FRED.

L'objectif est d'estimer la valeur de l'indicateur au mois suivant à partir de ses observations passées. Le travail met en œuvre une régression linéaire multiple utilisant cinq variables retardées (1, 2, 3, 6 et 12 mois). Ses performances doivent être comparées à une référence naïve de persistance, qui reprend la dernière valeur connue. La séparation entre entraînement et test respecte l'ordre chronologique afin de simuler une prévision sur une période ultérieure.

**Important :** le notebook fourni contient le code d'analyse mais n'a pas encore été exécuté avec des sorties enregistrées. Les valeurs numériques de performance, les dates exactes des sous-échantillons et les commentaires finaux doivent donc être complétés après exécution. Aucun score n'est inventé dans ce rapport.

## 1. Cahier des charges

### 1.1 Objectif et livrables

Le travail consiste à réaliser une étude de prévision sur une série financière/économique mensuelle, en respectant les étapes suivantes :

1. Définir une problématique de prévision et un objectif mesurable.
2. Charger et documenter une série temporelle provenant d'une source identifiable.
3. Examiner la qualité des données et produire au moins trois visualisations exploratoires.
4. Préparer les données et construire une cible décalée d'un mois.
5. Construire des variables explicatives uniquement à partir d'informations passées, sans fuite de données.
6. Séparer les observations chronologiquement en un échantillon d'entraînement (80 %) et un échantillon de test (20 %).
7. Construire une prévision naïve de persistance et un modèle de régression linéaire multiple.
8. Comparer les prévisions à l'aide des métriques MAE, RMSE et R².
9. Interpréter les résultats, présenter les limites et documenter la reproductibilité du travail.

### 1.2 Écarts avec la version finale

À compléter par le groupe après comparaison avec le cahier des charges initial : fonctionnalités ajoutées, modifiées ou abandonnées, raisons des changements et éventuelles difficultés. Le présent rapport décrit le contenu du notebook retrouvé ; il ne remplace pas le cahier des charges initial si celui-ci comportait des formulations supplémentaires.

## 2. Problématique et intérêt

### 2.1 Problématique

**Dans quelle mesure les valeurs passées des anticipations d'inflation permettent-elles de prévoir leur niveau le mois suivant ?**

### 2.2 Contexte et justification

Les anticipations d'inflation représentent les perceptions des agents économiques concernant l'évolution future des prix. Elles peuvent intervenir dans les décisions de consommation, d'épargne et d'investissement, ainsi que dans l'analyse des anticipations de politique monétaire.

L'indicateur étudié mesure une anticipation déclarée par les consommateurs ; il ne correspond pas à l'inflation effectivement constatée. Une prévision à court terme peut aider à analyser la dynamique de ces perceptions. Le projet s'adresse principalement à un public étudiant ou à un analyste souhaitant expérimenter une méthode simple et interprétable de prévision d'une série mensuelle.

### 2.3 Objectif mesurable

Prévoir à un mois la médiane des anticipations d'inflation à 12 mois des consommateurs américains, exprimée en pourcentage, puis comparer la régression linéaire multiple à une référence naïve de persistance.

Le critère de comparaison principal est la MAE sur l'échantillon de test. Une MAE plus faible indique une erreur absolue moyenne plus petite. Le modèle ne sera considéré comme meilleur selon ce critère que si sa MAE est inférieure à celle de la référence naïve.

## 3. Schéma synoptique de la solution

```mermaid
flowchart TD
    A["Source : série MICH sur FRED"] --> B["Téléchargement CSV avec pandas"]
    B --> C["Nettoyage : dates, valeurs numériques, doublons et valeurs manquantes"]
    C --> D["Analyse exploratoire : statistiques et 3 graphiques"]
    D --> E["Création des retards : 1, 2, 3, 6 et 12 mois"]
    E --> F["Cible : valeur du mois t+1"]
    F --> G["Découpage chronologique : 80 % entraînement / 20 % test"]
    G --> H["Régression linéaire multiple"]
    G --> I["Référence naïve : dernière valeur connue"]
    H --> J["Évaluation : MAE, RMSE et R²"]
    I --> J
    J --> K["Comparaison, interprétation et exports"]
    K --> L["Notebook et rapport GitHub"]
```

| Bloc | Rôle | Technologie / outil |
|---|---|---|
| Source de données | Fournir la série MICH | University of Michigan / FRED |
| Chargement | Télécharger et lire le CSV | pandas |
| Prétraitement | Convertir les dates et valeurs, supprimer les lignes invalides et doublons | pandas, NumPy |
| Exploration | Décrire et visualiser la série | pandas, Matplotlib |
| Construction des variables | Créer les retards et la cible à t+1 | pandas |
| Modélisation | Estimer la régression linéaire | scikit-learn |
| Évaluation | Comparer modèle et référence naïve | scikit-learn, NumPy |
| Restitution | Enregistrer les graphiques et tableaux | Matplotlib, pandas, Markdown |

**Périmètre réel :** le livrable documenté est un notebook d'analyse et de modélisation. Le dépôt ne documente pas de serveur, d'API, d'interface utilisateur autonome, de conteneur ou de déploiement cloud. Il ne faut donc pas présenter ces éléments comme des fonctionnalités réalisées.

## 4. Description du jeu de données

### 4.1 Fiche d'identité

| Élément | Description |
|---|---|
| Nom | University of Michigan: Inflation Expectation — série `MICH` |
| Producteur de l'enquête | University of Michigan, Surveys of Consumers |
| Diffuseur | Federal Reserve Bank of St. Louis — FRED |
| URL de la série | https://fred.stlouisfed.org/series/MICH |
| URL CSV utilisée dans le notebook | https://fred.stlouisfed.org/graph/fredgraph.csv?id=MICH |
| Type | Série temporelle univariée |
| Fréquence | Mensuelle |
| Unité | Pourcentage (%) |
| Variable observée | Médiane de la variation des prix anticipée au cours des 12 prochains mois |
| Nombre d'observations | À afficher après téléchargement et nettoyage |
| Période exacte utilisée | À afficher après exécution ; la série peut être actualisée |
| Taille du fichier | Téléchargement direct depuis FRED ; taille à mesurer à l'exécution |
| Données personnelles | Le notebook ne traite pas de données individuelles identifiantes |

La taille, le nombre final d'observations et les dates de début et de fin dépendent de la version de la série au moment de l'exécution. Ils doivent être reportés à partir des sorties du notebook, et non estimés.

### 4.2 Dictionnaire des variables

| Variable | Rôle | Description | Unité |
|---|---|---|---|
| `date` | Index temporel | Date de l'observation | Mois |
| `anticipation_inflation` | Série observée | Anticipation médiane d'inflation sur les 12 prochains mois | % |
| `lag_1` | Explicative | Valeur observée un mois auparavant | % |
| `lag_2` | Explicative | Valeur observée deux mois auparavant | % |
| `lag_3` | Explicative | Valeur observée trois mois auparavant | % |
| `lag_6` | Explicative | Valeur observée six mois auparavant | % |
| `lag_12` | Explicative | Valeur observée douze mois auparavant | % |
| `target_t_plus_1` | Cible | Valeur de l'indicateur au mois suivant | % |

### 4.3 Prétraitement

Le notebook applique les opérations suivantes :

- lecture du fichier CSV depuis l'URL FRED ;
- conversion de la colonne de date au format datetime ;
- conversion de la série en valeurs numériques ;
- suppression des observations dont la date ou la valeur est manquante ;
- tri chronologique des observations ;
- suppression des dates dupliquées ;
- création des retards de 1, 2, 3, 6 et 12 mois ;
- création de la cible avec un décalage d'une période vers l'avant ;
- suppression des premières lignes ne disposant pas de tout l'historique nécessaire.

Aucune interpolation des valeurs manquantes n'est annoncée dans le notebook. Les variables explicatives sont construites à partir des observations passées disponibles à la date de prévision.

### 4.4 Qualité, biais et limites des données

- La série est agrégée et ne permet pas d'étudier les différences entre individus.
- Elle représente des anticipations déclarées et non l'inflation réalisée.
- Les perceptions des consommateurs peuvent être influencées par l'actualité, les chocs économiques et les conditions nationales.
- Les observations et leur disponibilité peuvent évoluer sur FRED.
- Une série unique ne prend pas directement en compte d'autres facteurs économiques tels que l'inflation réalisée, le chômage, les taux directeurs ou les prix de l'énergie.

Le déséquilibre de classes n'est pas pertinent ici, car la tâche est une régression sur une variable quantitative continue.

## 5. Méthodologie et réalisation

### 5.1 Résumé du fonctionnement

Le notebook télécharge la série MICH, prépare les observations et effectue une analyse descriptive. Il crée ensuite cinq variables retardées correspondant aux valeurs connues à différents horizons. La variable cible est la valeur de l'indicateur au mois suivant. Les observations sont séparées dans l'ordre chronologique : les 80 % premières sont utilisées pour entraîner le modèle et les 20 % les plus récentes pour le test. Une régression linéaire multiple est ajustée sur l'échantillon d'entraînement. Ses prédictions sont comparées à une prévision naïve qui reprend la dernière valeur connue. Enfin, les métriques et les graphiques de comparaison permettent d'évaluer les erreurs sur la période de test.

### 5.2 Analyse exploratoire

Trois graphiques sont prévus dans le notebook :

1. **Évolution historique :** visualiser les mouvements, hausses, baisses et périodes de volatilité de la série.
2. **Distribution :** observer les niveaux d'anticipation les plus fréquents et la dispersion des valeurs.
3. **Moyenne mobile sur 12 mois :** mettre en évidence la tendance de moyen terme en atténuant les fluctuations mensuelles.

Les figures sont enregistrées dans `figures/` sous les noms :

- `01_evolution_historique.png`
- `02_distribution.png`
- `03_moyenne_mobile.png`

Les images seront présentes dans le dépôt après exécution du notebook et ajout des fichiers générés.

### 5.3 Construction de la cible et prévention de la fuite de données

À une date donnée \(t\), les variables explicatives sont :

\[
X_t = (MICH_{t-1}, MICH_{t-2}, MICH_{t-3}, MICH_{t-6}, MICH_{t-12})
\]

La cible est :

\[
Y_t = MICH_{t+1}
\]

Les données sont séparées chronologiquement : 80 % des observations utilisables les plus anciennes pour l'entraînement et 20 % les plus récentes pour le test. Le notebook vérifie que la dernière date d'entraînement précède la première date de test. Aucun mélange aléatoire n'est effectué.

### 5.4 Modèle principal : régression linéaire multiple

La régression linéaire multiple estime une relation entre la valeur future et plusieurs retards de la série :

\[
\widehat{Y}_{t+1} =
\beta_0 + \beta_1X_{1,t} + \beta_2X_{2,t}
+ \beta_3X_{3,t} + \beta_4X_{4,t} + \beta_5X_{5,t}
\]

Les coefficients sont estimés sur les seules données d'entraînement. Ce modèle est choisi parce qu'il convient à une cible quantitative et reste interprétable.

### 5.5 Référence naïve

La référence naïve de persistance suppose que la valeur du mois suivant sera égale à la dernière valeur connue :

\[
\widehat{Y}_{t+1}^{naïf} = MICH_t
\]

Dans le notebook, cette référence est construite à partir de `lag_1` pour chaque ligne de test. Les deux approches sont évaluées sur les mêmes dates.

### 5.6 Métriques d'évaluation

| Métrique | Signification | Interprétation |
|---|---|---|
| MAE | Erreur absolue moyenne | Plus elle est faible, plus les prédictions sont proches en moyenne |
| RMSE | Racine de l'erreur quadratique moyenne | Pénalise davantage les erreurs importantes ; plus faible = meilleur |
| R² | Coefficient de détermination | Mesure la part de variabilité expliquée ; peut être négatif sur le test |

Les valeurs finales doivent être copiées depuis le tableau `results` généré par le notebook après exécution.

### 5.7 Résultats expérimentaux

**À compléter après exécution complète du notebook.** Les cellules du notebook retrouvé ne contiennent pas de sorties calculées enregistrées ; les performances ne sont donc pas encore vérifiables dans les fichiers disponibles.

| Modèle | MAE | RMSE | R² |
|---|---:|---:|---:|
| Référence naïve (persistance) | À calculer | À calculer | À calculer |
| Régression linéaire multiple | À calculer | À calculer | À calculer |

**Interprétation à réaliser :**

- Comparer la MAE du modèle à celle de la référence naïve.
- Comparer la RMSE afin de voir si le modèle réduit également les erreurs importantes.
- Examiner les prévisions sur la période de test et le nuage réel/prédit.
- Si la régression ne dépasse pas la référence naïve, le signal contenu dans les retards n'a pas apporté d'amélioration suffisante sur la période étudiée.

Figures de résultats prévues :

- `04_previsions_test.png`
- `05_reel_vs_predit.png`

### 5.8 Environnement technique

| Élément | Outil |
|---|---|
| Langage | Python |
| Environnement prévu | Google Colab / Jupyter Notebook |
| Manipulation des données | pandas, NumPy |
| Visualisation | Matplotlib |
| Modélisation | scikit-learn |
| Modèle | `sklearn.linear_model.LinearRegression` |
| Évaluation | `mean_absolute_error`, `mean_squared_error`, `r2_score` |
| Accès aux données | CSV FRED via Internet |

Aucun besoin GPU n'est identifié pour cette régression linéaire de petite dimension. Le notebook ne décrit pas de déploiement d'application autonome.

## 6. Liens et éléments à remettre

| Élément | Lien / statut |
|---|---|
| Dépôt GitHub | https://github.com/kawtarelkh/elkhalidykawtar8_grp2fin_23009452 |
| Notebook | `notebooks/projet_F22_Anticipations_Inflation.ipynb` |
| Dataset | Téléchargement à partir de https://fred.stlouisfed.org/series/MICH |
| Vidéo de démonstration | À ajouter |
| Démonstration de l'application | Non applicable au périmètre actuel : notebook d'analyse, pas d'application autonome documentée |
| Rapport | `rapport/rapport_projet_F22.md` |
| Présentation | À ajouter |
| Exécutables | Non prévus dans le notebook actuel |

### Reproduction du projet

1. Cloner ou télécharger le dépôt GitHub.
2. Installer les dépendances Python.
3. Ouvrir le notebook dans Google Colab ou Jupyter.
4. Exécuter les cellules dans l'ordre, avec une connexion Internet pour récupérer la série MICH depuis FRED.
5. Vérifier les dimensions, les dates, les graphiques et les métriques.
6. Ajouter au dépôt les figures et les tableaux de résultats générés.

Installation locale :

```bash
git clone https://github.com/kawtarelkh/elkhalidykawtar8_grp2fin_23009452.git
cd elkhalidykawtar8_grp2fin_23009452
pip install -r requirements.txt
```

Puis ouvrir :

```text
notebooks/projet_F22_Anticipations_Inflation.ipynb
```

## 7. Bilan de l'expérience

> Cette partie est volontairement laissée à compléter par les membres du groupe : les informations sur la répartition réelle du travail, les difficultés vécues et l'auto-évaluation ne peuvent pas être déduites du notebook.

### 7.1 Atteinte des objectifs

| Objectif | Statut | Justification |
|---|---|---|
| Chargement et description de MICH | À confirmer après exécution | Vérifier la récupération et le nettoyage des données |
| Trois graphiques exploratoires | À confirmer après exécution | Vérifier la présence des trois fichiers dans `figures/` |
| Création de la cible à t+1 et des retards | Implémenté dans le notebook | À valider par exécution |
| Comparaison régression / référence naïve | Implémentée dans le notebook | Résultats numériques à calculer |
| Interprétation et conclusion | À finaliser | Dépend des métriques réellement obtenues |
| Documentation GitHub complète | En cours | Compléter les champs et ajouter les sorties |

### 7.2 Répartition du travail

| Membre | Tâches réellement réalisées | Part (%) |
|---|---|---:|
| Membre 1 — à compléter | À compléter | À compléter |
| Membre 2 — à compléter | À compléter | À compléter |
| Membre 3 — à compléter | À compléter | À compléter |

### 7.3 Difficultés rencontrées et solutions

À renseigner par le groupe : difficultés d'accès aux données, compréhension de la série, préparation des retards, exécution du notebook, interprétation des métriques ou coordination. Pour chaque difficulté, préciser la solution réellement mise en place.

### 7.4 Ce qui a bien fonctionné

À renseigner par le groupe : choix de la source, reproductibilité du téléchargement, construction chronologique des variables, visualisations, répartition du travail ou outils utilisés.

### 7.5 Compétences acquises

À renseigner selon l'expérience réelle : manipulation de séries temporelles, nettoyage avec pandas, visualisation, création de variables retardées, régression, évaluation d'un modèle et utilisation de GitHub.

### 7.6 Limites et pistes d'amélioration

Les limites identifiées dans la conception actuelle sont :

- utilisation d'une seule série explicative ;
- absence de variables macroéconomiques complémentaires ;
- modèle linéaire simple ;
- sensibilité possible aux ruptures structurelles et aux chocs économiques ;
- résultats à confirmer sur une période de test donnée.

Pistes possibles : ajouter des variables économiques explicatives, comparer d'autres modèles autorisés par l'enseignant, réaliser une validation temporelle glissante et étudier les performances sur différentes périodes. Ces pistes sont des propositions, pas des fonctionnalités déjà réalisées.

### 7.7 Ce qui pourrait être fait différemment

À compléter par le groupe à partir de son expérience : cadrage initial, documentation, organisation, tests, répartition du travail et calendrier.

### 7.8 Auto-évaluation

| Critère | Note de 1 à 5 |
|---|---:|
| Qualité technique du projet | À compléter |
| Qualité des données et de l'évaluation | À compléter |
| Travail d'équipe | À compléter |
| Respect des délais | À compléter |
| Satisfaction globale | À compléter |

### 7.9 Commentaires libres

À compléter.

## 8. Déclaration des sources et de l'IA générative

### 8.1 Sources utilisées

- University of Michigan, *Surveys of Consumers*, série d'anticipations d'inflation `MICH`.
- Federal Reserve Bank of St. Louis, FRED, page de la série MICH.
- Documentation officielle de pandas, NumPy, Matplotlib et scikit-learn.

### 8.2 Outils d'IA générative

Une assistance par ChatGPT a été utilisée pour aider à structurer et rédiger la documentation du projet à partir du notebook et du questionnaire QES1. Les descriptions méthodologiques, les choix de modélisation et les résultats doivent être vérifiés par les membres du groupe. L'utilisation de cette assistance doit être déclarée conformément aux règles de l'enseignant.

**Déclaration à valider et signer par le groupe :** nous certifions que les informations remises sont exactes et que le travail présenté correspond au travail effectivement réalisé par notre groupe.

Date : **à compléter**  
Représentant : **à compléter**  
Signature : **à compléter**

---

## Références

1. University of Michigan, *Surveys of Consumers — Inflation Expectations*, série MICH, diffusée par FRED : https://fred.stlouisfed.org/series/MICH
2. scikit-learn, documentation de `LinearRegression` : https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html
3. scikit-learn, documentation des métriques d'évaluation : https://scikit-learn.org/stable/modules/model_evaluation.html
4. pandas, documentation : https://pandas.pydata.org/docs/
5. Matplotlib, documentation : https://matplotlib.org/stable/

---

## État du projet et transparence

- [x] Sujet F22 et problématique identifiés dans le notebook.
- [x] Source MICH et fréquence mensuelle documentées.
- [x] Prétraitement et variables retardées documentés.
- [x] Régression linéaire multiple et référence naïve documentées.
- [x] Métriques prévues : MAE, RMSE et R².
- [ ] Exécuter le notebook de bout en bout.
- [ ] Reporter les dimensions et la période exacte du dataset.
- [ ] Ajouter les trois graphiques exploratoires et les deux graphiques de résultats.
- [ ] Reporter les métriques réellement obtenues.
- [ ] Compléter l'identité du groupe, la répartition du travail et le bilan.
- [ ] Ajouter la présentation et la vidéo si elles sont exigées.
- [ ] Vérifier tous les liens publics avant remise.

