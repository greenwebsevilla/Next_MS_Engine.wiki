# Spritesets

Al conjunto de sprites en un mismo fichero PNG le llamaremos _spriteset_. En _Next_MS_Engine_ usaremos como mínimo 2 spritesets diferentes: uno para las animaciones del player (sprite que controlaremos) y otro para los enemigos, objetos y otros sprites que añadamos a gusto (si, podemos crear cosas con sprites). 

Cada uno de los spritesets puede contener **hasta 64 imágenes de 16x16 píxeles** cada una. Esas imágenes se usarán para dibujar los sprites en el juego. El _ZX Spectrum Next_ usa sprites de 16x16, así que es el tamaño mínimo que podemos usar. Para usar tamaños mayores, más adelante veremos como hacerlo.

![player_spriteset](https://raw.githubusercontent.com/greenwebsevilla/Next_MS_Engine/refs/heads/main/utils/resources/player_spriteset.png)

El los spritesets que el motor lleva por defecto, se usa el color de fondo (una especie de magenta) como color transparente del sprite, es decir, los píxeles de ese color no se pintan en la pantalla y se verá el fondo del juego (los tiles). Ese color "transparente" tiene una posición en la paleta de colores (en este caso es el color número 227) y se puede cambiar por cualquier otro siempre que luego lo indiquemos en el fichero de configuración del motor (config.bas) que veremos en un capítulo más adelante. De momento, déjalo así y prueba a pintar tus propios sprites sobre ese fondo magenta. Para el resto de pixeles del sprite, podemos usar cualquier color de la paleta que contiene el PNG. 

Cuando hayas cambiado algún sprite, por ejemplo el primero, que se usa cuando está parado el player, guarda los cambios y vamos a exportarlo al formato que soporta el _Next_. Para ello sigue estos pasos en _Aseprite_:

- Haz click en _File->Scripts->SpectrumNext_Spritesheet_Export_

![export sprites](https://raw.githubusercontent.com/greenwebsevilla/Next_MS_Engine/refs/heads/main/utils/resources/export_spritesheet.png)

- A continuación aparecerá una ventanita para elegir el tamaño del sprite y el número de colores de la paleta. Deberán valer 16 y 256 respectivamente:

![size and palette sprites](https://raw.githubusercontent.com/greenwebsevilla/Next_MS_Engine/refs/heads/main/utils/resources/sprite_size_paleta.png)

- Pulsamos _OK_, y ahora nos pide el número de sprites que vamos a exportar. Por defecto saldrá 64, que es el total que caben en el PNG. Lo dejamos así y pulsamos _OK_.
- Ahora, tenemos que seleccionar el archivo que vamos a reemplazar. Buscamos la ruta dentro de la carpeta de nuestro proyecto. Debería estar en _mi_proyecto/data/spr/player.spr_ Lo seleccionamos y nos preguntará si queremos sobreescribir. Le damos a "_Yes_" y luego a "_OK_" (importante este último click en OK). 
- Ya tenemos el spriteset del player actualizado. Para probarlo y ver nuestros cambios, basta con ir a la carpeta principal del proyecto y ejecutar el fichero _**Launch_Game.bat**_ y se abrirá _CSpect_ con nuestro juego.


