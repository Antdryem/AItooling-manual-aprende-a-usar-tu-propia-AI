# 4.6 Primera conversación

> Parte II — Quick Start · Capítulo 4 · Subtema 4.6

---

El sistema está funcionando. Ahora lo pruebas de manera que te diga algo útil sobre su estado real — no solo "hola mundo", sino una verificación que confirma que el stack completo responde correctamente.

---

## La primera conversación de verificación

En Open WebUI, haz clic en **New Chat**. Selecciona `llama3.2:3b` en el selector de modelos (esquina superior izquierda o en el campo de chat).

Envía este prompt:

```
Describe en 3 puntos cuál es tu limitación más importante como modelo de lenguaje,
siendo honesto sobre lo que no puedes hacer bien.
```

Un modelo funcionando correctamente responderá algo coherente sobre alucinaciones, falta de conocimiento actualizado, y ausencia de razonamiento causal real. No importa el contenido exacto — importa que responda en streaming (token por token), sin errores, y sin colgarse.

**Si la respuesta llega en streaming y es coherente:** todo funciona. Continúa.

**Si el chat se queda esperando indefinidamente:** Ollama no está respondiendo. Verifica:
```bash
ollama ps
# ¿Hay algún modelo cargado?

docker logs open-webui --tail 50
# ¿Hay errores de conexión a Ollama?
```

**Si la respuesta es muy lenta** (más de 5 segundos por token en CPU): es normal si no tienes GPU. Los modelos en CPU son lentos — considera usar modelos remotos via OpenRouter para trabajo real mientras experimentas localmente.

---

## Qué acabas de verificar

Con esa primera conversación confirmaste cinco cosas:

```
1. Open WebUI está corriendo y accesible desde el browser       ✓
2. El login y la sesión funcionan                               ✓
3. Open WebUI se conectó exitosamente a Ollama                  ✓
4. Ollama cargó el modelo en memoria                            ✓
5. El modelo genera texto coherente y lo transmite en streaming ✓
```

Si alguno de estos pasos hubiera fallado, habrías visto un error antes de llegar aquí.

---

## Explorar la interfaz antes de seguir

Antes de continuar con el siguiente capítulo, familiarízate con los elementos básicos de Open WebUI:

**Barra lateral izquierda:**
- Historial de conversaciones ordenado por fecha
- Botón de nueva conversación

**Panel central:**
- Campo de mensaje con soporte de archivos adjuntos (ícono de clip)
- Selector de modelo encima del campo
- Las respuestas se renderizan en Markdown — código con syntax highlighting, tablas, listas

**Ícono de usuario (esquina superior derecha):**
- **Settings:** preferencias personales (idioma, tema, formato)
- **Admin Panel:** configuración del sistema (solo visible para admin)

---

## El estado del sistema al final de este capítulo

```
✅ Docker instalado y funcionando
✅ Open WebUI corriendo en http://localhost:3000
✅ Ollama instalado y sirviendo en localhost:11434
✅ llama3.2:3b descargado y respondiendo
✅ Cuenta de administrador creada
✅ Primera conversación completada
```

Este es el baseline. Todo lo que construyes a partir de aquí — configuración, memoria, agentes, automatizaciones — se agrega encima de este stack mínimo que ya funciona.

El siguiente capítulo cubre la configuración inicial: usuarios, seguridad, organización, y backups. Las cosas aburridas que vale la pena hacer antes de empezar a construir en serio.

---

*← Anterior: [4.5 Primer login](../05-primer-login/README.md)*
*→ Siguiente capítulo: Capítulo 5 — Configuración inicial*
*↑ Volver al capítulo: [Capítulo 4](../README.md)*
