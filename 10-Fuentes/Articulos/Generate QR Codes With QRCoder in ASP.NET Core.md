---
tipo: articulo
fuente: Code Maze
autor: Ryan Miranda
url: https://code-maze.com/aspnetcore-generate-qr-codes-with-qrcoder/
tech: [csharp, aspnet-core, dotnet]
tema: []
estado: procesado
valor: 3
fecha: 2026-08-20
aliases: [QRCoder en ASP.NET Core]
---

# Generate QR Codes With QRCoder in ASP.NET Core

## Idea central

> Con la librería QRCoder se generan códigos QR en ASP.NET Core separando la
> creación de los datos del QR de su renderizado, y se incrustan en HTML como
> PNG en Base64 sin servir archivos.

## Puntos clave

- Se instala el paquete `QRCoder` (`install-package QRCoder`) y se trabaja en un
  proyecto ASP.NET Core MVC.
- El flujo tiene tres piezas: un **payload** (qué codificar), el
  `QRCodeGenerator` (produce el `QRCodeData`) y un renderer como `PngByteQRCode`
  o `QRCode` que convierte esos datos en imagen.
- El nivel de **corrección de errores (ECC)** —L 7%, M 15%, Q 25%, H 30%— se
  elige al generar; el artículo recomienda `M` por su balance robustez/tamaño.
- La **versión** del QR (~40) determina cuántos módulos hay disponibles y crece
  según el volumen de datos a codificar.
- QRCoder trae generadores de payload derivados de `Payload`: texto plano, URL,
  teléfono, WiFi, etc.; se pueden crear payloads personalizados heredando.
- El renderizado admite personalización visual: `GetGraphic()` acepta colores
  RGB (p. ej. `[255,0,0]` para rojo) y tamaño de módulo.
- Salida típica: PNG en **Base64** incrustado inline en la vista; también hay
  acceso a los datos crudos con `GetRawData()`.
- El artículo cachea los QR generados en una clase `QrCodesDb` en memoria para
  no regenerarlos en cada petición.

## Para mí

> Útil para generar QR bajo demanda en una API .NET (tickets, enlaces de pago,
> config WiFi). La idea de cachear el Base64 y no regenerar en cada request es
> directamente aplicable.

## Conceptos extraídos

- [[El nivel de corrección de errores de un QR intercambia capacidad de datos por tolerancia al daño]]
- [[Incrustar una imagen como Base64 la sirve dentro del HTML sin una petición aparte]]

## Relacionados

- [[🗺️ C# y .NET]]
