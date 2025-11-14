El motor _Next_MS_Engine_, al igual que pasa en el framework MK1 en el que se basa, tiene una serie de ficheros donde podemos escribir nuestro propio código (lo llamaremos _código custom_) para conseguir ampliar las características del juego que el motor ofrece por defecto. 

El código debe ser escrito en _ZX Basic_, _Sinclair Basic_ e incluso en ensamblador _Z80_.  Todos estos lenguajes los entiende el compilador. También podemos usar una serie de **variables y comandos simplificados** que el motor lleva de serie para facilitar la programación de las nuevas rutinas (ver siguiente capítulo).

Ya hemos comentado en el capítulo anterior que estos ficheros de _código custom_ se encuentran en la carpeta **_/dev/my/_** y a su vez, se clasifican en otras 3 subcarpetas, a excepción del fichero _extra_functions.bas_

![custom_code_root.png](https://raw.githubusercontent.com/greenwebsevilla/Next_MS_Engine/refs/heads/main/utils/resources/custom_code_root.png)

Cada fichero tiene un propósito e inyecta el código en una parte determinada del motor: 

- Los ficheros de la carpeta **_/enemies_cc/_** afectan a las rutinas de los enemigos
- Los que están en **_/player_cc/_** afectan a las del jugador 
- Los que contiene la carpeta **_/game_cc/_** insertan código en diferentes puntos del juego (pantalla de título, antes o durante el bucle principal del juego, etc.). 
- Y aparte de las carpetas, está el fichero _extra_functions.bas_, en el que podemos crear nuestras propias funciones o subrutinas que podremos llamar desde el resto de ficheros de _código custom_.

Veamos como afectan cada uno de los ficheros:

###enemies_cc

* **_enems_start.bas_**: este código se ejecuta al crearse el enemigo por primera vez y al reaparecer (respawn).
* **_enems_loop.bas_**: este código se ejecuta una vez por cada frame de juego para cada enemigo activo.
* **_enems_collisions.bas_**: este código se ejecuta cuando un enemigo colisiona con el jugador. Se puede ver un ejemplo comentado en el propio fichero para hacernos una idea de su posible utilidad.
* **_enems_before_hit.bas_**: este código se ejecuta justo antes de que un enemigo sufra daño.
* **_enems_after_hit.bas_**: este código se ejecuta justo después de que un enemigo haya sufrido daño.
* **_enems_die.bas_**: este código se ejecuta cuando un enemigo pierde toda su energía y muere.

###player_cc

* **_player_damaged.bas_**: este código se ejecuta cuando el jugador sufre algun tipo de daño.
* **_player_dies.bas_**: este código se ejecuta cuando el jugador muere.
* **_animations.bas_**: este código se ejecuta una vez por frame y asigna las animaciones al jugador (ver capítulo anterior).

###game_cc

* **_after_load.bas_**: este código se ejecuta justo al cargar el juego, antes de que aparezca la pantalla de título.
* **_before_game.bas_**: este código se ejecuta justo después de la pantalla de título, antes de empezar una partida.
* **_before_game_loop.bas_**: este código se ejecuta justo antes del bucle principal del juego.
* **_before_entering_map.bas_**: este código se ejecuta justo antes de entrar en un mapa, ya sea al comienzo de la partida como al cambiar de niveles o zonas.
* **_ingame_routines.bas_**: este código se ejecuta una vez por frame y se usa para añadir rutinas extras al motor, por ejemplo para detectar zonas concretas como puertas, imprimir textos, cambiar de música en una situación determinada, etc, etc.
* **_time_up.bas_**: este código se ejecuta cuando el tiempo del temporizador llega a 0.
* **_stage_clear.bas_**: este código se ejecuta cuando un nivel es superado. Esto se consigue mediante el comando _**STAGE_CLEAR**_, que veremos en el capítulo siguiente que describe los **_comandos simplificados_** que el motor lleva de serie para facilitar la programación de nuevas rutinas.
* **_hud.bas_**: este código sirve para personalizar el marcador (hud), en el ejemplo que viene por defecto se usa para imprimir los textos del marcador (ENERGY, LIVES, SCORE...).
* **_game_ending.bas_**: este código se ejecuta cuando el juego llega a su final. Aquí podemos programar un final a tu gusto, ya sea simplemente con una imagen o añadiendo textos como en el ejemplo.


> IMPORTANTE: esta sección puede ir cambiando conforme evoluciones el motor, por lo que se podrían añadir nuevos ficheros de código custom a medida que se vean nuevas necesidades. Visita de vez en cuando esta wiki para ver las novedades que pudieran incorporarse.









