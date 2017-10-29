Se realizaron diversos testeos en el sistema para así asegurarse que no existan problemas al momento de realizar algún cambio en la aplicación.  
Se utilizó la tecnología JUnit4 para realizar estos tests.

## Test del servicio de usuarios

Se realizaron tests de todos los recursos provistos por este servicio, estos son:

**Test de crear usuario:** Mediante el recurso POST del servicio se envio un objeto JSON con un nuevo usuario, esta solicitud debe responder con el código 201, que significa que el usuario fue creado de manera correcta.

**Test de obtener usuario:** Se crea un usuario antes de comenzar el test y luego se comprueba si consumiendo el recurso GET de un usuario en particular, este mismo responda con un código 200, que significa que el usuario fue obtenido satisfactoriamente.

**Test de obtener usuarios:** Mediante el recurso GET de usuarios, se comprueba que la solicitud responda con el código 200, que significa que fue ejecutado correctamente (incluso si no existen usuarios en el sistema).

**Test de actualizar usuario:** Antes de ejecutar el test se crea un usuario de prueba mediante el recurso POST y luego se envia por PUT una solicitud con el usuario modificado, la cual debe responder con el código 201.

**Test de eliminar usuario:** Se crea un usuario antes de comenzar el test y luego se envia una solicitud DELETE la cual que debe responder con el código 200 que confirma que el usuario fué eliminado.





