---
tipo: mapa
tech: [javascript, typescript, react, astro, angular, nextjs]
tema: [ux]
aliases: [MOC Frontend]
---

# 🗺️ Frontend

Web en el navegador: JS/TS, React, Astro, Angular, Next.js y UX.

## Esencial

<!-- Curación manual. Enlaza aquí lo imprescindible de frontend. -->

## Fuentes

```dataview
TABLE WITHOUT ID file.link AS "Nota", autor AS "Autor", valor AS "★", fecha AS "Fecha"
FROM "10-Fuentes"
WHERE contains(tech, "javascript") OR contains(tech, "typescript") OR contains(tech, "react") OR contains(tech, "astro") OR contains(tech, "angular") OR contains(tech, "nextjs") OR contains(tema, "ux")
SORT valor DESC, fecha DESC
```

## Pendiente en el Inbox

```dataview
LIST
FROM "00-Inbox"
WHERE contains(tech, "javascript") OR contains(tech, "typescript") OR contains(tech, "react") OR contains(tech, "astro") OR contains(tech, "angular") OR contains(tech, "nextjs") OR contains(tema, "ux")
SORT fecha DESC
```
