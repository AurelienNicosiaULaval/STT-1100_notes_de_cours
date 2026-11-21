# Défi 8 - Fonction de scraping

STT-1100 Introduction à la science des données

## Mission

Dans l’aventure 8, vous avez construit les pièces nécessaires pour extraire des métadonnées à partir d’une page de recherche du portail Données Québec. Le défi consiste maintenant à transformer ce travail en une fonction stable, testable et réutilisable.

Le défi est individuel. Conservez le nom `IDUL.R` et travaillez dans le dépôt GitHub qui vous a été attribué.

## Contrat attendu

Votre fichier `IDUL.R` doit définir une fonction nommée exactement `scrape_page()`.

``` r
scrape_page <- function(url) {
  # Votre code ici
}
```

La fonction doit respecter le contrat suivant :

- elle prend un seul argument, `url`, qui contient l’adresse d’une page de recherche de Données Québec ou le chemin d’une page HTML locale utilisée pour les tests;
- elle lit la page avec `rvest`;
- elle retourne un `data.frame`;
- le tableau retourné contient exactement les colonnes `titre`, `producteur`, `categorie`, dans cet ordre;
- chaque ligne correspond à un jeu de données affiché sur la page;
- les valeurs manquantes doivent être retournées comme `NA_character_`, pas comme une erreur;
- la fonction ne doit pas ouvrir de fenêtre, demander une entrée interactive, imprimer un long message ou dépendre d’un objet créé dans la console.

> **IMPORTANT:**
>
> Les noms de colonnes seront testés automatiquement. Utilisez exactement `titre`, `producteur`, `categorie`.

## Robustesse minimale

Le portail peut afficher des libellés légèrement différents. Votre fonction doit donc être capable de gérer au moins ces formes :

- `Organisation`, `Organisme`, `Producteur`, `Producer` ou `Organization` pour le producteur;
- `Catégorie`, `Catégories`, `Category` ou `Categories` pour la catégorie.

Une approche raisonnable consiste à créer une petite fonction auxiliaire qui reçoit les textes extraits d’un bloc HTML et un motif de recherche, puis retourne la valeur nettoyée ou `NA_character_`.

## Travail recommandé

1.  Travaillez d’abord dans la console ou dans un brouillon.
2.  Repérez les blocs de jeux de données avec `.dataset-content`.
3.  Extrayez les titres avec `.dataset-heading a`.
4.  Repérez les éléments de métadonnées avec `.dqc-org-cat`.
5.  Construisez une fonction auxiliaire pour nettoyer les libellés.
6.  Regroupez le tout dans `scrape_page(url)`.
7.  Testez la fonction sur les deux pages HTML de `tests/`.
8.  Placez seulement le code final nécessaire dans `IDUL.R`.

## Tests locaux

Depuis la racine de votre dépôt individuel, redémarrez R et exécutez cette commande dans la console de RStudio. Le script de test charge lui-même `IDUL.R`.

``` r
source("tests/test_scrape_page.R")
```

Le premier fichier contient deux fiches complètes en français. Le second contient trois fiches, des libellés anglais et des champs absents. Le test vérifie les valeurs, l’ordre des colonnes et la position des valeurs manquantes. Le message `Tests locaux reussis.` confirme que la fonction traite les deux pages comme prévu.

## Éthique et charge serveur

Utilisez les deux fichiers locaux pour la boucle. Consultez le [robots.txt en vigueur](https://www.donneesquebec.ca/robots.txt) et les conditions d’utilisation avant d’envisager une collecte réelle. Le 21 novembre 2026, le portail excluait les adresses de pagination du catalogue et demandait un délai de dix secondes. L’exécution locale suffit pour ce défi.

## Livrable

Faites **Commit**, puis **Push** dans votre dépôt individuel du cours. Vérifiez votre dernière version sur GitHub.

Le dépôt doit contenir :

- le fichier `IDUL.R`;
- la fonction `scrape_page(url)`;
- le script de test et les deux pages HTML fournis dans `tests/`;
- aucune donnée téléchargée inutilement.

## Critères d’évaluation

| Critère | Attente |
|----|----|
| Fonction | `scrape_page()` existe et peut être appelée avec une URL. |
| Sortie | La sortie est un `data.frame` avec les colonnes exactes `titre`, `producteur`, `categorie`. |
| Extraction | Les titres, producteurs et catégories correspondent aux jeux de données de la page. |
| Robustesse | Les libellés singuliers, pluriels et bilingues sont gérés. |
| Reproductibilité | `IDUL.R` peut être chargé dans une nouvelle session R. |
| Sobriété | Le code évite les messages inutiles, les objets globaux et les collectes massives. |

## Ressources

- Hadley Wickham, Mine Çetinkaya-Rundel et Garrett Grolemund, 2023, R for Data Science, chapitre Web scraping : <https://r4ds.hadley.nz/webscraping.html>
- Documentation officielle de `rvest` : <https://rvest.tidyverse.org/>
- Documentation MDN sur `robots.txt` : <https://developer.mozilla.org/en-US/docs/Glossary/Robots.txt>
