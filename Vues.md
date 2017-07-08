# Les vues

## Moteur de template

BDS Framework utilise le moteur de template `Twig`, pour sa simplicité d'utilisation et sa syntaxe claire.  
Documentation de Twig directement sur leurs site internet : https://twig.sensiolabs.org/doc/2.x/

## Localisation des vues

Les vues sont par défaut situées dans le dossier `app/views`. Ce chemin peux être changé via le fichier de configuration du framework. (**Déconseillé**)

## Fonctions spéciales du framework

Afin d'améliorer le développement d'un site sous BDS Framework, quelques fonctions ont été ajoutées au moteur de templates Twig. Ces fonctions sont :

### assets()
_Paramètre1_: Nom du fichier  

Cette fonction permet de générer le lien d'un fichier se trouvant dans le dossier `public/`. Cette fonction est très utile par exemple pour vos fichiers CSS.  
Exemple:
```html
<link rel="stylesheet" href="{{ assets('css/app.css') }}" type="text/css">
<!-- L'exemple ci dessus produira: -->
<link rel="stylesheet" href="http://bdsframework/public/css/app.css" type="text/css">
```

### path()
_Paramètre1_: Nom d'une route configurée dans le router 

La fonction `path()` permet de générer le lien d'accès à une route de votre site. Le _Paramètre1_ doit être le nom de la route issue du [fichier de configuration du router](https://github.com/fkeloks/BDS_Framework/wiki/Routage#d%C3%A9claration-dune-route). Si aucun nom de route n'est reconnu, la fonction retournera une chaîne de caractère vide ''  
Exemple:
```html
<a href="{{ path('homePage') }}">Go to homePage</a>
<!-- L'exemple ci dessus produira: -->
<a href="/">Go to homePage</a>
```

### getLocale()

Cette fonction permet de retourner dans une vue la langue configurée dans [le fichier de configuration du framework](https://github.com/fkeloks/BDS_Framework/wiki/Configuration#temps-et-langue)  
Exemple:
```html
<html lang="{{ getLocale() }}">
<!-- L'exemple ci dessus produira: -->
<html lang="fr">
```

## Vues des erreurs

Par défaut, le framework personnalise les erreurs `400, 403, 404, 500, 503, 504`.  
Ces erreurs personnalisées sont situées dans le dossier `app/views/errors`.  

Vous avez l'entière permission de modifier ces fichiers à votre guise.