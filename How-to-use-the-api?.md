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
To create a instance of TableProperties, you have to do this :

`TableProperties tp = new TableProperties(String tableName, String[] columnNames, Object[] value);`

You have to speficied the table name, the columns names in a table and the object value in a table who are with the column.

The objects type accepted by MyApi are :
* Integer
* Double
* String
* Character (char)
* Float
* Boolean


##Update value in table.

To update a value in table, use this method :

`myapi.updateValue(TableProperties tableProperties, Condition condition);`

You need a tableProperties object and a condition object.

You know how to create a tableProperties object, now i will explain you how to create a condition object.

The condition object is the condition for the request. It is after 'where' in sql request.

To create a condition instance, do this :

`Condition c = new Condition(String column, Object value, TypeCondition type);`

You have to specified the column name, the object value and the type of the condition.(EQUALS,GREATER,etc.)


##Select values in table.

To select values in table, use this method :

`myapi.selectValues(TableProperties tableProperties, Condition condition);`

For the TableProperties, use this constructor :

`new TableProperties(String tableName, String[] colomnNames);`, You don't need object values, because select will select values for you.

And the Condition object is not necessary, you can put null if you don't have condition.

This method will return a TableData object which you can get the values and the api response, to know if the method work or not.