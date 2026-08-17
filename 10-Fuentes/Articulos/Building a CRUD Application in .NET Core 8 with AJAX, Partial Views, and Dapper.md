---
tipo: articulo
fuente: Medium
autor: Amit Singh
url: https://np4652.medium.com/building-a-crud-application-in-net-core-8-with-ajax-partial-views-and-dapper-e9f083c30e43
tech: [csharp, aspnet-core, dapper, sqlserver, javascript]
tema: [datos, ux]
estado: leyendo
valor: 3
fecha: 2026-08-16
aliases: [CRUD .NET 8 con Dapper y AJAX]
---

# Building a CRUD Application in .NET Core 8 with AJAX, Partial Views, and Dapper

## Idea central

> Un CRUD en ASP.NET Core 8 MVC que actualiza la UI **sin recargar la página
> completa**: combina peticiones asíncronas con jQuery/AJAX en el cliente y
> **partial views** reutilizables en el servidor, con **Dapper** como capa de
> acceso a datos ligera sobre SQL Server.

## Puntos clave

- **Dapper como micro-ORM:** cada operación abre y desecha su conexión con
  `using var connection = new SqlConnection(_connectionString)`. Lectura de
  varios registros con `QueryAsync<Employee>("SELECT * FROM Employees")`, de uno
  solo con `QueryFirstOrDefaultAsync<Employee>(..., new { Id = id })`, y
  escritura con `ExecuteAsync("UPDATE Employees SET ...")`. Siempre **queries
  parametrizadas** (`@Id`, `@Name`), no concatenación.
- **Connection string por inyección:** el controlador recibe `IConfiguration`
  y resuelve `configuration.GetConnectionString("DefaultConnection")`; la cadena
  vive en `appsettings.json` y se registra en `Program.cs`.
- **Partial views como bloques de UI:** las acciones devuelven fragmentos HTML,
  no vistas completas — `GetEmployeeTable()` → `PartialView("_EmployeeTable", employees)`
  (solo la tabla) y `Edit(id)` → `PartialView("_Edit", employee)` (solo el
  formulario). `Index()` devuelve la vista contenedora.
- **AJAX reemplaza el DOM:** `$.get('/Employee/Edit/' + id, ...)` inyecta el
  formulario en un `#modal-placeholder`; el POST `Edit(employee)` devuelve
  `Json(new { success = true })` y dispara `loadEmployeeTable()`, que hace
  `$.get('/Employee/GetEmployeeTable')` para refrescar la tabla sin navegar.
- **Alcance real:** el artículo detalla solo **Read** y **Update**; Create y
  Delete quedan como ejercicio (mismo patrón: acción → partial/JSON → recarga
  AJAX).

## Para mí

> Patrón directamente aplicable cuando quiero interactividad tipo SPA sin montar
> un frontend completo: MVC + partial views + AJAX da CRUD dinámico con muy poca
> ceremonia. Dapper es la alternativa ligera a EF Core cuando el mapeo es simple
> y quiero control sobre el SQL; contraste útil frente a mi stack habitual con
> `efcore`.

## Conceptos extraídos

- [[]]

## Relacionados

- [[CSharp y .NET|C# y .NET]]
- [[Bases de datos]]
- [[Frontend]]
