# 1.5 Casos de uso inútiles

> Parte I — Fundamentos · Capítulo 1 · Subtema 1.5

---

Nadie habla de esto. Todo el mundo quiere venderte los casos de éxito. Este subtema existe para ahorrarte semanas de trabajo en la dirección equivocada.

---

## Decisiones de alto impacto sin revisión humana

**Casos donde la gente lo intenta y sale mal:**
- Evaluar si contratar a alguien basándose en que el modelo analizó su CV
- Decidir inversiones basándose en análisis del modelo sin validación
- Diseñar arquitecturas de seguridad crítica sin revisión experta
- Diagnosticar problemas médicos o legales y actuar directamente sobre el output

**Por qué falla:** El modelo genera outputs plausibles, no outputs correctos. En decisiones de bajo impacto la diferencia es aceptable. En decisiones de alto impacto, no lo es.

**La señal de alarma:** Si el costo de que el modelo se equivoque es significativo, necesitas revisión humana. Sin excepción.

---

## Investigación primaria reemplazada por síntesis del modelo

```
❌ "Dime el tamaño del mercado de X y los players principales"
```

El modelo inventará estadísticas con nombres de firmas analíticas reales, mezclará información actualizada con desactualizada, y presentará todo con la misma confianza. No puedes distinguir lo correcto de lo inventado.

```
✅ Tú buscas las fuentes reales (reportes, filings, artículos)
✅ Le das esas fuentes al modelo
✅ Le pides que sintetice lo que está en tus fuentes
```

El modelo es un sintetizador. No es un investigador primario.

---

## Automatizar procesos que todavía no son estables

Automatizar un proceso antes de que sea repetible manualmente es una de las trampas más costosas.

**Lo que pasa:** La IA automatiza la inconsistencia. Tus excepciones se vuelven errores silenciosos a escala.

**La regla:** Automatiza solo procesos que ya ejecutas de manera consistente y que podrías documentar en un SOP — Standard Operating Procedure, documento paso a paso que seguiría un humano sin ambigüedad — antes de tocar código.

Si no puedes escribir ese SOP, la IA tampoco puede ejecutar el proceso de manera confiable.

---

## Contenido sin dirección editorial

Pedirle al modelo que "escriba un post sobre X" sin más contexto produce contenido que suena como todo lo que ya existe en internet: fluido, bien estructurado, y sin nada nuevo que decir.

**El error de fondo:** Confundir fluidez con sustancia. El modelo puede generar texto fluido sobre cualquier tema. No puede tener perspectivas que no existen en su training data ni experiencias que tú no le hayas dado.

**Cuándo sí funciona:** Cuando tú tienes la perspectiva y el modelo ejecuta la estructura y el lenguaje. La dirección editorial es tuya. La ejecución puede ser del modelo.

---

## Tareas que tardan menos sin IA

Hay tareas donde el overhead de escribir un prompt, revisar el output, e iterar supera el tiempo de simplemente hacerlas.

- Renombrar 5 archivos → 30 segundos manualmente vs. 3 minutos con IA
- Un email de una oración
- Buscar algo en tu código que Ctrl+F resuelve en 10 segundos

**La heurística:** Si la tarea toma menos de 5 minutos hacerla bien manualmente, mide si realmente ahorras tiempo antes de integrarlo en tu flujo. La IA no es la respuesta correcta para todo.

---

## Agentes para flujos sin estructura clara

```
"Construye un agente que gestione mi inbox y responda emails automáticamente"
```

**Lo que pasa inevitablemente:**
- El agente responde emails que no debía responder
- Usa un tono incorrecto con personas que importan
- El costo de revisar y corregir supera el tiempo ahorrado

**Qué sí funciona:** Tareas acotadas con output verificable. *"Clasifica estos emails por categoría y prioridad"* es factible. *"Responde por mí"* no lo es en la mayoría de los contextos.

---

## Construir antes de validar

```
Idea:       "Quiero un sistema RAG para mi knowledge base"
Ejecución:  3 semanas construyendo ingesta personalizada,
            chunking fino, embeddings optimizados,
            reranking, interfaz web, autenticación...
Resultado:  El sistema funciona perfectamente.
            Lo usas 2 veces.
```

**La alternativa:**
```
Semana 1:  ChromaDB local, 10 documentos, queries desde terminal
Semana 2:  ¿Lo usas? ¿Es útil? ¿Qué falta?
Semana 3+: Itera solo sobre lo que demostró ser útil
```

El sistema correcto es el que usas, no el que diseñaste.

---

## El filtro rápido

| Pregunta antes de construir | Si la respuesta es "no" |
|---|---|
| ¿Puedo describir exactamente qué output espero? | No construyas — clarifica primero |
| ¿Ya sé que esto funciona manualmente? | Valida manualmente antes de automatizar |
| ¿El error sería recuperable si la IA se equivoca? | Agrega revisión humana obligatoria |
| ¿El ahorro supera el costo de construcción y mantenimiento? | Reconsidera si vale la pena |

---

*← Anterior: [1.4 Casos de uso reales](../04-casos-de-uso-reales/README.md)*
*→ Siguiente: [1.6 Cómo obtener ROI](../06-como-obtener-roi/README.md)*
*↑ Volver al capítulo: [Capítulo 1](../README.md)*
