Por defecto, los sprites se pintan sobre la capa de fondo (tiles). Pero igual queremos hacer que ciertas partes del escenario tapen a los sprites, o que éstos pasen "por detrás" de esos tiles. 

Esto en Next se puede hacer gracias a la prioridad de pintado de los colores de la paleta de fondo. Cada color de esta paleta tiene un byte extra que determina si se debe pintar sobre los sprites, o detrás de ellos. Independientemente de lo que hayas puesto en el registro 0x15, que es el que determina el orden predeterminado de pintado de las capas.

PASOS A SEGUIR:

1) en primer lugar, hay que descomentar en config.bas el **CUSTOM_PALETTE**, que está al principio del fichero.
2) luego, necesitamos duplicar la paleta default.pal (dentro de _data/pal/_) dos veces, una copia la llamamos **sprites.pal** y la otra **tiles.pal**
3) ahora nos vamos a ASEPRITE y abrimos este plugin, que nos pide una paleta. Abrimos la paleta _tiles.pal_

<img width="645" height="604" alt="image" src="https://github.com/user-attachments/assets/ea9c43ba-952e-4b0a-9d7a-03c7a0a345b6" />

4) Iremos seleccionando los colores que queramos que "oculten" a los sprites, uno a uno, y pulsando TAG en cada uno de ellos. Los colores se van marcando con un borde.

<img width="503" height="645" alt="image" src="https://github.com/user-attachments/assets/0e01df21-0da8-44e5-87d3-9ebd4cf85acf" />

5) cuando tengamos todo listo, le damos a EXPORTAR y sobreescribimos _tiles.pal_ dentro de _data/pal/_

Listo, ahora esos colores se pintarán encima de la capa de sprites, ocultándolos

Ni que decir tiene que no hay por qué usar la paleta default como base, pero si ya has empezado el juego usándola, es más cómodo partir de ella para no liarla demasiado con los colores. De manera que podemos reservar unos pocos colores de esta paleta para pintar los tiles que vayan a ocultar a los sprites.

Eso si, para cambiar los colores no se puede hacer desde aquí, para eso tenemos que editar la paleta antes en el PNG de los tiles, por ejemplo. Y luego usar el plugin de exportar paleta, ya con los colores cambiados. 

<img width="627" height="113" alt="image" src="https://github.com/user-attachments/assets/9b81ec99-f0eb-43bc-8276-a5461a366552" />

De hecho esto último es lo primero que habría que hacer, puesto que cada vez que exportamos la paleta desde el PNG, se pierden todos los TAG que hayamos hecho antes con el otro plugin. Ojo a esto!!

