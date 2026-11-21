# Capítulo 2. Cómo "lee" un modelo: los tokens

*Tú lees palabras. El modelo lee piezas. Entender la diferencia te explica por qué a veces "se come" un nombre, se confunde con una cifra o te cobra más de lo esperado.*

## La idea central

Un modelo de lenguaje no lee tu texto como lo lees tú, de corrido y por palabras. Antes de procesarlo, lo corta en fragmentos pequeños llamados **tokens**: piezas de texto que pueden ser una palabra completa, un trozo de palabra, un signo de puntuación o un espacio. Todo lo que el modelo "entiende" y todo lo que "escribe" pasa por esta unidad. Por eso los tokens determinan cuánto texto cabe en una consulta, cuánto cuesta usar el modelo y dónde es más probable que se equivoque.

## Una analogía: el texto como piezas de Lego

Imagina que quieres describirle un castillo a alguien que solo entiende piezas de Lego. No puedes entregarle el castillo ya armado: tienes que desarmarlo en piezas de un catálogo limitado y pedirle que lo reconstruya.

Algunas piezas son grandes y comunes (el bloque rectangular que usas todo el tiempo). Otras son pequeñas y específicas (una ventana, una bandera). Si el castillo lleva un adorno muy raro que no existe en el catálogo, tendrás que armarlo con varias piezas pequeñas.

Con el texto pasa lo mismo. El modelo trabaja con un catálogo fijo de fragmentos. Las palabras frecuentes suelen ser una sola pieza: "contrato" o "cliente" caben, en general, en un solo token. Las palabras largas, raras o poco habituales se parten en varias piezas, y un apellido poco común, un código de producto o un término técnico muy específico pueden terminar dispersos en muchos fragmentos pequeños.

Dos consecuencias prácticas:

- **El modelo no ve letras ni palabras como tú.** Ve secuencias de tokens. Por eso le cuesta tareas que parecen triviales, como contar cuántas letras tiene una palabra o respetar un número exacto de caracteres.
- **No todas las palabras "pesan" lo mismo.** Un texto con mucha jerga, cifras, siglas o nombres propios suele consumir más tokens que uno escrito con vocabulario común.

## Qué hace el modelo con los tokens

Cuando le escribes una instrucción, ocurren tres pasos:

1. **Se trocea.** Tu texto se divide en tokens.
2. **Se procesa.** El modelo analiza esa secuencia de tokens (cómo lo hace, lo verás en los capítulos 3 y 4).
3. **Se responde token a token.** El modelo no escribe la respuesta completa de una vez: genera un token, luego el siguiente, y así sucesivamente, eligiendo en cada paso el fragmento más probable según todo lo anterior.

Este tercer punto es clave para el resto del libro. El modelo no consulta una verdad guardada en algún lugar: predice, pieza a pieza, qué fragmento tiene más sentido que venga después. Volveremos sobre esto en el capítulo 6, cuando hablemos de alucinaciones.

## Por qué te importa a ti, en la práctica

Los tokens son la unidad de medida de casi todo lo que haces con un modelo de lenguaje:

- **Capacidad.** Lo que el modelo puede leer de una sola vez se mide en tokens, no en páginas ni en palabras. Ese límite se llama **ventana de contexto** y lo trabajaremos en el capítulo 7.
- **Costo.** Muchas herramientas y servicios cobran según los tokens que envías y los que recibes. \[verificar: esquema de cobro que aplique a la herramienta que use el lector\]
- **Idioma.** Los modelos suelen representar mejor y de forma más compacta los idiomas con más presencia en sus datos de entrenamiento. El español tiende a consumir más tokens que el inglés para decir lo mismo. \[verificar: diferencia concreta según el manual\]
- **Precisión.** Cifras, fechas, códigos y nombres propios son terreno delicado, justo porque se fragmentan en piezas menos habituales.

## Ejemplo aplicado: la revisión de un contrato

Imagina que eres asistente legal en una pyme y le pides a un asistente de IA: "Resume este contrato de distribución y dime cuál es el plazo de pago".

Esto es lo que sucede por dentro:

- El contrato, con sus cláusulas, números y nombres de las partes, se convierte en una larga secuencia de tokens. Las palabras comunes ("pago", "plazo", "contrato") ocupan poco; la razón social de la contraparte, un número de cláusula o un monto con decimales se fragmentan más.
- Si el contrato es muy extenso, puede que no quepa entero en una sola consulta. Entonces el modelo trabaja con una parte y no con el documento completo, algo que no siempre te avisa de forma evidente.
- Al responder, el modelo reconstruye la cifra token a token. Si la cifra del contrato era "30 días" y aparece repartida entre una tabla, una nota al pie y un anexo, la respuesta puede salir correcta, incompleta o directamente equivocada.

Qué hacer con esto, de forma concreta:

- **Pega o adjunta el fragmento relevante**, no el documento entero, cuando sepas dónde está la información.
- **Contrasta siempre las cifras, fechas y nombres** con el documento original antes de usarlas.
- **Pídele que cite la cláusula** de donde saca cada dato, para que puedas ir directo a verificarla.

Aquí aparece por primera vez la regla que sostiene todo este libro: **la IA localiza y acelera; la validación final es humana.** El modelo te ahorra la lectura inicial, pero la cifra que va a un correo, a un informe o a una negociación la confirmas tú.

## Lo esencial en 3 líneas

1. Un **token** es la pieza de texto en la que el modelo divide lo que lees y lo que escribe: palabras, trozos de palabra o signos.
2. Todo se mide en tokens: lo que cabe en una consulta, lo que cuesta y lo que el modelo maneja bien o mal (cifras, nombres y términos raros son los más delicados).
3. El modelo responde generando un token tras otro, por eso conviene que verifiques datos exactos antes de usarlos.
