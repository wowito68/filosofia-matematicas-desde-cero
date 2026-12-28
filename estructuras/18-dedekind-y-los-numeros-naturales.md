---
title: "18 · Dedekind y los números naturales"
layout: default
nav_order: 2
permalink: /estructuras/dedekind-y-los-numeros-naturales/
parent: "05 · Estructuras"
---
# 18 · Dedekind y los números naturales: qué son y para qué sirven los números

**Duración sugerida:** 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** las clases 06 (Frege y el logicismo), 09 (Kronecker y los números enteros) y 17 (Dedekind y la continuidad).

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

En 1888, dieciséis años después de su folleto sobre la continuidad, Dedekind publicó otro, más largo y más difícil, con un título que es una pregunta: *¿Qué son y para qué sirven los números?* La respuesta del prólogo es célebre: "los números son creaciones libres del espíritu humano". Pero el libro no es una declaración filosófica, sino una construcción minuciosa, en 172 párrafos numerados, de la aritmética a partir de dos nociones: la de sistema, lo que hoy llamamos conjunto, y la de aplicación, lo que hoy llamamos función. En él aparecen por primera vez una definición precisa de conjunto infinito, una demostración de que el principio de inducción es válido y de que las definiciones por recursión están bien hechas, y la idea de que todos los sistemas que se comportan como los números naturales son, en lo esencial, el mismo.

Las secciones 1 a 7 presentan el proyecto, la definición de infinito, las cuatro condiciones que caracterizan a los números naturales, el teorema de que esas condiciones los determinan por completo y la discusión sobre la "creación libre". Haz a mano el ejercicio de la sección 5 antes de correr el código. La sección 8 es la lectura: el prólogo de la primera edición y los párrafos 1, 64, 66, 71, 73 y 134, traducidos del alemán. Las secciones 9 a 12 tratan la comparación con Frege y con Peano, la demostración de que existen sistemas infinitos, la diferencia entre la lógica de primer y de segundo orden y la pregunta que esta clase deja para la siguiente: si hay muchos sistemas de números, ¿cuál es el verdadero?

## Qué aprenderás

- Explicar el proyecto de Dedekind de fundar la aritmética en las nociones de conjunto y de aplicación.
- Enunciar la definición de Dedekind de conjunto infinito y aplicarla a ejemplos.
- Enunciar las cuatro condiciones de un sistema simplemente infinito y explicar el papel de cada una.
- Explicar el teorema de categoricidad: todos los sistemas simplemente infinitos son isomorfos.
- Discutir la demostración de Dedekind de que existen sistemas infinitos y las objeciones que recibió.
- Comparar el enfoque de Dedekind con el de Frege y con los axiomas de Peano.
- Implementar en Python la comprobación de las cuatro condiciones, la búsqueda exhaustiva de sistemas finitos y la traducción entre tres versiones distintas de los números naturales.

## 1. El proyecto de 1888

Dedekind empezó a escribir el libro en los años setenta, poco después del folleto sobre la continuidad, y lo terminó en 1887, según cuenta en el prólogo, con muchas interrupciones. El primer borrador, de unas pocas hojas, circuló entre algunos colegas. La publicación tuvo una ocasión precisa: en 1887 aparecieron en un volumen de homenaje al filósofo Eduard Zeller dos artículos sobre el concepto de número, uno de Leopold Kronecker, el de la clase 09, y otro de Hermann von Helmholtz. Dedekind consideró que su enfoque se parecía al de ellos en algunos puntos, pero que su fundamentación era esencialmente distinta, y decidió publicarlo.

El proyecto es el de la clase 17 llevado al principio de todo. En 1872 Dedekind había mostrado cómo construir los reales a partir de los racionales, y señalado que los racionales se construyen a partir de los enteros, y estos a partir de los naturales. Quedaba la base: ¿qué son los números naturales, y por qué valen para ellos las leyes de la aritmética y el principio de inducción? La respuesta de Dedekind es que los números naturales se pueden definir, y sus leyes demostrar, usando solo dos nociones lógicas: la de **sistema**, una colección de cosas cualesquiera, y la de **aplicación**, una ley que a cada elemento de un sistema le asigna una cosa. Por eso dice, en la primera frase del prólogo, que la aritmética es una parte de la lógica.

Hay que entender bien este "lógica". Para Dedekind, como para Frege, la lógica no es solo el cálculo de las inferencias, sino la teoría de los conceptos más generales del pensamiento, y entre ellos incluía los conjuntos y las funciones. Hoy diríamos que fundó la aritmética en la teoría de conjuntos, y que eso es matemática, no lógica. Pero la distinción no estaba trazada en 1888, y la paradoja de Russell, de la clase 07, sería la que la obligaría a trazarse.

## 2. Una definición de infinito

El primer gran resultado del libro es una definición precisa de lo que significa ser infinito. Antes de Dedekind, un conjunto infinito era uno que no se acaba, que no tiene un número de elementos, una definición negativa que suponía saber de antemano qué es un número. Dedekind invirtió el orden: definió primero el infinito, sin usar números, y después definió los números a partir de él.

Su definición, el párrafo 64, dice que un sistema es **infinito** si es semejante a una parte propia de sí mismo, es decir, si hay una aplicación inyectiva del sistema en una parte de sí mismo que no es el sistema entero. Los números naturales cumplen esta condición: la aplicación que lleva cada número a su doble, o a su siguiente, es inyectiva y su imagen es una parte propia, los pares o los números a partir del segundo. Es la paradoja de Galileo, de la clase 05, convertida en definición: lo que parecía una rareza del infinito, que el todo pueda ser igual a una de sus partes, es lo que lo caracteriza.

Dedekind reconoce, en el prólogo de la segunda edición, que la propiedad ya la habían señalado Bernard Bolzano en 1851 y Cantor en 1878, pero subraya que ninguno de los dos la había convertido en definición ni había construido sobre ella la ciencia de los números. Un sistema que no es infinito en este sentido es **finito**, y Dedekind demuestra, con mucho trabajo, que los sistemas finitos así definidos son exactamente los que tienen un número natural de elementos.

## 3. Las cuatro condiciones

El centro del libro es el párrafo 71, que define un **sistema simplemente infinito**. Es un sistema N con una aplicación de N en sí mismo, que podemos llamar "siguiente", y un elemento distinguido, que Dedekind llama 1, que cumplen cuatro condiciones.

- **Alfa.** La aplicación lleva N en N: el siguiente de un elemento de N está en N.
- **Beta.** N es la **cadena** de 1: está formado por 1, el siguiente de 1, el siguiente de ese, y así; no hay en N nada que no se alcance desde 1 aplicando la aplicación una y otra vez.
- **Gamma.** 1 no es el siguiente de ningún elemento de N.
- **Delta.** La aplicación es inyectiva: elementos distintos tienen siguientes distintos.

Cada condición excluye una manera de fallar. Sin gamma, la sucesión podría volver al principio, como las horas de un reloj. Sin delta, dos números podrían tener el mismo siguiente, y la sucesión podría atascarse o confluir. Sin beta, N podría contener elementos extraños, que no se alcanzan desde 1: por ejemplo, además de los números, un ciclo aparte de dos elementos que se suceden uno al otro, o una segunda copia de los números que empieza en otra parte. En una carta de 1890 al profesor de enseñanza media Hans Keferstein, Dedekind explicó, en paráfrasis, que la condición beta era la más delicada, porque es la que impide la entrada de esos "intrusos ajenos" al sistema, y que para formularla sin usar los números que quería definir había necesitado la noción de cadena.

La cadena es la idea técnica más original del libro. La cadena de un elemento a es la intersección de todos los sistemas que contienen a a y que se llevan en sí mismos por la aplicación: es el menor sistema cerrado que contiene a a. Con esta definición, el principio de inducción se convierte en un teorema, el párrafo 80: si una propiedad la tiene 1, y si cuando la tiene un número la tiene también su siguiente, entonces la tiene todo N, porque el sistema de los elementos con la propiedad es cerrado y contiene a 1, y por tanto contiene a la cadena de 1, que es N.

## 4. Abstracción y categoricidad

Después de definir los sistemas simplemente infinitos, Dedekind hace algo que lo distingue de todos sus contemporáneos. No dice que los números naturales sean un sistema simplemente infinito particular. Dice, en el párrafo 73, que si en un sistema simplemente infinito se hace abstracción de la naturaleza particular de sus elementos, conservando solo que son distintos y las relaciones que la aplicación establece entre ellos, esos elementos se llaman números naturales. Y que, en vista de esa liberación de todo otro contenido, los números pueden llamarse con razón una creación libre del espíritu humano.

Lo que justifica la abstracción es un teorema, el párrafo 132: todos los sistemas simplemente infinitos son **semejantes** entre sí, es decir, entre dos cualesquiera de ellos hay una biyección que respeta el elemento inicial y la aplicación siguiente. Hoy se dice que la teoría es **categórica**: sus modelos son todos isomorfos. Por eso, dice el párrafo 134, todo enunciado sobre los números que solo hable de lo que se sigue de la aplicación vale igual en cualquier sistema simplemente infinito, y pasar de uno a otro es como traducir un enunciado aritmético de una lengua a otra. Las leyes de la aritmética no dependen de qué sean los números, sino solo de cómo están ordenados.

Para demostrar el teorema, y para definir la suma y el producto, Dedekind necesitó otro resultado nuevo, el párrafo 126, el **teorema de la recursión**: si se fija un valor para 1 y una regla para pasar del valor de un número al de su siguiente, hay una única función definida en todo N que cumple esas condiciones. Parece evidente, y nadie lo había demostrado. Dedekind lo hizo, y con él la suma se define así: a más 1 es el siguiente de a, y a más el siguiente de b es el siguiente de a más b. El producto y la potencia se definen de la misma manera, y todas sus propiedades se demuestran por inducción.

## 5. Ejemplo a mano: sistemas que no son los números

Haz este ejercicio con papel y lápiz. Para cada uno de los sistemas siguientes, con su elemento inicial y su aplicación siguiente, decide cuáles de las cuatro condiciones de Dedekind se cumplen y cuáles no.

1. Las horas de un reloj de diez horas, del 0 al 9, con el 0 como inicio, y como siguiente la hora que viene después: el siguiente del 9 es el 0.
2. Un contador del 0 al 9 que, al llegar al 9, se queda en el 9.
3. Los números del 0 al 4, con el 0 como inicio y el siguiente usual, salvo que el siguiente del 4 es el 4, junto con dos elementos más, a y b, tales que el siguiente de a es b y el de b es a.
4. Los números naturales con el 0 como inicio y como siguiente de cada número su doble.
5. Ahora piensa en cualquier sistema finito. ¿Puede cumplir a la vez las condiciones gamma y delta? Si la aplicación es inyectiva y el inicio no es imagen de nadie, ¿cuántos elementos hay en la imagen?

En el reloj falla gamma, porque el 0 es el siguiente del 9. En el contador falla delta, porque el 8 y el 9 tienen el mismo siguiente. En el tercer sistema falla beta, porque a y b no se alcanzan desde el 0, y falla delta, porque el 3 y el 4 tienen el mismo siguiente. En el cuarto falla gamma de otro modo: el 0 es el doble de 0, y además la cadena del 0 es solo el 0, así que falla beta. La pregunta final es la clave: en un sistema finito, una aplicación inyectiva tiene una imagen con tantos elementos como el sistema, y por tanto la imagen es todo el sistema; entonces el inicio es imagen de alguien y gamma falla. Ningún sistema finito es simplemente infinito, como el nombre indica.

## 6. Ejemplo en Python sin dependencias

El programa implementa las cuatro condiciones como comprobaciones sobre un sistema finito, representado por una lista de elementos, un diccionario que da el siguiente de cada uno y un elemento inicial. La función `cadena` calcula la cadena de Dedekind del inicio, recorriendo los siguientes hasta que se repiten. El programa prueba los tres primeros sistemas del ejercicio y después hace una búsqueda exhaustiva: para cada tamaño de 1 a 5, recorre todas las aplicaciones posibles del sistema en sí mismo y cuenta cuántas cumplen las cuatro condiciones.

```python
# Las cuatro condiciones de Dedekind (71) para un sistema S con una aplicación phi y un elemento inicial
from itertools import product

def cadena(inicio, phi):
    """La cadena de Dedekind: lo que se alcanza desde el inicio aplicando phi una y otra vez."""
    vistos, actual = [], inicio
    while actual not in vistos:
        vistos.append(actual)
        actual = phi[actual]
    return set(vistos)

def condiciones(S, phi, inicio):
    return {
        "alfa: phi lleva S en S": all(phi[s] in S for s in S),
        "beta: S es la cadena del inicio": cadena(inicio, phi) == set(S),
        "gamma: el inicio no es imagen de nadie": inicio not in phi.values(),
        "delta: phi es inyectiva": len(set(phi.values())) == len(S),
    }

ejemplos = {
    "reloj de 10 horas": (range(10), {k: (k + 1) % 10 for k in range(10)}, 0),
    "contador que se atasca en 9": (range(10), {k: min(k + 1, 9) for k in range(10)}, 0),
    "números del 0 al 4 más un ciclo aparte": (["0", "1", "2", "3", "4", "a", "b"],
        {"0": "1", "1": "2", "2": "3", "3": "4", "4": "4", "a": "b", "b": "a"}, "0"),
}
for nombre, (S, phi, inicio) in ejemplos.items():
    fallan = [c for c, ok in condiciones(S, phi, inicio).items() if not ok]
    print(f"{nombre}: falla {', '.join(c.split(':')[0] for c in fallan)}")

# Ningún sistema finito cumple las cuatro: se comprueba con todas las aplicaciones de S en S
for n in range(1, 6):
    S = range(n)
    buenas = 0
    for imagenes in product(S, repeat=n):
        phi = dict(zip(S, imagenes))
        if all(condiciones(S, phi, 0).values()):
            buenas += 1
    print(f"tamaño {n}: {n ** n} aplicaciones probadas, {buenas} cumplen las cuatro condiciones")

# Salida:
# reloj de 10 horas: falla gamma
# contador que se atasca en 9: falla delta
# números del 0 al 4 más un ciclo aparte: falla beta, delta
# tamaño 1: 1 aplicaciones probadas, 0 cumplen las cuatro condiciones
# tamaño 2: 4 aplicaciones probadas, 0 cumplen las cuatro condiciones
# tamaño 3: 27 aplicaciones probadas, 0 cumplen las cuatro condiciones
# tamaño 4: 256 aplicaciones probadas, 0 cumplen las cuatro condiciones
# tamaño 5: 3125 aplicaciones probadas, 0 cumplen las cuatro condiciones
```

Los tres sistemas fallan donde el ejercicio decía. La búsqueda exhaustiva prueba 1, 4, 27, 256 y 3125 aplicaciones, que son todas las aplicaciones de un sistema de tamaño 1, 2, 3, 4 y 5 en sí mismo, y ninguna cumple las cuatro condiciones. El resultado confirma lo que el razonamiento de la sección 5 demuestra en general: los sistemas simplemente infinitos son infinitos. Pero hay que notar lo que el programa no puede hacer. Puede comprobar que los sistemas finitos fallan, pero no puede construir un sistema simplemente infinito, porque tendría que tener infinitos elementos. La existencia de un sistema así no se puede comprobar con un programa: hay que demostrarla, o postularla. Es la cuestión de la sección 10.

## 7. "Creaciones libres del espíritu humano"

La frase del prólogo, "los números son creaciones libres del espíritu humano", se ha leído de muchas maneras, y conviene ver qué dice el propio texto. En el prólogo, Dedekind la explica por su función: los números sirven para captar con más facilidad y precisión la diversidad de las cosas. Y la explica por su origen: cuando contamos, ponemos en correspondencia unas cosas con otras, y esa capacidad del espíritu de "referir cosas a cosas", sin la cual no hay pensamiento posible, es la base de toda la ciencia de los números. En el párrafo 73 la frase reaparece con un sentido más preciso: los números son una creación libre en el sentido de que se obtienen por **abstracción**, liberando a los elementos de un sistema simplemente infinito de todo contenido salvo su posición en el orden.

Hay que distinguir esta "creación" de la del intuicionismo de Brouwer, de la clase 11. Para Brouwer, los números son construcciones mentales que se hacen paso a paso en el tiempo, y no existen antes de construirse. Para Dedekind, la creación es un acto de abstracción que se hace de una vez sobre un sistema infinito completo, cuya existencia se demuestra con argumentos que Brouwer rechazaría. Y hay que distinguirla también del formalismo: Dedekind no dice que los números sean signos, sino que son lo que queda de un sistema cuando se olvida todo salvo su estructura.

La lectura que se ha impuesto en la filosofía actual es la **estructuralista**: los números naturales no son objetos con una naturaleza propia, sino posiciones en una estructura, la de los sistemas simplemente infinitos. El número 3 no es nada más que el tercer lugar de esa estructura, y preguntar de qué está hecho no tiene sentido. Dedekind no usó la palabra "estructura", pero los párrafos 73 y 134 contienen la idea, y la clase 19 la desarrollará.

## 8. Lectura: Dedekind, qué son y para qué sirven los números

**Contexto.** El libro se publicó en 1888 y se reimprimió sin cambios en 1893 y en 1911. Los pasajes traducidos son del prólogo de la primera edición, firmado en Harzburg el 5 de octubre de 1887, y de los párrafos 1, 64, 66, 71, 73 y 134. Dedekind llama "sistema" a lo que hoy se llama conjunto, "aplicación" a una función, "semejante" a una aplicación inyectiva y a dos sistemas entre los que hay una biyección, y "cadena" al menor sistema que contiene un elemento y que la aplicación lleva en sí mismo. En el párrafo 71, la cadena de 1 se escribe con un cero como subíndice, y la imagen de N por la aplicación, con un apóstrofo. La expresión griega del prólogo imita un dicho atribuido a Platón, "Dios siempre geometriza", y significa "el hombre siempre aritmetiza". La traducción se ha hecho sobre la segunda edición, de 1893.

> Lo que es demostrable no debe creerse en la ciencia sin demostración. Por evidente que parezca esta exigencia, no puede considerarse cumplida todavía, según creo, ni siquiera en la fundamentación de la ciencia más simple, a saber, de aquella parte de la lógica que trata de la teoría de los números, ni siquiera en las exposiciones más recientes. Al llamar a la aritmética (álgebra, análisis) solo una parte de la lógica, declaro ya que considero el concepto de número completamente independiente de las representaciones o intuiciones del espacio y del tiempo, y que lo considero más bien una emanación inmediata de las leyes puras del pensamiento. Mi respuesta principal a la pregunta planteada en el título de este escrito dice: los números son creaciones libres del espíritu humano, sirven como un medio para captar con más facilidad y más precisión la diversidad de las cosas. […] Si se sigue con exactitud lo que hacemos al contar la cantidad o el número de unas cosas, se llega a considerar la capacidad del espíritu de referir cosas a cosas, de hacer corresponder una cosa a otra, o de representar una cosa por otra, capacidad sin la cual no es posible en absoluto el pensamiento. Sobre este único fundamento, por lo demás totalmente indispensable, debe construirse, en mi opinión, toda la ciencia de los números. […]
>
> Este escrito puede entenderlo cualquiera que posea lo que se llama sentido común; no se requieren para ello en lo más mínimo conocimientos escolares de filosofía o de matemáticas. Pero sé muy bien que más de uno apenas reconocerá en las figuras sombrías que le presento sus números, que lo han acompañado a lo largo de toda la vida como amigos fieles y familiares; se asustará por la larga serie de razonamientos simples, que corresponde a la constitución de nuestro entendimiento escalonado, por el análisis sobrio de las series de pensamientos en que descansan las leyes de los números, y se impacientará por tener que seguir demostraciones de verdades que, según su supuesta intuición interna, le parecen evidentes y ciertas de antemano. Yo, en cambio, veo precisamente en la posibilidad de reducir esas verdades a otras más simples, por larga y aparentemente artificiosa que sea la serie de razonamientos, una prueba convincente de que su posesión, o la creencia en ellas, nunca está dada inmediatamente por la intuición interna, sino que se adquiere siempre solo mediante una repetición más o menos completa de los razonamientos individuales. Quisiera comparar esta actividad del pensamiento, difícil de seguir por la rapidez con que se ejecuta, con la que realiza al leer un lector perfectamente ejercitado; también esta lectura sigue siendo siempre una repetición más o menos completa de los pasos individuales que el principiante tiene que dar al deletrear con esfuerzo; pero al lector ejercitado le basta ya una parte muy pequeña de ellos […] para reconocer la palabra correcta y verdadera, aunque solo con muy grande probabilidad, pues, como es sabido, al corrector más ejercitado también se le escapa de vez en cuando una errata. […] Así, desde nuestro nacimiento, nos vemos llevados constantemente, y en medida cada vez mayor, a referir cosas a cosas y a ejercitar con ello aquella capacidad del espíritu en la que descansa también la creación de los números; mediante este ejercicio incesante, aunque sin propósito, que ya cae en nuestros primeros años de vida, […] adquirimos también un tesoro de verdades propiamente aritméticas, a las que después nuestros primeros maestros apelan como a algo simple, evidente, dado en la intuición interna, y así sucede que algunos conceptos que en realidad son muy compuestos (como, por ejemplo, el del número de unas cosas) se tienen falsamente por simples. […]
>
> 1. En lo que sigue entiendo por una cosa todo objeto de nuestro pensamiento. […]
>
> 64. Definición. Un sistema S se llama infinito si es semejante a una parte propia de sí mismo; en el caso contrario, S se llama un sistema finito.
>
> 66. Teorema. Hay sistemas infinitos. Demostración. Mi mundo de pensamientos, es decir, la totalidad S de todas las cosas que pueden ser objeto de mi pensamiento, es infinito. Pues si s significa un elemento de S, el pensamiento s', que s puede ser objeto de mi pensamiento, es él mismo un elemento de S. […] y [la imagen] es una parte propia de S, porque en S hay elementos (por ejemplo, mi propio yo) que son distintos de todo pensamiento s' de ese tipo y que, por tanto, no están contenidos en ella. […]
>
> 71. Definición. Un sistema N se llama simplemente infinito si hay una aplicación semejante de N en sí mismo tal que N aparece como cadena de un elemento que no está contenido en la imagen de N. […] La esencia de un sistema simplemente infinito N consiste, pues, en la existencia de una aplicación de N y de un elemento 1 que satisfacen las siguientes condiciones: alfa, la imagen de N es parte de N; beta, N es la cadena de 1; gamma, el elemento 1 no está contenido en la imagen de N; delta, la aplicación es semejante.
>
> 73. Definición. Si en la consideración de un sistema simplemente infinito N, ordenado por una aplicación, se prescinde por completo de la naturaleza particular de los elementos, se retiene solamente su distinguibilidad y se captan solo las relaciones en que los pone entre sí la aplicación que los ordena, estos elementos se llaman números naturales, o números ordinales, o también simplemente números, y el elemento fundamental 1 se llama el número fundamental de la serie numérica N. En vista de esta liberación de los elementos de todo otro contenido (abstracción), se puede con razón llamar a los números una creación libre del espíritu humano. Las relaciones o leyes que se derivan únicamente de las condiciones alfa, beta, gamma y delta del párrafo 71, y que por eso son siempre las mismas en todos los sistemas simplemente infinitos ordenados, sean cuales sean los nombres dados accidentalmente a los elementos individuales, forman el objeto inmediato de la ciencia de los números o aritmética. […]
>
> 134. Observación. […] todo enunciado sobre los números, […] en el que se prescinde por completo de la naturaleza particular de los elementos y solo se habla de conceptos que surgen del orden, posee validez completamente general también para cualquier otro sistema simplemente infinito, ordenado por otra aplicación, y sus elementos, y […] la transferencia de uno a otro (por ejemplo, también la traducción de un enunciado aritmético de una lengua a otra) se hace mediante la aplicación considerada en los párrafos 132 y 133, que convierte cada elemento del primer sistema en un elemento del segundo.
>
> — Richard Dedekind, *Was sind und was sollen die Zahlen?*, Braunschweig, Vieweg, 1888; prólogo y §§ 1, 64, 66, 71, 73 y 134, según la segunda edición, 1893 (traducción propia desde el alemán)

**Preguntas guía.**

1. ¿Qué exigencia plantea la primera frase del prólogo? ¿Por qué no estaba cumplida, según Dedekind, en la teoría de los números?
2. ¿Qué capacidad del espíritu pone Dedekind en la base de toda la ciencia de los números? ¿Qué tiene que ver con contar?
3. ¿Qué quiere decir la comparación con el lector ejercitado? ¿Qué dice sobre la "intuición interna" de las verdades aritméticas?
4. ¿Te convence la demostración del párrafo 66? ¿Qué te parece que un teorema matemático se demuestre hablando de "mi mundo de pensamientos" y de "mi propio yo"?
5. Según el párrafo 73, ¿qué queda de los elementos de un sistema simplemente infinito cuando se hace abstracción? ¿Qué relación tiene eso con la frase del prólogo sobre las creaciones libres?

**Comentario.** La primera frase del prólogo es el lema de todo el libro, y es una declaración de guerra contra la evidencia. Dedekind no niega que las verdades aritméticas parezcan evidentes; niega que su evidencia las justifique. El pasaje sobre los lectores que no reconocerán a sus números, sus "amigos fieles y familiares", en las "figuras sombrías" del libro, anticipa la reacción que tendría, y la comparación con la lectura es su respuesta. Lo que parece una intuición inmediata es, según Dedekind, una serie de razonamientos tan bien ejercitada que ya no la notamos, igual que el lector ejercitado no nota que deletrea. La prueba es que podemos equivocarnos, como el corrector que deja pasar una errata: una intuición infalible no se equivocaría. Es un argumento contra Kant, de la clase 03, para quien las verdades aritméticas se apoyan en la intuición del tiempo, y a favor de la tesis de que son una parte de la lógica.

La capacidad de "referir cosas a cosas" es el hilo que une el prólogo con el resto del libro. Contar es poner en correspondencia los objetos contados con los números, y Dedekind convierte esa operación en la noción técnica de aplicación, que le sirve para definir el infinito, las cadenas, la recursión y la semejanza entre sistemas. Esa es su innovación más duradera: la matemática del siglo XX, del álgebra a la topología, se escribió en el lenguaje de los conjuntos y las aplicaciones, y la teoría de categorías de la clase 20 dio un paso más, poniendo las aplicaciones por delante de los conjuntos.

El párrafo 66 es el punto débil del libro, y Dedekind lo sabía. Para que los números existan, tiene que existir al menos un sistema infinito, y su demostración apela al conjunto de todos los objetos posibles de su pensamiento. El argumento tiene dos problemas. El primero es que introduce algo psicológico, "mi mundo de pensamientos" y "mi propio yo", en una teoría que pretendía ser pura lógica; Frege lo criticó por eso. El segundo es más grave: la totalidad de todo lo pensable es justamente el tipo de colección que produce las paradojas de Cantor y de Russell, de la clase 07, porque es la colección de todo. En el prólogo de la tercera edición, de 1911, Dedekind confesó, en paráfrasis, que había dudado en reimprimir el libro, porque esas dificultades habían hecho vacilar su confianza en la seguridad interna de sus fundamentos, aunque seguía creyendo en lo esencial. La salida que se encontró después es la de la sección 10: postular la existencia de un conjunto infinito con un axioma.

Los párrafos 73 y 134 son, en cambio, los más vigentes. El primero define los números, no como un sistema concreto, sino como lo que queda de cualquier sistema simplemente infinito cuando se olvida todo salvo el orden. El segundo explica por qué eso funciona: todos esos sistemas son semejantes, y pasar de uno a otro es como traducir. La comparación con la traducción es exacta y profunda. Una oración dice lo mismo en castellano y en alemán, aunque las palabras sean distintas; un enunciado aritmético dice lo mismo en cualquier sistema simplemente infinito, aunque los elementos sean distintos. Los números, en esta imagen, no son las palabras de ninguna lengua, sino lo que todas las traducciones tienen en común.

## 9. Dedekind, Frege y Peano

En la misma década, otros dos autores trabajaban en la fundamentación de la aritmética, y la comparación con ellos ilumina lo que tiene de propio el enfoque de Dedekind.

**Frege**, de la clase 06, había publicado en 1884 *Los fundamentos de la aritmética*, que Dedekind no conoció hasta un año después de terminar su libro, según dice en el prólogo de la segunda edición. Dedekind reconoce allí que, aunque la concepción de Frege sobre la esencia del número es muy distinta de la suya, hay puntos de contacto muy cercanos, en particular entre la definición de cadena y la definición de Frege de la sucesión en una serie. La diferencia de fondo es que Frege define cada número como un objeto determinado, la extensión de un concepto, y define el 0 y el siguiente de modo que los números sean esos objetos y no otros. Dedekind, en cambio, no le da a los números una naturaleza particular: los define por abstracción a partir de cualquier sistema simplemente infinito. Frege, en el prólogo de sus *Leyes fundamentales de la aritmética*, de 1893, criticó, en paráfrasis, la vaguedad de las nociones de cosa y de sistema de Dedekind y su apelación a la creación. Desde el punto de vista actual, Frege representa el logicismo objetual y Dedekind el estructuralismo.

**Giuseppe Peano** publicó en 1889, un año después de Dedekind, los *Principios de aritmética*, escritos en latín y en una notación simbólica propia, con una lista de axiomas para los números naturales que hoy lleva su nombre. Los axiomas de Peano son, en lo esencial, las cuatro condiciones de Dedekind escritas como axiomas: hay un primer número, todo número tiene un siguiente, el primero no es siguiente de nadie, números distintos tienen siguientes distintos, y todo conjunto que contiene al primero y al siguiente de cada uno de sus elementos contiene a todos los números. Peano reconoció que el libro de Dedekind le había sido útil. La diferencia es de presentación: Peano pone las condiciones como axiomas sobre unos objetos primitivos, los números; Dedekind las pone como definición de un tipo de sistema y demuestra, a partir de la teoría de los sistemas, que esos sistemas existen y son todos semejantes.

## 10. ¿Existe un sistema infinito?

La demostración del párrafo 66 no sobrevivió, pero la pregunta sí. Para que haya números naturales en el sentido de Dedekind tiene que haber al menos un sistema simplemente infinito, y para eso tiene que haber al menos un sistema infinito. ¿Cómo se sabe?

La respuesta de la matemática actual es que no se sabe: se postula. Ernst Zermelo, en su axiomatización de la teoría de conjuntos de 1908, incluyó un **axioma del infinito**, que afirma, en paráfrasis, que existe un conjunto que contiene al conjunto vacío y que, con cada uno de sus elementos, contiene también su "siguiente". De ese conjunto se extrae, con los demás axiomas, un sistema simplemente infinito. El axioma no se demuestra; se acepta, y sin él la teoría de conjuntos solo tiene conjuntos finitos. Es exactamente la salida que Russell criticó en Dedekind con lo del robo y el trabajo honrado, de la clase 17, pero aplicada con honradez: el postulado se declara como tal.

Esto tiene una consecuencia filosófica importante. Si la existencia de lo infinito no se puede demostrar con la lógica, sino que hay que postularla, entonces la aritmética no es pura lógica, contra lo que querían Dedekind y Frege. Russell y Whitehead tuvieron el mismo problema en los *Principia Mathematica*, donde el axioma del infinito figura como hipótesis de los teoremas que lo necesitan. La aritmética descansa en una afirmación sobre lo que existe, y esa afirmación no es lógica, sino matemática. Aristóteles, de la clase 02, que admitía solo el infinito potencial, se negaría a aceptarla; Cantor y Dedekind la daban por evidente.

## 11. Primer y segundo orden

El teorema de categoricidad de Dedekind tiene un matiz que se descubrió después, y que conecta con Gödel, de la clase 15. La condición beta, la de que N es la cadena de 1, habla de todos los sistemas que contienen a 1 y son cerrados por la aplicación. Es una afirmación sobre todos los subconjuntos de N, y en lógica se llama de **segundo orden**, porque cuantifica sobre conjuntos y no solo sobre elementos.

Si se escribe la inducción en lógica de **primer orden**, que solo cuantifica sobre elementos, no se puede decir "para todo subconjunto", sino solo "para toda propiedad expresable con una fórmula", y como las fórmulas son numerables y los subconjuntos no, la condición es más débil. La teoría resultante, la **aritmética de Peano de primer orden**, deja de ser categórica. En 1934 Thoralf Skolem construyó modelos de ella que no son isomorfos a los números naturales: contienen, además de los números usuales, elementos "no estándar" mayores que todos ellos. Esos modelos cumplen todos los axiomas de primer orden, y no se pueden excluir con axiomas de primer orden, por el teorema de compacidad. El primer teorema de Gödel da otra cara del mismo fenómeno: la oración de Gödel de la aritmética de Peano es verdadera en los números naturales y falsa en algunos modelos no estándar.

Dedekind tenía razón: con la noción plena de conjunto, las cuatro condiciones determinan los números naturales por completo. Pero esa noción plena es exactamente la que no se puede capturar en un sistema formal efectivo. La categoricidad de Dedekind depende de que sepamos qué son "todos los subconjuntos", y esa es una de las preguntas abiertas de la filosofía de la teoría de conjuntos.

## 12. Muchos sistemas, un solo número

El programa final construye tres sistemas simplemente infinitos distintos. En el primero, debido a John von Neumann en 1923, el cero es el conjunto vacío y el siguiente de cada número es el conjunto que contiene a ese número y a todos sus elementos, de modo que cada número es el conjunto de los anteriores. En el segundo, debido a Zermelo, el cero es el conjunto vacío y el siguiente de cada número es el conjunto que lo contiene solo a él. En el tercero, el cero es la cadena vacía y el siguiente añade una raya. El programa define la suma por recursión, como en el párrafo 126, con una sola definición que vale para los tres sistemas, calcula 2 más 3 en cada uno y traduce el resultado al sistema de rayas con la aplicación de Dedekind. Después hace una pregunta que no es aritmética: si el 1 es elemento del 3. Los sistemas empiezan en el cero, como es costumbre hoy, y no en el 1, como en Dedekind; eso no cambia nada esencial.

```python
# Tres sistemas simplemente infinitos distintos, y la traducción de Dedekind entre ellos (132 a 134)
von_neumann = {"cero": frozenset(), "sig": lambda x: x | frozenset([x])}   # n+1 es n con {n} añadido
zermelo = {"cero": frozenset(), "sig": lambda x: frozenset([x])}          # n+1 es {n}
rayas = {"cero": "", "sig": lambda x: x + "I"}                            # n+1 es n con una raya más

def elemento(sistema, n):
    x = sistema["cero"]
    for _ in range(n):
        x = sistema["sig"](x)
    return x

def suma(sistema, a, b):
    """Definición por recursión (126): a + 0 = a; a + sig(b) = sig(a + b)."""
    if b == sistema["cero"]:
        return a
    for k in range(1000):                         # busca el predecesor de b recorriendo la cadena
        if sistema["sig"](elemento(sistema, k)) == b:
            return sistema["sig"](suma(sistema, a, elemento(sistema, k)))

def traducir(x, origen, destino):
    """La biyección psi de Dedekind: el n-ésimo de un sistema va al n-ésimo del otro."""
    n = 0
    while elemento(origen, n) != x:
        n += 1
    return elemento(destino, n)

for nombre, s in [("von Neumann", von_neumann), ("Zermelo", zermelo), ("rayas", rayas)]:
    dos, tres = elemento(s, 2), elemento(s, 3)
    cinco = suma(s, dos, tres)
    print(f"{nombre}: 2 + 3 es el elemento número {[elemento(s, k) for k in range(8)].index(cinco)}",
          f"y se traduce a las rayas como {traducir(cinco, s, rayas)}")

# Lo que no se traduce: preguntas sobre de qué están hechos los números
uno, tres_vn, tres_z = elemento(von_neumann, 1), elemento(von_neumann, 3), elemento(zermelo, 3)
print("en von Neumann, ¿1 es elemento de 3?", uno in tres_vn)
print("en Zermelo, ¿1 es elemento de 3?", elemento(zermelo, 1) in tres_z)
print("número de elementos de 3: von Neumann", len(tres_vn), "y Zermelo", len(tres_z))

# Salida:
# von Neumann: 2 + 3 es el elemento número 5 y se traduce a las rayas como IIIII
# Zermelo: 2 + 3 es el elemento número 5 y se traduce a las rayas como IIIII
# rayas: 2 + 3 es el elemento número 5 y se traduce a las rayas como IIIII
# en von Neumann, ¿1 es elemento de 3? True
# en Zermelo, ¿1 es elemento de 3? False
# número de elementos de 3: von Neumann 3 y Zermelo 1
```

Las tres sumas dan el quinto elemento de su sistema, y las tres se traducen a las rayas como cinco rayas: la aritmética es la misma en los tres sistemas, como dice el párrafo 134. Pero la pregunta de si el 1 es elemento del 3 tiene respuestas distintas: sí en el sistema de von Neumann, donde el 3 es el conjunto del 0, el 1 y el 2, y no en el de Zermelo, donde el 3 es el conjunto que solo contiene al 2. En el de von Neumann, el 3 tiene tres elementos; en el de Zermelo, uno. En el de rayas, la pregunta ni siquiera tiene sentido, porque las rayas no son conjuntos.

¿Cuál es, entonces, el verdadero número 3? En 1965 el filósofo Paul Benacerraf planteó la pregunta en un artículo titulado "Lo que los números no podrían ser", y respondió, en paráfrasis, que ninguno: si los números fueran conjuntos, tendría que haber un hecho que decidiera cuáles, y no lo hay, porque los dos sistemas sirven igual de bien para la aritmética. Su conclusión es que los números no son objetos, sino posiciones en una estructura. Es la idea del párrafo 73 de Dedekind, ochenta años después, y es el punto de partida de la clase siguiente.

## 13. Ejercicios

1. Explica con tus palabras la definición de infinito del párrafo 64. Muestra que el conjunto de los números naturales es infinito en ese sentido con dos aplicaciones distintas.
2. ¿Es infinito, en el sentido de Dedekind, el conjunto de los números enteros, positivos y negativos? Da una aplicación que lo demuestre.
3. Para cada una de las condiciones beta, gamma y delta del párrafo 71, construye un sistema que cumpla las otras y no esa. ¿Puedes hacerlo con un sistema finito en todos los casos?
4. Explica por qué la condición beta excluye los "intrusos" de los que habla la carta a Keferstein. Da un ejemplo de sistema infinito que cumpla alfa, gamma y delta pero no beta.
5. Usando la definición recursiva de la suma de la sección 4, calcula paso a paso 2 más 3, empezando la cuenta en el 1 como Dedekind.
6. ¿Qué critica Frege del enfoque de Dedekind? ¿Qué critica Dedekind, implícitamente, del de Frege?
7. Expón la demostración del párrafo 66 y las dos objeciones que se le hicieron.
8. ¿Qué es el axioma del infinito? ¿Por qué su necesidad afecta a la tesis de que la aritmética es parte de la lógica?
9. Explica por qué la aritmética de Peano de primer orden tiene modelos no estándar, mientras que la de Dedekind es categórica.
10. Añade al programa de la sección 12 un cuarto sistema simplemente infinito, por ejemplo uno en el que el siguiente de un número sea una tupla que lo contiene, y comprueba que 2 más 3 se traduce también a cinco rayas.

## 14. Respuestas razonadas

1. Un sistema es infinito si se puede poner en biyección con una parte de sí mismo que no es todo el sistema. Los naturales lo son: la aplicación que lleva cada número a su siguiente es inyectiva y su imagen excluye al primero, y la que lleva cada número a su doble es inyectiva y su imagen son los pares.
2. Sí. Por ejemplo, la aplicación que lleva cada entero a su doble es inyectiva y su imagen son los pares, una parte propia. También sirve la que lleva cada entero positivo a sí mismo más uno y cada entero negativo o cero a sí mismo, que deja fuera al 1.
3. Sin beta: los naturales más un ciclo aparte de dos elementos, que es infinito. Sin gamma: el reloj de diez horas, que es finito. Sin delta: un sistema del 0 al 3 en el que el siguiente del 3 es el 1, que también es finito y cumple beta y gamma. El caso sin beta no puede ser finito, porque gamma y delta juntas ya obligan a que el sistema sea infinito, como mostró la sección 5. La condición alfa se queda fuera porque las otras tres se formulan suponiendo ya que la aplicación lleva el sistema en sí mismo.
4. Beta dice que todo elemento de N se alcanza desde 1 aplicando la aplicación un número finito de veces; un intruso es un elemento que no se alcanza así. Ejemplo: los naturales junto con una copia de los enteros negativos y positivos, con el siguiente usual en cada parte, que cumple alfa, gamma y delta, pero no beta, porque la copia no se alcanza desde 1.
5. Con 1 como primer número: 2 más 3 es 2 más el siguiente de 2, que es el siguiente de 2 más 2; 2 más 2 es el siguiente de 2 más 1; y 2 más 1 es el siguiente de 2, que es 3. Luego 2 más 2 es el siguiente de 3, que es 4, y 2 más 3 es el siguiente de 4, que es 5.
6. Frege critica la vaguedad de las nociones de cosa y sistema, la apelación a la creación y el psicologismo de la demostración del párrafo 66. Dedekind, al definir los números por abstracción, critica implícitamente la idea de Frege de que cada número es un objeto determinado: para él, lo que importa es la estructura, y cualquier sistema simplemente infinito sirve.
7. Dedekind considera el sistema de todos los objetos posibles de su pensamiento, y la aplicación que lleva cada objeto al pensamiento de que es pensable. Es inyectiva y su imagen no contiene a su propio yo, así que el sistema es infinito. Las objeciones son que introduce elementos psicológicos en una teoría lógica, y que la totalidad de lo pensable es una colección paradójica, del tipo de las de Cantor y Russell.
8. Es un axioma de la teoría de conjuntos que afirma la existencia de un conjunto infinito, del que se obtienen los naturales. Si la existencia de lo infinito tiene que postularse y no se deduce de la lógica, la aritmética depende de un supuesto de existencia que no es lógico, y la tesis logicista falla.
9. Porque la inducción de primer orden solo habla de las propiedades definibles con fórmulas, que son numerables, mientras que la de Dedekind habla de todos los subconjuntos. Con una condición más débil hay más modelos, y el teorema de compacidad permite construir modelos con elementos mayores que todos los números estándar. Con la condición de segundo orden, esos modelos quedan excluidos y todos los modelos son isomorfos.
10. Por ejemplo, `tuplas = {"cero": (), "sig": lambda x: (x,)}`, que es como el sistema de Zermelo con tuplas en lugar de conjuntos. Al añadirlo a la lista del programa, la suma de 2 y 3 da su quinto elemento y se traduce como cinco rayas, como en los otros tres.

## 15. Conexión con la investigación

El libro de Dedekind está en el origen de varias líneas de investigación activas. En lógica, la **teoría de modelos de la aritmética** estudia los modelos no estándar de la aritmética de Peano de primer orden, que tienen una estructura muy rica y se usan para demostrar resultados de independencia como los de la clase 15. En la teoría de la demostración, se estudia qué fragmentos de la inducción hacen falta para demostrar cada teorema, en la línea de la matemática inversa.

En filosofía, el estructuralismo de la clase 19 se presenta a menudo como una reivindicación de Dedekind, y el análisis de su obra es un tema de investigación propio, con estudios detallados de sus manuscritos y su correspondencia, como los de Erich Reck y José Ferreirós. En informática, las definiciones por recursión de Dedekind son la base de los **tipos de datos inductivos** de los lenguajes de programación funcionales y de los asistentes de demostración: en Lean o en Coq, los números naturales se definen exactamente como un sistema con un elemento inicial y una operación siguiente, y el principio de inducción y el de recursión se generan automáticamente a partir de esa definición. El "siguiente" de Dedekind se escribe allí `succ`, y cada estudiante que demuestra un teorema sobre naturales en un asistente repite, sin saberlo, los párrafos 80 y 126 del libro de 1888.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Dedekind, *Was sind und was sollen die Zahlen?*, segunda edición (1893), en Internet Archive](https://archive.org/details/wassindundwasso00dedegoog) — el libro completo en alemán; el ejemplar perteneció a W. V. Quine.
- [Dedekind, *Essays on the Theory of Numbers*, traducción de W. W. Beman (1901), en el Proyecto Gutenberg](https://www.gutenberg.org/ebooks/21016) — los dos folletos de Dedekind en inglés.

**Gratuitos**

- [Reck, "Dedekind's Contributions to the Foundations of Mathematics", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/dedekind-foundations/) — el libro de 1888, la abstracción y su interpretación estructuralista (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — los capítulos sobre el logicismo y el estructuralismo comparan a Frege y a Dedekind (inglés).
