# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es este repo

No es un proyecto de software: es un **Obsidian vault** de gestión de conocimiento
(PKM) para desarrollo fullstack, escrito en **español**. No hay build, tests ni
lint. Todo el trabajo consiste en crear y editar notas Markdown con frontmatter
YAML, respetando las convenciones de abajo. El versionado lo hace el plugin
`obsidian-git` desde dentro de Obsidian; no hay flujo de git por CLI aquí.

Al crear o editar notas, escribe en español y con el mismo tono conciso del resto
del vault.

## Principio rector: organización por ciclo de vida, no por tema

Las carpetas reflejan el **estado de maduración** de una nota, nunca su
tecnología ni su tema. Una nota se mueve de carpeta al madurar
(`00-Inbox/` → `10-Fuentes/` o `20-Notas/`). La clasificación temática vive
**solo en el frontmatter** (`tech`, `tema`) y se navega con Dataview y los MOCs,
nunca con rutas de carpeta. No crees jerarquías tipo `/csharp/efcore/testing`.

```
00-Inbox/            Capturas rápidas sin procesar. Todo entra aquí primero.
10-Fuentes/          Resumen de material externo (artículo/libro concreto).
  Articulos/
  Libros/
20-Notas/            Conceptos atómicos y reutilizables, en palabras propias.
30-Mapas/            MOCs por área + 000 Dashboard (entrada al vault).
40-Recetas/          Soluciones prácticas paso a paso ("cómo hago X").
99-Meta/             Infraestructura: Plantillas/ y Vocabulario.md.
```

## Fuente vs. Concepto (distinción crítica)

- **Fuente** (`10-Fuentes/`, `tipo: articulo|libro`): resumen de *una* fuente
  externa concreta, atado a ella, no reutilizable. Sintetiza ideas del autor.
- **Concepto** (`20-Notas/`, `tipo: concepto`): *una* idea atómica en palabras
  propias, reutilizable y enlazada desde muchos sitios.

Relación bidireccional obligatoria: una Fuente enlaza los conceptos que produce
en su sección `## Conceptos extraídos`; cada Concepto cita sus orígenes en
`## Fuentes`. Al procesar una fuente, extrae 1-3 conceptos atómicos a
`20-Notas/` y crea ambos enlaces.

## Convención de nombres de nota

- **Fuentes:** el título real del artículo/libro (puede ir en inglés).
- **Conceptos:** el título es una **AFIRMACIÓN completa**, no un sustantivo.
  Debe leerse como una frase verdadera que ya contiene el conocimiento.
  - ✅ `El índice clustered define el orden físico de la tabla`
  - ❌ `Índices en SQL Server`

## Schema de frontmatter

```yaml
tipo:    articulo | libro | concepto | receta   # (mapa/meta en 30-Mapas y 99-Meta)
fuente:  ...        # solo fuentes: sitio o editorial
autor:   ...        # solo fuentes
url:     ...        # solo fuentes
tech:    [array]    # vocabulario CERRADO
tema:    [array]    # vocabulario CERRADO
estado:  inbox | leyendo | procesado
valor:   1          # 1-5, utilidad subjetiva para el autor
fecha:   YYYY-MM-DD
aliases: [array]    # opcional
```

`tech` (con qué: `csharp`, `docker`, `react`…) y `tema` (de qué: `testing`,
`arquitectura`…) son **vocabularios cerrados** definidos en
`99-Meta/Vocabulario.md`. Regla de oro: si necesitas un valor que no existe,
**primero añádelo a `Vocabulario.md`** (minúsculas, inglés para tech, guiones)
y **luego** úsalo en la nota. Nunca al revés — evita sinónimos dispersos que
rompen los filtros de Dataview.

## Flujo de procesamiento del Inbox

Todo se captura en `00-Inbox/` (`estado: inbox`). En el triage, cada nota se
convierte en Fuente (`10-Fuentes/`, `leyendo` → `procesado`) o Concepto
(`20-Notas/`), o se borra. Al procesar: extraer conceptos, conectarlos con
conceptos existentes y con el MOC de su área en `30-Mapas/`, y solo entonces
marcar `estado: procesado` (así sale del radar del Dashboard).

## Plantillas y Dataview

- **Templater** aplica plantillas por carpeta automáticamente al crear notas
  (`10-Fuentes/Articulos` → Plantilla Articulo, `10-Fuentes/Libros` → Libro,
  `20-Notas` → Concepto). Al crear notas por herramienta, replica la estructura
  de la plantilla correspondiente en `99-Meta/Plantillas/`, incluidas sus
  secciones (`## Idea central`, `## Puntos clave`, `## Para mí`, etc.).
- Los sintaxis `<% tp.date.now(...) %>` / `<% tp.file.title %>` solo se expanden
  dentro de Obsidian; si generas una nota fuera de Obsidian, sustitúyelos por el
  valor real (fecha `YYYY-MM-DD`, título del archivo).
- Los **MOCs** (`30-Mapas/`) y el `000 Dashboard` usan bloques ```dataview```
  que consultan por `estado`, `tema` y `tech`. Por eso el frontmatter debe ser
  coherente: una nota mal clasificada desaparece de sus vistas. La sección
  `## Esencial` de cada MOC es curación manual con wikilinks.

## Plugins de Obsidian en uso

`dataview`, `templater-obsidian`, `omnisearch`, `obsidian-git`. La configuración
local de la UI (`.obsidian/workspace.json`, `.trash/`) está en `.gitignore`.
