# 1.3 Lo que NO hace

> Parte I — Fundamentos · Capítulo 1 · Subtema 1.3

---

Los límites importan más que las capacidades. Si sabes qué puede hacer la IA, construyes cosas útiles. Si sabes qué *no* puede hacer, evitas construir cosas que te van a fallar en el peor momento.

---

## No razona causalmente

Un LLM predice el siguiente token más probable dado el contexto. No tiene un modelo del mundo. No entiende causalidad — no puede razonar sobre qué pasaría si cambias una variable en un sistema complejo con sus restricciones específicas.

```
Pregunta que parece razonable:
"¿Debo subir mi precio de $49 a $79 dado este contexto de mercado?"

Lo que el modelo hace:
Genera texto plausible sobre pricing que coincide con
patrones estadísticos de su training data.

Lo que no puede hacer:
Modelar las consecuencias reales para tu negocio específico,
con tus clientes específicos, en tu momento específico.
```

**Regla de oro:** Usa el modelo para explorar el espacio de opciones. No para tomar decisiones de alto impacto sin validación.

---

## No sabe lo que no sabe

Los LLMs cometen errores con confianza. Esto se llama **alucinación** — y es estructural, no un bug que se va a corregir. Cuando el modelo no tiene información suficiente, no dice "no sé". Genera el texto más probable dado el contexto. A veces ese texto es correcto. A veces es completamente inventado pero coherente con el estilo de la respuesta correcta.

**Ejemplos reales:**
- Citas bibliográficas que no existen pero suenan académicamente correctas
- Funciones de una librería que no existen, con nombres plausibles
- Estadísticas que nadie publicó pero que suenan razonables
- Hechos históricos correctos excepto por la fecha o el nombre

**Cómo mitigarlo:**
- Para información factual: verifica siempre en la fuente original
- Para código: ejecuta y testea, no asumas que funciona
- Para citas o referencias: búscalas antes de usarlas

---

## No aprende de la conversación (por default)

Cada conversación empieza desde cero. El modelo no recuerda lo que hablaron la semana pasada. No acumula experiencia. No conoce tu contexto a menos que tú se lo des explícitamente.

```
Sesión 1:
Tú:     "Estoy construyendo una API en FastAPI para un SaaS de análisis"
Modelo: [da recomendaciones contextualizadas]

Sesión 2 (al día siguiente, sin contexto):
Tú:     "¿Cómo debería manejar la autenticación?"
Modelo: [sin contexto, da recomendaciones genéricas]
```

**Cómo resolverlo:** La memoria persistente y el RAG existen exactamente para esto. El modelo no aprende — tú construyes la infraestructura para darle el contexto correcto en cada conversación. La Parte IV explica cómo.

---

## No tiene acceso a información en tiempo real (por default)

El modelo fue entrenado con datos hasta una fecha de corte. No sabe qué pasó después. No puede buscar en Google ni acceder a URLs por su cuenta.

Puede hacer estas cosas *si* le das las herramientas para hacerlo — los MCP servers resuelven esto. Pero por default, el modelo vive en una burbuja de conocimiento estático.

**Lo que esto afecta:**
- Información de mercado reciente
- Estado actual de librerías o APIs en evolución
- Cualquier información de tu empresa o proyecto

---

## No ejecuta código por default

El modelo genera código. No lo ejecuta. No sabe si lo que generó funciona hasta que tú lo corres y se lo dices.

**La trampa más común:** Asumir que el código funciona porque "el modelo lo generó y parecía correcto". El número de errores de runtime que pasan esa prueba es no trivial.

---

## No reemplaza el juicio experto en decisiones de alto impacto

| Modelo de IA | Experto con experiencia real |
|---|---|
| Conoce la teoría de negociación | Ha negociado 200 contratos y sabe qué rompe los deals |
| Puede listar errores al escalar un equipo | Ha cometido esos errores y sabe cómo se sienten en el momento |
| Conoce los frameworks de producto estándar | Sabe cuáles son inútiles en la práctica |

Esto no significa que la IA no sea útil en estas áreas. Significa que su rol es de apoyo, no de decisor.

---

## El filtro antes de delegar

Antes de delegar algo a la IA, dos preguntas:

1. **¿Si esto falla, cuál es el costo?** — Si es alto, no delegues sin revisión humana.
2. **¿Necesita información que no le he dado?** — Si sí, el output será débil sin importar cuán sofisticado sea el modelo.

Los mejores casos de uso son donde el costo del error es bajo, el volumen es alto, y la información necesaria puede proveerse en el contexto. Los peores casos son exactamente los opuestos.

---

*← Anterior: [1.2 Lo que realmente hace](../02-lo-que-realmente-hace/README.md)*
*→ Siguiente: [1.4 Casos de uso reales](../04-casos-de-uso-reales/README.md)*
*↑ Volver al capítulo: [Capítulo 1](../README.md)*
