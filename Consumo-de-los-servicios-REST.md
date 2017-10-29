# Servicio Usuarios

## GET api/usuarios
**Autorización requerida:** No   
**URL ejemplo:** http://localhost:8081/api/usuarios

Se obtienen los datos de todos los usuarios registrados actualmente en el sistema.

Una solicitud válida nos responde con el siguiente objeto JSON:
```json
[
    {
        "nombreUsuario": "juliogf12",
        "nombre": "Julio",
        "apellido": "Sas"
    },
    {
        "nombreUsuario": "robert35",
        "nombre": "Roberto",
        "apellido": "Algo"
    },
    {
        "nombreUsuario": "marcos34",
        "nombre": "Marcos",
        "apellido": "Lovs"
    }
]
```


## GET api/usuarios/{id}
**Autorización requerida:** No   
**URL ejemplo:** http://localhost:8081/api/usuarios/robert34

Se obtienen los datos de un usuario en particular, utilizando su nombre de usuario.

Una solicitud válida nos responde con el siguiente objeto JSON:
```json
{
    "nombreUsuario": "marcos34",
    "nombre": "Marcos",
    "apellido": "Lovs"
}
```

## PUT api/usuarios/{id}
**Autorización requerida:** Si   
**URL ejemplo:** http://localhost:8081/api/usuarios/robert34

Permite la actualización de los datos personales de un usuario, estos siendo nombre, apellido y su contraseña.  
La actualización se realiza mediante un nombre de usuario en la solicitud.  
La solicitud debe recibir un objeto JSON con los nuevos datos preferidos por el usuario que tenga la siguiente estructura:

```json
{
     "nombreUsuario":"robert34",
     "nombre": "Robert",
     "apellido": "Nuevo",
     "password": "rrrobN"
}
```

Si los datos fueron actualizados con éxito, la solicitud responderá con un código 201.

## DELETE api/usuarios/{id}
**Autorización requerida:** Si  
**URL ejemplo:** http://localhost:8081/api/usuarios/robert34

Permite eliminar completamente a un usuario en particular del sistema.

Una solicitud válida responderá con el código 200, confirmando el borrado del usuario.

## POST api/usuarios

**Autorización requerida:** No   
**URL ejemplo:** http://localhost:8081/api/usuarios

Permite el registro de nuevos usuarios en el sistema, con su nombre, apellido y sus credenciales de acceso.

Objeto JSON requerido en la solicitud:  
```json
{
     "nombreUsuario":"pablo12",
     "nombre": "Pablo",
     "apellido": "Dominguez",
     "password": "pdpablo3"
}
```

La solicitud responderá con el código 201 si el usuario fue registrado correctamente.