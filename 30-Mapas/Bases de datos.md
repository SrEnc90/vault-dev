---
tipo: mapa
tech: [sqlserver, efcore]
tema: [datos]
aliases: [MOC Bases de datos, MOC Datos]
---

# 🗺️ Bases de datos

Modelado, consultas, índices y persistencia. SQL Server, EF Core, tema `datos`.

## Esencial

<!-- Curación manual. Las notas clave sobre datos van aquí a mano. -->

## Fuentes

```dataview
TABLE WITHOUT ID file.link AS "Nota", autor AS "Autor", valor AS "★", fecha AS "Fecha"
FROM "10-Fuentes"
WHERE contains(tech, "sqlserver") OR contains(tema, "datos")
SORT valor DESC, fecha DESC
```

## Pendiente en el Inbox

```dataview
LIST
FROM "00-Inbox"
WHERE contains(tech, "sqlserver") OR contains(tema, "datos")
SORT fecha DESC
```
