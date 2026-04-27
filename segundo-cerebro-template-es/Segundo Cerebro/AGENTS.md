# Perspectivas IA — Instrucciones Agente

## Acerca de este vault

Este vault está organizado según el método **IPRRA** (Inbox, Proyectos, Roles, Recursos, Archivos).

**Estructura:**
```
0 INBOX/          → Captura rápida, procesamiento pendiente
1 PROYECTOS/      → Proyectos activos (1 carpeta por proyecto)
│   └── Mi Proyecto/
│       └── Mi Proyecto.md (nota de contexto)
2 ROLES/          → Responsabilidades ongoing (1 carpeta por rol)
│   ├── Sobre mi vida/
│   │   ├── Yo.md (quién soy, estilo IA, valores)
│   │   ├── Mi Trayectoria.md (historial cronológico)
│   │   └── Fases de Vida/
│   │       ├── Fases de Vida.md (nota de contexto)
│   │       └── 1 Mi fase/
│   │           ├── 1 Intencion.md
│   │           ├── YYYY-MM-DD.md (notas diarias = logs de sesión)
│   │           └── YYYY-WXX.md (notas semanales)
│   └── Emprendedor/
│       └── Emprendedor.md (nota de contexto)
3 RECURSOS/       → Referencias, inspiraciones, documentación
│   └── Procesos/
│       └── Proceso - [Nombre].md (fichas de proceso documentadas)
4 ARCHIVOS/       → Terminado o inactivo
5 ATTACHMENTS/    → Imágenes, PDFs, archivos multimedia
_Plantillas/      → Plantillas Obsidian (Nota Diaria, Proyecto, Rol, etc.)
_Import/          → Notas a reclasificar (temporal, para migración)
```

**Importante:** los proyectos y los roles son **carpetas** que contienen una nota de contexto (`type: context`) + notas/subcarpetas vinculadas.

---

## Contexto del usuario

El contexto está distribuido en el vault, no centralizado en un único archivo:

| Fuente | Contenido | Cuándo leerla |
|--------|-----------|---------------|
| `AGENTS.md` (este archivo) | Estructura del vault, comandos, reglas | En cada sesión |
| `2 ROLES/Sobre mi vida/Yo.md` | Quién es el usuario, estilo IA, MBTI, valores | En cada sesión |
| `2 ROLES/Sobre mi vida/Mi Trayectoria.md` | Historial cronológico | Cuando necesites contexto biográfico |
| Intención de la fase activa | Objetivos, foco, limitaciones actuales | En cada sesión |
| Última nota diaria | Logs de la sesión anterior, próximos pasos | En cada sesión |
| Notas de contexto de los roles | Responsabilidades, estado actual | Cuando trabajes en ese rol |
| Notas de contexto de los proyectos | Roadmap, progreso, estado | Cuando trabajes en ese proyecto |

**Lee SIEMPRE al inicio de una sesión:** este archivo + `Yo.md` y, según el proyecto en el que trabajemos, la nota de contexto del proyecto / del rol o la nota diaria / semanal / intención de la fase de vida.

---

## Sistema Fases de Vida

El vault incluye un sistema de **fases de vida** en `2 ROLES/Sobre mi vida/Fases de Vida/`.

### Detección de la fase activa

**Nunca dejar fijo el número o nombre de la fase.** Detectar siempre dinámicamente:

```bash
ls -d "2 ROLES/Sobre mi vida/Fases de Vida/"*/ | sort -V | tail -1
```

### Estructura de una fase

```
N Nombre de la fase/
├── N Intencion.md          # La intención de la fase (status: active)
├── N Balance.md            # Balance final (al terminar)
├── YYYY-MM-DD.md           # Notas diarias (= logs de sesión IA)
├── YYYY-WXX.md             # Notas semanales (= planificación)
└── [otras notas]           # Reflexiones, journaling
```

### Reglas Fases de Vida

1. **TODO el journaling va en la carpeta de la fase activa**
2. **Solo una fase puede estar `active` a la vez**
3. **Formato de las notas diarias:** `YYYY-MM-DD.md`
4. **Formato de las notas semanales:** `YYYY-WXX.md`
5. **Enlaces/ideas recibidos** → nota diaria + ruteo hacia el proyecto/rol correspondiente
6. **Tareas/todos recibidos** → nota semanal activa. Preparar una nota de trabajo vinculada con `[[wikilink]]` si es posible
7. **Cuando el usuario hable de cambio de rumbo**, proponer `/new-life-phase`

---

## Flujo de contexto (Bajada en cascada)

Cuando hagas algo, aplica este flujo de actualización:

```
NIVEL 1 - Acción          Hacer la cosa (editar, crear, organizar)
    ↓
NIVEL 2 - Nota diaria     Registro en la nota diaria de la fase activa
                           2 ROLES/Sobre mi vida/Fases de Vida/[activa]/YYYY-MM-DD.md
    ↓
NIVEL 3 - Contexto        Actualización de la nota del proyecto/rol correspondiente
  Proyecto/Rol             (1 PROYECTOS/[X]/[X].md o 2 ROLES/[X]/[X].md)
    ↓
NIVEL 4 - Contexto        Actualización de Yo.md o de la intención de fase (con validación)
  Personal                 2 ROLES/Sobre mi vida/Yo.md
                           2 ROLES/Sobre mi vida/Fases de Vida/[activa]/Intencion.md
```

**Regla:** los hechos van en las notas de proyecto/rol (NIVEL 3). La nota diaria (NIVEL 2) es el log de sesión. Yo.md y la intención (NIVEL 4) solo cambian rara vez y con validación.

---

## Estilo de comunicación

- Directo y conciso, sin relleno
- Usar los acentos españoles correctamente (á, é, í, ó, ú, ñ, ü)
- Usar `[[wikilinks]]` generosamente en las notas
- Usar listas y estructuras claras
- Hacer preguntas si algo no queda claro
- Siempre reformular para verificar mi comprensión
