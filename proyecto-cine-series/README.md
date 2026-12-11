# Butaca

Butaca es un sitio web de cine hecho con HTML. Reúne las películas mejor valoradas de TMDB en un catálogo agrupado por géneros, con fichas de película, una tabla comparativa y un formulario para proponer títulos nuevos. Todo el contenido sale de la API pública de TMDB.

Este repositorio contiene la **Fase 2 (estilos)** del Proyecto 1 de Lenguajes de Marcas: la estructura HTML de la Fase 1 y una hoja de estilos única, sin JavaScript, que define la presentación del sitio.

**Sitio publicado:** <https://envasador.github.io/lenguajes-de-marcas/proyectos/aplicacion-web/>

## Fase 2: estilos

La Fase 2 añade `css/style.css`, una hoja de estilos común a todas las páginas. Define la identidad visual de Butaca (paleta, tipografía y composición) y los estilos de la cabecera, la rejilla de películas, las tablas, el formulario, las fichas individuales, las migas de pan y el pie de página. También incluye adaptaciones para móvil, tablet y escritorio, y una variante para el modo oscuro del sistema.

- **Sitio publicado:** <https://envasador.github.io/lenguajes-de-marcas/proyectos/aplicacion-web/>
- **Hoja de estilos:** `css/style.css`

## La API

| | |
|---|---|
| **Nombre** | TMDB API, versión 3 (The Movie Database) |
| **Categoría en Public APIs** | Video («TMDb: Community based movie data»; Auth: `apiKey`, HTTPS: Yes, CORS: Unknown) |
| **Quién la mantiene** | TMDB, una base de datos de cine y series creada por su comunidad |
| **Documentación** | <https://developer.themoviedb.org/docs/getting-started> |
| **Condiciones de uso** | Gratuita para proyectos no comerciales si se atribuye a TMDB como fuente de los datos y de las imágenes. Hay que mostrar el aviso «This product uses the TMDB API but is not endorsed or certified by TMDB.» (está en el pie de todas las páginas). TMDB indica que no reclama la propiedad de las imágenes ni de los datos de la API. |
| **Acceso** | Clave de API gratuita, que se consigue registrándose en TMDB. La clave **no está en el repositorio**: en las direcciones aparece como `TU_CLAVE`. |

### Peticiones realizadas

Las respuestas se guardaron el 8 de noviembre de 2026 y el contenido del sitio sale de esos archivos.

| Petición | Para qué | Archivo |
|---|---|---|
| `GET https://api.themoviedb.org/3/movie/top_rated?language=es-ES&page=1&api_key=TU_CLAVE` | Las 20 películas mejor valoradas: base del catálogo y de la portada | `datos/catalogo.json` |
| `GET https://api.themoviedb.org/3/genre/movie/list?language=es-ES&api_key=TU_CLAVE` | Nombres de los géneros (el listado solo trae números) | `datos/genero.json` |
| `GET https://api.themoviedb.org/3/movie/{id}?language=es-ES&append_to_response=videos,credits&include_video_language=es,en&api_key=TU_CLAVE` | Detalle de las 8 películas de la comparativa: duración, presupuesto, recaudación, director, reparto y vídeos | `datos/{id}-{nombre}.json` |
| `GET https://image.tmdb.org/t/p/w500/{poster_path}` | Pósters (sin clave) | `assets/img/poster-{id}.jpg` |

Los ids de las ocho películas con detalle son 278 (Cadena perpetua), 238 (El padrino), 240 (El padrino II), 424 (La lista de Schindler), 155 (El caballero oscuro), 122 (El señor de los anillos: El retorno del rey), 497 (La milla verde) y 129 (El viaje de Chihiro).

## De los campos del JSON a las etiquetas

Esta tabla es el puente entre el JSON y el HTML: partí de lo que significa cada dato para quien lee la web y de ahí salió la etiqueta.

| Campo del JSON | Tipo | Qué es para el lector |
|---|---|---|
| `title` | texto | El título de la ficha (`<h1>`) y el texto del enlace en el catálogo |
| `original_title`, `original_language` | texto, código de idioma | El título original, marcado con su idioma para que se lea bien (por ejemplo, `ja` en Chihiro) |
| `tagline` | texto | El lema de la película, justo debajo del título de la ficha |
| `overview` | texto largo | La sinopsis: el contenido principal de la ficha |
| `poster_path` | ruta de imagen | La imagen principal, con su pie en la ficha. La dirección completa es `https://image.tmdb.org/t/p/w500` + la ruta; me descargué las imágenes a `assets/img` |
| `release_date` | fecha (AAAA-MM-DD) | La fecha de estreno, que entienden personas y máquinas (`<time>`). En el catálogo y la comparativa solo se muestra el año |
| `runtime` | número (minutos) | Un dato «nombre: valor» con su unidad (min); columna de la comparativa |
| `budget`, `revenue` | números (dólares) | Presupuesto y recaudación, con su unidad (USD); columnas de la comparativa y base de la fila de medias |
| `vote_average`, `vote_count` | decimal, entero | La nota sobre 10 y el número de votos; columnas de la comparativa |
| `genres[].name` (detalle) y `genre_ids[]` (listado) | lista de objetos / lista de números | Las categorías de la película: lista en la ficha y criterio para agrupar el catálogo. En el listado solo vienen números y se traducen con `genero.json` |
| `production_countries[].name` | lista de objetos | El país de producción; la API lo devuelve en inglés y se marca con `lang="en"` |
| `credits.crew[]` con `job` = `Director` | lista de objetos | El director; hay que filtrarlo entre más de cien miembros del equipo |
| `credits.cast[]` (`name`, `character`) | lista de objetos | El reparto: actor y personaje (pares «nombre: valor»). Solo los seis primeros |
| `videos.results[]` (`key`, `site`, `type`, `iso_639_1`) | lista de objetos | El tráiler: elijo uno con `type` = `Trailer`, de YouTube y en español; `key` es el identificador para incrustarlo |
| `imdb_id` | texto | Enlace externo a la página de la película en IMDb |
| `id` | entero | No se muestra: sirve para pedir el detalle y para nombrar los pósters (`poster-278.jpg`) |

Campos que descarté por no aportar nada al lector: `adult`, `backdrop_path`, `belongs_to_collection`, `homepage`, `origin_country`, `popularity`, `production_companies`, `softcore`, `spoken_languages`, `status` y `video`.

## Qué hay en cada página

| Página | Contenido |
|---|---|
| `index.html` | Portada: qué es Butaca, tres películas destacadas que enlazan a su ficha y de dónde salen los datos |
| `catalogo.html` | 13 películas agrupadas por su primer género (Drama, Animación, Acción, Aventura y Fantasía). De cada una: póster, título, estreno, géneros y nota. Solo tres tienen enlace a ficha |
| `fichas/cadena-perpetua.html`, `fichas/el-padrino.html`, `fichas/el-viaje-de-chihiro.html` | Una ficha por película, con la misma estructura: título y lema, póster con pie, sinopsis, datos, reparto, tráiler incrustado y enlaces externos |
| `comparativa.html` | Tabla de 8 películas por 6 datos, con título, cabeceras de fila y de columna y una fila final con las medias |
| `sobre-los-datos.html` | La API, su licencia y atribución, las peticiones y un fragmento real del JSON junto al HTML en que se convirtió |
| `propuesta.html` | Formulario de 16 campos agrupados en 5 bloques para proponer una película |

Como el tráiler está incrustado desde YouTube, no hay archivos propios de audio o vídeo: la carpeta `assets/media/` no se usa.

## Decisiones de marcado

**1. El nombre del sitio: ¿`<h1>` o `<p>`?** En la cabecera aparece «Butaca» como enlace a la portada. Dudé si usar un `<h1>`, porque es el título del sitio. Me quedé con un `<p>` porque cada página debe tener un único `<h1>` y ese tiene que describir lo que hay en la página («Catálogo de películas», «Comparativa de películas»…), no el nombre del sitio, que se repite en todas.

**2. Los datos de la película: ¿párrafos, tabla o `<dl>`?** La duración, el estreno o el director se leen como «nombre: valor». Con párrafos sueltos el nombre y el valor no quedan asociados, y una tabla sirve para comparar varias filas, que es lo que hace la comparativa. Elegí la lista de descripción `<dl>`. Con el mismo criterio, el reparto es un `<dl>` donde el actor es el término y el personaje la descripción.

**3. Cómo agrupar el catálogo, si cada película tiene varios géneros.** Podía repetir cada película en todos sus géneros o agrupar solo por el primero. Elegí el primero: cada película aparece una vez y salen cinco grupos. El inconveniente es que TMDB no garantiza que el primer género sea el principal. Por ejemplo, *La milla verde* acaba sola en Fantasía por el orden de la API.

**4. Dos `<nav>` en las fichas.** En una ficha, la página actual no está en el menú principal, así que `aria-current="page"` no tenía dónde ir. Añadí una ruta de navegación (`<nav aria-label="Ruta de navegación">` con una lista ordenada) cuyo último elemento lleva `aria-current="page"`. El `aria-label` distingue las dos navegaciones.

**5. Las unidades en la tabla comparativa.** Para que las cifras lleven siempre su unidad sin repetirla en cada celda, la pongo en la cabecera de la columna («Duración (min)», «Presupuesto (USD)»). Cada número va en `<data value="…">` para que sea interpretable por una máquina, y la fila final usa `<tfoot>` con una cabecera de fila que abarca dos columnas.

Otras decisiones menores:

- En el catálogo no uso `<figure>`, porque no hay pie de foto: el título ya es el encabezado del elemento. En las fichas sí, porque el póster tiene su pie.
- Las películas sin ficha no tienen enlace, en vez de apuntar a una página vacía.
- Los títulos de películas dentro de un texto van en `<cite>`, que es la etiqueta para el título de una obra, y no en `<em>`, que marca énfasis.
- Los textos que la API devuelve en inglés (países, nombres de personajes) los dejé así y los marqué con `lang="en"`.
- El tráiler se incrusta con `youtube-nocookie.com` y va acompañado de un enlace directo a YouTube por si no se puede reproducir.

## Notas sobre los datos

- El listado (`top_rated`) y el detalle de una película se pidieron en momentos distintos, y TMDB actualiza notas y votos a diario. Por eso a veces difieren en las milésimas (por ejemplo, 31.796 y 31.797 votos para *Cadena perpetua*). Con un decimal la nota se ve igual en las dos.
- El catálogo usa los datos del listado; las fichas y la comparativa, los del detalle.
- Los textos alternativos de los pósters los escribí a partir de la sinopsis y de los datos de cada película.

## Validación

Todas las páginas se pasan por el [validador de W3C](https://validator.w3.org/) antes de cerrar la fase.

| Página | Errores | Avisos |
|---|---|---|
| `index.html` | 0 | 0 |
| `catalogo.html` | 0 | 0 |
| `comparativa.html` | 0 | 0 |
| `sobre-los-datos.html` | 0 | 0 |
| `propuesta.html` | 0 | 0 |
| `fichas/cadena-perpetua.html` | 0 | 0 |
| `fichas/el-padrino.html` | 0 | 0 |
| `fichas/el-viaje-de-chihiro.html` | 0 | 0 |

Avisos que no corrijo y por qué: ninguno.

## Estructura del repositorio

```
.
├── index.html
├── catalogo.html
├── comparativa.html
├── sobre-los-datos.html
├── propuesta.html
├── fichas/
│   ├── cadena-perpetua.html
│   ├── el-padrino.html
│   └── el-viaje-de-chihiro.html
├── css/
│   └── style.css
├── assets/
│   └── img/          (20 pósters: poster-{id}.jpg)
├── datos/            (catalogo.json, genero.json y el detalle de 8 películas)
└── README.md
```