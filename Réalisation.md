# Introduction : 

Codenvy permet la sauvegarde d'un environnement de travail sur le Cloud, ce qui rend ce dernier accessible depuis n'importe quelle plateforme disposant d'un navigateur Web : PC, Mac, Chromebook, tablette, smartphone, etc.

# Fonctionnalités : 

Les principales features de Codenvy ont pour but de fournir un conteneur basé sur des dockers afin d'affranchir le développeur des contraintes que représentent la mise en place et la maintenance d'un serveur d'application. Codenvy propose des environnements de runtime prédéfinis pour plus de trente langages de programmation dont Java, JavaScript, PHP, Python, Ruby, C++ ou Go.

Le développeur a donc accès à :

- un IDE similaire à celui de bureau, c'est-à-dire comprenant de nombreux raccourcis, une coloration syntaxique, l'autocomplétion, du code folding, un système de quickfix, etc. 
-un outil de versionnage de code (Git).
-des environnements de runtime.
-des outils de débogage.

Il est aussi possible de partager la configuration de son environnement de développement via l'envoi d'un lien vers une Factory, sorte de workspace temporaire. Chaque utilisateur garde alors une version de son projet, isolée des autres. Il est possible de rajouter des droits d'accès, des restrictions d'actions, un guide d'utilisateur concernant le build et les processus, des environnements de runtime par défaut ou la RAM recommandée pour le projet (intéressant dans le cas d'un compte non payant).

# Démonstration :

La première étape consiste en la création d'un compte sur Codenvy. Lors de la première authentification, un tutoriel clair explique le fonctionnement. À travers une application Web JEE,  
. On retrouve dès lors globalement les mêmes principes qu'Eclipse ou IntelliJ IDEA.

Tutoriel  prise en main  de codenvy 
 
Avant tout d'abord  il faut  creer un compte sur   codenvy   dans le site   suivant    https://codenvy.com/
Pour  ouvrir un nouveau projet faut commencer par faire  un import   du dossier de projet  en file system sur  codenvy .   

La Différence des ressources Codenvy et eclipse 


Choisir  comme  import  Local project  puis la fenetre  suivante  apparait 
























Ensuite  cliquer  sur import  pour  importer votre projet sous  codenvy ![](http://img4.hostingpics.net/pics/481336screen1.png)
Cliquer  sur l'onglet import 
![](http://img4.hostingpics.net/pics/283866screen2.png)
Choisir  comme  import  Local project  puis la fenetre  suivante  apparait
![](http://img4.hostingpics.net/pics/151677screen4.png)

Ensuite  cliquer  sur import  pour  importer votre projet sous  codenvy puis vous trouvez l'interface suivante
 
![](http://img15.hostingpics.net/pics/260866screen6.png)

Dans notre cas on a un projet Maven donc choisir "Openn as Maven project" car codenvy detecte certains type de projet par exemple Maven .
![](http://img15.hostingpics.net/pics/167133screen7.png) 

Puis voilà le projet importer avec la meme structure sur environnement locale  Eclipse dans notre cas

# La différence des ressources codenvy et eclipse 
La diffrence des fichiers ressources sous codenvy et eclipse fait que le projet impoter ne fonctionnera pas sans avoir changer l'enplacement des ressources.Sous eclipse les fichiers de configuration de Spring son detecter automatique une fois mis dans le package ou on fais appelle à ce fichier.Dans codenvy il faut le deplacer dans le dossier ressource du projet maven .Dans notre exmple deplacer les fichier "ApplicationContext.xml" dans le dossier resource du projet maven.  

![](http://img15.hostingpics.net/pics/113865screenRess.png)

# Environnement d'exécution 
  
Codenvy nous offre une liste d'environnement d'execution qui facilte au developpeur de bien pourvoir lancer l'exécution de leurs applications pour y accéder à gauche du fenetre de Codenvy on trouve les environnements 

![](http://img15.hostingpics.net/pics/251014screentomca.png)

Ensuite  selectionner un parmi les environnements  et faire un run sur l'icone vert 

![](http://img15.hostingpics.net/pics/553766screen9.png) 

puis aller en bas de la page dans le panneau runners pour démarrer  et arreter le serveur 
![](http://img15.hostingpics.net/pics/185189screen10.png)

Ensuite vous pouvez  demarrer ou arreter le serveur gace au deux icones vert pour demarrer ou rouge pour arreter

![](http://img15.hostingpics.net/pics/172341scren11.png)

Pour lancer l'execution de l'application faire un clique droit sur le projet  puis "run" 
![](http://img15.hostingpics.net/pics/829461screen12.png)

et voilà un lien pour accéder à l'application est généré en bas de  la fenetre du renner
 ![](http://img15.hostingpics.net/pics/839451screenlien.png) 

cliquer sur le lien pour faire un demo de l'pplication

![](http://img15.hostingpics.net/pics/420433screen14.png)

![](http://img15.hostingpics.net/pics/641979screenapppp.png)





 






 * [Retour Home](https://github.com/D2eveloppeur/Usinelogicielle/wiki)