# Resonancia — instrucciones para Claude Code

## Qué es este proyecto
Material docente en Quarto de la asignatura *Monitorización de la Salud
Estructural* (Máster Universitario en Ingeniería Industrial, Universidad de Córdoba):
*Vibraciones, señales y monitorización de la salud estructural*. Responsable único: Rafael Castro Triguero
(GitHub `me1catrr`). Se publica en https://me1catrr.github.io/resonancia/.

Dos vías y recursos:
- **M** (`mse/`): Monitorización de la Salud Estructural, una unidad por sesión (M0–M12).
- **L** (`labs/`): laboratorios; L1–L8 = prácticas oficiales P1–P8; PG = proyecto globalizador.
- **R** (`recursos/`): R1 Puente de Palma del Río, R2 Puente de Torroja, R3 SMART-BRIDGES,
  R4 Viaducto Guadiato (LAV Madrid–Sevilla) y R5 Puente de Méndez Núñez (BRIDGEXT), una carpeta
  por unidad. `recursos/index.qmd` es la
  vista general: catálogo de datos y referencia de Resonancia.jl. `recursos/` conserva además
  `_tema.jl` (tema de figuras que incluyen R y M), `bibliografia.bib`, `js/`, `tikz/` e `identidad/`.

Este repositorio es independiente: no depende de otros sitios ni enlaza a ellos para sus
prerrequisitos. Las referencias a otros sitios solo se añaden cuando hagan falta de verdad.
Es, a la vez, el catálogo al que enlazan los demás (véase *Catálogo central de recursos de datos*).

Regla de reparto: el concepto se explica en M y su aplicación, con Julia y con Claude Code, se
practica en L. No duplicar contenidos: enlazar entre unidades.

## Trabajo en varios equipos
El responsable trabaja en varios Mac (despacho, portátil, casa). GitHub es la fuente de verdad
del repositorio; cada equipo tiene su clon en `~/Proyectos/resonancia`.
- **Al empezar.** El hook `SessionStart` (`.claude/hooks/comprobar-sincronizacion.sh`) hace
  `git fetch` e informa. Si la copia va por detrás, tiene commits sin subir o cambios sin
  commit, díselo al usuario antes de editar nada y propón cómo resolverlo.
- **Memoria.** Lo que haya que recordar se escribe en las notas de trabajo de la unidad
  (`_plan/ESTADO.md` en M, `_pendiente.md` en R), no en la memoria automática de Claude, que es
  local de cada equipo.
- **Al cerrar.** Actualiza las notas de la unidad, propón el commit y recuerda que, antes de
  cambiar de equipo, hace falta el push (que sigue requiriendo petición explícita).
- **Satélite en iCloud.** Lo que Git no lleva pero debe estar en todos los equipos vive en
  `iCloud Drive/Claude/resonancia/` y se enlaza desde aquí: `docs/` (apuntes de consulta) y
  `_bandeja.md` (ideas apuntadas desde el iPhone o el iPad). Al empezar una sesión, si
  `_bandeja.md` tiene entradas, resúmelas y propón a qué unidad llevarlas; vacía solo las que
  el usuario dé por tramitadas.
- **Lo que no sale de su equipo.** `datos/privados/`, `datos/reales/` y `datos/zenodo/` no van a
  iCloud ni a GitHub; `_capturas/` se regenera con las pruebas.

## Fuente de verdad
`temario.yml` define identificadores, títulos, carpetas, prerrequisitos
y temas de todas las unidades. No inventes unidades ni
identificadores. Si algo falta o cambia, propón primero el cambio en
`temario.yml` y espera aprobación.

## Convenciones de contenido
- Español de España. Término técnico inglés entre paréntesis la primera vez.
- Unidades SI. Notación: f (Hz), ω (rad/s), ζ (amortiguamiento), M, C, K.
- Julia primero. Pestaña Python paralela solo en unidades con `python: true`.
  Excepciones declaradas: L5 (C/C++ y Python) y L8 (Python).
- Toda página que ejecute Julia lleva `engine: julia` en su cabecera.
  Nunca uses Jupyter ni IJulia.
- El código Python de las pestañas no se ejecuta en la web: su versión
  probada vive en la carpeta `python/` de la unidad, con test pytest.
- Figuras con CairoMakie. Datos aleatorios siempre con semilla fija.
- No reproduzcas texto de libros ni de fuentes con copyright: redacta con
  palabras propias y cita con `recursos/bibliografia.bib`.

## Plantilla de unidad (orden fijo de secciones)
1. Objetivos y prerrequisitos
2. Teoría breve
3. Práctica guiada (pestañas Julia/Python cuando proceda)
4. «Pídeselo a Claude»: `.callout-tip` con el prompt y un apartado *Verifica*
5. Ejercicios
6. «La doy por superada si…»
Diapositivas: `slides.qmd` (reveal.js) en la misma carpeta de la unidad.

## Metadatos obligatorios en la cabecera de cada unidad
`id`, `title`, `via`, `requiere`, `estado` (borrador | revisado |
publicado), y cuando proceda `sesion`, `practica` y `verificado`
(versiones de Claude Code y Julia con las que se comprobó).

## Código y entornos
- Un único entorno Julia en la raíz (`Project.toml` + `Manifest.toml`).
- `Resonancia.jl/` es un paquete local incorporado con `Pkg.develop`.
  Toda función reutilizable va al paquete con docstring y test; no copies
  funciones entre páginas.
- Python: entorno gestionado con `uv` (`pyproject.toml`). No uses conda.
- `_freeze/`: toda página con código Julia (`engine: julia`) se commitea junto
  con su `_freeze/`. Tras editarla, `quarto render <fichero>` y, en el mismo
  commit, la página y los ficheros que cambien en `_freeze/`. La publicación en
  GitHub Actions no tiene Julia y lee `_freeze/`: si falta o está desactualizado,
  la publicación falla. No ignores `_freeze/` en `.gitignore`.

## Figuras, cajas y bibliografía
- **Reparto de figuras.** TikZ para mecánica, esquemas geométricos, diagramas de
  bloques y enunciados de ejercicios; Makie u OJS (con deslizadores) para datos y
  simulaciones; FigureLabs solo para ilustraciones conceptuales, tras comprobar
  sus condiciones de uso. Nada de capturas de páginas como sustituto del texto.
- **TikZ.** Fuente `fig/nombre.tex` (`\documentclass[tikz,border=4pt]{standalone}` y
  `\usepackage{resonancia}`, estilo en `recursos/tikz/resonancia.sty`). Se compila con
  `julia --project=. scripts/compilar_tikz.jl` y se commitean el `.tex` y el `.svg`
  (la publicación no tiene LaTeX). `--comprobar` detecta SVG ausentes o desactualizados.
- **Figuras en la página.** Pie, `{#fig-…}` y `fig-alt` obligatorios. Las simulaciones
  interactivas se rotulan «Simulación n» (para no chocar con «Figura n»).
- **Cajas** (`styles.css`): `{#def-…}` definición, `{#thm-…}`/`{#prp-…}` resultado,
  `{#exm-…}` ejemplo resuelto, `.callout-note .demostracion collapse="true"`
  demostración plegable, `.callout-tip .idea-clave` idea clave, `.callout-warning`
  errores frecuentes; `.caso-real`, `.curiosidad` y `.reto` (`.callout-note … icon=false`).
  Simuladores en `.laboratorio .solo-pantalla` con su figura estática en `.solo-impresion`.
  El color nunca es la única señal.
- **Bibliografía.** Una sola fuente, `recursos/bibliografia.bib`, con `keywords`
  (grupo) y `verificado` (`sí:`, `parcial:` o `no:` + cómo). Las páginas que citan llevan
  `citation-location: margin` en su cabecera (no ponerlo a nivel de proyecto: rompe el
  render de las páginas sin citas). El informe de trabajo `recursos/_bibliografia.qmd`
  (no se publica) se regenera con `julia --project=. scripts/generar_bibliografia.jl`
  (`--comprobar` para verificar).
- **Historia y noticias.** `::: {.callout-note .historia icon=false title="Un poco de historia: …"}`
  y `.noticia` (`title="En las noticias: …"`). Solo hechos comprobados en una fuente que se
  enlaza (con fecha de consulta); si hay discrepancia entre fuentes, se dice. Nada de
  copiar texto ajeno: resumen propio y enlace.
- **Portada de cada unidad.** `fig/portada.tex` (TikZ, 12×3.6 cm) y, justo bajo la cabecera,
  `![](fig/portada.svg){.portada fig-alt="…"}`.
- **Referencias al final.** Además del margen, `scripts/referencias.lua` añade la lista
  «Referencias» al final de las páginas con citas al margen.
- **Licencias.** El contenido va bajo CC BY-SA 4.0. No copies texto, figuras ni capturas
  de cursos o documentación de Anthropic (AI Fluency es CC BY-NC-SA, incompatible):
  redacta con palabras propias, cita y enlaza.

## Ejercicios intercalados
Tras cada apartado de teoría, 1–3 ejercicios de autoevaluación en Markdown:
`::: {.ejercicio tipo="…" id="mX-Y-nombre" respuesta="…" tol="1%" unidad="…"}` con
hijos opcionales `.pista`, `.solucion`, `.opciones` (lista), `.retro` (lista paralela a `.opciones`
con el comentario razonado de cada opción), `.rubrica` y `.criterios` (listas de autoevaluación). Tipos: `vf`, `opcion` (`multiple="true"`), `numerico`,
`abierta`, `programacion` (con `respuesta` si hay resultado numérico), `investigacion`
(casos reales e históricos, con criterios de verificación) y `encuesta`
(reflexión no evaluada). El filtro `scripts/ejercicios.lua` y `recursos/js/ejercicios.js`
los activan; todo ocurre en el navegador y se guarda en `localStorage`, nada se envía
(sin envío de datos). Toda respuesta numérica se comprueba antes en Julia. Pruebas:
`deno test --no-check --allow-read recursos/js/` con el Deno de Quarto.

## Datos
- `datos/sinteticos/`: en git, públicos.
- `datos/reales-publicables/`: solo con permiso confirmado.
- `datos/privados/`: NUNCA lo leas, listes, copies ni menciones su contenido.
- Cada conjunto de datos lleva una ficha `.meta.toml` (origen, sensor, fs,
  unidades, licencia, publicable).

## Catálogo central de recursos de datos
RESONANCIA es el catálogo central y la fuente canónica de los recursos de datos de
monitorización estructural del responsable. Los demás repositorios docentes y científicos
(PULSO y los que vengan) enlazan a sus fichas y no las duplican.
1. **Una ficha por recurso.** Cada recurso tiene una única unidad R (R1, R2…) con el
   contexto del proyecto, la estructura, la instrumentación, las campañas, la procedencia,
   los metadatos, las limitaciones, la licencia, los DOI y las publicaciones relacionadas.
   Corregir un metadato o añadir una publicación se hace aquí y solo aquí.
2. **Catálogo, no depósito.** Los ficheros originales se quedan en Zenodo o en su
   repositorio autorizado, preferentemente con DOI. RESONANCIA no los vuelve a publicar ni
   los descarga para guardarlos. En `datos/reales-publicables/` solo van las fichas
   `.meta.toml`, las fotos autorizadas y extractos mínimos cuando una unidad los necesite
   para explicar un método (como los de Torroja en M3), siempre con su ficha y su enlace al
   original.
3. **Reparto.** RESONANCIA describe los recursos y enseña a analizarlos. PULSO explica la
   instrumentación, la configuración y la adquisición. Otros repositorios desarrollan
   métodos y aplicaciones. Cada uno, cuando usa un caso real, enlaza a la ficha R.
4. **Enlaces estables.** Las referencias entre repositorios usan URL públicas estables
   (`https://me1catrr.github.io/resonancia/recursos/rN-…/`), nunca rutas locales,
   submódulos ni dependencias de compilación. RESONANCIA no depende de otros repositorios.
5. **Nada en paralelo.** No se crean fichas, inventarios, galerías ni copias de conjuntos de
   datos en otros repositorios. Se admiten ejemplos mínimos o resultados derivados para
   explicar un método, identificando y enlazando el recurso R original.

## Apuntes de consulta (solo locales)
- Los PDF de referencia están en `docs/`, en la raíz del proyecto: un enlace simbólico,
  ignorado por Git, a `iCloud Drive/Claude/resonancia/docs` (véase «Trabajo en varios
  equipos»). No es documentación pública.
- Consulta únicamente los documentos necesarios cuando el usuario lo solicite;
  pide autorización de acceso si corresponde. No se conceden permisos generales
  de lectura de otras carpetas por esta configuración.
- Cita el título del documento y la página. No añadas enlaces de descarga,
  enlaces `file://` ni rutas locales a los PDF en las páginas publicadas.
- No copies los PDF ni extraigas su contenido a carpetas públicas, `_site/` o
  `_freeze/`, ni crees enlaces simbólicos hacia ellos fuera de `docs/`.
  Redacta con palabras propias y respeta los derechos de las fuentes.
- No añadas esta carpeta como entrada o recurso de Quarto ni uses `git add -f`
  para incluirla. La compilación y la publicación deben funcionar sin ella.
- `_quarto.yml` excluye `docs/**`; `scripts/no_publicar_docs.ts` comprueba tras
  el render que no exista `docs/` en la salida web. Si falla, retira el enlace
  o recurso que provoca la copia y vuelve a compilar; no desactives el control.
  No protege copias manuales en otras rutas ni documentos ya publicados.

## Forma de trabajar
- Antes de cambios que afecten a varios ficheros, presenta un plan y espera aprobación.
- Tras editar una página, compruébala con `quarto render <fichero>`.
- Nunca ejecutes `git push`, `quarto publish`, `gh repo create` ni cambies
  la configuración de GitHub sin petición explícita.
- Commits pequeños, mensaje en español en imperativo: «Añade unidad M3».

## Configuración de Claude Code (`.claude/settings.json`)
Versionada: vale para el responsable y para el alumnado.
- **Sin preguntar**: `julia --project=.`, `quarto render` y `preview`,
  `git status/diff/log/show/add/commit`, `gh run list/view`, `uv run`.
- **Siempre pregunta**: `git push`, `quarto publish`, los comandos `gh` que
  modifican GitHub, el git destructivo (`restore`, `reset --hard`, `clean`,
  `checkout -- / .`, `branch -D`, `stash drop/clear`, `rebase`) y añadir, quitar
  o actualizar paquetes de Julia (`Pkg.add/rm/up…`) o de Python (`uv add/remove/sync…`).
- **Bloqueado**: leer, listar o buscar en `datos/privados/` (reglas de permisos,
  hook `.claude/hooks/bloquear-datos-privados.sh` y sandbox), `rm -rf`, los
  ficheros `.env` y las credenciales (`~/.ssh`, `~/.aws`, tokens de `gh`…).
- **Sandbox**: activo. Los comandos escriben en el proyecto, en el depot de Julia
  (`~/.julia/…`) y en la caché de Quarto; el resto del equipo es de solo lectura.
- **Límites**: las reglas de Bash comparan texto y se pueden esquivar
  (`git -C . push`, `sh -c '…'`, un script que llame a `Pkg.add`); la defensa de
  fondo es el sandbox. En Windows nativo no hay sandbox: usa WSL2. Pendiente de
  probar en Windows: reglas `PowerShell(...)` y variante `.ps1` del hook.
- Ajustes personales en `.claude/settings.local.json` (ignorado por git). Las
  reglas `allow` del proyecto solo se activan tras aceptar el diálogo de
  confianza de la carpeta.

## Comandos útiles
- Vista previa: `quarto preview`
- Compilar una página: `quarto render mse/m03-senales-i/index.qmd`
- Julia del proyecto: `julia --project=.`
