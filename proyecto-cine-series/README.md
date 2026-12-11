# Butaca

Butaca es un sitio web de cine hecho con HTML y CSS. Reúne las películas mejor valoradas de TMDB en un catálogo agrupado por géneros, con fichas de película, una tabla comparativa y un formulario para proponer títulos nuevos. Todo el contenido sale de la API pública de TMDB.

Este repositorio contiene las dos fases del Proyecto 1 de Lenguajes de Marcas: la estructura HTML de la Fase 1 y la hoja de estilos única de la Fase 2, sin JavaScript. Cada fase se documenta en su propio apartado.

## Fase 1 · La estructura

### La API

| | |
|---|---|
| **Nombre** | TMDB API, versión 3 (The Movie Database) |
| **Categoría en Public APIs** | Video («TMDb: Community based movie data»; Auth: `apiKey`, HTTPS: Yes, CORS: Unknown) |
| **Quién la mantiene** | TMDB, una base de datos de cine y series creada por su comunidad |
| **Documentación** | <https://developer.themoviedb.org/docs/getting-started> |
| **Condiciones de uso** | Gratuita para proyectos no comerciales si se atribuye a TMDB como fuente de los datos y de las imágenes. Hay que mostrar el aviso «This product uses the TMDB API but is not endorsed or certified by TMDB.» (está en el pie de todas las páginas). TMDB indica que no reclama la propiedad de las imágenes ni de los datos de la API. |
| **Acceso** | Clave de API gratuita, que se consigue registrándose en TMDB. La clave **no está en el repositorio**: en las direcciones aparece como `TU_CLAVE`. |

#### Peticiones realizadas

Las respuestas se guardaron el 8 de noviembre de 2026 y el contenido del sitio sale de esos archivos.

| Petición | Para qué | Archivo |
|---|---|---|
| `GET https://api.themoviedb.org/3/movie/top_rated?language=es-ES&page=1&api_key=TU_CLAVE` | Las 20 películas mejor valoradas: base del catálogo y de la portada | `datos/catalogo.json` |
| `GET https://api.themoviedb.org/3/genre/movie/list?language=es-ES&api_key=TU_CLAVE` | Nombres de los géneros (el listado solo trae números) | `datos/genero.json` |
| `GET https://api.themoviedb.org/3/movie/{id}?language=es-ES&append_to_response=videos,credits&include_video_language=es,en&api_key=TU_CLAVE` | Detalle de las 8 películas de la comparativa: duración, presupuesto, recaudación, director, reparto y vídeos | `datos/{id}-{nombre}.json` |
| `GET https://image.tmdb.org/t/p/w500/{poster_path}` | Pósters (sin clave) | `assets/img/poster-{id}.jpg` |

Los ids de las ocho películas con detalle son 278 (Cadena perpetua), 238 (El padrino), 240 (El padrino II), 424 (La lista de Schindler), 155 (El caballero oscuro), 122 (El señor de los anillos: El retorno del rey), 497 (La milla verde) y 129 (El viaje de Chihiro).

### De los campos del JSON a las etiquetas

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

### Qué hay en cada página

| Página | Contenido |
|---|---|
| `index.html` | Portada: qué es Butaca, tres películas destacadas que enlazan a su ficha y de dónde salen los datos |
| `catalogo.html` | 13 películas agrupadas por su primer género (Drama, Animación, Acción, Aventura y Fantasía). De cada una: póster, título, estreno, géneros y nota. Solo tres tienen enlace a ficha |
| `fichas/cadena-perpetua.html`, `fichas/el-padrino.html`, `fichas/el-viaje-de-chihiro.html` | Una ficha por película, con la misma estructura: título y lema, póster con pie, sinopsis, datos, reparto, tráiler incrustado y enlaces externos |
| `comparativa.html` | Tabla de 8 películas por 6 datos, con título, cabeceras de fila y de columna y una fila final con las medias |
| `sobre-los-datos.html` | La API, su licencia y atribución, las peticiones y un fragmento real del JSON junto al HTML en que se convirtió |
| `propuesta.html` | Formulario de 16 campos agrupados en 5 bloques para proponer una película |

Como el tráiler está incrustado desde YouTube, no hay archivos propios de audio o vídeo: la carpeta `assets/media/` no se usa.

### Decisiones de marcado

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

### Notas sobre los datos

- El listado (`top_rated`) y el detalle de una película se pidieron en momentos distintos, y TMDB actualiza notas y votos a diario. Por eso a veces difieren en las milésimas (por ejemplo, 31.796 y 31.797 votos para *Cadena perpetua*). Con un decimal la nota se ve igual en las dos.
- El catálogo usa los datos del listado; las fichas y la comparativa, los del detalle.
- Los textos alternativos de los pósters los escribí a partir de la sinopsis y de los datos de cada película.

## Fase 2 · La presentación

En la Fase 2 he creado `css/style.css`, una sola hoja que enlazan las ocho páginas (las fichas, con `../css/style.css`). He dejado el HTML sin estilos: no hay atributos `style` ni bloques `<style>`.

He reunido en la hoja los colores, la tipografía, la composición y los estilos de la cabecera, la rejilla, las tablas, el formulario, las fichas, las migas y el pie. También he preparado la adaptación a móvil, tablet y escritorio, y el modo oscuro. Cuento cómo lo he comprobado en [Accesibilidad](#accesibilidad) y [Validación](#validación).

- **Hoja de estilos:** `css/style.css`

### Paleta de colores

He definido los colores una sola vez, como variables en `:root`. Para el modo oscuro, el bloque `@media (prefers-color-scheme: dark)` cambia esos mismos valores. Así, si quiero cambiar el color principal, solo tengo que modificar una línea para que se actualice en todas las páginas.

| Variable | Claro | Oscuro | Uso |
|---|---|---|---|
| `--color-ink` | `#18202a` | `#e8edf3` | Texto principal |
| `--color-muted` | `#5f6a79` | `#abb5c1` | Texto secundario: introducciones, migas, pies de imagen y ayudas |
| `--color-accent` | `#b53232` | `#e36a6a` | Acento: bordes, botón principal y foco |
| `--color-accent-dark` | `#822121` | `#f08a8a` | Enlaces y estados de hover |
| `--color-background` | `#f3efe7` | `#111820` | Fondo de la página |
| `--color-surface` | `#ffffff` | `#1b2430` | Tarjetas, secciones y formulario |
| `--color-border` | `#ddd5c7` | `#3a4654` | Bordes y separadores |

En el modo oscuro he intercambiado los dos rojos: `--color-accent-dark` queda más claro que `--color-accent` para que los enlaces se lean sobre el fondo. He dejado tres colores fuera de las variables porque siempre van sobre su propio fondo: la cabecera y el pie (`#111820` con texto blanco), la cabecera de las tablas (`#29333f`) y los bloques de código (`#202832`).

### Tipografía

He elegido Georgia para todo el sitio, con Times New Roman y una serif normal como alternativas. No he descargado ninguna fuente: así evito peticiones a otros servidores, el texto no parpadea al cargar y se sigue leyendo igual sin conexión.

Para marcar la jerarquía, he combinado distintos tamaños y pesos:

- El título de la página va con `clamp(2rem, 5vw, 3.5rem)` y un interlineado de `1.05`.
- Los títulos de sección, con `clamp(1.5rem, 3vw, 2rem)`; los subtítulos, a `1.25rem`.
- Los títulos de las tarjetas y de las secciones de las fichas van entre `1.15rem` y `1.4rem`.
- El texto de apoyo (pies, ayudas y migas) va entre `0.85rem` y `0.92rem`, y el cuerpo tiene un interlineado de `1.6`.
- Uso negrita en los términos de las listas de descripción, en las etiquetas y en las leyendas del formulario, y cursiva en el lema de la ficha.

### Composición

- He centrado el contenido en `min(1180px, 100% - 2rem)`.
- He dado a las secciones y las tarjetas la misma superficie, un borde de 1px, un radio de `0.5rem` y una sombra suave.
- He montado el catálogo con `repeat(auto-fit, minmax(220px, 1fr))`, para que las columnas se añadan cuando hay espacio.
- He organizado cada ficha en dos columnas (`minmax(220px, 330px)` y `1fr`). El póster ocupa cuatro filas y la cabecera cruza las dos.
- He limitado el formulario a 850px y los controles a 480px.
- He puesto las tablas dentro de `.table-scroll`, con `overflow-x: auto`. La comparativa mide 850px y la de peticiones, 720px.
- He añadido cambios al pasar el ratón y `:focus-visible` a los enlaces, el menú y los botones; el contenedor de las tablas también tiene foco visible.

### Diseño adaptable

He adaptado el sitio con un punto de ruptura principal de 760px y una rejilla que añade columnas cuando hay espacio:

| Ancho | Comportamiento |
|---|---|
| Hasta 760px | La cabecera se apila en columna, los enlaces del menú tienen 44px de alto, las listas de datos pasan a una columna y la ficha también, con el póster limitado a 330px. El catálogo se queda en una columna en los móviles estrechos. |
| 761px en adelante | La cabecera vuelve a una fila y la ficha recupera sus dos columnas; el catálogo ya muestra tres columnas. |
| 1440px | El catálogo llega a cinco columnas. |

Lo probé a 320, 390, 480, 768, 1024 y 1200px en las ocho páginas, y también en los límites de 760/761, 820, 900 y 1440px. En ninguno de esos anchos la página se desplaza en horizontal y los pósters mantienen su proporción.

**La tabla comparativa en el móvil.** Preferí dejar la tabla entera y desplazarla solo dentro de `.table-scroll`, con `overscroll-behavior-x: contain` para que el gesto no arrastre también la página. Pensé en convertir cada fila en una tarjeta, pero la comparación se hace entre columnas y en tarjetas las cifras dejarían de estar alineadas. La tabla conserva su `<caption>`, las cabeceras de fila y columna y la fila de medias. El contenedor lleva `tabindex="0"`, `role="region"` y un `aria-label`, y se ve el foco cuando lo recorres con el teclado.

### Modo oscuro

He configurado el modo oscuro para que se active cuando el sistema lo usa. Además de cambiar las variables, he ajustado los elementos que no dependen de ellas: el título principal (`#f5f7fa`), el fondo de los pósters (`#2a3542`), las sombras, el fondo de las citas (`#252f3b`), las filas alternas, el pie de la tabla y los controles del formulario. Con `color-scheme: dark`, los controles nativos (fecha, selector, barras de desplazamiento) también aparecen en oscuro.

### Accesibilidad

He comprobado que se puede recorrer todo el sitio con el teclado. El primer elemento que recibe el foco es «Saltar al contenido»; después van la marca, el menú y el contenido. Al enfocarse, los enlaces cambian de color, la navegación y los botones muestran un contorno de 2–3px y el contenedor de las tablas, uno de 3px separado del borde. No he quitado el foco con `outline: none` en ningún sitio.

Para el contraste medí los colores reales de la hoja:

| Combinación | Claro | Oscuro |
|---|---|---|
| Texto principal sobre el fondo | 14.32:1 | 15.18:1 |
| Texto secundario sobre el fondo | 4.79:1 | 8.60:1 |
| Texto secundario sobre tarjeta | 5.49:1 | 7.54:1 |
| Enlace sobre el fondo | 8.37:1 | 7.41:1 |
| Texto del botón sobre el acento | 6.06:1 | 7.41:1 |

He comprobado que todas las combinaciones superan el 4.5:1 que pide el nivel AA para texto normal.

Pasé Lighthouse (13.4.1) por cinco páginas: portada, catálogo, comparativa, propuesta y la ficha de *El padrino*. En las cinco obtuve **100 en accesibilidad, 100 en buenas prácticas y 100 en SEO**. Como Lighthouse no me dice cómo se ve la página a cada ancho, también comprobé la adaptación por separado, con los anchos de arriba.

Estas son las cosas que encontré y cómo las arreglé:

- El texto secundario del modo claro (`#657181` sobre `#f3efe7`) daba **4.33:1**, por debajo de AA. Lo oscurecí a `#5f6a79`, que da 4.79:1 sobre el fondo y 5.49:1 sobre las tarjetas.
- Ni el menú ni los botones tenían un contorno de foco propio. Les puse uno de 2px a los enlaces del menú y de 3px a los botones.
- En el móvil, los enlaces del menú tenían una zona táctil muy pequeña. Ahora miden 44px de alto.
- Añadí `overscroll-behavior-x: contain` al contenedor de las tablas para que el desplazamiento horizontal no se contagie a la página.
- Los pósters se estiraban porque el HTML lleva `width` y `height`. Con `img { height: auto; }` recuperaron su proporción.

### Validación

Al cerrar la Fase 2 (11 de diciembre de 2026), pasé las ocho páginas por el [validador HTML del W3C](https://validator.w3.org/nu/) y la hoja por el [validador CSS](https://jigsaw.w3.org/css-validator/). En todos los casos obtuve **0 errores y 0 avisos**.

| Documento | Errores | Avisos |
|---|---|---|
| `index.html` | 0 | 0 |
| `catalogo.html` | 0 | 0 |
| `comparativa.html` | 0 | 0 |
| `propuesta.html` | 0 | 0 |
| `sobre-los-datos.html` | 0 | 0 |
| `fichas/cadena-perpetua.html` | 0 | 0 |
| `fichas/el-padrino.html` | 0 | 0 |
| `fichas/el-viaje-de-chihiro.html` | 0 | 0 |
| `css/style.css` | 0 | 0 |

Avisos que no corrijo y por qué: ninguno.

### Contenido y presentación

Separar el contenido de la presentación me ha servido para cambiar el aspecto de todo el sitio sin tocar el HTML. El caso más claro fue el de los pósters: las fichas llevan `width="500"` y `height="750"` en el `<img>`, y al ponerles `width: 100%` con la hoja se estiraban. Me bastó con añadir `img { height: auto; }` una vez para que las tres fichas y el catálogo volvieran a tener su proporción. Con los colores pasa lo mismo: cambiando `--color-muted` en una línea se ajustaron a la vez las migas, las introducciones, los pies de imagen y las ayudas del formulario de las ocho páginas.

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