a# Servicio Usuarios

## GET api/usuarios
**Autorización requerida:** No   
**URL ejemplo:** http://localhost:8081/api/usuarios

Se obtienen los datos de todos los usuarios registrados actualmente en el sistema.

Una solicitud válida responde con el formato del siguiente objeto JSON:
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

Una solicitud válida responde con el formato del siguiente objeto JSON:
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

# Servicio Reuniones

## GET api/reuniones
**Autorización requerida:** Si  
**URL ejemplo:** http://localhost:8081/api/reuniones

Se obtienen todas las reuniones existentes en el sistema.

Una solicitud válida responde con el formato del siguiente objeto JSON:
```json
[
    {
        "idReunion": 4,
        "fechaInicio": 1484136000000,
        "fechaFin": 1484150400000,
        "recordar": false,
        "duenio": {
            "nombreUsuario": "lilia35",
            "nombre": "Liliana",
            "apellido": "Suarez"
        },
        "lugar": {
            "idSala": 3,
            "cantPersonas": 9,
            "nombre": "Sala 3",
            "direccion": "Direccion 3"
        }
    },
    {
        "idReunion": 5,
        "fechaInicio": 1484139000000,
        "fechaFin": 1484650100000,
        "recordar": true,
        "duenio": {
            "nombreUsuario": "pablio34",
            "nombre": "Pablo",
            "apellido": "Ruiz"
        },
        "lugar": {
            "idSala": 1,
            "cantPersonas": 3,
            "nombre": "Sala 1",
            "direccion": "Direccion 1"
        }
    }
]
```

## POST api/reuniones
**Autorización requerida:** Si  
**URL ejemplo:** http://localhost:8081/api/reuniones

Permite el agregado de una reunión, utilizando a un usuario como el organizador, el lugar, la fecha de cuando se realizará y la duración de la reunión.

Formato de Objeto JSON requerido en la solicitud:  
```json
{
    "lugar": "3",
    "usuario": "pabloR34",
    "fechaInicio": "28-10-2017-14:30",
    "duracion": "3"
}
```

El formato de la fecha ingresado debe coincidir con el siguiente: **dd-MM-yyyy-HH:mm**  
Un ejemplo seria el siguiente: **28-10-2017-14:30** (28 de octubre del 2017, 14:30 hs)

Si la reunion fué creada correctamente, la solicitud respondera con un mensaje 201.


## GET api/reuniones/{id}
**Autorización requerida:** Si  
**Requiere parámetros:** Si  
**URL ejemplo:** http://localhost:8081/api/pablo34?fechaInicio=22-09-2017-18:00&duracion=2  

Dependiendo de que parámetros se envíen en la solicitud, se obtendrán reuniones de un usuario que cumplan con las condiciones indicadas.  

### Parámetros
* Día
### Respuesta de la solicitud  
Se obtienen todas las reuniones de un usuario que se realizarán o realizaron en un día especifico.

**URL ejemplo:** http://localhost:8081/api/pablo34?dia=22

***

### Parámetros
* Fecha inicio
* Fecha fin
### Respuesta de la solicitud  
Se obtienen todas las reuniones de un usuario que se estén en el rango de fechas especificado.

**URL ejemplo:** http://localhost:8081/api/pablo35?fechaInicio=10-05-2010&fechaFin=05-01-2019  

El formato de la fecha ingresado debe coincidir con el siguiente: **dd-MM-yyyy**  
Un ejemplo seria el siguiente: **28-10-2017** (28 de octubre del 2017)

***

### Parámetros
* Fecha inicio
* Duración de la reunión (en horas)
### Respuesta de la solicitud  
Se obtienen todas las reuniones de un usuario que superpongan con una nueva reunión.

**URL ejemplo:** http://localhost:8081/api/pablo35?fechaInicio=22-09-2017-18:00&duracion=2  

El formato de la fecha ingresado debe coincidir con el siguiente: **dd-MM-yyyy-HH:mm**  
Un ejemplo seria el siguiente: **28-10-2017-14:30** (28 de octubre del 2017, 14:30 hs)

# Servicio Salas

## GET api/salas
**Autorización requerida:** No   
**URL ejemplo:** http://localhost:8081/api/salas

Se obtienen todas las salas existentes en el sistema, las cuales pueden ser utilizadas para realizar una reunion.

Una solicitud válida responde con el formato del siguiente objeto JSON:
```json
[
    {
        "idSala": 3,
        "cantPersonas": 9,
        "nombre": "Sala 3",
        "direccion": "Direccion 3"
    },
    {
        "idSala": 7,
        "cantPersonas": 5,
        "nombre": "Sala 1",
        "direccion": "Direccion 1"
    },
    {
        "idSala": 11,
        "cantPersonas": 4,
        "nombre": "Sala 2",
        "direccion": "Direccion 2"
    }
]
```

## POST api/salas
**Autorización requerida:** Si  
**URL ejemplo:** http://localhost:8081/api/salas

Permite agregar nuevas salas al sistema, con su capacidad, nombre y dirección.

Formato de Objeto JSON requerido en la solicitud:  
```json
{
    "cantPersonas": 56,
    "nombre": "Sala 4",
    "direccion": "Direccion 4"
}
```

Si la sala fué creada correctamente, la solicitud respondera con un mensaje 201.


## DELETE api/salas/{id}
**Autorización requerida:** Si  
**URL ejemplo:** http://localhost:8081/api/salas/3

Permite eliminar a una sala en especifico del sistema.

Una solicitud válida responderá con el código 200, confirmando el borrado de la sala.

# Servicio Autenticación

Para el uso del servicio de autenticación ver **[Autenticación de usuarios](https://github.com/lennonprado/MekeMyMeeting/wiki/Autenticaci%C3%B3n-de-usuarios)**