---
title: "05 · Cantor y el argumento diagonal"
layout: default
nav_order: 1
permalink: /fundamentos/cantor-y-el-argumento-diagonal/
parent: "02 · La crisis de los fundamentos"
---
# 05 · Cantor y el argumento diagonal: hay infinitos más grandes que otros

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** el módulo 01, sobre todo la clase 02, sobre Aristóteles y el infinito potencial.

**Herramientas:** papel cuadriculado y lápiz; Python recomendado.

## Cómo leer esta clase

Aristóteles había enseñado que el infinito solo existe en potencia: siempre se puede contar un número más, pero nunca hay una totalidad infinita terminada. Durante más de dos mil años casi todos los matemáticos estuvieron de acuerdo. Georg Cantor fue el primero que trató los conjuntos infinitos como objetos completos, los comparó entre sí y descubrió que no todos son del mismo tamaño. Su descubrimiento abrió una rama nueva de las matemáticas, la teoría de conjuntos, que en pocas décadas se convirtió en el lenguaje común de casi todas las demás. También abrió la crisis de los fundamentos que ocupa este módulo.

Las secciones 1 a 7 explican qué significa que dos conjuntos tengan "el mismo tamaño", cómo se cuentan conjuntos infinitos y por qué los números reales no se pueden contar. Haz a mano la tabla de la sección 5 antes de correr el código. La sección 8 es la lectura más completa del curso hasta ahora: el artículo de Cantor de 1891 en el que presentó el argumento diagonal, traducido entero del alemán. Son menos de cuatro páginas, y cambiaron la historia de las matemáticas. Las secciones 9 a 12 discuten la recepción de Cantor, la hipótesis del continuo y la familia de argumentos diagonales que llega hasta la computación.

## Qué aprenderás

- Definir cuándo dos conjuntos tienen la misma potencia, o el mismo cardinal, mediante correspondencias uno a uno.
- Mostrar que los pares, los enteros y las fracciones son numerables, es decir, que se pueden poner en fila.
- Reconstruir el argumento diagonal de 1891 y explicar por qué prueba que las sucesiones infinitas de dos símbolos no son numerables.
- Enunciar el teorema de Cantor: ningún conjunto tiene tantos elementos como el conjunto de sus subconjuntos.
- Comprobar con programas, en casos finitos, las construcciones del argumento.
- Situar el infinito actual de Cantor frente al infinito potencial de Aristóteles y frente a las objeciones de Kronecker.
- Reconocer la estructura diagonal en la paradoja de Russell, en el problema de la parada y en los teoremas de Gödel.

## 1. Cantor y su época

Georg Cantor nació en San Petersburgo en 1845 y se mudó de niño a Alemania. Estudió en Berlín con Weierstrass y Kronecker, y pasó toda su carrera en la Universidad de Halle, una universidad pequeña donde nunca consiguió el puesto en Berlín que deseaba. Murió en Halle en 1918. Su vida estuvo marcada por largos periodos de depresión, que sus biógrafos han relacionado en parte con la hostilidad que encontró su obra.

Cantor llegó al infinito por un problema muy concreto: las series trigonométricas, la representación de funciones como sumas infinitas de senos y cosenos. Para estudiar en qué puntos una de esas series puede comportarse mal, tuvo que considerar conjuntos de puntos cada vez más complicados, y en algún momento empezó a preguntarse por los conjuntos mismos. Entre 1874 y 1897 publicó una serie de artículos que fundaron la teoría de conjuntos. El de 1874 probó que los números algebraicos se pueden contar y los reales no. En 1877 descubrió que un cuadrado tiene tantos puntos como uno de sus lados, un resultado que le pareció tan increíble que escribió a Dedekind, en francés, que lo veía pero no lo creía. En 1883 publicó los *Fundamentos de una teoría general de las multiplicidades*, con su defensa filosófica del infinito actual. Y en 1891, en la primera reunión de la Sociedad Matemática Alemana, que él mismo había ayudado a fundar y que presidía, presentó el argumento diagonal.

## 2. ¿Qué significa "del mismo tamaño"?

Para saber si en un salón hay tantas sillas como alumnos, no hace falta contar unas y otros. Basta pedir a los alumnos que se sienten: si no sobran sillas ni alumnos, hay tantas como ellos. Esta idea, la de emparejar los elementos de dos colecciones uno a uno sin que sobre ninguno, es anterior a los números: los pastores que contaban ovejas con piedritas la usaban sin saber contar.

Cantor la convirtió en definición. Dos conjuntos tienen la misma **potencia**, o el mismo **cardinal**, si existe una correspondencia uno a uno entre ellos: una manera de emparejar cada elemento del primero con exactamente uno del segundo, de modo que cada elemento del segundo quede emparejado con exactamente uno del primero. Para conjuntos finitos, esto coincide con tener el mismo número de elementos. Para conjuntos infinitos, produce sorpresas.

La primera sorpresa es la que Galileo había observado en 1638, como vimos en la clase 02: los números pares se pueden emparejar con todos los naturales, mandando el 1 al 2, el 2 al 4, el 3 al 6, y así. No sobra ninguno de los dos lados. Galileo concluyó que las palabras "mayor", "menor" e "igual" no se aplican a lo infinito. Cantor concluyó lo contrario: se aplican, pero lo que caracteriza a un conjunto infinito es justamente que puede tener tantos elementos como una de sus partes. Dedekind, en 1888, convirtió esta propiedad en la definición misma de conjunto infinito.

## 3. Lo numerable

Un conjunto es **numerable** si tiene la potencia de los números naturales 1, 2, 3, …, es decir, si sus elementos se pueden poner en una fila, con un primero, un segundo, un tercero, de manera que cada elemento aparezca en algún lugar de la fila. Cantor dice que tiene "la potencia de la serie numérica".

Muchos conjuntos que parecen mucho más grandes que los naturales resultan numerables.

**Los enteros.** Se ponen en fila así: 0, 1, −1, 2, −2, 3, −3, … Cada entero aparece en algún lugar.

**Las parejas de naturales.** Se escriben en una tabla infinita, con p en las filas y q en las columnas, y se recorren por diagonales: primero la pareja cuya suma es 2, luego las dos cuya suma es 3, luego las tres cuya suma es 4. Cada pareja aparece en la diagonal de su suma, así que tarde o temprano aparece.

**Las fracciones.** Cada fracción positiva p/q corresponde a una pareja (p, q). Recorriendo las parejas por diagonales y saltando las que no están en su forma más simple, como 2/4, se obtiene una fila con todas las fracciones positivas, sin repetir. Es sorprendente, porque entre dos fracciones cualesquiera hay infinitas otras: las fracciones son densas, y sin embargo caben en una fila.

**Los números algebraicos.** Los números que son raíz de una ecuación polinomial con coeficientes enteros, como la raíz de 2, también son numerables. Este fue el resultado de Cantor de 1874: cada ecuación tiene un número finito de raíces, y las ecuaciones se pueden ordenar por una "altura" que suma el grado y los valores absolutos de los coeficientes: para cada altura hay solo un número finito de ecuaciones.

Con todo esto, parecería que todo conjunto infinito es numerable, y que el infinito, después de todo, tiene un solo tamaño. Cantor probó que no.

## 4. El argumento diagonal

El artículo de 1891 empieza recordando el resultado de 1874: los números reales de un intervalo no se pueden poner en fila. Pero aquella prueba usaba propiedades de los números reales, como la existencia de límites. Cantor ofrece ahora una prueba mucho más simple, que no habla de números en absoluto.

Toma dos símbolos cualesquiera, que llama m y w, y considera todas las sucesiones infinitas formadas con ellos, como m, m, m, … o m, w, m, w, … Llama M al conjunto de todas ellas. Y prueba que M no es numerable, con un argumento de pocas líneas.

Supón que alguien te da una fila de sucesiones E₁, E₂, E₃, … de M. Escríbelas una debajo de otra, como las filas de una tabla. Ahora construye una sucesión nueva E₀ así: su primer símbolo es el contrario del primer símbolo de E₁; su segundo símbolo, el contrario del segundo símbolo de E₂; su tercer símbolo, el contrario del tercero de E₃; y así. Es decir, recorres la diagonal de la tabla y cambias cada símbolo. La sucesión E₀ está en M, porque está hecha de m y w. Pero no es ninguna de las de la fila: no es E₁, porque difiere de ella en el primer lugar; no es E₂, porque difiere en el segundo; en general, no es Eₙ, porque difiere de ella en el lugar n.

Así que ninguna fila contiene todas las sucesiones de M. Cualquier intento de contarlas deja alguna fuera. M tiene una potencia mayor que la de los naturales.

Como cada número real entre 0 y 1 se puede escribir en binario como una sucesión infinita de ceros y unos, el mismo argumento prueba que los números reales no son numerables. Hay que tener un pequeño cuidado con los números que tienen dos escrituras, como 0.0111… y 0.1000…, que son el mismo, pero son solo numerables y no cambian el resultado. Hay, por tanto, al menos dos tamaños de infinito: el de los naturales y el de los reales, al que Cantor llamó la potencia del **continuo**.

## 5. Ejemplo a mano

En papel cuadriculado, escribe cinco filas de cinco símbolos m o w, las que quieras. Por ejemplo:

- Fila 1: m w w m w
- Fila 2: w w m m m
- Fila 3: m m m w w
- Fila 4: w m w w m
- Fila 5: m m w m m

Marca los símbolos de la diagonal: el primero de la fila 1, el segundo de la fila 2, el tercero de la fila 3, el cuarto de la fila 4, el quinto de la fila 5. En el ejemplo son m, w, m, w, m. Ahora cámbialos todos: w, m, w, m, w. Comprueba que esta nueva fila es distinta de las cinco: difiere de la fila 1 en el primer lugar, de la fila 2 en el segundo, y así.

Repite el ejercicio con otras cinco filas. Sea cual sea tu elección, la diagonal cambiada siempre queda fuera. Observa que hay 2 elevado a 5, es decir 32, filas posibles de largo cinco, y solo pusiste cinco; no es extraño que alguna quede fuera. Lo extraordinario es lo que pasa en el infinito: aunque pongas infinitas filas, una para cada número natural, la diagonal sigue quedando fuera.

Para la otra mitad de la clase, escribe en una tabla las parejas (p, q) con p y q entre 1 y 5, y recórrelas por diagonales, empezando por (1, 1). Tacha las que no están en forma simple, como (2, 2) o (2, 4). Las que quedan son las primeras fracciones de la fila de Cantor.

## 6. Ejemplo en Python sin dependencias

El primer programa construye las filas de la sección 3. Empareja los naturales con los pares, recorre las parejas por diagonales y pone en fila todas las fracciones positivas. Al final busca en qué lugar de esa fila aparece 355/113, una aproximación de π que conocía el matemático chino Zu Chongzhi en el siglo V.

```python
# Contar lo infinito: correspondencias uno a uno con 1, 2, 3, ...
from fractions import Fraction
from math import gcd
from itertools import islice, count

# 1. Los pares tienen "tantos" elementos como los naturales: n <-> 2n
print([(n, 2 * n) for n in range(1, 6)])

# 2. Las parejas (p, q) se recorren por diagonales: p + q = 2, 3, 4, ...
def parejas():
    for s in count(2):
        for p in range(1, s):
            yield p, s - p

print(list(islice(parejas(), 10)))

# 3. Así se ponen en fila todas las fracciones positivas, sin repetir ninguna
def fracciones():
    for p, q in parejas():
        if gcd(p, q) == 1:
            yield Fraction(p, q)

primeras = list(islice(fracciones(), 12))
print([str(f) for f in primeras])

# 4. ¿En qué lugar de la fila aparece 355/113 (la aproximación de π de Zu Chongzhi)?
lugar = next(i for i, f in enumerate(fracciones(), start=1) if f == Fraction(355, 113))
print("355/113 aparece en el lugar", lugar)

# Salida:
# [(1, 2), (2, 4), (3, 6), (4, 8), (5, 10)]
# [(1, 1), (1, 2), (2, 1), (1, 3), (2, 2), (3, 1), (1, 4), (2, 3), (3, 2), (4, 1)]
# ['1', '1/2', '2', '1/3', '3', '1/4', '2/3', '3/2', '4', '1/5', '5', '1/6']
# 355/113 aparece en el lugar 66677
```

La fila de las fracciones empieza 1, 1/2, 2, 1/3, 3, 1/4, 2/3, 3/2, 4: la diagonal de suma 2 da 1/1, la de suma 3 da 1/2 y 2/1, la de suma 4 da 1/3 y 3/1, porque 2/2 se salta, y así. La fracción 355/113 aparece en el lugar 66677. El número es grande, pero finito: la fila llega a ella. Eso es lo que significa que las fracciones sean numerables. Cada fracción, por complicada que sea, tiene su lugar.

## 7. Por qué importa para programar

El argumento diagonal es probablemente la idea matemática con más consecuencias para la informática. Tres de ellas aparecen en este curso.

**Hay más problemas que programas.** Todo programa es un texto finito, y los textos finitos se pueden poner en fila: primero los de un carácter, luego los de dos, y así. Por tanto, los programas son numerables. Pero los problemas de decisión, las funciones que a cada número natural le asignan sí o no, son sucesiones infinitas de dos símbolos, exactamente las sucesiones de m y w de Cantor. Son no numerables. Así que hay problemas que ningún programa resuelve, simplemente porque hay más problemas que programas. Este argumento de conteo no dice cuáles son; para encontrar uno concreto hace falta el argumento de Turing.

**El problema de la parada.** En 1936 Alan Turing usó una diagonal para encontrar un problema concreto sin solución: decidir si un programa dado, con una entrada dada, termina o se queda en un ciclo infinito. Si existiera un programa que lo decidiera, se podría construir otro que, aplicado a sí mismo, hiciera lo contrario de lo que el primero predice, y eso es una contradicción. Es el argumento de Cantor, con programas en lugar de sucesiones.

**Tipos y conjuntos potencia.** En un lenguaje con tipos, el tipo de las funciones de A en los booleanos representa los subconjuntos de A. El teorema de Cantor dice que no hay una función de A que llegue a todos ellos. Por eso ningún tipo puede contener a todas sus propias funciones a booleanos, y por eso los sistemas de tipos de los asistentes de demostración, como Lean, organizan los tipos en una jerarquía de universos en lugar de admitir un "tipo de todos los tipos": esa admisión produce una paradoja de la misma familia.

## 8. Lectura: Cantor, Sobre una cuestión elemental de la teoría de las multiplicidades

**Contexto.** Cantor presentó este trabajo en la primera reunión anual de la Sociedad Matemática Alemana, en Halle, en septiembre de 1891, y se publicó en el primer volumen del informe anual de la sociedad. Es el texto completo. Cantor usa la palabra "multiplicidad" (en alemán, "Mannigfaltigkeit") para lo que poco después llamaría "conjunto" ("Menge"), y "potencia" ("Mächtigkeit") para lo que hoy llamamos cardinal. La palabra "Inbegriff", que traduzco como "conjunto" o "totalidad", es una palabra de la época para una colección pensada como un todo. El "artículo" del primer párrafo es el de 1874, en el *Journal für die reine und angewandte Mathematik*, la revista fundada por Crelle, que Cantor cita también como "Journal de Crelle". La segunda parte del texto usa funciones que solo toman los valores 0 y 1: una función así equivale a elegir un subconjunto del intervalo, los puntos donde vale 1. He conservado la notación de Cantor, con ν y μ para los índices.

> En el artículo titulado "Sobre una propiedad del conjunto de todos los números algebraicos reales" (*Journal für Mathematik*, tomo 77, p. 258) se encuentra probablemente por primera vez una demostración del teorema de que hay multiplicidades infinitas que no se pueden poner en correspondencia uno a uno con la totalidad de todos los números enteros finitos 1, 2, 3, …, ν, …, o, como suelo expresarme, que no tienen la potencia de la serie numérica 1, 2, 3, …, ν, … Pues de lo probado allí en el § 2 se sigue sin más que, por ejemplo, la totalidad de todos los números reales de un intervalo cualquiera (α … β) no se puede representar en la forma de una serie ω₁, ω₂, …, ων, …
>
> Pero de aquel teorema se puede dar una demostración mucho más sencilla, que es independiente de la consideración de los números irracionales.
>
> En efecto, si m y w son dos caracteres cualesquiera que se excluyen mutuamente, consideremos un conjunto M de elementos E = (x₁, x₂, …, xν, …) que dependen de infinitas coordenadas x₁, x₂, …, xν, …, donde cada una de estas coordenadas es o m o w. Sea M la totalidad de todos los elementos E.
>
> Entre los elementos de M están, por ejemplo, los tres siguientes: E′ = (m, m, m, m, …), E″ = (w, w, w, w, …), E‴ = (m, w, m, w, …).
>
> Afirmo ahora que una multiplicidad M así no tiene la potencia de la serie 1, 2, …, ν, …
>
> Esto se desprende del siguiente teorema: "Si E₁, E₂, …, Eν, … es una serie simplemente infinita cualquiera de elementos de la multiplicidad M, hay siempre un elemento E₀ de M que no coincide con ningún Eν".
>
> Para demostrarlo, sea E₁ = (a₁,₁, a₁,₂, …, a₁,ν, …), E₂ = (a₂,₁, a₂,₂, …, a₂,ν, …), …, Eμ = (aμ,₁, aμ,₂, …, aμ,ν, …), … Aquí los aμ,ν son, de una manera determinada, m o w. Defínase ahora una serie b₁, b₂, …, bν, … de modo que bν sea también solo m o w, y distinto de aν,ν. Es decir, si aν,ν = m, entonces bν = w, y si aν,ν = w, entonces bν = m.
>
> Si consideramos entonces el elemento E₀ = (b₁, b₂, b₃, …) de M, se ve sin más que la ecuación E₀ = Eμ no puede cumplirse para ningún valor entero positivo de μ, porque de otro modo, para ese μ y para todos los valores enteros de ν, sería bν = aμ,ν, y por tanto también, en particular, bμ = aμ,μ, lo que está excluido por la definición de bν. De este teorema se sigue inmediatamente que la totalidad de todos los elementos de M no se puede poner en la forma de una serie E₁, E₂, …, Eν, …, porque de otro modo estaríamos ante la contradicción de que una cosa E₀ sería a la vez elemento de M y no elemento de M.
>
> Esta demostración parece notable no solo por su gran sencillez, sino sobre todo porque el principio que sigue se extiende sin más al teorema general de que las potencias de las multiplicidades bien definidas no tienen máximo o, lo que es lo mismo, que a cada multiplicidad dada L se le puede poner al lado otra M que tiene una potencia mayor que L.
>
> Sea, por ejemplo, L un continuo lineal, digamos el conjunto de todas las magnitudes numéricas reales z que son mayores o iguales que 0 y menores o iguales que 1.
>
> Entiéndase por M el conjunto de todas las funciones univaluadas f(x) que solo toman los dos valores 0 o 1, mientras x recorre todos los valores reales mayores o iguales que 0 y menores o iguales que 1.
>
> Que M no tiene una potencia menor que L se sigue de que se pueden señalar partes de M que tienen la misma potencia que L, por ejemplo la parte que consiste en todas las funciones de x que tienen el valor 1 para un solo valor x₀ de x y el valor 0 para todos los demás valores de x.
>
> Pero M tampoco tiene la misma potencia que L, porque de otro modo la multiplicidad M se podría poner en correspondencia uno a uno con la variable z, y M podría pensarse en la forma de una función univaluada de las dos variables x y z, φ(x, z), de manera que cada especialización de z diera un elemento f(x) = φ(x, z) de M y, recíprocamente, cada elemento f(x) de M surgiera de φ(x, z) por una única especialización determinada de z. Pero esto lleva a una contradicción. Porque si se entiende por g(x) la función univaluada de x que solo toma los valores 0 o 1 y que, para cada valor de x, es distinta de φ(x, x), entonces, por un lado, g(x) es un elemento de M, y por otro lado g(x) no puede surgir de φ(x, z) por ninguna especialización z = z₀, porque φ(z₀, z₀) es distinto de g(z₀).
>
> Como la potencia de M no es ni menor ni igual a la de L, se sigue que es mayor que la potencia de L (véase el *Journal de Crelle*, tomo 84, p. 242).
>
> Ya en los "Fundamentos de una teoría general de las multiplicidades" (Leipzig, 1883; *Mathematische Annalen*, tomo 21) mostré, con medios completamente distintos, que las potencias no tienen máximo; allí se demostró incluso que el conjunto de todas las potencias, si las pensamos ordenadas según su magnitud, forma un "conjunto bien ordenado", de modo que en la naturaleza a cada potencia le sigue una inmediatamente mayor, y también a cada conjunto de potencias que crece sin fin le sigue una inmediatamente mayor.
>
> Las "potencias" representan la única y necesaria generalización de los "números cardinales" finitos; no son otra cosa que los números cardinales actualmente infinitos, y les corresponde la misma realidad y determinación que a aquellos; solo que las relaciones regulares entre ellas, la "teoría de números" que les concierne, es en parte distinta de la del dominio de lo finito.
>
> La exploración ulterior de este campo es tarea del futuro.
>
> — Georg Cantor, "Ueber eine elementare Frage der Mannigfaltigkeitslehre", *Jahresbericht der Deutschen Mathematiker-Vereinigung* 1 (1890–91), pp. 75–78 (traducción propia desde el alemán)

**Preguntas guía.**

1. ¿Por qué Cantor insiste en que la nueva demostración es "independiente de la consideración de los números irracionales"? ¿Qué gana con eso?
2. En la demostración, ¿qué papel juega exactamente la diagonal aν,ν? ¿Qué pasaría si se cambiara, por ejemplo, el símbolo aν,ν₊₁ en lugar de aν,ν?
3. Cantor dice que la contradicción sería que E₀ fuera "a la vez elemento de M y no elemento de M". ¿Es exacta esta descripción? ¿Qué es lo que realmente se contradice?
4. En la segunda parte, ¿cómo se corresponden las funciones f(x) que toman los valores 0 y 1 con los subconjuntos del intervalo? Reescribe el argumento en términos de subconjuntos.
5. Cantor afirma que las potencias infinitas tienen "la misma realidad y determinación" que los números finitos. ¿Qué diría Aristóteles? ¿Qué tendría que aceptar alguien para estar de acuerdo con Cantor?

**Comentario.** La primera virtud del artículo es su economía. La demostración de 1874 necesitaba intervalos encajados y la completitud de los números reales; la de 1891 necesita solo dos símbolos, una tabla y la idea de cambiar la diagonal. Esa simplicidad es la que permitió que el argumento se exportara a terrenos que Cantor no imaginó: la lógica, la computación, la teoría de la prueba. Cantor mismo lo vio en la frase que abre la segunda parte: lo notable no es solo que la prueba sea sencilla, sino que el principio se generaliza.

La generalización es el teorema que hoy lleva su nombre. Ningún conjunto L tiene tantos elementos como el conjunto de sus subconjuntos. Cantor lo prueba para el intervalo, pero el argumento vale para cualquier conjunto: dada una supuesta correspondencia que a cada punto z le asigna un subconjunto, se construye el subconjunto de los puntos que no pertenecen al subconjunto que les toca, y ese subconjunto no le toca a nadie. Es la misma diagonal: φ(x, x) es la diagonal de la tabla, y g la cambia. La consecuencia es vertiginosa: a partir de cualquier infinito se obtiene uno mayor, y de ese otro mayor, sin fin. No hay un infinito más grande.

La frase de la contradicción merece atención. Cantor dice que E₀ sería a la vez elemento y no elemento de M. En rigor, lo que se contradice es la suposición de que la fila contiene a todos los elementos de M: E₀ está en M, y no está en la fila. La formulación de Cantor, que mezcla las dos cosas, muestra que pensaba en la fila como si fuera M misma. Unos años después, cuando se aplicó un razonamiento parecido a la totalidad de todos los conjuntos, la contradicción dejó de estar en la suposición y pasó a estar en la teoría. Esa es la paradoja de Russell, el tema de la clase 07.

Los dos últimos párrafos son la declaración filosófica de Cantor. Las potencias infinitas no son una manera de hablar, ni una abreviatura de procesos sin fin: son números, con la misma realidad que el 3 o el 7. Es la ruptura más explícita con Aristóteles que se había escrito. Y la frase final, tan breve, resultó ser exacta. La pregunta más natural del campo, si hay alguna potencia entre la de los naturales y la del continuo, quedó abierta durante más de setenta años, y su respuesta, como veremos en la sección 10, fue de una clase que nadie esperaba.

## 9. La recepción: el paraíso y sus enemigos

La teoría de Cantor encontró una oposición feroz. El más hostil fue Leopold Kronecker, su antiguo profesor en Berlín, para quien solo eran legítimos los objetos que se pueden construir en un número finito de pasos a partir de los números enteros. A Kronecker se le atribuye la frase de que Dios hizo los números enteros y todo lo demás es obra del hombre. Para él, hablar de la totalidad de los números reales, y aún más de potencias infinitas mayores, no tenía sentido. Kronecker usó su influencia para dificultar las publicaciones de Cantor, que se sintió perseguido durante años. El módulo 03 estudia el constructivismo que nació de estas objeciones.

Henri Poincaré, el matemático francés más importante de la época, también desconfiaba de la teoría de conjuntos, aunque por otras razones, que estudiaremos en la clase 08. Y algunos teólogos se interesaron en Cantor por la razón contraria: el infinito actual parecía rozar el atributo de Dios. Cantor, que era un hombre religioso, mantuvo correspondencia con ellos y distinguía entre el infinito "absoluto", que reservaba a Dios, y los infinitos "transfinitos" de las matemáticas, que se podían estudiar.

A pesar de la oposición, a principios del siglo XX la teoría de conjuntos se había vuelto indispensable. Dedekind la usó para fundar los números reales; Hilbert, en una conferencia de 1925, defendió que nadie expulsaría a los matemáticos del paraíso que Cantor había creado. La frase es célebre, y la defensa también: Hilbert quería conservar el infinito de Cantor y, al mismo tiempo, asegurar que no condujera a contradicciones. Ese proyecto es el programa de Hilbert del módulo 03.

## 10. La hipótesis del continuo

Cantor probó que la potencia del continuo es mayor que la de los naturales, pero no pudo decir cuánto mayor. Conjeturó que no hay ninguna potencia intermedia: que todo conjunto infinito de números reales es o numerable o del tamaño de todo el continuo. Es la **hipótesis del continuo**, y Cantor pasó años intentando demostrarla, sin éxito.

En 1900 Hilbert la puso en el primer lugar de su famosa lista de veintitrés problemas para el nuevo siglo. La respuesta llegó en dos partes. En 1938 Kurt Gödel mostró que la hipótesis del continuo no se puede refutar a partir de los axiomas usuales de la teoría de conjuntos. En 1963 Paul Cohen mostró que tampoco se puede demostrar. Es **independiente**: los axiomas que usan casi todos los matemáticos no deciden si es verdadera o falsa.

¿Qué significa esto? Para un formalista, que la pregunta no tiene respuesta: hay teorías de conjuntos donde la hipótesis vale y otras donde falla, y ninguna es "la verdadera". Para un platonista como Gödel, que la pregunta sí tiene respuesta, pero nuestros axiomas son insuficientes para encontrarla, y hay que buscar axiomas nuevos. La discusión sigue abierta, y es uno de los debates más vivos de la filosofía de las matemáticas actual. La frase final de Cantor, "la exploración ulterior de este campo es tarea del futuro", resultó ser más profunda de lo que él podía saber.

## 11. La familia diagonal

El argumento de Cantor es el antepasado de algunos de los resultados más importantes de la lógica y la computación del siglo XX. Todos tienen la misma forma: una tabla, una diagonal, un cambio y una contradicción. El segundo programa reproduce la forma básica en casos finitos.

```python
# El argumento diagonal de Cantor (1891), con m y w
import random
from itertools import product

# 1. Cualquier lista de sucesiones de m y w deja fuera la sucesión diagonal
random.seed(1891)
n = 8
lista = ["".join(random.choice("mw") for _ in range(n)) for _ in range(n)]
diagonal = "".join("w" if lista[k][k] == "m" else "m" for k in range(n))
for k, fila in enumerate(lista):
    print(fila, "difiere en la posición", k + 1)
print(diagonal, "<- E0, que no está en la lista:", diagonal not in lista)

# 2. Hay 2^n sucesiones de largo n, más que n para todo n
print([(k, 2 ** k) for k in range(1, 8)])

# 3. Teorema de Cantor en pequeño: ninguna f de S en sus subconjuntos llega a todos
S = (0, 1, 2)
subconjuntos = [frozenset(x for x, b in zip(S, bits) if b) for bits in product((0, 1), repeat=3)]
funciones = list(product(subconjuntos, repeat=len(S)))   # f(0), f(1), f(2)
def diagonal_de(f):
    return frozenset(x for x in S if x not in f[x])
print(len(funciones), "funciones; ¿alguna tiene a su diagonal en la imagen?",
      any(diagonal_de(f) in f for f in funciones))

# Salida:
# mmmwwwmm difiere en la posición 1
# mmwmmmwm difiere en la posición 2
# mwmmwmww difiere en la posición 3
# wmmwwwww difiere en la posición 4
# mwwmwmmw difiere en la posición 5
# mwwmmmww difiere en la posición 6
# mwwmmwmw difiere en la posición 7
# wmmmwmwm difiere en la posición 8
# wwwmmwww <- E0, que no está en la lista: True
# [(1, 2), (2, 4), (3, 8), (4, 16), (5, 32), (6, 64), (7, 128)]
# 512 funciones; ¿alguna tiene a su diagonal en la imagen? False
```

La primera parte del programa construye una tabla de ocho sucesiones al azar y su diagonal cambiada, y comprueba que esta queda fuera. La segunda muestra que hay 2 elevado a n sucesiones de largo n, siempre más que n. La tercera es el teorema de Cantor en pequeño: para el conjunto {0, 1, 2}, revisa las 512 maneras posibles de asignar a cada elemento un subconjunto, y en ninguna aparece el subconjunto diagonal, el de los elementos que no pertenecen a su propio subconjunto. Por supuesto, en el caso finito esto ya se sabía contando: 3 elementos no alcanzan para 8 subconjuntos. Lo que el argumento diagonal aporta es una construcción que funciona también cuando contar no sirve.

Los miembros de la familia son estos.

- **Cantor (1891):** la tabla tiene sucesiones en las filas; la diagonal cambiada es una sucesión que no está en la fila. Conclusión: las sucesiones no son numerables.
- **Russell (1901):** la tabla tiene conjuntos en las filas y en las columnas, con un sí o un no según si uno pertenece al otro; la diagonal cambiada es el conjunto de los conjuntos que no se pertenecen a sí mismos. Conclusión: ese conjunto no puede existir. Es la clase 07.
- **Gödel (1931):** la tabla tiene fórmulas aplicadas a números; la diagonal produce una fórmula que dice de sí misma que no es demostrable. Conclusión: hay verdades indemostrables. Es el módulo 04.
- **Turing (1936):** la tabla tiene programas aplicados a entradas; la diagonal produce un programa que hace lo contrario de lo que predice el detector de paradas. Conclusión: el problema de la parada no tiene solución. También es el módulo 04.

## 12. El infinito actual, de nuevo

Con Cantor, la disputa de la clase 02 entre el infinito potencial y el actual cambió de naturaleza. Ya no era una cuestión de gusto filosófico: el infinito actual había producido teoremas, y teoremas útiles. La pregunta pasó a ser si esos teoremas eran fiables.

Hay tres actitudes posibles, y las tres siguen vivas.

**Aceptar el infinito actual sin reservas,** como hizo Cantor y como hace la mayoría de los matemáticos hoy. Los conjuntos infinitos existen, tienen tamaños, y la teoría de conjuntos los describe. Es la posición que suele llamarse platonismo de conjuntos.

**Aceptarlo con condiciones,** como Hilbert: el infinito es un instrumento legítimo, siempre que se demuestre, con medios finitos, que no produce contradicciones. Esta posición, el formalismo, quedó herida por los teoremas de Gödel, pero no muerta.

**Rechazarlo,** como Kronecker y después Brouwer: solo existe lo que se puede construir, y el argumento diagonal prueba, a lo sumo, que ninguna lista construible de sucesiones las agota todas, no que exista una totalidad mayor. Esta lectura del argumento, llamada constructiva, es perfectamente coherente y es la que el módulo 03 estudia. Nota que el argumento de Cantor, a diferencia de muchos otros de la teoría de conjuntos, es constructivo: dada la lista, construye explícitamente la sucesión que falta. Lo que un constructivista rechaza no es la prueba, sino la conclusión de que existe una totalidad terminada de todas las sucesiones.

## 13. Ejercicios

1. Da una correspondencia uno a uno entre los naturales 1, 2, 3, … y los enteros …, −2, −1, 0, 1, 2, … Escríbela como una fórmula.
2. En la fila de las fracciones del programa, ¿en qué lugar aparece 2/3? Compruébalo contando a mano las diagonales.
3. Explica por qué el conjunto de todos los programas de Python es numerable.
4. Dada la fila de sucesiones de m y w de la sección 5, construye dos sucesiones distintas que no estén en la fila.
5. ¿Por qué el argumento diagonal no prueba que las fracciones son no numerables? Piensa en qué falla si intentas escribir las fracciones como sucesiones y cambiar la diagonal.
6. Prueba el teorema de Cantor para un conjunto finito cualquiera de n elementos: ¿por qué ninguna función de S en sus subconjuntos llega a todos?
7. Si S tiene 4 elementos, ¿cuántas funciones de S en sus subconjuntos hay? ¿Cuántas habría que revisar en la tercera parte del programa?
8. Explica en tus palabras la diferencia entre "numerable" e "infinito".
9. ¿Por qué la hipótesis del continuo no se puede decidir "probando casos"?
10. Un constructivista acepta la prueba de Cantor pero no su conclusión. Explica qué acepta y qué rechaza.

## 14. Respuestas razonadas

1. Una correspondencia es mandar el 1 al 0, el 2 al 1, el 3 al −1, el 4 al 2, el 5 al −2, y así. Como fórmula: n va a n/2 si n es par, y a −(n − 1)/2 si n es impar. Cada entero aparece exactamente una vez.
2. La fila empieza 1, 1/2, 2, 1/3, 3, 1/4, 2/3. La fracción 2/3 está en la diagonal de suma 5, que contiene 1/4, 2/3, 3/2 y 4/1; por tanto aparece en el séptimo lugar, después de las tres diagonales anteriores, que aportan 1, 2 y 2 fracciones, y de 1/4.
3. Cada programa es un texto finito escrito con un alfabeto finito de caracteres. Los textos de largo 1 son finitos, los de largo 2 también, y así. Poniendo primero todos los de largo 1, en orden alfabético, luego los de largo 2, y así, se obtiene una fila en la que aparece cada texto y, en particular, cada programa.
4. La diagonal cambiada w, m, w, m, w es una. Otra se obtiene cambiando la antidiagonal: el quinto símbolo de la fila 1, el cuarto de la fila 2, el tercero de la fila 3, el segundo de la fila 4 y el primero de la fila 5. En el ejemplo son w, m, m, m, m; cambiados y puestos cada uno en su posición, dan w, w, w, w, m. Esta sucesión difiere de la fila k en la posición 6 − k. En general vale cualquier sucesión que difiera de cada fila en algún lugar.
5. Si escribes las fracciones como desarrollos decimales y cambias la diagonal, obtienes un número que no está en la fila, pero ese número no tiene por qué ser una fracción: en general su desarrollo no es periódico. El argumento solo prueba que hay números fuera de la fila, no que haya fracciones fuera. Por eso no contradice que las fracciones sean numerables.
6. Dada f, considera D, el conjunto de los x de S tales que x no pertenece a f(x). Si D fuera f(a) para algún a, entonces a pertenece a D si y solo si a no pertenece a f(a), que es D: contradicción. Así que D no es f de nadie. En el caso finito también se sigue de que n es menor que 2 elevado a n.
7. S tiene 16 subconjuntos, y una función asigna uno de ellos a cada uno de los 4 elementos, así que hay 16 elevado a 4, es decir 65536 funciones. El programa tendría que revisar 65536.
8. Un conjunto es infinito si no se puede contar hasta terminar; es numerable si se puede poner en una fila, aunque la fila no termine. Todo conjunto numerable infinito es infinito, pero no todo conjunto infinito es numerable: los números reales son infinitos y no numerables.
9. Porque la hipótesis habla de todos los conjuntos infinitos de números reales, que son demasiados para revisarlos, y porque comprobar que un conjunto concreto es numerable o tiene la potencia del continuo no dice nada sobre los demás. Además, Gödel y Cohen mostraron que los axiomas usuales no la deciden, así que ninguna cantidad de casos, ni siquiera una demostración a partir de esos axiomas, puede resolverla.
10. El constructivista acepta que, dada cualquier lista explícita de sucesiones, se puede construir una sucesión que no está en la lista: eso es lo que la prueba hace paso a paso. Rechaza la conclusión de que existe una totalidad acabada de todas las sucesiones, más grande que la de los naturales, porque para él no hay totalidades infinitas terminadas.

## 15. Conexión con la investigación

La teoría de conjuntos que Cantor fundó es hoy una rama enorme de las matemáticas, con su propia investigación sobre cardinales grandes, axiomas nuevos y modelos. La pregunta de si la hipótesis del continuo tiene una respuesta verdadera divide a los especialistas: W. Hugh Woodin ha defendido programas para decidirla con axiomas nuevos, mientras que Joel David Hamkins ha propuesto la idea de un "multiverso" de teorías de conjuntos, todas igualmente legítimas, en las que la hipótesis vale en unas y falla en otras.

En computación, el argumento diagonal sigue siendo la herramienta básica para probar límites: hay jerarquías de problemas cada vez más difíciles, en tiempo y en espacio, que se demuestran con diagonales, y los resultados de imposibilidad de la teoría de la complejidad usan muchas veces la misma idea. En la historia de las matemáticas, la correspondencia de Cantor con Dedekind y con otros matemáticos, publicada y estudiada en las últimas décadas, ha permitido reconstruir con detalle cómo llegó a sus ideas.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Cantor, "Ueber eine elementare Frage der Mannigfaltigkeitslehre", en el Centro de Digitalización de Gotinga (GDZ)](https://gdz.sub.uni-goettingen.de/id/PPN37721857X_0001) — el primer volumen del *Jahresbericht*, páginas 75 a 78 (alemán).

**Gratuitos**

- [Bagaria, "Set Theory", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/set-theory/) — panorama de la teoría de conjuntos y de la hipótesis del continuo (inglés).
- [Koellner, "The Continuum Hypothesis", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/continuum-hypothesis/) — la discusión actual sobre la hipótesis del continuo (inglés).

**Libro comercial opcional**

- [Dauben, *Georg Cantor: His Mathematics and Philosophy of the Infinite*](https://openlibrary.org/search?q=Dauben+Georg+Cantor+His+Mathematics+and+Philosophy+of+the+Infinite) — la biografía intelectual de referencia (inglés).
