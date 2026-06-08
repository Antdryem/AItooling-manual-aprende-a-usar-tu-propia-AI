# 4.4 Primer modelo

> Parte II — Quick Start · Capítulo 4 · Subtema 4.4

---

Con Ollama instalado, el siguiente paso es descargar un modelo. Este subtema te da el modelo correcto para empezar según tu hardware, te explica qué está pasando durante la descarga, y verifica que todo funciona antes de continuar.

---

## Qué modelo descargar primero

La respuesta depende de tu RAM disponible:

| RAM disponible | Modelo recomendado | Comando | Tamaño |
|---|---|---|---|
| 8 GB | `llama3.2:3b` | `ollama pull llama3.2:3b` | ~2 GB |
| 16 GB | `llama3.2` | `ollama pull llama3.2` | ~5 GB |
| 32 GB+ | `qwen2.5:14b` | `ollama pull qwen2.5:14b` | ~9 GB |

Si tienes dudas, empieza con `llama3.2:3b`. Es suficientemente capaz para todas las tareas de este capítulo y deja RAM libre para el resto del sistema.

---

## Descargar el modelo

```bash
ollama pull llama3.2:3b
```

Lo que verás en la terminal:

```
pulling manifest
pulling 966de95ca8a6... 100% ▕████████████████▏ 1.9 GB
pulling 04de533bb8fd... 100% ▕████████████████▏ 1.5 KB
pulling 9ca03cd91827... 100% ▕████████████████▏  2.1 KB
pulling d195e9dbb3f5... 100% ▕████████████████▏  125 B
pulling b35f4494b2a2... 100% ▕████████████████▏  564 B
verifying sha256 digest
writing manifest
success
```

La descarga puede tardar entre 2 y 20 minutos según tu conexión. El modelo se guarda en `~/.ollama/models` y no se vuelve a descargar.

---

## Qué es la cuantización y por qué importa

Los modelos que descarga Ollama vienen en formato **GGUF** con cuantización aplicada. La cuantización — proceso que reduce la precisión numérica de los pesos del modelo de 16 o 32 bits a 4 u 8 bits — permite correr modelos grandes en hardware consumer sin GPU de datacenter.

```
Modelo original (fp16):  Llama 3.2 3B = ~6 GB
Modelo cuantizado (q4):  Llama 3.2 3B = ~2 GB

Pérdida de calidad: mínima para uso general
Ganancia en velocidad y uso de RAM: significativa
```

Por default, Ollama descarga la cuantización más balanceada para tu hardware. No necesitas seleccionarla manualmente al principio.

---

## Verificar que el modelo funciona

```bash
ollama run llama3.2:3b "Explica en una oración qué es un embedding"
```

Output esperado (el tuyo será diferente, eso es normal):
```
Un embedding es una representación numérica de datos (texto, imágenes, etc.)
en un espacio vectorial de alta dimensión, donde elementos similares
se ubican cerca entre sí.
```

Si ves una respuesta coherente, el modelo funciona. Si ves errores de memoria o el proceso se cuelga, tu RAM no es suficiente para ese modelo — baja a `llama3.2:3b` o revisa cuánta RAM tienes disponible.

---

## Comandos útiles de Ollama

```bash
# Ver modelos descargados
ollama list

# Ver modelos corriendo en memoria ahora mismo
ollama ps

# Eliminar un modelo (libera el espacio en disco)
ollama rm llama3.2:3b

# Ver información de un modelo
ollama show llama3.2:3b
```

---

## El modelo queda disponible para Open WebUI

A partir de este momento, `llama3.2:3b` está disponible en `http://localhost:11434`. Cuando Open WebUI se conecte a Ollama, lo verá automáticamente en el selector de modelos — no hay configuración adicional.

Si en el futuro descargas más modelos, aparecen en Open WebUI inmediatamente sin reiniciar nada.

---

*← Anterior: [4.3 Ollama](../03-ollama/README.md)*
*→ Siguiente: [4.5 Primer login](../05-primer-login/README.md)*
*↑ Volver al capítulo: [Capítulo 4](../README.md)*
