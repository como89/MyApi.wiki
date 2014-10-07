# Changes of version 1.1 :
##  Delete row method.
You can use the delete row method with this :

`myapi.deleteRow(String tableName,Condition condition);`

This method will delete a row in the table with the condition specified in the parameters.

## Unique parameter in Columns object.
Now you can specified if the column is unique.

`Columns column = new Columns(String colomnName,TypeData typeData,int value,boolean isNull,boolean primary, boolean autoIncremented, boolean unique);`

## Add Column method.
You can use this method to add a column in a table, if it is already created.

`myapi.addColumns(String tableName,List<Columns> listColumns, boolean hisIgnore);`

The boolean hisIgnore is a boolean when it is true, it do a copy of the table and restore data, after the modification. False will ignore this.

##Change Column method.
You can use this method to change a column in a table, if it is already created.

`myapi.changeColumn(String tableName, String oldColumnName, Columns newColumn, boolean hisIgnore);`

In this method, you just have to specified the old column name and the new columns object.

##Remove Column method.
You can use this method to remove a column in a table, if it is already created.

`myapi.removeColumn(String tableName, String columnName, boolean hisIgnore);`

You just have to specified the table name, the column name and if it is ignore the data save before modification.

## Multiple Condition.
Now you can use multiple condition with this constructor :

`Condition condition = new Condition(String[] columns, Object[] values, TypeCondition[] types, boolean[] choice);`

You have to specified multiple columns name, multiple values and multiple type of condition. The table of choice, it is the choice between each condition. ( True = AND, False = OR).

## Add and changes some type data.
You can use the TEXT type data for long String.
The STRING enum is now a VARCHAR enum and Change Double precision to Double.

## New column constructor for DisplaySize and DecimalNumber.
Now you can use the new constructor for Columns object :

`Columns column = new Columns (String columnName, TypeData typeData, int displaySize, int decimalNumber, boolean isNull,boolean primary, boolean autoIncremented, boolean unique);`

DisplaySize = The display size for number of a Double or float.

DecimalNumber = The number of decimal of a Double or a float.

## Multiples values for update method.
Now you can use the update method with multiple values.