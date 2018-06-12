## SharedPreferences

### Fichero Prefs.User
- String UID: guarda el ID del usuario
- String Role: guarda el rol del usuario. Valores posibles son VIP y GUARD

### Fichero Prefs.Vip
- Int State: guarda estado del usuario VIP. Indica si está quieto (still) o no (not still)
- Boolean Timer: guarda si se ha creado un timer de estado o no
- Boolean Still: guarda si en Firebase el estado del usuario es still o no

## Almacenamiento en la nube

Se ha utilizado una base de datos de Firebase para almacenar, procesar y manejar toda la información que maneja la aplicación.

### Usuarios

![Usuarios](https://i.imgur.com/KjSmaTA.jpg)

### Log de Eventos

![Eventos](https://i.imgur.com/z4F0dm7.jpg)

### Grupos de notificaciones

![Grupos de notificaciones](https://i.imgur.com/Tw8RZEN.jpg)