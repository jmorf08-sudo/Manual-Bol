# Manual de Usuario — BSL BOL (proyecto Quarto)

Libro Quarto migrado desde `Manual_de_Usuario_BOL_V__1_0__2_.docx`. Genera salida en HTML (sitio navegable) y PDF (vía Typst).

## 1. Instalar Quarto CLI

Necesitas el CLI de Quarto instalado en tu sistema (la extensión de VS Code lo usa por debajo).

- **macOS**: `brew install --cask quarto`
- **Windows**: descarga el instalador desde <https://quarto.org/docs/get-started/> (o `winget install --id Posit.Quarto`)
- **Linux (deb)**: descarga el `.deb` desde la misma página e instala con `sudo dpkg -i quarto-*.deb`

Verifica con:

```bash
quarto --version
```

## 2. Instalar LaTeX (necesario para el PDF)

El PDF de este libro se genera con LaTeX, no con Typst — ver el punto 6 para la razón. La forma más simple es la distribución que trae el propio Quarto:

```bash
quarto install tinytex
```

Si prefieres una instalación de LaTeX que ya tengas en el sistema (TeX Live, MacTeX, MiKTeX), también funciona; Quarto la detecta automáticamente.

## 3. Extensión de VS Code

Abre esta carpeta en VS Code. Si tienes activadas las recomendaciones de extensiones, VS Code te ofrecerá instalar **Quarto** (`quarto.quarto`) automáticamente — si no, instálala manualmente desde el marketplace. Ya está declarada en `.vscode/extensions.json`.

La extensión da: preview en vivo, render con un botón, autocompletado de YAML/chunks, y el panel de "Visual Editor" si lo prefieres sobre markdown puro.

## 4. Estructura del proyecto

```
_quarto.yml          # configuración del libro (capítulos, formatos, tema)
index.qmd            # prefacio / portada
01-introduccion.qmd
02-descripcion-general.qmd
03-requisitos-acceso.qmd
04-modulo-viajes.qmd
05-modulo-previajes.qmd
06-modulo-preprogramacion.qmd
07-catalogos.qmd
08-dashboard.qmd
09-liquidaciones.qmd
10-panel-notificaciones.qmd
11-modulo-configuracion.qmd
styles.css            # ajustes CSS sobre el tema HTML
NOTAS-MIGRACION.md    # qué se automatizó y qué conviene revisar a mano
```

## 5. Comandos básicos

Preview en vivo (recarga al guardar):

```bash
quarto preview
```

Render completo (genera `_book/` con HTML y PDF):

```bash
quarto render
```

Render de un solo formato:

```bash
quarto render --to html
quarto render --to typst
```

En VS Code, con un archivo `.qmd` abierto, el botón **Preview** (o `Ctrl+Shift+K` / `Cmd+Shift+K`) hace lo mismo sin salir del editor.

## 6. Agregar o reordenar capítulos

Edita la lista `book.chapters` en `_quarto.yml`. El primer encabezado `#` de cada `.qmd` es el título del capítulo; Quarto numera automáticamente (no hace falta escribir "4.1" a mano en el texto).

## 7. ¿Por qué LaTeX y no Typst para el PDF?

Sé que en *IA para el Frontend* usas Typst (es más rápido y no necesita una instalación pesada), así que lo intenté primero aquí también. Pero Quarto 1.9 acaba de agregar soporte de "libros" en Typst, y por defecto usa una extensión bundled llamada `orange-book` — al probarla con la versión de Typst que trae este Quarto (0.14.2), el render falla con:

```
error: pagebreaks are not allowed inside of containers
```

Es un bug de compatibilidad entre esa extensión y la versión de Typst incluida (no algo de tu contenido ni de la configuración). Por eso el PDF por defecto usa LaTeX (`documentclass: scrreprt`, el mismo que usa Quarto para libros desde hace años — estable y bien probado). Dejé el bloque `typst:` comentado en `_quarto.yml` por si quieres intentarlo cuando Quarto o `quarto-ext/orange-book` publiquen una corrección; solo hay que descomentarlo y comentar el bloque `pdf:`.

## 8. Numeración de secciones: HTML vs. PDF

En `_quarto.yml` notarás `number-depth: 2` en HTML pero `number-depth: 1` en PDF, aunque ambos muestran los mismos dos niveles numerados ("4 Módulo de Viajes" → "4.6 Acciones Disponibles"). Es porque LaTeX cuenta la profundidad distinto: al usar capítulos (`top-level-division: chapter`), su nivel 1 ya equivale al nivel 2 de HTML. Si algún día cambias la profundidad, ajusta ambos formatos por separado y vuelve a renderizar para confirmar.
