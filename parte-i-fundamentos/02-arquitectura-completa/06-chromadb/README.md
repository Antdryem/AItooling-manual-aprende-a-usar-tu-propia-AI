# 2.6 ChromaDB

> Parte I — Fundamentos · Capítulo 2 · Subtema 2.6

---

ChromaDB es la base de datos vectorial del stack. Es donde viven los embeddings de todos tus documentos, notas y conversaciones — y es lo que hace posible recuperar información relevante en milisegundos.

---

## Qué es una base de datos vectorial

Una base de datos vectorial almacena vectores (los números que producen los modelos de embedding) y permite buscar eficientemente los más similares a un vector de consulta.

Es diferente a una base de datos relacional (como PostgreSQL) que almacena filas y columnas y busca por valores exactos. Y es diferente a Elasticsearch que busca por palabras clave. ChromaDB busca por *proximidad semántica* — qué tan parecido es el significado de dos textos.

```
PostgreSQL:  SELECT * FROM docs WHERE content LIKE '%pricing%'
ChromaDB:    dame los 5 documentos más similares a "estrategias de monetización"
```

---

## Por qué ChromaDB en este stack

Hay varias bases de datos vectoriales: Pinecone, Weaviate, Qdrant, pgvector. ChromaDB ganó su lugar en el stack de AItooling personal por razones prácticas:

| Criterio | ChromaDB | Alternativas |
|---|---|---|
| Instalación | `pip install chromadb` | Pinecone: solo cloud; Weaviate: Docker complejo |
| Self-hosted | ✅ Sí, trivialmente | Pinecone: no; Qdrant: sí pero más config |
| Persistencia local | ✅ Un directorio en disco | Variable |
| API Python | ✅ Simple e intuitiva | Más verbosas |
| Escala para uso personal | ✅ Millones de vectores sin problema | Sobredimensionadas |

Para un sistema operativo personal de IA — no para una startup con millones de usuarios — ChromaDB es la opción más pragmática.

---

## Cómo funciona internamente

ChromaDB organiza los vectores en **colecciones** — equivalentes a tablas en SQL. Cada documento que indexas se almacena como:

- El vector embedding (lista de números)
- El texto original (para recuperarlo y dárselo al LLM)
- Metadatos opcionales (fecha, fuente, tipo, etiquetas)

```python
import chromadb

# El cliente guarda todo en disco en ./mi_base
# Si usas chromadb.Client() sin argumentos, los datos se pierden al reiniciar
client = chromadb.PersistentClient(path="./mi_base")

# Una colección por tipo de conocimiento
libros = client.get_or_create_collection("libros")
notas = client.get_or_create_collection("notas")
conversaciones = client.get_or_create_collection("conversaciones")

# Agregar documentos
libros.add(
    documents=["El argumento principal de Designing Data-Intensive Applications es..."],
    metadatas=[{"autor": "Kleppmann", "fecha": "2024-01-15", "tipo": "resumen"}],
    ids=["ddia-resumen-01"]
)

# Consultar
resultados = libros.query(
    query_texts=["sistemas distribuidos y consistencia"],
    n_results=3  # los 3 fragmentos más relevantes
)
```

---

## Cómo organizar tus colecciones

La organización de colecciones importa. Una sola colección con todo mezclado funciona, pero mezcla contextos que no deberían mezclarse.

**Organización recomendada para AItooling personal:**

```
libros/          → resúmenes y highlights de libros
artículos/       → artículos guardados, investigación
notas/           → notas propias, ideas, aprendizajes
conversaciones/  → transcripciones y resúmenes de meetings
proyectos/       → documentación de proyectos activos
personas/        → notas sobre contactos, CRM personal
```

Separar por colección permite hacer retrieval más preciso: cuando buscas contexto sobre una reunión, consultas `conversaciones`, no toda la base.

---

## Lo que ChromaDB no hace

ChromaDB almacena y recupera vectores. No:
- Genera embeddings (eso lo hace el modelo de embedding)
- Razona sobre los resultados (eso lo hace el LLM)
- Tiene lógica de negocio (eso lo tiene tu backend)
- Indexa automáticamente nuevos documentos (eso lo tienes que implementar tú)

Es una base de datos especializada. Hace una cosa muy bien: búsqueda semántica eficiente.

---

*← Anterior: [2.5 Embeddings](../05-embeddings/README.md)*
*→ Siguiente: [2.7 Memoria](../07-memoria/README.md)*
*↑ Volver al capítulo: [Capítulo 2](../README.md)*
