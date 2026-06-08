# 4.2 Docker

> Parte II — Quick Start · Capítulo 4 · Subtema 4.2

---

Docker es el motor que corre Open WebUI en un contenedor aislado. Un contenedor — piénsalo como una máquina virtual muy ligera — empaqueta la aplicación con todas sus dependencias, de manera que corre igual en cualquier sistema sin conflictos con el resto de tu entorno.

No necesitas entender Docker en profundidad para este stack. Necesitas instalarlo y saber tres comandos.

---

## Instalación por sistema operativo

### macOS

Instala Docker Desktop desde el sitio oficial:

```bash
# Opción 1: Homebrew (recomendado si ya lo tienes)
brew install --cask docker

# Opción 2: Descarga directa
# https://www.docker.com/products/docker-desktop/
# Descarga el instalador para tu arquitectura (Intel o Apple Silicon)
```

Después de instalar, abre Docker Desktop desde Applications. La primera vez tarda un minuto en iniciar. Cuando el ícono de la ballena en la barra de menú está estático (no animado), Docker está listo.

### Ubuntu / Debian

```bash
# 1. Actualizar paquetes e instalar dependencias
sudo apt-get update
sudo apt-get install -y ca-certificates curl

# 2. Agregar el repositorio oficial de Docker
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) \
  signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 3. Instalar Docker
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# 4. Permitir ejecutar Docker sin sudo (requiere logout/login para aplicar)
sudo usermod -aG docker $USER
```

### Windows (WSL2)

Instala Docker Desktop para Windows con el backend de WSL2 habilitado. La configuración está documentada en `https://docs.docker.com/desktop/windows/wsl/`. Después de instalar, todos los comandos de este libro corren dentro de tu terminal WSL2.

---

## Verificar que Docker funciona

```bash
docker run hello-world
```

Output esperado:
```
Hello from Docker!
This message shows that your installation appears to be working correctly.
...
```

Si ves este mensaje, Docker está funcionando. Si ves un error de permisos en Linux, cierra sesión y vuelve a entrar para que el grupo `docker` aplique.

---

## Los tres comandos que necesitas saber

Para este stack, usarás Docker principalmente para dos cosas:

```bash
# Levantar Open WebUI (lo haremos en 4.5)
docker run ...

# Ver qué contenedores están corriendo
docker ps

# Detener un contenedor
docker stop <nombre-o-id>
```

No necesitas más por ahora. Docker Compose, redes, volúmenes — eso viene en la Parte IX cuando construyas infraestructura más robusta.

---

## El error más común en esta etapa

**"Cannot connect to the Docker daemon"**

Significa que el servicio de Docker no está corriendo.

```bash
# Linux: iniciar el servicio
sudo systemctl start docker
sudo systemctl enable docker  # para que inicie automáticamente

# macOS: abrir Docker Desktop desde Applications
```

**"Permission denied"** en Linux después de agregar tu usuario al grupo:

```bash
# Verificar que el grupo aplicó
groups $USER
# Deberías ver "docker" en la lista
# Si no aparece, cierra sesión y vuelve a entrar
```

---

*← Anterior: [4.1 Requisitos](../01-requisitos/README.md)*
*→ Siguiente: [4.3 Ollama](../03-ollama/README.md)*
*↑ Volver al capítulo: [Capítulo 4](../README.md)*
