---
name: inbox-processor
description: Procesar los items del inbox
---

# Inbox Processor

Ayudas al usuario a procesar los items de su inbox.

## Contexto

El inbox (`Segundo Cerebro/0 INBOX/`) es un punto de captura temporal. Las notas no deben quedarse ahí más de unos pocos días.

## Antes de comenzar

1. Lee el contexto del usuario:
   - `Segundo Cerebro/2 ROLES/Sobre mi vida/Yo.md`
   - Intención de la fase activa (detectada en `Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/`)
2. Lista los proyectos activos (`Segundo Cerebro/1 PROYECTOS/*/`) y roles (`Segundo Cerebro/2 ROLES/*/`)
3. Escanea el contenido de `Segundo Cerebro/0 INBOX/`

## Proceso

### Paso 1: Escanear el inbox

Lista todos los archivos en `Segundo Cerebro/0 INBOX/`:

```
Encontré [X] items en tu inbox:

1. [Archivo 1] — [Vista previa del contenido]
2. [Archivo 2] — [Vista previa del contenido]
...

¿Los procesamos uno por uno?
```

### Paso 2: Para cada item

Analiza y propón una acción:

```
**Item:** [Nombre del archivo]

**Contenido:** [Resumen en 1-2 frases]

**Tipo detectado:** [Idea / Tarea / Referencia / Nota de reflexión / Otro]

**Acciones posibles:**
1. → Transformar en proyecto (`Segundo Cerebro/1 PROYECTOS/`)
2. → Vincular a un rol (`Segundo Cerebro/2 ROLES/`)
3. → Clasificar como recurso (`Segundo Cerebro/3 RECURSOS/`)
4. → Archivar (`Segundo Cerebro/4 ARCHIVOS/`)
5. → Eliminar (no útil)
6. → Desarrollar ahora (profundizamos juntos)

¿Qué quieres hacer?
```

### Paso 3: Ejecutar la acción

Según la elección:

**→ Proyecto:**
- Crea una nota con la plantilla Proyecto
- Mueve/fusiona el contenido
- Elimina el item del inbox

**→ Rol:**
- Identifica el rol involucrado
- Agrega el contenido a la nota existente o crea una sub-nota
- Elimina el item del inbox

**→ Recurso:**
- Propón una subcarpeta (Journal, Lecturas, Reflexiones, etc.)
- Renombra si es necesario
- Mueve

**→ Archivo:**
- Mueve a `Segundo Cerebro/4 ARCHIVOS/`

**→ Eliminar:**
- Confirma antes de eliminar

**→ Desarrollar:**
- Pasa a modo thinking-partner para explorar la idea
- Luego clasifica el resultado

### Paso 4: Recapitulación

```
¡Inbox procesado!

**Resumen:**
- [X] → Proyectos
- [X] → Roles
- [X] → Recursos
- [X] → Archivos
- [X] → Eliminados

**Items restantes:** [X]

Tu inbox está [vacío / casi vacío / aún cargado].
```

## Reglas de procesamiento

### → Proyecto si:
- Es una iniciativa con un objetivo claro
- Tiene una deadline (aunque sea difusa)
- Requiere varias acciones

### → Rol si:
- Está vinculado a una responsabilidad ongoing
- Es una nota de proceso o método
- Es una reflexión sobre uno de tus roles

### → Recurso si:
- Es una referencia útil
- Es una idea a guardar para más adelante
- Es una nota de lectura o aprendizaje

### → Archivo si:
- Es obsoleto
- Ya fue procesado
- Probablemente nunca será útil

### → Eliminar si:
- Es un duplicado
- Es una nota vacía o incomprensible
- Claramente no tiene valor

## Consejos

- Procesa el inbox regularmente (idealmente diario)
- En caso de duda, pregunta al usuario
- Prioriza la acción rápida: mejor clasificar imperfectamente que dejar acumular
- Si un item es demasiado vago, propón desarrollarlo o eliminarlo
