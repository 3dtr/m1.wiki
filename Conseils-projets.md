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
### Utilisation du camelCase<br>
première lettres en minuscule, toutes les premières lettres des prochains mots en majuscule.<br>
_ex. isDone, hasPlayerEntered, isGameOver, playerName, munitionType_

### Taille de nom
La règle générale est qu'au **plus étendu est l'usage d'une variable, au plus longue/descriptive elle doit être**.

Donc: **Interdiction d'utiliser des variable à 1 lettre**,<br>
sauf pour:<br>
* des variables interne à des boucles, ex. `for(int i=0; i<playerCount; i++)` ou on utilise souvent `i` plutot que `index`<br>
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

**Ne pas utiliser d'abréviations**,<br>
à l'exception de certaines qui font partie d'un usage courant (en développement, en anglais/français ou le domaine pour lequel vous développez).<br>
ex. de cas acceptés globalement: id (identifiant), nb(number/count, si combiné avec un autre mot: nbPlayers, même si playerCount est préféré), img (image)<br>
ex. spécifiques à Unity: tf (Transform), rb (Rigidbody), go (GameObject, à utiliser avec parcimonie)

### Booléens
Les variables de type booléen doivent être nommées pour établir le fait, et ne pas être un verbe.
utiliser `isGameOver` plutôt que `gameOver`
utiliser `isFinished` plutôt que `finished` ou `finish` 

- Pour l'utilisation de booléen dans une condition il est inutile de faire des `== false` ou `== true`
`if(isGameOver==true)`<br>
devrait s'écrire<br>
`if(isGameOver)`

`if(IsGameOver()==false)`<br>
devrait s'écrire<br>
`if(!IsGameOver()) ` --> le point d'exclamation inverse la valeur du booléen, il mets donc un NOT devant notre variable



si vos variables et méthodes sont bien nommés, c'est tout simplement plus logique à la lecture et désencombre votre code.


## Méthodes
### Notation
Utilisez **exclusivement des verbes**

### Avec type de retour
- Les méthodes qui retournent un booléen doivent poser la **question**.<br>
ex. `IsGameOver()` ou `IsFinished()` -> comme vous pouvez le remarquer le nom est souvent identique à celui qu'on donnerait à une variable.

- Une méthode ne peut pas poser une question (et donc retourner une valeur) et être un ordre (effectuer une modification)<br>
Le nom de la méthode doit refléter cette différence. Ne pas avoir une méthode qui semble poser une question, mais en fait exécute un ordre ou fait les 2.

- Une méthode s'appelant `GetXXXX` retourne toujours une valeur, elle ne peut donc pas avoir de type de retour `void`.
- Une méthode s'appelant `SetXXXX` peut exceptionnellement retourner une valeur, à savoir:
> un booléen pour indiquer que l'opération est réussie.
```csharp
private bool SetValue(int newValue)
{
    bool succeeded = false;
    ...
    return succeeded;
}
```


# Remarques générales
## GetComponent
- Évitez de faire un `GetComponent` et tout de suite appeler une méthode ou variable dessus. 
Préférez sauvegarder dans une variable locale, vérifier que le résultat n'est pas `null` et puis faire ses opérations
Dans les faits, une variable est déjà crée par le compilateur pour stocker le composant retourné, donc autant l'exploiter.

- Ne pas multiplier les `GetComponent` identiques. Voir le point précédent; cette action vous évitera déjà de base, de faire des `GetComponent` identiques consécutifs.

## .transform
- Si vous prévoyez de plusieurs fois utiliser le `.transform` pour un même objet, faites le 1x et stockez le dans une variable pour utiliser par le suite cette variable. Derrière `.transform` se cache en fait `.GetComponent<Transform>()` !

## Tags
- Plutot utiliser les tags que la vérification des noms, c'est plus optimisé. Et pour cette vérification, plutot utiliser `.CompareTag("monTag")` que un `.tag ==`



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
Cela vous offrira un meilleur controle de qui modifie des variables et rejoint l'idée de la boite noir, où une classe externe ne devrait pas voir la tambouille interne d'une autre classe.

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






- Ne pas enchainer les `GetChild`, et surtout pas dans une Update.
Préférez faire les opérations de façon unique dans un `Start()` et stocker les références dans des variables.
Puis les utiliser dans l'`Update`.

- Tout bout de code répétitif, doit être simplifié/refactorisé.

- Tout calcul ou référence qu'on doit aller chercher en code, qui ne changera pas pendant l'exécution de notre appli, doit être effectuée que une fois.
Interdiction de l'avoir dans un Update ou tout autre méthode susceptible d'être appelé plusieurs fois.


