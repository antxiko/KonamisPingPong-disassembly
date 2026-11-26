# Por dentro

## Empezar

El repositorio trae el listado ya generado, pero lo que de verdad importa es
que se puede **rehacer entero desde el cartucho** y que el resultado vuelve a
ser la ROM byte a byte. Eso es lo que hace que las notas se puedan creer.

### Lo que hace falta

- **Python 3** (nada más: ni una dependencia)
- **pasmo**, el ensamblador de Z80, para la prueba del reensamblado
- **make**
- Para las comprobaciones contra la máquina, **openMSX**

### El cartucho

No viaja con el repositorio. Hay que ponerlo en la raíz como `pingpong.rom`,
16.384 bytes exactos:

    8e0f57b2c52e85505505c1d4bb4643eb7311213676f0ecfe21dd06571fc0bbd5

Para comprobar que es el mismo:

    make comprueba

### Rehacerlo todo

    make

Eso encadena las cuatro cosas que importan:

| paso | qué hace |
|---|---|
| `make listado` | traza el flujo desde los puntos de entrada y escribe `src/pingpong.asm` |
| `make verify` | reensambla con pasmo y compara el sha256 con el del cartucho |
| `make sanity` | lo que el reensamblado NO puede cazar (ver abajo) |
| `make test` | los 36 tests |

### Por qué `make verify` no basta

El reensamblado demuestra que los **bytes** son los mismos, no que lo que
decimos de ellos sea cierto. Si una tabla de datos se leyera como código, el
binario saldría idéntico igual: lo único que cambiaría es la mentira del
listado.

Por eso `make sanity` comprueba tres cosas más:

- que ninguna zona declarada como datos aparezca trazada como código
- que ningún punto de entrada caiga dentro de una zona de datos
- que **no quede ni un byte del cartucho sin asignar**: código alcanzado más
  datos declarados tienen que sumar 16.384

### Las cifras

    make densidad

Da las dos que se publican: cuántas instrucciones llevan comentario y si queda
alguna rutina por debajo del 10 %.

### Las imágenes

    make imagenes

Dibuja las pantallas **desde los bytes de la ROM**, ejecutando en Python los
mismos pasos que corre el Z80. No hay ni una captura en este repositorio.

Y para comprobarlas contra la máquina de verdad:

    "C:/Program Files/openMSX/openmsx.exe" -machine Philips_VG_8020 \
        -cart pingpong.rom -script tools/omsx_vram.tcl
    python3 tools/coteja_vram.py pingpong.rom work/omsx/vram_01.bin logotipo

Eso vuelca los 16 KB de VRAM del emulador en varios instantes y los compara
byte a byte con los que monta `tools/graficos.py`.

### Los ficheros que se escriben a mano

Sólo tres, y los tres llevan dentro el porqué de cada decisión:

- `src/pingpong.entries` — los puntos de entrada que el trazado no puede
  deducir solo, cada uno con su justificación
- `src/pingpong.nocode` — los rangos que NO son código
- `src/pingpong.notes` — los nombres, los comentarios y los rangos de datos

Todo lo demás sale de ahí.

## El cartucho

### La ficha

| | |
|---|---|
| Juego | Konami's Ping Pong |
| Casa | Konami, 1985 |
| Referencia | **RC-731** |
| Tamaño | 16.384 bytes |
| Máquina | MSX1 |
| Página | 1 (0x4000..0x7FFF) |
| sha256 | `8e0f57b2c52e85505505c1d4bb4643eb7311213676f0ecfe21dd06571fc0bbd5` |

### La cabecera

Los dieciséis primeros bytes son la cabecera de todo cartucho de MSX:

    41 42 6C 40 00 00 00 00 00 00 00 00 00 00 00 00
    "A" "B"  INIT     STATEMENT  DEVICE   TEXT   reservado

"AB" es la firma, y detrás va la dirección de INIT: **0x406C**. Las otras tres
entradas están a cero, así que el cartucho no añade instrucciones al BASIC ni
declara dispositivo.

### INIT no arranca ningún bucle

Lo que hace 0x406C cabe en veinte instrucciones:

1. cierra la interrupción y pone el modo 1
2. escribe un `jp` (0xC3) en 0xFD9A y la dirección 0x4019 en 0xFD9B, que es el
   gancho **H.KEYI**
3. pone la pila en 0xE400
4. borra los 0x400 bytes de variables desde 0xE000
5. echa el cerrojo de (0xE005), monta la pantalla, lo suelta
6. abre la interrupción y se queda en `jr $`

Y ahí se queda para siempre. **Todo el juego cuelga de la interrupción**, una
vez por cuadro, colgado de H.KEYI.

### El reparto de los 16 KB

| | bytes | |
|---|---|---|
| código alcanzado | 7.676 | 46,85 % |
| datos identificados | 8.708 | 53,15 % |
| sin explicar | **0** | 0,00 % |

### La pantalla

Los ocho registros del VDP salen de la tabla de 0x47D6, que 0x47C5 vuelca en
R0..R7:

    02 E2 0E 7F 07 76 03 E4

| reg | valor | qué dice |
|---|---|---|
| R0 | 0x02 | SCREEN 2 |
| R1 | 0xE2 | 16K, pantalla activa, interrupción, **sprites de 16x16** |
| R2 | 0x0E | tabla de NOMBRES en 0x3800 |
| R3 | 0x7F | COLOR: base 0x0000, máscara 0x03FF |
| R4 | 0x07 | PATRONES: base 0x2000, máscara 0x03FF |
| R5 | 0x76 | atributos de sprite en 0x3B00 |
| R6 | 0x03 | patrones de sprite en 0x1800 |
| R7 | 0xE4 | tinta 14 sobre fondo 4 |

**R3 y R4 no son direcciones**: son una base y una máscara. Descifrados dejan
la VRAM al revés de lo acostumbrado, con el COLOR abajo y los PATRONES arriba:

| | |
|---|---|
| 0x0000..0x17FF | COLOR |
| 0x1800..0x1FFF | patrones de sprite |
| 0x2000..0x37FF | PATRONES |
| 0x3800..0x3AFF | NOMBRES |
| 0x3B00..0x3B7F | atributos de sprite |

Leerlos como direcciones da el reparto cambiado, y con él las formas salen
bien y los colores a franjas. Aquí no hay que fiarse de la lectura: los
destinos medidos de **todos** los bloques comprimidos caen dentro de este
reparto y no del otro, y el propio cartucho lo confirma dos veces llenando de
0xF0 la zona de 0x0080 y de 0x70 la de 0x1600 -valores que sólo tienen sentido
como color-.

R7 vale 0xE4 -fondo azul- mientras está el logotipo de la casa, y 0x4B4B lo
cambia a 0xE0 -negro- antes de pintar la elección de jugadores.

### La RAM

El juego usa 0x400 bytes desde 0xE000, y los borra enteros al arrancar. Los
sitios que más aparecen:

| dirección | qué guarda |
|---|---|
| 0xE000 / 0xE001 | la escena y el escalón dentro de ella |
| 0xE002 | el modo: bit 5 dos jugadores, bit 6 en partida |
| 0xE003 | el reloj de cuadros, que no se pone a cero nunca |
| 0xE004 | la cuenta atrás de la subescena |
| 0xE005 | el cerrojo de reentrada de la interrupción |
| 0xE008 / 0xE009 | el mando del jugador 1: flancos y estado crudo |
| 0xE048 / 0xE049 | los del jugador 2 |
| 0xE010.. | los tres canales de sonido, quince bytes cada uno |
| 0xE070.. | el buffer de atributos de sprite, 0x80 bytes |
| 0xE100.. | la pelota: posición, velocidad y estado |
| 0xE130 | la fase del punto |
| 0xE132 / 0xE133 | los dos tanteos, en BCD |
| 0xE160.. / 0xE180.. | los dos jugadores |

### La marca oculta

Los últimos quince bytes:

    AC B8 9D AC B8 9A 00 98 00 9F 94 89 0C 31 AA

Doce de título en katakana -コナミのピンポン-, la longitud 0x0C y el 0x31 de
**RC-731**. Delante van 70 bytes de 0xFF, que es lo que sobró del cartucho.

Esa marca la descubrió **Manuel Pazos**, y de él es el hallazgo.

## El código

### Un cuadro entero

Todo cuelga de H.KEYI, así que el programa es lo que cabe entre dos
interrupciones. El latido de 0x4019 hace siempre lo mismo:

    call RDVDP              acepta la interrupcion
    di / call 0x5195 / ei   el sonido, que no puede perder un cuadro
    bit 0,(0xE005)          el cerrojo de reentrada
      inc (hl)              se echa
      call 0x46AC           mira si toca cambiar de campo
      call 0x47E3           lee los mandos
      call 0x409F           corre la escena que toque
      ld (0xE005),0         y se suelta
    call RDVDP / call m,0x5195   una pasada mas de sonido

El cerrojo importa: si un cuadro tarda más de lo que dura un cuadro, el
siguiente se salta entero en vez de entrar a medias.

### El despacho, en dos niveles

**La escena** la reparte 0x4062, que es el despachador de esta familia de
cartuchos de Konami:

    add a,a / pop hl / call 0x4058 / ld e,(hl) / inc hl / ld d,(hl)
    ex de,hl / jp (hl)

El `pop hl` recupera su propia dirección de retorno, y ésa **es** la tabla:
va pegada detrás del `call`. Cuántas entradas tiene no se estima, lo fija el
encaje de que su primera entrada apunte justo detrás de la tabla. Las dos que
hay cuadran al byte:

    0x40C9 + 8*2  = 0x40D9, y su primera entrada es 0x40D9
    0x6225 + 12*2 = 0x623D, y su primera entrada es 0x623D

**La subescena** no gasta tabla. Se elige bajando por una cadena de `djnz`:

    L_40D9: djnz L_40EE      <- subescena 0
            ...
    L_40EE: djnz L_40FA      <- subescena 1
            ...

Cada escalón son dos bytes, y el trozo que se ejecuta es aquel en que B llega
a cero. Veinticinco escalones en cincuenta bytes, sin comparaciones y sin
tabla.

Para pasar de un escalón al siguiente hay dos remates que se repiten por todo
el listado: 0x4260 sube (0xE001), y 0x425D además deja A cuadros de espera en
(0xE004).

### Los intérpretes

El cartucho lleva tres, y los tres leen un guion de la ROM.

#### Los rótulos, y sus cuatro puertas

El formato es `[destino en VRAM, word] [índices de patrón...]`, con 0xFE para
saltar a otro destino y 0xFF para terminar. El índice de patrón es el código
ASCII menos 0x20, así que la fuente está ordenada como el ASCII a partir del
espacio.

Lo bonito es que el mismo bucle sirve para cuatro cosas, según se entre por
una puerta o por otra:

| entrada | cabecera | máscara |
|---|---|---|
| 0x4764 | la lee del guion | 0xFF, pinta |
| 0x476C | ya viene en HL | la que traiga |
| 0x475C | ya viene en HL | 0xFF, pinta |
| 0x4760 | la lee del guion | **0x00, borra** |

La cuarta es la buena: con la máscara a cero el `and c` deja el byte en cero,
así que **el mismo guion que escribió el rótulo lo borra**.

#### El descompresor

    0x00           cierra el bloque
    0x01..0x7F     el byte que sigue, repetido esa cuenta
    0x80           destino de VRAM nuevo (dos bytes)
    0x81..0xFF     literal de (mandato & 0x7F) bytes

Escribe al puerto del VDP con un `out (c),a` por byte, con el puerto guardado
en C' para no tocar los registros de quien llama.

Y encima hay dos bucles que lo repiten: 0x4735 con B=2 y 0x4739 con B=3,
subiendo el destino 0x800 en cada vuelta. El `push de` / `pop de` devuelve DE
al principio del bloque, así que **es el mismo bloque el que se pinta en los
tres tercios** de SCREEN 2.

#### El segundo descompresor

0x5E9B tiene los mismos mandatos menos el 0x80 -no puede cambiar de destino a
media faena- y, sobre todo, **no recibe el bloque en DE**: lo saca de un
puntero. Eso es lo que enlaza cada fotograma con sus patrones, y está contado
en [Hallazgos](CURIOSIDADES.html).

### El sonido

Tres canales de quince bytes cada uno desde 0xE010. Una melodía puede ocupar
uno, dos o tres, y el número de melodía hace de **prioridad**: 0x5121 compara
los seis bits bajos de la que suena con los de la nueva y no la pisa si es
menor.

El guion de melodía se lee por nibbles:

| mandato | qué hace |
|---|---|
| 0x20 pelado | envolvente: escribe los registros 11, 12 y 13 |
| 0x2x | duración |
| 0x1x | ruido: periodo al registro 6 y paso abierto en el mezclador |
| 0xDx | multiplicador de duración |
| 0xEx | octava |
| 0xFx | volumen de arranque |
| 0xFE / 0xFF | cierran |
| resto | nota: el nibble alto es la nota, del 0 al 12 |

La nota se convierte en periodo con la tabla de doce semitonos de 0x532D, y la
octava se aplica **duplicando** el periodo tantas veces como diga (ix+5). Que
son doce semitonos temperados no es una suposición: la razón entre notas
consecutivas sale entre 1,050 y 1,071, contra el 1,0595 de la duodécima raíz
de dos.

El 12 no es una nota: es el silencio.

### La aritmética

El Z80 no multiplica ni divide, así que el cartucho lo hace a mano:

- **0x6F65** multiplica 8x8 sumando y desplazando ocho veces
- **0x6F71** lo aplica a las dos mitades para 16x8
- **0x6F88** divide restando y desplazando dieciséis

Con esas tres y tres factores fijos, 0x6BA1 proyecta las tres coordenadas de
la mesa en fila y columna de pantalla.

### Cómo se lee un mando

El joystick se lee por el PSG -0x8F al registro 15 para elegir el puerto, el
14 para leer- y el teclado con SNSMAT. Lo bueno es que 0x4812 **arma con las
teclas el mismo mapa de bits que da el joystick**, colocando cada fila en su
sitio a base de `rrca`. A partir de ahí el resto del juego no distingue uno de
otro.

Y 0x47F9 es el filtro que convierte el estado en pulsaciones nuevas: guarda lo
de ahora, hace XOR con lo de antes y AND con lo de ahora. Lo que queda son los
flancos de subida, y van un byte por debajo del estado crudo.

## En el emulador

Las imágenes de esta web no salen del emulador: las dibuja `tools/graficos.py`
desde los bytes de la ROM. El emulador se usa para lo contrario, que es
**comprobar que esas imágenes son ciertas**.

### Volcar la VRAM de verdad

    "C:/Program Files/openMSX/openmsx.exe" -machine Philips_VG_8020 \
        -cart pingpong.rom -script tools/omsx_vram.tcl

El guion deja correr el juego y, en siete instantes repartidos por el arranque
y la partida, vuelca en `work/omsx/`:

- los **16 KB de VRAM** tal como los ve el VDP
- los **ocho registros**, que dicen dónde está cada tabla
- las **variables** que dicen qué se estaba dibujando: escena, subescena, modo,
  nivel, set, fase del punto y los dos tanteos

No pone ni un punto de ruptura: los volcados van por reloj emulado, que es lo
único que no ahoga al emulador. Y lleva un perro guardián de tiempo real, para
que un guion roto no lo deje colgado.

### Comparar

    python3 tools/coteja_vram.py pingpong.rom work/omsx/vram_01.bin logotipo
    python3 tools/coteja_vram.py pingpong.rom work/omsx/vram_03.bin titulo
    python3 tools/coteja_vram.py pingpong.rom work/omsx/vram_04.bin nivel

Compara las cuatro tablas -color, patrones, nombres y patrones de sprite- byte
a byte, y dice en cuál y en cuántos bytes se diferencian. Lo que sale hoy:

| escena | bytes distintos de 16.384 |
|---|---|
| logotipo | **0** |
| mesa con el menú | **0** |
| título | **1** |

El byte que queda es el octavo del "KONAMI" pequeño de 0x3868: el volcado pilla
esa animación a medias, no es un fallo de formato.

Los atributos de sprite no se comparan: cambian cada cuadro. Lo que se compara
es el decorado, que es lo que `graficos.py` dice reproducir.

### Lo que los registros confirmaron

    info_00  regs 02 E2 0E 7F 07 76 03 E4   escena 0, subescena 2
    info_02  regs 02 E2 0E 7F 07 76 03 E0   escena 1, subescena 3
    info_04  regs 02 E2 0E 7F 07 76 03 E0   escena 3, subescena 5

Tres cosas de una vez:

- los ocho registros son los que dice la tabla de 0x47D6, con **R3=0x7F y
  R4=0x07**, o sea la VRAM al revés
- **R7 cambia de 0xE4 a 0xE0** entre el logotipo y la elección de jugadores
- y en la demostración, `nivel 3`, que confirma el valor fijo de 0x40A9

### Jugar

Con cualquier emulador de MSX1 y el cartucho en la página 1. Con openMSX:

    openmsx -machine Philips_VG_8020 -cart pingpong.rom

Las teclas del jugador 1 son las flechas y el espacio; el jugador 2 tiene sus
propias teclas, repartidas por cuatro filas de la matriz, y también valen los
dos puertos de joystick.

## Código compartido con otros cartuchos de Konami

Este desensamblado se ha comparado, instrucción por instrucción, con
todos los demás de Konami de la serie. Cuenta un bloque cuando las
mismas instrucciones, al menos seis desde una etiqueta hasta su `ret`
o su salto sin condición, están en los dos cartuchos; las direcciones
no se miran, porque cambian de un cartucho a otro. De los otros 57,
**54** tienen al menos un bloque en común con este; estos son los
que más comparten:

| Cartucho | Bloques | Instrucciones | Por ejemplo (aquí = allí) |
|---|---:|---:|---|
| [Yie Ar Kung-Fu II](https://antxiko.github.io/YieArKungFu2-disassembly/es/) | 25 | 284 | `lee_teclado_1` (0x4812) = `lee_las_filas_7_y_8_del_teclado` |
| [The Goonies](https://antxiko.github.io/Goonies-disassembly/es/) | 22 | 235 | `descomprime` (0x477B) = `guion_rle` |
| [Road Fighter](https://antxiko.github.io/RoadFighter-disassembly/es/) | 22 | 258 | `descomprime` (0x477B) = `descomprime_con_destino_dentro` |
| [Hyper Sports 3](https://antxiko.github.io/HyperSports3-disassembly/es/) | 21 | 243 | `lee_teclado_1` (0x4812) = `teclado_del_jugador_1` |
| [Knightmare](https://antxiko.github.io/Knightmare-disassembly/es/) | 20 | 209 | `pinta_rotulo` (0x4764) = `pinta_texto` |
| [Konami’s Soccer](https://antxiko.github.io/KonamisSoccer-disassembly/es/) | 20 | 221 | `pinta_rotulo` (0x4764) = `escribe_un_rotulo` |
| [Konami's Boxing](https://antxiko.github.io/Boxing-disassembly/es/) | 19 | 202 | `pinta_rotulo` (0x4764) = `pinta_texto` |
| [Q\*bert](https://antxiko.github.io/Qbert-disassembly/es/) | 18 | 181 | `descomprime` (0x477B) = `guion_rle` |
| [Yie Ar Kung-Fu](https://antxiko.github.io/YieArKungFu-disassembly/es/) | 17 | 185 | `lee_teclado_1` (0x4812) = `lee_el_teclado` |
| [Nemesis / Gradius](https://antxiko.github.io/Nemesis-disassembly/es/) | 16 | 170 | `descomprime` (0x477B) = `descomprime_con_destino` |

La matriz entera, los 58 cartuchos entre sí, está en
[Las rutinas](https://antxiko.github.io/MSX-disassembly-database/es/LAS-RUTINAS.html) de la base de datos de la
serie, con el método y el programa que la mide.
