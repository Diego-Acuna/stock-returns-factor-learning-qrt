# Stock Market Returns Prediction via Factor Learning on the Stiefel Manifold (QRT Data Challenge)

Développement d'un modèle factoriel linéaire destiné à la prédiction des rendements futurs du marché boursier, dans le cadre du [Data Challenge organisé par QRT à l'École Normale Supérieure](https://challengedata.ens.fr/challenges/72). Le travail aborde la complexité inhérente aux séries temporelles financières en apprenant des facteurs latents à travers une projection non linéaire de l'espace des caractéristiques.

Formulation du problème d'apprentissage comme une optimisation sur la variété de Stiefel, garantissant l'orthonormalité stricte des vecteurs de caractéristiques. Cette contrainte géométrique permet d'améliorer la robustesse des prédictions et d'atténuer les problèmes de colinéarité. Implémentation des routines d'optimisation via la bibliothèque `Pymanopt`, couplée à `Autograd` pour le calcul exact et efficace des gradients de la fonction de coût personnalisée.

L'approche mathématique rigoureuse et l'architecture algorithmique ont permis d'atteindre la sixième place sur 185 participants, validant l'efficacité de l'optimisation sur variété pour l'extraction de signaux dans des environnements financiers hautement bruités.
