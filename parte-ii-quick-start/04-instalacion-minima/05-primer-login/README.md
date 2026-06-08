# 4.5 Primer login

> Parte II — Quick Start · Capítulo 4 · Subtema 4.5

---

Con Docker y Ollama funcionando, el último paso antes de la primera conversación es levantar Open WebUI. Un comando, un registro, y tienes la interfaz lista.

---

## Levantar Open WebUI

```bash
docker run -d \
  -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

Desglose del comando para que entiendas qué hace cada parte:

```bash
docker run -d \
# -d = detached: corre en background, no bloquea la terminal

  -p 3000:8080 \
# Mapea el puerto 8080 del contenedor al puerto 3000 de tu máquina
# Accederás a Open WebUI en http://localhost:3000

  --add-host=host.docker.internal:host-gateway \
# Permite que el contenedor se conecte a servicios en tu máquina host
# Esto es lo que permite que Open WebUI llegue a Ollama en localhost:11434

  -v open-webui:/app/backend/data \
# Crea un volumen Docker llamado "open-webui"
# Los datos (conversaciones, configuración, usuarios) persisten aquí
# Si eliminas el contenedor, los datos sobreviven en el volumen

  --name open-webui \
# Nombre del contenedor — lo usarás para detenerlo o reiniciarlo

  --restart always \
# El contenedor se reinicia automáticamente si falla o si reinicias el sistema

  ghcr.io/open-webui/open-webui:main
# La imagen de Open WebUI desde GitHub Container Registry
```

La primera vez tarda 1–3 minutos en descargar la imagen (~1 GB). Después es instantáneo.

---

## Verificar que está corriendo

```bash
docker ps
```

Output esperado:
```
CONTAINER ID   IMAGE                                STATUS         PORTS                    NAMES
a1b2c3d4e5f6   ghcr.io/open-webui/open-webui:main  Up 2 minutes   0.0.0.0:3000->8080/tcp   open-webui
```

Si el STATUS dice `Up`, el contenedor está corriendo. Si dice `Restarting`, hay un error — revisa los logs:

```bash
docker logs open-webui
```

---

## Registro de la primera cuenta

Abre el browser y ve a `http://localhost:3000`.

Verás la pantalla de registro de Open WebUI. **La primera cuenta que registras se convierte automáticamente en administrador** — tiene acceso completo a la configuración del sistema.

Completa el formulario:
- **Nombre:** el tuyo
- **Email:** cualquiera (no se verifica, es solo para login)
- **Contraseña:** una que recuerdes

Haz clic en **Sign up**.

> **Importante:** Si planeas exponer Open WebUI fuera de tu red local (con reverse proxy o Tailscale), usa una contraseña robusta desde el inicio. Cambiarla después es sencillo, pero es mejor hábito desde el primer día.

---

## Conectar Open WebUI a Ollama

Después del registro, Open WebUI intenta conectarse automáticamente a Ollama en `http://host.docker.internal:11434`. Si Ollama está corriendo, la conexión ocurre sola.

Para verificar:

1. Haz clic en tu nombre de usuario (esquina superior derecha)
2. Ve a **Admin Panel → Settings → Connections**
3. En "Ollama API", deberías ver `http://host.docker.internal:11434` con un indicador verde

Si el indicador está rojo, verifica:
```bash
# ¿Ollama está corriendo?
curl http://localhost:11434
# Debe responder: "Ollama is running"

# ¿El contenedor puede llegar a Ollama?
docker exec open-webui curl http://host.docker.internal:11434
# Debe responder lo mismo
```

---

## Lo que acabas de hacer

```
Tu máquina:
  Ollama          → corriendo en localhost:11434
                    → tiene llama3.2:3b cargado y listo

  Docker:
    open-webui    → corriendo en localhost:3000
                    → conectado a Ollama
                    → datos persistidos en volumen Docker
                    → tu cuenta de admin creada
```

El sistema está listo. El siguiente paso es la primera conversación real.

---

*← Anterior: [4.4 Primer modelo](../04-primer-modelo/README.md)*
*→ Siguiente: [4.6 Primera conversación](../06-primera-conversacion/README.md)*
*↑ Volver al capítulo: [Capítulo 4](../README.md)*
