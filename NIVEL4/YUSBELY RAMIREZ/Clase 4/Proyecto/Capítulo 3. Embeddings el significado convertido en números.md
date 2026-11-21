# Capítulo 3. Embeddings: el significado convertido en números

*Un ordenador no entiende que "factura" y "recibo de pago" hablan de algo parecido. Los embeddings son la forma en que se lo hacemos notar.*

## Idea central

Un **embedding** es una lista de números que representa el significado de una palabra, una frase o un documento completo. Palabras o textos con significado parecido reciben listas de números parecidas. Gracias a eso, el modelo puede comparar significados y no solo letras.

## El problema: las máquinas leen letras, no sentidos

Como vimos en el capítulo 2, el modelo trocea el texto en tokens y los convierte en números de identificación. Pero ese número es solo una etiqueta, como el número de una taquilla de gimnasio: te dice dónde está algo, no qué significa. El token de "contrato" y el de "acuerdo" tienen identificadores sin relación entre sí.

Si el modelo se quedara ahí, buscar "cancelar mi suscripción" no encontraría un correo que diga "quiero darme de baja". Las palabras son distintas, aunque la intención sea la misma. Hace falta un sistema que capture el significado, y ese sistema son los embeddings.

## La analogía: un mapa donde la cercanía es parecido

Imagina un mapa enorme de una ciudad. En ese mapa no hay calles, hay ideas. "Factura", "recibo" y "comprobante de pago" viven en el mismo barrio. "Contrato", "acuerdo" y "cláusula" están en el barrio vecino. "Vacaciones en la playa" queda en la otra punta.

Cada concepto tiene unas coordenadas. En un mapa de papel bastan dos números (latitud y longitud). En el mapa de significados hacen falta muchos más, porque el lenguaje tiene muchos matices: formalidad, tema, sentimiento, intención. Esa larga lista de coordenadas es el embedding. Por eso se habla de "espacio de significados": un mapa con cientos o miles de dimensiones que no podemos dibujar, pero que el modelo sí sabe recorrer. \[verificar: cifra típica de dimensiones según el manual UNEWEB\]

Lo importante para ti es una sola idea: **cerca significa parecido; lejos significa distinto.** Medir la distancia entre dos embeddings es la manera que tiene la máquina de preguntarse "¿estos dos textos hablan de lo mismo?".

## Cómo se aprende ese mapa

Nadie le dicta al modelo qué palabra va en qué barrio. El mapa se aprende leyendo enormes cantidades de texto y fijándose en qué palabras aparecen en contextos similares. Si "cliente" y "usuario" se usan en frases parecidas ("el cliente reportó un error", "el usuario reportó un error"), el modelo las acerca.

Esto tiene una consecuencia práctica: el mapa refleja los textos con los que se construyó. Si un término de tu sector es muy específico o poco frecuente, el modelo puede ubicarlo peor. Es una de las razones por las que conviene revisar los resultados y no darlos por buenos sin más.

## Ejemplo aplicado: ordenar cientos de correos sin leerlos uno por uno

Eres community manager de una tienda online y recibes cientos de mensajes a la semana. Algunos dicen:

- "No me ha llegado el paquete."
- "Llevo dos semanas esperando mi pedido."
- "¿Dónde está mi compra?"

Ninguna frase comparte las mismas palabras, pero las tres significan "retraso en la entrega". Al convertir cada mensaje en un embedding, los tres caen en el mismo rincón del mapa. Una herramienta puede agruparlos sola y mostrarte algo así: "Este grupo tiene 120 mensajes sobre entregas; este otro, 45 sobre devoluciones".

Sin embeddings tendrías que buscar por palabras clave y se te escaparían los mensajes que usan otras formas de decir lo mismo. Con ellos, la búsqueda funciona **por significado**, no por coincidencia exacta de palabras. A eso se le llama búsqueda semántica, y es la base de lo que veremos en el capítulo 5 cuando hablemos de RAG: antes de pasarle tus documentos al modelo, hay que encontrar los fragmentos que de verdad importan, y eso se hace comparando embeddings.

## Lo que los embeddings no hacen

Conviene ponerle límites, para que no los tomes por magia:

- **No verifican si algo es verdad.** Dos frases pueden estar muy cerca en el mapa y una ser falsa. La cercanía mide parecido de significado, no exactitud.
- **No distinguen siempre los matices.** "El contrato se puede rescindir" y "el contrato no se puede rescindir" hablan del mismo tema y pueden quedar muy cerca, aunque digan lo contrario. En trabajo legal, esto exige ojo humano.
- **No sustituyen la lectura.** Te acercan a los textos relevantes, pero decidir qué dicen y qué hacer con ellos sigue siendo cosa tuya.

Aquí aparece por primera vez una regla que te acompañará en todo el libro: **la IA localiza y acelera; la validación final es humana.** Los embeddings son un ejemplo perfecto. Localizan en segundos lo que a ti te llevaría horas, pero no te dicen si lo encontrado es correcto.

## Lo esencial en 3 líneas

1. Un embedding es una lista de números que representa el significado de un texto, de modo que lo parecido queda cerca y lo distinto, lejos.
2. Permite buscar y agrupar por significado, no solo por palabras exactas, y es la base de la búsqueda semántica que usará el RAG.
3. Mide parecido, no verdad: localiza y acelera, pero la validación final es humana.

---

## Nota para el autor

**(a) Conceptos nuevos definidos:** embedding, espacio de significados (con la analogía del mapa), búsqueda semántica. Se anticipa el RAG sin explicarlo (queda para el capítulo 5).

**(b) Puntos a verificar:**

- No tengo acceso al manual "Nivel 4 — NLP y Gestión Documental": no aparece en los archivos del proyecto. Por eso el capítulo se limita a explicaciones conceptuales y no incluye cifras ni citas. Si me lo vuelves a adjuntar, contrasto el texto con él.
- Marqué un único **\[verificar\]**: el orden de magnitud de dimensiones de un embedding.
- Los números del ejemplo (120 y 45 mensajes) son ilustrativos. Si prefieres evitar cualquier cifra, los cambio por una descripción sin números.
- La afirmación de que el mapa "se aprende leyendo grandes cantidades de texto" es una simplificación; conviene contrastarla con el manual.

**(c) Posibles solapamientos:**

- Con el capítulo 2, retomo solo en una frase la idea de que el token es un identificador numérico. No he podido releer ese capítulo, así que conviene que compruebes que la analogía de la taquilla no choque con la que usaste allí.
- Con el capítulo 4 (transformer y atención): los embeddings dan al modelo su "punto de partida" de significado, y la atención lo ajusta según el contexto. Lo dejé sin desarrollar para no invadirlo.
- Con el capítulo 6: el ejemplo del contrato que "se puede / no se puede rescindir" anticipa que la IA puede fallar con seguridad. No lo desarrollé; ahí lo retomaríamos.

Extensión aproximada: 3 páginas. Pendiente de tu aprobación o cambios antes de pasar al capítulo 4.
