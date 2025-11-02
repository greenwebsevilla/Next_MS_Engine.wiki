Este capítulo va a ser denso, pero es el corazón del _**Next_MS_Engine**_. Por lo tanto, pilla un café, té o coca-cola y siéntate tranquilo a leerlo.

***

Las opciones que te da el motor vienen configuradas en el fichero "**_config.bas_**" que se encuentra dentro de "_/dev/my/_".  Ábrelo en VSC que vamos a explicar cada una de las opciones que lleva.

# ¿Cómo funciona el fichero de configuración?

Básicamente, el fichero es una lista de #defines (MACROS) los cuales pueden indicar al motor:

- **Que active o desactive una característica**: esto se consigue comentando o descomentando dicha macro. En ZX Basic, los comentarios se ponen empezando la línea con el signo **'** (en la tecla ? a la derecha del 0 en teclados españoles). Por ejemplo, la macro _#define PLAYER_CAN_FIRE_ activa el disparo del jugador, si tu juego lo va a usar.

- **Definir un valor fijo**: por ejemplo, la macro _#define BULLET_SPRITE 63_ define el número del sprite que va a ser la bala del disparo, en este caso, el sprite 63 del spriteset del player.

- **Ambas cosas al mismo tiempo**: por ejemplo, la macro _#define PLAYER_GRAVITY 16_, si **no está** comentada, activa la gravedad para el player (tiende a bajar hasta encontrar suelo) y además, el número 16 indica la aceleración que va a aplicar. 

> NOTA: Los valores de aceleración y velocidades en los parámetros del player están en una escala 6 bits desplazados a la izquierda (<<6), por tanto su valor real en la escala de píxeles en pantalla es 64 veces menor. Por ejemplo, esos 16 de gravedad equivalen a que el player sufre una aceleración de caída de 16/64 píxeles por frame. O sea, 0.25 px/frame.

***

