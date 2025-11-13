# Colocando cosas en el mapa

Llegó la hora de poner obstáculos al jugador. Vamos a colocar en el mapa enemigos y otros objetos. Y por supuesto, al jugador.

Tendremos abierto _Tiled_ con nuestro mapa. Lo primero es importar el spriteset de los enemigos que vayamos a usar en este mapa. Pulsaremos el icono de nuevo conjunto de patrones:

![nuevo_tileset.png](https://raw.githubusercontent.com/greenwebsevilla/Next_MS_Engine/refs/heads/main/utils/resources/nuevo_tileset.png)

Ahora le ponemos de nombre "sprites" tal cual, esto es MUY IMPORTANTE. Y seleccionamos el PNG en "Fuente". El resto debe quedar tal que así:

![import_sprites.png](https://raw.githubusercontent.com/greenwebsevilla/Next_MS_Engine/refs/heads/main/utils/resources/import_sprites.png)

Pulsamos OK y ya tendremos nuestros sprites cargados.

Ahora pulsaremos el icono del "_marcianito_" que nos abre el script "_**NMSE Enemy Creator**_":

![alt](https://raw.githubusercontent.com/greenwebsevilla/Next_MS_Engine/refs/heads/main/utils/resources/icon_enemies.png)

Si da algún tipo de error es porque el tileset (conjunto de patrones) no tiene el nombre correcto (sprites) o sencillamente no existe aún.

***

Se nos abrirá esta ventanita con un pequeño formulario que nos pedirá varios datos acerca del enemigo u objeto que queramos añadir:

![enemy_creator.png](https://raw.githubusercontent.com/greenwebsevilla/Next_MS_Engine/refs/heads/main/utils/resources/enemy_creator.png)

Expliquemos uno a uno:

**Enemy type**: aquí pondremos el tipo de enemigo u objeto que queramos crear. El motor viene con 4 tipos de enemigos predefinidos, un tipo para plataformas móviles y un objeto recolectable: 

* **Tipo 1. Patrollers**: enemigos que van de un lado a otro, de arriba a abajo o ambas cosas a la vez, dentro de unos límites definidos.
* **Tipo 2. Fantys** (homenaje al  MK1): son enemigos que "flotan" por el escenario y te persiguen.
* **Tipo 3. Saltarines**: enemigos que saltan y se desplazan de un lado a otro dentro de los límites definidos.
* **Tipo 4. Oscilantes**: enemigos que van de un lado a otro dentro de los límites definidos pero que además tienen un movimiento oscilante vertical. 
* **Tipo 49. Plataformas móviles**: sobre las que se puede subir el player, se mueven igual que los patrollers (tipos 1).
* **Tipo 50. Objeto recolectable**: permanecen quietos y se pueden recoger si los tocamos.


En la demo que trae el motor por defecto se pueden apreciar todos los tipos de enemigos, plataformas y objetos por defecto.

Además, hay un tipo especial **para colocar al player** en la posición inicial que queremos que aparezca en el mapa: el **tipo 255**.

El resto de valores entre 1 y 255 están disponibles para crear nuevos tipos de enemigos, objetos o lo que se te ocurra que pueda usar un sprite.

***

**Base Sprite**: es la imagen base de las que se usan para el enemigo. Hay que poner la primera que use, por ejemplo, en el enemigo saltarín se usa la imagen 8 (los tiles y sprites de tiled se cuentan comenzando por el 0 SIEMPRE). 

Para mayor comodidad, antes de abrir el _NMSE Enemy Creator_ podemos seleccionar la casilla del sprite base que vayamos a añadir y este campo aparecerá ya relleno y bloqueado. Prúebalo. 

> **NOTA**: A veces para salir del _NMSE Enemy Creator_ tendremos que seleccionar cualquier otro icono de Tiled como la selección de objetos o de tiles para que se desactive el icono de la herramienta.

***

**Enemy life**: la cantidad de energía que tiene el enemigo, es decir, cuantos impactos resiste antes de morir.

***

**X speed**: velocidad en el eje X (horizontal) en píxeles por fotograma. Normalmente va de 1 a 4 como mucho. El valor 0 lo dejaría quieto en este eje.

***

**Y speed**: velocidad en el eje Y (vertical) en píxeles por fotograma. Normalmente va de 1 a 4 como mucho. El valor 0 lo dejaría quieto en este eje.

***

Rellenamos estos campos y pulsamos OK:

Ahora el script nos pedirá 3 puntos que debemos seleccionar en el mapa: punto de Spawn (donde aparece el enemigo), Límite A (izquierdo) y Límite B (derecho).

![enemy_limits.png](https://raw.githubusercontent.com/greenwebsevilla/Next_MS_Engine/refs/heads/main/utils/resources/enemy_limits.png)

Tras definir los tres puntos, aparecerá el objeto enemigo asociado a otros dos objetos que definen los límites. Y si es el primero que añadimos, se habrán creado dos capas de objetos en Tiled automáticamente.
Estos **límites A y B** definen un **rectángulo** dentro del cual se moverá el sprite siempre que esté indicado en el código que respete esos límites, como los enemigos tipo 1,3,4 y las plataformas móviles, que están ya preprogramados (lo veremos mejor en el capítulo donde trataremos el código custom).

**IMPORTANTE**: asegúrate que tanto el punto de Spawn como los límites A y B de un enemigo u objeto, estén en una misma "_planta_" verticalmente del mapa, para que el motor no haga cosas raras. Por eso dijimos que es recomendable tener ajustada la rejilla principal (ver capítulo de Mapas).

**NOTA**: Para los tipos **50** (objetos recolectables) y **255** (posición del player), solo tenemos que pinchar una vez para posicionarlos en el mapa y una segunda vez para terminar la acción.
***

# Exportar los enemigos al juego

Esta parte es super fácil. Para incorporar o actualizar los enemigos, objetos u otros sprites que hayamos creado, solamente hay que repetir el procesado de los mapas. Es decir, pulsar el botón "**_Procesar mapas TMX_**" en la herramienta "_**Procesador de TMX**_". Por esto, te recomiendo que la dejes abierta cuando estés editando mapas o enemigos porque vas a necesitar procesar el mapa si quieres ver los cambios reflejados en el juego.

