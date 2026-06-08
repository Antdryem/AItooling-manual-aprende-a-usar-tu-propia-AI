# 5.1 Usuarios

> Parte II — Quick Start · Capítulo 5 · Subtema 5.1

---

Open WebUI tiene un sistema de usuarios con roles y permisos. Incluso si eres el único usuario, entender cómo funciona te evita problemas cuando quieras compartir el sistema con alguien más — o cuando alguien acceda sin querer.

---

## Los tres roles de Open WebUI

| Rol | Qué puede hacer |
|---|---|
| **Admin** | Todo: gestionar usuarios, configurar conexiones, ver todos los chats, cambiar cualquier setting |
| **User** | Chatear, subir documentos, gestionar sus propias conversaciones. No puede ver chats de otros ni cambiar configuración del sistema |
| **Pending** | Registrado pero sin acceso hasta que un admin lo aprueba |

La primera cuenta que registraste en 4.5 es Admin. Todas las cuentas siguientes son Pending por default hasta que las apruebes.

---

## Gestión de usuarios desde el Admin Panel

Ve a **Admin Panel → Users**. Desde ahí puedes:

```
Ver todos los usuarios registrados
Cambiar el rol de cualquier usuario (Admin / User / Pending)
Eliminar usuarios
Ver la fecha del último acceso
```

Para aprobar un usuario pendiente: haz clic en su nombre → cambia el rol de **Pending** a **User** → guarda.

---

## Configuración de registro

Por default, Open WebUI permite que cualquiera que llegue a `localhost:3000` se registre. Si el sistema es solo para ti o para un equipo cerrado, cambia esto.

Ve a **Admin Panel → Settings → General**:

- **Enable New User Registration:** desactívalo si no quieres que nadie más pueda registrarse
- **Default User Role:** cambia a `Pending` para que los nuevos registros requieran aprobación manual antes de tener acceso

Si el sistema es solo para uso personal, desactivar el registro completamente es la opción más simple.

---

## Uso multiusuario en equipo pequeño

Si el sistema lo usan dos o tres personas, el flujo es:

```
1. Admin (tú) deja el registro habilitado con Default Role = Pending
2. El nuevo usuario se registra en http://tu-servidor:3000
3. Recibes notificación (o lo revisas manualmente en Admin Panel)
4. Apruebas el usuario cambiando su rol a User
5. El usuario tiene acceso a sus propias conversaciones — no a las tuyas
```

Los chats son privados por usuario. Un User no puede ver los chats de Admin ni de otros Users a menos que compartas un chat explícitamente.

---

## El error más común con usuarios

Crear una segunda cuenta "de prueba" con la misma dirección de email que el admin. Open WebUI no lo permite — cada email es único. Si necesitas probar la experiencia de un usuario regular, usa un email diferente o un browser en modo incógnito.

---

*→ Siguiente: [5.2 Seguridad](../02-seguridad/README.md)*
*↑ Volver al capítulo: [Capítulo 5](../README.md)*
