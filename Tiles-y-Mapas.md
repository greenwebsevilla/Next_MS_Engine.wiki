Para crear mapas en _Next_MS_Engine_, vamos a usar el editor de mapas _**Tiled**_ (que ya deberías tener instalado, si no, ve a la sección 3), pero antes de eso, debemos crear un conjunto de gráficos para dibujar nuestros mapas: un **tileset**.

# Tilesets

Los tilesets son el conjunto de tiles (casillas de 16x16) que se usan para crear los mapas del juego.

A efectos prácticos, son como los spritesets tango a nivel del PNG, como en el formato al que los exportaremos (.spr). O sea, que todo lo que has aprendido en la sección anterior te sirve para ésta.

Entonces, ¿dónde está la diferencia? Veamos algunas:

1. A la hora de exportarlos, debemos sobre escribir esta vez el fichero _mi_proyecto/data/spr/tiles_0.spr_
2. Al igual que en los spritesets de enemigos, podemos crear tantos tilesets como queramos, solo hay que exportarlos con el formato tiles_**X**.spr siendo **X** un número entero.

Esto te puede servir, por ejemplo, para tener un tileset para cada mapa o bien compartir uno para varios mapas que formen un "mundo" y crear otros diferentes para cada "mundo" o "zona", eso ya es a tu elección. 

Todo eso se puede configurar en el motor.

3. 