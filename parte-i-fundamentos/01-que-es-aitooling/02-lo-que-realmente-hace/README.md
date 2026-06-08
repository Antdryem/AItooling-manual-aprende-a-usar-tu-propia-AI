# 1.2 Lo que realmente hace

> Parte I — Fundamentos · Capítulo 1 · Subtema 1.2

---

Olvidemos el marketing. Esto es lo que un sistema AItooling bien construido puede hacer hoy, en producción, de manera reproducible.

La diferencia entre "usar ChatGPT" y "tener un sistema AItooling" es la diferencia entre usar un taxi y tener un auto. El taxi funciona y te lleva del punto A al B. Pero no recuerda tus rutas, no tiene tu música, no está disponible cuando lo necesitas, y cada viaje empieza desde cero. El auto es infraestructura que acumulas, personalizas, y que trabaja para ti.

---

## Las capacidades reales

### 1. Procesar y sintetizar información a escala

Un LLM puede leer, entender y extraer lo relevante de documentos, artículos y conversaciones — a una velocidad que ningún humano puede igualar.

**En la práctica:**
- Subes un PDF de 200 páginas y obtienes un resumen ejecutivo en 30 segundos
- Le das 40 artículos de investigación y te extrae las conclusiones contradictorias
- Analizas transcripciones de meetings y obtienes action items estructurados

**La limitación:** Si el documento es muy largo para caber en su ventana de contexto — el límite de texto que el modelo puede procesar de una vez — necesitas chunking y RAG. La Parte IV cubre eso en detalle.

---

### 2. Generar texto con estructura y voz consistente

Dado un ejemplo de tu estilo o un template, la IA genera texto que se parece al tuyo: emails, posts, documentación, propuestas.

**En la práctica:**
- Primer borrador de cualquier documento en segundos, no en horas
- Adaptar el tono de un mismo mensaje para distintas audiencias
- Mantener consistencia de estilo en documentación técnica larga

**La limitación:** El primer borrador raramente es el final. El valor está en que el 70% del trabajo está hecho y tú solo editas.

---

### 3. Escribir y revisar código

Los modelos frontier — Claude Sonnet, GPT-4o, Gemini — pueden escribir código funcional en docenas de lenguajes, encontrar bugs, sugerir refactors y explicar código existente.

```python
# Prompt que le das al modelo:
# "Función que tome una lista de URLs, haga requests en paralelo
#  con asyncio, y retorne solo las que respondan 200 en < 2 segundos"

import asyncio
import aiohttp
from typing import List

async def check_url(session: aiohttp.ClientSession, url: str) -> str | None:
    try:
        async with session.get(url, timeout=aiohttp.ClientTimeout(total=2.0)) as r:
            return url if r.status == 200 else None
    except Exception:
        return None

async def filter_live_urls(urls: List[str]) -> List[str]:
    async with aiohttp.ClientSession() as session:
        results = await asyncio.gather(*[check_url(session, u) for u in urls])
    return [u for u in results if u is not None]
```

El modelo genera esto en segundos. Tú revisas, ajustas los detalles de tu arquitectura, y testeas. Total: 15 minutos en lugar de 2 horas.

**La limitación:** El código generado puede funcionar y aun así ser incorrecto para tu caso. Siempre testea — no asumas que funciona solo porque compila.

---

### 4. Razonar sobre problemas estructurados

Con un problema bien definido y restricciones explícitas, el modelo puede comparar opciones, evaluar trade-offs y proponer alternativas que no habías considerado.

**En la práctica:**
- "Tengo estos tres proveedores con este budget — ¿cuál elijo y por qué?"
- "Mi arquitectura tiene este cuello de botella — ¿qué opciones tengo?"
- "Necesito diseñar retención para este SaaS — ¿qué métricas trackeo?"

**La limitación:** Su razonamiento es tan bueno como el contexto que le das. Si omites restricciones importantes, sus recomendaciones serán incorrectas aunque suenen bien.

---

### 5. Conectar información dispersa (con la arquitectura correcta)

Con memoria persistente y RAG, el modelo conecta información de distintos lugares de tu sistema: notas de hace seis meses, una conversación de la semana pasada, un documento del año pasado.

**En la práctica:**
- "¿Qué dijimos sobre el pricing de este cliente en nuestra última reunión?" → respuesta fundamentada en la transcripción real
- "Dame un resumen de todo lo que sé sobre este competidor" → síntesis de múltiples fuentes
- "¿Hay contradicción entre mi estrategia de Q3 y lo que acordé con este partner?" → análisis cruzado

**La limitación:** Esta capacidad requiere que hayas construido la infraestructura: captura, embeddings, ChromaDB, retrieval. No ocurre por default. La Parte IV explica cómo.

---

## Lo que hace que esto sea un sistema, no una herramienta

```
Sin sistema:
  Hoy     → conversación → output → se pierde
  Mañana  → empiezas de cero

Con sistema:
  Hoy     → conversación → output → se almacena + se indexa
  Mañana  → el sistema sabe lo de hoy
  6 meses → el sistema tiene contexto de todo lo que hiciste
```

Esto no es magia — es ingeniería de software aplicada a un problema específico: hacer que la IA tenga memoria, contexto y continuidad. El resto del libro explica cómo construirlo.

---

*← Anterior: [1.1 Lo que promete](../01-lo-que-promete/README.md)*
*→ Siguiente: [1.3 Lo que NO hace](../03-lo-que-no-hace/README.md)*
*↑ Volver al capítulo: [Capítulo 1](../README.md)*
