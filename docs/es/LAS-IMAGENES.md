# Lo que el cartucho dibuja

Debajo de cada imagen esta de donde sale y que se esta viendo.

![La pantalla de titulo, montada paso a paso como la monta el cartucho. El rotulo lo escribe 0x4B93 columna a columna desde la derecha, y la 'O' de PONG no es un tile: son dos sprites del mismo color en el mismo sitio. Cotejada contra la VRAM del emulador.](../imagenes/titulo.png)

*La pantalla de titulo, montada paso a paso como la monta el cartucho. El rotulo lo escribe 0x4B93 columna a columna desde la derecha, y la "O" de PONG no es un tile: son dos sprites del mismo color en el mismo sitio. Cotejada contra la VRAM del emulador.*

![La mesa. Su mitad derecha no esta guardada en el cartucho: se dibuja reflejando la izquierda byte a byte. Cero bytes de diferencia contra la VRAM del emulador.](../imagenes/pista.png)

*La mesa. Su mitad derecha no esta guardada en el cartucho: se dibuja reflejando la izquierda byte a byte. Cero bytes de diferencia contra la VRAM del emulador.*

![El menu de nivel, que va encima de la mesa ya montada. Los cinco valores -1, 3, 5, 7 y 9- salen de la tabla de 0x461F, y el cursor es el patron 0x88 puesto en la columna que ella dice.](../imagenes/nivel.png)

*El menu de nivel, que va encima de la mesa ya montada. Los cinco valores -1, 3, 5, 7 y 9- salen de la tabla de 0x461F, y el cursor es el patron 0x88 puesto en la columna que ella dice.*

![La hoja de patrones del segundo tercio. Arriba, la fuente: 45 tiles desde el 0x10, que es el codigo del '0'. Abajo, la mesa y su reflejo: donde uno pone KONAMI, el otro pone IMANOK.](../imagenes/tiles_pista_1.png)

*La hoja de patrones del segundo tercio. Arriba, la fuente: 45 tiles desde el 0x10, que es el codigo del '0'. Abajo, la mesa y su reflejo: donde uno pone KONAMI, el otro pone IMANOK.*

![El logotipo de la casa, que 0x4A2F dibuja subiendo una fila por pasada. No es una imagen guardada: son tres rachas de patrones CONSECUTIVOS -tres desde 0x40, once desde 0x43 y doce desde 0x4E- mas doce ceros que borran el rastro de la pasada anterior. Cero bytes de diferencia contra la VRAM del emulador.](../imagenes/logotipo.png)

*El logotipo de la casa, que 0x4A2F dibuja subiendo una fila por pasada. No es una imagen guardada: son tres rachas de patrones CONSECUTIVOS -tres desde 0x40, once desde 0x43 y doce desde 0x4E- mas doce ceros que borran el rastro de la pasada anterior. Cero bytes de diferencia contra la VRAM del emulador.*

![La tabla de patrones de sprite tal como queda en la pantalla de titulo: las pelotas en sus cinco tamanos, la red y las palas. Los munecos no estan aqui: sus cuarenta fotogramas se descomprimen uno a uno, segun hacen falta.](../imagenes/sprites.png)

*La tabla de patrones de sprite tal como queda en la pantalla de titulo: las pelotas en sus cinco tamanos, la red y las palas. Los munecos no estan aqui: sus cuarenta fotogramas se descomprimen uno a uno, segun hacen falta.*
