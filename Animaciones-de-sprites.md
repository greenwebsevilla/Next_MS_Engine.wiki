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

De aquí lo más importante es saber que el comando **_SET_PLAYER_ANIMATION_** es el responsable de decirle al motor que animación va a usar el player para cada estado. Estas situaciones se comprueban por una serie de IFs que, y esto es **MUY IMPORTANTE**, **deberíamos dejar en ese orden**, para que no haya problemas de interpretación del motor, debido al orden en el que "_pasan las cosas_" internamente. Para ver los diferentes estados que puede tener el player, consultar el capítulo 13 (https://github.com/greenwebsevilla/Next_MS_Engine/wiki/Custom-code-II:-variables-y-comandos-simplificados#estados-del-player)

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
Otra opción, con idéntico resultado, pero más óptimo, sería esta:
```
SET_PLAYER_ANIMATION(8, 3,4,3,4)        ' ANIMATION UP
```
Es decir, mantener la velocidad en 8 (por lo que se cambiará menos veces la imagen) y alternar los fotogramas 3 y 4 durante la secuencia.

***

# Animaciones de los enemigos (y objetos).

En el caso de los enemigos y objetos, también podemos definir sus animaciones según el estado en el que se encuentre, pero para ello no escribiremos en un solo fichero, sino que dependiendo de a que estado queramos asignarle la animación, tendremos que usar uno determinado. Vamos a ver cuales:

### Animación normal

Es la animación por defecto del enemigo, o sea, cuando está "vivo" y moviéndose (por lo general).

Esta animación se define en el fichero **_enems_start.bas_**. Si lo abrimos en VSC veremos algo así:

```
IF ENEMY_TYPE = 1 THEN                   'PATROLLERS'
    ENEMY_ANIMATION(2,8,    0,1) 

ELSEIF ENEMY_TYPE = 2 THEN               'FANTYS'
    ENEMY_ANIMATION(2,6,    0,1)

ELSEIF ENEMY_TYPE = 3 THEN               'JUMPERS'
    ENEMY_ANIMATION(4,4,    0,1,2,3)

ELSEIF ENEMY_TYPE = 4 THEN               'OSCILLATORS'
    ENEMY_ANIMATION(2,4,    0,1)

END IF
```
Es el código que asigna la animación a cada uno de los tipos de enemigos que vienen por defecto en el motor. 
En este caso, la macro que se usa para asignar animaciones es _**ENEMY_ANIMATION**_, que tiene varios parámetros que podemos variar y es algo diferente a la macro del player:

- El primer valor es el número de fotogramas que vamos a usar en la animación (hasta 8).
- El segundo valor es el número de frames que pasan entre una imagen y la siguiente, o sea, la velocidad de animación.
- El resto de valores serán la secuencia de imágenes de la animación. En este caso pondremos solo los frames que se vayan a usar en la animación. Si, es diferente que en el player, por ahora funciona así.

> Pero OJO, **la secuencia números de imágenes relativos al sprite base de cada enemigo** (el sprite base es el número de sprite que indicamos en Tiled cuando lo añadimos al mapa). Esto es importante, veámoslo con un ejemplo:
>  
> - Si creo un enemigo en el mapa del **tipo 1** con el **sprite base 4**.
> - y la **animación normal** es _ENEMY_ANIMATION(2,8, 0,1)_
> - estaremos creando una animación de **2 imágenes**, que cambia **cada 8 frames**, y va alternando entre los sprites **4 (4+0) y 5 (4+1)**. Es decir, 0 dejaría el número de sprite base y 1 añadiría uno al número base.



### Animación al sufrir daño

Podemos cambiar la animación para el momento en el que el enemigo recibe daño. Para eso, hay que añadirla en el fichero **_enems_before_hit.bas_** que si lo abrimos, veremos el siguiente código:

```
IF ENEMY_TYPE = 2 THEN               'FANTYS'
    ENEMY_ANIMATION(1,99,2) 'Animación golpeado'
END IF
```
Como vemos, en esta ocasión solo cambiamos la animación para el tipo de enemigos 2 (Fantys). Y concretamente hemos puesto un solo fotograma, el 2. En velocidad hemos puesto 99 porque realmente no vamos a cambiar nunca de imagen al ser un solo fotograma.

Pero ocurre una cosa. Después de recibir el daño, lo cual ocurre en pocos frames de juego, debemos recuperar la "animación normal" si el enemigo aún tiene energía. Para eso, lo vamos a definir en el fichero **_enems_after_hit.bas_**:

```
IF ENEMY_TYPE = 2 THEN               'FANTYS'
    ENEMY_ANIMATION(2,6,    0,1) 'Animación normal'
END IF
```

De esta forma, el enemigo recupera su estado normal tras ese breve instante "recibiendo daño".

### Animación al morir

Por último, podemos cambiar la animación para el momento en el que el enemigo muere. Para eso, hay que añadirla en el fichero **_enems_die.bas_** que si lo abrimos, veremos el siguiente código:

```
'ASIGNAR ANIMACION AL MORIR'
IF ENEMY_TYPE = 1 THEN                   'PATROLLERS'
    ENEMY_ANIMATION(1,99,2)

ELSEIF ENEMY_TYPE = 2 THEN               'FANTYS'
    ENEMY_ANIMATION(1,99,2)

ELSEIF ENEMY_TYPE = 3 THEN               'JUMPERS'
    ENEMY_ANIMATION(1,99,4)

ELSEIF ENEMY_TYPE = 4 THEN               'OSCILLATORS'
    ENEMY_ANIMATION(1,99,2)

END IF
```
Como se puede ver, a cada tipo de enemigo de los que trae el motor definidos se le asigna una sola imagen de "muerte".


***
