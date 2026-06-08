# 5.4 Backups

> Parte II — Quick Start · Capítulo 5 · Subtema 5.4

---

El sistema que construyes acumula valor con el tiempo: conversaciones, configuración, system prompts refinados, documentos indexados. Sin backups, un disco dañado o un comando equivocado borra meses de trabajo en segundos.

La buena noticia: hacer backup de este stack es simple porque todo está en lugares predecibles.

---

## Qué necesitas respaldar

```
Open WebUI data     → volumen Docker "open-webui"
                      conversaciones, usuarios, configuración, documentos subidos

ChromaDB data       → directorio en disco (cuando lo instales en Parte IV)
                      todos tus embeddings e índices vectoriales

Ollama models       → ~/.ollama/models/
                      los modelos descargados (grandes, opcionales en backup)
```

Los modelos de Ollama son opcionales en el backup porque siempre puedes volver a descargarlos. Lo que no puedes recuperar son las conversaciones y los datos indexados.

---

## Backup del volumen de Open WebUI

El volumen Docker `open-webui` vive en el sistema de archivos de Docker. Para hacer un backup:

```bash
# Crear un backup del volumen como archivo .tar.gz
docker run --rm \
  -v open-webui:/data \
  -v $(pwd):/backup \
  alpine \
  tar czf /backup/open-webui-backup-$(date +%Y%m%d).tar.gz -C /data .

# Resultado: open-webui-backup-20240115.tar.gz en el directorio actual
```

Este comando:
1. Lanza un contenedor Alpine temporal con acceso al volumen
2. Comprime todo el contenido del volumen en un `.tar.gz`
3. Lo guarda en tu directorio actual
4. El contenedor temporal se elimina solo (`--rm`)

**Para restaurar desde backup:**

```bash
# Primero detén Open WebUI
docker stop open-webui

# Restaurar el volumen desde el backup
docker run --rm \
  -v open-webui:/data \
  -v $(pwd):/backup \
  alpine \
  sh -c "cd /data && tar xzf /backup/open-webui-backup-20240115.tar.gz"

# Reiniciar Open WebUI
docker start open-webui
```

---

## Automatizar el backup con cron

Un backup manual que no haces no es un backup. Automatízalo desde el primer día:

```bash
# Editar el crontab
crontab -e

# Agregar esta línea para backup diario a las 2 AM
0 2 * * * docker run --rm \
  -v open-webui:/data \
  -v /ruta/a/tus/backups:/backup \
  alpine \
  tar czf /backup/open-webui-$(date +\%Y\%m\%d).tar.gz -C /data . \
  >> /var/log/open-webui-backup.log 2>&1
```

Reemplaza `/ruta/a/tus/backups` con el directorio donde quieres guardar los backups — idealmente en un disco diferente o en almacenamiento en la nube.

---

## Retención de backups

Los backups diarios se acumulan. Define una política de retención desde el inicio:

```bash
# Eliminar backups con más de 30 días de antigüedad
find /ruta/a/tus/backups -name "open-webui-*.tar.gz" -mtime +30 -delete
```

Agrega esto al mismo cron job después del backup para que limpie automáticamente.

---

## Backup en la nube (opcional pero recomendado)

Si el sistema corre en un servidor o si los datos son importantes, sincroniza los backups a un bucket S3 o a cualquier almacenamiento en la nube:

```bash
# Con AWS CLI instalado
aws s3 cp /ruta/a/tus/backups/open-webui-$(date +%Y%m%d).tar.gz \
  s3://tu-bucket/backups/

# Con rclone (soporta S3, Google Drive, Backblaze, y más)
rclone copy /ruta/a/tus/backups/ remote:tu-bucket/backups/
```

Para un sistema personal, un backup local diario con retención de 30 días es suficiente. Para un sistema de equipo con datos críticos, añade backup offsite.

---

## Verificar que el backup funciona

Un backup que nunca probaste no es un backup — es un archivo que esperas que funcione. Una vez al mes, restaura el backup en un contenedor de prueba y verifica que los datos están intactos:

```bash
# Crear un volumen de prueba y restaurar
docker volume create open-webui-test
docker run --rm \
  -v open-webui-test:/data \
  -v $(pwd):/backup \
  alpine \
  sh -c "cd /data && tar xzf /backup/open-webui-backup-YYYYMMDD.tar.gz"

# Lanzar Open WebUI contra el volumen de prueba
docker run -d -p 3001:8080 \
  -v open-webui-test:/app/backend/data \
  --name open-webui-test \
  ghcr.io/open-webui/open-webui:main

# Verificar en http://localhost:3001 que los datos están ahí
# Después limpiar
docker stop open-webui-test && docker rm open-webui-test
docker volume rm open-webui-test
```

---

*← Anterior: [5.3 Organización](../03-organizacion/README.md)*
*→ Siguiente: [5.5 Estructura inicial](../05-estructura-inicial/README.md)*
*↑ Volver al capítulo: [Capítulo 5](../README.md)*
