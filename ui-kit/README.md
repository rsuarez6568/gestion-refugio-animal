# UI Kit - Gestión de Refugio Animal

## Descripción

Biblioteca de componentes visuales desarrollada con
HTML5 y CSS3 para el sistema Gestión de Refugio Animal.

Su objetivo es mantener una apariencia uniforme
y facilitar la reutilización de estilos.

## Tecnologías utilizadas

- HTML5
- CSS3
- Flexbox
- CSS Grid
- Media Queries

## Componentes disponibles

### 1. Botones

- btn btn-primario: acciones principales.
- btn btn-secundario: acciones secundarias.
- btn btn-peligro: acciones de eliminación.

Los botones incluyen efectos hover y focus.

### 2. Formularios

- formulario: contenedor principal.
- form-grupo: separación entre campos.
- form-label: etiquetas.
- form-control: campos de texto y selección.

### 3. Tarjetas

- contenedor-tarjetas: distribución con CSS Grid.
- tarjeta: diseño general.
- tarjeta-contenido: contenido interno.
- tarjeta-titulo: nombre del animal.
- tarjeta-descripcion: información del animal.

### 4. Indicadores de prioridad

- badge badge-alta: prioridad alta.
- badge badge-media: prioridad media.
- badge badge-baja: prioridad baja.

## Diseño adaptable

El UI Kit utiliza Media Queries para adaptar
los componentes a diferentes pantallas:

- Escritorio: tres columnas de tarjetas.
- Tablet: dos columnas.
- Celular: una columna.

## Cómo utilizar los componentes

Agregar la hoja de estilos al archivo HTML:

<link rel="stylesheet" href="ui-kit/style.css">

Después, utilizar las clases CSS correspondientes.

Si el HTML está dentro de la carpeta ui-kit,
la ruta de la hoja de estilos será style.css.

## Archivos

- index.html: demostración de los componentes.
- style.css: biblioteca de estilos.
- README.md: guía de uso.

