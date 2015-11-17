## Créer une table. 

Pour créer une table, vous devez utiliser cette méthode: 

`myapi.createTable(String tableName,List<Columns> listcolomns, boolean existCondition);`

Comme vous pouvez le voir, vous avez besoin d'une liste de colonnes. Pour créer une colonne, procédez comme suit: 

`Columns column = new Columns(String colomnName,TypeData typeData,int value,boolean isNull,boolean primary, boolean autoIncremented, boolean unique);`

Ok, je vois que vous ne savez pas ce que sont ces paramètres. 

Numéros PS sont le numéro du paramètre, comme le numéro 1, etc 

1. Ce paramètre est pour la colomnName. 
2. Ce paramètre set pour le TypeData (Il s'agit d'une énumération) (Ex: String, int, double, etc). 
3. Ce paramètre est pour la valeur de la colonne ou de la largeur en fonction du type de la colonne. 
4. Ce paramètre est de savoir si la colonne accepte les valeurs NULL. 
5. Ce paramètre est de savoir si la colonne est primaire. 
6. Ce paramètre est de savoir si la colonne doit être auto-incrémentée. 
7. Ce paramètre est de savoir si la colonne est unique.

Si vous ajouter un double, vous devez utiliser ce constructeur de Columns : 

`Columns column = new Columns (String columnName, TypeData typeData, int displaySize, int decimalNumber, boolean isNull,boolean primary, boolean autoIncremented, boolean unique);`

À la place de value, il y a deux nouveaux paramètre, le premier est le nombre de chiffre que le double peut être et le second est le nombre de décimale.

## Supprimer une table. 

Pour supprimer une table, utilisez cette méthode: 

`myapi.deleteTable(String tableName);`

## Insérer des valeurs dans une table. 

Pour insérer des valeurs dans une table, utilisez cette méthode: 

`myapi.insertValues(TableProperties tableProperties);`

Comme vous pouvez le voir, vous avez de besoin d'un TableProperties. Pour créer une instance de TableProperties, vous devez faire ceci: 

`TableProperties tp = new TableProperties(String tableName, String[] columnNames, Object[] value);`

Vous devez spécifier le nom de la table, les noms des colonnes dans un tableau et la valeur de l'objet qui provient de la colonne dans un tableau. Chaque colonne doit avoir une valeur.

Les types acceptés par MyApi sont: 

* Integer
* Double 
* String (Varchar)
* Character (char) 
* Float 
* Boolean
* Long (Signed BigInt)
* Text (Text) - Big String for long text
 
## Mise à jour d'une valeur dans une table. 

Pour mettre à jour une valeur dans la table, utilisez cette méthode: 

`myapi.updateValue(TableProperties tableProperties, Condition condition);`

Vous avez besoin d'un objet tableProperties et un objet de condition. 

Vous savez comment créer un objet tableProperties, maintenant je vais vous expliquer comment créer un objet de condition. 

L'objet de Condition est la condition de la requête. C'est après 'where' dans sql. 

Pour créer une instance de Condition, procédez comme suit: 

`Condition c = new Condition(String column, Object value, TypeCondition type);`

Vous devez préciser le nom de la colonne, la valeur de l'objet et le type de la condition. (Égale, plus grand, etc.) 

Vous pouvez aussi utiliser le multiple conditions en utilisant ce constructeur :

`Condition c = new Condition(String[] column, Object[] value, TypeCondition[] type, boolean[] choice);`

Vous devez préciser un tableau de nom de colonne, avec un tableau de valeurs, un tableau des types de conditions et un tableau de choix. Les trois premiers paramètres doivent avoir le même nombre de valeurs. Le dernier paramètre est un tableau de choix (ET, OU) Par exemple, si la permière condition ET (choix) la deuxième condition sont vraies, on effectue la mise à jour. Le choix est vrai pour un ET et faux pour un OU.

## Sélectionnez les valeurs dans la table. 

Pour sélectionner des valeurs dans la table, utilisez cette méthode: 

`myapi.selectValues(TableProperties tableProperties, Condition condition);`

Pour l'objet TableProperties, utilisez ce constructeur: 

`new TableProperties(String tableName, String[] colomnNames);`, Vous n'avez pas besoin du tableau des valeurs, parce que 'select' choisira les valeurs pour vous. 

Et l'objet Condition n'est pas nécessaire, vous pouvez mettre null si vous n'avez pas de condition. 

Cette méthode renvoie un objet TableData qui vous permet d'obtenir les valeurs et la réponse de l'API, à savoir si la méthode fonctionne ou pas.