PlayerScore
         Es la clase con la que se maneja la librería, dicha clase es necesaria para poder usar las funciones de la librería 
   

                PlayerScore player = new PlayerScore(string name, int Id, float score);
                Ej: PlayerScore player = new PlayerScore("Juan", 0, 60);

Ya creado nuestro player podemos usar las siguientes funciones

                player.getScore(); //devuelve una variable de tipo float score
                player.getId(); //devuelve una variable de tipo int id
                player.getName(); //devuelve una variable de tipo string name

