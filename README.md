# Blog-Trabajo-final--Mentalidad--crecimiento
Este repositorio se realizó como trabajo final desarrollado para una materia llamada Mentalidad de Crecimiento y Comunicacion en Entornos Digitales.

Mi primer gran desafío en análisis de datos: Cuando tenemos exceso de herramientas pero limitacion en las preguntas

**Contexto**

Cuando empecé a dar mis primeros pasos en análisis de datos, mi mayor preocupación era técnica: aprender la sintaxis de SQL, entender JOIN, dominar GROUP BY, escribir subconsultas. Pasé semanas practicando ejercicios, resolviendo interrogantes desde los datos, mirando tutoriales. No lograba sentirme del todo comodo con el lenguaje pero sentia una satisfaccion enorme al resolver los inconvenientes que se me iban presentando a lo largo del camino. 

El problema apareció cuando dejé los ejercicios guiados y me enfrenté a una base de datos real, sin consigna, sin un enunciado que me dijera "calculá el promedio de X agrupado por Y". Tenía varias tablas relacionadas entre sí, con información real, y la indicación era simplemente: "analizá esto y contanos qué encontrás".

Ahí me di cuenta de que saber escribir una consulta y saber qué consulta escribir son dos habilidades completamente distintas.

El problema

Me sentí bloqueado, pero no por falta de conocimiento técnico. Sabía cómo escribir casi cualquier query que se me ocurriera. El problema era que no se me ocurría ninguna.
Abría el editor SQL, miraba el modelo de datos, y mi cabeza quedaba en blanco. Probé varias cosas para salir de ese bloqueo, y casi todas me llevaron a callejones sin salida:

Empecé a escribir SELECT * sobre cada tabla, esperando que "algo" me inspirara mirando los datos crudos.
Probé combinaciones de JOIN casi al azar, pensando que si cruzaba suficientes tablas iba a encontrar algo interesante.
Calculé promedios, conteos y sumas de columnas sin tener claro para qué servían esos números ni a quién se los iba a mostrar.


El resultado fue una pila de resultados sueltos, sin ningún hilo conductor. Tenía actividad, pero no tenía análisis. Estaba confundiendo "tocar los datos" con "entender los datos".

**Acciones**

El cambio real llegó cuando dejé de abrir el editor SQL como primer paso. En lugar de eso, empecé por una pregunta mucho más simple: ¿qué decisión o qué entendimiento se supone que tiene que salir de este análisis?

Estos fueron los pasos concretos que tomé:


Definí un objetivo de negocio antes de escribir una sola línea de código.
En vez de "explorar la base de datos", me obligué a escribir en una hoja aparte una frase del tipo: "Quiero entender si hay un grupo de clientes que compra con más frecuencia que el resto, y qué los caracteriza." Tener esa frase escrita cambió todo: de repente las tablas dejaron de ser un mapa abstracto y empezaron a ser piezas que servían (o no) para responder esa pregunta.
Tracé el camino hacia atrás, desde la pregunta hacia los datos.
Una vez que tenía el objetivo, me pregunté qué información necesitaba para responderlo (frecuencia de compra, fecha de cada transacción, identificador de cliente, monto) y solo después fui a buscar en qué tablas y columnas vivía esa información. Dejé de explorar la base de datos completa y empecé a explorar solo lo relevante para mi pregunta.
Descompuse la pregunta grande en preguntas chicas y respondibles con una query.
"¿Hay clientes que compran con más frecuencia?" no se responde con un único SELECT. La fui partiendo en pasos más chicos:

¿Cuántas compras hizo cada cliente en el período analizado?
¿Cuál es el promedio y la mediana de compras por cliente?
¿Qué clientes están muy por encima de ese promedio?
¿Esos clientes comparten alguna característica en común (categoría de producto, zona, antigüedad)?


Cada una de esas preguntas chicas sí tenía una traducción directa a SQL, con GROUP BY, funciones de agregación y algún HAVING o JOIN adicional.
Validé cada resultado antes de avanzar al siguiente paso.
Después de cada query, me detenía a revisar si el resultado tenía sentido (¿el total de compras coincide más o menos con lo que esperaría? ¿hay valores nulos o duplicados que están distorsionando el conteo?). Esto evitó que construyera análisis más complejos sobre una base que ya estaba mal desde el principio.
Documenté el razonamiento, no solo el código.
Empecé a anotar, junto a cada query, por qué la estaba escribiendo y qué esperaba encontrar. Esto fue clave para poder comunicar después el análisis: no alcanzaba con mostrar una tabla de resultados, tenía que poder explicar el "por qué" detrás de cada paso.


**Aprendizajes**


La pregunta viene antes que la herramienta. Dominar SQL no sirve de mucho si no sé qué le quiero preguntar a los datos. El cuello de botella real en mis primeras experiencias no era técnico, era de definición del problema.
Un objetivo claro funciona como filtro. Una vez que tenía la pregunta escrita, automáticamente sabía qué tablas, columnas y métricas importaban y cuáles podía ignorar. Esto redujo muchísimo la sensación de estar "perdido" frente a un modelo de datos grande.
Las preguntas grandes se resuelven con preguntas chicas. Ninguna pregunta de negocio interesante se responde con una sola consulta. Aprender a descomponer el problema en pasos intermedios, cada uno verificable, fue lo que me permitió avanzar con confianza en vez de tirar queries al azar.
Validar en cada paso ahorra tiempo después. Revisar resultados intermedios antes de seguir construyendo evitó que detectara errores recién al final, cuando ya es mucho más caro (en tiempo y en frustración) volver atrás.
El análisis no termina en el resultado, termina en la comunicación. Documentar el razonamiento detrás de cada consulta me obligó a pensar en quién iba a leer ese análisis y qué necesitaba entender, no solo qué número quería mostrar yo.


**Cierre**

Mirando hacia atrás, ese primer bloqueo no fue un problema de SQL: fue un problema de no tener todavía el hábito de pensar como analista antes de pensar como programador. Definir el objetivo antes de tocar los datos sigue siendo, hoy, el primer paso que aplico en cualquier análisis nuevo, sea simple o complejo.

Si estás empezando y te sentís bloqueado frente a una base de datos real, mi sugerencia es la misma que me hubiese gustado recibir entonces: cerrá el editor SQL un momento y escribí, en una sola frase, qué pregunta de negocio estás intentando responder. El resto del camino se vuelve mucho más claro a partir de ahí.

