# 7.3 VRAM

> Parte III — Modelos · Capítulo 7 · Subtema 7.3

---

VRAM — Video RAM — es la memoria de tu GPU. Es el recurso que determina qué modelos puedes correr localmente y a qué velocidad. Si tienes una GPU NVIDIA, la cantidad de VRAM que tiene es probablemente el número más importante de tu hardware para AItooling.

---

## Por qué los LLMs necesitan VRAM

Cuando Ollama carga un modelo para inferencia, tiene que poner los pesos del modelo en algún lugar de memoria de alta velocidad para que el procesador pueda acceder a ellos rápidamente durante la generación.

El procesador relevante puede ser:
- **GPU** → los pesos van a VRAM. Rápido. Muy rápido.
- **CPU** → los pesos van a RAM del sistema. Lento, pero funciona.

La diferencia de velocidad es dramática:

```
Llama 3.1 8B, generación de texto:
  GPU (8GB VRAM, RTX 3070):   ~50–70 tokens/segundo
  CPU (32GB RAM, i9 moderno):  ~8–15 tokens/segundo

Llama 3.3 70B:
  GPU (24GB VRAM, RTX 4090):  ~20–30 tokens/segundo
  CPU:                         ~1–3 tokens/segundo (prácticamente inutilizable)
```

Si tienes GPU, quieres que el modelo corra ahí. Si no tienes GPU o si el modelo no cabe en VRAM, corre en CPU — más lento pero funcional para modelos pequeños y medianos.

---

## Cuánta VRAM necesita cada modelo

La fórmula base: un modelo cuantizado a 4 bits necesita aproximadamente **0.5 GB de VRAM por cada billón de parámetros**, más un overhead fijo de ~1–2 GB para el runtime.

```
Modelo         Parámetros   VRAM aprox. (q4)   VRAM aprox. (fp16)
─────────────────────────────────────────────────────────────────
Llama 3.2 3B      3B           ~2.5 GB             ~6 GB
Llama 3.1 8B      8B           ~5.5 GB            ~16 GB
Qwen2.5 14B      14B           ~9 GB              ~28 GB
Llama 3.3 70B    70B          ~42 GB              ~140 GB
```

Los modelos que descarga Ollama vienen en q4 por default — la columna relevante para tu hardware consumer.

---

## Mapeo hardware → modelos viables

| GPU | VRAM | Modelos que caben completos |
|---|---|---|
| RTX 3060 / 4060 | 8 GB | Hasta 7B–8B cómodamente |
| RTX 3070 / 4070 | 8–12 GB | Hasta 8B sin problema, 13B con q4 ajustado |
| RTX 3080 / 4080 | 10–16 GB | Hasta 13B cómodamente, 14B justo |
| RTX 3090 / 4090 | 24 GB | Hasta 30B cómodamente |
| 2× RTX 3090 | 48 GB | 70B con q4 |
| Apple M2 Pro | 16–32 GB unificada | Hasta 30B (memoria unificada, sin separación CPU/GPU) |
| Apple M2 Max / M3 Max | 64–128 GB unificada | 70B+ |

**Apple Silicon es especial:** usa memoria unificada — la misma RAM sirve para CPU y GPU. Eso significa que un MacBook Pro M3 Max con 64 GB puede correr modelos de 40–50B a velocidades razonables, algo imposible con una GPU consumer de la misma generación.

---

## Qué pasa cuando el modelo no cabe en VRAM

Ollama tiene tres comportamientos posibles cuando el modelo es más grande que tu VRAM disponible:

**Offloading parcial a CPU:** Ollama divide el modelo — algunas capas van a VRAM, el resto a RAM del sistema. La velocidad cae proporcionalmente según cuántas capas quedaron en CPU. Un modelo 70% en GPU y 30% en CPU será significativamente más lento que uno 100% en GPU, pero más rápido que uno 100% en CPU.

```bash
# Ollama muestra el offloading en sus logs
# Puedes verlo con:
ollama run llama3.1 "hola" --verbose

# Busca líneas como:
# llm_load_tensors: offloaded 28/32 layers to GPU
# Eso significa 4 capas corriendo en CPU
```

**Fallo al cargar:** si el modelo es demasiado grande incluso para el offloading (no hay RAM suficiente), Ollama falla con un error de memoria. Solución: usa un modelo más pequeño o una cuantización más agresiva.

**Swap a disco:** si el sistema operativo empieza a usar swap para manejar el modelo, la velocidad se vuelve inutilizable — decenas de segundos por token. Si ves esto, el modelo definitivamente no es viable en tu hardware actual.

---

## VRAM vs. RAM del sistema: la diferencia que importa

Un error común: "tengo 32 GB de RAM, puedo correr cualquier modelo". La RAM del sistema y la VRAM son memorias físicamente separadas con buses de datos diferentes.

```
VRAM (GPU memory):
  Bandwidth: 300–900 GB/s
  Latencia:  muy baja
  Acceso:    directo desde el procesador de la GPU

RAM del sistema:
  Bandwidth: 50–100 GB/s
  Latencia:  mayor
  Acceso:    via PCIe bus hacia la GPU
```

La diferencia de bandwidth es 5–10x. Por eso un modelo en VRAM genera texto 5–10x más rápido que el mismo modelo en RAM del sistema.

La excepción es Apple Silicon: su memoria unificada tiene bandwidth de ~200–400 GB/s accesible tanto por CPU como por GPU — mucho más rápida que la RAM del sistema en arquitecturas tradicionales, aunque más lenta que VRAM dedicada de alta gama.

---

## Decisión práctica: ¿qué modelo usar con tu hardware?

La regla simple: **elige el modelo más grande que quepa completamente en tu VRAM**. El salto de calidad de 3B a 7B es mayor que el costo de velocidad. El salto de 7B a 13B es notable. De 13B a 70B es significativo pero requiere hardware de gama alta.

```
Tienes 8 GB VRAM:
  → Llama 3.1 8B o Qwen2.5 7B (caben justo, calidad sólida)
  → Llama 3.2 3B para tareas simples donde la velocidad importa más

Tienes 16 GB VRAM:
  → Qwen2.5 14B (excelente balance calidad/velocidad)
  → Múltiples modelos 8B cargados en paralelo

Tienes 24 GB VRAM:
  → Qwen2.5 14B o Llama 3.1 70B con offloading parcial
  → Para coding: DeepSeek-Coder 33B cabe bien

No tienes GPU:
  → Llama 3.2 3B en CPU es viable (lento pero funcional)
  → Para calidad, usa modelos remotos via OpenRouter
```

---

*← Anterior: [7.2 Context Window](../02-context-window/README.md)*
*→ Siguiente capítulo: Capítulo 8 — Ollama*
*↑ Volver al capítulo: [Capítulo 7](../README.md)*
