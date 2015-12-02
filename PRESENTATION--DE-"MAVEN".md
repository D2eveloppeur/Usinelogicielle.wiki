                              
#INTRODUCTION  

Dans le processus de développement d'un projet en java il est parfois nécessaire d'automatiser les taches de compilation et de la gestion des bibliothèques compatiblent avec notre environnement de développement .
Maven est un outil open-source d'automatisation des taches de compilation destinés au projet java, fait pour supprimer le taches diffficles du processus de build. Il utilise une approche déclarative, où la description du projet nous est fournie. En comparison avec Ant ,ant utilise une approche taches appelés des tragets chaque tache est spécifique pour un processus de compilation . 
Cette approche nous permettra de réduire le temps necessaire pour ecrire et maintenir les scripts de build . 

#Les mots clés de Maven

**Configuration** :  Maven améliore la configuration des  projets en nous fournissant  des   archétypes  déjà  près à l'emploi .Un archétype est un modèle de projet Maven. Le plugin Maven archetype les utilise pour créer de nouveaux projets ayant une  structure déjà près à l'emploie.

**Gestion de dépendance** : Maven permet de gérer la des projets dépendants de la notre et les appelles en cas de nécessité pour l'éxecution des taches.Permet ainsi de compiler les projets dépendants.

**Repository centrale** : Maven  peut  utiliser  des  dépendances locales dans des fichiers systèmes ou sur Maven  Centrale qui sont les dépendences de l'entreprise sur internet ou des ressources  publiques.
  
**Extensibilité (Plug ins)** : Maven se sert des plug-ins pour offrir plus de fonctionnalités voir être plus extensible pour tout type de projet. 
Un plug-ins est un ensemble d'outils nous permettant d'exécuter des  taches. 

#Prise en main de Maven

###A)Installation console 

Pour utiliser Maven met à disposition de ses utilisateurs un ensemble de commande pour l'interface, maven offre un ensemble de commande pour les gestions des projets java.

**1-Téléchargement et installation de Maven** : 
### IDE Libre
* [Maven](https://maven.apache.org/)

**2-Windows** : pour installer Maven manuellement il faut tout d'abord télécharger Maven sur l'adresse sur le site de Maven.
Puis l'extraire et créer un répertoire "M2_HOME" qui pointe vers le dossier de Maven puis ajouter "M2_HOME/bin"  dans les variables  d'environnement.

**3-Ubuntu** : On peut installer Maven grace à l'interface ligne commande:
$sudo apt-get install Maven  

**4-vérification de l'installation**
Pour vérifier sous windows ou Linux que Maven est bien installé on tape  la commande "$maven  -version" qui  affiche la version de Maven installée et donne dans notre  cas 

###B)Installation sous IDE Eclipe (voir partie exemple projet Maven)

#Cycle de vie Maven2 

 Maven2 offre un cycle de  vie pour les développeurs incluant les notions de phases du build comme compile, test et deploy.

**Generate-sources** : permet de générer le code nécessaire pour le développement d'application 

**Compile** : compile le code source du  projet.

**Test-compile** : permet de compiler les tests unitaires du projet.
 
**Test** : exécute les tests généralement avec Junit. 

**Package** : permet de packager le code source, du projet sous format(jar ,war,ect.. ).

**Integration-test** : déploie le package dans un environnement de test d'intégration.

**Install** : installe les produits dans le entrepot local pour être utilisé comme dépendance des autres projets sur votre machine locale.

**Deploy** : permet de déployer le projet final dans un environnement d'intégration ou de production.
 
#Description et configuration  d'un  projet  maven  

le Modèle Objet Projet (appelé POM pour project object model) est le fichier de configuration  d'un projet Maven, il permet de donner une description du projet concernant le versionnage, gestion de configuration etles dépendances,les ressources de l'application et les tests. C'est un fichier XML qui se trouve à la base du racine d'un projet Maven. 

**groupId** : définit le nom  unique du groupe responsbale de la  creation du projet .

**artifactId** : représente le nom unique  du projet.

**packaging** : montre la méthode  pour le packaging war, ear ou jar.          

**version** : représente la  verison du projet .

#Les dépendances sous Maven 2 

Les dépendances permettent de spécifier à Maven les bibliothèques dont nous avons besoin, et Maven se charge de les charger pour faire l'opération de build. 
Exemple pour utiliser hibernate dans votre un projet, on aura simplement à ajouter une nouvelle dépendance à la section dependencies de votre pom.xml:

/home/abdel/Desktop/mevecycle.png

Mise en place  de l'environnement de projet

 * [Retour Home](https://github.com/D2eveloppeur/Usinelogicielle/wiki)