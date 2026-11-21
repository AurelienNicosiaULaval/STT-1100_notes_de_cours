# Aventure 8 - Données ouvertes du Québec

STT-1100 Introduction à la science des données

## Mise en situation

Vous travaillez comme consultant ou consultante indépendante en science des données. À la différence d’un poste salarié, vous êtes mandaté ponctuellement par des clientes et clients pour résoudre des problèmes précis. Vous devez donc être autonome, rigoureux et capable de livrer des solutions efficaces, réutilisables et bien documentées.

Aujourd’hui, vous êtes engagé par Marie-Pier, directrice de recherche à l’Institut québécois pour les données durables. Elle souhaite explorer le portail [Données Québec](https://www.donneesquebec.ca) pour repérer des jeux de données récents et pertinents. Votre mission consiste à concevoir un outil de scraping fiable pour extraire les titres, producteurs et catégories des jeux de données, tout en respectant les bonnes pratiques techniques et éthiques.

> **NOTE:**
>
> Votre interlocutrice : Marie-Pier
>
> Elle vous accompagne tout au long de cette aventure. Elle pose des questions clés, vérifie vos résultats et vous aide à clarifier vos livrables.

Carte de visite

Votre rôle Consultant·e indépendant·e en science des données

Interlocutrice Marie-Pier

Organisation et contexte Institut québécois pour les données durables

Mission Créer un outil de scraping robuste, testable et respectueux

Données Deux pages HTML pédagogiques du dépôt individuel

Livrable `IDUL.R` avec `scrape_page()`

### Objectifs de l’aventure

- Comprendre les bases du web scraping avec `rvest`.
- Créer une fonction pour extraire des métadonnées depuis une page web.
- Automatiser l’extraction sur plusieurs pages.
- Résumer les producteurs et les catégories de cinq fiches pédagogiques.
- Évaluer les limites éthiques et techniques d’une collecte automatisée.

> **NOTE:**
>
> - Vous lisez la structure d’une page web comme une source de données.
> - Vous transformez une extraction manuelle en fonction réutilisable.
> - Vous testez votre fonction sur deux pages locales pour rester indépendant·e des changements du portail.
> - Vous reliez le code à des limites éthiques : `robots.txt`, conditions d’utilisation et charge serveur.

## Ouvrir son dépôt individuel

Ouvrez dans RStudio la copie du dépôt qui vous a été attribuée. Dans le panneau **Files**, vous devez voir `IDUL.R` et le dossier `tests/` au même niveau. Conservez le nom `IDUL.R`. Si nécessaire, installez `rvest`, `purrr` et `dplyr` depuis le panneau **Packages**.

Marie-Pier vous confie deux petites pages HTML pédagogiques qui reproduisent la structure d’un catalogue. La première contient deux fiches complètes. Sur la seconde, des métadonnées sont en anglais et certains champs sont absents. Le ZIP des exercices de consolidation sert à une activité distincte.

## Avant de scraper : vérifier le contexte

Ouvrez le [fichier robots.txt de Données Québec](https://www.donneesquebec.ca/robots.txt) dans votre navigateur. Lors de la vérification du 21 novembre 2026, il affichait `Crawl-Delay: 10` et `Disallow: /recherche/dataset/*?`. Cette deuxième règle couvre les liens de pagination du catalogue, par exemple `/recherche/dataset/?page=2`.

**Marie-Pier vous demande** si espacer les requêtes de dix secondes suffirait pour parcourir ces pages. Repérez la ligne qui motive votre réponse. Pour la séance, vous allez faire tourner votre boucle sur les deux fichiers du dépôt. Si le portail est indisponible, utilisez les deux directives datées ci-dessus pour la discussion.

## Comprendre le web scraping avec `rvest`

Dans la **Console** de RStudio, ouvrez la première page et comptez les blocs de résultats.

``` r
page <- rvest::read_html("tests/fixture_donnees_quebec.html")
blocs <- rvest::html_elements(page, ".dataset-content")
length(blocs)
```

Vous devriez obtenir **2**. Examinez la première fiche et repérez son titre, puis les deux lignes qui identifient son producteur et sa catégorie.

``` r
rvest::html_element(blocs[[1]], ".dataset-heading a") |>
  rvest::html_text2()
infos <- rvest::html_elements(blocs[[1]], ".dqc-org-cat") |>
  rvest::html_text2()
infos
```

`html_elements()` récupère toutes les correspondances. `html_element()` garde une position par fiche, y compris lorsqu’un titre est absent. Cette distinction évite d’associer un titre au mauvais producteur.

## Création guidée de la fonction `scrape_page()`

Ouvrez maintenant **`IDUL.R`**. Placez d’abord cette fonction auxiliaire dans le fichier. Elle choisit la première ligne dont le préfixe correspond au motif, enlève ce préfixe et renvoie `NA_character_` si la valeur manque.

``` r
extraire_valeur <- function(textes, motif) {
  lignes <- grep(motif, textes, value = TRUE, ignore.case = TRUE)
  if (length(lignes) == 0) return(NA_character_)
  valeur <- trimws(sub(motif, "", lignes[1], ignore.case = TRUE))
  if (!nzchar(valeur)) return(NA_character_)
  valeur
}
```

Pour l’essayer, enregistrez `IDUL.R`, cliquez sur **Source**, puis exécutez ceci dans la console. La première commande doit retourner `Ministere de l'Environnement`, tel qu’il est écrit dans le fichier. La seconde doit retourner `NA`.

``` r
extraire_valeur(infos, "^Organisation[[:space:]]*:[[:space:]]*")
extraire_valeur(character(), "^Organisation[[:space:]]*:[[:space:]]*")
```

Dans le squelette, `lapply()` prépare une liste de textes par fiche. Puis `map_chr()` appelle votre fonction auxiliaire sur chaque élément de cette liste et conserve une valeur de type caractère par fiche. Même quand le champ manque, la fiche garde donc sa place dans le tableau.

Remplacez ensuite la fonction `scrape_page()` de départ par le squelette ci-dessous, dans le même fichier. **À vous de compléter l’extraction des catégories.** Repérez les quatre libellés à gérer dans le [contrat du défi](../module_08/defi.llms.md). Conservez le contenu d’une catégorie multiple dans une seule cellule.

``` r
scrape_page <- function(url) {
  page <- rvest::read_html(url)
  blocs <- rvest::html_elements(page, ".dataset-content")
  titres <- rvest::html_element(blocs, ".dataset-heading a") |>
    rvest::html_text2()
  titres[titres %in% ""] <- NA_character_

  infos <- lapply(blocs, function(bloc) {
    rvest::html_elements(bloc, ".dqc-org-cat") |> rvest::html_text2()
  })
  motif <- "^(Organisation|Organisme|Producteur|Producer|Organization)[[:space:]]*:[[:space:]]*"
  producteurs <- purrr::map_chr(infos, extraire_valeur, motif = motif)
  categories <- purrr::map_chr(infos, function(textes) {
    # À compléter : adapter le motif et appeler extraire_valeur().
    NA_character_
  })

  data.frame(titre = titres, producteur = producteurs, categorie = categories)
}
```

Enregistrez le fichier. Redémarrez R depuis le menu **Session**, en restant à la racine du projet. Exécutez les deux lignes suivantes dans la **Console**. Le test vérifie d’abord les deux fiches complètes, puis les trois fiches de la seconde page. Tant que l’extraction des catégories reste à compléter, il doit signaler un échec.

``` r
source("IDUL.R")
source("tests/test_scrape_page.R")
```

Le message `Tests locaux reussis.` confirme les deux vérifications. La commande `source("IDUL.R")` charge aussi votre fonction dans la nouvelle session pour la suite de l’aventure.

## Répétition manuelle, puis boucle `for`

Marie-Pier vous remet maintenant les deux fichiers à traiter ensemble. Commencez par les comparer. Vous devez obtenir successivement **2** et **3** lignes.

``` r
fichiers <- c("tests/fixture_donnees_quebec.html", "tests/catalogue_page_2.html")
nrow(scrape_page(fichiers[1]))
nrow(scrape_page(fichiers[2]))
```

Dans une boucle, seul le chemin du fichier change. Ajoutez sa provenance à chaque ligne pour pouvoir vérifier ce qui a été lu.

``` r
resultats <- data.frame()
for (fichier in fichiers) {
  extrait <- scrape_page(fichier)
  extrait$source <- basename(fichier)
  resultats <- dplyr::bind_rows(resultats, extrait)
}
```

Vérifiez que vous obtenez cinq lignes et que les deux fichiers contribuent au résultat.

``` r
table(resultats$source)
nrow(resultats)
```

## Exploration guidée par Marie-Pier

**Quels producteurs sont représentés dans ce petit catalogue ?** Comptez les fiches par producteur en conservant la ligne des valeurs manquantes. Vérifiez le résultat en revenant aux trois fiches du second fichier.

``` r
dplyr::count(resultats, producteur, sort = TRUE)
```

**Quelles catégories reviennent le plus souvent ?** Une fiche peut porter deux catégories séparées par un point-virgule. Décidez si vous comptez les combinaisons de catégories ou les mentions de chaque catégorie. Expliquez à Marie-Pier ce qu’une unité représente dans votre tableau et combien de fiches sont sans catégorie. Formulez une conclusion qui se limite aux cinq fiches pédagogiques.

## Réflexion éthique

Dans vos notes de séance, formulez une recommandation à Marie-Pier. Appuyez-vous sur une directive effectivement lue, expliquez ce qu’il faudrait vérifier dans les conditions d’utilisation avant une collecte réelle et indiquez pourquoi les fichiers locaux conviennent à cette démonstration. Pour prolonger la discussion, comparez les indications de deux autres sites, par exemple `bonjourquebec.com` et `ulaval.ca`.

## Défi à remettre

Le [défi 8](../module_08/defi.llms.md) est **individuel**. L’exploration et la discussion servent au travail en classe. Pour la remise, conservez `IDUL.R` à la racine et les fichiers fournis dans `tests/`. Faites **Commit**, puis **Push**, et vérifiez sur GitHub que votre dernière version de `IDUL.R` apparaît dans votre dépôt.

Travail réalisé

- Une fonction qui lit une page et conserve les champs manquants.
- Un test réussi dans une session R neuve.
- Une boucle sur deux fichiers et une réponse à Marie-Pier fondée sur les cinq fiches.
