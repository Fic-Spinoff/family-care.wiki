## Base de datos y sincronización
Se ha planeado utilizar los componentes de arquitectura de Android con su arquitectura MVVM, gracias a esto y al uso de Firebase como base de datos remota la sincronización de los datos se hará de forma transparente al usuario. Se utilizará como “single source of truth” una base de datos local que se sincronizará con Firebase, así que las actividades tendrán que gestionar las conexiones con la base de datos durante su ciclo de vida, nunca dejando conexiones abiertas cuando éstas sean destruidas.


## Servicios
Utilizaremos servicios para monitorizar al VIP, de forma que la obtención de información se haga siempre en segundo plano y sea constante, sin tener que estar la aplicación en ejecución. 
Estos servicios solo se ejecutarán tras configurar la aplicación como VIP y aceptar los términos, serán independientes de las actividades y enviarán la información obtenida a Firebase en segundo plano.
Habrá que tener una especie de caché para almacenar la información que no se pueda enviar en el momento.
Como el sistema operativo puede matar los servicios si necesita liberar recursos, o incluso el propio usuario lo puede hacer de forma manual, hay que pensar mecanismos para volver a lanzarlos cuando esto ocurra.

### Servicios utilizados al final



## Broadcast Receivers

Se ha creado un broadcast receiver (BatteryLevelReceiver) para rastrear el consumo de batería en los usuarios VIP. Si el nivel es bajo, se mostrará una notificación Toast al VIP y se le enviará mediante Firebase al Guard una notificación push para informarle. Así, si pierde señal de su VIP, sabrá que la razón es que el móvil quedó sin batería.