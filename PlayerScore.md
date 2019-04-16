PlayerScore
         Es la clase con la que se maneja la librería, dicha clase es necesaria para poder usar las funciones de la librería 
   

                PlayerScore player = new PlayerScore(string name, int Id, float score);
                Ej: PlayerScore player = new PlayerScore("Juan", 0, 60);

Ya creado nuestro player podemos usar las siguientes funciones para pedir informacion

                player.getScore(); //devuelve una variable de tipo float score
                player.getId(); //devuelve una variable de tipo int id
                player.getName(); //devuelve una variable de tipo string name

También podemos editar la información 

                player.setScore(float score);
                Ej: player.setScore(4.5); // setea la variable score en 4.5
                player.setName(string name);
                player.setName("pedro");//setea la variable name en "pedro"

Nota: Por seguridad no se puede setear el Id ya que este tendria que ser único, siendo nuestra clave primaria  

