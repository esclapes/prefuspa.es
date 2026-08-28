# Guía de UI — PREFUSPA

Complementa la sección "Design Tokens" de `CLAUDE.md`, que sigue siendo la referencia
canónica de los valores. Este documento explica **por qué** son esos valores y qué reglas
hay que respetar al añadir UI nueva.

Cada número de contraste de aquí está medido, no estimado. Si cambias un color, vuelve a
medirlo antes de darlo por bueno.

---

## 1. Paleta y para qué sirve cada color

| Token | Valor | Papel | Cuidado |
|---|---|---|---|
| `$color-cream` | `#FFF9EB` | Fondo del `body` y de tarjetas sobre secciones blancas | — |
| `$color-white` | `#FFFFFF` | Secciones alternas (`section--highlight`) y tarjetas sobre crema | — |
| `$color-green` | `#B6E6C7` | **Solo fondo.** Bloques y secciones verdes | Nunca como texto ni como línea fina |
| `$color-green-dark` | `#8BC4A0` | Acento decorativo sobre fondo claro | Llega a 1.90:1 sobre crema: decorativo, nada más |
| `$color-pink` | `#9A5555` | Enlaces, CTA, acentos que llevan texto | Es el color de enlace **global** |
| `$color-pink-dark` | `#7E4444` | Hover de enlaces y botones | — |
| `$color-black` | `#1a1a1a` | Titulares y texto principal | — |
| `$color-gray` | `#666666` | Texto de cuerpo sobre crema o blanco | **Falla sobre verde** (4.14:1) |
| `$color-gray-dark` | `#4D4D4D` | Texto de cuerpo sobre fondos con color | Usar en los bloques verdes |
| `$color-gray-light` | `#E5E5E5` | Bordes y separadores | Decorativo |

### Por qué `$color-pink` es `#9A5555` y no el `#B66A6A` original

`#B66A6A` daba **3.99:1** con blanco encima y **3.80:1** como texto sobre crema. Como es el
color de enlace global (`a { color: $color-pink }`), eso hacía fallar el nivel AA en todos
los enlaces del sitio, la navegación, el footer, los filtros de galería y el texto de
`.btn--primary` — no solo en un botón.

`#9A5555` ya existía en la paleta como `$color-pink-dark` y pasa en los cuatro contextos
(5.52:1 sobre blanco, 5.26:1 sobre crema, 4.93:1 sobre el crema del footer, 5.52:1 con
blanco encima). El arreglo fue promoverlo y añadir `#7E4444` como hover nuevo.

**Lección**: antes de tocar un color, busca todos sus usos. Un token que parece decorativo
puede estar llevando texto en otro sitio.

---

## 2. Contraste: reglas duras

Objetivo mínimo **WCAG 2.1 AA**:

- Texto normal (< 18.66px, o < 24px si no es negrita): **4.5:1**
- Texto grande (≥ 18.66px en negrita, o ≥ 24px): **3:1**
- Elementos no textuales que transmiten información: **3:1**

Ojo con los tamaños de este proyecto: `$font-size-base` es 16px y `$font-size-lg` es 18px.
**Ninguno de los dos cuenta como texto grande.** Todo el cuerpo necesita 4.5:1.

### Neutro sobre tinte, no el mismo tono sobre sí mismo

WCAG mide **solo luminancia**, no croma. Eso significa que verde-oscuro sobre verde-claro
*puntúa* mejor de lo que *se lee*: al compartir tono, la separación depende únicamente de
la claridad, y en un móvil al sol o con discriminación de color reducida se empasta.

Los párrafos de los bloques verdes usaban `darken($color-green, 40%)` — **2.53:1**, un
fallo claro. La solución no fue oscurecer más el verde sino cambiar a un gris neutro
(`$color-gray-dark`, 6.09:1): se separa por dos vías a la vez, es coherente con el resto
del cuerpo del sitio, y deja que el verde se lea como decisión de marca en vez de volver
el bloque tonal.

### El verde no vale para líneas

`$color-green` sobre crema da **1.32:1**. Un borde de 3px de ese verde es invisible. Si
necesitas un acento lineal, usa `$color-pink` (5.26:1 sobre crema) o asume que es puramente
decorativo y no le confíes ninguna información.

---

## 3. Ritmo de fondos

Las secciones **alternan** para dar respiración vertical:

- **crema** — el fondo del `body`; una `<section class="section">` sin más lo hereda
- **blanco** — `section--highlight`
- **verde** — `section--cta`, `section--cta-simple`; corta el ritmo a propósito, normalmente antes del footer

### Reglas

1. **Nunca dos secciones seguidas del mismo fondo.** Es el fallo más fácil de introducir al
   añadir o fusionar secciones, y el más visible: los bloques se pegan sin frontera.
2. **El fondo de una tarjeta y el de su sección tienen que diferir.** Crema sobre blanco es
   1.05:1 — a efectos prácticos el mismo color (ver §4).
3. Al añadir, quitar o reordenar secciones, **recorre la secuencia completa de la página**,
   no solo el bloque que tocas.
4. La frontera con el footer está resuelta: `.site-footer` tiene `border-top` y `margin-top`
   propios, así que puede ir después de una sección crema aunque su fondo sea
   `darken($color-cream, 5%)` (1.07:1).

### Cómo comprobarlo

No te fíes de los nombres de clase: hay secciones cuyo nombre no dice su color (`section--cta`
es verde, no crema). Lee el `background-color` real del CSS compilado y recorre el orden de
`<section>` del HTML compilado.

---

## 4. Tarjetas y contenedores

**Un contenedor necesita definición que no dependa de la diferencia de fondo.** Una tarjeta
crema sobre sección blanca tiene 1.05:1 de diferencia: sin sombra, no existe. Usa
`box-shadow: $shadow`, como hacen `.service-card` y `.cat-card`.

**Los elementos hermanos tienen que parecer hermanos.** Si dos tarjetas del mismo grupo
llevan acentos de distinta visibilidad (una a 5.26:1 y otra a 1.32:1), una parece diseñada
y la otra un descuido. O el acento es igual en todas, o transmite información y entonces
todas las variantes tienen que ser legibles.

**Lo que aparece sobre más de un fondo debe ser agnóstico al fondo.** `.scope-note` tenía
fondo blanco y vivía en una sección blanca: solo se veía su borde lateral. Ahora va sin
fondo, solo con el borde, y funciona sobre crema y sobre blanco.

### Anatomía de `.cat-card`

```
.cat-card                  crema + $shadow + borde superior 4px rosa + radius-lg + overflow hidden
  img                      100% de ancho, aspect-ratio 4/3, object-fit cover
  .cat-card__text          padding 28px 24px
    .cat-card__label       14px, 700, mayúsculas, letter-spacing .06em, $color-gray
    h3                     $font-size-h4, negro
    .cat-card__body        $color-gray, line-height 1.6
```

> **Trampa de `markdownify`.** Con un párrafo único **no envuelve en `<p>`**: el texto sale
> como nodo suelto dentro del contenedor. Cualquier regla escrita contra `p` no encuentra
> nada y el texto se queda con la tipografía heredada del `body`, que suele ser la mitad de
> la que pretendías. **Pon la tipografía en el contenedor**, y reserva las reglas de `p`
> para los márgenes entre párrafos. Si al inspeccionar ves texto suelto sin `<p>` alrededor,
> es esto. Afecta a `.cat-card__body`, `.service-card__body` y `.lead`.

### Bloque de párrafo destacado (`.section--lead` / `.lead`)

Texto sin titular que sostiene un tramo de página por sí solo. Tres rasgos, y los tres
importan a la vez:

- **Cuerpo grande**: 1.35 → 1.55 → 1.75 rem por breakpoint.
- **Interlineado amplio**: 1.7, frente al 1.6 del cuerpo normal. A ese tamaño hace falta
  más aire o el bloque se apelmaza.
- **Medida más ancha**: 66 rem, frente a los 700 px de un `section__intro`.

El ancho sube **a la vez** que la fuente a propósito: así la línea se queda en unos
75 caracteres en escritorio, que es el techo de lo cómodo de leer. Si ensanchas la caja
sin subir el cuerpo, la línea se alarga y cuesta seguirla.

**Usa negritas dentro, y solo sobre características.** Sin titular que oriente, las
negritas son los únicos puntos de entrada del bloque, así que tienen que resumirlo al
saltar de una a otra. Van en **hechos concretos** —materiales, comportamiento, alcance,
plazos— y **nunca en giros retóricos**: «lo que más se nota» o «no vuelve al hormigón» son
buena prosa, pero en negrita no dicen nada de la casa. Ese marco humano se deja en
redonda; la negrita es para lo que el lector podría anotar. Dos o tres por párrafo: a
partir de ahí dejan de destacar nada.

### Comparar dos estilos

Cuando haya que elegir entre dos aspectos, usa **una estructura compartida con dos
modificadores de piel** y renderiza el mismo contenido desde la misma fuente de datos. Así
la única variable es la piel y no se cuelan diferencias accidentales de tipografía o
espaciado en la decisión. Marca el código como temporal y bórralo al elegir; al quedar una
sola piel, pliega sus propiedades en la clase base en vez de dejar un modificador huérfano.

---

## 5. Convenciones de código

- **Nada de hex sueltos en componentes.** Todo color vía token, o una función sobre un token
  (`darken($color-cream, 5%)`).
- Mobile-first: estilos base para móvil, `@include tablet` / `desktop` para subir.
- Espaciado siempre en múltiplos de `$spacing` (8px).
- SCSS con **libsass**, no dart-sass. `darken()` y `lighten()` están disponibles.
- Un token nuevo va junto a sus parientes en `_variables.scss`, con un comentario que diga
  para qué sirve y su ratio si lleva texto.
- El código temporal lleva comentario `TEMPORAL` explicando qué hay que borrar y cuándo.

---

## 6. Antes de dar por bueno un cambio visual

1. **Mide el contraste** de cada par texto/fondo nuevo. Incluye los estados de hover.
2. **Recorre la secuencia de fondos** de la página completa.
3. **Comprueba el HTML y el CSS compilados**, no el fuente. Los estilos pueden no llegar y
   la plantilla puede no renderizar la clave del front matter que crees.
4. **Nunca compiles a `public/` con `hugo server` corriendo.** Los dos escriben en el
   mismo sitio y se pisan, con dos síntomas distintos:
   - Un `hugo --gc --minify` deja la salida minificada; si luego lees `public/` te
     encuentras el otro formato y un grep que buscaba `class=x` no encuentra `class="x"`.
     Parece que una página no renderiza cuando sí lo hace.
   - Peor: un `rm -rf public` mientras el servidor está vivo borra los assets, y el modo
     Fast Render solo regenera el HTML que cambió. El sitio queda **sin CSS** hasta que
     reinicias el servidor.

   Para verificar producción con el servidor levantado, compila a otro sitio:
   `hugo --gc --minify -d /ruta/temporal`. Y si el CSS desaparece, reinicia el servidor
   y borra `resources/_gen` antes.
5. **Comprueba los tres idiomas.** Un cambio de plantilla o de front matter que funciona en
   ES puede no haberse aplicado en EN o CA.
