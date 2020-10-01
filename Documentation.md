# Documentation : comment fonctionne l'authentification des utilisateurs?

Cette documentation vous explique comment l'implémentation de l'authentification a été faite sur l'application. Elle va vous montrer quels fichiers il faut modifier et pourquoi. Elle vous expliquera aussi comment s'opère l'authentification au travers du composant Security de Symfony.

## Construction de l'entité User

La construction de l'entité "User" est la première étape à prendre en compte dans la création d'une authentification. L'entité User de Symfony définit la structure de notre utilisateur et contient les attributs (username, password, role etc...) qui seront utilisés dans le formulaire de connexion et dans les controllers.

On crée l'entité "User" en passant par le terminal et la console suivante :

```text
~ php bin/console make:entity
```

Néanmoins, l'entity User n'est pas une entité comme une autre, elle doit implémenter une interface : la UserInterface qui implémente certaines méthodes que le composant Security de Symfony utilise pour mettre en place le pare feu et le système d'authentification.  
Voici les méthodes à mettre en place obligatoirement :

```php

class User implements UserInterface
{
	// ...
}

interface UserInterface
{
    /**
     * Returns the roles granted to the user.
     *
     *     public function getRoles()
     *     {
     *         return ['ROLE_USER'];
     *     }
     *
     * Alternatively, the roles might be stored on a ``roles`` property,
     * and populated in any number of different ways when the user object
     * is created.
     *
     * @return (Role|string)[] The user roles
     */
    public function getRoles();

    /**
     * Returns the password used to authenticate the user.
     *
     * This should be the encoded password. On authentication, a plain-text
     * password will be salted, encoded, and then compared to this value.
     *
     * @return string The password
     */
    public function getPassword();

    /**
     * Returns the salt that was originally used to encode the password.
     *
     * This can return null if the password was not encoded using a salt.
     *
     * @return string|null The salt
     */
    public function getSalt();

    /**
     * Returns the username used to authenticate the user.
     *
     * @return string The username
     */
    public function getUsername();

    /**
     * Removes sensitive data from the user.
     *
     * This is important if, at any given point, sensitive information like
     * the plain-text password is stored on this object.
     */
    public function eraseCredentials();
}
```

## Configurer le composant Security de Symfony

Le fichier de configuration du composant security de Symfony se trouve dans le fichier ` config/security.yaml `. Il est divisé en plusieurs parties que nous allons détailler maintenant:  

### Security.yaml - Le provider

Le provider de Symfony permet de définir d'où viennent les utilisateurs de l'application. Il permet d'indiquer à Symfony l'objet User et la propriété utilisé pour l'authentification.

Il est donc nécessaire d'indiquer ces informations dans le fichier de configuration.  
Dans notre cas, ce sera la propriété ` username ` dans l'entité ` User `:

```text
providers:
	doctrine:
		entity:
			class: App:User
			property: username
```


Dans notre application nous avons choisi d'utiliser une entity Symfony pour implémenter l'authentification. Cela nous permet d'utiliser la structure de notre entity User et d'avoir une liaison directe avec la base de données. De cette manière, nous irons chercher les utilisateurs directement en base de données avec l'aide du composant Entity.

Il est aussi possible de choisir entre plusieurs options de configuration comme par exemple `users_in_memory` qui permet de rentrer les informations utilisateurs directement dans le fichier `security.yaml`.

Pour plus d'information concernant cette partie de la configuration, vous pouvez vous [rendre ici](https://symfony.com/doc/4.4/security.html#b-the-user-provider).

### Security.yaml - L'encoder

La partie encoder de la configuration du composant Security permet de configurer l'encodage des mots de passe de l'application.

```text
encoders:
	App\Entity\User: bcrypt
```

Nous devons ici déclarer quelle entité est concernée par l'authentification et la nommer en suivant son namespace Dans notre cas ce sera `App\Entity\User`. L'option `bcrypt` concerne le type d'encodage choisi pour crypter les mots de passe.


### Security.yaml - Le firewall

Le partie firewall consiste à définir les règles d'authentification utilisées sur l'application.   
La configuration du firewall permet de:  
- Restreindre les accès de l'application suivant des schémas.  
- Définir la marche à suivre en terme de méthodes de connexion et de déconnexion.

La première partie de la configuration du firewall permet de définir les sources de l'application ignorés par le pare feu de Symfony. Par exemple, nous ne voulons pas appliquer de vérification sur les assets de l'application. Par conséquent, nous allons écrire le code suivant :

```text
dev:
            pattern: ^/(_(profiler|wdt)|css|images|js)/
            security: false
```

Dans la partie `pattern`, nous déclarons grâce à une expression régulière qui cible les assets de l'application,que le pare-feu de Symfony  doit laisser l'accès aux ressources grâce  à la clé `security: false`.  
Il débloque aussi l'accès à tous les outils de développement utilisés par Symfony. Une fois en production (`APP_ENV=prod`), cette partie du firewall n'est plus prise en compte.

La partie `main` du firewall définit le comportement du pare-feu pour tous le site.

```text
 main:
            anonymous: ~
            pattern: ^/
            form_login:
                login_path: login
                check_path: login
                always_use_default_target_path:  true
                default_target_path:  /
            logout:
                path: logout
                target: login
            
```

La clé `anonymous` indique que le pare-feu est accessible et doit être activé quand nous ne sommes pas connectés (c'est à dire en mode "anonyme").

Le `pattern` à indiquer ici est beaucoup moins restrictif puisque l'on englobe toutes les routes / urls. On verra par la suite comment ne pas prendre en compte certaines urls dans le pare-feu via la clé `access_control`.

La 3ème clé de configuration de la partie `main` est le fournisseur d'authentification.  
 Il permet de configurer la route utilisé pour se connecter. Il existe plusieurs types de fournisseur d'authentification que vous pouvez [consulter ici](https://symfony.com/doc/4.4/security/auth_providers.html).

Dans notre application nous allons utiliser `form_login`, c'est à dire que nous allons utiliser un formulaire d'authentification pour se connecter. Nous devons définir les deux paramètres suivants:  
- Le chemin vers le formulaire `login_path: login`
- Le chemin de vérification du formulaire soumis: `check_path: login`

Au préalable, il faudra définir dans un controller la route `login` qui se chargera d'afficher le formulaire de connexion. De cette manière, on précise aussi au système de sécurité de Symfony que la route `login` est accessible même en étant non connecté.

Nous devons maintenant créer le fichier suivant :

-   [`App\Controller\SecurityController`](https://github.com/JgPhil/Todo-Sf4/blob/master/src/Controller/SecurityController.php) : permet d'afficher le formulaire de connexion  sur la route associé : `/login` et permettra aussi la soumission de ce dernier.

Le dernière clé de configuration de la partie `main` est la clé `logout` qui définit les règles de déconnexion lié au pare-feu Symfony.

```text
logout:
	path: logout
	target: homepage
```

On définit la route associée à la déconnexion de l'utilisateur, via la clé `path`. Il faudra donc ajouter dans le `UserController` une route pour la déconnexion .

On pourra définir aussi, si ca n'a pas été fait dans le controlleur, une clé `target` qui permet de rediriger l'utilisateur déconnecté vers une route spécifique. Nous avons choisi de rediriger vers la page d'accueil.

### Security.yaml - Access control

Grâce à cette partie du fichier security.yaml, nous allons pouvoir définir précisément quelles routes sont accessibles à quelles utilisateurs en fonction de leur rôl(ROLE_USER, ROLE_ADMIN...). Les paramètres à renseigner sont les suivants:

-   Un chemin d'accès à la page (route) : `path`
-   Le rôle minimum de l'utilisateur pour accéder à cette page

Pour l'exemple, voici l'`access_control` que nous avons mis en place pour l'application :

```text
access_control:
        - { path: ^/login, roles: IS_AUTHENTICATED_ANONYMOUSLY }
        - { path: ^/users, roles: IS_AUTHENTICATED_FULLY }
        - { path: ^/, roles: ROLE_USER }
      
    role_hierarchy:
        ROLE_ADMIN:       ROLE_USER
```

Vous voyez qu'il est aussi possible de renseigner un role anonyme `IS_AUTHENTICATED_ANONYMOUSLY` qui permet de donner l'accès anonymement (non connecté) à la route de connexion `login`.


La documentation du système d'authentification de l'application a été revu dans son ensemble.  

Si vous souhaitez revenir à la page d'accueil du wiki cliquez [ici](https://github.com/JgPhil/Todo-Sf4/wiki)