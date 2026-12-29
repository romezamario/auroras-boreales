# AGENTS.md — Bitácora del agente

## Objetivo
Documentar de forma continua:
1. Qué tareas debo realizar.
2. Qué aprendí del repositorio.
3. Decisiones tomadas y su justificación.
4. Pendientes y riesgos.
5. Qué cambios deben reflejarse también en `README.md` para mantener la documentación integral del proyecto.
6. Qué pruebas o verificaciones debo ejecutar siempre antes de cerrar una tarea.

---

## 1) Contexto rápido del repositorio
- **Nombre del repo:** auroras-boreales
- **Resumen funcional:** Aplicación web que visualiza pronóstico/probabilidad de auroras (OVATION) sobre un globo 3D e incorpora capas auxiliares como nubosidad y ciclo día/noche.
- **Stack principal:** HTML + CSS + JavaScript (frontend estático con módulos JS).
- **Estructura clave:** `index.html`, `tratamiento-datos.html`, `js/data/*`, `js/overlays/*`, `js/ui/*`, `style.css`.

---

## 2) Qué debo hacer (plan de trabajo activo)
> Mantener esta sección siempre actualizada, con estado.

- [x] Tarea 1: Agregar en "Tratamiento de datos" una sección de "Fuentes de datos".
  - Estado: `completada`
  - Evidencia: `tratamiento-datos.html`
- [x] Tarea 2: Documentar fuentes de auroras boreales y consulta Earthdata para nubosidad.
  - Estado: `completada`
  - Evidencia: `tratamiento-datos.html`
- [x] Tarea 3: Incluir direcciones (URLs) explícitas en las secciones de fuentes y geolocalización.
  - Estado: `completada`
  - Evidencia: `tratamiento-datos.html`, `js/config.js`
- [x] Tarea 4: Revisar y corregir la geolocalización aproximada por IP en frontend.
  - Estado: `completada`
  - Evidencia: `js/data/location.service.js`, `js/config.js`

- [x] Tarea 5: Corregir el cálculo responsivo del canvas para que el globo ocupe toda la tarjeta visual.
  - Estado: `completada`
  - Evidencia: `js/globe/globe.core.js`

---

- [x] Tarea 6: Revisar y corregir la geolocalización por IP tras la caída del endpoint en frontend.
  - Estado: `completada`
  - Evidencia: `js/config.js`, `README.md`, `tratamiento-datos.html`

- [x] Tarea 7: Retirar la recolección automática de OVATION y excluir artefactos históricos del despliegue del sitio.
  - Estado: `completada`
  - Evidencia: `.github/workflows/static.yml`, `README.md`, `.gitignore`

- [x] Tarea 8: Crear una página secundaria "Explicación del sitio" enlazada desde la app y consolidar en ella la documentación del README y de `presentaciones/`.
  - Estado: `completada`
  - Evidencia: `explicacion-sitio.html`, `index.html`, `README.md`
- [x] Tarea 9: Incorporar en la bitácora la ejecución obligatoria de pruebas/verificaciones en cada intervención del agente.
  - Estado: `completada`
  - Evidencia: `AGENTS.md`, `README.md`
- [x] Tarea 10: Añadir la capa visual de probabilidad y sus filtros de categorías en la UI principal.
  - Estado: `completada`
  - Evidencia: `index.html`, `js/ui/probability.ui.js`, `js/overlays/probability.overlay.js`, `js/state.js`
- [x] Tarea 11: Crear un overlay de probabilidad de visibilidad derivado de aurora + nubosidad y conectarlo al pipeline de render.
  - Estado: `completada`
  - Evidencia: `js/overlays/probability.overlay.js`, `js/config.js`, `js/state.js`, `js/globe/globe.render.js`
- [x] Tarea 12: Sincronizar `README.md` y `AGENTS.md` con la funcionalidad final de la capa `Probabilidad`.
  - Estado: `completada`
  - Evidencia: `README.md`, `AGENTS.md`
- [x] Tarea 13: Eliminar la dependencia obligatoria de la GitHub API para mostrar la versión del sitio.
  - Estado: `completada`
  - Evidencia: `js/ui/version.ui.js`, `js/config.js`, `README.md`, `AGENTS.md`
- [x] Tarea 14: Refactorizar el flujo de probabilidad/selección para eliminar duplicación y código muerto.
  - Estado: `completada`
  - Evidencia: `js/state.js`, `js/data/probability.service.js`, `js/globe/globe.pick.js`, `js/ui/probability.ui.js`, `js/ui/inspector.ui.js`, `js/data/refresh.service.js`, `README.md`, `AGENTS.md`
- [x] Tarea 15: Adelantar el workflow de Pages a Node.js 24 para evitar la deprecación anunciada por GitHub Actions.
  - Estado: `completada`
  - Evidencia: `.github/workflows/static.yml`, `AGENTS.md`

- [x] Tarea 15: Corregir la activación de la capa de probabilidad para que no interrumpa el render auroral y pinte su malla derivada.
  - Estado: `completada`
  - Evidencia: `js/data/probability.service.js`, `AGENTS.md`

- [x] Tarea 16: Intercambiar la posición de los toggles `Nubosidad` y `Probabilidad` en la tarjeta `Capas visibles`.
  - Estado: `completada`
  - Evidencia: `index.html`, `AGENTS.md`
- [x] Tarea 16: Aplicar a la capa de probabilidad el mismo filtro latitudinal de auroras para ocultar puntos cercanos al ecuador.
  - Estado: `completada`
  - Evidencia: `js/data/probability.service.js`, `js/overlays/probability.overlay.js`, `README.md`, `AGENTS.md`
- [x] Tarea 17: Ocultar en la capa de probabilidad los puntos donde sea de día en el momento actual.
  - Estado: `completada`
  - Evidencia: `js/data/probability.service.js`, `js/overlays/probability.overlay.js`, `README.md`, `AGENTS.md`
- [x] Tarea 18: Incorporar en `explicacion-sitio.html` un diagrama Mermaid para la sección "Reglas de negocio" basado en el `README.md`.
  - Estado: `completada`
  - Evidencia: `explicacion-sitio.html`, `AGENTS.md`

- [x] Tarea 18: Extraer a un helper reusable la lógica compartida de los pares min/max en los controles de aurora y nubosidad.
  - Estado: `completada`
  - Evidencia: `js/ui/range-pair.controller.js`, `js/ui/threshold.ui.js`, `js/ui/clouds.ui.js`, `index.html`, `AGENTS.md`

- [x] Tarea 19: Limpiar la API pública de `App.probabilityService` y eliminar aliases/estado legacy sin consumidores.
  - Estado: `completada`
  - Evidencia: `js/data/probability.service.js`, `js/state.js`, `README.md`, `AGENTS.md`

- [x] Tarea 20: Restaurar la geolocalización por IP incorporando un fallback de proveedor cuando falle el endpoint principal.
  - Estado: `completada`
  - Evidencia: `js/config.js`, `README.md`, `tratamiento-datos.html`, `AGENTS.md`
- [x] Tarea 20: Refactorizar `js/app.js` para dividir el bootstrap en fases pequeñas y paralelizar assets, refresco inicial y geolocalización.
  - Estado: `completada`
  - Evidencia: `js/app.js`, `README.md`, `AGENTS.md`
- [x] Tarea 21: Homologar la página `explicacion-sitio.html` corrigiendo contraste, escala de gráficos y tono narrativo explicativo.
  - Estado: `completada`
  - Evidencia: `explicacion-sitio.html`, `style.css`, `README.md`, `AGENTS.md`
- [x] Tarea 22: Corregir la legibilidad de textos Mermaid en móvil/Safari desactivando `htmlLabels` y reforzando el contraste del SVG.
  - Estado: `completada`
  - Evidencia: `explicacion-sitio.html`, `style.css`, `AGENTS.md`

- [x] Tarea 22: Aumentar la altura de la caja del globo en la versión móvil para dar más área útil a la visualización.
  - Estado: `completada`
  - Evidencia: `style.css`, `AGENTS.md`
- [x] Tarea 23: Homologar el color de texto de los diagramas Mermaid de arquitectura y reglas de negocio con el resto de gráficas de `explicacion-sitio.html`.
  - Estado: `completada`
  - Evidencia: `explicacion-sitio.html`, `style.css`, `AGENTS.md`
- [x] Tarea 24: Endurecer el contraste de tipografías Mermaid para iPad/Safari con overrides adicionales de tema y CSS.
  - Estado: `completada`
  - Evidencia: `explicacion-sitio.html`, `style.css`, `README.md`, `AGENTS.md`

- [x] Tarea 25: Corregir el contraste tipográfico del bloque introductorio de `explicacion-sitio.html` para móvil.
  - Estado: `completada`
  - Evidencia: `style.css`, `AGENTS.md`

- [x] Tarea 26: Tierra realista (fotos NASA con WebGL en un canvas debajo del 2D, luz solar, luces de ciudades, reflejo en el mar, atmósfera) sin subir el costo por cuadro; nubes grises de noche. Respaldo vectorial sin WebGL.
  - Estado: `completada`
  - Evidencia: `js/globe/globe.earth.js`, `js/globe/globe.render.js`, `js/overlays/clouds.overlay.js`, `assets/earth/`, `style.css`, `index.html`, `README.md`, `tratamiento-datos.html`


## 3) Aprendizajes del repositorio
> Registrar hallazgos técnicos concretos y verificables.

### Arquitectura
- La documentación de privacidad/tratamiento se publica en `tratamiento-datos.html` como una página estática enlazada al mapa principal.
- El sitio admite páginas secundarias puramente estáticas reutilizando `style.css`, lo que permite publicar documentación extensa sin introducir nuevas dependencias ni build.

### Convenciones
- El contenido descriptivo está redactado en español formal y con enfoque técnico-regulatorio.

### Dependencias / herramientas
- Aunque el repo no tenga una suite automatizada formal, la bitácora del agente debe exigir ejecutar pruebas o verificaciones aplicables en cada cambio y dejar evidencia del comando usado.
- El repo no requiere build para editar esta sección; basta con modificar HTML estático.
- El layout principal se resuelve con CSS Grid, por lo que el reordenamiento de paneles de escritorio puede hacerse sin tocar la lógica JS.
- La geolocalización por IP se resuelve completamente del lado cliente, así que depende de que el proveedor externo permita consumo directo desde navegador con CORS. No usar JSONP: inserta un `<script>` de terceros que corre con acceso completo a la página.
- Si se agrega otro proveedor de IP, debe ser JSON con CORS y su payload debe normalizarse en `parseLocationPayload`.
- GitHub Actions permite adelantar la migración de acciones JavaScript a Node.js 24 mediante `FORCE_JAVASCRIPT_ACTIONS_TO_NODE24=true`, útil cuando aún no existen majors nuevos para todas las acciones oficiales de Pages.
- La UI de versión puede resolverse con metadata embebida en `App.config.version` y solo consultar remoto de forma opcional/caché, evitando bloquear el arranque por disponibilidad de GitHub.
- La clasificación de probabilidad, la lectura puntual de aurora/nubosidad y la generación de una malla global derivada pueden compartirse desde un servicio reutilizable independiente del módulo de picking.
- Para evitar recalcular vecinos aurorales sobre toda la malla global, conviene indexar los puntos OVATION por celdas enteras de latitud/longitud y consultar primero vecindarios locales antes de caer al arreglo completo.
- El panel "Detalle del punto" se alimenta del evento `globe:select`; cualquier campo nuevo debe añadirse en `index.html`, `js/ui/inspector.ui.js` y en el payload emitido desde `js/globe/globe.pick.js`.
- GitHub Pages estaba publicando el repositorio completo; para excluir artefactos recolectados hay que construir un directorio intermedio y subir ese bundle en `actions/upload-pages-artifact`.
- La agrupación de enlaces de cabecera se controla con `.header-links`; para mantenerlos en una sola fila en escritorio conviene evitar `flex-direction: column` y usar `white-space: nowrap`.
- Los controles reactivos del panel izquierdo siguen un patrón consistente: leen el estado inicial desde `App.state`, sincronizan el DOM y emiten eventos `state:*` para disparar el re-render del globo.
- Las capas derivadas pueden reutilizar la malla auroral ya normalizada y cachear puntos enriquecidos con nubosidad/categoría para evitar recomputar la clasificación en cada frame.
- La grilla global de probabilidad debe filtrar primero por relevancia auroral; si la intensidad queda por debajo del umbral mínimo configurable, la coordenada no debe entrar en caché ni en el overlay.
- La capa `Probabilidad` se genera por intersección de dos fuentes heterogéneas: toma la intensidad auroral más cercana desde el índice espacial OVATION, cruza ese valor con la celda MODIS de nubosidad y produce una categoría discreta reutilizable tanto en el overlay como en el inspector.
- Los helpers geoespaciales transversales (por ejemplo, normalización de longitud y lectura de celdas de nube) conviene centralizarlos en un módulo dedicado para evitar divergencias entre `utils`, `ovation.service` y `probability.service`.
- `App.state` debe conservar una única raíz canónica para `dayNight`, `selection` y `userLocation`; dentro de `probability` solo deben permanecer los metadatos propios de la capa y un único mapa canónico de categorías activas (`filters`).
- El payload de selección del globo conviene generarlo desde un único helper compartido; así se evita duplicar el cálculo de intensidad, nubosidad, probabilidad e `isDay` entre el click handler y los refrescos de datos.
- Si ya no existen consumidores legacy, `App.state.probability` debe exponer solo `filters` y evitar aliases como el alias legacy de categorías para reducir superficie pública innecesaria.
- Un fallo de runtime dentro de `probability.overlay` puede cortar el pipeline de render antes de dibujar auroras si la capa derivada se pinta antes que `auroraOverlay`; por eso los helpers de grilla deben referenciar explícitamente `App.geoUtils.getCloudValue`.
- La capa `Probabilidad` debe heredar el mismo umbral mínimo de latitud absoluta que usa `auroraOverlay`; así se evita poblar la grilla derivada con puntos cercanos al ecuador que nunca deberían mostrarse visualmente.
- Como la visibilidad real depende también del ciclo solar local, conviene aplicar el filtro de día/noche en tiempo de render del overlay y no durante el cacheo de la grilla; así no hace falta invalidar toda la malla cada minuto.
- Los sliders dobles de min/max en `js/ui/` comparten un ciclo estable de lectura, normalización, fallback y sincronización de labels; conviene encapsularlo en un controller reusable y dejar fuera solo la traducción hacia el estado y el evento emitido.
- `explicacion-sitio.html` ya embebe Mermaid en cliente, por lo que nuevos diagramas documentales pueden añadirse solo con bloques `<pre class="mermaid">` alineados con el contenido vigente del `README.md`.
- En la página `explicacion-sitio.html`, si los captions o textos sobre tarjetas oscuras usan variables CSS no definidas (por ejemplo `var(--muted)` sin fallback), el contraste puede degradarse hasta volver ilegibles las descripciones; conviene declarar tokens locales y tamaños mínimos explícitos para SVG/Mermaid.
- En `explicacion-sitio.html`, las reglas globales como `.explanation-page p` pueden sobreescribir la paleta clara de la hero-card por empate de especificidad; conviene reforzar selectores más específicos para el bloque introductorio.
- El bootstrap de `js/app.js` puede separarse por dominios (`UI`, `globo`, `eventos`, `assets`, `background`) y lanzar en paralelo `loadStaticAssets()`, `refreshInitialData()` y `startBackgroundLocationLookup()`; solo la disponibilidad del atlas base debe bloquear el primer `requestRender()`.
- En Mermaid, los `flowchart` con `htmlLabels` pueden fallar o volverse ilegibles en Safari/iOS; para diagramas documentales conviene preferir etiquetas SVG nativas (`htmlLabels: false`) y forzar contraste/fallback por CSS.
- Para evitar diferencias de legibilidad entre diagramas Mermaid, conviene definir también `textColor` en `themeVariables` y reforzar color de texto para `edgeLabel`/`foreignObject` por CSS.
- En Safari/iPad puede ser necesario combinar `themeVariables` con `themeCSS` y selectores CSS más específicos (`.flowchart-label`, `.nodeLabel *`, `tspan`) para impedir que el render interno de Mermaid reaplique tonos oscuros.
- En móvil, la tarjeta `.canvas-card` necesita una `min-height` explícita dentro de las media queries; si se deja en `auto`, el globo puede colapsar visualmente y quedar demasiado pequeño aunque el canvas siga ocupando el 100% del contenedor.

### Riesgos / deuda técnica detectada
- Riesgo de desalineación documental si cambian fuentes reales de datos en `js/data/*` y no se actualiza `tratamiento-datos.html`.
- Riesgo de obsolescencia si el contenido narrativo de `explicacion-sitio.html` deja de sincronizarse con `README.md` o con los documentos en `presentaciones/`.
- Riesgo de degradar el tiempo hasta primer render si futuros cambios vuelven a serializar la carga del atlas con `refreshAll()` o con tareas auxiliares no críticas.

---

## 4) Decisiones tomadas (Decision Log)
> Formato: fecha, decisión, motivo, impacto.

- **2026-03-09** — Añadir sección explícita "Fuentes de datos" al inicio del artículo de tratamiento.
  - **Motivo:** Hacer visible y auditable qué fuente se usa para auroras y cuál para nubosidad.
  - **Impacto:** Mejora de trazabilidad y claridad de documentación para usuarios.
- **2026-03-09** — Incorporar direcciones/URLs concretas de las fuentes en la documentación.
  - **Motivo:** Resolver observación de revisión y conectar la documentación con endpoints reales del sistema.
  - **Impacto:** Mayor verificabilidad entre documentación y configuración técnica (`js/config.js`).
- **2026-03-22** — Reorganizar el dashboard en tres columnas para escritorio y llevar los paneles informativos al lado derecho del globo.
  - **Motivo:** Reducir espacios vacíos y priorizar visualmente la visualización principal.
  - **Impacto:** Mejor aprovechamiento horizontal en desktop, manteniendo un apilado adaptativo en breakpoints menores.
- **2026-03-23** — Mostrar en el estado de datos la fecha/hora de extracción de nubosidad y persistirla en `clouds.json`.
  - **Motivo:** Hacer explícito cuándo se generó la capa de nubes, diferenciando la fecha del dataset MODIS de la fecha de extracción/publicación.
  - **Impacto:** La UI puede auditar mejor la frescura de nubosidad y usar fallback por cabecera HTTP si el JSON aún no trae el nuevo campo.
- **2026-03-23** — Eliminar los controles de expandir/contraer en las tarjetas laterales de detalle y localización.
  - **Motivo:** Simplificar la interfaz y dejar visible la información contextual sin interacción extra.
  - **Impacto:** Menos fricción en la lectura del estado del punto y de la localización inferida.
- **2026-03-23** — Sustituir la consulta directa JSON a proveedores IP por un flujo JSONP compatible con navegador.
  - **Motivo:** El endpoint gratuito de `ipwho.is` ya no permite CORS en frontend y la geolocalización dejó de resolverse desde el cliente.
  - **Impacto:** La app vuelve a obtener una ubicación aproximada por IP sin introducir backend ni exponer claves.
- **2026-03-23** — Corregir el endpoint JSONP de geolocalización para usar la ruta nativa `/jsonp/` de `ipapi.co`.
  - **Motivo:** La integración estaba llamando `/json/?callback=...`, pero la documentación del proveedor expone JSONP como un formato/ruta separado y eso volvió inconsistente la respuesta esperada por el navegador.
  - **Impacto:** La obtención de ubicación aproximada vuelve a ser compatible con la implementación cliente actual y la documentación queda alineada.

- **2026-03-23** — Añadir un fallback de geolocalización por IP vía GeoJS detrás de `ipapi`.
  - **Motivo:** La localización dejó de mostrarse nuevamente; al depender de un único proveedor frontend-only, cualquier degradación o bloqueo temporal dejaba al sitio sin marcador ni datos de región/país.
  - **Impacto:** La app intenta primero `ipapi` por JSONP y, si falla, cae a GeoJS por CORS sin cambiar la API interna del servicio.

- **2026-03-23** — Ajustar el resize del canvas para tomar la altura real de la tarjeta contenedora.
  - **Motivo:** El globo estaba usando una altura limitada por viewport y dejaba un bloque en blanco al pie de la visualización.
  - **Impacto:** El canvas vuelve a ocupar toda el área disponible del panel principal y responde mejor a cambios de layout.

- **2026-03-23** — Añadir clasificación de probabilidad de visibilidad al detalle del punto seleccionado.
  - **Motivo:** Mostrar al usuario una lectura accionable combinando intensidad auroral y nubosidad según la matriz de visibilidad definida para la interfaz.
  - **Impacto:** El panel de inspección ahora resume si la visibilidad estimada es baja, media o alta sin obligar a interpretar ambas métricas por separado.

- **2026-03-23** — Retirar los workflows de snapshots/merge de OVATION y excluir históricos del artefacto de Pages.
  - **Motivo:** La app ya consulta OVATION en vivo desde NOAA y el despliegue no necesita publicar ni reconstruir históricos recolectados.
  - **Impacto:** Se simplifica la operación, se evita ejecutar pipelines innecesarios y GitHub Pages deja de incluir `data/history/` en el sitio público.

- **2026-03-23** — Crear la página secundaria `explicacion-sitio.html` y enlazarla desde la cabecera del sitio.
  - **Motivo:** Reunir en una sola narrativa tipo presentación de maestría la explicación funcional, arquitectónica y metodológica del proyecto.
  - **Impacto:** El sitio incorpora una ruta documental integral basada en `README.md` y `presentaciones/`, sin requerir abrir archivos externos.

- **2026-03-23** — Incorporar gráficos Mermaid y láminas SVG derivadas de `presentaciones/` dentro de `explicacion-sitio.html`.
  - **Motivo:** Convertir la explicación textual en un recurso visual más cercano a una defensa académica y reutilizar material ya producido por el proyecto.
  - **Impacto:** La página documental gana diagramas embebidos, figuras ilustrativas versionables en GitHub y mejor capacidad de comunicación sin depender de abrir el PPTX o el DOCX por separado.
- **2026-03-23** — Reorganizar los enlaces de cabecera en una sola fila dentro del bloque de acciones.
  - **Motivo:** Evitar que “Tratamiento de datos” y “Explicación del sitio” se separen en dos renglones debajo del botón principal.
  - **Impacto:** La cabecera conserva una jerarquía más compacta y estable en escritorio sin alterar el comportamiento responsive existente.
- **2026-03-23** — Hacer obligatoria en `AGENTS.md` la ejecución de pruebas o verificaciones antes de cerrar cualquier intervención.
  - **Motivo:** Evitar cierres sin validación mínima, incluso cuando solo se tocan documentos o configuraciones.
  - **Impacto:** Cada cambio deberá acompañarse de comandos ejecutados y evidencia verificable también reflejada en `README.md`.
- **2026-03-23** — Incorporar una capa opcional de probabilidad con filtros discretos `Alta`/`Media`/`Baja` en la UI principal.
  - **Motivo:** Permitir una lectura visual rápida de la visibilidad estimada reutilizando la lógica ya mostrada en el inspector del punto.
  - **Impacto:** El globo puede resaltar categorías de probabilidad bajo demanda, manteniendo la reactividad existente basada en `App.state` y eventos `state:*`.
- **2026-03-23** — Incorporar una capa derivada de probabilidad de visibilidad, gobernada por estado propio y cacheada para render incremental.
  - **Motivo:** Separar visualmente la clasificación Baja/Media/Alta sin mezclarla con la capa auroral original y sin recalcularla completa en cada repintado.
  - **Impacto:** El render del globo suma un overlay opcional con filtros por categoría y dependiente tanto de aurora como de nubosidad.
- **2026-03-23** — Canonicalizar la estructura de probabilidad con claves estables `low`/`medium`/`high` y metadatos compartidos.
  - **Motivo:** Evitar que overlay, filtros, picking e inspección dependan de etiquetas visibles o acentos para resolver categorías.
  - **Impacto:** La clasificación de visibilidad queda centralizada en un solo servicio y los cachés/controles consumen una estructura común `{ key, label, range, color }`.

- **2026-03-23** — Extraer a `js/data/probability.service.js` la lógica compartida de probabilidad, lecturas puntuales y grilla global cacheada.
  - **Motivo:** Reutilizar la misma resolución de intensidad/nubosidad tanto en el picking del globo como en futuros overlays o análisis globales, evitando duplicación y preparando una malla explícita de 1 grado.
  - **Impacto:** `globe.pick` queda más simple, el estado incorpora cachés derivados y los cambios de aurora/nubes regeneran la grilla automáticamente.
- **2026-03-23** — Filtrar la grilla global de probabilidad por relevancia auroral antes de clasificar categorías.
  - **Motivo:** Evitar que la caché y el overlay incluyan coordenadas sin señal auroral suficiente, reduciendo ruido visual y haciendo que los filtros actúen sobre zonas candidatas reales.
  - **Impacto:** La caché derivada solo conserva coordenadas con intensidad relevante y la capa `Probabilidad` renderiza directamente ese subconjunto.
- **2026-03-23** — Sincronizar la documentación principal con la capa `Probabilidad` como funcionalidad derivada apagada por defecto y filtrable por categorías.
  - **Motivo:** Dejar explícitas en `README.md` y `AGENTS.md` la regla de negocio, la interacción entre intensidad/nubosidad/probabilidad y la convención visual de colores para evitar deriva documental.
  - **Impacto:** No cambia el código de runtime, pero sí consolida la arquitectura derivada de la capa, reduce ambigüedades funcionales y fija una referencia única para futuras evoluciones del negocio.
- **2026-03-23** — Centralizar en `js/data/geo.utils.js` los helpers geoespaciales compartidos y retirar utilidades de probabilidad sin uso desde `js/utils.js`.
  - **Motivo:** Evitar lógica duplicada para normalizar longitudes y leer celdas MODIS, además de eliminar APIs legacy que ya no participan en el flujo activo.
  - **Impacto:** `ovation.service`, `probability.service` y `utils` consumen una única fuente de verdad para helpers geográficos y se reduce deuda técnica.

- **2026-03-23** — Separar la tarjeta de categorías de probabilidad de la tarjeta de nubosidad dentro del panel de controles.
  - **Motivo:** Evitar que ambos filtros parezcan parte del mismo bloque funcional y reforzar la jerarquía visual solicitada para la capa derivada de probabilidad.
  - **Impacto:** El panel izquierdo muestra un contenedor independiente para `Categorías de probabilidad`, manteniendo intacta la lógica reactiva de los checkboxes.
- **2026-03-23** — Mantener `Baja` activada por defecto en los filtros iniciales de la capa `Probabilidad`.
  - **Motivo:** Alinear el estado inicial de la UI con la preferencia actual de mostrar todas las clases disponibles desde el arranque.
  - **Impacto:** La UI conserva las tres categorías disponibles y las deja activas simultáneamente desde la carga inicial.
- **2026-03-23** — Reactivar `Baja` en el estado inicial de la capa `Probabilidad`.
  - **Motivo:** Ajustar el comportamiento inicial de la UI al criterio del usuario para que el filtro no oculte esa clase al abrir el sitio.
  - **Impacto:** La tarjeta `Categorías de probabilidad` vuelve a iniciar con `Alta`, `Media` y `Baja` marcadas simultáneamente.
- **2026-03-23** — Sustituir la consulta obligatoria de versión a GitHub por metadata embebida con soporte opcional de caché local TTL.
  - **Motivo:** Evitar una llamada remota en cada `init()` y permitir que la fecha/versión visible se inyecte en build/despliegue o degrade a una etiqueta estática.
  - **Impacto:** La app arranca sin depender de `api.github.com`; si se habilita un refresco remoto, este pasa a ser opcional y cacheable en `localStorage`.
- **2026-03-23** — Consolidar en `probability.service` la normalización de filtros y la construcción del payload de selección.
  - **Motivo:** El click handler del globo, la UI de filtros y el refresco de datos estaban repitiendo reglas equivalentes y mantenían aliases/propiedades redundantes.
  - **Impacto:** Menos duplicación y un único punto de mantenimiento para la selección del inspector.
- **2026-03-23** — Forzar el workflow de GitHub Pages a ejecutar acciones JavaScript con Node.js 24.
  - **Motivo:** GitHub anunció la deprecación de Node.js 20 en runners; el workflow emitía warnings para `checkout`, `configure-pages`, `upload-pages-artifact` y `deploy-pages`.
  - **Impacto:** El despliegue se adelanta al cambio de runtime sin esperar nuevos majors de todas las acciones oficiales y evita la advertencia operativa en `static.yml`.

---

- **2026-03-23** — Corregir la generación de la grilla de probabilidad para usar el helper geoespacial compartido de nubosidad.
  - **Motivo:** La capa derivada estaba llamando un símbolo inexistente (`getCloudValue`) y eso lanzaba una excepción al activarla, interrumpiendo también el render posterior de auroras.
  - **Impacto:** La activación de `Probabilidad` vuelve a mostrar puntos derivados sin apagar visualmente la capa auroral.
- **2026-03-23** — Intercambiar la posición visual de los toggles `Nubosidad` y `Probabilidad` en la tarjeta `Capas visibles`.
  - **Motivo:** Ajustar el orden de lectura del panel lateral a la preferencia de UX solicitada, dejando `Probabilidad` antes de `Nubosidad`.
  - **Impacto:** La cuadrícula de toggles conserva la misma funcionalidad reactiva, pero cambia la ubicación visual de ambos controles.

- **2026-03-23** — Hacer que la capa `Probabilidad` reutilice la exclusión de latitudes ecuatoriales ya aplicada a `Auroras`.
  - **Motivo:** Evitar inconsistencias visuales donde la capa derivada mostraba puntos cerca del ecuador aunque la capa auroral los ocultara por regla de negocio.
  - **Impacto:** La grilla y el overlay de probabilidad quedan alineados con el umbral `auroraMinAbsLatitude`, reduciendo ruido visual en bajas latitudes.
- **2026-03-23** — Ocultar en la capa `Probabilidad` cualquier punto donde sea de día al momento del render.
  - **Motivo:** Si una localización está iluminada por el Sol, no existe probabilidad útil de visibilidad auroral para el usuario aunque la intensidad y la nubosidad sean favorables.
  - **Impacto:** El overlay derivado mantiene su caché espacial, pero filtra dinámicamente coordenadas diurnas usando la geometría solar actual antes de dibujarlas.
- **2026-03-23** — Extraer un controller reusable para sliders dobles min/max en la UI.
  - **Motivo:** `threshold.ui` y `clouds.ui` repetían la misma normalización, fallback y sincronización de labels, con distinto mapeo de valores hacia el estado global.
  - **Impacto:** La duplicación baja, el comportamiento queda homogéneo y cada módulo conserva solo la traducción específica (`0-100` vs `0-1`) y el evento de dominio que debe emitir.
- **2026-03-23** — Añadir un diagrama Mermaid específico para la sección "Reglas de negocio" en `explicacion-sitio.html`.
  - **Motivo:** Traducir visualmente la lógica descrita en `README.md` para que la explicación del sitio sea más clara y trazable sin obligar a leer solo listas de texto.
  - **Impacto:** La documentación secundaria incorpora una vista de flujo sobre filtros, degradaciones y clasificación de probabilidad.

- **2026-03-23** — Reducir la API pública de `App.probabilityService` a helpers realmente consumidos y retirar aliases/estado legacy ya sin referencias.
  - **Motivo:** el constructor interno de puntos de probabilidad, el builder interno de selección, el helper público de intensidad puntual, el helper público de nubosidad puntual, el helper público de probabilidad puntual, el getter legacy de la grilla global y el alias legacy de categorías ya no tenían consumidores externos reales y ampliaban innecesariamente la superficie pública/estado.
  - **Impacto:** El servicio conserva solo entradas reutilizadas por UI, overlay y picking; el estado de probabilidad elimina cachés/aliases redundantes y la documentación pasa a reflejar `filters` como única fuente de verdad.

- **2026-03-23** — Reorganizar `js/app.js` en helpers pequeños y paralelizar bootstrap crítico/no crítico.
  - **Motivo:** El `init()` monolítico dificultaba ver dependencias duras y podía bloquear el primer fetch de datos detrás de la carga del atlas mundial.
  - **Impacto:** El arranque ahora separa explícitamente inicialización por dominio, dispara en paralelo assets base, `refreshAll()` y geolocalización por IP, y reserva el primer `requestRender()` para cuando el atlas ya está listo.
- **2026-03-23** — Homologar la presentación visual de `explicacion-sitio.html` con tokens propios de contraste, escalado mínimo de figuras y redacción explicativa.
  - **Motivo:** Algunos SVG/captions quedaban demasiado pequeños o con color insuficiente, y parte del texto narraba cómo se generó la página en vez de explicar el proyecto.
  - **Impacto:** La página documental mejora legibilidad, consistencia visual y tono académico-explicativo sin cambiar la arquitectura del sitio.
- **2026-03-23** — Desactivar `htmlLabels` de Mermaid y fijar estilos de texto/scroll horizontal para mejorar compatibilidad en móvil y Safari.
  - **Motivo:** En iPhone/Safari algunos nodos y etiquetas del SVG quedaban sin texto visible o demasiado comprimidos dentro de los diagramas embebidos.
  - **Impacto:** Los diagramas de `explicacion-sitio.html` pasan a renderizar etiquetas SVG nativas con contraste explícito y ancho mínimo desplazable en pantallas pequeñas.

- **2026-03-23** — Aumentar la altura mínima de `.canvas-card` en breakpoints móviles y tablets apiladas.
  - **Motivo:** En la vista móvil el contenedor del globo estaba heredando `height: auto` y `min-height: 0`, lo que dejaba una visualización demasiado pequeña respecto del resto de tarjetas.
  - **Impacto:** El canvas gana más altura útil en pantallas estrechas sin alterar el layout de escritorio.
- **2026-04-10** — Corregir el contraste del texto en la sección hero de `explicacion-sitio.html`.
  - **Motivo:** En móvil, el estilo global de párrafos estaba forzando un tono oscuro dentro del fondo azul degradado y degradaba la legibilidad del mensaje inicial.
  - **Impacto:** El bloque introductorio vuelve a usar tipografía clara consistente (`#eff6ff`) para párrafos, kicker y énfasis en la pregunta guía.

- **2026-04-09** — Reforzar el color de texto de Mermaid en los diagramas de arquitectura y reglas de negocio.
  - **Motivo:** En esos flowcharts el texto de nodos/enlaces no se distinguía suficientemente frente al fondo oscuro.
  - **Impacto:** Ambos diagramas usan el mismo color de tipografía que el resto de gráficas y recuperan legibilidad.
- **2026-04-09** — Aplicar overrides combinados de `themeCSS` + CSS específico para etiquetas Mermaid en Safari/iPad.
  - **Motivo:** Persistían casos donde el renderer mantenía texto oscuro en nodos/aristas pese al `textColor` global.
  - **Impacto:** Los diagramas de arquitectura y reglas de negocio pasan a forzar tipografía clara en `text`, `tspan`, `nodeLabel` y `edgeLabel`.

- **2026-11-16** — Retirar JSONP de `ipapi.co` y dejar GeoJS (JSON con CORS) como único proveedor de geolocalización por IP.
  - **Motivo:** JSONP ejecuta código del proveedor con acceso total al sitio; si el dominio se compromete o cambia, el sitio queda expuesto (hallazgo A2 de la auditoría).
  - **Impacto:** Si GeoJS falla, no aparece el marcador de ubicación, pero el resto de la app funciona igual.
- **2026-11-16** — Cerrar el hueco de la matriz de probabilidad: `Media` pasa a ser intensidad `>= 30` y `< 70` con nubosidad `<= 30%`.
  - **Motivo:** Con la regla anterior (`30` a `60`), un punto despejado con intensidad entre 61 y 69 caía en `Baja` (hallazgo A1 de la auditoría).
  - **Impacto:** Las etiquetas de rango pasan a `0-29%`, `30-69%` y `70%+`; `Alta` sigue en `>= 70`.
- **2026-11-16** — Dejar de reconstruir el índice auroral al mover el slider de intensidad.
  - **Motivo:** `state:threshold` reindexaba ~65.000 puntos en cada evento `input` aunque el umbral no afecta al índice (hallazgo A4 de la auditoría).
  - **Impacto:** El slider responde sin tirones; `getOverlayCache()` sigue invalidando la grilla si cambia el umbral de relevancia.

- **2026-11-16** — Añadir "Usar mi ubicación" con `navigator.geolocation`; la IP (GeoJS) queda como respaldo.
  - **Motivo:** Con 5G la IP ubicaba a Mario en Ciudad de México en vez de su ciudad real (salida del operador).
  - **Impacto:** Ubicación precisa con permiso explícito; elección recordada en `localStorage`; nombres de estado/país vía BigDataCloud con coordenadas redondeadas a 2 decimales.

- **2026-11-16** — Resto de arreglos de la auditoría: render agrupado por color, avisos de error, recarga automática, accesibilidad, paleta Okabe-Ito, tests en CI y versión inyectada en el deploy.
  - **Motivo:** El giro del globo era pesado (un `fill()` por punto), los fallos de NOAA dejaban el globo vacío sin explicación, los datos no se refrescaban solos y el globo no era usable con teclado ni lector de pantalla.
  - **Impacto:** Render ~40 % más rápido en la prueba local, avisos con reintentos, recarga cada 5 min, teclado + `aria-label` dinámico, colores distinguibles con daltonismo y un workflow `Tests` que corre `node --check` y `node --test`.

- **2026-11-17** — Animación de la última hora con historial guardado en la rama `aurora-history` (un solo commit, force push) en vez de en `main` o en cada despliegue de Pages.
  - **Motivo:** NOAA solo publica la foto más reciente de OVATION. Guardar fotos en `main` haría crecer el repo como `data/history/` (~1 MB por foto sin comprimir), y redesplegar Pages cada 5 min serían ~288 despliegues al día.
  - **Impacto:** Workflow `Collect aurora history` cada 5 min; el sitio lee el JSON (~5 KB gzip por foto con datos reales, ~65 KB la hora completa) desde raw.githubusercontent.com solo al abrir el reproductor.

- **2026-12-29** — `Collect aurora history` pasa de un bucle de ~55 min a corridas cortas encadenadas con el temporizador del entorno `aurora-history`.
  - **Motivo:** El bucle ocupaba un runner casi 24/7 (~41,800 min del 1 al 29 de diciembre, ~$251 brutos), casi todo en espera.
  - **Impacto:** Una foto cada ~5 min en `ubuntu-slim`. Requiere un wait timer de 4 min en Settings → Environments → `aurora-history`; sin él la corrida espera por su cuenta y gasta más.

## 5) Registro de cambios realizados
> Qué se tocó y por qué.

- **Cambio:** Nueva sección de fuentes de datos.
  - Archivos: `tratamiento-datos.html`
  - Motivo: Solicitud del usuario para documentar fuentes (OVATION y Earthdata nubosidad).
  - Resultado esperado: Página de tratamiento más completa y comprensible.
- **Cambio:** Inclusión de direcciones de fuentes y fallback de geolocalización en la documentación.
  - Archivos: `tratamiento-datos.html`
  - Motivo: Alinear documentación con URLs configuradas en `js/config.js`.
  - Resultado esperado: Trazabilidad directa entre texto y endpoints.
- **Cambio:** Reordenamiento del layout principal para escritorio.
  - Archivos: `index.html`, `style.css`
  - Motivo: Mover paneles de detalle/estado a la derecha del globo y permitir que la visualización ocupe más área útil.
  - Resultado esperado: Mejor jerarquía visual y menor espacio en blanco en pantallas de escritorio.
- **Cambio:** Inclusión de fecha/hora de extracción de nubosidad en el estado de datos y en el payload de `clouds.json`.
  - Archivos: `js/data/clouds.service.js`, `js/data/refresh.service.js`, `js/ui/refresh.ui.js`, `js/state.js`, `scripts/mod08_cloudfraction.py`, `data/clouds.json`
  - Motivo: Distinguir la fecha del producto MODIS de la fecha real en que se extrajo/publicó la capa de nubes.
  - Resultado esperado: Panel de estado más claro y trazable respecto al proceso del workflow/YAML.
- **Cambio:** Eliminación de botones de expandir/contraer en paneles informativos.
  - Archivos: `index.html`, `style.css`, `js/ui/inspector.ui.js`, `js/ui/location.ui.js`
  - Motivo: Mostrar siempre la información clave y evitar pasos innecesarios en la interacción.
  - Resultado esperado: Paneles de detalle y localización visibles de forma permanente.
- **Cambio:** Extracción de un helper reusable para pares de sliders min/max en la UI.
  - Archivos: `js/ui/range-pair.controller.js`, `js/ui/threshold.ui.js`, `js/ui/clouds.ui.js`, `index.html`
  - Motivo: Reutilizar la lógica compartida de lectura, normalización, fallback, labels y callbacks entre aurora y nubosidad, dejando fuera solo la traducción de unidades y el evento emitido.
  - Resultado esperado: Menos duplicación, comportamiento consistente entre ambos controles y un punto único de mantenimiento para la interacción de rangos.
- **Cambio:** Refactor del bootstrap principal en helpers pequeños y fases explícitas de arranque.
  - Archivos: `js/app.js`, `README.md`, `AGENTS.md`
  - Motivo: Separar responsabilidades del `init()` monolítico, paralelizar tareas sin dependencia dura y evitar que `refreshAll()` espere la descarga del atlas mundial.
  - Resultado esperado: Arranque más legible, primer frame desbloqueado apenas cargan los assets base y tareas auxiliares ejecutándose en background cuando corresponde.
- **Cambio:** Ajuste de Mermaid para legibilidad móvil/Safari.
  - Archivos: `explicacion-sitio.html`, `style.css`, `AGENTS.md`
  - Motivo: Evitar que las etiquetas de los nodos desaparezcan o queden ilegibles en diagramas vistos desde iPhone/Safari y mantener scroll horizontal cuando el ancho sea limitado.
  - Resultado esperado: Diagramas con texto visible, contraste consistente y mejor lectura en pantallas pequeñas.

- **Cambio:** Ajuste responsive de la tarjeta del globo en móvil.
  - Archivos: `style.css`, `AGENTS.md`
  - Motivo: Incrementar la altura disponible del canvas en pantallas estrechas para que la visualización principal no quede comprimida.
  - Resultado esperado: El globo se muestra más grande y legible en móvil/tablet en layout de una sola columna.
- **Cambio:** Homologación del color de texto en diagramas Mermaid de arquitectura y reglas de negocio.
  - Archivos: `explicacion-sitio.html`, `style.css`, `AGENTS.md`
  - Motivo: Corregir nodos y etiquetas con bajo contraste para que usen la misma tipografía clara del resto de diagramas/documentos.
  - Resultado esperado: Lectura consistente de todos los diagramas en la sección de explicación del sitio.
- **Cambio:** Refuerzo de contraste Mermaid para iPad/Safari con overrides adicionales.
  - Archivos: `explicacion-sitio.html`, `style.css`, `README.md`, `AGENTS.md`
  - Motivo: Resolver persistencia de texto oscuro en nodos/aristas reportada tras la homologación inicial.
  - Resultado esperado: Etiquetas de los diagramas visibles de forma consistente en Safari móvil y escritorio.
- **Cambio:** Homologación visual y narrativa de `explicacion-sitio.html`.
  - Archivos: `explicacion-sitio.html`, `style.css`, `README.md`, `AGENTS.md`
  - Motivo: Corregir captions con bajo contraste, aumentar el tamaño útil de gráficos SVG/Mermaid y reemplazar redacción procedural por una explicación más interpretativa del proyecto.
  - Resultado esperado: Página documental más legible, consistente y adecuada para lectura académica o ejecutiva.
- **Cambio:** Ajuste del servicio de geolocalización por IP para usar JSONP en navegador.
  - Archivos: `js/data/location.service.js`, `js/config.js`
  - Motivo: Recuperar la geolocalización aproximada tras el bloqueo CORS del proveedor gratuito anterior.
  - Resultado esperado: Vuelta del marcador de ubicación y del panel de localización sin depender de backend.
- **Cambio:** Corrección de la URL JSONP usada por la geolocalización por IP y alineación documental.
  - Archivos: `js/config.js`, `README.md`, `tratamiento-datos.html`
  - Motivo: La integración apuntaba a `/json/` con `callback`, mientras el proveedor documenta JSONP en `/jsonp/`.
  - Resultado esperado: Reanudación de la localización aproximada en frontend y documentación consistente con la implementación real.

- **Cambio:** Incorporación de un fallback de proveedor para la geolocalización por IP.
  - Archivos: `js/config.js`, `README.md`, `tratamiento-datos.html`, `AGENTS.md`
  - Motivo: Evitar que una caída, bloqueo o rate limit del proveedor principal vuelva a dejar vacía la localización aproximada en la UI.
  - Resultado esperado: La app conserva la localización por IP usando `ipapi` como principal y GeoJS como respaldo compatible con navegador.

- **Cambio:** Corrección del cálculo de tamaño del canvas del globo.
  - Archivos: `js/globe/globe.core.js`
  - Motivo: Evitar que el canvas se quede más bajo que la tarjeta visual y aparezca espacio en blanco sobrante.
  - Resultado esperado: El globo aprovecha toda la altura útil del panel y se reajusta cuando cambia el contenedor.

- **Cambio:** Inclusión de probabilidad de visibilidad en el detalle del punto.
  - Archivos: `index.html`, `js/ui/inspector.ui.js`, `js/globe/globe.pick.js`, `README.md`
  - Motivo: Traducir la combinación de intensidad y nubosidad a una categoría simple basada en la matriz suministrada.
  - Resultado esperado: El usuario identifica más rápido si un punto ofrece visibilidad baja, media o alta al hacer clic en el globo.

- **Cambio:** Retiro de workflows de recolección/merge de OVATION y exclusión de históricos del despliegue.
  - Archivos: `.github/workflows/static.yml`, `.gitignore`, `README.md`
  - Motivo: Dejar de ejecutar automatizaciones innecesarias y evitar que GitHub Pages publique artefactos recolectados.
  - Resultado esperado: Menor complejidad operativa y despliegues públicos sin `data/history/`.

- **Cambio:** Nueva página secundaria "Explicación del sitio" con narrativa académica y ejecutiva.
  - Archivos: `explicacion-sitio.html`, `index.html`, `tratamiento-datos.html`, `style.css`, `README.md`
  - Motivo: Centralizar en el sitio la documentación del proyecto usando como base el README y los archivos de `presentaciones/`.
  - Resultado esperado: Cualquier persona puede revisar el contexto, la metodología, la arquitectura y la hoja de ruta sin salir del sitio.

- **Cambio:** Inclusión de diagramas Mermaid y láminas SVG derivadas de documentos académicos en la explicación del sitio.
  - Archivos: `explicacion-sitio.html`, `style.css`, `assets/explicacion/*.svg`, `README.md`
  - Motivo: Responder a la solicitud de enriquecer la explicación visual con gráficos basados en `presentaciones/`, pero en formato SVG más amigable para versionado y revisión en GitHub.
  - Resultado esperado: Página documental más pedagógica, con evidencia visual integrada y activos textuales más fáciles de revisar, versionar y ajustar.
- **Cambio:** Ajuste del bloque de enlaces de la cabecera para mostrarlos en una sola fila bajo el botón de refresco.
  - Archivos: `style.css`
  - Motivo: Corregir el quiebre visual que separaba los accesos a "Tratamiento de datos" y "Explicación del sitio" en dos renglones.
  - Resultado esperado: Acciones de cabecera más compactas y legibles en escritorio.
- **Cambio:** Incorporación de la directiva de ejecutar pruebas o verificaciones siempre desde la bitácora del agente.
  - Archivos: `AGENTS.md`, `README.md`
  - Motivo: Convertir la validación mínima en una obligación explícita y trazable para cualquier intervención futura.
  - Resultado esperado: Ningún cambio se cierra sin ejecutar y reportar comandos de comprobación acordes al alcance.
- **Cambio:** Nueva capa reactiva de probabilidad con toggle propio y checkboxes de categorías.
  - Archivos: `index.html`, `js/ui/layers.ui.js`, `js/ui/probability.ui.js`, `js/state.js`, `js/globe/globe.render.js`, `js/overlays/probability.overlay.js`, `js/utils.js`, `js/globe/globe.pick.js`, `README.md`
  - Motivo: Extender la UI con un filtro visual alineado con la clasificación `Alta`/`Media`/`Baja` ya usada en el detalle del punto.
  - Resultado esperado: El usuario puede activar la capa `Probabilidad`, combinarla con los filtros de intensidad/nubosidad y ocultar categorías concretas sin romper el patrón reactivo del dashboard.
- **Cambio:** Nuevo overlay de probabilidad de visibilidad y conexión al render global.
  - Archivos: `js/overlays/probability.overlay.js`, `js/config.js`, `js/state.js`, `js/globe/globe.render.js`, `js/data/refresh.service.js`, `index.html`, `README.md`
  - Motivo: Pintar categorías Baja/Media/Alta sobre la cara visible del globo usando la grilla derivada de aurora + nubosidad y permitir filtros por categoría desde estado.
  - Resultado esperado: La app puede activar una capa opcional de probabilidad, reutilizando caché y refrescando cuando cambian datos o filtros.
- **Cambio:** Refactor de la estructura canónica de probabilidad para compartir `key`, `label`, `range` y `color` entre picking, inspector, overlay, filtros y cachés.
  - Archivos: `js/data/probability.service.js`, `js/globe/globe.pick.js`, `js/ui/inspector.ui.js`, `js/ui/probability.ui.js`, `js/overlays/probability.overlay.js`, `js/state.js`, `js/data/refresh.service.js`, `js/globe/globe.render.js`, `README.md`
  - Motivo: Desacoplar la lógica interna de probabilidad de textos visibles y reutilizar una taxonomía estable en toda la app.
  - Resultado esperado: El overlay filtra por `key`, el inspector muestra metadatos consistentes y cualquier caché de puntos conserva la categoría canónica.

- **Cambio:** Nuevo servicio reutilizable de probabilidad y muestreo geoespacial.
  - Archivos: `js/data/probability.service.js`, `js/globe/globe.pick.js`, `js/state.js`, `js/app.js`, `index.html`, `README.md`
  - Motivo: Centralizar la clasificación de visibilidad, las lecturas puntuales de aurora/nubosidad y la generación cacheada de una grilla global de 1 grado.
  - Resultado esperado: La app puede reutilizar el mismo cálculo en picking y en futuras capas derivadas, regenerando automáticamente la malla cuando cambian auroras o nubes.
- **Cambio:** Filtrado por relevancia auroral previo a la clasificación de la grilla de probabilidad.
  - Archivos: `js/data/probability.service.js`, `js/overlays/probability.overlay.js`, `js/state.js`, `js/config.js`, `js/globe/globe.render.js`, `README.md`
  - Motivo: Asegurar que la caché derivada y el overlay ignoren coordenadas con intensidad inferior al umbral mínimo relevante antes de clasificar `Baja`/`Media`/`Alta`.
  - Resultado esperado: Menos ruido visual, filtros de probabilidad aplicados sobre un subconjunto significativo y estado coherente para la capa derivada.
- **Cambio:** Limpieza de `App.state` para dejar una sola estructura canónica sin duplicados anidados dentro de `probability`.
  - Archivos: `js/state.js`, `js/ui/probability.ui.js`, `README.md`
  - Motivo: Evitar fragmentos duplicados de `clouds`, `dayNight`, `selection` y `userLocation`, y asegurar que los consumidores compartan el mismo mapa de categorías activas.
  - Resultado esperado: Todos los módulos leen/escriben un único `App.state` válido y consistente para probabilidad, selección, ciclo día/noche y localización.

- **Cambio:** Sincronización documental completa de la capa `Probabilidad`.
  - Archivos: `README.md`, `AGENTS.md`
  - Motivo: Documentar en paralelo la nueva capa funcional, su control de UI, la interacción entre intensidad/nubosidad/probabilidad, el código de colores (baja verde, media amarillo, alta rojo), el estado inicial apagado y el filtro por categorías.
  - Resultado esperado: Documentación operativa y bitácora alineadas con la implementación real, incluyendo el aprendizaje técnico y el impacto arquitectónico/regulatorio de la nueva regla derivada.
- **Cambio:** Centralización de helpers geoespaciales y limpieza de utilidades legacy sin uso.
  - Archivos: `js/data/geo.utils.js`, `js/data/ovation.service.js`, `js/data/probability.service.js`, `js/utils.js`, `index.html`, `README.md`, `AGENTS.md`
  - Motivo: Unificar `normalizeLon` y `getCloudValue` en un solo módulo, eliminar `App.utils.getVisibilityProbability` sin referencias y dejar un único punto de mantenimiento para helpers compartidos.
  - Resultado esperado: Menor duplicación, menor riesgo de divergencia entre servicios geoespaciales y documentación alineada con la nueva responsabilidad modular.

- **Cambio:** Separación visual de la caja `Categorías de probabilidad` respecto de la tarjeta de nubosidad.
  - Archivos: `index.html`, `style.css`, `README.md`
  - Motivo: Responder a la solicitud de UX de mostrar los filtros de probabilidad como una tarjeta independiente y no como parte del bloque de nubosidad.
  - Resultado esperado: Los controles del panel izquierdo distinguen mejor entre filtros de nubosidad y filtros propios de la capa de probabilidad.
- **Cambio:** Reactivación de `Baja` en el estado inicial de categorías de probabilidad.
  - Archivos: `js/state.js`, `README.md`, `AGENTS.md`
  - Motivo: Ajustar la configuración inicial de la UI a la preferencia actual del usuario sin alterar la lógica de filtros ni la capa derivada.
  - Resultado esperado: La tarjeta `Categorías de probabilidad` vuelve a iniciar con `Alta`, `Media` y `Baja` activas.
- **Cambio:** Refactor de la UI de versión para consumir metadata embebida y usar actualización remota solo de forma opcional.
  - Archivos: `js/ui/version.ui.js`, `js/config.js`, `README.md`, `AGENTS.md`
  - Motivo: Eliminar la dependencia obligatoria de la GitHub API durante el arranque del sitio y preparar inyección de versión/fecha en build o despliegue.
  - Resultado esperado: El panel de estado muestra una versión local inmediata, con degradación estática y posibilidad de cachear metadata remota mediante `localStorage` con TTL si más adelante se habilita.
- **Cambio:** Intercambio de posición entre los toggles `Nubosidad` y `Probabilidad` en la tarjeta `Capas visibles`.
  - Archivos: `index.html`, `AGENTS.md`
  - Motivo: Responder al ajuste de UX solicitado sin alterar IDs, estado ni la lógica de eventos de las capas.
  - Resultado esperado: `Probabilidad` aparece en la segunda posición del bloque y `Nubosidad` pasa a la cuarta, manteniendo intacto el comportamiento de ambos toggles.

- **Cambio:** Adelanto del workflow de Pages a Node.js 24.
  - Archivos: `.github/workflows/static.yml`, `AGENTS.md`
  - Motivo: El despliegue mostraba la advertencia de deprecación de Node.js 20 en acciones oficiales de GitHub Pages.
  - Resultado esperado: `static.yml` fuerza el runtime Node.js 24 desde ahora y deja de depender del cambio automático programado por GitHub.
- **Cambio:** Refactor del flujo de probabilidad/selección y limpieza de duplicaciones internas.
  - Archivos: `js/state.js`, `js/data/probability.service.js`, `js/globe/globe.pick.js`, `js/ui/probability.ui.js`, `js/ui/inspector.ui.js`, `js/overlays/probability.overlay.js`, `js/data/refresh.service.js`, `README.md`, `AGENTS.md`
  - Motivo: Centralizar la normalización de filtros de probabilidad, mover la construcción del payload seleccionado a un helper común y retirar propiedades/constantes sin uso real.
  - Resultado esperado: Menor deuda técnica, menos riesgo de inconsistencias entre overlay/UI/inspector y un flujo de selección más fácil de mantener.

- **Cambio:** Corrección del muestreo de nubosidad usado por la grilla derivada de probabilidad.
  - Archivos: `js/data/probability.service.js`, `AGENTS.md`
  - Motivo: La generación de puntos globales invocaba `getCloudValue` sin namespace, provocando un error de JavaScript al activar la capa `Probabilidad`.
  - Resultado esperado: La capa derivada dibuja sus categorías y el pipeline de render continúa hasta la capa auroral sin interrupciones.

- **Cambio:** Exclusión latitudinal compartida entre `Auroras` y `Probabilidad`.
  - Archivos: `js/data/probability.service.js`, `js/overlays/probability.overlay.js`, `README.md`, `AGENTS.md`
  - Motivo: Alinear la capa derivada con la misma regla que ya oculta puntos aurorales cercanos al ecuador.
  - Resultado esperado: La capa `Probabilidad` deja de renderizar o cachear puntos dentro del cinturón ecuatorial excluido.
- **Cambio:** Exclusión de puntos diurnos en la capa `Probabilidad`.
  - Archivos: `js/data/probability.service.js`, `js/overlays/probability.overlay.js`, `README.md`, `AGENTS.md`
  - Motivo: Evitar mostrar probabilidad de visibilidad en localizaciones donde es de día y, por tanto, la aurora no sería observable aunque existan datos aurorales y baja nubosidad.
  - Resultado esperado: El overlay de probabilidad filtra en tiempo real cualquier coordenada diurna antes de pintarla en el mapa.

- **Cambio:** Limpieza focalizada de la API pública y del estado de probabilidad.
  - Archivos: `js/data/probability.service.js`, `js/state.js`, `README.md`, `AGENTS.md`
  - Motivo: Convertir en helpers privados los constructores/muestreos internos sin consumidores, eliminar los caches legacy de la grilla global y retirar el alias legacy de categorías tras verificar que UI y overlay solo usan `filters`.
  - Resultado esperado: Menor superficie pública en `App.probabilityService`, estado más simple y ausencia de referencias colgantes en módulos/documentación.

- **Cambio:** Arreglos A1, A2 y A4 de la auditoría del 2026-11-16.
  - Archivos: `js/data/probability.service.js`, `js/data/location.service.js`, `js/config.js`, `README.md`, `explicacion-sitio.html`, `tratamiento-datos.html`, `AGENTS.md`
  - Motivo: Corregir el hueco 61-69 en la clasificación de probabilidad, quitar JSONP de terceros y evitar reindexar al mover el slider.
  - Resultado esperado: Clasificación continua, geolocalización solo por GeoJS con CORS y slider de intensidad fluido.
  - Verificación: `node --check` en los JS tocados, prueba en Node de `classifyVisibilityProbability` y carga local con Playwright sin errores de consola.

- **Cambio:** Ubicación del dispositivo con botón "Usar mi ubicación".
  - Archivos: `index.html`, `style.css`, `js/config.js`, `js/app.js`, `js/data/location.service.js`, `js/ui/location.ui.js`, `README.md`, `tratamiento-datos.html`, `AGENTS.md`
  - Motivo: La IP móvil apunta a la ciudad del operador y no a la ubicación real.
  - Resultado esperado: Tras el clic y el permiso, el marcador, el estado y el país corresponden al dispositivo y el globo se centra ahí; si se niega el permiso, se mantiene la IP con un aviso.
  - Verificación: `node --check` en los JS tocados y Playwright con geolocalización simulada (permiso concedido, recordado al recargar y denegado), sin errores de página.

- **Cambio:** Resto de arreglos de la auditoría del 2026-11-16 (A3, M1, M2, M4, M5, M6, M7, B1-B7).
  - Archivos: `js/overlays/*.js`, `js/globe/globe.core.js`, `js/globe/globe.drag.js`, `js/globe/globe.render.js`, `js/data/refresh.service.js`, `js/data/probability.service.js`, `js/ui/refresh.ui.js`, `js/ui/inspector.ui.js`, `js/ui/probability.ui.js`, `js/ui/version.ui.js`, `js/utils.js`, `js/app.js`, `js/config.js`, `index.html`, `style.css`, `explicacion-sitio.html`, `.github/workflows/static.yml`, `.github/workflows/tests.yml`, `tests/core.test.js`, `README.md`, `AGENTS.md`
  - Motivo: Aplicar las mejoras aprobadas por Mario tras la auditoría.
  - Resultado esperado: Globo más fluido, avisos visibles ante fallos, datos frescos sin pulsar el botón, globo accesible y CI con tests.
  - Verificación: `node --test tests/*.test.js` (6 tests OK), `node --check` en todos los JS, simulación del paso de versión del workflow y Playwright local (render, NOAA caído con reloj simulado, recarga a los 5 min, teclado y aria-label), sin errores de página.

- **Cambio:** Pronóstico Kp de 3 días, alertas de aurora en la ubicación y modo oscuro (2026-11-16).
  - Archivos: `index.html`, `style.css`, `tratamiento-datos.html`, `explicacion-sitio.html`, `js/theme.boot.js`, `js/ui/theme.ui.js`, `js/data/kp.service.js`, `js/ui/kp-forecast.ui.js`, `js/ui/alerts.ui.js`, `js/data/probability.service.js` (`evaluateAt`), `js/globe/globe.render.js`, `js/config.js`, `js/app.js`, `README.md`, `AGENTS.md`
  - Motivo: Funciones nuevas aprobadas por Mario; la app instalable (PWA) queda en backlog.
  - Resultado esperado: Tarjeta Kp con barras por día, aviso en página y notificación del navegador cuando la probabilidad alcanza el nivel elegido de noche, y tema oscuro sin destello inicial.
  - Verificación: `node --check` en los JS nuevos y Playwright con NOAA/CDN simulados (Kp en formato tabla y objetos, alerta disparada con nubosidad 0, notificación única, tema claro/oscuro, vista móvil 390 px), sin errores de página.

- **Cambio:** Un solo despliegue por push y cache-busting de JS/CSS (2026-11-17).
  - Archivos: `.github/workflows/static.yml`, `js/globe/globe.render.js`, `AGENTS.md`
  - Motivo: Cada push publicaba dos veces (static.yml y "pages build and deployment" desde la rama, que terminaba último) y el navegador mezclaba archivos de versiones distintas por la caché de 10 min de Pages; el sitio fallaba en algunos despliegues sí y en otros no.
  - Resultado esperado: Pages con Source = GitHub Actions (cambiado por Mario), `?v=<commit>` en todos los JS/CSS locales y capas del globo aisladas ante errores.
  - Verificación: varios pushes seguidos con un único despliegue por commit.

- **Cambio:** Menú de hamburguesa y Kp de las próximas 8 horas sobre el globo (2026-11-17).
  - Archivos: `index.html`, `style.css`, `js/ui/map-layout.ui.js`, `js/ui/kp-strip.ui.js`, `js/app.js`, `README.md`, `AGENTS.md`
  - Motivo: En iPhone la pestaña Pronóstico quedaba fuera de la barra inferior con scroll horizontal. Mario pidió dejar abajo solo los controles y lo demás en un menú de hamburguesa, con el pronóstico de 8 h a la vista.
  - Resultado esperado: Barra inferior con 4 pestañas sin scroll; menú lateral con Ubicación, Pronóstico, Alertas, Datos y fuentes, modo oscuro y refrescar; tira Kp de 8 h bajo la barra superior que abre el pronóstico completo.
  - Verificación: Playwright en iPhone 13 y escritorio 1280 px con Kp simulado: pestañas sin desbordar, menú abre/cierra (Esc, fondo, volver), sin errores de página.

- **Cambio:** Botón único de capas desplegable (2026-11-17).
  - Archivos: `index.html`, `style.css`, `js/ui/map-layout.ui.js`, `README.md`, `AGENTS.md`
  - Motivo: Mario pidió juntar los cuatro botones de capas en uno que al tocarlo muestre el resto.
  - Resultado esperado: Botón "Capas" arriba a la derecha; al tocarlo aparecen los interruptores con su nombre (Auroras y Probabilidad siguen siendo excluyentes); se cierra con el mismo botón, tocando fuera o con Esc.
  - Verificación: Playwright en iPhone 13 y escritorio: abre, cambia capas, cierra al tocar fuera, sin errores.

- **Cambio:** Auroras y Probabilidad en un solo botón de 3 estados (2026-11-17).
  - Archivos: `index.html`, `style.css`, `js/ui/map-layout.ui.js`, `README.md`, `AGENTS.md`
  - Motivo: Son capas excluyentes; Mario pidió un solo botón que alterne Auroras → Probabilidad → apagado.
  - Resultado esperado: El botón cambia de icono y nombre según el estado y usa los checkboxes originales (la exclusión sigue en `layers.ui.js`).
  - Verificación: Playwright en iPhone 13: el ciclo de 3 toques cambia checkboxes y `App.state`, sin errores.

- **Cambio:** Top 3 de ciudades con posible aurora bajo el Kp (2026-11-17).
  - Archivos: `index.html`, `style.css`, `js/data/cities.service.js`, `js/ui/city-strip.ui.js`, `js/app.js`, `tests/core.test.js`, `README.md`, `AGENTS.md`
  - Motivo: Mario pidió, junto a los indicadores, las 3 ciudades principales (capitales y grandes ciudades, sin pueblos) con mayor probabilidad de aurora, clasificadas baja/media/alta.
  - Resultado esperado: Tira "Ciudades top 3" debajo de la tira Kp (ambas en `#globe-indicators`). Cada ciudad se evalúa como la capa Probabilidad (OVATION + nubosidad, solo de noche, |lat| >= 40, intensidad >= `minRelevantIntensity`) y se ordena por categoría, luego intensidad y luego menos nubes. Tocar una ciudad centra el globo y abre su detalle. Si ninguna califica se muestra un aviso. Se recalcula con datos nuevos y cada 10 min.
  - Verificación: `node --test tests/*.test.js` (7/7, incluye prueba del ranking) y Playwright en iPhone 13 y escritorio con OVATION y Kp simulados: tira visible bajo el Kp, toque centra el globo y abre el detalle, sin errores de página.

- **Cambio:** Ciudades auroreales pequeñas en el top 3 (2026-11-18).
  - Archivos: `js/data/cities.service.js`, `README.md`, `AGENTS.md`
  - Motivo: Con actividad moderada el óvalo pasa al norte de las ciudades grandes y el top quedaba con una sola ciudad; Mario pidió agregar Tromsø, Fairbanks, Yellowknife y similares.
  - Resultado esperado: 19 ciudades más (Escandinavia ártica, Islandia, Feroe, Alaska, norte de Canadá, Ushuaia, sur de Nueva Zelanda).
  - Verificación: `node --test tests/*.test.js` y ranking con la foto OVATION real de la rama aurora-history.

- **Cambio:** Sin probabilidad con nubosidad desde 50% (2026-11-17).
  - Archivos: `js/config.js` (`probability.noVisibilityCloudsFrom`), `js/data/probability.service.js`, `tests/core.test.js`, `README.md`, `AGENTS.md`
  - Motivo: Puntos totalmente nublados salían como "Baja"; Mario decidió que desde 50% de nubes no haya probabilidad.
  - Resultado esperado: `classifyVisibilityProbability` devuelve null con nubes >= 50%: el punto no se pinta en la capa Probabilidad, el detalle muestra "—" y no entra al top de ciudades. Baja = nubes < 50% con intensidad < 30%, o nubes 31–49%.
  - Verificación: `node --test tests/*.test.js`.

- **Cambio:** Ícono de aurora para el acceso directo y la pestaña (2026-11-17).
  - Archivos: `assets/icons/*`, `manifest.webmanifest`, `index.html`, `explicacion-sitio.html`, `tratamiento-datos.html`, `README.md`, `AGENTS.md`
  - Motivo: Al agregar el sitio a la pantalla de inicio del iPhone salía un ícono genérico con la letra "A".
  - Resultado esperado: `apple-touch-icon` de 180 px, favicon SVG/PNG y manifest con íconos 192/512. Sin service worker (la PWA sigue en backlog).
  - Ajuste: el manifest ya no lista el SVG (iOS no lo usa para la pantalla de inicio) e incluye el PNG de 180 px; `static.yml` añade `?v=<commit>` también a `assets/icons/` y al manifest para que el teléfono no use una copia vieja.
  - Verificación: servidor local + Playwright: los `<link>` de íconos y el manifest responden 200 y el manifest es JSON válido; `node --test tests/*.test.js`.

- **Cambio:** El interruptor de la capa Probabilidad pasa a la pestaña "Probabilidad", encima de Alta / Media / Baja (2026-11-18).
  - Archivos: `index.html`, `js/ui/map-layout.ui.js`, `style.css`, `README.md`, `AGENTS.md`
  - Motivo: Mario pidió activar la probabilidad desde su propia sección, junto a sus filtros.
  - Resultado esperado: la tarjeta "Probabilidad de ver auroras" tiene "Mostrar capa de probabilidad" arriba de los filtros. En "Capas" el botón de Auroras ya no es de 3 estados: es un interruptor simple de la capa de intensidad. Siguen siendo excluyentes (`js/ui/layers.ui.js`): activar Probabilidad apaga Auroras y viceversa.
  - Verificación: `node --test tests/*.test.js` (8/8) y Playwright en iPhone 13 con OVATION simulado: activar probabilidad en la pestaña apaga Auroras (`App.state`), activar Auroras desde Capas apaga Probabilidad, sin errores de página.
  - Ajuste (mismo día): Mario pidió botones más chicos y que la sección coincida con Intensidad y Nubes. Título "Probabilidad (visibilidad)", fila "Mostrar capa" con interruptor deslizante (estilo `legend-title`) y Alta / Media / Baja como chips compactos en una fila de 3; con la capa apagada los chips se atenúan.

---

## 6) Pendientes inmediatos (Next actions)
- [ ] **Backlog (decidido por Mario el 2026-11-16):** convertir el sitio en app instalable (PWA: manifest, service worker, iconos). No empezar sin que lo pida.
- [ ] Añadir SRI (`integrity`) a los scripts de jsDelivr o servir D3/TopoJSON/world-atlas desde el repo.
- [x] Reubicar el detalle del punto, la localización inferida y el estado de datos al lado derecho del globo en escritorio.
  - Estado: `completada`
  - Evidencia: `index.html`, `style.css`
- [x] Hacer que la visualización ocupe mejor los espacios vacíos del layout de escritorio.
  - Estado: `completada`
  - Evidencia: `style.css`
- [x] Centralizar la clasificación de probabilidad, la lectura puntual de aurora/nubosidad y la generación cacheada de la grilla global de 1 grado.
  - Estado: `completada`
  - Evidencia: `js/data/probability.service.js`, `js/globe/globe.pick.js`, `js/state.js`, `js/app.js`, `index.html`, `README.md`
- [x] Canonicalizar la categoría de probabilidad en servicios, UI, overlay y cachés con claves estables independientes del texto visible.
  - Estado: `completada`
  - Evidencia: `js/data/probability.service.js`, `js/globe/globe.pick.js`, `js/ui/inspector.ui.js`, `js/ui/probability.ui.js`, `js/overlays/probability.overlay.js`, `js/state.js`
- [ ] Revisar periódicamente que la documentación de fuentes, workflows y la narrativa de `explicacion-sitio.html` coincida con endpoints implementados en `js/data/*`, `.github/workflows/*` y materiales de `presentaciones/`.
- [ ] Revisar periódicamente que la documentación de fuentes, workflows, diagramas Mermaid, láminas SVG y la narrativa de `explicacion-sitio.html` coincida con endpoints implementados en `js/data/*`, `.github/workflows/*` y materiales de `presentaciones/`.
- [ ] Definir versión/fecha de actualización visible para la página de tratamiento de datos.
- [ ] Evaluar un segundo proveedor de geolocalización por IP con CORS (sin JSONP) si GeoJS se vuelve inestable.
- [ ] Validar periódicamente que `get.geojs.io/v1/ip/geo.json` siga operativo y que la respuesta mantenga el contrato esperado por `location.service.js`.

- [ ] Validar visualmente en distintos breakpoints que futuros cambios de layout no vuelvan a desalinear el tamaño real del canvas.
- [ ] Verificar con producto/UX si la matriz de probabilidad debe evolucionar a un cálculo continuo o mantenerse como reglas discretas por rangos.
- [ ] Validar visualmente que la superposición simultánea de `Auroras` y `Probabilidad` mantenga contraste suficiente en desktop y mobile.
- [ ] Validar visualmente que la exclusión latitudinal compartida entre `Auroras` y `Probabilidad` siga alineada si cambia `auroraMinAbsLatitude`.
- [ ] Validar visualmente que la exclusión diurna de la capa `Probabilidad` siga alineada con la máscara `Día/Noche` en distintas horas UTC.

---

## 7) Bloqueos
- Sin bloqueos actuales.

---

## 8) Ejecución obligatoria de pruebas y verificaciones
- En toda intervención del agente se deben ejecutar siempre pruebas, validaciones o checks proporcionales al cambio realizado antes de cerrar la tarea, aunque el cambio sea solo documental.
- Si el repositorio no dispone de una suite formal para el alcance tocado, se deben correr al menos verificaciones mínimas reproducibles (por ejemplo, lint, validación sintáctica, arranque local o revisión automatizable del archivo editado) y dejar constancia del comando exacto y su resultado.
- Solo se admite omitir una prueba cuando exista una limitación real del entorno; en ese caso debe registrarse explícitamente como advertencia junto con el motivo.
- La sección de pruebas del mensaje final debe reflejar esos comandos, y `README.md` debe mantenerse alineado con esta política.

---

## 9) Sincronización obligatoria con README.md
- Cada cambio futuro que modifique arquitectura, funcionalidad, flujos de datos, integraciones, operación, seguridad, rendimiento, cumplimiento, gobernanza o evolución del sistema **debe** actualizar también `README.md`.
- Toda actualización de la bitácora que endurezca el proceso de validación o cambie expectativas sobre pruebas/verificaciones debe reflejarse también en `README.md`.
- Si se agrega o cambia una fuente de datos, endpoint, pipeline, regla de negocio o dependencia operativa, se debe revisar simultáneamente `README.md`, `AGENTS.md` y, cuando aplique, `tratamiento-datos.html`.
- Si una actualización altera relaciones entre componentes, se debe regenerar o ajustar el diagrama Mermaid correspondiente en `README.md`.
- Ninguna tarea documental se considera completa si la bitácora en `AGENTS.md` y la documentación principal en `README.md` quedan desalineadas.

---

## 10) Glosario del proyecto
- **OVATION:** Modelo/fuente de probabilidad auroral usada para visualizar actividad de auroras.
- **Earthdata:** Ecosistema de datos de NASA utilizado para consultar capas ambientales, incluida nubosidad.
