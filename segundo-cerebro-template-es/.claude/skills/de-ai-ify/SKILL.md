---
name: de-ai-ify
description: Eliminar los patrones IA y restaurar una voz humana
---

# De-AI-ify — Hacer humano un texto

Elimina los patrones típicos de la IA y restaura una voz natural y humana.

## Processing: $ARGUMENTS

Voy a crear una versión humanizada de tu texto.

## Lo que se elimina

### 1. Transiciones mecánicas
- "Además," "Por otro lado," "Asimismo," "Sin embargo"
- Abuso de "No obstante" y "Aun así"
- "Si bien X, Y" como apertura sistemática

### 2. Clichés IA
- "En un mundo en constante evolución"
- "Cabe destacar que"
- "Es preciso subrayar"
- "Aprovechar el potencial de"
- "Sacar partido de"

### 3. Lenguaje vacío
- "Es importante notar que"
- "Cabe mencionar"
- Cuantificadores vagos: "varios," "numerosos," "múltiples"
- "En efecto" usado como muletilla

### 4. Jerga corporativa
- "optimizar" → "mejorar"
- "implementar" → "poner en marcha"
- "capitalizar sobre" → "usar"
- "sinergia" → colaboración / vínculo
- "escalable" → que puede crecer

### 5. Patrones robóticos
- Preguntas retóricas seguidas de su respuesta inmediata
- Estructuras paralelas obsesivas
- Siempre exactamente 3 ejemplos
- Anunciar lo que se va a decir antes de decirlo
- Conclusiones que resumen exactamente lo que se acaba de decir

## Lo que se añade

### Voz natural
- Longitudes de frases variadas
- Tono conversacional
- Afirmaciones directas
- Ejemplos concretos y específicos

### Ritmo humano
- Transiciones naturales (o ninguna transición)
- Afirmaciones seguras
- Perspectiva personal
- Formulaciones auténticas

## Proceso

1. **Leer el archivo original**
2. **Crear una copia con el sufijo "-HUMAN"**
3. **Aplicar la de-AI-ificación**
4. **Proveer un changelog de las modificaciones**

## Output

Obtienes:
- Un nuevo archivo con voz humana natural
- Un changelog mostrando lo que se modificó
- Una lista de lugares que podrían beneficiarse de ejemplos concretos

## Ejemplos de transformaciones

**Antes (IA):** "En un mundo donde la inteligencia artificial no cesa de desarrollarse, es crucial comprender que sacar partido de la IA de manera eficaz no se reduce a usar la tecnología más avanzada — se trata de aprovechar su potencial transformador para desbloquear oportunidades sin precedentes."

**Después (humano):** "La IA funciona mejor cuando la usas para tareas precisas. Concéntrate en lo que hace bien: escribir código, analizar datos, responder preguntas."
