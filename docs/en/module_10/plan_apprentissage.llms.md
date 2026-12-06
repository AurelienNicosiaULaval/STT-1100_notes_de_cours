# Module 10 - Learning plan

STT-1100 Introduction to Data Science

## Module objectives

At the end of this module, you should be able to:

- Clean and analyze textual data.
- Build a simple sentiment lexicon in French.
- Compare vocabulary and sentiment scores across the nine modules.
- Use TF-IDF to identify distinctive words.
- Create an interactive dashboard with `flexdashboard` and `shiny`.

## Readings

To prepare, start with `unnest_tokens()`, `bind_tf_idf()` and the `flexdashboard` template. Shiny resources, word clouds and customization options come after a first local dashboard works.

- [Text Mining with R](https://www.tidytextmining.com/) - Chapters 1 to 3 for tidy text format, sentiment analysis and TF-IDF.
- [tidytext documentation - `unnest_tokens()`](https://juliasilge.github.io/tidytext/reference/unnest_tokens.html)
- [tidytext documentation - `bind_tf_idf()`](https://juliasilge.github.io/tidytext/reference/bind_tf_idf.html)
- [flexdashboard documentation](https://rmarkdown.rstudio.com/flexdashboard/)
- [Using Shiny with flexdashboard](https://rstudio.github.io/flexdashboard/articles/shiny.html)
- [Posit - Shiny Basics](https://shiny.posit.co/r/getstarted/shiny-basics/lesson1/)

### Posit cheat sheets

- [String manipulation with stringr :: Cheatsheet](https://rstudio.github.io/cheatsheets/strings.pdf) Text preparation and cleaning before tokenization.

- [Data tidying with tidyr :: Cheatsheet](https://rstudio.github.io/cheatsheets/tidyr.pdf) Reshaping text outputs and dashboard tables.

- [Data transformation with dplyr :: Cheatsheet](https://rstudio.github.io/cheatsheets/data-transformation.pdf) Summaries, grouped calculations and score computation.

- [Data visualization with ggplot2 :: Cheat Sheet](https://rstudio.github.io/cheatsheets/data-visualization.pdf) Static charts to include in the dashboard.

- [rmarkdown :: Cheatsheet](https://rstudio.github.io/cheatsheets/rmarkdown.pdf) Useful reference points for R Markdown based dashboards.

- [Shiny for R :: Cheatsheet](https://rstudio.github.io/cheatsheets/shiny.pdf) Interactive components and basic reactive logic.

After the readings, complete the [module 10 formative mini-test](../module_10/mini_test.llms.md).

## Adventure

In [Adventure 10](../module_10/aventure.llms.md), help Anne-Sophie choose a module to revise next year. The nine module surveys from fall 2025 and fall 2026 contain 172 completed questionnaires.

Clone your individual private repository, open `aventure-10.Rproj` in RStudio and run `modele_dashboard.Rmd` with **Run Document**. The template loads `data/sentiments_cours.csv`. Keep comments in the private repository and use invented sentences if you ask an AI tool for help.

## Challenge 10 - Course survey dashboard

Continue in the same repository. Adapt the lexicon, compare vocabulary and the three ratings out of five across modules and explain what you would change. Add at least two charts, including one that relates sentiment to a rating, and adapt at least one filter.

[Challenge 10](../module_10/defi.llms.md) is an individual assignment worth **3%** of your final grade. Submit your work on GitHub by **Sunday, December 13, 2026 at 11:55 p.m.**, Québec time. The dashboard must run locally in RStudio.

## Consolidation Exercises

The exercises are independent from the adventure and the challenge. They use two real public Quebec extracts:

1.  `quebec_dataset_descriptions.csv` to practise tokenization, stopwords, lexical scoring and TF-IDF;
2.  `quebec_tourism_events.csv` to prepare a textual and numerical dashboard summary.

The series ends with two case studies: dataset-description review and a tourism-event summary.

Link to the exercises: [Consolidation Exercises](../module_10/exercices.llms.md)

## Evaluation grid

Check your work against the [100-point Challenge 10 rubric](../module_10/defi.llms.md#grille) before submitting.
