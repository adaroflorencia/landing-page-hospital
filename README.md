# Landing Page - TP Bootstrap

## Descripción

Este proyecto consiste en el desarrollo de una landing page utilizando Bootstrap, aplicando el sistema de grillas y componentes del framework para lograr un diseño responsive y profesional.

La landing page fue desarrollada para presentar una capacitación en Desarrollo de Software Hospitalario.
 
El tema fue elegido por su relevancia en el contexto actual de digitalización del sector salud, donde la necesidad de desarrolladores con conocimiento específico en sistemas hospitalarios es creciente.

## Tecnologías utilizadas
 
- HTML5
- CSS3 (variables, media queries, flexbox, grid)
- Bootstrap 5.3 (via CDN)
- Bootstrap Icons 1.11
- Font Awesome 6.0
---

## Estructura del proyecto

```text
landing-hospital/
│
├── index.html
├── style.css
├── README.md
└── assets/
    └── img/
        ├── image.png         (logo)
        ├── hospital.webp     (fondo hero)
        └── capacitacion.jpg  (imagen sección programa)

```
## Componentes de Bootstrap implementados
 
| Componente | Uso en el proyecto |
|---|---|
| **Navbar** | Barra de navegación con colapso hamburguesa en mobile |
| **Grid System** | Estructura de columnas en todas las secciones |
| **Buttons** | Botones primarios y outline en hero y formulario |
| **Form** | Formulario con validación nativa de Bootstrap (`needs-validation`, `was-validated`) |
| **Modal** | Confirmación de inscripción al enviar el formulario correctamente |
| **Utilities** | Clases de espaciado, tipografía, flexbox y display |

## Diseño responsive

El sitio está adaptado para tres rangos de pantalla:

- Desktop (≥ 992px)
- Tablet (768px — 991px)
- Mobile (< 768px)

La responsividad se logró combinando:
- **Clases de Bootstrap:** `col-md-6`, `col-lg-3`, `navbar-expand-lg`, `py-3 py-lg-0`
- **Media queries propias** en `style.css` para ajustes finos no cubiertos por Bootstrap

## Personalización de estilos

Se definió una paleta de colores personalizada mediante variables CSS para mantener coherencia visual:
 
```css
:root {
  --bg:       #007979; 
  --accent:   #fff;
  --bg-hover: #018f8f;
  --bg-green: #007979d6;
}
```

## Cómo ejecutar el proyecto

1. Descargar o clonar el repositorio.
2. Abrir el archivo `index.html` en cualquier navegador web.
3. Verificar que la imagen utilizada se encuentre en la misma carpeta que el archivo HTML.

## Autor

Florencia Adaro

## Fecha

Junio 2026

