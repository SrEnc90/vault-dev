---
tipo: articulo
fuente: Code Maze
autor: Code Maze
url: https://code-maze.com/csharp-real-time-net-error-reporting-with-exceptionless/
tech: [csharp, aspnet-core, dotnet]
tema: [observabilidad, debugging, seguridad]
estado: procesado
valor: 3
fecha: 2026-08-17
aliases: [Exceptionless]
---

# Real-Time .NET Error Reporting With Exceptionless

## Idea central

> Exceptionless es un servicio open source de reporte de errores y eventos que
> captura **automáticamente** las excepciones no controladas de una app en
> producción y las enriquece con contexto (stack trace, datos de la petición),
> centralizándolas para detectar y diagnosticar fallos en tiempo real.

## Puntos clave

- **Integración mínima en ASP.NET Core:** con el paquete
  `Exceptionless.AspNetCore` basta `builder.Services.AddExceptionless()` +
  `app.UseExceptionless()`, y la `ApiKey` en `appsettings.json`. A partir de ahí
  captura las **excepciones no controladas** sin más código.
- **Envío manual de señales**, cuando quieres registrar algo que no es un
  crash: `ex.ToExceptionless().Submit()` para una excepción capturada,
  `ExceptionlessClient.Default.SubmitLog("msg")` para logs, y
  `SubmitFeatureUsage("nombre")` para telemetría de uso de features.
- **Stacks (agrupación):** errores equivalentes (mismo tipo, mensaje y
  ubicación en el código) se colapsan en un único *stack*. Así 10.000 apariciones
  del mismo bug son **un** problema con un contador, no 10.000 reportes.
- **Filtrado y niveles:** búsqueda por tipo, mensaje, rango de fechas y tags;
  niveles Trace/Debug/Info/Warn/Error/Fatal. Notificaciones por email, resumen
  diario e integraciones (Slack, Zapier, webhooks).
- **Exclusión de datos sensibles:** permite depurar contraseñas, tokens y demás
  antes de que salgan de la app hacia el servicio.
- **Cloud o self-hosted:** se puede usar el SaaS o auto-hospedarlo (relevante si
  los datos no pueden salir de tu infraestructura).

## Para mí

> Encaja con mis apps .NET en Docker: los logs quedan dentro del contenedor y se
> pierden al reciclarlo, y no me entero de un fallo hasta que un usuario se queja.
> Un colector centralizado que capture las excepciones no controladas y las
> agrupe me daría visibilidad real de producción. La parte de **excluir secretos**
> no es opcional: es lo primero que configuraría antes de enviar nada a un
> tercero. Complementa el enfoque de salud de
> [[Un contenedor running no significa que la app esté lista]]: aquello me dice
> si la instancia *puede* servir; esto me dice qué está *fallando* cuando sirve.

## Conceptos extraídos

- [[Agrupar excepciones idénticas en un stack convierte el ruido en un problema contable]]
- [[Lo que envías a un servicio de reporte de errores puede filtrar secretos]]

## Relacionados

- [[Infraestructura y Deploy]]
- [[CSharp y .NET|C# y .NET]]
