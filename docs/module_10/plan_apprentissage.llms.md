# Module 10 - Plan d’apprentissage

STT-1100 Introduction à la science des données

## Objectifs du module

À la fin de ce module, vous devriez être capable de :

- Nettoyer et analyser des données textuelles.
- Construire un lexique de sentiment simple en français.
- Comparer le vocabulaire et les scores de sentiment des neuf modules.
- Utiliser TF-IDF pour repérer les mots distinctifs.
- Créer un tableau de bord interactif avec `flexdashboard` et `shiny`.

## Lectures

Pour vous préparer, commencez par `unnest_tokens()`, `bind_tf_idf()` et le gabarit `flexdashboard`. Les ressources Shiny, les nuages de mots et les options de personnalisation viennent après un premier tableau de bord local qui fonctionne.

- [Text Mining with R](https://www.tidytextmining.com/) - Chapitres 1 à 3 pour le format tidy text, l’analyse de sentiment et le TF-IDF.
- [Documentation tidytext - `unnest_tokens()`](https://juliasilge.github.io/tidytext/reference/unnest_tokens.html)
- [Documentation tidytext - `bind_tf_idf()`](https://juliasilge.github.io/tidytext/reference/bind_tf_idf.html)
- [Documentation flexdashboard](https://rmarkdown.rstudio.com/flexdashboard/)
- [Using Shiny with flexdashboard](https://rstudio.github.io/flexdashboard/articles/shiny.html)
- [Posit - Shiny Basics](https://shiny.posit.co/r/getstarted/shiny-basics/lesson1/)

### Aide-mémoires Posit

- [String manipulation with stringr :: Cheatsheet](https://rstudio.github.io/cheatsheets/strings.pdf) Préparation et nettoyage de texte avant la tokenisation.

- [Data tidying with tidyr :: Cheatsheet](https://rstudio.github.io/cheatsheets/tidyr.pdf) Restructuration des sorties textuelles et des tableaux de bord.

- [Data transformation with dplyr :: Cheatsheet](https://rstudio.github.io/cheatsheets/data-transformation.pdf) Résumés, regroupements et calculs de scores.

- [Data visualization with ggplot2 :: Cheat Sheet](https://rstudio.github.io/cheatsheets/data-visualization.pdf) Graphiques statiques à intégrer dans le tableau de bord.

- [rmarkdown :: Cheatsheet](https://rstudio.github.io/cheatsheets/rmarkdown.pdf) Repères utiles pour les tableaux de bord fondés sur R Markdown.

- [Shiny for R :: Cheatsheet](https://rstudio.github.io/cheatsheets/shiny.pdf) Composants interactifs et logique réactive de base.

Après les lectures, faites le [mini-test formatif du module 10](../module_10/mini_test.llms.md).

## Aventure

Dans [l’aventure 10](../module_10/aventure.llms.md), vous aiderez Anne-Sophie à choisir un module à revoir l’an prochain. Les neuf sondages des automnes 2025 et 2026 comptent 172 questionnaires remplis.

Clonez votre dépôt privé individuel, ouvrez `aventure-10.Rproj` dans RStudio, puis lancez `modele_dashboard.Rmd` avec **Run Document**. Le modèle lit déjà `data/sentiments_cours.csv`. Gardez les commentaires dans votre dépôt privé et utilisez des phrases inventées pour vos essais avec une IA.

## Défi 10 - Tableau de bord des sondages

Poursuivez dans le même dépôt. Adaptez le lexique, comparez le vocabulaire et les trois notes sur 5 par module et expliquez à Anne-Sophie ce que vous changeriez. Ajoutez au moins deux graphiques, dont un qui relie le score de sentiment à une note sur 5, et adaptez au moins un filtre.

Le [défi 10](../module_10/defi.llms.md) est individuel et vaut **3 %** de la note finale. Remettez votre travail sur GitHub au plus tard le **dimanche 13 décembre 2026 à 23 h 55**, heure de Québec. Le tableau de bord doit fonctionner localement dans RStudio.

## Exercices de consolidation

Les exercices sont indépendants de l’aventure et du défi. Ils utilisent deux extraits québécois réels et publics:

1.  `descriptions_donnees_quebec.csv` pour pratiquer la tokenisation, les stopwords, un score lexical et le TF-IDF;
2.  `evenements_touristiques_quebec.csv` pour préparer une synthèse textuelle et numérique de tableau de bord.

La série se termine par deux études de cas: une révision de descriptions de jeux de données et une synthèse d’événements touristiques.

Lien vers les exercices: [Exercices de consolidation](../module_10/exercices.llms.md)

## Grille d’évaluation

Consultez la [grille du défi 10 sur 100 points](../module_10/defi.llms.md#grille) pour vérifier votre travail avant la remise.
