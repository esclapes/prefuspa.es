# Pendiente — PREFUSPA

Última actualización: **28 de agosto de 2026**, al cerrar la sesión que rehizo la home
y la página de servicios (33 commits, desplegados en `6c79101`).

Ordenado por impacto dentro de cada bloque. Las guías de referencia son
`docs/DESIGN.md` (UI, contraste, ritmo de fondos) y `docs/CONTENT.md` (alcance del
servicio, geografía, encuadres descartados).

---

## 1. Bloqueante: falta el consentimiento de cookies

### GA4 ya está activo, y sin banner

El contenedor **`GTM-NGBLTR85`** tiene desde el 28/08 una etiqueta **Google Tag con
`G-F2EJHC13TQ`** (versión 2 del contenedor, publicada), así que **GA4 está recogiendo
datos en producción**. Comprobado leyendo el `gtm.js` que sirve Google.

Eso convierte el consentimiento en un pendiente **real, no futuro**: hay analítica
dejando cookies en todas las páginas y **no existe ningún mecanismo de consentimiento
previo**. Hay página de política de cookies (`/legal/politica-de-cookies/`) pero eso no
sustituye al banner. En España lo exige la AEPD.

Dos vías:
- Banner de consentimiento + **Consent Mode** de GTM, que es la opción correcta y la que
  además permite seguir midiendo de forma agregada antes de aceptar.
- O poner GA4 en modo sin cookies hasta que haya banner.

La instalación de GTM en el repo está bien y no hay que tocarla
(`layouts/partials/head.html:5-11` y `layouts/_default/baseof.html:7-11`, las dos con
`hugo.IsProduction`, así que el desarrollo local no contamina los datos).

**Comprobar de paso** que llegan datos a GA4 en Tiempo real: la etiqueta está en el
contenedor, pero eso no garantiza que la propiedad esté bien configurada.

---

## 2. La galería es el agujero más grande

**Las seis carpetas de `static/images/gallery/` son renders 3D.** Ni una foto de obra
terminada. Y mientras eso siga así, no conviene mandarle tráfico.

Ya hay material real, del que se subió en esta sesión:

- `static/images/services/marco-madera-panel-paja.webp` — operario y grúa colocando un panel
- `static/images/services/muro-paja-aislamiento.webp` — muro de paja por dentro
- `static/images/services/estructura-madera-casa-prefabricada.webp` — estructura sobre cimentación
- `static/images/services/tiny-house-madera-paja.webp` — tiny house acabada
- `static/images/services/timelapse-montaje-casa-madera.mp4` — 20 s de montaje

**Orden recomendado:**

1. Crear un proyecto en la galería con fotos reales.
2. Solo entonces, enlazar la galería desde la home y desde servicios. Hoy **solo se llega
   por el menú**: ni la home ni `/servicios/` la enlazan. El informe de deduplicación
   proponía una tira de tres imágenes en la home y cambiar el CTA del bloque
   `prefab` de `/contacto/` a `/galeria/`, con el copy ya escrito en los tres idiomas.

`docs/CONTENT.md` §5 dice que las fotos de proyectos reales son el argumento más fuerte
del sitio. Ahora mismo esa promesa no se cumple al otro lado del clic.

---

## 3. Contenido

- **El bloque `values` de la home duplica la sección de bioconstrucción.** Decidido
  mantenerlo en esta sesión, así que queda anotado, no como tarea: dos de las cuatro
  tarjetas repiten el párrafo de bioconstrucción y las otras dos repiten el bloque
  `prefab` de servicios. Si algún día se toca, la alternativa era absorber los dos puntos
  no duplicados y quitar la sección.
- **La tarjeta de tiny houses usa una foto retocada con IA.** Si aparece una foto real de
  una tiny house vuestra, cámbiala: es lo único del sitio que no documenta obra real. El
  archivo actual partía de una imagen generada, con la vegetación retocada.
- **FAQ**, pendiente desde antes. Ahí va la pregunta *«¿la paja arde? ¿se pudre?»*, que
  quitamos del texto de sistemas constructivos porque en prosa es una negación que planta
  la duda (`docs/CONTENT.md` §3), pero en formato pregunta-respuesta es legítima.
- **Sección «Cómo trabajamos» / proceso**, pendiente desde antes.
- **Página «Quiénes somos»** (equipo, historia). Ahora hay fotos con personas, que es lo
  que le faltaba a esa página para no ser genérica.

---

## 4. Media

- **Los dos vídeos escalan hacia arriba en escritorio.** La home es `1080x720` y el
  timelapse `848x478`; la banda llega a 1200 px. Si existen los originales a mayor
  resolución, regenerarlos con el mismo procedimiento:
  `ffmpeg -i orig.mp4 -an -c:v libx264 -crf 26 -preset slow -pix_fmt yuv420p -movflags +faststart out.mp4`
  Sin audio (el hero tiene que ir en `muted` para que el autoplay funcione) y con
  `faststart` (mueve el índice al principio: empieza a reproducir sin descargarlo entero).
- **No prerecortar los vídeos.** La banda los recorta distinto en cada breakpoint —casi
  vertical en móvil, 21:9 en escritorio—, así que un archivo con proporción fija estaría
  mal encuadrado en alguno. Lo resuelve `object-fit: cover`.
- **`static/images/services/hero-services.webp`** quedó huérfano al poner el vídeo:
  149 KB sin ninguna referencia. Borrable.
- **Fotos de Google, sin resolver.** No aparece ficha de Google Business en búsqueda, y el
  scrape de resultados devuelve cero URLs de imagen. Para avanzar hace falta saber dónde
  están —Drive, Google Photos o la ficha de Business— y un enlace. Si es la ficha y hay
  acceso de propietario, la vía limpia es Google Takeout. Aviso: Google reencoda a JPEG,
  así que si existen los originales, mejor esos.

---

## 5. SEO

- **Pedir reindexación en Search Console** de las tres homes y de `/servicios/`. Los
  títulos cambiaron el 28/08 y hasta entonces la home servía un `<title>` que ignoraba el
  front matter, así que Google tiene indexado el viejo. Tarda entre días y dos semanas.
- **Falta `areaServed` en el JSON-LD de LocalBusiness** (`layouts/partials/head.html`).
  Con el radio de trabajo convertido en argumento de venta, conviene declararlo:
  ```json
  "areaServed": [
    {"@type":"AdministrativeArea","name":"Marina Alta"},
    {"@type":"AdministrativeArea","name":"Alicante"},
    {"@type":"AdministrativeArea","name":"Valencia"}
  ],
  ```
- **Widget de Google Reviews** (Trustindex), pendiente desde antes y bloqueado por el
  acceso a Google Business.

---

## 6. Infraestructura

- **Conectar `prefuspa.com`.** Hoy `prefuspa.es` está en producción y `.com` redirige.
- **Correo profesional** `info@prefuspa.com` en lugar del gmail.
- **Variante oscura del logo.** El actual es blanco sobre transparente, así que sobre
  fondos claros hay que dar la vuelta a algo.
- **Comprobar el consumo real de Netlify.** El plan gratuito da 300 minutos de build al
  mes y este sitio compila en menos de un minuto, así que da para ~300 despliegues. Pero
  los minutos son **compartidos entre todos los sitios de la cuenta**, y los deploy
  previews también cuentan (`netlify.toml` tiene contexto `deploy-preview`). El dato está
  en Netlify → Team settings → Usage.

---

## Decisiones ya tomadas (no volver sobre ellas)

Para no re-litigar lo que costó varias iteraciones:

| Decisión | Motivo |
|---|---|
| Radio = **entre Alicante y Valencia**, ~1 h | «Toda la provincia» no era creíble; «Marina Alta» sola se quedaba corta. Ubicación (taller) y radio son datos distintos. |
| Dos categorías: **tiny houses** y **viviendas ecológicas** | «Prefabricados» es un método, no un producto; como tercera opción competía con las otras dos. |
| Sin **«llave en mano»** ni **«sin subcontratas»** | La primera promete licencias y cimentación; la segunda es jerga y una negación que instala la duda. Ver `docs/CONTENT.md` §3. |
| Página huérfana **absorbida** en `/servicios/` | No había contenido para justificarla como página propia, y la objeción que resuelve se resuelve mejor donde se decide. |
| **`values` se queda** | Decisión del dueño, aun sabiendo que duplica. |
| Hero de vídeo **limitado al ancho del header**, no a sangre | — |
| Enlaces a la galería **aplazados** | Hasta que haya fotos reales que cumplan la promesa. |
| Bloque de párrafo: **1.8 rem, centrado, 77 rem, salto en cada punto, negrita solo en características** | Ver `docs/DESIGN.md`. |
