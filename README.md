# Test de Bechdel et budget des films : les films qui donnent la parole aux femmes sont-ils moins financés ?

**Équipe :** BOUZIDI Mohamed Amine, Wafi BOUIMEDJ · Statistiques exploratoires · 16 décembre 2026

**Jeu de données :** Test de Bechdel, films de 1970 à 2013 ([fiche](catalogue/bechdel/FICHE.md))

## Question

Un film réussit le test de Bechdel s'il contient au moins deux femmes, qui se parlent d'autre chose que d'un homme. Nous avons voulu savoir si ce critère est lié à l'argent investi dans les films. Nos questions de départ :

1. Les films qui réussissent le test ont-ils un budget différent de ceux qui échouent ?
2. La part de films qui réussissent le test a-t-elle changé selon la période de sortie ?
3. Le budget est-il lié aux recettes mondiales, et les films qui réussissent le test rapportent-ils moins à budget comparable ?

## Jeu de données

Les données viennent de FiveThirtyEight (licence CC BY 4.0), à partir de BechdelTest.com pour le résultat du test et de The-Numbers.com pour les budgets et les recettes. Une ligne correspond à un film. Le fichier contient 1 794 films ; après la préparation (recettes manquantes, doublons cachés dans les montants, une erreur de saisie), **1 731 films** sont analysés.

## Reproduire l'analyse

```bash
git clone https://github.com/amine-bouzidi/stats-exploratoires-Bouzidi-Bouimedj.git
cd stats-exploratoires-Bouzidi-Bouimedj
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*. Les figures sont enregistrées dans `figures/`.

## Résultats clés

1. **Les films qui réussissent le test ont un budget plus faible.** Leur budget médian est de 31,0 M$ contre 44,0 M$ pour les films qui échouent (−29 %). L'écart des moyennes est de −16,7 M$ (test de Welch : p = 1,5 × 10⁻¹⁰), mais l'effet est faible (d de Cohen = −0,31) : les deux groupes se chevauchent beaucoup.
2. **La réussite au test a progressé avant 2000, puis a stagné.** Elle passe de 28,0 % des films en 1970-1989 à 43,1 % dans les années 1990 et 48,0 % dans les années 2000, puis 45,1 % en 2010-2013 (khi-deux : p = 5,9 × 10⁻⁵, V de Cramér = 0,11). Depuis 1990 seulement, la différence n'est plus significative (p = 0,28).
3. **Ces films rapportent moins surtout parce qu'ils coûtent moins cher.** Leurs recettes mondiales médianes sont de 80,1 M$ contre 109,9 M$ (−27 %), mais à budget comparable l'écart varie de −14,5 % à +13,7 % selon la classe de budget, sans sens constant. Le budget et les recettes sont fortement liés (ρ de Spearman = 0,70).

![Budget des films selon la réussite au test de Bechdel](figures/budget_selon_test.png)

*Lecture :* la boîte des films qui réussissent le test est plus basse que celle des films qui échouent : médiane de 31,0 contre 44,0 M$. Les deux boîtes se chevauchent largement, donc le résultat au test ne permet pas de deviner le budget d'un film donné. Les autres figures sont dans le dossier `figures/`.

## Limites

- **Biais de sélection :** les films sont notés par des bénévoles et doivent avoir un budget connu. Les films récents et célèbres sont surreprésentés (71,5 % datent de 2000 ou après), donc les pourcentages ne valent pas pour tous les films sortis depuis 1970.
- **Pas de causalité :** les données sont observées, sans expérience. Le genre du film, absent des données, pourrait expliquer une partie de l'écart de budget.
- **Qualité des données financières :** 51 films avaient des montants copiés sur un autre film. D'autres erreurs peuvent rester, par exemple *Shaft* (1971) à 305 M$.
- **Mesure imparfaite :** le test ne dit rien de la qualité des rôles, et les films « douteux » (7,8 %) sont comptés comme des échecs.

## Répartition du travail

Nous avons travaillé ensemble, à parts égales, sur l'intégralité du projet. Voici comment les tâches se répartissent entre nous deux :

| Tâche | Amine | Wafi |
|---|---|---|
| Parties 0 et 1 : présentation et préparation des données | ✓ | |
| Partie 2 : variables quantitatives | | ✓ |
| Partie 3 : variables qualitatives | ✓ | |
| Partie 4 : croisements de deux variables | | ✓ |
| Partie 5 : tests statistiques et pour aller plus loin | ✓ | |
| Partie 6 : conclusion et limites | | ✓ |
| README et relecture croisée du notebook | ✓ | ✓ |

## Usage de l'IA

Nous avons utilisé **Claude (Anthropic)** :

- pour le code ;
- pour vérifier le notebook par rapport aux critères du cours, ajouter la phrase de lecture de la partie 1.2 et mettre la citation du jeu en conformité avec la fiche ;
- pour rédiger ce README.

Le notebook a ensuite été réexécuté de bout en bout, sans erreur, et les chiffres des interprétations ont été comparés aux sorties du code.

## Sources

- Données : FiveThirtyEight. *The Dollar-And-Cents Case Against Hollywood's Exclusion of Women*, données `bechdel/movies.csv`. https://github.com/fivethirtyeight/data. Licence CC BY 4.0.
- Code repris d'un assistant IA : Claude (Anthropic), pour tout le notebook (voir « Usage de l'IA »).
