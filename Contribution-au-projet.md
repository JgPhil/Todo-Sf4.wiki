# Contribution à [Todo List & Co](https://github.com/JgPhil/Todo-Sf4/)



Cette application est basée sur le frameword symfony 4.4 et est donc principalement écrite en PHP et Twig (template).  


Pour contribuer au projet, il est essentiel de savoir utiliser Git et le client GitHub (le projet étant hébergé sur Github).   
Pour en savoir plus sur Git, vous pouvez accéder à la [documentation officielle](https://git-scm.com/doc) ou à la [documentation proposée par GitHub](https://help.github.com/en/ github / using-git).  
Pour en savoir plus sur la plateforme d'hébergement GitHub la [documentation officielle](https://help.github.com/en)!   

Pour contribuer à ce projet, vous devez respecter les étapes suivantes:

# # 1 Consulter les issues déjà créés

Vous souhaitez contribuer au projet et avez définit sur quel axe vous allez travaillez?

Avant de créer une issue, veuillez vérifier que votre issue n'a pas déjà été soumis et/ou résolu.  
Pour ce faire, allez dans les [issues du projet](https://github.com/JgPhil/Todo-Sf4//issues) et supprimez les filtres par défaut pour afficher toutes les sorties.  
Vous n'avez rien trouvé concernant l'issue que vous souhaitez créer?  
En avant pour la suite!

# # 2 Créer une issue

[Créez une nouvelle issue](https://github.com/JgPhil/Todo-Sf4/issues/new).   
Assurez-vous de suivre ces quelques règles:  
- Catégoriser votre issue (bug, question, nouvelle fonctionnalité ...)  en utilisant les labels dans la sidebar.
- Soyez aussi précis et concis que possible dans la description de l'issue.  

# # 3 Cloner le projet

La troisième étape consiste à cloner notre projet sur votre espace de travail local en effectuant la commande suivante:  
`git clone https://github.com/JgPhil/Todo-Sf4`  
 
Puis suivez les étapes d' [Installation du projet](https://github.com/JgPhil/Todo-Sf4/blob/master/README.md).  

# # 4 Créer une branche

 Pour créer une branche, faites, à la racine du projet:   
` text git checkout -b <branch-name> git push -u origin <branch-name> `  

# # 5 Codez!

**!!! Veuillez noter que votre travail ne sera pas accepté s'il ne respecte pas les règles suivantes: **  
- Respectez les normes PSR-1, PSR-2, PSR-12 du langage PHP.  
Ces recommandations font partie des [normes de codage] (https://www.php-fig.org/) à respecter.   
- Respecter les [bonnes pratiques de Symfony 4.4](https://symfony.com/doc/4.4/best_practices.html)   
- Respecter la structure des fichiers mis en place ainsi que la logique de l'application.  
- Toute installation de bundle externe doit se faire avec **[Composer](https://getcomposer.org/)**  

# # 6 Architecture de fichier

- Vous respecterez l'architecture de symfony 4.4 pour vos fichiers PHP ( src\Controller ... )
- Vos vues devront etre dans un sous-dossier correspondant au controller associé à la route dans le dossier templates.
- Vos fichiers CSS, JS devront être dans fichiers indépendants des vues dans le dossier \public
 
# # 7 Exécutez les tests

Dernière chose avant de soumettre votre travail, veuillez vérifier que votre code ne casse pas notre application. Pour vérifier, exécutez PHPUnit:  
`./bin/phpunit`  
Si les tests vous montrent des erreurs, veuillez les corriger.  

# # 8 Soumettre une pull request

Pour pouvoir soumettre une pull request, assurez-vous d'avoir bien suivi l'étape 4 et d'avoir envoyé vos modifications locales à notre référentiel, via votre branche de développement.    
Ensuite, allez dans la section Pull Requests de notre projet et créez votre pull request.    
Pour plus d'informations sur la méthode, vous pouvez accéder au [lien suivant] (https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull- demandes)  