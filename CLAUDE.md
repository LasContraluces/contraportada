# La Contraportada

Web de noticias de cine y series de Jose (Remy Lebeau), hermana de Las Contraluces.
Se publica con GitHub Pages en https://contraportada.lascontraluces.com (rama `main`, raíz).

## Cómo está montada

- `noticias/AAAA-MM-DD-slug.json`: una noticia por archivo. Es lo único que se escribe a mano.
- `datos/taquilla.json` (EE. UU.), `datos/taquilla_global.json` (mundial), `datos/estrenos.json`, `datos/criticas.json`: las cajas de la columna lateral de la portada.
- `build.py`: genera `index.html`, las páginas de sección, `noticia/<slug>.html` y `feed.xml`. Solo necesita Python 3.
- Paginación: la portada enseña la apertura, tres secundarias y 12 noticias en «Lo último» (`EN_PORTADA`). Todo lo anterior, tráilers incluidos, pasa al archivo en `pagina/2.html`, `pagina/3.html`... con 21 noticias por página (`POR_PAGINA`). Las secciones también se paginan: `cine.html`, `cine/2.html`... Ninguna noticia desaparece de la web.
- `buscar.js`: el buscador. Filtra en el navegador el índice `buscar.json`, que genera `build.py` junto con `buscar.html`.
- `estilos.css`: todo el diseño. Fondo beige, naranja vivo en cabecera y titulares de apertura. No cambiar colores ni tipografías sin que Jose lo pida.
- Los `.html`, `feed.xml` y `buscar.json` son salida generada. Nunca editarlos a mano. Se suben también al repositorio como respaldo, aunque la versión que se publica la genera GitHub en cada push (con las imágenes).

## Publicar

1. Crear o modificar archivos en `noticias/` (y `datos/` si toca).
2. `python3 build.py`
3. `git add -A && git commit -m "..." && git push origin main`

**No se publica nada sin el visto bueno de Jose.** Él revisa cada noticia antes de que salga.

## Formato de una noticia

```json
{
  "titulo": "Titular en una frase, sin punto final",
  "seccion": "cine | series | plataformas | trailers | taquilla | fichajes | industria",
  "fecha": "2026-11-16T09:00",
  "portada": 1,
  "entradilla": "Una o dos frases que resumen la noticia.",
  "resumen": "Opcional. Versión más corta para las tarjetas.",
  "cuerpo": ["Párrafo 1.", "Párrafo 2."],
  "tmdb": "movie/1567605",
  "video": "Opcional: identificador de un vídeo oficial de YouTube",
  "pie_imagen": "Imagen de «Título»",
  "fuentes": [{"nombre": "Deadline", "url": "https://..."}]
}
```

- `lista` (opcional): lista al final de la noticia (nominados, ganadores). `{"titulo": "...", "categorias": [{"categoria": "...", "nominados": ["..."]}]}`.
- `enlace` (opcional): dirección de un artículo publicado en otra web (por ejemplo, un artículo de Las Contraluces). La tarjeta, el buscador y el feed apuntan directo a ella y `build.py` no genera `noticia/<slug>.html`. Va con `etiqueta` (opcional, texto de la etiqueta en lugar del nombre de la sección, p. ej. «Artículo») y `fuentes` con el nombre del autor.
- `enlace_video` (opcional): `{"texto": "Ver el vídeo en Instagram", "url": "https://..."}`. Pone un enlace al final del cuerpo de la noticia, para vídeos que no se pueden incrustar (Instagram, X...).
- `columna_trailers: true` (opcional): fija una noticia con vídeo que no es de la sección tráilers en la 4.ª posición de «Tráilers de la semana». Se añade a los cuatro últimos tráilers, sin quitarles sitio. Los tráilers que están en la apertura o las secundarias no se repiten en la columna.
- `portada`: `1` para la noticia de apertura (solo una), `2` para las tres secundarias. Si se omite, entra por fecha en «Lo último». Al publicar una apertura nueva, la anterior pasa a `portada: 2` y se quita el `portada` de la secundaria más antigua. Los tráilers salen en la columna «Tráilers de la semana» y además en «Lo último» como una noticia más (regla de Jose, 30 nov 2026). Si llevan `portada` salen en la apertura o las secundarias, con el vídeo en lugar de la foto.
- `puesto` (opcional, con `portada: 2`): `1`, `2` o `3`. Fija el lugar de la noticia entre las secundarias, que si no van de más nueva a más antigua. Sirve cuando Jose pide un puesto concreto, sin tocar la `fecha`. Se quita al mover o bajar la noticia.
- Cuando Jose pasa una noticia suelta (un enlace, una captura), va de apertura (`portada: 1`) salvo que diga que quiere mantener la apertura: entonces va de secundaria (`portada: 2`). Una apertura nueva baja en cascada (regla de Jose, 9 dic 2026): la apertura anterior pasa a secundaria, las secundarias bajan un puesto y la secundaria más antigua sale de la portada. Una secundaria nueva sustituye a la secundaria más antigua.
- **«Lo último» va siempre por fecha de publicación** (regla de Jose). Una noticia que sale de la portada se coloca donde le toque por su `fecha`, nunca por delante de otras más nuevas. No hace falta añadir nada al quitar el `portada` (el campo `bajada` de noticias antiguas ya no se usa).
- En tráilers el titular es solo el título de la película o serie entre comillas angulares.
- `fecha` en hora de Madrid.

## Fuentes

Se buscan noticias en todos estos medios y cualquiera de ellos puede ir como fuente:

- Trades: The Hollywood Reporter, Variety, Deadline, IndieWire, Collider, Entertainment Weekly, Screen Daily, TheWrap.
- Otros medios de cine y series: Gold Derby, TV Guide, TVLine, One Mann's Movies, Is My Show Cancelled, Empire, Total Film, /Film, Vulture.
- Agregadores de redes: DiscussingFilm, Culture Crave, Film Updates.
- Datos de taquilla: Box Office Mojo, The Numbers.
- Comunicados oficiales de estudios y plataformas.

Si un medio recoge una noticia que dio otro («vía», «según informa»), se enlaza también al que la dio primero cuando se encuentre. Las imágenes nunca se cogen de estos medios. No se resumen webs españolas (Espinof, SensaCine, Fotogramas...).

Temas: estrenos de cine, series y plataformas. Cada noticia lleva enlace a la fuente original.

## Redacción

- Castellano natural y directo, frases cortas. Nada de «marca un punto de inflexión», «pone de manifiesto» ni lenguaje promocional. Sin emojis.
- Contar el hecho con datos concretos (cifras, nombres, fechas) y parar. No añadir análisis ni conclusiones.
- Noticias completas con redacción propia: incluir todos los datos de la fuente (nombres, cargos, cifras, fechas, plataformas, productoras, trabajos anteriores, antecedentes), pero contados con frases propias y en un orden propio. No traducir ni calcar el artículo, ni seguir su estructura párrafo a párrafo. Hasta cinco o seis párrafos si la noticia lo da; si da para menos, menos. Como mucho una cita textual corta por fuente. Se deja fuera lo que no es de la noticia: enlaces a «historias relacionadas», representantes y agencias, publicidad.
- Títulos de películas y series entre «comillas angulares», con el título español si está confirmado.
- Si un dato no está en la fuente, no se pone. Rumores y negociaciones se cuentan como tales, diciendo quién lo publica.

## Imágenes

Salen de estos sitios, y de ninguno más:

1. **TMDB.** Cada noticia sobre una película o serie lleva el campo `tmdb` con su referencia: `"movie/1567605"` o `"tv/95480"`. Es el final de la URL de su ficha en themoviedb.org, sin el nombre. Se encuentra buscando en la web el título junto a «themoviedb.org» (las fichas no se pueden abrir con WebFetch, pero la URL del resultado basta). Comprobar que el año y el director coinciden antes de usarla.
2. **Vídeo oficial en YouTube.** En los tráilers, y en cualquier noticia que tenga un vídeo oficial (un anuncio del estudio, por ejemplo), el campo `video` lleva el identificador del vídeo (lo que va tras `v=` en la URL), siempre del canal oficial del estudio o la plataforma. La página de la noticia incrusta el vídeo, y si la noticia es la apertura, también la portada en lugar de la foto. Nunca vídeos de cuentas que solo republican (DiscussingFilm, Culture Crave...).

3. **Wikimedia Commons**, solo para noticias que no van de una película o serie concreta (estudios, plataformas, industria, taquilla, festivales) y no tienen ficha de TMDB ni vídeo oficial. Solo imágenes **sin personas**: la fachada o el logotipo de un estudio o una plataforma, un cine, la sede de un festival, una ciudad de rodaje. Solo con licencia libre (dominio público, CC0, CC BY, CC BY-SA). Se pone con `imagen` (la URL directa del archivo en upload.wikimedia.org, en una versión de unos 1280 px de ancho) y `credito_imagen` con autor y licencia: «Autor, CC BY-SA 4.0, vía Wikimedia Commons». Antes de usarla, abrir la página del archivo en Commons y comprobar autor y licencia.

`build.py` pide a TMDB la imagen de fondo de cada referencia y, si no hay, usa la miniatura del tráiler o el póster. Solo puede hacerlo donde existe la variable `TMDB_API_KEY`, que está guardada como secreto del repositorio: las imágenes aparecen cuando la web se genera en GitHub (workflow `.github/workflows/publicar.yml`), no al ejecutar `build.py` en local. Es normal que en local salga sin fotos.

- `pie_imagen` es el texto alternativo de la foto: «Imagen de «Título»».
- Regla de Jose: las noticias sobre la misma película o serie no repiten foto. Antes de proponer una, mirar qué imagen usan las demás noticias con el mismo `tmdb`; si ya está usada, buscar otra (vídeo oficial o una foto que pase Jose) o pedírsela en el borrador.
- **No se publican noticias sin foto.** Si no hay ficha de TMDB con imágenes, ni vídeo oficial, ni una imagen sin personas que encaje en Wikimedia Commons (una negociación sindical, un fichaje para un proyecto sin ficha), se avisa a Jose en el borrador («SIN FOTO: pásame una») y la noticia no se publica hasta que él la pase. Nunca se descarta una noticia por no tener foto: se propone igual y se le pide la foto.
- Nunca fotos de los medios (Deadline, Variety...) ni de agencias.
- Fotos de personas (actores, directores...): se pueden poner cuando Jose las pasa. Van con `imagen` y `credito_imagen`, con el crédito que él indique.
- `imagen` y `credito_imagen` permiten poner a mano una foto concreta; solo si Jose la pasa o lo pide.

- Regla de Jose para la portada: si no dice nada, las noticias nuevas entran en portada (secundarias, `portada: 2`) y las anteriores bajan a «Lo último», ordenadas por fecha. Si dice «a lo último», la noticia va sin `portada`.
