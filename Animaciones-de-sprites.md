En este capítulo vamos a ver como cambiar las animaciones tanto del player como de los enemigos. Para ello vamos a empezar a ver un poco de código custom.

En _Next_MS_Engine_ hay una serie de ficheros en _**/dev/my/custom_code/**_ que sirven para añadir código al motor sin tocar nada del núcleo del mismo, de forma que podrás actualizar cambios futuros sin afectar al código que hayas escrito simplemente **respetando** la carpeta "_/dev/my/_" al completo y sobre escribiendo la carpeta "_/dev/engine/_".

Dentro de _custom_code_ tenemos 3 carpetas y un fichero. Ya los explicaremos en detalle en el capítulo de custom code, pero por ahora tienes que saber que los ficheros custom están clasificados en 3 carpetas: enemigos, player y juego, dependiendo de a que parte del motor afecten.

***

# Animaciones del jugador

Para definir las animaciones del player, tenemos el fichero **_animations.bas_** dentro de _/player_cc/_, lo abriremos en VSC y debemos ver algo así:

```
IF PLAYER_DYING
        SET_PLAYER_ANIMATION(8, 4,4,4,4)        ' ANIMATION DYING

ELSE IF PLAYER_JUMPING 
        SET_PLAYER_ANIMATION(8, 3,3,3,3)        ' ANIMATION JUMPING

ELSE IF PLAYER_WALKING
        SET_PLAYER_ANIMATION(8, 0,1,2,1)        ' ANIMATION WALKING

#ifdef ENABLE_UPDOWN_MOVE
  ELSE IF PLAYER_GOING_UP
        SET_PLAYER_ANIMATION(8, 3,3,4,4)        ' ANIMATION UP

  ELSE IF PLAYER_GOING_DOWN
        SET_PLAYER_ANIMATION(8, 0,0,3,3)        ' ANIMATION DOWN
#endif

ELSE
        SET_PLAYER_ANIMATION(8, 0,0,0,0)        ' ANIMATION IDLE
END IF
```

De aquí lo más importante es saber que el comando **_SET_PLAYER_ANIMATION_** es el responsable de decirle al motor que animación va a usar el player para cada situación. Estas situaciones se comprueban por una serie de IFs que, y esto es **MUY IMPORTANTE**, **deberíamos dejar en ese orden**, para que no haya problemas de interpretación del motor, debido al orden en el que "_pasan las cosas_" internamente.

_SET_PLAYER_ANIMATION_ va seguido de varios parámetros numéricos: 

- El primero de ellos, que por defecto siempre pone 8, es el número de frames que tarda en cambiar de una imagen a la siguiente de la animación, podríamos decir que es la **velocidad de animación**. 

- El resto de parámetros son la animación en sí, o sea, **la secuencia** de números que indican que sprites del spriteset del player componen dicha animación y en qué orden. En el ejemplo hay 4 imágenes diferentes para cada animación, esto es porque, como vimos en el capítulo anterior (_Configurando el motor_), habíamos definido ese número en la macro 

**#define MAX_FRAMES_PLAYER   4**

> **IMPORTANTE**: el motor viene preparado para aceptar un máximo de 8 imágenes por animación del player, por lo que esta macro puede valer como máximo 8.

Si queremos añadir o quitar fotogramas a las animaciones, deberemos cambiar este valor y ajustar el número de parámetros de las mismas en las distintas llamadas a _SET_PLAYER_ANIMATION_.

Como puedes ver, todas las llamadas a _SET_PLAYER_ANIMATION_ contienen el mismo número de fotogramas independientemente de que la animación use 4,2 o 1 imagen. 

Por ejemplo, la animación de saltar (' ANIMATION JUMPING) usa solamente una imagen, por eso los 4 parámetros de la secuencia de imágenes son 3. Mientras que las animaciones cuando el player se mueve arriba o abajo (si se activara la macro _ENABLE_UPDOWN_MOVE_), usan solo dos imágenes, así que repite una vez cada imagen y cambia el parámetro de velocidad a 4, el doble de rápido: 
```
SET_PLAYER_ANIMATION(4, 3,3,4,4)        ' ANIMATION UP
```
Otra opción, con idéntico resultado, sería esta:
```
SET_PLAYER_ANIMATION(8, 3,4,3,4)        ' ANIMATION UP
```
Es decir, mantener la velocidad en 8 y alternar los fotogramas 3 y 4 durante la secuencia.

***

# Animaciones de los enemigos (y objetos).



