---
title: "03 · Kant y lo sintético a priori"
layout: default
nav_order: 3
permalink: /objetos/kant-sintetico-a-priori/
parent: "01 · ¿De qué hablan las matemáticas?"
---
# 03 · Kant y lo sintético a priori: por qué 7 + 5 = 12 no es obvio

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** las clases 01 y 02 de este módulo.

**Herramientas:** papel, lápiz y una pelota o una naranja; Python recomendado.

## Cómo leer esta clase

Platón explicó la certeza de las matemáticas con objetos fuera del mundo; Aristóteles, con aspectos de las cosas separados por el pensamiento. Más de dos mil años después, Immanuel Kant propuso una tercera vía, la más influyente de la época moderna: la certeza de las matemáticas viene de la estructura de nuestra propia manera de percibir. El espacio y el tiempo no son cosas que encontramos en el mundo, sino formas que nuestra sensibilidad impone a todo lo que percibe, y las matemáticas estudian esas formas. Por eso sus verdades son necesarias y universales, y al mismo tiempo nos dicen algo nuevo.

Las secciones 1 a 7 presentan la pregunta de Kant, sus dos distinciones fundamentales, la tesis de que los juicios matemáticos son sintéticos a priori y la doctrina de la intuición pura. Haz a mano las cuentas de la sección 5 antes de correr el código. La sección 8 es la lectura: los apartados IV y V de la introducción a la *Crítica de la razón pura*, traducidos del alemán. Las secciones 9 a 12 discuten la objeción más seria contra Kant, las geometrías no euclidianas; la respuesta de Frege, que defendió que la aritmética es analítica; y lo que queda hoy de la tesis kantiana. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Distinguir los juicios a priori de los a posteriori, y los analíticos de los sintéticos.
- Explicar por qué Kant sostiene que 7 + 5 = 12 es sintético y no analítico.
- Exponer la doctrina de la intuición pura del espacio y del tiempo y su papel en la explicación de las matemáticas.
- Reconstruir el argumento sobre la recta como el camino más corto entre dos puntos.
- Distinguir con un programa entre sumar contando unidades y sumar con un algoritmo de cifras, y relacionarlo con la idea kantiana de construcción.
- Comprobar con un programa que en una esfera la geometría de Euclides falla, y explicar por qué eso es un problema para Kant.
- Leer el texto de Kant y reconocer en él las definiciones, el ejemplo de 7 + 5 y la pregunta por la "incógnita X".
- Situar la posición de Kant frente a Platón, Aristóteles, Mill y Frege.

## 1. La pregunta de Kant

Immanuel Kant (1724–1804) pasó toda su vida en Königsberg, una ciudad del Báltico que hoy es Kaliningrado, en Rusia. Durante sus primeras décadas como profesor escribió sobre física, astronomía y metafísica; en 1781, a los cincuenta y siete años, publicó la *Crítica de la razón pura*, el libro que cambió la filosofía moderna. Seis años después sacó una segunda edición muy revisada, de 1787, que es la que se lee en esta clase.

La *Crítica* parte de una pregunta que, según Kant, ningún filósofo había planteado con claridad: ¿cómo son posibles los juicios sintéticos a priori? Para entenderla hacen falta dos distinciones, pero el sentido de la pregunta se puede adelantar con un ejemplo. Sabemos que 7 + 5 = 12. Lo sabemos con certeza absoluta y sin necesidad de comprobarlo con piedras o monedas: ninguna experiencia podría refutarlo. Al mismo tiempo, el resultado no está contenido de manera evidente en la pregunta: hace falta hacer algo, contar o calcular, para llegar al 12. ¿Cómo es posible un conocimiento que es a la vez independiente de la experiencia y que, sin embargo, nos dice algo nuevo?

La respuesta de Kant a esa pregunta en el caso de las matemáticas es la de esta clase. Pero Kant la hizo también para la física y para la metafísica, y de su respuesta dependía si la metafísica podía ser una ciencia. Las matemáticas eran para él el ejemplo seguro, el caso en que el conocimiento sintético a priori existe sin duda, y del que se podía aprender cómo funciona.

## 2. Dos distinciones

**A priori y a posteriori.** Un conocimiento es **a priori** si es independiente de la experiencia, y **a posteriori** o empírico si depende de ella. Que el agua hierve a 100 grados a nivel del mar es a posteriori: lo sabemos porque se ha observado. Que todo triángulo tiene tres ángulos es a priori: no hace falta revisar triángulos para saberlo. Kant da dos señales del conocimiento a priori: la **necesidad**, porque la experiencia enseña lo que es, no lo que tiene que ser, y la **universalidad estricta**, porque la experiencia solo cubre los casos observados.

**Analítico y sintético.** Esta distinción no es sobre cómo sabemos algo, sino sobre la forma de los juicios. Un juicio de la forma "A es B" es **analítico** si el predicado B ya está contenido en el concepto del sujeto A, aunque sea de manera oculta, y **sintético** si B agrega algo que no estaba en A. "Todos los cuerpos son extensos" es analítico, porque ser extenso, ocupar espacio, es parte de lo que pensamos al pensar "cuerpo". "Todos los cuerpos son pesados" es sintético, porque el peso no forma parte del concepto de cuerpo: podemos pensar un cuerpo sin pensarlo pesado. Kant llama a los primeros juicios **explicativos**, porque solo aclaran lo que ya pensábamos, y a los segundos juicios **extensivos**, porque amplían nuestro conocimiento.

Combinando las dos distinciones salen cuatro casillas, y Kant se pregunta cuáles están ocupadas.

- **Analítico a priori.** Ocupada sin problema: si el predicado está en el concepto, basta analizar el concepto, y no hace falta experiencia. "Todo soltero es no casado".
- **Sintético a posteriori.** Ocupada sin problema: la experiencia agrega lo que el concepto no contenía. "Todos los cuerpos son pesados".
- **Analítico a posteriori.** Vacía: sería absurdo consultar la experiencia para saber lo que ya está en el concepto.
- **Sintético a priori.** El problema: un juicio que amplía el conocimiento sin apoyarse en la experiencia. ¿En qué se apoya, entonces? Kant lo llama la "incógnita X".

## 3. La tesis: los juicios matemáticos son sintéticos a priori

Antes de Kant, la opinión más común, la de Leibniz y sus seguidores, era que las verdades matemáticas son analíticas: se siguen de las definiciones por el principio de contradicción. Hume, por su parte, las había puesto entre las "relaciones de ideas", que tampoco dicen nada sobre el mundo. La tesis de Kant, que la lectura defiende, es que esto es un error. Los juicios matemáticos son a priori, porque son necesarios, pero son sintéticos, porque amplían el conocimiento.

El argumento para la aritmética es el de 7 + 5 = 12. El concepto de "la suma de 7 y 5" contiene la idea de juntar esos dos números en uno solo, pero no contiene cuál es ese número. Por mucho que analices el concepto, dice Kant, no encontrarás en él el 12. Para encontrarlo tienes que salir del concepto y hacer algo: tomar el 7 y agregarle una por una las unidades del 5, ayudándote de los dedos o de puntos dibujados. El 12 aparece al final de esa construcción, no dentro del concepto inicial.

El argumento para la geometría es el de la recta. "La línea recta es la más corta entre dos puntos" es sintético, porque el concepto de recto es una cualidad, una forma, y no contiene nada sobre tamaños. "Más corto" es un concepto de magnitud, y se agrega desde fuera. Para ver que la recta es la más corta hay que imaginar líneas, compararlas, construirlas.

En los dos casos la incógnita X es la misma: la **intuición**. No la intuición en el sentido de corazonada, sino en el sentido técnico de Kant: la representación inmediata de un objeto singular, como la que tenemos cuando vemos algo o lo imaginamos. Los conceptos son generales; las intuiciones son de individuos. Las matemáticas, según Kant, son conocimiento por construcción de conceptos en la intuición.

## 4. La intuición pura: el espacio y el tiempo

Queda una pregunta. Si las matemáticas se apoyan en la intuición, ¿cómo pueden ser a priori? Las intuiciones de cosas concretas, como esta mesa o esta manzana, nos llegan por los sentidos y son a posteriori.

La respuesta de Kant, que desarrolla en la primera parte de la *Crítica*, la "Estética trascendental", es que hay intuiciones **puras**, que no vienen de la experiencia sino que la hacen posible: el **espacio** y el **tiempo**. El espacio no es una propiedad de las cosas que percibimos, sino la forma en que nuestra sensibilidad ordena todo lo que percibe fuera de nosotros. El tiempo es la forma en que ordena todo lo que ocurre, dentro y fuera. No podemos representarnos un objeto sin espacio, pero sí un espacio vacío de objetos; no podemos representarnos un suceso fuera del tiempo. Por eso, dice Kant, espacio y tiempo no se sacan de la experiencia: están ahí antes, como condición de ella.

Con esto la explicación queda completa. La geometría estudia la forma del espacio, construyendo figuras en la intuición pura del espacio. La aritmética se apoya en la intuición pura del tiempo, porque contar es agregar unidades una después de otra. Como esas intuiciones son formas de nuestra propia sensibilidad, todo lo que podamos percibir tendrá que ajustarse a ellas, y por eso las matemáticas valen con necesidad para toda experiencia posible. Pero solo para la experiencia posible: de las cosas tal como son en sí mismas, independientemente de nosotros, las matemáticas no dicen nada.

Es una solución ingeniosa al problema de la clase 01. Platón necesitaba un contacto con un mundo separado; Kant pone el origen de las matemáticas en nosotros, en la forma de nuestra mente, y con eso explica a la vez la necesidad, porque no podemos percibir de otra manera, y la aplicabilidad, porque todo lo que percibimos lleva esa forma. El precio es que las matemáticas dejan de hablar de la realidad última y pasan a hablar de la realidad tal como se nos aparece.

## 5. Ejemplo a mano

Haz la suma de Kant como él la describe. Escribe 7. Extiende los cinco dedos de una mano y, por cada uno, avanza un número: 8, 9, 10, 11, 12. Tardaste cinco pasos, y el 12 apareció al final, no antes. Ahora intenta lo mismo con 7834 + 5678. Contar de uno en uno te tomaría 5678 pasos, y nadie lo hace así. Usas el algoritmo escolar: sumas las unidades, 4 + 8 = 12, escribes 2 y llevas 1; luego las decenas, 3 + 7 + 1 = 11, escribes 1 y llevas 1; luego las centenas, 8 + 6 + 1 = 15, escribes 5 y llevas 1; luego los millares, 7 + 5 + 1 = 13. El resultado es 13512, en cuatro pasos.

Kant dice que con números grandes se ve más claro que la suma es sintética. El ejemplo lo confirma de una manera que él no previó: con números grandes ni siquiera contamos, sino que manipulamos cifras siguiendo reglas. Esa manipulación sigue siendo una construcción, pero ya no en el espacio de los dedos sino en el de los signos escritos. Kant tenía un nombre para esto: la construcción simbólica del álgebra, que opone a la construcción ostensiva de la geometría.

Por último, toma una pelota o una naranja. Marca el polo norte y dos puntos en el ecuador separados un cuarto de vuelta. Une los tres puntos con arcos que sean "lo más rectos posible" sobre la superficie, es decir, arcos de círculos máximos: dos meridianos y un cuarto de ecuador. Mide los ángulos: en cada vértice, los dos lados se cortan en ángulo recto. Los tres ángulos suman 270 grados, no 180. Guarda esta observación para la sección 9.

## 6. Ejemplo en Python sin dependencias

El programa pone a prueba las dos tesis del argumento de la aritmética. Primero modela la distinción entre analítico y sintético como pertenencia de un predicado a la lista de notas de un concepto. Después hace la suma de dos maneras, contando unidades como con los dedos y aplicando el algoritmo de cifras, y cuenta los pasos de cada una.

```python
# Kant: ¿está el 12 "dentro" del concepto de 7 + 5?
# 1. Juicios analíticos como pertenencia a una lista de notas del concepto
conceptos = {
    "cuerpo": {"extenso", "impenetrable", "con figura"},
    "soltero": {"hombre", "no casado"},
    "suma de 7 y 5": {"número", "unión de 7 y 5"},
}
def analitico(sujeto, predicado):
    return predicado in conceptos[sujeto]

print(analitico("cuerpo", "extenso"), analitico("cuerpo", "pesado"))
print(analitico("soltero", "no casado"), analitico("suma de 7 y 5", "igual a 12"))

# 2. La intuición de Kant: agregar a 7 las unidades de 5 una por una, como con los dedos
def sumar_con_dedos(a, b):
    total, pasos = a, 0
    for _ in range(b):          # cada vuelta es un dedo
        total += 1
        pasos += 1
    return total, pasos

print(sumar_con_dedos(7, 5))
print(sumar_con_dedos(7834, 5678))

# 3. Con números grandes nadie cuenta de uno en uno: se construye con cifras y acarreos
def sumar_por_cifras(a, b):
    x, y = str(a)[::-1], str(b)[::-1]
    resultado, acarreo, pasos = [], 0, 0
    for i in range(max(len(x), len(y))):
        s = int(x[i] if i < len(x) else 0) + int(y[i] if i < len(y) else 0) + acarreo
        resultado.append(str(s % 10))
        acarreo = s // 10
        pasos += 1
    if acarreo:
        resultado.append(str(acarreo))
    return int("".join(reversed(resultado))), pasos

print(sumar_por_cifras(7, 5), sumar_por_cifras(7834, 5678))
print(sumar_por_cifras(10 ** 30 + 7, 5)[1], "pasos para sumar 5 a un número de 31 cifras")

# Salida:
# True False
# True False
# (12, 5)
# (13512, 5678)
# (12, 1) (13512, 4)
# 31 pasos para sumar 5 a un número de 31 cifras
```

La primera parte hace explícita la definición de Kant. "Cuerpo es extenso" es analítico porque "extenso" está en la lista de notas del concepto; "cuerpo es pesado" no, porque no está. Y "la suma de 7 y 5 es igual a 12" tampoco, porque la lista de notas del concepto de la suma no incluye el resultado: hay que calcularlo. Por supuesto, el modelo es demasiado simple: todo depende de qué notas pongas en cada concepto, y la sección 10 muestra que Frege discutió justamente eso.

La segunda y la tercera parte muestran que la construcción puede hacerse de maneras muy distintas. Contar con los dedos cuesta tantos pasos como el segundo sumando; el algoritmo de cifras cuesta tantos pasos como cifras tiene el número más largo. Para sumar 5 a un número de 31 cifras, el algoritmo da 31 pasos, aunque solo cambie la última cifra, porque revisa todas las posiciones. Las dos maneras llegan al mismo resultado, y las dos son, en el lenguaje de Kant, construcciones: no basta con mirar los conceptos, hay que hacer algo.

## 7. Por qué importa para programar

La pregunta de Kant tiene una versión informática muy concreta: ¿un cálculo produce información nueva?

En un sentido, no. El resultado de `7 + 5` está completamente determinado por el programa y sus datos, y cualquier otra computadora que ejecute el mismo programa llegará al mismo resultado. En ese sentido, el resultado ya estaba "contenido" en la entrada, como el predicado de un juicio analítico está contenido en el sujeto.

En otro sentido, sí. Saber que un programa calculará un resultado no es saber el resultado. Hace falta ejecutarlo, y la ejecución cuesta tiempo. Toda la teoría de la complejidad computacional, que mide cuántos pasos necesita un problema, puede leerse como una defensa moderna de la intuición de Kant: el número de pasos de la sección 6 es una medida de cuánto hay que "salir del concepto" para llegar al resultado. Hay problemas, como factorizar números grandes, en los que la respuesta está determinada por la pregunta y sin embargo nadie sabe encontrarla en un tiempo razonable. Si la respuesta estuviera de verdad contenida en la pregunta, como el predicado en el sujeto de un juicio analítico, bastaría mirar con atención. No basta.

Hay además una conexión con la verificación de software. Un **sistema de tipos** comprueba propiedades de un programa sin ejecutarlo, analizando su texto. Las propiedades que un sistema de tipos puede comprobar se parecen a los juicios analíticos: se siguen de la forma del programa. Las que solo se descubren al ejecutarlo, como el resultado de un cálculo largo o si un ciclo termina, se parecen más a los sintéticos. La frontera entre unas y otras se mueve a medida que los sistemas de tipos se vuelven más expresivos, y en los asistentes de demostración del módulo 04 llega a incluir propiedades tan complejas como la corrección de un compilador completo.

## 8. Lectura: Kant, la Crítica de la razón pura

**Contexto.** La introducción de la segunda edición de la *Crítica de la razón pura* tiene siete apartados. Los tres primeros presentan la distinción entre conocimiento puro y empírico y las señales del conocimiento a priori. El cuarto, que se lee aquí en buena parte, define los juicios analíticos y sintéticos y plantea el problema de la "incógnita X". El quinto, que se lee casi entero en su parte matemática, defiende que en todas las ciencias teóricas de la razón hay juicios sintéticos a priori, y empieza por las matemáticas. Kant llama "principio de contradicción" a la regla lógica de que una cosa no puede tener y no tener a la vez la misma propiedad; un juicio analítico es verdadero porque negarlo sería contradictorio. Johann Andreas von Segner, a quien Kant menciona, fue un matemático alemán que escribió un manual de aritmética muy usado en el siglo XVIII. La numeración B10, B14 se refiere a las páginas de la segunda edición, que todas las traducciones reproducen al margen.

> En todos los juicios en los que se piensa la relación de un sujeto con un predicado, esa relación es posible de dos maneras. O bien el predicado B pertenece al sujeto A como algo que está contenido, de manera oculta, en ese concepto A; o bien B está completamente fuera del concepto A, aunque esté en conexión con él. En el primer caso llamo al juicio analítico, en el otro sintético. […] Los primeros se podrían llamar también juicios explicativos, y los otros juicios extensivos, porque aquellos no añaden nada al concepto del sujeto mediante el predicado, sino que solo lo descomponen por análisis en sus conceptos parciales, que ya estaban pensados en él, aunque de manera confusa; mientras que estos añaden al concepto del sujeto un predicado que no estaba pensado en él y que ningún análisis habría podido sacar de él. Por ejemplo, cuando digo que todos los cuerpos son extensos, este es un juicio analítico. […] En cambio, cuando digo que todos los cuerpos son pesados, el predicado es algo completamente distinto de lo que pienso en el mero concepto de un cuerpo en general. […]
>
> Pero en los juicios sintéticos a priori falta por completo este recurso. Si he de salir del concepto A para conocer otro B como unido a él, ¿en qué me apoyo, y qué es lo que hace posible la síntesis, puesto que aquí no tengo la ventaja de buscarlo en el campo de la experiencia? […] ¿Qué es aquí la incógnita X en la que se apoya el entendimiento cuando cree encontrar, fuera del concepto de A, un predicado B que le es ajeno y que, sin embargo, considera unido a él? […]
>
> Los juicios matemáticos son todos sintéticos. Esta proposición parece haber escapado hasta ahora a la atención de quienes analizan la razón humana, e incluso parece directamente opuesta a todas sus conjeturas, aunque es indiscutiblemente cierta y muy importante por sus consecuencias. Porque, como se encontró que todas las inferencias de los matemáticos proceden según el principio de contradicción, lo que exige la naturaleza de toda certeza apodíctica, se persuadieron de que también los principios se conocían a partir del principio de contradicción; en lo cual se equivocaron, porque una proposición sintética se puede ciertamente comprender según el principio de contradicción, pero solo si se presupone otra proposición sintética de la que pueda seguirse, nunca en sí misma.
>
> Ante todo hay que notar que las proposiciones propiamente matemáticas son siempre juicios a priori y no empíricos, porque llevan consigo una necesidad que no puede tomarse de la experiencia. […]
>
> Al principio se podría pensar que la proposición 7 + 5 = 12 es una proposición meramente analítica, que se sigue del concepto de una suma de siete y cinco según el principio de contradicción. Pero si se mira más de cerca, se encuentra que el concepto de la suma de 7 y 5 no contiene nada más que la unión de ambos números en uno solo, con lo cual no se piensa en absoluto cuál es ese número único que los reúne a los dos. El concepto de doce no queda pensado por el solo hecho de que yo piense esa unión de siete y cinco, y por mucho que analice mi concepto de una suma posible así, no encontraré en él el doce. Hay que salir de estos conceptos, tomando como ayuda la intuición que corresponde a uno de ellos, por ejemplo los cinco dedos de la mano, o, como Segner en su aritmética, cinco puntos, y agregar poco a poco al concepto del siete las unidades del cinco dado en la intuición. Porque tomo primero el número 7, y tomando como ayuda para el concepto del 5 los dedos de mi mano como intuición, agrego ahora poco a poco, en esa imagen mía, al número 7 las unidades que antes junté para formar el número 5, y veo así surgir el número 12. Que 7 debía agregarse a 5 lo pensé, en efecto, en el concepto de una suma igual a 7 + 5, pero no que esa suma fuera igual al número 12. La proposición aritmética es, pues, siempre sintética; lo cual se advierte con tanta mayor claridad cuanto mayores son los números que se toman, porque entonces resulta evidente que, por más vueltas que les demos a nuestros conceptos, sin tomar como ayuda la intuición nunca podríamos encontrar la suma mediante el mero análisis de nuestros conceptos.
>
> Tampoco es analítico ningún principio de la geometría pura. Que la línea recta es la más corta entre dos puntos es una proposición sintética. Porque mi concepto de lo recto no contiene nada de magnitud, sino solo una cualidad. El concepto de lo más corto se agrega, pues, por completo, y no se puede extraer mediante ningún análisis del concepto de la línea recta. Hay que tomar aquí como ayuda la intuición, que es lo único que hace posible la síntesis.
>
> Algunos pocos principios que los geómetras presuponen son, en efecto, realmente analíticos y se basan en el principio de contradicción; pero solo sirven, como las proposiciones idénticas, de eslabones del método y no como principios: por ejemplo a = a, el todo es igual a sí mismo, o (a + b) > a, es decir, el todo es mayor que su parte.
>
> — Immanuel Kant, *Crítica de la razón pura*, segunda edición, Riga, Hartknoch, 1787, Introducción, apartados IV y V, B10–B16 (traducción propia desde el alemán)

**Preguntas guía.**

1. Kant dice que en un juicio analítico el predicado está contenido "de manera oculta" en el sujeto. ¿Por qué necesita esa precisión? ¿Puede un juicio analítico ser difícil de descubrir?
2. ¿Qué es la "incógnita X"? ¿Por qué en los juicios sintéticos a posteriori no hace falta buscarla?
3. Kant reconoce que las inferencias de los matemáticos proceden según el principio de contradicción, y aun así sostiene que los juicios matemáticos son sintéticos. ¿Cómo concilia las dos cosas?
4. En el ejemplo de 7 + 5, ¿qué papel juegan los dedos o los puntos de Segner? ¿Son necesarios para sumar, o son solo una ayuda? ¿Qué diría Kant del algoritmo de cifras de la sección 6?
5. Kant admite que hay principios analíticos en geometría, como "el todo es mayor que su parte". ¿Es cierto este principio para conjuntos infinitos? Recuerda la observación de Galileo de la clase 02.

**Comentario.** Lo más notable del pasaje es la seguridad con que Kant presenta una tesis que, según él mismo, contradice a todos sus predecesores. La razón de esa seguridad está en el tercer párrafo. Kant concede que los matemáticos razonan de manera puramente lógica: una vez que tienen sus principios, todo lo demás se sigue por el principio de contradicción. Pero la lógica solo transmite la verdad de los principios a las consecuencias; no la crea. Si los principios fueran analíticos, todo lo que se sigue de ellos lo sería también, y las matemáticas no dirían nada nuevo. Como sí lo dicen, los principios tienen que ser sintéticos. El argumento es elegante, y deja toda la carga en la pregunta de qué son los principios.

El ejemplo de 7 + 5 se ha discutido durante más de dos siglos, y la crítica más frecuente es que Kant eligió mal el concepto de la suma. Si el concepto de "7 + 5" es "el número que resulta de agregar cinco veces una unidad a siete", entonces el 12 sí está contenido en él, aunque haya que trabajar para sacarlo. Kant respondería que precisamente ese trabajo es la síntesis: sacar el 12 exige recorrer unidades en el tiempo, y ningún análisis del concepto lo hace por sí solo. La discusión, como se verá en la sección 10, depende de qué se entiende por "análisis", y Frege la llevó a otro terreno al preguntarse si la lógica misma no podría hacer ese recorrido.

La frase final sobre los números grandes es más interesante hoy de lo que fue en 1787. Kant la usa para mostrar que la intuición es indispensable. Pero con números grandes no usamos la intuición de los dedos, sino un sistema de signos con reglas, el sistema decimal, que nos permite hacer en cuatro pasos lo que contando costaría miles. La pregunta que queda es si esa manipulación de signos sigue siendo intuición en el sentido de Kant. Él pensaba que sí, porque los signos están en el espacio y se leen en el tiempo. Hilbert, en el módulo 03, convertiría esa idea en un programa entero: fundar las matemáticas en la intuición de signos finitos. Y las computadoras, que suman números de millones de cifras sin dedos ni imágenes, la ponen a prueba de una manera que Kant no imaginó.

El último párrafo muestra que Kant no niega todo papel a lo analítico. Hay principios lógicos en geometría, como "el todo es mayor que su parte". Pero en el siglo XIX, Dedekind y Cantor mostraron que para conjuntos infinitos ese principio falla: los números pares son una parte de los naturales y hay tantos como naturales. Así que incluso los principios que Kant consideró analíticos resultaron depender del tipo de objeto del que se habla.

## 9. La objeción de las geometrías no euclidianas

La tesis de Kant sobre la geometría tenía una consecuencia fuerte: los axiomas de Euclides describen la forma de nuestra intuición del espacio, y por lo tanto son necesariamente verdaderos para todo espacio que podamos percibir. En particular, el quinto postulado de Euclides, que equivale a decir que por un punto exterior a una recta pasa exactamente una paralela, tendría que ser sintético a priori.

El siglo XIX desmontó esa consecuencia. Entre 1829 y 1832, Nikolái Lobachevski y János Bolyai publicaron, por separado, geometrías en las que el quinto postulado es falso y que son, sin embargo, perfectamente coherentes: por un punto exterior pasan infinitas paralelas, y los ángulos de un triángulo suman menos de 180 grados. Gauss había llegado a las mismas ideas antes, pero no las publicó. En 1854 Bernhard Riemann generalizó todo en una teoría de espacios curvos de cualquier dimensión, en la que la geometría de la esfera, donde los ángulos suman más de 180 grados, es otro caso. Y en 1915 la relatividad general de Einstein usó la geometría de Riemann para describir el espacio físico real: cerca de una masa grande, el espacio no es euclidiano.

El programa de esta sección compara las dos geometrías en los dos ejemplos de Kant. En el plano, busca entre veinte mil caminos quebrados entre dos puntos uno más corto que el segmento, y no lo encuentra. En la esfera, compara dos caminos entre dos puntos a la misma latitud: el que sigue el paralelo, que en un mapa parece recto, y el arco de círculo máximo, que es el verdadero camino más corto. Por último, calcula el triángulo de la naranja de la sección 5.

```python
# La recta más corta y la geometría de la esfera
import math, random

def largo(camino):
    return sum(math.dist(camino[i], camino[i + 1]) for i in range(len(camino) - 1))

# 1. En el plano: ningún camino quebrado entre A y B es más corto que el segmento
random.seed(1787)
A, B = (0.0, 0.0), (1.0, 0.0)
mas_corto = min(largo([A] + [(random.random(), random.uniform(-0.5, 0.5)) for _ in range(3)] + [B])
                for _ in range(20000))
print("segmento:", largo([A, B]), " mejor de 20000 caminos quebrados:", round(mas_corto, 4))

# 2. En una esfera de radio 1 no hay rectas: el camino más corto es un arco de círculo máximo
def angulo_central(p, q):                     # p, q: (latitud, longitud) en grados
    (f1, l1), (f2, l2) = [(math.radians(a), math.radians(b)) for a, b in (p, q)]
    c = math.sin(f1) * math.sin(f2) + math.cos(f1) * math.cos(f2) * math.cos(l2 - l1)
    return math.acos(max(-1.0, min(1.0, c)))

P, Q = (60.0, 0.0), (60.0, 90.0)              # dos puntos a la misma latitud
por_circulo_maximo = angulo_central(P, Q)
por_el_paralelo = math.radians(90) * math.cos(math.radians(60))
print("círculo máximo:", round(por_circulo_maximo, 4), " paralelo:", round(por_el_paralelo, 4))

# 3. Un triángulo esférico: polo norte y dos puntos del ecuador separados 90°
#    (en la esfera los ángulos de un triángulo suman más de 180°)
angulos = [90, 90, 90]
print("suma de ángulos:", sum(angulos), "exceso:", sum(angulos) - 180,
      "área = exceso en radianes:", round(math.radians(sum(angulos) - 180), 4),
      "= un octavo de la esfera:", round(4 * math.pi / 8, 4))

# Salida:
# segmento: 1.0  mejor de 20000 caminos quebrados: 1.0086
# círculo máximo: 0.7227  paralelo: 0.7854
# suma de ángulos: 270 exceso: 90 área = exceso en radianes: 1.5708 = un octavo de la esfera: 1.5708
```

En el plano, el mejor camino quebrado que encontró el programa mide un poco menos de 1.009, y el segmento mide exactamente 1. Por supuesto, el programa no demuestra que la recta sea la más corta: revisa veinte mil caminos y se detiene. En la esfera, el arco de círculo máximo mide 0.7227 y el paralelo 0.7854, un 9 % más: es la razón por la que los aviones que van de México a Europa suben hacia el norte en lugar de seguir el paralelo. Y el triángulo de la naranja tiene un exceso de 90 grados, que en radianes, 1.5708, es exactamente su área, un octavo de la superficie de la esfera. Es el teorema de Girard: en una esfera de radio 1, el área de un triángulo es la suma de sus ángulos menos π.

¿Refuta todo esto a Kant? La respuesta no es simple, y los kantianos han dado varias. La más débil dice que las geometrías no euclidianas son coherentes como teorías lógicas, pero que no podemos imaginar un espacio así: nuestra intuición sigue siendo euclidiana. Helmholtz, en 1870, argumentó que sí podemos imaginarlo, describiendo con detalle cómo se vería el mundo para unos seres que vivieran en una superficie curva. La respuesta más fuerte dice que Kant habló del espacio de la percepción, no del espacio de la física, y que la relatividad no cambia cómo percibimos los objetos de tamaño humano. Pero eso deja a Kant con una tesis mucho más modesta que la que quería: la geometría euclidiana sería necesaria para nuestra percepción, pero no para el mundo que la física describe.

## 10. La respuesta de Frege: la aritmética es analítica

La crítica más importante a la tesis de Kant sobre la aritmética vino de Gottlob Frege, al que el módulo 02 dedica dos clases. En *Los fundamentos de la aritmética*, de 1884, Frege aceptó que la geometría es sintética a priori, como decía Kant, pero sostuvo que la aritmética es analítica. Su argumento tiene dos partes.

La primera es una crítica del ejemplo de Kant. Si 7 + 5 = 12 necesita la intuición de cinco dedos, ¿qué intuición necesita 135664 + 37863 = 173527? Nadie tiene una intuición de 37863 dedos. Kant respondería con el algoritmo de cifras, pero entonces la "intuición" ya no es de objetos sino de reglas, y las reglas, dice Frege, son lógicas.

La segunda parte es un programa: mostrar que los conceptos de la aritmética se pueden definir con conceptos puramente lógicos, y que sus verdades se pueden demostrar con leyes puramente lógicas a partir de esas definiciones. Si eso se logra, las verdades aritméticas son analíticas en un sentido ampliado: no porque el predicado esté visiblemente contenido en el sujeto, sino porque se siguen de las definiciones por la lógica sola. Frege comparó ese tipo de verdades con una planta contenida en la semilla: están ahí, pero hay que hacerlas crecer.

El intento de Frege fracasó en su forma original, por una contradicción que Russell le comunicó en 1902 y que estudiaremos en la clase 07. Pero cambió la pregunta. Después de Frege, la discusión ya no fue si 7 + 5 = 12 necesita intuición, sino cuánto se puede demostrar con la lógica sola y qué hay que agregar a la lógica para tener toda la aritmética. Los teoremas de incompletitud de Gödel, en el módulo 04, dan una respuesta inesperada a esa pregunta.

## 11. Lo que queda de Kant

La tesis de Kant en su forma original casi no tiene defensores hoy. Pero varias de sus ideas siguen vivas, a veces en lugares inesperados.

**La intuición del tiempo y el intuicionismo.** L. E. J. Brouwer, a principios del siglo XX, aceptó la crítica de las geometrías no euclidianas y abandonó la intuición del espacio, pero conservó la del tiempo. Para él las matemáticas son construcciones mentales basadas en la "intuición primordial" de un momento que se divide en dos, de donde salen los números y todo lo demás. Es una versión radical de la idea kantiana de que contar es agregar unidades en el tiempo, y el módulo 03 la estudia.

**Las condiciones de la experiencia y la ciencia cognitiva.** La idea de que nuestra mente impone una estructura a lo que percibe ha encontrado apoyo en la psicología del desarrollo y en la neurociencia, que muestran capacidades espaciales y numéricas muy tempranas, como se vio en la clase 01. Algunos autores leen esto como una versión naturalizada de Kant: las formas de la intuición serían el resultado de la evolución, no condiciones trascendentales. La diferencia es enorme, porque una estructura producida por la evolución podría ser distinta y podría estar equivocada, pero la intuición de fondo es la misma.

**La construcción y la computación.** La idea de que el conocimiento matemático exige construir algo, y no solo analizar conceptos, es la que está detrás de las matemáticas constructivas y de la teoría de tipos. En un asistente de demostración como Lean, demostrar que existe un número con cierta propiedad exige, en el modo constructivo, dar el número. Es una forma moderna del "hay que salir del concepto" de Kant.

**Lo sintético a priori y la física.** Kant creía que ciertos principios de la física, como la conservación de la materia, eran sintéticos a priori. La física del siglo XX revisó casi todos. Pero la pregunta de por qué las matemáticas se aplican tan bien al mundo físico sigue abierta, y es la que el físico Eugene Wigner, en 1960, llamó "la irrazonable eficacia de las matemáticas en las ciencias naturales". La respuesta de Kant, que el mundo que conocemos ya tiene la forma de nuestras matemáticas porque es el mundo tal como se nos aparece, es una de las pocas que existen.

## 12. Kant entre Platón y Mill

Con esta clase se completan tres de las cuatro respuestas clásicas del módulo. Vale la pena compararlas en las dos preguntas de la clase 01.

A la pregunta **ontológica**, ¿qué son los objetos matemáticos?, Platón responde que son Formas separadas, eternas e independientes; Aristóteles, que son aspectos de las cosas sensibles considerados aparte; Kant, que son construcciones en las formas puras de nuestra sensibilidad, el espacio y el tiempo.

A la pregunta **epistemológica**, ¿cómo los conocemos?, Platón responde que por reminiscencia de un contacto anterior; Aristóteles, por abstracción a partir de la percepción; Kant, por construcción en la intuición pura, lo que explica a la vez la necesidad y la aplicabilidad.

La clase 04 presenta la cuarta respuesta, la de John Stuart Mill, que rechaza la distinción de Kant de raíz. Para Mill no hay conocimiento sintético a priori: las verdades matemáticas son generalizaciones de la experiencia, las más confirmadas de todas, pero no distintas en especie de "todos los cuervos son negros". Si Mill tiene razón, la pregunta de Kant no tiene objeto. Si Kant tiene razón, Mill no puede explicar la necesidad. La discusión entre los dos es la que Frege recibió en 1884 y la que puso en marcha la filosofía de las matemáticas del siglo XX.

## 13. Ejercicios

1. Clasifica según las dos distinciones de Kant: "todo triángulo tiene tres lados"; "el agua hierve a 100 grados a nivel del mar"; "todo efecto tiene una causa"; "hay infinitos números primos".
2. Kant dice que la experiencia nunca da necesidad ni universalidad estricta. Explica con un ejemplo por qué "todos los cisnes son blancos" no tiene ninguna de las dos.
3. Haz a mano la suma 135664 + 37863 con el algoritmo de cifras. ¿Cuántos acarreos hay? ¿Cuántos pasos daría la suma contando con los dedos?
4. En el modelo de la sección 6, agrega al concepto "suma de 7 y 5" la nota "igual a 12". ¿Qué pasa con el juicio? ¿Qué muestra esto sobre la distinción de Kant?
5. ¿Por qué el principio "el todo es mayor que su parte", que Kant consideraba analítico, falla para el conjunto de los números naturales y el de los pares?
6. Calcula el exceso angular y el área de un triángulo esférico, en una esfera de radio 1, cuyos tres ángulos miden 120 grados.
7. Dos ciudades están en la latitud 45 grados norte, separadas 90 grados de longitud. Usa la fórmula del programa para calcular, en una esfera de radio 1, el largo del arco de círculo máximo y el del paralelo. ¿Cuál es más corto, y por cuánto?
8. Explica por qué la existencia de geometrías no euclidianas coherentes no basta, por sí sola, para refutar a Kant.
9. Frege preguntó qué intuición se necesita para sumar 135664 + 37863. Escribe la respuesta que daría un kantiano y la réplica de Frege.
10. ¿En qué sentido un problema de factorización de números grandes apoya la idea de Kant de que el cálculo amplía el conocimiento? ¿En qué sentido no la apoya?

## 14. Respuestas razonadas

1. "Todo triángulo tiene tres lados" es analítico a priori: tener tres lados está en el concepto de triángulo. "El agua hierve a 100 grados a nivel del mar" es sintético a posteriori. "Todo efecto tiene una causa" es analítico, porque "efecto" significa lo que tiene una causa; Kant usa en el apartado IV la versión sintética, "todo lo que sucede tiene una causa". "Hay infinitos primos" sería, según Kant, sintético a priori.
2. Por muchos cisnes blancos que se observen, la observación solo cubre los cisnes vistos, así que no hay universalidad estricta, y no muestra que un cisne no pueda ser de otro color, así que no hay necesidad. De hecho, los europeos encontraron cisnes negros en Australia a fines del siglo XVII.
3. Unidades: 4 + 3 = 7, sin acarreo. Decenas: 6 + 6 = 12, escribo 2 y llevo 1. Centenas: 6 + 8 + 1 = 15, escribo 5 y llevo 1. Millares: 5 + 7 + 1 = 13, escribo 3 y llevo 1. Decenas de millar: 3 + 3 + 1 = 7. Centenas de millar: 1. El resultado es 173527, con tres acarreos y seis pasos. Contando con los dedos harían falta 37863 pasos.
4. El juicio se vuelve analítico en el modelo. Esto muestra que la distinción depende de qué se incluya en el concepto, y que el desacuerdo entre Kant y sus críticos es en buena parte un desacuerdo sobre qué contiene el concepto de una suma. Kant diría que meter el resultado en el concepto es hacer trampa: lo que se piensa al pensar "7 + 5" no incluye el 12.
5. Los pares son una parte propia de los naturales, porque faltan los impares. Pero la función que manda n a 2n es una correspondencia uno a uno entre los naturales y los pares, así que en el sentido de Cantor hay tantos pares como naturales. "Mayor" deja de significar lo mismo cuando se pasa de lo finito a lo infinito.
6. La suma es 360 grados, el exceso es 180 grados, que en radianes es π, aproximadamente 3.1416. El área del triángulo es π, una cuarta parte de la superficie de la esfera, que es 4π.
7. Con la fórmula, cos c = sen²45° + cos²45° · cos 90° = 1/2, así que c = 60 grados, que en radianes es π/3, aproximadamente 1.0472. El paralelo mide 90 grados por cos 45°, es decir (π/2) · 0.7071, aproximadamente 1.1107. El círculo máximo es más corto, por unos 0.064, un 6 % menos.
8. Porque Kant no afirmaba que la geometría euclidiana fuera la única teoría lógicamente coherente, sino que es la forma de nuestra intuición del espacio. Una geometría no euclidiana puede ser coherente y, sin embargo, no corresponder a cómo percibimos el espacio. Para refutar a Kant hace falta algo más: mostrar que podemos intuir un espacio no euclidiano, como intentó Helmholtz, o que el espacio de la experiencia no es euclidiano, como sugiere la relatividad.
9. El kantiano diría que la intuición no es de 37863 objetos, sino de los signos y de las operaciones con ellos: veo las cifras, las ordeno en columnas y las recorro en el tiempo. Frege respondería que entonces la intuición ya no hace ningún trabajo: lo que garantiza el resultado son las reglas del algoritmo, y esas reglas se pueden justificar con definiciones y leyes lógicas, sin apelar a ninguna intuición.
10. Lo apoya porque la factorización de un número está completamente determinada por el número y, sin embargo, encontrarla puede requerir un trabajo enorme: saber el número no es saber sus factores. No lo apoya del todo porque ese trabajo es la aplicación de reglas mecánicas, que una computadora hace sin intuición alguna; si la intuición de Kant es la de los signos, la computadora la tiene, y si es la de una mente humana, la computadora muestra que no hace falta.

## 15. Conexión con la investigación

El debate entre Kant y sus críticos sigue organizando parte de la filosofía de las matemáticas. Charles Parsons, en *Mathematical Thought and Its Objects* (2008), defendió una versión moderna de la intuición kantiana: una intuición de cadenas de signos, de la que saldría el conocimiento de los números naturales sin necesidad del platonismo. Emily Carson y otros historiadores han mostrado que la tesis de Kant estaba muy ligada a la práctica matemática de su tiempo, en la que la geometría se hacía con construcciones con regla y compás, y que leída así es más defendible de lo que parece.

En ciencias cognitivas, el programa de "cognición numérica" de Stanislas Dehaene y la teoría de los "sistemas de conocimiento nuclear" de Elizabeth Spelke han encontrado en bebés y animales representaciones del espacio y del número que se parecen a las formas kantianas, aunque con límites: el sistema innato de número es aproximado, y la aritmética exacta parece necesitar el lenguaje y los signos. En computación, la distinción entre lo que se puede saber analizando el texto de un programa y lo que solo se sabe ejecutándolo es el tema del teorema de Rice, de 1953, que dice que casi ninguna propiedad interesante del comportamiento de un programa se puede decidir en general por análisis: una versión técnica, y bastante kantiana, de la idea de que hay que salir del concepto.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Kant, *Kritik der reinen Vernunft* (2.ª ed., 1787), en Projekt Gutenberg-DE](https://projekt-gutenberg.org/authors/immanuel-kant/books/immanuel-kant-kritik-der-reinen-vernunft-2-auflage/chapter/10) — el apartado V de la introducción; el IV está en el capítulo anterior del mismo sitio (alemán).

**Gratuitos**

- [Shabel, "Kant's Philosophy of Mathematics", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/kant-mathematics/) — panorama de la filosofía de las matemáticas de Kant y sus interpretaciones (inglés).
- [Horsten, "Philosophy of Mathematics", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/philosophy-mathematics/) — contexto general (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — incluye un capítulo dedicado a Kant y a Mill (inglés).
