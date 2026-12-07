# Accidents de la route aux États-Unis : analyse de 7,7 millions d'accidents

> 🗺️ [Carte des accidents graves](https://rtrixy.github.io/us-accidents-analysis/maps/accidents_hotspots.html) · [Carte des profils](https://rtrixy.github.io/us-accidents-analysis/maps/clusters_map.html) · [Notebook en ligne](https://nbviewer.org/github/rtrixy/us-accidents-analysis/blob/main/notebooks/us_accidents_analyse.ipynb)

> **En bref** : à partir de 7,7 millions d'accidents (2016-2023), j'ai cherché quand, où et dans quelles conditions ils se produisent. J'ai regroupé les accidents en profils grâce à K-Means, puis testé des modèles qui prédisent la gravité d'un accident (XGBoost). Le projet débouche sur des recommandations concrètes pour la sécurité routière.

*Hackathon de la formation Data Analyst & IA (La Capsule, mai 2026).*

## Données
Dataset Kaggle [US Accidents (2016 - 2023)](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents) : 7,7 millions d'accidents décrits par 46 colonnes (gravité de 1 à 4, position, météo, éléments de la route).
Le fichier fait environ 3 Go et n'est donc pas versionné ici (voir [`data/README.md`](data/README.md)).

## Démarche
1. **Nettoyage et création de variables** : conversion des dates, traitement des valeurs manquantes, durée de l'accident, heure, heures de pointe, jour ou nuit, regroupement des conditions météo.
2. **Exploration** : répartition par heure, jour, mois et État, gravité selon la météo, la visibilité, les feux et les intersections.
3. **Cartographie** : carte de chaleur des accidents graves et carte des clusters (Folium).
4. **Clustering K-Means** (k = 4) pour dégager des profils d'accidents.
5. **Prédiction de la gravité** : arbre de décision et XGBoost, avec rééquilibrage des classes.

## Principaux résultats

**Quand ?** Deux pics par jour, à 7-8 h et à 16-17 h, qui correspondent aux heures de pointe. Le vendredi et le mois de décembre sont les plus accidentogènes.

![Accidents par heure](reports/figures/01_accidents_par_heure.png)

**Où ?** Pour les accidents les plus graves (gravité 4), la Virginie, la Pennsylvanie et la Californie arrivent en tête.

![Top 10 des États pour les accidents graves](reports/figures/04_top10_etats_severity4.png)

**Dans quelles conditions ?** La plupart des accidents ont lieu par beau temps, tout simplement parce que c'est là que le trafic est le plus dense. La présence d'un feu de signalisation est associée à une gravité un peu plus faible. Toutes les corrélations avec la gravité restent faibles (inférieures à 0,11 en valeur absolue).

**Profils d'accidents (K-Means)** :

| Profil | Part | Ce qui le caractérise |
|---|---|---|
| Pluie | 9 % | Visibilité réduite (5,2 miles), accidents qui s'étendent sur une plus longue distance |
| Beau temps | 46 % | Bonne visibilité : accidents liés au volume de trafic |
| Brouillard | 2,5 % | Visibilité critique (2,8 miles), davantage aux heures de pointe |
| Urbain de jour | 42 % | Le plus de feux de signalisation, accidents surtout en journée |

![Profil des clusters](reports/figures/10_profil_clusters.png)

**Prédire la gravité** : la gravité 4 ne représente que 2,6 % des accidents.

| Modèle | Accuracy | F1 macro | Rappel gravité 4 |
|---|---|---|---|
| Arbre de décision (rééquilibré) | 19 % | 0,19 | 93 % |
| XGBoost (standard) | 80 % | 0,26 | ≈ 0 % |
| **XGBoost (rééquilibré)** | 33 % | 0,26 | **82 %** |

Le XGBoost standard affiche 80 % d'accuracy, mais il ne détecte aucun accident grave. Une fois rééquilibré, il en repère 82 %, au prix de nombreuses fausses alertes : la précision sur la gravité 4 n'est que de 6 %.

## Limites
- Les écarts de gravité moyenne entre clusters sont faibles (2,18 à 2,25) : les profils décrivent surtout des **conditions** d'accident, pas des niveaux de gravité.
- La variable la plus prédictive, `Distance(mi)` (longueur de route affectée), n'est connue qu'**après** l'accident. Un modèle de prévention devrait s'en passer.
- Corrélation n'est pas causalité : l'effet apparent des feux peut aussi refléter le type de route (zone urbaine, vitesse plus faible).

## Recommandations
1. **Feux de signalisation** aux intersections non régulées des zones les plus accidentogènes.
2. **Signalisation dynamique en cas de pluie ou de brouillard**, déclenchée automatiquement par la météo.
3. **Intervention rapide sur les grands axes**, où les accidents s'étendent sur de longues distances.
4. **Alertes vent fort** sur les axes exposés (ponts, zones côtières).

## Cartes interactives
Les cartes Folium s'ouvrent directement dans le navigateur :
- 🗺️ [**Carte de chaleur des accidents graves**](https://rtrixy.github.io/us-accidents-analysis/maps/accidents_hotspots.html) : zones où se concentrent les accidents de gravité 4 ;
- 🗺️ [**Carte des profils d'accidents**](https://rtrixy.github.io/us-accidents-analysis/maps/clusters_map.html) : échantillon de 20 000 accidents colorés selon leur cluster K-Means.

Le notebook complet, avec ses sorties, est aussi lisible en ligne sur [nbviewer](https://nbviewer.org/github/rtrixy/us-accidents-analysis/blob/main/notebooks/us_accidents_analyse.ipynb).

## Structure du dépôt
```
├── notebooks/        # notebook complet, avec ses sorties
├── reports/figures/  # 12 graphiques extraits du notebook
├── maps/             # cartes interactives Folium
├── data/             # emplacement du CSV Kaggle (non versionné)
└── requirements.txt
```

## Lancer le projet
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/us_accidents_analyse.ipynb
```

## Stack
Python · pandas · scikit-learn · XGBoost · Folium · matplotlib / seaborn

## Auteur
**Rudy Tripier**, analyste fraude et paiement, en reconversion data.
