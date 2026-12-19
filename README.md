# Météo de dix villes américaines : variabilité, écart à la normale et jours de pluie

**Équipe :** Judicha Mamiharilala · Statistiques exploratoires · 16 et 17 décembre 2026

**Jeu de données :** `meteo_usa` ([fiche](catalogue/meteo_usa/FICHE.md))

## Question

De juillet 2014 à juin 2015, dix grandes villes américaines n’ont pas du tout connu la même météo. On cherche à comprendre ce qui la fait varier : la ville, la saison, ou les deux.

1. La température selon la ville : la ville influence-t-elle le niveau et la variabilité de la température quotidienne ?
2. L’écart à la normale : l’écart à la normale dépend-il de la saison, et ce lien est-il le même dans l’Ouest et dans le reste du pays ?
3. Les jours de pluie : la fréquence des jours de pluie est-elle liée à la ville et à la saison ?

## Jeu de données

Relevés quotidiens publiés par FiveThirtyEight.
Une ligne correspond à une ville et un jour : température moyenne, minimale et maximale, précipitations, normales et records du jour. Le fichier compte 3 650 lignes (10 villes × 365 jours) ; aucune n’a été retirée à la préparation (pas de doublon, pas de valeur impossible, 2 valeurs manquantes dans des colonnes non utilisées). Les unités ont été converties en °C et en mm.

## Structure du dépôt

```
stats-exploratoires-mamiharilala/
├── catalogue/            jeux de données du cours (celui utilisé : catalogue/meteo_usa/)
│   └── meteo_usa/
│       ├── donnees.csv   relevés quotidiens, 3 650 lignes
│       └── FICHE.md      description du jeu et des variables
├── notebooks/
│   └── analyse.ipynb     l’analyse complète, parties 0 à 6
├── figures/              graphiques enregistrés par le notebook et repris dans ce README
├── requirements.txt      bibliothèques Python nécessaires
└── README.md
```

## Reproduire l’analyse

```bash
git clone https://github.com/Judicha502/stats-exploratoires-mamiharilala.git
cd stats-exploratoires-mamiharilala
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*. Le notebook lit `catalogue/meteo_usa/donnees.csv` par un chemin relatif et enregistre ses figures dans `figures/`.

## Résultats clés

- **La ville change surtout la variabilité** : à Chicago, la température varie 3 fois plus qu’à Los Angeles.
- **L’hiver 2014-2015 a coupé le pays en deux** : chaud à l’Ouest (+2,2 °C par rapport à la normale), froid au Centre et à l’Est (−1,0 °C).
- **La pluie dépend de la ville** : deux villes sèches, Los Angeles et Phoenix, se détachent nettement. Sur les dix villes réunies, aucune liaison n’est démontrée avec la saison, parce que les régimes saisonniers s’opposent d’une ville à l’autre.

### 1. La température selon la ville

![Température moyenne quotidienne par ville](figures/4_1_temperature_par_ville.png)

*Lecture :* les villes sont classées de la plus stable à la plus variable. L’écart-type va de 3,8 °C à Los Angeles à 11,3 °C à Chicago. Les villes côtières de l’Ouest (Los Angeles, Seattle) restent proches de leur moyenne toute l’année ; les villes continentales du Nord-Est et du Midwest (New York, Philadelphie, Indianapolis, Chicago) passent d’étés chauds à des hivers sous 0 °C. Le niveau change aussi : Phoenix est la plus chaude (moyenne 25,2 °C), Chicago la plus froide (10,6 °C). Au total, la ville explique 23 % de la variation de la température quotidienne (η²).

### 2. L’écart à la normale selon la saison et la façade

![Écart à la normale au fil de l’année, par façade](figures/4_4_ecart_normale_temps.png)

*Lecture :* l’Ouest (Los Angeles, Phoenix, Seattle) est resté au-dessus de sa normale presque toute l’année. Le Centre et l’Est ont connu deux vagues de froid, en novembre 2014 et surtout en février 2015 (−4,6 °C en moyenne sur le mois), au moment où l’Ouest était à +3,2 °C.

![Écart moyen à la normale par saison et par façade](figures/4_5_saison_facade.png)

*Lecture :* sur les dix villes réunies, la saison n’explique que 1,3 % de l’écart à la normale (η²). Cette moyenne cache deux mouvements opposés : en hiver, +2,2 °C à l’Ouest et −1,0 °C au Centre et à l’Est, soit 3,2 °C d’écart entre les deux zones. La façade modifie donc l’effet de la saison (interaction significative, F = 17,2).

### 3. Les jours de pluie selon la ville et la saison

![Part des jours de pluie par ville](figures/4_3_pluie_par_ville.png)

*Lecture :* il pleut au moins 1 mm 5,2 % des jours à Los Angeles et 6,6 % à Phoenix, contre 21,6 % à 29,3 % dans les huit autres villes. Ces deux villes font à elles seules 75 % du khi-deux.

![Part des jours de pluie par ville et par saison](figures/4_3_pluie_ville_saison.png)

*Lecture :* à l’intérieur des villes, la saison compte beaucoup. Seattle passe de 7,6 % de jours de pluie en été à 41,1 % en hiver, alors que Chicago a deux fois plus de jours de pluie en été (38,0 %) qu’en hiver (17,8 %). Ces régimes opposés se compensent sur les dix villes réunies, d’où l’absence de liaison globale avec la saison.

### Tests statistiques

| Question | Test | Résultat | Taille de l’effet | Conclusion |
|---|---|---|---|---|
| L’écart à la normale dépend-il de la saison ? | ANOVA de Welch (variances inégales, Levene p < 0,001), doublée d’une permutation par semaines | F = 13,95, p ≈ 5 × 10⁻⁹ ; permutation par semaines : p ≈ 0,006 | η² = 0,013 | On rejette H₀, mais l’effet est faible : seul le printemps 2015 se détache (+1,2 °C par rapport à l’hiver) |
| La pluie est-elle liée à la ville ? | Khi-deux d’indépendance | χ² = 155,3 ; 9 ddl ; p ≈ 7 × 10⁻²⁹ | V de Cramér = 0,21 | Liaison significative, d’intensité modérée |
| La pluie est-elle liée à la saison ? | Khi-deux d’indépendance | χ² = 3,43 ; 3 ddl ; p = 0,33 | V de Cramér = 0,03 | Pas de liaison mise en évidence sur l’ensemble des villes |

Le détail de chaque test (hypothèses, conditions, résultats, conclusion) est dans la partie 5 du notebook.

## Limites

- Les jours d’une même ville se suivent et se ressemblent (autocorrélation d’ordre 1 de 0,72 pour l’écart à la normale) : les 3 650 jours valent environ 600 observations indépendantes, et les p-valeurs classiques sont trop optimistes. Les tailles d’effet et la permutation par semaines sont les résultats les plus solides.
- Une seule année, dix villes choisies par le producteur et une station par ville : les résultats décrivent cette année et ces stations, pas le climat moyen de ces villes ni les villes américaines en général.
- Les liaisons observées ne sont pas des causes : la ville résume la latitude, l’océan et l’altitude, absents du fichier.

## Répartition du travail

Projet individuel : présentation, préparation, analyses, tests, rédaction du notebook et du README.

## Usage de l’IA

Claude Code a été utilisé pour générer le code des cellules (pandas, scipy, statsmodels), pour vérifier que le notebook tourne sans erreur et pour vérifier les incohérences.

## Sources

- Données : FiveThirtyEight. *What 12 Months Of Record-Setting Temperatures Looks Like Across The U.S.*, données `us-weather-history`. https://github.com/fivethirtyeight/data. Licence CC BY 4.0.
- Méthodes : supports du cours *Statistiques exploratoires* (séances 1 et 2). Seuil de 1 mm pour un jour de pluie : convention de Météo-France.
- Code : squelettes du modèle de notebook du cours ; documentation de `scipy.stats` et de `statsmodels` (`anova_oneway` pour l’ANOVA de Welch, partie 5.1).
- Graphiques : règles du cours *Dashboard et visualisation* (titre-message, une couleur pour le message et le reste en gris, bleu et orange lisibles par les daltoniens, axes honnêtes, source sous chaque graphique).
