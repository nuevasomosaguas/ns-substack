# ns-substack

Artículos en bruto, fuentes y código del [Substack de la Nueva Somosaguas](https://nuevasomosaguas.substack.com).

El grado completo de la [Nueva Somosaguas](https://nuevasomosaguas.github.io) pide años de trabajo y mucha pizarra. El Substack cubre el resto de la semana: entregas de entre 500 y 1.500 palabras, pensadas para leerse en cinco minutos. Cada entrega explica una sola cosa: cómo funciona un mecanismo social, qué falla en una cifra del telediario, qué dice un libro de la biblioteca frente a su mejor crítica, qué pasa al mover un parámetro en una simulación o cualquier otra cuestión de las ciencias sociales.

Este repositorio reúne los textos en bruto, la bibliografía y el código (con sus datos cuando proceda) para quien quiera bajar a la terminal y reproducir cada cifra o simulación.

## Estructura

Cada entrega vive en su propia carpeta dentro de `articulos/NN-slug/`:

```text
articulos/
└── 01-nombre-corto/
    ├── nombre-corto.md   # texto en bruto y bibliografía
    ├── codigo/           # scripts de análisis o simulación
    ├── datos/            # datos congelados, cuando proceda
    └── imagenes/         # figuras generadas o usadas en la entrega
```

Los borradores de trabajo y la configuración local de Obsidian (`borradores/` y `.obsidian/`) quedan fuera de Git.

La plantilla de Obsidian está en [`_plantilla/articulo.md`](_plantilla/articulo.md). Para pasar una entrega a Substack, copia `title` y `subtitle` en la cabecera del editor y pega el cuerpo desde la vista de lectura de Obsidian o convertido a HTML con `pandoc -f markdown -t html`.
