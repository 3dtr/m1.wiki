Conseils sur vos projets

# Nomenclature
## C# Coding Standards and Naming Conventions

| Object Name               | Notation   | Length | Plural | Prefix | Suffix | Abbreviation | Char Mask          | Underscores |
|:--------------------------|:-----------|-------:|:-------|:-------|:-------|:-------------|:-------------------|:------------|
| Namespace name            | PascalCase |    128 | Yes    | Yes    | No     | No           | [A-z][0-9]         | No          |
| Class name                | PascalCase |    128 | No     | No     | Yes    | No           | [A-z][0-9]         | No          |
| Constructor name          | PascalCase |    128 | No     | No     | Yes    | No           | [A-z][0-9]         | No          |
| Method name               | PascalCase |    128 | Yes    | No     | No     | No           | [A-z][0-9]         | No          |
| Method arguments          | camelCase  |    128 | Yes    | No     | No     | Yes          | [A-z][0-9]         | No          |
| Local variables           | camelCase  |     50 | Yes    | No     | No     | Yes          | [A-z][0-9]         | No          |
| Constants name            | PascalCase |     50 | No     | No     | No     | No           | [A-z][0-9]         | No          |
| Field name                | camelCase  |     50 | Yes    | No     | No     | Yes          | [A-z][0-9]         | Yes         |
| Properties name           | PascalCase |     50 | Yes    | No     | No     | Yes          | [A-z][0-9]         | No          |
| Delegate name             | PascalCase |    128 | No     | No     | Yes    | Yes          | [A-z]              | No          |
| Enum type name            | PascalCase |    128 | Yes    | No     | No     | No           | [A-z]              | No          |

## Variables
### Notation
Écriture en **camelCase**<br>
La première lettre de chaque mot qui compose le nom sont en majuscule, à l'exception de la toute première.<br>
_ex. isDone, hasPlayerEntered, isGameOver, playerName, munitionType_

### Taille de nom
La règle générale est qu'au **plus étendu est l'usage d'une variable, au plus longue/descriptive elle doit être**.<br>
L'idée étant que je dois bien comprendre ce qu'elle contient peut importe ou je la croise !

Donc: **Interdiction d'utiliser des variable à 1 lettre**,<br>
sauf pour:<br>
* des variables internes à des boucles, ex. `for(int i=0; i<playerCount; i++)` ou on utilise souvent `i` plutôt que `index`<br>
* des conventions de nommage, ex. le x d'un Vecteur

L'idée est qu'en lisant le nom de votre variable, **je dois comprendre ce qu'elle contient**.<br>
la variable x, peut être:<br>
* une position sur l'axe x
* une rotation autour de l'axe x
* simplement une variable inconnue x
* ou peut-être que tous les 3 selon la ou je suis dans le code x)

Je ne sais pas, donc je ne peux pas comprendre le code si je ne tombe pas juste sur la ligne qui attribue une valeur à `x`.
l'exception a cette règle est bien sûr si `x` est une variable d'un type ou on comprend son usage;
ex. `position.x` => aucun doute sur ce que le `x` signifie dans le cadre d'un `Vector3`

### Ne pas utiliser d'abréviations<br>
à l'exception de certaines qui font partie d'un usage courant (en développement, en anglais/français ou le domaine pour lequel vous développez).<br>
ex. de cas acceptés globalement: id (identifiant), img (image), ftp, uri, url, xml, voir nb(number/count, si combiné avec un autre mot: nbPlayers, même si playerCount est préféré),<br>
ex. spécifiques à Unity: tf (Transform), rb (Rigidbody), go (GameObject, à utiliser avec parcimonie)

### Spécifique aux booléens
Les variables de type booléen doivent être nommées pour établir le fait, et ne pas être un verbe.
utiliser `isGameOver` plutôt que `gameOver`
utiliser `isFinished` plutôt que `finished` ou `finish` 

- Pour l'utilisation de booléen dans une condition il est inutile de faire des `== false` ou `== true`<br>
`if(isGameOver==true)`<br>
devrait s'écrire<br>
`if(isGameOver)`<br><br>
`if(IsGameOver()==false)`<br>
devrait s'écrire<br>
`if(!IsGameOver()) ` --> le point d'exclamation inverse la valeur du booléen, il mets donc un NOT devant notre variable

si vos variables et méthodes sont bien nommés, c'est tout simplement plus logique à la lecture et désencombre votre code.

## Méthodes
### Notation
Écriture en **PascalCase**<br>
La première lettre de chaque mot qui compose le nom, sont en majuscule<br>
_ex. SetScore, GetPlayerName, ApplyDamages_

Utilisez **exclusivement des verbes**

### Avec type de retour
- Les méthodes qui retournent un booléen doivent poser la **question**.<br>
ex. `IsGameOver()` ou `IsFinished()` -> comme vous pouvez le remarquer le nom est souvent identique à celui qu'on donnerait à une variable.

- Une méthode ne peut pas poser une question (et donc retourner une valeur) et être un ordre (effectuer une modification)<br>
Le nom de la méthode doit refléter cette différence. Ne pas avoir une méthode qui semble poser une question, mais en fait exécute un ordre ou fait les 2.

- Une méthode s'appelant `GetXXXX` retourne toujours une valeur, elle ne peut donc pas avoir de type de retour `void`.
- Une méthode s'appelant `SetXXXX` peut exceptionnellement retourner une valeur, à savoir:<br>un booléen pour indiquer que l'opération est réussie.
```csharp
private bool ApplyDamages(int damageAmount)
{
    bool succeeded = false;
    ...//si j'arrive à appliquer les dommages, je mets succeeded à true<br>
    ...//ça permet à la méthode qui appelle ApplyDamages de savoir si les dégâts ont bien pu être infligés
    return succeeded;
}
```


# Remarques générales
## GetComponent
Effectuer un GetComponent n'est pas anodin, il requiert de parcourir tous les composants sur l'objet et vérifier si un peu correspondre.
- Évitez de faire un `GetComponent` et tout de suite appeler une méthode ou variable dessus. <br>
ex.<br>
```csharp
GetComponent<RigidBody>().velocity = Vector3.zero;
```
Préférez sauvegarder dans une variable locale, vérifier que le résultat n'est pas `null` et puis faire ces opérations.<br>
En effet, on ne sait jamais qu'on croise un objet qui n'aurait pas ce composant... ce qui nous donnerait un `NullReferenceException` ou `UnAssignedReferenceException`<br>
Dans les faits, une variable est déjà crée par le compilateur pour stocker le composant retourné, donc autant l'exploiter.
```csharp
Rigidbody rb = GetComponent<RigidBody>();
if(rb!=null)
   rb.velocity = Vector3.zero;
```


- Ne pas multiplier les `GetComponent` identiques. Voir le point précédent; cette action vous évitera déjà de base, de faire des `GetComponent` identiques consécutifs. C'est comparable a devoir prendre 3 objets dans un tiroir, mais de à chaque fois ouvrir et fermer le tiroir pour chaque objet. Vous en conviendrez que c'est de la perte de temps pour rien.
```csharp
//MAUVAIS EXEMPLE
velocityX = GetComponent<RigidBody>().velocity.x;
isKinematic = GetComponent<RigidBody>().isKinematic;
```
```csharp
//BON EXEMPLE
Rigidbody rb = GetComponent<RigidBody>();
if(rb!=null)
{
   velocityX = rb.velocity.x;
   isKinematic = rb.isKinematic;
}
```

## .transform
- Si vous prévoyez de plusieurs fois utiliser le `.transform` pour un même objet, faites le 1x et stockez le dans une variable pour utiliser par le suite cette variable. Derrière `.transform` se cache en fait `.GetComponent<Transform>()` ! (Voir point précédent)

## Tags
- Plutôt utiliser les tags que la vérification des noms, c'est plus optimisé. Et pour cette vérification, plutot utiliser `.CompareTag("monTag")` que un `.tag ==`

## Concept de la Boite Noir
En développement l'idée est qu'une classe soit une boite noir avec accessibilité limité aux seuls actions disponible depuis pour un tiers.
Mais la mise en œuvre de ces actions ou la gestion des données, ne doit pas paraitre pour l'utilisateur.
Il est donc préférable d'avoir une méthode `GetPlayerCount()` que d'aller lire une variable `playerCount`.
La logique derrière cette idée, est que aujourd'hui `GetPlayerCount()` prendrait cette forme

```csharp
public int GetPlayerCount()
{
    return playerCount;
}
```

Mais qu'on peut imaginer que demain, on décide de revoir le code et ne plus utiliser cette variable.
Cette méthode pourrait ainsi devenir

```csharp
public int GetPlayerCount()
{
 return currentPlayers.Count;
}
```
`currentPlayers` étant la liste des players connectés.

Ainsi, avec `GetPlayerCount()`, même si on change la façon dont on obtient l'information, cela ne change rien pour le code externe à la classe.

- Mettre en privé toutes les variables n'ayant pas besoin d'être accessibles par un autre script/une autre classe.
Pour rendre une variable privé visible dans l'éditeur, précédez le de `[SerializeField]`
ex.
```csharp
[SerializeField]
private bool isGameOver;
```
L'idéal étant de n'avoir aucune variable public.

- Ne pas avoir une classe qui modifie les variables d'une autre classe.
Préférez passer par une méthode public de la classe, qui elle modifiera sa variable interne.
Cela vous offrira un meilleur contrôle de qui modifie des variables et rejoint l'idée de la boite noir, où une classe externe ne devrait pas voir la tambouille interne d'une autre classe.

## Incrustations
- Conseil: (mais c'est un sujet controversé) si vous avez une condition qui englobe tout le contenu de votre méthode ex:
```csharp
void ShowScores()
{
 if(isGameOver)
 {
  ...
 }
}
```
préférez refactoriser ainsi:
```csharp
void ShowScores()
{
 if(!isGameOver)
  return;
 ...
}
```
Cela évitera d'avoir tout votre code emboité dans un niveau d'accolades supplémentaires.

## Cache

- Ne pas enchainer les recherches (GetChild, GetComponent, Find), et surtout pas dans une Update.
Préférez faire les opérations de façon unique dans un `Start()` et stocker les références dans des variables.
Puis les utiliser dans l'`Update`.

- Tout calcul ou référence (voir point précédent) qu'on doit aller chercher en code, qui ne changera pas pendant l'exécution de notre appli, doit être effectuée que une fois.<br>
Interdiction de l'avoir dans un Update ou tout autre méthode susceptible d'être appelé plusieurs fois.

## Pas de code répétitif ou quasi identique

Tout bout de code répétitif, doit être simplifié/refactorisé.
Si deux bouts de codes sont très similaire, il y a surement moyen de n'en faire que un.
Attention, cela ne vaut pas si l'objectif des deux bouts de codes sont très différents (mais pour vos projets ce sera encore rarement le cas).
ex. Ne pas créer 2 classes Player1 et Player2 qui ont le même contenu, à l'exception des touches d'interaction par exemple.<br>
On ne crée que une classe Player dans lequel on peut différentier les touches et id du player par des variables.
ex. mettre une variable qui indique l'id du player et une variable par touche qu'on pourra personnaliser dans l'éditeur, pour chaque joueur.




