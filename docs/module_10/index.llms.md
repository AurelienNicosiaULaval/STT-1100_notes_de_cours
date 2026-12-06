# Au-delà des données : texte et tableau de bord

Module 10

Communiquer une analyse avec du texte, des tableaux et des sorties interactives.

Fil principalTexte, sentiments et tableau de bord

Données172 questionnaires de 2025 et 2026

DéfiTableau de bord interactif local

## Produit fini du module

Produit final

### Un tableau de bord interactif appuyé par une analyse textuelle

Le dernier module assemble exploration de texte, visualisations et communication dans un tableau de bord que l'on peut ouvrir localement.

**tableau de bord**

texte préparé

graphique

lecture interactive

texte préparé graphique lecture interactive

## Objectifs du module

À la fin de ce module, vous devriez être capable de:

- Nettoyer et analyser des données textuelles.
- Construire un lexique de sentiment simple en français.
- Comparer le vocabulaire et les scores de sentiment des neuf modules.
- Utiliser TF-IDF pour repérer les mots distinctifs.
- Créer un tableau de bord interactif avec `flexdashboard` et `shiny`.

## Préparer le module

### Démarrage

Clonez votre dépôt privé individuel. Dans RStudio, ouvrez `aventure-10.Rproj`, puis `modele_dashboard.Rmd`. Cliquez sur **Run Document** pour lancer le tableau de bord Shiny.

### Les sondages

Le modèle lit déjà les réponses des automnes 2025 et 2026. Laissez les neuf modules cochés et changez de session. Le compteur devrait passer de 172 questionnaires à 82 pour 2025 ou à 90 pour 2026.

### La question d’Anne-Sophie

Quel module proposeriez-vous de revoir l’an prochain ? Appuyez votre recommandation sur les commentaires et les notes de clarté, de réalisme des objectifs et de progression.

### Confidentialité

Gardez les sondages et le tableau de bord dans votre dépôt privé. Présentez des résultats d’ensemble. Pour demander de l’aide à une IA, utilisez des phrases inventées.

## Plan d’apprentissage

Commencez par les lectures, puis suivez l’aventure. Vous poursuivrez le défi dans le même dépôt. Les exercices et la rétroaction vous permettent de vérifier votre travail sans remise supplémentaire.

1 Lectures à faire Préparer texte, tableaux de bord et communication interactive. Dans la carte Ouvrir la carteRéduire

### Lectures

Pour vous préparer, consultez les ressources suivantes :

- [Tidytext Text Mining](https://www.tidytextmining.com/) – Chapitres 1 à 3 - Ce livre vous introduit aux bases du traitement de texte avec R.
- [Documentation tidytext - `unnest_tokens()`](https://juliasilge.github.io/tidytext/reference/unnest_tokens.html) - Cette page précise comment transformer une colonne de texte en tokens.
- [Documentation tidytext - `bind_tf_idf()`](https://juliasilge.github.io/tidytext/reference/bind_tf_idf.html) - Cette page décrit le calcul TF-IDF dans un tableau tidy.
- [Flexdashboard documentation (RStudio)](https://rmarkdown.rstudio.com/flexdashboard/) - ce document vous guide dans la création de tableaux de bord interactifs avec `flexdashboard`.
- [Using Shiny with flexdashboard](https://rstudio.github.io/flexdashboard/articles/shiny.html) - Ce guide vous montre comment intégrer des éléments interactifs dans vos tableaux de bord avec `shiny`.
- [Posit - Shiny Basics](https://shiny.posit.co/r/getstarted/shiny-basics/lesson1/) - Cette introduction situe la structure d'une application interactive.

#### Aide-mémoires Posit

- [String manipulation with stringr :: Cheatsheet](https://rstudio.github.io/cheatsheets/strings.pdf) - nettoyer le texte avant la tokenisation.
- [Data tidying with tidyr :: Cheatsheet](https://rstudio.github.io/cheatsheets/tidyr.pdf) - restructurer les sorties textuelles et les tableaux de bord.
- [Data transformation with dplyr :: Cheatsheet](https://rstudio.github.io/cheatsheets/data-transformation.pdf) - produire des résumés et des scores.
- [Data visualization with ggplot2 :: Cheat Sheet](https://rstudio.github.io/cheatsheets/data-visualization.pdf) - préparer les graphiques statiques du tableau de bord.
- [rmarkdown :: Cheatsheet](https://rstudio.github.io/cheatsheets/rmarkdown.pdf) - repères utiles pour les tableaux de bord fondés sur R Markdown.
- [Shiny for R :: Cheatsheet](https://rstudio.github.io/cheatsheets/shiny.pdf) - composants interactifs et logique réactive de base.

Après les lectures, vérifiez les idées clés avec le [mini-test formatif du module 10](mini_test.llms.md).

2 Aventure Explorer les réponses aux sondages des neuf modules. [Aventure](aventure.llms.md) Ouvrir la carteRéduire

Dans [l’aventure 10](aventure.llms.md), essayez le nettoyage du texte et le calcul du score sur des phrases inventées. Retrouvez ensuite ces étapes dans le modèle et comparez les modules à l’aide des filtres.

Si le score vaut zéro, comment savoir si le lexique a reconnu des mots ?

3 Défi Proposer une amélioration du cours à partir des sondages. [Défi](defi.llms.md) Ouvrir la carteRéduire

### Défi 10 - Tableau de bord des sondages

**Travail individuel · 3 % · Remise le 13 décembre 2026 à 23 h 55, heure de Québec.**

- Enrichissez le lexique et comparez les scores, le vocabulaire et les trois notes sur 5 par module.
- Adaptez au moins un filtre et ajoutez au moins deux graphiques. L’un d’eux doit comparer le score de sentiment à l’une des trois notes.
- Recommandez un changement à Anne-Sophie et expliquez les limites de votre analyse.

Remettez le tableau de bord dans votre dépôt privé. Il doit fonctionner localement dans RStudio. Consultez les [consignes du défi 10](defi.llms.md) et la [grille d’évaluation](defi.llms.md#grille).

4 Exercices Consolider tokens, sentiment, TF-IDF et synthèses de tableau de bord. [Exercices](exercices.llms.md) Ouvrir la carteRéduire

Ressource [Page Exercices](exercices.llms.md)

Pourquoi Les exercices sont indépendants de l'aventure et du défi. Ils utilisent des descriptions de Données Québec et des événements du SIT Québec pour pratiquer l'analyse textuelle sur des textes publics réels.

Refaites au moins un passage sans regarder la solution immédiatement.

5 Rétroaction Faire relire un extrait du travail, puis décider quoi améliorer soi-même. [Démarche et exemples](../ia.llms.md#feedback-cycle) Ouvrir la carteRéduire

### Rétroaction: un tableau de bord fidèle aux textes

Après une première tentative, choisissez un point à améliorer sur le nettoyage textuel, le lexique de sentiment et les filtres du tableau de bord. Utilisez la [démarche de rétroaction](../ia.llms.md#feedback-cycle) avec ou sans IA; cette routine n'ajoute pas de remise aux consignes.

Une demande adaptée au module 10

> Je travaille sur le nettoyage textuel, le lexique de sentiment et les filtres du tableau de bord. Voici la consigne, les critères pertinents et des commentaires fictifs, le code de nettoyage ou de score et une vue du tableau de bord obtenue avec les données fictives. Relève un point réussi et au maximum deux améliorations, dont une négation ou un contexte mal représenté par le lexique, ou un filtre incohérent avec les indicateurs si les éléments fournis le montrent. Cite le passage concerné, distingue erreur observable et point à vérifier, puis propose un indice et un test. Ne réécris pas mon travail et attends ma correction.

- Vérifier: Comparez quelques textes fictifs à leur score. Testez les filtres, les effectifs et un cas sans résultat; assurez-vous que les limites du lexique restent visibles.
- Revenir sur la correction: présentez le changement et le résultat du test, puis demandez ce qui reste à vérifier.
- Refaire sans aide: Expliquez un cas où le score représente mal le texte, puis décrivez l'effet attendu d'un filtre avant de le tester.

Sans IA, comparez votre tentative aux critères et aux exemples du cours, puis faites les mêmes vérifications. Gardez une trace courte dans la [fiche de suivi](../ia.llms.md#feedback-trace), si elle vous est utile.

Confidentialité Ne transmettez aucune donnée personnelle, confidentielle ou protégée.

## Données et outils

### Bases de données

Les sondages de l’aventure et du défi se trouvent dans votre dépôt privé, dans `data/sentiments_cours.csv`. Le dossier ci-dessous sert uniquement aux exercices.

[Télécharger les données publiques des exercices (.zip)](../downloads/donnees/stt1100-module-10-fr.zip)

[Commentaires et textes de travail](../donnees.llms.md#dataset-card-textes-module-10) [Descriptions de Données Québec](data/descriptions_donnees_quebec.csv) [Événements touristiques québécois](data/evenements_touristiques_quebec.csv)

### Packages R

[tidyverse](../packages.llms.md#tidyverse) [tidytext](../packages.llms.md#tidytext) [readr](../packages.llms.md#readr) [stringr](../packages.llms.md#stringr) [dplyr](../packages.llms.md#dplyr) [tibble](../packages.llms.md#tibble) [ggplot2](../packages.llms.md#ggplot2) [stopwords](../packages.llms.md#stopwords) [tidyr](../packages.llms.md#tidyr) [forcats](../packages.llms.md#forcats) [wordcloud](../packages.llms.md#wordcloud) [wordcloud2](../packages.llms.md#wordcloud2) [ggwordcloud](../packages.llms.md#ggwordcloud) [plotly](../packages.llms.md#plotly) [flexdashboard](../packages.llms.md#flexdashboard) [shiny](../packages.llms.md#shiny)
