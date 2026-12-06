# Aventure 10 - Les sondages du cours

STT-1100 • Introduction à la science des données

## La demande d’Anne-Sophie

Depuis le début de la session, vous avez répondu à des sondages après les modules. Pour cette dernière aventure, vous passez de l’autre côté du questionnaire.

Vous travaillez comme analyste d’affaires à la Faculté des sciences et de génie de l’Université Laval. Anne-Sophie, la directrice du programme, prépare la prochaine édition du cours.

> Si on devait revoir un seul module l’an prochain, par lequel commenceriez-vous ? J’aimerais comprendre ce qui a bien fonctionné et ce qu’on gagnerait à changer.

Carte de visite

Votre rôle Analyste d’affaires junior

Interlocutrice Anne-Sophie

Organisation et contexte Faculté des sciences et de génie, Université Laval

Mission Transformer des rétroactions anonymisées en tableau de bord utile

Données `data/sentiments_cours.csv`

Livrable Tableau de bord individuel à ouvrir dans RStudio

## Ouvrir le tableau de bord

1.  Clonez votre dépôt GitHub privé individuel si ce n’est pas déjà fait. Dans le dossier obtenu, ouvrez `aventure-10.Rproj` avec RStudio.
2.  Ouvrez `modele_dashboard.Rmd` et cliquez sur **Run Document**. Si un package manque, vous trouverez la commande d’installation dans le `README.md` du dépôt.
3.  Laissez les neuf modules cochés. Le compteur devrait afficher **172 réponses**. Essayez le filtre de session. Vous devriez en retrouver 82 à l’automne 2025 et 90 à l’automne 2026.

Le modèle utilise `flexdashboard` et `shiny`. Gardez le format `.Rmd` pour ce travail. Pour relancer le tableau de bord depuis la console du projet, utilisez `rmarkdown::run("modele_dashboard.Rmd")`.

> **NOTE:**
>
> Le fichier `data/sentiments_cours.csv` contient les phrases anonymisées des deux groupes. Dans le tableau de bord, présentez des résultats d’ensemble. Ne publiez ni le fichier ni le tableau de bord et ne transmettez pas les commentaires à un outil d’IA.

## Lire les sondages

Dans le bloc `donnees`, l’objet `sondages` contient une ligne par questionnaire. Une même personne a pu répondre à plusieurs sondages. Son numéro de questionnaire (`id`) ne permet pas de la suivre d’un module à l’autre.

L’objet `retroactions` regroupe les sept réponses écrites de chaque questionnaire dans `commentaire`. Il reprend le numéro du module sous le nom `semaine`. Si vous voulez étudier une question à part, vous la retrouverez dans `sondages`. Le fichier `data/README.md` décrit les 13 questions.

| Question | Variable | Réponses possibles |
|:---|:---|:---|
| Le contenu était-il clair ? | `clarte_contenu` | De 1 à 5 |
| Les objectifs semblaient-ils réalistes et atteignables ? | `objectifs_realistes` | De 1 à 5 |
| L’aventure a-t-elle permis de progresser ? | `progression_aventure` | De 1 à 5 |
| Comment avez-vous trouvé le défi ? | `difficulte_defi` | Trop facile, à la bonne difficulté ou trop difficile |

Pour comparer la difficulté des défis, regardez la proportion de réponses dans chaque catégorie. Pour les trois notes sur 5, vous pouvez calculer une moyenne par module.

## Étape 1. Que reste-t-il des phrases après le nettoyage ?

Arrêtez le tableau de bord avec le bouton **Stop** de RStudio. Exécutez les blocs suivants dans la console R, dans l’ordre. Ces quelques phrases inventées permettent de voir ce que fait chaque ligne de code. Pour votre travail, le modèle lit déjà les sondages.

``` downlit
library(tidyverse)
library(tidytext)
library(stopwords)

exemple <- tibble::tibble(
  id = 1:7,
  semaine = c(1, 1, 2, 2, 2, 3, 3),
  commentaire = c(
    "J'ai trouvé le cours très clair cette semaine, bravo au prof !",
    "Je commence à mieux comprendre, c'est motivant !",
    "Trop de matière à assimiler en peu de temps, je me sens dépassé.",
    "Pas facile cette semaine, j’ai eu du mal avec les graphiques.",
    "Ouf très difficile cette semaine, particulièrement avec les graphiques.",
    "Les outils sont puissants, mais je manque de pratique.",
    "J’ai aimé construire le tableau de bord."
  )
)
```

La fonction [`unnest_tokens()`](https://juliasilge.github.io/tidytext/reference/unnest_tokens.html) découpe les phrases en mots et les met en minuscules. On sépare d’abord les mots à l’apostrophe pour que « j’ai » et « j’ai » soient traités de la même façon. On retire ensuite les mots très fréquents, comme « le » et « de », à l’aide d’une liste de *stopwords*.

``` downlit
stop_fr <- stopwords("fr", source = "snowball")
mots_exemple <- exemple |>
  mutate(commentaire = str_replace_all(commentaire, "['’]", " ")) |>
  unnest_tokens(word, commentaire) |>
  filter(str_detect(word, "^[[:alpha:]]+$"), !word %in% stop_fr)

mots_exemple |> filter(id == 4)
```

    # A tibble: 4 × 3
         id semaine word
      <int>   <dbl> <chr>
    1     4       2 facile
    2     4       2 semaine
    3     4       2 mal
    4     4       2 graphiques

Retrouvez la phrase qui commence par « Pas facile ». Le mot « pas » a-t-il survécu au nettoyage ? Qu’est-ce que cela change si on classe « facile » parmi les mots positifs ?

## Étape 2. Comment calculer un score de sentiment ?

Un lexique associe un mot à une appréciation positive ou négative. Pour chaque module, on compte les occurrences des mots positifs, puis on soustrait le nombre d’occurrences des mots négatifs.

``` downlit
lexique_exemple <- tribble(
  ~word,        ~sentiment,
  "clair",      "positive",
  "motivant",   "positive",
  "facile",     "positive",
  "aimé",       "positive",
  "dépassé",    "negative",
  "mal",        "negative",
  "difficile",  "negative"
)

scores <- mots_exemple |>
  inner_join(lexique_exemple, by = "word") |>
  group_by(semaine) |>
  summarise(
    couverts = n_distinct(id),
    score = sum(sentiment == "positive") - sum(sentiment == "negative"),
    .groups = "drop"
  )

scores
```

    # A tibble: 3 × 3
      semaine couverts score
        <dbl>    <int> <int>
    1       1        2     2
    2       2        3    -2
    3       3        1     1

``` downlit
ggplot(scores, aes(factor(semaine), score)) +
  geom_col(fill = "#157366", width = 0.65) +
  geom_hline(yintercept = 0) +
  labs(x = "Module", y = "Score de sentiment") +
  theme_minimal()
```

[Score de sentiment des trois modules de l’exemple fictif. Le score du module 2 est négatif.](aventure.html)

Le modèle indique aussi combien de questionnaires contiennent au moins un mot du lexique. C’est ce qu’on appelle ici la **couverture**. Un score de zéro signifie qu’on a trouvé autant de mots positifs que négatifs. Quand le lexique ne reconnaît aucun mot, le tableau affiche « n.d. ».

> **TIP:**
>
> Dans le bloc `texte`, ajoutez à `lexique_fr` des mots que vous jugez utiles. Relancez le tableau de bord. Quels modules changent le plus ? Vérifiez si votre interprétation tient toujours quand vous regardez la couverture du lexique.
>
> Pour la mise en commun en classe, partagez uniquement les deux colonnes du lexique, `word` et `sentiment`.

## Étape 3. Quels mots distinguent un module des autres ?

Un mot peut revenir souvent dans un module et être tout aussi fréquent dans les autres. Pour voir la différence, regroupez les mots de chaque module en un document et calculez le **TF-IDF**.

- La fréquence du terme (**TF**) est la proportion des mots du module qui correspondent à ce terme.
- La fréquence inverse des documents (**IDF**) donne moins de poids aux mots présents dans plusieurs modules. Un mot présent dans tous les modules reçoit un poids nul.

Le TF-IDF est le produit des deux. Comparez la colonne `n`, qui donne le nombre d’occurrences, à la colonne `tf_idf`.

``` downlit
tfidf_exemple <- mots_exemple |>
  count(semaine, word) |>
  bind_tf_idf(word, semaine, n)

tfidf_exemple |>
  filter(semaine == 2) |>
  arrange(desc(tf_idf)) |>
  head()
```

    # A tibble: 6 × 6
      semaine word           n     tf   idf tf_idf
        <dbl> <chr>      <int>  <dbl> <dbl>  <dbl>
    1       2 graphiques     2 0.118   1.10 0.129
    2       2 assimiler      1 0.0588  1.10 0.0646
    3       2 difficile      1 0.0588  1.10 0.0646
    4       2 dépassé        1 0.0588  1.10 0.0646
    5       2 facile         1 0.0588  1.10 0.0646
    6       2 mal            1 0.0588  1.10 0.0646

``` downlit
tfidf_exemple |>
  filter(semaine == 2, tf_idf > 0) |>
  slice_max(tf_idf, n = 8, with_ties = FALSE) |>
  ggplot(aes(tf_idf, fct_reorder(word, tf_idf))) +
  geom_col(fill = "#295789") +
  labs(title = "Mots distinctifs du module 2", x = "TF-IDF", y = NULL) +
  theme_minimal()
```

[Les huit mots ayant les poids TF-IDF les plus élevés du module 2 dans les phrases inventées.](aventure.html)

Relancez le tableau de bord avec **Run Document** et choisissez le module 2 sous **Module à examiner**. Décochez ensuite les autres modules. Le classement devrait rester le même. Le modèle calcule le TF-IDF sur tous les modules de la session choisie avant de filtrer l’affichage. Que se passerait-il si vous ne gardiez qu’un document pour le calcul ?

## Étape 4. Quels graphiques ajouter ?

Revenez à `modele_dashboard.Rmd`. Pour ajouter un graphique, vous pouvez reprendre la structure du bloc `moyennes`. Donnez un nom différent au nouveau bloc. À l’intérieur de `renderPlot()`, `bilan()` fournit une ligne par module sélectionné, avec le score, le nombre de réponses et les trois moyennes.

Pour le défi, ajoutez au moins deux graphiques au modèle. Sur l’un d’eux, comparez le score de sentiment à l’une des trois notes sur 5. Pour choisir le second, demandez-vous ce qu’Anne-Sophie voudra vérifier en voyant le premier. Adaptez au moins un filtre.

> **IMPORTANT:**
>
> Calculez les moyennes avant de découper les textes en mots. Sinon, une réponse de 40 mots pourrait peser dix fois plus qu’une réponse de quatre mots.

## Étape 5. Que proposez-vous à Anne-Sophie ?

Choisissez un module et appuyez votre recommandation sur un résultat que l’on peut retrouver dans le tableau de bord. Les commentaires et les notes sur 5 vont-ils dans le même sens ? Le nombre de réponses permet-il de vous prononcer ? Au module 9, par exemple, on ne dispose que de quatre questionnaires pour les deux sessions réunies.

Avant de passer au défi

Changez de session, choisissez un seul module, puis décochez tous les modules. Vérifiez que les graphiques et les effectifs suivent vos choix et que le tableau de bord vous indique quoi faire lorsque la sélection est vide.

Vous n’avez qu’une seule remise à faire. Poursuivez dans le même dépôt pour le [défi 10](../module_10/defi.llms.md). Vous y trouverez les consignes de remise et la [grille d’évaluation](../module_10/defi.llms.md#grille).
