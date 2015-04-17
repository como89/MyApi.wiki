### Les nouveautés de la version 1.2 : 

* **Ajout du SQLite.**
Pour initialisé une base de donnée avec SQLite, vous devez faire un init(path) et par la suite exécuter la méthode de connexion. (connect()) Toutes les autres méthodes restent les mêmes qu'avant.

Exemple d'utilisation du SQLite : 

`Myapi myapi = new MyApi();
myapi.init("votrecheminverslabasededonnee/basededonne.db");          
myapi.connect();
//Les autres méthodes restent le mêmes.`

* **Ajout de la méthode "CountRows".**
Cette méthode permet de calculer le nombre de ligne dans votre table.

Exemple d'utilisation de la méthode : 

`TableProperties tp = new TableProperties("tableExemple",new String["colomneExemple"]);
Condition c = new Condition("conditionExemple",12345,TypeCondition.EQUALS);
 TableData td = myapi.countRows(tp,c);
if(td.getResponse == ApiResponse.SUCCESS){
int nbLigne = td.getMapValue().size();
}`

Le reste à venir...
