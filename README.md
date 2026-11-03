# Letra Bonita

Cuadernos para el iPad donde escribes a mano con el Apple Pencil y tu letra se convierte en texto con caligrafía. Es una aplicación web (PWA) de un solo archivo, sin servidor y sin cuentas: los cuadernos se guardan en tu propio dispositivo.

> **Estado:** prototipo. Está probado en un navegador de escritorio (con un iPad simulado). La escritura con Pencil depende de Scribble, y guardar o compartir archivos desde la app instalada depende del iPad. Ninguna de las dos cosas se puede probar fuera de un iPad, así que conviene comprobarlas en el dispositivo real.

## Qué hace

- **Biblioteca de cuadernos.** Cada cuaderno tiene nombre, color, diseño de portada (liso, rayas, cuadros, etiqueta), letra del título e imagen opcional.
- **Carpetas.** Agrupa cuadernos por asignatura o proyecto. Una carpeta es un nivel (no hay carpetas dentro de carpetas). Puedes crear, renombrar, cambiar el color y eliminar carpetas, y mover cuadernos entre ellas.
- **Hoja libre.** Las páginas son A4. Escribes en cajas de texto que colocas donde quieras. Cada caja puede tener su propia letra, tamaño, interlineado y tinta.
- **Letra bonita.** Usa Scribble de iPadOS para convertir lo que escribes con el Pencil en texto, mostrado con una fuente de caligrafía: Dancing Script, Caveat, Kalam, Great Vibes, Satisfy, Indie Flower, Patrick Hand o Homemade Apple.
- **Papel.** Rayado, cuadros, **puntos** o liso, por página. El papel de las páginas nuevas se elige al crear o editar el cuaderno; el de una página concreta, en ⋯ › *Papel de esta página*.
- **Imágenes.** Inserta PNG o JPG y muévelos, escálalos o gíralos dentro de la página.
- **PDF para escribir encima.** Importa un PDF (hasta 300 páginas) y escribe sobre él. Las páginas se muestran vectoriales, nítidas.
- **Exportar a PDF con texto real.** Lo que escribes sale como texto del PDF (se puede buscar y seleccionar), con las fuentes incrustadas. No hace falta OCR.
- **Exportar e importar cuadernos.** Un cuaderno, una carpeta o toda la biblioteca se guardan en un archivo que otra copia de la app puede importar (véase más abajo).
- **Avisos de instalación y de dispositivo.** La primera vez avisa de que, sin añadir la app a la pantalla de inicio, el navegador puede borrar los cuadernos. Hay un botón *Añadir a pantalla de inicio* en la biblioteca mientras no esté instalada. Si el dispositivo no es un iPad, lo avisa.
- **Sin conexión.** Una vez abierta desde internet, funciona sin conexión.

## Cómo se usa

### Con el Apple Pencil
| Gesto | Qué pasa |
|---|---|
| Tocar la hoja | Crea una caja de texto en ese punto, con el tamaño de letra actual. |
| Arrastrar un rectángulo | Crea una caja de ese ancho. **La altura del rectángulo es el tamaño de la letra**: un título es un rectángulo del doble de alto que el texto. |
| Escribir en la caja | Scribble convierte tu letra en texto. Corregir en medio de una palabra funciona con los gestos normales de Scribble. |
| Tocar una caja | La selecciona. Aparece su barra: **Mover**, **A−**, **A+**, **Borrar** (con deshacer). El tirador de la derecha cambia el ancho. |

Las cajas vacías se eliminan solas al seleccionar otra cosa.

### Con el dedo
- Desplazarse por las páginas. El dedo no dibuja ni crea cajas.
- **Tocar una imagen** la selecciona. Con la imagen seleccionada, arrástrala para moverla y usa sus tiradores: **⤡** escala, **↻** gira (se ajusta a 0°, 90°, 180° y 270°) y **×** la quita.

### Biblioteca y carpetas
- **Nueva carpeta** y **Nuevo cuaderno** están arriba. Dentro de una carpeta, *Nuevo cuaderno* lo crea en esa carpeta y el botón ‹ vuelve a la biblioteca.
- Cada cuaderno tiene su menú ⋯: abrir, editar nombre y portada, **mover a carpeta**, exportar a PDF, **exportar cuaderno (.letrabonita)**, duplicar y eliminar. También puedes cambiar su carpeta en *Editar nombre y portada*.
- Cada carpeta tiene su menú ⋯: abrir, renombrar y color, **exportar carpeta (.letrabonita)** y eliminar. Al eliminar una carpeta eliges entre conservar sus cuadernos (pasan a la biblioteca) o eliminarlos con ella.
- El menú ⋯ de arriba a la derecha ofrece **Importar cuaderno o copia…**, **Exportar todo en un .zip…** y, mientras no esté instalada, *Añadir a pantalla de inicio…*.

### Menús de la barra superior del cuaderno
- **Aa:** letra, tamaño, interlineado y tinta. Se aplica a la caja seleccionada y a las cajas nuevas.
- **+ Añadir:** caja de texto, imagen, PDF para escribir encima o página nueva.
- **⋯:** papel de la página, exportar a PDF, exportar el cuaderno, nombre y portada, eliminar la página.
- Toca el nombre del cuaderno para cambiar su nombre, portada y carpeta.

## Copias de seguridad y paso a otro iPad

Hay un único formato para todo: un archivo **zip** normal que contiene `manifest.json` (los cuadernos y carpetas), `files/` (imágenes y PDFs importados) y `LEEME.txt`.

| Qué exportas | Archivo | Dónde |
|---|---|---|
| Un cuaderno | `nombre.letrabonita` | Menú ⋯ del cuaderno (en la biblioteca o dentro del cuaderno) |
| Una carpeta | `carpeta-nombre.letrabonita` | Menú ⋯ de la carpeta |
| Todo | `letra-bonita-copia-AAAA-MM-DD.zip` | Menú ⋯ de la biblioteca › *Exportar todo en un .zip…* |

- En *Exportar todo* hay una casilla para **incluir también un PDF de cada cuaderno** (ordenados por carpeta, dentro de `pdf/`). Tarda más.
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
- Los ajustes de letra y de avisos se guardan en `localStorage`.

## Limitaciones conocidas

- La página no ve los trazos del Pencil: Scribble los convierte dentro de iPadOS y solo entrega el texto. Por eso el tamaño de la letra se marca con el rectángulo y no se detecta automáticamente al escribir.
- El resultado es **texto en una fuente**, no tu trazo suavizado.
- Las cajas se escriben en horizontal.
- Las carpetas tienen un solo nivel.
- Exportar a un archivo abre la hoja de compartir de iPadOS (*Guardar en Archivos*, AirDrop…). Si el iPad no ofrece compartir ese archivo, la app prueba con una descarga normal, que en la app instalada puede no funcionar; en ese caso, exporta desde Safari. Esto no se ha podido probar en un iPad real.
- Para pasar los cuadernos de un dispositivo a otro no hay sincronización automática: se hace con un archivo.
- En el PDF exportado, el reparto en líneas puede diferir un poco del de la pantalla en casos límite, y los caracteres que la fuente no tiene se omiten.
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
