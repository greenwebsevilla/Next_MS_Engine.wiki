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

* **PLAYER_Y**

* **PLAYER_VX**

* **PLAYER_VY**

* **PLAYER_X_IN_TILES**

* **PLAYER_Y_IN_TILES**

* **PLAYER_ENERGY**

* **PLAYER_LIVES**

* **PLAYER_IN_ZONE**

* **PLAYER_TOUCH_TILE_NUM**

* **PLAYER_TOUCH_TILE_TYPE**

* **SCORE_ADD**

* **REFILL_ENERGY**

* **PLAYER_DIE**

* **SET_PLAYER_ANIMATION**

* **PLAYER_STATUS**

* **PLAYER_EXTRA_TOP_BB**

## Estados del player

* ** PLAYER_JUMPING**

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