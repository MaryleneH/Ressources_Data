# Ressources_Data
Compilation des articles que je trouve intéressant


## Juin 2026 

- [I trained a transformer in an email](https://www.adamoshadjivasiliou.com/blog/transformer-in-email.html)
  - **Résumé — _I trained a transformer in an email_**

L’article présente une expérience technique amusante : faire fonctionner et entraîner un mini-transformer directement dans un email interactif. L’auteur utilise AMP for Email, en particulier `amp-bind`, pour stocker l’état du modèle, effectuer des calculs simples et mettre à jour les valeurs après chaque clic.

Le modèle est volontairement minuscule : petit vocabulaire, contexte très court, une seule tête d’attention, quelques dimensions pour les vecteurs Q/K/V, un petit MLP et des logits de sortie. Comme AMP ne permet ni boucles, ni Python, ni autodifférenciation, toutes les opérations sont écrites explicitement : embeddings, attention, approximation du softmax, calcul de la loss, gradients et mise à jour des poids.

L’intérêt principal de l’article est pédagogique : il montre concrètement les étapes internes d’un transformer et les contraintes nécessaires pour l’entraîner. En revanche, ce n’est pas une solution pratique : une passe d’entraînement demande 44 clics et une prédiction 18 clics. L’expérience démontre surtout qu’avec un état, des calculs élémentaires et beaucoup de contournements, on peut reproduire les principes d’un transformer même dans un environnement aussi limité qu’un email.

- [Data science is not AI, but it is its genesis and its new frontier](https://blog.probabl.ai/data-science-is-not-ai-but-it-is-its-genesis-and-its-new-frontier)
    - **Résumé — _Data science is not AI, but it is its genesis and its new frontier_**

L’article défend l’idée que la data science n’est pas équivalente à l’intelligence artificielle, mais qu’elle en constitue à la fois l’origine et une frontière essentielle. Pour Gaël Varoquaux, l’IA moderne repose sur des modèles statistiques capables de généraliser à partir de données imparfaites, ambiguës et souvent biaisées.

Le cœur de la data science n’est donc pas seulement le code ou l’ingénierie logicielle, mais le raisonnement statistique : comprendre ce que les données mesurent réellement, repérer les biais, évaluer l’incertitude, distinguer les erreurs évitables des erreurs irréductibles, et savoir si un modèle peut généraliser hors de son contexte d’entraînement.

L’article insiste aussi sur les limites des grands modèles d’IA : ils peuvent être globalement bien calibrés tout en étant très mauvais sur certains sous-groupes. La validation rigoureuse, la détection du data leakage, le choix des bonnes métriques, l’analyse des décalages de distribution et le raisonnement causal sont donc indispensables pour construire des systèmes fiables.

La thèse principale est que l’IA automatise à grande échelle, tandis que la data science permet de raisonner correctement à partir de données réelles, souvent incomplètes et biaisées. Pour produire des modèles utiles et robustes en production, la data science reste donc un socle indispensable et un champ de recherche central.

