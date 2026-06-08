# 2.5 Embeddings

> Parte I — Fundamentos · Capítulo 2 · Subtema 2.5

---

Los embeddings son la tecnología que hace posible la búsqueda semántica — buscar por significado en lugar de por palabras exactas. Sin embeddings, no hay RAG. Sin RAG, no hay memoria útil.

---

## Qué es un embedding

Un embedding es una representación numérica del significado de un texto. Toma una frase, un párrafo, o un documento, y lo convierte en una lista de números — un vector en un espacio de alta dimensión.

La propiedad clave: **textos con significados similares producen vectores cercanos en ese espacio**.

```
"Estrategias de pricing para SaaS"
→ [0.23, -0.87, 0.41, 0.09, ...]  (vector de 768 o 1536 dimensiones)

"Cómo cobrar por tu producto de software"
→ [0.21, -0.83, 0.44, 0.11, ...]  (vector muy cercano al anterior)

"Recetas de cocina italiana"
→ [-0.54, 0.32, -0.71, 0.88, ...]  (vector lejano a ambos)
```

Esto permite encontrar documentos relevantes para una consulta aunque no compartan ninguna palabra exacta.

---

## Por qué importa en AItooling

Sin embeddings, la búsqueda en tu base de conocimiento es keyword search — buscas "pricing" y solo encuentras documentos que contienen esa palabra exacta.

Con embeddings:
- Buscas "cómo cobrar por mi producto" y encuentras el documento sobre "estrategias de monetización" aunque no contenga las palabras de tu consulta
- El sistema entiende que "reunión con el cliente" y "call con el prospect" hablan de lo mismo
- Puedes recuperar el resumen correcto aunque no recuerdes las palabras exactas que usaste cuando lo escribiste

---

## Cómo funciona el proceso completo

```
INDEXACIÓN (ocurre cuando agregas documentos):

Documento → chunking (dividir en fragmentos)
                │
                ▼
         Modelo de embedding
                │
                ▼
         Vector numérico
                │
                ▼
         ChromaDB (almacena el vector + el texto original)


RETRIEVAL (ocurre cuando haces una consulta):

Tu consulta → Modelo de embedding → Vector de consulta
                                          │
                                          ▼
                              ChromaDB busca los K vectores
                              más cercanos (similaridad coseno)
                                          │
                                          ▼
                              Retorna los fragmentos de texto
                              correspondientes a esos vectores
```

El modelo de embedding es el mismo en ambos pasos. Si cambias el modelo, necesitas re-indexar todos tus documentos.

---

## Qué modelo de embedding usar

| Modelo | Dimensiones | Uso recomendado |
|---|---|---|
| `nomic-embed-text` (Ollama) | 768 | Local, gratuito, buena calidad general |
| `mxbai-embed-large` (Ollama) | 1024 | Local, mejor calidad que nomic |
| `text-embedding-3-small` (OpenAI) | 1536 | Remoto, excelente calidad, bajo costo |
| `text-embedding-3-large` (OpenAI) | 3072 | Remoto, máxima calidad, más caro |

Para empezar: `nomic-embed-text` via Ollama. Es gratuito, corre local, y su calidad es suficiente para la mayoría de los casos de uso de knowledge base personal.

Para producción con alta exigencia de retrieval: `text-embedding-3-small` de OpenAI tiene mejor calidad y su costo es mínimo (menos de $0.001 por MB de texto).

---

## El error más común

Usar un modelo de embedding para indexar y otro diferente para las consultas. El sistema de coordenadas tiene que ser el mismo: si indexaste con `nomic-embed-text`, tienes que consultar con `nomic-embed-text`. Mezclarlos produce resultados sin sentido — como buscar en un mapa de Madrid con coordenadas GPS de Ciudad de México.

---

*← Anterior: [2.4 LLMs](../04-llms/README.md)*
*→ Siguiente: [2.6 ChromaDB](../06-chromadb/README.md)*
*↑ Volver al capítulo: [Capítulo 2](../README.md)*
