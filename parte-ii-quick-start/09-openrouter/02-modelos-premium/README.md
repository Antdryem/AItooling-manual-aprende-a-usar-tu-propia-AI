# 9.2 Modelos premium

> Parte III — Modelos · Capítulo 9 · Subtema 9.2

---

Los modelos frontier disponibles via OpenRouter representan un salto cualitativo respecto a los modelos locales para ciertos tipos de tareas. Este subtema cubre cuáles son, qué los hace distintos, y cuándo vale la pena pagar por ellos.

---

## Los modelos que importan para AItooling

### Claude Sonnet (Anthropic)

```python
model = "anthropic/claude-sonnet-4-5"
```

El modelo más balanceado del catálogo para uso de AItooling. Sobresale en:

- **Escritura larga con coherencia:** mantiene el hilo en documentos de 3,000+ palabras mejor que cualquier modelo local
- **Análisis de razonamiento complejo:** identifica contradicciones, evalúa trade-offs, sostiene argumentos multi-paso
- **Seguimiento de instrucciones precisas:** si le das un formato específico, lo respeta consistentemente
- **Coding con contexto amplio:** maneja bien la refactorización de archivos largos con dependencias múltiples

Context window: 200,000 tokens. Precio: ~$3/M tokens input, ~$15/M output.

---

### GPT-4o (OpenAI)

```python
model = "openai/gpt-4o"
```

El modelo más capaz de OpenAI para uso general. Destaca en:

- **Visión:** análisis de imágenes, capturas de pantalla, diagramas — el mejor del catálogo en tareas multimodales
- **Razonamiento estructurado:** muy bueno con problemas que requieren seguir un proceso definido
- **Compatibilidad con herramientas:** el ecosistema de function calling más maduro

Context window: 128,000 tokens. Precio: ~$5/M input, ~$15/M output.

---

### Gemini 1.5 Pro (Google)

```python
model = "google/gemini-pro-1.5"
```

La única opción real cuando el contexto muy largo es el requisito principal:

- **Context window de 1,000,000 tokens:** puede procesar libros completos, bases de código grandes, o meses de conversaciones de una vez
- **Costo competitivo para contextos largos:** más barato que Claude o GPT-4o para el mismo volumen de tokens

Úsalo cuando tengas que procesar documentos masivos que no caben en ningún otro modelo. Para uso conversacional general, Claude Sonnet es mejor.

Context window: 1,000,000 tokens. Precio: ~$1.25/M input (≤128K), ~$2.50/M input (>128K).

---

### DeepSeek-V3 (DeepSeek)

```python
model = "deepseek/deepseek-chat"
```

El modelo frontier más eficiente en precio/calidad del catálogo:

- **Coding:** comparable a GPT-4o en la mayoría de benchmarks de código
- **Precio:** ~$0.27/M input, ~$1.10/M output — 10–20x más barato que Claude o GPT-4o
- **Contexto:** 64,000 tokens

Para tareas de coding, análisis técnico, y cualquier flujo de alto volumen donde la calidad de DeepSeek-V3 es suficiente, es la elección más racional.

---

### Claude Opus (Anthropic)

```python
model = "anthropic/claude-opus-4-5"
```

El modelo más capaz del catálogo — y el más caro. Úsalo cuando:

- La tarea requiere el razonamiento más profundo disponible
- Estás tomando una decisión de alto impacto y quieres el mejor análisis posible
- El costo adicional es irrelevante comparado con el valor de la decisión

No lo uses por default. El salto de calidad respecto a Claude Sonnet existe pero no justifica el precio para la mayoría de las tareas.

Precio: ~$15/M input, ~$75/M output.

---

## Resumen de selección

| Tarea | Modelo recomendado | Razón |
|---|---|---|
| Escritura larga, análisis | Claude Sonnet | Coherencia, seguimiento de instrucciones |
| Visión / imágenes | GPT-4o | Mejor capacidad multimodal |
| Contextos >100K tokens | Gemini 1.5 Pro | La única opción viable |
| Coding de alto volumen | DeepSeek-V3 | Precio/calidad óptimo |
| Decisiones críticas | Claude Opus | Máximo razonamiento disponible |
| Testing y prototipado | Llama 3.2 3B (free tier) | Sin costo |

---

## Modelos a evitar en OpenRouter

- **GPT-3.5-turbo:** ya no tiene ventaja de precio sobre DeepSeek-V3, que lo supera en calidad
- **Modelos de proveedores desconocidos** en el catálogo de OpenRouter: calidad inconsistente, sin garantías de uptime
- **Versiones antiguas** de modelos conocidos cuando la versión nueva tiene mejor precio/calidad

El catálogo de OpenRouter tiene más de 200 modelos. El 90% no vale la pena explorar para AItooling.

---

*← Anterior: [9.1 Configuración](../01-configuracion/README.md)*
*→ Siguiente: [9.3 Routing](../03-routing/README.md)*
*↑ Volver al capítulo: [Capítulo 9](../README.md)*
