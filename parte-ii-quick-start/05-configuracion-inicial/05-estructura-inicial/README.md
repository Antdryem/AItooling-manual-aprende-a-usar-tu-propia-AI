# 5.5 Estructura inicial

> Parte II — Quick Start · Capítulo 5 · Subtema 5.5

---

La estructura inicial es el conjunto de decisiones de configuración que defines una vez y que dan forma a cómo usas el sistema todos los días: el system prompt por defecto, los modelos disponibles, y la organización base de tus carpetas. Tomarlas ahora evita tener que reorganizar después.

---

## System prompt por defecto

El system prompt por defecto es la instrucción que recibe el modelo al inicio de cada nueva conversación, antes de cualquier mensaje tuyo. Es donde defines el contexto permanente que quieres que el modelo siempre tenga.

Ve a **Settings → Personalization → System Prompt** (en tu perfil de usuario, no en Admin Panel).

Un system prompt inicial útil para AItooling personal:

```
Eres un asistente técnico senior. Mi stack principal es Python, TypeScript,
y servicios AWS. Cuando respondas sobre código, usa estos lenguajes por defecto
a menos que especifique otro.

Principios de respuesta:
- Ve directo al punto. No repitas la pregunta ni hagas introducción innecesaria.
- Si algo puede salir mal, dímelo antes de que lo descubra solo.
- Cuando hay trade-offs importantes, explícalos. No des una sola opción
  como si fuera la única correcta.
- Si necesitas más contexto para responder bien, pregunta antes de asumir.

No eres un asistente genérico — tenemos conversaciones técnicas concretas.
```

Este prompt evolucionará. La primera versión no tiene que ser perfecta — tiene que ser mejor que nada. Ajústalo cada vez que notes que el modelo asume algo incorrecto sobre ti o tu trabajo.

---

## Configurar los modelos disponibles

En **Admin Panel → Settings → Models** puedes controlar qué modelos aparecen en el selector y cómo se presentan.

Si tienes varios modelos descargados en Ollama, todos aparecen por defecto. Para un setup limpio, oculta los que no uses regularmente — menos opciones en el selector hace el flujo más rápido.

Si vas a agregar modelos remotos (OpenRouter, OpenAI), este es el momento de configurar las API keys:

```
Admin Panel → Settings → Connections → OpenAI API
URL:     https://openrouter.ai/api/v1
API Key: tu-api-key-de-openrouter
```

Después de guardar, todos los modelos disponibles en OpenRouter aparecen en el selector junto a tus modelos locales de Ollama.

---

## Estructura de carpetas inicial

Con la convención de organización definida en 5.3, crea las carpetas ahora — antes de tener conversaciones que organizar.

Una estructura mínima que funciona para la mayoría de los casos:

```
📁 Work
   └── Conversaciones relacionadas con proyectos y trabajo técnico

📁 Research
   └── Investigaciones de mercado, temas técnicos, competidores

📁 Writing
   └── Borradores, posts, documentación

📁 Decisions
   └── Conversaciones donde tomaste o documentaste una decisión importante

📁 Scratch
   └── Experimentos, pruebas de prompts, conversaciones temporales
```

Crea las carpetas vacías ahora. Tener la estructura lista hace que clasificar cada nueva conversación sea un hábito natural, no una decisión que pospones.

---

## El workspace de ChromaDB (adelanto)

Aunque ChromaDB se instala y configura en detalle en la Parte IV, vale definir ahora la estructura de colecciones que vas a usar, para que cuando llegues ahí ya tengas claridad:

```python
# Colecciones que crearás (no ejecutes esto todavía)
colecciones = [
    "libros",           # resúmenes y highlights de libros
    "articulos",        # artículos guardados e investigación
    "notas",            # notas propias, ideas, aprendizajes
    "conversaciones",   # resúmenes de conversaciones importantes
    "proyectos",        # documentación de proyectos activos
    "personas",         # notas sobre contactos, CRM personal
]
```

Esta estructura espeja la organización de Open WebUI pero vive en ChromaDB para retrieval semántico. Los dos sistemas se complementan — Open WebUI para navegar el historial de chat, ChromaDB para recuperar conocimiento por significado.

---

## Checklist de configuración inicial completa

Antes de pasar al siguiente capítulo, verifica:

```
☐ Registro de nuevos usuarios configurado (habilitado o deshabilitado según tu caso)
☐ Contraseña de admin robusta
☐ HTTPS configurado si el sistema es accesible desde fuera de localhost
☐ Backup automatizado corriendo (cron job activo)
☐ System prompt por defecto definido
☐ Modelos disponibles configurados en el selector
☐ Carpetas iniciales creadas en Open WebUI
☐ Estructura de colecciones ChromaDB planificada (se implementa en Parte IV)
```

Con esto en su lugar, el sistema está listo para el trabajo real. El siguiente capítulo cubre las primeras victorias: el primer documento indexado, la primera memoria, la primera investigación, el primer agente.

---

*← Anterior: [5.4 Backups](../04-backups/README.md)*
*→ Siguiente capítulo: Capítulo 6 — Primeras victorias*
*↑ Volver al capítulo: [Capítulo 5](../README.md)*
