# Letra Bonita

Cuadernos para el iPad donde escribes a mano con el Apple Pencil y tu letra se convierte en texto con caligrafía. Es una aplicación web (PWA) de un solo archivo, sin servidor y sin cuentas: los cuadernos se guardan en tu propio dispositivo.

> **Estado:** prototipo. Está probado en un navegador de escritorio (con un iPad simulado). La escritura con Pencil depende de Scribble, y guardar o compartir archivos desde la app instalada depende del iPad. Ninguna de las dos cosas se puede probar fuera de un iPad, así que conviene comprobarlas en el dispositivo real.

## Qué hace

- **Biblioteca de cuadernos.** Cada cuaderno tiene nombre, color, diseño de portada (liso, rayas, cuadros, etiqueta), letra del título e imagen opcional.
- **Carpetas.** Agrupa cuadernos por asignatura o proyecto. Puedes meter carpetas dentro de carpetas. Puedes crear, renombrar, cambiar el color y la letra del título, y eliminar carpetas, y mover cuadernos entre ellas.
- **Escribir en toda la hoja.** En el modo **Escritura** (el de siempre al abrir) no hay cajas: escribes con el Pencil en cualquier punto de la hoja y el texto se coloca solo, en la línea que toca, con la letra elegida. Si la hoja se llena, el texto pasa a una hoja nueva sin que pierdas nada. Para saltar de línea hay un botón **↵** junto a la línea, y para corregir una palabra o meter algo que falta en medio basta **tocarla con el Pencil**: sale un globo donde escribes la palabra correcta, sin tachar nada (véase *Modo Escritura*).
- **Tres modos con un interruptor.** **Escritura / Cajas / Dibujo**. *Cajas* es el funcionamiento anterior (el Pencil crea una caja de texto donde apoyas, útil para anotar sobre PDFs o colocar un texto suelto). *Dibujo* hace que el Pencil trace tal cual, sin convertir: diagramas, flechas, cuentas «a mano», multiplicaciones y divisiones de las de siempre.
- **Rectas, elipses, círculos y regla.** En modo Dibujo hay herramientas de forma y una **regla** que se coloca y se gira, para trazar rectas a lo largo de su borde (véase *Modo Dibujo*).
- **Deshacer y rehacer.** Botones ↶ ↷ arriba (y ⌘Z / ⌘⇧Z con teclado). Deshacen texto, trazos, borrados, movimientos, tamaños, imágenes y páginas.
- **Encaje en las rayas.** En papel rayado, el texto corrido se escribe sobre las rayas y las cajas se acomodan solas a ellas (véase más abajo). En las cajas se puede apagar en *Aa*.
- **Letra bonita.** Usa Scribble de iPadOS para convertir lo que escribes con el Pencil en texto, mostrado con una fuente de caligrafía: Dancing Script, Caveat, Kalam, Great Vibes, Satisfy, Indie Flower, Patrick Hand o Homemade Apple.
- **Papel.** Rayado, cuadros, **puntos** o liso, por página. El papel de las páginas nuevas se elige al crear o editar el cuaderno; el de una página concreta, en ⋯ › *Papel de esta página*.
- **Imágenes.** Inserta PNG o JPG. Cada imagen lleva un asa ✥ siempre a mano, en cualquier modo, para moverla, girarla, cambiar su tamaño o quitarla cuando quieras, no solo al añadirla (véase *Imágenes*).
- **PDF para escribir encima.** Importa uno o **varios PDF a la vez** (hasta 300 páginas cada uno) y escribe sobre ellos. Las páginas se muestran vectoriales, nítidas.
- **Índice de PDFs.** Cuando un cuaderno tiene PDFs importados aparece el botón **Índice**: lista todos, con su página de inicio y cuántas páginas tienen; tocar uno te lleva a él. El nombre se puede cambiar (véase *Índice de PDFs*).
- **Exportar a PDF con texto real.** Lo que escribes sale como texto del PDF (se puede buscar y seleccionar), con las fuentes incrustadas. No hace falta OCR. Los dibujos salen como trazos vectoriales. Al exportar puedes **incluir o no la portada** del cuaderno como primera página (la elección se recuerda).
- **Exportar e importar cuadernos.** Un cuaderno, una carpeta o toda la biblioteca se guardan en un archivo que otra copia de la app puede importar (véase más abajo).
- **Juntar cuadernos.** Puedes **añadir otro cuaderno** (de tu biblioteca o de un archivo `.letrabonita`) dentro del que tienes abierto, o **fusionar** dos desde la biblioteca. Las páginas se copian con su texto, trazos, imágenes y PDFs y siguen siendo editables, a diferencia de adjuntarlas como PDF (véase *Juntar cuadernos*).
- **Avisos de instalación y de dispositivo.** La primera vez avisa de que, sin añadir la app a la pantalla de inicio, el navegador puede borrar los cuadernos. Hay un botón *Añadir a pantalla de inicio* en la biblioteca mientras no esté instalada. Si el dispositivo no es un iPad, lo avisa.
- **Sin conexión.** Una vez abierta desde internet, funciona sin conexión.

## Cómo se usa

### Modo Escritura (el modo por defecto)
Cada hoja (que no sea un PDF) es un único campo de texto del tamaño de la hoja. Todo lo que escribas en ella, con el Pencil, el teclado o el dedo, forma un texto corrido.

| Quieres… | Cómo |
|---|---|
| **Escribir** | Pon el Pencil en cualquier punto de la hoja y escribe. Scribble convierte tu letra en texto y lo coloca donde toca. Si escribes en la línea 5 de una hoja vacía, el texto empieza en la línea 5. |
| **Saltar de línea** | Cuando el cursor está en la hoja aparece un botón redondo **↵** en el margen derecho, a la altura de la línea donde estás. Púlsalo y el cursor baja a la línea siguiente. Con teclado, la tecla Intro hace lo mismo. Pulsándolo varias veces dejas líneas en blanco. |
| **Corregir una palabra** | Toca la palabra con el Pencil (un toque corto, sin arrastrar). Sale un globo con el título «palabra», el campo para escribir la correcta y el botón **Listo**. Escribe con Pencil o con teclado y pulsa Intro o *Listo*. Los signos de puntuación pegados a la palabra se conservan. |
| **Añadir una palabra que falta** | Toca una palabra y elige **+ Añadir antes** o **+ Añadir después**, o toca justo en el hueco entre dos palabras: el globo dice «Entre X y Y». Escribe lo que falta y *Listo*. |
| **Quitar una palabra** | En el globo de la palabra, **Quitar palabra**. |
| **Salto de línea en medio del texto** | En el globo, **↵ Salto de línea antes / aquí / después** parte el texto en ese punto. |
| **Deshacer** | ↶ deshace de golpe cada corrección, y lo escrito en tandas. |
| **Cerrar el globo sin cambiar nada** | La ✕, Escape, tocar fuera del globo, cambiar de modo o desplazarte lejos. |

Además:
- **Hojas que se llenan.** En cada hoja caben unas 26 líneas con la letra y el interlineado por defecto. Al llegar al final, el texto que sobra pasa solo a la hoja siguiente (si no existe, se crea una nueva) y el cursor te sigue. Si luego borras texto de una hoja, lo que había pasado de una hoja a otra *por desbordamiento* vuelve a subir y las hojas que sobran quedan vacías (puedes quitarlas en ⋯ › *Eliminar página*). Las hojas que tú has creado o que ya tenían texto propio no se tocan. Todo ello se deshace de una vez con ↶.
- **Un estilo por hoja.** *Aa* cambia la letra, el tamaño, el interlineado y la tinta de **todo el texto de la hoja** que estás viendo, y de las hojas nuevas. El interlineado se ajusta a las rayas del papel rayado, y la primera línea queda sobre la primera raya.
- **Con el dedo**, tocar la hoja pone el cursor y abre el teclado, como en cualquier campo de texto. El globo de corrección se abre con un toque corto del Pencil o con doble clic de ratón.
- **Hojas con PDF de fondo.** No llevan texto corrido: en ellas el Pencil sigue creando cajas de texto donde apoyas, como en el modo *Cajas*, para escribir encima del PDF.
- **Exportación.** El texto corrido sale en el PDF como texto real, en las mismas líneas que ves en pantalla y con la primera sobre la primera raya. Va también en las copias, en *Exportar cuaderno* y al duplicar.
- **Qué se recuerda.** El último modo de texto que usaste (*Escritura* o *Cajas*) se recuerda para la próxima vez. *Dibujo* nunca: los cuadernos se abren siempre en modo de texto.

### Con el Apple Pencil en modo Cajas
| Gesto | Qué pasa |
|---|---|
| Apoyar el Pencil en la hoja (modo Cajas, o en una hoja de PDF) | Se crea una caja de texto justo ahí, con el tamaño de letra actual. No hay que dibujar ningún rectángulo: empiezas a escribir y Scribble convierte tu letra. |
| Escribir en la caja | Scribble convierte tu letra en texto. Corregir en medio de una palabra funciona con los gestos normales de Scribble. |
| Tocar una caja | La selecciona. Aparece su barra: **Mover**, **A−**, **A+**, **Borrar** (con deshacer). El tirador de la derecha cambia el ancho. |
| Dibujar (modo Dibujo) | Trazo libre con el color y el grosor elegidos. |
| Goma (modo Dibujo) | Quita el trazo completo que toques. |

El tamaño de la letra se cambia con **Aa** o con **A−/A+** de la caja. Las cajas vacías se eliminan solas al seleccionar otra cosa. El texto corrido del modo Escritura sigue visible en este modo, pero no recibe el Pencil: así las cajas no se mezclan con él.

### Modo Dibujo
- Pulsa **Dibujo** en el interruptor de arriba. Aparece una barra con las herramientas **Selección, Lápiz, Recta, Elipse, Círculo y Goma**, el botón **Regla**, cinco colores y tres grosores. El botón *Aa* se esconde porque ahora no se escribe texto.
- En este modo el texto corrido, las cajas de texto y las imágenes no responden al toque, para que no se muevan sin querer mientras dibujas. Los trazos se ven por encima de todo. La excepción es la herramienta **Selección**, que también elige imágenes (véase abajo).
- El dedo sigue desplazando la página. El Pencil dibuja.
- Pulsa **Escritura** (o **Cajas**) para volver a escribir. Cada cuaderno se abre en el último modo de texto que usaste.
- Cada trazo se deshace por separado. Los dibujos se guardan en el cuaderno, van en las copias de seguridad y en el PDF.

#### Rectas y formas
| Herramienta | Cómo se usa |
|---|---|
| **Recta** | Arrastra de un punto a otro: sale una recta exacta aunque la mano tiemble. Si queda a menos de 2,5° de horizontal, vertical o 45°, se endereza sola; en cualquier otro ángulo se respeta lo que hagas. Un toque suelto no deja nada. |
| **Elipse** | Arrastra de una esquina a la esquina opuesta (como un recuadro). Si queda casi redonda (diferencia de menos del 7 % entre ancho y alto), se convierte en **círculo**. |
| **Círculo** | Apoya en el **centro** y arrastra hasta el borde: el círculo es siempre perfecto. |

Mientras arrastras ves la forma en vivo, y se aplican el color y el grosor elegidos. Cada forma es un único trazo: se deshace de una vez y la goma la quita entera tocando su contorno. La herramienta se queda elegida hasta que cambies; al abrir un cuaderno se empieza con el lápiz.

#### Enganche de rectas y figuras a mano alzada
- **Enganche:** con la herramienta **Recta**, si empiezas o acabas a pocos milímetros del extremo de otra recta (o de su cuerpo), el punto se pega. Si se engancha el inicio, el final se endereza solo cerca de 30°, 45°, 60°, 90°… (3° de margen). Si se engancha el final y el inicio es libre, se mueve el inicio para conseguir ese ángulo exacto. Lejos de esos valores, el ángulo queda suelto.
- **Figuras a mano alzada:** con el **Lápiz**, dibuja la figura y **mantén el lápiz quieto unos 0,65 s** al terminar: una recta, un triángulo, un rectángulo o cuadrado, una elipse o un círculo se sustituyen por la figura perfecta. Si no la reconoce, el trazo queda como lo hiciste. Las elipses reconocidas son de ejes horizontales y verticales.

#### Selección (colorear, cortar, copiar, pegar y mover)
- Elige **Selección** en la barra del modo Dibujo. **Rodea con el lápiz** lo que quieras (se elige cada trazo que queda al menos a medias dentro del lazo) o **toca un trazo** para elegirlo solo. Aparece un recuadro punteado. Si tocas una **imagen** (donde no haya un trazo), se elige la imagen en vez de trazos.
- **Cambiar el color y el grosor:** con trazos elegidos, la barra pone «Color y grosor de la selección» y **los cinco colores y los tres grosores cambian los de lo elegido**, en vez de los del lápiz. El color o el grosor que tienen todos los trazos sale marcado; si hay mezcla, no sale ninguno. La selección se mantiene, así que puedes probar varios colores. Se deshace con ↶. Sin nada elegido, los colores y grosores vuelven a ser los del lápiz.
- **Mover:** arrastra con el lápiz desde dentro del recuadro. Es un paso que se deshace con ↶.
- **Copiar, Cortar, Pegar y Eliminar:** botones de la barra. Lo pegado queda seleccionado para colocarlo. Para pegar en **otra hoja**, toca esa hoja con la herramienta Selección y pulsa Pegar; el contenido conserva su posición. Al pegar en la misma hoja sale desplazado unos milímetros.
- Con el teclado: **Supr** o **Retroceso** eliminan los trazos elegidos y **Esc** los suelta.
- La selección de trazos solo afecta a **dibujos y formas**, no al texto de los modos Escritura y Cajas. Cada selección es de una sola hoja, y el portapapeles se vacía al cerrar la app. Las imágenes se eligen de una en una, y de momento no se copian ni se pegan.

#### Regla
- Pulsa **Regla**: aparece una regla de 16 cm con marcas de milímetros y centímetros en la hoja que estás viendo. Vuelve a pulsar para quitarla.
- **Moverla:** arrástrala con el dedo (o el ratón) por el cuerpo.
- **Girarla:** con las dos asas redondas de los extremos, o con **dos dedos** a la vez (también la desplaza). Muestra el ángulo y se imanta a múltiplos de 15° cuando estás a menos de 2,5°; entre medias queda libre.
- **Dibujar con ella:** apoya el **Pencil** junto a un borde (hasta unos 7 mm) o sobre la propia regla y arrastra: el trazo sale recto, pegado por fuera de ese borde, y no pasa de los extremos de la regla. La herramienta **Recta** también se pega a la regla. Si empiezas lejos de ella, el trazo es libre; la elipse y el círculo no se ven afectados.
- La regla es una ayuda de pantalla: no se guarda en el cuaderno ni sale en el PDF. Se oculta al pasar a *Escritura* o *Cajas* y reaparece donde estaba al volver a *Dibujo*.
- Con el ratón, el cuerpo de la regla la mueve; para dibujar con ella empieza el trazo justo fuera de su borde.

### Encaje en las rayas (papel rayado)
En el modo Escritura el texto ya se escribe sobre las rayas, sin ajustes. Lo que sigue es para las **cajas**:
- **Al crear:** la caja nace con su primera línea apoyada en la raya que queda justo debajo del Pencil.
- **Al mover:** si sueltas la caja cerca de una raya, se acomoda a ella; si la dejas entre dos rayas, se queda donde la pongas.
- **Al cambiar el tamaño o la letra:** el interlineado se ajusta para que cada salto de línea caiga sobre una raya (un múltiplo de la separación entre rayas) y la caja se queda sobre su raya. El deslizador de interlineado también se acerca a esos valores.
- Solo actúa en páginas de papel rayado sin PDF de fondo. Se puede desactivar en **Aa › Encajar en las rayas**.

### Juntar cuadernos
- **Añadir otro cuaderno dentro del abierto:** **+ Añadir › Otro cuaderno (editable)…**. Elige *Al final* o *Después de la página actual* y toca un cuaderno de tu biblioteca, o usa **Desde un archivo .letrabonita…** para traer uno exportado (por ejemplo desde otro iPad). Las páginas llegan **como estaban**: la letra de las hojas de Escritura, las cajas, los trazos, las imágenes y las hojas de PDF, todo editable, y los PDFs aparecen en el **Índice**. El cuaderno original no cambia. Se puede deshacer con ↶ (y rehacer con ↷). Si el cuaderno de destino solo tiene una hoja vacía, esa hoja se sustituye.
- **Fusionar desde la biblioteca:** en el menú ⋯ de un cuaderno, **Fusionar con otro cuaderno…**. Eliges el cuaderno de destino y las páginas del primero se añaden **al final** del segundo. Por defecto el cuaderno de origen se conserva; marca *Eliminar «…» después de fusionar* si quieres que desaparezca. Esta acción no se deshace con ↶, pero si conservas el origen puedes eliminar el resultado y volver a empezar.
- Las imágenes y PDFs se **copian** (no se comparten): borrar o cambiar un cuaderno no afecta al otro. Un archivo con varios cuadernos (una carpeta o una copia completa) añade todos, uno detrás de otro.
- Lo que no se trae: la portada, el nombre, el papel por defecto y la carpeta del cuaderno de origen; solo se copian sus páginas.

### Índice de PDFs
- En cuanto un cuaderno tiene al menos un PDF importado aparece, arriba, el botón **Índice** (en pantallas pequeñas, solo el icono). Si no hay PDFs no se ve.
- **Importar varios a la vez:** *+ Añadir › PDF para escribir encima…* deja elegir varios archivos. Se colocan uno tras otro, justo después de la página en la que estás (o sustituyendo a la hoja en blanco si el cuaderno está vacío). Al terminar, el aviso trae un atajo **Ver índice**. Si alguno no se puede abrir, el aviso dice cuál y los demás se importan igualmente.
- **Saltar:** toca un PDF de la lista y la hoja se coloca justo bajo la barra, en su primera página. El PDF donde estás aparece resaltado.
- **Cambiar el nombre:** el lápiz de cada fila abre *Nombre en el índice*. Al principio el nombre es el del archivo sin «.pdf». Solo cambia lo que se ve en el índice, no el archivo. *Usar el nombre del archivo* lo restaura; si lo dejas vacío, también se restaura.
- Con **más de 7 PDFs** aparece un buscador (no distingue mayúsculas ni tildes).
- El índice se calcula siempre a partir de las páginas: si añades, borras o deshaces páginas, se actualiza solo. Si borras todas las páginas de un PDF, desaparece de la lista; si lo deshaces en la misma sesión, vuelve con el nombre que le habías puesto.
- Los nombres se guardan con el cuaderno y van en las copias, en *Exportar cuaderno* y al duplicarlo. Los PDFs importados con versiones anteriores de la app aparecen como «PDF 1», «PDF 2»… (en orden) hasta que los renombres.
- Si un mismo PDF queda partido en trozos (por ejemplo, insertas otro PDF en medio), el índice lo lleva a su primera página.

### Imágenes: mover, girar, escalar y quitar
Se pueden editar **en cualquier momento y en cualquier modo** (Escritura, Cajas y Dibujo), no solo justo después de añadirlas.
- **Asa ✥.** Cada imagen tiene una en su esquina superior izquierda, siempre visible en Escritura y Cajas (en Dibujo se ve cuando la imagen está elegida). Arrástrala, con el Pencil o con el dedo, para **mover** la imagen. Al tocarla, la imagen queda elegida.
- **Imagen elegida.** Se ve un recuadro con tres asas más: **↻** gira (se ajusta a 0°, 90°, 180° y 270°), **⤡** cambia el tamaño manteniendo la proporción y **×** la quita (con aviso para deshacer). También puedes arrastrar la imagen por su cuerpo para moverla.
- **Con dos dedos** sobre la imagen elegida: separar o juntar los dedos cambia el tamaño, girarlos la gira y moverlos la desplaza.
- **Soltarla.** Toca fuera de la imagen, toca otra vez su asa ✥, pulsa Esc o cambia de modo. Mientras está elegida no se puede escribir justo debajo de ella.
- **Teclado.** Con la imagen elegida, las flechas la mueven 1 pt (con Mayús, 10), Supr o Retroceso la quitan y Esc la suelta.
- **Modo Cajas.** Un toque con el dedo sobre una imagen también la elige. Con el Pencil, tocar sobre una imagen crea una caja de texto encima, para escribir sobre ella; para mover la imagen se usa su asa ✥.
- **Modo Dibujo.** Elige la herramienta **Selección** y toca la imagen, en un sitio donde no haya un trazo, con el lápiz. Aparecen sus asas, y el botón **Eliminar** de la barra también la quita. Al cambiar de herramienta se suelta, para que dibujar encima no la mueva.
- Todo se deshace y rehace con ↶ ↷ (un pellizco entero es un solo paso).

### Con el dedo
- Desplazarse por las páginas. El dedo no dibuja ni crea cajas.
- Mover y cambiar imágenes con su asa ✥ o con dos dedos (véase *Imágenes*).

### Biblioteca y carpetas
- **Carpetas dentro de carpetas:** dentro de una carpeta, el botón **Nueva carpeta** (o ⋯ › *Nueva carpeta dentro…*) crea una subcarpeta, sin límite de niveles. El título muestra la ruta (por ejemplo *Física › Óptica*) y el botón de arriba a la izquierda sube un nivel. ⋯ › **Mover carpeta…** la cambia de sitio y no deja meterla dentro de sí misma ni de sus subcarpetas.
- **Letra de los títulos:** el nombre de un cuaderno (en su tarjeta y arriba, al abrirlo) usa la *Letra del título* que elegiste en ⋯ › *Nombre y portada…*. Las carpetas tienen la suya: ⋯ › **Nombre, color y letra…** (también al crear una carpeta). Esa letra se aplica al nombre en el dibujo de la carpeta, bajo ella y en el título de arriba a la izquierda cuando estás dentro; en una ruta como *Física › Óptica* cada carpeta se escribe con su propia letra. Las carpetas anteriores a esta versión usan Great Vibes hasta que elijas otra.
- **Eliminar una carpeta con contenido:** puedes conservar todo (cuadernos y subcarpetas pasan al nivel de arriba) o eliminarlo todo.
- **Exportar y copiar:** exportar una carpeta incluye sus subcarpetas; la copia completa y el .zip con PDFs conservan la jerarquía, y al importar se reconstruye. Las copias hechas con versiones anteriores siguen funcionando.
- **Nueva carpeta** y **Nuevo cuaderno** están arriba. Dentro de una carpeta, *Nuevo cuaderno* lo crea en esa carpeta y el botón ‹ vuelve a la biblioteca.
- Cada cuaderno tiene su menú ⋯: abrir, editar nombre y portada, **mover a carpeta**, exportar a PDF, **exportar cuaderno (.letrabonita)**, duplicar y eliminar. También puedes cambiar su carpeta en *Editar nombre y portada*.
- Cada carpeta tiene su menú ⋯: abrir, nombre, color y letra, **exportar carpeta (.letrabonita)** y eliminar. Al eliminar una carpeta eliges entre conservar sus cuadernos (pasan a la biblioteca) o eliminarlos con ella.
- El menú ⋯ de arriba a la derecha ofrece **Importar cuaderno o copia…**, **Exportar todo en un .zip…** y, mientras no esté instalada, *Añadir a pantalla de inicio…*.

### Menús de la barra superior del cuaderno
- **Aa:** letra, tamaño, interlineado y tinta. En Escritura se aplica a todo el texto de la hoja que estás viendo y a las hojas nuevas; en Cajas, a la caja seleccionada y a las cajas nuevas.
- **Índice:** lista de los PDFs del cuaderno, para saltar a uno o cambiarle el nombre (solo aparece si hay PDFs).
- **+ Añadir:** caja de texto, imagen, PDF (uno o varios) para escribir encima o página nueva.
- **Escritura / Cajas / Dibujo:** cambia entre escribir en toda la hoja, escribir en cajas y dibujar.
- **↶ ↷:** deshacer y rehacer.
- **⋯:** papel de la página, exportar a PDF, exportar el cuaderno, nombre y portada, eliminar la página.
- Toca el nombre del cuaderno para cambiar su nombre, portada y carpeta.

## Copias de seguridad y paso a otro iPad

Hay un único formato para todo: un archivo **zip** normal que contiene `manifest.json` (los cuadernos y carpetas), `files/` (imágenes y PDFs importados) y `LEEME.txt`.

| Qué exportas | Archivo | Dónde |
|---|---|---|
| Un cuaderno | `nombre.letrabonita` | Menú ⋯ del cuaderno (en la biblioteca o dentro del cuaderno) |
| Una carpeta | `carpeta-nombre.letrabonita` | Menú ⋯ de la carpeta |
| Todo | `letra-bonita-copia-AAAA-MM-DD.zip` | Menú ⋯ de la biblioteca › *Exportar todo en un .zip…* |

- En *Exportar todo* hay una casilla para **incluir también un PDF de cada cuaderno** (ordenados por carpeta, dentro de `pdf/`), y otra para que lleven su portada. Tarda más.
- Para **importar**, en el iPad de destino usa ⋯ › *Importar cuaderno o copia…* y elige el archivo (sirve cualquiera de los tres). Se pasa entre iPads con AirDrop, Archivos, correo o la nube que uses.
- Importar **nunca sobrescribe**: si un cuaderno con el mismo identificador ya existe, entra como copia con «(importado)» en el nombre. Un cuaderno suelto se importa en la carpeta que tengas abierta; una carpeta o una copia completa recrea sus carpetas.
- El archivo se comprueba al importar: si no es de Letra Bonita, está dañado o trae datos fuera de rango, la app lo rechaza o corrige los valores en lugar de bloquearse.
- Como es un zip normal, si lo necesitas puedes cambiar la extensión a `.zip` y abrirlo con cualquier programa para sacar las imágenes y los PDFs.
- **Pasar de Safari a la app instalada:** los datos de la pestaña de Safari y los de la app instalada son independientes. Antes de instalar, usa *Exportar todo* en Safari y luego *Importar* en la app instalada.

## Requisitos

- iPad con iPadOS 14 o superior y Apple Pencil, con **Scribble activado** en *Ajustes › Apple Pencil*. Scribble sigue los idiomas de los teclados que tengas activados.
- Safari. **Añade la app a la pantalla de inicio** (*Compartir › Añadir a pantalla de inicio*) y ábrela siempre desde su icono. Si la usas desde una pestaña de Safari, el sistema puede borrar sus datos tras unos 7 días de uso del navegador sin abrirla; las apps de la pantalla de inicio no tienen ese límite.
- Sin Pencil también se puede usar con teclado, ratón o dedo en un ordenador. Allí, el clic crea cajas como lo hace el Pencil.

### Otros dispositivos
La app es una página web y se abre en cualquier navegador moderno, pero **la conversión de la escritura a mano la hace Scribble, que solo existe en iPadOS**. Si el dispositivo no es un iPad, la app lo detecta, lo avisa al entrar y deja un aviso en la biblioteca que se puede cerrar. En el aviso se explica lo siguiente, sin garantías:

- **Tablets Android con lápiz (Android 14 o superior):** el sistema ofrece escritura a mano en campos de texto (en Samsung, «Escritura directa»). Podría funcionar en las cajas de texto, pero no está probado.
- **Ordenador:** solo teclado.
- **iPhone:** no admite Apple Pencil.

En Chrome y Edge, el botón *Añadir a pantalla de inicio* lanza la instalación del navegador directamente cuando este la ofrece. En un iPad se muestran los pasos de Safari.

## Publicarla en GitHub Pages

1. Crea un repositorio **público** en GitHub, por ejemplo `letra-bonita`.
2. Sube estos archivos a la raíz con **Add file › Upload files**:
   - `index.html`
   - `sw.js`
   - `manifest.webmanifest`
   - `apple-touch-icon.png`
   - `icon-512.png`
   - `README.md` (opcional)
3. En **Settings › Pages**, en *Source* elige **Deploy from a branch**, rama `main`, carpeta `/(root)`, y pulsa **Save**.
4. En uno o dos minutos la app estará en `https://TU-USUARIO.github.io/letra-bonita/`.
5. Ábrela en Safari y añádela a la pantalla de inicio.

Si el despliegue tarda más de unos minutos: abre la pestaña **Actions**, busca la ejecución *pages build and deployment*, cancélala y pulsa *Re-run all jobs*; o haz un cambio mínimo en el repositorio para lanzar otra; y mira [githubstatus.com](https://www.githubstatus.com).

Para actualizarla, sube los archivos nuevos encima de los anteriores. La primera vez que abras la app tras actualizar puede mostrarse la versión anterior: ciérrala del todo y ábrela de nuevo. La actualización conserva tus cuadernos: la base de datos se amplía con las carpetas sin tocar lo que ya había.

## Publicarla en tu propio servidor

Son archivos estáticos. Copia los cinco archivos a cualquier servidor web (nginx, Apache, Caddy…) y sírvelos **con HTTPS**. Hace falta HTTPS para el funcionamiento sin conexión, para instalarla en la pantalla de inicio como app y para compartir archivos desde el iPad. No necesita base de datos ni código en el servidor.

Para probarla en local:

```bash
python3 -m http.server 8000
# abre http://localhost:8000
```

## Dónde se guardan los datos

- Cuadernos, carpetas, imágenes y PDFs importados se guardan en **IndexedDB** del navegador, en tu dispositivo. No se envía nada a ningún servidor.
- Safari y la app añadida a la pantalla de inicio guardan los datos por separado. Lo que escribas en Safari no aparece en la app de inicio.
- No hay sincronización entre dispositivos. La copia de seguridad es manual: *Exportar todo en un .zip*. Si borras los datos del sitio o eliminas la app, los cuadernos se pierden salvo que tengas una copia.
- Los ajustes de letra, el último modo de texto elegido y los avisos se guardan en `localStorage`.

## Limitaciones conocidas

- La página no ve los trazos del Pencil al escribir: Scribble los convierte dentro de iPadOS y solo entrega el texto. Por eso el tamaño de la letra no se detecta al escribir y se elige con *Aa*.
- **Modo Escritura: lo que no se ha podido probar en un iPad real.** Está probado en un navegador de escritorio con un iPad simulado, pero hay cuatro cosas que dependen de iPadOS y conviene comprobar: (1) que Scribble inserta el texto en el punto de la hoja donde escribes (se espera que elija la posición más cercana del campo, y la hoja tiene líneas en blanco de relleno para que haya dónde); (2) que un toque corto del Pencil llega a la página como toque de Pencil y abre el globo (con ratón o trackpad funciona el doble clic); (3) que Scribble funciona dentro del campo del globo; (4) que el botón ↵ y el globo se sienten cómodos con el Pencil.
- En Escritura una hoja tiene **un solo estilo** de letra (el de *Aa*); no se puede tener tamaños distintos dentro de la misma hoja. Para eso están las cajas.
- El texto corrido no se puede mover ni cambiar de márgenes: ocupa la hoja entre unos márgenes fijos (a la izquierda, tras la línea roja en papel rayado; unos 40 pt a la derecha y abajo).
- Al girar el iPad o cambiar el tamaño de la ventana, el globo de corrección se cierra. El texto se reparte en líneas con medidas de la hoja, no de la pantalla, así que no debería cambiar; si en algún caso límite una palabra salta de línea, el reparto se corrige la próxima vez que escribes en esa hoja.
- La caja (modo Cajas) se crea al apoyar el Pencil, para que exista ya cuando empiezas a escribir. Que iPadOS convierta **el primer trazo** en esa caja recién creada depende de Scribble y solo se puede comprobar en un iPad. Si el primer trazo no se convirtiera, la caja queda creada en su sitio y basta con volver a escribir en ella.
- El modo Dibujo no usa la presión del Pencil y la goma borra el trazo completo (no solo un trozo). Con la herramienta Selección se puede mover, copiar, pegar, eliminar y recolorear lo dibujado, pero no escalarlo ni girarlo: para eso se borra y se vuelve a hacer.
- Si una imagen se arrastra fuera de la hoja, la parte que sobresale no se ve (ni se exporta) y la página no se ensancha. Esto evita el «zoom raro» que iOS aplica al reabrir la app cuando algo se sale por el lado; la corrección se ha probado en el ordenador (el documento mide lo mismo que la pantalla), pero el comportamiento real de Safari al reabrir la app instalada solo se puede confirmar en el iPad. Si aun así se vuelve a ver, avisa con qué cuaderno y en qué pantalla.
- Imágenes: se escalan manteniendo la proporción, no se pueden recortar ni reflejar, y en Dibujo se eligen solo con la herramienta Selección. Las asas y el pellizco con dos dedos se han probado en el ordenador con eventos simulados de lápiz y de dedo; conviene comprobar en el iPad que el pellizco responde con naturalidad.
- Las formas son de contorno (sin relleno). La regla es una sola, horizontal por defecto y de 16 cm de largo; no se puede cambiar su longitud. La regla y los gestos de dos dedos solo se han probado con eventos simulados en el ordenador, así que conviene comprobar en el iPad que el giro con dos dedos se siente natural.
- Deshacer guarda hasta 120 pasos o unos 48 MB por sesión de cuaderno; al cerrar el cuaderno el historial se vacía.
- El resultado es **texto en una fuente**, no tu trazo suavizado.
- El texto se escribe en horizontal. Para escribir en otra dirección o hacer cuentas en columnas, usa el modo Dibujo.

- Exportar a un archivo abre la hoja de compartir de iPadOS (*Guardar en Archivos*, AirDrop…). Si el iPad no ofrece compartir ese archivo, la app prueba con una descarga normal, que en la app instalada puede no funcionar; en ese caso, exporta desde Safari. Esto no se ha podido probar en un iPad real.
- Para pasar los cuadernos de un dispositivo a otro no hay sincronización automática: se hace con un archivo.
- En el PDF exportado, el reparto en líneas puede diferir un poco del de la pantalla en casos límite, y los caracteres que la fuente no tiene se omiten.
- El índice enseña un nombre por PDF importado, no por capítulos ni marcadores internos del PDF. Los PDFs que ya estaban en un cuaderno antes de existir el índice no tienen nombre de archivo guardado y salen como «PDF 1», «PDF 2»…
- Los PDFs importados con páginas rotadas se exportan como imagen en lugar de vectoriales.
- El zip de una copia completa se crea en memoria; con bibliotecas de varios cientos de MB puede ser lento. En ese caso, exporta por carpetas.

## Cómo está hecho

Un único `index.html` con HTML, CSS y JavaScript sin framework, más un service worker y el manifiesto. El lector y el escritor de zip están incluidos en el propio código, sin dependencias. Incluye, incrustados:

| Componente | Uso |
|---|---|
| [pdf.js](https://github.com/mozilla/pdf.js) 3.11.174 (Apache 2.0) | Mostrar las páginas de los PDFs importados. |
| [pdf-lib](https://github.com/Hopding/pdf-lib) 1.17.1 (MIT) | Crear el PDF exportado. |
| [@pdf-lib/fontkit](https://github.com/Hopding/fontkit) 1.1.1 (MIT) | Incrustar las fuentes en el PDF. |
| Fuentes de Google Fonts, vía [Fontsource](https://fontsource.org) | Las ocho tipografías de caligrafía, subconjunto latino. |

Las fuentes tienen licencias abiertas (en su mayoría SIL OFL). Si redistribuyes la app, comprueba la licencia de cada una.

## Licencia

Elige la que prefieras para tu código y añádela como `LICENSE`. Los componentes de terceros mantienen las suyas.
