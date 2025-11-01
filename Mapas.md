# Tiled

Para construir nuestros mapas vamos a usar el programa editor de mapas Tiled. Es un programa mundialmente usado para este tipo de tareas, por lo que vamos a obviar en este tutorial que conoces lo básico del manejo del programa para importar los tilesets (PNG) y crear tus mapas. Solamente te daré unas indicaciones para que estos mapas sean totalmente compatibles con el motor:

- Los tiles (o patrones, como les llama Tiled en Español) deben ser de 16x16 píxeles.
- Los mapas no pueden medir más de 256 tiles de ancho
- Los mapas no pueden (por ahora) medir más de 12 tiles de alto, dependiendo de la altura del área de juego que reserves en tu juego (por defecto mide 11 tiles de alto). Más adelante veremos como configurar esto.
- Los mapas se deben guardar en la carpeta _Mapas/tmx/ con el formato siguiente: level_X.tmx siendo X el número de mapa, para que lo entienda el motor. Este número de mapa el motor lo entenderá como un nivel, o sea que si tienes 10 mapas diferentes, el motor los carga como niveles diferentes, con su tileset, su spriteset de enemigos y su música que habremos asociado en la configuración de los niveles. Ya lo veremos en la sección "Configurando el motor". 

> **NOTA**: que el motor considere los mapas como niveles no quiere decir que en tu juego un mismo nivel no pueda usar varios mapas. Podemos enlazar mapas que conformen un nivel, un mundo o lo que quiera que diseñes. Por ejemplo, podemos crear un nivel con 3 mapas, que sean 3 alturas o plantas y que el jugador suba o baje de un mapa a otro en determinados puntos del mapa (como escaleras, ascensores o huecos por los que meterse). 
 