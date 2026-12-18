Concepts clés de Machine Learning

Réponses rapides

Régression logistique : utilise une fonction sigmoide pour transformer un score linéaire en probabilité entre 0 et 1, puis applique un seuil (0.5) pour classer

Arbre vs Random Forest vs Boosting : un arbre seul est simple mais surapprend ; Random Forest entraîne plusieurs arbres en parallèle pour réduire la variance ; le boosting entraîne des arbres à la suite où chacun corrige les erreurs du précédent

XGBoost vs CatBoost : XGBoost est rapide et flexible mais demande souvent un encodage manuel des variables catégorielles ; CatBoost les gère nativement avec des arbres symétriques et performe très bien par défaut

Marge et noyau (SVM) : la marge est l'espace maximal entre les classes pour mieux généraliser ; le noyau projette les données dans une dimension supérieure pour les séparer linéairement

Mise à l'échelle : indispensable pour les modèles basés sur la distance (KNN, K-means, SVM) ou la variance/gradient (ACP, régression logistique, MLP) afin qu'une grande variable ne domine pas les autres

Cluster vs Classe : une classe est connue à l'avance (supervisé, définie par les étiquettes) ; un cluster est découvert automatiquement par similarité sans étiquettes (non supervisé)

ACP : réduit la dimension en créant de nouveaux axes qui gardent un maximum de variance, sans chercher à regrouper les points ni à leur donner de groupe (ce n'est pas du clustering)