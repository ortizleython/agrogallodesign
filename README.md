# Agrogallo · Design system

Sistema de diseño de Agrogallo (moringa, flor de jamaica y hoja de neem, Daule, Guayas) para redes, web, empaque y punto de venta.

## Qué hay en este repositorio

| Ruta | Contenido |
| --- | --- |
| `tokens.json` / `tokens.css` | Tokens de color (tema claro y "Campo de noche"), espacio, radios y tipografía. `tokens.css` se genera desde `tokens.json`. |
| `components/bundle.css` | Estilos de los componentes (`ag-btn`, `ag-momento`, `ag-etiqueta`, `ag-ficha`, `ag-pieza`, `ag-cuidado`…). Solo usa valores de `tokens.css`. |
| `components/<Componente>/` | Guía de uso (`README.md`) y ejemplo (`preview.html`) de cada componente. |
| `api/` | Referencia generada de tokens, componentes y assets. No editar a mano. |
| `assets/Logos/` | Logo del cliente en PNG transparente. |
| `voz.md` | Voz, territorios, palabras vetadas y la regla de aprobación. |
| `index.html` | Vista de todos los componentes en una sola página, con botón para cambiar de tema. |

## Cómo usarlo en una página

```html
<link rel="stylesheet" href="tokens.css">
<link rel="stylesheet" href="components/bundle.css">
<body class="ag-root"> … </body>
```

Para el tema oscuro, pon `data-theme="dark"` en `<html>` o en el contenedor de la página.

## Guía de marca

Agrogallo vende moringa, flor de jamaica y hoja de neem, cultivadas y empacadas en Daule, Guayas, en bolsas de 100 g. La marca se presenta como "Salud y belleza 100% natural" y su trabajo es convertir la planta en costumbre: cada pieza muestra en qué momento del día entra. Este sistema sirve para todo lo que lleve su nombre: redes, web, empaque y punto de venta.

## Color

- El verde y el oro salen del logo. Son la marca: úsalos en bloques grandes y planos, nunca en degradado ni con transparencias.
- Fondo por defecto: `surface-100` (papel cálido). Para separar una sección, `surface-200`. Nunca blanco puro de fondo de página.
- Texto en `ink`; notas y pies en `ink-muted`; enlaces y verde pequeño en `verde-texto`. El `verde` como texto solo a partir de 24px.
- Sobre `verde`, texto en `on-verde`. Sobre `oro`, texto en `on-oro`. Nunca blanco sobre oro.
- Proporción de una pieza: papel la mayor parte, un bloque de `verde`, el `oro` como acento (un arco, un chip, un botón). Si el oro ocupa más que el verde, la pieza se ve de otra marca.
- `jamaica` y `neem` son colores de producto: solo marcan la franja de la etiqueta y el punto junto al nombre. No se usan como fondo de pieza.
- El tema "Campo de noche" invierte papel y tinta para pantallas oscuras e historias nocturnas. Verde y oro no cambian.

## Tipografía

- Titulares en Young Serif (`display-xl`, `display-l`, `display-m`, `title`): una serif cálida y algo redonda que recoge la herencia del logo sin copiarlo. Un solo peso, sin cursiva, sin negrita.
- Todo lo demás en Schibsted Grotesk (`lead`, `body`, `body-s`, `dato`, `label`): una grotesca de periódico, clara en tamaños chicos y en pantallas.
- `label` siempre en mayúsculas con su espaciado; es la voz de los rótulos de territorio y de los momentos.
- Un titular, una frase. Máximo dos líneas en `display-xl`.
- No mezcles una tercera familia. No uses el tipo del logo para textos: el logo es una imagen.

## Espacio y forma

- Escala de espacio: `space-1` a `space-28`. Usa solo esos pasos.
- Bordes casi rectos (`radius-s`) en botones, fichas y etiquetas. Lo redondo se reserva para el círculo del logo: chips de momento, puntos de producto y discos (`radius-full`). Fotos y piezas recortadas con `radius-m`.
- Sin sombras. La profundidad la dan las superficies (`surface-100`, `surface-200`) y los filetes `line`.
- El motivo gráfico son los medios aros concéntricos de las plumas del gallo, en `oro`, con grosor `space-3`. Van recortados contra un borde y nunca pasan detrás del texto.

## Foco y estados

- Foco: anillo sólido de 2px en `focus`, separado 2px del control. Más de 7:1 en ambos temas.
- Deshabilitado: el mismo control al 45% de opacidad, sin cambiar de color.
- Ningún estado se comunica solo con color: el momento lleva su palabra, el producto lleva su nombre.

## Imagen

- Luz natural, manos reales, la planta reconocible dentro de una rutina: la mesa del desayuno, la botella del entreno, la taza de la tarde.
- La hoja, la flor y el campo de Daule cuentan el origen (territorio LA PLANTA).
- Fuera: bodegones de cocina, fondos de estudio blancos, modelos con bata de laboratorio, antes y después.

## Iconografía

Agrogallo no tiene un sistema de íconos propio. Mientras no exista, usa palabras en lugar de íconos y los discos del chip de momento como únicos signos. Si una pantalla necesita íconos, que sean de trazo de 1.5px en `ink`, de esquinas rectas, y se documentan aquí antes de usarlos. Sin emoji en piezas de marca.

## Logo

- El logo es el archivo del cliente en `assets/Logos`, en PNG con fondo transparente. No se redibuja ni se recolorea.
- Va sobre fondos claros: `surface-100`, `surface-200`, `oro-tint` o blanco. Sobre `verde`, `oro` o el tema oscuro no se lee: ahí la marca la dice la tipografía y el color.
- Aire mínimo alrededor: la altura de la "A" del logotipo.
- Para empaque e impresión grande se necesita la versión vectorial del cliente.

## Contenido

La voz, los territorios y las palabras vetadas están en la sección Voz y contenido.
