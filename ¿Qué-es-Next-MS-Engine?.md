Welcome to the Next_MS_Engine wiki!


**Next MS Engine** es un motor para hacer juegos para ***ZX Spectrum Next***. Está programado en _**ZX Basic**_ de **Boriel** (Jose Rodriguez - https://boriel.com/pages/the-zx-basic-compiler.html) más las librerías _**Nextlib**_ de **em00k** (David Saphier). Además, se incluyen las herramientas necesarias para crear los ficheros gráficos y mapas y exportarlos al formato que maneja el propio motor. 

<img src="https://github.com/greenwebsevilla/Next_MS_Engine/blob/main/utils/resources/captura_demo.gif">  <img src="https://github.com/greenwebsevilla/Next_MS_Engine/blob/main/utils/resources/captura_demo2.gif"> <img src="https://github.com/greenwebsevilla/Next_MS_Engine/blob/main/utils/resources/topdown.gif">


El origen de este motor es una versión reducida y reprogramada del motor _MK1_ de los _**Mojon Twins**_ (https://github.com/mojontwins/MK1) que sirvió para portar el juego _Shovel Adventure_ al _Spectrum Next_. Partiendo de él, se fueron añadiendo funcionalidades extra, algunas también existentes en el MK1 pero hechas desde cero en el lenguaje _ZX Basic_ y aprovechando las características del _Next_.

# Características del motor:

 - **Configuración del player**: velocidades, salto, gravedad, disparo, energía, vidas, inercia, caja de colisión, etc
 - **Acepta mapas _Tiled_ (tmx)** de hasta 256 tiles de ancho y hasta 256 tiles de altura siempre que el tamaño total no supere los 16382 tiles en total.
 - **Scroll horizontal**. Verticalmente el mapa se recorrerá cambiando de "_planta_" al salir de la pantalla por arriba o por abajo.  
 - Configuración de la **cámara**.
 - **Conexiones entre mapas** personalizables. 
 - **Tilesets de hasta 128 tiles de 16x16 por mapa**.
 - **Hasta 64 imágenes de 16x16 para el sprite del player**.
 - **Hasta 64 imágenes de 16x16 para sprites de enemigos y objetos por mapa**.
 - Posibilidad de usar **sprites de 16x32**.
 - **Configuración de enemigos**.
 - 4 tipos de **enemigos preprogramados**.
 - **Plataformas móviles** y **objetos recolectables** preprogramados.
 - **Personalización del hud**.
 - **Tile animados** para tener fondos más atractivos.
 - **Temporizador**.
 - Uso de **2xAY** (música y sonidos FX por separado).

# Como empezar

Para trabajar necesitaremos descargar lo siguiente:

**- Nextbuild**: contiene las librerías Nextlibs y el compilador _ZX Basic_ de _Boriel_. Puedes descargar la versión 7 en el repositorio del autor (https://github.com/em00k/NextBuild) o bien descargar el fork que hice con algunas modificaciones en las librerías Nextlib adaptadas al motor: https://github.com/greenwebsevilla/NextBuild_for_MS_Engine -**Te recomiendo esta última opción al ser el entorno de trabajo usado para desarrollar el motor y mis otros juegos**. Si no, siempre puedes descargar el original y actualizar el fichero _**nextlib.bas**_ posteriormente.

**- CSpect**: es un emulador de Spectrum Next que usaremos para ir probando los avances del desarrollo sin tener que copiar los ficheros a hardware real cada vez. Se descargará de la web oficial: https://mdf200.itch.io/cspect

**- Visual Studio Code**: será nuestro editor de código y desde el que abriremos nuestro motor para aprovechar todas las ventajas que nos brinda Nextbuild. Descargalo gratis de aqui: https://code.visualstudio.com/download

**-Tiled map editor**: lo usaremos para crear nuestros mapas y colocar enemigos, al jugador y objetos en él. Se puede bajar gratuitamente desde: https://www.mapeditor.org/download.html

**- Aseprite**: este editor y animador de pixel art es el que recomiendo. Es de pago, pero merece muchísimo la pena pagar por él si vas a trabajar con ficheros dirigidos al _Next_, ya que tenemos además una serie de plugins exclusivos para el manejo de paletas, exportar a formatos _Next_ y convertir imágenes a la paleta del Next. 
Cómpralo y descárgalo aquí: https://www.aseprite.org/

Si no quieres usar Aseprite y prefieres tu editor de confianza, deberás tratar tus gráficos en la herramienta online de Remy Sharp: https://zx.remysharp.com/sprites/ para exportarlas en el formato correcto. Es igual de válido pero personalmente, habiendo trabajado con ambas opciones, prefiero tener todo en Aseprite y no depender de una conexión a internet. También es cierto que Remy tiene algunas herramientas extra interesantes como el editor de sonidos FX, creador de ficheros BAS, etc. 

**- Plugins para Aseprite** by **_Pandapus_** (Paul "Spectre" Harten). Descárgalos de https://github.com/spectrepaul/blog/tree/main/ZX%20Spectrum%20Next%20-%20Using%20Aseprite
Y visita la web del autor para saber que nos ofrecen esos plugins: https://www.pandapus.com/2025/09/zx-spectrum-next-using-aseprite.html
