# 2.7 Memoria

> Parte I — Fundamentos · Capítulo 2 · Subtema 2.7

---

La memoria es lo que convierte un chatbot en un sistema. Sin memoria, cada conversación empieza desde cero. Con memoria, el sistema acumula contexto sobre ti, tus proyectos, tus decisiones y tu conocimiento — y lo usa cuando es relevante.

---

## Los tres tipos de memoria en AItooling

No existe "la memoria" como una sola cosa. Hay tres capas con propósitos distintos:

```
┌─────────────────────────────────────────────────────┐
│  MEMORIA DE CORTO PLAZO                              │
│  El contexto activo de la conversación actual        │
│  Vive en el prompt. Desaparece al cerrar el chat.    │
├─────────────────────────────────────────────────────┤
│  MEMORIA DE LARGO PLAZO                              │
│  ChromaDB + embeddings                               │
│  Documentos, notas, conversaciones indexadas.        │
│  Persiste indefinidamente. Se recupera por relevancia│
├─────────────────────────────────────────────────────┤
│  MEMORIA ESTRUCTURADA                                │
│  Base de datos relacional o JSON                     │
│  Hechos concretos: nombre, proyectos, preferencias,  │
│  contactos, fechas, decisiones tomadas.              │
│  Se consulta directamente, no por similaridad.       │
└─────────────────────────────────────────────────────┘
```

---

## Memoria de corto plazo: el contexto activo

Es el historial de la conversación actual. Cada mensaje que intercambias con el LLM se acumula en el contexto hasta que se llena la ventana o cierras el chat.

**El problema:** Los LLMs tienen ventanas de contexto finitas. Una conversación larga eventualmente pierde los mensajes del principio. El modelo literalmente no puede "ver" lo que dijiste hace 50 mensajes si el contexto está lleno.

**La solución parcial:** Resumir conversaciones largas e inyectar el resumen al principio del contexto. Algunos sistemas hacen esto automáticamente.

---

## Memoria de largo plazo: ChromaDB

Todo lo que quieres que el sistema recuerde más allá de la conversación actual va a ChromaDB. El backend lo recupera cuando es relevante y lo inyecta en el contexto.

```
Tú subes un resumen de un libro → se indexa en ChromaDB
Semana siguiente, preguntas sobre ese tema
→ El backend recupera el resumen de ChromaDB
→ Lo incluye en el prompt
→ El LLM responde con ese conocimiento
```

Lo que vale la pena indexar: documentos de referencia, resúmenes de investigación, notas de proyectos, transcripciones de meetings importantes, aprendizajes que quieres poder recuperar.

Lo que no vale la pena indexar: conversaciones triviales, borradores desechados, información temporal que no tendrá valor en 3 meses.

---

## Memoria estructurada: hechos concretos

Hay información que no necesita búsqueda semántica — simplemente necesitas que el sistema la sepa y la use. Tu nombre. Los proyectos en los que trabajas. Tus preferencias de formato. Los contactos importantes y su contexto.

Esta información va en una estructura simple — puede ser un archivo JSON, una tabla en SQLite, o los metadatos de tus colecciones en ChromaDB:

```json
{
  "usuario": "Andrés",
  "rol": "Backend Engineer",
  "proyectos_activos": ["SaaS de análisis", "sistema de outreach LinkedIn"],
  "preferencias": {
    "formato_respuesta": "conciso con ejemplos",
    "idioma_código": "Python, TypeScript"
  },
  "contactos_clave": [
    {"nombre": "...", "empresa": "...", "contexto": "..."}
  ]
}
```

El backend lo inyecta en el system prompt de cada conversación. El LLM siempre tiene ese contexto disponible sin necesidad de que tú lo repitas.

---

## El flujo de memoria completo

```
Nueva conversación:
  Backend carga memoria estructurada → va al system prompt
  Backend evalúa la consulta → recupera contexto relevante de ChromaDB
  Conversación ocurre con ese contexto

Al finalizar:
  Backend evalúa si hay algo nuevo que vale guardar
  Si sí → indexa en ChromaDB y/o actualiza memoria estructurada
  El conocimiento se acumula
```

La clave es ese último paso. La mayoría de los sistemas no lo implementan — las conversaciones ocurren y se pierden. Implementar el guardado automático (o semi-automático con tu aprobación) es lo que hace que el sistema mejore con el tiempo.

---

## Qué no guardar

Más información no es mejor información. Una base de conocimiento llena de ruido produce retrieval de baja calidad — el sistema recupera fragmentos irrelevantes y el LLM genera respuestas menos útiles.

Criterio de guardado: ¿En 6 meses querrás poder consultar esto? Si la respuesta no es claramente sí, no lo guardes.

---

*← Anterior: [2.6 ChromaDB](../06-chromadb/README.md)*
*→ Siguiente: [2.8 Agentes](../08-agentes/README.md)*
*↑ Volver al capítulo: [Capítulo 2](../README.md)*
