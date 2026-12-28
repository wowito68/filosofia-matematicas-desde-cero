---
title: "02 · Aristóteles y el infinito potencial"
layout: default
nav_order: 2
permalink: /objetos/aristoteles-y-el-infinito/
parent: "01 · ¿De qué hablan las matemáticas?"
---
# 02 · Aristóteles y el infinito potencial: siempre otro y otro

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** la clase 01 de este módulo.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

La clase 01 terminó con una diagonal que ningún número fraccionario mide y con una demostración que habla de infinitas fracciones a la vez. Las dos cosas plantean la misma pregunta: ¿existe el infinito? Aristóteles dio una respuesta que dominó la filosofía y las matemáticas durante más de dos mil años. El infinito existe, dijo, pero solo en potencia: siempre se puede tomar otro número, siempre se puede dividir otra vez una línea, pero nunca hay una totalidad infinita completa, dada toda de una vez.

Las secciones 1 a 7 presentan la pregunta, la respuesta de Aristóteles a Platón sobre qué son los objetos matemáticos, la distinción entre potencia y acto y su aplicación a los números y a las magnitudes. Haz a mano las cuentas de la sección 5 antes de correr el código. La sección 8 es la lectura: los capítulos 6 y 7 del libro III de la *Física*, traducidos del griego. Las secciones 9 a 12 discuten la definición aristotélica del infinito como "aquello fuera de lo cual siempre hay algo", la tesis de que los matemáticos no necesitan el infinito actual, la larga vida de esa tesis hasta el siglo XIX y su regreso en la computación. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Explicar por qué el problema del infinito es central para la filosofía de las matemáticas.
- Exponer la alternativa de Aristóteles al platonismo: los objetos matemáticos como aspectos de las cosas separados por el pensamiento.
- Distinguir el infinito potencial del infinito actual, y el infinito por adición del infinito por división.
- Explicar la asimetría entre los números, que no tienen límite hacia arriba pero sí hacia abajo, y las magnitudes, que son lo contrario.
- Reconocer en los generadores de Python una versión precisa del infinito potencial.
- Reformular el teorema de Euclides sobre los primos en forma potencial y ejecutarlo como algoritmo.
- Leer la *Física* y reconocer en ella la definición del infinito, la imagen del anillo sin piedra y el argumento de que los matemáticos no necesitan el infinito actual.
- Situar la posición de Aristóteles en la historia que lleva hasta Cantor, Brouwer y la computación.

## 1. La pregunta: ¿existe el infinito?

Hay muchas maneras de encontrarse con el infinito en matemáticas, y casi todas aparecen ya en los griegos.

Los **números** no se acaban: después de cada número hay otro. La demostración de que hay infinitos primos, que Euclides incluyó en el libro IX de sus *Elementos*, dice que dada cualquier colección de primos se puede encontrar uno que no está en ella.

Las **magnitudes** se pueden dividir sin fin: cualquier segmento se puede partir por la mitad, y cada mitad otra vez. La diagonal de la clase 01 no es un múltiplo de ninguna fracción del lado, por pequeña que sea, y eso solo se puede decir si las divisiones no terminan nunca.

El **movimiento** parece hecho de infinitos pasos. Zenón de Elea, un siglo antes de Aristóteles, propuso sus famosas paradojas: para recorrer un estadio hay que recorrer primero la mitad, luego la mitad de lo que queda, luego la mitad de lo que queda, y así sin fin; si hay que completar infinitos recorridos, el corredor nunca llega.

Ante todo esto caben tres actitudes. La primera es aceptar el infinito como una realidad completa: hay un conjunto de todos los números, y la línea está formada por infinitos puntos que existen todos a la vez. La segunda es rechazarlo por completo: no hay infinito de ninguna clase, y las matemáticas deberían hablar solo de lo finito. La tercera es la de Aristóteles, un camino intermedio que la lectura llama, con una imagen judicial, la decisión de un árbitro: el infinito existe en un sentido y no existe en otro.

## 2. Aristóteles frente a Platón: la abstracción

Aristóteles (384–322 antes de nuestra era) estudió veinte años en la Academia de Platón y luego fundó su propia escuela, el Liceo. Su desacuerdo con el maestro empieza por los objetos matemáticos. Para Platón, el triángulo del geómetra es una Forma separada del mundo sensible. Para Aristóteles, eso duplica el mundo sin explicar nada: si el triángulo perfecto está en otro lugar, ¿cómo es que los triángulos de aquí se le parecen, y cómo es que nosotros lo conocemos?

La alternativa de Aristóteles, que expone sobre todo en el libro XIII de la *Metafísica*, es la **abstracción**, palabra que viene del latín y traduce el griego "aphairesis", que significa quitar. El geómetra toma un objeto físico, por ejemplo una rueda de bronce, y quita mentalmente todo lo que no le interesa: el material, el peso, el color, el movimiento. Lo que queda es la forma circular, y sobre ella razona. El círculo no existe separado de las cosas redondas; lo que existe separado es la consideración del círculo, el acto de pensar en la rueda solo en cuanto circular. Los números se obtienen igual: el aritmético considera las cosas solo en cuanto son unidades que se pueden contar.

Esta respuesta resuelve de un golpe el problema del conocimiento que la clase 01 dejó abierto. No hace falta un alma inmortal ni un contacto con otro mundo: conocemos los objetos matemáticos porque los sacamos de las cosas que vemos. Pero crea un problema nuevo, y es el que lleva a la teoría del infinito. Si los objetos matemáticos son aspectos de las cosas físicas, solo puede haber tantos como cosas físicas haya. Si el universo es finito, como creía Aristóteles, ¿de dónde sale el infinito de los números? Y si ninguna cosa física es infinitamente grande, ¿cómo puede el geómetra prolongar una recta tanto como quiera?

## 3. Potencia y acto

La herramienta que Aristóteles usa para responder es una de las más importantes de toda su filosofía: la distinción entre **potencia** y **acto**. Un bloque de mármol es una estatua en potencia; cuando el escultor la talla, es una estatua en acto. Una semilla es un árbol en potencia. Una persona dormida que sabe griego es, en potencia, alguien que lee griego; cuando abre un libro y lee, lo es en acto.

Aplicada al infinito, la distinción da la tesis central de la lectura. El infinito existe en potencia y no en acto. Pero Aristóteles advierte enseguida que no en el sentido del mármol. El mármol que es estatua en potencia puede llegar a ser estatua en acto, toda de una vez. El infinito no: nunca llegará a haber, en un momento dado, infinitos objetos. Su manera de existir se parece más a la de un día o la de los juegos olímpicos. El día existe, pero no está nunca entero en un instante: existe porque siempre está ocurriendo otra hora y otra. Los juegos existen mientras se suceden las competencias. El infinito existe así, "por ser siempre otro y otro".

Aristóteles distingue además dos direcciones en que esto pasa. Hay infinito **por adición**, cuando se agrega una parte y luego otra: el número 1, luego el 2, luego el 3. Y hay infinito **por división**, cuando se divide y se vuelve a dividir: la mitad de un segmento, la mitad de la mitad. Las dos son, dice, la misma cosa vista al revés, porque cada vez que se divide un segmento se agrega una parte más a la lista de partes tomadas.

## 4. La asimetría entre números y magnitudes

El capítulo 7 de la lectura señala una asimetría que parece un detalle técnico y no lo es.

En los **números**, hay un límite hacia abajo y no hay límite hacia arriba. Hacia abajo, se llega a la unidad, que para los griegos no es un número sino el principio de los números, y no se puede dividir. Hacia arriba, siempre se puede contar uno más, y así el número excede cualquier cantidad dada.

En las **magnitudes**, pasa lo contrario. Hacia abajo, no hay límite: un segmento se divide sin fin y sus partes se hacen más pequeñas que cualquier tamaño dado. Hacia arriba, sí hay límite: no puede haber una magnitud mayor que el universo, que para Aristóteles es finito.

La asimetría resuelve una tensión interna de su sistema. El infinito por adición de los números no pide que exista nada físico infinitamente grande: el número de las divisiones de un segmento crece sin fin, y ese número es el que excede toda cantidad. Así el infinito de los números se apoya en el infinito por división de las magnitudes, que no pide más que un segmento finito. Todo el infinito que las matemáticas necesitan cabe, según Aristóteles, dentro de una sola línea finita, con tal de poder dividirla siempre una vez más.

## 5. Ejemplo a mano

Toma un segmento de longitud 1 y aplícale la dicotomía de Zenón. Primero recorres la mitad: has hecho 1/2 y quedan 1/2. Luego la mitad de lo que queda: has hecho 3/4 y queda 1/4. Luego 7/8, y queda 1/8. Después de n pasos has recorrido 1 − 1/2ⁿ y queda 1/2ⁿ. Ningún paso te lleva al final, y lo que queda se hace más pequeño que cualquier magnitud que propongas: después de diez pasos queda menos de una milésima, después de treinta, menos de una milmillonésima.

Ahora recorre el mismo segmento con partes iguales, por ejemplo de 1/7 cada una. Después de siete pasos llegas exactamente al final. La diferencia entre las dos maneras de dividir es la que Aristóteles señala en la lectura: si cada parte que tomas es una fracción fija de lo que queda, nunca recorres el segmento; si cada parte es una magnitud fija, lo recorres en un número finito de pasos.

Por último, haz con lápiz el argumento de Euclides sobre los primos en su forma original. Toma la lista {2}. Multiplica sus elementos y suma 1: 2 + 1 = 3, que es primo y no está en la lista. Agrégalo: {2, 3}. Multiplica y suma 1: 7, otro primo nuevo. Con {2, 3, 7} obtienes 43. Con {2, 3, 7, 43} obtienes 1807, que no es primo: es 13 · 139. Pero su menor factor, 13, es un primo que no está en la lista. El argumento nunca dice "hay infinitos primos": dice "dada cualquier lista finita de primos, hay otro". Es una afirmación sobre el infinito potencial.

## 6. Ejemplo en Python sin dependencias

Python tiene un objeto que se comporta exactamente como el infinito potencial de Aristóteles: el **generador**. Un generador como `count(1)` no guarda todos los números naturales, lo que sería imposible, sino una regla para dar el siguiente. Siempre puede dar otro, pero en cada momento solo ha dado un número finito.

```python
# El infinito potencial: siempre otro y otro, nunca todos a la vez
from fractions import Fraction
from itertools import count, islice

# 1. Un generador es infinito en potencia: siempre puede dar uno más
naturales = count(1)
print(list(islice(naturales, 5)))      # tomamos cinco
print(list(islice(naturales, 5)))      # y luego otros cinco: siempre hay más

# 2. Lo tomado siempre es finito: después de n pasos tenemos n elementos
def tomar_hasta(generador, n):
    tomados = []
    for x in generador:
        tomados.append(x)
        if len(tomados) == n:
            return tomados

for n in (10, 1000, 100000):
    print(n, len(tomar_hasta(count(1), n)), "elementos, el mayor es", tomar_hasta(count(1), n)[-1])

# 3. La dicotomía: partes en la misma razón (la mitad de lo que queda) nunca agotan
restante, recorrido = Fraction(1), Fraction(0)
for paso in range(1, 31):
    mitad = restante / 2
    recorrido += mitad
    restante -= mitad
    if paso in (1, 2, 3, 10, 30):
        print(paso, recorrido, float(restante))

# 4. Partes iguales cada vez (la misma magnitud) sí la agotan, en finitos pasos
parte, recorrido, pasos = Fraction(1, 7), Fraction(0), 0
while recorrido < 1:
    recorrido += parte
    pasos += 1
print("con partes iguales de 1/7:", pasos, "pasos, recorrido", recorrido)

# Salida:
# [1, 2, 3, 4, 5]
# [6, 7, 8, 9, 10]
# 10 10 elementos, el mayor es 10
# 1000 1000 elementos, el mayor es 1000
# 100000 100000 elementos, el mayor es 100000
# 1 1/2 0.5
# 2 3/4 0.25
# 3 7/8 0.125
# 10 1023/1024 0.0009765625
# 30 1073741823/1073741824 9.313225746154785e-10
# con partes iguales de 1/7: 7 pasos, recorrido 1
```

La primera parte muestra lo esencial: el generador no se agota, y al pedirle cinco números más da los cinco siguientes. La segunda muestra la otra mitad de la tesis aristotélica: por muchos que se tomen, lo tomado es siempre una colección finita, con un elemento mayor. La tercera y la cuarta son la dicotomía y su contraste, calculadas con fracciones exactas para que no intervenga el redondeo.

Fíjate en lo que el programa no puede hacer. No hay manera de escribir `list(count(1))` y obtener la lista de todos los naturales: el programa correría hasta agotar la memoria. Un generador es un infinito en potencia; una lista con todos sus valores sería un infinito en acto, y la computadora, como el universo de Aristóteles, no lo admite.

## 7. Por qué importa para programar

La distinción entre potencia y acto atraviesa toda la programación, aunque no se la llame así.

La **evaluación perezosa** de Haskell permite escribir la lista de todos los números naturales, `[1..]`, y operar con ella, siempre que al final solo se pidan finitos elementos. Es exactamente la idea de Aristóteles: la lista existe como regla para producir el siguiente, no como totalidad. Los flujos, los iteradores y los generadores de casi todos los lenguajes modernos funcionan igual.

La **terminación** de un programa es otra forma de la misma pregunta. Un ciclo que recorre una lista termina; un ciclo que recorre un generador infinito termina solo si algo lo detiene. La dicotomía de Zenón es un ciclo que no termina: siempre queda algo por recorrer. Recorrer con partes iguales es un ciclo que sí termina. Saber de antemano en cuál de los dos casos está un programa es, en general, imposible: es el problema de la detención que Turing demostró indecidible en 1936, y que el módulo 04 estudia.

Y la **aritmética de precisión arbitraria** de Python, que permite multiplicar números de miles de cifras, es infinita en el sentido de Aristóteles: no hay un entero máximo, pero cada entero que efectivamente existe en memoria es finito. Lo que importa para que los programas sean correctos es que siempre se pueda tomar un número más grande, no que exista el conjunto de todos.

## 8. Lectura: Aristóteles, la Física

**Contexto.** La *Física* de Aristóteles no es un libro de física en el sentido moderno, sino un estudio de la naturaleza en general: del cambio, el movimiento, el lugar, el tiempo y el infinito. Su libro III trata del movimiento, y como el movimiento es continuo y lo continuo parece divisible sin fin, dedica los capítulos 4 a 8 al infinito. En los capítulos 4 y 5, que no se leen aquí, Aristóteles repasa las opiniones de sus predecesores y da varios argumentos contra la existencia de un cuerpo infinito. En los capítulos 6 y 7, que siguen, presenta su propia solución. Aristóteles usa "magnitud" para las longitudes, superficies y volúmenes, y "lo continuo" para lo que se puede dividir sin fin. La numeración al margen de las ediciones de Aristóteles, como 206a, se refiere a las páginas y columnas de la edición de Immanuel Bekker de 1831, que se usa en todas las traducciones.

> Que si el infinito no existe de ningún modo se siguen muchas imposibilidades, es evidente. El tiempo tendría un principio y un fin, las magnitudes no serían divisibles en magnitudes y el número no sería infinito. Y cuando, después de haber distinguido así, ninguna de las dos alternativas parece posible, hace falta un árbitro, y es evidente que en un sentido el infinito es y en otro no.
>
> Ahora bien, el ser se dice, por un lado, en potencia y, por otro, en acto; y el infinito es tanto por adición como por división. Ya se dijo que la magnitud no es infinita en acto; pero por división sí lo es, porque no es difícil refutar las líneas indivisibles. Queda, pues, que el infinito es en potencia. Pero no hay que tomar el ser en potencia como cuando, si es posible que esto sea una estatua, también será una estatua, como si así hubiera un infinito que será en acto. Puesto que el ser se dice de muchas maneras, el infinito es como es el día y como son los juegos, por llegar a ser siempre otro y otro. También en estos casos se da lo que es en potencia y lo que es en acto: los juegos olímpicos son, tanto por poder tener lugar las competencias como por tenerlo. […]
>
> En general, el infinito es de esta manera: por tomarse siempre otro y otro, y lo que se toma es siempre finito, pero siempre distinto y distinto. […] Lo que es por adición es en cierto modo lo mismo que lo que es por división. En lo finito, la adición se produce de manera inversa a la división: en la medida en que se ve dividido al infinito, en esa medida se verá que lo que se agrega va hacia algo determinado. Porque si en una magnitud finita uno toma una parte determinada y le agrega otra en la misma razón, sin abarcar cada vez la misma magnitud del todo, no recorrerá la magnitud finita; pero si aumenta la razón de modo que abarque siempre la misma magnitud, la recorrerá, porque toda magnitud finita se agota con cualquier cantidad determinada. […]
>
> Resulta, pues, que el infinito es lo contrario de lo que dicen. No es infinito aquello fuera de lo cual no hay nada, sino aquello fuera de lo cual siempre hay algo. Una señal de ello: también a los anillos que no tienen piedra los llaman infinitos, porque siempre se puede tomar algo fuera; pero lo dicen por cierta semejanza, no en sentido propio. Para esto hace falta que se dé eso y que nunca se tome lo mismo; en el círculo no ocurre así, sino que solo lo siguiente es cada vez otro. Así pues, es infinito aquello en lo que, al tomar según la cantidad, siempre es posible tomar algo fuera. Aquello fuera de lo cual no hay nada es lo completo y lo entero. […]
>
> Es razonable también que en el número haya un límite hacia lo mínimo, y que hacia lo más se exceda siempre toda pluralidad, mientras que en las magnitudes sucede lo contrario: hacia lo menor se excede toda magnitud, y hacia lo mayor no hay magnitud infinita. La causa es que la unidad es indivisible, sea cual sea lo que es uno, como un hombre es un hombre y no muchos, y el número es varias unidades y una cierta cantidad de ellas; de modo que es necesario detenerse en lo indivisible. Pero hacia lo más siempre es posible pensar uno más, porque las divisiones en dos de la magnitud son infinitas. Así que el infinito es en potencia, no en acto, pero lo que se toma excede siempre toda pluralidad determinada. Este número no es separable de la división en dos, y la infinitud no permanece sino que llega a ser, como también el tiempo y el número del tiempo. […]
>
> Este argumento no les quita a los matemáticos su estudio, al negar que el infinito por adición exista en acto de modo que no se pueda recorrer. Tampoco ahora lo necesitan, porque no lo usan: solo necesitan que haya una línea finita tan grande como quieran. Y a la magnitud más grande se le puede cortar en la misma razón que a cualquier otra magnitud, por pequeña que sea. De modo que para sus demostraciones no habrá ninguna diferencia, y el ser estará en las magnitudes que son.
>
> — Aristóteles, *Física*, libro III, capítulos 6 y 7, 206a9–207a10 y 207b1–34, según el texto griego de la edición de W. D. Ross (traducción propia desde el griego)

**Preguntas guía.**

1. Al principio del pasaje, Aristóteles enumera tres imposibilidades que se seguirían si el infinito no existiera de ningún modo. ¿Cuáles son? ¿Cuál de ellas es matemática y cuál física?
2. ¿Por qué el ejemplo del día y los juegos olímpicos sirve mejor que el de la estatua para explicar el infinito? ¿Qué propiedad del día le interesa a Aristóteles?
3. Explica con tus palabras la diferencia entre agregar "en la misma razón" y agregar "la misma magnitud". Relaciónala con las partes 3 y 4 del programa de la sección 6.
4. Aristóteles define el infinito como aquello fuera de lo cual siempre hay algo. ¿Por qué el anillo sin piedra no cumple la definición, aunque se pueda recorrer sin fin?
5. En el último párrafo, Aristóteles dice que los matemáticos solo necesitan "una línea finita tan grande como quieran". ¿Es cierto para la geometría de Euclides? ¿Es cierto para las matemáticas de hoy?

**Comentario.** El primer párrafo es una lección de método. Aristóteles muestra que negar el infinito por completo lleva a absurdos, y que afirmarlo sin restricciones también, porque ya argumentó en los capítulos anteriores contra un cuerpo infinito. Cuando las dos alternativas son imposibles, la salida es distinguir: el infinito es en un sentido y no en otro. Esa es la función del árbitro, y la distinción que ofrece es la de potencia y acto.

El ejemplo del día y los juegos es más fino de lo que parece. La estatua en potencia llega a ser estatua en acto y entonces deja de ser estatua en potencia; el día, en cambio, es en acto precisamente mientras está ocurriendo, mientras pasa de una hora a otra, y nunca está entero en ningún instante. El infinito es así: existe en acto en el sentido de que el proceso de tomar otro y otro está efectivamente ocurriendo, pero nunca hay un momento en que todo lo tomado forme una totalidad infinita. La expresión que Aristóteles usa, "llegar a ser siempre otro y otro", es casi una definición de un generador.

La definición del infinito como "aquello fuera de lo cual siempre hay algo" invierte, a propósito, una idea que venía de Parménides y de Meliso: la de que lo infinito es lo que lo abarca todo, lo que no deja nada fuera. Para Aristóteles, eso es la definición de lo completo, y lo infinito es justamente lo incompleto, lo que nunca termina de estar entero. Por eso lo compara con la materia, que es lo indeterminado que todavía no tiene forma, y dice en el capítulo 6 que el infinito, en cuanto infinito, no se puede conocer. La imagen del anillo afina la definición. Un anillo sin piedra se puede recorrer sin fin, pero cada vuelta pasa por los mismos puntos. Para que haya infinito no basta que siempre haya algo después: hace falta que lo que viene después sea siempre nuevo. En el lenguaje de la clase 01 del curso de categorías, el anillo es un ciclo, y los naturales no.

El último párrafo es la tesis que más influyó en la historia de las matemáticas. Aristóteles dice que su teoría no les quita nada a los matemáticos, porque ellos no usan el infinito actual: cuando Euclides pide prolongar una recta, pide prolongarla tanto como haga falta, no infinitamente. Y añade un argumento ingenioso: como las figuras semejantes tienen las mismas proporciones, cualquier construcción que necesite una línea muy grande se puede hacer a escala dentro de una línea pequeña. Durante dos mil años esta tesis pareció verdadera. El siglo XIX, con Cantor, la puso en duda, y la sección 11 cuenta cómo.

## 9. El anillo sin piedra y la definición del infinito

La definición de Aristóteles tiene dos partes, y el programa de esta sección comprueba las dos.

La primera parte dice que siempre se puede tomar algo fuera de lo ya tomado. La segunda dice que lo que se toma nunca es lo mismo. El anillo cumple la primera y no la segunda: un recorrido circular siempre tiene un punto siguiente, pero vuelve una y otra vez a los mismos. Una sucesión infinita en el sentido de Aristóteles cumple las dos: siempre hay un término siguiente, y ese término es distinto de todos los anteriores.

El programa formaliza la diferencia con dos generadores de Python. `cycle("abcde")` produce las letras a, b, c, d, e y vuelve a empezar: es el anillo. `count(1)` produce 1, 2, 3, …: es el infinito. Una función revisa si en los primeros n términos aparece alguna repetición. Además, el programa ejecuta en forma potencial el argumento de Euclides de la sección 5, siete veces seguidas.

```python
# Euclides IX.20 en forma potencial, y la diferencia entre el anillo y el infinito
from itertools import cycle, count, islice

def menor_factor(n):
    d = 2
    while d * d <= n:
        if n % d == 0:
            return d
        d += 1
    return n

# 1. "Los primos son más que cualquier multitud propuesta": dada una lista finita,
#    el menor factor de (producto + 1) es un primo que no está en ella
lista = [2]
for _ in range(7):
    producto = 1
    for p in lista:
        producto *= p
    nuevo = menor_factor(producto + 1)
    print(lista, "→", producto + 1, "=", nuevo, "·", (producto + 1) // nuevo)
    lista.append(nuevo)

# 2. El anillo sin piedra: siempre se puede tomar "otro", pero vuelve a lo mismo
anillo = list(islice(cycle("abcde"), 12))
print(anillo, "distintos:", len(set(anillo)))

# 3. El infinito de Aristóteles: lo siguiente es siempre distinto de todo lo anterior
def siempre_nuevo(generador, n):
    vistos = set()
    for x in islice(generador, n):
        if x in vistos:
            return False
        vistos.add(x)
    return True

print(siempre_nuevo(cycle("abcde"), 12), siempre_nuevo(count(1), 10 ** 5))

# Salida:
# [2] → 3 = 3 · 1
# [2, 3] → 7 = 7 · 1
# [2, 3, 7] → 43 = 43 · 1
# [2, 3, 7, 43] → 1807 = 13 · 139
# [2, 3, 7, 43, 13] → 23479 = 53 · 443
# [2, 3, 7, 43, 13, 53] → 1244335 = 5 · 248867
# [2, 3, 7, 43, 13, 53, 5] → 6221671 = 6221671 · 1
# ['a', 'b', 'c', 'd', 'e', 'a', 'b', 'c', 'd', 'e', 'a', 'b'] distintos: 5
# False True
```

La primera parte produce la sucesión 2, 3, 7, 43, 13, 53, 5, 6221671, conocida como **sucesión de Euclides y Mullin** porque Albert Mullin la estudió en 1963. Nadie sabe si contiene a todos los primos; se conjetura que sí, pero no se ha demostrado. Es un buen ejemplo de cómo la versión potencial de un teorema, "siempre hay otro", puede ser fácil de demostrar mientras que una pregunta sobre la totalidad, "¿los alcanza a todos?", queda abierta.

La segunda y la tercera muestran la definición de Aristóteles en acción. En doce pasos, el anillo solo produce cinco letras distintas, y la prueba de novedad falla. En cien mil pasos, el contador nunca repite. Por supuesto, el programa no demuestra que el contador nunca repita: revisa cien mil casos y se detiene. Que nunca repita se sabe por otra razón, la que Dedekind convirtió en definición en 1888, en la clase 01 del curso de categorías: la función sucesor es inyectiva y el 1 no es sucesor de nadie.

## 10. ¿Necesitan los matemáticos el infinito actual?

La tesis del último párrafo de la lectura tiene dos partes que conviene separar.

La primera es histórica: los matemáticos griegos no usaban el infinito actual. Es esencialmente cierta. Los *Elementos* de Euclides están escritos con un cuidado notable para evitarlo. El postulado 2 no dice que la recta es infinita, sino que un segmento se puede prolongar continuamente. El teorema IX.20 no dice que hay infinitos primos, sino que los primos son más que cualquier cantidad propuesta de primos. Y el método de exhaución de Eudoxo, que Arquímedes usó para calcular el área del círculo y el volumen de la esfera, evita los límites infinitos mediante una doble reducción al absurdo: para probar que dos áreas son iguales, muestra que la primera no puede ser ni mayor ni menor que la segunda, usando solo aproximaciones finitas cada vez mejores.

La segunda parte es filosófica: los matemáticos no necesitan el infinito actual. Es mucho más discutible, y la discusión ocupará buena parte de este curso. El cálculo de Newton y Leibniz, en el siglo XVII, usó con libertad cantidades infinitamente pequeñas, y tuvo que esperar al siglo XIX para que Cauchy y Weierstrass lo reformularan con límites, que son una manera de hablar del infinito en términos potenciales: "para todo ε hay un N". Pero en el mismo siglo XIX, para construir los números reales que esos límites necesitaban, Dedekind y Cantor tuvieron que tratar conjuntos infinitos como objetos completos. Una cortadura de Dedekind es un conjunto infinito de fracciones, tomado todo de una vez. La teoría de conjuntos de Cantor, en el módulo 02, habla de infinitos de distintos tamaños, algo que no tiene sentido si el infinito solo existe en potencia.

## 11. Dos mil años de infinito potencial

La autoridad de Aristóteles fue tan grande que su teoría del infinito se mantuvo casi intacta durante la Edad Media y el Renacimiento. Los filósofos y teólogos medievales discutieron mucho si Dios, que es infinito en acto, podía crear un infinito actual en el mundo, y algunos, como el franciscano Gregorio de Rímini en el siglo XIV, defendieron que sí. Galileo, en sus *Discursos* de 1638, notó que hay tantos números cuadrados como números naturales, porque a cada número le corresponde su cuadrado, aunque los cuadrados sean solo una parte de los naturales; concluyó que las nociones de "mayor", "menor" e "igual" no se aplican al infinito, una conclusión muy aristotélica.

En el siglo XIX, Gauss todavía protestaba, en una carta de 1831 al astrónomo Schumacher, contra el uso de una magnitud infinita como si fuera algo acabado, y decía que el infinito en matemáticas es solo una manera de hablar: una abreviatura de afirmaciones sobre límites a los que ciertas razones se acercan tanto como se quiera. Es la posición de Aristóteles con el vocabulario del análisis moderno.

El giro llegó con Bernard Bolzano, que en un libro póstumo de 1851, *Paradojas del infinito*, defendió el infinito actual, y sobre todo con Georg Cantor, que entre 1874 y 1897 construyó una teoría de los conjuntos infinitos como objetos completos, con sus propios números para medirlos. Cantor conocía bien a Aristóteles y lo discutió explícitamente: le reprochó haber confundido lo infinito con lo indeterminado. El módulo 02 empieza con esa discusión.

## 12. El regreso del infinito potencial

El infinito potencial no desapareció con Cantor. Regresó por tres caminos que el curso recorrerá.

El primero es el **intuicionismo** de L. E. J. Brouwer, en el módulo 03. Para Brouwer, un objeto matemático existe solo si se puede construir, y una colección infinita existe solo como un proceso que se puede continuar sin fin. Es la tesis de Aristóteles, aplicada con un rigor que Aristóteles no tuvo: Brouwer saca de ella la conclusión de que no siempre vale el principio del tercero excluido cuando se habla de colecciones infinitas.

El segundo es el **finitismo** de David Hilbert, en el mismo módulo. Hilbert aceptaba el infinito actual en las matemáticas, pero quería justificarlo con razonamientos finitos sobre signos, de modo que el infinito quedara como una idea útil cuya seguridad se garantiza sin usarlo.

El tercero es la **computación**. Un programa solo puede manipular objetos finitos, y un proceso infinito solo puede existir en una computadora como un generador, un flujo o un ciclo que no termina: como un infinito en potencia. La matemática constructiva y los asistentes de demostración como Lean y Coq, que el módulo 04 estudia, están construidos sobre esta idea, y hoy se puede verificar con una computadora buena parte de las matemáticas clásicas sin suponer nunca que haya una totalidad infinita completa. En cierto sentido, cada vez que escribes un generador estás dándole la razón a Aristóteles.

## 13. Ejercicios

1. Enumera las tres imposibilidades que, según Aristóteles, se seguirían si el infinito no existiera de ningún modo. ¿Cómo evita cada una su teoría del infinito potencial?
2. En la dicotomía de Zenón, ¿cuántos pasos hacen falta para que lo que queda sea menor que una millonésima? Calcúlalo a mano usando que 2¹⁰ = 1024.
3. Un corredor recorre un estadio en un minuto a velocidad constante. ¿Cuánto tarda en recorrer la primera mitad, la siguiente cuarta parte y la siguiente octava parte? ¿Cuánto suman esos tiempos? ¿Qué responde esto a la paradoja de Zenón, y qué no responde?
4. Explica por qué el argumento de Euclides de la sección 5 no dice que el número producto + 1 sea primo. Da un ejemplo de la sección 9 en que no lo es.
5. Clasifica como infinito por adición o por división: los números naturales; las fracciones 1/2, 1/4, 1/8, …; los días que vendrán; los puntos que se obtienen al dividir un segmento en mitades sucesivas.
6. Aristóteles dice que en los números hay límite hacia abajo y no hacia arriba. ¿Sigue siendo cierto si se admiten las fracciones como números? ¿Y los enteros negativos?
7. Escribe en Python un generador que produzca, uno por uno, los cuadrados 1, 4, 9, 16, …. ¿Es un infinito en el sentido de Aristóteles, según la prueba `siempre_nuevo`? ¿Y un generador que produzca los restos de los cuadrados al dividir entre 10?
8. Reformula en forma potencial, como hizo Euclides, la afirmación "hay infinitos números pares".
9. Galileo notó que hay tantos cuadrados como números naturales. Explica la correspondencia y por qué a Galileo le pareció paradójica.
10. ¿Por qué un programa no puede construir la lista de todos los números naturales pero sí puede demostrar algo sobre todos ellos, por ejemplo verificar en un asistente de demostración que la suma de dos pares es par? Relaciona tu respuesta con la distinción de Aristóteles.

## 14. Respuestas razonadas

1. El tiempo tendría principio y fin; las magnitudes no serían divisibles en magnitudes, sino que llegarían a partes indivisibles; el número no sería infinito. La teoría potencial evita las tres: el tiempo puede prolongarse siempre, una magnitud puede dividirse siempre otra vez y siempre se puede contar un número más, sin que en ningún momento haya una totalidad infinita.
2. Después de n pasos queda 1/2ⁿ. Como 2¹⁰ = 1024 es un poco más de mil, 2²⁰ es un poco más de un millón, así que hacen falta 20 pasos. Con 19 pasos queda 1/524288, que todavía es mayor que una millonésima.
3. Tarda medio minuto, un cuarto de minuto y un octavo de minuto. La suma de todos los tiempos de la dicotomía es 1/2 + 1/4 + 1/8 + … = 1 minuto, que es el tiempo total. La respuesta muestra que infinitos intervalos de tiempo pueden sumar un tiempo finito, porque el tiempo también se divide. No responde a la pregunta de si es posible completar infinitas tareas, que es lo que Aristóteles discute: él diría que el corredor no recorre infinitas partes en acto, sino un segmento que es divisible al infinito en potencia.
4. El argumento solo necesita que producto + 1 no sea divisible por ningún primo de la lista, porque deja resto 1 al dividir entre cualquiera de ellos. Entonces su menor factor primo es un primo nuevo. En la sección 9, 1807 = 13 · 139 y 23479 = 53 · 443 no son primos, pero 13 y 53 son primos nuevos.
5. Los naturales y los días que vendrán son infinito por adición. Las fracciones 1/2, 1/4, 1/8, … y los puntos de las divisiones sucesivas son infinito por división, aunque la lista de los puntos obtenidos crece por adición, que es lo que Aristóteles quiere decir cuando dice que son en cierto modo lo mismo.
6. Si se admiten las fracciones, ya no hay límite hacia abajo: entre 0 y cualquier fracción positiva hay otra más pequeña, como en las magnitudes. Si se admiten los negativos, ya no hay límite en ninguna de las dos direcciones. La asimetría de Aristóteles depende de su concepto de número como colección de unidades.
7. `def cuadrados(): n = 1` seguido de `while True: yield n * n; n += 1`, escrito en tres líneas. Pasa la prueba `siempre_nuevo`, porque los cuadrados son distintos entre sí. Los restos de los cuadrados entre 10 son 1, 4, 9, 6, 5, 6, 9, 4, 1, 0, 1, …: se repiten, y la prueba falla. Es un anillo, no un infinito.
8. Dado cualquier número par n, hay otro número par mayor que él, por ejemplo n + 2. O, en la forma de Euclides: los números pares son más que cualquier cantidad propuesta de números pares.
9. A cada natural n le corresponde su cuadrado n², y a cada cuadrado su raíz: la correspondencia es uno a uno. Le pareció paradójico porque los cuadrados son una parte de los naturales, y faltan muchos números, como 2, 3, 5, 6, 7, así que parecería que hay menos cuadrados. Galileo concluyó que "igual", "mayor" y "menor" no se aplican al infinito. Dedekind y Cantor, dos siglos después, convirtieron esa misma propiedad en la definición de conjunto infinito.
10. El programa no puede construir la lista porque cada estado de la memoria es finito. Pero un asistente de demostración no necesita construir la lista para demostrar algo sobre todos los naturales: usa una regla de inducción, que dice que si una propiedad vale para 1 y pasa de cada número al siguiente, vale para todos. Esa regla habla del proceso de tomar siempre otro, no de una totalidad terminada, así que es compatible con el infinito potencial. Es la misma razón por la que Euclides pudo demostrar su teorema sobre los primos sin hablar del conjunto de todos ellos.

## 15. Conexión con la investigación

La pregunta de Aristóteles sigue viva en la lógica matemática. La **aritmética de Peano**, el sistema de axiomas que formaliza los naturales, se puede entender como una teoría del infinito potencial: sus axiomas hablan de sucesores y de inducción, nunca del conjunto de todos los números. Un área entera, la **matemática inversa**, iniciada por Harvey Friedman y Stephen Simpson en los años setenta, estudia exactamente cuánto infinito hace falta para demostrar cada teorema de las matemáticas clásicas. Su resultado más llamativo es que una gran parte del análisis y del álgebra se puede demostrar en sistemas débiles, muy cercanos a lo que Aristóteles habría aceptado, y que solo unos cuantos teoremas necesitan de verdad las totalidades infinitas de Cantor.

En filosofía, el **potencialismo** es hoy una posición activa sobre los fundamentos de la teoría de conjuntos. Autores como Øystein Linnebo y Stewart Shapiro han propuesto entender la jerarquía de los conjuntos como algo que nunca está terminada, que siempre puede extenderse con conjuntos nuevos, en lugar de como una totalidad ya dada. Usan lógicas modales, que hablan de lo posible y lo necesario, para formalizar el "siempre se puede tomar otro" de Aristóteles con precisión técnica. Y en computación, los lenguajes con tipos de datos coinductivos, que el curso de categorías estudia en el módulo 07, permiten razonar sobre flujos infinitos sin construirlos nunca enteros, otra vez en la línea de los juegos olímpicos de la *Física*.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Aristóteles, *Física*, texto griego en Scaife ATLAS](https://atlas.perseus.tufts.edu/library/urn:cts:greekLit:tlg0086.tlg031/) — el libro III, capítulos 6 y 7, contiene la lectura completa.

**Gratuitos**

- [Bowin, "Aristotelian Infinity", *Oxford Studies in Ancient Philosophy* (2007), en PhilArchive](https://philarchive.org/rec/BOWA-2) — un estudio detallado del texto de esta clase (inglés).
- [Horsten, "Philosophy of Mathematics", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/philosophy-mathematics/) — la sección sobre el finitismo y el intuicionismo continúa esta discusión (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — el capítulo 3 trata a Aristóteles y la abstracción (inglés).
