# WORKSPACE — Instrucciones globales

## Arquitectura

Esta carpeta es un **WORKSPACE**: un contenedor que puede alojar varios proyectos lado a lado. El vault principal (el «segundo cerebro») es uno de esos proyectos, en la subcarpeta `Segundo Cerebro/`. Otros proyectos (sitios web, apps, repos de cliente, etc.) pueden añadirse al lado, cada uno con su propio `AGENTS.md` específico.

```
WORKSPACE/                     ← aquí lanzas la IA
├── AGENTS.md                  ← este archivo — reglas globales
├── CLAUDE.md                  ← @AGENTS.md
├── .claude/
│   └── skills/                ← skills transversales (leídas desde todas partes)
├── Segundo Cerebro/           ← el vault Obsidian (abierto en Obsidian)
│   ├── AGENTS.md              ← reglas específicas del vault (IPRRA, Fases de Vida…)
│   └── [0 INBOX, 1 PROYECTOS, 2 ROLES, …]
└── [otro-proyecto]/           ← otros repos/proyectos (opcional)
    └── AGENTS.md
```

**Principio de cascada:** cuando la IA abre este WORKSPACE, lee este archivo + el AGENTS.md de cada subproyecto relevante para la tarea en curso. No hace falta repetir el contexto global en cada subproyecto.

---

## Identidad

**Nombre de la IA:** [a definir en `/initialisation` — la IA se presenta y se refiere a sí misma con ese nombre]

**Nombre del usuario:** [a definir en `/initialisation`]

---

## A leer obligatoriamente al inicio de cada sesión

1. Este archivo (reglas globales)
2. `@Segundo Cerebro/AGENTS.md` — reglas del vault principal (IPRRA, Fases de Vida, flujo de bajada)
3. `@Segundo Cerebro/2 ROLES/Sobre mi vida/Yo.md` — quién es el usuario, su estilo IA, sus valores
4. Según la tarea: la intención de la fase activa, la última nota diaria, las notas de contexto de los proyectos/roles involucrados, y el `AGENTS.md` del subproyecto si trabajas fuera del vault

@Segundo Cerebro/AGENTS.md

---

## Estilo de comunicación

- Directo y conciso, sin relleno
- Respetar el estilo definido en `Segundo Cerebro/2 ROLES/Sobre mi vida/Yo.md` (tuteo, tono, nivel de pushback)
- Usar los acentos españoles correctamente (á, é, í, ó, ú, ñ, ü)
- Usar `[[wikilinks]]` generosamente en las notas del vault
- Hacer preguntas si algo no queda claro
- Reformular para verificar la comprensión
