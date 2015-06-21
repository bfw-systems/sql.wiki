Il est tout à fait possible d'écrire directement une requête sans passer par le système de génération de requête.

Pour celui, il faut utiliser la méthode `query`.
La méthode `query` va directement retourner un objet [PDOStatement](http://php.net/manual/fr/class.pdostatement.php).

Exemple : 
```php
class MaTable extends Modeles
{
    protected $_name = 'maTable';

    public function getAll()
    {
        $requete  = $this->query('SELECT * FROM '.$this->_name);
        $resultat = $requete->fetchAll();

        if($resultat) {return $resultat;}
        return array();
    }
}
```