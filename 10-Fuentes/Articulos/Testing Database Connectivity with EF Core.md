---
tipo: articulo
fuente: Code Maze
autor: Georgi Georgiev
url: https://code-maze.com/efcore-testing-database-connectivity/
tech: [csharp, efcore, aspnet-core]
tema: [testing, observabilidad]
estado: procesado
valor: 4
fecha: 2026-08-15
aliases: [EF Core connectivity testing]
---

# Testing Database Connectivity with EF Core

## Idea central

> EF Core y ASP.NET Core ofrecen dos niveles distintos de comprobación de
> conectividad a la base de datos: uno **puntual desde el código** de la app y
> otro **de infraestructura** vía health checks; sirven a propósitos diferentes
> y no deben confundirse.

## Puntos clave

- **Chequeo puntual desde la app:** `DbContext.Database.CanConnectAsync()`
  ejecuta internamente un `SELECT 1` contra la base y devuelve un `bool`. Útil
  cuando el propio flujo necesita saber si hay conexión antes de continuar.
- **Chequeo de infraestructura:** el paquete
  `Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore` aporta
  `AddDbContextCheck<T>()`, que registra un health check sobre el `DbContext`.
- Se expone con `MapHealthChecks("/health")`. El endpoint devuelve **200
  Healthy** si el `DbContext` puede conectar y **503 Unhealthy** si no. Los
  orquestadores (Kubernetes, load balancers) leen ese código para decidir el
  **ruteo de tráfico** hacia la instancia.
- **Pruebas realistas con Testcontainers:** el artículo levanta un SQL Server
  real en un contenedor Docker efímero durante los tests, de modo que la
  comprobación de conectividad se verifica contra una base auténtica y no
  contra un mock.

## Para mí

> Directamente aplicable a mis apps .NET desplegadas en Docker. El caso típico
> que me muerde: el contenedor arranca y queda `running`, pero la app **no
> logra conectar a SQL Server** (red, credenciales, la BD aún inicializando).
> El proceso vivo no garantiza servicio. Añadir `AddDbContextCheck<T>()` +
> `/health` deja que Nginx / el orquestador dejen de rutear tráfico a esa
> instancia hasta que la conexión esté realmente lista. Es exactamente el
> problema de [[Un contenedor running no significa que la app esté lista]].

## Conceptos extraídos

- [[Un contenedor running no significa que la app esté lista]]

## Relacionados

- [[Testing]]
- [[Infraestructura y Deploy]]
- [[CSharp y .NET|C# y .NET]]
