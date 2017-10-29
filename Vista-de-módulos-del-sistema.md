# Módulos del sistema
La estructura general del sistema se puede ver de la siguiente manera:

![Diagrama de paquetes](https://i.imgur.com/T2ePFZC.png)

### Módulo _app_

Encargado de realizar una carga de datos en la base de datos inicial al momento de iniciar el sistema, estos incluye a usuarios, reuniones e varias invitaciones a estas.

### Módulo _entidades_  
Las entidades del sistema se representan de la siguiente manera:

![Entidades](https://i.imgur.com/I5dHbS3.png) 

**Usuario:** Persona que administra y gestiona toda la información. Es el encargado de crear las reuniones, de enviar las invitaciones y aceptar las invitaciones. Como funcionalidades destacadas podemos mencionar que este puede saber si está ocupado en el día y fecha indicados, compartir un calendario, aceptar y/o rechazar una reunión a la cual haya sido invitado previamente.

**Calendario:** Cada calendario puede contener un listado de reuniones. Estas reuniones pueden haber sido creadas por el mismo dueño del calendario o reuniones a las cuales haya sido invitado.

**Reunion:** Las reuniones son los elementos de los cuales se componen los calendarios. Estas contienen un dueño, quien se encuentra relacionado con el usuario por el cual fue creado. Una lista de invitados, usuarios invitados a participar a la reunión en cuestión. Una sala, lugar donde se realiza el evento, fechas de inicio y finalización. Como funcionalidad destacada tiene la capacidad de saber si se superpone con otra reunión.

**Sala:** Este elemento modela el lugar en el cual se realizarán los eventos. Contiene todas las reuniones que se van a realizar en dicho lugar y tiene la capacidad de distinguir si está ocupado en un cierto día y horario.

**Notificación:** Una notificación incluye el usuario invitado y a qué reunión. Cada usuario contiene un elemento donde puede almacenar notificaciones y poder gestionarlas. Aceptándolas, agregando la reunión indicada a un calendario de su propiedad o rechazarla, eliminado la notificación en cuestión. 

### Módulo _servicios_  

El sistema provee diferentes servicios REST para que el usuario pueda consumirlos, estos incluyen:

**Servicio Usuarios:** Es posible obtener datos de usuarios mediante este servicio, así como también modificarlos o eliminarlos. Además existe la posibilidad de generar un nuevo usuario.

**Servicio Reuniones:** Los usuarios pueden obtener las reuniones en las cuales van a participar o participaron, organizar nuevas reuniones o cancelarlas. Cada reunión muestra su organizador, fecha y el lugar donde se realizará.

**Servicio Salas:** Un usuario puede agregar salas al sistema para su posterior uso en reuniones, también puede ver los datos de cada una, para ver si es adecuada para alguna reunión en particular.

**Servicio Autenticación:** Para acceder a algunos de los servicios mencionados, una autenticación del usuario es requerida, este servicio verifica que el usuario sea válido y se le dará un token de acceso a cualquier servicio.

**Mas información:** [Consumo de los servicios REST](https://github.com/lennonprado/MekeMyMeeting/wiki/Consumo-de-los-servicios-REST)

### Módulo _autenticacion_  

Éste módulo se encarga de controlar los servicios que requieren una autenticación del usuario, cada uno de estos servicios al ser consumidos pasan por un filtro para comprobar que el usuario sea válido y esté autorizado.

El usuario debe generar un token de acceso para poder acceder a estos servicios, para esto se requiere el nombre de usuario y contraseña del mismo, y si es valido se le proveera el token de acceso para poder utilizarlo al momento de consumir un servicio.

El sistema encripta el token de acceso mediante una clave secreta (alojada únicamente en el servidor) para que no pueda ser alterado por otros usuarios no autorizados y así incrementar la seguridad de los servicios al ser consumidos.

**Mas información:** [Autenticación de usuarios](https://github.com/lennonprado/MekeMyMeeting/wiki/Autenticaci%C3%B3n-de-usuarios)


