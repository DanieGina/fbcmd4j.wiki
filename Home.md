## Acerca de
fbcmd4j es un proyecto creado para utilizar la librería facebook4j para poder acceder a graph de la api de Facebook para java con métodos y funciones predeterminadas.
La aplicación está compilada en java sdk 8 o mayor; contiene los siguientes métodos:

* Configurar cliente: permite la configuración de la app con la sesión del usuario
* Obtener feeds: obtiene las feeds del usuario y permite guardar en un archivo de texto las últimas  publicaciones que el usuario requiera
* Obtener wall: obtiene el wall del usuario y permite guardar en un archivo de texto las últimas  publicaciones que el usuario requiera
* Publicar estado: permite publicar un estado en el wall del usuario
* Publicar link: permite publicar una url con la descripción que el usuario teclee
* Salir de la aplicación: permite salir de la aplicación

## Proyecto

### Diagrama de flujo del proyecto
![Diagrama 1](https://github.com/DanieGina/fbcmd4j/blob/master/Screen%20Shot%202019-10-01%20at%209.11.42%20PM.png)


### Clases
**Main: clase principal para inicializar el menú**
1. Método Main: método principal para elegir el menú y ejecutar cada una de las opciones que se requieren

- se declara el objeto logger para guardar el en el log todo el tracking de la aplicación
- variable string static CONFIG_DIR para declarar la ruta del archivo de propiedades
- variable string static CONFIG_FILE para declarar el nombre del archivo de propiedades
- objeto props donde están las propiedades de la aplicación, éstas se regeneran con la opción 0 de programa
- objeto fb donde esta la conexión al api de facebook
- objeto scan es donde se instancían las funciones para leer del teclado
- variable string dato para capturar los datos del teclado
- variable int option para guardar la opción capturada en el teclado
- variable string userId para guardar el id del usuario loggeado en el api de facebook
- lista feeds para guardar los feeds obtenidos del api de facebook
- lista wall para guardar las publicaciones obtenidas de facebook

- getFeed función para obtener los datos de los feeds del usuario
- getPosts función para obtener el wall del usuario
- postStatusMessage función para publicar un estado en el wall del usuario
- postLink función para publicar un link con descripción en el wall del usuario


2. Método saveFile: método utilizado para guardar la noticias obtenidas en la opción 1 y 2 de la app, pregunta cuántas publicaciones desea guardar

Este método tiene 3 parametros, un string para guardar el nombre del archivo donde se escribiran las publicaciones, un list donde estan las publicaciones obtenidas de feeds o de wall, y el objeto scaner para leer desde el teclado 

- variable string option para guardar la opción Sí o No el archivo con las publicaciones
- variable int n para obtener el número de publicaciones del usuario

Al final de que se leyeron las publicaciones se usa el método savePostsToFile de la clase static util  para guardar el archivo txt  con los datos

**Util: clase static con métodos que no ayudaran a leer propiedades, escribirlas y ademas configurar la aplicación**

- método loadConfigFile carga los datos del archivo de config con los datos iniciales del programa si el archivo no existe lo crea, retorna un objeto con las configuraciones 
- método configTokens configura los datos del archivo de configuración manual, pide cada valor para introducirlo desde el teclado
- método saveProperties guarda las propiedades obtenidas de la configuración en el archivo de configuración
- método configFacebook realiza la intancia del objeto para consumir las funciones del api facebook4j de java
- método savePostsToFile guarda el archivo de texto en el disco con las n publicaciones seleccionadas por el usuario

### Guías
**Para configurar  la aplicación  es necesario seleccionar la opción 0 al ejecutar la aplicación**
1. para correr el programa en archivo jar debemos tener instalado minimo java jdk 8
2. abrir una consola de comandos en donde se encuentra en el archivo jar y ejecutar la siguiente comando java -jar fbcmd4j.jar
3. al seleccionar la opción 0 les pedirá que ingresen a la siguiente liga https://www.facebook.com/device e ingresen el código que se les mostrará en la pantalla
4. El programa les da 15 segundos para que realicen este paso, si lo realizan en tiempo y forma les aparecerá un mensaje que la configuración del cliente fue exitosa

**Para generar el Archivo Jar desde el compilador seguir los siguientes pasos**
1. el programa debe compilar si errores 
2. click derecho en el proyecto y seleccionar export
3. seleccionar la opción java y dentro de ella Runnable Jar File
4. seleccionar el directorio donde se guardara el archivo Jar
5. Seleccionar la opción para que se compile todo el archivo en un solo jar sin archivos adicionales
6. Dar finish para guardar todos los cambios y se generara el archivo Jar



