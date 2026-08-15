# Prompt de apoyo utilizado (IA generativa)

Este archivo documenta el prompt utilizado como apoyo de un asistente de IA (Claude Code) para
la creación de este ejercicio de maquetación, como evidencia del proceso para el docente del
curso.

## Prompt utilizado

```
CONTEXTO
Aplicar los conceptos de HTML5 semántico, CSS3 y responsive design para maquetar una página web. se adiciona una guia en PDF del contenido visualizado y utilizado en clase

ROL
Actúa como Ingeniero de Software Senior / Software Engineer con experiencia en front end.
Tu enfoque debe ser practico y muy apegado al contenido disponible por el PDF.

OBJETIVO
El objetivo es Maqueta una estructura de página web con HTML5 y CSS3 que incluya unos elementos determinados

ACCIÓN / INSTRUCCIÓN
Realiza las siguientes acciones:
1. Etiquetas semánticas: header, nav, main, section, footer.
2. Layout con Flexbox o Grid: al menos 3 columnas en el contenido principal.
3. Estilos básicos: colores, tipografía, espaciado (padding, margin) y bordes.
4. Responsive: adaptación a móvil (1 columna), tablet (2 columnas) y escritorio (3 columnas) usando media queries.

Temática: libre (portfolio, tienda, blog, etc.).
Si necesitas tomar decisiones, explica brevemente el razonamiento y las alternativas relevantes.

CRITERIOS
La solución debe:
- legible y muy clara
- sencilla aplicando el método KISS

RESTRICCIONES
- Utiliza: HTML5 y CSS3.
- No utilices: algún framework o concepto fuera del alcance planteado, tampoco emojis cambialos por simbolos.
- No asumas: que es un programa elaborado.
- Respeta: el contenido del PDF y los conceptos planteados.

FORMATO / SALIDA
Entrega el resultado en este orden:
1. HTML5
2. CSS3

Si falta información crítica, pregunta y/o indícala antes de hacer suposiciones.
```

## Insumo adicional

Además del prompt anterior, se adjuntó como contexto el material de la sesión de clase
("2 - Programación Web - HTML5, CSS3 y Responsive Design.pdf") para que la solución generada
respetara exactamente la terminología, el patrón de Media Queries y la estructura de etiquetas
enseñada por el docente.

## Decisiones tomadas por la IA (resumen)

- **CSS Grid** para la rejilla de proyectos (3 → 2 → 1 columnas): el material de clase señala
  Grid como la herramienta recomendada para la estructura macro / layouts tipo tablero.
- **Flexbox** únicamente en la barra de navegación (`nav`): el material de clase la señala como
  ideal para alinear elementos en una sola dimensión, como los navbars.
- **Media Queries "desktop-first"**: estilos base para escritorio (≥1024px) y luego
  `@media (max-width: 1023px)` para tablet y `@media (max-width: 767px)` para móvil, replicando
  el mismo patrón mostrado en el material de la sesión.
- Sin frameworks ni CDNs externos; tipografía con la pila de fuentes del sistema operativo.
- Sin emojis: los separadores del pie de página usan el símbolo `|`.

El contenido final (nombre, biografía y proyectos) fue personalizado manualmente por el autor
sobre la base generada por la IA.
