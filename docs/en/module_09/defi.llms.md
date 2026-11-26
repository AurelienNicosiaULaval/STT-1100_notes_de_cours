# Challenge 9 - Video Capsule

STT-1100 Introduction to Data Science

## Mission

In adventure 9, you built a simple predictive model and examined a fictitious dataset where admission rates vary across groups. The challenge is to communicate one analysis clearly in a video capsule.

Use the individual GitHub repository provided to you for this module.

## Topic Choice

Choose one option.

Option A: predictive model

- Present the `IMSE ~ SFR + Nbre_Eleves` model.
- Explain what the coefficients mean.
- Compare predicted and observed values for a few schools.
- Explain one important limit of the model, especially the rows where `Diffusion == "NON"`.

Option B: descriptive bias

- Present the `eleves_fictifs.csv` dataset.
- Compare admission rates by `Sexe`.
- Add at least one other variable, for example `Acces_ressources`, `Langue_maternelle` or `Niveau_socio_economique`.
- Explain why an observed difference must be interpreted carefully.

## Deliverable

Submit a video capsule of 180 seconds maximum.

In your individual repository, place your video in `video/` or add an accessible link in `LIEN_VIDEO.md`. In both cases, include a transcript or captions. Keep the supplied datasets in your repository.

## Expected Structure

Your capsule must include:

1.  a short context;
2.  a clear analysis question;
3.  a brief methodology;
4.  at least one visual result;
5.  a careful interpretation;
6.  a recommendation or an important limitation.

## Assessment Criteria

| Criterion | Expectation |
|----|----|
| Clarity | The question, data and main result are easy to understand. |
| Accuracy | Calculations or the model match the variables used. |
| Visualization | At least one graph or table supports the argument. |
| Caution | The capsule distinguishes an association, a prediction and a causal conclusion. |
| Ethics | Limits, missing values or possible biases are discussed. |
| Format and accessibility | The capsule lasts 180 seconds maximum, the link or file is accessible and a transcript or captions accompany the video. |

## Tips

- Prepare an outline before recording.
- Do not show too many results.
- Explain one important result instead of rushing through several results.
- Avoid saying that a model is right simply because it produces a prediction.
- End with a concrete and careful recommendation.

## Resources

- Mine Cetinkaya-Rundel and Johanna Hardin, 2024, Introduction to Modern Statistics, chapter 7: <https://openintrostat.github.io/ims/model-slr>
- Mine Cetinkaya-Rundel and Johanna Hardin, 2024, Introduction to Modern Statistics, chapter 8: <https://openintrostat.github.io/ims/model-mlr>
- R documentation for `lm()`: <https://stat.ethz.ch/R-manual/R-devel/library/stats/html/lm.html>
- R documentation for `predict.lm()`: <https://stat.ethz.ch/R-manual/R-devel/library/stats/html/predict.lm.html>
