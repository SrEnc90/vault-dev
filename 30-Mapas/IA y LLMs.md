---
tipo: mapa
tech: [ia, llm]
aliases: [MOC IA, MOC LLMs]
---

# 🗺️ IA y LLMs

IA aplicada al desarrollo: modelos, prompting, APIs de LLMs y tooling.

## Esencial

<!-- Curación manual. Lo imprescindible de IA/LLMs va aquí a mano. -->

## Fuentes

```dataview
TABLE WITHOUT ID file.link AS "Nota", autor AS "Autor", valor AS "★", fecha AS "Fecha"
FROM "10-Fuentes"
WHERE contains(tech, "ia") OR contains(tech, "llm")
SORT valor DESC, fecha DESC
```

## Pendiente en el Inbox

```dataview
LIST
FROM "00-Inbox"
WHERE contains(tech, "ia") OR contains(tech, "llm")
SORT fecha DESC
```
