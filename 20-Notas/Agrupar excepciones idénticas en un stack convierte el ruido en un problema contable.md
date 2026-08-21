---
tipo: concepto
tech: [dotnet]
tema: [observabilidad, debugging]
estado: procesado
valor: 4
fecha: 2026-08-17
aliases: [error grouping, stacks de errores, deduplicación de errores]
---

# Agrupar excepciones idénticas en un stack convierte el ruido en un problema contable

Un mismo bug en producción puede dispararse miles de veces por segundo. Si cada
ocurrencia genera un reporte independiente, el volumen ahoga la señal y es
imposible saber cuántos problemas **distintos** hay. La solución que aplican las
herramientas de error reporting (Exceptionless, Sentry…) es agrupar por una
**huella** — normalmente tipo de excepción, mensaje y ubicación en el código —
de modo que todas las ocurrencias equivalentes colapsan en un único *stack* con
un contador.

Así el trabajo cambia de "leer un río de excepciones" a "priorizar una lista
corta de problemas": cada stack tiene su frecuencia, primera y última aparición,
y estado (nuevo, resuelto, ignorado). Un pico de 10.000 errores se vuelve una
fila que dice "este fallo, 10.000 veces, desde las 03:00".

## Cuándo aplica

- Al elegir o configurar cualquier sistema de reporte de errores: la calidad de
  la **huella de agrupación** determina si un bug es una fila o mil filas.
- Cuando un error de alta frecuencia amenaza con sepultar los demás en los logs.
- Para medir impacto (frecuencia, usuarios afectados) y decidir qué arreglar
  primero, en vez de reaccionar al último grito.

## Fuentes

- [[Real-Time .NET Error Reporting With Exceptionless]]
