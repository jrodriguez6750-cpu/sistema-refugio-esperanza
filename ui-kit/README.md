
# Design System - Refugio Esperanza

## 1. Descripción

El Design System de Refugio Esperanza es una biblioteca de componentes de interfaz de usuario desarrollada con HTML5 y CSS3.

Su finalidad es establecer una identidad visual uniforme y facilitar la reutilización de estilos en las páginas del sistema de rescate y adopción de animales.

## 2. Objetivo

Crear componentes visuales reutilizables que permitan mantener una interfaz organizada, accesible, adaptable y fácil de utilizar.

## 3. Estructura del proyecto

- `index.html`: página de demostración de los componentes.
- `style.css`: hoja de estilos con variables, selectores y componentes reutilizables.
- `README.md`: documentación y guía de uso.

## 4. Paleta de colores

| Nombre | Código | Uso |
|---|---|---|
| Primario | #256D5A | Encabezados y botones principales |
| Secundario | #E8A44A | Acciones secundarias |
| Éxito | #25845B | Mensajes positivos |
| Error | #C94747 | Alertas de error |
| Advertencia | #D99A24 | Avisos importantes |

## 5. Componentes disponibles

- Botones primarios, secundarios y de peligro.
- Campos de texto, listas desplegables y áreas de descripción.
- Tarjetas informativas de animales.
- Etiquetas de urgencia alta, media y baja.
- Alertas de éxito, error y advertencia.
- Estilos tipográficos para títulos, subtítulos y párrafos.

## 6. Guía básica de utilización

### Conectar la hoja de estilos

Agregar dentro de la sección `<head>` del documento HTML:

`<link rel="stylesheet" href="style.css">`

### Utilizar un botón principal

`<button class="btn btn-primario">Guardar</button>`

### Utilizar un botón secundario

`<button class="btn btn-secundario">Consultar</button>`

### Utilizar un botón de peligro

`<button class="btn btn-peligro">Eliminar</button>`

### Utilizar una etiqueta de urgencia

`<span class="insignia insignia-alta">Urgencia alta</span>`

## 7. Características técnicas

- Variables CSS declaradas en `:root`.
- Modelo de caja universal con `box-sizing: border-box`.
- Selectores de estado como `:hover`, `:focus-visible` y `:required`.
- Pseudoelementos para aplicar el modelo de caja.
- Sombras, bordes redondeados y transiciones.
- Diseño adaptable mediante media queries.
- Uso de etiquetas HTML semánticas y campos asociados a sus etiquetas.

## 8. Instrucciones para ejecutar

1. Abrir la carpeta `ui-kit` en Visual Studio Code.
2. Abrir el archivo `index.html`.
3. Ejecutarlo con la extensión Live Server.
4. Visualizar los componentes en el navegador.

## 9. Autoría

Proyecto académico: Actividad 5 - Desarrollo de una Librería de Componentes UI (Design System).

Sistema: Refugio Esperanza.
Tecnologías: HTML5 y CSS3.
