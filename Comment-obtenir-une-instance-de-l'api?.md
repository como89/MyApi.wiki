## Obtenez instance de l'API. 

L'instance de l'API est nécessaire d'être créer. 

Pour créer une instance, il suffit de faire ceci: 

`MyApi MyApi = new MyApi();` 

## Initiation de la connexion. 

Vous devrez spécifié les informations de la connexion à la base de données. 

Utilisez la méthode d'initialisation: 

`init(chaîne hôte, le port int, String username, password String, base de données String);` 

Par exemple, 

`myapi.init("host", 3306, "username", "password", "base de données");` 

Après cela, vous devez lancer la connexion avec: 

`myapi.connect(); `

## Fermer la connexion 

Vous pouvez fermer la connexion avec ceci: 

`myapi.disconnect();`