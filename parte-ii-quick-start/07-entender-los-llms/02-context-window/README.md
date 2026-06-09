# 7.2 Context Window

> Parte III — Modelos · Capítulo 7 · Subtema 7.2

---

La context window es el límite de cuánto texto puede procesar un modelo en una sola llamada. Todo lo que el modelo "sabe" en ese momento — tu historial de conversación, los documentos que le pasaste, el system prompt, el RAG recuperado — tiene que caber dentro de ese límite. Lo que queda fuera, el modelo no lo ve.

---

## Qué entra en la context window

La context window no es solo tu último mensaje. Es la suma de todo lo que el modelo recibe en una llamada:

```
┌─────────────────────────────────────────────┐
│  CONTEXT WINDOW (ej: 128,000 tokens)         │
│                                             │
│  System prompt           ~500 tokens        │
│  Memoria estructurada    ~300 tokens        │
│  Historial de chat       ~2,000 tokens      │
│  Documentos RAG          ~3,000 tokens      │
│  Mensaje actual          ~200 tokens        │
│                          ─────────────      │
│  Total de entrada:       ~6,000 tokens      │
│  Espacio disponible:    ~122,000 tokens     │
└─────────────────────────────────────────────┘
```

En uso normal con conversaciones cortas y RAG moderado, rara vez llegarás al límite de modelos modernos. El problema aparece cuando:

- Adjuntas documentos muy largos directamente en el chat
- La conversación lleva muchos turnos sin limpiar el historial
- Haces RAG agresivo recuperando muchos fragmentos largos
- Usas modelos pequeños con context windows reducidas

---

## Los límites reales de los modelos actuales

| Modelo | Context Window | Equivale a |
|---|---|---|
| Llama 3.2 3B | 128,000 tokens | ~96,000 palabras / ~300 páginas |
| Llama 3.1 8B | 128,000 tokens | ~96,000 palabras / ~300 páginas |
| Qwen2.5 14B | 128,000 tokens | ~96,000 palabras / ~300 páginas |
| Claude Sonnet 3.5 | 200,000 tokens | ~150,000 palabras / ~470 páginas |
| GPT-4o | 128,000 tokens | ~96,000 palabras / ~300 páginas |
| Gemini 1.5 Pro | 1,000,000 tokens | ~750,000 palabras / ~2,300 páginas |

128K tokens es el estándar actual para modelos locales y la mayoría de los remotos. Es suficiente para casi cualquier caso de uso de AItooling personal.

---

## El problema de "lost in the middle"

Tener una context window grande no garantiza que el modelo use bien toda la información que está en ella. Los estudios muestran que los LLMs tienen mejor rendimiento recuperando información al **principio y al final** del contexto. La información en el medio tiende a perderse o ignorarse — incluso si está ahí.

Esto tiene implicaciones directas para cómo construyes el prompt:

```
❌ Orden subóptimo:
   [Información crítica enterrada en el medio]
   [200 páginas de documento]
   [Pregunta al final]

✅ Orden óptimo:
   [System prompt con contexto clave]
   [Pregunta o instrucción principal]
   [Documentos de soporte]
   [Repetición de la instrucción si el contexto es muy largo]
```

En la práctica: pon lo más importante al principio o al final, no en el medio de un contexto largo.

---

## Context window vs. memoria

Un error conceptual frecuente: confundir la context window con memoria persistente.

```
Context window:
  → Lo que el modelo puede ver AHORA en esta llamada
  → Se resetea en cada nueva conversación
  → No persiste entre sesiones
  → Limitada por el tamaño del modelo

Memoria persistente (ChromaDB + RAG):
  → Lo que has indexado a lo largo del tiempo
  → Persiste indefinidamente
  → No tiene límite de tamaño práctico
  → Se inyecta selectivamente en la context window cuando es relevante
```

El RAG existe precisamente porque no puedes meter toda tu base de conocimiento en la context window en cada llamada. Recuperas solo los fragmentos relevantes — típicamente 3–10 chunks de ~500 tokens cada uno — y los inyectas. Así usas la context window eficientemente sin acercarte al límite.

---

## Qué pasa cuando llegas al límite

Cuando el contexto de una conversación supera la context window, los modelos tienen dos comportamientos:

**Truncación silenciosa:** el modelo ignora los tokens más antiguos del historial. La conversación "olvida" los primeros mensajes. Esto es lo más común y lo más peligroso — el modelo sigue respondiendo como si recordara todo, pero no es así.

**Error explícito:** algunos endpoints retornan un error indicando que el contexto es demasiado largo. Esto es más honesto pero más disruptivo.

**Cómo evitarlo en la práctica:**
- Para conversaciones largas, resume periódicamente: "Resume los puntos clave de nuestra conversación hasta ahora en 200 palabras" y empieza un nuevo chat con ese resumen como contexto inicial
- Usa RAG en lugar de pegar documentos enteros en el chat
- Configura Open WebUI para limitar el historial de conversación que se envía en cada request

---

## La context window como recurso escaso

Piensa en la context window como memoria RAM de trabajo: tienes una cantidad fija para cada operación y tienes que decidir qué entra y qué no. Las mejores decisiones de arquitectura en AItooling son decisiones sobre cómo usar ese espacio eficientemente.

- El system prompt ocupa espacio permanente — mantenlo conciso y denso en información
- El RAG debe recuperar lo necesario, no todo lo que podría ser relevante
- El historial de chat es el mayor consumidor en conversaciones largas — gestiona su longitud

Cuando algo no funciona como esperas en una conversación larga, la primera hipótesis a verificar es si el contexto está llegando al límite y qué información se está perdiendo.

---

*← Anterior: [7.1 Tokens](../01-tokens/README.md)*
*→ Siguiente: [7.3 VRAM](../03-vram/README.md)*
*↑ Volver al capítulo: [Capítulo 7](../README.md)*
