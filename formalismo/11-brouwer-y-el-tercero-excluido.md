---
title: "11 · Brouwer y el tercero excluido"
layout: default
nav_order: 3
permalink: /formalismo/brouwer-y-el-tercero-excluido/
parent: "03 · Formalismo e intuicionismo"
---
# 11 · Brouwer y el tercero excluido: ¿es toda afirmación verdadera o falsa?

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** las clases 02 (Aristóteles), 08 (Poincaré) y 09 (Kronecker).

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

La **ley del tercero excluido** dice que toda afirmación es verdadera o su negación lo es: no hay una tercera posibilidad. Parece la cosa más obvia del mundo, y sin embargo, desde 1908, el matemático holandés L. E. J. Brouwer sostuvo que en matemáticas no vale en general. No porque haya afirmaciones que sean "un poco verdaderas", sino porque decir que una afirmación matemática es verdadera es decir que tenemos una demostración, y no hay ninguna garantía de que, para cada afirmación, tengamos o podamos tener una demostración de ella o una de su negación. La posición de Brouwer, el **intuicionismo**, es la crítica más profunda que ha recibido la matemática clásica, y dio origen a una lógica distinta, que hoy está en el corazón de los asistentes de demostración.

Las secciones 1 a 7 presentan a Brouwer, su concepción de las matemáticas como actividad mental, su crítica del tercero excluido y la interpretación de las conectivas lógicas que la acompaña. Haz el ejercicio de la sección 5 antes de correr el código. La sección 8 es la lectura. Como los escritos de Brouwer no son de dominio público, la lectura es un texto más antiguo que plantea la misma pregunta por otro camino: el capítulo 9 de *Sobre la interpretación* de Aristóteles, el de la batalla naval de mañana, donde por primera vez se pregunta si toda afirmación es ya verdadera o falsa. Las secciones 9 a 12 presentan la lógica intuicionista, sus modelos, el conflicto con Hilbert y lo que quedó de él.

## Qué aprenderás

- Situar a Brouwer y el intuicionismo en la historia de los fundamentos, después de Kronecker y Poincaré.
- Enunciar la ley del tercero excluido y explicar por qué Brouwer la rechaza para totalidades infinitas, y no para las finitas.
- Construir un contraejemplo "brouweriano": una afirmación para la que no tenemos, ni sabemos si tendremos, una demostración de ella ni de su negación.
- Explicar la interpretación de las conectivas en términos de demostraciones, llamada de Brouwer, Heyting y Kolmogorov.
- Distinguir la negación intuicionista de la clásica y reconocer qué leyes clásicas dejan de valer.
- Implementar en Python una lógica de tres valores y un modelo de Kripke, y comprobar en ellos qué fórmulas son válidas.
- Relacionar el intuicionismo con la tesis de Aristóteles sobre los futuros contingentes y con la programación funcional y los asistentes de demostración.

## 1. Brouwer

Luitzen Egbertus Jan Brouwer (1881–1966) nació cerca de Róterdam y estudió matemáticas en la Universidad de Ámsterdam, donde pasaría toda su carrera. Su tesis doctoral, de 1907, se titulaba *Sobre los fundamentos de las matemáticas*, y ya contenía casi todo su programa filosófico. Al año siguiente publicó un artículo con un título provocador, "La falta de fiabilidad de los principios lógicos", en el que atacaba la ley del tercero excluido.

Lo extraordinario es que, en los años siguientes, Brouwer se convirtió en uno de los grandes topólogos de su tiempo con métodos que su propia filosofía condenaba. Entre 1909 y 1913 demostró, entre otras cosas, el teorema del punto fijo que lleva su nombre, según el cual toda función continua de un disco en sí mismo deja algún punto fijo, y la invariancia de la dimensión, que dice que un espacio de dimensión n no se puede poner en correspondencia continua y biunívoca con uno de otra dimensión. Su demostración del teorema del punto fijo no construye el punto fijo: prueba que, si no existiera, habría una contradicción. Brouwer lo sabía, y dedicó el resto de su vida a reconstruir las matemáticas a su manera.

Ganó así una enorme autoridad, y en 1912 fue nombrado profesor en Ámsterdam. Desde 1918 empezó a publicar sistemáticamente su matemática intuicionista, y en 1921 Hermann Weyl, el discípulo más brillante de Hilbert, se pasó a su bando con un artículo en el que proclamaba, en paráfrasis, que Brouwer era la revolución. Hilbert reaccionó con violencia, y la disputa entre los dos, llamada en alemán el "Grundlagenstreit", la querella de los fundamentos, dominó la década de 1920. La clase 12 cuenta el final.

## 2. Las matemáticas como construcción mental

Para Brouwer, las matemáticas no tratan de objetos que existen independientemente de nosotros, como pensaba Frege, ni de signos y reglas, como diría el formalista. Son una actividad del espíritu: construcciones mentales que el matemático realiza. El lenguaje, la escritura y la lógica son secundarios, medios imperfectos para comunicar esas construcciones a otros. Una demostración no es una sucesión de fórmulas, sino una construcción mental que muestra que algo es así.

El punto de partida de esas construcciones es, para Brouwer, lo que llamó la intuición de la "dos-unidad": la experiencia de que un momento de la vida se separa en dos, uno que pasa y otro que llega, conservando a la vez la unidad. A partir de esa intuición, repitiéndola, se construyen los números naturales, y de ellos el resto. La idea viene de Kant, que fundaba la aritmética en la intuición del tiempo, y Brouwer lo reconocía; pero, a diferencia de Kant, rechazaba la intuición del espacio como fundamento de la geometría, que las geometrías no euclidianas habían desacreditado.

De aquí salen las tres tesis que Brouwer heredó, transformadas, de Kronecker y de Poincaré:

**El infinito es solo potencial.** Una sucesión infinita, como la de los números naturales, no es una totalidad acabada, sino un proceso que siempre puede continuarse. Esta es la tesis de Aristóteles en la clase 02, y la de Poincaré en la clase 08.

**Existir es haber sido construido.** Decir que existe un número con cierta propiedad es decir que tenemos una construcción de ese número, o un método para construirlo. Esta es la tesis de Kronecker en la clase 09.

**Ser verdadero es haber sido demostrado.** Una afirmación matemática es verdadera cuando tenemos una construcción que la demuestra. No hay verdades matemáticas que estén "ahí", esperando a ser descubiertas, independientemente de nuestras construcciones.

La tercera tesis es la nueva, y de ella se sigue la crítica del tercero excluido.

## 3. La crítica del tercero excluido

Si "p es verdadera" quiere decir "tenemos una demostración de p", entonces "p o no p" quiere decir "tenemos una demostración de p o tenemos una demostración de no p". Y no hay ninguna razón para creer que esto valga para toda afirmación p. Hay muchas afirmaciones de las que no tenemos demostración ni refutación.

Brouwer no niega que el tercero excluido valga para colecciones finitas. Si la pregunta es si entre los números del 1 al 1000 hay un primo mayor que 990, basta con revisarlos todos, y se obtiene una demostración de una de las dos alternativas. Aquí hay 991 y 997. Lo que Brouwer niega es que valga cuando la pregunta recorre una totalidad infinita. Su diagnóstico histórico es elegante: la lógica clásica se formó, desde Aristóteles, a partir de razonamientos sobre colecciones finitas, donde el tercero excluido es correcto porque siempre se puede revisar todo; los matemáticos la aplicaron después, sin justificación, a totalidades infinitas, donde ya no se puede revisar todo.

Veamos un ejemplo del tipo que Brouwer usó a menudo. Consideremos los decimales de pi: 3,14159265… y la afirmación "en los decimales de pi aparece en algún lugar la sucesión 0123456789". Durante la vida de Brouwer, nadie sabía si era verdadera. Clásicamente, es verdadera o falsa: o aparece o no aparece, aunque no sepamos cuál. Intuicionistamente, no tenemos derecho a decir eso. Tendríamos una demostración de que aparece si encontráramos el lugar, y una demostración de que no aparece si tuviéramos un argumento general. Mientras no tengamos ninguna de las dos, "aparece o no aparece" no es una afirmación que estemos autorizados a hacer.

Hay una asimetría importante. Si la sucesión aparece, una búsqueda finita lo confirmará algún día. Si no aparece, ninguna búsqueda finita lo mostrará, porque siempre quedarán cifras por revisar. Es la misma asimetría que Kronecker veía entre las preguntas decidibles y las que no lo son. Por cierto, hoy se sabe, gracias a cálculos con computadoras, que la sucesión 0123456789 sí aparece en pi, aunque después de muchos miles de millones de cifras, y por eso los filósofos se quejan de que los intuicionistas necesitan ejemplos nuevos. Basta con cambiar la pregunta por otra que nadie sepa responder, como la de si hay infinitos primos gemelos, y el argumento de Brouwer queda intacto.

## 4. El significado de las conectivas

Si la verdad es demostración, el significado de las palabras lógicas tiene que explicarse en términos de demostraciones. Arend Heyting, alumno de Brouwer, y Andréi Kolmogórov, de manera independiente, lo hicieron hacia 1930, y la explicación se conoce como **interpretación de Brouwer, Heyting y Kolmogórov**:

- Una demostración de "p y q" es un par: una demostración de p y una de q.
- Una demostración de "p o q" es una demostración de p, o una demostración de q, junto con la indicación de cuál de las dos es.
- Una demostración de "si p, entonces q" es un método que transforma cualquier demostración de p en una demostración de q.
- Una demostración de "no p" es un método que transforma cualquier demostración de p en una contradicción. Es decir, "no p" significa "p lleva a una contradicción".
- Una demostración de "existe un x tal que p de x" es un objeto a, junto con una demostración de p de a.
- Una demostración de "para todo x, p de x" es un método que, para cualquier objeto a, produce una demostración de p de a.

Con esta interpretación, algunas leyes clásicas siguen valiendo y otras no. "Si p, entonces no no p" vale: si tengo una demostración de p, puedo transformar cualquier supuesta demostración de no p en una contradicción, aplicándola a la de p. Pero "si no no p, entonces p" no vale en general: saber que suponer no p lleva a una contradicción no me da una demostración de p. Esto es exactamente lo que separa una demostración constructiva de una por reducción al absurdo. Demostrar que "no puede ser que no exista un x" no es lo mismo que exhibir un x.

Lo que esta interpretación no hace es negar el tercero excluido. El intuicionista no afirma "no (p o no p)" para ninguna p, porque eso sería contradictorio: de hecho, "no no (p o no p)" se puede demostrar intuicionistamente para cualquier p. Lo que el intuicionista hace es no afirmar "p o no p" en general, mientras no tenga, para esa p, una demostración de una de las dos.

## 5. Ejemplo a mano: demostraciones que se pueden dar

Haz este ejercicio con papel y lápiz. Para cada afirmación, decide si puedes dar una demostración en el sentido de la sección 4: un objeto, un par, un método.

1. "Existe un número primo entre 90 y 100." Da el objeto y la demostración de que es primo.
2. "Todo número natural es par o impar." Para un número n dado, ¿cómo decides cuál de las dos alternativas vale? ¿Es eso un método en el sentido de Brouwer?
3. "Hay dos números consecutivos mayores que 1000 que son los dos primos." ¿Puedes demostrarlo? ¿Puedes demostrar que no?
4. "O la conjetura de Goldbach es verdadera, o es falsa." ¿Puedes dar una demostración intuicionista de esta disyunción?
5. Explica por qué "no es el caso que todo número mayor que 2 sea impar" tiene una demostración intuicionista muy simple.

En el primer caso basta el 97, con la comprobación de que no es divisible por 2, 3, 5 ni 7. En el segundo, la división entre 2 da un resto, 0 o 1, y ese cálculo es el método: el tercero excluido vale aquí porque la pregunta es decidible. En el tercero, la respuesta es que no: de dos números consecutivos uno es par, y el único primo par es 2. Esa es una demostración de la negación. En el cuarto, nadie puede dar hoy una demostración de una de las dos alternativas, así que el intuicionista no afirma la disyunción. En el quinto, basta un objeto: el 4 es mayor que 2 y no es impar.

## 6. Ejemplo en Python sin dependencias

El programa calcula las primeras 4000 cifras decimales de pi usando solo enteros, con una fórmula que John Machin encontró en 1706, y busca en ellas varias sucesiones. Después define un número al estilo de Brouwer: x vale (−1/2) elevado a k si la sucesión 0123456789 empieza en la cifra k de pi, y vale 0 si no aparece nunca. Mientras no sepamos si aparece, no sabemos si x es positivo, negativo o cero.

```python
# Brouwer: preguntas que una búsqueda finita puede confirmar pero no refutar
def cifras_de_pi(n):
    """Las primeras n cifras decimales de pi, con enteros (fórmula de Machin)."""
    escala = 10 ** (n + 10)
    def arctan_inv(x):                    # arctan(1/x) · escala, sumando la serie
        total, termino, k, signo = 0, escala // x, 1, 1
        while termino:
            total += signo * (termino // k)
            termino //= x * x
            k += 2
            signo = -signo
        return total
    pi = 4 * (4 * arctan_inv(5) - arctan_inv(239))
    return str(pi // 10 ** 10)[1:]       # quita el 3 inicial y las cifras de reserva

cifras = cifras_de_pi(4000)
print("primeras 20 cifras:", cifras[:20])
for patron in ["1415", "999999", "7777777", "0123456789"]:
    lugar = cifras.find(patron)
    if lugar >= 0:
        print(f"{patron}: aparece a partir de la cifra {lugar + 1}")
    else:
        print(f"{patron}: no aparece en las primeras {len(cifras)} cifras (¿y después?)")

# El número de Brouwer: x = (-1/2)^k si el patrón empieza en la cifra k, y x = 0 si nunca aparece
from fractions import Fraction
def aproximar_x(patron, n):
    lugar = cifras[:n].find(patron)
    if lugar >= 0:
        x = Fraction(-1, 2) ** (lugar + 1)
        return f"x = (-1/2)^{lugar + 1}, que es {'positivo' if x > 0 else 'negativo'}"
    return f"hasta la cifra {n}, x está entre -1/2^{n} y 1/2^{n}, pero no sabemos si es positivo, negativo o cero"
print(aproximar_x("999999", 4000))
print(aproximar_x("0123456789", 4000))

# Salida:
# primeras 20 cifras: 14159265358979323846
# 1415: aparece a partir de la cifra 1
# 999999: aparece a partir de la cifra 762
# 7777777: no aparece en las primeras 4000 cifras (¿y después?)
# 0123456789: no aparece en las primeras 4000 cifras (¿y después?)
# x = (-1/2)^762, que es positivo
# hasta la cifra 4000, x está entre -1/2^4000 y 1/2^4000, pero no sabemos si es positivo, negativo o cero
```

Las búsquedas muestran la asimetría de la sección 3. La sucesión 999999 aparece a partir de la cifra 762; ese lugar se conoce como el punto de Feynman, y la búsqueda lo confirma de una vez para siempre. La sucesión 0123456789 no aparece en las primeras 4000 cifras, pero eso no prueba nada sobre las siguientes. El número x muestra lo que está en juego. Con la sucesión 999999, x queda determinado: es (−1/2) elevado a 762, un número positivo muy pequeño. Con la sucesión 0123456789, lo único que sabemos después de 4000 cifras es que x está entre −1/2 elevado a 4000 y 1/2 elevado a 4000. Clásicamente, x es positivo, negativo o cero. Intuicionistamente, si no se sabe en qué lugar aparece la sucesión, ni si aparece, no se puede afirmar ninguna de las tres cosas, y por lo tanto tampoco la disyunción. Este tipo de número es el que Brouwer usó para mostrar que, en el análisis intuicionista, no se puede afirmar que todo número real es positivo, negativo o cero.

## 7. Por qué importa para programar

El intuicionismo parecía, en la década de 1920, la más abstracta de las filosofías de las matemáticas. Resultó ser la que más tiene que ver con la programación.

**Demostraciones como programas.** La interpretación de Brouwer, Heyting y Kolmogórov dice que una demostración de "si p, entonces q" es un método que transforma demostraciones de p en demostraciones de q. Eso es una función. En 1969 William Howard observó, desarrollando ideas de Haskell Curry, que las fórmulas de la lógica intuicionista se corresponden exactamente con los tipos de un lenguaje de programación, y las demostraciones con los programas. Una demostración de "p y q" es un par, de tipo tupla; una de "p o q" es un valor de un tipo con dos variantes, como un `Either` en Haskell o un enumerado con datos en Rust; una de "si p, entonces q" es una función de p a q. A esto se le llama la **correspondencia de Curry y Howard**.

**Por qué el tercero excluido no es un programa.** Bajo esta correspondencia, una demostración de "p o no p" sería un programa que, sin recibir nada, devuelve una demostración de p o una de no p, diciendo cuál. Para una p arbitraria, como "este programa termina", eso es imposible: Turing demostró en 1936 que no hay un programa que decida si cualquier programa termina. El tercero excluido no es computable, y por eso no está en la lógica que corresponde a los programas.

**Asistentes de demostración.** Coq, que ahora se llama Rocq, Agda y Lean se basan en teorías de tipos cuya lógica de base es intuicionista. En Coq y Agda, el tercero excluido no está disponible a menos que se añada como axioma; en Lean se puede usar, pero el sistema distingue las definiciones que lo usan, que no se pueden ejecutar, de las que no lo usan. Cuando un matemático demuestra un teorema de existencia en estos sistemas sin el tercero excluido, la demostración es literalmente un programa que construye el objeto, y se puede ejecutar.

**Tipos que no se pueden llenar.** En estos lenguajes, "no p" es el tipo de las funciones de p a un tipo vacío. Un valor de un tipo vacío no se puede construir, así que una función que devuelva uno solo puede existir si nunca se le puede dar un argumento. Es la negación de Brouwer: p lleva a lo imposible.

## 8. Lectura: Aristóteles, Sobre la interpretación, capítulo 9

**Contexto.** *Sobre la interpretación* es el segundo de los tratados de lógica de Aristóteles que la tradición reunió bajo el nombre de *Órganon*. Trata de las proposiciones, la afirmación y la negación. En el capítulo 7 Aristóteles había establecido que, de una afirmación y su negación contradictoria, una es verdadera y la otra falsa. En el capítulo 9 se pregunta si esto vale también para las afirmaciones sobre el futuro, y su ejemplo es una batalla naval. Si hoy es verdadero que mañana habrá una batalla naval, parece que la batalla tiene que ocurrir, y no hay nada que decidir; si es verdadero que no la habrá, parece que no puede ocurrir. Aristóteles responde con una distinción entre "es necesario que mañana haya o no haya batalla", que acepta, y "es necesario que mañana haya batalla, o es necesario que no la haya", que rechaza. Los intérpretes discuten desde la Antigüedad si con eso niega que las afirmaciones sobre el futuro sean ya verdaderas o falsas. La traducción está hecha a partir de la versión inglesa de Octavius Freire Owen, de 1853, que sigue de cerca el griego.

> En las cosas que son y que han sido, la afirmación o la negación tiene necesariamente que ser verdadera o falsa. […] Pero en las cosas singulares y futuras no ocurre lo mismo. Porque si toda afirmación o negación es verdadera o falsa, es también necesario que toda cosa sea o no sea. Si uno dice que algo será y otro niega lo mismo, es evidente que uno de los dos dice necesariamente la verdad, si toda afirmación o negación es verdadera o falsa […]. Entonces nada es ni llega a ser por azar ni por fortuna, ni será o no será así, sino que todo sucede por necesidad y no por azar. […] Además, si algo es ahora blanco, era verdadero decir antes que sería blanco, de modo que siempre fue verdadero decir de cualquier cosa que llegó a ser que es o que será. Pero si siempre fue verdadero decir que es o que será, no es posible que no sea ni que no vaya a ser. […] Por tanto, todo lo que será, es necesario que llegue a ser, y no habrá nada casual ni fortuito. […]
>
> Estos y otros absurdos semejantes se seguirían […], de modo que no sería necesario deliberar ni tomarse ningún trabajo, como si, haciendo esto, fuera a ocurrir algo determinado, y no haciéndolo, no fuera a ocurrir. Porque nada impide que uno afirme, diez mil años antes, que esto ocurrirá, y otro lo niegue, de modo que necesariamente habrá sido verdadero entonces decir una de las dos cosas. […]
>
> Pero si esto es imposible, porque vemos que hay un principio de las cosas futuras tanto en nuestra deliberación como en nuestra acción, y en general, en las cosas que no están siempre en acto, hay por igual posibilidad de ser y de no ser […], como, por ejemplo, es posible que este manto sea cortado en pedazos, y también es posible que no sea cortado, sino que se gaste antes […], entonces es evidente que no todas las cosas son ni llegan a ser por necesidad, sino que algunas ocurren por azar, y en ellas la afirmación no es más verdadera que la negación. […]
>
> Así pues, lo que es, necesariamente es cuando es, y lo que no es, necesariamente no es cuando no es; pero no es necesario que todo lo que es sea, ni que lo que no es no sea. […] El mismo razonamiento vale para la contradicción: es necesario que toda cosa sea o no sea, y que vaya a ser o no vaya a ser; pero no se puede decir por separado que una de las dos cosas sea necesaria. Digo, por ejemplo, que es necesario que mañana haya o no haya una batalla naval, pero no es necesario que mañana haya una batalla naval, ni que no la haya; lo necesario es que la haya o no la haya. […] En estas cosas, una de las dos partes de la contradicción tiene necesariamente que ser verdadera o falsa, pero no esta o aquella en particular, sino como ocurra; y una puede ser más probablemente verdadera, pero no es todavía verdadera ni falsa. De modo que es evidente que no es necesario que, de toda afirmación y negación opuestas, una sea verdadera y la otra falsa.
>
> — Aristóteles, *Sobre la interpretación*, capítulo 9, 18a28–19b4 (traducción propia a partir de la versión inglesa de O. F. Owen, *The Organon*, Londres, 1853)

**Preguntas guía.**

1. ¿Qué argumento reconstruye Aristóteles para concluir que, si toda afirmación sobre el futuro es verdadera o falsa, todo sucede por necesidad?
2. ¿Por qué le parece absurda esa conclusión? ¿Qué papel juega la deliberación?
3. Aristóteles distingue entre "es necesario que haya o no haya batalla" y "es necesario que haya batalla, o es necesario que no la haya". Explica la diferencia con tus palabras.
4. ¿Qué quiere decir que una afirmación sobre el futuro "no es todavía verdadera ni falsa"? ¿Niega Aristóteles el tercero excluido, o solo otra cosa?
5. Compara la batalla naval de Aristóteles con la sucesión 0123456789 en los decimales de pi. ¿En qué se parecen las dos situaciones y en qué se diferencian?

**Comentario.** El capítulo 9 es uno de los textos más discutidos de la historia de la lógica, y conviene leerlo con cuidado. Aristóteles empieza con un argumento a favor del fatalismo, la tesis de que todo lo que ocurre ocurre necesariamente. Si es verdadero ahora que mañana habrá batalla, entonces mañana tiene que haberla, porque si no la hubiera, la afirmación de hoy habría sido falsa. Y como alguien pudo decir lo mismo hace diez mil años, la batalla de mañana ya estaba fijada desde entonces. El argumento no usa ninguna tesis sobre causas ni sobre dioses, solo la idea de que toda afirmación es verdadera o falsa. Por eso es tan inquietante.

Aristóteles rechaza la conclusión con un argumento práctico: si todo estuviera fijado, no tendría sentido deliberar, y sin embargo vemos que nuestras decisiones son un principio de lo que va a ocurrir. Hay cosas, como el manto que puede cortarse o gastarse, que pueden ser de una manera o de otra. La solución que propone está en la última parte, y es más sutil de lo que parece. Aristóteles no dice que la disyunción "habrá batalla o no habrá batalla" sea falsa. Al contrario, dice que es necesaria. Lo que dice es que no es necesario ninguno de los dos lados por separado, y que, de las dos afirmaciones, ninguna es "todavía" verdadera ni falsa. La disyunción es verdadera, pero ninguno de los disyuntos lo es. Para la lógica clásica, que define el valor de verdad de una disyunción a partir del de sus partes, esto es casi imposible de entender.

La comparación con Brouwer es iluminadora, porque las dos posiciones se parecen y se diferencian a la vez. Se parecen en que las dos niegan que toda afirmación tenga desde ya un valor de verdad fijo, independiente de lo que hagamos o sepamos, y en que las dos asocian la verdad a algo que todavía no ha ocurrido: la batalla, en Aristóteles, y la construcción de una demostración, en Brouwer. Las dos ven en el tiempo la clave del problema. Brouwer, como Kant, fundaba las matemáticas en la intuición del tiempo, y la verdad de una afirmación matemática depende, para él, de lo que el matemático ha construido hasta el momento.

Se diferencian, sin embargo, en un punto decisivo. Aristóteles acepta la disyunción "habrá batalla o no habrá batalla" como necesaria, aunque ninguno de sus lados sea todavía verdadero. Brouwer, en cambio, no afirma "la sucesión aparece o no aparece" mientras no tenga una demostración de uno de los lados, porque para él una demostración de una disyunción es una demostración de uno de los disyuntos. Aristóteles mantiene el tercero excluido y suspende la bivalencia, el principio de que cada afirmación es verdadera o falsa. Brouwer suspende las dos. Esta diferencia, que en la clase parece un detalle, es la diferencia entre la lógica de Aristóteles y la de Brouwer, y los lógicos del siglo XX, como Jan Łukasiewicz, que creó la primera lógica de tres valores pensando precisamente en este capítulo, tardaron décadas en aclararla.

## 9. La lógica de Heyting y sus modelos

En 1930 Heyting dio una presentación formal de la lógica intuicionista: un sistema de axiomas y reglas, parecido al de la lógica clásica, pero sin el tercero excluido ni la eliminación de la doble negación. A Brouwer no le gustó del todo, porque para él la lógica era una descripción posterior y siempre incompleta de las construcciones, y no su fundamento. Pero la formalización permitió estudiar la lógica intuicionista con los métodos de Hilbert, y se descubrieron cosas sorprendentes.

**No hay una tabla de verdad finita.** La lógica clásica tiene una tabla de dos valores: una fórmula es válida si es verdadera para todas las combinaciones de verdadero y falso. Gödel demostró en 1932 que no hay ninguna tabla con un número finito de valores que caracterice exactamente la lógica intuicionista. Una tabla de tres valores, por ejemplo, invalida el tercero excluido, pero valida otras fórmulas que la lógica intuicionista no acepta.

**Los modelos de Kripke.** En 1965 Saul Kripke dio una manera intuitiva de entender la lógica intuicionista. Un modelo de Kripke es un conjunto de "estados de conocimiento", ordenados por el tiempo: de cada estado se puede pasar a otros en que se sabe más. En cada estado, algunas afirmaciones están demostradas y otras no, y lo que se demostró ya no se pierde. Una afirmación "no p" vale en un estado si p no se llega a demostrar en ningún estado posterior. "Si p, entonces q" vale si en todo estado posterior en que se demuestre p, se demuestra también q. Y el tercero excluido falla en un estado en que p todavía no se ha demostrado, pero puede llegar a demostrarse más adelante.

El programa siguiente evalúa seis fórmulas de tres maneras: con la tabla clásica de dos valores, con una tabla de tres valores, en la que el valor intermedio significa "todavía no decidido", y en un modelo de Kripke con tres estados, un estado inicial 0 y dos maneras distintas de seguir, 1 y 2, en la primera de las cuales se demuestra p y en la segunda q.

```python
# Lógicas sin tercero excluido: tres valores de verdad, y un modelo de Kripke
P, Q, FALSO = "p", "q", "⊥"
def no(a):    return ("->", a, FALSO)
def o(a, b):  return ("o", a, b)
def y(a, b):  return ("y", a, b)
def si(a, b): return ("->", a, b)

formulas = {
    "p o no p": o(P, no(P)),
    "no no p -> p": si(no(no(P)), P),
    "p -> no no p": si(P, no(no(P))),
    "no no (p o no p)": no(no(o(P, no(P)))),
    "(p -> q) o (q -> p)": o(si(P, Q), si(Q, P)),
    "no (p y q) -> (no p o no q)": si(no(y(P, Q)), o(no(P), no(Q))),
}

def valor(f, v):                          # v da 0, 0.5 o 1 a cada letra
    if f == FALSO: return 0
    if isinstance(f, str): return v[f]
    op, a, b = f
    A, B = valor(a, v), valor(b, v)
    if op == "y": return min(A, B)
    if op == "o": return max(A, B)
    return 1 if A <= B else B             # implicación de Heyting en una cadena

# Kripke: mundos 0, 1 y 2, donde 1 y 2 son dos maneras distintas de seguir investigando desde 0
despues = {0: [0, 1, 2], 1: [1], 2: [2]}
sabido = {"p": {1}, "q": {2}}            # p se llega a demostrar en el mundo 1, q en el 2
def fuerza(f, w):
    if f == FALSO: return False
    if isinstance(f, str): return w in sabido[f]
    op, a, b = f
    if op == "y": return fuerza(a, w) and fuerza(b, w)
    if op == "o": return fuerza(a, w) or fuerza(b, w)
    return all(fuerza(b, u) for u in despues[w] if fuerza(a, u))

for nombre, f in formulas.items():
    clasica = all(valor(f, {"p": p, "q": q}) == 1 for p in (0, 1) for q in (0, 1))
    tres = all(valor(f, {"p": p, "q": q}) == 1 for p in (0, 0.5, 1) for q in (0, 0.5, 1))
    print(f"{nombre}: clásica {clasica}, tres valores {tres}, Kripke en el mundo 0 {fuerza(f, 0)}")

# Salida:
# p o no p: clásica True, tres valores False, Kripke en el mundo 0 False
# no no p -> p: clásica True, tres valores False, Kripke en el mundo 0 True
# p -> no no p: clásica True, tres valores True, Kripke en el mundo 0 True
# no no (p o no p): clásica True, tres valores True, Kripke en el mundo 0 True
# (p -> q) o (q -> p): clásica True, tres valores True, Kripke en el mundo 0 False
# no (p y q) -> (no p o no q): clásica True, tres valores True, Kripke en el mundo 0 False
```

Las seis fórmulas son válidas en la lógica clásica. El tercero excluido falla tanto en la tabla de tres valores como en el modelo de Kripke. La doble negación, "si no no p, entonces p", falla en la tabla de tres valores, pero no en este modelo de Kripke en particular: un modelo puede no bastar para refutar todas las fórmulas que no son válidas, y para esta haría falta otro. Las fórmulas "si p, entonces no no p" y "no no (p o no p)" valen en todas partes, como se explicó en la sección 4: son teoremas intuicionistas. La última, por cierto, es un caso de un teorema de Valery Glivenko de 1929, según el cual, si una fórmula de la lógica proposicional es una tautología clásica, su doble negación es un teorema intuicionista.

Las dos últimas filas muestran el resultado de Gödel en acción. "(p → q) o (q → p)" y la ley de De Morgan "si no (p y q), entonces no p o no q" valen en la tabla de tres valores, pero fallan en el modelo de Kripke. En el estado 0, ni p implica q ni q implica p, porque hay un futuro en que se demuestra p sin q y otro en que se demuestra q sin p. Y "no (p y q)" vale en 0, porque p y q nunca se demuestran juntos, pero ni "no p" ni "no q" valen en 0, porque cada una se demuestra en algún futuro. La tabla de tres valores, que ordena los estados en una sola línea, no puede representar dos futuros que se ramifican. Por eso hace falta la estructura en árbol de Kripke, o una tabla con infinitos valores.

## 10. El continuo intuicionista

La crítica del tercero excluido no fue solo negativa. Brouwer construyó una teoría alternativa del continuo, de los números reales, con propiedades que la matemática clásica considera falsas. La pieza central son las **sucesiones de elección libre**: sucesiones infinitas de números que el matemático va eligiendo paso a paso, sin una ley que las determine de antemano, y de las que en cada momento solo se conoce un trozo finito. Un número real, para Brouwer, es algo así como una sucesión de aproximaciones cada vez más finas, que puede estar dada por una regla, como la raíz de 2 de Kronecker, o elegirse libremente.

De esta concepción se sigue un teorema asombroso: **toda función de los números reales en los números reales es continua**. La idea es que, para calcular el valor de una función en un número, la función solo puede usar un trozo finito de la sucesión que lo representa, porque nunca dispone de la sucesión entera. Así que números muy próximos, que coinciden en ese trozo, tienen que recibir valores próximos. Una función con un salto, como la que vale 0 para los negativos y 1 para los demás, no está definida en todos los reales intuicionistas, porque para un número como el x de la sección 6 no sabemos a qué lado del salto está.

Este teorema contradice la matemática clásica, donde hay funciones discontinuas, y muestra que el intuicionismo no es simplemente "la matemática clásica sin algunas demostraciones", sino otra matemática, con teoremas propios. La versión de Errett Bishop, que la clase 09 mencionó, es más modesta: no afirma nada que contradiga la matemática clásica, sino que se limita a demostrar constructivamente lo que puede, y sus teoremas son a la vez clásicos e intuicionistas.

## 11. La querella con Hilbert

Hilbert vio en el intuicionismo una amenaza para todo lo que la matemática había conseguido en el siglo XIX. Si se aceptaba la crítica de Brouwer, había que abandonar buena parte del análisis, la teoría de conjuntos de Cantor y los métodos de existencia que Hilbert mismo había usado desde 1888. En conferencias de la década de 1920 lo dijo con imágenes que se hicieron célebres, aquí en paráfrasis: nadie nos expulsará del paraíso que Cantor creó para nosotros; quitar al matemático el tercero excluido sería como quitar al astrónomo el telescopio o al boxeador el uso de los puños.

Pero Hilbert no respondió solo con imágenes. Su programa, que la clase 12 estudia, fue un intento de conceder a Brouwer la parte de razón que tenía, y de usarla contra él. Hilbert aceptaba que solo la matemática finita, la que trata de objetos finitos con procedimientos que terminan, es segura sin discusión. Lo que proponía era usar esa matemática finita para demostrar que la matemática clásica, con todo su infinito y su tercero excluido, no lleva a contradicciones. Si lo lograba, el infinito quedaría justificado como un instrumento útil, aunque sus afirmaciones no tuvieran un sentido intuitivo.

La disputa terminó mal en lo personal. En 1928 Hilbert, que dirigía la revista *Mathematische Annalen*, consiguió que Brouwer fuera excluido de su comité editorial. Einstein, que también era editor, se negó a participar y describió el asunto, en una carta, como una guerra de ranas y ratones, aludiendo a una vieja parodia griega de la *Ilíada*. Brouwer, herido, se retiró casi por completo de la vida matemática durante años.

## 12. Brouwer en el mapa

El intuicionismo no ganó la querella. La gran mayoría de los matemáticos siguió y sigue usando el tercero excluido, la teoría de conjuntos y las demostraciones de existencia no constructivas. Pero dejó tres herencias que siguen creciendo.

La primera es la **lógica intuicionista** como objeto de estudio, que resultó ser la lógica de muchas estructuras matemáticas, como los espacios topológicos y los topos de la teoría de categorías, que el curso verá en el módulo 05. La segunda es la **matemática constructiva**, de Bishop y sus seguidores, que muestra cuánto se puede hacer sin el tercero excluido. La tercera, la más inesperada, es la **informática**: la correspondencia de Curry y Howard convirtió la lógica de Brouwer en la lógica de los programas, y los asistentes de demostración que hoy verifican teoremas y programas críticos son, en su núcleo, máquinas intuicionistas.

Y queda una herencia filosófica. Michael Dummett, en la segunda mitad del siglo XX, reformuló el intuicionismo como una tesis sobre el significado: entender una afirmación es saber qué contaría como una demostración de ella, y no saber en qué condiciones sería verdadera independientemente de toda demostración. Si eso es así, argumentaba Dummett, el tercero excluido pierde su justificación no solo en matemáticas, sino en cualquier ámbito donde la verdad pueda escapar a nuestra capacidad de comprobarla. Es la pregunta de Aristóteles sobre la batalla de mañana, extendida a todo.

## 13. Ejercicios

1. Enuncia la ley del tercero excluido y explica por qué Brouwer la acepta para colecciones finitas y no para infinitas.
2. Da tu propio ejemplo de una afirmación matemática de la que hoy no se tiene demostración ni refutación. ¿Qué haría falta para obtener una de las dos?
3. Con la interpretación de la sección 4, explica qué es una demostración de "existe un número par mayor que 10 que es suma de dos primos". Dala.
4. Explica por qué "si p, entonces no no p" es intuicionistamente válida, pero "si no no p, entonces p" no lo es.
5. En el programa de la sección 6, ¿qué pasaría con x si se descubriera que la sucesión 0123456789 empieza en una cifra de lugar impar?
6. En la tabla de tres valores del programa, ¿cuál es el valor de "p o no p" cuando p vale 0,5? ¿Y el de "no no p"?
7. En el modelo de Kripke del programa, explica por qué "no p" no vale en el estado 0 y sí en el estado 2.
8. ¿Qué diferencia hay entre negar la bivalencia y negar el tercero excluido? Usa a Aristóteles y a Brouwer como ejemplos.
9. Escribe en Python una función que reciba una función `f` de enteros en booleanos y un límite `n`, y devuelva un testigo de "existe un k menor que n con f(k)" si lo hay. ¿Por qué no se puede quitar el límite y seguir teniendo una función que siempre termina y responde "sí" o "no"?
10. Hilbert comparó el tercero excluido con el telescopio del astrónomo. ¿Es buena la analogía? ¿Qué respondería Brouwer?

## 14. Respuestas razonadas

1. La ley dice que, para toda afirmación p, vale p o no p. En una colección finita, cualquier pregunta sobre sus elementos se puede responder revisándolos todos, y la revisión da una demostración de una de las dos alternativas. En una totalidad infinita no se pueden revisar todos los elementos, y no hay garantía de que tengamos o vayamos a tener una demostración de p o de no p.
2. Por ejemplo, "hay infinitos primos gemelos", "todo número par mayor que 2 es suma de dos primos" o "la sucesión de Collatz llega a 1 desde cualquier número". Para refutar las dos últimas bastaría un contraejemplo, que una búsqueda podría encontrar; para demostrarlas haría falta un argumento general.
3. Basta un objeto con su comprobación: 12 es par, es mayor que 10, y 12 = 5 + 7, con 5 y 7 primos. La demostración es el número 12 junto con esa descomposición y la comprobación de que 5 y 7 son primos.
4. Dada una demostración de p, una supuesta demostración de no p es un método que convierte demostraciones de p en contradicciones; aplicándola a la de p se obtiene una contradicción. Eso es un método que convierte demostraciones de no p en contradicciones, es decir, una demostración de no no p. En cambio, de una demostración de que no p lleva a una contradicción no se obtiene, en general, una construcción de p: sabemos que p no puede fallar, pero no tenemos p.
5. Si empezara en un lugar impar k, x sería (−1/2) elevado a k, que es negativo. Si empezara en un lugar par, sería positivo. Si nunca apareciera, sería 0. Mientras no se sepa, no se puede afirmar ninguna de las tres cosas intuicionistamente.
6. Con p = 0,5, "no p" vale 0, porque 0,5 no es menor o igual que 0, y entonces la implicación vale el segundo término, 0. "p o no p" es el máximo de 0,5 y 0, que es 0,5, y no 1: no es válida. "no no p" es "no 0", que vale 1.
7. "No p" vale en un estado si p no se demuestra en ningún estado posterior. Desde el estado 0 se puede llegar al estado 1, donde p se demuestra, así que "no p" no vale en 0. Desde el estado 2 solo se llega al estado 2, donde p no se demuestra, así que "no p" vale en 2.
8. Negar la bivalencia es negar que toda afirmación sea verdadera o falsa; negar el tercero excluido es negar la fórmula "p o no p". Aristóteles, según una lectura común, niega la bivalencia para los futuros contingentes, porque "habrá batalla" no es todavía verdadera ni falsa, pero acepta como necesaria la disyunción. Brouwer no acepta la disyunción mientras no tenga una demostración de uno de sus lados, así que suspende el tercero excluido, y con él la bivalencia.
9. Una versión: `def testigo(f, n): return next((k for k in range(n) if f(k)), None)`. Con el límite, la búsqueda termina y decide. Sin el límite, si no existe tal k, la búsqueda no termina nunca, así que no hay manera de responder "no" en un tiempo finito. Para una f arbitraria, ningún programa puede decidir la pregunta sin límite, por el mismo tipo de razón que hace indecidible el problema de la parada de Turing.
10. La analogía sugiere que el tercero excluido es un instrumento que amplía lo que podemos ver, y que renunciar a él es renunciar a conocimiento. Brouwer respondería que el telescopio muestra cosas que están ahí, mientras que el tercero excluido aplicado al infinito afirma cosas que nadie ha visto ni puede ver, como que una sucesión aparece o no aparece en pi. Para él no amplía el conocimiento, sino que lo finge.

## 15. Conexión con la investigación

La lógica intuicionista es hoy una de las áreas más activas de la lógica, sobre todo por su relación con la informática. La **teoría de tipos homotópica**, desarrollada desde 2006 por Vladimir Voevodsky, Steve Awodey y otros, es una teoría de tipos intuicionista que da una nueva interpretación de la igualdad, inspirada en la topología, y propone un nuevo fundamento para las matemáticas en el que las demostraciones pueden verificarse en computadora. Se presentó en un libro colectivo de 2013, escrito en el Instituto de Estudios Avanzados de Princeton.

En **matemática constructiva**, se sigue estudiando cuáles teoremas clásicos tienen versiones constructivas, y con qué contenido computacional. Una línea relacionada, la **extracción de programas**, obtiene algoritmos de demostraciones clásicas mediante traducciones como la de Gödel y Gentzen de 1933, que transforma demostraciones clásicas en intuicionistas. En **filosofía**, la discusión iniciada por Dummett sobre el antirrealismo y el significado sigue abierta, y conecta el intuicionismo con la filosofía del lenguaje y con la pregunta de Aristóteles sobre el futuro.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Aristóteles, *On Interpretation*, traducción de O. F. Owen (1853), en Wikisource](https://en.wikisource.org/wiki/Organon_(Owen)/On_Interpretation) — el capítulo 9 es el de la batalla naval (inglés).

**Gratuitos**

- [Moschovakis, "Intuitionistic Logic", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/logic-intuitionistic/) — la lógica de Heyting, sus modelos y su historia (inglés).
- [Zach, "Intuitionists need new examples"](https://richardzach.org/2005/04/intuitionists-need-new-examples/) — nota breve sobre la sucesión 0123456789 en pi y los ejemplos de Brouwer (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — el capítulo sobre el intuicionismo trata a Brouwer, Heyting y Dummett (inglés).
