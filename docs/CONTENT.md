# Guía de contenido — PREFUSPA

Complementa las "Copy Guidelines" de `CLAUDE.md`, que fijan el tono. Este documento fija
**qué decimos**: qué hace la empresa, dónde trabaja, cómo se nombran las cosas y qué
encuadres hemos descartado y por qué.

Lo importante de la sección §3 es que varios de esos encuadres se descartaron por motivos
concretos. Si alguien los reintroduce sin conocerlos, vuelven los mismos problemas.

---

## 1. Qué hace la empresa

**Estructura de madera y cerramientos.** Ese es el oficio, y es lo que hay que decir.

Hay dos formas de trabajar, y se corresponden con las dos categorías de producto:

| Categoría | Cómo se trabaja |
|---|---|
| **Tiny houses de madera** | Proyectos que no necesitan cimentación de hormigón, arquitecto ni albañilería: se hacen enteros, del diseño al montaje |
| **Viviendas ecológicas de madera** | Casas con arquitecto y licencia: prefabricamos estructura y cerramientos, los montamos, y encajamos con el resto del equipo |

En los proyectos grandes intervienen otros oficios (cálculo de estructura, cimentación,
enlucidos, solados). **Nunca los presentamos como algo que "no hacemos".** Se nombran como
parte del equipo con el que encajamos.

### La puerta abierta no es opcional

Decir "hacemos una parte" tiene un riesgo real: que alguien con una casa entera en la
cabeza se autodescarte y no llame. Por eso siempre acompaña una invitación explícita para
quien todavía no tiene equipo, cerrando con que empezar por nosotros es normal.

Cuidado con el matiz: **evita "escríbenos igualmente"**. "Igualmente" significa "aun así",
y suena a "no eres nuestro caso ideal, pero bueno".

---

## 2. Geografía

Son **dos datos distintos** y hay que mantenerlos separados:

- **Dónde estamos**: taller en La Vall de Laguar, en el interior de la Marina Alta, cerca de Dénia.
- **Hasta dónde vamos**: **entre Alicante y Valencia**, más o menos una hora de camino en cada dirección.

**Nunca "toda la provincia de Alicante"** — no es creíble. Y tampoco solo "la Marina Alta":
se queda corto respecto al radio real.

En EN, Alicante y Valencia son los dos aeropuertos por los que entra el público objetivo,
así que sitúan el mapa al instante. **No uses "Costa Blanca" para describir el radio**: la
Costa Blanca es litoral de Alicante y no llega a Valencia.

Para SEO, mantén el término de ciudad con volumen de búsqueda aunque añadas la comarca
precisa. "Marina Alta" sola tiene volumen casi nulo; "entre Alicante y Valencia" conserva
los dos términos que la gente teclea.

---

## 3. Encuadres descartados

### "Llave en mano" / "entrega de llaves"

Implica el ciclo completo: licencias, cimentación, acometidas, legalización. Es un cheque
que la empresa no necesariamente firma, y estaba justo al lado de "sin sorpresas", que es
donde más duele un desajuste de expectativas.

**En su lugar**: describe el alcance real — diseño, prefabricación en taller, montaje.

### "Sin subcontratas" / "no subcontratamos"

Dos problemas. Es jerga de gestión, no de oficio: nadie describe su trabajo así hablando. Y
es una **negación** — introduce la idea de la subcontrata solo para desmentirla, plantando
la duda a quien no la tenía. Además choca de frente con el mensaje de integrarse en un
equipo en los proyectos grandes.

**En su lugar**: di **quién** hace el trabajo. "Con nuestra gente y en nuestro taller".
"Los levanta siempre nuestro equipo, del taller al montaje en tu parcela."

### "Prefabricados" como categoría

Prefabricado es un **método**, no un tipo de producto. Como tercera opción junto a las dos
categorías reales, competía con ellas y confundía. Ahora se explica como proceso dentro de
la página de servicios.

### Regla general

**Cuando quieras desmarcarte de una mala práctica, describe la buena en positivo.** Nombrar
el problema para negarlo se lo instala al lector.

---

## 4. Jerga

El sector tiene vocabulario que el cliente no comparte. **Glósalo la primera vez que
aparezca**, en la misma frase:

> …la estructura de madera y los cerramientos, es decir, el esqueleto de la casa y los
> muros, la cubierta y el aislamiento que la separan del exterior.

Palabras que necesitan glosa o sustituto: *cerramientos, obra húmeda, enlucidos, solados,
pilotes, proyecto visado, cálculo de estructura*.

En un punto donde el lector decide si sigue o se va, cinco tecnicismos seguidos se leen
como "esto no es para mí".

---

## 5. Estructura

**Cada sección que genera una duda necesita una salida clicable.** Si el lector acaba de
leer algo que le hace preguntarse "¿me vale esto a mí?" y no hay nada que pulsar, se pierde
el impulso justo donde se creó. Un CTA de texto sin `<a>` no cuenta.

**Bloques adyacentes no repiten la misma promesa.** Dos tarjetas que prometen "presupuesto y
fecha claros" se debilitan mutuamente. Cada una cierra con un beneficio propio y distinto.

**Cada bloque cierra con lo que gana el cliente**, no con el reparto de tareas. Describir
procedimiento es informativo; cerrar con el beneficio es lo que convierte "hacemos una
parte" en garantía de calidad en lugar de recorte.

**Las fotos de proyectos reales son el argumento más fuerte** para responder a "¿me vale un
especialista?". Enlaza la galería desde donde surja esa duda.

---

## 6. Los tres idiomas

- **Simetría obligatoria.** Todo cambio estructural va a ES, EN y CA. Es fácil corregir uno
  y dejar los otros con la versión anterior.
- **Ningún claim exclusivo de un idioma.** Si una afirmación (un porcentaje de ahorro, un
  plazo) vale, va en los tres; si no, no va en ninguno.
- **CA en normativa AVL**: *ací*, *este/esta*, *seua*, verbos incoativos en *-ix*
  (*construïx*, *requerix*). Escrito, no traducido.
- **EN para expats**: encuadre mediterráneo, referencias geográficas reconocibles
  internacionalmente.
- **Enlaces internos con prefijo de idioma** en EN y CA.
- **`translationKey` en todas las páginas**, porque los slugs difieren entre idiomas.

CA es donde más se acumula deuda: revisa que no haya quedado copy de una versión anterior
con patrones que ya no usamos.

---

## 7. Títulos y SEO

El `<title>` sale del front matter de cada página. Reglas:

- **Sin prefijo de marca en el H1.** El patrón `PREFUSPA — …` duplica el nombre, que ya va
  al final del `<title>` por plantilla.
- **Por debajo de ~60 caracteres**, contando el ` | PREFUSPA`, o Google lo trunca.
- **`og:title` y `<title>` cuentan lo mismo.** Si divergen, el enlace compartido y el
  resultado de búsqueda prometen cosas distintas.
- Los títulos de página son un sitio legítimo para los términos de búsqueda; el cuerpo no
  necesita repetirlos.

---

## 8. Antes de publicar

1. **Los tres idiomas** actualizados y diciendo lo mismo.
2. **Ningún encuadre de §3** reintroducido.
3. **Jerga nueva** glosada en su primera aparición.
4. **Cada sección con dudas** tiene salida clicable.
5. **Bloques adyacentes** sin promesas duplicadas.
6. **Geografía**: ubicación y radio separados y correctos.
7. **Título** por debajo de 60 caracteres, sin prefijo de marca, coherente con `og:title`.
