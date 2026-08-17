---
tipo: mapa
tema: [testing, debugging]
aliases: [MOC Testing]
---

# 🗺️ Testing

Pruebas y diagnóstico, transversal a todo lenguaje: `testing` y `debugging`.

## Esencial

<!-- Curación manual. Enlaza aquí las notas clave de testing. -->

## Fuentes

```dataview
TABLE WITHOUT ID file.link AS "Nota", autor AS "Autor", valor AS "★", fecha AS "Fecha"
FROM "10-Fuentes"
WHERE contains(tema, "testing") OR contains(tema, "debugging")
SORT valor DESC, fecha DESC
```

## Pendiente en el Inbox

```dataview
LIST
FROM "00-Inbox"
WHERE contains(tema, "testing") OR contains(tema, "debugging")
SORT fecha DESC
```
