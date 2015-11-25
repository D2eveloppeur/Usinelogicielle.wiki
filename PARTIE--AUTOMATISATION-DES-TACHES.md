

                      
                                     
                                    **# PRESENTATION  DE MAVEN**
                              

## **I-INTRODUCTION ** 
Dans le processus de developpment d'un projet en java il est parfois necessaire d'automatiser les taches de compilation et de la gestion des biliotèques compatiblent avec notre evironnement de developpement .
Maven est un outil open-source d'automatisation des taches de compilation destinés au projet java, fait pour supprimer le taches diffficles du processus de build. Maven utilise une approche déclarative, où la description du projet nous est fournie. En comparison avec Ant ,ant utilise une approche taches appelés des tragets chauqe tache est spécifique pour un processus de compilation . 
Cette approche nous permettra de réduire le temps necessaire pour ecrire et maintenir les scripts de build . 

## **II-Les mots clés de Maven**

Configuration:  Maven améliore la configuration des  projets en nous fournissant  des   archétypes  déjà  près à l'emploi .Un archétype est un modèle de projet Maven. Le plugin Maven archetype les utilise pour créer de nouveaux projets ayant une  structure déjà près à l'emploie  .
Gestion de dépendance : Maven  permet de gérer la   des projets dépendants de la  notre  et les appelle en cas de nécessité pour l'excution des taches.Permet    ainsi de compiler  les projets dépendants     
Repository   centrale  : Maven  peut  utiliser  des  dépendances locales dans   des fichiers   systèmes ou sur Maven  Centrale   qui sont  les   dépendences  de  l'entreprise sur internet ou  des    resssources  puliques   
Extensibilité (Plug ins ) :  Maven se  sert des  plug-ins pour offrir  plus de  fonctionalités voir  etre plus extensible pour  tout  type de  projet. Un  plug-ins est un  ensemble d'outils nous permmettant  d'éxécuter des  taches. 

**  III-Prise  en main  de  Maven**

A)Installation   console 
Pour  utiliser  Maven met  à disopition de  ses  utilisateurs un ensemble de commande    pour l'interface   ,maven offre un  ensemble de  commande  pour  les gestion  des  projets   java .
1. Telechargement et installation de  maven
1.1 Windows 
pour installer  maven  manuellement  il  faut  tout  d'abord   telecharger  Maven  sur  l'adresse  sur  le site  de  maven .Puis   l'extraire  et créer  un répertoire   M2_HOME qui pointe  vers  le dossier  de  Maven   puis    ajouter   M2_HOME/bin  dans le  varaibe  d'avironnement  .
1.2  Ubuntu
On peut  installer   maven  grace à l'interface  ligne commande  :
sudo     apt-get  install     Maven  
1.3   verification de l'installation
pour  vérifier  sous windows  ou Linux  que maven  est  bien installé  on tape  la commande  maven  -version  qui  affice  la version de  maven  installé  et donne dans notre  cas 













B)Installation   sous   IDE  eclipe (voir partie  exemple projet maven  )
IV-Cycle de vie  Maven2 
Maven2 offre un cycle de  vie pour les developpeurs incluant les notions de phases du build comme compile, test et deploy









Generate-sources  permet de générérer le code necessaire  pour le developpement d'application 
Compile                  compile  le code source du  projet 
Test-compile          permet  de compiler les tests unitaires du projet 
Test                         execute les  tests  generalement avec Junit 
Package                  permet de packager le code source , du projet    sous  format  (jar ,war,ect.. ) 
Integration-test     déploie le package dans un environnement de test d'intégration
Install                    installe les produits dans le  entrepot  local  pour être utilisé comme dépendance des autres projets sur votre machine locale.
Deploy                   permet de deployer le projet final  dans un environnement d'intégration ou de production 
V-Description et configuration  d'un  projet  maven  

le Modèle Objet Projet (appelé POM pour project object model)   est  le fichier de configuration  d'un projet Maven il permet de donner une description du projet concernant  le versionage  ,gestion de coofiguration et les dependances  ,les ressources de l'application et les tests .C'est un fichier XML  qui se trouve à  la base du racine d'un  projet  Maven . 














groupId       définit le nom  unique du groupe responsbale de la  creation du projet .
artifactId     représente le nom unique  du projet.
packaging    montre la methode  pour le packaging  war  , ear ou jar .          
version         représente la  verison du projet .

A)Les  dépedances sous Maven 2 
les dépendances  permettent  de spécifier  à Maven les bibliothèques dont nous avons  besoin, et Maven se charge de les charger pour faire l'operation de build  
exemple  pour utiliser  hibernate  dans votre un projet, on  aura simplement à ajouter une nouvelle 
dépendance à la section dependencies de votre pom.xml  :


/home/abdel/Desktop/mevecycle.png





Mise en place  de l'environnement de projet

 
