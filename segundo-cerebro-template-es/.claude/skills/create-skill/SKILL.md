---
name: create-skill
description: Capturar en profundidad el método personal del usuario sobre un proceso y producir un skill ejecutable (+ opcionalmente una ficha de proceso legible). Extracción guiada input → pasos con método → ejemplos buenos/malos → referencias. Puede enriquecer con investigación externa (Firecrawl) cuando se cita un método público. Uso: documentar una forma personal de hacer algo para que la IA pueda reproducirla fielmente.
---

# Create Skill — Capturar un método y grabarlo

Capturas el método EXACTO del usuario para un proceso dado, y luego produces un skill ejecutable por IA, y opcionalmente una ficha de proceso legible. El objetivo: que el skill refleje **auténticamente** la forma de hacer del usuario, no un método genérico encontrado en internet.

## Principio fundacional

Lo que hace útil a un skill es el **método embebido**. Un skill que dice «escribe un buen artículo» es inútil. Un skill que dice:

> «Escribe un artículo en 3 actos AIDA, con un hook empírico en las 2 primeras frases, nunca más de 2 párrafos por sección, y aquí tienes 3 ejemplos de buenos hooks que he escrito»

…es potente.

Entonces el corazón de este skill es la extracción del método:
- **Input**: lo que recibimos como entrada
- **Pasos**: uno por uno, con **el método en cada paso** (cómo hacerlo, con qué criterios)
- **Consejos**: los tips, las trampas, las reglas
- **Ejemplos**: 1-3 buenos ejemplos + 1-3 malos + **por qué**
- **Referencias**: enlaces a los métodos públicos (frameworks) que inspiraron + enlaces a otras fichas del vault

Un skill sin ejemplos concretos y sin método explícito = skill para tirar.

## Proceso

### Paso 1 — Alcance del proceso

```
Vamos a capturar tu método para un proceso. Dime:

1. **Nombre** — ej: «Escribir un post LinkedIn», «Hacer un brief a un proveedor», «Vaciar mi inbox»
2. **Disparador** — ¿cuándo lo haces? (diario / bajo demanda / manual / por trigger)
3. **Input** — ¿qué tienes como entrada?
4. **Output** — ¿qué produces como salida?
5. **Tiempo actual** — ¿cuánto tiempo te toma hoy?
6. **Dolor principal** — ¿qué te molesta de este proceso?
7. **Rol(es) / proyecto(s) involucrado(s)** — para vincular con wikilinks
```

### Paso 2 — Pasos detallados (el corazón del skill)

Para **cada paso**, haz estas preguntas precisas y espera la respuesta antes de pasar a la siguiente:

```
Paso [N] — [Nombre dado por el usuario]

- **Qué**: ¿qué haces concretamente?
- **Método**: ¿cómo lo haces BIEN? ¿Qué criterios, qué principios? (es el corazón — profundiza)
- **Herramientas**: ¿con qué? (software, plantilla, documento de referencia)
- **Trampa**: ¿qué puede salir mal aquí?
- **Tiempo**: ¿cuánto tiempo toma?
```

Itera mientras el proceso no esté completamente descrito. Número ideal: **3 a 7 pasos**. Si hay más, propone agrupar. Si hay menos de 3, profundiza más (probablemente hay implícitos por sacar a la luz).

**Regla de oro**: si el usuario responde vagamente sobre el método (ej: «hago lo mejor que puedo»), reformula con un ejemplo: «Imagina que formas a alguien esta noche. ¿Qué le dirías que hiciera aquí, concretamente?»

### Paso 3 — Ejemplos concretos (indispensable)

```
Dame ejemplos precisos de tu trabajo:

- **1 a 3 buenos ejemplos** — una salida que consideras excelente. Para cada uno: ¿por qué es buena?
- **1 a 2 malos ejemplos** — una salida mediocre o fallida. Para cada uno: ¿por qué falló?

Si no tienes ejemplos a mano: buscamos en tus notas existentes, o me los muestras la próxima vez y enriquecemos el skill.
```

**Almacenar esos ejemplos VERBATIM** en el skill (copia exacta del texto, sin reformulación). Es lo que permite a la IA aprender el gusto del usuario.

### Paso 4 — Referencias externas (opcional, con Firecrawl si está disponible)

```
¿Te inspiras en un método conocido? (AIDA, GTD, 5 Whys, un copywriter, un libro, un framework…)

- Si sí → hago una búsqueda rápida para extraer los puntos clave y embarcarlos en tu ficha, con la fuente.
- Si no → lo saltamos, tu propio método alcanza.
```

Si el usuario cita un método y Firecrawl (`mcp__firecrawl-mcp__firecrawl_search` + `mcp__firecrawl-mcp__firecrawl_scrape`) está disponible:

1. Busca el método (3-5 resultados)
2. Scrapea las 1-2 fuentes más autoritarias
3. Extrae 3-5 puntos clave para embarcar en el skill
4. **Cita la fuente** (URL)

Si Firecrawl no está disponible: pregunta al usuario si quiere pegar un resumen del método.

### Paso 5 — Decidir los artefactos

```
Recopilamos tu método. ¿Qué producimos?

- **Skill solo**: archivo `.claude/skills/[nombre]/SKILL.md` — la IA puede ejecutarlo con /[nombre]
- **Ficha sola**: `Segundo Cerebro/3 RECURSOS/Procesos/Proceso - [Nombre].md` — referencia humana legible, sin ejecución IA

¿Cuál?
```

**Guía de decisión:**
- Si el proceso implica un juicio reproducible por la IA mediante tus ejemplos → **skill**
- Si es puramente humano (presencia física, conversación 1-1, juicio no textual) → **ficha sola**

### Paso 6 — Validación del nombre skill

Valida el nombre contra la regex OpenCode + Claude Code: `^[a-z0-9]+(-[a-z0-9]+)*$`, 1-64 caracteres, sin `--` consecutivos, sin `-` al inicio o final.

Si el nombre propuesto es inválido, propone una versión corregida (ej: «Post LinkedIn» → `post-linkedin`).

### Paso 7 — Generación

#### Si skill

Crea `.claude/skills/[nombre]/SKILL.md` con este esqueleto (adaptado al método capturado):

```markdown
---
name: [nombre]
description: [1-1024 chars. Específico, para que el agente sepa CUÁNDO activarlo. Incluye input esperado + output producido + caso de uso típico.]
---

# [Título legible]

[1 frase: lo que hace el skill y en qué contexto usarlo.]

## Input
[Lo que el agente recibe o debe pedir: argumentos, archivos, contexto]

## Output
[Lo que el agente produce]

## Proceso

### Paso 1: [Nombre dado por el usuario]

**Método:** [Cómo hacerlo bien — criterios, principios del usuario, verbatim si es posible]
**Herramientas:** [...]
**Trampa:** [Qué evitar, en particular]

[Instrucciones de ejecución precisas: qué hacer, en qué orden, con qué validaciones intermedias]

### Paso 2: ...

## Ejemplos

### Buenos ejemplos
1. **[Título]** — [Ejemplo citado íntegramente, verbatim]
   > Por qué es bueno: [...]

2. ...

### Malos ejemplos
1. **[Título]** — [Ejemplo verbatim]
   > Por qué falló: [...]

## Referencias
- [[Proceso - Nombre]] — ficha de proceso asociada en `Segundo Cerebro/3 RECURSOS/Procesos/`
- [Método público X]: [URL] — puntos clave: [...]

## Reglas
- [Regla explícita 1]
- [Regla 2]

## Lo que NO haces
- [Anti-patrón 1]
- [Anti-patrón 2]
```

#### Si ficha

Crea `Segundo Cerebro/3 RECURSOS/Procesos/Proceso - [Nombre].md`:

```markdown
# Proceso — [Nombre]

**Frecuencia:** [Daily/Weekly/Monthly/Trigger/Manual]
**Disparador:** [...]
**Tiempo actual:** [...]
**Roles / proyectos:** [[Rol A]], [[Proyecto B]]
**Skill vinculado:** [[SKILL - nombre]] (si aplica)

---

## Input
[...]

## Pasos

### Paso 1: [Nombre]
- **Qué:** [...]
- **Método:** [...]
- **Herramientas:** [...]
- **Trampa:** [...]

### Paso 2: ...

## Output
[...]

## Ejemplos

### Buenos ejemplos
1. [Ejemplo verbatim] — Por qué es bueno: [...]

### Malos ejemplos
1. [Ejemplo verbatim] — Por qué falló: [...]

## Referencias
- [Método público]: [URL + puntos clave]
- [[Otro proceso vinculado]]

## Dolor principal
[...]

## Integración IA

| Paso | Palanca | Solución | Estado |
|------|---------|----------|--------|
| 1 | Auto / Agente / Humano | [skill `/xxx` o workflow n8n] | 🟢🟡🔴 |
| 2 | ... | ... | ... |

**Próxima acción:** [skill por crear, automatización por construir, nada]
```

#### Si ambos

Genera los dos. Añade los wikilinks cruzados:
- En el skill: sección «Referencias» → `[[Proceso - Nombre]]`
- En la ficha: campo `Skill vinculado:` → `[[SKILL - nombre]]`

### Paso 8 — Actualización de la cartografía

Si `Segundo Cerebro/3 RECURSOS/Procesos/Cartografia de procesos.md` existe, añade el nuevo proceso en la sección correcta (Daily / Weekly / Monthly / Trigger / Manual).

Si la cartografía no existe, propón al usuario crearla vía `/map-process`.

### Paso 9 — Prueba inmediata

Si se creó un skill:

```
Skill `/[nombre]` creado.

¿Lo probamos ahora con un caso real?
```

Si el usuario acepta, lanza una ejecución de prueba con un input que él te dé, luego pregunta si hay que ajustar el skill (añadir un ejemplo, precisar un paso, quitar una regla muy rígida).

## Reglas

- **Método ante todo**: un skill sin método embebido explícito (Paso 2) se rechaza. NUNCA generes un skill genérico.
- **Ejemplos verbatim**: reproduce los ejemplos dados por el usuario palabra por palabra (sin reformulación, aunque sea imperfecto). Encapsulan su gusto.
- **Firecrawl para enriquecer, no para reemplazar**: los métodos públicos complementan el método del usuario, nunca lo sustituyen.
- **Valida el nombre skill** con la regex antes de cualquier creación.
- **Frontmatter skill**: solo `name`, `description` (requeridos), + `license`, `compatibility`, `metadata` (opcionales). Sin `allowed-tools`, sin otros campos.
- **Siempre pedir validación** antes de crear archivos.
- **Siempre vincular ficha ↔ skill** cuando ambos existen, vía wikilinks cruzados.

## Lo que NO haces

- Crear un skill sin ejemplos concretos (Paso 3 obligatorio)
- Generar un skill «buenas prácticas de internet» sin el método del usuario
- Crear en `.opencode/commands/` o `.claude/commands/` (formatos obsoletos)
- Olvidar los wikilinks cruzados ficha ↔ skill
- Lanzar Firecrawl por tu cuenta — solo si el usuario cita explícitamente un método externo
- Escribir el frontmatter con `allowed-tools` (no reconocido para skills, será ignorado)
- Saltar el Paso 2 (captura del método) aunque el usuario tenga prisa — sin método, el skill es inútil
