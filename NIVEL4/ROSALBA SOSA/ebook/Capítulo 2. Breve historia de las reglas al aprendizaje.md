# Capítulo 2. Breve historia: de las reglas al aprendizaje

*IA sin misterio: conceptos clave de inteligencia artificial para profesionales no técnicos · Parte 1. Fundamentos*

Imagina que tu bandeja de correo recibe cada día mensajes de "premios" que nunca pediste. Alguien tuvo que enseñarle al sistema a separarlos del correo legítimo. ¿Cómo lo hizo? Hay dos caminos muy distintos, y entender la diferencia es entender por qué la IA de hoy funciona como funciona.

## El primer camino: escribir las reglas a mano

Durante décadas, programar significaba una cosa: una persona escribe instrucciones exactas y la máquina las ejecuta. Si querías detectar correo basura, escribías reglas como:

- Si el mensaje contiene la palabra "premio", márcalo como spam.
- Si el remitente no está en la lista de contactos, súbele la sospecha.

A este enfoque se le llama **IA basada en reglas** (o "simbólica"). Es como una receta de cocina: cada paso está escrito por alguien que ya sabe cómo se hace el plato.

Este enfoque dominó los primeros años de la disciplina. El término "inteligencia artificial" se asocia habitualmente con una reunión académica celebrada en Dartmouth en 1956. En las décadas siguientes surgieron los **sistemas expertos**: programas que intentaban capturar el conocimiento de un especialista (un médico, un técnico) en forma de reglas del tipo "si ocurre A y B, entonces C".

## Dónde se atascó

Las reglas funcionan muy bien cuando el problema es acotado y las condiciones están claras. Pero fallan cuando la realidad es desordenada. Volvamos al spam:

- Los spammers cambian "premio" por "pr3mio". Tu regla ya no sirve.
- Un cliente real escribe "te cuento del premio que ganó tu equipo". Tu regla lo marca como basura por error.
- Cada excepción exige una regla nueva. Las reglas se acumulan, se contradicen y alguien tiene que mantenerlas.

El problema de fondo es que hay cosas que sabemos hacer pero no sabemos explicar. Reconoces la cara de un compañero entre cien personas, pero ¿podrías escribir las reglas exactas que usas? Si no puedes explicárselo a una máquina paso a paso, tampoco puedes programárselo como reglas.

Además, mantener sistemas con miles de reglas resultaba caro y frágil. Esas limitaciones llevaron a buscar otra vía.

## El segundo camino: aprender de ejemplos

La idea del segundo camino es darle la vuelta al proceso. En lugar de escribir las reglas, le muestras a la máquina muchos ejemplos y dejas que descubra por sí misma los patrones.

Con el spam sería así: reúnes miles de correos que ya han sido clasificados ("esto es spam", "esto no lo es") y se los entregas a un programa. El programa busca qué rasgos distinguen unos de otros: palabras, frases, tipo de remitente, hora de envío. Nadie escribió "premio = spam". El sistema infirió la relación a partir de los datos.

Esto se llama **aprendizaje automático** (en inglés, *machine learning*): programas que mejoran su desempeño en una tarea a partir de datos, sin que alguien programe cada regla de forma explícita.

Piensa en la diferencia entre darle a alguien un manual de 500 páginas sobre cómo reconocer un buen aguacate y dejarle comprar y probar aguacates durante un mes. Al final, la segunda persona tendrá un criterio que quizá no sepa verbalizar, pero que funciona.

## Los tres estilos de aprendizaje

El aprendizaje automático se suele agrupar en tres grandes familias. No necesitas dominarlas, solo reconocerlas:

**Aprendizaje supervisado.** Aprende con ejemplos *etiquetados*, es decir, con la respuesta correcta incluida. Es el caso del spam: cada correo viene marcado como "spam" o "no spam". Es como estudiar con un examen resuelto.

**Aprendizaje no supervisado.** Recibe datos *sin* etiquetas y busca estructura por su cuenta. Por ejemplo, una tienda online puede agrupar a sus clientes según sus hábitos de compra sin haber definido antes los grupos. Es como ordenar una caja de fotos viejas en montones por parecido, sin que nadie te diga cuáles son los montones.

**Aprendizaje por refuerzo.** El sistema prueba acciones y recibe una recompensa o una penalización según el resultado. Es como entrenar a un perro con premios, o como aprender un videojuego jugando muchas partidas.

Más adelante verás que los modelos de lenguaje actuales combinan varias de estas ideas. Por ahora basta con retener que "aprender" siempre significa ajustar un sistema a partir de datos o de retroalimentación.

## Qué cambió para que esto despegara

Las ideas de aprendizaje automático existen desde hace décadas. Lo que hizo que se volvieran prácticas fue la coincidencia de tres ingredientes:

1. **Más datos**: internet, el móvil y los sistemas digitales generan registros de casi todo.
2. **Más capacidad de cálculo**: los equipos actuales procesan en horas lo que antes tomaba meses.
3. **Mejores técnicas**: nuevos métodos de aprendizaje, entre ellos las redes neuronales, que verás en el capítulo 3.

Ninguno de los tres, por sí solo, habría bastado. En este libro no daremos cifras concretas de esta evolución, porque cambian rápido y requieren fuentes verificables.

## Qué ganamos y qué perdemos

Cambiar reglas por aprendizaje trae ventajas claras, pero también costos que conviene tener presentes:

- **Ganamos flexibilidad.** El sistema puede manejar casos que nadie previó.
- **Perdemos transparencia.** Con reglas, podías señalar la línea exacta que causó una decisión. Con un modelo entrenado, explicar *por qué* respondió algo es mucho más difícil.
- **Dependemos de los datos.** Si los ejemplos tienen errores o sesgos, el modelo los aprende también. Un filtro de spam entrenado solo con correos en inglés funcionará mal con tus mensajes en español.
- **Obtenemos probabilidades, no certezas.** Un modelo entrenado no "sabe" que algo es spam: estima que probablemente lo es.

Estas limitaciones reaparecerán a lo largo del libro, sobre todo en el capítulo 9, cuando hablemos de las alucinaciones.

## ¿Y las reglas? ¿Desaparecieron?

No. Muchos sistemas actuales combinan ambos enfoques. Tu banco puede usar un modelo entrenado para detectar movimientos sospechosos y, además, una regla fija como "bloquear cualquier transferencia superior a cierto monto sin confirmación". Las reglas aportan control y previsibilidad; el aprendizaje aporta flexibilidad. Saber cuál conviene en cada caso es parte del criterio que este libro busca darte.

> **IDEA CLAVE** Antes, las personas escribían las reglas y la máquina las ejecutaba. Hoy, las personas aportan ejemplos y la máquina deduce las reglas. Eso la hace más flexible, pero también más dependiente de la calidad de sus datos y más difícil de explicar.

## Para reflexionar

1. Piensa en una tarea repetitiva de tu trabajo. ¿Podrías describirla con reglas claras y exhaustivas, o depende de un "ojo" que cuesta explicar? ¿Qué te dice eso sobre qué enfoque sería más adecuado?
2. Si tuvieras que "enseñar con ejemplos" a un sistema una tarea de tu área, ¿qué ejemplos reunirías y quién tendría que etiquetarlos? ¿Qué sesgos podrían colarse?
3. ¿En qué decisiones de tu trabajo necesitas poder explicar exactamente el porqué, y en cuáles basta con que el resultado sea bueno la mayoría de las veces?
