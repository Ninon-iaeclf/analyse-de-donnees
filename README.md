# Chef de projet marketing digital ou chef de produit marketing ?

Site : https://ninon-iaeclf.github.io/analyse-de-donnees/

Étude comparative de deux métiers du marketing, offre par offre, à partir des annonces
France Travail en CDI et CDD : contrat, salaire, expérience demandée, compétences, lieu du poste et type d'employeur, et des tests
statistiques du cours d'analyse de données (chi² et V de Cramer pour les parts, test t de Welch et
d de Cohen pour les nombres, seuil de 5 %).

## D'où viennent les chiffres

Ce dépôt ne contient que la page (`index.html`). Les données viennent du dépôt
[Ninon-iaeclf/metier](https://github.com/Ninon-iaeclf/metier) :

- une Action GitHub y collecte chaque jour les offres France Travail ;
- le script `scripts/comparer.py` y refait les tests et écrit `data/comparaison.json` ;
- cette page lit ce fichier à chaque visite : elle est donc à jour sans rien faire ici.

M1 Marketing-Vente, IAE Clermont Auvergne.
