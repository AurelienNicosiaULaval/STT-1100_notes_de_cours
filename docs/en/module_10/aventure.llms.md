# Adventure 10 - Course surveys

STT-1100 • Introduction to Data Science

## Anne-Sophie’s question

You have been filling in surveys after each module. For the last adventure, you get to see what the responses can tell us about the course.

You are a business analyst at the Faculty of Science and Engineering at Université Laval. Anne-Sophie, the program director, is planning next year’s course.

> If we had time to revise just one module next year, where would you start? I’d like to know what worked well and what we could improve.

Character card

Your role Junior business analyst

Main contact Anne-Sophie

Organization and context Faculty of Science and Engineering, Université Laval

Mission Turn anonymized feedback into a useful dashboard

Data `data/sentiments_cours.csv`

Deliverable Individual dashboard to run in RStudio

## Open the dashboard

1.  Clone your individual private GitHub repository if you haven’t already. Open `aventure-10.Rproj` in RStudio from the cloned folder.
2.  Open `modele_dashboard.Rmd` and click **Run Document**. The repository’s `README.md` has the installation command if a package is missing.
3.  Leave all nine modules selected. You should see **172 responses**. Use the session filter to check the totals of 82 for fall 2025 and 90 for fall 2026.

The dashboard runs with `flexdashboard` and `shiny`. Keep the `.Rmd` format. You can also run `rmarkdown::run("modele_dashboard.Rmd")` in the project console.

> **NOTE:**
>
> The file `data/sentiments_cours.csv` contains anonymized comments from both groups. Show only aggregate results. Keep the file and the dashboard private and never paste survey comments into an AI tool.

## Read the surveys

In the `donnees` chunk, each row of `sondages` represents one completed questionnaire. A person may have answered several surveys. The questionnaire number (`id`) cannot be used to track a person across modules.

In `retroactions`, `commentaire` combines the seven written answers on each questionnaire and `semaine` is the module number. Use `sondages` to study a single question. See `data/README.md` for the full list of 13 questions.

| Question | Variable | Possible answers |
|:---|:---|:---|
| Was the content clear? | `clarte_contenu` | 1 to 5 |
| Were the objectives realistic and achievable? | `objectifs_realistes` | 1 to 5 |
| Did the adventure help you make progress? | `progression_aventure` | 1 to 5 |
| How difficult was the challenge? | `difficulte_defi` | Too easy, about right or too difficult |

Compare the proportions in each category to explore challenge difficulty. You can calculate a mean for each of the three ratings out of five.

## Step 1. Which words survive cleaning?

Click **Stop** in RStudio to stop the dashboard before using the R console. Try the following chunks in order in the R console. The invented French sentences let you trace each step. The dashboard already reads the survey file.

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

The [`unnest_tokens()`](https://juliasilge.github.io/tidytext/reference/unnest_tokens.html) function splits sentences into words and converts them to lowercase. First, split words at apostrophes so that “j’ai” and “j’ai” receive the same treatment. Then remove common words such as “le” and “de” using a list of French *stopwords*.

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

Look at the sentence that starts with “Pas facile” (“Not easy”). Did “pas” survive cleaning? How will this affect the score if the lexicon labels “facile” as positive?

## Step 2. How do we score sentiment?

A lexicon assigns a positive or negative label to a word. For each module, count occurrences of positive words and subtract the number of occurrences of negative words.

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
  labs(x = "Module", y = "Sentiment score") +
  theme_minimal()
```

[Sentiment scores for the three fictional modules. Module 2 has a negative score.](aventure.html)

The dashboard also reports how many questionnaires contain at least one word in the lexicon. This is the lexicon’s **coverage**. A score of zero means equal numbers of positive and negative matches. The table displays “n.d.” when the lexicon finds no matches.

> **TIP:**
>
> Add words to `lexique_fr` in the `texte` chunk. Run the dashboard again. Which modules change the most? Does your interpretation still hold once you check how many questionnaires the lexicon covers?
>
> When the class pools its work, share only the two lexicon columns, `word` and `sentiment`.

## Step 3. Which words set a module apart?

A word that occurs frequently in one module may be just as frequent in the others. Treat the words in each module as one document and compute **TF-IDF** to explore the difference.

- Term frequency (**TF**) is the proportion of words in the module that match the term.
- Inverse document frequency (**IDF**) gives less weight to words that occur in many modules. Words in every module receive zero weight.

TF-IDF is the product of the two. Compare the number of occurrences in `n` with the weight in `tf_idf`.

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
  labs(title = "Distinctive words in module 2", x = "TF-IDF", y = NULL) +
  theme_minimal()
```

[Eight words with the highest TF-IDF weights in the fictional second module.](aventure.html)

Restart the dashboard with **Run Document** and choose module 2 under **Module à examiner**. Uncheck the other modules. The ranking should stay the same. The dashboard computes TF-IDF across all modules in the selected session before filtering the display. What would happen if the calculation included just one document?

## Step 4. Design your charts

Return to `modele_dashboard.Rmd`. Use the `moyennes` chunk as a starting point for a new chart. Give each chunk a unique name. Inside `renderPlot()`, `bilan()` returns one row per selected module with its score, response count and three means.

For the challenge, add at least two charts to the template. Use one of them to compare the sentiment score with one of the three ratings out of five. To choose the second, consider what Anne-Sophie might want to check after seeing the first. Adapt at least one filter.

> **IMPORTANT:**
>
> Compute the means before splitting the text into words. Otherwise, a 40-word answer could carry ten times the weight of a four-word answer.

## Step 5. What would you recommend?

Choose one module and support your recommendation with a result that Anne-Sophie can find on the dashboard. Do the comments and ratings tell the same story? How much can you infer from the number of responses? Module 9, for example, has just four questionnaires across both sessions.

Before starting the challenge

Switch sessions, select one module and then clear the selection. Check that the charts and counts update and that the dashboard tells you what to do when no modules are selected.

There is only one submission. Continue in the same repository for [Challenge 10](../module_10/defi.llms.md). The challenge page includes submission instructions and the [grading rubric](../module_10/defi.llms.md#grille).
