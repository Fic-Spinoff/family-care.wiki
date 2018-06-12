## Actividades
![activity-flow1](https://media.githubusercontent.com/media/Fic-Spinoff/family-care/master/docs/activity1.jpg)
### Activity 1: Login de la aplicación
* Al iniciarse la aplicación se muestra como primera activity el proceso de logeado, registro en la aplicación. Para la cual se utilizará el servicio de google para autenticarse. 
* Después de que se haya logeado el usuario en la aplicación y pulsado el botón de “Sign In” le llevará a la siguiente actividad como se puede ver en la imagen superior donde se seleccionará un rol.
* En esta actividad hay que tener especial cuidado con el servicio de autenticación de Google, al que hay que conectarse una vez se inicia la actividad (onStart) y desconectarse cuando se para (onStop).

### Activity 2: Elección del rol del usuario.
* Una vez logeado, la aplicación mostrará a través de dos botones la posibilidad de elegir entre el rol de “Vigilante” o “Vigilado”, el cual determinará las funcionalidades que dispondrá en la app.
* La elección del rol se guardará a través de un Content Provider llamado “Firebase”
* Cada elección de rol dispondrá de una activity en la que se notificará al usuario los términos de las políticas de seguridad, privacidad que se llevarán a cabo en la aplicación con los datos recopilados.


### Activity 3: Aceptación de términos y política de privacidad.
* En esta actividad  se le mostrará un texto donde se explique el buen uso que deberá hacer de la aplicación, así como la privacidad y seguridad de los datos recopilados y almacenados en firebase. 
* Se dispone de dos botones en los que el usuario puede:
  * Aceptar los términos del contrato, lo que le llevará a la siguiente actividad (Activity 3).
  *  No aceptar los terminos hará que la app le muestre de nuevo la actividad anterior (Activity 2) donde se mostraban los distintos roles disponibles en la app.

### Activity 4: Enlazar dispositivos.
* Al finalizar el proceso de aceptación de términos, empieza el proceso de configuración inicial de la aplicación donde el usuario deberá enlazar el dispositivo con su cuenta en la app.
* En esta activity se le mostrará el id del dispositivo que va a enlazar. 
* Además dispone en la parte inferior de una barra de navegación donde poder acceder al listado de miembros que son vigilados por el vigilante (se hace uso de firebase), mapa donde localizar los distintos dispositivos (se utilizará el servicio de mapas de google como content provider) y también poder ver los dispositivos actualmente enlazadas con su cuenta.

![activity-flow2](https://media.githubusercontent.com/media/Fic-Spinoff/family-care/master/docs/activity2.jpg)

### Activity 5 : Dispositivos vinculados
* Una vez se accede mediante la barra de navegación al listado de miembros podemos ver una pantalla en la que se nos muestran los dispositivos asociados al vigilante.

### Activity 6 : Detalles del dispositivo
* Desde la pantalla de dispositivos vinculados podemos visualizar en detalle cada uno de ellos mediante el botón (!) .
* Una vez estemos en la nueva pantalla, podemos revocar permisos o incluso eliminar el dispositivo asociado.

### Activity 7 : Mapa
*Mediante la barra de navegación podemos acceder al mapa donde se pueden ver las zonas de seguridad,  además de poder gestionarlas (tanto para crear nuevas como las existentes).

### Activity 8 : Configuración
* La pantalla de configuración será accesible desde distintas partes de la aplicación y permitirá realizar varias configuraciones de está.

### Activity 9: Ubicación
* Al abrir la aplicación como vigilante se mostrará en esta activity los dispositivos que estén emparejados.
* Mediante la barra de navegación es posible acceder toda la información registrada por el VIP.
* En esta activity es posible visualizar en tiempo real la posición del VIP. En esta pantalla se podrá visualizar y editar las zonas de seguridad

![activity3](https://media.githubusercontent.com/media/Fic-Spinoff/family-care/master/docs/activity3.jpg)

![activity-flow3](https://media.githubusercontent.com/media/Fic-Spinoff/family-care/master/docs/activity3-2.jpg)


### Activity 10: Actividad
* En esta pantalla se listan las actividades registradas por la aplicación realizadas por el VIP ordenadas en orden cronológico

### Activity 11: Estado
* En esta activity se mostrarán todos los datos de salud monitorizados en el VIP. Los datos que se muestran en esta pantalla son en “tiempo real”.

### Activity 12: Estadísticas
* En esta pantalla se muestran estadísticas relacionados con los datos obtenidos a partir del histórico del VIP. El objetivo es mostrar de manera visual un resumen del estado del VIP.

![activity4](https://media.githubusercontent.com/media/Fic-Spinoff/family-care/master/docs/activity4.jpg)

## Fragmentos
Aunque hemos utilizado actividades para este planteamiento inicial, usaremos fragmentos en muchos casos, empleando actividades nuevas cuando haya cambios de contexto muy marcados, de momento contamos con los siguientes escenarios:
* **Actividad de presentación e inicio de sesión:** esta actividad contará con un par de fragmentos para hacer más atractiva la pantalla de presentación pero su propósito único es atraer al usuario y servir como inicio de sesión.
* **Actividad de selección de rol:** Se presentan dos opciones a elegir, nos planteamos poder mostrar más información de cada opción al hacer click pero de momento no es seguro.
* **Actividad de acuerdo:**  Una de las actividades más sencillas donde el usuario debe aceptar el contrato para proseguir.
* **Actividad contenedora de Vigilante:** Contaremos con una actividad que contendrá varios fragmentos para el rol de vigilante, por los que se navegará con la barra inferior.
* **Actividad contenedora de VIP:** Al igual que con el vigilante utilizaremos fragmentos para cambiar de una pantalla a otra con la barra inferior y mantener el contexto.
* **Actividad de miembros:** En dispositivos grandes, la actividad contenedora de VIP descrita arriba contiene un nuevo fragmento que muestra una lista de miembros. Si por el contrario es un dispositivo pequeño o la orientación es vertical, este fragmento no será desplegado y esta lista será la mostrada por defecto en el fragmento de actividad principal.
* **Actividades de configuración:** Habrá dos actividades de configuración (una para vigilante y otra para VIP) que serán accesibles desde casi cualquier pantalla.

Como se puede ver utilizaremos actividades cuando exista un cambio de contexto marcado, por ejemplo en el caso de la configuración, ya que es accesible desde cualquier lugar y se debe volver a la pantalla anterior manteniendo su estado.

## Base de datos y sincronización
Se ha planeado utilizar los componentes de arquitectura de Android con su arquitectura MVVM, gracias a esto y al uso de Firebase como base de datos remota la sincronización de los datos se hará de forma transparente al usuario. Se utilizará como “single source of truth” una base de datos local que se sincronizará con Firebase, así que las actividades tendrán que gestionar las conexiones con la base de datos durante su ciclo de vida, nunca dejando conexiones abiertas cuando éstas sean destruidas.


## Servicios
Utilizaremos servicios para monitorizar al VIP, de forma que la obtención de información se haga siempre en segundo plano y sea constante, sin tener que estar la aplicación en ejecución. 
Estos servicios solo se ejecutarán tras configurar la aplicación como VIP y aceptar los términos, serán independientes de las actividades y enviarán la información obtenida a Firebase en segundo plano.
Habrá que tener una especie de caché para almacenar la información que no se pueda enviar en el momento.
Como el sistema operativo puede matar los servicios si necesita liberar recursos, o incluso el propio usuario lo puede hacer de forma manual, hay que pensar mecanismos para volver a lanzarlos cuando esto ocurra.

## Broadcast Receivers

Se ha creado un broadcast receiver (BatteryLevelReceiver) para rastrear el consumo de batería en los usuarios VIP. Si el nivel es bajo, se mostrará una notificación Toast al VIP y se le enviará mediante Firebase al Guard una notificación push para informarle. Así, si pierde señal de su VIP, sabrá que la razón es que el móvil quedó sin batería.