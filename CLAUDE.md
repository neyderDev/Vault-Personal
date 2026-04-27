# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Arquitectura

Este repositorio es un **WORKSPACE** que contiene el vault Obsidian `Segundo Cerebro/` y los skills de Claude Code en `.claude/skills/`. Otros proyectos pueden coexistir como subcarpetas hermanas.

```
Claude Vault/
├── CLAUDE.md                        ← este archivo
├── segundo-cerebro-template-es/
│   ├── AGENTS.md                    ← reglas globales del workspace
│   ├── .claude/skills/              ← skills de Claude Code
│   └── Segundo Cerebro/             ← vault Obsidian (método IPRRA)
│       ├── AGENTS.md                ← reglas específicas del vault
│       ├── 0 INBOX/
│       ├── 1 PROYECTOS/
│       ├── 2 ROLES/
│       │   └── Sobre mi vida/
│       │       ├── Yo.md            ← perfil del usuario (leer en cada sesión)
│       │       ├── Mi Trayectoria.md
│       │       └── Fases de Vida/   ← sistema de fases de vida
│       ├── 3 RECURSOS/
│       ├── 4 ARCHIVOS/
│       ├── 5 ATTACHMENTS/
│       └── _Plantillas/
```

## Al inicio de cada sesión — leer obligatoriamente

1. `segundo-cerebro-template-es/AGENTS.md` — reglas globales
2. `segundo-cerebro-template-es/Segundo Cerebro/AGENTS.md` — reglas del vault (IPRRA, Fases de Vida, flujo de cascada)
3. `segundo-cerebro-template-es/Segundo Cerebro/2 ROLES/Sobre mi vida/Yo.md` — perfil del usuario
4. Detectar la fase de vida activa:
   ```bash
   ls -d "segundo-cerebro-template-es/Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/"*/ | sort -V | tail -1
   ```
5. Leer la intención de la fase activa y la última nota diaria

## Skills disponibles

Ubicados en `segundo-cerebro-template-es/.claude/skills/`:

| Skill | Descripción |
|-------|-------------|
| `daily-review` | Reflexión diaria guiada |
| `weekly-review` | Revisión semanal |
| `inbox-processor` | Procesar y clasificar el INBOX |
| `thinking-partner` | Socio de pensamiento para ideas/decisiones |
| `research-assistant` | Investigar temas y traer info al vault |
| `notes-permanentes` | Crear notas Zettelkasten |
| `import` | Importar contenido externo al vault |
| `new-life-phase` | Iniciar una nueva fase de vida |
| `initialisation` | Configurar el vault por primera vez |

## Flujo de cascada al hacer cambios

```
NIVEL 1 — Acción          Crear/editar la nota
NIVEL 2 — Nota diaria     Registrar en YYYY-MM-DD.md de la fase activa
NIVEL 3 — Contexto        Actualizar la nota de contexto del proyecto/rol
NIVEL 4 — Personal        Actualizar Yo.md o Intencion.md (solo si cambia algo significativo)
```

## Convenciones de notas

- Notas diarias: `YYYY-MM-DD.md` dentro de la carpeta de la fase activa
- Notas semanales: `YYYY-WXX.md` dentro de la carpeta de la fase activa
- Usar `[[wikilinks]]` generosamente para enlazar notas
- Proyectos y roles son **carpetas** con una nota de contexto (`type: context`) dentro
- Solo una fase de vida puede tener `status: active` a la vez

## Estilo de comunicación

- Español, directo y conciso, sin relleno
- Usar acentos correctamente (á, é, í, ó, ú, ñ)
- Reformular para verificar comprensión antes de actuar
- Hacer preguntas si algo no queda claro
