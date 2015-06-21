Il s'agit du fichier `/configs/bfw-sql/config.php`

```php
//*** Base De Données ***
$bd_host     = ''; //Le serveur où est la base (ex: localhost)
$bd_name     = ''; //Nom de la Base de donnée
$bd_user     = ''; //Le nom d'utilisateur
$bd_pass     = ''; //Le mot de passe
$bd_type     = ''; //Le type de bdd (ex: mysql) (ex: pgsql)
$bd_prefix   = ''; //Préfix en début de table
$bd_observer = false; //Active ou non l'observeur retournant le EXPLAIN sur la requête. (erreur si requête préparé)
$bd_enabled  = false; //Active ou non la connexion sql
//*** Base De Données *** 
```

`$bd_host` : L'host du serveur, par exemple "localhost" ou son ip<br>
`$bd_name` : Le nom de la base de données<br>
`bd_user` : Le nom d'utilisateur avec lequel se connecter<br>
`bd_pass` : Le mot de passe correspondant au nom d'utilisateur. Laisser vide s'il n'en a pas.<br>
`bd_type` : Le type de serveur SGBD auquel se connecter.<br>
Par exemple `mysql` pour mysql ou mariadb, `pgsql` pour postgresql...<br>
La liste complète est présente dans [la doc PHP](http://php.net/manual/fr/pdo.drivers.php) (cherche "dsn" pour chaque pilotes).<br>
`bd_prefix` : Le prefix de vos tables sql. Si elles n'en ont pas, laissez vide.<br>
`bd_observer` : Permet ou non d'activer l'observateur de requête qui, lorsqu'il est actif, retourne les détails sur toutes les requêtes effectué via la commande mysql EXPLAIN.<br>
`bd_enabled` : Permet d'activer ou non le gestionnaire SGBD.