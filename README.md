# Letra Bonita

Cuadernos para el iPad donde escribes a mano con el Apple Pencil y tu letra se convierte en texto con caligrafía. Es una aplicación web (PWA) de un solo archivo, sin servidor y sin cuentas: los cuadernos se guardan en tu propio dispositivo.

> **Estado:** prototipo. Está probado en un navegador de escritorio. La escritura con Pencil depende de Scribble, que no se puede probar fuera de un iPad, así que conviene comprobarla en el dispositivo real.

## Qué hace

- **Biblioteca de cuadernos.** Cada cuaderno tiene nombre, color, diseño de portada (liso, rayas, cuadros, etiqueta), letra del título e imagen opcional. Desde el menú ⋯ de cada cuaderno puedes abrirlo, editarlo, exportarlo a PDF, duplicarlo o eliminarlo.
- **Hoja libre.** Las páginas son A4. Escribes en cajas de texto que colocas donde quieras. Cada caja puede tener su propia letra, tamaño, interlineado y tinta.
- **Letra bonita.** Usa Scribble de iPadOS para convertir lo que escribes con el Pencil en texto, mostrado con una fuente de caligrafía: Dancing Script, Caveat, Kalam, Great Vibes, Satisfy, Indie Flower, Patrick Hand o Homemade Apple.
- **Papel.** Rayado, cuadros, puntos o liso, por página.
- **Imágenes.** Inserta PNG o JPG y muévelos, escálalos o gíralos dentro de la página.
- **PDF para escribir encima.** Importa un PDF (hasta 300 páginas) y escribe sobre él. Las páginas se muestran vectoriales, nítidas.
- **Exportar a PDF con texto real.** Lo que escribes sale como texto del PDF (se puede buscar y seleccionar), con las fuentes incrustadas. Los PDFs importados se conservan y el texto se pone encima. No hace falta OCR.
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

### Menús de la barra superior
- **Aa:** letra, tamaño, interlineado y tinta. Se aplica a la caja seleccionada y a las cajas nuevas.
- **+ Añadir:** caja de texto, imagen, PDF para escribir encima o página nueva.
- **⋯:** papel de la página, exportar a PDF, nombre y portada, eliminar la página.
- Toca el nombre del cuaderno para cambiar su nombre y portada.

## Requisitos

- iPad con iPadOS 14 o superior y Apple Pencil, con **Scribble activado** en *Ajustes › Apple Pencil*. Scribble sigue los idiomas de los teclados que tengas activados.
- Safari. Para que el sistema no borre los cuadernos por falta de uso, añade la app a la pantalla de inicio (*Compartir › Añadir a pantalla de inicio*).
- Sin Pencil también se puede usar con teclado, ratón o dedo en un ordenador. Allí, el clic crea cajas como lo hace el Pencil.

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

Para actualizarla, sube los archivos nuevos encima de los anteriores. La primera vez que abras la app tras actualizar puede mostrarse la versión anterior: ciérrala del todo y ábrela de nuevo.

## Publicarla en tu propio servidor

Son archivos estáticos. Copia los cinco archivos a cualquier servidor web (nginx, Apache, Caddy…) y sírvelos **con HTTPS**. Hace falta HTTPS para el funcionamiento sin conexión y para compartir el PDF desde el iPad. No necesita base de datos ni código en el servidor.

Para probarla en local:

```bash
python3 -m http.server 8000
# abre http://localhost:8000
```

## Dónde se guardan los datos

- Cuadernos, imágenes y PDFs importados se guardan en **IndexedDB** del navegador, en tu dispositivo. No se envía nada a ningún servidor.
- Safari y la app añadida a la pantalla de inicio guardan los datos por separado. Lo que escribas en Safari no aparece en la app de inicio.
- No hay sincronización entre dispositivos ni copia de seguridad. Si borras los datos del sitio o eliminas la app, los cuadernos se pierden. Exporta a PDF lo que quieras conservar.
- Los ajustes de letra y de ayudas se guardan en `localStorage`.

## Limitaciones conocidas

- La página no ve los trazos del Pencil: Scribble los convierte dentro de iPadOS y solo entrega el texto. Por eso el tamaño de la letra se marca con el rectángulo y no se detecta automáticamente al escribir.
- El resultado es **texto en una fuente**, no tu trazo suavizado.
- Las cajas se escriben en horizontal.
- En el PDF exportado, el reparto en líneas puede diferir un poco del de la pantalla en casos límite, y los caracteres que la fuente no tiene se omiten.
- Los PDFs importados con páginas rotadas se exportan como imagen en lugar de vectoriales.
- No se puede exportar copia de un cuaderno para pasarlo a otro dispositivo.

## Cómo está hecho

Un único `index.html` con HTML, CSS y JavaScript sin framework, más un service worker y el manifiesto. Incluye, incrustados:

| Componente | Uso |
|---|---|
| [pdf.js](https://github.com/mozilla/pdf.js) 3.11.174 (Apache 2.0) | Mostrar las páginas de los PDFs importados. |
| [pdf-lib](https://github.com/Hopding/pdf-lib) 1.17.1 (MIT) | Crear el PDF exportado. |
| [@pdf-lib/fontkit](https://github.com/Hopding/fontkit) 1.1.1 (MIT) | Incrustar las fuentes en el PDF. |
| Fuentes de Google Fonts, vía [Fontsource](https://fontsource.org) | Las ocho tipografías de caligrafía, subconjunto latino. |

Las fuentes tienen licencias abiertas (en su mayoría SIL OFL). Si redistribuyes la app, comprueba la licencia de cada una.

## Licencia

Elige la que prefieras para tu código y añádela como `LICENSE`. Los componentes de terceros mantienen las suyas.
