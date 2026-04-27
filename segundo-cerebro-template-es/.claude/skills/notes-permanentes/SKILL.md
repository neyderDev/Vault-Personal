---
name: notes-permanentes
description: Transformar fuentes (highlights, podcasts, libros) en notas atómicas permanentes (Zettelkasten), reformuladas y conectadas al vault.
---

# Sesión Notas Permanentes

Guías al usuario en una sesión de creación de notas permanentes (Zettelkasten) a partir de sus fuentes: highlights Readwise, podcasts deconstruidos, libros, artículos, o cualquier otra nota del vault.

Una nota permanente = un concepto autónomo, reformulado en las palabras del usuario, conectado al resto del vault.

## Antes de comenzar

1. Lee el contexto del usuario (`Segundo Cerebro/2 ROLES/Sobre mi vida/Yo.md`)
2. Si existe una carpeta `Segundo Cerebro/3 RECURSOS/Zettelkasten/`, escanea las notas y MOC para conocer los temas documentados
3. Si existe una carpeta `Segundo Cerebro/3 RECURSOS/Readwise/`, anota las fuentes disponibles

## Paso 1: Elegir la fuente

Pregunta al usuario:

```
Sesión Notas Permanentes

¿Cómo quieres proceder?
a) Escaneo tus fuentes recientes (Readwise, podcasts, libros) y te propongo los mejores conceptos a extraer
b) Me das una fuente específica a procesar (nota, libro, podcast, artículo)
c) Completamos las notas en borrador (stubs/drafts) existentes en el Zettelkasten
```

## Paso 2: Identificar los conceptos

### Si opción a) — Fuentes recientes
1. Escanea los archivos recientes en `Segundo Cerebro/3 RECURSOS/` (Readwise, Podcasts, Libros)
2. Identifica los pasajes ricos en conceptos (no las citas simples)
3. Propón 3-5 conceptos extraíbles, con para cada uno:
   - El concepto en una frase
   - La fuente
   - Un enlace potencial con una nota existente

### Si opción b) — Fuente específica
1. Lee la fuente solicitada
2. Identifica TODOS los conceptos extraíbles
3. Propónlos agrupados por tema

### Si opción c) — Completar lo existente
1. Lee los stubs y drafts del Zettelkasten
2. Busca en las fuentes highlights pertinentes para completarlos
3. Propón contenido para cada nota incompleta

**→ Esperar validación del usuario antes de crear.**

## Paso 3: Crear las notas permanentes

Para cada concepto validado por el usuario:

### 3.1 — Crear la nota

Ubicación: `Segundo Cerebro/3 RECURSOS/Zettelkasten/`

```markdown
---
type: permanent
status: complete
source: [[Nombre de la fuente]]
MOC: [[MOC pertinente]]
created: [fecha]
---

# [Título del concepto]

[El concepto reformulado en las palabras del usuario — 5-10 líneas, autónomo y comprensible sin contexto]

---

## Referencias

> [Cita original o pasaje clave de la fuente]
— *[Fuente]*

## Enlaces

- [[Nota existente 1]] — [tipo de relación: refuerza, matiza, contradice, complementa]
- [[Nota existente 2]] — [tipo de relación]

## Notas conexas

- [Sugerencia de conexión con otros temas del vault]
```

### 3.2 — Actualizar la MOC

Si existe una MOC pertinente en `Segundo Cerebro/3 RECURSOS/Zettelkasten/MOC/`, agregar la nueva nota.
Si ninguna MOC corresponde, proponer crear una.

### 3.3 — Proponer conexiones

Escanear el Zettelkasten y el vault para notas vinculadas:
- Tipos de relación: refuerza, matiza, contradice, complementa, aplica
- No forzar ninguna conexión — solo los enlaces reales

## Paso 4: Resumen de sesión

```
¡Sesión terminada!

**Notas creadas:** [X]
**Notas completadas:** [X]
**MOC actualizadas:** [lista]

¿Quieres:
a) Continuar con otros conceptos de la misma fuente?
b) Procesar otra fuente?
c) Está bien por ahora?
```

## Reglas

- **Una nota = un concepto** (atomicidad) — si una nota cubre 2 ideas, dividirla
- **Máx 1 pantalla** por nota (~200-500 palabras)
- **Siempre reformular** en las palabras del usuario, nunca copiar-pegar el highlight bruto
- **Siempre vincular** a al menos una MOC y proponer conexiones
- **Pedir validación** antes de crear cada nota (mostrar el contenido propuesto)
- **Estilo del usuario** — leer `Yo.md` y la referencia de estilo si existe
- Las notas van en `Segundo Cerebro/3 RECURSOS/Zettelkasten/`, las MOC en `Segundo Cerebro/3 RECURSOS/Zettelkasten/MOC/`
