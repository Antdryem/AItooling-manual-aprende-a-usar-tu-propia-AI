# 6.4 Primer agente

> Parte II — Quick Start · Capítulo 6 · Subtema 6.4

---

Un agente es un LLM con herramientas. En lugar de solo generar texto, puede ejecutar acciones. Tu primer agente va a hacer algo concreto y verificable: buscar información actualizada en la web y sintetizarla — algo que el modelo base sin herramientas no puede hacer.

---

## La herramienta más útil para empezar: búsqueda web

Open WebUI tiene soporte nativo para herramientas (tools) que el modelo puede invocar. La más útil para empezar es la búsqueda web — permite que el modelo consulte información actual antes de responder.

Esto resuelve directamente la limitación de fecha de corte: cuando el agente tiene búsqueda web, puede responder sobre eventos recientes, precios actuales, versiones actuales de librerías, y cualquier cosa que haya cambiado después del training del modelo.

---

## Configurar búsqueda web en Open WebUI

Ve a **Admin Panel → Settings → Web Search**.

Open WebUI soporta varios proveedores de búsqueda. El más simple de configurar sin costo:

**DuckDuckGo (sin API key, gratis):**
- Selecciona `DuckDuckGo` como motor
- No requiere configuración adicional
- Limitación: menos resultados que Brave o Google, sin personalización

**Brave Search (recomendado, API key gratuita):**
1. Crea cuenta en `https://brave.com/search/api/`
2. El tier gratuito incluye 2,000 queries/mes — suficiente para uso personal
3. Copia la API key
4. En Open WebUI selecciona `Brave` e ingresa la key

Guarda la configuración. La búsqueda web ya está disponible como herramienta.

---

## Activar el agente en una conversación

En cualquier chat, busca el ícono de herramientas (generalmente un ícono de rayo ⚡ o de llave 🔧 junto al campo de mensaje). Activa **Web Search**.

Cuando la búsqueda web está activa, el modelo decide autónomamente si necesita buscar o si puede responder con su conocimiento. No siempre busca — lo hace cuando evalúa que la información podría estar desactualizada o que no la conoce con certeza.

---

## Tu primera consulta con agente

Con la búsqueda web activada, prueba algo que el modelo base no podría responder correctamente:

```
¿Cuál es la versión estable actual de Ollama y qué cambios
introdujo en los últimos dos releases?
```

Lo que verás:
```
[El modelo invoca la herramienta de búsqueda]
Buscando: "Ollama latest release 2024"

[Recibe resultados]
[Sintetiza la respuesta con información actual]

Según la información actual, Ollama está en la versión X.X.X
lanzada el [fecha]. Los cambios principales incluyen...
```

La diferencia con el modelo base es visible: en lugar de decirte "no tengo información después de mi fecha de corte", el agente busca, encuentra, y responde con datos reales.

---

## Qué hace el agente internamente

El ciclo que ocurre en background:

```
1. Recibes el mensaje del usuario

2. El modelo evalúa: ¿necesito buscar?
   → "versión actual de Ollama" → sí, puede haber cambiado
   → "qué es un transformer" → no, es conocimiento estable

3. Si decide buscar:
   → Formula una query de búsqueda
   → Llama a la API del motor configurado
   → Recibe los top N resultados (título, snippet, URL)

4. El modelo lee los resultados y decide:
   → ¿Tengo suficiente información?
   → ¿Necesito buscar más con otra query?

5. Genera la respuesta final con la información recuperada
```

Este ciclo puede repetirse — si la primera búsqueda no da resultado suficiente, el modelo reformula y vuelve a buscar. Eso es la parte "agente": el modelo tiene agencia sobre cuándo y cómo usar la herramienta.

---

## Los límites de este primer agente

Lo que este agente puede hacer: buscar y sintetizar información pública en la web.

Lo que no puede hacer todavía:
- Acceder a tus archivos locales
- Escribir o modificar archivos
- Llamar a APIs externas (Slack, GitHub, tu base de datos)
- Ejecutar código

Esas capacidades vienen con MCP servers — la Parte VI cubre cómo conectar herramientas más potentes. Este primer agente demuestra el patrón. Los siguientes lo expanden.

---

*← Anterior: [6.3 Primera investigación](../03-primera-investigacion/README.md)*
*→ Siguiente: [6.5 Primer flujo completo](../05-primer-flujo-completo/README.md)*
*↑ Volver al capítulo: [Capítulo 6](../README.md)*
