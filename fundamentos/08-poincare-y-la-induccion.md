---
title: "08 · Poincaré y la inducción"
layout: default
nav_order: 4
permalink: /fundamentos/poincare-y-la-induccion/
parent: "02 · La crisis de los fundamentos"
---
# 08 · Poincaré y la inducción: el razonamiento que pasa de lo finito a lo infinito

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** la clase 03 (Kant) y las clases 05 a 07 de este módulo.

**Herramientas:** una fila de fichas de dominó o de cartas paradas; papel y lápiz; Python recomendado.

## Cómo leer esta clase

Mientras Frege y Russell intentaban reducir la aritmética a la lógica, el matemático más influyente de su tiempo los observaba con escepticismo. Henri Poincaré pensaba que el logicismo estaba equivocado en su raíz, y que la paradoja de Russell no era un accidente, sino el síntoma de un error. Su objeción central es sencilla y profunda: todo razonamiento matemático que llega a una verdad general sobre los números usa la **inducción completa**, el principio de que si algo vale para el 1 y pasa de cada número al siguiente, vale para todos. Y la inducción, según Poincaré, no se puede demostrar con la lógica ni sacar de la experiencia. Es un juicio sintético a priori, como Kant decía, y expresa una capacidad del espíritu: la de concebir la repetición indefinida de un acto.

Las secciones 1 a 7 presentan a Poincaré, el principio de inducción, su análisis de por qué no es lógico ni empírico y su crítica a los logicistas. Haz el experimento del dominó de la sección 5 antes de correr el código. La sección 8 es la lectura: dos pasajes de *La ciencia y la hipótesis* y de *Ciencia y método*, traducidos del francés. Las secciones 9 a 12 presentan la segunda crítica de Poincaré, la de las definiciones "impredicativas", las paradojas de Richard y Berry, y el balance del módulo 02.

## Qué aprenderás

- Enunciar el principio de inducción completa y reconocerlo en demostraciones elementales.
- Distinguir, con Poincaré, entre verificar un caso particular y demostrar un teorema general.
- Reconstruir el argumento de Poincaré de que la inducción no es reducible a la lógica ni a la experiencia.
- Explicar por qué, según Poincaré, toda prueba de que un sistema de axiomas no tiene contradicciones usa la inducción, y qué tiene esto que ver con los teoremas de Gödel.
- Definir una definición impredicativa y reconocer la estructura de las paradojas de Richard y de Berry.
- Implementar en Python las definiciones recursivas de la suma y el producto, y comprobar sus leyes en miles de casos sin que eso sea una demostración.
- Situar a Poincaré entre Kant, el logicismo y el intuicionismo del módulo 03.

## 1. Poincaré

Henri Poincaré (1854–1912) fue, según muchos, el último matemático que dominó todas las ramas de las matemáticas de su tiempo. Nació en Nancy, en Francia, estudió en la Escuela Politécnica y en la Escuela de Minas, y pasó su carrera en la Universidad de París. Fundó la topología algebraica, descubrió el comportamiento caótico al estudiar el problema de los tres cuerpos, contribuyó a la teoría de la relatividad al mismo tiempo que Einstein, y escribió sobre casi todas las áreas de la física matemática. Su primo, Raymond Poincaré, fue presidente de Francia.

Poincaré también fue un divulgador extraordinario. Sus libros de filosofía de la ciencia, *La ciencia y la hipótesis* (1902), *El valor de la ciencia* (1905) y *Ciencia y método* (1908), se vendieron por decenas de miles y se tradujeron a muchas lenguas. Son libros escritos para un público culto, sin fórmulas difíciles, y siguen siendo de los mejores textos sobre cómo trabaja un matemático. En ellos defendió una posición que no es la de Kant ni la de los logicistas: para él, la geometría descansa en convenciones, elegidas libremente pero no arbitrariamente, mientras que la aritmética descansa en una intuición del espíritu, la de la repetición indefinida.

Es importante no exagerar su hostilidad hacia Cantor. A Poincaré se le atribuye con frecuencia una frase según la cual las generaciones futuras verían la teoría de conjuntos como una enfermedad de la que se había curado. Los historiadores no han encontrado esa frase en sus escritos, y su actitud real fue más matizada: usaba ideas de Cantor en su trabajo y criticaba solo algunos usos del infinito actual.

## 2. La pregunta de Poincaré

*La ciencia y la hipótesis* empieza con un dilema. Si las matemáticas son puramente deductivas, si todos sus teoremas se siguen de los axiomas por las reglas de la lógica, entonces son una inmensa tautología: miles de páginas que dicen, de maneras complicadas, que A es A. Y la lógica, como ya había dicho Kant, no puede enseñarnos nada nuevo. Pero si no son puramente deductivas, ¿de dónde viene su rigor perfecto?

Poincaré observa además que, al abrir cualquier libro de matemáticas, se ve a los autores generalizar todo el tiempo: pasar de un caso particular a uno más general. Eso parece inducción, el método de las ciencias experimentales, y no deducción. ¿Cómo puede una ciencia ir de lo particular a lo general y ser, al mismo tiempo, perfectamente rigurosa?

La respuesta de Poincaré es que el razonamiento matemático tiene una fuente de fecundidad que no está en la lógica: el razonamiento por recurrencia, o inducción completa.

## 3. Verificar no es demostrar

Poincaré empieza con un ejemplo de Leibniz, que quiso demostrar que 2 + 2 = 4. Supongamos definidos el 1 y la operación de sumar 1. Definimos 2 como 1 + 1, 3 como 2 + 1 y 4 como 3 + 1, y la operación de sumar 2 como sumar 1 dos veces. Entonces 2 + 2 es (2 + 1) + 1, que es 3 + 1, que es 4.

Poincaré no niega que esto sea correcto, ni que sea puramente lógico. Pero dice que cualquier matemático respondería que no es una demostración, sino una **verificación**. Hemos comparado dos definiciones y comprobado que coinciden; no hemos aprendido nada nuevo. Una verificación es estéril, porque su conclusión es solo una traducción de las premisas a otro lenguaje. Una demostración verdadera es fecunda, porque su conclusión es más general que sus premisas.

Cualquier afirmación particular, como 2 + 2 = 4 o 7 + 5 = 12, se puede verificar así, por un número finito de pasos lógicos. Pero las matemáticas no se ocupan de afirmaciones particulares. Un jugador de ajedrez que gana una partida, dice Poincaré, no crea una ciencia. Solo hay ciencia de lo general: de afirmaciones como "para todos los números a y b, a + b = b + a". Y esas no se pueden verificar una por una, porque hay infinitos casos.

## 4. La inducción completa

¿Cómo se demuestra, entonces, que a + b = b + a para todos los números? Poincaré lo explica con detalle. Primero se define la suma por recurrencia: sabiendo qué es x + 1, se define x + a como (x + (a − 1)) + 1. Esta definición, observa, no es una sola definición, sino una infinidad: cada una tiene sentido solo cuando se conoce la anterior. Después se demuestran las leyes de la suma con el mismo esquema. Se prueba que la ley vale para el 1. Se prueba que, si vale para un número, vale para el siguiente. Y se concluye que vale para todos.

Ese es el **principio de inducción completa**. Poincaré lo descompone en una cascada de silogismos:

- El teorema es verdadero para el 1.
- Si es verdadero para el 1, es verdadero para el 2. Luego es verdadero para el 2.
- Si es verdadero para el 2, es verdadero para el 3. Luego es verdadero para el 3.
- Y así sucesivamente.

Cada conclusión sirve de premisa al siguiente silogismo, y todas las premisas generales se resumen en una sola: si el teorema vale para n − 1, vale para n. La inducción condensa una infinidad de silogismos en una fórmula de pocas líneas.

Aquí está el núcleo del argumento. Para probar el teorema para el número 6, bastan cinco silogismos de la cascada; para el 10, nueve; para cualquier número, por grande que sea, un número finito, y la verificación es puramente lógica. Pero por lejos que vayamos, nunca llegamos al teorema general, que vale para todos los números. Para eso haría falta una infinidad de silogismos, y la lógica sola, que procede paso a paso, no puede recorrerla. La inducción es el instrumento que permite pasar de lo finito a lo infinito.

## 5. Ejemplo a mano: el dominó

Pon una fila de fichas de dominó paradas, cerca unas de otras. Antes de tocarlas, convéncete de dos cosas. Primera: si empujas la primera, cae. Segunda: si cualquier ficha cae, tumba a la siguiente. Con eso sabes, sin mirar, que caerán todas. Empuja la primera y compruébalo.

Ahora imagina una fila infinita de fichas. Las dos condiciones siguen valiendo, pero ya no puedes comprobar el resultado mirando: nunca verías caer la última, porque no hay última. Y sin embargo estás tan seguro de que caen todas como lo estabas con la fila finita. ¿De dónde sale esa seguridad? No de la experiencia, porque nunca has visto una fila infinita. Tampoco, dice Poincaré, de la lógica, porque la lógica solo te deja pasar de una ficha a la siguiente, una vez cada vez. Sale de que te sabes capaz de repetir el mismo acto indefinidamente.

Para el segundo ejercicio, demuestra por inducción que la suma 1 + 2 + … + n es igual a n(n + 1)/2. Para n = 1 la fórmula da 1. Si vale para n, entonces la suma hasta n + 1 es n(n + 1)/2 + (n + 1), que es (n + 1)(n + 2)/2: vale para n + 1. Nota cuál de los dos pasos fue puro cálculo y en cuál está la inducción.

## 6. Ejemplo en Python sin dependencias

El programa define la suma y el producto exactamente como Poincaré: la suma a partir de la operación de sumar 1, y el producto a partir de la suma, con definiciones recursivas. Después cuenta cuántas aplicaciones de la definición usa cada cálculo y comprueba las leyes asociativa, conmutativa y distributiva para todos los números hasta 30.

```python
# Poincaré: definir la suma "por recurrencia" y comprobar sus leyes caso por caso
def mas_uno(x):
    return x + 1                      # Poincaré supone conocida la operación x + 1

def suma(x, a):                       # x + a = [x + (a − 1)] + 1, con x + 1 conocida
    return mas_uno(x) if a == 1 else mas_uno(suma(x, a - 1))

def producto(a, b):                   # a × 1 = a ;  a × b = [a × (b − 1)] + a
    return a if b == 1 else suma(producto(a, b - 1), a)

print(suma(2, 2), suma(7, 5), producto(6, 7))

# La "cascada de silogismos": cuántos pasos de la definición usa cada cálculo
def pasos_suma(x, a):
    return 1 if a == 1 else 1 + pasos_suma(x, a - 1)
print([pasos_suma(2, a) for a in (2, 6, 10, 100)])

# Verificar las leyes para todos los casos hasta N: muchos casos, ninguna demostración
N = 30
casos = range(1, N + 1)
asociativa = all(suma(a, suma(b, c)) == suma(suma(a, b), c) for a in casos for b in casos for c in casos)
conmutativa = all(suma(a, b) == suma(b, a) for a in casos for b in casos)
distributiva = all(producto(suma(a, b), c) == suma(producto(a, c), producto(b, c))
                   for a in casos for b in casos for c in range(1, 11))
print(asociativa, conmutativa, distributiva, "en", N ** 3 + N ** 2 + 10 * N ** 2, "casos")

# Salida:
# 4 12 42
# [2, 6, 10, 100]
# True True True en 36900 casos
```

La definición recursiva da 2 + 2 = 4, 7 + 5 = 12 y 6 × 7 = 42, como se esperaba. Calcular 2 + 100 usa la definición cien veces: es la cascada de Poincaré, ejecutada. Y las tres leyes valen en 36900 casos. Pero el programa, con toda su paciencia, no ha demostrado ninguna ley: ha hecho 36900 verificaciones, cada una tan estéril como la de 2 + 2 = 4. Si quisiéramos más confianza, podríamos subir N a mil o a un millón, y seguiríamos igual de lejos del teorema general. Es exactamente el abismo del que habla Poincaré.

## 7. Por qué importa para programar

La inducción completa es, probablemente, el principio matemático que más usan los programadores sin saberlo.

**Recursión e inducción.** Una función recursiva, como `suma` en el programa, es una definición por recurrencia en el sentido de Poincaré: el caso base y el paso que reduce cada caso al anterior. Demostrar que una función recursiva es correcta es casi siempre una demostración por inducción: se prueba que funciona en el caso base y que, si funciona para n − 1, funciona para n. La correspondencia es tan exacta que en los asistentes de demostración, como Lean o Coq, el principio de inducción se genera automáticamente a partir de la definición de cada tipo de datos.

**Invariantes de ciclos.** Para probar que un ciclo `while` hace lo que debe, se usa un invariante: una propiedad que vale antes de la primera vuelta y que, si vale al principio de una vuelta, vale al final. Por inducción, vale al terminar. Es la cascada de silogismos de Poincaré, con vueltas en lugar de números.

**Inducción estructural.** La inducción no se limita a los números. En programación se usa sobre listas, árboles, expresiones y cualquier estructura definida recursivamente: si una propiedad vale para la lista vacía y pasa de una lista a la que tiene un elemento más, vale para todas las listas. Poincaré no la conocía en esta forma, pero su análisis se aplica igual.

**Pruebas frente a verificación.** El programa de la sección 6 es lo que hace un conjunto de pruebas de software: verifica muchos casos. La sección 7 de la clase 04 discutió por qué eso no basta. Poincaré dio la razón exacta: entre muchos casos y todos los casos hay un salto que ninguna cantidad de casos llena, y solo la inducción lo cruza.

## 8. Lectura: Poincaré, La ciencia y la hipótesis y Ciencia y método

**Contexto.** El primer pasaje es del capítulo 1 de *La ciencia y la hipótesis* (1902), titulado "Sobre la naturaleza del razonamiento matemático", que Poincaré había publicado antes como artículo, en 1894. El segundo es del capítulo 4 del libro II de *Ciencia y método* (1908), "Las lógicas nuevas", que recoge artículos de 1905 y 1906 en los que Poincaré discutía con los logicistas, sobre todo con Louis Couturat, el divulgador francés de Russell. Poincaré llama "logísticos" a los partidarios de reducir las matemáticas a la lógica. En el segundo pasaje discute un argumento que se podría usar para probar que un sistema de axiomas no lleva a contradicciones. "Mayor" y "menor" son las dos premisas de un silogismo: la general y la particular. Los números romanos de los pasajes son los apartados de Poincaré.

> V. El carácter esencial del razonamiento por recurrencia es que contiene, condensados por así decirlo en una fórmula única, una infinidad de silogismos. […] Si, en lugar de mostrar que nuestro teorema es verdadero para todos los números, solo queremos hacer ver que es verdadero para el número 6, por ejemplo, nos bastará establecer los 5 primeros silogismos de nuestra cascada; nos harían falta 9 si quisiéramos demostrar el teorema para el número 10; nos harían falta más todavía para un número mayor; pero por grande que sea ese número, siempre terminaríamos por alcanzarlo, y la verificación analítica sería posible. Y sin embargo, por lejos que fuéramos así, nunca nos elevaríamos hasta el teorema general, aplicable a todos los números, que es el único que puede ser objeto de ciencia. Para llegar a él haría falta una infinidad de silogismos, habría que franquear un abismo que la paciencia del analista, reducido a los solos recursos de la lógica formal, nunca logrará colmar. […]
>
> Un jugador de ajedrez puede combinar cuatro jugadas, cinco jugadas de antemano, pero, por extraordinario que se le suponga, nunca preparará más que un número finito; si aplica sus facultades a la aritmética, no podrá percibir sus verdades generales por una sola intuición directa; para llegar al más pequeño teorema, no podrá prescindir de la ayuda del razonamiento por recurrencia, porque es un instrumento que permite pasar de lo finito a lo infinito. […]
>
> VI. […] No se puede, pues, escapar a esta conclusión: la regla del razonamiento por recurrencia es irreductible al principio de contradicción. Esta regla tampoco puede venirnos de la experiencia; lo que la experiencia podría enseñarnos es que la regla es verdadera para los diez, para los cien primeros números, por ejemplo; no puede alcanzar la serie indefinida de los números, sino solo una porción más o menos larga, pero siempre limitada, de esa serie. Ahora bien, si solo se tratara de eso, el principio de contradicción bastaría; nos permitiría siempre desarrollar tantos silogismos como quisiéramos; solo cuando se trata de encerrar una infinidad de ellos en una sola fórmula, solo ante el infinito fracasa ese principio, y es también ahí donde la experiencia se vuelve impotente. Esta regla, inaccesible a la demostración analítica y a la experiencia, es el verdadero tipo del juicio sintético a priori. […] ¿Por qué, pues, este juicio se nos impone con una evidencia irresistible? Porque no es más que la afirmación de la potencia del espíritu, que se sabe capaz de concebir la repetición indefinida de un mismo acto en cuanto ese acto es posible una vez. El espíritu tiene de esa potencia una intuición directa, y la experiencia no puede ser para él más que una ocasión de servirse de ella y, por ahí, de tomar conciencia de ella.
>
> — Henri Poincaré, *La Science et l'Hypothèse*, París, Flammarion, 1902, primera parte, capítulo I, apartados V y VI (traducción propia desde el francés)
>
> III. ¿Podrían considerarse estos principios como definiciones disfrazadas? Para eso haría falta tener el medio de demostrar que no implican contradicción. Habría que establecer que, por lejos que se prosiga la serie de las deducciones, nunca se estará expuesto a contradecirse. Se podría intentar razonar como sigue: podemos verificar que las operaciones de la nueva lógica, aplicadas a premisas exentas de contradicción, solo pueden dar consecuencias igualmente exentas de contradicción. Si, pues, después de n operaciones no hemos encontrado contradicciones, tampoco las encontraremos después de la n + 1. Es, pues, imposible que haya un momento en que la contradicción empiece, lo que muestra que nunca la encontraremos. ¿Tenemos derecho a razonar así? No, porque eso sería hacer inducción completa; y el principio de inducción completa, recordémoslo bien, todavía no lo conocemos. […]
>
> XIII. En resumen, los señores Russell y Hilbert han hecho, uno y otro, un esfuerzo vigoroso; han escrito, uno y otro, un libro lleno de puntos de vista originales, profundos y a menudo muy justos. Esos dos libros nos darán mucho que pensar y tenemos mucho que aprender de ellos. Entre sus resultados, algunos, incluso muchos, son sólidos y están destinados a perdurar. Pero decir que han zanjado definitivamente el debate entre Kant y Leibniz y arruinado la teoría kantiana de las matemáticas es evidentemente inexacto. No sé si realmente creyeron haberlo hecho, pero, si lo creyeron, se equivocaron.
>
> — Henri Poincaré, *Science et méthode*, París, Flammarion, 1908, libro II, capítulo IV, apartados III y XIII (traducción propia desde el francés)

**Preguntas guía.**

1. ¿Por qué, según Poincaré, el principio de contradicción basta para probar un teorema para el número 6 o para el número 10, pero no para todos los números?
2. ¿Qué papel juega el ejemplo del jugador de ajedrez? ¿Es un buen ejemplo? ¿Qué diría Poincaré de una computadora que juega ajedrez?
3. Poincaré dice que la inducción no puede venir de la experiencia. ¿Qué respondería Mill, de la clase 04?
4. En el segundo pasaje, ¿qué argumento quiere rechazar Poincaré, y por qué dice que es circular?
5. ¿Qué quiere decir Poincaré con que los logicistas no han "zanjado el debate entre Kant y Leibniz"? ¿Quién defendía qué en ese debate?

**Comentario.** El primer pasaje es el núcleo de la filosofía de la aritmética de Poincaré, y su fuerza está en la precisión con que separa lo que la lógica puede hacer de lo que no. No dice que la inducción sea misteriosa, ni que la lógica sea inútil. Dice algo exacto: cada caso particular de un teorema inductivo se puede obtener por lógica pura, en un número finito de pasos, y lo que la lógica no da es el paso de todos los casos particulares a la ley general. Ese paso es el que contiene el infinito, y para Poincaré es ahí, y no en la intuición espacial de Kant, donde está lo sintético a priori de la aritmética.

La explicación que da de la evidencia de la inducción es psicológica en un sentido especial. Poincaré no dice que creamos en la inducción por costumbre, como Hume diría de la inducción física, sino que la inducción expresa una capacidad que el espíritu se conoce a sí mismo: la de repetir un acto sin fin. La diferencia con la inducción de las ciencias físicas, que Poincaré marca a continuación en el mismo capítulo, es que esta depende de un orden del universo exterior, que podría fallar, mientras que la inducción matemática solo depende de nosotros. Esta idea, que el infinito de las matemáticas es el de una capacidad y no el de una totalidad, es casi la del infinito potencial de Aristóteles, y la retomará Brouwer en el módulo 03.

El segundo pasaje anticipa, casi veinticinco años antes, uno de los resultados más importantes del siglo XX. Poincaré observa que la manera natural de probar que un sistema de axiomas no produce contradicciones, "si no hay contradicción en el paso n, tampoco en el n + 1", es una inducción. Pero la inducción es justamente uno de los principios cuya legitimidad se discute. Así que la prueba de consistencia usaría lo que pretende justificar. Hilbert, como veremos en el módulo 03, intentó escapar del círculo con una prueba de consistencia que usara solo una forma muy restringida de razonamiento, la "finitaria". En 1931, el segundo teorema de incompletitud de Gödel mostró que, para sistemas suficientemente fuertes, eso es imposible: un sistema así no puede demostrar su propia consistencia. La intuición de Poincaré resultó tener una versión exacta.

El párrafo final es una advertencia elegante. Poincaré reconoce el valor de Russell y de Hilbert, y les concede que muchos de sus resultados perdurarán. Lo que no les concede es la victoria filosófica: haber mostrado que las matemáticas son lógica y que Kant estaba equivocado. En el debate entre Leibniz, para quien las verdades matemáticas son analíticas, y Kant, para quien son sintéticas, Poincaré se pone del lado de Kant, aunque cambiando la razón: lo sintético no está en la intuición del espacio y del tiempo, sino en la intuición de la repetición.

## 9. La segunda crítica: las definiciones impredicativas

La paradoja de Russell no fue la única. Entre 1897 y 1906 aparecieron varias más, y en 1905 y 1906 Poincaré propuso un diagnóstico común: todas usan definiciones **impredicativas**. El término lo había introducido Russell, pero fue Poincaré quien lo convirtió en una tesis.

Una definición es impredicativa cuando define un objeto mencionando una totalidad a la que ese mismo objeto pertenece. La clase de Russell es un ejemplo: se define como la clase de todas las clases que no se pertenecen a sí mismas, y ella misma es una de esas clases. Definir algo por referencia a una totalidad que lo incluye, dice Poincaré, es un **círculo vicioso**: la totalidad no está completa hasta que el objeto está definido, y el objeto no está definido hasta que la totalidad está completa. Russell adoptó el mismo diagnóstico y lo llamó el principio del círculo vicioso: ninguna totalidad puede contener miembros definidos en términos de ella misma.

Dos paradojas de la época lo ilustran muy bien.

**La paradoja de Richard (1905).** Jules Richard, un profesor de liceo francés, consideró todas las frases del francés que definen un número real entre 0 y 1. Son numerables, porque las frases son textos finitos. Póngalas en fila y aplique la diagonal de Cantor: el número cuyo enésimo decimal difiere del enésimo decimal del enésimo número definido. Ese número está definido por una frase, la que acabo de escribir, así que debería estar en la fila; pero por la diagonal no está. Poincaré explicó que la frase diagonal se refiere a la totalidad de las frases definitorias, incluida ella misma: es impredicativa.

**La paradoja de Berry (1906).** Russell la publicó atribuyéndola a G. G. Berry, un bibliotecario de Oxford. Hay un número finito de frases con menos de cien letras, así que solo pueden definir un número finito de números naturales. Por tanto existe "el menor número que no se puede definir con menos de cien letras". Pero esa frase tiene menos de cien letras, y lo define.

El segundo programa construye un lenguaje de juguete donde se puede ver la paradoja de Berry en pequeño.

```python
# Berry y Richard: "el menor número que no se puede definir con pocas palabras"
from itertools import product

# Un lenguaje de juguete: expresiones con cifras 1 a 9, "+" y "*", evaluadas de izquierda a derecha
simbolos = "123456789+*"

def valor(expr):
    if expr[0] in "+*" or expr[-1] in "+*" or "++" in expr or "**" in expr or "+*" in expr or "*+" in expr:
        return None
    total, op, num = 0, "+", ""
    for ch in expr + "+":
        if ch.isdigit():
            num += ch
        else:
            total = total + int(num) if op == "+" else total * int(num)
            op, num = ch, ""
    return total

definibles = set()
for largo in range(1, 5):
    for expr in product(simbolos, repeat=largo):
        v = valor("".join(expr))
        if v is not None:
            definibles.add(v)
    menor = next(n for n in range(1, 10 ** 6) if n not in definibles)
    print(f"con {largo} símbolo{'s' if largo > 1 else ''} se definen {len(definibles)} números; el menor no definible es {menor}")

# La paradoja aparece cuando el lenguaje puede hablar de su propia definibilidad:
frase = "el menor número que no se puede definir con menos de cien letras"
print(len(frase.replace(" ", "")), "letras para definir un número que no se puede definir con menos de cien")

# Salida:
# con 1 símbolo se definen 9 números; el menor no definible es 10
# con 2 símbolos se definen 90 números; el menor no definible es 10
# con 3 símbolos se definen 823 números; el menor no definible es 50
# con 4 símbolos se definen 7463 números; el menor no definible es 109
# 52 letras para definir un número que no se puede definir con menos de cien
```

En el lenguaje de juguete, con cifras del 1 al 9 y las operaciones de suma y producto, se puede calcular exactamente qué números se definen con pocos símbolos. Con uno o dos símbolos, el menor número no definible es el 10, porque no hay cero; con tres, el 50; con cuatro, el 109. No hay ninguna paradoja, porque el lenguaje de juguete no tiene manera de hablar de lo que él mismo puede definir. La paradoja aparece solo en la última línea, cuando usamos el español, que sí puede hablar de su propia definibilidad: 52 letras bastan para nombrar un número que, por hipótesis, no se puede nombrar con menos de cien. La lección es la de Poincaré: el problema no es la aritmética, sino un lenguaje que se refiere a la totalidad de sus propias definiciones.

## 10. El problema de las impredicativas útiles

La crítica de Poincaré tenía un costo enorme. Muchas definiciones de las matemáticas ordinarias son impredicativas. La más importante es la del **supremo** de un conjunto de números reales: el menor de los números que son mayores o iguales que todos los del conjunto. Se define mencionando la totalidad de las cotas superiores, a la que el supremo mismo pertenece. Sin supremos no hay análisis: ni límites, ni continuidad, ni el teorema del valor intermedio en su forma usual.

Zermelo respondió en 1908 que no hay ningún círculo vicioso. Una definición impredicativa no crea el objeto, sino que lo señala entre los que ya existen. Decir "el hombre más alto de la sala" menciona a todos los que están en la sala, incluido el más alto, y no tiene nada de circular. Para Zermelo, que pensaba que los conjuntos existen independientemente de nosotros, la objeción de Poincaré solo tenía fuerza si se creía que definir es construir.

Y ese es exactamente el punto. La crítica de las impredicativas depende de una imagen de las matemáticas como construcción: si los objetos matemáticos se crean al definirlos, no se puede usar en la definición una totalidad que todavía no existe. Si los objetos ya existen, como pensaban Cantor, Frege y Zermelo, la definición solo los describe. La disputa sobre las impredicativas es, en el fondo, la disputa entre el platonismo y el constructivismo.

Hermann Weyl, en *El continuo* de 1918, intentó reconstruir el análisis sin definiciones impredicativas, y mostró que se puede llegar bastante lejos. En la segunda mitad del siglo XX, Solomon Feferman y otros determinaron con precisión hasta dónde llegan las matemáticas "predicativas", y descubrieron que una parte sorprendentemente grande de las matemáticas aplicadas cabe en ellas.

## 11. Poincaré en el mapa

Poincaré ocupa una posición propia, que no coincide con ninguna de las que hemos visto.

Contra los logicistas, sostiene que la aritmética no es lógica: depende de la inducción, que es sintética a priori. En esto está más cerca de Kant que de Frege, aunque cambia la intuición del tiempo por la intuición de la repetición.

Contra Kant, sostiene que la geometría no es sintética a priori, sino convencional: las geometrías no euclidianas muestran que podemos elegir entre varias, y elegimos la euclidiana porque es la más cómoda, no porque sea la verdadera. En la introducción de *La ciencia y la hipótesis* lo dice con una imagen: nuestras convenciones son como los decretos de un príncipe absoluto, pero sabio, que consulta a su consejo.

Contra Cantor, no rechaza el infinito, pero desconfía de las totalidades infinitas acabadas y de las definiciones que se refieren a ellas. En esto anticipa el intuicionismo de Brouwer, aunque sin su radicalidad: Poincaré nunca propuso abandonar la lógica clásica.

Y contra todos, defiende el papel de la intuición en la invención matemática. En un famoso capítulo de *Ciencia y método*, "La invención matemática", describe cómo encontró la solución de un problema al subir a un autobús, sin estar pensando en él, y sostiene que la lógica sirve para demostrar, pero la intuición sirve para descubrir.

## 12. Balance del módulo 02

El módulo 02 contó una historia en cuatro actos. Cantor mostró que el infinito actual se puede tratar matemáticamente y que hay infinitos de distintos tamaños. Frege intentó fundar la aritmética en la lógica pura, definiendo los números como extensiones de conceptos. Russell encontró que la noción de extensión, usada sin restricciones, es contradictoria. Y Poincaré diagnosticó la contradicción como un círculo vicioso y defendió que la aritmética necesita algo que la lógica no da: la intuición de la repetición indefinida.

Al terminar esta historia, a principios del siglo XX, quedaban tres caminos abiertos, que son los tres programas del módulo siguiente. El **logicismo**, reformado por Russell y Whitehead en los *Principia Mathematica*. El **formalismo** de Hilbert, que acepta el infinito de Cantor como un instrumento y quiere asegurar su consistencia con una prueba finitaria, precisamente la prueba que Poincaré había declarado circular. Y el **intuicionismo** de Brouwer, que lleva la crítica de Poincaré hasta el final y reconstruye las matemáticas sin totalidades infinitas acabadas y sin la ley del tercero excluido.

## 13. Ejercicios

1. Explica con tus palabras la diferencia entre verificar y demostrar, con el ejemplo de 2 + 2 = 4.
2. Demuestra por inducción que la suma de los primeros n números impares es n². Señala el caso base y el paso inductivo.
3. Usa la definición de Poincaré, x + a = (x + (a − 1)) + 1, para calcular 3 + 3 paso a paso. ¿Cuántas veces aplicaste la definición?
4. ¿Por qué el programa de la sección 6 no demuestra la ley conmutativa, aunque la compruebe en 900 casos?
5. Demuestra por inducción que todo número natural mayor o igual que 2 tiene un divisor primo. ¿Qué forma de inducción necesitas?
6. Explica por qué el argumento "si no hay contradicción después de n deducciones, tampoco después de n + 1" es una inducción.
7. Da un ejemplo de definición impredicativa de la vida cotidiana y explica por qué no parece problemática.
8. Explica la paradoja de Richard con tus palabras. ¿Qué tiene en común con el argumento diagonal de Cantor?
9. En el lenguaje de juguete de la sección 9, ¿cómo se definiría el 10 con tres símbolos? ¿Y el 50 con cuatro?
10. Poincaré dice que la inducción "es la afirmación de la potencia del espíritu". ¿Qué tendría que pensar sobre las matemáticas alguien que estuviera de acuerdo? ¿Y alguien como Frege?

## 14. Respuestas razonadas

1. Verificar que 2 + 2 = 4 consiste en comparar definiciones: 2 + 2 es (2 + 1) + 1 por la definición de sumar 2, que es 3 + 1 por la definición del 3, que es 4 por la definición del 4. No se aprende nada que no estuviera en las definiciones. Demostrar es probar algo general, como que a + b = b + a para todos los números, que no se puede obtener comparando definiciones de casos particulares.
2. Caso base: para n = 1, la suma es 1, que es 1². Paso inductivo: si 1 + 3 + … + (2n − 1) = n², la suma siguiente agrega 2n + 1, y n² + 2n + 1 = (n + 1)². Por inducción, la fórmula vale para todo n.
3. 3 + 3 = (3 + 2) + 1; 3 + 2 = (3 + 1) + 1 = 4 + 1 = 5; luego 3 + 3 = 5 + 1 = 6. La definición se aplicó dos veces, para sumar 3 y para sumar 2; sumar 1 es la operación que se supone conocida.
4. Porque comprobar 900 casos solo establece la ley para los números hasta 30. Para cualquier par mayor, el programa no dice nada. Una demostración tiene que valer para todos los pares, y eso requiere un argumento por inducción, no más casos.
5. Si n es primo, él mismo es un divisor primo. Si no, n = a × b con a y b menores que n y mayores que 1; por la hipótesis de inducción, a tiene un divisor primo, que también divide a n. Se necesita la inducción "fuerte": suponer que la propiedad vale para todos los números menores que n, no solo para n − 1.
6. Porque tiene la forma de una inducción sobre el número de deducciones: el caso base es que los axiomas no tienen contradicción, y el paso es que, si no hay contradicción después de n deducciones, tampoco la hay después de n + 1. Concluir "nunca habrá contradicción" es aplicar el principio de inducción.
7. "La persona más alta del salón" es impredicativa, porque se define con referencia a la totalidad de las personas del salón, que incluye a esa persona. No parece problemática porque las personas existen antes de la definición; la definición solo elige a una de ellas, como decía Zermelo.
8. Las frases que definen números reales entre 0 y 1 son numerables; se ponen en fila y se construye, por la diagonal, un número que difiere de todos los definidos. Pero ese número queda definido por una frase, la que describe la construcción diagonal, así que debería estar en la fila. Como en Cantor, la diagonal produce algo que no está en la lista; la diferencia es que aquí la lista pretendía contener todo lo definible, incluida la frase diagonal.
9. El 10 se define con tres símbolos, por ejemplo como `1+9` o como `2*5`. Con cuatro símbolos, el 50 se obtiene como `41+9`, como `49+1` o como `25*2`. Hay que tener en cuenta que el programa evalúa de izquierda a derecha, sin dar prioridad al producto, así que `1+7*7` vale 56 y no 50.
10. Quien esté de acuerdo tendría que pensar que las matemáticas dependen, en su base, de una capacidad de la mente humana, y que una inteligencia sin esa capacidad no podría tener aritmética. Frege respondería que eso confunde lo psicológico con lo lógico: lo que nos hace creer en la inducción es una cuestión psicológica, pero lo que la hace verdadera es una ley lógica, y él intentó demostrarla a partir de su definición de número natural, como "lo que hereda toda propiedad hereditaria a partir del cero".

## 15. Conexión con la investigación

La pregunta de Poincaré sobre el estatus de la inducción sigue viva. En lógica matemática, la **matemática inversa**, desarrollada desde los años setenta por Harvey Friedman y Stephen Simpson, mide exactamente qué principios, entre ellos formas de inducción y de definiciones impredicativas, hacen falta para demostrar cada teorema de las matemáticas ordinarias. Uno de sus resultados es que una gran parte del análisis y del álgebra se puede hacer en sistemas muy débiles, mucho más cerca del ideal predicativo de Poincaré y Weyl de lo que se creía.

En filosofía, el **predicativismo** tiene defensores contemporáneos, y la discusión sobre si las definiciones impredicativas son legítimas está ligada a la del platonismo, como vimos en la sección 10. En informática, la inducción es la herramienta central de la verificación de programas, y los asistentes de demostración generan principios de inducción para cada tipo de datos que se define. Algunos de ellos, como Agda, admiten solo definiciones predicativas en sus universos más bajos, por razones que Poincaré habría entendido de inmediato.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Poincaré, *La Science et l'Hypothèse*, texto completo en Wikisource](https://fr.wikisource.org/wiki/La_Science_et_l%E2%80%99Hypoth%C3%A8se/Texte_entier) — el capítulo 1 de la primera parte (francés).
- [Poincaré, *Science et méthode*, libro II, capítulo IV, en Wikisource](https://fr.wikisource.org/wiki/Science_et_m%C3%A9thode/Livre_II,_%C2%A7_IV) — "Les logiques nouvelles" (francés).

**Gratuitos**

- [Folina, "Poincaré's Philosophy of Mathematics", *Internet Encyclopedia of Philosophy*](https://iep.utm.edu/poi-math/) — panorama de la filosofía de las matemáticas de Poincaré (inglés).
- [Linnebo, "Predicative and Impredicative Definitions", *Internet Encyclopedia of Philosophy*](https://iep.utm.edu/predicat/) — la distinción y su historia (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — incluye a Poincaré entre los críticos del logicismo (inglés).
