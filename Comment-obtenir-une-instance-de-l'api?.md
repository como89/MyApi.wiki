## Obtenez instance de l'API. 

L'instance de l'API est nécessaire d'être créer. 

Pour créer une instance, il suffit de faire ceci: 

`MyApi myapi = new MyApi();`
 
**Attention** depuis la version 1.3, la création d'instance de l'api a changé.
Vous devez procédé comme suit : 

`MyApi myapi = MyApiLib.createInstance("myProjectName");`

Vous pouvez obtenir une instance de l'api depuis la classe MyApiLib avec : 

`MyApi myapi = MyApiLib.getInstance("myProjectName");`

Vous pouvez aussi retirer une instance de l'api avec cette méthode : 

`MyApiLib.removeInstance("myProjectName");`

## Initiation de la connexion. 

Vous devrez spécifié les informations de la connexion à la base de données. 

Utilisez la méthode d'initialisation: 

init(String host,int port,String userName,String password,String database);

Par exemple, 

`myapi.init("host",3306,"userName","password","database");` 

Après cela, vous devez lancer la connexion avec: 

`myapi.connect(); `

## Fermer la connexion 

Vous pouvez fermer la connexion avec ceci: 

`myapi.disconnect();`