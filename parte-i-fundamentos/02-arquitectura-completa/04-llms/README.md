# 2.4 LLMs

> Parte I — Fundamentos · Capítulo 2 · Subtema 2.4

---

Un LLM — Large Language Model, modelo de lenguaje de gran escala — es el componente que genera texto. Es el motor del sistema. Todo lo demás en el stack existe para darle el contexto correcto y aprovechar su output de manera útil.

---

## Qué es un LLM, sin rodeos

Un LLM es una red neuronal entrenada con cantidades masivas de texto para predecir el siguiente token dado un contexto. Un **token** es un fragmento de texto — aproximadamente 3/4 de una palabra en inglés, algo similar en español.

La intuición: el modelo ha visto tanta escritura humana que aprendió los patrones de cómo las ideas se conectan, cómo se argumenta, cómo se escribe código, cómo se explica un concepto. Cuando le das un prompt, predice qué texto viene después de manera tan sofisticada que parece razonamiento.

No *es* razonamiento en el sentido humano — pero para la mayoría de los casos de uso práctico, la distinción importa menos que el resultado.

---

## Las dos categorías que necesitas entender

### LLMs locales (via Ollama)

Corren en tu propia máquina. Los datos nunca salen de tu hardware. Costo marginal cero después de la instalación.

**Modelos más relevantes para AItooling:**

| Modelo | Tamaño | Mejor para |
|---|---|---|
| Llama 3.2 3B | ~2GB VRAM | Tareas simples, hardware limitado |
| Llama 3.1 8B | ~5GB VRAM | Balance calidad/velocidad |
| Qwen2.5 14B | ~9GB VRAM | Coding, razonamiento |
| DeepSeek-R1 32B | ~20GB VRAM | Razonamiento complejo, análisis |
| Llama 3.3 70B | ~40GB VRAM | Calidad cercana a frontier |

**Cuándo usar local:** Desarrollo, tareas con datos sensibles, volumen alto con costo controlado, privacidad no negociable.

### LLMs remotos (via OpenRouter u OpenAI)

Corren en servidores externos. Pagas por token. Accedes a los modelos más capaces del mundo.

| Modelo | Proveedor | Mejor para |
|---|---|---|
| Claude Sonnet 3.5 | Anthropic vía OpenRouter | Escritura, análisis, coding |
| GPT-4o | OpenAI | Visión, razonamiento general |
| Gemini 1.5 Pro | Google vía OpenRouter | Contextos muy largos (1M tokens) |
| DeepSeek-V3 | DeepSeek vía OpenRouter | Precio/calidad, coding |

**Cuándo usar remoto:** Tareas que requieren el mejor modelo disponible, demos, casos donde la calidad es crítica y el costo es secundario.

---

## Lo que el LLM no sabe (y necesita que tú le des)

El LLM solo sabe lo que está en su prompt. Punto.

No tiene acceso a:
- Tu base de conocimiento personal
- Conversaciones anteriores (a menos que estén en el contexto)
- Información posterior a su fecha de entrenamiento
- Tus documentos, notas, emails
- El estado actual de tu sistema

Todo eso tiene que llegar al LLM a través del prompt que construye tu backend. Por eso el retrieval, la memoria y los agentes existen: para darle al LLM el contexto que necesita para ser útil en tu caso específico.

---

## La ventana de contexto

La **ventana de contexto** — context window — es la cantidad máxima de texto que el LLM puede procesar en una sola llamada. Se mide en tokens.

```
Llama 3.1 8B:     128,000 tokens  (~96,000 palabras)
Claude Sonnet:    200,000 tokens  (~150,000 palabras)
Gemini 1.5 Pro: 1,000,000 tokens  (~750,000 palabras)
```

Esto parece mucho, pero tiene implicaciones prácticas:

- Un libro promedio tiene ~100,000 palabras — cabe en Gemini, no en modelos más pequeños
- Conversaciones largas eventualmente llenan el contexto y el modelo "olvida" el principio
- Más contexto = más lento + más caro en modelos remotos

El RAG existe precisamente para no tener que meter todo en el contexto: recuperas solo los fragmentos relevantes, no el documento completo.

---

## La estrategia híbrida

El stack AItooling más práctico no elige entre local y remoto — usa ambos según la tarea:

```
Tarea rutinaria, datos sensibles, alto volumen
→ Modelo local (Ollama + Llama 3.1 8B o Qwen 14B)

Tarea compleja que requiere máxima calidad
→ Modelo remoto (Claude Sonnet via OpenRouter)

Tarea de código o análisis técnico profundo
→ Modelo especializado (DeepSeek-V3 o Qwen2.5-Coder)
```

Gracias a que todos exponen la misma API compatible con OpenAI, cambiar entre ellos en tu backend es una línea de código.

---

*← Anterior: [2.3 Backend](../03-backend/README.md)*
*→ Siguiente: [2.5 Embeddings](../05-embeddings/README.md)*
*↑ Volver al capítulo: [Capítulo 2](../README.md)*
