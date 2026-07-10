# Guía Práctica del Estudiante
**Taller: Accesibilidad Web y Shift-Left Testing**

Bienvenido a la práctica. En esta guía encontrarás el paso a paso para corregir los errores de accesibilidad de la página de "HopeConnect". Tu objetivo es llevar el sitio de un puntaje de 5.5 a un sitio 100% accesible (0 errores).

## 🛠️ Entorno de Trabajo y Requisitos Previos

Antes de empezar, debemos preparar nuestras herramientas. Sigue estos pasos al pie de la letra:

### 1. Descarga y Organización de Archivos
1. Descarga el archivo `.zip` que te entregó el profesor y descomprímelo.
2. Dentro encontrarás la carpeta `01-inicio/` (que contiene el código con errores) y un archivo `diseno_hopeconnect.fig`.

### 2. Configuración de Figma
1. Ingresa a [figma.com](https://www.figma.com) e inicia sesión (o créate una cuenta gratuita).
2. En tu pantalla de inicio ("Drafts" o "Recents"), simplemente **arrastra y suelta** el archivo `diseno_hopeconnect.fig` para importarlo.
3. Ábrelo haciendo doble clic.

### 3. Configuración del Editor (VS Code)
1. Abre **Visual Studio Code**.
2. Ve a **Archivo > Abrir Carpeta** (File > Open Folder) y selecciona **únicamente** la carpeta `01-inicio/`. *(No abras la carpeta raíz superior, esto es clave para que el servidor local funcione bien).*
3. En la barra lateral izquierda, haz clic en el icono de **Extensiones** (o presiona `Ctrl+Shift+X`).
4. Busca e instala estas dos extensiones:
   - **axe Accessibility Linter** (De Deque Systems).
   - **Live Server** (De Ritwick Dey).

### 4. Configuración del Navegador (Google Chrome)
1. Abre Google Chrome.
2. Ve a la Chrome Web Store y busca **WAVE Evaluation Tool**.
3. Haz clic en "Añadir a Chrome" e instala la extensión. Te aparecerá un icono de una "W" en tu barra de extensiones.

> [!NOTE]
> ¡Tu entorno está listo! Ahora sí, manos a la obra.

---

## 🎨 Fase 1: Diseño Visual y Empatía (Figma + Stark)

El primer filtro de accesibilidad ocurre antes de programar. Vamos a auditar el diseño:

1. En Figma, abre el diseño `diseno_hopeconnect.fig`.
2. Ve a **Plugins**, busca **Stark** y ejecútalo.
3. Selecciona el botón debajo de las tarjetas de programas que dice *"Learn Our Project →"*.
4. En Stark, abre **Contrast Checker**. Verás que tiene un ratio de **1.4:1** (falla el estándar WCAG AA).
5. Abre el **Vision Simulator** de Stark y aplica el filtro **Deuteranopia**. Observa cómo el botón desaparece para un usuario con daltonismo.
6. Regresa al Contrast Checker y mueve el slider para cambiar los colores hasta que el ratio sea mayor a **4.5:1** (Te dará un check verde ✅).

> [!IMPORTANT]
> **Tu primera captura de evidencia:** Toma una captura de pantalla de Figma mostrando el botón arreglado y el panel de Stark con el check en verde (WCAG AA Pass). Guárdala como `stark_contraste.png`.

---

## 💻 Fase 2: Desarrollo y Editor (axe Linter)

¡Hora de programar! En VS Code, en el panel lateral izquierdo, **haz doble clic sobre el archivo `index.html`** para abrirlo. 
El editor (gracias a la extensión axe Linter) te guiará marcando los errores de accesibilidad semántica con subrayados amarillos o rojos. Vamos a corregirlos:

### Error 1: Atributo Lang faltante
- **El problema:** El lector de pantalla no sabe en qué idioma pronunciar la página.
- **La solución:** En la línea 11, cambia `<html lang="">` por `<html lang="en">`.
- **Verifica:** El subrayado en el editor desaparecerá.

### Error 2: Imágenes Inaccesibles
- **El problema:** Las imágenes no tienen el atributo `alt`. Un usuario ciego no sabrá qué hay en las fotos.
- **La solución:** Busca las etiquetas `<img>` que están subrayadas y agrega el atributo `alt="..."` al final de cada una, antes de cerrar la etiqueta `/>`:
  1. **Línea 56 (Hero):** Agrega `alt="Group of smiling African children looking at the camera in an educational setting"`
  2. **Línea 109 (Educación):** Agrega `alt="Laptop turned on on a desk with dark purple ambient lighting."`
  3. **Línea 118 (Salud):** Agrega `alt="Doctor in a white coat using a smartphone in his office."`
  4. **Línea 128 (Agua):** Agrega `alt="Stream of clean water flowing from a public tap in a rural area."`

### Error 3: Inputs de Formulario sin Label
- **El problema:** El placeholder desaparece al escribir. El usuario de lector de pantalla no sabrá qué campo está llenando.
- **La solución:** Agrega etiquetas `<label>` ocultas visualmente con la clase `sr-only` justo arriba de cada input/textarea:
  - Arriba de `<input type="text" id="name"...>` (Aprox. Línea 160): Escribe `<label for="name" class="sr-only">Full Name</label>`
  - Arriba de `<input type="email" id="email"...>`: Escribe `<label for="email" class="sr-only">Email address</label>`
  - Arriba de `<textarea id="message"...>`: Escribe `<label for="message" class="sr-only">Message</label>`

### Error 4: Enlaces Vacíos (Iconos de Redes Sociales)
- **El problema:** En el footer (Línea 191), el enlace de la red social X solo contiene un SVG. El lector de pantalla dirá "enlace" pero no dirá a dónde va.
- **La solución:** Añade el atributo ARIA para darle un texto descriptivo oculto. Modifica la etiqueta `<a>` para que quede así:
  `<a href="#" class="social-link" aria-label="Follow us on X">`

### Error 5: Botón Falso (Div como Botón)
- **El problema:** En la línea 175, el botón de enviar es un `<div class="btn">`. El teclado no puede llegar a él pulsando `Tab` y no se activa con Enter.
- **La solución:** Cambia la etiqueta de apertura y cierre para que sea un botón real. Reemplázalo por:
  `<button type="submit" class="btn btn--submit">` y cierra con `</button>`.

> [!IMPORTANT]
> **Tu segunda captura de evidencia:** Toma una captura de pantalla a tu VS Code con el archivo `index.html` abierto, mostrando el HTML completamente limpio (sin líneas rojas/amarillas del linter). Guárdala como `vscode_limpio.png`.

---

## 🌊 Fase 3: Pruebas Visuales (WAVE)

Aún tenemos errores de diseño (CSS) que el Linter HTML no puede atrapar. Primero, veamos cómo se ve la página:
1. En VS Code, haz clic derecho sobre el archivo `index.html` en el explorador de archivos.
2. Selecciona **"Open with Live Server"**. Esto abrirá la página en tu navegador (Chrome).
3. Haz clic en el icono de la extensión **WAVE** en Chrome para auditar la página visualmente.

> [!IMPORTANT]
> **Tu tercera captura de evidencia:** Toma una captura de pantalla a la evaluación de WAVE (debe mostrar el panel lateral indicando 6 "Errors" de Contraste). Guárdala como `wave_antes.png`.

### Error 6: Los 6 Errores de Contraste en CSS
WAVE te marcará 6 errores reales de contraste. Vamos a solucionarlos modificando el archivo de estilos:
1. Regresa a VS Code y abre el archivo **`style.css`**.
2. **Botón fantasma (1 error):** Busca la clase `.btn--ghost` (Línea 86). Modifícala para usar un color oscuro que contraste bien:
   ```css
   .btn--ghost {
       background: #c4b5fd;
       color: #2d1b69;
       border: 2px solid #2d1b69;
   }
   ```
3. **Etiquetas de estadísticas (4 errores):** Busca la clase `.stats__label` (Línea 273). El gris actual no contrasta. Cámbialo a:
   ```css
   color: #495057;
   ```
4. **Etiqueta de sección (1 error):** Busca la clase `.section__tag` (Línea 284). Usa una variable más oscura:
   ```css
   color: var(--purple-deep);
   ```

### Toque Final: Soporte para los Labels Ocultos
En el paso 3 de la Fase 2 agregamos `<label class="sr-only">`. Necesitamos que esa clase exista en CSS para que oculte el texto visualmente pero lo mantenga para los lectores de pantalla.
Ve al final de todo el archivo `style.css` y pega esta regla utilitaria estándar:
```css
.sr-only {
    position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0, 0, 0, 0); white-space: nowrap; border: 0;
}
```

### 🤝 Peer Review
1. Ve a tu navegador y **vuelve a correr WAVE**. ¡Deberías tener **0 Errores** en el panel resumen!
2. Haz clic en el primer campo del formulario ("Full Name") y presiona la tecla `Tab`. ¡Verás cómo puedes navegar por los inputs y el botón usando solo el teclado!
3. **Pide a tu compañero de lado que audite tu página**. Comparen resultados.

> [!IMPORTANT]
> **Tu cuarta captura de evidencia:** Toma una captura de pantalla de WAVE confirmando que hay "0 Errors". Guárdala como `wave_despues.png`.

---

## 🤖 Fase 4: Integración Continua (pa11y)

Finalmente, probemos la herramienta de automatización que usaríamos en un entorno corporativo (CI/CD).
1. Abre una nueva terminal en VS Code (`Ctrl + ñ` o `Terminal > New Terminal`).
2. Asegúrate de que tu Live Server siga corriendo.
3. Ejecuta el siguiente comando (ajusta el puerto 5500 si tu Live Server abrió uno diferente):
   ```bash
   npx pa11y http://127.0.0.1:5500/index.html
   ```
4. La terminal escaneará la página como un robot. Al no encontrar errores semánticos ni de contraste, arrojará un resultado exitoso.

> [!IMPORTANT]
> **Tu quinta captura de evidencia:** Toma una captura de pantalla a tu terminal mostrando el mensaje `✔ 0 errors found`. Guárdala como `pa11y_terminal.png`.

¡Felicidades! Has completado el ciclo de accesibilidad Shift-Left. Empaqueta tu carpeta `01-inicio` finalizada y tus 5 capturas en un archivo `.zip` y súbelo al aula virtual.
