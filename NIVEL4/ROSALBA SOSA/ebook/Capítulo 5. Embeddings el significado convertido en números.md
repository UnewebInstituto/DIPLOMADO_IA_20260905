# Capítulo 5. Embeddings: el significado convertido en números

*IA sin misterio: conceptos clave de inteligencia artificial para profesionales no técnicos*

Escribes "factura impagada" en el buscador interno de tu empresa y aparece un documento titulado "reclamación de cobro pendiente". Ninguna de las dos palabras coincide, y aun así el sistema entendió lo que buscabas. ¿Cómo lo hizo? La respuesta está en una idea sencilla y poderosa: convertir el significado en números. Eso es un *embedding*.

## De las piezas al significado

En el capítulo 4 vimos que un modelo no lee palabras, sino **tokens**: fragmentos de texto a los que asigna un número de identificación. Pero ese número es solo una etiqueta, como el número de un DNI. Saber que el token 4.821 es "perro" y el 9.307 es "gato" no dice nada sobre lo que significan ni sobre lo parecidos que son.

Para que un modelo trabaje con el sentido, necesita algo más rico que una etiqueta. Ahí entran los embeddings.

Un **embedding** es una lista de números que representa el significado de un fragmento de texto (un token, una palabra, una frase o un documento entero). Esa lista de números se llama **vector**. Cada número del vector es una **dimensión**: una característica que el modelo ha aprendido a medir.

## Un mapa para entenderlo

Imagina un mapa de tu ciudad. Para ubicar cualquier lugar bastan dos números: latitud y longitud. Con ellos puedes calcular algo útil: qué lugares están cerca y cuáles lejos. La farmacia y el supermercado de tu calle tienen coordenadas parecidas. El aeropuerto, no.

Los embeddings funcionan igual, pero con un mapa de significados. Cada palabra o frase recibe unas "coordenadas" y se coloca en ese mapa. Las que significan cosas parecidas quedan cerca. "Perro" y "gato" quedan próximas; "perro" y "hipoteca", muy lejos.

La diferencia es que un mapa geográfico usa dos dimensiones y un mapa de significados usa muchas más: normalmente cientos o miles. No puedes dibujarlo, pero la lógica es la misma: **cercanía numérica significa cercanía de sentido**.

## ¿Quién decide qué número va en cada sitio?

Nadie lo escribe a mano. Los embeddings se **aprenden durante el entrenamiento** del modelo. Como vimos en el capítulo 3, una red neuronal ajusta sus parámetros viendo enormes cantidades de ejemplos. En este caso, ejemplos de texto.

El principio que guía el aprendizaje es intuitivo: las palabras que aparecen en contextos parecidos tienden a significar cosas parecidas. "Café" y "té" aparecen junto a "taza", "caliente" o "desayuno". Con muchísimos ejemplos, el modelo coloca ambas palabras en zonas cercanas del mapa.

Un detalle importante: las dimensiones no tienen etiquetas legibles como "es un animal" o "es formal". Son patrones que el modelo descubre y que a nosotros nos resultan, en general, imposibles de interpretar una a una. Funciona, pero no podemos abrir el vector y leerlo como una ficha.

## El ejemplo clásico: aritmética con significados

Los investigadores observaron algo llamativo en los primeros modelos de este tipo. Si tomabas el vector de "rey", le restabas el de "hombre" y le sumabas el de "mujer", el resultado quedaba muy cerca del vector de "reina". Es un ejemplo muy citado para ilustrar que las relaciones entre conceptos también quedan codificadas en el mapa.

No hay que tomarlo como magia ni como regla infalible. Es una ilustración de que la geometría del mapa refleja ciertas relaciones del lenguaje, no una prueba de que el modelo "comprenda" como una persona.

## Medir la cercanía: la similitud

Si los significados son puntos en un mapa, podemos medir distancias entre ellos. A esa medida de cercanía entre dos vectores se le llama **similitud**. Cuanto más parecidos son dos textos en sentido, más alta es su similitud.

Gracias a esto, un sistema puede comparar tu consulta con miles de documentos y devolver los más cercanos en significado, aunque no compartan ni una palabra. Es lo que ocurrió en el gancho del capítulo: "factura impagada" y "reclamación de cobro pendiente" están próximas en el mapa.

A esta forma de buscar se la llama **búsqueda semántica**, en contraste con la búsqueda clásica por coincidencia exacta de palabras.

## Para qué te sirven en el trabajo

Aunque no los veas, los embeddings están detrás de tareas muy habituales:

- **Búsqueda semántica:** encontrar documentos, correos o políticas internas por significado, no por palabra exacta.
- **Agrupar textos parecidos:** un community manager puede ordenar cientos de comentarios de clientes por temas sin leerlos uno a uno.
- **Detectar duplicados:** localizar preguntas frecuentes formuladas de maneras distintas.
- **Recomendaciones:** sugerir contenidos similares a los que ya consultó una persona.
- **Dar a un modelo información tuya:** es la base de la técnica que veremos en el capítulo 8 (RAG), donde el sistema busca por similitud los fragmentos de tus documentos que mejor responden a una pregunta.

## Sus límites

Conviene mantener los pies en el suelo:

1. **Heredan los sesgos de los textos con los que se entrenaron.** Si en esos textos ciertas profesiones se asocian casi siempre a un género, el mapa lo refleja.
2. **Cercano no significa verdadero ni relevante.** Dos frases pueden estar próximas por tema y decir cosas opuestas ("el contrato se renueva" y "el contrato no se renueva").
3. **Dependen del modelo que los generó.** Los vectores de un modelo no son comparables con los de otro: cada uno dibuja su propio mapa.
4. **El contexto importa.** La palabra "banco" no significa lo mismo junto a "hipoteca" que junto a "parque". Cómo resuelven esto los modelos actuales es el tema del capítulo 6.

> **Idea clave**
>
> Un embedding convierte un texto en una lista de números (un vector) que lo coloca en un mapa de significados: lo que significa algo parecido queda cerca. Esa cercanía permite buscar y comparar por sentido, no solo por palabras exactas.

## Para reflexionar

1. Piensa en un archivo o carpeta de tu trabajo donde hoy buscas por palabras clave y a veces no encuentras lo que necesitas. ¿Qué habría que poder encontrar "por significado"?
2. Si agruparas por temas los comentarios, consultas o documentos que recibes en una semana, ¿qué grupos esperarías ver? ¿Qué podrías decidir distinto con esa información?
3. Dos textos pueden estar muy cerca en el mapa y decir cosas contrarias. ¿En qué tarea de tu trabajo sería arriesgado fiarte solo de la similitud sin revisar el contenido?
