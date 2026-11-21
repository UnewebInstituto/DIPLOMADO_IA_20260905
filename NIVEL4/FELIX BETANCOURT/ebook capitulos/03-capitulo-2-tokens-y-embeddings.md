# Capítulo 2. Cómo "lee" una máquina: tokens y embeddings

Cuando escribes "Me encanta el café de la mañana", tú ves palabras con sentido. Un modelo de IA no las ve así. Para él, el texto es una secuencia de piezas más pequeñas que llamamos **tokens**.

## Los tokens: pedacitos de texto

Un token puede ser una palabra completa, una sílaba, un signo de puntuación o un fragmento de palabra. La palabra "café" suele ser un solo token, pero un nombre poco común o una palabra técnica puede partirse en dos o tres. Es como leer un libro en trozos de tamaño variable: algunos son palabras enteras y otros, pedazos que se arman después.

Los tokens importan por una razón muy práctica: los sistemas de IA se miden y se cobran en tokens, y tienen un límite de cuánto texto pueden manejar a la vez. Por eso, cuando un asistente "se queda sin espacio" en una conversación muy larga, no es porque se haya cansado, sino porque ha llegado al límite de tokens que puede considerar.

## Embeddings: el significado convertido en números

Una máquina solo entiende números. Entonces, a cada token se le asigna una lista de números, un **embedding**, que funciona como una dirección en un mapa de significados. Las palabras con sentidos parecidos quedan cerca en ese mapa, y las que no tienen relación quedan lejos.

Imagina un mapa de una ciudad. Los restaurantes de comida italiana están agrupados en un barrio y las ferreterías en otro. Así, "contrato" y "acuerdo" viven cerca, porque se usan en contextos parecidos, mientras que "lluvia" queda en otro barrio, muy lejos. Ese mapa no está dibujado a mano: el modelo lo aprendió al leer enormes cantidades de texto.

Esto tiene una consecuencia fascinante: un sistema puede encontrar algo relevante aunque no compartan ni una palabra. Si preguntas por "la salida anticipada de un acuerdo", el modelo puede asociarlo con un párrafo que habla de "terminación del contrato", porque sus direcciones en el mapa están cerca.

## Por qué esto explica los límites

Como el modelo trabaja con tokens y no con ideas puras, hay cosas que se le dificultan: contar letras dentro de una palabra larga, por ejemplo, o responder con exactitud sobre fragmentos muy extensos. Y como el costo y la velocidad dependen de cuántos tokens procesa, escribir de forma clara y concisa no solo ayuda a la IA, también la hace más eficiente.

## Una pregunta para reflexionar

Si el significado de una palabra depende de sus "vecinas" en el mapa, ¿cómo cambiaría tu forma de escribir una instrucción para una IA? ¿Qué palabras elegirías para que caiga en el barrio correcto?
