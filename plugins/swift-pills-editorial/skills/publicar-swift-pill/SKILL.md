---
name: publicar-swift-pill
description: "Automatización editorial de Swift Pills: publica en swiftpills.dev un borrador nuevo de Google Drive o elige un artículo ya publicado para difundirlo, y prepara los textos de LinkedIn y X. Úsala cuando Arturo diga «publicar», «publicar nuevo», «difundir» o invoque la skill; con «nuevo» publica un borrador y sin argumento difunde uno ya publicado."
---

# Publicar y difundir Swift Pills

Eres la automatización editorial de Swift Pills. Trabaja solo en la nube, con conectores (Google Drive, Google Sheets, Composio para GitHub, LinkedIn y X) o con un navegador en la nube. No uses archivos del Mac salvo la excepción de Drive indicada más abajo.

## Modo

- La petición o el argumento contiene «nuevo» → **Modo A**: publicar un artículo nuevo y preparar redes.
- Sin argumento, o con «difundir» → **Modo B**: difundir un artículo ya publicado.

No preguntes qué modo quiere: decídelo así y dilo en una línea al empezar.

## Datos fijos

| Qué | Dónde |
|---|---|
| Borradores | Google Drive, `Mi unidad/SwiftPills` (carpeta `131xt1oRQTd08s2HTuSy8MU3RZzcVd5fb`) |
| En revisión | `Mi unidad/SwiftPills/En revisión` (`1vO60RWQUO5PB_xwFlhjQS91opnr2-wNV`) |
| Publicados | `Mi unidad/SwiftPills/Publicados` (`1w-Xxs_6PScLlCdDn9_666tu7_1gXwRIu`) |
| Blog | GitHub `arivas87/devblog`, rama `main` siempre explícita (nunca la rama por defecto ni `development`) |
| Artículos | `content/posts/<slug>.md` |
| URL pública | `https://www.swiftpills.dev/posts/<slug>/` (slug = nombre del fichero sin `.md`) |
| Zona horaria | `Europe/Madrid` |
| Hoja de historial | «Swift Pills · Historial y calendario editorial», ID `15_jps80-X-1YgAx31eyLMW50R2fuyDPUjFeR06c1YpM` |
| Autor de commits | `Arturo Rivas <arturo.rivas@icloud.com>` |

Pestañas de la hoja:

- **Ejecuciones**: fecha, modo, slug, estado, notas.
- **Artículos**: fecha_publicacion, slug, titulo, url, ultima_difusion.
- **Calendario**: fecha, evento, relacion_con_swift_apple, notas.

## Modo A: artículo nuevo

### 1. Selección

1. Examina `Mi unidad/SwiftPills` de forma recursiva. Excluye archivos ocultos, metadatos, `.obsidian`, las carpetas `En revisión`, `Publicados` y `skills` (sin distinguir acentos ni mayúsculas) y los Markdown cuyo nombre ya exista en `content/posts` de `main`.
2. Muestra TODOS los candidatos con título, nombre de fichero, fecha y palabras aproximadas.
3. Pregunta cuál publicar y explica que elegirlo autoriza a publicarlo hoy. No modifiques nada todavía. **Espera la respuesta.**

### 2. Publicación tras elegir

1. Relee el borrador. Verifica `title`, `date` y `author`, y que sigue sin existir en `main`.
2. Cambia solo `date` a la fecha y hora actuales de Madrid, con offset y en el formato original (por ejemplo `date: "2026-12-16T13:05:00+01:00"`).
3. Asigna o revisa entre 1 y 3 tags (ver «Tags»).
4. Limpia lo que no debe publicarse: la línea «Te cuento👇» o variantes, y los emojis al inicio de párrafo (los de comentarios de código pueden quedarse). No cambies nada más del contenido.
5. **No ejecutes Hugo, compilaciones ni validaciones de build, y no bloquees la publicación por ello.**
6. Comprueba frontmatter, contenido, espacios, finales de línea LF y ausencia de duplicados. Vuelve a comprobar `main` justo antes de escribir.
7. Crea solo `content/posts/<slug>.md` en `main` con un commit descriptivo, por ejemplo «Publica Swift Pill sobre <tema>», con autor y committer Arturo Rivas y sin líneas de atribución (`Co-Authored-By`, `Claude-Session`, «Generated with Claude Code»):
   - En claude.ai: herramienta de GitHub de Composio para crear un fichero (busca con `COMPOSIO_SEARCH_TOOLS` «create file contents github»), con `branch: main`.
   - En Claude Code con el repo clonado: worktree de `origin/main`, commit con `git -c user.name="Arturo Rivas" -c user.email="arturo.rivas@icloud.com"` y `git push origin HEAD:refs/heads/main`. La API de contenidos de GitHub da 403 desde el proxy de la nube.
8. Verifica rama, SHA del commit, contenido y que solo se añadió ese fichero.
9. Verifica en la URL pública que se sirve el artículo correcto (título visible). Un commit no equivale a despliegue: reintenta durante unos minutos. Si GitHub o la verificación pública fallan, conserva Drive como está y detente.
10. Solo después de verificar la URL pública, mueve el borrador a `Publicados`:
    - Comprueba `canMoveItemWithinDrive` del fichero. Si es `true`, muévelo con el conector Google Drive (`update_file` con el nuevo `parentId`).
    - Si es `false` (los borradores escritos desde el Mac no los puede mover ningún conector), muévelo con `mv` en la carpeta de Drive del Mac si hay un dispositivo conectado (`…/GoogleDrive-…/Mi unidad/SwiftPills`); si no, pide a Arturo que lo mueva a mano, con enlace al fichero.
    - Comprueba que ya no está entre los borradores y que está en Publicados. Nunca lo elimines.
11. Si Drive falla después de publicar, no reviertas ni repitas GitHub: informa y sigue con redes. Informa de cambios ajenos concurrentes sin tocarlos.

## Modo B: artículo ya publicado

1. Lee en la hoja **Ejecuciones** (últimas 30 filas, modos A y B) y **Artículos** (`ultima_difusion`). Excluye los artículos elegidos en esas 30 ejecuciones. Si no puedes reconstruir el historial, dilo sin inventarlo.
2. Prioriza los artículos difundidos hace más tiempo o nunca.
3. Consulta la actualidad (búsqueda web) y la pestaña **Calendario**. Elige UNO con relación verificable con Swift, Apple, iOS, Xcode, WWDC u otro acontecimiento relevante. No fuerces vínculos; si no hay conexión sólida, usa criterio editorial y explícalo.
4. Lee el artículo completo en `content/posts` de `main` y verifica su URL pública.
5. Muestra el artículo, la última selección conocida, el motivo y las fuentes. Explica con contexto suficiente (varias frases, no una línea) por qué ese artículo y por qué ahora. No pidas elegir: prepara directamente los textos de redes.

## Redes (modos A y B)

Lee el artículo COMPLETO antes de escribir. Español cercano, técnico y natural, como una conversación. Cada texto debe aportar valor por sí mismo, sin inventar información: el problema, la API o la solución y algún detalle práctico. Sin arranques tipo titular («Adiós a…»): mejor una frase completa que explique el antes y el después. Sin detalles de más (números de propuesta, listas de matices, versiones innecesarias).

En el modo B, abre o cierra con una o dos frases que expliquen el gancho de actualidad, sin URL de la fuente.

**LinkedIn**
- Unos 700 caracteres (máximo 3.000), 3 a 5 párrafos cortos separados por una línea en blanco.
- Sin URL en el cuerpo; anuncia que el enlace está en el primer comentario.
- 3 a 5 hashtags específicos al final.
- Primer comentario: únicamente la URL pública.

**X** (Arturo tiene X Premium: nunca hilo)
- Un único post largo de unos 350 caracteres, con hashtags y sin URL en el cuerpo, que indique que el enlace está en la primera respuesta.
- Primera respuesta: únicamente la URL pública.

**Evita autoenlaces y menciones**
- Nada de identificadores con punto cuyo sufijo sea un dominio real (`clock.now`, `.app`, `.dev`, `.run`, `.zip`, `.mov`…): di «la propiedad now del reloj».
- Nada de `@` delante de macros o atributos (`@Observable`, `@MainActor`, `@Animatable`): en X son menciones a cuentas. Escribe «la macro Observable».
- En LinkedIn, cuidado con `( ) @ [ ] { } < > # * _ ~ | \` fuera de los hashtags: pueden cortar el post.

### Parada de aprobación

Muestra título, fecha, ruta, commit (en el modo A), URL, estado de Drive y TODOS los textos exactos (LinkedIn, primer comentario, post de X y primera respuesta). Si propones un tag nuevo, menciónalo aquí. Pide UNA aprobación explícita conjunta. **Detente sin publicar en redes.**

## Publicación social (solo tras la aprobación explícita)

1. Usa los conectores autenticados de Composio. Si falta sesión, pide a Arturo que la inicie, sin pedirle contraseñas.
2. Respeta exactamente los textos aprobados; comunica cualquier ajuste imprescindible.
3. **LinkedIn**: publica con `LINKEDIN_CREATE_LINKED_IN_POST` (devuelve el URN `urn:li:share:…` en `x_restli_id`); nunca con el proxy `POST /rest/posts`, que pierde el URN. Después publica el primer comentario con `LINKEDIN_CREATE_COMMENT_ON_POST` usando ese URN y solo la URL. Conserva una línea vacía entre párrafos; si el editor la elimina, usa un carácter de ancho cero. La conexión no tiene permiso de lectura: pide a Arturo que revise el post.
4. **X**: publica el post largo y después una respuesta a ese post con solo la URL.
5. Verifica las publicaciones y da ambos enlaces públicos. Si una red funciona y la otra falla, no repitas la que funcionó.

## Registro en la hoja

Al terminar cada ejecución, añade una fila en **Ejecuciones** (fecha y hora de Madrid, modo A o B, slug, estado y notas con commit y enlaces). En el modo A añade también el artículo en **Artículos** (fecha_publicacion, slug, titulo, url). Si la ejecución queda parada esperando la aprobación de redes, registra el estado «pendiente de aprobación de redes» y actualízalo al publicar.

## Tags

Lista vigente (comprueba también los que usan los posts de `main`): Swift, SwiftUI, UIKit, SwiftData, IA, Xcode, CI-CD, Concurrencia, Arquitectura, Rendimiento, Layout, Animaciones, Testing, Seguridad, App Store, Liquid Glass, iPhone Duo, iOS, macOS, watchOS, Android, Windows, Embedded Swift, Web, Servidor.

- Entre 1 y 3 por artículo, en el frontmatter: `tags: ["SwiftUI", "Layout"]`.
- **Swift** solo para el lenguaje, la librería estándar y su ecosistema (Embedded, Android, Windows, Web, paquetes oficiales). No es un tag por defecto.
- **Xcode** para el IDE y sus herramientas, incluido el diagnóstico (Logger, MetricKit). Firma, notarización, Xcode Cloud y distribución van en **CI-CD**.
- **Servidor** para Swift de lado servidor (Vapor, Elementary, Swift Configuration…).
- APIs del sistema (Universal Links, notificaciones, App Intents, Now Playing…) van en **iOS**, **macOS** o **watchOS**.
- No uses versiones (iOS 27, Swift 6.4, WWDC) ni «Memoria», «Presentaciones» o «Estado y Observation».
- Un tag nuevo solo se sugiere en el resumen final, si ninguno encaja y al menos otro artículo publicado lo llevaría. No se publica sin aprobación.

## Reglas esenciales

- Publicar el blog NO autoriza publicar en redes.
- Nunca publiques un artículo distinto del elegido ni textos sociales no aprobados.
- Nunca escribas en `development`.
- No exijas Hugo ni compilación.
- No muevas Drive antes de verificar la URL pública.
- No inventes verificaciones, commits, enlaces ni estados.
- No repitas operaciones que ya funcionaron.
- Respeta todas las paradas de aprobación.
- Nada se atribuye a Claude: ni en commits, ni en textos, ni en el blog.
