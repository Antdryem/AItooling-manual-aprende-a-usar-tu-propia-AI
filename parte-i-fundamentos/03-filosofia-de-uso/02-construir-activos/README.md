# 3.2 Construir activos

> Parte I — Fundamentos · Capítulo 3 · Subtema 3.2

---

Un activo es algo que sigue generando valor después de que dejaste de trabajar en él. Un documento bien escrito es un activo. Un sistema de prompts refinado es un activo. Una base de conocimiento indexada es un activo. Una conversación de chat que cerraste hace tres días no lo es.

La diferencia entre usar la IA para consumir y usarla para construir es exactamente esta: ¿el trabajo de hoy te hace más capaz mañana, o simplemente resuelve el problema de hoy?

---

## Qué cuenta como activo en AItooling

Un activo de AItooling tiene dos características: persiste más allá de la sesión y es reutilizable en contextos futuros.

**Activos de conocimiento:**
- Resúmenes procesados de libros, artículos y conferencias indexados en ChromaDB
- Notas de investigación estructuradas sobre dominios que te importan
- Decisiones documentadas con su razonamiento
- Aprendizajes de proyectos capturados antes de que los olvides

**Activos de sistema:**
- System prompts refinados para roles específicos que usas frecuentemente
- Templates de prompts para tareas recurrentes
- Pipelines de automatización que corren sin tu intervención
- Agentes configurados para casos de uso específicos de tu trabajo

**Activos de contexto:**
- Perfiles de contactos con historial de interacciones
- Documentación de proyectos activos accesible al sistema
- Tu stack de preferencias, restricciones y estilo que se inyecta en cada sesión

---

## Cómo construir activos en la práctica

El error es pensar que construir activos requiere sesiones dedicadas de "organización". No las requiere. Requiere un hábito de captura al final de cada interacción útil.

**El flujo mínimo:**

```
Durante la sesión:
  Trabajas normalmente con el modelo

Al terminar, 2 minutos:
  ¿Hay algo aquí que vale preservar?
  → Sí: capturas, etiquetas, guardas en el lugar correcto
  → No: cierras y sigues

Una vez por semana, 15 minutos:
  Revisas lo capturado esa semana
  Decides qué merece indexarse formalmente en ChromaDB
  Descartas lo que no tiene valor futuro
```

La consistencia importa más que la perfección. Un sistema imperfecto que usas todos los días supera a un sistema perfecto que abandonas en dos semanas.

---

## El activo más subestimado: el system prompt refinado

Un system prompt es la instrucción que le das al modelo antes de que empiece a responder — define su rol, su tono, su contexto, sus restricciones. La mayoría de la gente usa el system prompt por default o lo escribe de nuevo cada vez.

Un system prompt bien construido y refinado sobre tiempo es uno de los activos más valiosos que puedes tener:

```
# Ejemplo: system prompt para revisión de código

Eres un ingeniero senior revisando código para producción.
Tu stack es: Python, FastAPI, PostgreSQL, Redis, AWS.
Mis prioridades en orden: seguridad > mantenibilidad > performance > brevedad.
Cuando encuentres un problema, explica el riesgo específico antes de la solución.
Señala siempre los errores que la gente comete con este patrón en producción.
Si el código está bien, dilo directamente — no des feedback de relleno.
```

Este prompt tomó semanas de uso y refinamiento para quedar así. Cada sesión de code review con él produce outputs mejor calibrados que con cualquier prompt genérico. Y se reutiliza en cada sesión futura.

---

## La diferencia entre activo y basura

No todo lo que generas con IA merece preservarse. Un activo tiene valor futuro claro. La basura es información que ocupa espacio en tu sistema sin generar retrieval útil cuando lo necesitas.

**Señales de que algo es un activo:**
- Lo consultarías en 3 meses si tuvieras el problema correcto
- Contiene decisiones o razonamientos que no están en ningún otro lugar
- Ahorra trabajo real la próxima vez que alguien lo recupere

**Señales de que algo es basura:**
- Es una respuesta genérica que el modelo daría a cualquiera
- Está desactualizado en menos de un mes
- No tiene contexto que lo haga más valioso que una búsqueda en Google

Una base de conocimiento llena de basura produce retrieval de baja calidad. El sistema recupera fragmentos irrelevantes, el modelo genera respuestas débiles, y pierdes confianza en el sistema entero. La curaduría es parte del trabajo.

---

## El horizonte de tiempo correcto

Los activos de AItooling tienen horizontes de tiempo diferentes:

| Tipo de activo | Horizonte útil |
|---|---|
| Resumen de un libro clásico | Años |
| Documentación de un proyecto activo | Meses |
| Perfil de un contacto importante | Años |
| Notas de investigación de mercado | 6–12 meses |
| System prompt para un rol específico | Hasta que cambie el contexto |
| Template de prompt para tarea recurrente | Hasta que cambie la tarea |

Cuando indexas algo, piensa en su horizonte. Si es menos de un mes, probablemente no vale el overhead de indexarlo formalmente.

---

*← Anterior: [3.1 No usarlo como chat](../01-no-usarlo-como-chat/README.md)*
*→ Siguiente: [3.3 Acumular conocimiento](../03-acumular-conocimiento/README.md)*
*↑ Volver al capítulo: [Capítulo 3](../README.md)*
