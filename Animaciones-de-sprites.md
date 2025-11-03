En este capítulo vamos a ver como cambiar las animaciones tanto del player como de los enemigos. Para ello vamos a empezar a ver un poco de código custom.

En _Next_MS_Engine_ hay una serie de ficheros en _**/dev/my/custom_code/**_ que sirven para añadir código al motor sin tocar nada del núcleo del mismo, de forma que podrás actualizar cambios futuros sin afectar al código que hayas escrito simplemente **respetando** la carpeta "_/dev/my/_" al completo y sobre escribiendo la carpeta "_/dev/engine/_".

Dentro de _custom_code_ tenemos 3 carpetas y un fichero. Ya los explicaremos en detalle en el capítulo de custom code, pero por ahora tienes que saber que los ficheros custom están clasificados en 3 carpetas: enemigos, player y juego, dependiendo de a que parte del motor afecten.

Para definir las animaciones del player, tenemos el fichero **_animations.bas_** dentro de _/player_cc/_, lo abriremos en VSC y debemos ver algo así:

´´´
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
´´´