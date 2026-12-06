# Challenge 10 - Course survey dashboard

STT-1100 • Introduction to Data Science

**Individual assignment · 3% of your final grade**

Submit your work in your private GitHub repository by **Sunday, December 13, 2026 at 11:55 p.m.** Québec time. [View the assignment in Brio](https://www.brioeducation.ca/sites/ptmndbs905/evaluations/ptmndbs905-ohpkqle196/a-propos)

## Anne-Sophie’s question

> If you could change one thing about the course next year, what would you suggest? What makes you think it would help?

Build on the dashboard you started in [Adventure 10](../module_10/aventure.llms.md). Anne-Sophie should be able to explore a module, compare it with other modules and understand your recommendation.

## Getting started

Open `aventure-10.Rproj` in your individual repository, then open `modele_dashboard.Rmd`. Click **Run Document**. The template loads the 172 anonymized questionnaires from fall 2025 and fall 2026 in `data/sentiments_cours.csv`. The file `data/README.md` describes the 13 questions.

The **two additional charts** are the ones from Step 4 of the adventure. If you already created them, use them here.

## What to do

1.  **Prepare the comments.** Describe which texts you use and how you split them into words. Check how you handle blanks, apostrophes and common words. Illustrate one cleaning decision with an invented sentence.
2.  **Adapt the French lexicon.** Add words that fit the course. Compute a sentiment score for each module and explain one limitation of your method. Report how many questionnaires contain at least one match.
3.  **Explore the vocabulary.** Use TF-IDF or a word cloud. What do you notice across modules? Explain what the word sizes or bar lengths represent.
4.  **Analyze the three ratings out of five.** Compare module means for clarity (`clarte_contenu`), realistic objectives (`objectifs_realistes`) and progress during the adventure (`progression_aventure`). Each questionnaire should count once in each mean.
5.  **Add at least two charts.** Use one to relate the sentiment score to one of the three ratings. Choose the second based on your question. Adapt at least one interactive filter and check that the displayed results reflect the selection.
6.  **Answer Anne-Sophie.** In a few sentences, identify a module, suggest a change and explain which findings support it. What limits your confidence in that recommendation?

The question on challenge difficulty (`difficulte_defi`) has three possible answers. If you use this question, compare counts or proportions for each category.

## Submission

Keep the survey file in your private repository. Present aggregate results in tables, charts or summaries without quoting comments. If you use an AI tool for help, use invented sentences and follow the [course guidelines](../ia.llms.md).

**Commit** and **push** `modele_dashboard.Rmd` and `README.md` to GitHub. Then check the following.

`modele_dashboard.Rmd` runs with **Run Document** in a fresh R session.

The filters work when you select one session, one module or no modules.

`README.md` explains how to start the dashboard and which packages to install.

Your individual repository contains your latest changes and the original supporting files.

Run the dashboard locally with Shiny and keep it private. No HTML submission is required.

<a id="grille"></a>

## Grading rubric

| Criterion | What will be assessed | Points |
|:---|:---|---:|
| Text cleaning | You justify tokenization, word removal and how you handle missing values. | 10 |
| Lexicon and sentiment score | The lexicon fits the course. You explain the score by module, coverage and limitations. | 15 |
| TF-IDF or word cloud | The visualization is legible and you interpret the vocabulary comparison correctly. | 15 |
| Numerical variables | The three means are correct and you discuss differences across modules. | 15 |
| Charts | Your two new charts are legible and clearly titled. One relates sentiment to a rating out of five. | 15 |
| Interactivity | You adapt at least one filter. Charts and response counts reflect the selection. | 15 |
| Customization and interpretation | The layout is easy to read. Your recommendation follows from the results and acknowledges their limitations. | 10 |
| Access to the dashboard | The `README.md` instructions let the reader run the dashboard locally with the files in the private repository. | 5 |
| **Total** |  | **100** |
