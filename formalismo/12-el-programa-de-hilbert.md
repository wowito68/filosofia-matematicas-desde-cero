---
title: "12 · El programa de Hilbert"
layout: default
nav_order: 4
permalink: /formalismo/el-programa-de-hilbert/
parent: "03 · Formalismo e intuicionismo"
---
# 12 · El programa de Hilbert: ¿se puede demostrar que las matemáticas no se contradicen?

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** las clases 08 (Poincaré), 10 (Hilbert y los axiomas) y 11 (Brouwer).

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

En la década de 1920, después de la paradoja de Russell y en plena querella con Brouwer, Hilbert propuso un plan para asegurar de una vez por todas los fundamentos de las matemáticas. La idea era escribir toda la matemática clásica como un sistema formal, un juego de símbolos con reglas exactas, y demostrar, con un razonamiento tan elemental que ni Kronecker ni Brouwer pudieran objetarlo, que en ese juego nunca se llega a una contradicción. Si lo lograba, el infinito de Cantor quedaría justificado como un instrumento, aunque sus objetos no fueran más que signos. El plan, conocido como el **programa de Hilbert**, inspiró la lógica matemática moderna. Y en 1931 un joven lógico vienés, Kurt Gödel, demostró que no podía cumplirse tal como Hilbert lo había concebido.

Las secciones 1 a 7 presentan el programa: el método formal, la distinción entre matemática finitaria e ideal, la metamatemática y las primeras pruebas de consistencia. Haz el ejercicio de la sección 5 antes de correr el código. La sección 8 es la lectura. Como los escritos de Hilbert y de Gödel no son de dominio público, la lectura es del antecesor que Hilbert mismo reconocía: un texto de Leibniz, de fines del siglo XVII, en el que sueña con un lenguaje en el que todo razonamiento sea un cálculo, y las disputas se resuelvan diciendo "calculemos". Las secciones 9 a 12 presentan el problema de la decisión, los teoremas de Gödel, lo que quedó del programa y el balance del módulo.

## Qué aprenderás

- Reconstruir los objetivos del programa de Hilbert y su relación con Kronecker, Brouwer y la paradoja de Russell.
- Distinguir entre un sistema formal, su interpretación y la metamatemática que lo estudia.
- Explicar la diferencia entre la matemática finitaria y la matemática ideal, y el papel de cada una en el programa.
- Dar una prueba de consistencia finitaria de un sistema formal simple, mediante una propiedad que se conserva.
- Enunciar en palabras los dos teoremas de incompletitud de Gödel y explicar por qué afectan al programa.
- Implementar en Python un sistema formal de juguete, una prueba de consistencia por invariante y el cálculo de Leibniz con números característicos.
- Reconocer la herencia del programa en los asistentes de demostración, la verificación de software y la teoría de la computación.

## 1. Hilbert después de 1900

En la clase 10 dejamos a Hilbert en 1900, convencido de que la existencia matemática se reduce a la consistencia y de que la consistencia de la aritmética era un problema abierto, el segundo de su lista de París. En los años siguientes la paradoja de Russell, la discusión sobre el axioma de elección y las críticas de Poincaré mostraron que la cuestión era urgente. Hilbert dio una conferencia sobre ella en Heidelberg en 1904, y después la dejó de lado durante más de una década para dedicarse al análisis y a la física matemática.

Volvió al tema hacia 1917, con una conferencia en Zúrich sobre el pensamiento axiomático, y con un nuevo colaborador, Paul Bernays, con quien trabajaría el resto de su vida en los fundamentos. El impulso decisivo fue la defección de Weyl al bando de Brouwer, en 1921. Hilbert respondió con una serie de conferencias y artículos, entre los que destacan "Nueva fundamentación de las matemáticas", de 1922, y "Sobre el infinito", una conferencia de 1925 en homenaje a Weierstrass. En ellos, en paráfrasis, Hilbert decía que el objetivo era quitar de una vez por todas las dudas sobre la seguridad de los métodos matemáticos, y que no se dejaría expulsar del paraíso que Cantor había creado.

## 2. El método formal

La primera pieza del programa es la **formalización**. Toda una teoría matemática, por ejemplo la aritmética o el análisis, se escribe en un lenguaje simbólico exacto, con un alfabeto finito, reglas que dicen qué sucesiones de símbolos son fórmulas, una lista de axiomas y unas reglas de inferencia que dicen cómo obtener fórmulas nuevas a partir de otras. Una **demostración** es una sucesión finita de fórmulas, cada una de las cuales es un axioma o se obtiene de las anteriores por una regla. Un **teorema** es la última fórmula de una demostración.

Lo esencial es que todo esto se puede comprobar sin entender lo que las fórmulas dicen. Decidir si una sucesión de símbolos es una demostración correcta es una tarea mecánica: basta revisar, línea por línea, que cada fórmula es un axioma o resulta de las anteriores por una regla. Una máquina podría hacerlo, y hoy las máquinas lo hacen. Es la idea de la clase 10 llevada al extremo: si en la geometría no importaba qué fueran los puntos, en el sistema formal no importa qué signifiquen los símbolos.

Los instrumentos para esta formalización los habían preparado otros. Frege, en 1879, había dado el primer lenguaje formal para la lógica, y Russell y Whitehead, en los *Principia Mathematica* de 1910 a 1913, habían mostrado en tres volúmenes que gran parte de las matemáticas podía escribirse en un sistema así. Lo que Hilbert añadió fue la pregunta de qué se puede demostrar sobre esos sistemas.

## 3. Lo finitario y lo ideal

La segunda pieza del programa es una concesión a Kronecker y a Brouwer. Hilbert aceptaba que hay una parte de las matemáticas cuya seguridad no se discute: la que trata con objetos finitos, que se pueden mostrar y combinar, y con procedimientos que terminan. Su ejemplo favorito eran los numerales hechos de rayas, que aquí escribiremos I, II, III. Que II más III es IIIII, o que dos cadenas de rayas son iguales, se comprueba mirando. A este tipo de razonamiento lo llamó **finitario**, y en él no hay totalidades infinitas ni tercero excluido aplicado a ellas. Es, más o menos, la matemática que Kronecker aceptaba.

Todo lo demás, las afirmaciones sobre todos los números, los números reales, los conjuntos infinitos de Cantor, es para Hilbert **matemática ideal**. Sus afirmaciones no tienen, tomadas una a una, un sentido finitario. Hilbert las comparaba con los elementos ideales de la geometría proyectiva, como los puntos del infinito donde se cortan las paralelas, o con los números imaginarios del álgebra: objetos que no corresponden a nada que se pueda mostrar, pero que se añaden porque simplifican la teoría y permiten demostrar más fácilmente resultados sobre los objetos reales.

La pregunta, entonces, es cuándo es legítimo añadir elementos ideales. La respuesta de Hilbert es la de la clase 10: cuando no llevan a contradicción. Si la matemática ideal, formalizada, es consistente, entonces cualquier afirmación finitaria que se demuestre con ella es verdadera, y el paraíso de Cantor queda justificado como un instrumento para obtener verdades finitarias. Brouwer pensaba que los elementos ideales eran ficciones sin sentido; Hilbert le concedía que no tenían sentido finitario, y sostenía que eso no importaba, siempre que fueran consistentes.

## 4. La metamatemática

La tercera pieza es la que da nombre al programa. Para demostrar que un sistema formal es consistente, hay que demostrar que ninguna demostración del sistema termina en una contradicción, por ejemplo en la fórmula 0 ≠ 0. Esto es una afirmación sobre las demostraciones, que son objetos finitos: sucesiones finitas de símbolos. Hilbert propuso estudiar las demostraciones formales como objetos matemáticos, con métodos finitarios, en una nueva disciplina que llamó **teoría de la demostración** o **metamatemática**.

La distinción entre la matemática y la metamatemática es la clave del programa. La matemática, formalizada, puede usar todo el infinito que quiera, porque sus fórmulas son solo signos. La metamatemática, que razona sobre esos signos, tiene que usar solo razonamientos finitarios, porque es la que da la garantía. Si con medios finitarios se prueba que la matemática ideal no se contradice, el círculo que Poincaré había señalado en la clase 08 queda roto: no se usa la inducción sobre todos los números para justificar la inducción sobre todos los números, sino solo un razonamiento sobre objetos finitos que cualquiera acepta.

La técnica que Hilbert y sus alumnos imaginaban era, en lo esencial, la del ejemplo de la sección siguiente: encontrar una propiedad finitaria que tengan todos los axiomas, que las reglas conserven, y que la fórmula contradictoria no tenga. Entonces ninguna demostración puede llegar a ella. Wilhelm Ackermann, en 1924, y John von Neumann, en 1927, dieron pruebas de este tipo para fragmentos de la aritmética. En 1928, en el congreso internacional de Bolonia, Hilbert habló como si la consistencia de toda la aritmética estuviera casi conseguida.

## 5. Ejemplo a mano: un juego de rayas

Considera el siguiente sistema formal, que solo usa tres signos: la raya I, el signo + y el signo =.

- **Axioma:** I+I=II
- **Regla 1:** si una fórmula de la forma A+B=C es teorema, también lo es AI+B=CI, que se obtiene añadiendo una raya al primer bloque y otra al último.
- **Regla 2:** si A+B=C es teorema, también lo es A+BI=CI.

Haz lo siguiente sin pensar en lo que significan los signos.

1. Obtén cuatro teoremas a partir del axioma, aplicando las reglas.
2. ¿Es II+II=IIII un teorema? Encuentra su demostración, como sucesión de fórmulas.
3. ¿Es I+I=III un teorema? Intenta obtenerla. ¿Puedes convencerte de que nunca la obtendrás?
4. Busca una propiedad que tenga el axioma, que las dos reglas conserven y que I+I=III no tenga. Pista: cuenta rayas.

La propiedad es que el número de rayas a la izquierda del signo = es igual al número de rayas a la derecha. El axioma la tiene: dos rayas a cada lado. Cada regla añade una raya a cada lado, así que si una fórmula la tiene, la nueva también. Por inducción sobre la longitud de las demostraciones, todos los teoremas la tienen. La fórmula I+I=III tiene dos rayas a la izquierda y tres a la derecha, así que no es un teorema. Esto es una prueba de consistencia en miniatura: si se interpreta I+I=III como la "contradicción" 1 + 1 = 3, el sistema nunca la produce. Y la prueba es finitaria en el sentido de Hilbert, porque solo habla de fórmulas, que son cadenas finitas, y de demostraciones, que son sucesiones finitas de cadenas.

## 6. Ejemplo en Python sin dependencias

El programa implementa el juego de rayas como un sistema formal: genera todos los teoremas de hasta catorce signos aplicando las reglas a partir del axioma, sin ninguna noción de número. Después define la propiedad de la sección 5, comprueba que el axioma la tiene y que las reglas la conservan en todos los teoremas generados, y prueba tres cadenas.

```python
# Un sistema formal de juguete: fórmulas hechas de rayas, sin significado para el programa
from collections import deque

AXIOMA = "I+I=II"

def reglas(f):
    """Regla 1: añadir una raya al primer sumando y al resultado. Regla 2: lo mismo con el segundo."""
    izquierda, resultado = f.split("=")
    a, b = izquierda.split("+")
    yield a + "I" + "+" + b + "=" + resultado + "I"
    yield a + "+" + b + "I" + "=" + resultado + "I"

def teoremas(hasta):
    vistos, cola = {AXIOMA}, deque([AXIOMA])
    while cola:
        f = cola.popleft()
        for g in reglas(f):
            if len(g) <= hasta and g not in vistos:
                vistos.add(g)
                cola.append(g)
    return sorted(vistos, key=lambda s: (len(s), s))

T = teoremas(14)
print(len(T), "teoremas de hasta 14 signos; los primeros:", T[:4])

# Una prueba "finitaria" de consistencia: una propiedad que tiene el axioma y que las reglas conservan
def invariante(f):
    izquierda, resultado = f.split("=")
    a, b = izquierda.split("+")
    return len(a) + len(b) == len(resultado)

print("el axioma cumple la propiedad:", invariante(AXIOMA))
print("las reglas la conservan en todos los teoremas generados:",
      all(invariante(g) for f in T for g in reglas(f)))
for cadena in ["II+I=III", "I+I=III", "II+II=IIII"]:
    print(cadena, "teorema:", cadena in T, " cumple la propiedad:", invariante(cadena))

# Salida:
# 15 teoremas de hasta 14 signos; los primeros: ['I+I=II', 'I+II=III', 'II+I=III', 'I+III=IIII']
# el axioma cumple la propiedad: True
# las reglas la conservan en todos los teoremas generados: True
# II+I=III teorema: True  cumple la propiedad: True
# I+I=III teorema: False  cumple la propiedad: False
# II+II=IIII teorema: True  cumple la propiedad: True
```

El programa genera quince teoremas de hasta catorce signos, y todos cumplen la propiedad. La cadena II+I=III es un teorema y la cumple; la cadena I+I=III no es un teorema y no la cumple. Hay que notar lo que el programa hace y lo que no. Comprobar que las reglas conservan la propiedad en los teoremas generados es una verificación, en el sentido de Poincaré, y no una demostración. La demostración es el argumento de la sección 5, que vale para todas las fórmulas porque cada regla añade exactamente una raya a cada lado. Ese argumento es una inducción, pero una inducción sobre objetos finitos que se pueden mostrar, como las demostraciones, y Hilbert la consideraba finitaria.

## 7. Por qué importa para programar

El programa de Hilbert es, probablemente, el proyecto filosófico que más ha influido en la informática.

**Verificar demostraciones es un cálculo.** La idea central del método formal, que comprobar una demostración es una tarea mecánica, es la base de los asistentes de demostración como Lean, Coq, Isabelle o Agda. Un matemático escribe una demostración en un lenguaje formal, y un programa pequeño, llamado el núcleo, comprueba cada paso. En 2005 se verificó así el teorema de los cuatro colores, y en 2014 la demostración de la conjetura de Kepler sobre el empaquetamiento de esferas, en un proyecto dirigido por Thomas Hales.

**Invariantes.** La técnica de la sección 5, encontrar una propiedad que tienen los axiomas y que las reglas conservan, es exactamente la que se usa para probar que un programa nunca llega a un estado malo. Los estados iniciales son los axiomas, las instrucciones del programa son las reglas, y el estado malo, por ejemplo un índice fuera de los límites de una lista, es la contradicción. Herramientas como los verificadores de modelos y los analizadores estáticos buscan invariantes así de manera automática.

**Sistemas de tipos.** Un sistema de tipos es un sistema formal en el sentido de Hilbert, y el teorema de que "los programas bien tipados no fallan", que se demuestra para muchos lenguajes, es una prueba de consistencia: una propiedad que tienen las expresiones iniciales y que la ejecución conserva. Robin Milner resumió esta idea en 1978, en un artículo sobre el lenguaje ML, con una frase que se hizo famosa, aquí en paráfrasis: los programas bien tipados no pueden equivocarse.

**Los límites.** Los resultados de la sección 10, los teoremas de Gödel y el de Turing, se traducen en límites prácticos. No hay un programa que decida si cualquier programa termina, ni un verificador que pruebe automáticamente toda propiedad verdadera de los programas. Por eso los verificadores reales trabajan con propiedades restringidas o piden ayuda humana.

## 8. Lectura: Leibniz, el sueño del cálculo universal

**Contexto.** Gottfried Wilhelm Leibniz (1646–1716) fue filósofo, matemático, jurista y diplomático, y es uno de los dos inventores del cálculo infinitesimal. Desde su juventud persiguió un proyecto que nunca terminó: una "característica universal", un sistema de signos en el que los conceptos se descompusieran en sus elementos simples, como los números en sus factores primos, y en el que razonar fuera calcular. Lo menciona en su *Disertación sobre el arte combinatoria* de 1666 y en muchos escritos posteriores, la mayoría inéditos durante su vida. El pasaje traducido es de uno de esos escritos, sin título ni fecha, en latín, que Carl Immanuel Gerhardt publicó en 1890 en el séptimo volumen de su edición de los escritos filosóficos de Leibniz, entre los trabajos preparatorios de la característica general. "Paralogismo" es un razonamiento falso; "solecismo" y "barbarismo" son, en la gramática, errores de construcción y de forma de las palabras; los "computistas" son los calculadores de oficio, y los "ábacos", las tablas o tableros de cálculo.

> […] si se diera o bien una lengua exacta (como la que algunos llaman adámica), o al menos un género de escritura verdaderamente filosófica, por la cual las nociones se redujeran a cierto alfabeto de los pensamientos humanos, todo lo que se puede alcanzar a partir de los datos por la razón podría encontrarse por un cierto género de cálculo, del mismo modo que se resuelven los problemas aritméticos o geométricos. […] Tuve alguna sospecha de una cosa tan grande siendo casi todavía un niño, y la inserté de paso, como pude, en un librito que publiqué de adolescente sobre el arte combinatoria. […]
>
> Me sirvo de dos principios en las demostraciones, de los cuales uno es que es falso lo que implica contradicción; el otro, que de toda verdad (que no sea inmediata o idéntica) se puede dar razón, es decir, que la noción del predicado está siempre contenida, expresa o implícitamente, en la noción de su sujeto, y que esto vale tanto en las denominaciones extrínsecas como en las intrínsecas, tanto en las verdades contingentes como en las necesarias.
>
> La diferencia entre las verdades necesarias y las contingentes es en verdad la misma que entre los números conmensurables y los inconmensurables. Pues así como en los números conmensurables la resolución puede llegar a una medida común, así en las verdades necesarias tiene lugar la demostración, es decir, la reducción a verdades idénticas. Pero así como en las razones sordas la resolución procede al infinito, y uno se acerca de algún modo a una medida común, y se obtiene cierta serie, pero interminable, así, por un proceso semejante, las verdades contingentes necesitan de un análisis infinito, que solo Dios puede recorrer. […]
>
> Pero, para volver a la expresión de los pensamientos por caracteres, pienso así: nunca se terminarán las controversias ni se impondrá silencio a las sectas si no nos llevamos de los razonamientos complicados a cálculos simples, de los vocablos de significado vago e incierto a caracteres determinados. Es decir, hay que conseguir que todo paralogismo no sea otra cosa que un error de cálculo, y que el sofisma, expresado en este nuevo género de escritura, no sea en realidad otra cosa que un solecismo o un barbarismo, fácil de refutar por las leyes mismas de esta gramática filosófica. Hecho esto, cuando surjan controversias, no habrá más necesidad de disputa entre dos filósofos que entre dos computistas. Bastará, en efecto, tomar la pluma en la mano, sentarse ante los ábacos y decirse uno al otro (llamando, si se quiere, a un amigo): calculemos.
>
> Pero, para que nadie piense que pregono o espero cosas imposibles, hay que saber que con este arte solo se puede obtener (aplicando el estudio conveniente) lo que, con cualquier ingenio, se pueda sacar de los datos, es decir, lo que está determinado por los datos, exactamente como en los problemas de la geometría. Lo que es verdaderamente de hecho y depende de la fortuna o del azar, es evidente que no pertenece en esa medida al arte de inventar. […] Así, cuando lo buscado no está determinado por los datos o no se puede expresar, con este análisis lograremos una de dos cosas: o nos acercaremos a ello al infinito, o, cuando haya que actuar por conjeturas, determinaremos al menos con una razón demostrativa el grado mismo de probabilidad que se puede tener a partir de los datos.
>
> — Gottfried Wilhelm Leibniz, escrito sin título sobre la característica universal, en C. I. Gerhardt (ed.), *Die philosophischen Schriften von Gottfried Wilhelm Leibniz*, vol. VII, Berlín, 1890, pp. 198–201 (traducción propia desde el latín)

**Preguntas guía.**

1. ¿Qué es el "alfabeto de los pensamientos humanos" que Leibniz imagina? ¿Con qué lo compara?
2. Leibniz enuncia dos principios: el de contradicción y el de razón. ¿Qué dice cada uno? ¿Cuál de los dos tiene que ver con la consistencia en el sentido de Hilbert?
3. ¿Por qué compara Leibniz la diferencia entre verdades necesarias y contingentes con la que hay entre números conmensurables e inconmensurables? ¿Qué papel tiene ahí el infinito?
4. ¿Qué quiere decir que todo error de razonamiento sería un "error de cálculo"? ¿Qué haría falta para que eso fuera posible?
5. ¿Qué limita Leibniz al final del pasaje? Compara esa limitación con los resultados de Gödel y de Turing de la sección 10.

**Comentario.** El pasaje es uno de los textos fundadores de la lógica simbólica y, en un sentido muy literal, de la informática. Leibniz imagina tres cosas que tardarían más de dos siglos en realizarse: un lenguaje en el que los conceptos se escriben con signos que muestran su composición; un cálculo que opera con esos signos de manera mecánica; y la idea de que razonar correctamente es aplicar ese cálculo sin error. La comparación con la aritmética no es casual. En la aritmética, quien suma mal se equivoca, y cualquiera puede comprobarlo rehaciendo la cuenta. Leibniz quería lo mismo para la filosofía, el derecho o la teología: que las disputas se resolvieran como se resuelve una disputa sobre una suma.

Los dos principios del segundo párrafo son la base de la filosofía de Leibniz, y anticipan dos ideas de este módulo. El principio de contradicción, que es falso lo que implica contradicción, es el que Hilbert convirtió en criterio de existencia: lo que no implica contradicción es posible. El principio de razón, en la forma especial que le da Leibniz, dice que en toda verdad el predicado está contenido en el sujeto. Esto significaría que toda verdad, en principio, se puede demostrar analizando sus conceptos. Para las verdades necesarias, como las de la aritmética, el análisis termina; para las contingentes, como que César cruzó el Rubicón, el análisis es infinito y solo Dios lo completa.

La comparación con los números inconmensurables es notable. Así como el algoritmo de Euclides aplicado a dos números enteros termina, y aplicado a la diagonal y el lado de un cuadrado no termina nunca, el análisis de una verdad necesaria termina y el de una contingente no. Leibniz tiene aquí una idea muy cercana a la de un procedimiento que puede no terminar, y a la diferencia entre lo decidible y lo que no lo es, que la clase 09 vio en Kronecker y que Turing haría precisa en 1936. El infinito aparece, como en Aristóteles, como un proceso que no se completa, y su lugar es Dios, no el matemático.

El último párrafo es una advertencia que suele olvidarse cuando se cita el "calculemos". Leibniz no pretende que su arte responda todas las preguntas. Solo responde lo que está determinado por los datos, como en un problema de geometría. Lo que depende de hechos que no conocemos queda fuera, y en ese terreno el arte solo puede aproximarse al infinito o calcular grados de probabilidad. Leibniz, que contribuyó también a los comienzos de la teoría de la probabilidad, veía en ella la parte del cálculo universal que se ocupa de lo incierto. Lo que no podía saber es que, incluso dentro de lo que está "determinado por los datos", el sueño tiene un límite. Ese límite es el tema de la sección 10.

## 9. El problema de la decisión

El programa de Hilbert tenía dos preguntas, y la segunda es la de Leibniz. La primera es la de la **consistencia**: ¿se puede demostrar que el sistema formal de la aritmética, o del análisis, no lleva a una contradicción? La segunda es la de la **decisión**: ¿hay un procedimiento mecánico que, dada cualquier fórmula, decida en un número finito de pasos si es un teorema? Hilbert y Ackermann la plantearon con precisión en su libro de lógica de 1928, para la lógica de primer orden, y la llamaron el "Entscheidungsproblem", el problema de la decisión. Si la respuesta fuera afirmativa, el "calculemos" de Leibniz se habría realizado para toda la matemática que se puede formalizar en esa lógica.

Para algunas partes de la lógica, la respuesta es afirmativa. La lógica de enunciados, la que trata solo con "y", "o", "no" y "si…, entonces", es decidible: para saber si una fórmula es una tautología, basta probar todas las combinaciones de verdadero y falso para sus letras, que son un número finito. El programa siguiente hace esto, y también prueba un esquema que Leibniz propuso en 1679, en unos escritos que Louis Couturat publicó en 1903: asignar a cada concepto simple un número primo y a cada concepto compuesto el producto de los números de sus componentes, de modo que "todo A es B" sea verdadero exactamente cuando el número de B divide al de A.

```python
# Leibniz, 1679: conceptos como números, y la verdad de "todo A es B" como un cálculo
from itertools import product

primos = {"animal": 2, "racional": 3, "con alas": 5, "con plumas": 7}
def numero(*notas):
    n = 1
    for nota in notas:
        n *= primos[nota]
    return n

hombre = numero("animal", "racional")                 # 6
ave = numero("animal", "con alas", "con plumas")      # 70
print("hombre =", hombre, " ave =", ave)
print("todo hombre es animal:", hombre % primos["animal"] == 0)
print("todo hombre es racional:", hombre % primos["racional"] == 0)
print("toda ave es racional:", ave % primos["racional"] == 0)

# Calculemus: decidir con una tabla si una fórmula de la lógica de enunciados es una tautología
def tautologia(formula, letras):
    return all(formula(**dict(zip(letras, valores)))
               for valores in product([False, True], repeat=len(letras)))

def si(a, b):
    return (not a) or b

casos = {
    "p o no p": (lambda p: p or not p, "p"),
    "(p -> q) -> (no q -> no p)": (lambda p, q: si(si(p, q), si(not q, not p)), "pq"),
    "((p -> q) y (q -> r)) -> (p -> r)": (lambda p, q, r: si(si(p, q) and si(q, r), si(p, r)), "pqr"),
    "(p -> q) -> (q -> p)": (lambda p, q: si(si(p, q), si(q, p)), "pq"),
}
for nombre, (f, letras) in casos.items():
    filas = 2 ** len(letras)
    print(f"{nombre}: {'tautología' if tautologia(f, letras) else 'no es tautología'} ({filas} filas)")

# Salida:
# hombre = 6  ave = 70
# todo hombre es animal: True
# todo hombre es racional: True
# toda ave es racional: False
# p o no p: tautología (2 filas)
# (p -> q) -> (no q -> no p): tautología (4 filas)
# ((p -> q) y (q -> r)) -> (p -> r): tautología (8 filas)
# (p -> q) -> (q -> p): no es tautología (4 filas)
```

El cálculo de Leibniz funciona en estos casos: el número del hombre, 6, es divisible por 2 y por 3, los números de animal y de racional; el del ave, 70, no es divisible por 3, así que no toda ave es racional. Leibniz pronto vio que el esquema tenía problemas con las proposiciones negativas y particulares, como "algún A no es B", y lo modificó usando pares de números, sin llegar a un sistema satisfactorio. La tabla de verdad, en cambio, decide sin problema las cuatro fórmulas: tres son tautologías y la cuarta, que confunde una implicación con su conversa, no lo es. Pero el número de filas se duplica con cada letra nueva, así que una fórmula con trescientas letras exigiría más filas que átomos hay en el universo observable. La lógica de enunciados es decidible en principio, y la pregunta de si se puede decidir de manera eficiente es el problema P frente a NP, uno de los grandes problemas abiertos de la informática.

## 10. Gödel y Turing

En septiembre de 1930, en un congreso en Königsberg, un lógico de veinticuatro años, Kurt Gödel, anunció en una discusión un resultado que publicaría en 1931. Al día siguiente, en la misma ciudad, Hilbert dio un discurso, que se transmitió por radio, en el que rechazaba la idea de que hubiera problemas matemáticos insolubles y terminaba con una frase que hoy está en su tumba en Gotinga, en paráfrasis: debemos saber, y sabremos. Hilbert no estaba en la discusión donde habló Gödel, y la coincidencia es una de las más famosas de la historia de las ideas.

El resultado de Gödel tiene dos partes, que se conocen como los **teoremas de incompletitud**. En palabras, y sin la precisión técnica que exigen:

**Primer teorema.** Todo sistema formal consistente, cuyos axiomas se puedan reconocer mecánicamente y que contenga una cantidad suficiente de aritmética, es **incompleto**: hay una afirmación sobre los números naturales, formulada en su lenguaje, que el sistema no puede demostrar ni refutar. Y esa afirmación, si el sistema es consistente, es verdadera.

**Segundo teorema.** Un sistema así no puede demostrar su propia consistencia. Si la aritmética formal es consistente, la afirmación "la aritmética formal es consistente", escrita en su propio lenguaje, no es un teorema de ella.

La idea de la demostración usa dos ingredientes que el curso ya conoce. El primero es la codificación: Gödel asignó a cada fórmula y a cada demostración un número, de modo que las afirmaciones sobre fórmulas se vuelven afirmaciones sobre números, como Kronecker convertía las fracciones en enteros. El segundo es la diagonal de Cantor, de la clase 05, y la autorreferencia de las paradojas, de la clase 08: Gödel construyó una fórmula que, a través de la codificación, afirma de sí misma que no es demostrable. Si fuera demostrable, el sistema demostraría algo falso; así que, si el sistema solo demuestra verdades, no es demostrable, y entonces es verdadera.

El segundo teorema golpea el corazón del programa. Hilbert quería probar la consistencia de la matemática ideal con medios finitarios, que son una parte muy pequeña de la aritmética. Si ni siquiera la aritmética completa puede demostrar su propia consistencia, mucho menos podrá hacerlo una parte de ella. El objetivo, tal como Hilbert lo había formulado, es inalcanzable. Es la versión exacta de la objeción que Poincaré había hecho en 1906 en la clase 08: probar la consistencia de la aritmética exige más que la aritmética.

El problema de la decisión cayó cinco años después. En 1936 Alonzo Church, en Princeton, y Alan Turing, en Cambridge, demostraron por separado que no hay un procedimiento mecánico que decida, para cualquier fórmula de la lógica de primer orden, si es un teorema. Para hacerlo, Turing tuvo que definir con precisión qué es un "procedimiento mecánico", y lo hizo describiendo una máquina imaginaria que lee y escribe símbolos en una cinta. Es la **máquina de Turing**, el modelo teórico de la computadora. El "calculemos" de Leibniz quedó así limitado: se puede comprobar mecánicamente una demostración, pero no se puede encontrar mecánicamente, en general, si existe.

## 11. Lo que quedó del programa

Los teoremas de Gödel no destruyeron el programa de Hilbert; lo transformaron. Bernays, el colaborador de Hilbert, siguió trabajando, y en los dos volúmenes de *Fundamentos de las matemáticas*, publicados con el nombre de los dos en 1934 y 1939, la teoría de la demostración se convirtió en una rama de la lógica.

El paso decisivo lo dio Gerhard Gentzen, que se doctoró en Gotinga y fue asistente de Hilbert, que en 1936 publicó una prueba de la consistencia de la aritmética. La prueba no contradice a Gödel, porque usa un principio que la aritmética misma no puede demostrar: una forma de inducción sobre una sucesión bien ordenada de ordinales infinitos más larga que la de los números naturales, que se llama ε₀, épsilon cero. La pregunta de si ese principio es finitario, y en qué sentido, se sigue discutiendo. Pero la prueba de Gentzen inauguró un programa que todavía está activo: medir la "fuerza" de cada teoría por el ordinal que hace falta para probar su consistencia.

La otra herencia es la **matemática inversa**, que la clase 08 mencionó, y que muestra que gran parte de la matemática ordinaria se puede hacer en sistemas débiles cuya consistencia se reduce a la aritmética finitaria. El programa de Hilbert se cumple, así, para porciones grandes de las matemáticas, aunque no para todas. Y la tercera herencia, la más visible, es la informática: los asistentes de demostración, la verificación de programas y la teoría de la computación nacieron directamente de las preguntas de Hilbert y de las respuestas de Gödel, Church y Turing.

## 12. Balance del módulo 03

El módulo 03 empezó en el Berlín de 1887, con Kronecker exigiendo que todo se redujera a los números enteros y a procedimientos que terminan. Siguió con Hilbert, que en 1899 convirtió los axiomas en definiciones implícitas y la consistencia en criterio de existencia, y con la crítica de Frege, que pedía saber de qué se habla antes de preguntar si lo que se dice se contradice. Pasó por Brouwer, que llevó la exigencia de Kronecker hasta negar el tercero excluido para el infinito y fundó una lógica nueva. Y terminó con el programa de Hilbert, que quería salvar todo el infinito de Cantor con una garantía finitaria, y con los teoremas de Gödel, que mostraron que esa garantía no existe tal como Hilbert la pensaba.

Ninguna de las tres escuelas de los fundamentos, el logicismo, el formalismo y el intuicionismo, ganó. Cada una se quedó con una parte de la verdad. El logicismo mostró que gran parte de las matemáticas se puede escribir en un lenguaje lógico, aunque los axiomas necesarios no sean puramente lógicos. El formalismo mostró que las teorías matemáticas se pueden estudiar como objetos, y que su consistencia es una pregunta matemática con respuestas sorprendentes. El intuicionismo mostró que hay una matemática constructiva, con su propia lógica, que resulta ser la lógica de la computación. El módulo 04 sigue la historia por el camino que abrieron Gödel y Turing: los límites de la demostración y la relación entre las matemáticas y las máquinas.

## 13. Ejercicios

1. Explica con tus palabras los tres componentes del programa de Hilbert: la formalización, la distinción entre lo finitario y lo ideal, y la metamatemática.
2. ¿Por qué Hilbert comparaba las afirmaciones sobre el infinito con los puntos del infinito de la geometría proyectiva o con los números imaginarios?
3. En el juego de rayas de la sección 5, escribe la demostración de II+III=IIIII como sucesión de fórmulas, indicando la regla que usas en cada paso.
4. Añade al juego de rayas la regla "si A+B=C es teorema, también lo es B+A=C". ¿Sigue valiendo la prueba de consistencia? ¿Por qué?
5. Ahora añade la regla "si A+B=C es teorema, también lo es A+B=CI". ¿Qué pasa con la prueba de consistencia? ¿Se obtiene alguna "contradicción"?
6. Con los números característicos de Leibniz, asigna 2 a "animal", 3 a "racional" y 5 a "mortal". ¿Qué número le corresponde a "hombre" si el hombre es animal racional mortal? ¿Cómo se comprueba que todo hombre es mortal?
7. Decide con una tabla de verdad si "(p y q) -> p" es una tautología. ¿Cuántas filas necesitas?
8. Explica en tus palabras qué dice el primer teorema de incompletitud de Gödel. ¿Dice que hay verdades matemáticas que nunca se podrán demostrar?
9. ¿Por qué el segundo teorema de Gödel afecta al programa de Hilbert más que el primero?
10. Leibniz dice que su arte solo puede obtener "lo que está determinado por los datos". ¿Es esto compatible con el teorema de Church y Turing? Explica.

## 14. Respuestas razonadas

1. La formalización consiste en escribir una teoría como un sistema de símbolos con axiomas y reglas exactas, de modo que comprobar una demostración sea mecánico. La distinción entre lo finitario y lo ideal separa la matemática segura, la que trata con objetos finitos y procedimientos que terminan, de la que usa totalidades infinitas. La metamatemática es el estudio de los sistemas formales con medios finitarios, cuyo objetivo era probar que la matemática ideal no lleva a contradicciones.
2. Porque en los tres casos se añaden objetos que no corresponden a nada que se pueda mostrar directamente, pero que simplifican la teoría y permiten demostrar resultados sobre los objetos ordinarios. Para Hilbert, lo que justifica añadirlos no es que existan independientemente, sino que su adición no produce contradicciones.
3. Una demostración: I+I=II (axioma); I+II=III (regla 2); I+III=IIII (regla 2); II+III=IIIII (regla 1). Hay otras, porque el orden en que se aplican las reglas puede cambiar.
4. Sí. La nueva regla cambia de lugar los dos bloques de la izquierda sin cambiar el número de rayas a cada lado, así que conserva la propiedad. La prueba de consistencia sigue valiendo: todos los teoremas tienen tantas rayas a la izquierda como a la derecha.
5. La nueva regla añade una raya solo a la derecha, así que no conserva la propiedad. De hecho, del axioma I+I=II se obtiene I+I=III, que es la "contradicción" de la sección 5. El sistema deja de ser consistente en ese sentido, y la prueba ya no se puede hacer.
6. Hombre es 2 por 3 por 5, es decir, 30. Todo hombre es mortal porque 30 es divisible por 5, el número de mortal. El cálculo reduce la verdad de la proposición a una división.
7. Con dos letras hacen falta cuatro filas. En todas ellas, si "p y q" es verdadera, p también lo es, así que la implicación es verdadera en las cuatro: es una tautología.
8. Dice que en todo sistema formal consistente, con axiomas reconocibles mecánicamente y con suficiente aritmética, hay afirmaciones sobre los números que el sistema no puede demostrar ni refutar. No dice que haya verdades que nunca se podrán demostrar de ninguna manera: una afirmación indemostrable en un sistema puede demostrarse en otro más fuerte, aunque ese otro tendrá, a su vez, sus propias afirmaciones indemostrables.
9. Porque el objetivo central del programa era probar la consistencia de la matemática con medios finitarios, que son una parte de la aritmética. El segundo teorema dice que ni siquiera la aritmética completa puede probar su propia consistencia, así que tampoco una parte de ella. El primer teorema, en cambio, afecta a la idea de que un sistema formal capture toda la verdad matemática, que era una aspiración de Hilbert, pero no el núcleo del programa de consistencia.
10. En un sentido, el teorema de Church y Turing es más fuerte que la limitación de Leibniz. Leibniz excluía de su arte lo que depende de hechos que no conocemos. El teorema dice que, incluso cuando la respuesta está determinada por los datos, porque la fórmula es o no es un teorema de la lógica, no hay un procedimiento mecánico general para encontrarla. Leibniz no podía prever esta limitación, que solo aparece cuando se define con precisión qué es un procedimiento mecánico.

## 15. Conexión con la investigación

La **teoría de la demostración** es hoy una rama central de la lógica. El análisis ordinal que inició Gentzen ha calculado los ordinales de teorías cada vez más fuertes, y el programa de Hilbert relativizado, que pregunta qué partes de las matemáticas se pueden justificar con qué medios, es el marco de la matemática inversa de Friedman y Simpson. Una pregunta abierta es si los grandes teoremas de la matemática actual, como el último teorema de Fermat, se pueden demostrar en sistemas débiles; hay indicios de que sí, pero no una demostración completa.

En **informática**, el proyecto de Leibniz y de Hilbert se ha convertido en una industria. Las demostraciones formales de teoremas matemáticos, como la del teorema de los cuatro colores en Coq o la conjetura de Kepler en HOL Light e Isabelle, se combinan con la verificación de programas críticos, como el compilador CompCert o el núcleo del sistema operativo seL4. La biblioteca matemática de Lean, llamada Mathlib, reúne cientos de miles de teoremas formalizados por una comunidad internacional, y en los últimos años se ha empezado a usar inteligencia artificial para buscar demostraciones formales, una forma nueva del "calculemos" con la misma limitación que señalaron Gödel y Turing: el verificador puede comprobar una demostración, pero ningún programa puede garantizar que la encontrará.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Leibniz, *Die philosophischen Schriften*, vol. VII, ed. Gerhardt (1890), en Internet Archive](https://archive.org/details/diephilosophisc00gerhgoog) — el pasaje está en las páginas 198 a 201 (latín, con introducción en alemán).

**Gratuitos**

- [Zach, "Hilbert's Program", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/hilbert-program/) — el programa, sus objetivos y lo que quedó de él (inglés).
- [Raatikainen, "Gödel's Incompleteness Theorems", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/goedel-incompleteness/) — los teoremas explicados con cuidado y sus malas interpretaciones (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — el capítulo sobre el formalismo trata el programa de Hilbert y los teoremas de Gödel (inglés).
