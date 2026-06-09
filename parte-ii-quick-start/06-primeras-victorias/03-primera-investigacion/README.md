# 6.3 Primera investigación

> Parte II — Quick Start · Capítulo 6 · Subtema 6.3

---

Una investigación con AItooling no es "preguntarle al modelo qué sabe sobre un tema". Es un proceso estructurado: recolectas fuentes reales, las indexas, y usas el modelo para sintetizar sobre tu propio material. El resultado es investigación fundamentada en fuentes que tú controlás — no en lo que el modelo recuerda de su training data.

Este subtema te lleva por ese proceso completo por primera vez.

---

## El proceso en cuatro pasos

```
1. DEFINIR la pregunta de investigación
   → específica, acotada, con un output claro en mente

2. RECOLECTAR fuentes reales
   → artículos, PDFs, páginas web, transcripciones

3. INDEXAR el material en Open WebUI
   → cada fuente como documento en el workspace

4. SINTETIZAR con el modelo
   → preguntas específicas sobre el material indexado
```

---

## Paso 1: Define la pregunta

La investigación vaga produce síntesis vaga. Define qué quieres saber antes de recolectar.

Malo:
```
"Quiero investigar sobre RAG"
```

Bueno:
```
"Quiero entender las diferencias entre chunking por tamaño fijo vs. chunking
semántico, y cuándo cada uno produce mejor retrieval en bases de conocimiento
de documentos técnicos largos."
```

La pregunta específica te dice exactamente qué fuentes buscar y te permite evaluar si la síntesis final la responde.

---

## Paso 2: Recolecta fuentes reales

Para tu primera investigación, apunta a 3–5 fuentes. Suficiente para síntesis útil, manejable para empezar.

**Fuentes para indexar:**
- PDFs: artículos académicos, whitepapers, documentación técnica
- Páginas web: copia el texto relevante en un archivo `.txt` o `.md`
- Transcripciones: de videos, podcasts, o conversaciones propias

**Lo que NO indexar como fuente primaria:**
- Resúmenes de Wikipedia — demasiado superficiales
- Posts de LinkedIn — generalmente opinión sin sustancia
- Outputs del modelo sobre el tema — circular, no añade información nueva

Para este ejercicio, busca 3 artículos reales sobre tu tema de investigación. Guárdalos como PDFs o copia su contenido a archivos de texto.

---

## Paso 3: Indexa en el workspace

Ve a **Workspace → Documents** en Open WebUI.

Para cada fuente:
1. Haz clic en **+**
2. Sube el archivo
3. Nombra el documento de manera descriptiva: `"Chunking strategies - Lewis et al 2023"`
4. Asígnalo a una colección: crea `"investigacion-rag"` o la que corresponda
5. Espera la confirmación de procesamiento

Cuando todos los documentos estén indexados, la colección está lista para consulta.

---

## Paso 4: Sintetiza con el modelo

Abre un nuevo chat. Activa la colección que creaste (en Open WebUI verás el selector de colecciones o el toggle de RAG).

Empieza con preguntas específicas, no con "resume todo":

```
¿Qué diferencias concretas encuentras entre los enfoques de chunking
en los documentos indexados? ¿Hay contradicciones entre autores?
```

```
Según las fuentes, ¿en qué tipos de documentos falla el chunking
por tamaño fijo y por qué?
```

```
¿Qué métricas usan los autores para evaluar la calidad del retrieval?
¿Son consistentes entre fuentes o cada uno usa métricas diferentes?
```

Cada respuesta debería citar o referenciar el material que subiste. Si no lo hace, el RAG no está activo — verifica que la colección esté seleccionada en la conversación.

---

## El output final: un resumen de investigación

Al terminar las consultas, pide al modelo que sintetice:

```
Con base en todo lo que hemos discutido de las fuentes indexadas,
genera un resumen estructurado de máximo 500 palabras que responda
la pregunta original: [tu pregunta de investigación].
Incluye los puntos de acuerdo entre fuentes, las contradicciones,
y los gaps de información que quedaron sin responder.
```

Este resumen es el activo que guardas. Cópialo a tu `memoria.md` o créale su propio documento en la colección correcta de ChromaDB cuando llegues a la Parte IV.

---

## Qué acabas de hacer diferente

Sin este sistema, "investigar" significa abrir diez tabs, leer durante dos horas, tomar notas dispersas, y producir una síntesis desde tu memoria de trabajo. Con este sistema:

- Las fuentes son persistentes y consultables después
- La síntesis está fundamentada en material real que puedes citar
- El proceso es repetible — la próxima investigación sigue el mismo flujo
- El output se puede reutilizar en conversaciones futuras via RAG

Esa diferencia se vuelve más pronunciada con cada investigación que haces.

---

*← Anterior: [6.2 Primera memoria](../02-primera-memoria/README.md)*
*→ Siguiente: [6.4 Primer agente](../04-primer-agente/README.md)*
*↑ Volver al capítulo: [Capítulo 6](../README.md)*
