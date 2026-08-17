---
tipo: meta
aliases: [Vocabulario, Vocabulario controlado]
---

# Vocabulario controlado

Listas **cerradas y canónicas** de valores para las properties `tech` y `tema`.

> [!important] Regla de oro
> Si un valor no está en estas listas, **primero se añade aquí** (con criterio,
> no a la ligera) y **luego** se usa en una nota. Nunca al revés. Así evitamos
> sinónimos dispersos (`js` vs `javascript`, `bd` vs `datos`) que rompen los
> filtros de Dataview.

Regla de forma: siempre en **minúsculas**, en **inglés** para tecnologías,
con **guiones** para separar (`aspnet-core`, `api-design`).

---

## `tech` — con qué (vocabulario cerrado)

Lenguajes, frameworks, plataformas y herramientas concretas.

| valor          | descripción                                  |
|----------------|----------------------------------------------|
| `csharp`       | Lenguaje C#                                  |
| `dotnet`       | Runtime/plataforma .NET (transversal)        |
| `aspnet-core`  | ASP.NET Core (web/API)                       |
| `efcore`       | Entity Framework Core                        |
| `dapper`       | Dapper (micro-ORM / acceso a datos ligero)   |
| `sqlserver`    | Microsoft SQL Server / T-SQL                 |
| `javascript`   | JavaScript (lenguaje)                        |
| `typescript`   | TypeScript                                   |
| `react`        | React                                        |
| `astro`        | Astro                                        |
| `angular`      | Angular                                      |
| `nextjs`       | Next.js                                      |
| `nodejs`       | Node.js (runtime/backend JS)                 |
| `java`         | Java (lenguaje/JVM)                          |
| `docker`       | Docker / contenedores                        |
| `nginx`        | Nginx (reverse proxy / web server)           |
| `ubuntu`       | Ubuntu / administración Linux                |
| `git`          | Git y control de versiones                   |
| `devtools`     | Herramientas de desarrollo (IDE, CLI, DevTools navegador) |
| `ia`           | IA aplicada en general                       |
| `llm`          | Large Language Models (prompting, APIs)      |

---

## `tema` — de qué (vocabulario cerrado)

Ejes transversales, independientes de la tecnología.

| valor            | descripción                                             |
|------------------|---------------------------------------------------------|
| `testing`        | Pruebas: unit, integración, e2e, mocking                |
| `arquitectura`   | Diseño de sistemas, capas, límites, dependencias        |
| `performance`    | Rendimiento, latencia, throughput, optimización         |
| `seguridad`      | Autenticación, autorización, vulnerabilidades, secretos |
| `observabilidad` | Logs, métricas, trazas, health checks, monitoreo        |
| `deployment`     | Build, CI/CD, entrega, orquestación, entornos           |
| `debugging`      | Diagnóstico y resolución de fallos                      |
| `patrones`       | Patrones de diseño e idioms                             |
| `refactoring`    | Mejora de código existente, deuda técnica               |
| `concurrencia`   | Async/await, hilos, paralelismo, race conditions        |
| `datos`          | Modelado, consultas, índices, migraciones, persistencia |
| `api-design`     | Diseño de APIs: REST, contratos, versionado             |
| `ux`             | Experiencia de usuario e interfaz                       |
| `productividad`  | Flujo de trabajo, tooling, automatización personal      |
| `teoria`         | Fundamentos, ciencias de la computación, conceptos base |

---

## Cómo añadir un valor

1. Comprobar que no existe ya un sinónimo en la tabla.
2. Elegir el nombre más genérico y estable posible.
3. Añadir la fila aquí con una descripción de una línea.
4. Recién entonces usarlo en el frontmatter de la nota.
