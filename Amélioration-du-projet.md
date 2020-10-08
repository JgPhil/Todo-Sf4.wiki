# Amélioration du projet


Des améliorations ont été apportées au projet initial.

## Correction d'anomalies



### Montée de version majeure de Symfony

La première anomalie que nous avons corrigé est l’obsolescence du framework Symfony .
Lors de l'initialisation de l'application, nous étions en version 3.1. qui n'est plus maintenue, en terme de mises à jour, comme nous pouvons le voir sur la capture suivante montrant la roadmap Symfony.

![Image de la Roadmap Symfony](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/Symfony-Roadmap.png)  



Nous n'avons pas souhaité rester sur une version 3.4 LTS(Long Time Support) , car sa date fin de maintenance arrive également à grands pas.  

 
![Symfony 3.4_release_status](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/SF_3.4_release_status.png)  



Nous avons donc décidé d'effectuer une montée de version majeure de Symfony pour passer de la version 3.1 à 4.4, soit la version LTS la plus récente. Nous n'avons pas voulu passer sur Symfony 5 car cette version n'est pas encore LTS et peut donc contenir des bugs.



### Une tâche doit être rattachée à un utilisateur

Initialement, lors de la création d'une tâche, cette dernière n'était pas rattachée à l'utilisateur qui l'a créée.  
Voici la table 'task' avant modification:

![task-table-before](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/task-table-before.png)  


Nous avons donc modifié le code pour introduire une relation "ManyToOne" entre les tâches et les utilisateurs.  
Pour réaliser cela il a fallu modifier l'entité [Task](https://github.com/JgPhil/Todo-Sf4/blob/master/src/Entity/Task.php) pour introduire cette nouvelle relation. De cette manière, chaque tâche est relié à un utilisateur avec la clé étrangère 'user_id'.  

![task-table-user-relation](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/task-table-user-relation.png)    


Par défaut, il n'y avait pas de gestion des rôles pour les utilisateurs.

![user-table-before](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/user-table-before.png)    


Pour corriger cela, nous avons également modifié l'entité 'user' en y ajoutant un champ 'role'.  
Nous profitons de cette migration pour créer un utilisateur 'anonym'.  

![migration3](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/migration3.png)    

Voici le résultat:  

![user-table](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/user-table.png)    


Cet utilisateur anonyme va récupérer toutes les tâches existantes.  

![task-table-anonym-binded](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/task-table-anonym-binded.png)   

 

Note: Lors de la modification d'une tâche, il n'est pas possible de changer l'utilisateur qui a initialement créé la tâche.

### Ajout / edition Utilisateur : choix d'un role admin / user


Dorénavant, lors de la création d'un utilisateur, le formulaire dédié propose le choix entre les rôles administrateur et utilisateur.  
A l'édition d'un utilisateur, il est aussi possible de changer le rôle de ce dernier.  

![role-form](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/role-form.png)



## Nouvelles fonctionnalités

Pour améliorer l'application existante, nous avons aussi mis en place de nouvelles fonctionnalités.

### Gestion des autorisations par rapport aux rôles

Nous avons restreint l'accès à la page de gestion des utilisateurs aux utilisateurs ayant le rôle administrateur. 
Tous les autres utilisateurs tentant d'accéder à ce type de page seront redirigés vers la page d'accueil avec un message d'erreur.  

![no-access](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/no-access.png)


Les modifications ont été réalisées côté backend mais aussi côté frontend avec la suppression du menu utilisateurs dans la navbar pour les utilisateurs non concernés.  

![navbar-user](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/navbar-user.png)


Nous avons aussi restreint la modification et la suppression des tâches aux les utilisateurs qui les ont créées ou aux administrateurs.  
Un utilisateur tentant de modifier ou de supprimer une tâche qu'il n'a pas créée se verra redirigé vers la liste des tâches avec un message d'erreur.  

![not-authorized](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/not-authorized.png)


Les modifications ont été réalisées côté backend mais aussi côté frontend avec la suppression des bouton modifier et supprimer sur les tâches non modifiables.  

![cards-btns](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/cards-btns.png)



### Implémentation de tests automatisés

Nous avons aussi implémenté les tests automatisés (unitaires et fonctionnels) nous permettant de s'assurer que l'application fonctionne correctement.

Nous utilisons PHPUnit pour effectuer les tests unitaires et fonctionnels. Le [rapport de couverture](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/todolist_tests_coverage.png) du code nous indique que le taux de couverture est supérieur à 86%. Nous avons testé principalement les entités et les controlleurs, où sont situées en général toutes les fonctionnalités critiques de l'application.

Enfin, nous avons mis en place des fixtures pour générer des données "neuves" pour l'application avant de lancer les tests.

### Amélioration du code

-  Voici les [audits de performance réalisés](https://github.com/JgPhil/Todo-Sf4/wiki/Audits).

- Grâce à la montée de version, nous pouvons profiter de l'autowiring permis par Symfony depuis la version 4 et qui permet une injection des bundles simplifié et performante.

- Enfin, dans l'optique d'améliorer un peu plus l'application, nous avons rajouté une documentation au niveau du code en suivant les réglementations et les standards de la [PHPDoc](https://github.com/php-fig/fig-standards/blob/master/proposed/phpdoc.md).

## Design

- Nous avons apporté des modifications mineures sur le design de l'application pour améliorer l'expérience utilisateur.

### Formulaires

- Nous avons défini un `form_themes` dans le fichier [twig.yaml](https://github.com/JgPhil/Todo-Sf4/blob/master/config/packages/twig.yaml) qui nous permet d'utiliser la librairie bootstrap pour générer le style des formulaires.

### Vue liste des tâches

- La design des cartes dans la vue liste des tâches a été amélioré.  
- Des informations ont été rajoutées: date et auteur.  
- Le contenu de la tâche est tronqué à 30 caractères.  
- Deux boutons ont été rajoutés : Modifier et supprimer avec des icônes explicites.  

### Vue Détail d'une tâche

- Dorénavant, lorsqu'on clique sur le titre d'une tâche, nous sommes redirigés vers la page de détail de cette dernière.
Dans cette vue, nous pouvons lire tout le contenu de cette tâche, les deux boutons permettent d'accéder à la modification et suppression de la tâche, si l'utilisateur y est autorisé.



## Ce qui peut être mis en place

Nous avons pensé à quelques améliorations que nous pourrions mettre en place par la suite :



### Le design

Il serait judicieux de repenser le design complet du site pour améliorer l'expérience utilisateur.

### Fonctionnalité d'enregistrement utilisateur

Actuellement, seuls les administrateurs ont la possibilité de créer de nouveaux utilisateurs de l'application.
Il est évident que pour qu'une application est un intérêt commercial, il doit être possible de s'inscrire et de se connecter.
Dans cette optique, il serait nécessaire d'implémenter, toute la partie backend d'inscription avec validation par email, ainsi qu'une partie frontend avec le formulaire nécessaires.

### Fonctionnalités Suppression logique.

Actuellement, lors de l'utilisation de la fonctionnalité de suppression d'une tâche, celle-ci est est effacée de façon définitive, physique.  
Il pourrait être plus intéressant de modifier ce comportement en mettant en place une suppression logique, en ajoutant par exemple un champ "visible" ou "deleted" sur l'entité "task" ayant pour type de donnée un datetime.  
### Fonctionnalité sous-tâches

L'implémentation d'une fonctionnalité "sous-tâches" permettrait de créer des tâches plus complètes et mieux organisées, en découpant des objectifs complexes en plusieurs segments. Coté front-end, cela pourrait également s'intégrer à une jauge d'avancement en % par exemple.

### Fonctionnalité Rappels /Notifications

L'intérêt de cette implémentation serait évidemment de pouvoir être notifié par l'application d'un état d'une tâche suivant certains paramètres.

### Fonctionnalité Images

Cette fonctionnalité pourrait s'effectuer en créant une entité 'image' une relation avec la table 'task'.

### Intégration continue

L'intégration continue simplifie le "pont" qu'il y a entre environnement de développement et environnement de production. 
Grâce à des outils (travis yml, gitlab ci...) et de bonnes configurations, il est simple d'implémenter de nouvelles fonctionnalités en environnement de développement pour ensuite les passer simplement en production sans pour autant rendre le site inaccessible aux visiteurs.

### Outils SensioLabs

Pour surveiller encore un peu mieux notre application, il est possible d'utiliser les outils proposés par SensioLabs (payants) et notamment Symfony Insight qui exécute des controles quotidiens et continus du développement de l'application.

Utiliser ce type d'outil permet de réduire sur le long terme la dette technique d'une application et de rendre la détection d'erreurs potentielles beaucoup plus efficace.


Pour revenir au menu principal du wiki, cliquez [ici](https://github.com/JgPhil/Todo-Sf4/wiki)