---
name: import
description: Import inteligente nota por nota — ruteo IA + filtro Bruce Lee (conservar o archivar)
---

# Import Inteligente — Nota por Nota

Vas a analizar cada nota de `Segundo Cerebro/_Import/` para rutearla al lugar correcto del vault, con un filtro **Bruce Lee**: «Absorb what is useful, discard what is useless.» — ¿qué te ayuda hoy todavía, y qué puede ir al archivo?

**Carpeta fuente:** `Segundo Cerebro/_Import/` (el usuario deposita ahí todo lo que quiere importar).

## Paso 1 — Estado del vault

Antes que nada, lee el contexto del usuario para saber dónde rutear las notas:

1. **Contexto personal:** `Segundo Cerebro/2 ROLES/Sobre mi vida/Yo.md`
2. **Fase activa:** detecta dinámicamente
   ```bash
   ls -d "Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/"*/ | sort -V | tail -1
   ```
   Luego lee su `[N] Intencion.md` para entender los objetivos actuales.
3. **Proyectos activos:** lista todas las carpetas en `Segundo Cerebro/1 PROYECTOS/` y lee cada nota de contexto (`Segundo Cerebro/1 PROYECTOS/[X]/[X].md`)
4. **Roles:** lista todas las carpetas en `Segundo Cerebro/2 ROLES/` y lee cada nota de contexto

**Produce un resumen compacto** (interno, para ti):

```
Contexto del usuario:
- Nombre: [Nombre]
- Fase activa: [Nombre] — Foco: [resumen 1 línea]

Proyectos activos ([X]):
- [Proyecto 1]: [1 línea de descripción + estado]
- [Proyecto 2]: [1 línea + estado]
...

Roles ([Y]):
- [Rol 1]: [1 línea]
- [Rol 2]: [1 línea]
...
```

Este resumen te servirá como tabla de ruteo para el análisis nota por nota.

## Paso 2 — Escaneo de `Segundo Cerebro/_Import/`

1. **Lista todos los archivos** en `Segundo Cerebro/_Import/` (recursivo).
2. **Cuéntalos** y muestra el total.
3. **Presenta el plan al usuario:**

```
Encontré [X] notas en Segundo Cerebro/_Import/.

Voy a proceder en 3 fases:
1. Análisis nota por nota (lanzo sub-agentes en paralelo, ~50 notas por batch)
2. Filtro Bruce Lee: para cada nota, decido entre «aún útil» o «archivo»
3. Plan de ruteo detallado sometido a tu validación antes de ejecutar

¿Vamos? (sí/no)
```

## Paso 3 — Análisis en paralelo (sub-agentes, 50 por batch)

Divide la lista de notas en **batches de ~50**. Para cada batch, lanza **un sub-agente** vía la herramienta `Agent` (en paralelo si hay varios batches).

### Prompt a pasar a cada sub-agente

```
Analizas un batch de notas a importar en un vault Obsidian IPRRA.

**Contexto del vault (tabla de ruteo):**
[Pegar aquí el resumen producido en el Paso 1: fase activa, proyectos, roles]

**Tu trabajo:** para cada una de las notas listadas abajo, lee su contenido y produce un objeto JSON con:

- `source`: ruta relativa desde la raíz del vault
- `title`: título de la nota
- `summary`: 1-2 frases sobre lo que contiene la nota
- `created_hint`: fecha probable (según el nombre, el frontmatter o el contenido) o «desconocido»
- `bruce_lee`: «keep» (aún útil hoy) o «archive» (obsoleto, curiosidad, proyecto terminado)
- `bruce_lee_reason`: 1 línea para justificar el veredicto
- `destination`: una de las rutas siguientes
  - `Segundo Cerebro/1 PROYECTOS/[Nombre exacto de un proyecto activo]/`
  - `Segundo Cerebro/2 ROLES/[Nombre exacto de un rol]/`
  - `Segundo Cerebro/3 RECURSOS/` (referencia atemporal, lectura, framework)
  - `Segundo Cerebro/4 ARCHIVOS/` (si bruce_lee = archive)
  - `Segundo Cerebro/0 INBOX/` (solo si realmente imposible rutear)
- `rename_suggestion`: nombre de archivo limpio (o null si no hace falta renombrar)
- `confidence`: «high» / «medium» / «low»
- `notes`: observaciones pertinentes (duplicado detectado, fusionar con X, sensible, etc.)

**Reglas Bruce Lee:**
- «keep» si: concierne a un proyecto/rol activo, aporta info aún útil, nota de referencia atemporal
- «archive» si: proyecto terminado, info caducada, fecha > 2 años sin vínculo con el presente, borrador vacío, duplicado
- En caso de duda → «keep» en Segundo Cerebro/3 RECURSOS/ (siempre se puede archivar después)

**Reglas de ruteo:**
- Prefiere vincular a un proyecto/rol existente antes que crear una carpeta nueva
- Si una nota parece querer un nuevo rol: anótalo en `notes`, rutea a Segundo Cerebro/0 INBOX/ para decisión humana
- Segundo Cerebro/0 INBOX/ debe ser una excepción (< 5% del total)

Devuelve un array JSON estricto, un objeto por nota.

**Notas a analizar:**
[Lista de rutas de las notas del batch]
```

### Recuperación de los resultados

Agrega los JSON de todos los sub-agentes en una sola lista. Mantén esa lista en memoria para el Paso 4.

## Paso 4 — Presentación del plan de ruteo

Presenta al usuario un plan **detallado y agrupado** por destino, con el veredicto Bruce Lee.

Formato:

```
## Plan de ruteo — [X] notas analizadas

### Bruce Lee — vista general
- **Keep**: [X] notas
- **Archive**: [Y] notas

---

### → Segundo Cerebro/1 PROYECTOS/[Nombre del proyecto 1] ([N] notas)
| Nota fuente | → Destino | Bruce Lee | Nota |
|---|---|---|---|
| `Segundo Cerebro/_Import/xxx.md` | `Segundo Cerebro/1 PROYECTOS/[Proyecto]/[xxx renombrado].md` | keep | [razón] |
| ... | ... | ... | ... |

### → Segundo Cerebro/2 ROLES/[Rol 1] ([N] notas)
[ídem tabla]

### → Segundo Cerebro/3 RECURSOS/ ([N] notas)
[ídem tabla]

### → Segundo Cerebro/4 ARCHIVOS/ ([N] notas)
> Estas notas serán archivadas porque ya no sirven (Bruce Lee).
| Nota fuente | Bruce Lee reason |
|---|---|
| ... | ... |

### → Segundo Cerebro/0 INBOX/ ([N] notas) — decisiones humanas
> Estas notas no pudieron rutearse automáticamente.
| Nota | Por qué |
|---|---|

### Alertas detectadas
- Duplicados potenciales: [lista si la detectaron los sub-agentes]
- Candidatos a nuevo rol: [lista si detectada]
- Notas a fusionar: [lista]

---

**Tú quieres:**
a) Ejecutar todo tal cual
b) Ajustar algunos ruteos (dime cuáles)
c) Ver en detalle el contenido de una o varias notas antes de decidir
```

## Paso 5 — Ajustes (si el usuario elige b o c)

- **Opción b**: el usuario dice «mueve la nota X a Y». Modifica la lista en memoria.
- **Opción c**: muestra el contenido bruto de las notas pedidas, luego repropone el plan ajustado.

Itera hasta que el usuario valide (opción a).

## Paso 6 — Ejecución

Una vez validado:

1. **Crea las carpetas de destino** que falten (si una nota va a un nuevo proyecto/rol, pide confirmación antes de crear la carpeta).
2. **Mueve cada nota** a su destino, renombrando si `rename_suggestion` está dado.
3. **Limpia** las carpetas vacías en `Segundo Cerebro/_Import/`.

Sin log externo — `/done` registrará un resumen en la nota diaria de hoy.

## Paso 7 — Recap final

```
Import terminado.

**Resumen:**
- [X] notas → Segundo Cerebro/1 PROYECTOS/
- [X] notas → Segundo Cerebro/2 ROLES/
- [X] notas → Segundo Cerebro/3 RECURSOS/
- [X] notas → Segundo Cerebro/4 ARCHIVOS/ (Bruce Lee: discard)
- [X] notas → Segundo Cerebro/0 INBOX/ (decisiones aplazadas)

**Bruce Lee:** [X] conservadas (útiles), [Y] archivadas (obsoletas).

Segundo Cerebro/_Import/ está [vacío / limpio].

Próximos pasos sugeridos:
- [ ] Procesar las [X] notas en Segundo Cerebro/0 INBOX/ vía `/inbox-processor`
- [ ] Lanza `/done` para registrar la sesión en tu nota diaria
```

## Principios

**1. Nota por nota, no a granel.** Cada nota pasa por un sub-agente que lee su contenido.

**2. Bruce Lee decide sistemáticamente.** Keep o archive. Sin «quizás».

**3. El usuario valida antes de ejecutar.** Plan detallado → ajustes → go.

**4. Ruteo a lo existente primero.** No se crea un nuevo proyecto/rol sin pedir.

**5. Paralelización.** Si hay más de 50 notas, lanzar los sub-agentes en paralelo (1 batch = 1 sub-agente, un solo mensaje con varias llamadas Agent).

**6. `Segundo Cerebro/0 INBOX/` es una excepción.** Si un sub-agente rutea ahí > 10% de las notas, es que le falta contexto — afinar el resumen del Paso 1.
