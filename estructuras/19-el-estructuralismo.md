---
title: "19 · El estructuralismo"
layout: default
nav_order: 3
permalink: /estructuras/el-estructuralismo/
parent: "05 · Estructuras"
---
# 19 · El estructuralismo: las matemáticas estudian relaciones, no objetos

**Duración sugerida:** 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** las clases 01 (Platón y el esclavo de Menón), 10 (Hilbert y los axiomas), 17 (Dedekind y la continuidad) y 18 (Dedekind y los números naturales).

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

Las dos clases anteriores terminaron con la misma pregunta. Si los números reales se pueden construir con cortaduras o con sucesiones de Cauchy, y los naturales con los conjuntos de von Neumann, con los de Zermelo o con rayas en un papel, ¿cuál de todas esas construcciones es el número de verdad? El **estructuralismo** responde que la pregunta está mal hecha. Un número no es un objeto con una naturaleza propia que haya que descubrir, sino un lugar en una estructura, y lo único que la matemática dice de él es cómo se relaciona con los demás lugares. El 3 es lo que viene después del 2 y antes del 4, lo que sumado consigo mismo da 6, lo que divide a 12; preguntar si además contiene al 1 es como preguntar de qué color es el alfil de un ajedrez jugado por correspondencia.

La idea es antigua, pero se convirtió en una posición filosófica precisa en la segunda mitad del siglo XX, y hoy es probablemente la más discutida en la filosofía de las matemáticas. Las secciones 1 a 7 presentan su formulación por Poincaré en 1902, el argumento de Paul Benacerraf de 1965, la noción de estructura y de isomorfismo, las tres grandes variantes del estructuralismo y el problema de la identidad, la objeción técnica más seria que se le ha hecho. Haz a mano el ejercicio de la sección 5 antes de correr el código. La sección 8 es la lectura: un pasaje del capítulo II de *La ciencia y la hipótesis*, de Poincaré, traducido del francés. Las secciones 9 a 12 tratan los antecedentes en Dedekind, Hilbert y el grupo Bourbaki, el estructuralismo modal, el realismo estructural en la filosofía de la ciencia y el paso que dará la clase 20, la teoría de categorías.

## Qué aprenderás

- Enunciar la tesis estructuralista y distinguirla del platonismo de objetos y del formalismo.
- Reconstruir el argumento de Benacerraf de 1965 y explicar por qué apoya el estructuralismo.
- Definir estructura, isomorfismo y automorfismo, y aplicarlos a ejemplos finitos.
- Distinguir el estructuralismo ante rem, el eliminativo y el modal, y las razones de cada uno.
- Explicar el problema de la identidad, con el ejemplo de los números i y menos i, y las respuestas que ha recibido.
- Relacionar el estructuralismo matemático con el realismo estructural en la filosofía de la ciencia.
- Implementar en Python la comparación de las construcciones de von Neumann y de Zermelo, la búsqueda de isomorfismos y el cálculo de los automorfismos de estructuras pequeñas.

## 1. Una frase de 1902

En el capítulo II de *La ciencia y la hipótesis*, Poincaré, de la clase 08, explica cómo construyen los matemáticos el continuo de los números reales. Llega a la definición de Dedekind, la de la clase 17, y se detiene para prevenir al lector. Dedekind llama "número irracional" a un simple símbolo de una manera de repartir los racionales en dos clases, y eso puede escandalizar a quien imagina un número como una cantidad casi tangible. Para no escandalizarse, dice Poincaré, hay que recordar una costumbre de los matemáticos: no estudian objetos, sino relaciones entre objetos, y por eso les da igual reemplazar unos objetos por otros, con tal de que las relaciones no cambien. La materia no les importa; solo les interesa la forma.

Es la tesis del estructuralismo en tres líneas, y Poincaré la presenta como una observación sobre la práctica, no como una doctrina. En la introducción del mismo libro la extiende a toda la ciencia: lo que la ciencia alcanza no son las cosas mismas, como creen los "dogmáticos ingenuos", sino solo las relaciones entre las cosas, y fuera de esas relaciones no hay realidad cognoscible. Esa segunda frase, como veremos en la sección 11, fue el punto de partida de un debate entero en la filosofía de la física.

Poincaré no era un estructuralista en el sentido actual. Para él, como vimos en la clase 08, la inducción completa era un juicio sintético a priori basado en una intuición del espíritu, y los números enteros tenían algo de dado que el estructuralismo no les reconoce. Pero la frase dice con exactitud lo que muchos matemáticos sentían desde que la geometría y el álgebra del siglo XIX habían empezado a hablar de grupos, de cuerpos y de espacios sin decir nunca de qué estaban hechos sus elementos.

## 2. El argumento de Benacerraf

En 1965 el filósofo estadounidense Paul Benacerraf publicó un artículo titulado "What Numbers Could Not Be", "Lo que los números no podrían ser", que convirtió la frase de Poincaré en un argumento. No debe confundirse con el **dilema de Benacerraf** de la clase 01, de 1973, sobre cómo podemos conocer objetos abstractos; el de 1965 trata de qué son esos objetos, y suele llamarse el **problema de la identificación**.

Benacerraf cuenta, en paráfrasis, la historia de dos niños, Ernie y Johnny, educados por padres logicistas que deciden enseñarles la aritmética desde la teoría de conjuntos. A Ernie le enseñan que el 0 es el conjunto vacío y que cada número es el conjunto de todos los anteriores, la construcción de John von Neumann. A Johnny le enseñan que el 0 es el vacío y que cada número es el conjunto cuyo único elemento es el anterior, la construcción de Ernst Zermelo. Los dos aprenden a contar, a sumar y a multiplicar, y en todo lo que es aritmética están siempre de acuerdo. Pero un día discuten si el 1 pertenece al 3. Para Ernie sí, porque su 3 contiene al 0, al 1 y al 2. Para Johnny no, porque su 3 solo contiene al 2. ¿Quién tiene razón?

El argumento tiene tres pasos. Primero: si los números son conjuntos, tienen que ser unos conjuntos determinados, y la pregunta de Ernie y Johnny tiene una respuesta. Segundo: no hay ninguna razón para preferir una construcción a la otra; las dos cumplen todo lo que la aritmética exige, y lo que una tiene de más elegante la otra lo tiene de más sencillo. No hay un hecho matemático que decida, y cualquier elección sería arbitraria. Tercero: si no hay razón para identificar los números con unos conjuntos y no con otros, los números no son ningún conjunto en particular. Benacerraf va más lejos: los números no son objetos en absoluto. La aritmética es la ciencia que desarrolla la estructura abstracta que comparten todas las progresiones, y un número es una posición en esa estructura, sin más propiedades que las que tiene por su relación con las otras posiciones.

El segundo paso es el decisivo, y se puede discutir. Alguien podría sostener que hay un hecho que decide, aunque no lo conozcamos, o que la construcción de von Neumann es la correcta porque se generaliza mejor a los números infinitos de Cantor. Benacerraf considera estas salidas y las rechaza: lo que hace que una construcción sea aceptable es solo que tenga la estructura adecuada, y eso lo cumplen todas por igual. La conclusión, como vimos, ya estaba en Dedekind, que definió los números como lo que tienen en común todos los sistemas simplemente infinitos, el párrafo 73 de la clase 18.

## 3. Qué es una estructura

Para hacer precisa la tesis hacen falta tres nociones, que la matemática ya tenía.

Un **sistema**, o una estructura concreta, es un conjunto de objetos con unas relaciones y unas operaciones definidas entre ellos. Los números naturales con la relación de siguiente son un sistema; los conjuntos de von Neumann con la misma relación son otro; los días de la semana con la relación "el día después de" son un tercero.

Un **isomorfismo** entre dos sistemas es una correspondencia uno a uno entre sus objetos que lleva cada relación de uno exactamente a la relación correspondiente del otro. Si dos sistemas son isomorfos, todo lo que se puede decir del uno usando solo sus relaciones vale también del otro, cambiando los nombres. Es el teorema de categoricidad de la clase 18: todos los sistemas simplemente infinitos son isomorfos entre sí.

Una **estructura**, en sentido abstracto, es lo que comparten todos los sistemas isomorfos a uno dado: su forma, en palabras de Poincaré. El estructuralismo dice que la matemática estudia estructuras en este sentido. Un teorema de aritmética no habla de los conjuntos de von Neumann ni de los de Zermelo, sino de cualquier sistema que tenga la forma de los naturales.

La pregunta de Ernie y Johnny se aclara con estas nociones. "Pertenecer" es una relación entre conjuntos, no una relación de la estructura de los naturales, y por eso es una pregunta que la aritmética no puede contestar. La relación de pertenencia de Ernie, restringida a sus números, coincide con el orden: el 1 pertenece al 3 porque es menor que el 3. La de Johnny coincide con la relación de siguiente: el 2 pertenece al 3 porque el 3 es el siguiente del 2. Cada construcción le da a "pertenecer" un papel distinto dentro de la estructura, y ninguno de los dos papeles es el de la pertenencia en la aritmética, porque la aritmética no tiene pertenencia.

El código de la sección 6 comprueba estos hechos con los primeros cinco números.

## 4. Tres maneras de ser estructuralista

Que la matemática estudia estructuras lo aceptan casi todos. El desacuerdo empieza cuando se pregunta qué es una estructura y si existe. La clasificación más usada distingue tres posiciones, a partir de un artículo de Charles Parsons de 1990.

El **estructuralismo ante rem**, "antes de las cosas", sostiene que las estructuras existen por sí mismas, como objetos abstractos, independientemente de que haya sistemas que las ejemplifiquen. Lo defienden Stewart Shapiro, en *Philosophy of Mathematics: Structure and Ontology*, de 1997, y Michael Resnik, en *Mathematics as a Science of Patterns*, del mismo año. Los números son las posiciones de la estructura de los naturales, y son objetos auténticos, aunque sus únicas propiedades sean relacionales. Shapiro compara las posiciones de una estructura con los puestos de una organización: el puesto de presidente existe aunque cambie quien lo ocupa, y se puede hablar del puesto mismo, "el presidente tiene derecho de veto", o de quien lo ocupa en cada momento. En matemáticas, dice, las posiciones se pueden tratar también como objetos, y el número 3 es a la vez un puesto en la estructura y algo de lo que se habla. Es una forma de platonismo, pero de un platonismo de estructuras y no de objetos aislados.

El **estructuralismo eliminativo**, o in re, "en las cosas", sostiene que no hay estructuras aparte de los sistemas que las ejemplifican. Decir que "todo número tiene un siguiente" es decir, en forma abreviada, que en todo sistema simplemente infinito, cada elemento tiene un siguiente. Las palabras "número" y "estructura" desaparecen al analizar las frases, y por eso la posición se llama eliminativa. Es la lectura más cercana al Benacerraf de 1965. Tiene un problema conocido: si no hubiera ningún sistema simplemente infinito, todas las frases de la aritmética serían verdaderas por vacuidad, incluida "2 más 2 es 5". El eliminativista necesita que existan sistemas infinitos, y tiene que buscarlos en los conjuntos, en el espacio físico o en alguna otra parte.

El **estructuralismo modal**, de Geoffrey Hellman, en *Mathematics without Numbers*, de 1989, evita ese problema cambiando la existencia por la posibilidad. "Todo número tiene un siguiente" quiere decir que, necesariamente, en todo sistema simplemente infinito que pudiera existir, cada elemento tiene un siguiente; y se añade como supuesto que es posible que exista alguno. La matemática no habla de lo que hay, sino de lo que tendría que pasar en cualquier sistema posible de cierta forma. Hellman lo llamó estructuralismo sin estructuras. La sección 10 lo trata con más detalle.

Hay una cuarta familia, que Parsons no podía clasificar en 1990 porque se desarrolló después: el estructuralismo basado en la teoría de categorías, que es el tema de la clase 20.

## 5. Ejemplo a mano: posiciones que no se distinguen

Si un número es solo una posición en una estructura, ¿qué distingue a una posición de otra? La respuesta natural es: sus relaciones. Pero hay estructuras en las que dos posiciones distintas tienen exactamente las mismas relaciones, y eso es el origen del problema de la sección 7.

Toma el reloj de 8 horas, los números del 0 al 7 con la suma que da la vuelta: 5 más 6 son 3, porque 11 menos 8 son 3. Un **automorfismo** es un isomorfismo de una estructura consigo misma, una manera de cambiar los nombres de los elementos que conserva todas las relaciones. Comprueba a mano que multiplicar por 3 es un automorfismo del reloj con la suma: lleva el 0 al 0, el 1 al 3, el 2 al 6, el 3 al 1, el 4 al 4, el 5 al 7, el 6 al 2 y el 7 al 5, sin repetir ninguno, y la imagen de una suma es la suma de las imágenes, porque 3 por (a más b) es 3 por a más 3 por b. Comprueba que multiplicar por 2 no lo es, porque lleva el 0 y el 4 al mismo 0.

Ahora la pregunta interesante. Como multiplicar por 3 lleva el 1 al 3 y conserva todo, cualquier cosa que se pueda decir del 1 usando solo la suma se puede decir también del 3. En el reloj con la suma, el 1 y el 3 son **indiscernibles**: no hay ninguna propiedad estructural que los separe. ¿Cuáles son las otras parejas indiscernibles? Busca todos los números k tales que multiplicar por k sea un automorfismo, y agrupa los elementos que se pueden llevar unos a otros. Te saldrán cuatro grupos. El 0 queda solo, porque es el único que sumado consigo mismo da él mismo. El 4 queda solo, porque es el único distinto de 0 que sumado consigo mismo da 0.

Y una pregunta más. Si el 1 y el 3 son indiscernibles en esta estructura, ¿son la misma posición? Si las posiciones no tienen más propiedades que sus relaciones, parece que tendrían que serlo; pero entonces el reloj no tendría ocho posiciones, sino menos. Guarda esa incomodidad para la sección 7.

## 6. Ejemplo en Python sin dependencias

El primer programa construye los primeros cinco números de Ernie y de Johnny como conjuntos de verdad, con los conjuntos inmutables de Python, y responde a su discusión. Después cuenta cuántos pares de números están en la relación de pertenencia en cada construcción, comprueba que la pertenencia de Ernie es el orden y la de Johnny es la relación de siguiente, y busca isomorfismos entre los dos sistemas: con la relación de siguiente hay exactamente uno, y con la de pertenencia ninguno.

```python
# Benacerraf (1965): Ernie y Johnny aprenden números distintos que funcionan igual
from itertools import permutations

def von_neumann(n):
    """0 es el vacío y cada número es el conjunto de todos los anteriores."""
    actual = frozenset()
    for _ in range(n):
        actual = actual | {actual}
    return actual

def zermelo(n):
    """0 es el vacío y cada número es el conjunto cuyo único elemento es el anterior."""
    actual = frozenset()
    for _ in range(n):
        actual = frozenset({actual})
    return actual

N = 5
ernie = [von_neumann(k) for k in range(N)]
johnny = [zermelo(k) for k in range(N)]

def pertenencias(numeros):
    return {(a, b) for a in range(N) for b in range(N) if numeros[a] in numeros[b]}

print("Pares a, b con a perteneciente a b, en los primeros", N, "números")
print("Ernie (von Neumann):", len(pertenencias(ernie)), "pares")
print("Johnny (Zermelo):  ", len(pertenencias(johnny)), "pares")
print("¿1 pertenece a 3?  Ernie:", ernie[1] in ernie[3], " Johnny:", johnny[1] in johnny[3])
print("Elementos del 3:   Ernie:", len(ernie[3]), " Johnny:", len(johnny[3]))

# Lo que cuenta: una estructura es un conjunto de posiciones con relaciones entre ellas
def isomorfismos(A, relA, B, relB):
    """Todas las biyecciones de A en B que llevan la relación de A exactamente a la de B."""
    hallados = []
    for imagen in permutations(B):
        f = dict(zip(A, imagen))
        if {(f[x], f[y]) for (x, y) in relA} == set(relB):
            hallados.append(f)
    return hallados

posiciones = list(range(N))
siguiente = {(k, k + 1) for k in range(N - 1)}
menor = {(a, b) for a in range(N) for b in range(N) if a < b}

print("Lo que cuenta en la estructura:")
print("La pertenencia de Ernie es el orden <:", pertenencias(ernie) == menor)
print("La pertenencia de Johnny es la relación de siguiente:", pertenencias(johnny) == siguiente)

siguiente_ernie = {(ernie[a], ernie[b]) for (a, b) in siguiente}
siguiente_johnny = {(johnny[a], johnny[b]) for (a, b) in siguiente}
f = isomorfismos(ernie, siguiente_ernie, johnny, siguiente_johnny)
print("Isomorfismos entre los dos sistemas con la relación de siguiente:", len(f))
g = isomorfismos(ernie, {(ernie[a], ernie[b]) for (a, b) in pertenencias(ernie)},
                 johnny, {(johnny[a], johnny[b]) for (a, b) in pertenencias(johnny)})
print("Isomorfismos entre los dos sistemas con la relación de pertenencia:", len(g))

# Salida:
# Pares a, b con a perteneciente a b, en los primeros 5 números
# Ernie (von Neumann): 10 pares
# Johnny (Zermelo):   4 pares
# ¿1 pertenece a 3?  Ernie: True  Johnny: False
# Elementos del 3:   Ernie: 3  Johnny: 1
# Lo que cuenta en la estructura:
# La pertenencia de Ernie es el orden <: True
# La pertenencia de Johnny es la relación de siguiente: True
# Isomorfismos entre los dos sistemas con la relación de siguiente: 1
# Isomorfismos entre los dos sistemas con la relación de pertenencia: 0
```

Lee la última línea con cuidado. Los dos sistemas son isomorfos como sistemas de números, con la relación de siguiente, y no lo son como sistemas de conjuntos, con la pertenencia. Las dos cosas son ciertas a la vez, y no hay contradicción: el isomorfismo depende de las relaciones que se miren. Lo que el estructuralismo sostiene es que las relaciones que importan en aritmética son las de la primera búsqueda, y que la segunda es una pregunta sobre el material, no sobre la forma.

## 7. El problema de la identidad

En 1999 John Burgess, en una reseña del libro de Shapiro, y en 2001 Jukka Keränen, en un artículo, plantearon una objeción contra el estructuralismo ante rem que todavía se discute. Se conoce como el **problema de la identidad**, y su ejemplo más famoso son los números complejos.

Los números complejos tienen dos raíces cuadradas de menos 1, que llamamos i y menos i. Pero la conjugación, la operación que cambia el signo de la parte imaginaria, es un automorfismo del cuerpo de los complejos: respeta la suma y el producto y deja fijos todos los reales, como en el reloj de la sección 5 multiplicar por 3 respetaba la suma. Por tanto, todo lo que se puede decir de i con la suma, el producto y los reales vale también de menos i. Las dos posiciones son indiscernibles en la estructura. La única diferencia es el nombre, y el nombre es arbitrario: si mañana todos los libros de texto intercambiaran i y menos i, ningún teorema cambiaría.

El problema es este. Para el estructuralista ante rem, una posición no tiene más propiedades que las estructurales. Si i y menos i tienen las mismas propiedades estructurales, nada las distingue, y un principio clásico de la metafísica, la **identidad de los indiscernibles** de Leibniz, dice que si dos cosas tienen todas sus propiedades en común son la misma cosa. Entonces i sería igual a menos i, lo cual es falso. O el estructuralista renuncia a la identidad de los indiscernibles, o tiene que decir qué hace distintas a dos posiciones con las mismas relaciones. El ejemplo extremo es una estructura de dos puntos sin ninguna relación entre ellos, que tiene dos posiciones y nada que las separe.

Hay tres respuestas principales. La primera, la de Shapiro en un artículo de 2008, es aceptar que la identidad entre posiciones es una noción primitiva: la estructura de los complejos tiene dos raíces de menos 1, y que sean dos es un hecho de la estructura que no se explica por otra cosa. La segunda, propuesta por James Ladyman en 2005 a partir de una idea de la filosofía de la física cuántica, es que i y menos i son **débilmente discernibles**: hay una relación, por ejemplo la de ser distinto de, o la de dar 0 al sumarse con el otro, que vale entre ellos y no vale de ninguno consigo mismo. No hay una propiedad que tenga uno y el otro no, pero hay una relación que los separa. La tercera es tomar el problema como argumento contra el estructuralismo ante rem y a favor de las versiones eliminativa o modal, que no necesitan que las posiciones sean objetos.

El segundo programa de esta clase calcula los automorfismos de estructuras pequeñas y agrupa las posiciones indiscernibles, y comprueba la conjugación en miles de sumas y productos de enteros de Gauss, los complejos de coordenadas enteras.

```python
# Automorfismos: cuándo dos posiciones de una estructura no se pueden distinguir
from itertools import permutations, product

def automorfismos(S, relaciones):
    """Las permutaciones de S que conservan cada una de las relaciones dadas (como conjuntos de tuplas)."""
    hallados = []
    for imagen in permutations(S):
        f = dict(zip(S, imagen))
        if all({tuple(f[x] for x in t) for t in R} == R for R in relaciones):
            hallados.append(f)
    return hallados

def orbitas(S, autos):
    """Agrupa las posiciones que algún automorfismo intercambia: son indiscernibles en la estructura."""
    restantes, grupos = list(S), []
    while restantes:
        x = restantes[0]
        grupo = sorted({f[x] for f in autos})
        grupos.append(grupo)
        restantes = [y for y in restantes if y not in grupo]
    return grupos

# 1. El reloj de 8 horas con la suma
Z8 = list(range(8))
suma8 = {(a, b, (a + b) % 8) for a, b in product(Z8, Z8)}
autos = automorfismos(Z8, [suma8])
print("Reloj de 8 horas con la suma:", len(autos), "automorfismos")
print("- multiplican por:", [f[1] for f in autos])
print("- órbitas:", orbitas(Z8, autos))

# 2. Si se añade el número 1 como constante, la simetría desaparece
autos_uno = [f for f in autos if f[1] == 1]
print("Con el 1 como constante:", len(autos_uno), "automorfismo")

# 3. Un cuadrado: cuatro vértices y cuatro aristas
V = ["a", "b", "c", "d"]
aristas = {("a", "b"), ("b", "c"), ("c", "d"), ("d", "a")}
aristas = aristas | {(y, x) for (x, y) in aristas}
autos_c = automorfismos(V, [aristas])
print("Cuadrado:", len(autos_c), "automorfismos; órbitas:", orbitas(V, autos_c))

# 4. Dos puntos y ninguna relación: el ejemplo de Keränen
dos = ["p", "q"]
print("Dos puntos sin relaciones:", len(automorfismos(dos, [])), "automorfismos")
distinto = {("p", "q"), ("q", "p")}
print("- la relación 'distinto de' vale entre p y q:", ("p", "q") in distinto,
      "y no vale de p consigo mismo:", ("p", "p") in distinto)

# 5. i y menos i: la conjugación respeta la suma y el producto de los enteros de Gauss
def conj(z):
    return complex(z.real, -z.imag)

rejilla = [complex(x, y) for x in range(-3, 4) for y in range(-3, 4)]
pruebas = 0
for z, w in product(rejilla, rejilla):
    assert conj(z + w) == conj(z) + conj(w)
    assert conj(z * w) == conj(z) * conj(w)
    pruebas += 2
print("Conjugación comprobada en", pruebas, "sumas y productos")
print("- lleva i a", conj(1j), "y deja fijos los reales:", all(conj(complex(x, 0)) == complex(x, 0) for x in range(-3, 4)))
print("- i al cuadrado:", (1j) ** 2, " menos i al cuadrado:", (-1j) ** 2)

# Salida:
# Reloj de 8 horas con la suma: 4 automorfismos
# - multiplican por: [1, 3, 5, 7]
# - órbitas: [[0], [1, 3, 5, 7], [2, 6], [4]]
# Con el 1 como constante: 1 automorfismo
# Cuadrado: 8 automorfismos; órbitas: [['a', 'b', 'c', 'd']]
# Dos puntos sin relaciones: 2 automorfismos
# - la relación 'distinto de' vale entre p y q: True y no vale de p consigo mismo: False
# Conjugación comprobada en 4802 sumas y productos
# - lleva i a -1j y deja fijos los reales: True
# - i al cuadrado: (-1+0j)  menos i al cuadrado: (-1+0j)
```

Tres resultados merecen atención. En el reloj de 8 horas aparecen los cuatro grupos de la sección 5, y basta con añadir el 1 como constante para que la única simetría que quede sea la identidad: una posición señalada con un nombre rompe la indiscernibilidad, que es lo que hacemos cuando escribimos "i" en un libro. En el cuadrado los cuatro vértices son indiscernibles, y en la estructura de dos puntos sin relaciones hay dos automorfismos y ninguna propiedad que separe a los puntos, aunque la relación "distinto de" vale entre ellos y no de cada uno consigo mismo: es la discernibilidad débil de Ladyman. Y la última línea muestra por qué i y menos i no se pueden separar con el producto: los dos tienen el mismo cuadrado.

## 8. Lectura: Poincaré, la magnitud matemática y la experiencia

**Contexto.** *La Science et l'Hypothèse* se publicó en París en 1902 y fue uno de los libros de filosofía de la ciencia más leídos de su época. El capítulo II, "La magnitud matemática y la experiencia", explica cómo se construye el continuo de los números reales y de dónde viene su noción. Poincaré parte de la presentación de Jules Tannery en su *Introducción a la teoría de las funciones de una variable*, de 1886: se empieza por la escala de los números enteros, se intercalan escalones entre cada dos consecutivos, luego otros entre los nuevos, y así sin fin, y después se intercalan los irracionales. El primer pasaje es la defensa de esta definición; el segundo, la observación previa a la definición de Dedekind; el tercero, la definición misma y una duda; el cuarto, el comienzo de la parte sobre el "continuo físico", donde Poincaré cita experimentos de psicología de la percepción relacionados con la ley de Fechner. "Conmensurable" quiere decir racional, y "geómetra" quiere decir, en el francés de la época, matemático en general. La traducción se ha hecho sobre la edición de 1917, idéntica a la primera en estos pasajes.

> (A) Se dirá quizá también que los matemáticos que se conforman con esta definición se dejan engañar por las palabras, que habría que decir de manera precisa qué es cada uno de esos escalones intermedios, explicar cómo hay que intercalarlos y demostrar que es posible hacerlo. Pero sería un error: la única propiedad de esos escalones que interviene en sus razonamientos es la de encontrarse antes o después de tales otros escalones; por tanto, solo ella debe intervenir también en la definición. Así, no hay que preocuparse por la manera en que deben intercalarse los términos intermedios; por otra parte, nadie dudará de que esta operación sea posible, a menos que olvide que esta última palabra, en el lenguaje de los geómetras, significa simplemente exento de contradicción.
>
> (B) Definición de los inconmensurables. Los matemáticos de la Escuela de Berlín, en particular el señor Kronecker, se han preocupado por construir esta escala continua de los números fraccionarios e irracionales sin servirse de otros materiales que el número entero. El continuo matemático sería, en esta manera de ver, una pura creación del espíritu, en la que la experiencia no tendría ninguna parte. Como la noción de número racional no les parecía presentar dificultad, se han esforzado sobre todo en definir el número inconmensurable. Pero antes de reproducir aquí su definición, debo hacer una observación, para prevenir el asombro que no dejaría de provocar en los lectores poco familiarizados con las costumbres de los geómetras.
>
> Los matemáticos no estudian objetos, sino relaciones entre los objetos; les es, pues, indiferente reemplazar esos objetos por otros, con tal de que las relaciones no cambien. La materia no les importa; solo les interesa la forma.
>
> Si no se recordara esto, no se comprendería que el señor Dedekind designe con el nombre de número inconmensurable un simple símbolo, es decir, algo muy diferente de la idea que uno cree hacerse de una cantidad, que debe ser medible y casi tangible.
>
> (C) En la manera de ver del señor Dedekind, el número inconmensurable raíz de 2 no es otra cosa que el símbolo de ese modo particular de repartición de los números conmensurables; y a cada modo de repartición corresponde así un número, conmensurable o no, que le sirve de símbolo. Pero contentarse con eso sería olvidar demasiado el origen de esos símbolos; queda por explicar cómo se ha llegado a atribuirles una especie de existencia concreta, y, por otra parte, ¿no empieza la dificultad con los números fraccionarios mismos? ¿Tendríamos la noción de esos números si no conociéramos de antemano una materia que concebimos como divisible al infinito, es decir, como un continuo?
>
> (D) Se ha observado, por ejemplo, que un peso A de 10 gramos y un peso B de 11 gramos producían sensaciones idénticas, que el peso B tampoco podía distinguirse de un peso C de 12 gramos, pero que se distinguía fácilmente el peso A del peso C. Los resultados brutos de la experiencia pueden, pues, expresarse por las relaciones siguientes: A igual a B, B igual a C, A menor que C, que pueden considerarse como la fórmula del continuo físico. Hay en ello, con el principio de contradicción, un desacuerdo intolerable, y es la necesidad de hacerlo cesar lo que nos ha obligado a inventar el continuo matemático.
>
> — Henri Poincaré, *La Science et l'Hypothèse* (1902), primera parte, capítulo II (traducción propia desde el francés).

**Preguntas guía.**

1. En el pasaje A, ¿qué argumento da Poincaré para que la definición de los escalones intermedios mencione solo el orden? ¿Es un argumento sobre lo que los números son o sobre lo que los matemáticos usan?
2. ¿Qué quiere decir que "posible" signifique "exento de contradicción"? Compáralo con la posición de Hilbert de la clase 10.
3. En el pasaje B, ¿por qué haría falta la observación sobre objetos y relaciones para aceptar la definición de Dedekind? ¿Qué asombro quiere prevenir?
4. En el pasaje C, Poincaré plantea dos dudas. ¿Cuáles son, y qué parte del estructuralismo pone en cuestión cada una?
5. ¿Qué tiene de contradictorio la fórmula del pasaje D? ¿En qué sentido el continuo matemático es la solución de esa contradicción?

**Comentario.** El pasaje A contiene el argumento estructuralista en su forma más económica: si en los razonamientos solo interviene una propiedad, la definición no debe mencionar otras. Es un argumento metodológico, sobre cómo definir bien, y Poincaré lo presenta así. Pero la observación del pasaje B va más lejos, porque no dice solo que los matemáticos usan relaciones, sino que no estudian objetos, y que les da igual reemplazarlos. De ahí a la tesis de Benacerraf, que los números no son objetos, hay un paso que Poincaré no da, pero que la frase hace casi inevitable.

El pasaje C muestra por qué no lo da. Poincaré acepta que el número de Dedekind es un símbolo, pero no se contenta con eso. Quiere saber por qué tratamos esos símbolos como si tuvieran existencia concreta, y de dónde sacamos la noción misma de fracción. Su respuesta, en el resto del capítulo, es genética: el continuo matemático es una creación del espíritu, pero la experiencia le dio la ocasión. La fórmula del pasaje D, en la que A es igual a B y B igual a C pero A es menor que C, es la de nuestras sensaciones, que no distinguen diferencias pequeñas. Esa fórmula choca con el principio de contradicción, porque la igualdad debería ser transitiva, y el espíritu resuelve el choque suponiendo que entre A y B hay diferencias que no percibimos, y entre ellas otras, y así sin fin. La forma, dirá el estructuralista, está en la matemática; pero para Poincaré la razón por la que buscamos esa forma y no otra está en la experiencia. Es un estructuralismo sobre el contenido de la matemática y un empirismo moderado sobre su origen, y las dos cosas son compatibles.

## 9. Antes del nombre: Dedekind, Hilbert, Bourbaki

El estructuralismo como posición filosófica tiene unos sesenta años, pero la práctica matemática que describe tiene más de siglo y medio. Tres momentos la marcan.

El primero es **Dedekind**, de las clases 17 y 18. Su definición de los naturales como lo que tienen en común todos los sistemas simplemente infinitos, del párrafo 73, y su respuesta a Weber, de que el número irracional no es la cortadura misma, sino algo nuevo que la cortadura determina, son la formulación más temprana de un estructuralismo no eliminativo. Muchos historiadores, como Erich Reck, leen a Dedekind como el primer estructuralista en sentido estricto. Hay que añadir el álgebra de su tiempo: Dedekind fue uno de los creadores de la teoría de ideales y de la noción abstracta de cuerpo, y su manera de trabajar consistía en estudiar las propiedades que tienen todos los cuerpos o todos los anillos, sin fijarse en de qué estaban hechos.

El segundo es **Hilbert**, de la clase 10. Sus *Fundamentos de la geometría*, de 1899, definen los puntos, las rectas y los planos solo por los axiomas que los relacionan, y Hilbert insistió en que los axiomas valdrían igual para mesas, sillas y jarros de cerveza, con tal de que cumplieran las relaciones. En la correspondencia con Frege de la clase 10, Frege protestaba que así no se define qué es un punto, y Hilbert respondía, en paráfrasis, que no hace falta: un punto es cualquier cosa que cumpla los axiomas. Es el estructuralismo eliminativo aplicado a la geometría.

El tercero es el **grupo Bourbaki**, un colectivo de matemáticos franceses fundado en 1935 que publicó, bajo el nombre ficticio de Nicolas Bourbaki, una serie de tratados con la ambición de reescribir toda la matemática desde sus fundamentos. En un artículo de 1948, "La arquitectura de las matemáticas", Bourbaki presentó la matemática como el estudio de estructuras, y propuso tres tipos de "estructuras madre" de los que derivarían las demás: las algebraicas, como los grupos; las de orden; y las topológicas, que expresan las nociones de proximidad y de límite. Los números reales, por ejemplo, combinan las tres. Los tratados de Bourbaki definen la noción de estructura dentro de la teoría de conjuntos, y por eso su estructuralismo es, técnicamente, uno de sistemas: una estructura es un conjunto con relaciones. La influencia de Bourbaki en la enseñanza fue enorme, hasta la llamada "matemática moderna" de las escuelas de los años sesenta, con sus conjuntos y sus diagramas.

## 10. El estructuralismo modal

La propuesta de Hellman merece una mirada más cercana, porque muestra que se puede ser estructuralista sin creer en objetos abstractos.

La idea es traducir cada frase de la aritmética a una frase sobre sistemas posibles. Si A es una frase de la aritmética, su traducción dice dos cosas. La primera, la **parte hipotética**: necesariamente, para todo sistema que cumpla los axiomas de Peano de segundo orden, A es verdadera en ese sistema. La segunda, la **parte categórica**: es posible que exista un sistema que cumpla esos axiomas. Con la primera, la aritmética se convierte en una colección de verdades sobre lo que tendría que pasar en cualquier sistema de cierta forma, y no necesita que exista ninguno. Con la segunda, se evita la vacuidad: no todas las frases son verdaderas, porque hay sistemas posibles en los que "2 más 2 es 5" es falsa.

El precio es doble. Por un lado, la noción de posibilidad tiene que entenderse de un modo especial, ni lógico en sentido estrecho ni físico, y Hellman la toma como primitiva. Por otro, los axiomas de segundo orden, de la clase 18, hablan de todos los subconjuntos de un sistema, y eso reintroduce, según algunos críticos, una buena parte de la teoría de conjuntos que se quería evitar. A cambio, el estructuralismo modal tiene una respuesta limpia para el problema de la identidad: no hay posiciones que identificar, porque no hay estructuras como objetos, y para el problema epistemológico de la clase 01: conocer la matemática es conocer lo que se sigue de ciertas condiciones, y para eso basta con la lógica y con la capacidad de juzgar qué es posible.

## 11. Relaciones entre las cosas: el realismo estructural

La segunda frase de Poincaré, la de que la ciencia solo conoce las relaciones entre las cosas, tuvo una vida propia en la filosofía de la ciencia.

En el capítulo X del mismo libro Poincaré discute un problema que se volvió clásico. La historia de la física parece una sucesión de teorías que se derrumban: la luz fue para Fresnel una vibración de un éter elástico, y para Maxwell una perturbación electromagnética, y el éter de Fresnel desapareció. ¿Hay que concluir que las teorías científicas son falsas, o al menos que no nos dicen nada del mundo? Poincaré responde que no: las ecuaciones de Fresnel sobrevivieron intactas dentro de la teoría de Maxwell. Lo que se perdió fue la imagen de qué vibraba; lo que se conservó fueron las relaciones entre las magnitudes. Las teorías cambian de objetos y conservan estructuras.

En 1989 el filósofo británico John Worrall recuperó este argumento en un artículo titulado "Structural Realism: The Best of Both Worlds?", y le dio nombre: **realismo estructural**. Según Worrall, la ciencia nos da un conocimiento verdadero del mundo, como dice el realista, pero solo de su estructura, de las relaciones que las ecuaciones describen, y no de la naturaleza de las entidades que las cumplen, como advierte el escéptico. En 1998 James Ladyman propuso una versión más fuerte, el **realismo estructural óntico**: no es que no conozcamos la naturaleza de las cosas, sino que no hay cosas con una naturaleza aparte de las relaciones; el mundo es estructura. La física cuántica, en la que las partículas de un mismo tipo son indiscernibles, le sirvió de apoyo, y de ahí vino la idea de la discernibilidad débil que Ladyman llevó después al problema de la sección 7.

El paralelo con el estructuralismo matemático es exacto, y no casual: si la física conoce solo estructuras, y las estructuras son el objeto de la matemática, se entiende por qué la matemática se aplica tan bien al mundo. El mundo y la matemática coincidirían en lo único que la ciencia puede captar de ambos.

## 12. Lo que queda: estructuras sin conjuntos

El estructuralismo deja abierta una pregunta técnica que es el punto de partida de la clase siguiente. Para decir qué es un isomorfismo, en la sección 3, hablamos de conjuntos de objetos, de correspondencias entre ellos y de relaciones como conjuntos de pares. La noción de estructura parecía depender de la teoría de conjuntos. Pero la teoría de conjuntos es ella misma una teoría de objetos con una relación, la pertenencia, y es justamente la relación que Ernie y Johnny no lograban ponerse de acuerdo en usar. Si los números no son conjuntos porque su naturaleza es estructural, ¿son los conjuntos otra cosa que posiciones en la estructura de un universo de conjuntos? ¿Y qué es entonces un isomorfismo?

Hay una manera de hablar de estructuras que no empieza por los objetos, sino por las correspondencias entre ellos. En lugar de decir qué elementos tiene un sistema, se dice qué aplicaciones salen de él y llegan a él, y cómo se componen. Dos sistemas isomorfos son entonces indistinguibles por definición, porque tienen las mismas aplicaciones con todos los demás. Es la idea de la **teoría de categorías**, que Samuel Eilenberg y Saunders Mac Lane crearon en 1945, y que en las últimas décadas se ha propuesto como un fundamento alternativo a la teoría de conjuntos, más fiel a la práctica estructuralista. Su antecedente filosófico más claro es un folleto de 1872 del matemático Felix Klein, que propuso clasificar las geometrías por los grupos de transformaciones que las dejan invariantes. Esa es la lectura de la clase 20.

## 13. Ejercicios

1. Explica con tus palabras la diferencia entre el problema de la identificación de Benacerraf, de 1965, y el dilema de Benacerraf de la clase 01, de 1973.
2. Construye los números del 0 al 3 de von Neumann y de Zermelo, escribiéndolos con llaves. ¿Cuántas llaves tiene cada 3?
3. Imagina una tercera construcción: el 0 es el vacío y cada número es el conjunto que contiene al anterior y al vacío. ¿Funciona? ¿Pertenece el 1 al 3 en esta construcción? ¿Coincide la pertenencia con alguna relación de la aritmética?
4. Reconstruye el argumento de Benacerraf en tres premisas y una conclusión. ¿Cuál de las premisas te parece más discutible?
5. Encuentra todos los automorfismos del reloj de 6 horas con la suma. ¿Qué posiciones son indiscernibles?
6. Un cuadrado tiene cuatro vértices y cuatro aristas. ¿Cuántos automorfismos tiene? ¿Y un camino de cuatro vértices en fila? ¿Qué vértices son indiscernibles en cada caso?
7. Explica por qué la conjugación es un automorfismo de los complejos y por qué eso hace indiscernibles a i y a menos i. ¿Pasa lo mismo con 1 y menos 1?
8. Compara las respuestas del estructuralismo ante rem, el eliminativo y el modal a la pregunta "¿existe el número 3?".
9. En el pasaje D de la lectura, ¿por qué la fórmula del continuo físico choca con el principio de contradicción? ¿Qué propiedad de la igualdad está en juego?
10. ¿Qué tiene en común el argumento de Poincaré sobre Fresnel y Maxwell con el argumento de Benacerraf sobre Ernie y Johnny? ¿En qué se diferencian?

## 14. Respuestas razonadas

1. El de 1965 pregunta qué son los números: si son conjuntos, cuáles, y concluye que no son ningún objeto en particular. El de 1973 pregunta cómo podemos conocer objetos abstractos, sean los que sean: una teoría de la verdad que tome en serio la existencia de los números choca con una teoría del conocimiento que exija algún contacto con lo conocido. El primero es un problema de ontología, el segundo de epistemología. El estructuralismo nació como respuesta al primero, y algunas de sus versiones, como la modal, intentan responder también al segundo.

2. Escribiendo el vacío como un par de llaves: en la construcción de von Neumann, el 0 es el vacío, el 1 es el conjunto que contiene al 0, el 2 contiene al 0 y al 1, y el 3 contiene al 0, al 1 y al 2. En la de Zermelo, el 3 es una llave que contiene a una llave que contiene a una llave que contiene al vacío. Si cuentas pares de llaves, el 3 de Zermelo tiene 4, y el de von Neumann tiene 8, porque es la suma de los pares del 0, el 1 y el 2, que son 1, 2 y 4, más el par exterior. En general, el número n de von Neumann tiene 2 elevado a n pares de llaves, y el de Zermelo tiene n más 1. Las dos construcciones crecen de maneras muy distintas y son igual de buenas para contar.

3. Con esa regla, el 1 es el conjunto que contiene al vacío, que es el 1 de los otros dos; el 2 contiene al 1 y al vacío, que es el 2 de von Neumann; pero el 3 contiene al 2 y al vacío, y no al 1, así que ya no coincide con ninguno de los dos. Funciona como sistema de números, porque números distintos dan conjuntos distintos y el 0 no es el siguiente de nadie, que es lo que exige la clase 18. El 1 no pertenece al 3. En esta construcción, a pertenece a b exactamente cuando a es el 0 y b es mayor que 0, o cuando b es el siguiente de a; esa relación no es ninguna de las habituales de la aritmética, y lo ilustra bien: cada construcción le da a la pertenencia un papel arbitrario.

4. Una reconstrucción posible. Primera premisa: si los números son conjuntos, hay unos conjuntos determinados que son los números. Segunda: si hay unos conjuntos determinados que son los números, tiene que haber una razón que los distinga de otras construcciones igual de buenas. Tercera: no hay tal razón, porque todo lo que la aritmética exige es la estructura, y todas las construcciones la tienen. Conclusión: los números no son conjuntos. La premisa más discutida es la segunda: un platonista puede responder que hay hechos que no conocemos y que no necesitan una razón accesible. Benacerraf la defiende diciendo que la identidad de los números tendría que manifestarse en algo que los matemáticos pudieran usar, y que no se manifiesta en nada.

5. En el reloj de 6 horas con la suma, un automorfismo queda determinado por la imagen del 1, que tiene que ser un número que genere todo el reloj sumándose consigo mismo. Los números del 0 al 5 que cumplen eso son el 1 y el 5, los que no tienen divisores comunes con 6. Por tanto hay 2 automorfismos: la identidad y el que multiplica por 5, que lleva cada número a su opuesto. Las posiciones indiscernibles son el 1 y el 5, y el 2 y el 4; el 0 y el 3 quedan solos. El 3 es el único distinto de 0 que sumado consigo mismo da 0.

6. El cuadrado tiene 8 automorfismos: las 4 rotaciones y las 4 simetrías. Todos los vértices son indiscernibles, porque cualquiera se puede llevar a cualquier otro. El camino de cuatro vértices en fila, a, b, c, d, tiene solo 2: la identidad y la que lo invierte, que lleva a en d y b en c. Los extremos son indiscernibles entre sí y los del medio también, pero un extremo y uno del medio no lo son: los extremos tienen un vecino y los del medio dos. Lo puedes comprobar con la función de automorfismos del segundo programa.

7. La conjugación cambia a más b por i en a menos b por i. Lleva la suma de dos complejos a la suma de sus conjugados y el producto al producto, lo que se comprueba escribiendo las cuentas, y deja fijos los reales. Como respeta todo lo que define la estructura y lleva i a menos i, cualquier propiedad de i que se exprese con la suma, el producto y los reales es también una propiedad de menos i. Con 1 y menos 1 no pasa: 1 es el único número distinto de 0 que multiplicado por sí mismo da él mismo, y menos 1 no cumple eso. Por eso todo automorfismo deja fijo el 1, y el 1 y el menos 1 son discernibles. La indiscernibilidad de i y menos i depende de que la estructura no incluya algo que los distinga, como un orden o una elección de "dirección positiva" en el plano.

8. Para el estructuralista ante rem, sí: existe como posición de la estructura de los naturales, que existe como objeto abstracto. Para el eliminativo, la pregunta no tiene una respuesta directa: "existe el número 3" se analiza como "todo sistema simplemente infinito tiene un tercer elemento después del inicial", y eso es verdad si hay sistemas así; no existe un objeto que sea el 3, sino muchos que ocupan ese lugar en sistemas distintos. Para el modal, tampoco existe un objeto: la frase quiere decir que en cualquier sistema posible de la forma adecuada habría un tercer elemento, y que tal sistema es posible.

9. La igualdad es transitiva: si A es igual a B y B es igual a C, A tiene que ser igual a C. Las sensaciones dicen que A es igual a B y que B es igual a C, pero que A es menor que C, lo que contradice la transitividad. La salida de Poincaré es negar que la indistinguibilidad sensible sea igualdad: A y B son distintos aunque no podamos notarlo, y entre ellos hay diferencias menores que el umbral de los sentidos. Esa es la idea de un continuo que se puede subdividir sin fin. La indistinguibilidad, en el lenguaje de hoy, es una relación reflexiva y simétrica pero no transitiva, y la igualdad matemática corrige esa falta.

10. Los dos argumentos parten de una variedad de candidatos que funcionan igual: el éter de Fresnel y el campo de Maxwell explican los mismos fenómenos ópticos, y los conjuntos de von Neumann y de Zermelo sirven igual para la aritmética. Y los dos concluyen que lo que se conserva, y lo único que conocemos, es la estructura común. La diferencia es que en física los candidatos se suceden en el tiempo y uno sustituye al otro porque explica más cosas; en matemáticas conviven, y ninguno es mejor. Además, en física la estructura describe algo que existe independientemente de nosotros, el mundo; en matemáticas, si la estructura existe o no es justamente lo que separa a las variantes de la sección 4.

## 15. Conexión con la investigación

En la filosofía de las matemáticas, el estructuralismo es hoy un campo con varias líneas activas. El problema de la identidad sigue generando artículos, con respuestas que combinan la discernibilidad débil con distintas teorías de la identidad. Otra línea estudia el estructuralismo como descripción de la práctica, más que como tesis metafísica: qué quiere decir que dos construcciones "son la misma", cuándo los matemáticos aceptan identificar objetos isomorfos y cuándo no. La entrada de la Stanford Encyclopedia citada abajo distingue ya más de media docena de variantes.

En la informática, la idea de que solo importan las relaciones es la base de los **tipos abstractos de datos**: un programa que usa una pila solo debe depender de las operaciones de poner y quitar, no de si la pila se guarda en una lista o en un arreglo, y dos implementaciones son intercambiables si se comportan igual. Es el argumento de Benacerraf llevado a la ingeniería. En los asistentes de demostración, como Lean, las estructuras algebraicas se definen como paquetes de operaciones y axiomas, y los teoremas se demuestran una sola vez para cualquier estructura que cumpla los axiomas. Y la llamada **teoría homotópica de tipos**, de la que se hablará en la clase 20, incorpora un axioma, el de univalencia de Vladimir Voevodsky, que dice, en forma aproximada, que estructuras isomorfas son iguales: un estructuralismo convertido en regla del lenguaje formal.

En la filosofía de la física, el realismo estructural óntico es una de las interpretaciones discutidas de la mecánica cuántica y de la relatividad general, y la pregunta de si el mundo está hecho de cosas o de relaciones vuelve, con otro vocabulario, a la frase de Poincaré.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Poincaré, *La Science et l'Hypothèse*, texto completo en Wikisource](https://fr.wikisource.org/wiki/La_Science_et_l%E2%80%99Hypoth%C3%A8se/Texte_entier) — el libro entero en francés; el capítulo II está en la primera parte.
- [Poincaré, *Science and Hypothesis*, traducción de W. J. Greenstreet (1905), en el Proyecto Gutenberg](https://gutenberg.org/ebooks/37157) — el mismo libro en inglés.

**Gratuitos**

- [Schiemer, "Structuralism in the Philosophy of Mathematics", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/structuralism-mathematics/) — Benacerraf, las variantes del estructuralismo, el problema de la identidad y el estructuralismo categórico (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — el capítulo sobre el estructuralismo, escrito por uno de sus principales defensores (inglés).
