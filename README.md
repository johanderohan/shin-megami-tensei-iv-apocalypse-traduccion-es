# Shin Megami Tensei IV: Apocalypse — Traducción al castellano

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/nintendo-3ds/shin-megami-tensei-iv-apocalypse)**.

Traducción al español de España de **Shin Megami Tensei IV: Apocalypse** para Nintendo 3DS, realizada sobre la **edición USA en inglés**.

La primera opción es el parche **LayeredFS**; también hay un **XDELTA** alternativo. Desde la versión 1.1 hay además un **parche aparte para el contenido descargable (DLC)**. Necesitas tu propia copia del juego y, para el DLC, tu propio DLC: ninguna descarga incluye una ROM ni el contenido descargable.

## Estado

**1.7 · Ajustes de fichas en revisión**

Ocho perfiles de dioses y demonios recuperan los dos párrafos del original. En 20 entradas de la Base de datos de Cazadores se han redistribuido las líneas para dejar sitio al nombre del protagonista.

En Azahar se han comprobado el arranque y la carga de una partida en Kinshicho. Los cambios se han verificado en los archivos. Falta confirmar en pantalla las fichas al conseguir Excalibur. Si encuentras texto cortado, indica el nombre de la ficha y el menú, la versión y la plataforma.

Versión **1.6**: **traduce la interfaz gráfica del combate.** Los comandos (Habilidad, Objeto, Hablar, Invocar, Fusión, Huir, Pasar), «TU TURNO» y «TURNO ENEMIGO», los sellos de quién ataca, «¡Débil!», «¡Crítico!», «¡Fallo!», «¡Bloqueo!», «¡Sonrisa!», «Aliado», «Invitado», «Vacío», «Horda», el medidor de apoyo y la pantalla de resultados («Fin del combate», «Obtenido»…) estaban dibujados en texturas y seguían en inglés; ahora están en castellano con el tamaño, el color y el contorno originales. También se traducen los avisos de botones de la pantalla inferior (Atrás, Ocultar, Rápido, Avanzar…). En una escena de vídeo quedaba sin cubrir el subtítulo inglés «Come, Masakado.»; ahora dice «Ven, Masakado.». Se tapan otros tres restos de subtítulos ingleses en vídeos («Nanashi!» y el final de «You were supposed to be…» en dos escenas) y se corrige la ayuda de Huir, donde el porcentaje se pintaba encima del texto. Hay que volver a descargar el parche del juego base (LayeredFS o XDELTA). El DLC no cambia: sirve el de la 1.5.

Versión **1.5**: **corrige las letras que desaparecían en barras, misiones y listas.** En la barra del compañero, la de información, los títulos y tareas de misión, las listas de personajes y los nombres resaltados en los diálogos, cada tilde, ñ, ¡ o ¿ se comía la letra siguiente («¡No me creo…» salía «o me creo…»): esas pantallas leían el carácter como el primer byte de uno japonés. Ahora usan códigos que se leen bien en todas las pantallas, con el mismo dibujo. También se pulen frases demasiado literales y se unen 264 palabras que quedaban solas en una línea, como en el discurso de Masakado de la ruta de la paz. Hay que volver a descargar el parche del juego base (LayeredFS o XDELTA) y, si usas el DLC, también el del DLC.

Versión **1.4**: **corrige el cuelgue al empezar el primer combate en consola.** En los menús de respuesta el juego cuenta las opciones por los saltos de línea, y la traducción había perdido el último salto en 8.377 mensajes. En la pregunta del tutorial de combate contaba una opción en lugar de dos y leía una dirección nula: la consola se colgaba y Azahar lo pasaba por alto. También corrige la «í», que en varios tamaños de letra se veía como una «i» normal (por ejemplo, «Sí»). Hay que volver a descargar el parche del juego base (LayeredFS o XDELTA). El DLC no cambia.

Versión **1.3**: segundo parche del DLC para quien descifre el CIA con Batch CIA 3DS Decryptor. La traducción no cambia.

Versión **1.2**: el parche del DLC pasa a aplicarse al CIA «piratelegit» del DLC USA, con el ticket correcto. La traducción es la misma de la 1.1 y el juego base no cambia.

Versión **1.1**: añade la traducción del contenido descargable USA. El juego base no cambia respecto a la 1.0.

Versión **1.0**: guion, interfaz de texto y subtítulos narrativos.

| Contenido | Alcance |
|---|---|
| Guion extraído | 36.682 entradas traducidas; 283 entradas vacías en la fuente |
| Tablas | 5.309 campos traducidos de objetos, habilidades, misiones e interfaz |
| Ejecutable | 910 cadenas traducidas mediante `code.ips` |
| Escenas de vídeo | 55 subtítulos en 12 vídeos, incluidos los mensajes del móvil del epílogo |
| Fuente | Caracteres españoles en los cuatro tamaños originales |
| Gráficos | «FIN DE PARTIDA», rótulos del combate y de sus resultados, avisos de botones; se conserva el resto del diseño de marca |

Las cifras incluyen repeticiones y recursos residuales: no son un porcentaje del juego visible. Se mantienen nombres propios, nombres de hechizos y términos de la saga según la biblia editorial. La revisión ha unificado PS/PM y corregido maquetación y expresiones ambiguas.

Los vídeos mantienen ambos ojos del 3D. El audio se conserva como PCM con muestras idénticas al original; para cubrir los subtítulos ingleses se añade una banda negra con la fuente del juego. La recompresión puede suavizar la imagen.

### Comprobaciones y límites

Se han comprobado la reinserción de todo el corpus, los controles, los tamaños de las tablas, el parche del ejecutable y los glifos. Los 55 subtítulos se han revisado después de decodificar los vídeos generados, y se han contrastado sus fotogramas y el audio con las fuentes.

La prueba jugable en **Azahar 2126.0** cubre el prólogo completo hasta el primer combate (Kinshicho, parque Kinshi) y el tutorial de combate, con el emulador configurado como 3DS original y deteniéndose ante cualquier acceso a memoria no válido, que en consola cuelga el juego y Azahar suele dejar pasar. Así se reprodujo el cuelgue de la 1.3 y se comprobó la corrección, con el parche LayeredFS y con la ROM del XDELTA. Para la 1.5 se ha repetido esa prueba y se ha comprobado que una tarea de misión con todas las tildes se ve completa (con la 1.4 perdía letras); la barra del compañero, la de información y la escena de Masakado no se han visto en pantalla. En la 1.6 se ha repetido la carga de la partida y el primer combate con la misma configuración, y se han visto en pantalla los comandos, los sellos y rótulos de turno, «¡Débil!», la ayuda de Huir, los avisos de botones y la pantalla de resultados. Los demás rótulos (fusión en combate, aliados, «¡Sonrisa!», subir de nivel) se han comprobado decodificando las texturas, no en el juego. **La revisión de una partida completa y la prueba en consola física siguen pendientes.** No se certifican todas las ventanas ni elecciones; para el contenido descargable, consulta su sección.

Se conservan logotipos, rótulos grandes y algunas cartelas ambientales en su idioma original. Siguen en inglés, como gráficos, las abreviaturas HP/MP, Lv y St/Dx/Ma/Ag/Lu, las afinidades (Nu, Rp, Dr) y los rótulos del menú de campo, la pantalla de estado y la de guardar y cargar; el texto de esas pantallas sí está traducido. En el epílogo, los mensajes del móvil llevan traducción como subtítulos y conservan su gráfico original. Las voces siguen en inglés.

La traducción y la revisión editorial se han realizado con asistencia de modelos; no se atribuye una revisión humana independiente.

## Preguntas sobre el juego base

**¿La traducción se interrumpe en algún capítulo?** La traducción abarca el guion extraído de todo el juego base. No hay un capítulo previsto de vuelta al inglés. Quedan algunos gráficos en inglés y falta recorrer una partida completa, así que no podemos garantizar que todas las rutas lleguen al final sin incidencias.

**¿Incluye las voces en japonés?** Se conserva el audio inglés de la edición USA. No se incluyen voces alternativas ni se ha probado la combinación con otros parches de audio.

**¿Puedo importar una partida europea de SMT IV?** No se ha comprobado la transferencia entre regiones. El parche está preparado para Apocalypse USA. Conserva una copia de la partida antes de probar.

**¿Dónde consigo el juego?** Necesitas tu propia copia USA. Comprueba el identificador y, si usas XDELTA, la huella de la tabla de abajo. Los parches no incluyen el juego.

## Descarga

1. **LayeredFS — primera opción:** [shinivapoc-es-v1.7.zip](https://github.com/johanderohan/shin-megami-tensei-iv-apocalypse-traduccion-es/releases/download/v1.7/shinivapoc-es-v1.7.zip), para Luma3DS o Azahar.
2. **XDELTA — alternativa:** [shinivapoc-rom-es-v1.7.xdelta](https://github.com/johanderohan/shin-megami-tensei-iv-apocalypse-traduccion-es/releases/download/v1.7/shinivapoc-rom-es-v1.7.xdelta), para crear una ROM `.3ds` ya traducida.

Ambos contienen la misma traducción. Elige uno de los dos métodos.

3. **DLC — opcional, aparte (no cambia en la 1.7, se usa el de la 1.5):** un parche según cómo descifres el CIA del DLC: [shinivapoc-dlc-es-v1.5-godmode9.xdelta](https://github.com/johanderohan/shin-megami-tensei-iv-apocalypse-traduccion-es/releases/download/v1.5/shinivapoc-dlc-es-v1.5-godmode9.xdelta) (GodMode9) o [shinivapoc-dlc-es-v1.5-batch.xdelta](https://github.com/johanderohan/shin-megami-tensei-iv-apocalypse-traduccion-es/releases/download/v1.5/shinivapoc-dlc-es-v1.5-batch.xdelta) (Batch CIA 3DS Decryptor). Los dos crean el mismo CIA del contenido descargable USA ya traducido. Se usa **junto con** el parche del juego base (opción 1 o 2). Instrucciones en [Contenido descargable (DLC)](#contenido-descargable-dlc).

SHA-256 de los XDELTA del DLC: GodMode9 `af3bb223507adc95470b6845003427e1860bed188599f4c6c006033ecce9142b`; Batch CIA 3DS Decryptor `4f347cc89048a836d9726d3f8c4ebb72698fcba77ecf848d5f91bc4fe2f5401a`.

SHA-256 del ZIP: `39258f8aee9ec89a581e7a8037237d314987b34fdb48a094e93ffe95604aae85`.

SHA-256 del XDELTA: `73150e165e58bcc43caf284a2e0c0258f718a01eb174a98cadd46a7824742803`.

## Versión necesaria

| Dato | Valor |
|---|---|
| Edición | USA, juego base sin otros parches |
| Código de producto | `CTR-P-BG4E` |
| Title ID | `000400000019A200` |
| ROM usada en las pruebas | `Shin Megami Tensei IV - Apocalypse (USA).3ds` |
| Tamaño de esa ROM | 2.147.483.648 bytes |
| SHA-256 de esa ROM descifrada | `aebfb99b1f63c3f34ac5a11f8c90b3acd0a5dbc1f56cc436e0d521dbab5128eb` |

El **XDELTA exige esta ROM exacta** y su SHA-256 debe coincidir. Para LayeredFS, la huella identifica el volcado de prueba; una instalación digital o un contenedor distinto no tendrán necesariamente esa huella. El parche está dirigido al juego base USA; no es compatible con la edición japonesa ni europea y no se ha verificado con actualizaciones u otros mods.

## Cómo instalar

### Opción 1: LayeredFS en Nintendo 3DS con Luma3DS

1. Extrae el ZIP y copia la carpeta `luma` a la raíz de la tarjeta SD.
2. Comprueba que queden `luma/titles/000400000019A200/romfs/` y `luma/titles/000400000019A200/code.ips`.
3. En la configuración de Luma3DS, activa **Enable game patching** y guarda los cambios.
4. Inicia tu copia USA del juego.

### Opción 1: LayeredFS en Azahar

1. Haz clic derecho sobre el juego USA y abre su carpeta de modificaciones.
2. Copia allí **el contenido** de `luma/titles/000400000019A200/` del ZIP: la carpeta `romfs` y el archivo `code.ips`.
3. Cierra y vuelve a iniciar el juego. No cargues un estado rápido creado con otra versión del parche.

Para LayeredFS, ambas partes, `romfs` y `code.ips`, son necesarias. Retira primero otros parches de ese juego para evitar mezclar archivos. Este método no requiere modificar la ROM. Para desinstalarla, elimina únicamente los archivos de esta traducción de la carpeta de modificaciones.

### Opción 2: XDELTA para una ROM traducida

1. Comprueba que la ROM USA original tenga el tamaño y SHA-256 indicados arriba.
2. Aplica el `.xdelta` sobre esa ROM limpia con [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) o con:

```sh
xdelta3 -d -s "Shin Megami Tensei IV - Apocalypse (USA).3ds" shinivapoc-rom-es-v1.7.xdelta "Shin Megami Tensei IV - Apocalypse (ES).3ds"
```

3. La ROM resultante ocupa **2.147.483.648 bytes** y su SHA-256 debe ser `4731f105d77fad8dde1012d38c1552af18ac8c15c5fcdf4df04ea560bf34c87b`.
4. Abre el resultado en Azahar con la carpeta de mods del juego vacía. La traducción ya está integrada: no añadas el ZIP ni un `code.ips` externo.

El XDELTA se ha reaplicado a la ROM original y se ha comparado byte a byte con la imagen reconstruida. Se ha probado su arranque, introducción y retorno al diálogo sin LayeredFS. Se mantienen los límites de revisión de partida y hardware indicados arriba.

## Contenido descargable (DLC)

El parche del DLC traduce las misiones, diálogos, objetos y datos de cazadores de los 32 contenidos descargables USA (153 archivos), y añade un subtítulo al cartel final del vídeo promocional de los cazadores que trae uno de ellos. El juego base sigue necesitando su propio parche (LayeredFS o XDELTA).

### Por qué el DLC va como CIA y no en la carpeta `luma`

No hay otra opción. El DLC es un título aparte (`0004008C0019A200`) que el juego monta por su cuenta, contenido a contenido (`aoc1:`, `aoc2:`…). LayeredFS (Luma3DS y la carpeta de mods de Azahar) solo sustituye archivos del propio juego, no los de su DLC. Además, los 32 contenidos comparten Title ID y repiten nombres de archivo con datos distintos, así que una única carpeta no podría distinguirlos. La única forma de traducirlo es reconstruir el CIA del DLC y reinstalarlo.

### Qué necesitas

El CIA «piratelegit» del DLC USA, el de este nombre:

`0004008C0019A200 Shin Megami Tensei IV_ Apocalypse (CTR-M-BG4E-00) (v0.1.0) (U).piratelegit.cia`

| Dato | CIA cifrado (tal como viene) | CIA descifrado con GodMode9 |
|---|---|---|
| Tamaño | 41.316.096 bytes | 41.316.096 bytes |
| MD5 | `2382d6640178462ca04076377cab75b4` | `7d1db7a8e46288244704cc02e1a16c9c` |
| SHA-256 | `a18a1c190301f204602395b415bf37b2b4bdcd5c05709bbcd46ef7316936db93` | `e8b758139c9ae1ab3c193f7e58de1abeffd552fa0b87670baacd7dc08c73b973` |

Title ID `0004008C0019A200`, 32 contenidos + índice, TMD v16. Comprueba el MD5 del CIA cifrado antes de empezar: si no coincide, ningún parche se aplicará. Un CIA con otro ticket (por ejemplo, creado con GodMode9 a partir del DLC instalado en una consola), con menos contenidos o de otra región no sirve.

### Cómo descifrar el CIA

Hay dos formas; cada una tiene su propio parche.

**Opción A — GodMode9** (en una consola con Luma3DS), parche `…-godmode9.xdelta`:

1. Copia el CIA cifrado a la SD.
2. En GodMode9, pulsa A sobre él → **CIA image options…** → **Decrypt file (SD output)**. El CIA descifrado queda en `/gm9/out/`.
3. Cópialo al ordenador y comprueba que su MD5 es `7d1db7a8e46288244704cc02e1a16c9c`.

**Opción B — [Batch CIA 3DS Decryptor Redux](https://github.com/xxmichibxx/Batch-CIA-3DS-Decryptor-Redux)** (Windows), parche `…-batch.xdelta`:

1. Descifra el CIA con la herramienta; cuando pregunte si convertir a CCI, responde **No**.
2. Usa el CIA `… DLC-decrypted.cia` que genera.

Esta herramienta no descifra el CIA tal cual: lo vuelve a montar con makerom, que pone un ticket con datos aleatorios. Por eso **su MD5 cambia cada vez y no hay un MD5 que comprobar**. El parche `…-batch.xdelta` está hecho para ignorar esos datos: sirve para cualquier ejecución de la herramienta. Si el CIA no coincide en nada más, xdelta da un error en lugar de crear un CIA roto.

Azahar no puede instalar un CIA cifrado sin las claves de tu consola: también para Azahar hace falta el CIA descifrado.

### Cómo aplicar e instalar

1. Aplica el parche que corresponda (GodMode9 o Batch) al CIA descifrado con [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) o con:

```sh
xdelta3 -d -s "Shin Megami Tensei IV Apocalypse DLC (USA).cia" shinivapoc-dlc-es-v1.5-godmode9.xdelta "Shin Megami Tensei IV Apocalypse DLC (ES).cia"
```

2. Con cualquiera de los dos, el CIA resultante ocupa **61.107.968 bytes**; MD5 `c66602ac6525fd83469d2c940d240c59`, SHA-256 `d9cfb9ac7f7bd3b6f40be89ea8be707d37f1deebebd42100f7855e8754566624`.
3. **Consola:** cópialo a la SD e instálalo con [FBI](https://github.com/Steveice10/FBI); si tenías otra versión del DLC instalada, la sustituye. Luma3DS acepta CIA modificados.
4. **Azahar:** **File → Install CIA…** y elige el CIA traducido.
5. Inicia el juego con el parche del juego base. Al arrancar sale «Cargando contenido adicional» y el DLC queda disponible en la partida.

El menú **Contenido adic.** de la pantalla de título es la tienda de la eShop: pide conexión a internet y, con la eShop cerrada, no lleva a ningún sitio. **No hace falta entrar en él**: el DLC instalado se carga solo al arrancar el juego.

### Comprobaciones del DLC

- Los 626 archivos del DLC son idénticos byte a byte a la copia de prueba que trae el juego base; los 153 traducidos son los mismos de la 1.0, ahora dentro del DLC real. Las cadenas que quedan en inglés son nombres propios conservados según la biblia e identificadores internos.
- El CIA se reconstruye con hashes de TMD y NCCH correctos; sin cambios, la reconstrucción da un CIA idéntico al original. Cada archivo traducido se ha releído desde el CIA final, y el XDELTA se ha reaplicado y comparado byte a byte.
- En **Azahar 2126.0**: el CIA se instala, el juego carga el contenido adicional sin errores y, en un estado guardado en la pantalla de título, la memoria contiene los datos traducidos de 96 archivos del DLC (misiones, objetos, datos de misión) y no los originales.
- El CIA descifrado de referencia se ha obtenido con una herramienta propia y las claves de una consola, imitando a GodMode9. Sus 33 contenidos y su TMD coinciden byte a byte con un CIA descifrado anteriormente; el MD5 de la salida de GodMode9 no se ha comprobado en consola.
- El parche v1.3 para Batch CIA 3DS Decryptor se ha probado con los programas de la propia herramienta (v1.0.6.3): con varias ejecuciones, cada una con su ticket aleatorio, y con el CIA exacto de un usuario, todas dan el mismo CIA traducido que la opción de GodMode9. El de la 1.5 se ha generado combinando ese parche con el cambio de la 1.3 a la 1.5 y se ha comprobado sobre una reconstrucción de las partes que lee de un CIA de Batch, no con una ejecución nueva de la herramienta.
- **No se ha visto el texto del DLC en pantalla**: hace falta avanzar en la historia, y no se ha jugado hasta ahí. Tampoco se ha probado en consola física.
- El vídeo del DLC se ha recomprimido como los de la 1.0 (audio PCM con muestras idénticas). Su cartel final dura unos 2,4 segundos y el subtítulo tapa los créditos ficticios de la parte inferior.

## Créditos y aviso

Proyecto de **johanderohan / Parches en Castellano**. Juego y materiales originales de **ATLUS** y sus titulares. Traducción de aficionados, sin relación oficial con ellos.

Herramientas: utilidades propias de extracción y reinserción, [Azahar](https://github.com/azahar-emu/azahar), [FFmpeg](https://ffmpeg.org/) y [mobipeg](https://github.com/quatric/mobipeg) para los vídeos. Para la alternativa XDELTA y el DLC: [3dstool](https://github.com/dnasdw/3dstool), [ctrtool](https://github.com/3DSGuy/Project_CTR) y xdelta3. Las letras castellanas y los subtítulos reutilizan la fuente del juego. El rótulo «FIN DE PARTIDA» procede de una propuesta gráfica asistida por generación de imágenes, adaptada al formato de consola.

El repositorio contiene solo este README; el parche está en Releases. No se publican ROMs, partidas, ejecutables completos ni el guion extraído. Si detectas un problema, abre una incidencia indicando región, versión del parche, emulador o consola y una captura de la pantalla afectada.
