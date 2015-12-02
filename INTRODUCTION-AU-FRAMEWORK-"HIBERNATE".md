#Definition

Hibernate est un outil ORM (ObjectRelational Mapping) open source pour Java. 
Il facilite la correspondance entre des données stockées dans des objets et une base de données relationnelle.
Les données sont décrites dans des fichiers de configuration  XML. 

#fonctionnalités de base

Recherche et enregistre les données associées à un objet dans une base de données  Détecte quand un objet a été modifié et l’enregistre en optimisant les accès à la base.

#Avantages 

Hibernate évite l’écriture de code répétitif, inintéressant et source d’erreurs difficiles à déceler.Le gain de 30 à 40 % du nombre de lignes de certains projets.Ce framework améliore la portabilité du code pour des changements de SGBD.
Le développeur pense en termes d’objet et pas en termes de lignes de tables .
Sans l'utilisation d'un outil comme hibernate le développeur peut hésiter à concevoir un modèle objet « fin » afin d’éviter du codage complexe pour la persistance. Le refactoring du schéma de la base de données ou du modèle objet est facilité.

#Inconvénients

Un type d’applications ne bénéficie pas de l’utilisation d’un outil ORM comme hibernate : celles qui modifient un grand nombre de lignes pour chaque update ou qui ne comportent essentiellement que des requêtes select de type « group by » .
En effet, en ce cas la manipulation d’un grand nombre d’objets nuit aux performances, par exemple les applications OLAP (online analytical processing), le data mining.

* [Retour Home](https://github.com/D2eveloppeur/Usinelogicielle/wiki)