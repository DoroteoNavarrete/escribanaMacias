# PLAN DE ACCIÓN — Estudio Notarial · Escribana Macías

---

## Prompt de contexto (para el agente)

Eres un desarrollador frontend experto en diseño web minimalista y responsive.
Tu tarea es construir desde cero una **web demo profesional** para el cliente
**Estudio Notarial - Escribana Macías**, siguiendo fielmente la estructura,
el estilo de código y el comportamiento responsive de los proyectos de referencia
ubicados en `Ejemplos/escribanaScrollini/` y `Ejemplos/estudioNotariadoModelo/`.

**Stack:** HTML5 · CSS3 (custom properties, BEM) · JavaScript vanilla.
**Colores:** Azul fuerte (principal) · Gris (secundario) · Blanco.
**Estructura de salida:** `escribanaMacias/index.html`, `escribanaMacias/css/styles.css`,
`escribanaMacias/js/main.js`.

El logo se genera mediante texto/SVG inline (no hay imagen de cliente aún).
No se usa ningún framework CSS ni JS externo, salvo **Lucide Icons** (CDN)
y **Google Fonts Inter** (CDN), igual que en los ejemplos.

---

## Fases de desarrollo

### Fase 1 — Estructura del proyecto
- Crear la carpeta `escribanaMacias/` con subcarpetas `css/`, `js/` e `img/`.
- Crear el archivo `index.html` con el scaffold base: `<!DOCTYPE html>`, meta tags SEO,
  Open Graph, viewport, enlaces a fuente Inter (Google Fonts),
  enlace a `css/styles.css` y `js/main.js`.
- Definir las secciones vacías: `#navbar`, `#inicio`, `#servicios`, `#nosotros`,
  `#resenas`, `#contacto`, `footer`.

---

### Fase 2 — CSS: variables, reset y utilidades
- Definir paleta de colores en `:root`:
  - `--primary` → azul fuerte (`#1A3A6B`)
  - `--primary-hover` → azul oscuro
  - `--gray` / `--light-gray` → grises
  - `--white`, `--border`, sombras, radios, transición, fuente
- Reset box-sizing, márgenes, paddings.
- Clase `.container` (max-width 1160px, centrado, padding lateral).
- Clase `.section` (padding-block 5rem).
- Sistema de botones: `.btn`, `.btn--primary`, `.btn--white`, `.btn--ghost`, `.btn--lg`.
- Animación `.fade-in` / `.fade-in.visible` (IntersectionObserver en JS).
- Headers de sección: `.section__tag`, `.section__title`, `.section__subtitle`.

---

### Fase 3 — Navbar
- Logo a la izquierda: texto SVG inline con las iniciales "EM" y el nombre del estudio,
  sin imagen externa.
- Links de navegación a la derecha: Inicio · Servicios · Nosotros · Reseñas · Contacto.
- Botón CTA "WhatsApp" con ícono SVG inline (igual que en Scrollini).
- Hamburger de 3 líneas para móvil con animación y apertura de menú overlay responsive.
- Estado `.scrolled` al hacer scroll (sombra, fondo sólido).

---

### Fase 4 — Hero / Inicio
- Badge superior: `Estudio Notarial · Uruguay`.
- Título: `Estudio Notarial` / `Escribana Macías`.
- Slogan inventado: *"Su seguridad jurídica, nuestra responsabilidad."*
- Párrafo de apoyo: frase breve sobre profesionalismo y confianza.
- Dos botones: **Contáctenos** (`#contacto`) y **Nuestros Servicios** (`#servicios`).
- Columna derecha: imagen placeholder (frame estilizado con degradado o ícono SVG
  representativo de escribanía — sello notarial).
- Fondo: azul fuerte con texto blanco, igual al patrón hero de los ejemplos.

---

### Fase 5 — Servicios
- Tag: "Lo que hacemos" · Título: "Nuestros Servicios".
- Grid de tarjetas (3 columnas desktop → 2 tablet → 1 mobile) con ícono Lucide,
  título y descripción breve. Servicios a incluir:
  1. Compraventa de Inmuebles
  2. Poderes Notariales
  3. Sucesiones y Herencias
  4. Certificaciones y Autenticaciones
  5. Arrendamientos
  6. Constitución de Sociedades
  7. Ejecuciones Hipotecarias
  8. Prescripción Adquisitiva
  9. Asesoramiento en Contratos
  10. Préstamos Hipotecarios

---

### Fase 6 — Nosotros
- Layout dos columnas: texto izquierda · badge derecha.
- Párrafos inventados sobre el estudio (trayectoria, valores, enfoque).
- 3 bloques de valores con ícono Lucide:
  - Seguridad Jurídica · Experiencia · Atención Personalizada.
- Badge de calificación Google 5.0 estrellas (igual al ejemplo Scrollini).

---

### Fase 7 — Reseñas (carrusel)
- Sección con rating 5.0 Google en el header.
- Carrusel responsive con las siguientes reseñas **reales** (del contexto):
  - Julio Bosch — "Excelente. Muy profesional." — 7 años
  - Sofía — "¡Excelente!!!" — 6 años
  - Betti Macías — reseña positiva.
- Más **reseñas inventadas** positivas (min. 8 en total) para enriquecer el carrusel.
- Controles prev/next, counter de posición.
- Autoplay con pausa al hacer hover.
- En mobile: 1 tarjeta visible; en tablet: 2; en desktop: 3.

---

### Fase 8 — Contacto
- Header: "Hablemos" · "Contacto".
- Tarjetas de acción rápida (igual patrón que Scrollini):
  - **WhatsApp:** 099 158 953 → `https://wa.me/598099158953`
  - **Llamada:** 099 158 953 → `tel:+598099158953`
  - **Email:** ícono + link genérico (placeholder)
  - **Instagram:** ícono + link genérico (placeholder)
  - **Facebook:** ícono + link genérico (placeholder)
- Bloque de horarios con tabla días/horas:
  | Día | Horario |
  |-----|---------|
  | Lunes | 10:00 – 18:00 |
  | Martes | Cerrado |
  | Miércoles | 10:00 – 18:00 |
  | Jueves | Cerrado |
  | Viernes | 10:00 – 18:00 |
  | Sábado | Cerrado |
  | Domingo | Cerrado |

---

### Fase 9 — Footer
- Columna izquierda: logo (mismo que navbar) + nombre + slogan.
- Columna derecha: listado de links de navegación a las secciones.
- Línea inferior: copyright + crédito desarrollador.

---

### Fase 10 — Botón flotante WhatsApp
- Botón circular fijo en la esquina **inferior izquierda** de la pantalla.
- Ícono SVG WhatsApp inline, color verde, con animación de pulso suave.
- Link a `https://wa.me/598099158953`.

---

### Fase 11 — JavaScript (main.js)
- Inicialización de Lucide Icons.
- Navbar: clase `.scrolled` al hacer scroll.
- Hamburger: open/close del menú mobile, cierre al click en link o fuera del menú.
- Smooth scroll (fallback para navegadores sin `scroll-behavior: smooth`).
- IntersectionObserver para activar `.fade-in.visible` en elementos al entrar al viewport.
- Carrusel de reseñas: navegación prev/next, cálculo responsive de cards visibles,
  autoplay con intervalo, pausa en hover, counter.

---

### Fase 12 — QA Responsive & Polish
- Verificar breakpoints: 1160px (desktop) · 768px (tablet) · 480px (mobile).
- Navbar hamburger abre bien en mobile, se cierra al seleccionar sección.
- Hero texto no se superpone, imagen se oculta o se apila correctamente.
- Grid de servicios apila correctamente.
- Carrusel de reseñas: 1 card en mobile sin desbordamiento de texto.
- Sección contacto: tarjetas en columna en mobile.
- Footer: apila columnas en mobile.
- Botón flotante WPP visible y sin superposición con footer.
- Ajuste final de spacings, tipografías y microdetalles visuales.
