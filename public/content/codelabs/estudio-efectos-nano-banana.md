summary: Construye paso a paso "Nano Banana FX Studio", una aplicación web interactiva de efectos visuales y composición por capas utilizando Antigravity IDE y Nano Banana 3 integrado (sin API keys ni tarjeta de crédito).
id: estudio-efectos-nano-banana
categories: AI, Gemini, Web, Creative
tags: nano-banana-3, antigravity, gemini, free-tier, web
status: Published
authors: Maureen Barahona
Feedback Link: https://github.com/maureenbarahona/linkpage/issues

# Estudio de Efectos Visuales con Nano Banana 3 (Sin Créditos)

*Por Maureen Barahona*

## 1. Introducción: Nano Banana 3 dentro de Antigravity IDE
Duration: 0:04:00

En este codelab construirás desde cero **Nano Banana FX Studio**, una aplicación web interactiva de efectos visuales, comparación *Antes / Después* y composición por capas utilizando **Antigravity IDE** junto con **Nano Banana 3**, el modelo más avanzado y preciso de generación y edición de imágenes presentado en el [Blog oficial de Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/).

Lo mejor de este enfoque es que **Google Antigravity integra Nano Banana 3 de forma nativa** a través de su subagente de generación y edición de imágenes. Eso te permite crear activos visuales de producción y construir la aplicación web completa desde el mismo chat del agente **sin crear API Keys, sin vincular tarjeta de crédito y sin habilitar facturación en Google Cloud**.

### Qué construirás

* **Activos visuales de producción generados con Nano Banana 3 en Antigravity:**
  * **Recortes con fondo transparente nativo (PNG RGBA):** Stickers y productos aislados listos para insertar en la interfaz sin recorte manual.
  * **Control preciso de marca (HEX y tipografía):** Insignias y gráficos respetando códigos de color **HEX exactos** y fuentes tipográficas específicas.
  * **Edición dirigida multiturno:** Transformación selectiva de objetos y ambiente manteniendo intacto el producto principal.
  * **Descomposición en capas reutilizables:** Fondo limpio reconstruido + sujeto aislado para componer escenas interactivas.
* **Aplicación web interactiva Nano Banana FX Studio (React + Vite + TypeScript + Tailwind CSS):**
  * **Comparador Antes / Después:** Deslizador interactivo para auditar ediciones quirúrgicas de Nano Banana 3.
  * **Inspector de transparencia RGBA:** Prueba tus cutouts sobre fondo ajedrezado, claro, oscuro o cualquier color HEX.
  * **Compositor de capas y texto vivo:** Activa, mueve, escala y combina capas independientes, edita titulares en vivo y exporta a **PNG** o **SVG editable** directamente en el navegador (0 créditos).
  * **Laboratorio Canvas FX:** Aplica efectos de color HEX, neón y marcos editoriales sobre cualquier foto que subas localmente.

### Arquitectura y flujo de trabajo en Antigravity

```text
+-----------------------+   Prompts en Agent Chat   +------------------------------+   React + Vite + Assets   +---------------------------+
|    Antigravity IDE    | ------------------------> | Agente + Nano Banana 3       | ------------------------> |  Nano Banana FX Studio    |
|  (Sin API Keys / GCP) |   (Edición + Código)      | (PNG RGBA / HEX / Multiturno)|   (public/assets + UI)    | (Local / GitHub Pages)    |
+-----------------------+                           +------------------------------+                           +---------------------------+
```

### Tiempo estimado y requisitos previos

* **Duración total:** 47 minutos.
* **Antigravity IDE** instalado en tu equipo local e iniciado con tu cuenta de Google.
* **Node.js 20 LTS** (o superior), **npm** y **Git** instalados localmente.
* **Opcional (para publicar gratis en vivo):** Cuenta gratuita de **GitHub** (GitHub Pages).
* **No necesitas** tarjeta de crédito, cuenta de facturación de GCP ni llaves de API externas.

Positive : **Sin costos ni fricción:** Al trabajar con el agente y el subagente de **Nano Banana 3** directamente dentro de **Antigravity IDE**, nunca expones credenciales ni dependes de cuotas de facturación para probar tu estudio en el navegador.

---

## 2. Prepara tu espacio de trabajo en Antigravity IDE
Duration: 0:04:00

Comenzarás creando una carpeta limpia para tu proyecto y abriéndola en **Antigravity IDE** para que el agente pueda guardar tanto los activos generados con **Nano Banana 3** como el código fuente de la aplicación.

### Paso 2.1: Crear la carpeta del proyecto

Abre tu terminal local y crea el directorio `nano-banana-fx-studio`:

**En macOS / Linux (Bash):**

```bash
mkdir -p ~/nano-banana-fx-studio
cd ~/nano-banana-fx-studio
node -v
npm -v
```

**En Windows (PowerShell):**

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\nano-banana-fx-studio" | Out-Null
Set-Location "$HOME\nano-banana-fx-studio"
node -v
npm -v
```

Deberías ver tu versión de Node.js (`v20.x` o `v22.x`) y `npm`.

### Paso 2.2: Abrir el workspace en Antigravity IDE

1. Abre **Antigravity IDE**.
2. Selecciona **File -> Open Folder** y abre la carpeta `nano-banana-fx-studio` que acabas de crear.
3. Abre el panel **Agent Chat** en la barra lateral. Desde aquí orquestarás tanto la generación de imágenes con **Nano Banana 3** como la construcción y refinamiento del código web.

### Cómo trabajará el agente contigo en este taller

| Fase del taller | Qué hace el agente de Antigravity | Resultado en tu carpeta |
| :--- | :--- | :--- |
| **Sección 3 y 4** | Invoca su subagente de **Nano Banana 3** para generar y editar activos | Imágenes PNG (RGBA, HEX, multiturno y capas) en `public/assets/` |
| **Sección 5 y 6** | Construye **Nano Banana FX Studio** en React + Vite + TypeScript + Tailwind | App web interactiva ejecutándose en `http://localhost:5173/` |
| **Sección 7** | Prepara el flujo de despliegue estático en **GitHub Pages** | Sitio público HTTPS 100 % gratuito |

Positive : **Permisos del agente:** Durante las siguientes secciones, Antigravity te pedirá confirmación para crear archivos, invocar su herramienta de generación de imágenes o ejecutar comandos como `npm install`. Revisa cada acción y haz clic en **Allow / Submit** para avanzar.

---

## 3. Genera activos con transparencia RGBA y paleta HEX usando Nano Banana 3
Duration: 0:07:00

En esta sección probarás dos de las capacidades más valoradas de **Nano Banana 3** dentro de **Antigravity IDE**: la generación de **fondos transparentes nativos (RGBA)** listos para interfaces web y el **control exacto de colores HEX y tipografía de marca**.

### Paso 3.1: Generar el paquete inicial de activos en `public/assets/`

En el panel **Agent Chat** de Antigravity, pega exactamente el siguiente prompt y presiona `Enter`:

```text
Usa tu herramienta integrada de generación de imágenes (Nano Banana 3) para crear 3 activos visuales de alta calidad y guárdalos directamente en la carpeta `public/assets/` de este proyecto:

1. `public/assets/mascota-rgba.png` (proporción 1:1):
   Un sticker troquelado estilo ilustración 3D moderna y limpia de una pequeña banana espacial con casco de astronauta brillante y una estrella dorada flotando. Debe tener bordes súper nítidos y fondo completamente transparente (PNG RGBA), lista para usarse como ícono/sticker sobre cualquier color de interfaz.

2. `public/assets/producto-base.png` (proporción 16:9):
   Fotografía editorial de estudio de una bolsa kraft artesanal de café de especialidad llamada "CAFÉ COPÁN" junto a una taza de cerámica blanca humeante sobre una mesa de madera cálida. Iluminación natural lateral de mañana, granos de café tostado en primer plano y profundidad de campo suave.

3. `public/assets/badge-marca.png` (proporción 4:3):
   Insignia/póster minimalista de diseño moderno respetando esta paleta HEX exacta: fondo azul marino profundo #0F172A, tarjeta central #F8FAFC, acentos en naranja cobre #D96B38 y detalles geométricos en azul cobalto #2B4CFF. Texto exacto en español con tipografía Montserrat Bold: titular "NANO BANANA FX" y subtítulo en Roboto "Estudio creativo en vivo". Composición limpia y sin textos extra.

Al terminar, muéstrame la lista de archivos guardados en `public/assets/`.
```

### Paso 3.2: Inspeccionar los activos generados en el explorador

1. Espera a que el agente invoque el generador de imágenes y confirme la creación de los 3 archivos en `public/assets/`.
2. Haz clic en cada archivo en el panel izquierdo de **Antigravity IDE** para revisar:
   * Que `mascota-rgba.png` tenga silueta limpia y fondo transparente real.
   * Que `producto-base.png` muestre claramente `"CAFÉ COPÁN"` con sombras realistas.
   * Que `badge-marca.png` respete los colores `#0F172A`, `#D96B38`, `#2B4CFF` y la ortografía del titular.

Positive : **Iteración inmediata:** Si alguno de los 3 activos necesita un ajuste pequeño (por ejemplo, más contraste en el texto o un encuadre más centrado), pídele al agente que regenere únicamente ese archivo antes de pasar a la Sección 4.

---

## 4. Aplica edición dirigida multiturno y capas reutilizables
Duration: 0:07:00

Ahora pondrás a prueba la capacidad de **Nano Banana 3** para comprender objetos individuales dentro de una escena: realizarás **ediciones quirúrgicas** preservando intacto el sujeto principal, una **recoloración exacta por código HEX** y la separación de una escena en **capas reutilizables**.

### Paso 4.1: Edición quirúrgica y consistencia de producto

En el mismo **Agent Chat** de Antigravity, envía el siguiente prompt usando `public/assets/producto-base.png` como imagen de referencia:

```text
Toma `public/assets/producto-base.png` como imagen de referencia y edítala con tu herramienta de imágenes (Nano Banana 3) para guardar el resultado en `public/assets/producto-editado-neon.png` (proporción 16:9):

- Reemplaza únicamente la taza de cerámica blanca por un vaso térmico reutilizable color negro mate.
- Cambia el fondo por el ventanal de una cafetería moderna en una tarde lluviosa con luces cálidas desenfocadas (bokeh) y un sutil reflejo ámbar en los bordes.
- Mantén exactamente idéntica la bolsa kraft "CAFÉ COPÁN", su tipografía, textura, posición y la mesa de madera.
```

### Paso 4.2: Recoloración HEX exacta y separación en capas reutilizables

Ahora pide al agente que genere una variante de marca en color verde esmeralda y separe la escena del café en capas listas para el compositor interactivo:

```text
Usando las imágenes existentes en `public/assets/` como referencia, genera 3 archivos adicionales con Nano Banana 3:

1. `public/assets/badge-esmeralda.png` (referencia: `public/assets/badge-marca.png`):
   Cambia únicamente todos los acentos naranja cobre (#D96B38) por verde esmeralda exacto (#10B981). Conserva exactamente igual los demás colores (#0F172A, #F8FAFC, #2B4CFF), el texto "NANO BANANA FX" y la alineación.

2. `public/assets/fondo-limpio.png` (referencia: `public/assets/producto-base.png`):
   Genera únicamente la capa de fondo limpio de la mesa de madera cálida con iluminación natural de mañana y algunos granos de café dispersos, reconstruyendo por completo el espacio vacío donde estaba la bolsa y la taza (sin producto principal).

3. `public/assets/bolsa-cutout.png` (referencia: `public/assets/producto-base.png`, proporción 1:1):
   Aísla únicamente la bolsa kraft "CAFÉ COPÁN" con bordes perfectamente limpios sobre fondo completamente transparente (PNG RGBA), eliminando la taza, la mesa y el fondo.
```

Cuando termine, tendrás **7 activos visuales profesionales** en `public/assets/` listos para cobrar vida dentro de tu aplicación web:

```text
public/assets/
├── mascota-rgba.png          # Sticker 3D con fondo transparente RGBA
├── producto-base.png         # Escena original de estudio ("CAFÉ COPÁN")
├── producto-editado-neon.png # Edición quirúrgica multiturno (vaso mate + lluvia bokeh)
├── badge-marca.png           # Pieza de marca original (#D96B38)
├── badge-esmeralda.png       # Recoloración HEX exacta (#10B981)
├── fondo-limpio.png          # Capa de fondo reconstruida sin el producto
└── bolsa-cutout.png          # Capa de producto aislada en PNG RGBA
```

Positive : **Fórmula de consistencia en Antigravity:** Indicar siempre la ruta exacta del archivo de referencia + **qué cambiar** + **qué preservar sin alteraciones** permite aprovechar al máximo la precisión de edición de **Nano Banana 3**.

---

## 5. Construye "Nano Banana FX Studio" con el agente de Antigravity
Duration: 0:10:00

Con tus activos visuales listos en `public/assets/`, ahora le darás al agente autónomo de **Antigravity IDE** una especificación clara para construir **Nano Banana FX Studio**: una aplicación web interactiva, moderna y 100 % gratuita (sin API keys ni backend) donde cualquier usuario puede explorar, comparar, componer y exportar efectos visuales en tiempo real.

### Paso 5.1: Enviar el prompt maestro de generación de la aplicación

Pega el siguiente prompt completo en el **Agent Chat** de Antigravity y presiona `Enter`:

```text
Construye una aplicación web interactiva, moderna y responsiva llamada "Nano Banana FX Studio" dentro de esta carpeta usando React, Vite, TypeScript y Tailwind CSS, integrando todos los activos reales que generamos en `public/assets/`.

Estética y diseño:
- Tema oscuro de estudio creativo (#0B0F19 fondo principal, tarjetas #121826 con borde sutil rgba(148,163,184,0.2), acento primario cobre #D96B38, azul cobalto #2B4CFF y verde esmeralda #10B981).
- Encabezado con el logotipo/sticker `public/assets/mascota-rgba.png`, título "Nano Banana FX Studio", subtítulo "Creado con Antigravity IDE + Nano Banana 3 (100% sin créditos)" y navegación por 4 pestañas claras.

Funcionalidades obligatorias (100% en el navegador, sin API keys ni backend):
1. Pestaña "Antes / Después" (Comparador interactivo):
   - Permite alternar entre 2 casos precargados:
     a) "Edición Quirúrgica Multiturno" (`producto-base.png` vs `producto-editado-neon.png`).
     b) "Control Exacto de Color HEX" (`badge-marca.png` vs `badge-esmeralda.png`).
   - Incluye un deslizador fluido Antes/Después (compatible con mouse y táctil) con etiquetas flotantes "Antes" y "Después" y una tarjeta descriptiva explicando qué capacidad de Nano Banana 3 se aplicó.

2. Pestaña "Inspector RGBA" (Transparencia nativa):
   - Muestra `mascota-rgba.png` y `bolsa-cutout.png` (y permite subir cualquier PNG propio).
   - Permite cambiar el fondo del lienzo entre: patrón ajedrezado (checkerboard), oscuro (#0B0F19), blanco (#F8FAFC), cobre (#D96B38), esmeralda (#10B981) o cualquier color HEX elegido en un `<input type="color">` para comprobar bordes transparentes limpios.

3. Pestaña "Compositor de Capas y SVG" (Layer Decomposition + Texto Vivo):
   - Lienzo interactivo que carga como capas independientes `fondo-limpio.png`, `bolsa-cutout.png` y `mascota-rgba.png`.
   - Controles por capa: mostrar/ocultar (ojo), escala (slider 40%-150%), posición X/Y (sliders) y opacidad.
   - Capa de texto vivo editable: inputs para editar en tiempo real el Titular (ej. "CAFÉ COPÁN"), Subtítulo (ej. "COSECHA 2026"), color HEX del texto y fuente (Montserrat, Roboto, Playfair Display, monospace).
   - Botones "Descargar PNG compuesto" (renderizado en `<canvas>`) y "Exportar SVG con texto editable" (genera un archivo `.svg` autocontenido con las capas embebidas y elementos `<text>` reales editables en Figma/Illustrator).

4. Pestaña "Laboratorio FX Local" (Sube tu foto):
   - Permite arrastrar o subir cualquier foto local (o usar `producto-base.png`) y aplicar efectos visuales en tiempo real mediante `<canvas>`: Duotono HEX de marca, Viñeta Neón, Borde Sticker Troquelado y Contraste Editorial, con botón de descarga PNG en 1 clic.

5. Pie de página informativo:
   - Aviso claro sobre transparencia responsable indicando que las imágenes generadas y editadas con Nano Banana 3 incorporan marcas digitales SynthID y credenciales de contenido C2PA.

Al finalizar, asegúrate de instalar dependencias y verificar que `npm run build` compile sin errores de TypeScript.
```

### Paso 5.2: Aprobar acciones del agente

Durante la generación, Antigravity inicializará el proyecto React + Vite + TypeScript + Tailwind CSS, creará los componentes por pestaña en `src/` y ejecutará `npm install` y `npm run build`. Haz clic en **Allow / Submit** cuando solicite permiso para ejecutar comandos en terminal.

Negative : **Revisión de rutas de activos:** Si al terminar el agente coloca las imágenes en `public/assets/`, confirma que las referencias usen rutas relativas compatibles (`./assets/...` o `import.meta.env.BASE_URL + 'assets/...'`) para que funcionen tanto en local como al publicar en GitHub Pages.

---

## 6. Ejecuta, valida y refina tu estudio en vivo
Duration: 0:06:00

Antes de publicar tu aplicación, pruébala localmente en el navegador y realiza una iteración de refinamiento en vivo con el agente de **Antigravity**.

### Paso 6.1: Iniciar el servidor de desarrollo

En la terminal integrada de **Antigravity IDE**, ejecuta:

```bash
npm install
npm run dev
```

Deberías ver una salida similar a:

```text
  VITE v6.x.x  ready in ... ms
  ➜  Local:   http://localhost:5173/
```

Abre `http://localhost:5173/` en tu navegador.

### Paso 6.2: Validar las 4 pestañas interactivas

Comprueba cada escenario en vivo:

1. **Pestaña Antes / Después:** Desliza la barra central sobre *"Edición Quirúrgica Multiturno"* y verifica que la bolsa `"CAFÉ COPÁN"` permanezca exactamente alineada mientras cambian la taza y el fondo lluvioso. Cambia luego al caso *"Control Exacto de Color HEX"* y valida el cambio `#D96B38` -> `#10B981`.
2. **Pestaña Inspector RGBA:** Selecciona `mascota-rgba.png` y `bolsa-cutout.png`, y alterna entre el fondo ajedrezado y colores HEX personalizados para confirmar que no existen halos blancos alrededor de los bordes.
3. **Pestaña Compositor de Capas y SVG:** Mueve la mascota a una esquina, cambia el titular a `"EDICIÓN ESPECIAL 2026"`, haz clic en **Exportar SVG con texto editable** y abre el `.svg` descargado en una nueva pestaña del navegador (o en VS Code) para confirmar que tu texto aparece dentro de etiquetas `<text>` reales.
4. **Pestaña Laboratorio FX Local:** Sube una fotografía propia o usa la imagen de ejemplo, prueba el preset **Duotono HEX de marca** y descarga el PNG final.

### Paso 6.3: Refinar un detalle con Antigravity

Prueba el flujo iterativo pidiéndole una mejora rápida al agente en **Agent Chat**:

```text
Agrega un botón "Restaurar composición original" en la pestaña "Compositor de Capas y SVG" y verifica que las 4 pestañas se vean limpias en pantalla móvil (375px) sin desplazamiento horizontal. Luego confirma que `npm run build` pase sin errores.
```

Valida la compilación final:

```bash
npm run build
```

Deberías ver `✓ built in ...` generando la carpeta `dist/`. Detén el servidor local con `Ctrl+C` cuando termines las pruebas.

Positive : **100 % local y sin límites de cuota:** Todo el procesamiento de capas, filtros Canvas y exportación PNG/SVG ocurre en el navegador del visitante, por lo que puedes compartir tu estudio con cientos de personas sin pagar un centavo ni alcanzar límites de API.

---

## 7. Documenta con README y publica gratis en GitHub Pages
Duration: 0:06:00

Para compartir tu estudio con el mundo **sin tarjeta de crédito ni cuentas de facturación**, le pedirás al agente de **Antigravity** que genere un `README.md` profesional para `nano-banana-fx-studio` y configure correctamente el despliegue continuo gratuito en **GitHub Pages** con **GitHub Actions** (evitando errores comunes como pantallas en blanco `404` por rutas absolutas o subir la carpeta incorrecta).

### Paso 7.1: Generar el `README.md` y preparar GitHub Pages sin errores `404`

Abre **Agent Chat** en Antigravity y ejecuta el siguiente prompt (reemplazando `TU_USUARIO` por tu usuario real de GitHub):

```text
Prepara el repositorio `nano-banana-fx-studio` para publicarse 100% gratis en GitHub Pages mediante GitHub Actions, asegurando que la app cargue correctamente bajo la subruta `/nano-banana-fx-studio/` sin pantalla en blanco ni errores 404:

1. Genera un `README.md` completo y bien estructurado para `nano-banana-fx-studio` en español que incluya:
   - Descripción del proyecto creado con Antigravity IDE + Nano Banana 3 (sin API keys ni créditos).
   - Enlace a la demo en vivo: `https://TU_USUARIO.github.io/nano-banana-fx-studio/`.
   - Resumen de las 4 pestañas interactivas (Antes/Después, Inspector RGBA, Compositor de Capas y SVG, Laboratorio FX Local) y listado/vista previa de los activos generados en `public/assets/`.
   - Instrucciones rápidas de ejecución local (`npm install`, `npm run dev`, `npm run build`) y nota de transparencia sobre SynthID y C2PA.

2. Corrige todas las rutas para GitHub Pages (clave para evitar pantalla en blanco 404):
   - En `vite.config.ts`, configura explícitamente `base: './'` (o `base: '/nano-banana-fx-studio/'`).
   - Revisa `index.html` y todos los componentes en `src/` para asegurar que ninguna imagen, favicon, script o enlace empiece con `/` absoluto (como `/assets/...`); usa `${import.meta.env.BASE_URL}assets/...` o rutas relativas `./assets/...`.
   - Confirma que la navegación entre las 4 pestañas use estado local de React (sin `BrowserRouter` apuntando a `/`).

3. Crea `.github/workflows/deploy.yml` usando las acciones oficiales con estas reglas exactas:
   - Triggers: `push` en `main` y `workflow_dispatch` (para poder relanzarlo manualmente con un clic).
   - Permisos: `contents: read`, `pages: write`, `id-token: write`.
   - Pasos de build: `actions/checkout@v4`, `actions/setup-node@v4` (Node 20 con `cache: 'npm'`), `npm ci`, `npm run build`, crear `dist/.nojekyll` (`touch dist/.nojekyll`), `actions/configure-pages@v5` y subir EXCLUSIVAMENTE `path: ./dist` con `actions/upload-pages-artifact@v3` (nunca `.`).
   - Job de deploy usando `actions/deploy-pages@v4`.

4. Verificación obligatoria antes del commit:
   - Ejecuta `npm run build` y verifica el archivo generado `dist/index.html` para confirmar que las etiquetas `<script>` y `<link>` apunten a `./assets/...` (o `/nano-banana-fx-studio/assets/...`) y NO a `/assets/...` ni a `/src/main.tsx`.
   - Verifica que `.gitignore` excluya `node_modules`, `dist`, `.env` y configuraciones privadas locales.
   - Realiza el commit en Git listo para publicar.
```

Positive : **Verificación local del build compilado:** Antes de subir a GitHub, puedes ejecutar `npm run preview` en la terminal de Antigravity para comprobar que la versión compilada dentro de `dist/` carga todas las imágenes y estilos sin ningún error `404` en la consola (`F12`).

### Paso 7.2: Publicar el repositorio como Público y activar GitHub Pages

1. **Publicar como repositorio PÚBLICO (obligatorio en el plan gratuito):**
   * Abre la vista **Source Control** en la barra lateral de **Antigravity IDE** y haz clic en **Publish Branch**.
   * Cuando aparezca el selector de GitHub en la parte superior, elige explícitamente **Publish to GitHub public repository** (*repositorio público*) con el nombre `nano-banana-fx-studio`.
   * *¿Ya lo habías creado como privado?* En el plan gratuito de GitHub, **Settings -> Pages** solo funciona en repositorios **públicos**. Para cambiarlo, abre tu repositorio en GitHub -> **Settings -> General**, baja hasta **Danger Zone**, haz clic en **Change repository visibility** -> **Change to public** y confirma.
2. **Activar despliegue por GitHub Actions:**
   * Una vez que el repositorio es **público**, entra a **Settings -> Pages**.
   * En **Build and deployment -> Source**, selecciona **GitHub Actions** (no dejes *Deploy from a branch*, porque serviría el `index.html` raíz sin compilar y provocaría pantalla en blanco `404`).
3. **Ejecutar (o relanzar) y verificar el deploy:**
   * Abre la pestaña **Actions** en GitHub.
   * **Nota esperada en el primer push:** Es normal que la ejecución `#1` (disparada automáticamente al hacer *Publish Branch*) falle en `build` con `Get Pages site failed` (`HttpError: Not Found`) porque ocurrió antes de que cambiaras el repositorio a público y habilitaras **Source: GitHub Actions**.
   * Una vez completados los pasos 1 y 2, entra a esa ejecución `#1` y haz clic en **Re-run jobs -> Re-run all jobs** en la esquina superior derecha (o entra al workflow y pulsa **Run workflow**).
   * Espera ~1 minuto hasta ver la marca verde (`✓`) en los pasos `build` y `deploy` y abre tu URL pública `https://TU_USUARIO.github.io/nano-banana-fx-studio/` (recarga fuerte con `Ctrl+Shift+R` para limpiar caché).

Negative : **¿La página publicada aparece en blanco con error `404` en consola (`F12`)?** Revisa estas 3 causas frecuentes y pide a Antigravity corregirlas si aplica: (1) **Source** en *Settings -> Pages* quedó en *Deploy from a branch* en vez de **GitHub Actions**; (2) `actions/upload-pages-artifact` subió `path: '.'` en lugar de `path: './dist'`; o (3) `vite.config.ts` no tiene `base: './'` (o `base: '/nano-banana-fx-studio/'`), haciendo que `dist/index.html` busque `/assets/...` en la raíz del dominio. Tras corregirlo, haz *push* a `main` y recarga con `Ctrl+Shift+R`.

Negative : **Uso responsable y transparencia:** Conserva intactas las imágenes generadas por **Nano Banana 3** en `public/assets/` sin procesos innecesarios que destruyan sus credenciales **C2PA** y recuerda que todas las piezas creadas con el modelo llevan marca de agua digital **SynthID** verificable.

---

## 8. Limpieza y próximos pasos
Duration: 0:03:00

Si solo realizaste el proyecto como práctica local o temporal, puedes limpiar tu entorno en segundos:

### Paso 8.1: Limpieza opcional

1. Detén el servidor de desarrollo de Vite con `Ctrl+C` si sigue activo en la terminal de Antigravity.
2. Si publicaste en **GitHub Pages** y deseas retirarlo, ve a tu repositorio en GitHub -> **Settings -> Pages** -> haz clic en el menú de tres puntos (`...`) -> **Unpublish site**.
3. Si deseas eliminar la carpeta local de prueba:

```bash
cd ~
rm -rf ~/nano-banana-fx-studio
```

### Resumen y próximos pasos

En 47 minutos lograste construir y publicar un estudio creativo completo **sin tarjeta de crédito ni API Keys**:

* Utilizaste **Nano Banana 3** integrado de forma nativa en **Antigravity IDE** para generar stickers y recortes con **fondo transparente RGBA**, piezas de marca con **códigos HEX exactos y tipografía**, **ediciones quirúrgicas multiturno** y **capas reutilizables**.
* Orquestaste al agente de **Antigravity** para construir **Nano Banana FX Studio** en React + Vite + TypeScript + Tailwind CSS con comparador *Antes / Después*, inspector RGBA, compositor de capas con exportación **PNG / SVG editable** y laboratorio Canvas FX local.
* Configuraste despliegue continuo 100 % gratuito en **GitHub Pages** mediante **GitHub Actions**.

### Recursos oficiales recomendados

* [Anuncio oficial de Nano Banana 3 en el Blog de Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)
* [Google Antigravity](https://antigravity.google/)
* [Documentación de GitHub Pages](https://docs.github.com/pages)

Como siguiente paso, vuelve al **Agent Chat** de Antigravity y pídele generar un nuevo pack temático de activos (por ejemplo, para tu próximo *DevFest*, portafolio personal o marca de emprendimiento) y agrégalo automáticamente como una nueva galería seleccionable dentro de **Nano Banana FX Studio**.
