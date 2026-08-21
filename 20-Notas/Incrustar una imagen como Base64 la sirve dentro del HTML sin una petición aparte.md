---
tipo: concepto
tech: []
tema: []
estado: procesado
valor: 3
fecha: 2026-08-20
aliases: [Imágenes Base64 inline, Data URI]
---

# Incrustar una imagen como Base64 la sirve dentro del HTML sin una petición aparte

> Codificar los bytes de una imagen en Base64 y ponerlos en un `data:` URI
> (`<img src="data:image/png;base64,...">`) mete la imagen dentro del propio HTML.
> Ahorra un round-trip HTTP y evita tener que guardar o servir el archivo, lo que
> encaja bien con contenido generado al vuelo como un QR. El coste es que Base64
> infla el tamaño ~33%, no se cachea por separado y agranda el HTML, así que
> conviene solo para imágenes pequeñas o efímeras.

## Cuándo aplica

- Mostrar un recurso generado dinámicamente (QR, gráfico, thumbnail) sin
  persistirlo en disco ni exponer un endpoint de imagen.
- Evitar en imágenes grandes o reutilizadas: ahí un archivo cacheable rinde más.

## Fuentes

- [[Generate QR Codes With QRCoder in ASP.NET Core]]
