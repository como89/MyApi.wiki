### Get instance of the Api.
The instance of the api is need to be created.
 
To create a instance, simply do this :

`MyApi myapi = new MyApi();`

### Init connection
You will need to specified the information of the connection to the database.

Use the init method :

init(String host,int port,String userName,String password,String database);

**Exemple,**

`myapi.init("host",3306,"userName","password","database");`

After that, you have to initiate the connection with :

`myapi.connect();`

### Close connection
You can close the connection with this :

`myapi.disconnect();`