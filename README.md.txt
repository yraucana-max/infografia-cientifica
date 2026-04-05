```markdown
# Infografía Interactiva: UDL e Inclusión Digital

Una infografía web de tipo lista interactiva, construida exclusivamente con HTML semántico y CSS puro (Vanilla CSS), que sintetiza visualmente los pilares clave de la integración del Diseño Universal para el Aprendizaje (UDL) en la educación tecnológica inclusiva.

![HTML5](https://img.shields.io/badge/HTML5-Semantic-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Vanilla-1572B6?style=flat-square&logo=css3&logoColor=white)
![No JS](https://img.shields.io/badge/0%25_JavaScript-Strict_Policy-000000?style=flat-square)
![Mobile First](https://img.shields.io/badge/Design-Mobile_First-27AE60?style=flat-square)

---

## 📄 Fuente Científica

El contenido de esta infografía es una síntesis derivada del artículo de investigación:

> *"Making Computer Science Accessible through Universal Design for Learning in Inclusive Education"*
> **DOI:** [10.3991/ijep.v14i5.48811](https://doi.org/10.3991/ijep.v14i5.48811)

---

## 🧠 Metodología: Arquitectura de Prompts y Modelo RISEN

Este proyecto no fue generado mediante una simple instrucción única, sino a través de una **Arquitectura de Prompts** estructurada. Este enfoque divide el proceso creativo en módulos especializados que simulan el flujo de trabajo de un equipo de diseño y desarrollo.

Para orquestar cada módulo, se utilizó el framework **RISEN**, garantizando que las instrucciones entregadas al modelo de lenguaje tuvieran el máximo nivel de precisión, contexto y restricciones técnicas.

### Aplicación del Modelo RISEN en este Proyecto

El framework RISEN structuró los prompts de la siguiente manera:

*   **R - Role (Rol):**
    Se asignó un perfil tripartido experto: *Desarrollador Front-End Senior*, *Diseñador UI/UX* y *Especialista en Diseño de Información Gráfica Educativa*. Esto condicionó la salida técnica y estética del modelo.
*   **I - Instructions (Instrucciones):**
    La directriz principal fue transformar una lista secuencial de conceptos académicos extraídos del paper en una infografía de tipo "lista", reemplazando viñetas tradicionales por componentes interactivos.
*   **S - Steps (Pasos):**
    Se desglosó la generación en fases secuenciales estrictas:
    1. Estructura HTML semántica (dos columnas).
    2. Integración del efecto principal de rotación con `::before`.
    3. Integración del efecto secundario de la onda SVG en base64 con `::after`.
    4. Ritmo visual y diseño responsivo (Mobile First).
*   **E - End State (Estado Final / Ejemplos):**
    Se proporcionaron los datos exactos e inmutables: los 5 textos científicos sintetizados, la paleta de color exacta en formato HEX (`#2C3E50`, `#3498DB`, `#27AE60`), los emojis específicos para cada ítem y el texto literal del pie de página.
*   **N - Narrowing (Restricciones):**
    Se aplicaron fronteras rígidas al modelo: *Prohibido JavaScript*, *prohibido frameworks CSS*, *prohibido HTML no semántico*, *entrega en un único bloque de código HTML con CSS embebido en `<style>`*.

---

## ✨ Características Técnicas (Sin JavaScript)

La infografía logra interactividad avanzada únicamente mediante el motor de renderizado del navegador:

1.  **Semicírculo Rotatorio (`conic-gradient`):** Uso de `::before` con un degradado cónico de 180° que, al aplicar `:hover`, rota 180 grados para completar un círculo cromático sólido detrás del ícono.
2.  **Línea Ondulada Animada (SVG Base64):** Uso de `::after` en los títulos que decoficia un SVG en base64 y utiliza `background-position` animado para crear un efecto de onda en movimiento horizontal.
3.  **Barrido de Resaltado:** El bloque de texto usa un `::before` con `translateX(-105%)` que se desliza suavemente al hacer hover.
4.  **Entrada Escalonada:** Animación `@keyframes` nativa de CSS escalonada por `nth-child` para una aparición cinematográfica al cargar la página.
5.  **Accesibilidad:** Incluye `tabindex="0"` para navegación por teclado, etiquetas `aria-label` descriptivas y respeta `prefers-reduced-motion: reduce`.

---

## 🚀 Cómo usar

Dado que es un archivo HTML autocontenido sin dependencias externas (excepto las fuentes de Google Fonts):

1. Clona o descarga este repositorio.
2. Abre el archivo `index.html` en cualquier navegador moderno.
3. Pasa el cursor sobre cada elemento de la lista para interactuar con los efectos.

```bash
# Opcional: servir localmente si prefieres evitar restricciones de CORS de fuentes
python3 -m http.server 8000
```

---

## 📐 Especificaciones de Diseño

*   **Tipografía Principal:** DM Sans (Sans-serif limpia).
*   **Tipografía Display:** Playfair Display (Título principal).
*   **Paleta Cromática:**
    *   Azul Científico (Primario): `#2C3E50`
    *   Tecnología (Secundario): `#3498DB`
    *   Éxito/Crecimiento (Acento): `#27AE60`
*   **Enfoque:** Mobile First (Breakpoint único a `600px` para paso a layout horizontal).

---

## 📝 Créditos

*   **Síntesis y Diseño:** [Raucana Yasuri]
*   **Metodología de Generación IA:** Arquitectura de Prompts + Modelo RISEN
*   **Paper Original:** *Making Computer Science Accessible through Universal Design for Learning in Inclusive Education* (2024)
```