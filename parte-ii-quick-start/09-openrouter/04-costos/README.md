# 9.4 Costos

> Parte III — Modelos · Capítulo 9 · Subtema 9.4

---

El costo de los modelos remotos es predecible si entiendes cómo se calcula. El problema no es que sea caro — para uso personal bien gestionado, $10–20/mes cubre la mayoría de los casos. El problema es cuando el costo escala de manera inesperada porque no modelaste bien el consumo de tokens.

---

## Cómo se calcula el costo

Todos los modelos de OpenRouter cobran por token, con precios separados para tokens de entrada (input) y de salida (output):

```
Costo = (tokens_input × precio_input) + (tokens_output × precio_output)
```

Los tokens de salida son casi siempre más caros que los de entrada — el modelo "trabaja más" para generarlos.

**Precios de referencia (pueden variar):**

| Modelo | Input /M tokens | Output /M tokens |
|---|---|---|
| Claude Sonnet 3.5 | $3.00 | $15.00 |
| GPT-4o | $5.00 | $15.00 |
| Gemini 1.5 Pro | $1.25 | $5.00 |
| DeepSeek-V3 | $0.27 | $1.10 |
| Llama 3.1 8B (local) | $0.00 | $0.00 |

Verifica los precios actuales en `https://openrouter.ai/models` — cambian con frecuencia.

---

## Estimador de costo por caso de uso

Antes de integrar un modelo en un flujo, estima el costo:

```python
def estimar_costo(
    tokens_input: int,
    tokens_output: int,
    precio_input_por_millon: float,
    precio_output_por_millon: float
) -> float:
    costo_input = (tokens_input / 1_000_000) * precio_input_por_millon
    costo_output = (tokens_output / 1_000_000) * precio_output_por_millon
    return costo_input + costo_output

# Ejemplo: conversación típica con Claude Sonnet
# System prompt: ~500 tokens
# Historial promedio: ~2,000 tokens
# Mensaje usuario: ~200 tokens
# Respuesta: ~500 tokens

costo_por_turno = estimar_costo(
    tokens_input=2_700,
    tokens_output=500,
    precio_input_por_millon=3.00,
    precio_output_por_millon=15.00
)
print(f"Costo por turno: ${costo_por_turno:.4f}")
# Output: Costo por turno: $0.0156

# 100 conversaciones al mes × 5 turnos promedio
costo_mensual = costo_por_turno * 100 * 5
print(f"Costo mensual estimado: ${costo_mensual:.2f}")
# Output: Costo mensual estimado: $7.80
```

---

## Los multiplicadores de costo que la gente ignora

### El historial de conversación se acumula

Como vimos en 7.1, cada turno de una conversación incluye todo el historial previo. Una conversación de 10 turnos no cuesta 10× el costo de un turno — cuesta mucho más:

```
Turno 1:  2,700 tokens input  → $0.0081
Turno 2:  3,200 tokens input  → $0.0096
Turno 3:  3,900 tokens input  → $0.0117
...
Turno 10: 8,500 tokens input  → $0.0255

Total conversación 10 turnos: ~$0.18 (no $0.016 × 10 = $0.16)
```

La diferencia parece pequeña, pero en automatizaciones con muchos turnos o contextos muy largos escala significativamente.

### El RAG agrega tokens de entrada

Cada chunk que recuperas de ChromaDB y añades al prompt tiene un costo. Si recuperas 5 chunks de 500 tokens cada uno, estás añadiendo 2,500 tokens de entrada a cada request que hace RAG.

### Los prompts de sistema son permanentes

Tu system prompt de 500 tokens se cobra en cada request. 1,000 requests/mes × 500 tokens × $3/M = $1.50/mes solo en system prompt.

---

## Monitoreo de costos en OpenRouter

OpenRouter tiene un dashboard de uso en `https://openrouter.ai/activity` que muestra:

- Gasto por día
- Gasto por modelo
- Número de requests
- Tokens consumidos (input/output separados)

Revísalo semanalmente cuando estés calibrando el sistema. Una vez que el uso es estable y predecible, mensualmente es suficiente.

También puedes consultar el uso via API:

```python
import requests

headers = {"Authorization": "Bearer sk-or-v1-tu-key"}
response = requests.get(
    "https://openrouter.ai/api/v1/auth/key",
    headers=headers
)
datos = response.json()
print(f"Créditos restantes: ${datos['data']['limit_remaining']:.2f}")
```

---

## Límites de gasto para evitar sorpresas

OpenRouter permite configurar límites de gasto en el dashboard. Configura un límite mensual desde el inicio — si una automatización entra en loop o un prompt mal diseñado genera miles de tokens inesperadamente, el límite te protege.

Recomendación para empezar: límite de $20/mes. Es suficiente para uso intensivo personal y evita facturas sorpresa mientras calibras el sistema.

---

## Cuándo el costo justifica el modelo

La decisión no es "¿puedo pagarlo?" sino "¿el valor generado supera el costo?":

```
Tarea: análisis de una decisión de arquitectura importante
Costo con Claude Sonnet: ~$0.05
Valor si evita una decisión incorrecta que tomaría 2 semanas corregir: alto
→ El costo es irrelevante

Tarea: responder 500 preguntas frecuentes simples al mes
Costo con Claude Sonnet: ~$15/mes
Costo con DeepSeek-V3:   ~$1/mes
Diferencia de calidad para preguntas simples: mínima
→ Usa DeepSeek-V3
```

El modelo caro es la herramienta para el trabajo que lo justifica, no el default para todo.

---

*← Anterior: [9.3 Routing](../03-routing/README.md)*
*→ Siguiente: [9.5 Estrategias híbridas](../05-estrategias-hibridas/README.md)*
*↑ Volver al capítulo: [Capítulo 9](../README.md)*
