# Défi 10 - Tableau de bord des sondages

STT-1100 • Introduction à la science des données

**Travail individuel · 3 % de la note finale**

Remettez votre travail dans votre dépôt GitHub privé au plus tard le **dimanche 13 décembre 2026 à 23 h 55**, heure de Québec. [Voir l’évaluation dans Brio](https://www.brioeducation.ca/sites/ptmndbs905/evaluations/ptmndbs905-ohpkqle196/a-propos)

## La question d’Anne-Sophie

> Si vous pouviez changer une chose dans le cours l’an prochain, que proposeriez-vous ? Qu’est-ce qui vous fait dire que ce changement serait utile ?

Reprenez le tableau de bord commencé dans [l’aventure 10](../module_10/aventure.llms.md). Anne-Sophie doit pouvoir y examiner les résultats d’un module, les comparer à ceux des autres modules et comprendre votre recommandation.

## Point de départ

Ouvrez `aventure-10.Rproj` dans votre dépôt individuel, puis `modele_dashboard.Rmd`. Cliquez sur **Run Document**. Le modèle lit déjà les 172 questionnaires anonymisés des automnes 2025 et 2026 dans `data/sentiments_cours.csv`. Le fichier `data/README.md` décrit les 13 questions.

Les graphiques fournis servent de point de départ. Les **deux graphiques à ajouter** sont ceux de l’étape 4 de l’aventure. Si vous les avez déjà créés, reprenez-les ici.

## Travail demandé

1.  **Préparez les commentaires.** Expliquez quels textes vous analysez et comment vous les découpez en mots. Vérifiez le traitement des cases vides, des apostrophes et des mots fréquents. Utilisez une phrase inventée pour illustrer un choix de nettoyage.
2.  **Adaptez le lexique français.** Ajoutez des mots pertinents pour le cours. Calculez le score de sentiment par module et expliquez une limite de votre méthode. Précisez combien de questionnaires contiennent au moins un mot du lexique.
3.  **Examinez le vocabulaire.** Utilisez le TF-IDF ou un nuage de mots. Que remarquez-vous en comparant les modules ? Expliquez ce que représente la taille des mots ou la longueur des barres.
4.  **Analysez les trois notes sur 5.** Comparez les moyennes par module pour la clarté du contenu (`clarte_contenu`), le réalisme des objectifs (`objectifs_realistes`) et la progression pendant l’aventure (`progression_aventure`). Chaque questionnaire doit compter une seule fois dans chaque moyenne.
5.  **Ajoutez au moins deux graphiques.** Dans l’un des deux, mettez en relation le score de sentiment et l’une des trois notes sur 5. Choisissez le second en fonction de votre question. Adaptez au moins un filtre interactif et vérifiez que les résultats affichés correspondent à la sélection.
6.  **Répondez à Anne-Sophie.** En quelques phrases, indiquez le module qui a retenu votre attention, le changement que vous proposez et les résultats qui motivent ce choix. Expliquez ce qui vous incite à la prudence.

La question sur la difficulté du défi (`difficulte_defi`) offre trois choix de réponse. Si vous l’utilisez, comparez les effectifs ou les proportions de chaque catégorie.

## Remise

Conservez le fichier de sondages dans votre dépôt privé. Présentez les résultats sous forme de tableaux, de graphiques ou de résumés, sans citer les commentaires. Pour demander de l’aide à un outil d’IA, utilisez des phrases inventées et suivez les [consignes du cours](../ia.llms.md).

Faites un **commit**, puis un **push** de `modele_dashboard.Rmd` et de `README.md` sur GitHub. Vérifiez ensuite les points suivants.

`modele_dashboard.Rmd` s’ouvre avec **Run Document** dans une nouvelle session R.

Les filtres fonctionnent quand vous choisissez une seule session, un seul module ou aucun module.

Le fichier `README.md` indique comment lancer votre tableau de bord et quels packages installer.

Vos dernières modifications figurent dans votre dépôt individuel avec les fichiers de départ.

Le tableau de bord doit fonctionner localement avec Shiny. Gardez-le privé. Aucun fichier HTML n’est demandé.

<a id="grille"></a>

## Grille d’évaluation

| Critère | Ce qui sera évalué | Points |
|:---|:---|---:|
| Nettoyage du texte | Le découpage en mots, les mots retirés et le traitement des valeurs manquantes sont justifiés. | 10 |
| Lexique et score de sentiment | Le lexique est adapté au cours. Le calcul par module, la couverture du lexique et ses limites sont expliqués. | 15 |
| TF-IDF ou nuage de mots | La représentation est lisible et la comparaison du vocabulaire est bien interprétée. | 15 |
| Variables numériques | Les moyennes des trois notes sur 5 sont exactes et les écarts entre modules sont commentés. | 15 |
| Visualisations | Les deux graphiques ajoutés sont lisibles et bien titrés. L’un relie le score de sentiment à une note sur 5. | 15 |
| Interactivité | Au moins un filtre a été adapté. Les graphiques et les effectifs suivent la sélection. | 15 |
| Personnalisation et interprétation | La présentation facilite la lecture. La recommandation s’appuie sur les résultats et tient compte des limites. | 10 |
| Accès au tableau de bord | Les consignes du `README.md` permettent de lancer le tableau de bord localement avec les données du dépôt privé. | 5 |
| **Total** |  | **100** |
