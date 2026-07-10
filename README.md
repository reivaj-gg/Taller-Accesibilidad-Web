# Taller Práctico: Accesibilidad Web y Shift-Left Testing

Bienvenido al repositorio del taller práctico de Accesibilidad Web. Este proyecto está diseñado para enseñar a los estudiantes cómo auditar, identificar y corregir errores de accesibilidad en una aplicación web, integrando estas pruebas directamente en el flujo de desarrollo continuo (Shift-Left Testing).

## 🎯 ¿De qué trata la práctica?
La accesibilidad web (a11y) no es un paso final en el ciclo de desarrollo, sino un requisito continuo. En esta práctica, los estudiantes tomarán una Landing Page simulada ("HopeConnect") que contiene errores intencionales de accesibilidad (WCAG 2.2 AA) y aplicarán herramientas profesionales para llevar el puntaje de 5.5/10 a 10/10.

## 🛠️ ¿En qué consiste el taller?
El taller se divide en 4 fases metodológicas:
1. **Fase 1: Diseño Visual (Figma + Stark)** - Auditoría de contraste y simulación de daltonismo.
2. **Fase 2: Desarrollo Linter (axe Linter)** - Corrección de HTML semántico en el editor (VS Code).
3. **Fase 3: Pruebas Visuales (WAVE)** - Corrección de estilos CSS en el navegador.
4. **Fase 4: Integración Continua (pa11y)** - Automatización de pruebas en terminal simulando un entorno CI/CD.

## 📚 Recursos a utilizar
- Carpeta `01-inicio/`: Contiene el código fuente inicial (con errores).
- Archivo `diseno_hopeconnect.fig`: Diseño original para auditar en Figma.
- Carpeta `docs/`: Contiene la Guía del Estudiante paso a paso.

## 📋 Prerrequisitos
Para completar este taller, necesitas tener instalado:
- **Visual Studio Code** (con las extensiones *axe Accessibility Linter* y *Live Server*).
- **Google Chrome** (con la extensión *WAVE Evaluation Tool*).
- **Node.js** (para ejecutar comandos de consola como `npx`).
- Cuenta gratuita en **Figma** (con el plugin *Stark*).

## ✅ Resultados y Evidencias Esperadas
Al finalizar, el estudiante deberá haber solucionado todos los problemas y subir un archivo `.zip` al aula virtual con su código modificado y las siguientes **5 capturas de pantalla**:
1. `stark_contraste.png`: Validación de contraste en Figma.
2. `wave_antes.png`: Panel de errores iniciales en WAVE.
3. `vscode_limpio.png`: VS Code sin alertas rojas de axe Linter.
4. `wave_despues.png`: Panel de WAVE mostrando 0 errores.
5. `pa11y_terminal.png`: Terminal mostrando `✔ 0 errors found`.
