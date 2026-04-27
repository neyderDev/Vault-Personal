---
name: weekly-review
description: Weekly review — balance + priorización por energía
---

# Weekly Review

Balance de la semana, carry-forward de las tareas no completadas, organización por energía, priorización.

## Proceso

### Paso 1: Leer el contexto
Lee `Segundo Cerebro/2 ROLES/Sobre mi vida/Yo.md` para entender al usuario. Lee también las notas diarias de la semana en la fase activa para tener el contexto de las sesiones recientes.

### Paso 2: Detectar la fase activa y la semana
```bash
PHASE_DIR=$(ls -d "Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/"*/ 2>/dev/null | sort -V | tail -1)
PHASE_NAME=$(basename "$PHASE_DIR")
CURRENT_WEEK=$(date +%Y-W%V)
PREV_WEEK=$(date -v-7d +%Y-W%V 2>/dev/null || date -d "7 days ago" +%Y-W%V)
echo "Fase: $PHASE_NAME | Semana: $CURRENT_WEEK | Anterior: $PREV_WEEK"
```

### Paso 3: Carry-forward de las tareas no completadas
Leer la nota semanal anterior (`$PREV_WEEK.md`) en la fase activa. Extraer todas las líneas `- [ ]` (tareas no completadas). Conservarlas para re-inyectar en la nueva nota. Si la nota anterior no existe, saltar este paso.

### Paso 4: Escanear la actividad de la semana
```bash
find . -type f -name "*.md" -mtime -7 2>/dev/null | grep -v ".git" | head -50
```
Escanear en particular las carpetas `Segundo Cerebro/1 PROYECTOS/`, `Segundo Cerebro/2 ROLES/`, `Segundo Cerebro/0 INBOX/`. Presentar un resumen rápido de lo que se movió.

### Paso 5: Brain dump
Hacer la pregunta:
> ¿Cómo te fue la semana? ¿Qué avanzó, qué bloqueó, qué emergió?

Esperar la respuesta. Extraer los elementos clave.

### Paso 6: Organizar por energía
Clasificar TODAS las tareas (carry-forward + nuevas) en 3 categorías:
- **Deep Focus**: trabajo técnico, escritura larga, aprendizaje profundo, reflexión estratégica
- **Creativo**: contenido, diseño, ideación, videos, presentaciones, brainstorming
- **Admin**: emails, contabilidad, organizacional, logística, reuniones, ordenar

Agrupar por proyecto/rol dentro de cada categoría. Presentar la clasificación y esperar validación.

### Paso 7: Prioridades de la semana siguiente
Preguntar:
> ¿Cuáles son tus 2-3 prioridades para la próxima semana?

### Paso 8: Generar la nota semanal
Crear `YYYY-WXX.md` en la fase activa con este formato:

```markdown
---
type: weekly
week: YYYY-WXX
phase: "[Phase name]"
---
# YYYY-WXX (DD-DD mes)

## Balance
- Avanzado: ...
- Bloqueado: ...
- Emergente: ...

## Deep Focus
### [[Proyecto o Rol]]
- [ ] Tarea

## Creativo
### [[Proyecto o Rol]]
- [ ] Tarea

## Admin
### [[Proyecto o Rol]]
- [ ] Tarea

## Preguntas abiertas

## Próximos vencimientos
```

### Paso 9: Confirmación
Mostrar un resumen: número de tareas carry-forward, nuevas tareas, repartición Deep Focus / Creativo / Admin, top 2-3 prioridades.

## Output Style
- En español
- Conciso, sin relleno
- Interactivo (espera las respuestas)
- Sin emojis
