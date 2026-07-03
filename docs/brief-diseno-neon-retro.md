# Brief de Diseño — Sitio Web "Neón Retro-Tech"

## Concepto general

Sitio web inspirado en la estética de equipos de audio japoneses de los 2000 (Sony, Pioneer, Kenwood) combinada con la imaginería de letreros de neón de Hong Kong noventero y callejones cyberpunk de Japón. La idea es transmitir una sensación de "tecnología retrofuturista" — displays LCD/CRT, perillas metálicas, tipografía digital — sobre un fondo oscuro tipo calle nocturna iluminada por neones.

**Referencias visuales que originaron el brief:**
- Reproductor de CD Sony WX-7700MDX (displays circulares dobles, VFD ámbar/rosa)
- **Autoestéreo Sony WX-C66MD (referencia principal de paleta, visto en IG):** display VFD dominado por cian/azul eléctrico, segmentos y textos en ámbar/amarillo de acento, indicadores lima en botones, chasis negro. El balance "cian protagonista + ámbar de detalle" de este equipo es la paleta a seguir.
- Navegador de auto Pioneer Carrozzeria AVIC-ZH900MD (panel touch + controles físicos)
- Foto de calle nocturna en Hong Kong (letreros de neón verticales en chino, rojo/ámbar/azul)
- Arte digital de callejón japonés futurista (neones rosa/cian, kanjis decorativos, atmósfera Blade Runner)

---

## Paleta de colores

| Uso | Color | Hex |
|---|---|---|
| Fondo principal | Negro carbón | `#0a0a0d` |
| Fondo secundario | Gris muy oscuro | `#16161c` |
| Acento primario | Cian VFD (estéreo Sony) | `#00f0ff` |
| Acento secundario | Ámbar VFD | `#ff9d3d` |
| Acento terciario | Rosa neón (solo detalles puntuales) | `#ff2e88` |
| Texto principal | Blanco hueso | `#f2f2f0` |
| Texto secundario | Gris claro | `#9a9aa5` |
| Bordes metálicos | Plata/gris | `#c8c8d0` |

> Recomendación: usar 2 acentos neón como máximo por sección para no saturar. Tras la referencia del Sony WX-C66MD, el cian es el protagonista y el ámbar el detalle tipo "display"; el rosa queda relegado a acentos muy puntuales.

### Variante sobre fondo claro (adaptación real usada en el POS Mini Super Cordero)

Cuando el producto necesita fondo claro por usabilidad (usuarios sin experiencia con computadoras, local con mucha luz), la estética neón se adapta oscureciendo los acentos para conservar contraste AA sobre blanco:

| Uso | Color | Hex |
|---|---|---|
| Fondo principal | Gris azulado muy claro | `#f1f5f8` |
| Tarjetas | Blanco | `#ffffff` |
| Acento primario | Cian VFD oscurecido | `#009ac7` |
| Acento secundario | Ámbar oscurecido | `#e8991c` |
| Texto principal | Azul-gris muy oscuro | `#1a222a` |
| Glow | Cian al 35% | `rgba(0, 154, 199, 0.35)` |

El glow se aplica igual (`box-shadow` / `text-shadow` con el color de acento) pero en opacidades bajas (0.15–0.35), para que "encienda" sin ensuciar el fondo claro. Los kanjis decorativos (夜市 · 猫) van a opacidad ~5% en headers.

---

## Tipografía

- **Títulos/Headers:** fuente gruesa, condensada, estilo letrero de neón o tech 2000s (sugerencias: "Orbitron", "Audiowide", "Rajdhani", o una custom tipo bitmap/pixel para acentos puntuales).
- **Datos/Números/UI tipo display:** fuente de segmentos LCD (sugerencias: "DSEG", "Digital-7") — usar solo en elementos que simulan pantallas (contador, reloj, indicadores).
- **Cuerpo de texto:** sans-serif limpia y legible (sugerencias: "Inter", "Space Grotesk") para no sacrificar legibilidad.

---

## Elementos de UI recomendados

1. **Displays circulares tipo VFD**: paneles redondos con borde metálico, fondo negro, texto/iconos en ámbar o rosa con glow — usar como tarjetas de producto, contadores o indicadores de estado.
2. **Botones tipo perilla (knob)**: círculos con borde cromado/gradiente metálico, sutil sombra interior, para CTAs o controles de navegación.
3. **Líneas de scan / textura CRT**: overlay muy sutil (opacidad 3-5%) de líneas horizontales sobre secciones oscuras.
4. **Glow / resplandor neón**: `box-shadow` y `text-shadow` con el color del acento (ej. `text-shadow: 0 0 8px #ff2e88, 0 0 16px #ff2e88`) en títulos y bordes interactivos.
5. **Kanjis/caracteres decorativos**: elementos gráficos de fondo muy sutiles (opacidad baja, blur) para reforzar la atmósfera de callejón japonés, sin afectar legibilidad.
6. **Marcos metálicos/cromados**: bordes con gradiente gris-plata simulando el chasis de un equipo de audio, usados en contenedores de secciones clave.

---

## Animación e interacción

- Glow pulsante sutil en CTAs principales (loop lento, 2-3s)
- Hover en botones tipo "encendido" — el elemento se ilumina como si encendiera un VFD real
- Transiciones de sección con efecto de "barrido" tipo scanline
- Evitar saturar con movimiento; el efecto debe sentirse "premium", no caótico

---

## Referencias / sitios de inspiración para seguir explorando

- **Awwwards** — awwwards.com (tags: cyberpunk, retro, neon, y2k)
- **Land-book** — land-book.com (filtrar por "dark" + "retro")
- **Lapa Ninja** — lapa.ninja (categoría retro/futurista)
- **SiteInspire** — siteinspire.com (filtrar "dark", "experimental")
- **Godly** — godly.website (sitios con animaciones tipo HUD)
- **Dribbble** — buscar "Y2K UI", "retro stereo interface", "neon dashboard"
- **Pinterest** — board "Y2K website design inspiration"

---

## Notas técnicas para implementación

- Priorizar `prefers-reduced-motion` para usuarios sensibles a animaciones
- Cuidar contraste de texto sobre fondos oscuros (WCAG AA mínimo) a pesar de la estética neón
- Optimizar efectos de glow con CSS (`filter: drop-shadow`) en vez de imágenes pesadas
- Considerar modo "low glow" opcional para mejor rendimiento en dispositivos modestos

---

## Próximos pasos sugeridos

1. Definir estructura de páginas/secciones del sitio
2. Crear wireframe de la página principal (hero + 2-3 secciones clave)
3. Prototipar en HTML/CSS los elementos de UI clave (display VFD, botón-perilla, glow)
4. Iterar paleta y tipografía con contenido real
