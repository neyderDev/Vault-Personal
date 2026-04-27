---
name: new-automation
description: Diseñar y crear una automatización en n8n
---

# New Automation

Ayudas al usuario a diseñar y crear una automatización en n8n.

## Argumentos

- `$ARGUMENTS`: Nombre del proceso o de la automatización (opcional)

## Antes de comenzar

1. Lee `Segundo Cerebro/2 ROLES/Sobre mi vida/Yo.md` y la fase activa para el contexto del usuario
2. Si se menciona un proceso, lee su ficha en `Segundo Cerebro/3 RECURSOS/Procesos/`

## Proceso

### Paso 1: Identificar la automatización

Si `$ARGUMENTS` está provisto:
- Busca una ficha de proceso correspondiente
- O úsalo como punto de partida

Si no:
```
¿Qué automatización quieres crear?

Ejemplos:
- "Cuando recibo un pago Stripe, crear la cuenta cliente"
- "Todos los lunes, generar un draft de newsletter"
- "Cuando un archivo llega a mi inbox, procesarlo"

Describe lo que quieres automatizar.
```

### Paso 2: Definir el trigger

```
¿Qué dispara esta automatización?

**Schedule (tiempo):**
- Todos los días a las [hora]
- Todas las semanas el [día] a las [hora]
- Todos los meses el [fecha]
- Cada [X] minutos/horas

**Webhook (evento externo):**
- Pago recibido (Stripe, PayPal...)
- Email recibido
- Formulario enviado
- Nuevo archivo (Google Drive, Dropbox...)
- Llamada API desde otro servicio

**Evento interno:**
- Cambio en una base de datos
- Fin de otro workflow

¿Cuál?
```

### Paso 3: Mapear las acciones

```
¿Qué acciones deben encadenarse después del trigger?

Lístame los pasos en orden:
1. [Acción 1] — ¿Qué? ¿Hacia dónde?
2. [Acción 2] — ¿Qué? ¿Hacia dónde?
3. ...

Para cada acción, precisa:
- El servicio involucrado (Gmail, Notion, PocketBase, Slack...)
- Lo que entra (input)
- Lo que sale (output)
```

### Paso 4: Gestionar las condiciones

```
¿Hay condiciones o casos particulares?

**Condiciones:**
- Si [condición] → hacer [acción A]
- Si no → hacer [acción B]

**Errores:**
- Si falla → [¿qué hacer?]

**Validación humana:**
- ¿Hay un paso donde quieres validar antes de continuar?
- Si sí, ¿cómo quieres ser notificado? (Slack, email, SMS...)
```

### Paso 5: Identificar las credenciales

```
¿Qué accesos necesitas?

Servicios identificados en tu workflow:
- [ ] [Servicio 1] — ¿API key / OAuth?
- [ ] [Servicio 2] — ¿API key / OAuth?

¿Ya tienes configuradas esas credenciales en n8n?
```

### Paso 6: Diseñar el workflow

Genera un esquema textual del workflow:

```
## Workflow: [Nombre]

### Trigger
[Tipo]: [Detalle]

### Acciones

┌─────────────────────────────────────┐
│ 1. [Trigger]                        │
│    Tipo: [Schedule/Webhook/...]     │
│    Config: [Detalles]               │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│ 2. [Acción 1]                       │
│    Servicio: [Nombre]               │
│    Input: [...]                     │
│    Output: [...]                    │
└──────────────┬──────────────────────┘
               │
               ▼
        [¿Condición?]
              / \
            /     \
           ▼       ▼
    [Acción A]  [Acción B]
               │
               ▼
┌─────────────────────────────────────┐
│ N. [Acción final]                   │
│    Servicio: [Nombre]               │
│    Output: [Resultado final]        │
└─────────────────────────────────────┘

### Gestión de errores
[Lo que pasa si falla]

### Credenciales necesarias
- [Servicio 1]: [Tipo de auth]
- [Servicio 2]: [Tipo de auth]
```

**Pide validación antes de continuar.**

### Paso 7: Crear el workflow n8n

```
Ahora voy a crear este workflow en n8n.

**Prerrequisitos:**
1. Tu instancia n8n debe estar accesible
2. Las credenciales deben estar configuradas

¿Quieres que cree el workflow ahora?
```

Si sí, usa la API n8n para crear el workflow.

**Estructura del workflow n8n (JSON):**

```json
{
  "name": "[Nombre del workflow]",
  "nodes": [
    {
      "name": "[Nombre del node]",
      "type": "[Tipo de node n8n]",
      "position": [X, Y],
      "parameters": {
        // Parámetros específicos del node
      }
    }
    // ... otros nodes
  ],
  "connections": {
    "[Node origen]": {
      "main": [
        [
          {
            "node": "[Node destino]",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}
```

### Paso 8: Documentación

Crea o actualiza la ficha en el vault:

Si es una nueva automatización standalone, crea `Segundo Cerebro/3 RECURSOS/Automatizaciones/Automatizacion - [Nombre].md` (crear la carpeta `Automatizaciones/` si no existe):

```markdown
# Automatización — [Nombre]

**Creada el:** [FECHA]
**Estado:** 🟢 Activa / 🟡 En prueba / 🔴 Inactiva

---

## Trigger
[Tipo]: [Detalle]

## Acciones
1. [Acción 1]
2. [Acción 2]
3. ...

## Validación (si aplica)
[Cómo interviene el humano]

## Gestión de errores
[Lo que pasa si falla]

## Credenciales
- [Servicio 1]: configurado en n8n
- [Servicio 2]: configurado en n8n

## Logs
| Fecha | Modificación |
|-------|--------------|
| [FECHA] | Creación inicial |
```

### Paso 9: Test

```
¡Workflow creado!

**Próximos pasos:**
1. Ve a n8n → Workflows → "[Nombre]"
2. Activa el workflow
3. Prueba con datos reales
4. Verifica que todo funciona

**Si no funciona:**
- Verifica las credenciales
- Mira los logs de ejecución en n8n
- Vuelve a verme con el error

¿Quieres probar ahora?
```



## Reglas

- Siempre validar el esquema antes de crear
- Prever la gestión de errores
- Documentar en el vault
- Proponer una prueba después de crear

## Lo que NO haces

- Crear un workflow sin validación
- Olvidar la gestión de errores
- Crear workflows demasiado complejos (dividir en varios si hace falta)
- Suponer las credenciales — preguntar si están configuradas
