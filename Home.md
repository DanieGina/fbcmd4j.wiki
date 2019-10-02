## Acerca de
fbcmd4j es un proyecto creado para utilizar la libreria facebook4j para poder acceder agraph de la api de Facebook para  java con metodos y fuciones predeterminadas
La aplicacion esta compilada en java sdk 8 o mayor contine los siguientes metodos:

* Configurar cliente: permite la configuracion de la app con la sesion del usuario
* Obtener feeds: obtiene las feeds del usuario y permite guardar en un archivo de texto las ultimas  publicaciones que el usuario requiera
* Obtener wall: obtiene el wall del usuario y permite guardar en un archivo de texto las ultimas  publicaciones que el usuario requiera
* Publicar estado: permite publicar un estado en el wall del usuario
* Publicar link: permite publicar una url con la descripcion que el usuario teclee
* Salir de la aplicacion: permite salir de la 

## Proyecto

### Diagrama de flujo del proyecto
![Diagrama 1](https://github.com/DanieGina/fbcmd4j/blob/master/Screen%20Shot%202019-10-01%20at%209.11.42%20PM.png)


### Clases
* Main: clase principal para inicializar el menu
1. Metodo Main: metodo principal para elegir el menu y ejecutar cada una de las opciones que se requieren

- se declara el objeto logger para guardar el en el log todo el traking de la aplicacion
- variable string static CONFIG_DIR para declarar la ruta del archivo de propiedades
- variable string static CONFIG_FILE para declarar el nombre del archivo de propiedades
- objeto props donde estan las propiedades de la aplicacion estas se regeneran con la opcion 0 de programa
- objeto fb donde esta la conexion al api de facebook
- objeto scan es donde se instancia las funciones para leer del teclado
- variable string dato para capturar los datos del teclado
- variable int option para guardar la opcion capturada en el teclado
- variable string userId para guardar el id del usuario logeado en el api de facebook
- lista feeds para guardar los feeds obtenidos del api de facebook
- lista wall para guardar las publicaciones obtenidas de facebook



2. Metodo saveFile: metodo utilizado para guardar la noticias obtenidas en la opcion 1 y 2 de la app, pregunta cuantas publicaciones desea guardar
 



