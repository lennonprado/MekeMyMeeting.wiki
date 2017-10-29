## Autenticandosé para consumir servicios

Algunos servicios requieren una autenticación de usuario para poder ser consumidos, en la cual se podrá obtener un token de acceso que se utilizará en cada solicitud que se intente realizar para comprobar que éste token sea válido y pertenezca al usuario en cuestión.

Primero es requerido un usuario que esté registrado en el sistema, para registrarlo ver [**Consumo de los servicios REST**](https://github.com/lennonprado/MekeMyMeeting/wiki/Consumo-de-los-servicios-REST)

Si ya tiene un usuario o lo acaba de registrar, lo siguiente es crear la solicitud. 

Se debe generar un objeto JSON que contenga sus credenciales (nombre de usuario y contraseña), éste debe tener el siguiente formato:

```json
{
    "username": "robert874",
    "password": "greatPassword"
}
```

Luego se debe realizar una solicitud **POST** de HTTP a la siguiente URL: _http://localhost:8081/api/autenticacion_, enviando el objeto JSON generado anteriormente.

Si las credenciales son correctas, la solicitud responderá con el token de acceso que se esperaba, en caso de que sean incorrectas, se mostrará un mensaje de error 401.

Ejemplo utilizando **Postman**:

![Autenticación con Postman](https://i.imgur.com/41E5WOd.png)

## Utilizando el token de acceso en un servicio.

Para poder utilizar el token en un servicio que requiere autenticación, este mismo debe ser colocado en el Header de **Authorization** de la solicitud al momento de realizarla, el Header debe tener el siguiente formato:

```Authorization Bearer:otD7AVhnPZgwPN9dvsr6JS8d82p1qEFtI4vAYpBLFy+5Zpgi2IbUEMuoONiaAYyYiT+S2K48p65+iQwwgaw8Ew==```

Si quisiéramos consumir el servicio de eliminar un usuario, generamos una solicitud DELETE sobre la URL http://localhost:8081/api/usuarios/robert874

En esta misma solicitud agregamos el Header anteriormente mencionado, y si el usuario fue borrado correctamente, el servicio responderá con el código **200 OK**

Ejemplo utilizando **Postman**:
![Borrado autorizado con Postman](https://i.imgur.com/AlHGBR1.png)




