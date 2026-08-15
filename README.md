# Ejercicios de Maquetado — Portafolio HTML5 + CSS3

Ejercicio práctico de maquetación web desarrollado para el curso **Tecnología en Desarrollo de
Software (IV Semestre)**, sesión "Programación Web — HTML5, CSS3 y Responsive Design".

Portafolio personal maquetado con HTML5 semántico y CSS3 puro (sin frameworks), con layout
adaptable a móvil, tablet y escritorio.

## Contenido de la página

- **Header**: nombre y rol profesional.
- **Nav**: enlaces internos a las secciones (Sobre mí, Proyectos, Contacto).
- **Main**:
  - `#sobre-mi`: breve presentación.
  - `#proyectos`: rejilla de 3 tarjetas de proyecto, cada una enlazada a su repositorio en GitHub.
  - `#contacto`: correo de contacto.
- **Footer**: derechos de autor y enlaces de referencia.

## Tecnologías

- HTML5 semántico (`header`, `nav`, `main`, `section`, `article`, `footer`).
- CSS3: Box Model, variables CSS (`:root`), Flexbox, CSS Grid y Media Queries.
- Sin frameworks, sin librerías externas ni CDNs.

## Estructura del proyecto

```
├── index.html          # Estructura semántica de la página
├── CSS/
│   └── Style.css        # Estilos, paleta de color y responsive
├── images/               # Recursos gráficos
├── README.md
└── PROMPT.md             # Prompt de apoyo usado con IA (evidencia del proceso)
```

## Diseño responsive

El layout de la sección de proyectos (`.grid-proyectos`) usa **CSS Grid** con un enfoque
*desktop-first*, ajustado con Media Queries:

| Dispositivo | Ancho             | Columnas |
|-------------|--------------------|----------|
| Escritorio  | ≥ 1024px           | 3        |
| Tablet      | 768px – 1023px     | 2        |
| Móvil       | < 768px            | 1        |

La barra de navegación (`nav`) usa **Flexbox**, y se apila verticalmente en móvil.

## Cómo verlo

No requiere instalación ni servidor: basta con abrir `index.html` en cualquier navegador.

Para probar los distintos breakpoints, usar las DevTools del navegador
(`F12` → `Ctrl+Shift+M` para el modo responsive).

## Proceso de creación

Este ejercicio se desarrolló con apoyo de un asistente de IA (Claude Code) a partir del material
de la sesión de clase en PDF. El prompt utilizado como guía, junto con el razonamiento detrás de
las decisiones de maquetación, está documentado en [PROMPT.md](PROMPT.md).

## Autor

**David Cañón**
