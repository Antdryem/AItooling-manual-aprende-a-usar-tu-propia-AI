# 4.1 Requisitos

> Parte II — Quick Start · Capítulo 4 · Subtema 4.1

---

Antes de ejecutar el primer comando, verifica que tu máquina cumple los requisitos. Instalar sobre hardware insuficiente produce errores crípticos que toman horas de debugging evitable.

---

## Hardware mínimo y recomendado

| Componente | Mínimo | Recomendado | Por qué importa |
|---|---|---|---|
| **RAM** | 8 GB | 16 GB+ | Ollama carga el modelo completo en RAM. Con 8 GB puedes correr modelos de 3B–7B. Con 16 GB llegas cómodamente a 13B. |
| **CPU** | Cualquier x86-64 moderno | 6+ cores | La inferencia en CPU es lenta pero funciona. Más cores = más velocidad de generación. |
| **GPU** | Ninguna (opcional) | NVIDIA con 8 GB+ VRAM | Si tienes GPU NVIDIA, Ollama la usa automáticamente. La diferencia en velocidad es 5–10x. |
| **Disco** | 20 GB libres | 50 GB+ libres | Cada modelo ocupa entre 2 GB (3B cuantizado) y 40 GB (70B). Necesitas espacio para al menos 2–3 modelos. |
| **Red** | Broadband | Broadband | Solo para descargar modelos. Después de eso, todo es local. |

---

## Sistema operativo

| OS | Soporte | Notas |
|---|---|---|
| **macOS 12+** | ✅ Nativo | Docker Desktop disponible. Apple Silicon (M1/M2/M3) tiene soporte de GPU vía Metal — Ollama lo aprovecha automáticamente. |
| **Ubuntu 20.04+** | ✅ Nativo | El entorno más probado. Recomendado para setups de servidor. |
| **Debian 11+** | ✅ Nativo | Igual que Ubuntu. |
| **Windows 10/11** | ✅ Via WSL2 | Funciona, pero agrega complejidad. Si puedes usar Linux o macOS, hazlo. |
| **Windows nativo** | ⚠️ Limitado | Docker Desktop en Windows tiene overhead. Ollama en Windows nativo funciona pero tiene menos testing. |

---

## Verificaciones previas

Antes de continuar, ejecuta estos comandos y confirma los outputs:

**Verificar arquitectura:**
```bash
uname -m
# Esperado: x86_64 (Intel/AMD) o arm64 (Apple Silicon)
```

**Verificar RAM disponible:**
```bash
# Linux / macOS
free -h         # Linux
vm_stat         # macOS — busca "Pages free" y "Pages inactive"
```

**Verificar espacio en disco:**
```bash
df -h ~
# Necesitas al menos 20 GB libres en la partición donde instalarás
```

**Verificar GPU NVIDIA (si aplica):**
```bash
nvidia-smi
# Si tienes GPU NVIDIA y el driver instalado, verás el modelo y la VRAM disponible
# Si el comando no existe, Ollama usará CPU — es normal
```

---

## El stack que vas a instalar

Al terminar este capítulo, tu máquina tendrá:

```
Docker          → motor de contenedores que corre Open WebUI
Open WebUI      → interfaz web (corre dentro de Docker)
Ollama          → servidor local de LLMs (corre fuera de Docker, directo en el OS)
Llama 3.2 3B   → primer modelo, ~2 GB, funciona en cualquier hardware del mínimo
```

Todo corre localmente. No hay datos que salgan de tu máquina. No hay API keys todavía — eso viene en capítulos posteriores cuando agregues modelos remotos opcionales.

---

## Si tu hardware no llega al mínimo

Con menos de 8 GB de RAM, los modelos locales serán muy lentos o no cargarán. Las opciones:

1. **Usar solo modelos remotos** — Open WebUI funciona perfectamente conectado a OpenRouter o la API de OpenAI. No necesitas Ollama. La Parte III cubre eso en detalle.
2. **Correr en un servidor** — Una VPS con 16 GB de RAM en Hetzner o DigitalOcean cuesta menos de $20/mes y corre todo el stack sin problemas.
3. **Esperar** — Si estás en un equipo de trabajo limitado temporalmente, el capítulo de configuración muestra cómo conectar a modelos remotos como primera etapa.

No fuerces modelos locales en hardware insuficiente. El resultado es frustración, no aprendizaje.

---

*→ Siguiente: [4.2 Docker](../02-docker/README.md)*
*↑ Volver al capítulo: [Capítulo 4](../README.md)*
