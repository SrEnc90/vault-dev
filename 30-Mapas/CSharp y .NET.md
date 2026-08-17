---
tipo: mapa
tech: [csharp, dotnet, aspnet-core, efcore]
aliases: ["C# y .NET", MOC C#, MOC .NET]
---

# 🗺️ C# y .NET

Mapa del ecosistema .NET: C#, ASP.NET Core, EF Core.

## Esencial

<!-- Curación manual. Enlaza aquí las 3-5 notas imprescindibles de esta área.
     Déjalo vacío hasta tener conceptos que de verdad merezcan estar. -->

## Fuentes

```dataview
TABLE WITHOUT ID file.link AS "Nota", autor AS "Autor", valor AS "★", fecha AS "Fecha"
FROM "10-Fuentes"
WHERE contains(tech, "csharp") OR contains(tech, "dotnet") OR contains(tech, "aspnet-core") OR contains(tech, "efcore")
SORT valor DESC, fecha DESC
```

## Pendiente en el Inbox

```dataview
LIST
FROM "00-Inbox"
WHERE contains(tech, "csharp") OR contains(tech, "dotnet") OR contains(tech, "aspnet-core") OR contains(tech, "efcore")
SORT fecha DESC
```
