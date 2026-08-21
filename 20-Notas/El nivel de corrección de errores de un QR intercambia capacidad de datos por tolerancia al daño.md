---
tipo: concepto
tech: []
tema: []
estado: procesado
valor: 3
fecha: 2026-08-20
aliases: [ECC en códigos QR, Niveles de corrección de errores QR]
---

# El nivel de corrección de errores de un QR intercambia capacidad de datos por tolerancia al daño

> Un código QR reserva parte de sus módulos para redundancia (Reed-Solomon). A
> mayor nivel de corrección, más se puede leer el QR aunque esté dañado o tapado,
> pero menos espacio queda para los datos útiles (o hace falta una versión mayor
> y más densa). Los cuatro niveles son L (~7% recuperable), M (~15%), Q (~25%) y
> H (~30%). No es "más siempre mejor": subir el nivel para el mismo contenido
> obliga a un QR más grande y difícil de escanear.

## Cuándo aplica

- Elegir el nivel al generar un QR: `M` suele ser el equilibrio por defecto.
- Usar Q o H cuando el QR irá impreso en entornos sucios, curvos o con un logo
  encima; L solo cuando el medio es limpio y el espacio es crítico.

## Fuentes

- [[Generate QR Codes With QRCoder in ASP.NET Core]]
