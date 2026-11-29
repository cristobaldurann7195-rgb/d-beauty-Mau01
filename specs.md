# Especificaciones Técnicas y Funcionales (specs.md) — D-BEAUTY

> **Proyecto:** D-BEAUTY (*Lashes, brows & more*)  
> **Tipo:** Catálogo web estático con cotizador vía WhatsApp y administración *Markdown-First*  
> **Documentos relacionados:** [CONTEXT.md](CONTEXT.md) · [PRODUCT.md](PRODUCT.md) · [DESIGN.md](DESIGN.md) · [README.md](README.md)

---

## 1. Propósito y Usuarios

D-BEAUTY es una distribuidora de insumos, herramientas y mobiliario de belleza profesional. El catálogo web centraliza los productos en un solo lugar para agilizar pedidos con entrega rápida y cierre personalizado por WhatsApp.

- **Cliente B2B (Principal):** Dueñas de salones, estéticas, estudios de *lashes*/*brows*, técnicas en uñas y cosmetólogas que buscan surtido confiable, precios de mayoreo y envíos rápidos.
- **Cliente B2C (Secundario):** Consumidoras finales interesadas en productos de grado profesional a precio de menudeo.
- **Administrador:** Gestiona catálogo, precios, stock y datos de contacto editando únicamente archivos Markdown (`.md`) en `content/`.

---

## 2. Alcance

### Dentro del Alcance (In-Scope)
- Catálogo web responsivo (móvil y escritorio) con carga directa local (`index.html`) o mediante servidor estático.
- Compilación de archivos `.md` a datos estructurados mediante `build.py` (sin dependencias externas de Python).
- Filtrado por categoría, marca, disponibilidad y búsqueda por texto, además de ordenamiento.
- Modal de detalle/ficha técnica por producto.
- Carrito / cotizador lateral con selección de tipo de cliente (`Menudeo` vs `Mayoreo`), cálculo de subtotal y envío formateado a WhatsApp.
- Visibilidad de productos agotados con consulta bajo demanda por WhatsApp.

### Fuera del Alcance (Out-of-Scope)
- Pasarelas de pago en línea (Stripe, PayPal, cobros con tarjeta).
- Registro de usuarios, inicio de sesión o perfiles.
- Bases de datos externas (SQL/NoSQL) o panel administrativo web.

---

## 3. Arquitectura y Flujo de Datos (*Markdown-First*)

1. **Fuente de verdad (`content/`):**
   - `content/configuracion/general.md`: configuración general (WhatsApp, textos, políticas de envío, horarios, ubicación, avisos).
   - `content/productos/<categoria>/*.md`: fichas individuales de productos organizadas en 6 categorías: `lashing`, `brows`, `unas`, `cabello`, `mobiliario`, `skincare`.
2. **Compilación (`build.py`):**
   - Lee `content/configuracion/general.md` y todos los `.md` dentro de `content/productos/`.
   - Genera dos salidas sincronizadas en `data/`:
     - `data/catalog.json` (consumo por `fetch` en servidor).
     - `data/catalog.js` (expone `window.__CATALOG_DATA__` para funcionamiento offline / doble clic directo sobre `index.html`).
   - Soporta servidor local de pruebas con `python build.py --serve` en `http://localhost:8000`.
3. **Frontend (`index.html`, `styles.css`, `app.js`):**
   - Intenta leer `window.__CATALOG_DATA__`; si no está disponible, realiza `fetch('data/catalog.json')`.

---

## 4. Esquema de Producto (Frontmatter + Contenido)

Cada archivo `.md` en `content/productos/<categoria>/` debe seguir esta estructura:

```markdown
---
id: "LASH-001"
nombre: "Nombre del Producto"
categoria: "lashing"               # lashing | brows | unas | cabello | mobiliario | skincare
marca: "Marca"
precio_menudeo: 320
precio_mayoreo_sugerido: 260
piezas_minimo_mayoreo: 3
estatus: "disponible"              # disponible | agotado
imagen_url: "https://..."
destacado: true                    # true | false
---

### Descripción del Producto
Texto descriptivo del producto.

### Especificaciones
* **Etiqueta:** Valor
```

**Reglas de respaldo en compilación (`build.py`):**
- Si falta `categoria`, se infiere del nombre de la carpeta contenedora.
- Si falta `estatus`, toma `"disponible"`.
- Si falta `destacado`, toma `false`.

---

## 5. Requisitos Funcionales

### RF-01: Navegación, Búsqueda y Filtros
- Navegación por las 6 categorías principales más opción `Todas`.
- Búsqueda por texto libre sobre los productos del catálogo (con botón para limpiar búsqueda).
- Filtros combinables por **marca** y **disponibilidad/stock**.
- Selector de **ordenamiento** (por defecto `destacados`).
- Contador visible de resultados filtrados y acción para restablecer filtros cuando no haya coincidencias.

### RF-02: Tarjetas de Producto y Regla de Agotados
- Cada tarjeta muestra imagen (con *placeholder* SVG si falla o falta URL), marca, nombre, precio de menudeo e indicador de mayoreo/destacado.
- **Productos disponibles (`estatus: "disponible"`):** permiten agregar al cotizador y abrir la ficha técnica.
- **Productos agotados (`estatus: "agotado"`):** permanecen visibles en el catálogo con etiqueta clara de **"Agotado"**, deshabilitan la compra directa al menudeo y ofrecen acción directa para consultar disponibilidad o pedir bajo demanda vía WhatsApp.

### RF-03: Modal de Ficha Técnica
- Muestra información ampliada del producto, descripción, tabla de especificaciones y selector numérico de cantidad para agregar al cotizador.
- Debe poder cerrarse con botón dedicado y restaurar el foco adecuadamente.

### RF-04: Carrito / Cotizador y Envío a WhatsApp
- Cajón lateral (*drawer*) con listado de productos agregados, control de cantidades, eliminación de ítems y vaciado de carrito (con confirmación).
- Persistencia del carrito en `localStorage` del navegador.
- Selector de tipo de cliente: **Menudeo** vs **Dueña de Negocio (Mayoreo)**.
- Campos para **nombre** y **ciudad/ubicación** de envío.
- Cálculo en tiempo real de subtotal estimado.
- Generación automática de enlace `https://wa.me/...` con mensaje preformateado que incluye: lista de productos (cantidad, nombre, SKU/ID, precio), total estimado, tipo de cliente y datos de envío.

---

## 6. Requisitos No Funcionales (Diseño, Accesibilidad y Stack)

- **Stack:** HTML5, CSS3, Vanilla JavaScript y Python (librería estándar únicamente). Sin frameworks pesados ni dependencias externas en compilación.
- **Sistema de Diseño (`DESIGN.md`):**
  - Paleta: primario `#B25567` / `#7A2E3D`, fondo `#FAF5F5`, superficie `#FFFFFF`, acento dorado `#C5A059`, texto principal `#221B1C`, acción WhatsApp `#25D366`.
  - Tipografía: *Cormorant Garamond* (títulos/marca) y *Montserrat* (cuerpo/UI) con `tabular-nums` para precios y cifras.
  - Iconografía vectorial SVG consistente (sin emojis arbitrarios en controles de UI).
- **Accesibilidad (WCAG AA):**
  - Contraste mínimo de `4.5:1` en textos principales.
  - Áreas táctiles mínimas de `44x44px` para botones y controles móviles.
  - Atributos `alt` descriptivos en imágenes de productos y manejo correcto de foco en modales y *drawer*.
- **Responsividad:** Cuadrícula fluida (`minmax(270px, 1fr)`) de 1 a 4 columnas y *drawer* adaptado a pantalla completa en móvil / `440px` en escritorio.

---

## 7. Criterios de Aceptación

1. Al ejecutar `python build.py`, todos los archivos `.md` válidos en `content/` se compilan sin errores en `data/catalog.json` y `data/catalog.js`.
2. Abrir `index.html` directamente (sin servidor) carga el catálogo completo desde `data/catalog.js`.
3. Los filtros de categoría, marca, stock y búsqueda actualizan la cuadrícula y el contador de resultados correctamente.
4. Un producto con `estatus: "agotado"` se muestra marcado como agotado, no permite compra directa al menudeo y ofrece consulta por WhatsApp.
5. El cotizador conserva los artículos tras recargar la página, distingue entre `Menudeo` y `Mayoreo`, y genera una URL `wa.me` válida con el resumen completo del pedido.

---

## 8. Specs por Criterio de Evaluación (Parcial)

### Spec 1: Estructura y jerarquía de contenido (12%)

#### Qué cambia
- Organizar la estructura de `index.html` (y su renderizado asociado en `app.js`) con una jerarquía clara de encabezados (`h1` -> `h2` -> `h3`) sin saltar niveles.
- Incorporar secciones semánticas explícitas con `<h2>` en orden lógico:
  1. **Qué ofrece** (resumen de líneas de insumos y mobiliario desde `CONTEXT.md` / `general.md`).
  2. **Por qué elegirlo** (diferenciadores y propuesta de valor real desde `CONTEXT.md`).
  3. **Productos o servicios** (catálogo de productos con `<h2>` de sección antes de las tarjetas `<h3>`).
  4. **Contacto** (sección dedicada con datos de atención, horario, cobertura y WhatsApp desde `general.md`).
- Agregar un menú de navegación con enlaces internos (`href="#..."`) que lleven a cada una de estas secciones.
- Asegurar que en el cotizador y demás bloques no se salten niveles de encabezado (por ejemplo, evitar pasar de `<h2>` a `<h4>`).

#### Listo cuando
- Un solo `<h1>` que dice qué ofrece el negocio.
- Secciones con `<h2>` en orden lógico: qué ofrece, por qué elegirlo, productos o servicios, contacto.
- Subtítulos `<h3>` dentro de sus secciones, sin saltarse niveles.
- Etiquetas semánticas: `header`, `nav`, `main`, `section` y `footer`.
- El menú o los enlaces internos llevan a cada sección.
- El contenido sale de su inventario de productos o su lista de servicios y de su archivo de contexto, no es relleno.

---

### Spec 2: Llamado a la acción (8%)

#### Qué cambia
- Agregar un botón de llamado a la acción (CTA) principal en el Hero de `index.html` (visible sin hacer scroll tanto en laptop como en celular, manteniendo su texto visible en móvil).
- Usar un texto de acción explícito que indique qué ocurre al pulsarlo (por ejemplo, **"Pedir por WhatsApp"** o **"Cotizar por WhatsApp"**).
- Conectar el CTA principal (y su repetición al final de la página) con el enlace real de WhatsApp configurado en `content/configuracion/general.md` (o marcar `[PENDIENTE]` si el dato real aún no está definido).
- Repetir el mismo botón CTA principal al final de la página (sección de cierre / `#contacto` o `<footer>`) con texto y acción consistentes.

#### Listo cuando
- Un botón principal visible sin hacer scroll, en laptop y en celular.
- El texto del botón dice qué pasa al pulsarlo (por ejemplo, "Pedir por WhatsApp" en una tienda o "Agendar una cita" en un servicio), no "Haz clic aquí".
- Funciona: abre WhatsApp, llamada o correo reales, o el dato dice `[PENDIENTE]`.
- Se repite al final de la página.

---

### Spec 3: Diseño visual (15%)

#### Qué cambia
- Centralizar en `:root` ([styles.css](styles.css)) todas las variables de color (`--color-white`, `--color-card-out-bg`, `--color-img-bg`, `--color-hero-glow`, `--color-rose-750`, `--color-rose-800`, `--color-danger`, `--color-footer-text`, `--color-footer-muted`, `--color-footer-list`, `--color-footer-copy`) y reemplazar las 27 apariciones de colores hexadecimales sueltos fuera de `:root`, manteniendo coherencia total con la paleta rosa, blanco, negro y dorado de [CONTEXT.md](CONTEXT.md) y [DESIGN.md](DESIGN.md).
- Ajustar `--color-gray` a `#615659` para reforzar el contraste WCAG AA en textos secundarios sobre fondos claros.
- Confirmar que la jerarquía tipográfica (máximo 2 familias: *Cormorant Garamond* y *Montserrat*), el espaciado entre secciones, el contraste en textos/botones y la proporción consistente de imágenes (`object-fit: cover` + *placeholder* SVG) se mantengan en desktop y móvil.

#### Listo cuando
- Jerarquía visual: título, subtítulo y texto tienen tamaños distintos y lo importante se lee primero.
- Espacio en blanco: las secciones respiran, sin bloques pegados.
- Contraste: el texto se lee sobre su fondo, botones incluidos.
- No más de dos tipografías, y legibles.
- Colores en variables en `:root`, y coinciden con su archivo de contexto.
- Imágenes de calidad y proporción consistente, o marcadores claros.

---

### Spec 4: Responsivo (10%)

#### Qué cambia
- Asegurar en [styles.css](styles.css) un área táctil mínima de `44px` en todos los controles e interactivos (`.cat-pill`, `.clear-btn`, `.filter-select`, `.btn`, `.contact-email-link`, y en móvil `.btn-wa-header` y `.cart-trigger-btn`).
- Establecer `font-size: 1rem` (16px) en `.search-box input` y, en `@media (max-width: 640px)`, en `.filter-select` y `.form-input` para evitar zoom automático en iOS y facilitar la lectura sin hacer zoom.
- Agregar `overflow-x: clip` en `html` y optimizar la distribución en tableta (`~768px`) con `.footer-container` en `repeat(2, 1fr)` entre `641px` y `900px` y `1fr` en `<= 640px`.

#### Listo cuando
- Sin scroll horizontal en celular.
- El menú se usa en celular (visible o hamburguesa).
- El texto se lee sin hacer zoom.
- Columnas e imágenes se adaptan, sin cortes.
- Botones y enlaces fáciles de pulsar con el dedo.
- Se ve bien en una ventana de tableta (unos 768 px de ancho).

---

### Spec 5: SEO técnico básico (15%)

#### Qué cambia
- Actualizar `<title>` en `index.html` para incluir negocio, qué ofrece y ciudad en ~60 caracteres.
- Ajustar `<meta name="description">` en `index.html` a ~150 caracteres con llamado atractivo a entrar.
- Mantener `<html lang="es">` y verificar `alt` descriptivos en todas las imágenes (`index.html` y `app.js`).
- Agregar etiquetas Open Graph (`og:title`, `og:description`, `og:image`, `og:type`) en `<head>` de `index.html`.
- Crear `sitemap.xml` y `robots.txt` en la raíz del proyecto para que respondan en su ruta correspondiente.

#### Listo cuando
- `title` único y descriptivo: negocio, qué ofrece y ciudad, en unos 60 caracteres.
- `meta description` de unos 150 caracteres que invita a entrar.
- `html lang="es"`.
- Todas las imágenes con `alt` que describe lo que muestran.
- Etiquetas Open Graph: título, descripción e imagen.
- `sitemap.xml` y `robots.txt`, que abren en su dirección.

---

### Spec 6: Rendimiento y accesibilidad (8%)

#### Qué cambia
- Mover `<script src="data/catalog.js" defer></script>` del `<head>` al final de `<body>` junto a `<script src="app.js" defer></script>` en `index.html` para eliminar bloqueo de renderizado inicial en móvil.
- Cargar Google Fonts en `index.html` de forma no bloqueante (`rel="preload" as="style"` con respaldo `<noscript>`).
- Agregar dimensiones explícitas y `decoding="async"` en imágenes (`width="50" height="50"` en `assets/logo.jpg`, `width="400" height="328"` + `loading="lazy"` en tarjetas, `width="440" height="440"` en modal y `width="68" height="68"` + `loading="lazy"` en carrito en `app.js`) para evitar saltos de diseño (CLS) y ajustarlas al tamaño en que se muestran.
- Agregar enlace de salto `.skip-link` (*Saltar al contenido principal*) en `index.html` y `styles.css` apuntando a `<main id="contenido-principal">`, manteniendo contraste WCAG AA, foco visible y atributos ARIA.
- Mantener el proyecto libre de librerías o scripts sin uso (únicamente HTML5, CSS3, Vanilla JS y datos locales en `data/catalog.js`).

#### Listo cuando
- Rendimiento de 90 o más en celular
- Accesibilidad de 90 o más
- Imágenes ligeras y del tamaño en que se muestran
- Sin librerías ni scripts que no usan

---

### Spec 7: Catálogo Fuente de Verdad y Tarjetas Compactas

#### Qué cambia
- Reemplazar las 20 fichas en `content/productos/` usando únicamente los productos y datos de `cat_logo_de_productos_y_fuente_de_verdad_para_agy.md`, respetando los nombres exactos de categoría en `build.py` e `index.html`:
  - `Brows (Cejas)` (3 productos)
  - `Cabello y Cuidado Capilar` (3 productos)
  - `Lashing (Pestañas)` (4 productos)
  - `Mobiliario y Aparatología` (3 productos)
  - `Skincare Facial & Spa` (3 productos)
  - `Uñas & Manicura` (4 productos)
- Reemplazar imágenes externas anteriores por el marcador visual `[PENDIENTE - FOTO]` acompañado del nombre del producto en tarjetas, modal y cotizador (`app.js` y `styles.css`).
- Compactar y uniformar las tarjetas en `app.js` y `styles.css`: encabezado con categoría en color vino/guinda y código, título serif limitado a 2 líneas, descripción breve truncada a 3 líneas con elipsis (`...`), bloque de precio general de mercado (referencia aproximada en MXN) compacto y pie fijo con botón principal oscuro y botón cuadrado de ojo.
- Conservar los campos completos (`precio_mercado`, `descripcion`, `especificaciones_tecnicas`, `rendimiento_uso` y `duracion_efecto`) en el modelo de datos y mostrarlos íntegros dentro del modal de detalle (`openProductModal`), manteniendo el cotizador con referencia de mercado sin precios inventados.
- Retirar filtros de marcas y stock ficticios en `index.html` y `app.js`, manteniendo búsqueda por texto y ordenamiento por catálogo / alfabético.

#### Listo cuando
- Los 20 productos en display provienen exclusivamente de `cat_logo_de_productos_y_fuente_de_verdad_para_agy.md` con las 6 categorías y conteos exactos.
- Todas las tarjetas de una misma fila mantienen altura equilibrada, texto sin desbordamientos, descripción truncada y pie fijo.
- El modal de detalle muestra nombre, precio general del mercado (aprox.), descripción, especificaciones técnicas, rendimiento de uso y duración del efecto.
- Las imágenes muestran el marcador `[PENDIENTE - FOTO]` y el nombre del producto.

---

### Spec 8: Conexión de Fotos Reales del Catálogo (`fotos/`)

#### Qué cambia
- Conectar secuencialmente las 20 imágenes de `fotos/` (`01.jpeg` a `20.jpg`) con los 20 productos en `content/productos/` mediante rutas relativas `imagen_url: "fotos/..."`, manteniendo intactos nombre, precio de mercado, descripción, especificaciones técnicas, rendimiento de uso y duración del efecto.
- Recompilar `data/catalog.json` y `data/catalog.js` con `python build.py` para reflejar las 20 rutas de imagen reales en tarjetas, modal de detalle y cotizador.
- Asegurar en `styles.css` (`display: block; object-fit: cover; object-position: center;` en `.card-img` y `.modal-img`) que las fotos se muestren centradas, limpias y sin deformarse ni desbordarse de su contenedor.

#### Listo cuando
- Cada uno de los 20 productos en display muestra su fotografía correspondiente de `fotos/` (`01` a `20`) en tarjeta y modal de detalle.
- No se alteró ningún dato del catálogo ni se inventaron URLs externas.
- Las imágenes cargan centradas y sin deformación dentro de tarjetas compactas y uniformes.
