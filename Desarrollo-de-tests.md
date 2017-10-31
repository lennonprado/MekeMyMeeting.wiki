Se realizaron diversos testeos en el sistema para así asegurarse que no existan problemas al momento de realizar algún cambio en la aplicación.  
Se utilizó la tecnología JUnit4 para realizar estos tests.

## Test del servicio de usuarios

___Test:___ TestUsuarioREST.java  

**_Nota:_** Estos tests se deben correr sobre el servidor de Apache Tomcat en ejecución.

Se realizaron tests de todos los recursos provistos por este servicio, estos son:

**Test de crear usuario:** Mediante el recurso POST del servicio se envia un objeto JSON con un nuevo usuario, esta solicitud debe responder con el código 201, que significa que el usuario fue creado de manera correcta.

**Test de obtener usuario:** Se crea un usuario antes de comenzar el test y luego se comprueba si consumiendo el recurso GET de un usuario en particular, este mismo responda con un código 200, que significa que el usuario fue obtenido satisfactoriamente.

**Test de obtener usuarios:** Mediante el recurso GET de usuarios, se comprueba que la solicitud responda con el código 200, que significa que fue ejecutado correctamente (incluso si no existen usuarios en el sistema).

**Test de actualizar usuario:** Antes de ejecutar el test se crea un usuario de prueba mediante el recurso POST y luego se envia por PUT una solicitud con el usuario modificado, la cual debe responder con el código 201.

**Test de eliminar usuario:** Se crea un usuario antes de comenzar el test y luego se envia una solicitud DELETE la cual que debe responder con el código 200 que confirma que el usuario fué eliminado.

## Test de usuarios de la base de datos

Este test se asegura que la interacción sobre la base de datos al momento de agregar, modificar o eliminar usuarios sea la correcta.

___Test:___ TestUsuarioDB.java  

**Test de crear usuario** Se agrega un nuevo usuario a la base de datos y se comprueba que este se haya persistido correctamente.

**Test de obtener usuario** Se inserta un nuevo usuario en la base de datos y se comprueba que este exista al momento de buscarlo.

**Test de eliminar usuario** Se inserta un nuevo usuario en la base de datos y se intenta eliminar de la misma, el test se completa correctamente si el usuario no existe al momento de consultarlo.

## Test del servicio de reuniones

___Test:___ TestReunionREST.java  

**_Nota:_** Estos tests se deben correr sobre el servidor de Apache Tomcat en ejecución.

Se realizaron tests de los recursos provistos por este servicio, estos son:

**Test de crear reunion** Se genera la sala que utilizará la reunión y luego se realiza una solicitud POST con los datos de una nueva reunion (fecha, sala, usuario dueño y duración), esta solicitud debe responder con un código 201, confirmando la creación correcta de la reunión.

**Test de obtener reuniones** Se envía una solicitud GET/reuniones la cual debe responder con el código 200, que significa que las reuniones fueron obtenidas correctamente.







