# 6.2 Primera memoria

> Parte II — Quick Start · Capítulo 6 · Subtema 6.2

---

La memoria es lo que hace que el sistema te conozca en lugar de tratarte como un usuario anónimo en cada sesión. Este subtema implementa la primera capa de memoria: el contexto persistente que el modelo recibe al inicio de cada conversación.

No es el sistema de memoria completo — eso viene en la Parte IV. Es el primer paso funcional: que el modelo sepa quién eres y en qué trabajas sin que tengas que repetírselo cada vez.

---

## Los dos tipos de memoria que implementas aquí

**Memoria explícita vía system prompt:** contexto que tú defines manualmente y que el modelo recibe en cada conversación. Es la forma más simple y más controlable de memoria.

**Memoria de conversación en Open WebUI:** el historial de chats que persiste entre sesiones. El modelo no accede a conversaciones pasadas por defecto — pero tú puedes recuperar contexto relevante y pegarlo cuando lo necesites.

El sistema de memoria vectorial completo (ChromaDB + embeddings + retrieval automático) se construye en la Parte IV. Aquí construyes el fundamento.

---

## Paso 1: Definir tu memoria explícita

Ve a **Settings → Personalization → System Prompt** en tu perfil de Open WebUI.

Escribe tu contexto base. Sé específico — la vaguedad aquí produce respuestas genéricas:

```
# Contexto personal
Soy [tu nombre], [tu rol] en [tu empresa o contexto].
Stack técnico principal: [lenguajes, frameworks, servicios que usas].
Proyectos activos: [los 2-3 más relevantes con una línea de contexto cada uno].

# Cómo trabajo
Prefiero respuestas directas sin introducción innecesaria.
Cuando hay trade-offs, quiero verlos explícitos — no una sola recomendación.
Si algo puede fallar en producción, dímelo antes de que yo lo descubra.

# Contexto de negocio (si aplica)
[Tu industria, tu cliente típico, tus restricciones relevantes]
```

Este prompt lo refinás con el tiempo. Cada vez que notes que el modelo asume algo incorrecto, lo corriges aquí. En tres meses, este documento es un modelo mental preciso de tu contexto de trabajo.

---

## Paso 2: Verificar que la memoria funciona

Abre una nueva conversación y pregunta algo que dependa del contexto que acabas de definir:

```
¿Qué lenguaje usarías para el script de migración que necesito?
```

Sin system prompt, el modelo preguntaría "¿qué lenguajes usas?" o daría una respuesta genérica. Con el system prompt que definiste, debería usar el stack que especificaste sin preguntar.

Si la respuesta ignora tu contexto, revisa que el system prompt esté guardado correctamente y que aplique a todas las conversaciones (no solo a la actual).

---

## Paso 3: Tu primera nota de memoria manual

El system prompt es estático — lo actualizas tú manualmente. Para capturar conocimiento dinámico de conversaciones, el flujo manual es simple:

Al terminar una conversación importante, agrega al final:

```
Resume en 3-5 puntos los aprendizajes o decisiones clave de esta conversación
que valga la pena recordar para sesiones futuras.
```

Copia ese resumen. Guárdalo en un archivo `memoria.md` en tu sistema — puede ser tan simple como esto:

```markdown
# Memoria de trabajo

## 2024-01-15 — Decisión de arquitectura auth
- Elegimos JWT sobre sessions por [razón]
- El refresh token tiene 30 días de expiración
- Guardamos el token en httpOnly cookie, no en localStorage

## 2024-01-18 — Research sobre ChromaDB
- La versión 0.4+ cambió la API de persist() — ya no existe
- PersistentClient reemplaza a Client + persist()
- Los embeddings por defecto son de sentence-transformers
```

Cuando en una sesión futura necesites ese contexto, lo pegas en el chat. Es manual y requiere disciplina — pero funciona de inmediato, sin infraestructura adicional.

---

## La diferencia entre esto y la memoria real

Lo que construiste aquí es el fundamento — funciona y tiene valor inmediato. La diferencia con el sistema de memoria completo de la Parte IV:

| Memoria manual (ahora) | Memoria vectorial (Parte IV) |
|---|---|
| Tú decides qué guardar | El sistema indexa automáticamente |
| Tú buscas y pegas el contexto | El retrieval es automático por relevancia |
| Escala hasta ~50 entradas cómodamente | Escala a miles de documentos |
| Cero infraestructura adicional | Requiere ChromaDB + pipeline de embeddings |

Para las próximas semanas mientras construyes el resto del stack, la memoria manual es suficiente y mejor que nada.

---

*← Anterior: [6.1 Primer documento](../01-primer-documento/README.md)*
*→ Siguiente: [6.3 Primera investigación](../03-primera-investigacion/README.md)*
*↑ Volver al capítulo: [Capítulo 6](../README.md)*
