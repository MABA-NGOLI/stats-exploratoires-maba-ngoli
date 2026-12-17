# Centrales électriques dans le monde : sources d’énergie et puissance installée par région

**Merveille MABA** · Statistiques exploratoires · 17 décembre 2026

[Consulter le notebook](notebooks/analyse.ipynb) · [Lire la fiche des données](catalogue/centrales/FICHE.md)

## Questions de départ

Comment la puissance installée varie-t-elle selon la source d’énergie principale ? Parmi les centrales dont la production est connue, les plus puissantes ont-elles produit davantage d’électricité en 2019 ? La répartition des sources, en nombre d’installations, change-t-elle d’une région à l’autre ?

## Jeu de données

Chaque ligne de la *Global Power Plant Database* du World Resources Institute et de ses partenaires décrit une centrale électrique. L’extrait du cours, sous licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), contient 34 936 centrales dans 167 pays. Après vérification des doublons, des puissances et des coordonnées, les **34 936 lignes** ont été conservées. Pour chaque question, seules les centrales disposant des informations nécessaires sont prises en compte.

## Résultats clés

1. **Puissance installée par source d’énergie.** La puissance médiane d’une centrale atteint **1 888 MW** pour le nucléaire, contre **600 MW** pour le charbon et **5,80 MW** pour le solaire.
2. **Production déclarée en 2019.** Les **9 659 centrales** dont la production est renseignée se situent toutes aux États-Unis. Dans ce groupe, les centrales les plus puissantes tendent à produire davantage d’électricité (corrélation de Spearman **ρ = 0,747**).
3. **Répartition géographique.** Parmi les 34 932 centrales dont la région est connue, le solaire représente **36,44 %** des installations en Europe et **12,41 %** en Océanie, soit un écart de **24,03 points de pourcentage**.

![Part des centrales de chaque source d’énergie dans les cinq régions](figures/sources_par_region.png)

Chaque barre représente 100 % des centrales recensées dans une région. Le solaire arrive en tête en Europe, en Asie et dans les Amériques, l’hydraulique en Afrique et le gaz en Océanie.

## Limites

- Les pourcentages régionaux dénombrent les installations. Ils ne mesurent ni la puissance cumulée ni l’électricité produite.
- La production de 2019 manque pour 72,4 % des centrales. La relation mesurée sur les observations américaines ne se généralise pas aux autres pays.
- La base a été publiée en 2021. La date de mise en service manque pour 50,1 % des lignes, ce qui limite la comparaison entre décennies.
- Les tests sont exploratoires. Des installations proches peuvent partager des conditions d’exploitation et les associations observées ne prouvent pas de lien causal.

## Reproduire l’analyse

Avec Git et Python installés, exécuter les commandes suivantes dans un terminal. Le [fichier CSV](catalogue/centrales/donnees.csv) est inclus dans le dépôt et JupyterLab figure dans les [dépendances](requirements.txt).

```bash
git clone https://github.com/MABA-NGOLI/stats-exploratoires-maba-ngoli.git
cd stats-exploratoires-maba-ngoli
python -m pip install -r requirements.txt
python -m jupyterlab notebooks/analyse.ipynb
```

Dans JupyterLab, choisir **Noyau → Redémarrer le noyau et exécuter toutes les cellules**. La partie 4.3 régénère la figure ci-dessus. La permutation utilise une graine fixe (2026) et 10 000 tirages.

## Répartition du travail

Merveille MABA · Projet individuel couvrant la préparation des données, les graphiques, les tests statistiques et la rédaction du notebook et du README.

## Usage de l’IA

J’ai utilisé ChatGPT pour comprendre certaines notions, notamment l’écart interquartile (1.5), la normalité (2.4), les corrélations de Pearson et de Spearman (4.2) et le test de Welch (5.1). Cet outil m’a aussi aidé à résoudre des erreurs d’importation et d’exécution.

J’ai repris certaines propositions de code Python pour adapter la présentation des graphiques, notamment les échelles et les couleurs. J’ai également utilisé cet outil pour améliorer la formulation de mes interprétations afin de rendre ma rédaction plus claire et plus fluide.

## Sources

- Global Energy Observatory, Google, KTH Royal Institute of Technology in Stockholm, Enipedia, World Resources Institute. [Global Power Plant Database](https://github.com/wri/global-power-plant-database), 2021. Licence CC BY 4.0.
- Notebook d’entraînement et supports de cours pour la structure, les exercices et les méthodes statistiques.
- [U.S. Energy Information Administration, Electricity generation, capacity, and sales in the United States](https://www.eia.gov/energyexplained/electricity/electricity-in-the-us-generation-capacity-and-sales.php), pour la notion de production nette négative en partie 1.5.
- SciPy, [`ttest_ind`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_ind.html), pour le test de Welch (`equal_var=False`) comparant la puissance moyenne des centrales nucléaires et à charbon (partie 5.1).
- SciPy, [`spearmanr`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.spearmanr.html), pour la corrélation de Spearman entre la puissance installée et la production déclarée en 2019 (partie 5.2).
