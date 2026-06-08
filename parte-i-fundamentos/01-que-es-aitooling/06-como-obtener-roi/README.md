# 1.6 Cómo obtener ROI

> Parte I — Fundamentos · Capítulo 1 · Subtema 1.6

---

ROI — Return on Investment — aquí significa: ¿estás obteniendo más valor de lo que inviertes en tiempo, dinero y atención?

La mayoría de la gente que "usa IA" no puede responder esa pregunta. Tienen una intuición de que les ayuda, pero no han medido nada. Sin medición no hay optimización — y sin optimización, un sistema de AItooling es solo gasto disfrazado de productividad.

---

## El modelo mental correcto

El ROI de AItooling no se mide en conversaciones con el modelo. Se mide en **activos que acumulas** y **tiempo que recuperas**.

```
❌ Métrica incorrecta: "Cuántas veces uso la IA al día"
✅ Métrica correcta:  "Qué tengo hoy que no tenía hace 3 meses gracias al sistema"
```

---

## Las cuatro fuentes de ROI real

### 1. ROI de velocidad

La más inmediata. Lleva un registro simple durante dos semanas: antes de usar la IA en una tarea, estima cuánto tomaría sin ella. Después mide cuánto tomó.

```
Tarea: Sintetizar 5 artículos en un resumen ejecutivo
Sin IA:   ~90 minutos
Con IA:   ~20 minutos (incluyendo revisión)
Ahorro:   70 minutos por instancia

3 veces por semana → 3.5 horas recuperadas
Al mes             → 14 horas
Al año             → +150 horas
```

**La trampa:** El ahorro solo es real si ese tiempo se redirige a algo que importa. Si simplemente haces más de lo mismo, el ROI es ilusorio.

---

### 2. ROI de calidad

Algunos outputs que produces con IA son genuinamente mejores que los que producirías sin ella.

**Dónde la calidad sube de manera consistente:**
- Emails difíciles donde el modelo te ayuda a anticipar objeciones y ajustar el tono antes de enviar
- Código que el modelo revisa antes del code review formal
- Propuestas donde el modelo identifica los argumentos débiles antes de que lo haga el cliente

**Cómo medirlo:** Outcomes reales. ¿Cuántas propuestas aceptadas antes y después? ¿Cuántos bugs en code review? Los números son el indicador, no la sensación de que "salió mejor".

---

### 3. ROI de conocimiento acumulado

Este es el ROI de largo plazo — el que distingue AItooling de simplemente "usar ChatGPT".

La pregunta relevante no es *"¿qué hice hoy con la IA?"* sino *"¿qué sé hoy que puedo recuperar y reutilizar mañana?"*

```
Hábito semanal mínimo:
- Las investigaciones que hiciste → indexadas en ChromaDB
- Las decisiones importantes y su razonamiento → documentadas
- Los aprendizajes de proyectos → capturados, no solo en tu cabeza
```

En seis meses, deberías poder consultar tu sistema y obtener respuestas fundamentadas sobre cualquier tema en el que hayas trabajado. Si no puedes, el conocimiento no se acumuló — se perdió.

---

### 4. ROI de automatización

El más atractivo y el más fácil de sobreestimar. Evalúalo antes de construir:

```
Frecuencia:           ¿cuántas veces ocurre al mes?
Tiempo por instancia: ¿cuánto toma manualmente?
Costo de construcción: ¿cuánto tarda desarrollar la automatización?
Mantenimiento:        ¿cuánto necesitará de atención mensual?

Break-even = costo de construcción / (frecuencia × ahorro por instancia)

Si el break-even supera 3 meses → reconsidera.
Si el proceso no es estable todavía → no automatices.
```

---

## Las señales de ROI negativo

Si reconoces más de dos de estas, necesitas recalibrar:

- **Pasas más tiempo configurando que usando.** La infraestructura está consumiendo el ROI que debería generar.
- **No puedes citar un output concreto del último mes** que no habrías producido sin el sistema.
- **Tu base de conocimiento tiene información que nunca consultas.** Almacenamiento de basura, no activo.
- **Las automatizaciones fallan con frecuencia suficiente** como para que no confíes en ellas. Una automatización en la que no confías no ahorra tiempo — te da trabajo de supervisión.
- **El costo de APIs supera el valor producido.** Los costos por token escalan. Lleva la cuenta.

---

## El marco de 90 días

| Período | Foco | Cómo medir |
|---|---|---|
| Días 1–30 | Velocidad | Tiempo ahorrado en las 3 tareas más frecuentes |
| Días 31–60 | Calidad | Outcomes de propuestas, código, decisiones |
| Días 61–90 | Acumulación | ¿Puedo recuperar algo que capturé hace 45 días? |

Al final de 90 días deberías poder responder con datos concretos: ¿qué valor produjo el sistema?

---

## La verdad incómoda

El ROI de AItooling no es automático. No viene del acceso a herramientas — viene de la disciplina de usarlas bien, de construir sistemas que se mantienen, y de redirigir el tiempo ganado hacia trabajo de mayor impacto.

Mucha gente instala un sistema, lo usa dos semanas con entusiasmo, y lo abandona porque "no funcionó". En la mayoría de esos casos, el sistema fue abandonado justo cuando empezaba a acumular valor.

El AItooling que funciona se construye sobre hábitos consistentes, no sobre herramientas perfectas. Los siguientes capítulos son la guía para construir esos hábitos.

---

*← Anterior: [1.5 Casos de uso inútiles](../05-casos-de-uso-inutiles/README.md)*
*→ Siguiente capítulo: [Capítulo 2 — Arquitectura completa](../../02-arquitectura-completa/README.md)*
*↑ Volver al capítulo: [Capítulo 1](../README.md)*
