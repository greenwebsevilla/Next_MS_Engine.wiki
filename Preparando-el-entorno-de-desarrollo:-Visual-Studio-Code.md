1. Para empezar, deberías tener ya instalado _**Visual Studio Code**_ (_VSC_). Si no, vuelve a la página _HOME_ y encontrarás el enlace para descargarlo.

***

2. Ahora, descarga _NextBuild v7_ desde el _GitHub_ de _em00k_ o desde mi fork: https://github.com/greenwebsevilla/NextBuild_for_MS_Engine y sigue estos pasos:

* Copia _NextBuild_ a tu disco por ejemplo en _C:/NextBuild-master_ (procura que no haya ninguna carpeta en la ruta cuyo nombre tenga espacios)

* Descarga CSpect desde su web oficial y copia todo el contenido a la carpeta _NextBuild-master/Emu/CSpect/_. Esta es la web de CSpect: https://mdf200.itch.io/cspect

* Descarga _Next_MS_Engine_ desde el repositorio (https://github.com/greenwebsevilla/Next_MS_Engine) y mételo en una carpeta con el nombre de tu proyecto. Por ejemplo "__mi_juego__" 

* Copia o mueve esa carpeta dentro de la carpeta "_**Sources**_" de NextBuild:

![alt](https://raw.githubusercontent.com/greenwebsevilla/Next_MS_Engine/refs/heads/main/utils/resources/carpeta_sources.png)

* En _VSC_ haz click en _Archivo->Abrir Carpeta_ y selecciona la carpeta "_mi_juego_" (o la que hayas creado).

* **Esperar** a que te pida **instalar extensiones** y aceptar.

***

3. Por último, selecciona el fichero "_**game.bas**_" en _VSC_. 

Compila pulsando _**Ctrl+May+B**_ y espera a que termine. Si no hay fallos, el emulador _CSpect_ debería abrirse y ejecutar el juego demo que viene por defecto en _Next_MS_Engine_.

> **IMPORTANTE**: Siempre que vayas a compilar el programa tienes que tener seleccionada la pestaña del fichero _**game.bas**_ en _VSC_. Si estás en cualquier otro archivo, la compilación dará errores ya que el programa comienza en "game.bas". De igual forma, debes permanecer en ese archivo hasta que CSpect se abra, para que encuentre la ruta hasta el fichero _**game.nex**_ que se generará al compilar en la misma ruta.

***
