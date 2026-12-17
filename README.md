# Météo de dix villes américaines : variabilité, écart à la normale et jours de pluie

**Équipe :** Judicha Mamiharilala · Statistiques exploratoires · 16 et 17 décembre 2026

**Jeu de données :** `meteo_usa` ([fiche](catalogue/meteo_usa/FICHE.md))

## Question

De juillet 2014 à juin 2015, dix grandes villes américaines n’ont pas du tout connu la même météo. On cherche à comprendre ce qui la fait varier : la ville, la saison, ou les deux.

1. La température selon la ville : la ville influence-t-elle le niveau et la variabilité de la température quotidienne ?
2. L’écart à la normale : l’écart à la normale dépend-il de la saison, et ce lien est-il le même dans l’Ouest et dans le reste du pays ?
3. Les jours de pluie : la fréquence des jours de pluie est-elle liée à la ville et à la saison ?

## Jeu de données

Relevés quotidiens publiés par FiveThirtyEight (dépôt `us-weather-history`, à partir de Weather Underground), sous licence CC BY 4.0. Une ligne correspond à une ville et un jour : température moyenne, minimale et maximale, précipitations, normales et records du jour. Le fichier compte 3 650 lignes (10 villes × 365 jours) ; aucune n’a été retirée à la préparation (pas de doublon, pas de valeur impossible, 2 valeurs manquantes dans des colonnes non utilisées). Les unités ont été converties en °C et en mm.

## Reproduire l’analyse

```bash
git clone https://github.com/Judicha502/stats-exploratoires-mamiharilala.git
cd stats-exploratoires-mamiharilala
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*. Le notebook lit `catalogue/meteo_usa/donnees.csv` par un chemin relatif et enregistre ses figures dans `figures/`.

## Résultats clés

1. **La ville change surtout la variabilité de la température.** L’écart-type de la température moyenne quotidienne va de 3,8 °C à Los Angeles à 11,3 °C à Chicago, soit 3 fois plus. Les villes côtières de l’Ouest sont stables, les villes continentales du Nord-Est et du Midwest très variables. La ville explique 23 % de la variation de la température (η²).
2. **L’hiver 2014-2015 a été chaud à l’Ouest et froid à l’Est.** Sur les dix villes réunies, la saison n’explique que 1,3 % de l’écart à la normale (η²). L’effet est significatif, mais avec une marge plus faible qu’annoncé par l’ANOVA (p ≈ 0,006 par une permutation par semaines, qui respecte l’autocorrélation des jours). Cette moyenne cache deux mouvements opposés : en hiver, +2,2 °C par rapport à la normale dans l’Ouest et −1,0 °C dans le Centre et l’Est ; l’interaction saison × façade est significative.
3. **Deux villes sèches font la liaison entre ville et pluie.** Il pleut (au moins 1 mm) 5,2 % des jours à Los Angeles et 6,6 % à Phoenix, contre 21,6 % à 29,3 % dans les huit autres villes (khi-deux p ≈ 7 × 10⁻²⁹, V de Cramér = 0,21). La saison n’a pas de liaison démontrée avec la pluie sur l’ensemble des villes (p = 0,33).

![Écart moyen à la normale selon la saison, dans chaque façade](figures/4_5_saison_facade.png)

*Lecture :* dans l’Ouest (Los Angeles, Phoenix, Seattle), toutes les saisons sont au-dessus de la normale, et l’hiver l’est le plus (+2,2 °C). Dans le Centre et l’Est, l’hiver est au contraire la saison la plus froide par rapport à la normale (−1,0 °C). L’écart entre les deux zones atteint 3,2 °C en hiver.

## Limites

- Les jours d’une même ville se suivent et se ressemblent (autocorrélation d’ordre 1 de 0,72 pour l’écart à la normale) : les 3 650 jours valent environ 600 observations indépendantes, et les p-valeurs classiques sont trop optimistes. Les tailles d’effet et la permutation par semaines sont les résultats les plus solides.
- Une seule année, dix villes choisies par le producteur et une station par ville : les résultats décrivent cette année et ces stations, pas le climat moyen de ces villes ni les villes américaines en général.
- Les liaisons observées ne sont pas des causes : la ville résume la latitude, l’océan et l’altitude, absents du fichier.

## Répartition du travail

Projet individuel : présentation, préparation, analyses, tests, rédaction du notebook et du README.

## Usage de l’IA

J'ai utilisé Claude Code dans VS Code pour générer le code des cellules (pandas, scipy, statsmodels) et pour vérifier que le notebook tourne sans erreur.

## Sources

- Données : FiveThirtyEight. *What 12 Months Of Record-Setting Temperatures Looks Like Across The U.S.*, données `us-weather-history`. https://github.com/fivethirtyeight/data. Licence CC BY 4.0.
- Méthodes : supports du cours *Statistiques exploratoires* (séances 1 et 2). Seuil de 1 mm pour un jour de pluie : convention de Météo-France.
- Code : squelettes du modèle de notebook du cours ; documentation de `scipy.stats` et de `statsmodels` (`anova_oneway` pour l’ANOVA de Welch, partie 5.1).
