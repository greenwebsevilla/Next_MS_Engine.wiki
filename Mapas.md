# Tiled

Para construir nuestros mapas vamos a usar el programa editor de mapas **Tiled**. Es un programa mundialmente usado para este tipo de tareas, por lo que vamos a obviar en este tutorial que conoces lo básico del manejo del programa para importar los tilesets (PNG) y crear tus mapas. Solamente te daré unas indicaciones para que estos mapas sean totalmente compatibles con el motor:

- Los tiles (o patrones, como les llama Tiled en Español) deben ser de 16x16 píxeles.
- Los mapas **no pueden medir más de 256 tiles de ancho**
- Los mapas **no pueden medir más de 256 tiles de alto**. Verticalmente el mapa se dividirá en "_plantas_", que cambiarán al salir de la pantalla por arriba o por abajo. 
- El total de tiles del mapa (ancho x alto) **no puede superar los 16382 tiles**, que son los bytes reservados para almacenar el mapa.
- Los mapas tienen que tener **una sola capa de tiles**, no puede haber más de una porque al procesarlos solo guardaría la última que detecte el procesador de TMX.
- Los mapas **se deben guardar en la carpeta "_Mapas/tmx/"** con el formato siguiente: level_**X**.tmx siendo **X** el número de mapa, para que lo entienda el motor. El primer mapa que se carga en el juego es el 0. Este número de mapa el motor lo entenderá como un nivel, o sea que si tienes 10 mapas diferentes, el motor los carga como niveles diferentes, con su tileset, su spriteset de enemigos y su música, que habremos asociado en la configuración de los niveles. Ya lo veremos en la sección "_Configurando el motor_". 

> **NOTA**: que el motor considere los mapas como niveles no quiere decir que en tu juego un mismo nivel no pueda usar varios mapas. Podemos enlazar mapas que conformen un nivel, un mundo o lo que quiera que diseñes. Por ejemplo, podemos crear un nivel con 3 mapas, que sean 3 zonas diferentes y que el jugador entre o salga de un mapa a otro en determinados puntos del mapa (como puertas, ascensores o huecos por los que meterse. Puedes enlazar los mapas como quieras). 

Por último, como recomendación, activa la rejilla del mapa en Tiled (Ver -> Mostrar rejilla) y el ajuste a la rejilla (Ver -> Ajustando -> Ajustar a la rejilla). También es conveniente definir la rejilla principal en Tiled, de esta forma veremos bien las diferentes alturas del mapa mejor. Pondremos las dimensiones del área de juego en tiles:

![major_grid.png](https://raw.githubusercontent.com/greenwebsevilla/Next_MS_Engine/refs/heads/main/utils/resources/major_grid.png)

# Procesado de los mapas

Para poder usar nuestros mapas, tenemos que procesar los ficheros TMX que tendremos en la carpeta _Mapas/tmx/ para convertirlos en ficheros binarios que el motor leerá. Esto lo conseguiremos con la herramienta _**Procesador_TMX.exe**_ que encontraremos en la carpeta "_Mapas/" 
 
> NOTA: si no usas Windows, tienes el fichero Python en la carpeta "utils" con el código fuente de la herramienta.

![tmx_processor.png](https://raw.githubusercontent.com/greenwebsevilla/Next_MS_Engine/refs/heads/main/utils/resources/tmx_processor.png)

Si abrimos el programa, nos aparecerá una interfaz simple que nos pide 3 rutas:

- La carpeta donde tenemos nuestros mapas (_Mapas/tmx/) 
- La carpeta donde se guardarán los binarios (/data/bin/maps/)
- Una tercera opción para exportar a formato Mappy que no usaremos. **OLVÍDALA, la quitaremos próximamente**.

Selecciona las dos primeras rutas y se guardarán en un fichero de configuración que se creará para no tener que hacer esto nunca más.

Ahora, pulsa en el botón "**_Procesar mapas TMX_**" y los mapas se procesarán automáticamente.

Prueba ahora a ejecutar tu juego con **_Launch_game.bat_** para ver los cambios en tus mapas.
 