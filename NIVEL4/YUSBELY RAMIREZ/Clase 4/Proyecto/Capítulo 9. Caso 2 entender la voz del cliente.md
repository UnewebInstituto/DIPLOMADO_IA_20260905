# Capítulo 9. Caso 2: entender la voz del cliente

*Tus clientes ya te están diciendo qué falla, qué les gusta y qué los hace irse. El problema es que lo dicen en miles de mensajes que nadie tiene tiempo de leer.*

## Idea central

La voz del cliente son todos los textos libres en los que la gente opina sobre tu producto o servicio: reseñas, encuestas abiertas, correos de soporte, mensajes directos, comentarios en redes. Un modelo de lenguaje puede leer ese volumen, agruparlo por temas y devolverte un mapa de lo que se repite. Lo que ese mapa significa para el negocio, y qué hacer con él, lo decides tú.

## El problema: leer 2.000 comentarios sin perder el hilo

Piensa en una pastelería con tienda en línea. Cada semana entran reseñas, mensajes de WhatsApp, correos y comentarios en Instagram. Alguien intenta leerlos todos y a la décima reseña ya no recuerda qué dijo la primera. Termina quedándose con lo más reciente, lo más ruidoso o lo que más le molestó, y eso no es lo más frecuente ni lo más importante.

Una analogía sirve para verlo. Es como pedirle a una persona que escuche una hora de conversaciones en un mercado lleno de gente. Sin ayuda, retiene unas pocas frases llamativas. Con un asistente que va anotando de qué habla cada grupo (precios, retrasos, sabor, atención), al final tiene un panorama. El modelo hace ese trabajo de anotar y agrupar. Tú decides qué hacer con el panorama.

## Cómo lo hace el modelo

Aquí se reúnen varias ideas que ya conoces, sin necesidad de explicarlas de nuevo.

**Agrupa por significado, no por palabras.** Como vimos en el capítulo 3, los embeddings convierten el significado de un texto en números, y los textos que dicen cosas parecidas quedan cerca. Por eso "llegó tarde", "tardaron una semana" y "el repartidor nunca apareció" caen en el mismo grupo aunque no compartan ninguna palabra. Una búsqueda por palabra clave se perdería dos de los tres.

**Etiqueta y clasifica.** Una vez agrupados, el modelo puede asignar a cada comentario un tema (entrega, precio, calidad del producto) y una valoración (positiva, negativa, mixta). Esto se conoce como análisis de sentimiento: clasificar el tono de un texto. Lo que cuenta aquí es la cantidad de comentarios que caen en cada tema.

**Trabaja por lotes.** Como vimos en el capítulo 7, la ventana de contexto limita cuánto texto cabe en una sola consulta. Dos mil comentarios no caben de una vez. Por eso el flujo habitual es dividirlos en lotes, pedir un análisis de cada uno y luego consolidar los resultados. Si le pasas los comentarios en bloques sin un criterio fijo de etiquetas, cada lote te devolverá categorías con nombres distintos y no podrás compararlos.

## Ejemplo aplicado: el informe mensual de la pastelería

Imagina que eres responsable de atención al cliente y tienes que presentar el informe mensual. Este es un flujo razonable:

1. **Reúne y limpia.** Exporta los comentarios a una sola hoja, una fila por comentario, con fecha y canal. Quita duplicados y mensajes que no aportan nada.
2. **Define tus etiquetas antes de empezar.** Por ejemplo: entrega, precio, sabor y calidad, atención, empaque, otros. Escríbelas en la instrucción para que el modelo use siempre las mismas.
3. **Pide la clasificación por lotes.** Para cada comentario, que devuelva el tema, el tono y una frase breve que justifique la etiqueta.
4. **Consolida.** Pídele un resumen con los temas ordenados por frecuencia, y para cada uno, dos o tres ejemplos textuales tomados de los comentarios.
5. **Revisa una muestra.** Elige al azar unos cuantos comentarios y comprueba a mano si la etiqueta es correcta.

Un resultado típico sería "el tema más repetido es la entrega tardía en pedidos de fin de semana, con tono negativo". Es una pista útil, pero todavía no es una conclusión. ¿Falla el transporte o es un problema de preparación? ¿Pasa con todos los productos? El modelo no puede saberlo desde los comentarios. Esa pregunta es tuya, y la respondes con tus datos de operación.

## Dónde mirar con lupa

Este caso se apoya en la regla que recorre todo el libro: **la IA localiza y acelera; la validación final es humana.** Hay tres puntos concretos donde conviene aplicarla.

- **Alucinaciones en los números.** Como vimos en el capítulo 6, un modelo puede responder con total seguridad algo que no es cierto. Si le pides "¿qué porcentaje de clientes se queja de la entrega?", puede darte una cifra redondeada y convincente que no sale de contar nada. Cuenta tú las etiquetas en la hoja, o pide que te devuelva la clasificación fila por fila para que los totales los calcule una fórmula.
- **Ironía, sarcasmo y contexto local.** "Excelente, otra vez tarde" es una queja, aunque la palabra "excelente" sugiera lo contrario. Los modelos fallan a veces con el sarcasmo y con expresiones regionales. Revisa especialmente los comentarios clasificados como positivos que tengan algo raro.
- **Citas inventadas o ajustadas.** Si el informe incluye frases de clientes, comprueba que existan tal cual en tus datos. Un modelo puede resumir una frase y presentarla entre comillas como si fuera literal.

Hay un asunto más que no es técnico: los comentarios pueden contener nombres, teléfonos o datos personales. Antes de subirlos a cualquier herramienta, revisa las reglas de tu empresa sobre qué información puede salir de tus sistemas. \[verificar si el manual trata la privacidad de datos en este contexto\]

## Lo esencial en 3 líneas

- El modelo agrupa y etiqueta miles de comentarios por significado, y te devuelve un mapa de temas que sería imposible armar leyendo a mano.
- Trabaja por lotes con etiquetas fijas, y verifica los conteos, las citas y los casos de sarcasmo, porque ahí es donde más se equivoca.
- El mapa te dice qué se repite; por qué ocurre y qué decisión tomar siguen siendo trabajo tuyo.
