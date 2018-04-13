# Arquitectura

Utilizaremos una arquitectura cliente-servidor. Los dispositivos se comunicarán entre si a través de un servidor, que recibirá los datos del dispositivo que está siendo vigilado y actualizará la información para que los vigilantes accedan a los datos más recientes, o sea que el vigilante mostrará datos en tiempo real desde el servidor.

A parte habrá envío y solicitud de datos bajo demanda como por ejemplo en el caso de las notificaciones. Por otro lado, barajamos la posibilidad de utilizar sensores externos, concretamente pulsómetros o similares, que se comunicarían por Bluetooth.

![Arquitectura](https://media.githubusercontent.com/media/Fic-Spinoff/family-care/master/docs/arch.jpg)