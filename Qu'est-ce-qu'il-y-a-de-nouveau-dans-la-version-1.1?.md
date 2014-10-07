# Changements de la version 1.1 :
## La méthode "DeleteRow".

Vous pouvez utiliser la méthode avec ceci :

`myapi.deleteRow(String tableName,Condition condition);`

Cette méthode permet de retirer une ligne dans votre table qui ont la ou les conditions.

## Paramètre unique dans l'object des colomns.

Vous pouvez spécifier si la colonne est unique.

`Columns column = new Columns(String colomnName,TypeData typeData,int value,boolean isNull,boolean primary, boolean autoIncremented, boolean unique);`

## Méthode d'ajout de colonnes.

Vous pouvez utiliser cette méthode pour ajouter une colonne dans une table, si elle est déjà créé. 

`myapi.addColumns(String tableName,List<Columns> listColumns, boolean hisIgnore);`

Le booléen hisIgnore est un booléen quand il est vrai, il va faire une copie de la table et va restaurer les données, après la modification. False, il ignore. 

## Méthode de changement de colonnes.

Vous pouvez utiliser cette méthode pour modifier une colonne dans une table, si elle est déjà créé. 

`myapi.changeColumn(String tableName, String oldColumnName, Columns newColumn, boolean hisIgnore);`

Dans cette méthode, vous avez juste à précisé l'ancien nom de la colonne et le nouvel objet de colonne. 

## Méthode pour enlever une colonne.

Vous pouvez utiliser cette méthode pour supprimer une colonne dans une table, si elle est déjà créé. 

`myapi.removeColumn(String tableName, String columnName, boolean hisIgnore);`

Vous avez juste à précisé le nom de la table, le nom de colonne et s'il doit ignorer de sauvegarder les données avant modification. 

## Condition multiples.

Maintenant, vous pouvez utiliser la condition multiple avec ce constructeur: 

`Condition condition = new Condition(String[] columns, Object[] values, TypeCondition[] types, boolean[] choice);`

Vous devez spécifiée plusieurs nom de colonnes, plusieurs valeurs et plusieurs type de condition. La table de choix, c'est le choix entre chaque état​​. (Vrai = ET, OU = False). 

## Ajout et modification de plusieurs types de data.

Vous pouvez utiliser les données de type TEXT (très long String). L'énumération STRING est maintenant une énumération VARCHAR et changement de "précision double" à "double". 

## Nouveau constructeur de colonne pour DisplaySize et DecimalNumber. 

Maintenant, vous pouvez utiliser le nouveau constructeur pour l'objet de Columns: 

`Columns column = new Columns (String columnName, TypeData typeData, int displaySize, int decimalNumber, boolean isNull,boolean primary, boolean autoIncremented, boolean unique);`

DisplaySize = La taille d'affichage pour le numéro d'un double ou float. 

DecimalNumber = Le nombre de décimales d'un double ou un float. 

## Valeurs Multiples pour la méthode de mise à jour. 

Maintenant, vous pouvez utiliser la méthode de mise à jour avec de multiples valeurs.