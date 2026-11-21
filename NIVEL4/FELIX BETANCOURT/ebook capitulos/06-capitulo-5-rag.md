# Capítulo 5. Dar contexto a la IA: RAG y memoria de trabajo

Un modelo sabe mucho de lo que aprendió durante su entrenamiento, pero no conoce tus documentos, ni los informes internos de tu empresa, ni lo que pasó la semana pasada. Para resolver ese problema existe una técnica llamada **RAG**, por sus siglas en inglés: *Retrieval-Augmented Generation*, o generación aumentada por recuperación.

## La analogía del asistente con carpetas

Imagina a un asistente muy culto al que le haces una pregunta sobre un contrato que firmaste ayer. Él sabe cómo funcionan los contratos en general, pero no tiene ese documento en la cabeza. Lo lógico es que primero vaya a tu archivador, busque las páginas relevantes y, con esas páginas delante, te responda.

Eso es RAG. Primero se **recupera** el fragmento correcto de tus documentos, y después se **genera** la respuesta apoyándose en ese fragmento. La IA no necesita haber sido entrenada con tus archivos: le basta con tenerlos a la vista en el momento de responder.

## Cómo funciona en tres pasos

1. Los documentos se dividen en fragmentos y cada uno se convierte en embeddings, como vimos en el capítulo 2.
2. Cuando haces una pregunta, también se convierte en embeddings y el sistema busca los fragmentos más cercanos en significado.
3. Esos fragmentos se entregan al modelo, que redacta la respuesta basándose en ellos.

La calidad de la respuesta depende mucho de la búsqueda: si el fragmento correcto no aparece, el modelo tiene menos base para responder bien.

## Cuándo conviene y cuándo no

RAG es muy útil cuando necesitas respuestas sobre información privada, reciente o muy específica: manuales, catálogos, reseñas o informes propios. En cambio, para preguntas conceptuales generales ("qué es un contrato de arrendamiento"), el conocimiento del modelo suele bastar.

Algo práctico: incluso sin sistemas sofisticados, puedes imitar esta idea. Si cargas tus documentos en un proyecto de Claude y le pides que responda solo con ellos, estás aplicando la misma lógica de búsqueda y respuesta, sin programar nada.

## Una pregunta para reflexionar

Si tuvieras que darle a una IA las tres carpetas más importantes de tu trabajo o de tu vida, ¿cuáles serían? ¿Qué preguntas le harías primero?
