# Capítulo 4: Lenguaje y máquinas: tokens y embeddings

*IA sin misterio: conceptos clave para profesionales no técnicos*

## ¿Cómo puede una máquina "leer" si solo entiende números?

Imagina que le pides a un asistente de IA: "Resume este informe de ventas en cinco líneas". En segundos recibes un resumen coherente. Parece que la máquina leyó el texto como lo haces tú. Pero por dentro ocurre algo muy distinto.

Un computador no entiende palabras, frases ni significados. Solo trabaja con números. Entonces, ¿cómo logra procesar un texto? La respuesta tiene dos piezas que te presentamos en este capítulo: los **tokens** y los **embeddings**. Con ellas, el lenguaje humano se convierte en algo que una máquina puede manejar.

Si las entiendes, comprenderás por qué la IA a veces "cuenta" mal las letras de una palabra, por qué algunos servicios cobran según el texto procesado y por qué una IA puede encontrar un documento que no contiene las palabras exactas que buscaste.

## Primera pieza: los tokens

### Qué es un token

Un **token** es un fragmento de texto que el modelo trata como una unidad. Puede ser una palabra completa, una parte de una palabra, un signo de puntuación o incluso un espacio.

Antes de procesar tu mensaje, el sistema lo corta en estos fragmentos. Este proceso se llama **tokenización**. Por ejemplo, una palabra corta y frecuente como "casa" suele ser un solo token. Una palabra larga o poco común, como "electroencefalograma", suele partirse en varios trozos. Los cortes exactos dependen de cada modelo, así que no hay una regla única.

### Por qué no se usan palabras completas

Podría pensarse que lo más natural sería que cada palabra fuera una unidad. Sin embargo, en español existen conjugaciones, plurales, tildes, nombres propios, tecnicismos y errores de tipeo. Un listado con todas las palabras posibles sería enorme y, aun así, siempre aparecería alguna que no está.

Dividir el texto en fragmentos más pequeños resuelve el problema. Con un conjunto limitado de piezas, el modelo puede componer prácticamente cualquier palabra, incluso una que nunca vio completa.

### La analogía: piezas de construcción

Piensa en un set de piezas de construcción. Con un número reducido de tipos de pieza puedes armar una casa, un barco o un robot. Los tokens son esas piezas: el modelo no necesita una pieza única para cada objeto posible, sino un buen surtido de piezas que se combinan.

Además, cada pieza recibe un número de identificación. Así, tu frase se convierte en una lista de números. Esa lista es lo que la máquina realmente recibe.

### Qué consecuencias tiene para ti

Los tokens no son un detalle técnico sin importancia. Afectan tu trabajo diario en tres aspectos:

- **Costo y límites.** Muchos servicios de IA miden lo que procesas en tokens, no en palabras ni en páginas. Un texto largo consume más tokens que uno corto.
- **Idiomas.** Los modelos suelen estar optimizados para algunos idiomas más que para otros. En general, un mismo contenido puede requerir más tokens en español que en inglés \[VERIFICAR el grado de diferencia según el modelo\].
- **Errores "tontos".** Si le pides a una IA que cuente cuántas letras tiene una palabra, a veces falla. La razón es que no ve letras sueltas, sino fragmentos. Es como pedirle a alguien que cuente los ladrillos de un muro que solo ve en bloques ya pegados.

Como regla práctica, un token equivale aproximadamente a una palabra o menos \[VERIFICAR la equivalencia exacta para español en el modelo que uses\].

## Segunda pieza: los embeddings

### El problema que los tokens dejan sin resolver

Convertir texto en números mediante tokens es un buen primer paso, pero tiene una limitación. Los números de identificación son como los números de las camisetas de un equipo: sirven para distinguir a cada jugador, pero no dicen nada sobre él. Que dos fragmentos tengan números cercanos no significa que se parezcan en significado.

La máquina necesita algo más: una forma de representar **qué significa** cada fragmento y cómo se relaciona con los demás. Ahí entran los embeddings.

### Qué es un embedding

Un **embedding** es una lista de números que representa el significado de un fragmento de texto (una palabra, una frase o un documento completo). Cada texto se transforma en una especie de "dirección" dentro de un espacio donde la cercanía indica similitud de significado.

Dicho en simple: textos con significados parecidos reciben listas de números parecidas; textos con significados distintos reciben listas muy diferentes.

### La analogía: un mapa de significados

Piensa en un mapa de tu ciudad. Cada lugar tiene coordenadas. Dos cafeterías de un mismo barrio tienen coordenadas muy parecidas. Una cafetería y un aeropuerto quedan lejos.

Con los embeddings ocurre lo mismo, pero el mapa no es geográfico, sino de significados. "Factura" y "recibo" quedan cerca. "Factura" y "vacaciones" quedan lejos. Y como el significado tiene muchos matices, este mapa no tiene dos dimensiones como uno de papel, sino cientos o miles. No necesitas imaginarlo: basta con recordar que **más cerca significa más parecido**.

### De dónde salen estos mapas

Los embeddings no los escribe una persona a mano. Los aprende un modelo durante su entrenamiento (lo que vimos en el capítulo 3). Al procesar enormes cantidades de texto, el modelo descubre que ciertas palabras aparecen en contextos similares y, a partir de ahí, ubica cada fragmento en el mapa.

Un detalle importante: la máquina no "comprende" el significado como una persona. Lo que hace es capturar patrones de uso del lenguaje. Funciona muy bien en la práctica, pero conviene recordar que es una representación matemática, no una comprensión humana.

## Ejemplo aplicado al trabajo

Imagina que eres analista en una empresa y el equipo guarda cientos de documentos internos: políticas, procedimientos, actas y correos de referencia. Necesitas saber cómo se gestionan los reembolsos de gastos de viaje.

**Con una búsqueda tradicional**, escribes "reembolso de viáticos" y el sistema solo encuentra los documentos que contienen exactamente esas palabras. Si el procedimiento se llama "reintegro de gastos de desplazamiento", no aparece.

**Con una búsqueda basada en embeddings**, el sistema convierte tu pregunta en un embedding y lo compara con los embeddings de los documentos. Como "reembolso de viáticos" y "reintegro de gastos de desplazamiento" significan algo parecido, quedan cerca en el mapa, y el documento correcto aparece aunque no comparta ninguna palabra contigo.

Esto se llama **búsqueda semántica**: encontrar por significado, no por coincidencia exacta de palabras. Es una de las aplicaciones más útiles de los embeddings para quienes trabajan con mucha información.

## Cómo encajan ambas piezas

Para ordenar las ideas, sigue el recorrido de una frase:

1. **Escribes un texto.** Por ejemplo, una pregunta para tu asistente de IA.
2. **El sistema lo divide en tokens.** Fragmentos que reciben un número de identificación.
3. **Cada token se convierte en un embedding.** Una lista de números que captura su significado y su relación con otros fragmentos.
4. **El modelo trabaja con esos números.** Solo al final los convierte de nuevo en texto para que tú lo leas.

Los tokens son la forma de **trocear** el lenguaje. Los embeddings son la forma de **darle significado** a cada trozo. Una sin la otra no alcanza.

## Cómo usar esto con criterio

- **Sé conciso cuando importa.** Si pagas por uso o tienes límites de longitud, eliminar texto innecesario ahorra recursos.
- **No esperes precisión en tareas de letras o conteos.** Para contar caracteres o palabras con exactitud, usa una herramienta pensada para ello.
- **Si buscas información en muchos documentos, pregunta si el sistema usa búsqueda semántica.** Suele dar mejores resultados que la búsqueda por palabras exactas.
- **Recuerda que "cercano en significado" no es "correcto".** Un documento puede parecer muy relevante y no responder a tu pregunta. Revisa siempre lo que el sistema te muestra.

> ### 💡 Idea clave
>
> Una máquina no lee palabras: lee números. Los **tokens** trocean el texto en fragmentos manejables y los **embeddings** convierten cada fragmento en una lista de números que representa su significado, de modo que lo parecido queda cerca. Gracias a ello, la IA puede buscar y relacionar por significado, no solo por coincidencia exacta de palabras.

## Puente hacia el capítulo 5

Ya sabes cómo se prepara el lenguaje para que una máquina lo procese. Pero queda una pregunta: ¿cómo usa un modelo esos números para decidir qué texto escribir a continuación? Para responderla, en el próximo capítulo conocerás la arquitectura que hizo posibles los modelos de lenguaje actuales, el llamado Transformer.

## Datos concretos para verificar

1. **Equivalencia aproximada entre tokens y palabras** ("un token equivale aproximadamente a una palabra o menos"): marcada con \[VERIFICAR\]. Conviene comprobarla con la herramienta de conteo de tokens del modelo que uses.
2. **Mayor consumo de tokens en español que en inglés**: afirmación general marcada con \[VERIFICAR\]. Su magnitud varía según el modelo y el tokenizador.
3. **Los servicios de IA suelen medir y cobrar el uso en tokens**: afirmación general; verifica la política del proveedor que utilices.
4. **Los embeddings se representan con cientos o miles de dimensiones**: afirmación general, sin cifra exacta.
5. **Que los modelos suelen fallar al contar letras por trabajar con fragmentos**: explicación general; puedes comprobarlo probando con distintos modelos.
6. **Los ejemplos de "casa" como un solo token y "electroencefalograma" dividido en varios**: son ilustrativos. El corte real depende de cada tokenizador; verifica con una herramienta si los citas como hecho.
7. **Todos los ejemplos del analista, los documentos internos y la búsqueda de reembolsos** son escenarios inventados con fines didácticos, no casos reales.

**Nota de coherencia:** al redactar este capítulo solo tenía el índice, no el texto de los capítulos 1 a 3. Si en ellos usaste la analogía de piezas de construcción o la de un mapa, conviene sustituirla por otra. La mención al entrenamiento del capítulo 3 es breve, y "Transformer" y "ventana de contexto" no se definen aquí porque corresponden a los capítulos 5 y 7.
