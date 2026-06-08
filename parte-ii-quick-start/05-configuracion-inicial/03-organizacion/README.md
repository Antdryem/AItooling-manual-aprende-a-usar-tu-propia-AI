# 5.3 Organización

> Parte II — Quick Start · Capítulo 5 · Subtema 5.3

---

Un sistema sin organización se vuelve inutilizable en semanas. Las conversaciones se acumulan sin estructura, no encuentras lo que buscas, y el historial se convierte en ruido. Definir la organización ahora — antes de tener cientos de conversaciones — es mucho más fácil que reorganizar después.

---

## Cómo organiza Open WebUI las conversaciones

Open WebUI tiene dos niveles de organización nativos:

**Historial cronológico:** todas las conversaciones aparecen en la barra lateral ordenadas por fecha de última actividad. Funciona bien hasta que tienes más de 50 conversaciones — después se vuelve difícil de navegar.

**Folders (carpetas):** puedes agrupar conversaciones en carpetas que aparecen en la barra lateral. Son el mecanismo principal de organización.

---

## Sistema de carpetas recomendado

No hay una estructura correcta universal — depende de tu trabajo. Pero hay patrones que funcionan bien:

**Por área de trabajo:**
```
📁 Coding
📁 Research
📁 Writing
📁 Decisions
📁 Scratch
```

**Por proyecto:**
```
📁 Proyecto A
📁 Proyecto B
📁 Investigación mercado
📁 Temporal
```

**Por tipo de output:**
```
📁 Análisis
📁 Borradores
📁 Código
📁 Investigación
📁 Notas
```

La recomendación: empieza simple. Cuatro o cinco carpetas máximo. Agregar más es fácil cuando lo necesites — reorganizar una taxonomía compleja es costoso.

---

## Crear carpetas en Open WebUI

En la barra lateral izquierda:
1. Haz clic en el ícono de carpeta (o en el menú de nueva carpeta)
2. Dale un nombre
3. Arrastra conversaciones existentes a la carpeta, o empieza conversaciones nuevas desde dentro de la carpeta

Las carpetas son por usuario — cada persona del sistema tiene su propia organización.

---

## La carpeta Scratch

Una carpeta específica que vale siempre tener: **Scratch** (o "Temporal", o "Borrador").

Es el lugar para conversaciones exploratorias, pruebas de prompts, y cualquier cosa que no sabes todavía si vale la pena conservar. Al final de cada semana la revisas: lo que vale se mueve a la carpeta correcta, lo demás se elimina.

Sin esta carpeta, tiendes a mezclar conversaciones de trabajo real con experimentos, y el historial pierde calidad de señal.

---

## Convención de nombres para conversaciones importantes

Open WebUI nombra las conversaciones automáticamente con el primer mensaje. El nombre automático raramente es útil para búsqueda futura.

Para conversaciones que vas a querer recuperar, renómbralas manualmente con una convención consistente:

```
[Fecha] [Tema] [Contexto]
2024-01 Arquitectura auth — decisión JWT vs sessions
2024-01 Research competidor X — pricing y positioning
2024-02 Draft post — sistemas de memoria en AItooling
```

No necesitas hacer esto para todas las conversaciones — solo para las que tienen valor de referencia futura.

---

## Lo que la organización en Open WebUI no resuelve

La organización de carpetas en Open WebUI gestiona el historial de chat. No gestiona tu base de conocimiento — eso es ChromaDB. Los dos sistemas son independientes:

- **Open WebUI folders:** organización visual del historial de conversaciones
- **ChromaDB colecciones:** organización del conocimiento indexado para retrieval

Una conversación importante puede vivir en una carpeta de Open WebUI *y* tener su síntesis indexada en ChromaDB. Los capítulos de Memoria y RAG cubren cómo conectar los dos.

---

*← Anterior: [5.2 Seguridad](../02-seguridad/README.md)*
*→ Siguiente: [5.4 Backups](../04-backups/README.md)*
*↑ Volver al capítulo: [Capítulo 5](../README.md)*
