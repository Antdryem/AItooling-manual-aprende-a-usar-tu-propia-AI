# 7.1 Tokens

> Parte III — Modelos · Capítulo 7 · Subtema 7.1

---

Todo lo que entra y sale de un LLM son tokens. No palabras, no caracteres, no oraciones — tokens. Entender qué es un token y cómo se cuentan es la base para entender costos, velocidad, límites de contexto, y por qué el modelo a veces "corta" una respuesta en un lugar inesperado.

---

## Qué es un token

Un token es la unidad mínima de texto que un LLM procesa. No corresponde exactamente a palabras ni a caracteres — es el resultado de un algoritmo de tokenización que divide el texto en fragmentos frecuentes del idioma.

La regla práctica para español e inglés: **1 token ≈ 3/4 de una palabra**. Dicho de otro modo, 100 palabras son aproximadamente 130–140 tokens.

Para hacerlo concreto:

```
"Hola, ¿cómo estás?"
→ ["Hola", ",", " ¿", "cómo", " est", "ás", "?"]
→ 7 tokens

"La tokenización divide el texto en fragmentos subléxicos."
→ ["La", " token", "ización", " divide", " el", " texto",
   " en", " fragment", "os", " sub", "lé", "x", "icos", "."]
→ 14 tokens
```

Las palabras frecuentes y cortas suelen ser un token. Las palabras largas, técnicas, o en idiomas con morfología compleja se dividen en múltiples tokens. Esto explica por qué el texto en inglés es más barato de procesar que en español o alemán — el inglés tokeniza más eficientemente.

---

## Por qué los tokens importan en la práctica

### Costo

Los modelos remotos (OpenAI, OpenRouter) cobran por token — tanto los de entrada (tu prompt) como los de salida (la respuesta del modelo). Cuando ves precios como "$2.50 por millón de tokens de entrada", eso es literalmente cuánto cuesta cada fragmento de texto que le envías.

```
Un prompt de 500 palabras ≈ 650 tokens de entrada
Una respuesta de 300 palabras ≈ 400 tokens de salida

Con GPT-4o ($5/M input, $15/M output):
Costo por conversación ≈ $0.003 + $0.006 = $0.009

Parecen pocos. Con 1,000 conversaciones al mes con contexto largo:
≈ $9–50/mes dependiendo del uso
```

Para modelos locales (Ollama), el costo marginal por token es cero — ya pagaste el hardware.

### Velocidad

La velocidad de generación de un modelo se mide en **tokens por segundo (t/s)**. Un modelo que genera 30 t/s produce texto visiblemente fluido. Uno que genera 5 t/s se siente lento — cada oración tarda varios segundos en aparecer.

```
Llama 3.2 3B en CPU moderna:       ~15–25 t/s   (aceptable)
Llama 3.1 8B en GPU con 8GB VRAM:  ~40–60 t/s   (fluido)
Claude Sonnet via API:             ~80–120 t/s  (muy rápido)
Llama 3.3 70B en CPU:              ~2–4 t/s     (lento, doloroso)
```

### Límites de contexto

La context window — cuánto texto puede procesar el modelo de una vez — se mide en tokens. Esto determina cuánto de tu conversación, documentos y memoria puedes incluir en un solo prompt. Lo exploramos en detalle en el siguiente subtema.

---

## Cómo contar tokens sin herramientas

No necesitas una herramienta para estimar. La regla práctica funciona bien:

```
Palabras en español × 1.3 ≈ tokens
Palabras en inglés  × 1.2 ≈ tokens
Código fuente       × 1.5 ≈ tokens (más tokens por los símbolos)
```

Para estimaciones más precisas, la librería `tiktoken` de OpenAI es el estándar:

```python
import tiktoken

# El tokenizador cl100k_base es compatible con la mayoría de modelos modernos
enc = tiktoken.get_encoding("cl100k_base")

texto = "La tokenización divide el texto en fragmentos subléxicos."
tokens = enc.encode(texto)

print(f"Texto: {len(texto)} caracteres")
print(f"Tokens: {len(tokens)}")
print(f"Tokens individuales: {[enc.decode([t]) for t in tokens]}")
```

Output:
```
Texto: 57 caracteres
Tokens: 14
Tokens individuales: ['La', ' token', 'ización', ' divide', ' el', ' texto',
                       ' en', ' fragment', 'os', ' sub', 'lé', 'x', 'icos', '.']
```

---

## El token como unidad de trabajo del modelo

Internamente, el modelo no procesa tokens como texto — los convierte en vectores numéricos de alta dimensión (embeddings de entrada) y genera el siguiente token prediciendo la distribución de probabilidad sobre su vocabulario completo (típicamente 32,000–128,000 tokens posibles).

```
Tu prompt (texto)
    ↓
Tokenización → lista de IDs numéricos
    ↓
Embedding de entrada → matriz de vectores
    ↓
Transformer layers → procesa las relaciones entre tokens
    ↓
Output layer → distribución de probabilidad sobre el vocabulario
    ↓
Sampling → elige el siguiente token
    ↓
Detokenización → texto legible
```

Este proceso se repite para cada token de la respuesta. Por eso la generación es secuencial y por eso la velocidad se mide en tokens por segundo — cada token requiere un pase completo por el modelo.

---

## El error más común con tokens

Calcular el costo de una sesión contando solo el último mensaje. En una conversación de chat, el modelo recibe **toda la historia de la conversación** en cada turno — no solo el último mensaje. Una conversación larga acumula tokens rápidamente.

```
Turno 1: 50 tokens de entrada
Turno 2: 50 + 80 (respuesta turno 1) + 50 = 180 tokens de entrada
Turno 3: 180 + 90 (respuesta turno 2) + 50 = 320 tokens de entrada
...
Turno 10: potencialmente 1,500+ tokens de entrada por un solo mensaje tuyo
```

Esto es importante tanto para el costo como para el límite de contexto. Las conversaciones largas se vuelven caras y eventualmente exceden la context window.

---

*→ Siguiente: [7.2 Context Window](../02-context-window/README.md)*
*↑ Volver al capítulo: [Capítulo 7](../README.md)*
