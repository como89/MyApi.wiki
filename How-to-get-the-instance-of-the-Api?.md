### Get instance of the Api.
The instance of the api is need to be created.
 
To create a instance, simply do this :

`MyApi myapi = new MyApi();`

**Warning** since version 1.3, the instance creation of the API has changed. You have to proceeded as follows:

`MyApi myapi = MyApiLib.createInstance("myProjectName");`

You can get an instance of the API from the MyApiLib class with:

`MyApi myapi = MyApiLib.getInstance("myProjectName");`

You can also remove an instance of the API with this method:

`MyApiLib.removeInstance("myProjectName");`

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