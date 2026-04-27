---
name: done
description: Fin de sesión — extracción, logs, actualización de contextos
---

# Fin de Sesión — Cortex

Cierra la sesión extrayendo la información importante y actualizando el vault según el flujo de bajada en cascada.

## Proceso

### Paso 1: Análisis de la conversación

Relee la conversación de esta sesión y extrae los **5 tipos de información**:

1. **Decisiones** — Elecciones tomadas que afectan los procesos o la organización
   - Ej: "Vamos con NocoDB para el CRM", "Detengo este proyecto"
2. **Preferencias** — Feedback del usuario sobre el comportamiento del agente
   - Ej: "Sé más directo", "No me pidas validar cada vez"
3. **Hechos** — Información factual nueva
   - Ej: "Nuevo cliente firmado", "El precio cambió", "Tiene 30 personas en su equipo"
4. **Contradicciones** — Incoherencias entre lo documentado en el vault y lo dicho
   - Ej: La nota del proyecto dice "deadline marzo" pero hablamos de "deadline junio"
5. **Recursos** — Enlaces, referencias, herramientas, conceptos mencionados para documentar

Identifica también:
- **Archivos creados o modificados** durante la sesión
- **Todos completados** (tareas que terminamos y son marcables en algún lado)
- **Próximos pasos** identificados pero aún no realizados

### Paso 2: Detectar la fase activa

```bash
ls -d "Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/"*/ | sort -V | tail -1
```

### Paso 3: Log en la nota diaria (NIVEL 2 — OBLIGATORIO)

Encuentra o crea la nota diaria de hoy en la fase activa:
- Ruta: `Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/[Fase activa]/[YYYY-MM-DD].md`
- Si no existe, créala con la plantilla `Segundo Cerebro/_Plantillas/Nota Diaria.md`

Agrega al final de la nota:

```markdown
---

## Logs IA / Sesión [HH:MM]

**Realizado:**
- [Acción 1]
- [Acción 2]

**Extracciones:**
- Decisiones: [lista de decisiones tomadas]
- Hechos: [lista de hechos nuevos aprendidos]
- Preferencias: [feedback sobre el comportamiento IA]
- Contradicciones: [incoherencias detectadas y resueltas]
- Recursos: [enlaces, herramientas, conceptos a retener]

**Archivos modificados:**
- `[ruta/archivo1.md]`
- `[ruta/archivo2.md]`

**Próximos pasos:**
- [ ] [TODO 1]
- [ ] [TODO 2]
```

### Paso 4: Actualización de las notas de contexto (NIVEL 3 — OBLIGATORIO, sin validación)

Para cada extracción de tipo Decisión, Hecho o Contradicción que concierne a un proyecto o rol:

1. **Lee la nota de contexto** del proyecto/rol involucrado
2. **Verifica si la info ya está presente** o si contradice algo
3. **Actualiza directamente** la nota:
   - `Segundo Cerebro/1 PROYECTOS/[Proyecto]/[Proyecto].md` → Progreso, roadmap, estado
   - `Segundo Cerebro/2 ROLES/[Rol]/[Rol].md` → Nuevas infos, responsabilidades

Si se detecta una **contradicción**: resuélvela a favor de lo dicho en la sesión (la info más reciente gana). Anota en la nota diaria qué contradicción se resolvió.

### Paso 5: Marcar los todos completados

Busca en las notas del vault (notas semanales, notas de proyecto) los todos realizados durante esta sesión. Márcalos (`- [x]`).

### Paso 6: Actualización del contexto personal (NIVEL 4 — con validación)

Si emergieron extracciones de tipo Preferencia o información personal importante:

Verifica si hacen falta actualizaciones en:
- `Segundo Cerebro/2 ROLES/Sobre mi vida/Yo.md` → Estilo IA, valores, nuevas infos personales
- `Fases de Vida/[Activa]/[N] Intencion.md` → Progreso en los objetivos

Si algún cambio es pertinente, muestra el diff y pide validación:

```
Propongo actualizar [archivo]:

- Agregar: [contenido]
- Modificar: [antiguo] → [nuevo]

¿OK?
```

Si no hace falta ningún cambio, no proponer nada.

### Paso 7: Confirmación

```
¡Sesión logueada!

NIVEL 2 — Nota diaria: [fecha] actualizada
NIVEL 3 — Contextos actualizados: [lista de archivos modificados]
NIVEL 4 — Contexto personal: [actualizado / sin cambios]

Extracciones:
- X decisiones
- X hechos
- X preferencias
- X contradicciones resueltas
- X recursos

¡Hasta la próxima!
```

## Notas

- NIVEL 3 (proyectos/roles) se aplica directamente — sin validación
- NIVEL 4 (Yo.md, intención) requiere validación
- Ser conciso en los logs (sin relleno)
- Usar enlaces `[[wikilinks]]` cuando sea pertinente
- Si la sesión fue muy corta (solo una pregunta), hacer un log mínimo
