# IA sin misterio
## Guía práctica de conceptos de inteligencia artificial para profesionales

---

# Cómo usar esta guía

Es probable que ya hayas conversado con un asistente de inteligencia artificial. Le pediste un resumen, un correo o una idea, y la respuesta llegó en segundos. Quizá te sorprendió, o quizá te dejó con dudas: ¿cómo lo hace?, ¿por qué a veces se equivoca?, ¿puedo confiar en lo que dice?

Este libro responde esas preguntas sin fórmulas ni código. No necesitas formación técnica. Solo necesitas curiosidad y ganas de usar mejor una herramienta que ya forma parte del trabajo de millones de personas.

## Qué vas a lograr

Al terminar de leer podrás:

- Explicar con tus propias palabras qué es la IA y en qué se diferencian sus tipos.
- Entender, de forma intuitiva, cómo un modelo de lenguaje procesa un texto.
- Escribir instrucciones que produzcan mejores respuestas.
- Darle tus propios documentos a un asistente y verificar lo que responde.
- Reconocer los límites, los sesgos y los riesgos de la IA.
- Decidir con criterio dónde conviene incorporarla en tu trabajo.

## Cómo está organizado

El libro tiene tres partes que avanzan de lo básico a lo práctico:

1. **Fundamentos** (capítulos 1 a 3): qué es la IA, cómo aprende una máquina y qué son las redes neuronales.
2. **Modelos de lenguaje** (capítulos 4 a 6): cómo lee un texto un modelo, qué significa que una IA sea «generativa» y cómo pedirle las cosas.
3. **Uso responsable** (capítulos 7 a 10): cómo trabajar con tus propios documentos, qué hacer ante los errores, cómo cuidar los datos y cómo empezar en tu trabajo.

Al final encontrarás un cierre y un glosario con todos los términos clave.

## Cómo leerlo

Cada vez que aparezca un término técnico por primera vez, lo verás en **negrita** y con una analogía cotidiana. Al final de cada capítulo hay un recuadro con la **idea clave**: si tienes poco tiempo, léelos y vuelve al texto cuando algo te interese.

Para ilustrar los conceptos te acompañarán tres escenarios: una pastelería que quiere atender mejor a sus clientes, una oficina que revisa contratos y una tienda que recibe cientos de reseñas.

> **Idea clave:** no necesitas ser técnico para entender la IA. Necesitas entender sus ideas centrales para usarla con criterio.

---

# PARTE I — FUNDAMENTOS

---

# Capítulo 1. ¿Qué es la inteligencia artificial?

Imagina que contratas a un asistente que nunca duerme, que ha leído muchísimos libros y que responde en segundos. Suena a ciencia ficción, pero ya es parte de tu rutina. Sin embargo, ese asistente no piensa como tú. Entender en qué se parece y en qué no es el primer paso para usarlo bien.

## Una definición sencilla

La **inteligencia artificial (IA)** es el conjunto de técnicas que permiten a un sistema informático realizar tareas que, hasta hace poco, requerían inteligencia humana: reconocer una imagen, traducir un texto, recomendar una película o responder una pregunta.

La clave está en la palabra «técnicas». La IA no es una sola cosa, sino una familia de métodos. Es como la palabra «transporte»: incluye bicicletas, trenes y aviones, que resuelven el mismo problema general con herramientas muy distintas.

## Un poco de historia

La idea de máquinas que «piensan» no es nueva. A mediados de los años cincuenta, un grupo de investigadores apostó a que el aprendizaje y la inteligencia podían describirse con tanta precisión que una máquina lograría simularlos. De esa apuesta nació el término *inteligencia artificial*.

Durante décadas hubo avances y decepciones. Se alternaron épocas de gran entusiasmo con otras de desencanto. Lo que cambió en los últimos años fue la combinación de tres ingredientes: muchísimos datos disponibles, computadoras mucho más potentes y mejores métodos de aprendizaje. Esa combinación explica por qué hoy la IA pasó de los laboratorios a tu teléfono.

## IA estrecha e IA general

Aquí conviene aclarar una confusión frecuente.

- **IA estrecha:** sistemas que hacen muy bien una tarea concreta, o un grupo acotado de tareas. El corrector ortográfico, el filtro de correo no deseado y los asistentes de conversación actuales pertenecen a esta categoría. Son como especialistas: un excelente traductor no sabe necesariamente operar una máquina.
- **IA general:** un sistema hipotético capaz de aprender y razonar sobre cualquier tema al nivel de una persona. Es una meta de investigación, no una realidad cotidiana.

Todo lo que usas hoy es IA estrecha, aunque algunos sistemas sean tan versátiles que parezcan generales. Esa apariencia es una de las razones por las que conviene mantener el criterio despierto.

## Qué no es la IA

Para ordenar ideas, estas tres afirmaciones son falsas:

- **«La IA entiende como una persona».** Procesa patrones en el lenguaje; no tiene vivencias ni intenciones.
- **«La IA siempre acierta».** Puede equivocarse, y a veces con mucha seguridad aparente. Dedicaremos un capítulo completo a ello (el 8).
- **«La IA lo sabe todo».** Sabe lo que aprendió al prepararse (lo veremos en el capítulo 2), y ese aprendizaje tiene un límite de fecha (capítulo 5).

## IA en tu día a día

Probablemente ya la usas sin notarlo: el desbloqueo facial del teléfono, las sugerencias al escribir un mensaje, las recomendaciones de series, los mapas que calculan la ruta con menos tráfico. En la pastelería de nuestro ejemplo, la IA podría ayudar a responder preguntas frecuentes de los clientes, redactar publicaciones para redes sociales y resumir las opiniones recibidas.

> **Idea clave:** la IA es una familia de técnicas que permiten a las máquinas realizar tareas que antes requerían inteligencia humana. Hoy toda la IA que usamos es «estrecha»: potente en lo suyo, pero sin comprensión humana.

En el próximo capítulo veremos cómo aprende una máquina, que es la idea que está detrás de casi toda la IA moderna.

---

# Capítulo 2. Aprendizaje automático: aprender de ejemplos

Si quisieras enseñarle a alguien a distinguir un pastel de chocolate de uno de vainilla, no le entregarías un manual de reglas: le mostrarías muchos pasteles y le dirías cuál es cuál. Con el tiempo, esa persona aprendería a reconocerlas sola. El **aprendizaje automático** (en inglés, *machine learning*) funciona con esa misma lógica.

## Programar frente a aprender

En la programación tradicional, una persona escribe reglas exactas: «si el cliente compra más de 50 dólares, aplica un descuento». El sistema solo hace lo que las reglas indican.

En el aprendizaje automático ocurre lo contrario. No se escriben reglas: se entregan **datos** (ejemplos) y el sistema descubre por sí mismo los patrones que los conectan. Piensa en un filtro de correo no deseado. Sería imposible escribir una regla para cada tipo de correo basura, pero un sistema puede estudiar miles de mensajes ya clasificados y aprender qué características suelen tener los no deseados.

## Entrenar un modelo

El resultado de ese proceso se llama **modelo**: una especie de «receta aprendida» que convierte una entrada (un correo, una foto, una pregunta) en una salida (una etiqueta, una predicción, una respuesta).

El proceso de aprendizaje se llama **entrenamiento**. Funciona así, de forma simplificada:

1. Se le muestran al sistema muchos ejemplos.
2. El sistema hace una predicción para cada uno.
3. Se compara la predicción con la respuesta correcta.
4. Se ajusta el modelo para equivocarse un poco menos la próxima vez.
5. Se repite el ciclo una enorme cantidad de veces.

Es como practicar tiro al blanco con alguien que te dice cuánto te desviaste en cada lanzamiento: poco a poco tu puntería mejora.

## Los tres grandes tipos de aprendizaje

**Aprendizaje supervisado.** Los ejemplos vienen con la respuesta correcta, como un cuaderno de ejercicios con las soluciones al final. Sirve para clasificar (¿esta reseña es positiva o negativa?) y para predecir cantidades (¿cuántos pasteles venderemos en diciembre?). Es muy habitual en las empresas.

**Aprendizaje no supervisado.** Los ejemplos no traen respuesta; el sistema busca estructuras por su cuenta. Imagina que le entregas a alguien una caja de botones mezclados y le pides que los agrupe sin decirle cómo: los agrupará por color, tamaño o forma. En negocios se usa, por ejemplo, para agrupar clientes con comportamientos parecidos.

**Aprendizaje por refuerzo.** El sistema aprende por ensayo y error, recibiendo premios o castigos. Es como enseñarle un truco a un perro con premios. Se usa en robótica, en juegos y como parte del ajuste de algunos asistentes conversacionales.

## La calidad de los datos lo es todo

Hay una regla que los especialistas repiten: *si entra basura, sale basura*. Un modelo es tan bueno como los datos con los que aprendió. Si los ejemplos son pocos, están desordenados o reflejan una visión parcial, el modelo heredará esos defectos. Volveremos sobre esto en el capítulo 9, cuando hablemos de sesgos.

## Un ejemplo con la tienda de reseñas

Supón que la tienda recibe 5.000 reseñas al año y quiere saber cuáles son quejas. Una persona etiqueta a mano 500 de ellas como «queja» o «no queja». Con esos ejemplos se entrena un modelo supervisado, que luego clasifica las 4.500 restantes en minutos. Después, un revisor humano comprueba una muestra para asegurarse de que el modelo acierta lo suficiente.

> **Idea clave:** el aprendizaje automático no programa reglas: aprende patrones a partir de ejemplos. Existen tres enfoques (supervisado, no supervisado y por refuerzo) y en todos la calidad de los datos determina la calidad del resultado.

Ahora veamos la técnica que potenció este enfoque en la última década: las redes neuronales.

---

# Capítulo 3. Redes neuronales y aprendizaje profundo

Entre las técnicas de aprendizaje automático hay una que cambió el panorama: las redes neuronales. Son la base de los asistentes conversacionales, de los traductores automáticos y de los sistemas que reconocen imágenes. Su idea central es más sencilla de lo que parece.

## Inspiradas en el cerebro, pero no iguales

Una **red neuronal** es un modelo formado por muchas unidades pequeñas, llamadas **neuronas artificiales**, conectadas entre sí. Su nombre se inspira en el cerebro, pero la comparación debe tomarse con cautela: una neurona artificial es apenas una operación matemática sencilla, muy lejos de la complejidad de una célula real.

Imagina una larga cadena de personas que se pasan un mensaje. Cada una recibe información de las anteriores, la combina con un criterio propio y transmite su conclusión a las siguientes. Ninguna sabe resolver el problema completo, pero entre todas, el mensaje que llega al final es una respuesta útil.

## Capas: de lo simple a lo complejo

Las neuronas se organizan en **capas**:

- La **capa de entrada** recibe los datos (por ejemplo, los puntos que forman una imagen).
- Las **capas intermedias** (u ocultas) transforman esa información paso a paso.
- La **capa de salida** entrega el resultado (por ejemplo, «esto es un pastel»).

Piensa en cómo reconoces una cara: primero detectas bordes y manchas de color, luego formas como ojos y narices, y finalmente concluyes de quién se trata. Cada capa de una red hace algo parecido: las primeras detectan rasgos simples y las siguientes los combinan en conceptos cada vez más abstractos.

## Pesos: lo que la red aprende

Cada conexión entre neuronas tiene un **peso**, un número que indica cuánta importancia se da a esa señal. Aprender, para una red neuronal, consiste en ajustar esos pesos. Al comienzo son aleatorios y la red se equivoca mucho. Con el entrenamiento que vimos en el capítulo anterior, los pesos se corrigen una y otra vez hasta que las respuestas mejoran.

Los modelos actuales tienen miles de millones de estos pesos. Se les suele llamar **parámetros**. Cuando oigas algo como «este modelo tiene 70.000 millones de parámetros» (una cifra solo ilustrativa), se refiere a eso: a cuántos números ajustados contiene.

## Aprendizaje profundo

Cuando una red tiene muchas capas intermedias se habla de **aprendizaje profundo** (*deep learning*). La palabra «profundo» se refiere precisamente a la cantidad de capas, no a que la comprensión sea más profunda en sentido humano.

Esta técnica despegó cuando coincidieron datos abundantes y chips potentes capaces de hacer muchísimos cálculos a la vez. Desde entonces se ha vuelto la base de la visión por computadora, el reconocimiento de voz y el procesamiento del lenguaje.

## Por qué a veces es una «caja negra»

Una limitación importante: con millones o miles de millones de pesos, nadie puede señalar con precisión por qué una red tomó una decisión concreta. Esta falta de transparencia se llama el problema de la **caja negra**. Para decisiones de bajo riesgo (recomendar una canción) no es grave. Para decisiones de alto impacto (aprobar un crédito, evaluar un contrato) exige supervisión humana y mecanismos de verificación.

## Un ejemplo de oficina

En la oficina de contratos, un sistema de visión basado en redes neuronales puede leer documentos escaneados y convertirlos en texto editable. Es una tarea que antes requería transcribir a mano. La red no «entiende» el contrato; reconoce formas de letras con enorme precisión. Qué significa el texto resultante es un problema distinto, del que nos ocuparemos en la siguiente parte.

> **Idea clave:** una red neuronal es un conjunto de unidades conectadas cuyos pesos se ajustan con el entrenamiento. Cuando tiene muchas capas, hablamos de aprendizaje profundo. Es muy potente, pero sus decisiones pueden ser difíciles de explicar.

Con estos fundamentos, estamos listos para ver cómo una red neuronal puede trabajar con lenguaje humano.

---

# PARTE II — MODELOS DE LENGUAJE

---

# Capítulo 4. Cómo lee un modelo: tokens, embeddings y Transformers

Las redes neuronales trabajan con números, no con palabras. Entonces, ¿cómo logra un asistente de IA leer tu pregunta y responderla? La respuesta tiene tres piezas: dividir el texto, convertirlo en números con significado y decidir a qué prestar atención.

## Primera pieza: los tokens

Un modelo de lenguaje (un sistema de IA especializado en texto, que veremos a fondo en el capítulo 5) no lee palabras completas. Primero divide el texto en fragmentos llamados **tokens**. Es como cortar una frase en piezas de rompecabezas de distinto tamaño: algunas son una palabra entera, otras una sílaba y otras un signo de puntuación.

En español, una palabra muy frecuente puede ser un solo token. Una palabra rara, un nombre propio o un término técnico se suele dividir en dos o tres.

¿Por qué importa? Porque todo en estos sistemas se mide en tokens: cuánto texto cabe en una conversación, cuánto cuesta usar el modelo y cuánto tarda en responder. Cuando una herramienta dice que admite «200.000 tokens», habla de una cantidad enorme de texto, equivalente a cientos de páginas.

## Segunda pieza: los embeddings

Una vez dividido el texto, cada token se convierte en una lista de números que representa su significado. Esa lista se llama **embedding**; el mismo principio sirve para representar una frase o un párrafo entero.

Imagina un mapa enorme donde cada palabra tiene unas coordenadas. En ese mapa, «contrato» y «acuerdo» quedan casi pegadas, aunque se escriban distinto, mientras que «contrato» y «lluvia» quedan muy lejos. La distancia en el mapa refleja la cercanía de significado. La diferencia con un mapa geográfico es que no tiene dos dimensiones sino cientos o miles.

Esto permite algo valioso: encontrar contenido por significado y no solo por coincidencia de letras. Si buscas «terminar el acuerdo antes de tiempo», el sistema puede localizar un párrafo titulado «Rescisión anticipada» aunque no comparta ninguna palabra contigo.

## Tercera pieza: la atención y los Transformers

Con el texto convertido en números, falta saber cómo se relacionan unas piezas con otras. Considera esta frase: «María le entregó el informe a Clara porque ella lo necesitaba». ¿Quién necesitaba el informe? Para resolverlo hay que mirar el contexto completo.

Ese es el trabajo de la **arquitectura Transformer**, presentada en 2017 y utilizada hoy por prácticamente todos los modelos de lenguaje. Su mecanismo central se llama **atención**: cada token «mira» a todos los demás y decide cuáles son importantes para interpretarlo. Es como leer un párrafo con un resaltador mental que marca, para cada palabra, las otras palabras que le dan sentido.

Gracias a la atención, un modelo puede relacionar información que está muy separada dentro del mismo texto, como una definición del primer capítulo de un documento y una cláusula del tercero.

## Cómo genera una respuesta

El modelo no «piensa» una respuesta completa y luego la escribe. Funciona prediciendo, token a token, cuál es el siguiente fragmento más probable según todo lo que tiene delante. Es parecido al autocompletado del teléfono, pero con una capacidad de contexto mucho mayor (la «ventana de contexto», capítulo 7). Cada token elegido se suma al texto y se repite el proceso hasta completar la respuesta.

## Qué consecuencias prácticas tiene

- **Los textos claros dan mejores resultados.** Si la entrada es ambigua o está desordenada, el modelo se apoya más en probabilidades generales del lenguaje y aumenta el riesgo de error.
- **El tamaño importa.** Todo lo que cabe en una conversación (tu pregunta, los documentos y la respuesta) comparte el mismo espacio limitado de tokens (la ventana de contexto, capítulo 7).
- **La respuesta nace de probabilidades.** Es una de las razones por las que puede sonar convincente y, aun así, estar equivocada. Lo veremos en el capítulo 8.

> **Idea clave:** un modelo de lenguaje divide el texto en tokens, los convierte en embeddings (números con significado) y usa un mecanismo de atención, propio de los Transformers, para relacionar unas partes con otras. Después genera la respuesta token a token, eligiendo lo más probable.

En el siguiente capítulo veremos qué ocurre cuando un modelo así se entrena con enormes cantidades de texto.

---

# Capítulo 5. IA generativa y modelos de lenguaje

En los últimos años apareció una capacidad que acaparó la atención: la de crear contenido nuevo. A eso se le llama IA generativa.

## Qué significa «generativa»

La **IA generativa** es la que produce contenido original a partir de una instrucción: texto, imágenes, audio, código o video. Pídele un eslogan para tu pastelería y te propondrá varios. Descríbele una escena y generará una imagen.

Normalmente no «copia y pega» fragmentos existentes, aunque a veces puede reproducir material que vio al entrenarse. Aprendió patrones de muchísimos ejemplos y los usa para crear algo que no existía, de forma parecida a como un escritor que leyó miles de novelas redacta una propia, con el estilo y las estructuras que absorbió.

## Los modelos de lenguaje grandes

Dentro de la IA generativa, los protagonistas del texto son los **modelos de lenguaje de gran tamaño** (conocidos por sus siglas en inglés, *LLM*). Son redes neuronales con arquitectura Transformer, entrenadas con enormes cantidades de texto, que contienen miles de millones de parámetros.

El entrenamiento ocurre en dos grandes etapas:

1. **Preentrenamiento.** El modelo lee una cantidad gigantesca de textos y aprende a predecir el siguiente fragmento (como vimos en el capítulo 4). De ahí obtiene gramática, datos del mundo y estilos de escritura. Es como alguien que lee de todo durante años sin que nadie le dé tareas concretas.
2. **Ajuste posterior.** Después se refina el modelo para que sea útil, honesto y seguro al conversar. Intervienen personas que valoran las respuestas, y el modelo aprende a preferir las mejores. Es la diferencia entre alguien que sabe mucho y alguien que además sabe ayudar.

## Qué hacen bien

Los modelos de lenguaje destacan en tareas con texto:

- Resumir documentos largos.
- Redactar y reescribir con distintos tonos.
- Traducir y adaptar contenido a otros idiomas.
- Clasificar y extraer información (por ejemplo, si una reseña es positiva o negativa).
- Explicar conceptos con ejemplos.
- Proponer ideas y estructuras.

## Qué no hacen bien por sí solos

- **No tienen conocimiento actualizado.** Su aprendizaje se detiene en una **fecha de corte** (el momento en que terminó su entrenamiento), y no conocen tus documentos privados.
- **No son calculadoras ni bases de datos.** Pueden fallar en operaciones exactas o recordar mal un dato específico.
- **No tienen criterio propio sobre tu negocio.** Responden con lo que se les da y con patrones generales.

Para compensar estas limitaciones existen técnicas que veremos más adelante, como darles tus propios documentos (capítulo 7) y verificar sus respuestas (capítulo 8).

## Un modelo, muchas funciones

Una ventaja notable es la versatilidad: un mismo modelo puede resumir un contrato por la mañana, redactar una respuesta a un cliente al mediodía y explicar un concepto financiero por la tarde. Antes, cada una de esas tareas habría requerido un sistema distinto. Esa flexibilidad es la que convierte a estos modelos en asistentes de uso general.

## Quién decide: tú

Aunque la IA genere borradores muy buenos, la responsabilidad del resultado sigue siendo tuya. Es una herramienta veloz y creativa, pero hay que revisar su trabajo. Tú defines el objetivo, aportas el contexto y decides qué se publica o se firma.

> **Idea clave:** la IA generativa crea contenido nuevo a partir de patrones aprendidos. Los modelos de lenguaje grandes son el ejemplo más conocido: se preentrenan con enormes cantidades de texto y se ajustan para conversar. Son versátiles, pero necesitan supervisión humana.

Ahora que sabes qué es un modelo de lenguaje, veamos cómo conseguir que haga lo que realmente necesitas.

---

# Capítulo 6. El arte de pedir: prompts efectivos

Imagina que le dices a un colaborador nuevo: «prepara un informe». Sin más datos, hará lo que pueda: quizá entregue algo largo cuando querías una página, o enfocado en el tema equivocado. Con los asistentes de IA pasa exactamente lo mismo. La calidad de lo que recibes depende en gran medida de la calidad de lo que pides.

## Qué es un prompt

Un **prompt** es la instrucción que le das al modelo: una pregunta, una tarea, un texto con indicaciones. Puede ser una frase o varias páginas. Aprender a escribir buenos prompts no requiere conocimientos técnicos; requiere claridad, igual que al delegar un trabajo a una persona.

## Los cinco ingredientes de un buen prompt

1. **Rol.** Indica desde qué perspectiva debe responder: «Actúa como asistente de atención al cliente de una pastelería».
2. **Contexto.** Cuenta lo necesario: quién es el público, cuál es la situación, qué material debe usar.
3. **Tarea.** Di con precisión qué quieres: «redacta una respuesta», «extrae las fechas», «resume en cinco puntos».
4. **Formato.** Indica cómo quieres el resultado: tabla, lista, máximo de palabras, tono.
5. **Restricciones.** Señala lo que debe evitar: «no uses frases de plantilla», «no inventes datos».

Compara dos versiones de una misma petición.

*Prompt débil:* «Responde a esta reseña negativa.»

*Prompt sólido:* «Actúa como encargado de atención al cliente de una pastelería. Redacta una respuesta pública a la reseña de abajo, en tono cálido y profesional, de máximo 80 palabras. Reconoce el problema concreto, asume la responsabilidad sin excusas, ofrece una solución e invita a continuar por mensaje privado. Evita frases genéricas.»

La segunda versión no es más compleja: simplemente deja menos cosas al azar.

## Técnicas que funcionan

**Dar ejemplos.** Si muestras uno o dos casos de lo que esperas, el modelo imita el patrón. Es la forma más rápida de transmitir un estilo.

**Descomponer la tarea.** En lugar de pedir «analiza este informe», pide primero un mapa del contenido, luego un resumen por secciones y al final las conclusiones. Cada paso se puede revisar.

**Pedir que explique su razonamiento.** Cuando el problema tiene varios pasos, pedirle que los muestre suele ayudarte a revisar la respuesta, aunque no garantiza que sea correcta.

**Iterar.** La primera respuesta rara vez es la definitiva. Trátala como un borrador y afínala con indicaciones: «más breve», «menos formal», «agrega un ejemplo».

**Permitir el «no lo sé».** Añade una instrucción como: «si el dato no aparece en el documento, responde "no encontrado"». Esto reduce las respuestas inventadas, un tema al que volveremos en el capítulo 8.

## Errores comunes

- **Ser demasiado vago:** «hazlo mejor» no dice en qué.
- **Pedir mil cosas a la vez:** conviene dividir las tareas.
- **Omitir el contexto:** el modelo no sabe quién eres ni qué necesitas, salvo que se lo digas.
- **No revisar:** la respuesta es un punto de partida, no un producto terminado.

## Plantillas reutilizables

Cuando descubras un prompt que funciona, guárdalo. Una plantilla con espacios para completar (el rol, el público, el formato) te ahorra tiempo y garantiza resultados consistentes. Muchos equipos construyen bibliotecas de prompts para tareas repetitivas, como clasificar reseñas o extraer cláusulas de contratos.

## Una conversación, no un trámite

Un último consejo: no pienses el prompt como un formulario que se envía una vez. Es una conversación. Puedes pedir aclaraciones, corregir rumbo y pedir al modelo que te haga preguntas antes de empezar. Frases como «antes de redactar, dime qué información adicional necesitas» suelen mejorar mucho el resultado.

> **Idea clave:** un buen prompt tiene rol, contexto, tarea, formato y restricciones. Dar ejemplos, dividir el trabajo e iterar son hábitos que mejoran las respuestas de forma consistente.

Con buenos prompts conseguimos mejores respuestas, pero siguen basándose en lo que el modelo ya sabe. ¿Y si queremos que use nuestros propios documentos? De eso trata el siguiente capítulo.

---

# PARTE III — USO RESPONSABLE

---

# Capítulo 7. RAG y ventana de contexto: darle tus propios documentos

Un modelo de lenguaje sabe mucho de temas generales, pero no conoce el manual interno de tu empresa, tu catálogo de productos ni el contrato que acabas de recibir. Y su conocimiento se detiene en una fecha. ¿Cómo logramos que responda con base en tu información? Existen dos caminos complementarios.

## Primer camino: la ventana de contexto

La **ventana de contexto** es la cantidad máxima de texto que un modelo puede tener presente en una misma conversación. Incluye tu pregunta, los documentos que adjuntes, el historial y la respuesta que va a generar. Se mide en tokens, la unidad que vimos en el capítulo 4.

Piensa en ella como la superficie de un escritorio: todo lo que está sobre la mesa puede consultarse al instante, y lo que no cabe, se queda fuera. Algunos modelos actuales ofrecen ventanas de cientos de miles de tokens, lo que equivale a cientos de páginas de texto corrido, según la densidad del documento.

Esto permite cargar un contrato completo o un informe anual y hacer preguntas sobre él, sin partirlo en trozos. El modelo puede relacionar una fecha del anexo con la cláusula de pago y detectar contradicciones entre partes alejadas.

Algunas buenas prácticas con documentos largos:

- Cargar el documento completo cuando sea posible y esté bien estructurado (en el capítulo 8 verás por qué).
- Pedir primero un mapa del documento (un índice reconstruido) antes de analizar el detalle.
- Anclar las preguntas a secciones concretas: «en la cláusula 7, ¿cuál es el plazo de preaviso?».
- Si el material es enorme, dividir el análisis por bloques temáticos y pedir al final una síntesis que los integre.

## Segundo camino: RAG

Cuando la información es demasiado extensa para caber en una conversación (una base de conocimiento completa, miles de documentos), se utiliza una técnica llamada **RAG**, siglas en inglés de *Retrieval-Augmented Generation*: generación aumentada por recuperación.

La idea se parece al trabajo de un bibliotecario muy eficiente. Cuando le haces una pregunta, no te entrega toda la biblioteca: va a las estanterías, busca los pasajes que responden a tu duda y te los acerca. Con esos pasajes delante, un redactor (en RAG, el modelo) escribe la respuesta.

El proceso tiene tres pasos:

1. **Preparación.** Los documentos se dividen en fragmentos y cada uno se convierte en un embedding (el «mapa de significados» del capítulo 4), que se guarda en un índice ordenado por significado.
2. **Recuperación.** Cuando llega una pregunta, también se convierte en embedding y el sistema busca los fragmentos con significado más cercano.
3. **Generación.** Esos fragmentos se entregan al modelo junto con la pregunta, y este redacta la respuesta apoyándose en ese material.

## Por qué RAG es tan útil

| Aspecto | Solo el modelo | Con RAG |
|---|---|---|
| Fuente de la respuesta | Datos generales de entrenamiento | Fragmentos de tu propio documento |
| Actualidad | Limitada a su fecha de corte | Tan actual como el documento cargado |
| Riesgo de error en datos específicos | Mayor | Menor, si la recuperación es precisa |
| Uso típico | Preguntas conceptuales | Contratos, manuales, reseñas, informes |

Un detalle importante: con RAG, la calidad de la respuesta depende de la calidad de la recuperación. Si el fragmento correcto no se encuentra, el modelo no tiene de dónde sacar el dato y puede improvisar. Por eso importa cómo se dividen los documentos y qué tan bien está organizada la información.

## Cómo aplicarlo sin programar

No necesitas construir infraestructura. Muchas herramientas permiten crear un espacio de trabajo («proyecto») donde subes tus documentos y dejas instrucciones permanentes. Cada conversación dentro de ese espacio consulta automáticamente ese material. Así, la pastelería puede cargar su lista de productos, sus precios y sus políticas de entrega, y obtener respuestas basadas en ellos y no en suposiciones.

> **Idea clave:** hay dos formas de dar tus documentos a la IA: cargarlos en la ventana de contexto, o usar RAG, que recupera solo los fragmentos relevantes. Ambas hacen que las respuestas se apoyen en tu información, aunque siguen necesitando verificación.

Aun con tus documentos delante, el modelo puede equivocarse. Veamos por qué y cómo defenderte.

---

# Capítulo 8. Alucinaciones: cuando la IA suena segura pero se equivoca

Le pides a un asistente la cláusula de rescisión de un contrato y te responde con un número de artículo, un plazo y una cita. Todo suena perfecto. Hay un problema: la cláusula no existe. A este fenómeno se le llama alucinación, y es el límite más importante que debes conocer.

## Qué es una alucinación

Una **alucinación** es una respuesta que es gramaticalmente coherente y suena plausible, pero que no está respaldada por los hechos ni por el documento fuente: una cifra inventada, una cita atribuida a la persona equivocada, una norma que no existe.

Lo peligroso no es que el modelo se equivoque de forma evidente, sino que se equivoque con total seguridad aparente. Recuerda lo que vimos en el capítulo 4: el modelo genera texto eligiendo lo más probable. Lo más probable no siempre es lo verdadero.

## Por qué ocurre

**Vacíos de información.** Si pides un dato que no está en el documento ni en lo que el modelo aprendió, tiende a completar el hueco con la respuesta que más se parece a lo esperable, en lugar de admitir que no lo sabe.

**Preguntas ambiguas.** «Resume el contrato», sin más, deja que el modelo decida qué es relevante y pueda introducir conclusiones que nadie pidió.

**Documentos largos y desordenados.** Si el dato relevante está perdido entre cientos de páginas poco estructuradas, el modelo puede mezclar información de secciones distintas.

**Presión del propio prompt.** Pedir «dame el número exacto del artículo» cuando el documento no lo contiene empuja al modelo a inventar uno verosímil antes que dejar el campo vacío.

## Cómo detectarlas y reducirlas

1. **Pide citas textuales.** Que junto a cada afirmación incluya el fragmento exacto del documento del que la extrajo. Si no puede citarlo, es una señal de alerta; si lo cita, comprueba que la cita exista de verdad en el documento.
2. **Permite el «no lo sé».** Indica: «si la información no aparece, responde *no encontrado*; no la deduzcas».
3. **Verifica los datos críticos.** Para montos, fechas y plazos, pide la página o sección exacta y contrástala tú mismo.
4. **Divide la tarea.** Varias preguntas concretas y verificables funcionan mejor que una sola, amplia y vaga.
5. **Pide una segunda pasada.** Que el modelo revise su respuesta contra el texto fuente y compruébalo tú también: un modelo puede confirmar su propio error.

## Un ejemplo en la oficina de contratos

Supón que la oficina usa un asistente para revisar un contrato de arrendamiento. Un prompt seguro sería: «Extrae en una tabla las cláusulas de penalización. Para cada una indica el texto citado, la sección y el nivel de riesgo. Si un campo no aparece, escribe *no especificado*». La tabla resultante sirve como primer filtro. Después, una persona revisa al menos algunas filas contra el original, y el abogado de la organización decide.

## La regla de oro

> **No des por buena ninguna cifra, fecha o cláusula que la IA extraiga de un documento legal o financiero hasta que hayas verificado tú el fragmento fuente.**

La IA acelera la localización; la validación final sigue siendo humana. Esta regla no es desconfianza hacia la herramienta, sino una práctica profesional: es la misma que aplicarías a cualquier trabajo ajeno antes de firmarlo, por bueno que parezca.

## Otros límites a tener presentes

Recuerda además lo visto en el capítulo 5: el modelo no conoce lo posterior a su fecha de corte ni tus documentos privados, salvo que se los des, y para cálculos exactos conviene una hoja de cálculo.

> **Idea clave:** una alucinación es una respuesta convincente pero falsa. Se reduce pidiendo citas, permitiendo el «no encontrado», dividiendo las tareas y verificando siempre los datos críticos. La responsabilidad final es humana.

Hasta aquí hablamos de la calidad de las respuestas. Falta preguntarnos qué ocurre con los datos que entregamos y con los sesgos que puede tener el sistema.

---

# Capítulo 9. Datos, sesgos y ética

Usar IA no es solo una cuestión técnica. Implica decidir qué información compartimos, qué tan justos son los resultados y quién responde por ellos. Este capítulo reúne los tres temas que te conviene tener claros.

## Los datos que compartes

Cuando escribes un prompt o subes un documento, estás entregando información a un servicio. Antes de hacerlo conviene preguntarte:

- **¿Contiene datos personales?** Nombres, documentos de identidad, direcciones, datos de salud o financieros de clientes o empleados merecen un cuidado especial.
- **¿Es información confidencial de la organización?** Contratos, estrategias, precios internos o datos de proveedores.
- **¿Qué dicen las condiciones del servicio?** Cada herramienta tiene políticas distintas sobre cómo se almacenan los datos y si se usan para mejorar el modelo.

Una buena práctica es **anonimizar** antes de subir: reemplazar nombres reales por etiquetas («Cliente A», «Proveedor 1») cuando el análisis no los necesita. Y si tu organización tiene una política sobre el uso de IA, síguela; si no la tiene, es un buen momento para proponerla.

## Qué es un sesgo

Un **sesgo** es una inclinación sistemática que hace que un sistema trate de forma desigual a ciertos grupos o favorezca ciertas respuestas. Los modelos aprenden de datos creados por personas, y esos datos reflejan las ideas, las desigualdades y los vacíos de la sociedad. Si un tipo de voz aparece mucho más que otras en los textos de entrenamiento, el modelo tenderá a reproducirlo.

Ejemplos habituales:

- Asociar ciertas profesiones con un género.
- Funcionar mejor en un idioma o una variante regional que en otras.
- Representar con menos detalle a grupos poco presentes en los datos.

Esto retoma lo que vimos en el capítulo 2: la calidad de los datos determina la calidad del resultado. Un modelo no es neutral por ser matemático.

## Cómo reducir el riesgo de sesgo al usar IA

1. **Revisa los resultados** con ojo crítico, sobre todo cuando afecten a personas (selección de candidatos, evaluación de clientes, asignación de beneficios).
2. **No delegues decisiones de alto impacto.** La IA puede apoyar, pero la decisión sobre personas debe ser humana y explicable.
3. **Pide perspectivas diversas.** Solicitar al modelo que considere distintos puntos de vista ayuda a detectar sus puntos ciegos.
4. **Prueba con casos variados** antes de usar un sistema de forma masiva.

## Transparencia y responsabilidad

Dos principios sencillos guían el uso ético en el trabajo:

- **Transparencia.** Si publicas contenido hecho con apoyo de IA o la usas para atender a clientes, considera informarlo cuando sea relevante. Quien te lee o te escribe agradece saber con quién, o con qué, está interactuando.
- **Responsabilidad.** Si algo sale mal, no sirve decir «lo hizo la IA». Quien decide utilizar la herramienta y publicar el resultado responde por él.

## Propiedad intelectual

Los modelos generativos plantean preguntas abiertas sobre derechos de autor: de qué material aprendieron y de quién es lo que producen. Las reglas varían según el país y siguen evolucionando. Como práctica prudente, evita pedir que imiten obras protegidas, verifica las licencias de las imágenes que uses y revisa los términos de cada herramienta.

## Un ejemplo con las reseñas

Si la tienda usa IA para responder reseñas, conviene que las respuestas no revelen datos personales del cliente en público, que mantengan un trato respetuoso con todos por igual y que una persona supervise los casos delicados. El objetivo es que la tecnología mejore el servicio sin sustituir el criterio humano.

> **Idea clave:** usar IA con ética implica cuidar los datos que compartes, reconocer que los modelos pueden tener sesgos, ser transparente y asumir la responsabilidad final de lo que se decide y se publica.

Con estas bases, es hora de llevar todo a la práctica: cómo empezar a usar la IA en tu trabajo.

---

# Capítulo 10. La IA en tu trabajo: cómo empezar

Conocer los conceptos es útil, pero el valor aparece cuando los aplicas. Este capítulo te propone un camino sencillo para incorporar la IA en tu trabajo sin riesgos innecesarios y sin esperar a ser experto.

## Dónde suele rendir más

La IA aporta más en tareas con estas características: se repiten, trabajan con mucho texto y tienen un resultado fácil de verificar. Algunos ejemplos típicos:

- **Revisión de documentos.** Extraer plazos, penalizaciones y condiciones de contratos, y generar una primera lectura de riesgos para el equipo legal.
- **Escucha de clientes.** Clasificar cientos de reseñas por sentimiento (positivo, negativo, neutro o mixto) y por aspecto (precio, atención, entrega), para detectar patrones.
- **Comunicación.** Redactar borradores de respuestas, correos y publicaciones con el tono de la marca.
- **Resúmenes.** Convertir un informe de decenas de páginas en una síntesis ejecutiva de una página.
- **Contenido largo.** Planificar y redactar guías o libros electrónicos con un índice definido de antemano.
- **Traducción y adaptación.** Ajustar mensajes de marketing a otros idiomas cuidando el tono y las expresiones culturales.

## Un método en cinco pasos

**1. Elige una tarea pequeña y concreta.** No intentes cambiarlo todo a la vez. Escoge algo que hoy te quite tiempo y cuyo resultado sepas evaluar.

**2. Prepara el material.** Reúne los documentos o textos, quita los datos personales que no sean necesarios y define qué esperas obtener.

**3. Escribe un prompt claro.** Aplica los cinco ingredientes del capítulo 6: rol, contexto, tarea, formato y restricciones. Pide citas y permite el «no encontrado».

**4. Verifica.** Compara con la fuente varios de los datos clave, como vimos en el capítulo 8. Anota las discrepancias.

**5. Documenta y repite.** Si el procedimiento funcionó, guarda el prompt y los pasos para que otra persona pueda repetirlo. Es la diferencia entre un truco aislado y un proceso de trabajo.

## Humanos al mando

En todos los casos se mantiene una división de roles:

| La IA hace | La persona hace |
|---|---|
| Acelera la lectura y la localización de datos | Valida los datos críticos |
| Propone borradores | Decide el tono final y aprueba |
| Detecta patrones en grandes volúmenes | Interpreta qué significan para el negocio |
| Sugiere acciones | Elige y asume la responsabilidad |

Así se obtiene lo mejor de ambos mundos: la velocidad de la máquina y el criterio de quien conoce el contexto.

## Señales de que vas bien

- Ahorras tiempo en tareas repetitivas sin perder calidad.
- Detectas errores antes de que lleguen a un cliente o a una firma.
- Otras personas del equipo pueden repetir tu procedimiento.
- Sabes explicar por qué confías, o no, en cada resultado.

## Errores frecuentes al empezar

- **Esperar demasiado de la primera respuesta.** Es un borrador.
- **Usar la IA para todo.** Hay tareas donde conviene una persona, una hoja de cálculo o una consulta a un especialista.
- **Olvidar la privacidad.** Revisa siempre qué estás subiendo.
- **No capacitar al equipo.** Compartir buenas prácticas evita que cada persona cometa los mismos errores.

## Aprender de forma continua

La IA evoluciona con rapidez. No hace falta seguir cada novedad: basta con dominar los conceptos de este libro, que cambian poco, y probar de vez en cuando las herramientas nuevas con una tarea pequeña. Quien entiende los fundamentos puede evaluar cualquier herramienta futura con más criterio.

> **Idea clave:** empieza con una tarea pequeña, prepara bien el material, escribe un prompt claro, verifica los resultados y documenta el proceso. La IA acelera el trabajo; las decisiones siguen siendo tuyas.

---

# Cierre

Empezaste este libro con preguntas: cómo funciona un asistente de IA, por qué a veces se equivoca, si se puede confiar en él. Ahora tienes un mapa para responderlas.

Recorriste primero los **fundamentos**: la IA como familia de técnicas, el aprendizaje automático que extrae patrones de ejemplos y las redes neuronales que ajustan sus pesos hasta acertar. Después entraste en el terreno de los **modelos de lenguaje**: cómo dividen el texto en tokens, lo convierten en embeddings y usan la atención para relacionar sus partes, cómo se vuelven generativos y cómo se les pide lo que necesitas. Finalmente abordaste el **uso responsable**: darles tus propios documentos con ventana de contexto y RAG, defenderte de las alucinaciones, cuidar los datos y los sesgos, y dar los primeros pasos en tu trabajo.

Si tuvieras que quedarte con tres ideas, serían estas:

1. **La IA aprende patrones, no entiende como una persona.** Por eso es potente y falible a la vez.
2. **La calidad de lo que entra determina la calidad de lo que sale:** datos, documentos y prompts claros.
3. **La verificación y la decisión final son humanas.**

El siguiente paso es el más sencillo y el más importante: elige una tarea pequeña de tu semana y aplica lo aprendido. Con la práctica, los conceptos dejan de ser teoría y se convierten en hábitos.

---

# Glosario

**Alucinación.** Respuesta de un modelo que suena plausible pero no está respaldada por los hechos ni por el documento fuente.

**Anonimizar.** Reemplazar datos que identifican a una persona u organización por etiquetas neutras antes de compartir un texto.

**Aprendizaje automático (*machine learning*).** Técnica por la que un sistema aprende patrones a partir de ejemplos en lugar de seguir reglas escritas a mano.

**Aprendizaje no supervisado.** Aprendizaje a partir de datos sin respuesta correcta, buscando estructuras como grupos.

**Aprendizaje por refuerzo.** Aprendizaje por ensayo y error con premios y castigos.

**Aprendizaje profundo (*deep learning*).** Aprendizaje con redes neuronales de muchas capas.

**Aprendizaje supervisado.** Aprendizaje a partir de ejemplos que incluyen la respuesta correcta.

**Atención.** Mecanismo de los Transformers por el cual cada token pondera la relevancia de los demás para interpretarse.

**Caja negra.** Característica de los sistemas cuyas decisiones internas son difíciles de explicar.

**Capa.** Nivel de una red neuronal formado por un grupo de neuronas que procesan la información en paralelo (de entrada, intermedias o de salida).

**Embedding.** Lista de números que representa el significado de un token, una frase o un fragmento, de modo que significados parecidos quedan cercanos.

**Entrenamiento.** Proceso en el que un modelo ajusta sus pesos al comparar sus predicciones con respuestas correctas.

**Fecha de corte.** Momento en que termina el entrenamiento de un modelo; lo ocurrido después queda fuera de lo que conoce.

**IA estrecha / IA general.** La primera realiza tareas concretas; la segunda, aún hipotética, igualaría a una persona en cualquier tema.

**IA generativa.** IA que crea contenido nuevo (texto, imágenes, audio, código) a partir de una instrucción.

**Inteligencia artificial (IA).** Conjunto de técnicas que permiten a un sistema informático realizar tareas que antes requerían inteligencia humana.

**Modelo.** Resultado del entrenamiento: una «receta aprendida» que convierte entradas en salidas.

**Modelo de lenguaje de gran tamaño (LLM).** Red neuronal Transformer entrenada con enormes cantidades de texto.

**Neurona artificial.** Unidad matemática sencilla de una red neuronal que combina señales y transmite el resultado a otras neuronas.

**Parámetros.** Los números (pesos) ajustados durante el entrenamiento que contiene un modelo.

**Peso.** Número asociado a una conexión entre neuronas que indica la importancia de esa señal.

**Preentrenamiento y ajuste posterior.** Las dos etapas de formación de un modelo de lenguaje: primero lee enormes cantidades de texto y luego se refina para conversar de forma útil y segura.

**Prompt.** Instrucción o texto que se entrega a un modelo para que realice una tarea.

**RAG (generación aumentada por recuperación).** Técnica que busca fragmentos relevantes en documentos propios y se los entrega al modelo para que responda con base en ellos.

**Red neuronal.** Modelo de unidades conectadas organizadas en capas, cuyos pesos se ajustan con el entrenamiento.

**Sesgo.** Inclinación sistemática que lleva a un sistema a tratar de forma desigual a ciertos grupos o a favorecer ciertas respuestas.

**Token.** Fragmento de texto (palabra, sílaba o signo) que un modelo usa como unidad de lectura y de medida.

**Transformer.** Arquitectura de red neuronal, presentada en 2017, basada en el mecanismo de atención.

**Ventana de contexto.** Cantidad máxima de texto, medida en tokens, que un modelo puede tener presente en una conversación.
