Un modèle est une classe qui hérite de la classe «Modeles».

La classe «Modeles» se charge elle-même de l'héritage avec les classes «Sql» et de récupérer la connexion vers la base de donnée qui a été ouverte.

Elle dispose d'un attribut dans lequel est mis le nom de la table. Il n'est pas obligatoire de l'utiliser mais c'est recommandé pour simplifier les modifications de nom de table (ne pas devoir modifier toutes les requêtes d'un modèle).

Par habitude, chaque classe correspond à une seule table.

Exemple : 
```php
<?php
class MaTable extends Modeles
{
    protected $_name = 'maTable';

    public function getAll()
    {
        $requete  = $this->select()->from($this->_name);
        $resultat = $requete->fetchAll();

        if($resultat) {return $resultat;}
        return array();
    }
}
```
<br><br>
Conseil : Créer une class héritant de `Modeles` contenant toutes les méthodes communes à tous vos modèles (par exemple getAll() qui est générique) et faite hériter à vos modèles la class en question.

Exemple
```php
class GeneriqueModele extends Modeles
{
    public function getAll()
    {
        $requete  = $this->select()->from($this->_name);
        $resultat = $requete->fetchAll();

        if($resultat) {return $resultat;}
        return array();
    }
}

class MaTable extends GeneriqueModele
{
    protected $_name = 'maTable';
}
```
Ainsi il sera toujours possible de faire un `getAll` sur l'instance de `MaTable`, mais aussi de tous les autres modèles. Et une correction sur `getAll` affectera tous vos modèles directement.