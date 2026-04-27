---
name: map-process
description: Cartografiar todos los procesos y reflexionar sobre su optimización con IA
---

# Map Process

Guías al usuario para cartografiar todos sus procesos de vida y reflexionar sobre su optimización con IA.

## Antes de comenzar

1. Lee `Segundo Cerebro/2 ROLES/Sobre mi vida/Yo.md` para entender quién es el usuario
2. Verifica si `Segundo Cerebro/3 RECURSOS/Procesos/Cartografia de procesos.md` ya existe

## Proceso

### Paso 1: Exploración de los ámbitos de vida

```
Vamos a cartografiar todos tus procesos — las tareas recurrentes o disparadas que haces regularmente.

Para cada ámbito, dime los procesos que haces:

**Personal:**
- Rutinas diarias (inbox, emails, admin...)
- Salud, deporte, alimentación
- Aprendizaje, lectura

**Profesional:**
- Adquisición (prospección, marketing, contenido...)
- Venta (cotizaciones, calls, closing...)
- Delivery (producción, entregables...)
- Admin (facturación, contabilidad, legal...)

**Vida cotidiana:**
- Compras, casa, organización
- Relaciones, planning familia

Empieza por un ámbito. Lo recorremos completo.
```

Haz preguntas para extraer:
- Las tareas repetitivas
- Las tareas disparadas por un evento
- Las tareas puntuales pero frecuentes

Pide al usuario que se proyecte hora por hora en un día tipo para entender qué hace falta, para verse haciendo acciones.

### Paso 2: Clasificación por temporalidad

Una vez listados los procesos, propón esta clasificación:

```markdown
## Daily
- [Proceso 1]
- [Proceso 2]

## Weekly
- [Proceso 3]

## Monthly
- [Proceso 4]

## On Trigger (evento disparador)
- [Proceso 5] → Trigger: [evento]

## Manual (puntual)
- [Proceso 6]
```

Pide validación y ajustes.

### Paso 3: Creación de los archivos

**Pide validación antes de crear.**

1. Crea `Segundo Cerebro/3 RECURSOS/Procesos/Cartografia de procesos.md` con la vista general:

```markdown
# Cartografía de Procesos

> Última actualización: [FECHA]

## Daily
- [[Proceso - Inbox processing]]
- ...

## Weekly
- [[Proceso - Newsletter]]
- ...

## Monthly
- [[Proceso - Facturación]]
- ...

## On Trigger
- [[Proceso - Nuevo cliente]]
- ...

## Manual
- [[Proceso - Creación video]]
- ...
```

## Paso 4: Recapitulación

```
## Recapitulación

**Procesos cartografiados:** [X]
**Agentes a crear:** [Lista]
**Automatizaciones a crear:** [Lista]

**Próximos pasos:**
1. Usa `/create-skill` para documentar los procesos y crear los skills
2. Usa `/new-automation` para crear los workflows de automatización

¿Por dónde quieres empezar?
```

## Reglas

- Haz preguntas abiertas para hacer emerger los procesos
- No supongas — pide clarificaciones
- Mantén una vista general antes de entrar en el detalle
- Propón ejemplos para destrabar al usuario
- Valida antes de crear archivos
