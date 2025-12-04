Para crear mapas en _Next_MS_Engine_, vamos a usar el editor de mapas _**Tiled**_ (que ya deberías tener instalado, si no, ve a la sección 3), pero antes de eso, debemos crear un conjunto de gráficos para dibujar nuestros mapas: un **tileset**.

# Tilesets

Los tilesets son el conjunto de tiles (casillas de 16x16) que se usan para crear los mapas del juego.

A efectos prácticos, son como los spritesets tango a nivel del PNG, como en el formato al que los exportaremos (.spr). O sea, que todo lo que has aprendido en la sección anterior te sirve para ésta.

![Tileset](https://raw.githubusercontent.com/greenwebsevilla/Next_MS_Engine/refs/heads/main/utils/resources/tileset.png)

Entonces, ¿dónde está la diferencia? Veamos algunos aspectos de los tilesets:

1. A la hora de exportarlos, debemos sobre escribir esta vez el fichero _/mi_proyecto/data/spr/tiles_0.spr_
2. Al igual que en los spritesets de enemigos, podemos crear tantos tilesets como queramos, solo hay que exportarlos con el formato **_tiles_X.spr_** siendo **X** un número entero.

Esto te puede servir, por ejemplo, para tener un tileset para cada mapa o bien compartir uno para varios mapas que formen un "mundo" y crear otros diferentes para cada "mundo" o "zona", eso ya es a tu elección. 

Todo eso se puede configurar en el motor.

3. **Un tileset puede contener hasta 128 tiles (se numeran del 0 al 127)**, a diferencia de los spritesets, que tenían 64 imágenes.

4. Los tiles pueden animarse, para tener fondos con cierto movimiento que le de más "vidilla". Los tiles que se vayan a animar van al final del tileset. Observa como los "fotogramas" que componen la animación del agua de las cascadas están puestos del tile 124 al 127. En el motor se puede configurar cuantos fotogramas componen las animaciones de tiles y cada cuantos _frames_ cambia el dibujo.

5. Los tiles, para el motor, tienen diferentes comportamientos, de forma que pueden ser:

* **bloques traspasables** (tipo 0): los personajes (sprites) pasan por delante de ellos sin ningún efecto.
* **bloques dañinos o pinchos** (tipo 1): si contactamos con ellos, el player sufre daño.
* **bloques plataforma** (tipo 4): son traspasables en todos los sentidos menos desde arriba hacia abajo, de forma que el player se puede "subir" a ellos, de ahí su nombre.
* **bloques sólidos** (tipo 8): los personajes no pueden atravesarlos y chocan contra ellos.

* **bloques escalera** (tipo 2): el jugador puede trepar por ellos.

> **NOTA**: Esta numeración viene heredada del MK1, para comodidad de los que ya lo conocieran de antes.

# Asignar comportamiento a los tiles (beh)

Para asignar un comportamiento a cada tile, se incluye una herramienta llamada _**Tiles_Behaviour.exe**_ dentro de la carpeta "_\_Mapas_" 

> Nota: si no usas Windows, tienes el fichero _Python_ en la carpeta "_utils_" con el código fuente de la herramienta.

Esta herramienta nos permitirá asignar, de manera visual, el tipo de comportamiento de cada tiles de nuestros tilesets, y luego exportar esa información a un archivo binario que guardaremos.

Si la ejecutamos, se nos abre una pequeña aplicación con solo 3 opciones:

- **Abrir PNG**: para cargar nuestro PNG del tileset. Cuando lo abramos, te pedirá el tamaño de los tiles (16) 

![size](https://raw.githubusercontent.com/greenwebsevilla/Next_MS_Engine/refs/heads/main/utils/resources/tiles_beh_size.png)

y daremos a OK. Entonces se verán los tiles en pantalla con un número sobre escrito encima de cada uno de ellos.

![numeros_beh_sobre_tiles.png](https://raw.githubusercontent.com/greenwebsevilla/Next_MS_Engine/refs/heads/main/utils/resources/numeros_beh_sobre_tiles.png)

> Nota: si ya has usado ese PNG anteriormente, te detectará que ya hay un binario asociado a ese PNG y te preguntará si quieres usarlo, de forma que no tendrás que asignar los comportamientos desde cero, sino modificar lo que ya habías hecho.

Ahora solo tenemos que ir pinchando los tiles a los que queramos cambiar su comportamiento (por defecto todos son tipo 0, o traspasables) e introducir el valor nuevo: 1, 2, 4 u 8 y pulsar OK.

![enter_new_beh.png](https://raw.githubusercontent.com/greenwebsevilla/Next_MS_Engine/refs/heads/main/utils/resources/enter_new_beh.png)

- **Importar BIN**: si ya tienes un fichero binario con los comportamientos de los tiles o de otro tileset que quieras reutilizar, puedes importarlo con esta opción y aparecerán los numeritos encima de los tiles correspondientes.

- **Guardar BIN**: con esta opción guardaremos el fichero bin en la siguiente ruta:

_/mi_proyecto/data/bin/beh/beh**X**.bin_  siendo X el número del tileset al que se aplican estos comportamientos. 

> **IMPORTANTE**: todos estos nombres de ficheros hay que respetarlos (**_behX.bin_, _tiles_X.spr_, _enemies_X.spr_**), porque el motor va a buscarlos por esa nomenclatura y no otra, si cambiamos algún fichero a un nombre que no cumpla esos formatos obtendremos un error de carga cuando el juego necesite cargar alguno de ellos.

### Tiles especiales tipo escalera (tipo 2)

Estos tiles se pueden activar o desactivar si no se van a usar (ver capítulo configurando el motor).

Si quieres usarlos, debes saber que estos tiles son traspasables en principio, y se activan como escaleras cuando el jugador está sobre ellos y pulsa arriba o abajo. 

Para poner una escalera, debemos usar estos tiles tipo 2 pero siempre debería ir un tile tipo 4 (plataformas) en su parte superior, para que el jugador pueda caminar sobre ella sin caer por el hueco.

![escaleras.png](https://raw.githubusercontent.com/greenwebsevilla/Next_MS_Engine/refs/heads/main/utils/resources/escaleras.png)

Si has entendido esta sección bien, vamos a pasar a ver como crear y exportar los mapas.

