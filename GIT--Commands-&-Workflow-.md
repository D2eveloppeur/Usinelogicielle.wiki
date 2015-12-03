**# Logiciel de gestion de Version :**

Il existe deux types principaux de logiciels de gestion de versions :
•	Les logiciels centralisés : un serveur conserve les anciennes versions des fichiers et les développeurs s’y connectent pour prendre connaissance des fichiers qui ont été modifiés par d’autres personnes et pour y envoyer leurs modifications (par exemple : CVS, SVN..).
•	Les logiciels distribués : il n’y a pas de serveur, chacun possède l’historique de l’évolution de chacun des fichiers. Les développeurs se transmettent directement entre eux les modifications, à la façon du peer-to-peer. (par exemple : Bazaar, Git..).

Voici une liste comparative intéressante des différents logiciels de gestion de version :
http://www.smashingmagazine.com/2008/09/the-top-7-open-source-version-control-systems/
Nous allons  nous concentrer dans cette partie sur le logiciel Git :

**# GIT**

Une petite description des points importants de Git :
- Git est très rapide ;
- Git sait travailler par branches (versions parallèles d’un même projet) de façon très flexible ;
- Git est à l’origine prévu pour Linux. Il existe des versions pour Windows mais pas vraiment d’interface graphique simplifiée. Il est donc à réserver aux développeurs ayant un minimum d’expérience et travaillant de préférence sous Linux.



**## 1	Commandes Git :**


GIT INIT : créer un nouveau dépôt (repository)

GIT CLONE : créez une copie de votre dépôt local ou distant

GIT ADD : Ajouter dans l’index les différents changements. 

GIT COMMIT : Valider les différents changements.

GIT PUSH : Envoyer les changements à votre dépôt distant

GIT PULL : pour mettre à jour votre dépôt local vers les dernières validations

GIT CHECKOUT : Retourner à la branche souhaitée

GIT STATUS : Vérifier l’état des fichiers dans le dépôt de travail.

GIT BRANCH : Créer et effacer des branches

GIT LOG : Afficher les derniers commit. 
 
GIT TAG : Créer des tags pour les releases de programmes

GIT REMOTE : Lister/Ajouter/Supprimer un dépôt distant 

GIT FETCH : Importer des informations sur les dépôts distants

GIT REVERT : Annuler proprement le dernier commit.

GIT MERGE : pour fusionner une autre branche avec la branche active.

GIT REBASE : Intégrer les modifications d’une branche dans une autre branche tout en 

changeant la base de travail. Permet donc de réécrire votre historique de commits pour 

éviter que des commits indésirables apparaissent dans l’historique (correction d’une 

faute par exemple).


**## 2	Git Workflow :**

Un workflow c'est surtout la définition de comment on va travailler en collaboration avec notre outil de gestion de sources et avec les autres personnes. Quelles sont donc les règles, mais surtout dans quel but. 
Les objectifs pour mettre en œuvre un workflow sont :

**### -	Avoir un historique lisible :**

L'objectif est vraiment de pouvoir naviguer facilement dans l'historique, essentiellement pour y rechercher la cause d'un mauvais comportement qui n'aurait pas été mis en évidence par les tests automatisés.
La première solution à mettre en place c'est de limiter au maximum les commits “sans valeur”. La solution c’est d'interdir les pull/merge de synchronisation.
La deuxième chose c'est d'éviter au maximum les croisements de branches. La solution passe  par l'utilisation systématique de rebase avant d'intégrer les changements.
But : Ceci doit permettre de ne pas avoir de commits inutiles et donc de pouvoir lire facilement l’historique.

**### - Pouvoir désactiver une fonctionnalité causant un problème :**

Il faut alors pouvoir visualiser très rapidement la fonctionnalité et l'ensemble de ses  
modifications. La solution est donc d'avoir tant que possible un unique commit pour chaque intégration de fonctionnalité. Si cela est fait, on peut annuler facilement par la réalisation d'un commit inversé. Vous pouvez utiliser directement la commande git revert pour le faire.
    A ce moment de décision, vous avez deux choix :
•	Soit de faire des merges systématiquement
•	Soit de faire des merges avec fusion de tous les commits en un seul.

****### -	Avoir le détail de chaque fonctionnalité :****
               Pour pouvoir débugger plus facilement mais aussi simplement relire et comprendre 
               les modifications, il est intéressant de garder présentes les étapes de développement.
               Dans ce cas la bonne pratique, avant de réaliser la fusion, est de nettoyer l'historique  
               de la branche. Le but est d'améliorer les messages, fusionner certains commits entre 
               eux voir même les réordonner ou les supprimer.

Voici les différents Workflow existants :

**2.1	## Le workflow centralisé**

Il s’agit de la manière la plus basique d’utiliser Git, utilisée en découvrant l’outil. Son fonctionnement est simple, résistant aux problèmes, il se répare vite mais laisse entre contrepartie un Master potentiellement instable.


**2.2	## Les branches par fonctionnalités**

Ce workflow est très proche du workflow centralisé, mais il introduit une notion importante : le Master doit rester stable en toute circonstance. Le développement s’effectue dans des branches qui sont créées au début de chaque nouvelle fonctionnalité. Le merge d’une fonctionnalité dans le Master n’a lieu que lorsqu’elle est finalisée et qu’elle a été testée.
Ce workflow offre donc la possibilité de se passer des modifications entre développeurs sans les déployer en production, ou de travailler à plusieurs en parallèle sans être parasité par des évolutions inachevées.


**2.3	## Gitflow**


Ce workflow rajoute au précédent un dédoublement du Master en Master (est la branche où tout est stable) /Develop (est la branche sur laquelle s’effectue le développement proprement dit) ce sont les branches principales pour ce workflow, et puis il y en a d’autres branches secondaires comme  feature (part de develop et se merge dans develop) et release (part de develop et se merge dans master et develop) et ceci selon la complexité souhaitée.

Ce workflow induit la notion de version sur le Master : des fonctionnalités sont regroupées avant un merge dans Release puis dans Master. La branche Develop devient le lieu d’intégration des fonctionnalités.
Pour plus d’informations veuillez consulter le lien suivant : 
http://www.nicoespeon.com/fr/2013/08/quel-git-workflow-pour-mon-projet/#le_gitflow

**2.4	## Le workflow par clonage**

Ce dernier workflow peut être utilisé en partant d’un des deux précédents workflows : les branches de fonctionnalités sont simplement remplacées par des dépôts privés clonés par les développeurs. Le but est uniquement de restreindre les droits des contributeurs au projet (lecture seule sur le dépôt central) qui est administré par un mainteneur.
Dans ce modèle, les fonctionnalités sont signalées par des merge-requests sur une interface où le responsable de maintenance (mainteneur) peut faire une revue de code.

En guise de conclusion :

• Choisir un workflow n’est pas chose évidente : tout dépend de la manière dont vous devez livrer votre projet ainsi que du niveau de confiance que vous avez en vos contributeurs.
• Les workflows centralisés ou de branches par fonctionnalités sont bien adaptés au travail d’une équipe de développement à taille humaine. Les workflows type Gitflow ou par clonage (forking) sont adaptés au travail contraint par la livraison de versions stables, ou dans un contexte où des développeurs qui ne se connaissent pas doivent pouvoir coopérer.


