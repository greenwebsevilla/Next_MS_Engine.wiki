_Next_MS_Engine_ está pensado para poder actualizarse sin perder nada del trabajo que hayas hecho para tu juego. Para ello, **siempre deberías usar los ficheros de código custom para añadir tus funcionalidades**. Si modificas algún fichero de la carpeta _/dev/engine/_ o el fichero _game.bas_, al actuallizar el motor, se perderán esos cambios, por lo que si decides alterar el motor, siempre deberás tener una copia de seguridad de tus ficheros antes de actualizar para luego poder realizar los cambios que hayas hecho.

## MS_Engine_Updater

Para actualizar el motor, solo debes usar la aplicación _**MS_Engine_Updater.exe**_ (o la versión en Python _MS_Engine_Updater.py_  que hay dentro de /utils/src/ si no estás usando Windows).

![MS Updater application](https://github.com/greenwebsevilla/Next_MS_Engine/blob/main/utils/resources/updater.png)

En 2 sencillos pasos actualizarás MS Engine en tu juego:

1. Selecciona la carpeta local donde tienes la copia de _Next_MS_Engine_, en el caso de este tutorial sería la carpeta "_mi_juego_"
2. Pulsa el botón "Actualizar motor" y comenzarán a descargarse los ficheros del motor más actuales que hayan en el repositorio de _GitHub_. Antes de ello, la aplicación creará una copia de seguridad de tus ficheros que se guardarán en una carpeta llamada "backups" que si no existe, se creará automáticamente en el directorio donde esté tu juego. Esto se hace por si detectas un error en la actualización que no te deje compilar, puedas restaurar el motor a su estado anterior y te permita seguir desarrollando el juego hasta que se solucionen esos errores en el repositorio.

Listo, ya tienes el motor actualizado a la última versión.

## Actualizar manualmente

En caso de que no puedas actualizar usando la aplicación anterior, puedes simplemente descargar el repositorio desde _GitHub_ y sustituir solamente los siguientes ficheros:

* _**game.bas**_ (en la raiz del repositorio)
* contenido de la carpeta _**/dev/engine/**_


