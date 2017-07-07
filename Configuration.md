# Configuration

Cette page concerne la configuration globale du framework.  
Les fichiers de configurations du framework sont situés dans le dossier config/. 
La configuration de BDS Framework se fait à l'aide de tableaux PHP.

## Modèle :

```php
<?php

return [

    'debugFile'      => false,
    'debugBar'       => true,
    'errorLogger'    => false,
    'showExceptions' => true,

    'timezone'       => 'Europe/Paris',
    'locale'         => 'fr',

    'twigViews'      => 'app/views',
    'twigCache'      => 'cache/twig',

    'db_driver'      => 'mysql',
    'db_host'        => 'localhost',
    'db_name'        => 'BDS_Framework',
    'db_username'    => 'root',
    'db_password'    => null,

];
```

### Debug

`debugFile`: [_boolean_]: Cette option est dépassée, elle disparaîtra du code du framework d'ici la prochaine mise à jour.

`debugBar`: [_boolean_]: Si _true_, un bouton sera présent en bas à droite de vos pages web, permettant d'accéder à un menu vertical d'accès rapide à certaines variables du framework. Par exemple, cette debugBar fait apparaître le temps de chargement de la page sur laquelle vous vous situez.

`errorLogger`: [_boolean_]: Si _true_, les exceptions levées sur votre site seront capturées et enregistrées sous forme de logs dans le fichier  `storage/logs/frameworkLogs.txt`.

`showExceptions`: [_boolean_]: Si _true_, les exceptions levées sur le site seront capturées et affichées sur la page des erreurs 500. Sinon, elles ne seront pas affichées.

### Temps et langue

`timezone`: [_string_]: Décalage horaire par défaut utilisé par certaines fonctions de date/heure.

`locale`: [_string_]: Informations de localisation. Ce paramètre doit être l'identifiant de la langue de votre site. Exemple: fr, en, de.

### Moteur de template

`twigViews`: [_string_]: Ce paramètre défini le chemin des vues pour faire fonctionner correctement le moteur de template Twig.

`twigCache`: [_string_]: Ce paramètre défini le chemin du cache des vues Twig.

### Base de données (Si MySql)

`db_driver`: [_string_]: Préfixe DSN désignant le pilote à utiliser pour la connexion à la base de données. (`mysql` ou `sqlite`)

`db_host`: [_string_]: L'hôte sur lequel le serveur de base de données se situe. (Ex: "localhost")

`db_name`: [_string_]: Le nom de la base de données.

`db_username`: [_string_]: Identifiant de connexion à la base de données.

`db_password`: [_string|null_]: Mot de passe de l'identifiant de connexion à la base de données.