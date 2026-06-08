# 4.3 Ollama

> Parte II — Quick Start · Capítulo 4 · Subtema 4.3

---

Ollama es el servidor que corre modelos de lenguaje localmente en tu máquina. Lo instalas una vez, le dices qué modelos quieres, y expone una API compatible con OpenAI en `localhost:11434`. Open WebUI se conecta a esa API para enviar prompts y recibir respuestas.

La analogía: Ollama es como un servidor de base de datos — corre en background, gestiona los recursos, y responde a las consultas que le llegan. Tú no interactúas con él directamente en el día a día.

---

## Instalación

### macOS y Linux

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Este script detecta tu sistema operativo y arquitectura, descarga el binario correcto, lo instala en `/usr/local/bin/ollama`, y configura el servicio para que inicie automáticamente.

### Windows

Descarga el instalador desde `https://ollama.com/download/windows` y ejecútalo. Instala Ollama como servicio de Windows.

---

## Verificar la instalación

```bash
ollama --version
# Output esperado: ollama version 0.x.x

# Verificar que el servicio está corriendo
curl http://localhost:11434
# Output esperado: "Ollama is running"
```

Si el servicio no está corriendo en Linux:

```bash
sudo systemctl start ollama
sudo systemctl enable ollama  # para que inicie con el sistema
```

En macOS, Ollama inicia automáticamente y aparece como ícono en la barra de menú.

---

## Cómo funciona internamente

Cuando le pides a Ollama que cargue un modelo, hace tres cosas:

```
1. Descarga el modelo (primera vez) desde ollama.com/library
   → Los modelos se guardan en ~/.ollama/models
   → No se vuelven a descargar si ya los tienes

2. Carga el modelo en RAM (o VRAM si tienes GPU)
   → Esto tarda entre 2 y 30 segundos según el tamaño del modelo
   → El modelo queda cargado en memoria para responder rápido

3. Expone la API en localhost:11434
   → Acepta requests en formato compatible con la API de OpenAI
   → Open WebUI y cualquier cliente compatible pueden conectarse aquí
```

El modelo permanece cargado en memoria mientras haya actividad reciente. Si no hay requests por un tiempo configurable, Ollama lo descarga de RAM para liberar recursos.

---

## Configuración de GPU (si tienes NVIDIA)

Si tienes una GPU NVIDIA con los drivers instalados, Ollama la detecta y usa automáticamente. No hay configuración adicional.

Verifica que Ollama ve tu GPU:

```bash
ollama run llama3.2 "hola"
# En los logs verás algo como:
# llm_load_tensors: offloaded 28/28 layers to GPU
# Eso confirma que está usando la GPU
```

Si tienes GPU AMD (ROCm) o Apple Silicon (Metal), Ollama también las soporta — la detección es automática en ambos casos.

---

## El directorio de modelos

Por default, los modelos se guardan en:

```
macOS / Linux:  ~/.ollama/models/
Windows:        C:\Users\<usuario>\.ollama\models\
```

Si tu disco de sistema tiene poco espacio, puedes cambiar la ubicación con la variable de entorno `OLLAMA_MODELS`:

```bash
# En ~/.bashrc o ~/.zshrc
export OLLAMA_MODELS=/ruta/con/mas/espacio/.ollama/models
```

Reinicia el servicio después de cambiar esto.

---

## Error común: puerto 11434 ocupado

Si otro proceso usa el puerto 11434 (raro, pero posible):

```bash
# Verificar qué usa el puerto
lsof -i :11434

# Cambiar el puerto de Ollama
OLLAMA_HOST=0.0.0.0:11435 ollama serve
```

Si cambias el puerto, actualiza también la URL de conexión en Open WebUI en el siguiente paso.

---

*← Anterior: [4.2 Docker](../02-docker/README.md)*
*→ Siguiente: [4.4 Primer modelo](../04-primer-modelo/README.md)*
*↑ Volver al capítulo: [Capítulo 4](../README.md)*
