L'installation se passe via composer.

Pour la récupération de composer et l'installation du framework, [voir la page installation sur le wiki du framework.](https://github.com/bulton-fr/bfw/wiki/Installation)

Telle qu'expliquer sur le wiki du framework dans [la partie installation d'un module.](https://github.com/bulton-fr/bfw/wiki/Installation-d'un-module)

Dans le composer json, ajouter la ligne `"bulton-fr/bfw-sql": "@stable"`.<br>
Par exemple : 
```json
{
    "require": {
        "bulton-fr/bfw": "@stable",
        "bulton-fr/bfw-sql": "@stable"
    }
}
```

Puis récupérer le module via composer :
```
php composer.phar install
```
Et via un utilitaire du framework BFW, créer le lien vers le module dans le dossier module du projet :
```
./vendor/bin/bfw_loadModules
```