---
name: new-life-phase
description: Cerrar la fase actual y abrir una nueva
---

# Nueva Fase de Vida

Transición hacia una nueva fase de vida con balance de la anterior.

## Argumento

$ARGUMENTS = Nombre de la nueva fase (ej: "Lanzamiento negocio", "Transición", "Foco creativo")

## Proceso

### Paso 1: Identificar la fase actual

Escanea la carpeta `Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/` para encontrar la fase con el número más alto.

Estructura esperada:
```
Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/
├── Fases de Vida.md
└── 1 Mi primera fase/
    └── 1 Intencion.md
```

### Paso 2: Crear el balance de la fase actual

**Lee la intención de la fase actual** para entender los objetivos iniciales.

**Haz preguntas para el balance:**

```
Antes de pasar a la nueva fase, hagamos el balance de "[Nombre fase actual]".

1. ¿Cómo resumirías esta fase en pocas frases?
2. ¿Qué lecciones aprendiste?
3. ¿Cuáles fueron tus momentos favoritos?
4. ¿Cómo vas con tus objetivos?
   - [Objetivo 1 de la intención]: ?
   - [Objetivo 2 de la intención]: ?
5. ¿Qué te gustaría mejorar para la próxima fase?
```

**Crea el archivo balance** `[N] Balance.md` en la carpeta de la fase actual con la plantilla `Segundo Cerebro/_Plantillas/Balance Fase de Vida.md`.

**Marca la intención como terminada:** cambia `status: "active"` a `status: "completed"`.

### Paso 3: Crear la nueva fase

**Calcula el nuevo número:** número actual + 1

**Crea la carpeta:** `Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/[N] [Nombre]/`

**Haz preguntas para la intención:**

```
Ahora, definamos tu intención para "[Nombre nueva fase]".

1. ¿Cuál es tu intención principal para esta fase?
2. Describe tu día ideal durante este periodo.
3. ¿Cuáles son tus 3 objetivos principales?
4. ¿Qué haces cuando estás saturado? ¿disperso? ¿cansado? ¿en flow?
```

**Crea el archivo intención** `[N] Intencion.md` con la plantilla `Segundo Cerebro/_Plantillas/Fase de Vida.md`.

### Paso 4: Actualizar Fases de Vida.md

Añade la nueva fase en la tabla de `Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/Fases de Vida.md` y actualiza la sección "Fase actual".

### Paso 5: Actualizar los plugins Obsidian

**daily-notes.json** - Cambia el folder:
```json
{
  "folder": "2 ROLES/Sobre mi vida/Fases de Vida/[N] [Nombre]",
  "template": "_Plantillas/Nota Diaria.md",
  "autorun": false
}
```

**plugins/calendar/data.json** - Cambia el weeklyNoteFolder:
```json
{
  ...
  "weeklyNoteFolder": "2 ROLES/Sobre mi vida/Fases de Vida/[N] [Nombre]",
  ...
}
```

### Paso 6: Confirmación

```
Fase [N-1] "[Nombre anterior]" cerrada.
Fase [N] "[Nuevo nombre]" creada.

Archivos creados/modificados:
- Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/[N-1] .../[N-1] Balance.md
- Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/[N-1] .../[N-1] Intencion.md (status: completed)
- Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/[N] .../[N] Intencion.md
- Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/Fases de Vida.md
- .obsidian/daily-notes.json
- .obsidian/plugins/calendar/data.json

Reinicia Obsidian para que los cambios surtan efecto.
```

## Notas

- Siempre pedir confirmación antes de crear los archivos
- El balance puede hacerse de manera interactiva o completarse más tarde
- Si es la primera fase, no hay balance que hacer
