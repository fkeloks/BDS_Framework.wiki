# Le routage

Le routage fait référence à la définition de points finaux d’application (URI) et à la façon dont ils répondent aux demandes client.  

Dans cette version du framework, le routage se réalise à partir de la librairie externe Bramus/router disponible à l’adresse https://github.com/bramus/router.

## Configuration du routeur

Les fichiers de configurations du framework sont situés dans le dossier config/.  
La configuration de BDS Framework se fait à l'aide de tableaux PHP.

Exemple:
```php
<?php

return [

    'routerConfig' => [
        'controllersNamespace' => 'App\Controllers',
        'viewError404'         => 'errors/error404.twig'
    ],

    'routes' => [
        'homePage'  => ['get', '/', 'homeController@index'],
        'helloPage' => ['get', '/hello/(\w+)', 'helloController@index'],
        'testPage'  => ['get', '/test', 'testController@index'],
    ]

];
```

`routerConfig`: Tableau représentant la configuration globale du routeur.  
`routes`: Tableau représentant la configuration spécifique des routes.

`controllersNamespace`: Correspond au namespace des contrôleurs.  
`viewError404`: Correspond au chemin de la vue utilisée pas le rendu des erreurs 404 (Pages non trouvées)

### Déclaration d'une route

Modèle :
```php
['homePage'  => ['get', '/', 'homeController@index'],
```
`homePage`: Nom de la route, utilisé pour accéder à cette route depuis les vues, contrôleurs et modèles.  

`get`: Méthode de la route. Méthodes disponibles : get, post, delete, options, patch.  

`/`: Chemin d'accès à la route spécifiée. / désigne la page d'accueil de votre site.  

`homeController@index`: Désignation du contrôleur appelé lors le l'accès à la page spécifiée. Le signe @ délimite le nom du contrôleur (Dans la partie gauche du signe @. "homeController") du nom de la fonction à appeler (Partie droite du signe. "index"). Lors de l'appel au contrôleur, le namespace spécifié dans la configuration globale du routeur est ajouté au nom de la classe.

La déclaration d'une route doit impérativement être un tableau, respectant la même forme que l'exemple exposé ci-dessus.

### Variables contenues dans l'url

Dans la configuration des routes, vous avez la possibilité de spécifier à l'aide d'une expression régulière une variable attendue pas le contrôleur. Une fois cette variable capturée, elle sera transmise au contrôleur, en paramètre de la fonction spécifiée. SI la variable ne correspond pas à l'expression régulière, la route ne sera pas prise en compte et pourra donc rendre une erreur 404 (Page non trouvée)

Extrait de la documentation du router originel, exemples d'expressions :
- `\d+` = Un ou plusieurs chiffres (0-9)
- `\w+` = Un un plusieurs mots (a-z 0-9 _)
- `[a-z0-9_-]+` = Un ou plusieurs mots pouvant contenir des chiffres et des tirets (-)
- `.*` = Tout caractère (En incluant le /)
- `[^/]+` = Tout caractère mais contenant un /, ou plus d'un.