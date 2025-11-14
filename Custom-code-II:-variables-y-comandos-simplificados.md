A continuación veremos una lista de variables a las que podremos acceder desde los ficheros custom code y también una serie de comandos simplificados o funciones para realizar ciertas consultas o tareas de manera mucho más fácil e intuitiva. Para algunos se dan ejemplos de uso. Estas variables y comandos los vamos a organizar por categorías, agrupando los que tengan cierta relación, como por ejemplos aquellos/as que afectan o dependen del player.

***

## Generales

* **MODE256**

Comando. Cambia el modo gráfico del _Spectrum Next_ a 256x192.

* **MODE320**

Comando. Cambia el modo gráfico del _Spectrum Next_ a 320x256.

* **CROP_ULA**

Comando. Reduce el área visible de la capa ULA al primer tercio de pantalla (8 filas de caracteres), que es donde se muestra el HUD.

* **FULL_ULA**

Comando. Muestra la capa ULA completa. Durante el juego los dos tercios finales se usan para almacenar los datos del mapeado y enemigos. 

* **HIDE_SPRITES**

Comando. Oculta todos los sprites.

* **SHOW_SPRITES**

Comando. Vuelve a mostrar los sprites si previamente se han ocultado.

***

## Niveles

* **LEVEL_NUM**

Variable. Contiene el número del nivel actual.

```
IF LEVEL_NUM = 0
 ...
END IF
```

* **GOTOMAP (_num_, _x_, _y_)**

Función. Carga el mapa número _num_ y posiciona al player en las coordenadas _x,y_ en tiles.

* **STAGE_CLEAR**

Comando. Finaliza el nivel actual y muestra la pantalla de stage clear (o lo que se haya programado en el fichero _stage_clear.bas_).

* **END_GAME**

Comando. Finaliza el juego y muestra la pantalla de fin (o lo que se haya programado en el fichero _game_ending.bas_).

* **RESTART_LEVEL**

Comando. Reinicia el nivel actual, cargando de nuevo tanto el mapa como los enemigos y reiniciando la música.

***

## Player

* **PLAYER_X**
Variable. Guarda el valor de la coordenada X del player en píxeles.

* **PLAYER_Y**
Variable. Guarda el valor de la coordenada Y del player en píxeles.

* **PLAYER_VX**
Variable. Guarda el valor de la velocidad del player en el eje X. Si es positivo, se mueve hacia la derecha. Si es negativo, se mueve hacia la izquierda. Si es 0, el player está quieto horizontalmente.

* **PLAYER_VY**
Variable. Guarda el valor de la velocidad del player en el eje Y. Si es positivo, se mueve hacia abajo. Si es negativo, se mueve hacia arriba. Si es 0, el player está quieto verticalmente.

* **PLAYER_X_IN_TILES**
Variable. Guarda el valor de la coordenada X del player en tiles.

* **PLAYER_Y_IN_TILES**
Variable. Guarda el valor de la coordenada Y del player en tiles.

* **PLAYER_ENERGY**
Variable. Guarda el valor de la energía restante del player.

* **PLAYER_LIVES**
Variable. Guarda el número de vidas reatantes del player.

* **PLAYER_IN_ZONE (_x1_, _y1_, _x2_, _y2_)**
Función. Comprueba si el player se encuentra en una zona rectangular del mapa definida por las coordenadas de los tiles superior izquierdo e inferior derecho que definen dicho rectángulo. Devuelve TRUE o FALSE.

```
IF PLAYER_IN_ZONE(10,7,12,8) 'Si el jugador toca este área del mapa
   GOTOMAP(1,38,8) 'cargamos el mapa 1 y posicionará al player en el tile x=38, y=8
END IF
```

* **PLAYER_TOUCH_TILE_NUM**
Función. Devuelve el número de tile concreto dentro del tileset sobre el que se encuentra el player. 

```
IF PLAYER_TOUCH_TILE_NUM = 12 'Si el jugador está sobre un tile número 12, se cumple la condición
   ...
END IF
```

* **PLAYER_TOUCH_TILE_TYPE**
Función. Devuelve el tipo de tile (comportamiento) sobre el que se encuentra el player. 

```
IF PLAYER_TOUCH_TILE_TYPE = 5 'Si el jugador está sobre un tile del tipo 5, se cumple la condición
   ...
END IF
```

* **SCORE_ADD**

* **REFILL_ENERGY**

* **PLAYER_DIE**

* **SET_PLAYER_ANIMATION**

* **PLAYER_STATUS**

* **PLAYER_EXTRA_TOP_BB**

## Estados del player

* **PLAYER_JUMPING**

* **PLAYER_WALKING**
* **PLAYER_DYING**
* **PLAYER_GOING_UP**
* **PLAYER_GOING_DOWN**
* **PLAYER_ON_LADDER**

## Utilidades / Loop

* **TEXT(x,y,color,text)**
* **MUSIC**
* **SOUND**
* **STOP_MUSIC**
* **RESET_MUSIC**
* **PAUSA**
* **PRINT_TILE**
* **UPDATE_TILE**
* **DELETE_HUD**
* **DELETE_TEXT_AREA**
* **PRINT_HUD**
* **NEW_SPRITE**
* **TIMER_ON**
* **TIMER_OFF**
* **RESTART_TIME**
* **HALF_LIFE**

Ejecuta 

* **QUARTER_LIFE**

***

## Enemigos

* **ENEMY_TYPE**
* **ENEMY_STATUS**
* **NO_KILL**
* **KILL_SPRITE_NO_RESPAWN**
* **ENEMY_ANIMATION**
* **ENEMY_COUNTER**
* **ENEMY_VAR1**
* **ENEMY_VAR2**
* **ENEMY_VAR3**
* **ENEMY_VAR4**
* **ENEMY_VAR5**
* **ENEMY_SHOOT**
* **MOVE_ENEMY**
* **CHECK_ENEMY_LIMITS**
* **CHECK_ENEMY_TILES**
* **MOVE_FANTY**
* **ENEMY_ADD_GRAVITY**
* **ENEMY_IS_TOUCHING_GROUND**
* **ENEMY_BOUNCE**
* **MOVE_OSCILLATOR**
* **ENEMY_EXTRA_TOP_BB**

## Otras variables

* **TIME**

* **OBJECTS_NUMBER**
* **SCORE**
* **FIRST_TILANIM**