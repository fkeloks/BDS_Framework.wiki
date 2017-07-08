# Les contrôleurs

## Localisation

Les contrôleurs doivent être des classes, situées dans le dossier `app/controllers/`.  
Des sous-dossiers pour vos contrôleurs peuvent êtres crées mais il faudra :
- Modifier le namespace du contrôleur via un `namespace App\Controllers\SousDossier;`
- Spécifier le sous-dossier dans la configuration de la route (Routeur) :  
`'homePage'  => ['get', '/', 'SousDossier\homeController@index'],`

## Dépendance

Chaque contrôleur, peux (Et doit pour pas plupart des cas) hériter de la classe `\BDSCore\BaseController`.  
Cette classe implémente des fonctions utiles au développement de votre site

## Le "BaseController"

Cette classe doit être parente de tout vos contrôleurs. Cette classe vous propose un ensemble de classe qui vous seront utiles.

### render()
_Paramètre1_: Nom de la vue  
_Paramètre2_: Tableau contenant les variables à insérer dans la vue Twig  

Cette fonction permet de rendre une vue via le moteur de template Twig.  
Utilisation:
```php
$this->render('test.twig');
```

### redirect()
_Paramètre1_: Url ou nom de la route  

Cette fonction permet d'effectuer une redirection de l'utilisateur vers une autre page. Si en _Paramètre1_, le nom d'une route est reconnu, la redirection se fera vers la route spécifiée. Sinon, la redirection se fera à partir de l'url qui sera interprété comme une simple URL. (Rappel: Les noms des routes sont spécifiés dans [le fichier de configuration du router](https://github.com/fkeloks/BDS_Framework/wiki/Routage#d%C3%A9claration-dune-route)).

## Exemple

```php
<?php

namespace App\Controllers;

/**
 * Class homeController
 * @package App\Controllers
 */
class homeController extends \BDSCore\BaseController
{

    public function index() {
        $this->render('globals/default.twig');
    }

}
```