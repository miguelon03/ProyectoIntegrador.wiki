# Estructura del Proyecto

Nuestro proyecto se compone de 6 paquetes en donde están contenidas las clases.

## bbdd

### AccesoBBDD
En esta clase tenemos contenido todo lo relacionado con la conexión entre la base de datos y la programación.

## Control
En este paquete se guardan todos los controladores realizados en el proyecto.

### ControladorBorrar
La función de este controlador es borrar una actividad solicitada a traves del boton Borrar en mis actividades como **Monitor**.

### ControladorBorrarInscripcion
La función de este controlador es borrar la inscripción de un **Usuario** a una actividad previamente solicitada. 

### ControladorBotonAñadir
Este controlador se encarga de añadir una nueva actividad solicitada por el **Monitor**.

### ControladorBotonMonitor
Este controlador es el encargado de acceder al **Menú Principal** pero como **Monitor**.

### ControladorBotonUsuario
Este controlador se encarga de abrir el **Menú Principal** como un **Usuario**.

### ControladorCambiarContraseña
La función de este controlador es que el **Usuario** pueda cambiar su contraseña si lo desea.

### ControladorDatosPersonalesMonitor
Muestra por pantalla los datos personales del credencial **Monitor** en el apartado **Datos Personales**.

### ControladorDatosPersonalesUsuario
Muestra por pantalla los datos personales del credencial **Usuario** en el apartado **Datos Personales**

### ControladorEditarActividadMonitor
Este Controlador da la posibilidad de editar las actividades ya creadas por el **Monitor**.

### ControladorGuardarCambios
Este Controlador guarda los cambios y se asegura de que estos sean posibles(Una fecha ya pasada, otra actividad en el mismo horario).

### ControladorInscripcion
Controlador que acredita el acceso/inscripción de un **Usuario** a una actividad creada.

### ControladorLogin
Este controlador verifica el acceso a la cuenta y determina si el credencial es de un **Monitor** o **Usuario**.

### ControladorMisActividadesMonitor
Muestra el apartado **Mis actividades** en el menú del **Monitor**.

### ControladorMisActividadesUsuario
Muestra el apartado **Mis actividades** en el menú del **Usuario**.

### ControladorNuevaActividadMonitor
Muestra el apartado **Nueva Actividad** en el menú del **Monitor**.

### ControladorNuevaActividadUsuario
Muestra el apartado **Nueva Actividad** en el menú del **usuario**.

### ControladorVerActividadesMonitor
Muestra el apartado **Ver Actividades** en el menú del **Monitor**.

### ControladorVerActividadesUsuario
Muestra el apartado **Ver Actividades** en el menú del **Usuario**.

### ControladorVerSalasMonitor
Muestra el apartado **Salas** en el menú del **Monitor**.

### ControladorVerSalasMonitor
Muestra el apartado **Salas** en el menú del **Monitor**.


## Main

### Main
El **Main** es el encargado de que todo lo programado sea ejecutable.

## Modelo

### Actividad
Clase donde se almacenan los **Atributos** de los Objetos **Actividad**.

### Inscripción
Clase donde se almacenan los **Atributos** de los Objetos **inscripción**.

### Sala
Clase donde se almacenan los **Atributos** de los Objetos **Sala**.

### Usuario
Clase donde se almacenan los **Atributos** de los Objetos **Usuario**.

## Vistas

### PanelDatosPersonales
Vista del apartado **Datos Personales**

### PanelEditarActividad
Vista del Apartado **Mis Actividades** del **Monitor** al pulsar **Editar**.

### PanelMisActividadesMonitor
Vista del Apartado **Mis Actividades** del **Monitor**.

### PanelMisActividadesUsuario
Vista del Apartado **Mis Actividades** del **Usuario**.

### PanelNuevaActividad
Vista del Apartado **Nueva Actividad** del **Monitor**.

### PanelVerActividadesMonitor
Vista del Apartado **Ver Actividades** del **Monitor**.

### PanelVerActividadesUsuario
Vista del Apartado **Ver Actividades** del **Usuario**.

### PanelVerSalas
Vista del Apartado **Salas**.

### VistaEleccion
Vista antes del **Menú Principal** donde se ha de elegir si se entra como **Monitor** o **Usuario**.

### VistaLogin
Vista de Acceso al programa.

### VistaMenuPrincipalMonitor
Vista del **Menú Principal** cuando accedes como **Monitor**.

### VistaMenuPrincipalUsuario
Vista del **Menú Principal** cuando accedes como **Monitor**.
 








