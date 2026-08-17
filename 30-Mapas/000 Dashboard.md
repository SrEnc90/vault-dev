---
tipo: mapa
aliases: [Dashboard, Home, Inicio]
---

# 🏠 Dashboard

Nota de entrada al vault. Ver el flujo de trabajo en [[README]] y el
vocabulario en [[Vocabulario]].

## 🗺️ Mapas por área

- [[CSharp y .NET|C# y .NET]]
- [[Bases de datos]]
- [[Frontend]]
- [[Infraestructura y Deploy]]
- [[Arquitectura y Diseño]]
- [[IA y LLMs]]
- [[Testing]]

## 📥 Por procesar (`inbox` / `leyendo`)

```dataview
TABLE WITHOUT ID file.link AS "Nota", tipo AS "Tipo", estado AS "Estado", fecha AS "Fecha"
FROM "00-Inbox" OR "10-Fuentes" OR "20-Notas"
WHERE estado = "inbox" OR estado = "leyendo"
SORT fecha DESC
```

## 🕒 Últimas 10 notas modificadas

```dataview
TABLE WITHOUT ID file.link AS "Nota", file.mtime AS "Modificada"
FROM "00-Inbox" OR "10-Fuentes" OR "20-Notas" OR "40-Recetas"
SORT file.mtime DESC
LIMIT 10
```
