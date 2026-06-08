# 5.2 Seguridad

> Parte II — Quick Start · Capítulo 5 · Subtema 5.2

---

Si Open WebUI solo corre en `localhost` y nunca lo expones a internet, el riesgo de seguridad es mínimo. Si lo expones — con Tailscale, con un reverse proxy, o en un servidor — hay configuraciones mínimas que debes tener en su lugar antes de que alguien más pueda llegar a él.

Este subtema cubre lo mínimo necesario, no una auditoría de seguridad completa.

---

## Escenario 1: Solo en localhost (riesgo bajo)

Si el sistema corre en tu máquina personal y solo accedes desde `http://localhost:3000`, las únicas preocupaciones son:

- **Contraseña de tu cuenta admin:** que no sea trivial. Si alguien tiene acceso físico o remoto a tu máquina, tiene acceso al sistema.
- **Registro habilitado:** si alguien más llega a tu localhost (poco probable pero posible en redes compartidas), puede registrarse. Desactívalo en **Admin Panel → Settings → General → Enable New User Registration**.

---

## Escenario 2: Expuesto en red local o internet (riesgo medio-alto)

Si expones Open WebUI fuera de localhost, aplica estas configuraciones antes de compartir la URL:

### Contraseña robusta en la cuenta admin

Ve a tu perfil → **Settings → Account** → cambia la contraseña. Mínimo 16 caracteres, combinación de tipos. No uses la misma que usas en otros servicios.

### HTTPS obligatorio

Sin HTTPS, las contraseñas y datos viajan en texto plano por la red. Si usas un reverse proxy (Nginx, Caddy, Traefik), configura certificado TLS. La Parte IX cubre esto en detalle.

Con Caddy, el certificado es automático:

```
# Caddyfile mínimo
tu-dominio.com {
    reverse_proxy localhost:3000
}
```

Caddy gestiona el certificado Let's Encrypt sin configuración adicional.

### Cabeceras de autenticación si usas reverse proxy

Si el reverse proxy maneja autenticación (HTTP Basic Auth, OAuth), puedes deshabilitar el registro en Open WebUI y dejar que el proxy gestione el acceso. Configuración en **Admin Panel → Settings → General**.

---

## Variables de entorno relevantes para seguridad

Cuando lanzas Open WebUI con Docker, puedes pasar variables de entorno para controlar comportamiento de seguridad:

```bash
docker run -d \
  -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  -e WEBUI_SECRET_KEY="cambia-esto-por-una-clave-aleatoria-larga" \
  -e ENABLE_SIGNUP=false \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

- **WEBUI_SECRET_KEY:** clave que firma las sesiones de usuario. Si la cambias, todas las sesiones activas se invalidan. Genérala con `openssl rand -hex 32`.
- **ENABLE_SIGNUP=false:** deshabilita el registro de nuevos usuarios a nivel de variable de entorno — más definitivo que la opción en la UI.

---

## Lo que NO hace Open WebUI por ti

- **No cifra los datos en reposo.** Las conversaciones se guardan en texto plano en el volumen Docker. Si la confidencialidad de los datos es crítica, cifra el disco a nivel de sistema operativo.
- **No tiene 2FA por default.** Si el sistema es accesible desde internet, considera agregar autenticación de dos factores a nivel de reverse proxy.
- **No limita intentos de login.** No hay protección contra fuerza bruta en la pantalla de login por default. Un reverse proxy con rate limiting resuelve esto.

Para un sistema personal o de equipo pequeño en red privada, el nivel de seguridad por default es razonable. Para exponer a internet con datos sensibles, implementa las capas adicionales antes de hacerlo.

---

*← Anterior: [5.1 Usuarios](../01-usuarios/README.md)*
*→ Siguiente: [5.3 Organización](../03-organizacion/README.md)*
*↑ Volver al capítulo: [Capítulo 5](../README.md)*
