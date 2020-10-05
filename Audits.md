# Audit de qualité du code & performance de l'application

Dans cette partie de la documentation, nous allons lister la démarche d'amélioration de qualité et de performance de l'application. 
 
Les outils utilisés:  

- Codacy & CodeClimate: Pour vérifiez le style, la sécurité, la duplication et la complexité du code.  
- PHPUnit: Création de tests unitaires et fonctionnels, ainsi que génération d'un rapport de couverture de tests.  
- Une lecture de code.  

## Montée de version de Symfony  

La première étape dans l’amélioration de l'application a été  de faire un upgrade du framework vers la version LTS la plus récente soit la version 4.4.  
En effet, la version 3.1 n'étant plus mise à jour par les équipes de SensioLabs, le code possédait des probables failles de sécurité.  
Il  aurait été possible de faire un upgrade 'mineur' vers la version 3.4 mais cette dernière sera également bientôt obsolète.  
![Symfony 3.4_release_status](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/SF_3.4_release_status.png) 

## Analyse qualité  

Les analyses [Codacy](https://app.codacy.com/manual/JgPhil/Todo-Sf4/dashboard?branch=master) et [CodeClimate](https://codeclimate.com/github/JgPhil/Todo-Sf4) n'ont pas révélés de problèmes majeurs sur le code de l'application. Les deux outils ont attribués une note de 'A' sur la qualité de code.   
Les éléments suivants ont été ignorés lors des analyses:  
- le dossier `/config`  
- le dossier `/public`  
-  le dossier `/migrations`  

## PHPUnit

Concernant PHPUnit, le [rapport de couverture](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/todolist_tests_coverage.png) comptabilise  35 tests pour un total de 63 assertions. Ce qui équivaut à un pourcentage de couverture de code de plus de 86%.


## Lecture de code  

Une lecture de code a fait remonter les points à améliorer suivants:  
- Ajouter des commentaires dans le code.  
- Ajouter les méthodes HTTP dans les annotations des routes.  
- Utiliser l'injection de dépendances plutôt que les appels du container de services.  
- Création des formulaires avec le composant Forms de Symfony.  
- Utilisation du même fichier pour les formulaires de création et de modification, avec des changements en fonction de la route appelée.  

## Test manuel de l'application  

Le test de l'application fait remonter les points suivants:  

- Le bouton pour "Consulter la liste des tâches à effectuer" ne fonctionne pas.  
- Il n'y a pas de liens dans la barre de navigation.  
- Le lien du logo ne fonctionne pas.  
- Il y a une erreur de chargement de Jquery.  


## Test de performance

Les tests de performance de l'application ont été réalisés à l'aide de l'outil blackfire.
Voici la liste des différentes routes testées avec les résultats:  
![routes testées avec blackfire ](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/blackfire_routes_list.png)  
La page de blackfire avec les différents profils:  
![routes testées avec blackfire 1](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/todolist_performance1.png)  
![routes testées avec blackfire 2](https://github.com/JgPhil/Todo-Sf4/blob/master/public/img/todolist_performance2.png)  














