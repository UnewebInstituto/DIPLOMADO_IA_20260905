# Capítulo 3. Redes neuronales y aprendizaje profundo

*IA sin misterio: conceptos clave de inteligencia artificial para profesionales no técnicos*

Cuando le pides a una aplicación que reconozca una cara en una foto o transcriba una nota de voz, ocurre algo que parece magia. Nadie le escribió reglas del tipo "si hay dos ojos y una nariz, es una cara". Aun así, funciona. Detrás de muchas de estas tareas hay una misma pieza: la red neuronal. En este capítulo la abrimos para ver qué contiene.

## La idea básica: una neurona artificial

Una red neuronal es un programa inspirado, de forma muy libre, en el cerebro. No funciona como un cerebro, y conviene no tomar la metáfora al pie de la letra. Es un sistema matemático formado por muchas unidades sencillas llamadas **neuronas artificiales**.

Cada neurona hace tres cosas:

1. **Recibe números.** Pueden ser los píxeles de una imagen o las salidas de otras neuronas.
2. **Los pondera.** Multiplica cada número por un **peso**, que indica cuánta importancia le da a esa entrada.
3. **Decide qué transmite.** Suma el resultado y lo pasa por una regla simple, llamada **función de activación**, que determina cuánta señal envía a la siguiente neurona.

**Un ejemplo cotidiano.** Imagina que decides si salir a correr. Consideras tres factores: si llueve, si dormiste bien y si tienes tiempo. Para ti, la lluvia pesa mucho, el sueño pesa algo y el tiempo pesa bastante. Combinas todo mentalmente y decides. Una neurona artificial hace lo mismo con números: combina entradas según su importancia y emite una señal.

Los pesos son como las perillas de una mesa de mezclas de sonido. Cada perilla sube o baja el volumen de una entrada. El resultado final depende de cómo estén colocadas todas.

## De una neurona a una red

Una sola neurona sirve para poco. La potencia aparece al conectar muchas, organizadas en **capas**:

- **Capa de entrada:** recibe los datos en bruto, como los píxeles de una foto.
- **Capas ocultas:** procesan la información paso a paso. Se llaman "ocultas" porque no están ni en la entrada ni en la salida, no porque guarden secretos.
- **Capa de salida:** entrega el resultado, por ejemplo "gato" o "perro".

La información viaja de capa en capa. Cada neurona recibe señales de la capa anterior y envía la suya a la siguiente.

## Cómo aprende una red

Al principio, los pesos de una red son casi aleatorios, y por eso sus respuestas son pésimas. Lo que la mejora es el **entrenamiento**, que sigue un ciclo:

1. Se le muestra un ejemplo, por ejemplo la foto de un gato.
2. La red da una respuesta, que al inicio suele ser incorrecta.
3. Se mide el **error**: la distancia entre lo que respondió y la respuesta correcta.
4. Se ajustan los pesos, solo un poco, en la dirección que reduce ese error. Este procedimiento se llama **retropropagación** (el error "se propaga hacia atrás" por la red para saber qué perillas mover).
5. Se repite con muchísimos ejemplos.

Como vimos en el capítulo 2, las máquinas aprenden a partir de datos y no de reglas escritas a mano. Las redes neuronales son una forma concreta de hacerlo: el "aprendizaje" consiste en afinar millones de perillas hasta que las respuestas mejoran.

**Un ejemplo cotidiano.** Piensa en cómo aprende un niño a distinguir perros de gatos. Nadie le da una definición. Le señalan animales, él adivina, le corrigen, y poco a poco ajusta su criterio. La red hace algo parecido, con la diferencia de que necesita muchos más ejemplos y no tiene ninguna comprensión del mundo detrás.

## ¿Qué es el aprendizaje profundo?

El **aprendizaje profundo** (*deep learning*) es el entrenamiento de redes neuronales con **muchas capas ocultas**. "Profundo" se refiere a esa profundidad de capas.

¿Por qué importa tener varias? Porque cada capa puede detectar patrones más complejos a partir de lo que detectó la anterior. En una red que reconoce imágenes, ocurre algo así:

- Las primeras capas detectan elementos simples: bordes y manchas de color.
- Las intermedias combinan esos elementos en formas: círculos, esquinas, texturas.
- Las últimas combinan las formas en conceptos: un ojo, una oreja, un rostro.

Es como leer: primero se reconocen letras, luego palabras y luego ideas. Nadie le indica a la red qué buscar en cada capa. Esa organización surge sola durante el entrenamiento.

## Parámetros: el tamaño de una red

Cada peso de la red, junto con otros valores de ajuste, forma parte de lo que se llama **parámetros**. Cuando oigas que un modelo tiene "miles de millones de parámetros", se refiere a la cantidad de perillas que se ajustaron durante su entrenamiento. Más parámetros dan más capacidad para captar patrones, pero no garantizan por sí solos mejores resultados. Importan también la calidad de los datos y la forma de entrenar. No incluyo cifras de modelos concretos: cambian rápido y conviene consultar la fuente oficial de cada uno.

## Lo que una red no es

Estas ideas te ayudarán a usar la IA con criterio:

- **No razona como una persona.** Detecta patrones estadísticos en los datos con los que se entrenó.
- **Depende de sus datos.** Si los ejemplos son escasos, sesgados o de mala calidad, la red heredará esos defectos.
- **Es difícil de explicar.** Con tantas perillas, ni sus creadores pueden señalar con precisión por qué dio una respuesta concreta. A esto se le suele llamar "caja negra".
- **Puede fallar con seguridad aparente.** Una red entrega una respuesta aunque se enfrente a algo muy distinto de lo que vio al entrenarse.

Más adelante veremos cómo estas limitaciones se manifiestan en los modelos de lenguaje, empezando por cómo "leen" el texto en el capítulo 4.

> **Idea clave** Una red neuronal es un conjunto de neuronas artificiales organizadas en capas, cuyos pesos se ajustan con ejemplos hasta que sus respuestas mejoran. El aprendizaje profundo usa muchas capas para detectar patrones cada vez más complejos.

## Para reflexionar

1. Piensa en una tarea repetitiva de tu trabajo en la que un humano reconoce patrones sin poder explicar las reglas exactas (clasificar correos, detectar errores en un informe, valorar comentarios de clientes). ¿Qué ejemplos tendrías que reunir para "enseñarle" esa tarea a una red?
2. Si una herramienta basada en redes neuronales te da una respuesta que no puedes explicar, ¿en qué situaciones de tu trabajo sería aceptable confiar en ella y en cuáles no?
3. ¿Qué podría pasar si los datos con los que se entrenó una herramienta que usas no representan bien a tu público o tu sector?
