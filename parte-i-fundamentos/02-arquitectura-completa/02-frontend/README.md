# 2.2 Frontend

> Parte I — Fundamentos · Capítulo 2 · Subtema 2.2

---

El frontend es la capa con la que interactúas todos los días. Es donde escribes tus mensajes, ves las respuestas, gestionas conversaciones, y configuras modelos. En un stack AItooling self-hosted, esta pieza es **Open WebUI**.

---

## Qué es Open WebUI

Open WebUI es una aplicación web de código abierto diseñada para ser la interfaz de cualquier LLM compatible. Visualmente se parece a ChatGPT — chat, historial de conversaciones, selección de modelo. Pero corre en tu propio servidor, se conecta a tus modelos locales o remotos, y te da control total sobre los datos.

```
Tú → Open WebUI → Ollama (local) o OpenRouter (cloud)
                ↕
           Tu backend / agentes / RAG pipeline
```

No hay ningún dato que salga de tu infraestructura a menos que tú lo configures explícitamente.

---

## Qué hace el frontend (y qué no hace)

**Hace:**
- Enviar tu mensaje al backend o directamente al LLM via API
- Mostrar la respuesta en streaming (token por token, como ChatGPT)
- Gestionar el historial de conversaciones
- Permitir seleccionar el modelo activo
- Gestionar archivos subidos para RAG ligero
- Administrar usuarios si el sistema lo usan varias personas
- Mostrar imágenes generadas, código con syntax highlighting, tablas Markdown

**No hace:**
- Razonar sobre tu mensaje
- Recuperar contexto de ChromaDB por sí solo
- Ejecutar agentes
- Tomar decisiones de orquestación

Todo lo que ocurre "detrás" del chat — retrieval, memoria, herramientas — lo maneja el backend. El frontend es solo la ventana.

---

## Por qué Open WebUI y no otra cosa

Hay otras interfaces: Lobe Chat, Chatbot UI, interfaces propias en React. Open WebUI ganó tracción por razones concretas:

| Característica | Open WebUI | Alternativas típicas |
|---|---|---|
| Conexión nativa a Ollama | ✅ Nativa | Requiere configuración manual |
| Soporte multi-modelo | ✅ Sí | Variable |
| Gestión de usuarios | ✅ Integrada | Generalmente no |
| RAG básico integrado | ✅ Sí | No |
| Self-hosted, sin telemetría | ✅ Sí | Variable |
| Activamente mantenido | ✅ Sí | Variable |

Para la mayoría de los casos de uso de AItooling personal o de equipo pequeño, Open WebUI es suficiente y no necesitas construir tu propio frontend.

---

## Cuándo sí necesitas un frontend propio

Hay casos donde Open WebUI no alcanza:

- **Necesitas una UX completamente diferente** — por ejemplo, una interfaz específica para un flujo de trabajo concreto (revisión de código, gestión de CRM, pipeline de contenido)
- **Integración profunda con tu stack existente** — si el frontend tiene que conectarse directamente con tu base de datos, tu sistema de autenticación, o tu UI de producto
- **Distribución a usuarios no técnicos** — Open WebUI asume cierta comodidad técnica

En esos casos, construyes una interfaz con las herramientas que ya conoces (React, Next.js, o lo que uses) y conectas al backend vía API. El frontend es la capa más reemplazable del stack.

---

## Lo que verás cuando lo instales

Cuando Open WebUI está corriendo, accedes desde el browser a `http://localhost:3000` (o tu dominio si lo expusiste con reverse proxy). Lo que encuentras:

```
Barra lateral izquierda:
  - Historial de conversaciones organizadas por fecha
  - Colecciones / carpetas para organizar chats
  - Acceso a modelos disponibles

Panel central:
  - Campo de mensaje con soporte de archivos adjuntos
  - Selector de modelo en la parte superior
  - Respuesta en streaming con Markdown renderizado

Menú de configuración:
  - Gestión de usuarios y roles
  - Configuración de conexiones (Ollama, OpenAI-compatible APIs)
  - Configuración de RAG y documentos
  - Personalización del system prompt por defecto
```

---

## El error más común

Confundir el frontend con el sistema. Open WebUI es la cara visible, pero el valor real del stack AItooling está en lo que no ves: la memoria, el retrieval, los agentes. Mucha gente instala Open WebUI, lo conecta a un modelo, y cree que ya tiene "AItooling". Tiene una interfaz bonita para chatear con un LLM — que es un buen comienzo, pero no es el sistema completo.

El frontend es el punto de entrada. El sistema es todo lo que hay detrás.

---

*← Anterior: [2.1 Vista general](../01-vista-general/README.md)*
*→ Siguiente: [2.3 Backend](../03-backend/README.md)*
*↑ Volver al capítulo: [Capítulo 2](../README.md)*
