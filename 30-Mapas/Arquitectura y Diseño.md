---
tipo: mapa
tema: [arquitectura, patrones, refactoring, api-design, concurrencia]
aliases: [MOC Arquitectura, MOC Diseño]
---

# 🗺️ Arquitectura y Diseño

Cómo se estructura el software, con independencia del lenguaje: arquitectura,
patrones, refactoring, diseño de APIs y concurrencia.

## Esencial

<!-- Curación manual. Las notas transversales de diseño van aquí a mano. -->

## Fuentes

```dataview
TABLE WITHOUT ID file.link AS "Nota", autor AS "Autor", valor AS "★", fecha AS "Fecha"
FROM "10-Fuentes"
WHERE contains(tema, "arquitectura") OR contains(tema, "patrones") OR contains(tema, "refactoring") OR contains(tema, "api-design") OR contains(tema, "concurrencia")
SORT valor DESC, fecha DESC
```

## Pendiente en el Inbox

```dataview
LIST
FROM "00-Inbox"
WHERE contains(tema, "arquitectura") OR contains(tema, "patrones") OR contains(tema, "refactoring") OR contains(tema, "api-design") OR contains(tema, "concurrencia")
SORT fecha DESC
```
