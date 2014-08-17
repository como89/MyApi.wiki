## Create a table.
To create a table, you have to use this method :

`myapi.createTable(String tableName,List<Columns> listcolomns, boolean existCondition);`

Has you can see, you need a list of columns. To create a column, do this :

`Columns column = new Columns(String colomnName,TypeData typeData,int value,boolean isNull,boolean primary,boolean autoIncremented);`

Ok, i see that you don't know what are these parameters.

Ps- Numbers are the number for the parameter, like number 1, etc.

1. This parameter his for the colomnName.
2. This parameter his for the TypeData(This is a enum) (Ex : String, int ,double, etc.).
3. This parameter his for the value of the column or the weight according to the type of the column.
4. This parameter his to know if the column accept null values.
5. This parameter his to know if the column his primary.
6. This parameter his to know if the column have to be autoIncremented.

## Delete a table.
To delete a table, use this method :

`myapi.deleteTable(String tableName);`

## Insert values in table.
To insert value in table, use this method :

`myapi.insertValues(TableProperties tableProperties);`

Has you see, you need a TableProperties.
To create 

More information will coming soon...