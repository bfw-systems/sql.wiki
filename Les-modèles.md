Un modèle est une couche contenant, la majorité du temps, des "fonctions" qui ont la charge de "s'interfacer" avec les bases de données.

Pour résumer, c'est une classe dans laquelle sont mises les requêtes «select», «update», «insert», «delete» etc. Les requêtes ne doivent pas se trouver autre part que dans les modèles.

Sur BFW les modèles ne sont pas obligatoires mais ils sont fortement recommandés car ils permettent de séparer correctement chaque partie du code.

En effet, il arrive souvent que plusieurs pages fassent appel à une même requête. Les modèles permettent d'éviter les doublons de code et les problèmes de maintenabilité que cela entraine. Le principe des fonctions en gros. :)

De plus il s'agit aussi de tout réunir au même endroit et donc simplifier la recherche d'une requête dans un code.