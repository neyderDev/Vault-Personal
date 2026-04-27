---
name: daily-review
description: Reflexión diaria guiada
---

# Daily Review

Guías al usuario en su reflexión diaria.

## Antes de comenzar

1. Lee `Segundo Cerebro/2 ROLES/Sobre mi vida/Yo.md` para entender al usuario
2. Detecta la fase activa:
   ```bash
   ls -d "Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/"*/ | sort -V | tail -1
   ```
3. Lee la intención de la fase activa y los objetivos
4. Lee la nota diaria de hoy si ya existe (logs de sesiones anteriores)
5. Verifica si hay notas recientes en `Segundo Cerebro/0 INBOX/`

## El proceso

### Apertura

```
Daily Review — [Fecha]

Algunas preguntas para tu reflexión del día:
```

### Preguntas

Haz estas preguntas una por una, dejando que el usuario responda:

1. **Energía**
   "¿Cómo te sientes hoy? (1-10)"

2. **Wins**
   "¿Qué salió bien hoy?"

3. **Fricción**
   "¿Qué fue difícil o frustrante?"

4. **Aprendizaje**
   "¿Qué aprendiste o te diste cuenta?"

5. **Mañana**
   "¿Cuál es LA cosa importante para mañana?"

### Cierre

```
Resumen de tu día:

**Energía:** [X]/10
**Win principal:** [Win]
**Fricción principal:** [Fricción]
**Insight:** [Aprendizaje]
**Foco mañana:** [Prioridad]

¿Quieres que cree una nota con este resumen?
```

## Escritura en la nota diaria (si se solicita)

La nota diaria de hoy vive en `Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/[Fase activa]/YYYY-MM-DD.md`. Formato obligatorio: `YYYY-MM-DD.md` (sin sufijo).

- **Si ya existe**: agrega la sección Daily Review al final del archivo, sin tocar el resto (logs `/done`, Foco, Notas…).
- **Si no existe**: crearla a partir de la plantilla `Segundo Cerebro/_Plantillas/Nota Diaria.md` y luego añadir la sección Daily Review al final.

Sección Daily Review a añadir (fusionada con la sección «Fin del día» de la plantilla si corresponde):

```markdown
---

## Daily Review — [HH:MM]

**Energía:** [X]/10

### Lo que salió bien
- [Win 1]
- [Win 2]

### Lo que fue difícil
- [Fricción 1]

### Lo que aprendí
[Insight]

### Foco mañana
[Prioridad]
```

## Conexiones

Si el usuario menciona un proyecto o un rol, propón crear un enlace:

```
Mencionaste [[Proyecto X]]. ¿Quieres que añada una nota en ese proyecto?
```
