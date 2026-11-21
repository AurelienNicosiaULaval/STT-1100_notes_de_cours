# Adventure 8 - Open Data from Quebec

STT-1100 Introduction to Data Science

## Scenario

You work as an independent data science consultant. Unlike a salaried position, consulting work is organized around specific client mandates. You must be autonomous, rigorous and able to deliver effective, reusable and well-documented solutions.

Today, you are hired by Marie-Pier, research director at the Quebec Institute for Sustainable Data. She wants to explore the [Données Québec](https://www.donneesquebec.ca) portal to identify recent and relevant datasets. Your mission is to design a reliable scraping tool that extracts dataset titles, producers and categories, while respecting good technical and ethical practices.

> **NOTE:**
>
> Your contact: Marie-Pier
>
> She accompanies you throughout this adventure. She asks key questions, checks your results and helps you clarify your deliverables.

Character card

Your role Independent data science consultant

Main contact Marie-Pier

Organization and context Quebec Institute for Sustainable Data

Mission Create a robust, testable and respectful scraping tool

Data Two practice HTML pages in your individual repository

Deliverable `IDUL.R` with `scrape_page()`

### Adventure Objectives

- Understand the basics of web scraping with `rvest`.
- Create a function to extract metadata from a web page.
- Automate extraction over several pages.
- Summarize the producers and categories in five practice records.
- Evaluate the ethical and technical limits of automated collection.

> **NOTE:**
>
> - You read the structure of a web page as a data source.
> - You turn a manual extraction into a reusable function.
> - You test your function on two local pages to remain independent of portal changes.
> - You connect code to ethical limits: `robots.txt`, terms of use and server load.

## Open your individual repository

Open your assigned repository in RStudio. In the **Files** pane, check that `IDUL.R` and `tests/` appear at the same level. Keep the filename `IDUL.R`. If needed, install `rvest`, `purrr` and `dplyr` from the **Packages** pane.

Marie-Pier gives you two practice HTML files modelled on a catalogue. The first has two complete records. The second uses some English metadata labels and has missing fields. The exercise ZIP belongs to a separate consolidation activity.

## Before Scraping: Check the Context

Open the [Données Québec robots.txt file](https://www.donneesquebec.ca/robots.txt) in your browser. On November 21, 2026, it listed `Crawl-Delay: 10` and `Disallow: /recherche/dataset/*?`. The latter rule covers catalogue pagination links such as `/recherche/dataset/?page=2`.

**Marie-Pier asks** whether waiting ten seconds between requests would be enough to crawl these pages. Identify the rule that supports your answer. Run the class loop on the two local files. If the portal is unavailable, use the two dated directives above for the discussion.

## Understanding Web Scraping with `rvest`

In the RStudio **Console**, read the first page and count its result blocks.

``` r
page <- rvest::read_html("tests/fixture_donnees_quebec.html")
blocs <- rvest::html_elements(page, ".dataset-content")
length(blocs)
```

You should get **2**. Inspect the first record, find its title, then look for the lines describing its producer and category.

``` r
rvest::html_element(blocs[[1]], ".dataset-heading a") |>
  rvest::html_text2()
infos <- rvest::html_elements(blocs[[1]], ".dqc-org-cat") |>
  rvest::html_text2()
infos
```

`html_elements()` collects all matches. `html_element()` keeps one position per record, including when a title is missing. This keeps titles aligned with their producers.

## Guided Creation of the `scrape_page()` Function

Open **`IDUL.R`**. Add the following helper to the file. It selects the first line with the requested prefix, removes the prefix and returns `NA_character_` when the value is missing.

``` r
extraire_valeur <- function(textes, motif) {
  lignes <- grep(motif, textes, value = TRUE, ignore.case = TRUE)
  if (length(lignes) == 0) return(NA_character_)
  valeur <- trimws(sub(motif, "", lignes[1], ignore.case = TRUE))
  if (!nzchar(valeur)) return(NA_character_)
  valeur
}
```

Save `IDUL.R`, click **Source**, then run the following in the console. The first call should return `Ministere de l'Environnement`, as written in the file. The second should return `NA`.

``` r
extraire_valeur(infos, "^Organisation[[:space:]]*:[[:space:]]*")
extraire_valeur(character(), "^Organisation[[:space:]]*:[[:space:]]*")
```

In the skeleton, `lapply()` builds a list with the metadata text for each record. Then `map_chr()` calls your helper on each list element and keeps one character value per record. A missing field still has a position in the table.

Replace the starter `scrape_page()` in the same file with this skeleton. **Complete the category extraction yourself.** Check the four labels in the [challenge specification](../module_08/defi.llms.md). Keep multiple categories together in one cell.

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
    # Complete this step by adapting the pattern and calling extraire_valeur().
    NA_character_
  })

  data.frame(titre = titres, producteur = producteurs, categorie = categories)
}
```

Save the file. Restart R from the **Session** menu, keeping the project root as your working directory. Run these two lines in the **Console**. The test checks the two complete records, then the three records on the second page. It should fail until you complete the category extraction.

``` r
source("IDUL.R")
source("tests/test_scrape_page.R")
```

`Tests locaux reussis.` confirms both checks. The `source("IDUL.R")` command also makes your function available for the rest of the adventure in this fresh session.

## Manual Repetition, Then a `for` Loop

Marie-Pier asks you to process both files together. Compare them first. The calls should return **2** and **3** rows respectively.

``` r
fichiers <- c("tests/fixture_donnees_quebec.html", "tests/catalogue_page_2.html")
nrow(scrape_page(fichiers[1]))
nrow(scrape_page(fichiers[2]))
```

Only the file path changes in the loop. Label every record with its source so you can check what was read.

``` r
resultats <- data.frame()
for (fichier in fichiers) {
  extrait <- scrape_page(fichier)
  extrait$source <- basename(fichier)
  resultats <- dplyr::bind_rows(resultats, extrait)
}
```

Verify that both files contributed and that you have five rows in total.

``` r
table(resultats$source)
nrow(resultats)
```

## Exploration Guided by Marie-Pier

**Which producers appear in this small catalogue?** Count records by producer, including the missing value. Check your answer against the three records in the second file.

``` r
dplyr::count(resultats, producteur, sort = TRUE)
```

**Which categories occur most often?** One record may have two categories separated by a semicolon. Decide whether to count category combinations or mentions of each individual category. Explain the unit in your table and report the number of records missing a category. Limit your conclusions to these five practice records.

## Ethical Reflection

In your class notes, recommend a course of action to Marie-Pier. Identify one directive you read, explain what you would check in the terms of use before a live collection and explain the choice of local files for this demonstration. To extend the discussion, compare the guidance on two other sites, such as `bonjourquebec.com` and `ulaval.ca`.

## Challenge to Submit

[Challenge 8](../module_08/defi.llms.md) is **individual**. The exploration and discussion are class activities. For submission, keep `IDUL.R` at the root and retain the supplied files in `tests/`. **Commit** and **Push**, then verify that the latest `IDUL.R` is visible in your GitHub repository.

Completed work

- A function that reads one page and preserves missing fields.
- A passing test in a fresh R session.
- A loop over two files and a response to Marie-Pier based on the five records.
