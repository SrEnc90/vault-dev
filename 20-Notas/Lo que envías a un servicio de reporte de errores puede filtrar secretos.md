---
tipo: concepto
tech: [dotnet]
tema: [seguridad, observabilidad]
estado: procesado
valor: 4
fecha: 2026-08-17
aliases: [data scrubbing, exclusión de datos sensibles en logs]
---

# Lo que envías a un servicio de reporte de errores puede filtrar secretos

Un reporte de error es útil porque va cargado de contexto: stack trace, headers,
cuerpo de la petición, variables locales. Ese mismo contexto es justo donde
viven las contraseñas, tokens, cookies de sesión y datos personales. Enviarlo
tal cual a un servicio externo (o incluso a tus propios logs) equivale a
**exfiltrar secretos** hacia un tercero que puede indexarlos, cachearlos y
retenerlos fuera de tu control.

Por eso el reporte de errores es también una decisión de seguridad: hay que
**depurar (scrub) los datos sensibles en origen**, antes de que salgan de la
app, no confiar en borrarlos después. Las librerías seri­as ofrecen exclusión de
campos por nombre o patrón precisamente para esto. Y si los datos no pueden salir
de tu infraestructura, la opción es un colector **self-hosted** en vez del SaaS.

## Cuándo aplica

- Al integrar cualquier herramienta de error reporting o logging centralizado:
  configurar la exclusión de campos sensibles es parte del setup, no un extra.
- Antes de aceptar términos de un SaaS: qué se envía, dónde se almacena, cuánto
  se retiene.
- Al decidir cloud vs. self-hosted para telemetría cuando hay datos regulados.

## Fuentes

- [[Real-Time .NET Error Reporting With Exceptionless]]
