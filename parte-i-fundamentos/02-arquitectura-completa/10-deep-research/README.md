# 2.10 Deep Research

> Parte I — Fundamentos · Capítulo 2 · Subtema 2.10

---

Deep Research es la capacidad del sistema para investigar un tema de manera autónoma y profunda — no una búsqueda rápida, sino un proceso de múltiples pasos que lee, sintetiza y razona sobre fuentes reales antes de producir un output estructurado.

Es uno de los casos de uso de mayor ROI inmediato en AItooling, y uno donde la diferencia entre hacerlo bien y hacerlo mal es dramática.

---

## Qué es exactamente

Deep Research es un agente de investigación que:

```
1. Recibe una pregunta o tema de investigación

2. Descompone el tema en sub-preguntas específicas
   "¿Qué es el mercado TAM? ¿Quiénes son los players?
    ¿Cuál es el modelo de negocio dominante? ¿Qué dice la prensa reciente?"

3. Ejecuta búsquedas iterativas para cada sub-pregunta
   (no una búsqueda — docenas, refinando según lo que encuentra)

4. Lee el contenido de las páginas más relevantes
   (no solo los snippets — el contenido completo)

5. Sintetiza la información en un reporte estructurado
   con fuentes citadas, contradicciones identificadas,
   y gaps de información señalados explícitamente
```

El resultado no es "lo que el LLM recuerda de su training" — es una síntesis real de fuentes actuales.

---

## Por qué importa en el stack AItooling

Sin Deep Research, la investigación es tu cuello de botella. Leer, sintetizar y estructurar información de múltiples fuentes toma horas. Con Deep Research automatizado, toma minutos.

**Casos de uso concretos:**

- Investigación de mercado antes de lanzar un producto
- Due diligence de un competidor o potencial cliente
- Investigación técnica antes de tomar una decisión de arquitectura
- Perfil completo de una persona antes de un meeting importante
- Monitoreo de tendencias en tu industria

---

## Cómo se implementa en el stack

Deep Research no es una sola herramienta — es un agente que combina varias capas del stack:

```
Backend (orquestador)
  │
  ├── LLM frontier (Claude Sonnet, GPT-4o)
  │     → razonamiento, síntesis, estructuración
  │
  ├── Herramienta de búsqueda web (MCP server)
  │     → acceso a información actual
  │
  ├── Herramienta de lectura de páginas
  │     → contenido completo, no solo snippets
  │
  └── ChromaDB
        → guardar los hallazgos para uso futuro
```

Los modelos frontier (Claude, GPT-4o) tienen capacidades nativas de Deep Research en sus interfaces propias. En tu stack self-hosted, puedes replicar esto con un agente que use búsqueda web + lectura de URLs + un LLM con buena capacidad de síntesis.

---

## La diferencia entre búsqueda simple y Deep Research

```
Búsqueda simple:
  Pregunta → 1 búsqueda → top 3 resultados → respuesta basada en snippets

Deep Research:
  Pregunta → descomposición en sub-preguntas
           → 10-20 búsquedas iterativas
           → lectura de 5-10 páginas completas
           → identificación de contradicciones entre fuentes
           → síntesis estructurada con citas
           → gaps de información señalados explícitamente
```

La diferencia en calidad es cualitativa, no solo cuantitativa.

---

## Las limitaciones reales

**No reemplaza el conocimiento de dominio.** Un sistema de Deep Research puede darte un reporte exhaustivo sobre un mercado que no conoces. No puede decirte si la información que encontró es correcta, si las fuentes son confiables, o si hay contexto implícito que no aparece en ningún artículo.

**La calidad depende de las fuentes disponibles.** Si el tema que investigas está mal cubierto en la web, el reporte será débil. Deep Research amplifica la calidad de las fuentes disponibles — no la crea.

**Requiere modelos capaces.** Los modelos pequeños no hacen bien la síntesis de múltiples fuentes largas. Para Deep Research real, necesitas un modelo frontier o uno de los modelos locales más grandes (70B+).

---

## Dónde encaja en el sistema completo

Deep Research es la punta del stack — el caso de uso más sofisticado que combina casi todas las capas: LLM, agentes, MCP, herramientas web, y ChromaDB para persistir los hallazgos.

Si puedes ejecutar Deep Research de manera confiable, tienes el sistema completo funcionando.

---

*← Anterior: [2.9 MCP](../09-mcp/README.md)*
*→ Siguiente capítulo: Capítulo 3 — Filosofía de uso*
*↑ Volver al capítulo: [Capítulo 2](../README.md)*
