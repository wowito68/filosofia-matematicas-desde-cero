---
title: "04 · Mill y la aritmética de los guijarros"
layout: default
nav_order: 4
permalink: /objetos/mill-y-la-experiencia/
parent: "01 · ¿De qué hablan las matemáticas?"
---
# 04 · Mill y la aritmética de los guijarros: las matemáticas como ciencia de la experiencia

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** las clases 01, 02 y 03 de este módulo. La clase 03, sobre Kant, es indispensable, porque Mill escribe contra la idea de lo sintético a priori.

**Herramientas:** diez piedritas, monedas o frijoles; papel y lápiz; Python recomendado.

## Cómo leer esta clase

Las tres clases anteriores coincidían en algo: la certeza de las matemáticas no puede venir de la experiencia. Platón la buscó en un mundo aparte, Aristóteles en la abstracción, Kant en las formas de nuestra sensibilidad. John Stuart Mill es el filósofo que se atrevió a negar ese punto de partida. Para él no hay conocimiento a priori del mundo: las verdades matemáticas son generalizaciones de la experiencia, las más confirmadas de todas, pero de la misma clase que "el fuego quema". Su certeza especial es una ilusión, o casi.

La posición de Mill es la más fácil de rechazar a primera vista y la más difícil de refutar bien. Esta clase la presenta con la seriedad que merece. Las secciones 1 a 7 exponen el empirismo de Mill, su tratamiento de los axiomas de la geometría y su teoría de los números como maneras de juntar y separar objetos. Haz con piedritas el ejercicio de la sección 5 antes de correr el código. La sección 8 es la lectura, dos pasajes del *Sistema de lógica* traducidos del inglés. Las secciones 9 a 12 presentan las objeciones de Frege, la defensa moderna del empirismo y un balance de las cuatro respuestas del módulo.

## Qué aprenderás

- Exponer la tesis de Mill de que los axiomas de la geometría y las verdades de la aritmética son inducciones de la experiencia.
- Reconstruir la respuesta de Mill a la objeción de que las verdades geométricas se ven "con solo pensarlas".
- Explicar la teoría de los guijarros: por qué "dos y uno son tres" no es, según Mill, una simple definición de palabras.
- Identificar el "elemento hipotético" de la aritmética, el supuesto de que todas las unidades son iguales, y reconocerlo en la aritmética de punto flotante.
- Distinguir con programas entre evidencia inductiva y demostración, con los casos de Euler y de Fermat.
- Exponer las objeciones de Frege contra Mill y la defensa que hacen del empirismo autores del siglo XX.
- Comparar las cuatro respuestas clásicas del módulo.

## 1. Mill y su siglo

John Stuart Mill (1806–1873) es uno de los casos más extremos de educación precoz de la historia. Su padre, el filósofo James Mill, lo educó en casa: según su autobiografía, empezó a estudiar griego a los tres años y a los doce leía lógica aristotélica. A los veinte tuvo una crisis nerviosa que lo llevó a buscar en la poesía lo que la educación analítica no le había dado. Trabajó toda su vida en la Compañía de las Indias Orientales, fue diputado en el Parlamento británico, defendió el voto de las mujeres cuando casi nadie lo hacía y escribió algunos de los libros más leídos del siglo XIX: *Sobre la libertad*, *El utilitarismo*, *La sujeción de las mujeres*. Murió en Aviñón, en Francia.

Su obra filosófica más ambiciosa es *Un sistema de lógica, raciocinativa e inductiva*, de 1843, que tuvo ocho ediciones en vida del autor. Su "lógica" no es la lógica formal de hoy, sino una teoría general de la prueba: cómo sabemos lo que sabemos y cómo deberíamos razonar en las ciencias. El libro es famoso por los "métodos de Mill" para descubrir causas, que todavía se enseñan en metodología de la investigación. Pero sus capítulos sobre las matemáticas son los que más discusión han producido en filosofía.

Mill escribe contra dos adversarios. El primero es la tradición de Kant, representada en Inglaterra por William Whewell, autor de una *Historia de las ciencias inductivas* (1837) y una *Filosofía de las ciencias inductivas* (1840). Whewell sostenía que los axiomas de la geometría son verdades necesarias que la mente reconoce por su propia constitución. El segundo adversario es el nominalismo, la teoría de que las verdades aritméticas son solo convenciones verbales, definiciones de palabras. Mill rechaza las dos: los axiomas no son a priori, y la aritmética no es un juego de palabras. Es conocimiento del mundo, y se obtiene como todo conocimiento del mundo: observando.

## 2. El empirismo radical

La tesis general de Mill es que todo conocimiento que va más allá de nuestras sensaciones inmediatas es inferencia, y toda inferencia es, en el fondo, inducción: pasar de casos observados a casos no observados. Incluso la deducción, el silogismo, es para Mill una inducción disfrazada. Cuando razono "todos los hombres son mortales, Sócrates es hombre, luego Sócrates es mortal", no estoy deduciendo nada que no estuviera ya en la premisa general; esa premisa resume muchas observaciones de hombres que murieron, y lo que hago de verdad es inferir de esos casos al caso de Sócrates.

Aplicado a las matemáticas, esto da una tesis muy fuerte. Las ciencias llamadas deductivas, como la geometría y la aritmética, se distinguen de las demás solo en que sus principios son más generales y están mejor confirmados. Pero sus principios son inducciones, y su evidencia es la de la experiencia. La necesidad que les atribuimos tiene dos fuentes, y ninguna es la que Kant pensaba.

La primera fuente es la **confirmación abrumadora**. Que dos rectas que se cortan no vuelven a encontrarse lo confirmamos, dice Mill, en casi cada instante de nuestra vida, desde que somos niños, sin ninguna excepción. No es raro que creamos en ello con más fuerza que en cualquier otra cosa, ni que hayamos olvidado cómo lo aprendimos.

La segunda fuente es el **carácter hipotético** de las definiciones. En el mundo no hay líneas sin anchura ni círculos perfectos. Las definiciones de la geometría describen objetos que no existen exactamente, aproximaciones a las cosas reales que dejan fuera sus imperfecciones. Las conclusiones de la geometría son necesarias solo en el sentido de que se siguen necesariamente de esos supuestos. Pero esa necesidad es la de cualquier razonamiento bien hecho, "si esto, entonces aquello", y no dice nada sobre si los supuestos son verdaderos.

## 3. Los axiomas de la geometría

El ejemplo favorito de Mill es el axioma "dos rectas no pueden encerrar un espacio", que equivale a decir que dos rectas que se cortan en un punto no vuelven a cortarse. Es uno de los pocos principios de Euclides que, según Mill, no se puede demostrar a partir de definiciones. Mill dice simplemente que es una inducción a partir de la evidencia de los sentidos.

Los defensores de lo a priori tienen dos objeciones fuertes, y Mill las presenta con honestidad.

**Primera objeción: lo vemos verdadero con solo pensarlo.** Para saber que una piedra se hunde en el agua tenemos que verlo; nadie llegaría a esa conclusión pensando en piedras. En cambio, para saber que dos rectas no encierran un espacio basta imaginar dos rectas. La intuición es un "mirar imaginario", y la experiencia es un mirar real. Si lo vemos imaginando, la fuente no puede ser la experiencia.

**Segunda objeción: la experiencia no alcanza.** El axioma dice que las rectas no se vuelven a encontrar nunca, aunque se prolonguen al infinito. Pero nadie puede seguir dos rectas hasta el infinito. Por lo que nuestros sentidos saben, podrían empezar a acercarse justo después del punto más lejano que hemos observado.

La respuesta de Mill es la parte más ingeniosa de su teoría. Las formas geométricas tienen una propiedad especial: se pueden pintar en la imaginación con la misma nitidez que en la realidad. Una figura imaginada se parece a una figura real tanto como una dibujada en papel. Por eso podemos experimentar con figuras imaginadas igual que con figuras reales: es un experimento hecho sobre un modelo. Pero, y aquí está el punto, confiamos en ese modelo porque hemos aprendido por experiencia que las figuras imaginadas se comportan como las reales. Mill compara la situación con un daguerrotipo, la fotografía de su época: podemos describir un animal que nunca vimos a partir de su fotografía, pero solo porque sabemos por experiencia que las fotografías se parecen a lo que fotografían.

La respuesta a la segunda objeción sale de lo mismo. No necesitamos seguir las rectas al infinito: imaginamos dos rectas que se cortan y vemos que, a partir del cruce, se separan cada vez más. Esa imagen nos basta porque ya confiamos, por experiencia, en que las imágenes representan bien lo real.

## 4. La aritmética: los guijarros

Mill reconoce que la aritmética es el caso más difícil para su teoría. Es aún más difícil creer que "dos y uno son tres" es una verdad de experiencia que creerlo de los axiomas de la geometría.

Su teoría tiene tres ideas centrales.

**Todos los números son números de algo.** No hay números en abstracto. "Diez" significa diez cuerpos, diez sonidos, diez latidos del pulso. Pero los números pueden ser números de cualquier cosa, y por eso las verdades de la aritmética valen para todas las cosas: que la mitad de cuatro es dos vale para cuatro horas, cuatro millas o cuatro libras. Esta generalidad extrema explica por qué el álgebra se puede hacer con letras sin pensar en nada concreto: las letras representan cosas en general, y cualquier cosa sirve como representante.

**Los números nombran maneras de formar colecciones.** Llamar "tres" a una colección de guijarros dice que para formarla hay que juntar un guijarro, otro y otro, o un guijarro con una colección de dos. Cuanto mayor es el número, más maneras hay de formarlo juntando colecciones más pequeñas o separando colecciones más grandes. En otro lugar del *Sistema de lógica* Mill lleva la idea muy lejos: decir que el cubo de 12 es 1728 es afirmar que, si juntamos guijarros en montones de doce, juntamos esos montones de doce en doce y hacemos doce de estos montones mayores, el resultado es una colección del tipo que llamamos 1728.

**"Dos y uno son tres" no es una definición de palabras.** Los nominalistas decían que esta proposición solo define la palabra "tres". Mill responde que "dos guijarros y un guijarro" y "tres guijarros" nombran los mismos objetos, pero en dos estados distintos: separados en dos montones o juntos en uno. Que los mismos guijarros, al moverse, produzcan una u otra impresión en nuestros sentidos es un hecho físico que hemos aprendido por experiencia. Se le puede llamar definición, pero en el sentido en que se definen las figuras geométricas: afirmando, junto con el significado de la palabra, que existen colecciones que se comportan así.

A esto Mill agrega su observación más original. Toda la aritmética depende de un supuesto: que 1 = 1, es decir, que todas las unidades son iguales. Cuando contamos personas para un censo, el supuesto se cumple, porque solo importa cuántas son. Pero cuando de la igualdad de número inferimos otra igualdad, de peso, de longitud, de fuerza, el supuesto deja de ser exacto: ninguna libra real pesa exactamente lo mismo que otra. La certeza perfecta de las matemáticas, concluye Mill, solo pertenece al número puro, y desaparece en cuanto los números se usan como medida de cantidades reales.

## 5. Ejemplo a mano

Toma diez piedritas. Ponlas en un solo montón y luego sepáralas en dos de todas las maneras posibles: una y nueve, dos y ocho, y así hasta nueve y una. Cuenta las maneras: son nueve. Mill dice que la enseñanza de la aritmética a los niños se basa en exactamente este ejercicio: mostrar a los ojos y a los dedos que diez bolas, separadas y reacomodadas, exhiben todas las sumas que dan diez.

Ahora sepáralas en montones de cualquier tamaño, sin importar el orden: un montón de diez; uno de nueve y uno de una; uno de ocho y dos de una; y así. Si las cuentas con paciencia encontrarás 42 maneras distintas. Es mucho trabajo, y en ninguna de ellas el número total cambió. La pregunta de Mill es: ¿cómo sabes que nunca cambiará? Su respuesta es que lo has visto miles de veces y nunca ha fallado. La pregunta de sus críticos es: ¿no lo sabías ya antes de contar?

Por último, haz una prueba que Mill no podía hacer. Toma un vaso de agua y un vaso de alcohol del mismo tamaño y júntalos. El volumen resultante es algo menor que la suma de los dos, porque las moléculas de los dos líquidos se acomodan entre sí. ¿Falló la aritmética? Mill diría que falló el supuesto de que las unidades de volumen se conservan al mezclar; la aritmética del número puro sigue intacta. Guarda la pregunta para la sección 9: ¿puede un empirista decir eso sin hacer trampa?

## 6. Ejemplo en Python sin dependencias

El programa traduce a código la teoría de los guijarros. Primero lista las maneras de separar diez bolas en dos montones. Después cuenta las maneras de partir un número en montones ordenados, las composiciones, y en montones sin orden, las particiones. Por último construye el cubo de 12 como Mill lo describe: doce montones de doce montones de doce guijarros.

```python
# Mill: los números como maneras de juntar y separar guijarros

# 1. Diez bolas separadas en dos montones: todas las sumas que dan diez
montones = [(k, 10 - k) for k in range(1, 10)]
print(len(montones), montones[:4], "...")

# 2. Formas de partir n en montones ordenados de cualquier tamaño (composiciones)
def composiciones(n):
    if n == 0:
        return [[]]
    return [[k] + resto for k in range(1, n + 1) for resto in composiciones(n - k)]

print([len(composiciones(n)) for n in range(1, 9)])

# 3. Sin importar el orden (particiones): cuántos acomodos distintos admite cada número
def particiones(n, maximo=None):
    maximo = n if maximo is None else maximo
    if n == 0:
        return 1
    return sum(particiones(n - k, k) for k in range(1, min(n, maximo) + 1))

print([particiones(n) for n in range(1, 11)])

# 4. "El cubo de 12 es 1728": doce montones de doce montones de doce guijarros
guijarro = "o"
docena = [guijarro] * 12
docena_de_docenas = [docena] * 12
cubo = [docena_de_docenas] * 12
print(sum(len(d) for dd in cubo for d in dd), 12 ** 3)

# Salida:
# 9 [(1, 9), (2, 8), (3, 7), (4, 6)] ...
# [1, 2, 4, 8, 16, 32, 64, 128]
# [1, 2, 3, 5, 7, 11, 15, 22, 30, 42]
# 1728 1728
```

La primera línea confirma las nueve maneras de partir diez en dos montones, como lo dice Mill: "tantas como números menores que él". La segunda muestra que, si el orden de los montones importa, un número n se puede formar de 2 elevado a n − 1 maneras, y la tercera que, si el orden no importa, las maneras crecen más despacio pero sin límite: 42 para el diez. Mill tenía razón en que "cada número sucesivo se puede formar de una variedad progresivamente mayor de maneras".

La última línea es la más interesante filosóficamente. El programa construye literalmente la colección de Mill y la cuenta: 1728 guijarros. Pero nota lo que hace el programa: la colección no contiene 1728 guijarros distintos, sino el mismo guijarro repetido, porque Python reutiliza la misma lista. Contar no requiere objetos distintos, solo posiciones distintas. Es una observación que Frege usó contra Mill: lo que contamos no son las cosas, sino las cosas bajo un concepto.

## 7. Por qué importa para programar

La discusión entre Mill y Kant se repite cada día en la práctica del software, con el nombre de pruebas frente a verificación.

Un conjunto de **pruebas** (tests) es un empirista: comprueba que el programa funciona en los casos que se probaron, y de ahí infiere que funciona en general. Las bibliotecas de pruebas basadas en propiedades, como Hypothesis en Python, llevan la inducción más lejos: generan miles de casos al azar y buscan un contraejemplo. Si no lo encuentran, el programador confía en el programa, con la misma confianza que Mill tenía en sus axiomas. Una **demostración formal**, en cambio, establece que el programa funciona en todos los casos posibles, incluidos los que nadie probó. La diferencia importa: hay errores que solo aparecen en casos que ninguna prueba alcanzaría, y la sección 9 muestra ejemplos matemáticos famosos.

El "elemento hipotético" de Mill tiene también una versión informática exacta: la **aritmética de punto flotante**. Las computadoras representan los números reales con un número fijo de cifras binarias, y por eso la mayoría de los decimales son aproximaciones. En punto flotante, 0.1 + 0.2 no es exactamente 0.3. Las leyes de la aritmética que valen para el número puro, como la asociatividad de la suma, fallan para las cantidades aproximadas. Mill diría que el supuesto de que las unidades son iguales, que cada 0.1 es exactamente un décimo, es falso en la máquina, y que por eso la aritmética de la máquina es tan hipotética como la geometría.

Por último, el ejemplo de las libras troy y avoirdupois que da Mill es exactamente el problema que resuelven los **sistemas de unidades** en el software científico. Sumar metros con pies, o libras de una clase con libras de otra, produce resultados sin sentido. Las bibliotecas de unidades hacen explícito el supuesto de Mill: solo se pueden sumar cantidades cuyas unidades son iguales.

## 8. Lectura: Mill, el Sistema de lógica

**Contexto.** El libro II del *Sistema de lógica* trata del razonamiento. Sus capítulos V y VI se titulan "De la demostración y las verdades necesarias" y "Continuación del mismo tema". El primer fragmento es del capítulo V, sobre los axiomas de la geometría; el segundo, del capítulo VI, sobre la aritmética. Mill usa "inducción" en el sentido amplio de inferencia a partir de casos observados, y llama "denotación" de un nombre a los objetos que nombra y "connotación" a las propiedades que implica. El daguerrotipo, inventado en 1839, era la forma de fotografía de la época. La traducción sigue la octava edición, de 1872, la última revisada por Mill.

> Queda por investigar cuál es el fundamento de nuestra creencia en los axiomas, cuál es la evidencia en que descansan. Respondo: son verdades experimentales, generalizaciones de la observación. La proposición "dos rectas no pueden encerrar un espacio", o, en otras palabras, "dos rectas que se han encontrado una vez no vuelven a encontrarse, sino que siguen divergiendo", es una inducción a partir de la evidencia de nuestros sentidos. […]
>
> A este argumento podría añadirse, en el caso de este axioma particular, que la evidencia de él por inspección ocular no solo es innecesaria sino inalcanzable. ¿Qué dice el axioma? Que dos rectas no pueden encerrar un espacio; que, después de haberse cortado una vez, si se prolongan al infinito no se encuentran, sino que siguen divergiendo. ¿Cómo puede probarse esto, en un solo caso, por observación real? Podemos seguir las líneas hasta la distancia que queramos, pero no podemos seguirlas hasta el infinito: por lo que nuestros sentidos pueden atestiguar, podrían, inmediatamente más allá del punto más lejano hasta el que las hemos seguido, empezar a acercarse y finalmente encontrarse. […]
>
> A estos argumentos, que espero que no se me acuse de haber debilitado, creo que se encontrará una respuesta satisfactoria si se atiende a una de las propiedades características de las formas geométricas: su capacidad de ser pintadas en la imaginación con una nitidez igual a la realidad; en otras palabras, la semejanza exacta de nuestras ideas de forma con las sensaciones que las sugieren. Esto, en primer lugar, nos permite hacer, al menos con un poco de práctica, imágenes mentales de todas las combinaciones posibles de líneas y ángulos, que se parecen a las realidades tanto como cualquiera que pudiéramos hacer en papel; y, en segundo lugar, hace de esas imágenes objetos tan aptos para la experimentación geométrica como las realidades mismas. […] Sin negar, pues, la posibilidad de convencernos de que dos rectas no pueden encerrar un espacio con solo pensar en rectas sin mirarlas realmente, sostengo que no creemos esta verdad con base en la mera intuición imaginaria, sino porque sabemos que las líneas imaginarias se parecen exactamente a las reales, y que podemos concluir de ellas a las reales con tanta certeza como podríamos concluir de una línea real a otra. La conclusión, por tanto, sigue siendo una inducción a partir de la observación. Y no estaríamos autorizados a sustituir la observación de la realidad por la observación de la imagen en nuestra mente si no hubiéramos aprendido, por una experiencia largamente continuada, que las propiedades de la realidad están fielmente representadas en la imagen; así como estaríamos científicamente autorizados a describir un animal que nunca hemos visto a partir de una imagen hecha de él con un daguerrotipo, pero no antes de haber aprendido, por amplia experiencia, que la observación de tal imagen equivale exactamente a la observación del original. […]
>
> Todos los números tienen que ser números de algo: no existen cosas tales como números en abstracto. Diez tiene que significar diez cuerpos, o diez sonidos, o diez latidos del pulso. Pero aunque los números tienen que ser números de algo, pueden ser números de cualquier cosa. Las proposiciones sobre los números tienen, por tanto, la notable peculiaridad de ser proposiciones sobre todas las cosas, cualesquiera que sean; sobre todos los objetos, todas las existencias de cualquier clase conocidas por nuestra experiencia. […]
>
> Hay otra circunstancia que, más aún que la que acabamos de mencionar, da verosimilitud a la idea de que las proposiciones de la aritmética y del álgebra son meramente verbales. Es que, consideradas como proposiciones sobre cosas, todas tienen la apariencia de ser proposiciones idénticas. La afirmación "dos y uno es igual a tres", considerada como afirmación sobre objetos, por ejemplo "dos guijarros y un guijarro son iguales a tres guijarros", no afirma igualdad entre dos colecciones de guijarros, sino identidad absoluta. Afirma que, si ponemos un guijarro junto a dos guijarros, esos mismos guijarros son tres. […]
>
> Esto, sin embargo, aunque parece tan verosímil, no resiste el examen. La expresión "dos guijarros y un guijarro" y la expresión "tres guijarros" representan, en efecto, la misma agregación de objetos, pero de ningún modo representan el mismo hecho físico. Son nombres de los mismos objetos, pero de esos objetos en dos estados distintos: aunque denotan las mismas cosas, su connotación es diferente. Tres guijarros en dos montones separados y tres guijarros en un solo montón no producen la misma impresión en nuestros sentidos; y la afirmación de que los mismos guijarros pueden, por un cambio de lugar y de disposición, producir uno u otro conjunto de sensaciones, aunque es una proposición muy familiar, no es una proposición idéntica. Es una verdad que conocemos por una experiencia temprana y constante: una verdad inductiva; y tales verdades son el fundamento de la ciencia del número. Las verdades fundamentales de esa ciencia descansan todas en la evidencia de los sentidos; se prueban mostrando a nuestros ojos y a nuestros dedos que cualquier número dado de objetos, diez bolas por ejemplo, puede, por separación y nueva disposición, exhibir a nuestros sentidos todos los diferentes conjuntos de números cuya suma es igual a diez. […]
>
> En todas las proposiciones sobre los números está implícita una condición sin la cual ninguna de ellas sería verdadera; y esa condición es un supuesto que puede ser falso. La condición es que 1 = 1; que todos los números son números de unidades iguales o de la misma clase. Si esto se pone en duda, ninguna de las proposiciones de la aritmética se sostendrá. ¿Cómo podemos saber que una libra y una libra hacen dos libras, si una de las libras puede ser troy y la otra avoirdupois? Puede que no hagan dos libras de ninguna de las dos clases, ni de ningún peso.
>
> — John Stuart Mill, *Un sistema de lógica, raciocinativa e inductiva*, libro II, capítulo V, §§ 4–5, y capítulo VI, §§ 2–3, según la octava edición de 1872 (traducción propia desde el inglés)

**Preguntas guía.**

1. ¿Por qué Mill dice que la evidencia ocular del axioma de las rectas es "inalcanzable"? ¿Qué gana al conceder esta objeción en lugar de negarla?
2. Explica con tus palabras el argumento del daguerrotipo. ¿Qué tendría que pasar para que dejáramos de confiar en las figuras imaginadas?
3. Mill dice que "dos guijarros y un guijarro" y "tres guijarros" denotan lo mismo pero connotan algo distinto. ¿Qué es lo que connotan, según él?
4. Si las verdades aritméticas son inductivas, ¿qué experiencia nos enseñaría que 0 + 0 = 0, o que 1000000 + 1 = 1000001?
5. ¿El supuesto de que 1 = 1 es una debilidad de la teoría de Mill o una ventaja? ¿Qué explica que otras teorías no explican?

**Comentario.** El primer fragmento muestra a Mill en su mejor momento como polemista. No esquiva la objeción más fuerte; la formula él mismo, incluso con más fuerza que sus adversarios. Admite que nadie ha visto dos rectas prolongarse al infinito, y que la geometría se hace, de hecho, imaginando y no observando. Su respuesta no niega nada de eso. Mueve la experiencia un nivel más atrás: no observamos las rectas en el infinito, observamos que nuestras imágenes de rectas se comportan como las rectas reales, y por eso confiamos en lo que las imágenes nos muestran. Es un argumento muy moderno. Se parece a la manera en que hoy confiamos en una simulación por computadora: no porque la simulación sea la realidad, sino porque hemos comprobado muchas veces que coincide con ella.

El problema de la respuesta es que prueba demasiado poco o demasiado. Si confiamos en las imágenes porque se han parecido a la realidad hasta ahora, entonces la confianza es tan provisional como cualquier inducción, y el axioma podría fallar mañana. Mill lo acepta, en principio. Pero entonces el axioma de las rectas tiene el mismo estatus que "todos los cisnes son blancos", y eso es difícil de creer: nadie diseña un experimento para comprobar que dos rectas no encierran un espacio. Cuando las geometrías no euclidianas mostraron, como vimos en la clase 03, que el espacio físico podría no ser euclidiano, los empiristas lo celebraron como una confirmación de Mill: la geometría del espacio resultó ser una cuestión de experiencia. Pero la geometría euclidiana como teoría matemática no quedó refutada; quedó intacta, como una teoría de otro espacio posible. Eso sugiere que la geometría matemática y la geometría física son cosas distintas, y que Mill las confundió.

El fragmento sobre los guijarros es más fino de lo que suele reconocerse. Mill no dice que "dos y uno son tres" sea una ley física cualquiera. Dice que es la ley física de que los objetos se pueden separar y juntar sin que aparezcan ni desaparezcan, y que esa ley se cumple con una regularidad que no tiene ninguna otra. La distinción entre denotación y connotación le permite responder a la acusación de que la proposición es trivial: denota lo mismo, pero dice algo, como "la estrella de la mañana es la estrella de la tarde" dice algo aunque las dos expresiones nombran a Venus. Frege, en 1892, haría una distinción parecida, la de sentido y referencia, pero para defender la conclusión contraria.

El último párrafo, sobre el supuesto de que 1 = 1, es quizá la observación más duradera de Mill. Toda aplicación de la aritmética al mundo exige decidir qué cuenta como una unidad, y esa decisión no es aritmética. Que una libra más una libra sean dos libras depende de que las dos libras sean de la misma clase, y eso es un hecho sobre las libras, no sobre los números. Mill concluye que la certeza perfecta solo pertenece al número puro. Un lector atento notará que con eso Mill concede casi todo lo que querían sus adversarios: hay un dominio, el del número puro, donde la aritmética es exacta e incondicional. La pregunta es de dónde viene esa exactitud, si no de la experiencia, que siempre es aproximada.

## 9. Las objeciones de Frege

El crítico más feroz de Mill fue Gottlob Frege, en *Los fundamentos de la aritmética* de 1884. Frege dedicó varias secciones a demoler la teoría de los guijarros, y se burló de ella como una aritmética de piedritas y galletas. Sus objeciones principales son cuatro.

**El cero y el uno.** Si cada número nombra un hecho físico, la manera de formar cierta colección, ¿qué hecho nombra el cero? Nadie ha observado nunca una colección de cero guijarros. Y el uno tampoco es una colección que se forme juntando cosas.

**Los números grandes.** ¿Qué hecho físico corresponde al número 1000000? Nadie ha juntado nunca un millón de guijarros para comprobar que un millón más uno es un millón uno. Y sin embargo lo sabemos con la misma certeza que sabemos que dos y uno son tres. Si la aritmética fuera inductiva, nuestra confianza tendría que disminuir con el tamaño de los números, y no disminuye.

**Lo que no se puede juntar.** Mill dice que los números valen para todas las cosas. Pero muchas cosas que contamos no se pueden juntar ni separar físicamente: los modos de una sinfonía, las soluciones de una ecuación, las figuras de un silogismo, los días de la semana. Contamos ideas, posibilidades y conceptos con la misma aritmética que los guijarros. Si la aritmética fuera física, ¿cómo se aplicaría a lo que no es físico?

**La confusión entre la verdad y su aplicación.** Esta cuarta objeción sigue el espíritu de Frege, aunque el ejemplo no es suyo. Si al juntar dos gotas de agua se forma una sola gota, nadie concluye que 1 + 1 = 1. Concluimos que las gotas no se conservan al juntarse. La aritmética no se pone a prueba en esos casos; al contrario, la usamos para juzgar si los objetos se conservan. Eso muestra, según Frege, que no es una ley sobre cómo se comportan los objetos, sino una ley sobre cómo se cuentan.

A esto se suma una objeción metodológica, independiente de Frege: los matemáticos no aceptan la evidencia inductiva como prueba. El segundo programa lo ilustra con dos casos famosos. En 1772 Euler observó que la expresión n² + n + 41 da un número primo para cada n desde 0 hasta 39; en n = 40 falla. Fermat conjeturó en 1640 que todos los números de la forma 2 elevado a 2ⁿ, más uno, son primos, y los cinco primeros lo son; Euler mostró en 1732 que el sexto es divisible entre 641. Cuarenta casos, o cinco, no bastan. Si Mill tuviera razón, la diferencia entre un teorema demostrado y una conjetura muy confirmada sería de grado; para los matemáticos es de especie.

```python
# Inducción frente a demostración, y el supuesto de que 1 = 1
from fractions import Fraction

# 1. Euler (1772): n² + n + 41 da primos... durante un rato
def es_primo(m):
    return m > 1 and all(m % d for d in range(2, int(m ** 0.5) + 1))

primer_fallo = next(n for n in range(1000) if not es_primo(n * n + n + 41))
print("primos para n = 0 ..", primer_fallo - 1, "; falla en n =", primer_fallo,
      "con", primer_fallo ** 2 + primer_fallo + 41, "=", 41, "*", 41)

# 2. Fermat (1640): 2^(2^n) + 1 es primo para n = 0, 1, 2, 3, 4...
fermat = [2 ** (2 ** n) + 1 for n in range(6)]
print([es_primo(f) for f in fermat[:5]], fermat[5], fermat[5] % 641 == 0, fermat[5] // 641)

# 3. El elemento hipotético de Mill: unidades que no son iguales
libra_troy, libra_avoirdupois = 0.37324172, 0.45359237      # kilogramos por libra
print("1 lb + 1 lb =", round(libra_troy + libra_avoirdupois, 4), "kg, que no son 2 lb de ninguna clase")

# 4. Número puro frente a cantidad medida: la máquina suma décimas aproximadas
total = 0.0                    # sumamos con un ciclo: desde Python 3.12, sum() compensa este error
for _ in range(10):
    total += 0.1
print(0.1 + 0.2 == 0.3, total == 1.0, total)
print(Fraction(1, 10) + Fraction(2, 10) == Fraction(3, 10), sum([Fraction(1, 10)] * 10) == 1)

# Salida:
# primos para n = 0 .. 39 ; falla en n = 40 con 1681 = 41 * 41
# [True, True, True, True, True] 4294967297 True 6700417
# 1 lb + 1 lb = 0.8268 kg, que no son 2 lb de ninguna clase
# False False 0.9999999999999999
# True True
```

Las primeras dos líneas son el argumento contra la inducción en matemáticas. La polinomial de Euler produce cuarenta primos seguidos y luego da 41 × 41; el número de Fermat 4294967297 es el producto de 641 y 6700417. Ningún matemático habría aceptado los cuarenta casos de Euler como prueba de que la fórmula siempre da primos, y la historia le dio la razón.

Las dos últimas líneas apoyan a Mill. Con libras de clases distintas, la suma no da dos libras de ninguna clase: el resultado depende del supuesto de que las unidades son iguales. Y en la máquina, sumar diez veces 0.1 no da exactamente 1, porque cada 0.1 es una aproximación binaria; con fracciones exactas, en cambio, el resultado es perfecto. Es la distinción de Mill entre el número puro, que es exacto, y la cantidad medida, que es aproximada.

## 10. El empirismo después de Frege

Durante casi un siglo, la opinión común fue que Frege había refutado a Mill definitivamente. Pero en la segunda mitad del siglo XX el empirismo matemático volvió con formas nuevas, menos ingenuas.

**El holismo de Quine.** En un ensayo de 1951, Willard Van Orman Quine atacó la distinción entre verdades analíticas y sintéticas, la misma que Kant había puesto en el centro. Según Quine, nuestras creencias forman una red, y la experiencia no confirma ni refuta creencias aisladas, sino la red entera. Las matemáticas están en el centro de la red, muy lejos de la experiencia directa, y por eso nunca las revisamos: cuando un experimento falla, preferimos cambiar una hipótesis física antes que la aritmética. Pero en principio todo es revisable. Las matemáticas no son a priori, sino lo último que estaríamos dispuestos a cambiar. Es la respuesta de Mill a la objeción de las gotas de agua, mejorada: no revisamos la aritmética porque la red entera depende de ella.

**El argumento de indispensabilidad.** Quine y Hilary Putnam agregaron un argumento que un módulo posterior del curso estudia con detalle: las mejores teorías científicas no se pueden formular sin matemáticas, y si creemos en esas teorías, tenemos que creer en las matemáticas que usan. Las matemáticas se confirman, como Mill quería, junto con la física. La diferencia con Mill es que la confirmación ya no viene de los guijarros, sino de la física entera.

**El empirismo genético.** Philip Kitcher, en *The Nature of Mathematical Knowledge* (1983), propuso que el conocimiento matemático empezó, en la prehistoria, con operaciones físicas de juntar y separar objetos, como pensaba Mill, y que luego se fue transmitiendo y ampliando por autoridad y por demostración. Cada generación de matemáticos aprende de la anterior, y la cadena lleva hasta experiencias muy antiguas. Es una teoría histórica de cómo se forma el conocimiento matemático, más que una teoría de por qué es verdadero.

## 11. Mill y la cognición numérica

La ciencia cognitiva del último medio siglo ha dado a la vieja discusión un giro inesperado. Los estudios con bebés y con animales muestran que tenemos un sentido del número aproximado, innato o muy temprano, que permite distinguir de un vistazo un grupo de ocho puntos de uno de dieciséis, pero no de uno de nueve. Es un sistema impreciso, que sigue la ley de Weber: lo que cuenta es la proporción entre los dos números, no su diferencia.

La aritmética exacta, la que distingue el ocho del nueve sin error, parece depender de algo más: el aprendizaje de los números como palabras y signos, el conteo verbal, la manipulación de objetos. Hay pueblos de la Amazonía, estudiados desde principios de este siglo, cuya lengua no tiene palabras para números mayores que dos o tres, y cuyos miembros tienen dificultades con tareas de cantidades exactas mayores, aunque su sentido aproximado del número es como el de cualquier persona.

¿Qué dice esto sobre Mill? Algo en cada dirección. Por un lado, la aritmética exacta no viene dada: se aprende, y se aprende en parte manipulando objetos y signos, como Mill pensaba. Por otro, lo que se aprende no es una generalización sobre guijarros, sino un sistema de reglas que, una vez dominado, se aplica sin mirar el mundo. La psicología puede explicar cómo llegamos a la aritmética. No explica por qué, una vez que llegamos, ninguna experiencia podría refutarla.

## 12. Las cuatro respuestas del módulo

Con esta clase se cierra el módulo 01. Las cuatro respuestas clásicas a la pregunta de qué son los objetos matemáticos pueden resumirse en una pregunta común: ¿de dónde viene la certeza de las matemáticas?

- **Platón:** de que sus objetos existen fuera del mundo sensible, eternos e inmutables, y el alma los conoció antes de nacer. Explica la necesidad y la objetividad; no explica cómo los conocemos ni por qué se aplican al mundo.
- **Aristóteles:** de que estudian aspectos reales de las cosas, considerados aparte de lo demás. Explica la aplicabilidad; tiene dificultades con el infinito y con la perfección de los objetos geométricos.
- **Kant:** de que estudian las formas de nuestra propia intuición, el espacio y el tiempo, que todo lo que percibimos tiene que respetar. Explica la necesidad y la aplicabilidad a la vez; quedó en entredicho con las geometrías no euclidianas.
- **Mill:** de ninguna parte especial; su certeza es la de las inducciones más confirmadas. Explica la aplicabilidad y es coherente con la ciencia; tiene dificultades con la necesidad, con los números grandes y con la práctica de la demostración.

El módulo 02 empieza en el punto en que esta discusión se transformó. A fines del siglo XIX, Cantor, Dedekind y Frege dejaron de preguntar de dónde viene la certeza de las matemáticas y empezaron a construir sus fundamentos: definir los números, el infinito y la continuidad con la lógica y la teoría de conjuntos. Esa construcción trajo una crisis, las paradojas, que es el tema del módulo siguiente.

## 13. Ejercicios

1. Resume en tres oraciones la respuesta de Mill a la objeción de que las verdades geométricas se ven "con solo pensarlas".
2. Mill dice que las definiciones de la geometría no son exactamente verdaderas. Da dos ejemplos de definiciones de Euclides que no describen ningún objeto real con exactitud.
3. Escribe todas las particiones de 5, sin importar el orden. ¿Cuántas son? Comprueba con el programa.
4. ¿Cuántas composiciones tiene el número 10? Explica por qué el número es 2 elevado a 9, pensando en los nueve espacios entre diez guijarros puestos en fila.
5. Frege preguntó qué hecho físico corresponde al cero. Escribe una respuesta posible desde el punto de vista de Mill y evalúala.
6. Calcula n² + n + 41 para n = 41. ¿Es primo? ¿Por qué se podía prever que fallaría en n = 41 sin calcular?
7. En el ejemplo de las libras: una libra troy son unos 0.3732 kg y una avoirdupois unos 0.4536 kg. ¿Cuántas libras troy hay en la suma de una de cada clase? ¿Cuántas avoirdupois?
8. Explica por qué la mezcla de agua y alcohol no refuta que 1 + 1 = 2, según Mill y según Frege. ¿En qué difieren sus explicaciones?
9. ¿Qué tienen en común un conjunto de pruebas de software y la teoría de Mill sobre los axiomas? Da un ejemplo de error que ninguna prueba razonable detectaría.
10. Quine dice que las matemáticas son revisables en principio. Imagina una situación en la que la comunidad científica preferiría revisar una verdad aritmética antes que una teoría física. ¿Te parece posible?

## 14. Respuestas razonadas

1. Mill concede que podemos ver que dos rectas no encierran un espacio sin mirar rectas reales, solo imaginándolas. Pero sostiene que confiamos en lo que nos muestran las imágenes porque hemos aprendido por experiencia que las figuras imaginadas se parecen exactamente a las reales. La creencia sigue siendo, por tanto, una inducción a partir de la observación, hecha sobre un modelo en lugar de sobre la realidad.
2. La definición del punto, "lo que no tiene partes", y la de la línea, "longitud sin anchura". Ningún objeto real carece de partes ni tiene longitud sin anchura. Tampoco hay en la naturaleza un círculo cuyos puntos estén todos exactamente a la misma distancia del centro.
3. Son siete: 5; 4 + 1; 3 + 2; 3 + 1 + 1; 2 + 2 + 1; 2 + 1 + 1 + 1; 1 + 1 + 1 + 1 + 1. El programa da 7 en la quinta posición de su lista.
4. Son 512. Si pones diez guijarros en fila, hay nueve espacios entre ellos, y cada composición corresponde a decidir en cuáles de esos espacios se corta la fila. Cada espacio se corta o no, así que hay 2 elevado a 9 maneras.
5. Un defensor de Mill podría decir que el cero corresponde al hecho de quitar todos los objetos de una colección, o a la ausencia de objetos de cierta clase en un lugar. La respuesta es débil: la ausencia de guijarros no es una colección que se forme de alguna manera, y "cero" se aplica igual a la ausencia de guijarros que a la de soluciones de una ecuación, donde no hay nada que quitar.
6. 41² + 41 + 41 = 41 × (41 + 1 + 1) = 41 × 43 = 1763, que no es primo. Se podía prever porque, cuando n es 41, los tres términos son múltiplos de 41. Para n = 40 la expresión es 40 × 41 + 41 = 41 × 41.
7. La suma es unos 0.8268 kg. Dividida entre 0.3732 da unas 2.215 libras troy; dividida entre 0.4536, unas 1.823 libras avoirdupois. No son dos libras de ninguna de las dos clases, como dice Mill.
8. Mill diría que lo que falla es el supuesto de que las unidades de volumen se conservan al mezclar líquidos distintos; la aritmética del número puro queda intacta, pero su aplicación a esta cantidad es hipotética. Frege diría que la aritmética nunca estuvo en juego: es una ley sobre cómo se cuentan las cosas bajo un concepto, y no predice nada sobre cómo se comportan los líquidos. La diferencia es que para Mill la aritmética del número puro sigue siendo una ley de la experiencia, mientras que para Frege no lo es en absoluto.
9. Las dos infieren que algo vale en general a partir de que vale en los casos examinados. Un ejemplo de error que ninguna prueba razonable detectaría es un desbordamiento de enteros que solo ocurre cuando un contador pasa de dos mil millones, o un error que depende de una fecha lejana, como el problema de los relojes de 32 bits en 2038.
10. Es difícil imaginarlo para la aritmética de números pequeños, pero hay casos parecidos en otras partes de las matemáticas: la física cuántica llevó a revisar qué lógica describe mejor ciertas mediciones, y algunos filósofos, como Putnam en los años sesenta, propusieron revisar la lógica clásica por razones físicas. La propuesta no tuvo éxito, pero muestra que la idea de Quine no es absurda. Cualquier respuesta razonada vale.

## 15. Conexión con la investigación

La filosofía de las matemáticas de Mill ha tenido una rehabilitación parcial en las últimas décadas. Philip Kitcher, en un artículo de 1980 titulado "Arithmetic for the Millian", y otros autores después de él han defendido que la lectura habitual, a través de las críticas de Frege, fue injusta, y que la teoría de Mill sobre las "maneras de formar colecciones" anticipa ideas de la teoría de conjuntos y de la combinatoria. El debate sobre si las matemáticas se confirman empíricamente sigue vivo en la discusión sobre el argumento de indispensabilidad, que el curso retomará más adelante.

En ciencia cognitiva, el estudio del sentido aproximado del número y de cómo los niños aprenden a contar es un campo muy activo, con implicaciones para la enseñanza de las matemáticas. En computación, la distinción entre pruebas y verificación formal es central en la ingeniería de software crítica: los sistemas de control de aviones, de trenes y de dispositivos médicos se verifican cada vez más con herramientas formales, precisamente porque las pruebas, como las inducciones de Mill, no garantizan nada sobre los casos que no se probaron.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Mill, *A System of Logic, Ratiocinative and Inductive* (8.ª ed.), en Project Gutenberg](https://www.gutenberg.org/ebooks/27942) — libro II, capítulos V y VI (inglés).

**Gratuitos**

- [Macleod, "John Stuart Mill", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/mill/) — panorama de la filosofía de Mill, con una sección sobre su teoría del conocimiento (inglés).
- [Colyvan, "Indispensability Arguments in the Philosophy of Mathematics", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/mathphil-indis/) — el argumento de Quine y Putnam (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — incluye un capítulo dedicado a Kant y a Mill (inglés).
