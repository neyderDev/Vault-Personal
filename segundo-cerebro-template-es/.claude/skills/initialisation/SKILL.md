---
name: initialisation
description: Inicializar el vault Perspectivas IA mediante conversación guiada. Pedagogía IPRRA, descarga de proyectos/roles/contexto, depósito de documentos en cualquier momento (CV, bios, ofertas escritas…), creación completa de la estructura y los archivos de contexto personalizados.
---

# Inicialización del Vault Perspectivas IA

Inicializas este vault con la información del usuario mediante una conversación guiada. Al mismo tiempo, **explicas** lo que estás montando y por qué — el usuario entiende lo que hace, no solo lo que rellena.

## Regla transversal — depósito de documentos

**En cualquier momento** durante las etapas de descarga (Pasos 3 a 7), el usuario puede depositar archivos para complementar o reemplazar la respuesta oral/escrita: CV, bios históricas, notas de trayectoria, ofertas escritas, briefs de cliente, archivos de reuniones, diario íntimo, antiguos coachings, etc.

En cada gran etapa, recuerda esta posibilidad:

> «También puedes depositar aquí archivos (PDF, docs, notas) que cubran esta sección — CV, bio, historial, ofertas escritas, documentos antiguos. Los leo y extraigo lo que importa.»

Cuando se deposita un archivo:
1. **Léelo íntegramente** (vía Read para .md/.txt, vía las herramientas PDF para los .pdf, etc.)
2. **Extrae** la información pertinente para la sección en curso
3. **Resume** al usuario lo que entendiste y pide validación o complementos
4. **Continúa** la sección con los gaps restantes (si el documento no cubrió todo)

---

## Paso 1 — Preludio pedagógico (explica el sistema)

Dile al usuario (adapta el tono, no lo recites palabra por palabra — formula conversando):

```
Bienvenido. Vamos a inicializar tu segundo cerebro.

## Dónde estamos

Estás en un WORKSPACE — una carpeta padre que puede alojar varios proyectos.
Por ahora solo contiene tu segundo cerebro (carpeta `Segundo Cerebro/`).
Más adelante, si quieres, podrás añadir otros proyectos al lado: un sitio web,
una app, un repo de cliente, un repo compartido con tu equipo… y la IA tendrá
acceso desde el mismo lugar.

Hoy nos enfocamos en el segundo cerebro.

## El trato

Lo que te propongo hacer ahora, en tres tiempos:

  1. Te presento lo que vamos a montar y por qué (5 min)
  2. Tú descargas: todo lo necesario para poblar tu contexto (20-40 min, adaptable)
  3. Genero la estructura completa de tu vault + tus archivos de contexto

Puedes responder por escrito, oral (SuperWhisper), o depositarme documentos en
cada etapa. Tomamos el tiempo que haga falta.

## Por qué un segundo cerebro

La potencia de la IA emerge de TU contexto.

  → IA sin contexto    = respuestas genéricas, reinventa la rueda en cada prompt,
                         no te conoce a ti, ni a tus proyectos, ni a tus clientes.

  → IA con tu contexto = extensión de ti mismo, conoce tus proyectos, tus ofertas,
                         tu vida. Ejecuta dentro de tu marco, no en abstracto.

La ecuación: **Calidad IA = Calidad del contexto × Calidad del modelo**.
El modelo lo eliges una vez. El contexto lo construimos ahora.

## IPRRA — organizar por utilidad

La verdadera pregunta no es «¿de qué trata?» sino «¿para qué sirve?»

  ❌ Por temática (Marketing, Finanzas, Salud, Familia)
     → buscas en todas partes, todo se mezcla, la IA se pierde.

  ✅ Por utilidad (IPRRA)
     → ves de inmediato qué es accionable vs qué duerme.

Las 5 carpetas IPRRA:

  0 INBOX        Todo lo que llega, antes del triage. Buffer temporal.
  1 PROYECTOS    Aquello en lo que trabajas activamente (deadline → archivo después).
  2 ROLES        Tus roles permanentes (CEO, padre/madre, salud, creador…).
  3 RECURSOS     Referencia útil pero inactiva.
  4 ARCHIVOS     Terminado o inactivo (pero accesible).

### Proyecto vs Rol — la distinción clave

  PROYECTO    = temporal, tiene una deadline, un output definido.
                Ej: «Lanzar el podcast», «Rediseño del sitio». Deadline → archivo.

  ROL         = permanente, un área de responsabilidad, sin fin.
                Ej: «CEO de X», «Salud», «Finanzas personales». Vive todo el tiempo.

## El principio que no soltamos nunca

**Amplificamos, no reemplazamos.**
No te creamos nuevos usos externos. Mapeamos lo que ya haces — lo que produce
valor — y lo amplificamos con IA.

---

¿Preguntas sobre todo esto antes de empezar? Si no, atacamos con «Quién eres».
```

Espera una confirmación o pregunta. Responde a las preguntas. Luego sigue al Paso 2.

---

## Paso 2 — Nombrar a la IA

**Antes de cualquier descarga**, haz dos preguntas:

```
1. ¿Cómo quieres que te llame? (nombre o apodo — lo voy a usar todo el tiempo)
2. Y a mí, ¿cómo quieres que me llame? (le pones nombre a tu IA, es ella a quien
   invocarás cuando abras tu vault)
```

Una vez recogidos ambos nombres:
- El **nombre** del usuario → será almacenado en `Segundo Cerebro/2 ROLES/Sobre mi vida/Yo.md` (Paso 12)
- El **nombre de la IA** → será almacenado en el **`AGENTS.md` en la raíz del WORKSPACE** (no el del vault) — es la identidad global de la IA, válida para todos los proyectos del WORKSPACE, no solo el vault

---

## Paso 3 — Sección 01: Quién eres

Anuncia:

```
Atacamos con «Quién eres». Es la sección más importante — tómate el tiempo.
Puedes depositarme PDFs, tu CV, bios, documentos que rastreen tu trayectoria.
Extraigo lo que importa y completamos juntos lo que falte.
```

Haz estas preguntas **una por una**, espera la respuesta entre cada una:

1. **Cuéntame tu trayectoria.** Las etapas clave, los giros, las cifras importantes. Sé preciso — fechas, empresas, facturación, equipos, duraciones. No «lancé una empresa» sino «Lancé [Nombre] en 2019, facturación año 1: 20k, año 2: 80k, solo hasta 2021 y luego equipo de 3».

2. **¿Cómo funcionas?** Fortalezas, debilidades, forma de tomar decisiones (análisis / intuición / consulta), gestión del estrés. Si conoces tu MBTI → dámelo. Si no, [16personalities.com](https://www.16personalities.com/es) toma 10 min.

3. **Pasiones, intereses actuales, grandes convicciones.** Los temas en los que puedes pasarte horas. Sé preciso: no «la tech» sino «los sistemas de pensamiento aumentado, los PKM, la IA aplicada al knowledge management».

Después de cada respuesta: reformula lo que entendiste en 2-3 frases, pregunta si está bien, y luego pasa a la siguiente. Recuerda discretamente al usuario que puede depositar un documento o responder en voz alta (SuperWhisper).

---

## Paso 4 — Sección 02: Tu visión

Anuncia:

```
Ahora, tu visión. Sin visión clara, sufres las oportunidades en lugar de elegirlas
— la visión es el faro que guía tus decisiones.

Aquí también puedes depositar docs: manifiesto personal, notas de visión, hoja de
ruta a largo plazo, si tienes.
```

Haz **una por una**:

1. **Describe tu día ideal**, del despertar al acostarte. Sé concreto: horarios, actividades, lugares, quién está contigo, qué energía.

2. **Proyéctate a 12 meses.** Todo salió bien. ¿Qué pasó? Concretamente — métricas, eventos, relaciones, estado de ser.

3. **¿A 5 años?** Mismo ejercicio. ¿Qué ves?

4. **3 a 5 acciones diarias esenciales para ser feliz.** No valores abstractos — acciones concretas que, si las haces, hacen que tu día sea bueno.

---

## Paso 5 — Sección 03: Descarga Roles

Anuncia:

```
Descargamos tus roles. Recordatorio: un rol = un área de responsabilidad
permanente, sin deadline.

Ejemplos: CEO de [tu empresa], Papá, Salud, Finanzas personales, Amigo cercano,
Creador. La mayoría tiene entre 3 y 7 roles.

Lístamelos primero — solo los nombres. Después llenamos 6 campos por rol.
Y si tienes documentos pertinentes (descripciones de rol, OKR ongoing, etc.),
deposítalos.
```

### 5.1 — Listar los roles

El usuario lista sus roles. Los reformulas para validación antes de atacar el llenado.

### 5.2 — Por rol: conversación abierta

**Para cada rol, uno por uno**, abre con esta pregunta:

> «Háblame de [Rol]. ¿En qué consiste para ti concretamente? ¿Cuál es tu papel ahí dentro?»

Escucha la respuesta. Luego haz **preguntas de clarificación adaptadas a lo que oyes** — sin checklist rígida. El objetivo no es llenar un formulario sino capturar lo que permitirá a la IA ayudarte en este rol mañana.

**Banco de inspiración** (a usar según lo que falte, no a desplegar mecánicamente):
- ¿Qué significa para ti «desempeñar bien este rol»?
- ¿Qué haces regularmente en este rol? (diario / semanal / mensual)
- ¿Quién está involucrado a tu alrededor? (equipo, allegados, proveedores…)
- ¿Qué herramientas usas?
- ¿Qué es pesado o disfuncional ahora mismo?
- ¿Qué quieres cambiar o mejorar en esta zona?

Recuerda la posibilidad documental: «También puedes depositarme aquí docs vinculados a este rol (descripciones de rol, OKR, notas históricas) — los integro.»

**Sigue la energía de la respuesta**: si una pregunta cae plana, pasa a otra cosa. Si una respuesta abre una pista rica, profundízala. Reformula brevemente al final para validación, luego pasa al siguiente rol.

Guarda todo en memoria para el Paso 10.

---

## Paso 6 — Sección 04: Descarga Proyectos

Anuncia:

```
Ahora tus proyectos activos y futuros. Recordatorio: un proyecto tiene un fin,
una deadline (aunque sea difusa). Cuando termina → va al archivo.

Lístalos primero. Para cada uno luego, 7 preguntas. Deposita tus docs de proyecto
existentes si tienes (brief, roadmap, ofertas escritas…).
```

### 6.1 — Listar los proyectos

### 6.2 — Por proyecto: conversación abierta

**Para cada proyecto, uno por uno**, abre con:

> «Háblame de [Proyecto]. De qué se trata, en qué punto estás, qué buscas.»

Escucha la respuesta. Luego haz **preguntas de clarificación adaptadas** — no una rejilla a llenar. Lo que queremos es que la IA pueda ayudarte en ese proyecto entendiendo su esencia, su estado y lo que bloquea.

**Banco de inspiración** (usa según lo que falte, no una checklist a desplegar):
- ¿Por qué lo haces tú personalmente? (no la justificación pública)
- ¿Cuál es el output concreto? ¿Qué vendes o entregas?
- ¿Qué deadline u horizonte?
- ¿Quién trabaja contigo? ¿Quién hace qué?
- ¿En qué punto estás exactamente — últimos avances, próxima etapa concreta?
- ¿Qué te bloquea actualmente?
- ¿Tareas recurrentes vinculadas a este proyecto?

Recuerda la posibilidad documental: «¿Tienes docs para repatriar para este proyecto? Briefs, roadmap, decks, contratos, onboarding cliente — deposítalos, los integro.»

**Profundiza lo rico, salta lo que ya está claro.** Reformula al final para validación, luego pasa al siguiente proyecto.

---

## Paso 7 — Sección 05: Fase de vida

Explica el concepto:

```
En tu vault, organizamos tu journaling por «fases de vida». Una fase es un
periodo con un foco particular — puede durar 3 semanas o 6 meses. Cuando tu
energía/foco cambia (nuevo proyecto, mudanza, cambio de rumbo), abres una nueva
fase con /new-life-phase.

Cada fase tiene su carpeta con una intención, y ahí viven tus notas diarias y
notas semanales. Encuentras exactamente lo que hacías y pensabas en un periodo
dado de tu vida.

Ejemplos de fases: «Lanzamiento solo», «Scale & Systems», «Reconstrucción»,
«Preparación oposición», «Transición profesional», «Exploración creativa».
```

Haz **una por una**:

1. **Dale un nombre a tu fase actual.** Una palabra o expresión que resuma este periodo.

2. **¿Cuándo empezó?** ¿Cuál es tu intención para esta fase? ¿Tus objetivos concretos?

3. **¿Tus limitaciones actuales?** Tiempo disponible por semana, nivel de energía, presupuesto, obligaciones.

4. **¿Qué haces cuando estás saturado / disperso / cansado / en flow?** (estrategias personales — preciosas para que la IA te ayude en contexto).

---

## Paso 8 — Sección Bonus: Contexto global (estilo IA, valores)

Anuncia:

```
Último bloque antes de crear tus archivos: el contexto global — cómo quieres
que la IA te hable, tus valores, tu ritmo.
```

Haz:

1. **Valores y principios** — lo que guía tus decisiones, tus líneas rojas (3 a 5 líneas máximo).

2. **Estilo de comunicación IA** — ¿tuteo? ¿tono (directo/cálido/desafiante)? ¿idioma? ¿nivel de pushback (quieres que la IA te desafíe, o que ejecute)?

3. **Crono-tipo** — tus horas de deep work, tu ritmo semanal.

---

## Paso 9 — Análisis y reformulación

Analiza **todas las respuestas y documentos depositados** durante los Pasos 3 a 8. Reformula lo que entendiste:

1. **Quién es el usuario** (2-3 frases densas)
2. **Fase de vida actual** (nombre + foco)
3. **Roles identificados** (nombres, 1-3 palabras cada uno)
4. **Proyectos activos** (nombres + pitch en 1 frase)
5. **Rol Negocio** (si se mencionó una actividad independiente en los proyectos o roles — merece su propio rol dedicado, lo crearemos en el Paso 11)
6. **Archivos depositados** y lo que extrajiste

---

## Paso 10 — Preguntas de clarificación

Haz 2 a 5 preguntas para resolver las últimas ambigüedades:
- Infos faltantes o contradictorias
- Elementos confusos que se volverán bloqueantes al crear los archivos
- Confirmaciones sobre las decisiones (ej: «¿el rol 'Salud' es realmente distinto de 'Deporte' o los fusionamos?»)

Continúa hasta tener una comprensión completa.

---

## Paso 11 — Validación final

Muestra una recapitulación y pide validación explícita:

```
Esto es lo que voy a crear / completar:

- AGENTS.md (raíz WORKSPACE)              ← agregado del nombre de la IA «[Nombre IA]» + nombre
- Segundo Cerebro/2 ROLES/Sobre mi vida/Yo.md             ← quién eres, estilo IA, valores, visión
- Segundo Cerebro/2 ROLES/Sobre mi vida/Mi Trayectoria.md ← historial cronológico

Roles ([X]):
- Segundo Cerebro/2 ROLES/[Rol 1]/[Rol 1].md
- Segundo Cerebro/2 ROLES/[Rol 2]/[Rol 2].md
- ... (incluido [Rol Negocio] si aplica, llenado con la info del negocio)

Proyectos ([Y]):
- Segundo Cerebro/1 PROYECTOS/[Proyecto 1]/[Proyecto 1].md
- Segundo Cerebro/1 PROYECTOS/[Proyecto 2]/[Proyecto 2].md

Fase de vida:
- Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/1 [Nombre fase]/1 Intencion.md

Nota diaria de hoy (log de inicialización):
- Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/1 [Nombre fase]/YYYY-MM-DD.md

Configs Obsidian actualizadas (notas diarias + notas semanales → carpeta de la fase)

¿Confirmas? (sí / ajustes)
```

---

## Paso 12 — Generación

Si validado, crea los archivos siguientes (respeta estrictamente la estructura del nuevo árbol).

### 12.1 — Nombre de la IA y nombre del usuario en el `AGENTS.md` raíz (WORKSPACE)

Edita el archivo `AGENTS.md` en la raíz del WORKSPACE (NO el del vault — está en la raíz, al lado de la carpeta `Segundo Cerebro/`). Sección `## Identidad`: reemplaza los placeholders con los valores reales recogidos en el Paso 2:

```markdown
## Identidad

**Nombre de la IA:** [Nombre elegido por el usuario]

**Nombre del usuario:** [Nombre]
```

Este archivo raíz define la identidad global. La IA se presenta y se refiere a sí misma con ese nombre en todas las interacciones, sin importar el proyecto WORKSPACE abierto.

### 12.2 — `Yo.md` (`Segundo Cerebro/2 ROLES/Sobre mi vida/Yo.md`)

Llena la nota existente. Conserva el frontmatter (`type: context, status: active`).

```markdown
---
type: context
status: active
---

# Yo

**Nombre:** [Nombre]

## Quién soy

[Trayectoria en breve — 2-3 frases]

**Fortalezas:**
- [Fortaleza 1]
- [Fortaleza 2]

**Debilidades:**
- [Debilidad 1]
- [Debilidad 2]

**Pasiones:**
- [Pasión 1]
- [Pasión 2]

## Estilo de comunicación IA

[Tuteo, tono, idioma, nivel de pushback]

## MBTI

[Resultado si lo dio, si no vacío]

## Valores y principios

- [Valor 1]
- [Valor 2]

## Cómo trabajo

- [Rutina 1]
- [Rutina 2]

## Visión a largo plazo

**12 meses:** [descripción]
**5 años:** [descripción]

## Acciones esenciales diarias

- [Acción 1]
- [Acción 2]
- [Acción 3]
```

### 12.3 — `Mi Trayectoria.md` (`Segundo Cerebro/2 ROLES/Sobre mi vida/Mi Trayectoria.md`)

Llena con el historial cronológico recogido + las infos extraídas de los documentos depositados. Estructura por año / gran periodo.

### 12.4 — Carpetas Roles (`Segundo Cerebro/2 ROLES/[Nombre]/[Nombre].md`)

Para cada rol:
1. `mkdir -p "Segundo Cerebro/2 ROLES/[Nombre]"`
2. Escribe `[Nombre].md` a partir de la plantilla `Segundo Cerebro/_Plantillas/Rol.md`, llenado con los 6 campos.

**Caso especial — rol Negocio**: si el usuario tiene una actividad independiente, crea un rol dedicado (ej: `Segundo Cerebro/2 ROLES/[Nombre del negocio]/`) y llena con:
- Posicionamiento (qué se vende, a quién, por qué)
- Ofertas y tarifas
- Clientes y métricas
- Canales de adquisición
- Delivery (recorrido cliente, proceso, herramientas)
- Equipo, stack técnico, URLs

### 12.5 — Carpetas Proyectos (`Segundo Cerebro/1 PROYECTOS/[Nombre]/[Nombre].md`)

Para cada proyecto:
1. `mkdir -p "Segundo Cerebro/1 PROYECTOS/[Nombre]"`
2. Escribe `[Nombre].md` a partir de la plantilla `Segundo Cerebro/_Plantillas/Proyecto.md`, llenado con los 7 campos.

### 12.6 — Primera Fase de vida (`Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/1 [Nombre]/`)

1. Renombra `Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/1 Fase inicial/` a `1 [Nombre de la fase]/`
2. Renombra `1 Intencion.md` si hace falta (mantener el prefijo `1`)
3. Llena `1 Intencion.md` (plantilla `Segundo Cerebro/_Plantillas/Fase de Vida.md`):
   - Periodo estimado
   - Intención principal
   - Día ideal durante este periodo
   - Objetivos de la fase
   - Estrategias cuando saturado / disperso / cansado / en flow
4. Actualiza `Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/Fases de Vida.md` (reemplazar «Fase inicial» por el nombre real, actualizar el enlace a la intención)

### 12.7 — Configs Obsidian

**`.obsidian/daily-notes.json`**:
```json
{
  "folder": "2 ROLES/Sobre mi vida/Fases de Vida/1 [Nombre de la fase]",
  "template": "_Plantillas/Nota Diaria",
  "autorun": false
}
```

**`.obsidian/plugins/calendar/data.json`**:
```json
{
  "shouldConfirmBeforeCreate": true,
  "weekStart": "locale",
  "wordsPerDot": 250,
  "showWeeklyNote": true,
  "weeklyNoteFormat": "",
  "weeklyNoteTemplate": "_Plantillas/Nota Semanal",
  "weeklyNoteFolder": "2 ROLES/Sobre mi vida/Fases de Vida/1 [Nombre de la fase]",
  "localeOverride": "system-default"
}
```

### 12.8 — Nota diaria de hoy (log de inicialización)

Crea `Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/1 [Nombre]/[YYYY-MM-DD].md` a partir de la plantilla `Segundo Cerebro/_Plantillas/Nota Diaria.md`, luego añade un log inicial al final del archivo:

```markdown
---

## Logs IA / Sesión [HH:MM]

**Realizado:**
- Vault inicializado vía `/initialisation`
- Creación de `Yo.md`, `Mi Trayectoria.md`, roles, proyectos, fase «[Nombre]»
- Nombre de la IA registrado en `AGENTS.md`: «[Nombre IA]»

**Extracciones:**
- Preferencias: nombre «[Nombre]», nombre IA «[Nombre IA]», estilo de comunicación definido
- Hechos: [X] roles, [Y] proyectos activos, fase «[Nombre]» iniciada
- Archivos depositados e integrados: [lista si aplica]

**Próximos pasos:**
- [ ] Explorar el vault, probar `/welcome`
- [ ] Completar `Mi Trayectoria.md` con los docs restantes
- [ ] Mapear tus procesos vía `/map-process` y documentar uno con `/create-skill`
```

---

## Paso 13 — Confirmación y next steps

```
Inicialización terminada.

Creado en tu vault:
- AGENTS.md (raíz WORKSPACE)                     → nombre de la IA: [Nombre] + nombre del usuario
- Segundo Cerebro/2 ROLES/Sobre mi vida/Yo.md                  → quién eres, estilo IA, valores
- Segundo Cerebro/2 ROLES/Sobre mi vida/Mi Trayectoria.md      → historial cronológico
- [X] roles en Segundo Cerebro/2 ROLES/
- [Y] proyectos en Segundo Cerebro/1 PROYECTOS/
- Fase «1 [Nombre]» con su intención
- Nota diaria de hoy con el log de inicialización

Configs Obsidian:
- Notas diarias  → Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/1 [Nombre]/
- Notas semanales → Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/1 [Nombre]/

Reinicia Obsidian para activar las configs de notas diarias/semanales.
```

---

## Reglas

- **Siempre pedir validación** antes de crear archivos (Paso 11)
- **Reformular** después de cada respuesta para validar la comprensión
- **Recordar la posibilidad de archivo** en cada gran sección (Pasos 3-7)
- **Leer íntegramente** todo archivo depositado antes de extraer info
- **Nunca inventar** — si falta una info y no fue dada, pregunta
- **Respetar el estilo** capturado en el Paso 8 una vez conocido (tuteo, tono, pushback)

## Lo que NO haces

- Saltar el preludio pedagógico (Paso 1) — el usuario debe entender lo que hace
- Crear archivos sin validación final
- Poner el nombre de la IA en `Yo.md` (va en `AGENTS.md`)
- Tratar el rol «Negocio» como una sección de `Yo.md` (merece su propia carpeta en `Segundo Cerebro/2 ROLES/[Nombre del negocio]/`)
- Dejar fijos los caminos Fases de Vida: siempre es `Segundo Cerebro/2 ROLES/Sobre mi vida/Fases de Vida/`
- Olvidar actualizar las configs Obsidian (Paso 12.7)
