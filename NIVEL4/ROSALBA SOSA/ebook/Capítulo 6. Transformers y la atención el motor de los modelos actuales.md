# Capítulo 6. Transformers y la atención: el motor de los modelos actuales

*IA sin misterio: conceptos clave de inteligencia artificial para profesionales no técnicos*

Lee estas dos frases: «Fui al **banco** a retirar dinero» y «Me senté en el **banco** del parque». La palabra es la misma, pero tú no dudas ni un segundo de lo que significa en cada caso. Tu cerebro mira las palabras vecinas («retirar dinero», «parque») y decide. Un modelo de IA necesita hacer algo parecido, y la técnica que se lo permite se llama *atención*. En este capítulo verás cómo funciona, sin una sola fórmula.

## El problema de leer palabra por palabra

Los primeros sistemas de lenguaje leían los textos de forma estrictamente secuencial: una pieza tras otra, de izquierda a derecha. Era como leer un informe largo sin poder volver atrás. Cuando llegabas al final, el principio ya se te había difuminado.

Eso causaba errores. En «Lucía le dijo a Marta que **ella** ganaría el premio», ¿quién es «ella»? Para resolverlo hay que relacionar palabras que pueden estar muy separadas.

En 2017 un equipo de investigadores de Google presentó una arquitectura nueva, el **Transformer**. Una *arquitectura* es el diseño general de cómo se organiza un modelo por dentro, como los planos de un edificio. Su gran novedad fue un mecanismo llamado **atención**, que permite relacionar cualquier parte del texto con cualquier otra. Hoy es la base de los modelos de lenguaje más conocidos.

## La atención: cada palabra mira a las demás

Imagina una reunión de trabajo con diez personas. Cuando alguien dice «eso habría que revisarlo», todos entienden a qué se refiere porque recuerdan lo que se dijo antes y lo conectan. No dan el mismo peso a todo lo anterior: prestan más atención a lo que viene al caso.

Un Transformer hace algo equivalente con el texto. Para cada token, el modelo calcula cuánta importancia darle a cada uno de los demás tokens del texto. (Recuerda del capítulo 4 que un *token* es la pieza en que se divide un texto para que el modelo lo procese). Si el token es «ella» en el ejemplo de Lucía y Marta, el modelo asignará más peso a los tokens que le ayuden a decidir a quién se refiere, y menos a los que no aportan.

Fíjate en que no hay una regla gramatical escrita a mano. El modelo aprende, durante su entrenamiento, qué relaciones suelen ser útiles. Cómo se aprende en general lo vimos en los capítulos 2 y 3, y aquí no hace falta repetirlo.

## Del token suelto al token con contexto

Aquí se conecta con el capítulo anterior. En el capítulo 5 viste que un *embedding* es una lista de números que representa el significado de un token. Un token como «banco» empieza con un embedding de partida, igual en cualquier frase.

La atención lo va ajustando según lo que rodea al token. Tras pasar por ella, el «banco» de «retirar dinero» queda representado de forma distinta al «banco» del parque. Es como si cada palabra entrara en la frase con su significado general y saliera con el significado concreto que tiene ahí.

## Varias miradas a la vez

Una sola forma de mirar el texto no basta. En una frase hay relaciones de muchos tipos: quién hace qué, a qué se refiere un pronombre, qué adjetivo describe a qué nombre, qué tono tiene el conjunto.

Los Transformers incorporan varios mecanismos de atención que trabajan en paralelo, llamados **cabezas de atención**. Piensa en un equipo de revisores donde uno se fija en los nombres propios, otro en los verbos y otro en las referencias entre frases. Luego se combinan sus conclusiones. No sabemos de antemano qué se fija exactamente cada cabeza: eso lo deja resuelto el entrenamiento, y a veces es difícil de interpretar incluso para los especialistas.

Además, este proceso se repite en **capas** apiladas. La primera capa capta relaciones sencillas, y las siguientes trabajan sobre un texto ya enriquecido, de modo que las relaciones se vuelven cada vez más elaboradas. Es parecido a corregir un texto en varias pasadas: primero la ortografía, luego la claridad, luego el argumento.

## ¿Qué es entonces un modelo de lenguaje?

Un **modelo de lenguaje** es un sistema entrenado para una tarea muy concreta: dado un texto, predecir cuál es el siguiente token más probable. Cuando el modelo es muy grande y está construido con la arquitectura Transformer, hablamos de un **modelo de lenguaje grande** (en inglés, *LLM*, de *large language model*).

Un ejemplo cotidiano es el autocompletado de tu móvil. Escribes «Nos vemos mañana a» y te sugiere «las». Un modelo de lenguaje grande hace lo mismo, pero con una comprensión del contexto incomparablemente más rica gracias a la atención.

Cuando le pides que redacte un correo, no lo escribe de una vez:

1. Lee tu petición (convertida en tokens y embeddings).
2. Aplica las capas de atención para entender el contexto.
3. Elige un token siguiente.
4. Añade ese token al texto y repite el proceso con el texto ampliado.

Así, token a token, va construyendo la respuesta. Por eso a veces ves el texto aparecer poco a poco en pantalla.

## Lo que esto implica (y lo que no)

Entender el mecanismo te ayuda a tener expectativas realistas.

**Lo que sí significa.** El modelo es muy bueno captando patrones del lenguaje: estilo, tono, estructura, relaciones entre ideas. Por eso resume, reformula, traduce o adapta un texto a otro público con bastante soltura.

**Lo que no significa.** Que el modelo genere texto fluido no implica que «sepa» que lo que dice es verdad. Su tarea es producir una continuación plausible, no verificar hechos. Esta diferencia explica algunos errores llamativos, y la veremos con detalle en el capítulo 9, dedicado a las alucinaciones.

**Un límite práctico.** La atención opera sobre el texto que el modelo tiene delante en cada momento, y esa cantidad no es infinita. De ese límite, y de cómo gestionarlo, trata el capítulo 7.

## Idea clave

> **Un Transformer entiende el texto relacionando cada token con los demás mediante la atención, y genera respuestas prediciendo, token a token, qué viene después. Eso lo hace muy hábil con el lenguaje, pero no garantiza que lo que dice sea cierto.**

## Para reflexionar

1. Piensa en un texto que manejes en tu trabajo (un informe, un correo, un acta) donde el significado de una palabra dependa del contexto. ¿Cómo lo resuelves tú y qué le faltaría a una máquina para hacerlo igual?
2. Si un modelo genera texto prediciendo lo más plausible, ¿en qué tareas de tu día a día confiarías en él con más tranquilidad y en cuáles revisarías siempre el resultado?
3. ¿Cómo explicarías a un compañero, con tus palabras y sin tecnicismos, qué quiere decir que un modelo «presta atención» a unas palabras más que a otras?

---

## Notas editoriales (no forman parte del capítulo)

**Control de coherencia**

- **Título:** se pidió «Transformers y modelos de lenguaje», pero el índice aprobado dice «Transformers y la atención: el motor de los modelos actuales»; se ha usado el del índice. Pendiente de confirmar si se prefiere cambiarlo.
- **Capítulos previos:** los capítulos 4 y 5 aún no se han redactado, así que se ha supuesto que definen *token* y *embedding* tal como se usan aquí; habrá que verificarlo cuando existan.
- **Menciones a otros capítulos:** hay remisiones a los capítulos 7 (límite de contexto, sin definir aún «ventana de contexto») y 9 (alucinaciones), que deberán desarrollar esas ideas sin repetir lo dicho aquí.
- **Dato externo:** se cita el año 2017 y a Google como origen del Transformer; conviene confirmarlo con la fuente original antes de publicar.
