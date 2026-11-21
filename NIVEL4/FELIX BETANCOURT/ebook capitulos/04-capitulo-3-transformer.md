# Capítulo 3. La arquitectura Transformer: la idea que cambió todo

Si los embeddings son el mapa de los significados, el **Transformer** es la forma en que el modelo decide qué parte del mapa importa en cada momento. Fue presentado en 2017 y hoy está detrás de casi todos los asistentes de lenguaje.

## La atención: subrayar lo que se relaciona

Piensa en cómo lees una frase larga: "El cliente llamó al proveedor porque **su** pedido llegó dañado". ¿A quién se refiere "su"? Tu cerebro lo resuelve al mirar el resto de la frase y decidir qué palabras se relacionan entre sí.

Eso es, en esencia, la **atención**. Cada token mira a los demás y decide cuánto peso darles para entender el conjunto. En el ejemplo anterior, "su" presta más atención a "cliente" o a "proveedor" según el contexto. Es como si cada palabra tuviera un marcador de subrayado que se ajusta en tiempo real.

## Por qué esto cambió todo

Antes, muchos sistemas leían el texto de forma secuencial y tendían a olvidar lo que había al principio de un párrafo largo. La atención permite que el modelo relacione una idea de una punta del texto con otra idea lejana, sin depender de que la memoria "aguante" el recorrido completo.

Esto explica por qué los modelos actuales pueden mantener coherencia en conversaciones y documentos extensos, detectar que una definición del principio de un informe contradice una cifra del final, o seguir el hilo de una instrucción que dimos varios mensajes atrás.

## Una consecuencia práctica

Hay una cara menos luminosa. Cuanto más ambiguo o desordenado está un texto, más se apoya el modelo en probabilidades generales del lenguaje para decidir a qué se refiere cada cosa. Por eso, escribir instrucciones claras, con referencias explícitas ("en la sección de costos", "el cliente del pedido 45"), reduce el margen de error.

## Una pregunta para reflexionar

La próxima vez que leas un texto largo, intenta notar qué palabras estás relacionando sin darte cuenta. ¿Qué pasaría si una de esas relaciones fuera equivocada?
