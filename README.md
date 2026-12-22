# Motifs Across Media — sitio web

Sitio público, en español e inglés, del proyecto **«Motifs Across Media: AI Analysis of Prehispanic Atacama Visual Systems»** (HAVI Atacama). El proyecto estudia con inteligencia artificial los motivos de la cerámica, los geoglifos y el arte rupestre de Arica y Parinacota en el período Intermedio Tardío (1000–1400 d.C.). Lo desarrollan CENIA, la Universidad de Tarapacá, la Pontificia Universidad Católica de Chile y la Universidad de Chile, con financiamiento del programa Humanities and AI Virtual Institute (HAVI) de Schmidt Sciences.

| | |
| --- | --- |
| **Sitio publicado** | https://motifs-atacama.github.io (portada de idioma), https://motifs-atacama.github.io/es/ y https://motifs-atacama.github.io/en/ |
| **Repositorio** | https://github.com/motifs-atacama/motifs-atacama.github.io |
| **Editor de contenido** | https://app.pagescms.org/motifs-atacama/motifs-atacama.github.io/main |
| **Repositorio de origen** | https://github.com/Laboratorio-de-Arqueologia-Digital-UC/havi-atacama-web (LAD UC; este repositorio es un fork de él) |
| **Licencia del contenido** | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |

Es un sitio estático: se compila en una carpeta de archivos HTML, CSS e imágenes que cualquier servidor web puede publicar, sin base de datos ni servidor de aplicaciones.

## Para el equipo: cómo editar el sitio

El contenido se edita desde el navegador con [Pages CMS](https://app.pagescms.org), sin tocar código.

1. Entra a https://app.pagescms.org/motifs-atacama/motifs-atacama.github.io/main con tu cuenta de GitHub o con el enlace de invitación que te llegó por correo. Si no tienes acceso, pídelo a quien administre la organización `motifs-atacama`; las invitaciones se envían desde Pages CMS, en la opción de colaboradores del repositorio.
2. En el menú de la izquierda elige qué editar:
   - **Avances (noticias):** crea una noticia con «Add an entry». Sirve también para notas de prensa: resume la nota con palabras propias y enlaza a la publicación original.
   - **Equipo:** una ficha por persona, con su foto cuadrada.
   - **Hitos:** el cronograma y el estado de cada entregable.
   - **Recursos (publicaciones, datos, código):** a medida que existan.
   - **Páginas:** los textos fijos de Proyecto, Soportes, Metodología, Equipo, Hitos, Avances, Recursos, Licencia y Contacto.
   - **Portada:** el título, la bajada, el realce DStretch, los tres soportes y los pasos de «Cómo trabajamos».
   - **Datos del sitio (contacto y créditos):** el enlace al formulario de contacto, la frase de financiamiento y las instituciones del pie.
3. Llena cada campo en **español y en inglés**. Los obligatorios están marcados.
4. Presiona **Save**. Uno o dos minutos después, el cambio aparece publicado en https://motifs-atacama.github.io.

Reglas del contenido:

- **Enlaces y formato:** todos los campos de texto (bajadas, resúmenes, pies de foto, descripciones, cuerpos) aceptan negritas, cursivas y enlaces con la barra del editor. Cuando el texto mencione una norma, un estándar, un programa o una herramienta (por ejemplo, los principios FAIR o Zenodo), enlázalo a su fuente oficial. Los enlaces a otros sitios se marcan con una flecha pequeña.
- **Imágenes:** súbelas en JPG, con un máximo de unos 3000 px de lado; el sitio genera versiones livianas automáticamente. Cada imagen necesita su **crédito** y su **texto alternativo**, una frase que describa lo que se ve para personas que usan lector de pantalla. En las fotos del equipo, si se deja vacío, se usa «Retrato de» y el nombre. Usa solo imágenes del proyecto o con permiso; no copies fotos de prensa.
- **Contacto:** todo el contacto del sitio (pie de página y página Contacto) lleva al formulario de Google Forms cuyo enlace está en **Datos del sitio → Enlace al formulario de contacto**. El campo solo acepta enlaces de Google Forms. Los avisos de nuevas respuestas se configuran en el propio formulario (Respuestas → «Recibir notificaciones por correo electrónico de nuevas respuestas»). El correo de contacto solo se muestra si ese enlace queda vacío.
- **Licencia:** el contenido se publica bajo CC BY-SA 4.0. La pestaña Licencia se edita en **Páginas → licencia**, y el aviso con los íconos de Creative Commons aparece al pie de la portada de idioma y del inicio.
- **Portada de idioma:** https://motifs-atacama.github.io muestra una portada para elegir español o inglés. El navegador recuerda la elección (también la que se hace con el selector de idioma del menú) y en la siguiente visita entra directo. Para volver a ver la portada, agrega `?idioma` a la dirección.
- **Mapas y modelos 3D:** en «Mapas y modelos 3D incrustados», elige ArcGIS o Sketchfab y pega el enlace público. Solo se aceptan enlaces `https` de arcgis.com o sketchfab.com. El mapa debe estar compartido como público en ArcGIS Online y mostrar las ubicaciones con el nivel de detalle que defina el inventario.
- **Borradores:** una noticia marcada como «Borrador» no se publica.
- **Errores:** si falta un campo obligatorio, si una imagen queda sin texto alternativo o si un enlace no se convierte bien, la compilación falla y el sitio publicado no cambia. El motivo aparece en la pestaña [Actions](https://github.com/motifs-atacama/motifs-atacama.github.io/actions) del repositorio.

## Publicación

Cada cambio en la rama `main` (incluidos los que se guardan desde Pages CMS) ejecuta el flujo `.github/workflows/build.yml`, que compila el sitio, lo revisa y lo publica con GitHub Pages en https://motifs-atacama.github.io. En el repositorio debe estar activado **Settings → Pages → Source: GitHub Actions**.

Al inicio del flujo se fijan tres valores:

| Variable | Valor | Para qué sirve |
| --- | --- | --- |
| `SITE_URL` | `https://motifs-atacama.github.io` | Dirección pública, usada en metadatos y enlaces absolutos |
| `BASE_PATH` | `/` | Ruta del sitio dentro del dominio (en la raíz) |
| `NO_INDEXAR` | `'false'` | Con `'true'`, las páginas llevan `noindex` y los buscadores no las indexan |

Cada compilación deja además una copia descargable del sitio, el artefacto `sitio-motifs-atacama` (carpeta `dist/`), que puede copiarse tal cual a cualquier servidor web. Si más adelante el sitio pasa a un dominio propio (por ejemplo, de CENIA), basta con cambiar `SITE_URL` y configurar el dominio en Settings → Pages, o copiar ese artefacto al servidor.

### Relación con el repositorio del LAD

Este repositorio nació como fork de `Laboratorio-de-Arqueologia-Digital-UC/havi-atacama-web`, que se conserva como respaldo. Los dos avanzan por separado: el sitio vivo y el que se edita en Pages CMS es este. El repositorio del LAD sigue publicando la versión anterior en https://laboratorio-de-arqueologia-digital-uc.github.io/havi-atacama-web/, que ya no recibe cambios. Para traer cambios desde el original, usa el botón **Sync fork** de GitHub.

## Estructura

| Carpeta o archivo | Contenido |
| --- | --- |
| `src/content/` | Todo el contenido editable, en archivos YAML (uno por noticia, persona, hito, página, etc.) |
| `src/content.config.ts` | Los campos obligatorios y su validación |
| `src/assets/media/` | Imágenes del contenido |
| `src/pages/index.astro` | Portada de elección de idioma |
| `src/pages/[lang]/` | Las páginas; cada una existe en `/es/` y `/en/` |
| `src/components/` | Componentes: realce DStretch, figuras, incrustaciones, contacto, licencia, etc. |
| `src/lib/i18n.ts` | Textos fijos de la interfaz en ambos idiomas |
| `src/lib/markdown.ts` | Conversión del texto enriquecido (enlaces, negritas) |
| `scripts/verificar.mjs` | Revisión automática tras compilar: texto alternativo y Markdown sin convertir |
| `scripts/relativize.mjs` | Versión con rutas relativas para vistas previas sin servidor |
| `.pages.yml` | Formularios de Pages CMS |
| `.github/workflows/build.yml` | Compilación y publicación |
| `.claude/skills/` | Skills de diseño para agentes (ver `.claude/skills/README.md`) |
| `PRODUCT.md`, `DESIGN.md` | Contexto del producto y sistema visual |

## Para desarrollo

Se necesita Node.js 22 o superior.

```bash
npm ci
npm run dev            # http://localhost:4321
npm run build          # compila en dist/ y ejecuta la revisión automática
npm run build:preview  # además genera preview/, con rutas relativas, para abrir sin servidor
```

Para compilar exactamente como en GitHub Pages:

```bash
SITE_URL=https://motifs-atacama.github.io BASE_PATH=/ npm run build
```
