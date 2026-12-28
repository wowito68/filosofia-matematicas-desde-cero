---
title: "07 · La paradoja de Russell"
layout: default
nav_order: 3
permalink: /fundamentos/la-paradoja-de-russell/
parent: "02 · La crisis de los fundamentos"
---
# 07 · La paradoja de Russell: la carta que derrumbó un edificio

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** las clases 05 (Cantor) y 06 (Frege). La clase 06 es indispensable, porque la paradoja ataca exactamente la definición de número que allí se estudió.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

En junio de 1902, Gottlob Frege recibió una carta de un joven filósofo inglés, Bertrand Russell, que le decía con admiración cuánto le debía y, en un párrafo, le mostraba una contradicción en su sistema. El segundo volumen de los *Principios básicos de la aritmética* estaba en la imprenta. Frege alcanzó a añadir un epílogo, y ese epílogo es uno de los textos más honestos de la historia de la ciencia: un autor que reconoce, en la última página de la obra de su vida, que uno de sus cimientos se ha venido abajo.

La paradoja es sencilla de enunciar y muy difícil de resolver. Considera la clase de todas las clases que no se pertenecen a sí mismas. ¿Se pertenece a sí misma? Si sí, entonces no; si no, entonces sí. Las secciones 1 a 7 explican la paradoja, por qué destruye la ley básica V de Frege y qué tiene en común con el argumento diagonal de Cantor. La sección 8 es la lectura, el comienzo del epílogo de Frege, traducido del alemán. Las secciones 9 a 12 presentan las tres grandes respuestas: la teoría de tipos de Russell, la teoría axiomática de conjuntos de Zermelo y el rechazo del infinito actual, que el módulo 03 desarrolla.

## Qué aprenderás

- Enunciar la paradoja de Russell en tres versiones: con clases, con conceptos y con el barbero.
- Explicar por qué la paradoja se deduce de la ley básica V de Frege y de la comprensión irrestricta.
- Reconocer la paradoja como un argumento diagonal, de la misma familia que el de Cantor.
- Reproducir la paradoja en un programa y ver cómo se manifiesta como un cálculo que no termina.
- Explicar la idea de la teoría de tipos de Russell y del axioma de separación de Zermelo.
- Construir con un programa los primeros niveles de la jerarquía acumulativa de conjuntos.
- Evaluar qué significó la paradoja para el logicismo y para la filosofía de las matemáticas en general.

## 1. Russell en 1901

Bertrand Russell (1872–1970) tenía veintinueve años en la primavera de 1901 y estaba escribiendo *Los principios de las matemáticas*, un libro que pretendía mostrar, como Frege, que las matemáticas se reducen a la lógica. Russell había llegado a esa convicción por su cuenta, influido sobre todo por Peano, y apenas empezaba a leer a Frege, cuya obra casi nadie conocía.

Trabajando sobre el teorema de Cantor de la clase 05, que dice que ningún conjunto tiene tantos elementos como el conjunto de sus subconjuntos, Russell se preguntó qué pasaría si se aplicara a la clase de todas las clases, que debería ser la más grande de todas. El teorema de Cantor dice que siempre hay algo más grande; pero no puede haber nada más grande que la clase de todo. Al analizar dónde fallaba el argumento, Russell encontró la contradicción en su forma más pura, sin números ni tamaños. Parece que Ernst Zermelo, en Gotinga, la había encontrado un poco antes, pero no la publicó. Y Cantor ya sabía desde la década de 1890 que ciertas totalidades, como la de todos los cardinales, llevan a contradicciones; las llamaba multiplicidades "inconsistentes". Pero fue Russell quien vio que la contradicción era una contradicción de la lógica misma, y no solo de la teoría de Cantor.

Durante un año Russell trató de resolverla sin éxito. El 16 de junio de 1902 escribió a Frege. Su carta, de una página, empieza diciendo que coincide con él en todo lo esencial y que encuentra en su obra discusiones y distinciones que no ha visto en ningún otro lugar. Después, en un solo párrafo, expone la contradicción. Frege respondió seis días después. En su respuesta, tan amable como la carta de Russell, reconoce que el descubrimiento lo ha sorprendido y casi consternado, porque hace tambalear la base sobre la que pensaba construir la aritmética.

## 2. La paradoja

La paradoja tiene varias versiones, todas con la misma estructura.

**Con clases.** Algunas clases no se pertenecen a sí mismas: la clase de los seres humanos no es un ser humano, la clase de los números primos no es un número primo. Otras, si es que existen, sí se pertenecen: la clase de todas las clases es una clase, y la clase de las cosas que no son cucharas no es una cuchara. Llamemos R a la clase de todas las clases que no se pertenecen a sí mismas. Preguntemos si R se pertenece a sí misma. Si R pertenece a R, entonces R es una de las clases que no se pertenecen a sí mismas, así que R no pertenece a R. Si R no pertenece a R, entonces R es una clase que no se pertenece a sí misma, así que pertenece a R. Las dos posibilidades llevan a su contraria.

**Con conceptos.** Russell la formuló también con predicados. Algunos predicados se aplican a sí mismos: "abstracto" es abstracto. Otros no: "concreto" no es concreto. Sea "impredicable" el predicado de los predicados que no se aplican a sí mismos. ¿Es "impredicable" impredicable? La misma contradicción. En 1908, Kurt Grelling y Leonard Nelson dieron una versión con palabras: un adjetivo es "heterológico" si no tiene la propiedad que nombra, como "largo", que es corto. ¿Es "heterológico" heterológico?

**Con el barbero.** La versión popular, que Russell usó en conferencias, dice que en una aldea el barbero afeita exactamente a quienes no se afeitan a sí mismos. ¿Quién afeita al barbero? Si se afeita, no debería; si no se afeita, debería. Pero esta versión es engañosa: la respuesta correcta es simplemente que no existe tal barbero. Nada nos obliga a creer que hay un barbero así, del mismo modo que nada nos obliga a creer que hay un número que es a la vez par e impar. Lo terrible de la paradoja de Russell es que, en el sistema de Frege, sí estamos obligados a creer que la clase R existe.

## 3. Por qué destruye el sistema de Frege

Recuerda la clase 06. Frege definió el número de un concepto como la extensión de cierto concepto, y regula las extensiones con su ley básica V: la extensión de F es la misma que la de G si y solo si caen bajo F exactamente los objetos que caen bajo G. De esta ley se sigue algo que Frege usa todo el tiempo: todo concepto tiene una extensión, y un objeto pertenece a la extensión de F exactamente cuando cae bajo F.

Ese principio, que todo concepto bien definido determina una clase, se llama **comprensión irrestricta**. Parece tan obvio que casi nadie lo había formulado como un supuesto. Y con él, la paradoja es inevitable. El concepto "clase que no se pertenece a sí misma" está perfectamente definido: para cada objeto es determinado si cae bajo él o no, que es justo lo que Frege pedía en el parágrafo 74 de *Los fundamentos*. Así que, por comprensión, tiene una extensión, R. Y R lleva a la contradicción.

La gravedad del golpe está en que la ley V no era un detalle técnico. Era lo que permitía a Frege pasar de los conceptos a los objetos, y sin objetos no hay números. Sin la ley V, toda la construcción de la clase 06 se queda en el aire.

## 4. La paradoja como diagonal

En la clase 05 vimos el argumento diagonal de Cantor: dada una tabla de sucesiones, se construye una sucesión nueva cambiando la diagonal, y esa sucesión no puede estar en la tabla. La paradoja de Russell es exactamente el mismo argumento.

Imagina una tabla infinita con todas las clases en las filas y todas las clases en las columnas. En la casilla de la fila x y la columna y escribimos sí si x pertenece a y, y no si no pertenece. La diagonal de la tabla dice, para cada clase x, si x se pertenece a sí misma. Ahora cambiemos la diagonal: el resultado es una columna que dice sí para las clases que no se pertenecen a sí mismas y no para las que sí. Esa columna describe una clase, R. Por el argumento de Cantor, R no puede ser ninguna de las columnas de la tabla, porque difiere de cada columna x en la fila x. Pero la tabla tenía todas las clases. Contradicción.

En la versión de Cantor, la conclusión era inofensiva: la lista no estaba completa, y por tanto los conjuntos de sucesiones no son numerables. En la versión de Russell, la lista era, por hipótesis, la de todas las clases, y no puede estar incompleta. La diagonal, que en Cantor probaba un teorema, aquí prueba que la hipótesis es falsa: no hay una clase de todas las clases para la que la comprensión valga sin restricciones.

## 5. Ejemplo a mano

Toma cinco cajas, llamadas A, B, C, D y E, y escribe en cada una los nombres de algunas de las cajas que "contiene". Por ejemplo: A no contiene a ninguna; B las contiene a todas; C contiene a A, B, D y E; D contiene a A y a D; E no contiene a ninguna. Marca las cajas que no se contienen a sí mismas: A, porque no contiene nada; C, porque no está en su propia lista; y E. B y D sí se contienen.

Ahora considera la lista "A, C, E", la de las cajas que no se contienen a sí mismas. ¿Es la lista de alguna de las cinco cajas? No: difiere de A en que tiene a A, de B en que no tiene a B, de C en que tiene a C, de D en que no tiene a D, y de E en que tiene a E. Siempre difiere de cada caja en la caja misma. Es la diagonal de Cantor otra vez.

Si alguien te dice "pues agrega una sexta caja, F, con la lista A, C, E", hazlo, y repite el ejercicio con las seis: la nueva lista de las cajas que no se contienen a sí mismas tendrá a F, porque F no está en su propia lista, y ya no coincide con F. Siempre queda fuera. En un mundo con una cantidad fija de cajas, eso solo dice que el mundo es incompleto. En el sistema de Frege, donde cada lista posible tiene que ser una caja, es una contradicción.

## 6. Ejemplo en Python sin dependencias

El programa representa una clase por su concepto: una función que recibe algo y responde si pertenece a la clase. La clase vacía responde siempre que no; la universal, siempre que sí. La clase de Russell responde que sí a las clases que no se contienen a sí mismas. Después busca un barbero de Russell en dos mil aldeas al azar, y por último repite el ejercicio de las cajas.

```python
# La paradoja de Russell como programa: clases representadas por su "concepto"
import random, sys
sys.setrecursionlimit(200)

# 1. Una clase es un predicado: x pertenece a la clase c si c(x) es verdadero
vacia = lambda x: False
universal = lambda x: True
print(universal(vacia), vacia(universal), universal(universal))

# 2. La clase de Russell: las clases que no se pertenecen a sí mismas
R = lambda c: not c(c)
print("¿la vacía está en R?", R(vacia), "  ¿la universal está en R?", R(universal))
try:
    R(R)
except RecursionError:
    print("R(R): la pregunta nunca termina de responderse")

# 3. El barbero que afeita a quienes no se afeitan a sí mismos: buscamos uno en una aldea
random.seed(1902)
aldea = range(6)
encontrados = 0
for _ in range(2000):
    afeita = {(a, b) for a in aldea for b in aldea if random.random() < 0.3}
    for barbero in aldea:
        if all(((barbero, x) in afeita) == ((x, x) not in afeita) for x in aldea):
            encontrados += 1
print("barberos encontrados en 2000 aldeas al azar:", encontrados)

# 4. Diagonal finita: en cualquier familia, la "clase de Russell de la familia" queda fuera
familia = {nombre: set(random.sample("ABCDE", random.randint(0, 5))) for nombre in "ABCDE"}
russell_de_la_familia = {n for n in familia if n not in familia[n]}
for n in sorted(familia):
    print(n, "=", sorted(familia[n]))
print("R de la familia =", sorted(russell_de_la_familia),
      "; ¿es alguno de A a E?", russell_de_la_familia in familia.values())

# Salida:
# True False True
# ¿la vacía está en R? True   ¿la universal está en R? False
# R(R): la pregunta nunca termina de responderse
# barberos encontrados en 2000 aldeas al azar: 0
# A = []
# B = ['A', 'B', 'C', 'D', 'E']
# C = ['A', 'B', 'D', 'E']
# D = ['A', 'D']
# E = []
# R de la familia = ['A', 'C', 'E'] ; ¿es alguno de A a E? False
```

La primera línea muestra que, en este modelo, la clase universal se contiene a sí misma: `universal(universal)` es verdadero. La segunda, que la clase vacía pertenece a R y la universal no. Hasta aquí, nada raro. Pero cuando se pregunta `R(R)`, el programa intenta calcular `not R(R)`, que a su vez requiere calcular `R(R)`, y así sin fin, hasta que Python lo detiene. En un programa, la paradoja no produce una contradicción: produce una pregunta que nunca termina de responderse. Esta observación no es un truco; es una de las salidas de la paradoja que los lógicos han estudiado, y está en la base de la teoría de la computación.

El barbero no aparece en ninguna de las dos mil aldeas, y no por mala suerte: en ninguna aldea puede haberlo, porque el barbero tendría que afeitarse si y solo si no se afeita. La última parte confirma el ejercicio de las cajas: la familia al azar produce la lista A, C, E, que no es la de ninguna caja.

## 7. Por qué importa para programar

La paradoja de Russell es la razón por la que los lenguajes de programación con tipos, y sobre todo los asistentes de demostración, están organizados como están.

**Tipos.** La solución de Russell fue prohibir que una clase se aplique a sí misma, organizando los objetos en tipos: individuos, clases de individuos, clases de clases de individuos, y así. Una expresión como "x pertenece a x" queda mal formada, igual que en un lenguaje con tipos es un error sumar un número con una función. Los sistemas de tipos de los lenguajes modernos, de Haskell a Rust, descienden en línea directa de esta idea, a través del cálculo lambda con tipos de Alonzo Church, de 1940.

**Universos.** En los asistentes de demostración como Lean o Coq, los tipos mismos tienen un tipo, llamado universo, pero el universo de un tipo está siempre un nivel más arriba: hay un universo 0, un universo 1, y así, y ningún universo se contiene a sí mismo. Se sabe desde 1972, por un resultado de Jean-Yves Girard, que si se permitiera un "tipo de todos los tipos" que fuera él mismo un tipo, se podría reproducir una paradoja de esta familia y demostrar cualquier cosa.

**Recursión que no termina.** El programa de la sección 6 mostró que la paradoja, en un lenguaje de programación, se convierte en un cálculo infinito. En los lenguajes de los asistentes de demostración, donde una demostración es un programa, se exige que todas las funciones terminen, precisamente para que no se pueda "demostrar" una contradicción con un cálculo que da vueltas para siempre.

## 8. Lectura: Frege, epílogo a los Principios básicos de la aritmética

**Contexto.** El segundo volumen de los *Principios básicos de la aritmética. Derivados en la conceptografía* apareció en Jena en 1903. Frege llama "ley básica V" a la ley sobre las extensiones descrita en la sección 3, que en el primer volumen, de 1893, había reconocido como el punto menos evidente del sistema. "Recorrido de valores" (en alemán, "Wertverlauf") es el término técnico de Frege para la extensión de una función; la extensión de un concepto es un caso particular. La frase latina significa "es un consuelo para los desdichados tener compañeros en la desgracia". La nota sobre Dedekind se refiere a los "sistemas" de *¿Qué son y para qué sirven los números?*, de 1888, que eran también clases. La ley del tercero excluido es el principio de que toda proposición es verdadera o falsa, sin tercera posibilidad; Frege usa "funciones de primer nivel" para las funciones cuyos argumentos son objetos. La traducción cubre las dos primeras páginas del epílogo; las siguientes discuten salidas técnicas y proponen una modificación de la ley V.

> Difícilmente puede sucederle a un escritor científico algo más indeseable que el que, una vez terminado un trabajo, se le sacuda uno de los cimientos de su edificio.
>
> En esa situación me puso una carta del señor Bertrand Russell, cuando la impresión de este volumen se acercaba a su fin. Se trata de mi ley básica (V). Nunca me he ocultado que no es tan evidente como las demás, ni como propiamente debe exigirse de una ley lógica. Y así lo señalé también, como una debilidad, en el prólogo al primer volumen, página VII. Con gusto habría renunciado a este fundamento si hubiera conocido algún sustituto. Y todavía ahora no veo cómo podría fundarse científicamente la aritmética, cómo podrían concebirse los números como objetos lógicos e introducirse en la consideración, si no es lícito, al menos bajo ciertas condiciones, pasar de un concepto a su extensión. ¿Puedo hablar siempre de la extensión de un concepto, de una clase? Y si no, ¿en qué se reconocen los casos de excepción? ¿Se puede concluir siempre, de que la extensión de un concepto coincide con la de un segundo, que todo objeto que cae bajo el primer concepto cae también bajo el segundo? Estas son las preguntas que suscita la comunicación del señor Russell.
>
> "Solatium miseris, socios habuisse malorum". Este consuelo, si es que lo es, también me acompaña; porque todos los que han hecho uso en sus demostraciones de extensiones de conceptos, clases, conjuntos, están en la misma situación. (En nota: también pertenecen aquí los sistemas del señor R. Dedekind.) No se trata aquí de mi manera particular de fundamentar, sino de la posibilidad de una fundamentación lógica de la aritmética en general.
>
> ¡Pero vamos al asunto mismo! El señor Russell ha encontrado una contradicción, que ahora puede exponerse.
>
> De la clase de los hombres nadie querrá afirmar que sea un hombre. Tenemos aquí una clase que no se pertenece a sí misma. Digo, en efecto, que algo pertenece a una clase si cae bajo el concepto cuya extensión es precisamente esa clase. Consideremos ahora el concepto: ¡clase que no se pertenece a sí misma! La extensión de este concepto, si es que se puede hablar de ella, es, según esto, la clase de las clases que no se pertenecen a sí mismas. La llamaremos, para abreviar, la clase K. ¡Preguntémonos ahora si esta clase K se pertenece a sí misma! ¡Supongamos primero que sí! Si algo pertenece a una clase, cae bajo el concepto cuya extensión es la clase. Si, por tanto, nuestra clase se pertenece a sí misma, es una clase que no se pertenece a sí misma. Nuestra primera suposición lleva, pues, a una contradicción consigo misma. Supongamos en segundo lugar que nuestra clase K no se pertenece a sí misma; entonces cae bajo el concepto cuya extensión es ella misma, y por tanto se pertenece a sí misma. ¡También aquí, de nuevo, una contradicción!
>
> ¿Qué actitud hemos de tomar ante esto? ¿Hemos de suponer que la ley del tercero excluido no vale para las clases? ¿O hemos de suponer que hay casos en que a un concepto irreprochable no le corresponde ninguna clase que sea su extensión? En el primer caso nos veríamos obligados a negar a las clases la plena objetividad. Porque si las clases fueran objetos propiamente dichos, la ley del tercero excluido tendría que valer para ellas. Por otra parte, no tienen nada de insaturado, de predicativo, que las caracterizara, por ejemplo, como funciones, conceptos o relaciones. Lo que solemos considerar como nombre de una clase, por ejemplo "la clase de los números primos", tiene más bien la naturaleza de un nombre propio: no puede aparecer como predicado, pero sí como sujeto gramatical de una oración singular, por ejemplo "la clase de los números primos comprende infinitos objetos". Si quisiéramos suspender la ley del tercero excluido para las clases, podríamos pensar en concebir las clases, y quizá los recorridos de valores en general, como objetos impropios. Estos no podrían entonces aparecer como argumentos de todas las funciones de primer nivel. […]
>
> — Gottlob Frege, *Grundgesetze der Arithmetik*, tomo II, Jena, Pohle, 1903, epílogo, pp. 253–254 (traducción propia desde el alemán)

**Preguntas guía.**

1. Frege dice que nunca se ocultó que la ley V no era tan evidente como las demás. ¿Por qué la usó entonces? ¿Qué dice el texto sobre la alternativa?
2. ¿Qué quiere decir Frege con que el problema no es "mi manera particular de fundamentar", sino "la posibilidad de una fundamentación lógica de la aritmética en general"? ¿Por qué menciona a Dedekind?
3. Reconstruye con tus palabras los dos casos del argumento. ¿Dónde se usa, en cada caso, el principio de que algo pertenece a una clase si y solo si cae bajo el concepto correspondiente?
4. Frege plantea dos salidas: abandonar el tercero excluido para las clases, o admitir conceptos sin extensión. ¿Cuál de las dos te parece menos costosa? ¿Por qué Frege rechaza tan rápido la primera?
5. ¿Qué significa que el nombre de una clase sea como un "nombre propio"? ¿Qué tiene que ver esto con la distinción entre concepto y objeto de la clase 06?

**Comentario.** Lo primero que llama la atención del texto es el tono. Frege no culpa a Russell, no minimiza el problema ni lo esconde en una nota técnica. Empieza con una frase que todo investigador entiende, y reconoce de inmediato dónde está la grieta: en la ley V, que él mismo había señalado como el punto débil. Russell escribió muchos años después que no conocía nada comparable a la dedicación de Frege a la verdad, que en el momento de ver derrumbarse la obra de su vida solo pensó en las consecuencias intelectuales del descubrimiento.

El segundo párrafo contiene la pregunta exacta. Frege no dice "la ley V es falsa", sino que pregunta si siempre se puede hablar de la extensión de un concepto y, si no, cómo se reconocen las excepciones. Es la pregunta que las matemáticas del siglo XX tuvieron que responder, y las respuestas de la sección 9, la de Russell y la de Zermelo, son dos maneras de reconocer las excepciones. Nota también la frase "al menos bajo ciertas condiciones": Frege ya intuye que la solución no es abandonar las extensiones, sino restringirlas.

La nota sobre Dedekind es importante. Frege tiene razón en que el problema no es solo suyo. Dedekind había construido los números naturales a partir de "sistemas", que eran clases, y usaba sin restricción la idea de que todo lo que se puede pensar forma un sistema. Su demostración de que existe un sistema infinito, en el artículo 66 de su libro de 1888, usaba "la totalidad de todas las cosas que pueden ser objeto de mi pensamiento", una totalidad de la clase que la paradoja vuelve sospechosa. En el prólogo de la tercera edición, de 1911, Dedekind reconoció que durante un tiempo había dudado de la seguridad de sus fundamentos.

El último párrafo es el más profundo filosóficamente, aunque parezca técnico. Frege ve que la paradoja obliga a elegir entre dos cosas que él consideraba fundamentales: que las clases son objetos de pleno derecho, a los que se aplica la lógica clásica, y que todo concepto bien definido tiene una extensión. No puede tener las dos. Su intento de salvación, en las páginas siguientes del epílogo, fue modificar la ley V para que una clase no pudiera contarse entre sus propios elementos de cierta manera. Años después se mostró que la modificación también es inconsistente en cualquier universo con más de un objeto. Hacia el final de su vida, Frege abandonó el logicismo y llegó a pensar que la aritmética debía fundarse, después de todo, en la geometría y la intuición, como Kant había creído.

## 9. Las respuestas

Las respuestas a la paradoja se pueden agrupar en tres familias. Las dos primeras conservan casi todas las matemáticas de Cantor; la tercera no.

**La teoría de tipos de Russell.** Russell la propuso en un apéndice de *Los principios de las matemáticas*, de 1903, y la desarrolló en un artículo de 1908 y en los tres volúmenes de *Principia Mathematica*, escritos con Alfred North Whitehead entre 1910 y 1913. La idea es que los objetos forman una jerarquía: en el nivel 0 están los individuos; en el nivel 1, las clases de individuos; en el nivel 2, las clases de clases de individuos; y así. Una clase solo puede contener objetos del nivel inmediatamente inferior. "x pertenece a x" no es falso: está mal formado, como una frase gramaticalmente incorrecta. La paradoja ni siquiera se puede enunciar. El precio fue alto: para recuperar las matemáticas, Russell necesitó un axioma de infinitud, que dice que hay infinitos individuos y no parece una verdad lógica, y un "axioma de reducibilidad", que muchos consideraron un remiendo hecho a la medida. *Principia Mathematica* tarda cientos de páginas en demostrar que 1 + 1 = 2.

**La teoría axiomática de conjuntos de Zermelo.** En 1908, Ernst Zermelo propuso abandonar la comprensión irrestricta y sustituirla por un **axioma de separación**: dado un conjunto A que ya existe y una propiedad, existe el conjunto de los elementos de A que tienen la propiedad. No se puede formar la clase de todo lo que tiene una propiedad, solo la de los elementos de un conjunto previo que la tienen. Con esta restricción, el argumento de Russell ya no es una contradicción, sino un teorema: para cualquier conjunto A, el conjunto de los elementos de A que no se pertenecen a sí mismos no es elemento de A. Por tanto, no existe un conjunto de todos los conjuntos. Zermelo agregó axiomas que garantizan la existencia de los conjuntos que las matemáticas necesitan, y en 1922 Abraham Fraenkel y Thoralf Skolem completaron el sistema que hoy se llama ZF, o ZFC con el axioma de elección. Es el fundamento estándar de las matemáticas actuales.

**El rechazo del infinito actual.** Para Poincaré, como veremos en la clase 08, y para Brouwer, en el módulo 03, la paradoja era el síntoma de un error más profundo: tratar como acabadas totalidades infinitas que solo existen en potencia, como Aristóteles había dicho. La solución no era restringir la comprensión, sino cambiar la manera de hacer matemáticas.

## 10. La jerarquía acumulativa

La teoría de Zermelo tiene una imagen intuitiva que se hizo explícita en las décadas siguientes, sobre todo con John von Neumann y con Zermelo mismo en 1930: la **jerarquía acumulativa**. Los conjuntos se forman por etapas. En la etapa 0 no hay nada. En cada etapa siguiente se forman todos los conjuntos posibles de cosas que ya existen. Como un conjunto solo puede formarse después de sus elementos, ningún conjunto se contiene a sí mismo, y no hay un conjunto de todos los conjuntos, porque siempre hay una etapa siguiente.

El segundo programa construye las primeras etapas, llamadas V₀, V₁, V₂, …, con conjuntos de Python que solo contienen otros conjuntos.

```python
# La salida de Zermelo: separar solo dentro de un conjunto ya dado
from itertools import combinations

def partes(A):
    A = list(A)
    return {frozenset(c) for k in range(len(A) + 1) for c in combinations(A, k)}

# 1. La jerarquía acumulativa: V0 = vacío, V(n+1) = subconjuntos de Vn
V = [frozenset()]
for n in range(4):
    V.append(frozenset(partes(V[-1])))
print("tamaños de V0 a V4:", [len(Vn) for Vn in V])

# 2. Ningún conjunto de la jerarquía se pertenece a sí mismo
print("¿algún x de V4 con x en x?", any(x in x for x in V[4]))

# 3. Separación de Zermelo: R_A = {x en A : x no está en x} existe, pero no está en A
for A in [V[2], V[3], V[4]]:
    R_A = frozenset(x for x in A if x not in x)
    print(len(A), "elementos; R_A == A:", R_A == A, "; R_A en A:", R_A in A)

# 4. Por eso no hay conjunto universal: cada etapa tiene algo que no contiene
print("¿V3 es elemento de V3?", V[3] in V[3], "  ¿V3 es elemento de V4?", V[3] in V[4])

# Salida:
# tamaños de V0 a V4: [0, 1, 2, 4, 16]
# ¿algún x de V4 con x en x? False
# 2 elementos; R_A == A: True ; R_A en A: False
# 4 elementos; R_A == A: True ; R_A en A: False
# 16 elementos; R_A == A: True ; R_A en A: False
# ¿V3 es elemento de V3? False   ¿V3 es elemento de V4? True
```

Las etapas crecen muy deprisa: 0, 1, 2, 4, 16 conjuntos, y la siguiente tendría 2 elevado a 16, es decir 65536. Cada etapa es el conjunto de los subconjuntos de la anterior, y por el teorema de Cantor siempre es mayor. Ningún conjunto de la jerarquía se contiene a sí mismo, así que, para cada etapa A, el conjunto de Russell de A, el de los elementos que no se contienen a sí mismos, es A entera. Y A no es elemento de sí misma: aparece por primera vez en la etapa siguiente. Esa es la solución de Zermelo vista desde dentro: la paradoja se convierte en la observación de que cada etapa deja algo para la siguiente.

## 11. Lo que la paradoja cambió

La paradoja tuvo consecuencias que van más allá de la teoría de conjuntos.

**Para el logicismo,** fue un golpe del que nunca se recuperó del todo en su forma original. La versión de Russell sobrevivió, pero con axiomas que no parecían lógicos. El neologicismo de la clase 06 es una manera de rescatar lo que se pudo, sustituyendo la ley V por el principio de Hume.

**Para la confianza en la intuición,** fue una lección dura. La comprensión irrestricta parecía tan evidente que nadie la había puesto en duda. Si una intuición así podía ser falsa, ¿cuáles más lo serían? Esta pregunta empujó a los matemáticos hacia la formalización estricta: escribir todos los supuestos y comprobar que no producen contradicciones.

**Para la lógica,** abrió el estudio de la autorreferencia. La estructura de la paradoja reapareció en los teoremas de incompletitud de Gödel, de 1931, en el problema de la parada de Turing, de 1936, y en la teoría de la verdad de Tarski, que mostró que ningún lenguaje suficientemente rico puede definir su propio predicado "verdadero". El módulo 04 estudia estas consecuencias.

**Para la filosofía,** marcó el nacimiento de una nueva manera de trabajar. La paradoja era un problema preciso, que se podía formular con exactitud y para el que se podían proponer soluciones comparables. El estilo de la filosofía analítica, con su atención a los argumentos y a los detalles, se formó en buena parte alrededor de este problema.

## 12. ¿Es la paradoja una paradoja?

Una última reflexión. En la versión del barbero vimos que la conclusión correcta es simplemente que no hay tal barbero. ¿Por qué no decir lo mismo de la clase R: que simplemente no existe?

La respuesta de Zermelo es exactamente esa: R no existe como conjunto. La paradoja deja de ser paradoja y se vuelve un teorema, como el teorema de Cantor. Lo que la hacía paradójica era un supuesto que ya no aceptamos: que toda propiedad bien definida determina una colección. Visto así, la paradoja no muestra que la lógica sea contradictoria, sino que una idea muy natural sobre las colecciones era falsa.

Pero queda algo inquietante. Muchos filósofos piensan que la noción de "todas las cosas" o "todos los conjuntos" tiene sentido, aunque no forme un conjunto. Cuando decimos "no existe el conjunto de todos los conjuntos", parece que estamos hablando de todos los conjuntos. Hay teorías, como las de clases propias de von Neumann, Bernays y Gödel, que distinguen entre conjuntos y "clases" demasiado grandes para ser conjuntos, y otras que intentan hablar con sentido de absolutamente todo. La pregunta de si se puede cuantificar sobre absolutamente todo sigue abierta, y es uno de los temas más difíciles de la filosofía de la lógica actual.

## 13. Ejercicios

1. Explica con tus palabras por qué la clase R no puede pertenecerse a sí misma ni dejar de pertenecerse.
2. ¿Es "corto" una palabra autológica, es decir, que tiene la propiedad que nombra? ¿Y "polisílabo"? ¿Y "monosílabo"?
3. En la versión del barbero, ¿qué pasa si el barbero es una mujer y la regla habla solo de los hombres de la aldea? ¿Desaparece la paradoja?
4. Repite el ejercicio de las cajas de la sección 5 con tres cajas, X, Y y Z, eligiendo tú su contenido. Comprueba que la lista de las cajas que no se contienen a sí mismas no coincide con ninguna.
5. Explica por qué, en la teoría de tipos, "x pertenece a x" no es falso sino mal formado. Da un ejemplo análogo en un lenguaje de programación.
6. Enuncia el axioma de separación de Zermelo y explica por qué no permite formar la clase R.
7. ¿Cuántos conjuntos tiene la etapa V₅ de la jerarquía acumulativa? ¿Y la etapa V₆? Expresa el segundo número como potencia de 2.
8. Frege menciona en una nota a Dedekind. ¿Por qué la paradoja afecta también a la construcción de Dedekind de los números naturales?
9. ¿En qué sentido la paradoja de Russell es un argumento diagonal? Describe la tabla y la diagonal.
10. ¿Por qué el programa de la sección 6 no "demuestra" una contradicción, sino que se queda dando vueltas? ¿Qué relación tiene esto con el problema de la parada?

## 14. Respuestas razonadas

1. Si R se perteneciera a sí misma, sería una de las clases que no se pertenecen a sí mismas, porque solo esas están en R; contradicción. Si no se perteneciera, cumpliría la condición para estar en R, y por tanto se pertenecería; contradicción otra vez.
2. "Corto" es corto, así que es autológico. "Polisílabo" tiene varias sílabas, así que es autológico. "Monosílabo" tiene cinco sílabas, así que no es monosílabo: es heterológico.
3. Sí desaparece: la barbera afeita a los hombres que no se afeitan a sí mismos, y la pregunta de quién la afeita a ella no está regulada por la regla. Esto muestra que la paradoja del barbero depende de que el barbero esté incluido en el dominio de la regla, igual que R está incluida entre las clases.
4. Por ejemplo, si X contiene a Y, Y contiene a Y, y Z contiene a X y a Z, las cajas que no se contienen son X; la lista "X" difiere de X porque contiene a X, de Y porque no contiene a Y, y de Z porque no contiene a Z. Cualquier elección da el mismo resultado: la lista difiere de cada caja en la caja misma.
5. En la teoría de tipos, "pertenece a" solo se puede escribir entre un objeto de un nivel y una clase del nivel siguiente. "x pertenece a x" pone el mismo objeto en los dos lugares, así que no respeta la regla; no es una afirmación falsa, sino una expresión que la gramática de la teoría no admite. Un ejemplo análogo es intentar sumar un número con una lista en un lenguaje con tipos estrictos: el compilador rechaza la expresión antes de ejecutarla.
6. El axioma dice que, dados un conjunto A y una propiedad P, existe el conjunto de los elementos de A que tienen P. Para formar R habría que tener un conjunto A que contuviera todos los conjuntos, y separar de él los que no se pertenecen a sí mismos. Como no hay tal A, solo se puede formar la versión relativa, que no es elemento de A.
7. V₅ tiene 2 elevado a 16, es decir 65536 conjuntos. V₆ tiene 2 elevado a 65536 conjuntos, un número de casi veinte mil cifras.
8. Dedekind construyó los números naturales a partir de "sistemas", que eran clases, y demostró que existe un sistema infinito usando la totalidad de todos los objetos posibles de su pensamiento. Esa es justamente la clase de totalidad que la paradoja muestra que no se puede formar sin restricciones.
9. La tabla tiene todas las clases en las filas y en las columnas, y en cada casilla se marca si la clase de la fila pertenece a la de la columna. La diagonal dice qué clases se pertenecen a sí mismas. Cambiar la diagonal da la descripción de R. Como en Cantor, R difiere de cada columna en la fila correspondiente, así que no puede ser ninguna columna; pero la tabla tenía todas las clases.
10. Porque el programa no deduce, sino que calcula: para saber si `R(R)` es verdadero necesita saber si `R(R)` es falso, y para eso necesita calcular `R(R)` otra vez. El cálculo nunca termina. Turing mostró que no hay un programa que decida en general si un cálculo termina, con un argumento de la misma forma: suponer que existe un detector y aplicarlo a un programa que hace lo contrario de lo que el detector predice sobre sí mismo.

## 15. Conexión con la investigación

Las paradojas de la teoría de conjuntos siguen siendo un tema de investigación activo. En filosofía de la lógica se discute si es posible cuantificar sobre absolutamente todo, y qué teoría de las clases propias es la correcta. En lógica, hay sistemas que admiten la comprensión irrestricta pero debilitan otras reglas, como las lógicas paraconsistentes, que toleran algunas contradicciones sin que todo se vuelva demostrable, y las teorías de conjuntos sin la regla de contracción, en las que la paradoja de Russell no se puede derivar.

En informática, la teoría de tipos que nació como respuesta a la paradoja se ha convertido en una de las bases de la investigación en lenguajes de programación. La teoría de tipos homotópica, desarrollada desde 2006 por Vladimir Voevodsky y otros, propone un fundamento de las matemáticas basado en tipos en lugar de conjuntos, y los asistentes de demostración que usan teorías de tipos, como Lean, Coq y Agda, se emplean cada vez más para verificar matemáticas y software. La jerarquía de universos de esos sistemas es, en esencia, la jerarquía de tipos de Russell, organizada para que la paradoja no pueda formularse.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Frege, *Grundgesetze der Arithmetik*, tomo II (1903), en el Centro de Digitalización de Gotinga (GDZ)](https://gdz.sub.uni-goettingen.de/id/PPN593233549) — el epílogo empieza en la página 253 (alemán).

**Gratuitos**

- [Irvine y Deutsch, "Russell's Paradox", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/russell-paradox/) — la paradoja, su historia y las respuestas (inglés).
- [Bagaria, "Set Theory", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/set-theory/) — los axiomas de Zermelo y la jerarquía acumulativa (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — incluye la paradoja y las respuestas logicistas (inglés).
