Le module dispose d'un système permettant de générer des requêtes. Ainsi, un changement d'SGBD ne pose par exemple aucun souci.

Il faut savoir que la requête n'est jamais exécutée avant l'appel aux méthode `fetchRow` ou `fetchAll`.

# Select simple
Voici la requête que nous souhaitons générer
```sql
SELECT users.* FROM users WHERE login="$login"
```
```php
class Users extends Modeles
{
    protected $_name = 'users';

    public function getForLogin($login)
    {
        $requete  = $this->select()
                         ->from($this->_name)
                         ->where('login="'.$login.'");
        $resultat = $requete->fetchAll();

        if($resultat) {return $resultat;}
        return array();
    }
}
```
Cependant ce code possède une faille de sécurité. Si aucune vérification n'est faite en amont sur la valeur de `$login`, alors on s'expose à une possible injection sql.<br>
Il est possible d'éviter ça en passant via les requêtes préparé.
```php
class Users extends Modeles
{
    protected $_name = 'users';

    public function getForLogin($login)
    {
        $requete = $this->select()
                         ->from($this->_name)
                         ->where('login=:login', array(':login' => $login));
        $resultat = $requete->fetchAll();

        if($resultat) {return $resultat;}
        return array();
    }
}
```

Si la requête ne retourne aucun résultat, alors `$resultat` vaudra `false`.

# Sélection des champs à retourner
Le second paramètre de la méthode `from` permet de sélectionner les champs à retourner.<br>
S'il n'est pas présent, par défaut la valeur sera `*`. Il faut mettre une chaîne vide pour ne pas en sélectionner.<br>
La liste des champs à retourner est à mettre dans un tableau (array). Si vous souhaitez retourner qu'un seul champ, il n'est pas obligatoire d'utiliser le format array.

```sql
SELECT users.id FROM users WHERE login="$login"
```
```php
class Users extends Modeles
{
    protected $_name = 'users';

    public function getForLogin($login)
    {
        $requete = $this->select()
                         ->from($this->_name, 'id')
                         ->where('login=:login', array(':login' => $login));
        $resultat = $requete->fetchAll();

        if($resultat) {return $resultat;}
        return array();
    }
}
```

Pour plusieurs champs :
```sql
SELECT users.id, users.pwd FROM users WHERE login="$login"
```
```php
class Users extends Modeles
{
    protected $_name = 'users';

    public function getForLogin($login)
    {
        $requete = $this->select()
                         ->from($this->_name, array('id', 'pwd'))
                         ->where('login=:login', array(':login' => $login));
        $resultat = $requete->fetchAll();

        if($resultat) {return $resultat;}
        return array();
    }
}
```

# Utilisation des alias de nom
## Renommage de champs
Il est possible de renommer les champs retourné tel qu'on le ferait avec AS.
```sql
SELECT users.pwd AS password, mail FROM users WHERE login="$login"
```
```php
class Users extends Modeles
{
    protected $_name = 'users';

    public function getForLogin($login)
    {
        $requete = $this->select()
                         ->from($this->_name, array('password' => 'pwd', 'mail'))
                         ->where('login=:login', array(':login' => $login));
        $resultat = $requete->fetchAll();

        if($resultat) {return $resultat;}
        return array();
    }
}
```

## Renommage d'une table
```sql
SELECT users.pwd AS password, users.mail FROM users AS utilisateurs WHERE login="$login"
```
```php
class Users extends Modeles
{
    protected $_name = 'users';

    public function getForLogin($login)
    {
        $requete = $this->select()
                         ->from(
                             array('utilisateur' => $this->_name),
                             array('password' => 'pwd', 'mail')
                         )
                         ->where('login=:login', array(':login' => $login));
        $resultat = $requete->fetchAll();

        if($resultat) {return $resultat;}
        return array();
    }
}
```

## Clause WHERE
Tel qu'expliquer si dessus, il suffit d'appeler la méthode `where`, de préférence avec les requêtes préparé.<br>
Il est possible de réunir plusieurs clauses where en une seul, ou de l'appeler plusieurs fois.

```sql
SELECT users.id, users.pwd
FROM users
WHERE login="$login" AND actif=1
```
```php
class Users extends Modeles
{
    protected $_name = 'users';

    public function getForLogin($login)
    {
        $requete = $this->select()
                         ->from($this->_name, array('id', 'pwd'))
                         ->where('login=:login', array(':login' => $login))
                         ->where('actif=1');
        $resultat = $requete->fetchAll();

        if($resultat) {return $resultat;}
        return array();
    }
}
```
```php
class Users extends Modeles
{
    protected $_name = 'users';

    public function getForLogin($login)
    {
        $requete = $this->select()
                         ->from($this->_name, array('id', 'pwd'))
                         ->where('login=:login AND actif=1', array(':login' => $login));
        $resultat = $requete->fetchAll();

        if($resultat) {return $resultat;}
        return array();
    }
}
```

Les deux fonctionnes, mais le premier exemple est beaucoup plus lisible et la différence en terme de performance est négligeable.

# Les clauses LIMIT, ORDER BY et GROUP BY
Elles fonctionnent exactement pareil que la clause WHERE

sql `LIMIT` -> methode `limit()`<br>
sql `ORDER BY` -> methode `order()`<br>
sql `GROUP BY` -> methode `group()`

(voir l'exemple de order by pour l'utilisation de group by, c'est identique).

```sql
SELECT users.id, users.pwd
FROM users
WHERE login="$login" AND actif=1
ORDER BY id ASC LIMIT 1
```
```php
class Users extends Modeles
{
    protected $_name = 'users';

    public function getForLogin($login)
    {
        $requete = $this->select()
                         ->from($this->_name, array('id', 'pwd'))
                         ->where('login=:login', array(':login' => $login))
                         ->where('actif=1')
                         ->order('id ASC')
                         ->limit(1);
        $resultat = $requete->fetchAll();

        if($resultat) {return $resultat;}
        return array();
    }
}
```

Une précision sur la clause limit, pour faire un `LIMIT 0, 20` il est possible de directement mettre `0, 20` dans le premier paramètre, sinon il faut passer par un array, exemple:
```sql
SELECT users.id, users.pwd
FROM users
WHERE login="$login" AND actif=1
ORDER BY id ASC
LIMIT 0, 20
```
```php
class Users extends Modeles
{
    protected $_name = 'users';

    public function getForLogin($login)
    {
        $requete = $this->select()
                         ->from($this->_name, array('id', 'pwd'))
                         ->where('login=:login', array(':login' => $login))
                         ->where('actif=1')
                         ->order('id ASC')
                         ->limit(array(0, 20));
        $resultat = $requete->fetchAll();

        if($resultat) {return $resultat;}
        return array();
    }
}
```

# Les jointures
Pour les jointures, il y a l’arsenal `join`, `joinLeft` et `joinRight`.

Le premier paramètre est le nom de la table jointe et le second le contenu du `ON` permettant de faire le lien.<br>
L'utilisation du premier paramètre est identique à la méthode `from()` pour l'alias sur le nom de la table.
```sql
SELECT users.id, users.pwd, sessions.*
FROM users
INNER JOIN sessions ON sessions.idUser=users.id
WHERE login="$login"
```
```php
class Users extends Modeles
{
    protected $_name = 'users';

    public function getForLogin($login)
    {
        $requete = $this->select()
                         ->from($this->_name, array('id', 'pwd'))
                         ->join('sessions', 'sessions.idUser=users.id')
                         ->where('login=:login', array(':login' => $login));
        $resultat = $requete->fetchAll();

        if($resultat) {return $resultat;}
        return array();
    }
}
```

Pour sélectionner les champs à retourner de la table jointe, il s'agit du troisième paramètre à la fonction join.<br>
Pour les alias sur les champs, c'est identique à la méthode `from()`
```sql
SELECT users.id, users.pwd, sessions.idSession
FROM users
INNER JOIN sessions ON sessions.idUser=users.id
WHERE login="$login"
```
```php
class Users extends Modeles
{
    protected $_name = 'users';

    public function getForLogin($login)
    {
        $requete = $this->select()
                         ->from($this->_name, array('id', 'pwd'))
                         ->join('sessions', 'sessions.idUser=users.id', 'idSession')
                         ->where('login=:login', array(':login' => $login));
        $resultat = $requete->fetchAll();

        if($resultat) {return $resultat;}
        return array();
    }
}
```

Pour uniquement faire un `JOIN` et non un `INNER JOIN`, il s'agit aussi de la méthode `join()`. Ce sont la même chose.

Les deux autres méthode `joinLeft` et `joinRight` sont identique à `join` dans leurs utilisation.<br>
`joinLeft` permet de faire un `LEFT JOIN` dans la requête sql.<br>
`joinRight` permet de faire un `Right JOIN` dans la requête sql.

# Sous-requête

```sql
SELECT
    users.id,
    users.pwd,
    (
        SELECT COUNT(articles.idArticle)
        FROM articles
        WHERE article.idAuteur=users.id
    ) AS nbArticles
FROM users
WHERE login="$login"
```
```php
class Articles extends Modeles
{
    protected $_name = 'articles';

    public function SubQueryNbArticlesForUser()
    {
        return $this->select()
                    ->from($this->_name, 'COUNT(articles.idArticle)')
                    ->where('article.idAuteur=users.id');
    }
}

class Users extends Modeles
{
    protected $_name = 'users';

    public function getForLogin($login)
    {
        $Articles = new Articles;
        $subQuery = $Articles->SubQueryNbArticlesForUser();

        $requete = $this->select()
                         ->from($this->_name, array('id', 'pwd'))
                         ->subQuery($subQuery, 'nbArticles')
                         ->where('login=:login', array(':login' => $login));
        $resultat = $requete->fetchAll();

        if($resultat) {return $resultat;}
        return array();
    }
}
```

# Afficher la requête générer
Pour afficher la requête à un moment donné, il suffit d'appeler la méthode `assemble()`.
Lors de l'affichage, les valeurs pour les requête préparé ne sont pas résolu.

```php
class Users extends Modeles
{
    protected $_name = 'users';

    public function getForLogin($login)
    {
        $requete = $this->select()
                         ->from($this->_name, array('id', 'pwd'))
                         ->where('login=:login', array(':login' => $login));
        
        echo $requete->assemble; //Affichera "SELECT users.id, users.pwd FROM users WHERE login=:login"
        
        $resultat = $requete->fetchAll();

        if($resultat) {return $resultat;}
        return array();
    }
}
```

# Gestion des erreurs
Si une erreur survient durant l'exécution de la requête, une `Exception` est levé. Un try...catch permet donc de gérer ces cas là et de la différencier avec le cas où il n'y a aucun résultat.

```php
class Users extends Modeles
{
    protected $_name = 'users';

    public function getForLogin($login)
    {
        $requete = $this->select()
                         ->from($this->_name, array('id', 'pwd'))
                         ->where('login=:login', array(':login' => $login));
        
        try
        {
            $resultat = $requete->fetchAll();
        }
        catch(Exception $e)
        {
            echo '<pre>'.$e.'</pre><br/><br/>';
            return false;
        }
        
        if($res)
        {
            return $res;
        }
        elseif(!$res && $req->nb_result() === 0)
        {
            return array();
        }
        else
        {
            throw new Exception('Erreur durant la récupération des données.');
            return false;
        }
    }
}
```
<br><br>
Conseil : Créer une méthode dont le rôle sera de gérer les erreurs et de faire les fetchRow ou fetchAll sera plus simple pour d'éventuelles changement sur votre manière de retourner les erreurs.