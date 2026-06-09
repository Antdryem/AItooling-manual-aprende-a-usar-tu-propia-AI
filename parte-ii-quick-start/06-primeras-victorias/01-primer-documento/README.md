# 6.1 Primer documento

> Parte II — Quick Start · Capítulo 6 · Subtema 6.1

---

Indexar un documento es la primera capacidad real del sistema: tomas un PDF, un artículo, o cualquier texto, lo subes, y el sistema lo convierte en conocimiento consultable. A partir de ese momento puedes hacerle preguntas al documento en lenguaje natural — no buscas palabras, preguntas por significado.

---

## Qué pasa cuando subes un documento

Cuando subes un archivo a Open WebUI, ocurre esta secuencia en background:

```
1. El archivo llega al servidor de Open WebUI
2. Se extrae el texto (para PDFs usa PyMuPDF, para .docx usa python-docx)
3. El texto se divide en chunks — fragmentos de ~500 tokens con overlap
   El overlap (solapamiento) entre chunks evita que una idea quede
   cortada en el límite entre dos fragmentos
4. Cada chunk pasa por el modelo de embedding configurado
   → sale un vector numérico que representa su significado
5. El vector + el texto original se almacenan en la base vectorial interna
6. El documento queda disponible para consulta semántica
```

Todo esto ocurre en segundos para documentos pequeños, en minutos para PDFs largos.

---

## Subir tu primer documento

Para este ejercicio usa un documento que ya conoces — algo que hayas leído y del que puedas verificar si las respuestas son correctas. Un artículo técnico, las notas de un libro, o cualquier PDF de trabajo.

**Desde Open WebUI:**

1. Abre un nuevo chat
2. Haz clic en el ícono de clip (adjuntar archivo) junto al campo de mensaje
3. Selecciona tu documento (PDF, TXT, DOCX, MD)
4. Espera a que aparezca el ícono de procesamiento completado
5. Escribe tu primera pregunta sobre el documento

El documento queda disponible solo para esa conversación cuando lo adjuntas así. Para indexarlo de manera persistente — que esté disponible en conversaciones futuras — usa la sección de documentos del workspace (paso siguiente).

---

## Indexación persistente en el workspace

El adjunto por conversación es útil pero efímero. Para que el documento esté disponible siempre:

1. Ve al menú lateral → **Workspace → Documents**
2. Haz clic en **+** (agregar documento)
3. Sube el archivo o pega una URL
4. Dale un nombre y una descripción breve
5. Asígnalo a una colección (crea una si no tienes ninguna: "libros", "investigación", o la que corresponda)

Los documentos en el workspace persisten y están disponibles en cualquier conversación futura cuando activas el RAG.

---

## Hacer la primera consulta real

Con el documento indexado, prueba estas consultas en orden de complejidad creciente:

**Consulta directa:**
```
¿Cuál es el argumento principal de este documento?
```

**Consulta específica:**
```
¿Qué dice el documento sobre [tema específico que sabes que está ahí]?
```

**Consulta de síntesis:**
```
¿Hay alguna contradicción o tensión entre los puntos que plantea el autor?
```

**Consulta de aplicación:**
```
¿Cómo aplica lo que dice este documento a [tu contexto específico]?
```

La última consulta es la más interesante: el modelo conecta el contenido del documento con el contexto que tú provees. Eso no lo hace un buscador de texto.

---

## Qué verificar para saber que funcionó

La respuesta correcta cita o parafrasea contenido real del documento, no inventa información. Si la respuesta suena genérica y podría venir de cualquier lugar — no del documento específico que subiste — hay un problema de retrieval.

Para diagnosticar, activa la vista de fuentes en Open WebUI: debajo de cada respuesta RAG verás los chunks que el sistema recuperó. Si los chunks son relevantes pero la respuesta no los usa bien, es un problema del modelo. Si los chunks no son relevantes, es un problema de retrieval o de chunking.

---

## El error más común en este paso

Subir un documento escaneado como imagen PDF. Open WebUI extrae texto — no procesa imágenes. Un PDF escaneado sin OCR produce un documento "vacío" desde la perspectiva del sistema: el archivo existe pero no hay texto que indexar.

Si tu PDF es escaneado, necesitas pasarlo por OCR primero. `ocrmypdf` es la herramienta estándar en Linux/macOS:

```bash
pip install ocrmypdf
ocrmypdf documento-escaneado.pdf documento-con-texto.pdf
```

Después sube `documento-con-texto.pdf`.

---

*→ Siguiente: [6.2 Primera memoria](../02-primera-memoria/README.md)*
*↑ Volver al capítulo: [Capítulo 6](../README.md)*
