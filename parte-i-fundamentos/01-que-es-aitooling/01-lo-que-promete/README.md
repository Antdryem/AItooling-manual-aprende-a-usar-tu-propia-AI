# 1.1 Lo que promete

> Parte I — Fundamentos · Capítulo 1 · Subtema 1.1

---

Antes de construir cualquier cosa, necesitas calibrar las expectativas. No las tuyas solamente — las de la industria entera, que lleva años vendiéndote una versión de la IA que no existe todavía.

## La narrativa dominante

Si lees los titulares, escuchas los podcasts o sigues a los VCs en LinkedIn, la IA promete más o menos esto:

- **Automatización total** — "los agentes van a reemplazar roles enteros"
- **Asistentes que te conocen** — "la IA que aprende de ti y actúa por ti"
- **Productividad 10x** — "haz en una hora lo que antes tomaba una semana"
- **Inteligencia on-demand** — "un experto en cualquier tema disponible 24/7"
- **Creatividad ilimitada** — "genera contenido, código, estrategia sin esfuerzo"

Cada promesa contiene algo verdadero. También contiene algo peligrosamente exagerado. Separar las dos partes es el primer paso para usar la IA de manera productiva.

---

## Qué hay de verdad en cada promesa

### "Los agentes van a automatizar todo"

**La verdad:** Los agentes pueden automatizar flujos bien definidos con pasos predecibles. Un agente puede investigar empresas en LinkedIn, redactar borradores y agregarlos a un CRM. Eso funciona hoy.

**Lo exagerado:** Los agentes fallan ante ambigüedad, situaciones no previstas, y tareas que requieren juicio contextual profundo. Un agente que "gestiona tu email" tomará decisiones que no querrías que tomara, en el momento menos esperado.

**La calibración correcta:** Son buenos en tareas repetibles con estructura clara. Son malos en tareas que un humano junior tampoco podría ejecutar sin instrucciones explícitas.

---

### "La IA que aprende de ti"

**La verdad:** Puedes construir sistemas que persisten contexto sobre ti, tus proyectos y tu conocimiento. Con memoria y RAG — Retrieval-Augmented Generation, técnica que le da al modelo acceso a tu base de conocimiento en tiempo real — un modelo puede responder usando información que tú le has dado.

**Lo exagerado:** El modelo no "aprende" en el sentido biológico. Cada conversación empieza de cero a menos que tú construyas explícitamente la infraestructura para persistir contexto. Esto no pasa solo — requiere arquitectura deliberada.

**La calibración correcta:** La IA usa lo que tú le das. Depende de ti decidir qué darle, cómo organizarlo y cuándo inyectarlo en el contexto.

---

### "Productividad 10x"

**La verdad:** En tareas específicas y bien acotadas — código boilerplate, primeros borradores, síntesis de documentos largos — la aceleración es real y puede ser dramática.

**Lo exagerado:** El "10x" asume que el output es suficientemente bueno sin revisión. En la práctica, revisar, iterar y corregir consume una parte significativa del tiempo ganado.

**La calibración correcta:** La productividad real viene de identificar tareas donde el costo de revisión es bajo y el volumen es alto. Ahí el 10x es alcanzable. En tareas de alta responsabilidad o alta ambigüedad, el multiplicador es menor.

---

### "Un experto en cualquier tema 24/7"

**La verdad:** Los LLMs tienen conocimiento enciclopédico amplio. Pueden explicar conceptos técnicos, dar perspectiva sobre decisiones, y actuar como interlocutor inteligente para pensar en voz alta.

**Lo exagerado:** El conocimiento tiene fecha de corte, comete errores factuales con confianza, y no tiene acceso a información privada o especializada que tú necesitas para tu contexto.

**La calibración correcta:** Trátalo como un colega muy leído que necesita que valides sus afirmaciones en temas críticos. Excelente para explorar, peligroso para confiar ciegamente.

---

### "Creatividad ilimitada"

**La verdad:** La IA puede generar variaciones, combinar estilos, proponer ideas y romper bloqueos creativos. Es útil como herramienta de brainstorming y acelerador de primeros borradores.

**Lo exagerado:** El output sin dirección clara es promedio estadístico — combina lo que vio en training, no tiene perspectiva propia, y tiende a producir lo más probable, que raramente es lo más interesante.

**La calibración correcta:** La IA es un multiplicador de tu criterio, no un sustituto de él. Cuanto mejor sea tu dirección editorial, mejor será su output.

---

## Por qué importa calibrar esto antes de construir

Si empiezas creyendo en las promesas sin entender los límites, cometes errores costosos:

- Automatizas procesos inestables y obtienes caos a escala
- Delegas decisiones que requieren juicio humano y pagas las consecuencias
- Sobreingenierizas tu stack buscando capacidades que no existen aún
- Te frustras cuando el sistema falla de maneras que "no debería" fallar

El resto de este capítulo parte de una premisa simple: **la IA es una herramienta poderosa con limitaciones reales**. Cuanto antes internalices ambas partes de esa frase, más rápido construirás algo que funcione de verdad.

---

*→ Siguiente: [1.2 Lo que realmente hace](../02-lo-que-realmente-hace/README.md)*
*↑ Volver al capítulo: [Capítulo 1](../README.md)*
