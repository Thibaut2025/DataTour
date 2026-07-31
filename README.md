# Credit scoring, DataTour 2025

Le problème posé au DataTour 2025 : à partir des informations d'un client, estimer la probabilité qu'il rembourse son prêt.

J'ai passé le plus clair du temps sur les données plutôt que sur le modèle. Beaucoup de valeurs manquantes, et quelques variables client qui ne servaient pas à grand-chose telles quelles mais devenaient utiles une fois recombinées. Le modèle final est un LightGBM, validé en cross-validation et évalué à l'AUC, puisque ce qui compte ici est de bien séparer les bons des mauvais payeurs plutôt que de coller à un seuil fixé d'avance.

Ce travail a terminé 3e au plan national.

Python, LightGBM, scikit-learn, pandas.
