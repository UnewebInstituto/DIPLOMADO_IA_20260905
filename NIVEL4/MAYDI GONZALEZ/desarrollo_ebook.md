# DESARROLLO EBOOK

**Autor:** MAYDI BETANCOURT

---

## Índice de contenidos

- Introducción
- Capítulo 1: Qué es (y qué no es) la IA generativa
- Capítulo 2: Cómo "lee" una IA: tokens y embeddings
- Capítulo 3: Transformers y atención: por qué entiende contexto
- Capítulo 4: Cómo aprende un modelo y por qué su conocimiento tiene fecha de corte
- Capítulo 5: La ventana de contexto: cuánto puede tener presente
- Capítulo 6: RAG: trabajar con tus propios documentos
- Capítulo 7: Alucinaciones: causas, detección y mitigación
- Capítulo 8: Cómo pedir bien: fundamentos de prompting
- Capítulo 9: Tres aplicaciones: documentos, reputación y contenido
- Capítulo 10: Uso responsable y cómo seguir aprendiendo

---

## Introducción

### Ya la usas. ¿Sabes qué hay detrás?

Seguramente te ha pasado. Le pides a una IA que resuma un informe y el resultado es excelente. Al día siguiente le pides algo parecido y te entrega una cifra que nadie escribió jamás, con una seguridad impecable. Cierras la pantalla con una duda incómoda: ¿en qué momento puedo fiarme de esto?

Esa duda es sana. Y tiene solución, pero no está en memorizar trucos. Está en entender, aunque sea de forma sencilla, cómo funciona por dentro la herramienta que ya usas.

### Por qué este libro existe

Muchas personas aprenden a usar la IA por ensayo y error. Funciona hasta cierto punto: descubres qué frases dan mejores resultados, pero no sabes por qué. Cuando algo falla, no tienes forma de explicarlo ni de anticiparlo.

Es como conducir sin saber qué hace el freno. Puedes llegar lejos, pero no sabrás cuándo estás en peligro.

Este eBook no te pide aprender a programar ni conocer matemáticas. Te propone algo más modesto y más útil: construir un modelo mental sencillo (una imagen interna de cómo piensa la herramienta) que te ayude a decidir mejor.

### Para quién es

Está escrito para profesionales que trabajan con texto y con información: analistas, community managers, asistentes administrativos o legales, editores y consultores. Ya has usado alguna herramienta de IA. No necesitas saber nada técnico.

### Qué vas a poder hacer al terminar

Al llegar a la última página podrás:

- Explicar con tus propias palabras conceptos como token, embedding, atención, contexto, RAG y alucinación. No te preocupes si hoy son solo palabras sueltas: cada una se define en su momento, con un ejemplo cotidiano.
- Decidir cuándo una respuesta merece confianza y cuándo necesita verificación.
- Pedir las cosas mejor, de modo que la IA te dé resultados más útiles y más fáciles de comprobar.

### Cómo está organizado

Los capítulos siguen una progresión. Primero verás qué es (y qué no es) la IA generativa. Después entrarás en su mecánica: cómo lee el texto, cómo entiende el contexto, cómo aprendió y por qué su conocimiento tiene fecha de corte, y cuánto puede tener presente a la vez.

Con esa base verás cómo hacer que trabaje con tus propios documentos, por qué a veces inventa y cómo reducir ese riesgo. Luego aprenderás a pedir mejor y verás tres aplicaciones concretas en tu trabajo. Cierra el libro un capítulo sobre uso responsable.

Cada capítulo sigue el mismo esquema: parte de una situación cotidiana, explica una idea con una analogía, la aplica a tu trabajo y se cierra con un recuadro llamado Concepto clave, de una sola frase, para que te quedes con lo esencial.

### Una promesa honesta

Este libro no te va a decir que la IA lo resuelve todo. Tampoco que es un peligro. Te dirá algo menos vistoso: que es una herramienta potente con límites claros, y que conocer esos límites es lo que te permite sacarle el mayor provecho.

Una palabra que usaremos desde ya: prompt. Es simplemente la instrucción o pregunta que le escribes a la IA. Cuando leas "mejora tu prompt", significa "pide mejor lo que necesitas".

Empecemos por el principio: qué es exactamente eso que llamamos IA generativa.

---

## Capítulo 1: Qué es (y qué no es) la IA generativa

### Una pregunta para empezar

Imagina que le escribes a una IA: "Redáctame un correo para pedir una prórroga a un proveedor". En segundos tienes un texto bien escrito, cortés y con el tono adecuado. ¿La IA sabe lo que es un proveedor? ¿Entendió tu situación? ¿O hizo algo distinto a lo que imaginas?

Responder esa pregunta es el objetivo de este primer capítulo, porque casi todo lo demás del libro se apoya en ella.

### Primero, el término "inteligencia artificial"

Inteligencia artificial (IA) es un nombre muy amplio. Agrupa cualquier sistema informático que realiza tareas que normalmente asociamos con la inteligencia humana: reconocer una cara en una foto, recomendarte una película, detectar un fraude con tarjeta, traducir un texto.

Es un poco como la palabra "vehículo": cubre una bicicleta, un camión y un barco. Todos transportan, pero no son lo mismo. Dentro del gran grupo de la IA hay muchas "familias", y la que nos interesa en este libro es una en particular.

### La familia que crea: la IA generativa

La IA generativa es la que produce contenido nuevo: texto, imágenes, audio o código. La diferencia clave con otras IA es su resultado. Un sistema que detecta fraudes clasifica: mira una operación y responde "sospechosa" o "normal". Una IA generativa produce: te escribe el correo, el resumen, el borrador.

Una analogía: piensa en un empleado que revisa facturas y sella cada una como "aprobada" o "rechazada". Eso es clasificar. Ahora piensa en otro que, a partir de tus notas, redacta el informe completo. Eso es generar.

En este libro nos centraremos en la IA generativa que trabaja con texto, la que usas cuando conversas con un asistente como Claude. Los programas que la hacen posible se llaman modelos de lenguaje: sistemas entrenados con enormes cantidades de texto para producir lenguaje coherente.

### Cómo "escribe" realmente

Aquí viene la idea más importante del capítulo, y conviene leerla despacio.

Un modelo de lenguaje, en esencia, predice qué texto es el más probable que venga a continuación. Lo hace una pieza tras otra, encadenando cada continuación con lo anterior, hasta completar una respuesta. (En el capítulo 2 veremos exactamente cuáles son esas piezas.)

Piensa en el autocompletado de tu teléfono. Escribes "Nos vemos mañana a las" y te sugiere "ocho". No sabe qué haces mañana: reconoce que, en textos como los que ha visto, esa continuación es muy frecuente. Un modelo de lenguaje funciona con un principio parecido, pero a una escala enormemente mayor y con una capacidad muchísimo más fina para tener en cuenta el contexto de lo que escribiste.

Por eso el resultado puede ser tan convincente: el modelo ha visto una cantidad tan grande de lenguaje que sabe cómo suena un buen correo, un buen resumen o una buena explicación.

### Lo que la IA generativa NO es

Entender esto te evita la mayoría de los errores. Cuatro confusiones habituales:

- **No es un buscador.** Cuando usas un buscador, este localiza páginas que ya existen. Una IA generativa no consulta una biblioteca para copiarte la respuesta: la construye al momento. Por eso puede darte un texto que no existe en ningún lugar, para bien (un borrador original) y para mal (un dato inventado).
- **No es una base de datos.** Una base de datos guarda información exacta y te la devuelve tal cual: el teléfono de un cliente es ese y no otro. El modelo no guarda los datos como fichas ordenadas, y por eso no puedes tratarlo como un archivo fiable de cifras, fechas o citas.
- **No entiende como una persona.** Procesa patrones del lenguaje con gran sofisticación, y el resultado a menudo parece comprensión. Pero no vive tu situación, no conoce tu empresa ni tiene experiencia propia. Lo que parece entender depende de lo que tú le cuentes.
- **No es infalible, y no avisa cuando falla.** Esta es la más importante. Un texto fluido y seguro no es lo mismo que un texto verdadero. El modelo está diseñado para sonar coherente, no para garantizar que cada afirmación sea cierta. Veremos a fondo este fenómeno en el capítulo 7; por ahora, quédate con la advertencia.

### Aplicado a tu trabajo

Veamos qué cambia en la práctica.

Si eres community manager, la IA es excelente para proponerte diez versiones de un mensaje con distintos tonos. Es una tarea de producir, donde un error es fácil de ver y de corregir.

Si trabajas como asistente legal o administrativo, puede ayudarte a ordenar y resumir un documento. Pero si le pides, sin más, "el plazo de preaviso del contrato", debes recordar que está construyendo una respuesta probable. Esa cifra, antes de usarla, la compruebas tú en el texto original.

Si eres editor o consultor, puede darte un primer borrador o varias estructuras posibles. Funciona mejor como un colaborador rápido al que le revisas el trabajo que como una autoridad a la que le preguntas.

Fíjate en el patrón: la IA generativa brilla cuando necesitas crear, reformular u organizar, y exige más cautela cuando necesitas exactitud sobre un dato concreto. Ese criterio sencillo ya es una primera herramienta para decidir cuánto confiar.

### Para llevarte

Volvamos a la pregunta del inicio. Cuando la IA redactó tu correo al proveedor, no "supo" lo que es un proveedor ni comprendió tu apuro. Reconoció cómo suelen escribirse ese tipo de correos y te ofreció una versión muy probable, bien construida. Para un borrador, eso es más que suficiente. Para un dato exacto, es exactamente lo que debes vigilar.

> **Concepto clave:** La IA generativa no busca ni recuerda respuestas: las construye prediciendo el texto más probable, y por eso puede sonar muy segura sin estar en lo cierto.

---

## Capítulo 2: Cómo "lee" una IA: tokens y embeddings

### Una pregunta para empezar

Imagina que buscas en un contrato la parte que habla de cómo terminar el acuerdo antes de tiempo. Escribes "rescisión anticipada", pero el documento no usa esas palabras: dice "Finalización antes del plazo". Una persona atenta lo encontraría enseguida, porque entiende que ambas expresiones significan lo mismo. Y una IA, ¿cómo lo hace? Si solo comparara letras, no lo lograría.

Para responder necesitas conocer dos ideas que están en la base de todo lo que hace un modelo de lenguaje: los tokens y los embeddings. Son la forma en que una máquina convierte tu texto en algo con lo que puede trabajar.

### Primera idea: la IA no lee palabras, lee tokens

Cuando tú lees "documento", ves una palabra. El modelo no la ve así. Antes de procesar cualquier texto, lo corta en fragmentos pequeños llamados tokens. Un token puede ser una palabra completa, un trozo de palabra, una sílaba o incluso un signo de puntuación.

Una analogía: piensa en las fichas de un Scrabble o en las piezas de un rompecabezas. El modelo no maneja la imagen completa, sino piezas de distinto tamaño que luego combina. Las piezas más comunes son grandes (palabras enteras) y las menos comunes se arman con trozos más pequeños.

### Dos ejemplos en español

Una palabra muy frecuente, como "contrato", suele ser un solo token. El modelo la ha visto tantas veces que la tiene como una pieza completa.

Una palabra rara o técnica, como "anatocismo" (el cobro de intereses sobre intereses), probablemente se parta en varios trozos, algo así como "ana", "toc" e "ismo". Esa división es solo ilustrativa: cada modelo corta el texto a su manera, y no verás los cortes exactos. Lo que sí puedes retener es la regla general: cuanto más común es una palabra, menos fragmentos necesita; cuanto más rara, más.

Esto también ocurre con nombres propios, siglas poco habituales y términos de oficio. Si trabajas con vocabulario muy especializado, tu texto se parte en más piezas de lo que parece.

### Por qué los tokens te importan

Podrías pensar: "Qué curioso, pero ¿para qué me sirve saberlo?". Te sirve por una razón práctica: todo lo que limita o condiciona el uso de una IA se mide en tokens, no en palabras ni en páginas.

Tres consecuencias concretas:

- **Límite de lo que puede tener presente.** Cada modelo puede manejar una cantidad máxima de tokens en una conversación, contando lo que tú escribes y lo que él responde. A ese límite lo llamamos ventana de contexto, y lo desarrollaremos en el capítulo 5. Por ahora, basta con saber que se mide en tokens.
- **Costo.** Cuando se paga por usar un modelo, normalmente se paga por la cantidad de tokens procesados.
- **Velocidad.** Un texto más largo, en tokens, tarda más en procesarse y en responderse.

Por eso, la equivalencia entre tokens y palabras no es fija: depende del idioma, del modelo y de lo común o técnico que sea tu vocabulario. Si alguna vez una herramienta te dice que llegaste a su límite antes de lo esperado, ahora sabes que no cuenta palabras, cuenta piezas.

### Segunda idea: convertir significado en números

Los tokens resuelven una parte del problema: cortar el texto en piezas manejables. Pero una máquina no entiende letras, solo números. Hace falta un paso más: darle a cada pieza una representación numérica que capture qué significa.

A esa representación se le llama embedding. Puedes pensarla como un número-código (en realidad, una larga lista de números) que funciona como la "dirección" de una idea.

### La analogía del mapa

Imagina un mapa enorme en el que cada idea tiene un lugar. En ese mapa, las ideas parecidas quedan cerca y las que no se parecen quedan lejos. "Perro" y "gato" viven en el mismo barrio, "mascota" está a pocas calles, y "impuesto" está en otro extremo de la ciudad.

Un embedding es, simplemente, las coordenadas de ese lugar. Con una diferencia respecto a un mapa de papel: el de la IA no tiene solo dos dimensiones (norte-sur y este-oeste), sino muchas más. Por eso puede reflejar matices que un mapa plano no podría: que dos ideas se parezcan en un aspecto y difieran en otro.

No necesitas imaginarlo con precisión, porque nadie puede visualizar un espacio de tantas dimensiones. Basta con quedarte con la idea del mapa: cerca significa parecido en significado; lejos significa distinto.

### Por qué esto captura el significado

Aquí está lo más interesante. El modelo no recibió una lista de sinónimos escrita a mano. Aprendió esas "direcciones" a partir de enormes cantidades de texto, observando en qué contextos aparece cada palabra. Y las palabras que se usan en situaciones parecidas terminan con coordenadas parecidas.

Por eso, en ese mapa:

- "Contrato" y "acuerdo" quedan cerca, porque ambos aparecen en situaciones similares: se firman, se cumplen, se incumplen, tienen partes.
- "Contrato" y "lluvia" quedan lejos, porque casi nunca comparten contexto.

Fíjate en lo que esto permite: comparar significados en lugar de comparar letras. Dos textos pueden no compartir ni una palabra y aun así estar muy cerca en el mapa. Y dos textos pueden compartir palabras y significar cosas distintas.

### Lo que esto permite en la práctica

La consecuencia más útil es una forma de búsqueda diferente. En una búsqueda tradicional, si escribes "rescisión anticipada" el sistema busca esas letras exactas. Con embeddings, el sistema convierte tu consulta en coordenadas, las compara con las coordenadas de cada fragmento del documento y te muestra los más cercanos en significado, aunque usen otras palabras.

Esta idea es la puerta de entrada a una técnica que verás en el capítulo 6, llamada RAG, que permite que una IA trabaje con tus propios documentos. Por ahora, quédate con el principio que la sostiene: si el significado se vuelve distancia, encontrar lo parecido es cuestión de medir cercanías.

### Ejemplo aplicado: la cláusula con otro nombre

Volvamos a tu contrato. Le pides a un asistente de IA: "Localiza la cláusula de rescisión anticipada". El documento tiene un apartado titulado "Terminación del acuerdo" y otro llamado "Finalización antes del plazo".

Un buscador de texto exacto no encontraría nada, porque ninguna de esas palabras coincide con las tuyas. En cambio, un sistema que compara significados reconoce que lo que pides y lo que dice esa cláusula están en el mismo barrio del mapa, y te la señala.

Eso ahorra una enorme cantidad de lectura. Pero recuerda lo aprendido en el capítulo 1: estar cerca en significado no es lo mismo que ser exactamente lo que buscas. El sistema te propone candidatos probables; los plazos, montos y condiciones concretos los compruebas tú leyendo el fragmento original. La IA te acerca al lugar correcto, y la verificación sigue siendo tuya.

### Para llevarte

Vuelve a la pregunta del inicio. La IA encuentra "Finalización antes del plazo" cuando buscas "rescisión anticipada" porque, antes de cualquier otra cosa, cortó el texto en tokens y convirtió cada fragmento en coordenadas de significado. Lo que parece comprensión es, en buena medida, una cuestión de cercanía en un mapa.

Y lo que ahora sabes sobre ese mapa te servirá para lo que viene: entender cómo hace el modelo para relacionar cada pieza con todas las demás dentro de un mismo texto.

> **Concepto clave:** Una IA corta tu texto en piezas llamadas tokens y las convierte en coordenadas de significado llamadas embeddings, de modo que lo que se parece en sentido queda cerca, aunque las palabras sean distintas.

---

## Capítulo 3: Transformers y atención: por qué entiende contexto

### Una pregunta para empezar

Lee esta frase: "Ana le dijo a Laura que ella tenía que firmar el documento antes del viernes."

¿Quién tiene que firmar, Ana o Laura? Sin más información, ni tú podrías asegurarlo. Pero si la frase siguiente dice "Laura es la representante legal", casi con seguridad piensas que es ella. Tu cabeza hizo algo muy rápido: miró hacia atrás, buscó pistas y decidió a quién se refería "ella".

Un modelo de lenguaje debe hacer lo mismo millones de veces, con textos de todo tipo. En el capítulo 2 viste que convierte el texto en tokens y que cada token tiene su "dirección" de significado. Pero esas direcciones, por sí solas, no bastan: la palabra "ella" tiene siempre la misma dirección, y sin embargo significa algo distinto en cada frase. ¿Cómo se resuelve eso?

### Qué es un Transformer

La respuesta está en la forma en que está construido el modelo. Esa construcción se llama arquitectura, igual que el plano de un edificio define cómo se organizan sus partes. La arquitectura en la que se basan Claude y prácticamente todos los modelos de lenguaje actuales se llama Transformer, y fue presentada en 2017.

No necesitas conocer sus detalles internos. Lo que importa es su gran idea, que cambió la forma de construir estos sistemas: en lugar de leer el texto de forma lineal, palabra por palabra y olvidando poco a poco lo anterior, el modelo puede considerar todo el texto a la vez y decidir qué partes se relacionan entre sí. A ese mecanismo se le llama atención.

### La atención: subrayar mentalmente lo que importa

Piensa en alguien que lee un texto largo con un lápiz imaginario. Para entender cada frase, no relee todo con la misma intensidad: se detiene en lo que necesita. Si llega a "ella", subraya mentalmente el nombre que apareció dos líneas antes. Si llega a "lo anterior", vuelve al punto al que se refiere. Cada frase le pide al resto del texto: "¿qué de ti me hace falta para entenderme bien?".

La atención funciona de modo parecido. Para interpretar cada token, el modelo mira a todos los demás tokens del texto y pondera cuáles son relevantes. Ponderar significa darle más peso a unos y menos a otros, como si usara un subrayador de distinta intensidad: muy marcado para lo que importa, casi invisible para lo que no.

Fíjate en cómo encaja con el capítulo anterior. La atención no trabaja con letras sueltas, sino con los tokens y sus coordenadas de significado. Cada token, con ayuda de los que tiene alrededor, va afinando su interpretación. "Banco" se entiende de una forma si cerca aparecen "dinero" y "crédito", y de otra si aparecen "parque" y "sentarse".

Una aclaración honesta, en línea con lo que vimos en el capítulo 1: decir que el modelo "mira" y "subraya" es una imagen para entenderlo, no una descripción de que lea como una persona. Es un cálculo muy sofisticado que se comporta de una manera que se parece a esa lectura atenta.

### Qué problema resuelve

La atención resuelve, sobre todo, dos problemas que importan mucho en el trabajo con documentos.

- **Las ambigüedades de referencia.** Son esas palabras cuyo significado depende de otra parte del texto: "este", "ella", "lo anterior", "dicha parte", "el mismo". En textos largos y formales, como los jurídicos, abundan. Gracias a la atención, el modelo puede conectar cada una con aquello a lo que remite, incluso si está a varias frases de distancia.
- **La coherencia en textos extensos.** Para que un resumen, un correo largo o un informe no se contradiga a sí mismo, hay que "recordar" lo dicho antes mientras se escribe lo siguiente. Como cada parte del texto puede apoyarse en las demás, el modelo mantiene el hilo con mucha más soltura que los sistemas anteriores.

### Dos consecuencias prácticas para ti

Entender este mecanismo te da dos criterios muy útiles.

#### Primera: puede relacionar lo que está lejos

Como la atención no se limita a lo que está al lado, el modelo puede conectar información que aparece muy separada dentro de un mismo texto: una definición al principio de un documento y una condición que depende de ella muchas páginas después. Para ti, esto significa que vale la pena entregarle el documento completo y no fragmentos sueltos, porque los fragmentos rompen precisamente esas conexiones.

#### Segunda: si el texto es confuso, el modelo se apoya en lo "habitual"

Aquí está la otra cara. La atención puede aclarar una referencia solo si el texto ofrece pistas suficientes. Cuando el texto de entrada es ambiguo, desordenado o contradictorio, el modelo tiene menos pistas para decidir y se apoya más en lo que es estadísticamente habitual en el lenguaje. Esto es la predicción del texto más probable, que ya conoces del capítulo 1.

Es como si le dijeras a un colega "mándaselo a él, como te comenté" sin haber dicho nunca quién es "él". Probablemente adivinará, y a veces acertará, pero aumenta el riesgo de que se equivoque con total naturalidad. Cuanto más claro es lo que le das, menos tiene que adivinar. Esta idea conecta directamente con cómo pedir bien, que verás en el capítulo 8.

### Ejemplo aplicado: la definición y la obligación

Imagina un contrato de servicios. En la cláusula 1, entre las definiciones, dice: "Se entenderá por 'Servicios Críticos' aquellos que afecten directamente a la operación diaria del cliente." Seis cláusulas después, en la cláusula 7, dice: "El proveedor responderá en un máximo de dos horas ante incidencias en los Servicios Críticos."

Si lees solo la cláusula 7, no sabes qué cuenta como "Servicios Críticos". Para entender la obligación, tienes que volver a la definición. Ese ir y venir es exactamente lo que hace la atención: al interpretar la cláusula 7, el modelo da peso a la cláusula 1, aunque estén separadas por varias páginas.

Por eso, si le pides a una IA que te explique la obligación de respuesta del proveedor, puede darte una respuesta que incorpore la definición correcta, siempre que el documento esté completo. Si le entregas solo la cláusula 7, tendrá que suponer qué significa ese término, y ahí entra lo "habitual" en lugar de lo que realmente dice tu contrato.

Aun así, recuerda lo aprendido: que el modelo conecte bien dos cláusulas no sustituye tu comprobación. Si el plazo de "dos horas" es un dato que importa, lo compruebas tú en el texto.

### Para llevarte

Volvamos a la frase del inicio. Para decidir quién debía firmar, tú miraste hacia atrás y reuniste pistas. El modelo hace una versión matemática de eso: cada token consulta a los demás y toma de ellos lo que le sirve para interpretarse. Cuando hay buenas pistas, el resultado es notable. Cuando no las hay, rellena con lo más habitual.

Y queda una pregunta natural: ¿de dónde saca el modelo todo ese conocimiento sobre cómo se relacionan las palabras, y por qué a veces parece quedarse "atrás" en el tiempo? Es lo que veremos a continuación.

> **Concepto clave:** La atención permite que cada parte de un texto consulte a todas las demás para interpretarse bien, y por eso el modelo conecta información lejana, pero si el texto es confuso rellena los huecos con lo más habitual.

---

## Capítulo 4: Cómo aprende un modelo y por qué su conocimiento tiene fecha de corte

### Una pregunta para empezar

Imagina que le preguntas a una IA por la tarifa vigente de un servicio, o por una norma que cambió hace poco. Te responde con soltura, con cifras y con un tono muy profesional. Todo suena razonable. Pero tú sabes que esa tarifa se actualizó hace unos meses, y la respuesta ya no es la correcta.

¿Cómo es posible que una herramienta tan capaz se equivoque en algo así? La explicación está en cómo se formó. Entender ese proceso te dará un criterio muy práctico: saber qué puede conocer un modelo y qué no.

### Cómo aprende un modelo

Antes de que puedas conversar con un modelo de lenguaje, este pasa por una etapa llamada entrenamiento. Es el periodo en que el modelo procesa cantidades enormes de texto y se va afinando poco a poco.

El mecanismo es el que ya conoces del capítulo 1: predecir qué viene a continuación. Durante el entrenamiento, el modelo intenta anticipar el texto que sigue y, cada vez que se equivoca, se corrige un poco. Repetido muchísimas veces, ese ejercicio hace que el modelo vaya absorbiendo patrones: cómo se construyen las frases, cómo se razona un argumento, cómo suena un contrato o una reseña, qué suele decirse sobre cada tema.

Fíjate en una palabra: patrones. El modelo no guarda hechos como si fueran fichas ordenadas en un archivo (como vimos en el capítulo 1, no es una base de datos). Lo que queda de ese proceso es una especie de sensibilidad aprendida hacia el lenguaje y hacia los temas sobre los que se escribe.

### La analogía del estudiante

Piensa en alguien que estudió durante años, leyendo muchísimo sobre todo tipo de materias. No recuerda cada página que leyó, pero adquirió algo más valioso: sabe razonar, redactar, explicar y reconocer cómo funcionan las cosas.

Ahora imagina que esa persona dejó de estudiar el día de su examen final. A partir de ese día no volvió a leer nada nuevo. Sigue siendo muy capaz, pero no sabe qué ocurrió después. Si le preguntas por una ley aprobada la semana siguiente, no tiene forma de saberlo. Lo más probable es que te responda con lo que conocía hasta entonces.

Un modelo de lenguaje se parece mucho a esa persona.

### Qué significa "fecha de corte"

El entrenamiento no dura para siempre. En algún momento se detiene, y el texto que el modelo pudo absorber llega solo hasta ahí. A ese límite se le llama fecha de corte: el punto a partir del cual el modelo no tiene noticia de lo que ocurrió.

Esto convierte su conocimiento en algo estático, como una fotografía tomada en un momento concreto. Después de esa foto, el mundo siguió moviéndose: cambiaron normas, subieron precios, aparecieron productos, se sustituyeron personas en sus cargos. El modelo no se entera de nada de eso por sí solo.

Una precisión importante: no existe una fecha de corte única. Varía según el modelo y la versión, y además cambia con el tiempo cuando se publican versiones nuevas. Por eso, en este libro no te daremos ninguna fecha. Lo que debes retener es el concepto: todo modelo tiene un límite temporal, y lo que pasó después queda fuera de su alcance.

### Un conocimiento también general

Hay una segunda limitación, distinta de la anterior y tan importante como ella. El modelo se formó con texto de alcance amplio: lo que se escribe sobre muchos temas y que está disponible de forma general. Eso significa que su conocimiento es general, no específico de ti.

No ha visto el contrato que firmaste con tu proveedor, el manual interno de tu empresa, tu base de clientes ni las reseñas de tu negocio. Esos documentos son privados, y nunca formaron parte de lo que absorbió.

Piensa otra vez en el estudiante: puede saber mucho sobre derecho, marketing o contabilidad, pero nunca entró en tu oficina. No conoce tus procedimientos ni tus acuerdos. Para trabajar con ellos, alguien tiene que mostrárselos.

### Qué consecuencias tiene para ti

Juntas, estas dos limitaciones (estático y general) producen un riesgo muy concreto.

- **Puede responder con seguridad sobre algo que ya cambió.** El modelo no distingue, desde dentro, entre "esto sigue vigente" y "esto ya no lo está". Construye la respuesta más probable según lo que aprendió, y esa respuesta puede haberse quedado atrás.
- **No avisa por sí solo de que su información puede estar desactualizada.** Aquí vuelve a aparecer lo que viste en el capítulo 1: un texto fluido y seguro no es lo mismo que un texto verdadero. Una respuesta anticuada suena exactamente igual que una vigente. No hay un tono dubitativo que te alerte.

Por eso, cuando tu pregunta depende de algo que puede cambiar, como normas, tarifas, plazos, cargos o políticas, la responsabilidad de preguntarte "¿esto sigue siendo así?" es tuya.

### Qué puedes hacer (solo un anticipo)

La buena noticia es que existen formas sencillas de resolverlo, y ninguna exige tocar el modelo ni "volver a entrenarlo". Lo que se hace es ponerle delante la información que necesita. En los próximos capítulos las verás con detalle; aquí te las adelanto:

- Entregarle el documento o los datos actuales dentro de la conversación. Así trabaja con lo que tiene delante, no solo con lo que aprendió. Cuánto puede tener presente a la vez lo veremos en el capítulo 5.
- Usar RAG, una forma de que el modelo trabaje con tus propios documentos, que desarrollaremos en el capítulo 6.
- Apoyarte en herramientas de búsqueda, cuando la herramienta que usas las tenga disponibles, para que contraste con información reciente.

La idea de fondo es la misma en los tres casos: en vez de pedirle que "adivine" desde lo que aprendió, le das el material actualizado y le pides que trabaje con él.

### Ejemplo aplicado: la política que cambió

Imagina que eres asistente administrativo y necesitas saber cuántos días de preaviso exige un tipo de contrato de servicios. Le preguntas a la IA sin darle nada más. Te contesta con un plazo concreto, bien explicado.

Aquí hay dos problemas posibles. Si la norma que regula ese tipo de contrato cambió después de la fecha de corte del modelo, su respuesta describe la situación anterior. Y si el plazo está fijado en el contrato particular de tu empresa, el modelo nunca lo vio: te dio una respuesta plausible, no la de tu contrato.

La solución es cambiar la pregunta. En lugar de "¿cuántos días de preaviso hay?", entregas el contrato y pides: "Según este documento, ¿cuál es el plazo de preaviso? Cita el fragmento exacto." Ahora el modelo trabaja con el texto real y tú puedes comprobar la cita. Es una pregunta más pequeña, más verificable y mucho más segura.

### Para llevarte

Volvamos al inicio. La IA te dio una tarifa desactualizada no porque fuera descuidada, sino porque se parece a un estudiante brillante que dejó de leer un día concreto y que nunca pisó tu oficina. Lo que sabe es amplio, pero fijo y general. Lo actual y lo propio tienes que ponérselo tú delante.

> **Concepto clave:** El modelo aprendió patrones hasta una fecha de corte y solo con información general, así que lo reciente y lo propio no lo sabe, y tú debes entregárselo.

---

## Capítulo 5: La ventana de contexto: cuánto puede tener presente

### Una pregunta para empezar

Imagina que trabajas en una mesa de despacho. Puedes extender sobre ella el contrato, tus notas, el correo del cliente y una libreta para apuntar. Mientras todo esté sobre la mesa, lo consultas con un vistazo. Pero la mesa tiene un tamaño: si sigues amontonando papeles, algo acabará cayéndose por el borde o quedará enterrado donde ya no lo ves.

Con una IA ocurre algo muy parecido. Te habrás preguntado alguna vez: ¿cuánto puedo darle de una sola vez? ¿Por qué a veces "se le olvida" lo que dije al principio de una conversación larga? La respuesta está en un concepto llamado ventana de contexto.

### Qué es la ventana de contexto

La ventana de contexto es la cantidad máxima de texto que el modelo puede tener presente a la vez en una conversación. Como viste en el capítulo 2, esa cantidad no se mide en palabras ni en páginas, sino en tokens.

Lo que cuenta dentro de esa ventana es más de lo que parece. No es solo el documento que subes. Cuentan tres cosas juntas:

- El documento o los textos que cargaste.
- El historial de la conversación: tus mensajes anteriores y las respuestas que el modelo ya te dio.
- La respuesta que está a punto de generar, porque también necesita espacio.

Volvamos a la mesa de despacho. La ventana es la superficie de la mesa. Los papeles son tu documento, la libreta con lo que ya hablaron es el historial, y necesitas dejar un hueco libre donde el modelo escriba su respuesta. Si la mesa está llena, no hay dónde escribir.

### Un tamaño que cambia

Conviene dejar una cosa clara: el tamaño de la ventana no es el mismo para todos. Varía según el modelo, la versión y, en muchas herramientas, el plan que tengas contratado. Además, con el tiempo se amplía. En los modelos más recientes puede equivaler, de forma aproximada, a documentos bastante extensos, pero no tomes ninguna cifra como definitiva: consulta las condiciones de la herramienta que uses.

Y si te pasas del límite, lo que ocurre depende de cada herramienta. Algunas te avisan, otras rechazan el archivo y otras dejan de tener presente lo más antiguo de la conversación. De ahí viene esa sensación de que "se le olvidó lo del principio": ya no cabía en la mesa.

### Qué te permite una ventana amplia

Antes, para trabajar con un texto largo era habitual cortarlo en trozos y analizarlos por separado. Eso tenía un problema: al trocear, se rompen las conexiones entre partes.

Una ventana amplia permite lo contrario: cargar un contrato o un informe completo, sin dividirlo. Y eso tiene dos ventajas que enlazan con lo que viste en el capítulo 3 sobre la atención:

- **Relacionar secciones distantes.** El modelo puede conectar una definición del inicio con una condición que depende de ella mucho más adelante, porque ambas están a la vista.
- **Detectar contradicciones.** Si un apartado dice una cosa y otro, páginas allá, dice lo contrario, el modelo puede señalarlo, porque tiene los dos presentes a la vez.

En otras palabras: no es lo mismo leer un documento completo que leerlo en trozos sueltos sin recordar los anteriores.

### La contrapartida: más espacio no significa menos cuidado

Tener mucha mesa no te hace automáticamente más ordenado. Cuanto más texto metes, y cuanto más te acercas al límite, más importa la calidad de tus instrucciones.

Piensa en pedirle a un compañero que "revise esta carpeta" con quinientas hojas. Sin una pista concreta, tendrá que decidir por su cuenta qué es importante y puede perderse. En cambio, si le dices "mira el apartado de penalizaciones", sabe adónde ir.

Con la IA pasa lo mismo. Compara estas dos peticiones sobre un mismo contrato:

- **Genérica:** "¿Qué dice el contrato sobre terminar el acuerdo?"
- **Anclada:** "En la sección 7, ¿cuál es el plazo de preaviso para terminar el acuerdo? Cita el fragmento."

La segunda lo orienta hacia un punto concreto y deja menos margen para que mezcle información de partes distintas. Es la misma idea del capítulo 3: cuantas más pistas das, menos tiene que apoyarse en lo habitual.

Una nota para evitar confusiones: en este libro, los capítulos son las partes del eBook que lees ahora, y las secciones o cláusulas son las partes de un documento tuyo, como un contrato. Cuando hablamos de anclar una pregunta, nos referimos a las segundas.

### Buenas prácticas con documentos extensos

Cuatro hábitos sencillos te ayudarán a sacar partido de la ventana:

1. **Carga el documento completo** cuando sea posible, en lugar de fragmentos sueltos, para conservar las conexiones entre secciones.
2. **Pide primero un mapa del documento.** Es decir, que el modelo reconstruya un índice con las secciones principales y su ubicación. Te sirve para comprobar que ha entendido la estructura antes de entrar en detalle.
3. **Pregunta por secciones concretas** cuando necesites precisión sobre un punto específico.
4. **Divide por bloques temáticos** en documentos muy extensos. Si el texto es larguísimo, analízalo por partes (por ejemplo, por apartados) y al final pide una síntesis que integre los resultados de cada bloque.

Un hábito extra: si cambias de documento, empieza una conversación nueva. Así no mezclas textos distintos ni gastas espacio de la ventana con material que ya no necesitas.

### Ejemplo aplicado: el informe de gestión

Imagina que eres analista y te entregan un informe de gestión muy extenso. Quieres saber qué se dice sobre los resultados de un área concreta.

Primero cargas el informe completo y pides: "Reconstruye un índice con las secciones principales y su ubicación aproximada". Revisas que coincide con lo que ves en el documento. Después preguntas: "En la sección de resultados del área comercial, ¿qué evolución se describe? Cita el fragmento". Por último, como el informe es largo, pides la misma revisión para otras dos áreas y cierras con: "Resume en un párrafo las conclusiones de los tres bloques".

Fíjate en el proceso: mapa, preguntas ancladas, bloques y síntesis. Y recuerda lo que vimos en el capítulo 1: lo que el modelo te devuelva sigue siendo una respuesta construida, así que las cifras clave las compruebas tú en el original.

### Para llevarte

Volvamos a la mesa de despacho. La ventana de contexto es el tamaño de esa mesa: cuanto más grande, más puedes tener a la vista y más conexiones puede establecer el modelo. Pero una mesa grande exige orden: ve de lo general a lo concreto y señala dónde mirar.

Ahora bien, ¿qué pasa si tus documentos son tantos que ni la mesa más grande los aguanta? Para eso existe otra técnica, que decide qué papeles poner sobre la mesa. La verás en el siguiente capítulo.

> **Concepto clave:** La ventana de contexto es el espacio limitado donde caben, medidos en tokens, tu documento, la conversación y la respuesta, y cuanto más lo llenas, más claras deben ser tus instrucciones.

---

## Capítulo 6: RAG: trabajar con tus propios documentos

### Una pregunta para empezar

Imagina que tu empresa tiene cientos de documentos: manuales, políticas, contratos, correos de procedimiento. Un compañero nuevo te pregunta: "¿Cómo se gestiona una devolución de un producto en oferta?". Tú no te sabes la respuesta de memoria, pero sabes dónde buscarla. Vas al archivo, localizas el documento adecuado y lees el párrafo que importa.

Ahora piensa en tu asistente de IA. Como viste en el capítulo 4, no conoce los documentos privados de tu empresa. Y como viste en el capítulo 5, tampoco puedes pegarlos todos a la vez si son demasiados. ¿Cómo se consigue entonces que responda con base en tus archivos? Esa es la función de una técnica llamada RAG.

### Qué es RAG y qué problema resuelve

RAG son las siglas de Retrieval-Augmented Generation, que en español significa generación aumentada por recuperación. El nombre describe bien lo que hace: antes de generar una respuesta, el sistema recupera información relevante de tus documentos y se la entrega al modelo para aumentar lo que este sabe.

Resuelve exactamente la limitación del capítulo 4: el modelo es estático (se quedó en una fecha de corte) y general (no conoce tus archivos). Con RAG, en lugar de pedirle que responda desde lo que aprendió, le pones delante el material correcto y le pides que responda apoyándose en él.

Piensa en un examen a libro abierto. El estudiante del capítulo 4 sigue teniendo su formación, pero ahora puede consultar los apuntes concretos de la asignatura. No necesita haberlos estudiado antes: basta con que alguien le abra el libro por la página correcta.

### Cómo funciona, en tres pasos

La clave del RAG está en esa frase: "por la página correcta". Alguien tiene que decidir qué páginas mostrar. El proceso tiene tres pasos.

#### Paso 1: preparar los documentos

Tus documentos se dividen en trozos pequeños llamados fragmentos, como las fichas de un fichero. Cada fragmento se convierte en un embedding, es decir, en sus coordenadas de significado, igual que viste en el capítulo 2. Todos esos fragmentos con sus coordenadas se guardan, listos para consultarse. Este paso se hace una vez, antes de preguntar nada.

#### Paso 2: recuperar lo relevante

Cuando haces una pregunta, esta también se convierte en coordenadas de significado. El sistema compara esas coordenadas con las de todos los fragmentos y selecciona los más cercanos en significado. Es la búsqueda por significado del capítulo 2: no hace falta que el fragmento use tus mismas palabras, basta con que hable de lo mismo.

Es como un archivista muy atento. Le dices: "Necesito lo de devoluciones de productos en oferta", y en lugar de buscar esas palabras exactas, te trae las carpetas que tratan del tema, aunque se titulen "Política de cambios en promociones".

#### Paso 3: generar con ese material

Los fragmentos recuperados se entregan al modelo como contexto, junto con tu pregunta, y el modelo redacta la respuesta apoyándose en ese material. Aquí es donde cobra sentido el capítulo 5: lo recuperado ocupa espacio en la ventana de contexto, junto con tu pregunta y la respuesta.

### De qué depende la calidad

Fíjate en una consecuencia importante: la calidad de la respuesta depende de la calidad de la recuperación. El modelo solo puede apoyarse en lo que se le entrega. Si el archivista trae la carpeta equivocada, o se deja la correcta fuera, el modelo trabajará con material insuficiente.

Cuando el fragmento adecuado no llega, el modelo puede fallar: darte una respuesta incompleta o construir una respuesta plausible sin la base necesaria. Ese riesgo, el de que el modelo responda con aplomo sin respaldo, lo tratamos en detalle en el capítulo 7.

Un detalle que influye mucho en la recuperación es el tamaño de los fragmentos. Si son demasiado pequeños, pierden el contexto: una frase suelta como "el plazo será de treinta días" no dice de qué plazo habla. Si son demasiado grandes, mezclan temas distintos y la búsqueda se vuelve menos precisa. Encontrar un buen equilibrio forma parte del diseño de estos sistemas, y no tienes que resolverlo tú, pero te ayuda a entender por qué dos herramientas con los mismos documentos pueden dar respuestas de distinta calidad.

### Solo el modelo frente a RAG

Esta tabla resume las diferencias principales:

| Aspecto | Solo conocimiento del modelo | Con RAG (documentos propios) |
| :--- | :--- | :--- |
| Fuente de la respuesta | Lo que aprendió durante el entrenamiento | Fragmentos recuperados de tus documentos |
| Actualidad | Limitada a su fecha de corte | Tan actual como los documentos cargados |
| Riesgo de error | Mayor en datos específicos o privados | Menor si la recuperación es precisa, pero no desaparece |
| Uso típico | Preguntas conceptuales y generales | Contratos, manuales, políticas, reseñas, informes internos |

Un matiz importante: RAG reduce el riesgo de error, pero no lo elimina. Un modelo con buen material delante sigue siendo un modelo que construye respuestas, como vimos en el capítulo 1. Por eso la verificación humana sigue siendo necesaria, y de ella hablaremos en el siguiente capítulo.

### Cómo aplicarlo sin construir nada

Quizá estés pensando: "Esto suena a algo para programadores". Y es cierto que montar un sistema RAG completo requiere conocimientos técnicos. Pero no necesitas construirlo para beneficiarte de la idea.

Muchas herramientas de IA permiten cargar documentos como base de conocimiento: subes tus archivos una vez y la herramienta los tiene disponibles en tus conversaciones, de modo que la respuesta se apoya en ellos. Eso reproduce la lógica del RAG sin que tengas que montar nada.

Dos advertencias de honestidad. La primera: cómo funciona por dentro cada herramienta varía, y no siempre se sabe con detalle qué hace con tus archivos. La segunda: no todas las herramientas ni todos los planes incluyen esta función. Revisa en la tuya qué ofrece y cómo se comporta.

### RAG y ventana de contexto: no son lo mismo

Es fácil confundirlos, porque ambos tienen que ver con "darle documentos al modelo". Pero responden a preguntas distintas:

- **La ventana de contexto (capítulo 5)** responde a cuánto cabe: el tamaño de la mesa.
- **RAG** responde a qué se selecciona para ponerlo sobre la mesa: quién elige los papeles.

Si tu documento es un solo contrato que cabe entero, quizá no necesites RAG: lo cargas completo y listo. Si tienes una biblioteca de cientos de documentos que no cabrían juntos, RAG elige los fragmentos pertinentes para cada pregunta. Y en la práctica, ambos trabajan juntos: RAG decide qué entra, y la ventana limita cuánto puede entrar.

### Ejemplo aplicado: el manual de atención al cliente

Imagina que eres coordinador de atención al cliente y tu empresa tiene un conjunto de manuales y políticas internas. Cargas esos archivos como base de conocimiento en una herramienta que lo permite.

Después preguntas: "Según nuestros documentos, ¿cómo se procesa la devolución de un producto adquirido en oferta? Indica de qué documento sale la respuesta". Detrás de escena, la herramienta busca los fragmentos más cercanos en significado, los entrega al modelo y este redacta una respuesta apoyada en ellos, idealmente señalando el documento de origen.

Ahora compara con preguntar a un modelo sin tus archivos: te daría una respuesta genérica sobre devoluciones, razonable pero ajena a tu empresa. Con tus documentos delante, la respuesta es específica. Eso sí, si en tus manuales hay dos versiones contradictorias de la política, o la herramienta no recupera el fragmento adecuado, podrías recibir una respuesta equivocada. Por eso conviene pedir siempre la fuente y contrastarla.

### Para llevarte

Volvamos al compañero nuevo y su pregunta sobre devoluciones. Tú no necesitas saberlo todo: necesitas saber dónde buscar y leer lo correcto. RAG hace eso con la IA: primero localiza los fragmentos que importan y luego deja que el modelo redacte con ellos delante. No convierte al modelo en infalible, pero cambia su punto de partida: de "lo que recuerda en general" a "lo que dicen tus documentos".

> **Concepto clave:** RAG busca primero en tus documentos los fragmentos más cercanos en significado a tu pregunta y se los entrega al modelo para que responda con ese material, de modo que la calidad de la respuesta depende de la calidad de esa búsqueda.

---

## Capítulo 7: Alucinaciones: causas, detección y mitigación

### Una pregunta para empezar

Imagina a un compañero de trabajo muy brillante que tiene un defecto curioso: jamás dice "no lo sé". Si le preguntas algo que ignora, en lugar de admitirlo, responde con toda naturalidad. Lo hace con buena letra, con tono profesional y sin un solo titubeo. Y como casi siempre acierta, un día te das cuenta de que no tienes manera de distinguir sus aciertos de sus invenciones.

Eso, trasladado a una IA, tiene nombre: alucinación. Es probablemente el concepto más importante del libro para tu trabajo diario. Todo lo que viste hasta aquí (tokens, atención, fecha de corte, contexto, RAG) te ha preparado para entenderla.

### Qué es una alucinación

Una alucinación es una respuesta que el modelo genera con apariencia de rigor, pero que no está respaldada por los hechos ni por el documento fuente. Suena coherente y plausible. El problema es que no es cierta.

Estos son algunos ejemplos típicos en el trabajo con documentos:

- **Una cifra inventada:** un porcentaje o un monto que no aparece en ninguna parte.
- **Una cláusula que no existe:** te describe un apartado "de confidencialidad" en un contrato que no tiene ninguno.
- **Una cita atribuida a quien no corresponde:** una frase que sí suena a algo que diría esa persona, pero que nunca dijo.
- **Un dato mezclado:** combina información de dos secciones distintas y presenta el resultado como si fuera una sola cosa.

Esto enlaza con lo que ya sabes del capítulo 1: el modelo está hecho para producir texto probable, no para garantizar verdad. La alucinación es lo que ocurre cuando lo probable y lo verdadero no coinciden. Y lo más delicado no es que el modelo se equivoque de forma evidente, sino que lo haga con total seguridad aparente. No hay un tono distinto que te avise.

### Por qué ocurre: cuatro causas

Entender las causas te permite anticipar los momentos de mayor riesgo. Hay cuatro especialmente frecuentes.

#### 1. Vacíos de información

Si le pides un dato que no está en el documento ni en lo que el modelo aprendió, no tiene forma de "dejar el campo en blanco" por defecto. Tiende a completar el hueco con la respuesta que le parece más probable.

Es como un formulario con una casilla obligatoria: si no tienes el dato, la tentación es escribir algo razonable para poder avanzar.

#### 2. Ambigüedad en la consulta

Una petición como "resume el contrato" no dice qué aspectos importan: ¿plazos?, ¿costos?, ¿obligaciones? Ante esa indefinición, el modelo decide por su cuenta qué es relevante, y en ese proceso puede introducir inferencias que tú no pediste. Es la misma lógica del capítulo 3: menos pistas, más apoyo en lo habitual.

#### 3. Documentos largos sin un punto de anclaje

Como viste en el capítulo 5, un documento extenso cabe en la ventana, pero eso no garantiza que el modelo encuentre sin error la parte exacta que buscas. Si la información relevante está "perdida" entre cientos de páginas poco estructuradas, el modelo puede confundir secciones y mezclar datos de partes distintas.

#### 4. Presión implícita de la petición

Si pides algo muy específico ("dame el número exacto del artículo") y el documento no lo contiene, la propia forma de la pregunta empuja al modelo a entregar un número, aunque sea inventado, antes que reconocer que no existe.

Piensa en un entrevistado al que le exiges una cifra exacta delante de las cámaras. Quien se siente obligado a responder puede improvisar. La pregunta que da por hecho que hay un dato favorece la invención.

### Cinco técnicas para detectarlas y reducirlas

La buena noticia es que no estás indefenso. Hay cinco hábitos que reducen mucho el riesgo. Ninguno lo elimina por completo, pero juntos cambian la fiabilidad de lo que obtienes. (En el capítulo 8 verás cómo escribirlos dentro de una instrucción.)

#### 1. Pedir citas textuales

Pídele que, junto a cada afirmación, incluya el fragmento exacto del documento del que la extrajo. Si no puede citarlo, es una señal de alerta.

La cita funciona como un recibo: sin ticket, no hay forma de comprobar la compra.

#### 2. Permitir el "no lo sé"

Dale permiso expreso para responder algo como "no encontrado en el documento" cuando la información no esté. Con ello le quitas la presión de completar el hueco, que era justo lo que empujaba a inventar.

#### 3. Verificación cruzada de datos críticos

Para lo que más importa (montos, fechas, plazos legales), pídele que indique la página o la sección exacta y compruébalo tú en el original antes de decidir nada. Cuanto más cuesta un error, más justifica esta doble comprobación.

#### 4. Descomponer la tarea

En lugar de una pregunta enorme sobre un documento largo, divide el análisis en preguntas pequeñas y verificables, una por una. Es más fácil comprobar diez respuestas concretas que una gran respuesta que lo mezcla todo.

#### 5. Una segunda pasada de autoverificación

Una vez que tienes la respuesta, pídele que la revise contrastándola explícitamente con el texto fuente y que señale lo que no pueda respaldar. No es infalible, porque el mismo modelo revisa su propio trabajo, pero suele detectar inconsistencias que se le escaparon en la primera pasada.

### La regla práctica

Todo lo anterior converge en una regla sencilla que conviene que tengas siempre presente:

Ninguna cifra, fecha o cláusula que la IA extraiga de un documento legal o financiero se considera válida hasta que una persona haya verificado el fragmento de origen.

Es decir, la IA acelera la localización: te lleva rápido al lugar donde probablemente está lo que buscas. Pero la validación final es humana. No es desconfianza hacia la herramienta, sino reparto de funciones: ella busca y propone, tú compruebas y decides.

### Ejemplo aplicado: el número de artículo que no estaba

Imagina que eres asistente legal y te piden localizar la penalización por incumplimiento en un contrato de arrendamiento. Escribes: "Dime el número exacto del artículo que fija la penalización por incumplimiento".

Pero ese contrato no tiene una penalización escrita. Lo que tiene es una cláusula general sobre responsabilidad. La IA, presionada por la pregunta, que da por hecho que existe un artículo, podría responderte algo como "Artículo 14, penalización del diez por ciento", con una apariencia perfecta. Tú, confiando, lo trasladas a tu informe.

Veamos cómo cambian las cosas aplicando las técnicas. Reformulas: "Busca en el contrato si existe una penalización por incumplimiento. Si existe, cita el texto exacto y la sección; si no existe, responde 'no encontrado en el documento'". Con esa petición, quitaste la presión, pediste cita y diste permiso para decir que no. Lo más probable ahora es una respuesta honesta: "No se encuentra una cláusula de penalización específica; hay una cláusula general de responsabilidad en la sección 9". Y antes de usarla, abres la sección 9 y la lees tú.

### Para llevarte

Volvamos al compañero que nunca decía "no lo sé". No lo resuelves dejando de trabajar con él, sino cambiando la manera de preguntarle: pides pruebas, le das permiso para admitir que no sabe, haces preguntas pequeñas y compruebas lo importante. Con la IA ocurre igual. Las alucinaciones no son una rareza que ocurre de vez en cuando: son una característica de cómo funciona, y por eso tu criterio forma parte del proceso.

> **Concepto clave:** Una alucinación es una respuesta fluida y plausible sin respaldo real, y la defensa es pedir pruebas, permitir el "no lo sé" y verificar tú lo que importa.

---

## Capítulo 8: Cómo pedir bien: fundamentos de prompting

### Una pregunta para empezar

Sube a un taxi y di solo: "Llévame al centro". El conductor arrancará, porque entiende lo básico. Pero el centro es grande: ¿a la plaza, a la estación, a tu oficina? Probablemente te deje en un punto razonable que no es el tuyo.

Ahora prueba otra vez: "Llévame a la entrada principal del edificio de oficinas de la calle Mayor, voy con prisa y prefiero la ruta más directa". El resultado cambia por completo. El conductor no se volvió más listo: tú le diste lo que necesitaba.

Con una IA pasa exactamente eso. Quizá te hayas preguntado alguna vez por qué la misma herramienta te da respuestas excelentes un día y mediocres otro. Muy a menudo, la diferencia está en cómo pediste lo que pediste. A ese arte de formular bien las instrucciones se le llama prompting, y es lo que verás en este capítulo. Recuerda que el prompt es, como vimos en la introducción, la instrucción que le escribes a la IA.

### Por qué importa tanto

En el capítulo 3 viste que, cuando el texto de entrada es vago, el modelo rellena los huecos con lo más habitual. Eso explica por qué una petición imprecisa produce una respuesta genérica: no es descuido, es el comportamiento esperado ante pocas pistas.

La consecuencia práctica es una buena noticia: buena parte de la calidad de lo que obtienes depende de ti, y se puede aprender. No hace falta ningún truco secreto, solo incluir los ingredientes adecuados.

### Los cinco ingredientes de una buena instrucción

Una instrucción sólida suele contar con cinco elementos. No siempre necesitas los cinco, pero cuantos más incluyas en tareas importantes, menos margen dejas a la improvisación.

#### 1. Rol

Indica desde qué perspectiva quieres que responda: "Actúa como asistente de análisis administrativo", "Responde como editor de contenidos". El rol orienta el enfoque y el tono del modelo. Piensa en cuando pides consejo: no es lo mismo preguntarle a un contable que a un diseñador.

#### 2. Contexto

Explica la situación: para quién es, para qué lo necesitas, qué ya sabes. Por ejemplo: "Es para un informe interno que leerá la dirección, que no conoce los detalles técnicos". El contexto es lo que el modelo no puede adivinar, y recuerda que no conoce tu empresa ni tu situación (capítulo 4).

#### 3. Tarea

Di con claridad qué quieres que haga, con un verbo concreto: resume, compara, extrae, redacta, clasifica. Evita pedidos como "ayúdame con esto", que dejan al modelo decidir qué significa ayudar.

#### 4. Formato de salida

Indica cómo quieres recibir el resultado: una tabla, una lista de cinco puntos, un párrafo corto. Si no lo dices, el modelo elige por ti, y puede no ser lo que necesitas.

#### 5. Permiso para decir "no lo sé"

Autoriza expresamente al modelo a reconocer cuando no tiene información suficiente. Esta es una de las técnicas del capítulo 7, y aquí solo importa dónde ubicarla: al final de la instrucción, como una regla clara. Más abajo verás cómo queda.

### Antes y después

Veamos el efecto de estos ingredientes en un caso real. Imagina que eres analista y debes preparar algo para tu director a partir de un informe interno.

**Prompt vago:**

Resume este informe.

El modelo no sabe para quién, con qué extensión ni qué importa. Producirá un resumen genérico, probablemente correcto pero poco útil, y puede incluir cosas que no te interesan.

**Prompt bien construido:**

Actúa como analista de apoyo a la dirección. Te adjunto un informe interno de [tema]. Mi director tiene poco tiempo y no conoce los detalles técnicos. Redacta un resumen de un máximo de cinco puntos con los hallazgos más relevantes para tomar decisiones, en lenguaje sencillo. Junto a cada punto, cita el fragmento del informe del que lo sacaste. Si algo no aparece en el informe, indícalo en lugar de suponerlo.

Fíjate en lo que incluye: rol (analista), contexto (director con poco tiempo), tarea (resumir los hallazgos relevantes), formato (cinco puntos, lenguaje sencillo) y las salvaguardas del capítulo 7 (cita y permiso para decir que algo no aparece). No es más largo por capricho: cada frase elimina una duda que el modelo habría resuelto a su manera.

### Formato, extensión y tono

Los tres últimos detalles marcan mucha diferencia, y son fáciles de precisar.

- **Formato estructurado.** Si necesitas comparar o revisar datos, pide una tabla con columnas definidas. Por ejemplo: "Preséntalo en una tabla con tres columnas: tema, qué dice el documento y sección". Una tabla es más fácil de revisar y de verificar que un párrafo largo.
- **Extensión.** Acota: "máximo ochenta palabras", "tres párrafos", "una página". Sin límite, el modelo decide, y suele ser más extenso de lo necesario.
- **Tono.** Especifica el registro: "formal y cercano", "directo, sin tecnicismos", "cálido pero profesional". Si tienes una guía de estilo, pega un ejemplo breve de cómo quieres que suene.

### Cómo iterar: conversar en lugar de empezar de cero

Un error muy común es pensar que el primer intento debe ser perfecto, y, si no lo es, borrar todo y empezar otra vez. Es más eficaz tratar el resultado como un borrador y conversar con él.

Imagina que le das indicaciones a un sastre: no tiras la prenda cuando la manga queda larga, le dices "acórtala dos centímetros". Con la IA funciona igual. Frases como estas ahorran mucho tiempo:

- "Mantén la estructura, pero hazlo más breve."
- "El segundo punto es demasiado técnico; explícalo como si se lo contaras a alguien nuevo."
- "Conserva todo igual, salvo la tabla: añade una columna de nivel de importancia."

Cada ajuste aprovecha lo que ya está bien y corrige solo lo que no. Y recuerda el límite del capítulo 5: en conversaciones muy largas, parte de lo anterior puede dejar de caber, así que si el hilo se enreda, es razonable empezar una conversación nueva con un buen resumen de lo que necesitas.

### Dividir las tareas grandes en pasos

Otro hábito muy útil es no pedirlo todo de golpe. Una tarea compleja ("analiza este documento, extrae los riesgos, prioriza y redacta un informe") mezcla varias operaciones, y si algo falla, no sabes dónde.

Es más seguro dividirla en pasos, revisando cada uno antes de pasar al siguiente: primero que extraiga, luego que priorice, luego que redacte. Es el mismo principio de descomponer la tarea del capítulo 7, aplicado al diseño de tus peticiones. Además, cada paso te da un punto de control donde detectar un error antes de que se arrastre al resultado final.

### Una plantilla para copiar y adaptar

Aquí tienes una estructura genérica que puedes usar como punto de partida. Sustituye lo que está entre corchetes por tu caso:

Rol: Actúa como [perfil profesional adecuado a la tarea].

Contexto: [Qué es el material, para quién es y para qué lo necesitas].

Tarea: [Verbo concreto + qué debe hacer exactamente].

Formato: Preséntalo como [tabla / lista de X puntos / párrafos], con una extensión máxima de [límite] y un tono [formal / cercano / directo].

Reglas: Cita el fragmento exacto del que obtienes cada dato. Si algo no aparece en el material, responde "no encontrado" en lugar de suponerlo.

Con el tiempo irás ajustándola a tus propias tareas. Guardar las versiones que mejor te funcionan es un hábito que retomaremos en el capítulo 10.

### Ejemplo aplicado: del correo vago al correo útil

Supón que eres asistente administrativo y debes pedir ayuda a la IA para redactar un correo a un proveedor que se ha retrasado en una entrega.

Tu primer intento: "Escribe un correo a un proveedor por un retraso". Obtienes algo correcto pero impersonal, sin datos concretos y con un tono que no encaja con la relación que tienes.

Lo reescribes con los ingredientes: "Actúa como asistente administrativo de una empresa mediana. Redacta un correo para un proveedor habitual que se ha retrasado una semana en una entrega. Tono firme pero cordial, porque queremos mantener la relación. Máximo ciento veinte palabras. Incluye la petición de una nueva fecha de entrega confirmada por escrito". El resultado ya viene casi listo para enviar. Y si el tono te resulta algo seco, no empiezas de cero: pides "hazlo un poco más cálido, sin perder la firmeza".

Eso sí, antes de enviar cualquier cosa generada por IA, léela. Tú firmas el correo, no la herramienta.

### Para llevarte

Volvamos al taxi. "Llévame al centro" no es una mala instrucción por sí misma: es una instrucción incompleta. Pedir bien a una IA no consiste en ser más largo ni más técnico, sino en dar lo que el modelo no puede adivinar: quién eres, qué necesitas, en qué forma y con qué reglas. Y cuando el resultado no sea perfecto, ajustas, no abandonas.

> **Concepto clave:** Una buena instrucción dice quién debe responder, en qué situación, qué debe hacer, cómo entregarlo y qué hacer si no lo sabe, porque lo que no dices lo rellena el modelo con lo habitual.

---

## Capítulo 9: Tres aplicaciones: documentos, reputación y contenido

### Una pregunta para empezar

Piensa en tu semana de trabajo. Quizá hayas tenido que leer un contrato de treinta páginas antes de una reunión, revisar decenas de comentarios de clientes en internet y preparar un documento largo para la dirección. Tres tareas distintas, y las tres comparten algo: tienen mucho texto, poco tiempo y consecuencias reales si se hacen mal.

Hasta aquí has construido una base: sabes cómo "lee" la IA, qué límites tiene y cómo pedirle las cosas. Ahora toca ponerlo en práctica. En este capítulo verás tres aplicaciones concretas donde esos conceptos se vuelven decisiones prácticas. Y verás que en las tres se repite una misma idea: la IA ayuda a avanzar más rápido, pero la decisión final es tuya.

### Aplicación 1: leer documentos extensos

#### El primer tamiz

Imagina que vas a colar harina para una receta. El tamiz no cocina el pastel: separa los grumos para que tú trabajes con lo que importa. Así conviene entender el papel de la IA con contratos e informes extensos: es un primer filtro que te ahorra horas de lectura y te señala los puntos donde detenerte con atención.

No sustituye la revisión legal formal. Un contrato con consecuencias económicas o jurídicas importantes debe revisarlo una persona con la competencia adecuada. Lo que la IA aporta es rapidez para llegar a lo relevante.

#### Qué extraer

En un contrato, suele interesarte localizar siempre los mismos elementos:

- Las partes y el rol de cada una.
- El objeto: de qué trata el acuerdo, en una frase.
- Los plazos: inicio, fin, preaviso y renovación.
- Las penalizaciones por incumplimiento.
- Las condiciones de terminación anticipada y su costo.
- Las cláusulas de confidencialidad, exclusividad o no competencia.
- La ley aplicable y dónde se resolverían las disputas.

#### Cómo pedirlo

Aquí se combina todo lo aprendido. Carga el documento completo (capítulo 5), pide primero un mapa y luego solicita una tabla con cita y ubicación (capítulos 7 y 8). Por ejemplo:

Actúa como asistente de análisis contractual. Lee el contrato adjunto y presenta una tabla con: tipo de cláusula, texto citado literalmente, sección o página, nivel de riesgo (bajo, medio o alto) para nuestra parte y acción recomendada. Si un elemento no aparece, escribe "no especificado" en lugar de suponerlo.

Esa tabla es útil porque es verificable: cada fila te dice dónde mirar. Si el modelo marca un riesgo "alto", sabes en qué sección comprobarlo. Y siguiendo la regla del capítulo 7, ninguna cifra o plazo de la tabla vale hasta que tú lo hayas contrastado con el original.

Si trabajas con un contrato por conversación, evitas mezclar documentos. Y si tienes que comparar varios, primero extrae cada uno por separado y después pídele una tabla comparativa con los resultados verificados.

### Aplicación 2: escuchar y cuidar la reputación

#### El detector de humo

Un detector de humo no apaga el incendio, pero te avisa cuando todavía puedes actuar. Eso mismo hace el análisis de reseñas y comentarios: te permite leer volumen que ninguna persona podría leer entera, y detectar patrones antes de que se conviertan en problema.

#### Clasificar el sentimiento

El análisis de sentimiento consiste en clasificar un texto según la actitud que expresa hacia un producto, servicio o marca. Conviene trabajar con cuatro categorías:

- **Positivo:** satisfacción clara o recomendación.
- **Negativo:** queja o insatisfacción explícita.
- **Neutro:** informativo, sin carga emocional clara (una pregunta, un dato).
- **Mixto:** contiene elogios y críticas a la vez. Es muy frecuente: "El producto es excelente, pero la entrega tardó una eternidad".

Las tres categorías clásicas se quedan cortas, porque un mismo cliente puede estar contento con una cosa y molesto con otra en el mismo párrafo.

#### Mirar por aspecto

Una etiqueta general no basta para actuar. Por eso conviene analizar por aspecto, es decir, a qué se refiere cada valoración: precio, calidad, atención al cliente, tiempo de entrega, facilidad de uso. Al desglosar, puede aparecer un patrón muy claro: el producto gusta, pero la logística molesta. Y esa información sí es accionable, porque cada área de la empresa sabe qué le toca mejorar.

Un prompt posible, con las reglas ya conocidas:

Clasifica cada reseña en una tabla con: sentimiento general (positivo, negativo, neutro o mixto), aspectos mencionados, sentimiento por aspecto y una frase textual que justifique la clasificación. No incluyas aspectos que la reseña no mencione.

#### Señales de alerta temprana

Una crisis de reputación rara vez aparece de golpe. Suele empezar como una señal débil. Estas son las más habituales:

- Aumento de volumen de menciones respecto a lo normal.
- Concentración temática: varias personas, de forma independiente, señalan el mismo problema en poco tiempo.
- Escalada de tono: de "decepcionado" a "indignado".
- Palabras de alto riesgo: referencias a fraude, seguridad, discriminación, salud o ilegalidad.
- Amplificación: una queja individual empieza a compartirse y repetirse.

La IA puede ayudarte a ver si esas señales están presentes en un conjunto de comentarios. Pero decidir si hay una crisis, y cómo responder, requiere criterio humano: tú conoces el contexto, la historia de la marca y lo que está en juego.

#### Responder con empatía

Una respuesta a una reseña negativa no la lee solo quien se quejó, sino también cualquier cliente potencial que pase por ahí. Una contestación genérica o a la defensiva empeora la situación; una específica y cálida puede mejorarla.

Una buena respuesta suele incluir cinco elementos: agradecer la reseña, reconocer el problema concreto mencionado, asumir lo que corresponde sin justificaciones largas, ofrecer una acción y, si hace falta, invitar a continuar por un canal privado.

Aquí el prompting marca la diferencia. Pídele expresamente que evite las fórmulas de plantilla, esas frases que sirven para cualquier queja y que los clientes reconocen enseguida como poco sinceras. Y pide variedad entre respuestas, aunque las quejas se parezcan. Si todas las respuestas suenan idénticas, el resultado se nota automático.

Un ejemplo de petición:

Redacta una respuesta pública a esta reseña negativa. Agradece, nombra el problema concreto que menciona, asume responsabilidad sin excusas, ofrece una acción y propone continuar por mensaje privado. Tono cálido y profesional, máximo ochenta palabras, sin frases genéricas de disculpa.

Y recuerda: la IA propone el texto; tú decides qué se publica. Antes de responder en nombre de una marca, una persona debe leerlo y aprobarlo.

### Aplicación 3: crear contenido largo

#### El plano antes de la obra

Ningún arquitecto empieza a levantar muros sin un plano. Con el contenido largo (un eBook, una guía, un informe) pasa lo mismo: la calidad depende mucho más de la planificación previa que de la petición final de redacción. Si le pides a la IA "escribe un libro sobre X" sin más, obtendrás un texto genérico, con ideas que se repiten y sin una progresión clara.

#### Decidir antes de escribir

Antes de redactar, define cuatro cosas:

- **Audiencia y objetivo:** a quién te diriges y qué debe poder entender o hacer el lector al terminar.
- **Índice:** la columna vertebral, con un orden lógico (de lo general a lo particular, o de lo conceptual a lo práctico).
- **Extensión por sección:** para no tener un capítulo de dos páginas seguido de otro de quince.
- **Tono y voz:** formal o cercano, persona gramatical, términos que quieres usar o evitar.

Esas decisiones las tomas tú, y luego se las entregas a la IA como instrucciones explícitas. Es la aplicación directa de lo que viste en el capítulo 8: lo que no dices, lo rellena el modelo con lo habitual.

#### Capítulo por capítulo, con el índice a la vista

Un método eficaz es pedir primero varias propuestas de índice, elegir o combinar la mejor, fijarla y después redactar un capítulo por petición, dentro de la misma conversación o proyecto y con el índice completo visible. Este libro está escrito así.

¿Por qué funciona? Porque puedes revisar y corregir el rumbo antes de seguir, y porque tener el índice a la vista reduce la tendencia a repetir ideas entre capítulos. Cuando termines, pide una revisión global que señale repeticiones, saltos de tono o contradicciones. Y como siempre, el resultado final lo revisas y lo firmas tú.

### La constante: tú decides

Si miras las tres aplicaciones, verás el mismo reparto de funciones:

| Aplicación | La IA hace | Tú decides |
| :--- | :--- | :--- |
| Documentos | Localiza, extrae y ordena en una tabla con citas | Qué datos son válidos y qué se firma |
| Reputación | Clasifica, detecta patrones y propone respuestas | Si hay crisis y qué se publica |
| Contenido | Propone estructuras y redacta borradores | Audiencia, índice final y aprobación |

No es una limitación incómoda, sino la razón por la que el sistema funciona: la IA aporta velocidad y tú aportas criterio y responsabilidad.

### Ejemplo aplicado: una semana con las tres

Imagina que eres consultor en una pequeña empresa de servicios. El lunes revisas un contrato nuevo: cargas el documento completo, pides la tabla con citas y verificas a mano las cláusulas de plazo y penalización antes de la reunión. El miércoles analizas los comentarios recientes de clientes y detectas que varios, sin conocerse, se quejan del mismo retraso en la facturación; eso es una concentración temática que merece atención. El viernes planificas una guía para clientes: defines audiencia e índice, y redactas capítulo por capítulo.

Tres tareas, tres enfoques, y un mismo método: dar contexto, pedir evidencias, verificar lo importante y decidir tú.

### Para llevarte

Volvamos a tu semana del principio. Contratos, comentarios y documentos largos ya no tienen por qué ser una montaña. Con un primer tamiz para leer, un detector de humo para escuchar y un plano para escribir, ganas tiempo sin perder el control. Pero la herramienta propone y tú decides, siempre.

> **Concepto clave:** En documentos, reputación y contenido, la IA aporta velocidad para localizar, clasificar y redactar, pero verificar, decidir y aprobar lo que sale al mundo sigue siendo trabajo tuyo.

---

## Capítulo 10: Uso responsable y cómo seguir aprendiendo

### Una pregunta para empezar

Imagina que te prestan un coche muy potente y moderno. Antes de salir a la carretera, no te pregunta nadie si sabes acelerar: eso lo averiguas en cinco minutos. Lo que importa es otra cosa. ¿Sabes cuándo conviene frenar? ¿Qué no debes llevar en el maletero? ¿Quién responde si hay un golpe?

Con la IA ocurre algo parecido. Ya sabes cómo funciona por dentro y cómo pedirle las cosas. Falta lo que distingue a quien la usa bien de quien solo la usa deprisa: el criterio sobre cuándo, para qué y con qué cuidados. De eso trata este capítulo.

### Qué delegar, qué verificar y qué no entregar

Una forma práctica de ordenar tus decisiones es pensar en tres zonas.

- **Lo que puedes delegar con tranquilidad.** Son las tareas de borrador, de localización y de organización: proponer versiones de un texto, reformular, ordenar notas, sugerir una estructura, encontrar el apartado de un documento. Aquí un error es fácil de ver y barato de corregir. Es el terreno donde la IA brilla, como viste en el capítulo 1.
- **Lo que puedes delegar, pero debes verificar.** Es todo lo que contiene datos que importan: cifras, fechas, plazos, citas, cláusulas. La IA acelera la búsqueda y tú compruebas el original, tal como establece la regla del capítulo 7. Cuanto más cuesta un error, más estricta debe ser tu comprobación.
- **Lo que no debes entregar a la IA.** Las decisiones finales, las validaciones y todo aquello que exige juicio, contexto humano o responsabilidad: aprobar un contrato, despedir a alguien, responder a una crisis, publicar en nombre de una marca. La IA puede preparar el terreno para esas decisiones, pero no tomarlas por ti.

Piensa en el copiloto de un rally. Lee las notas del camino, avisa de las curvas y te ahorra mucho esfuerzo. Pero quien lleva el volante eres tú.

### Privacidad: cuida lo que pegas

Cada vez que escribes algo en una herramienta de IA, estás compartiendo información con ella. Por eso conviene hacerse una pregunta antes de pegar un texto: ¿de verdad necesito incluir esto?

Algunos hábitos sencillos:

- No pegues datos personales o confidenciales si no son necesarios: nombres completos, direcciones, documentos de identidad, datos de salud o financieros, secretos comerciales.
- Anonimiza cuando puedas. Sustituye nombres por etiquetas como "Cliente A" o "Proveedor 1", y elimina los datos que no influyen en la tarea. Casi siempre el análisis funciona igual de bien sin ellos.
- Revisa las condiciones de la herramienta y las políticas de tu organización. Qué ocurre con lo que escribes (si se guarda, cuánto tiempo, si se usa para otros fines) varía según la herramienta, el plan y la configuración. No lo des por supuesto: compruébalo, y si trabajas para una empresa, consulta qué está permitido.

Si tu organización tiene normas sobre el uso de IA, esas normas mandan sobre cualquier consejo general, incluidos los de este libro.

### Sesgos: el modelo aprendió de textos humanos

En el capítulo 4 viste que el modelo absorbió patrones a partir de enormes cantidades de texto escrito por personas. Eso trae una consecuencia que conviene tener presente: si esos textos reflejan prejuicios, desequilibrios o estereotipos, el modelo puede reproducirlos, a veces de forma sutil.

Puede notarse, por ejemplo, en suposiciones sobre quién desempeña ciertos oficios, en el tono con el que se describe a distintos grupos, o en qué perspectivas aparecen más que otras. No significa que la herramienta sea mal intencionada, sino que refleja una parte de lo que ha leído.

Además, como viste en el capítulo 1, el modelo no entiende como una persona: no tiene un criterio propio para detectar cuándo una frase es injusta. Por eso conviene leer el resultado con ojo crítico, sobre todo cuando habla de personas, cuando va dirigido a un público diverso o cuando influye en decisiones que les afectan. Si algo te suena sesgado, díselo y pídele una versión más neutral, o corrígelo tú.

### Transparencia y responsabilidad

Hay un principio que resume todo lo anterior: quien usa el resultado responde por él.

Si un informe contiene un dato falso, no sirve decir "lo dijo la IA". Si un correo ofende a un cliente, la firma es tuya. Si una decisión se apoyó en un análisis incorrecto, las consecuencias recaen sobre quien decidió. La herramienta ayuda, pero la responsabilidad no se delega.

De ahí se desprende una actitud sana: ser transparente cuando corresponda. Según el contexto y las normas de tu organización, puede ser conveniente indicar que has usado IA como apoyo, sobre todo en trabajos donde la autoría o el origen de los datos importan. No hay una única regla válida para todos los casos, así que conviene informarse de lo que se espera en tu entorno.

### Ejemplo aplicado: el informe con datos de clientes

Imagina que eres analista y quieres que la IA te ayude a resumir las quejas de una carpeta de comunicaciones con clientes. Los textos incluyen nombres, correos y números de pedido.

Antes de pegar nada, aplicas tus tres zonas. Tarea: resumir y clasificar, ideal para delegar. Datos: los nombres y correos no aportan al análisis, así que los sustituyes por "Cliente 1", "Cliente 2" y eliminas los números de pedido. Herramienta: compruebas qué permite la política de tu organización. Después pides el resumen con cita de cada queja (capítulo 7).

Cuando recibes el resultado, lo lees con atención: ¿hay alguna generalización injusta sobre algún tipo de cliente? ¿Se ajustan las citas a los originales? Corriges lo necesario y, al presentar el informe, eres tú quien responde por su contenido. La IA te ahorró horas, y tú pusiste el cuidado.

### Cómo seguir aprendiendo

Esta tecnología cambia rápido: aparecen herramientas nuevas, las ventanas de contexto se amplían, las funciones se renuevan. Memorizar productos sirve de poco, pero los conceptos de este libro seguirán siendo útiles. Para seguir creciendo, te propongo tres hábitos.

#### Prueba con tus propios casos

La mejor forma de aprender es usar la IA en tareas reales de tu trabajo, empezando por las de poco riesgo. Prueba, observa dónde acierta y dónde falla, y ajusta. Cada intento te enseña algo sobre cómo reacciona a tus instrucciones.

#### Compara resultados

Prueba una misma tarea con dos formulaciones distintas, o con dos herramientas, y compara. Aprenderás qué detalles de tu petición cambian el resultado y notarás diferencias entre herramientas, que no se comportan igual.

#### Crea tu banco de prompts

Cada vez que una instrucción te dé un buen resultado, guárdala. Un banco de prompts es simplemente una colección personal de instrucciones que te han funcionado, con una nota breve sobre para qué sirve y qué hay que sustituir. Puedes partir de la plantilla del capítulo 8 y enriquecerla con el tiempo. Es como el recetario de una cocina: no hay que improvisar cada vez.

Añade a ese banco también tus errores: anotar "esta petición produjo una cifra inventada porque no di permiso para decir que no lo sabía" vale tanto como anotar un acierto.

### Cierre: lo que has construido

Al empezar este libro dijiste, quizá, que ya usabas la IA pero no sabías bien cómo funcionaba. Ahora tienes algo más valioso que un truco: un modelo mental. Sabes que la herramienta produce texto probable y no verdades garantizadas, que trabaja con lo que le pones delante, que su conocimiento tiene límites en el tiempo y en el alcance, y que su fiabilidad depende en buena parte de cómo pides y de cómo compruebas.

Con ese modelo mental, ya no estás a merced de la herramienta. Cuando una respuesta te convence, sabes qué mirar antes de fiarte. Cuando te falla, sabes por dónde empezar a corregirla. Y cuando aparezca la próxima novedad, tendrás con qué entenderla.

La IA seguirá cambiando. Lo que no cambia es el valor de alguien que sabe preguntar, comprobar y decidir. Eso ya lo tienes, y es tuyo.

Ahora, abre tu herramienta, elige una tarea real y empieza. Tú pones el criterio.

> **Concepto clave:** Usar bien la IA es delegar el borrador y la búsqueda, proteger los datos que compartes, revisar con ojo crítico y recordar siempre que quien usa el resultado responde por él.