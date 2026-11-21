# Caso 1: revisar contratos sin perder el rigor

*Un contrato de veinte páginas no se lee más rápido con IA. Se lee mejor cuando sabes dónde mirar primero.*

## Idea central

La IA es un excelente asistente de localización: encuentra cláusulas, las compara con tu criterio y te marca dónde detenerte. Lo que no puede hacer es decidir si un riesgo es aceptable. Ese juicio es tuyo, o de quien firma y responde por el documento.

## El problema real: no es leer, es encontrar

Revisar un contrato rara vez consiste en entender cada línea. Consiste en responder preguntas concretas: ¿cuándo vence?, ¿se renueva solo?, ¿qué pasa si una parte incumple?, ¿quién paga qué? La respuesta suele estar repartida entre la cláusula 4, un anexo y una definición escondida en la página 2.

Piensa en un bibliotecario experto. No lee todos los libros cuando le pides uno: sabe qué estantes mirar y te trae los candidatos. Un modelo de lenguaje hace algo parecido con tus documentos, y lo hace bien cuando el trabajo se apoya en lo que vimos en los capítulos anteriores.

## Las tres piezas que ya conoces, ahora en acción

**RAG como base.** Como vimos en el capítulo 5, el modelo trabaja mejor cuando le das tus propios documentos como fuente. Aquí, el contrato es esa fuente. Pedirle «¿qué dice este contrato sobre la terminación anticipada?» es muy distinto de preguntarle en abstracto cómo suelen funcionar esas cláusulas. En el primer caso responde sobre tu texto; en el segundo, improvisa a partir de patrones generales.

**Alucinaciones como riesgo principal.** Como explicamos en el capítulo 6, el modelo puede responder con total seguridad algo que el documento no dice. En un contrato, eso significa un plazo inventado, una penalización que no existe o una cláusula atribuida a la página equivocada. Por eso, cada hallazgo debe llegar con su cita textual y su ubicación. Si no puedes comprobarlo con un vistazo al original, no cuenta como hallazgo.

**Ventana de contexto como límite práctico.** Como vimos en el capítulo 7, el modelo solo «ve» una cantidad limitada de texto a la vez. Un contrato largo con anexos puede no caber completo, o caber y recibir menos atención en la parte central. La solución es dividir el trabajo por secciones o por preguntas, en lugar de pegar todo y pedir «revísalo».

## Ejemplo aplicado: la asistente legal de una distribuidora

Laura trabaja en una distribuidora de productos de limpieza. Cada trimestre le llegan contratos de proveedores que debe revisar antes de pasarlos a firma. Antes, leía cada uno de principio a fin buscando siempre lo mismo.

Ahora trabaja en tres pasos.

**Paso 1: Extraer.** Sube el contrato y pide una tabla con datos concretos: partes, fecha de inicio, duración, renovación, plazos de pago, penalizaciones y causales de terminación. Exige que cada fila incluya la frase exacta del contrato y el número de cláusula.

**Paso 2: Contrastar.** Le entrega al modelo su lista interna de criterios, por ejemplo: «no aceptamos renovación automática sin aviso previo» o «los pagos deben ser a 30 días o más». Le pide que marque qué cláusulas se alejan de esos criterios, citando el texto.

**Paso 3: Verificar.** Laura abre el contrato y comprueba cada cita señalada. Descubre que una de ellas estaba parafraseada de forma incorrecta: el modelo había «resumido» un plazo de 60 días como 30. Lo corrige, y recién entonces redacta sus observaciones para el abogado.

El resultado no es que Laura haya dejado de revisar. Es que dejó de buscar y pasó a verificar, que es una tarea más corta y más enfocada. La IA localizó y aceleró; la validación final fue humana.

## Instrucciones que ayudan a no perder rigor

Algunas pautas sencillas reducen el riesgo de error:

- **Pide siempre cita textual y ubicación.** «Indica la cláusula y copia la frase exacta.»
- **Permite el «no consta».** Añade: «Si el contrato no menciona el tema, responde "no consta" en lugar de suponer.»
- **Haz preguntas acotadas.** Una pregunta por cláusula funciona mejor que «dime los riesgos».
- **Separa extraer de interpretar.** Primero pide qué dice el texto; después, si lo necesitas, qué podría implicar.
- **Contrasta en dos pasadas.** Repite la pregunta de otra forma y compara. Si las respuestas difieren, revisa a mano.

## Qué no debes delegar

Hay decisiones que la IA no debería tomar por ti, por buena que parezca su respuesta:

- Si una cláusula es aceptable para tu empresa.
- Cómo se interpreta una norma o jurisprudencia aplicable \[verificar si el capítulo debe incluir alguna advertencia específica del manual\].
- Qué se negocia y qué se concede.
- La conclusión final sobre si se firma o no.

Además, conviene revisar la política de confidencialidad de la herramienta antes de subir contratos reales. Un documento con datos de clientes o condiciones comerciales no debería entrar en cualquier servicio sin saber qué se hace con él \[verificar si el manual trata este punto\].

## Lo esencial en 3 líneas

1. Usa la IA para localizar y comparar cláusulas contra tus criterios, siempre con cita textual y ubicación.
2. Toda respuesta se comprueba contra el original: el modelo puede alucinar plazos, importes o cláusulas.
3. La IA localiza y acelera; la validación final es humana.

## Nota para el autor

**Extensión:** aprox. 1.000 palabras, en el rango de 3 páginas. Si prefieres acercarte a las 1.300, puedo ampliar el ejemplo de Laura.

**(a) Conceptos nuevos definidos:** ninguno nuevo. El capítulo reutiliza RAG, alucinación y ventana de contexto sin volver a explicarlos, con remisiones a los capítulos 5, 6 y 7. Introduce como práctica (no como término técnico) «extraer, contrastar, verificar» y la instrucción «no consta».

**(b) Puntos a verificar:**

- No he podido abrir el manual «Nivel 4 — NLP y Gestión Documental» en esta sesión (la herramienta falló), así que el capítulo se apoya solo en los conceptos de capítulos anteriores y en ejemplos ilustrativos, sin cifras ni citas externas. Contrasta el flujo de tres pasos y las pautas con lo que diga el manual sobre gestión documental.
- Laura y la distribuidora son un caso ficticio; si lo prefieres, lo marco expresamente como ejemplo ilustrativo.
- Los dos «\[verificar\]» del texto: advertencia sobre interpretación jurídica y tratamiento de la confidencialidad.
- Comprueba que las pautas coinciden con lo que ya recomendaste en el capítulo 6 (alucinaciones) y en el 7 (dividir textos largos), que no puedo releer desde aquí.

**(c) Posibles solapamientos:**

- Capítulo 6: la recomendación de pedir citas y verificar puede repetir las pautas anti-alucinación. Aquí las traté como aplicación, pero conviene revisar que no duplique frases.
- Capítulo 7: la idea de dividir el contrato por secciones se parece a lo que allí se explica.
- Capítulo 10 (resumir contenido largo): comparte el problema de documentos extensos; ahí evitaré repetir el paso de «extraer por partes».
