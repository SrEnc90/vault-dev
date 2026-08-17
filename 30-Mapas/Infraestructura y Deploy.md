---
tipo: mapa
tech: [docker, nginx, ubuntu, git]
tema: [deployment, observabilidad]
aliases: [MOC Infraestructura, MOC Deploy]
---

# 🗺️ Infraestructura y Deploy

Contenedores, servidores y entrega: Docker, Nginx, Ubuntu, Git, deployment y
observabilidad.

## Esencial

<!-- Curación manual. Lo imprescindible de infra/deploy va aquí a mano. -->

## Fuentes

```dataview
TABLE WITHOUT ID file.link AS "Nota", autor AS "Autor", valor AS "★", fecha AS "Fecha"
FROM "10-Fuentes"
WHERE contains(tech, "docker") OR contains(tech, "nginx") OR contains(tech, "ubuntu") OR contains(tech, "git") OR contains(tema, "deployment") OR contains(tema, "observabilidad")
SORT valor DESC, fecha DESC
```

## Pendiente en el Inbox

```dataview
LIST
FROM "00-Inbox"
WHERE contains(tech, "docker") OR contains(tech, "nginx") OR contains(tech, "ubuntu") OR contains(tech, "git") OR contains(tema, "deployment") OR contains(tema, "observabilidad")
SORT fecha DESC
```
