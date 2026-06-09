# 6.5 Primer flujo completo

> Parte II — Quick Start · Capítulo 6 · Subtema 6.5

---

Los subtemas anteriores ejercitaron cada capacidad por separado: documentos, memoria, investigación, agente. Este subtema los conecta en un flujo real que usa todas las capas del sistema juntas para producir un output concreto.

No es un ejercicio de demostración — es el patrón que vas a usar semana tras semana.

---

## El flujo: investigar un tema, sintetizar, y guardar para reutilizar

El escenario: necesitas investigar un tema técnico o de negocio, producir una síntesis útil, y dejarla indexada en tu sistema para referencias futuras.

Elige un tema real de tu trabajo actual. No inventes uno — el valor de este ejercicio es que el output te sirva de verdad.

---

## Paso 1: Investigación con agente (búsqueda web)

Abre un nuevo chat. Activa la búsqueda web.

```
Quiero investigar [tu tema]. Empieza buscando los desarrollos
más recientes (últimos 6 meses) y dime qué encontraste —
sin sintetizar todavía, solo dame un panorama de las fuentes disponibles.
```

El agente busca, te presenta lo que encontró. Tú evalúas cuáles fuentes son relevantes y le indicas cuáles profundizar:

```
Las fuentes 1 y 3 parecen más relevantes. Lee el contenido completo
de esas páginas y dame los puntos clave de cada una.
```

---

## Paso 2: Sumar fuentes propias (documentos indexados)

Si tienes documentos propios sobre el tema ya indexados en tu workspace, actívalos en esta misma conversación:

```
Ahora considera también los documentos que tengo indexados
en la colección [nombre de tu colección]. ¿Hay algo ahí que
complemente o contradiga lo que encontraste en la web?
```

El sistema ahora está sintetizando sobre dos fuentes simultáneas: información fresca de la web + tu conocimiento previo indexado. Eso es el stack completo funcionando.

---

## Paso 3: Síntesis estructurada

Con el material reunido, pide la síntesis:

```
Con todo lo que recolectamos, genera una síntesis estructurada de
[tu tema] que incluya:

1. El estado actual (qué es verdad hoy)
2. Los debates abiertos (dónde no hay consenso)
3. Las implicaciones para [tu contexto específico]
4. Los gaps: qué preguntas quedaron sin responder

Máximo 600 palabras. Cita las fuentes cuando corresponda.
```

---

## Paso 4: Refinar con tu contexto

La síntesis genérica es el punto de partida. Ahora la calibras con tu realidad:

```
Dado que trabajo en [tu contexto específico] con [tus restricciones],
¿qué partes de esta síntesis son más relevantes para mí
y qué debería ignorar o deprioritizar?
```

Esto es lo que el system prompt habilita: el modelo sabe tu contexto y puede filtrar la síntesis para tu situación específica, no para un lector anónimo.

---

## Paso 5: Guardar el output

Al terminar, no cierres el chat sin capturar el output. Dos opciones:

**Opción A — Guardar en memoria.md:**
```
Resume este flujo completo en un formato que pueda pegar
en mi archivo de memoria: qué investigué, qué concluí,
y cuáles son los próximos pasos que quedaron pendientes.
```

Copia el resultado a tu `memoria.md` con la fecha de hoy.

**Opción B — Crear documento para indexar:**
Si la síntesis tiene valor de referencia duradera (más de un mes), guárdala como documento y súbela a la colección correcta en el workspace para que esté disponible via RAG en conversaciones futuras.

---

## Lo que acabas de demostrar

```
Sistema operativo personal de IA — flujo completo:

Entrada:   pregunta de investigación + contexto personal
           ↓
Agente:    búsqueda web → información actualizada
           ↓
RAG:       documentos propios → conocimiento previo
           ↓
Memoria:   system prompt → contexto de quién eres y qué necesitas
           ↓
Síntesis:  LLM conecta todo y produce output calibrado a ti
           ↓
Salida:    síntesis útil + guardada para reutilización futura
```

Este flujo no existía antes de que construyeras el sistema. No puedes replicarlo con ChatGPT o con Claude.ai sin las integraciones y el contexto acumulado que pusiste en su lugar.

---

## El cierre de la Parte II

Con este capítulo terminas el Quick Start. Tienes:

- Stack instalado y configurado (capítulos 4 y 5)
- Documentos indexados y consultables (6.1)
- Memoria básica funcionando (6.2)
- Investigación con fuentes reales (6.3)
- Agente con búsqueda web (6.4)
- Flujo completo de extremo a extremo (6.5)

La Parte III entra al detalle de los modelos: cómo elegir, cómo evaluar, cómo combinar local y remoto para cada tipo de tarea. El sistema que tienes ahora mejora significativamente con el modelo correcto en cada contexto.

---

*← Anterior: [6.4 Primer agente](../04-primer-agente/README.md)*
*→ Siguiente parte: [Parte III — Modelos](../../parte-iii-modelos/README.md)*
*↑ Volver al capítulo: [Capítulo 6](../README.md)*
