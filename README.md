# Vault de Conocimiento Técnico

Sistema personal de gestión de conocimiento (PKM) para desarrollo fullstack.
La organización se basa en el **ciclo de vida de la nota**, no en la tecnología.
La clasificación temática vive en las *properties* (frontmatter YAML), no en la ruta.

---

## Filosofía

- **Pocas carpetas, por ciclo de vida.** Una nota se mueve de carpeta según su
  estado de maduración (Inbox → Fuente → Concepto), nunca según su tema.
- **Nada de `/C#/EFCore/Testing`.** La tecnología y el tema se declaran en el
  frontmatter y se navegan con Dataview y los MOCs, no con carpetas.
- **Dos ejes independientes de clasificación:**
  - `tech` → *con qué* (csharp, docker, react…).
  - `tema` → *de qué* (testing, arquitectura, performance…).
- **Fuente ≠ Concepto.** Separación estricta (ver abajo).

---

## Estructura de carpetas

```
00-Inbox/            Capturas rápidas sin procesar. Todo entra aquí primero.
10-Fuentes/          Resúmenes de material externo (lo que leí/vi).
  Articulos/
  Libros/
20-Notas/            Notas de CONCEPTO atómicas, en mis palabras.
30-Mapas/            MOCs (Maps of Content) y Dashboard de entrada.
40-Recetas/          Soluciones prácticas paso a paso ("cómo hago X").
99-Meta/             Infraestructura del vault.
  Plantillas/        Plantillas de Templater.
```

---

## Fuente vs. Concepto (la distinción clave)

| | **Nota de Fuente** | **Nota de Concepto** |
|---|---|---|
| Vive en | `10-Fuentes/` | `20-Notas/` |
| Es | El resumen de *un* artículo/libro concreto | *Una* idea atómica reutilizable |
| Autoría | Las ideas del autor, sintetizadas | Mis palabras, mi comprensión |
| Reutilizable | No (está atada a su fuente) | Sí (se enlaza desde muchos sitios) |
| `tipo` | `articulo` / `libro` | `concepto` |

Una fuente **extrae** conceptos: en su sección `## Conceptos extraídos` enlaza
con `[[wikilinks]]` a las notas de `20-Notas/` que nacieron de ella. El concepto,
a su vez, cita sus orígenes en `## Fuentes`.

---

## Schema de properties (frontmatter YAML)

Todas las notas usan este vocabulario. Ver valores canónicos en
[[Vocabulario]].

```yaml
tipo:    articulo | libro | concepto | receta
fuente:  nombre del sitio o editorial      # solo fuentes
autor:                                      # solo fuentes
url:                                        # solo fuentes
tech:    [array]        # vocabulario cerrado — ver Vocabulario
tema:    [array]        # vocabulario cerrado — ver Vocabulario
estado:  inbox | leyendo | procesado
valor:   1                                  # 1-5, utilidad para mí
fecha:   YYYY-MM-DD
aliases: [array]                            # opcional
```

- `tech` y `tema` son **vocabularios cerrados**. Si necesitas un valor que no
  existe, primero lo añades a [[Vocabulario]] y luego lo usas.
- `valor` es subjetivo: cuánto me sirve *a mí*, no la calidad objetiva.

---

## Convención de nombres

- **Fuentes:** el título real del artículo o libro (puede ir en inglés).
- **Conceptos:** el título es una **AFIRMACIÓN**, no un sustantivo. Debe poder
  leerse como una frase verdadera.
  - ✅ `Un contenedor running no significa que la app esté lista`
  - ❌ `Health checks`
  - ✅ `El índice clustered define el orden físico de la tabla`
  - ❌ `Índices en SQL Server`

  La razón: un sustantivo es una carpeta disfrazada; una afirmación ya contiene
  el conocimiento y obliga a que la nota diga algo concreto.

---

## Flujo semanal de procesamiento del Inbox

1. **Capturar (durante la semana).** Todo lo interesante cae en `00-Inbox/`
   sin fricción: un enlace, una idea suelta, un `estado: inbox`.
2. **Triage (semanal).** Para cada nota del inbox decido:
   - ¿Merece resumen? → se convierte en **Fuente** en `10-Fuentes/`
     (`estado: leyendo` → `procesado`).
   - ¿Es una idea mía atómica? → se convierte en **Concepto** en `20-Notas/`.
   - ¿Es basura? → se borra sin culpa.
3. **Extraer conceptos.** Al procesar una fuente, saco 1-3 conceptos atómicos
   a `20-Notas/` y los enlazo desde `## Conceptos extraídos`.
4. **Conectar.** Enlazo el concepto nuevo con conceptos existentes y lo
   registro en el MOC de su área (`30-Mapas/`).
5. **Marcar `estado: procesado`.** Solo entonces la nota sale del radar del
   Dashboard.

El [[000 Dashboard]] muestra en todo momento qué queda con `estado: inbox` o
`leyendo`.
