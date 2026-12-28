---
title: "16 · Turing y los límites del cálculo"
layout: default
nav_order: 4
permalink: /limites/turing-y-los-limites-del-calculo/
parent: "04 · Los límites de la demostración"
---
# 16 · Turing y los límites del cálculo: qué puede hacer una máquina

**Duración sugerida:** 4 a 5 horas, repartidas en dos o tres sesiones. La primera puede cubrir las secciones 1 a 7, la segunda la lectura y las secciones 9 a 12, y la tercera los ejercicios.

**Requisitos previos:** las clases 12 (el programa de Hilbert), 13 (Boole) y 15 (Gödel y la incompletitud).

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

En 1928 Hilbert planteó, junto con Wilhelm Ackermann, una pregunta que llamó el **problema de la decisión**: ¿existe un procedimiento mecánico que, dado cualquier enunciado de la lógica de primer orden, decida en un número finito de pasos si es una verdad lógica? Para responder que no, hacía falta algo que nadie tenía: una definición precisa de "procedimiento mecánico". En 1936 un estudiante de Cambridge de veinticuatro años, Alan Turing, la dio imaginando una máquina muy simple, una cinta y una tabla de instrucciones, y demostró con ella que hay problemas que ninguna máquina puede resolver. Esa máquina imaginaria es el modelo teórico de todas las computadoras.

Las secciones 1 a 7 presentan a Turing, su análisis de lo que hace una persona que calcula, la máquina universal y el problema de la detención, el ejemplo más famoso de lo que no se puede calcular. Haz a mano la máquina de la sección 5 antes de correr el código. La sección 8 es la lectura: dos notas de Ada Lovelace, de 1843, sobre la máquina analítica de Charles Babbage, la primera computadora de propósito general que se diseñó. En ellas Lovelace anticipó que una máquina así podría operar con cualquier tipo de símbolos, y advirtió que no podría "originar" nada; Turing le respondió más de cien años después. Las obras de Turing no son de dominio público, así que sus ideas se presentan en paráfrasis. Las secciones 9 a 12 tratan la tesis de Church y Turing, la objeción de Lovelace, las demostraciones por computadora y el balance del módulo.

## Qué aprenderás

- Situar a Alan Turing y su artículo de 1936 en la historia del programa de Hilbert.
- Describir una máquina de Turing y seguir a mano su funcionamiento.
- Explicar la idea de máquina universal y su relación con las computadoras actuales.
- Reconstruir el argumento diagonal que prueba que el problema de la detención no tiene solución.
- Explicar qué afirma la tesis de Church y Turing y por qué no es un teorema.
- Analizar la objeción de Lovelace y la respuesta de Turing.
- Implementar en Python una máquina de Turing, el cálculo de Lovelace de los números de Bernoulli y el argumento de la detención.
- Discutir qué cambia en el concepto de demostración cuando una parte la hace una computadora.

## 1. Alan Turing

Alan Mathison Turing (1912–1954) nació en Londres y estudió matemáticas en el King's College de Cambridge. En 1935 asistió a un curso de Max Newman sobre los fundamentos de las matemáticas, en el que Newman explicó el problema de la decisión de Hilbert y los teoremas de Gödel, y planteó la pregunta de si podía haber un "proceso mecánico" para decidir la verdad lógica. Turing se propuso precisar qué es un proceso mecánico, y en la primavera de 1936 tenía la respuesta. Su artículo, "Sobre los números computables, con una aplicación al problema de la decisión", se publicó en los *Proceedings of the London Mathematical Society* en 1936 y 1937.

Pocas semanas antes, el lógico estadounidense Alonzo Church había publicado una respuesta negativa al mismo problema, usando otro formalismo, el cálculo lambda. Turing fue a Princeton a hacer el doctorado con Church, y demostró que las dos definiciones de lo calculable, la suya y la de Church, abarcan exactamente las mismas funciones. Durante la Segunda Guerra Mundial trabajó en Bletchley Park descifrando los mensajes cifrados del ejército alemán, y después diseñó una de las primeras computadoras electrónicas con programa almacenado y escribió sobre inteligencia artificial. En 1952 fue condenado por homosexualidad, que entonces era un delito en Gran Bretaña, y sometido a un tratamiento hormonal. Murió en 1954. El gobierno británico le pidió perdón públicamente en 2009.

## 2. Qué hace una persona que calcula

El rasgo más original del artículo de Turing no es la máquina, sino el análisis que la justifica. Turing no empezó preguntando qué pueden hacer las máquinas, sino qué hace una persona que calcula siguiendo reglas fijas, sin pensar, como un empleado que hace cuentas con lápiz y papel. En paráfrasis, observó lo siguiente.

La persona escribe símbolos en un papel, que se puede imaginar dividido en casillas, como un cuaderno cuadriculado. Como solo puede distinguir un número finito de símbolos, se puede suponer que el alfabeto es finito. En cada momento solo mira unas pocas casillas, y su conducta depende de lo que ve y de su "estado mental", que también se puede suponer que toma un número finito de valores, porque si hubiera infinitos, algunos serían tan parecidos que se confundirían. En cada paso cambia, como mucho, un símbolo, mueve su atención a una casilla cercana y pasa a otro estado mental. Nada más.

Cada una de esas observaciones simplifica sin perder nada esencial, y al final queda la **máquina de Turing**: una cinta infinita dividida en casillas, cada una con un símbolo de un alfabeto finito; una cabeza que lee una casilla a la vez; un conjunto finito de estados; y una tabla de instrucciones que, para cada estado y cada símbolo leído, dice qué símbolo escribir, si moverse a la izquierda o a la derecha, y a qué estado pasar. Hay un estado especial de detención. Una función es **computable** si hay una máquina de Turing que, empezando con el argumento escrito en la cinta, se detiene con el valor escrito en la cinta.

## 3. La máquina universal

La tabla de una máquina de Turing es un objeto finito, que se puede escribir como una sucesión de símbolos. Turing observó que, por eso, se puede dar como dato a otra máquina. Y demostró que hay una máquina, que llamó **universal**, que, si recibe en su cinta la descripción de cualquier máquina M y un dato x, hace exactamente lo que haría M con x. La máquina universal lee la tabla de M y la ejecuta paso a paso, como un intérprete.

Esta idea, que en 1936 era un recurso técnico de la demostración, es la base de las computadoras actuales. Una computadora no es una máquina diseñada para una tarea, sino una máquina universal: el programa es un dato que se guarda en la memoria, igual que los datos sobre los que opera, y la misma máquina hace cualquier cosa que se pueda describir con un programa. La distinción de la clase 14 entre lo que se dice y lo que se hace reaparece aquí invertida: en la máquina universal, el procedimiento de una máquina se convierte en un dato de otra. El regreso de la Tortuga no se produce, porque la máquina universal misma no es un dato, sino un mecanismo que se ejecuta.

Hay un parentesco evidente con la numeración de Gödel de la clase 15. Gödel convirtió las fórmulas en números para que la aritmética hablara de su propia sintaxis; Turing convirtió las máquinas en símbolos para que una máquina operara con otras. En los dos casos, la posibilidad de autorreferencia es la consecuencia.

## 4. El problema de la detención

Si las máquinas pueden recibir descripciones de máquinas, se puede preguntar si hay una máquina que, dada la descripción de cualquier máquina M y un dato x, decida si M se detiene alguna vez con x. Es el **problema de la detención**. Turing lo planteó en una forma algo distinta, preguntando por las máquinas que siguen escribiendo dígitos sin atascarse, y el nombre actual se popularizó después; pero la idea y el argumento son los suyos.

La respuesta es que no hay tal máquina, y el argumento es diagonal, como los de Cantor y de Gödel. Supongamos que hubiera una máquina D que, dada la descripción de cualquier máquina M, decide si M se detiene cuando recibe su propia descripción como dato. Construimos una máquina C que hace lo siguiente: recibe la descripción de una máquina M, consulta a D, y si D dice que M se detiene, C da vueltas para siempre; si D dice que M no se detiene, C se detiene. Ahora preguntemos qué hace C cuando recibe su propia descripción. Si C se detiene, es porque D dijo que C no se detiene, y D se equivocó. Si C no se detiene, es porque D dijo que C se detiene, y D se equivocó otra vez. En los dos casos D falla con C, así que D no decide la detención para todas las máquinas. Ninguna máquina puede.

De aquí Turing dedujo la respuesta negativa al problema de la decisión de Hilbert: si hubiera un procedimiento para decidir la verdad lógica, se podría usar para decidir si una máquina se detiene, porque el funcionamiento de una máquina se puede describir con fórmulas lógicas. Y el problema de la detención también da una demostración nueva del primer teorema de Gödel. Si un sistema formal efectivo y correcto pudiera demostrar, para cada máquina, si se detiene o no, se podría decidir la detención buscando la demostración. Luego hay máquinas de las que el sistema no puede demostrar que no se detienen, aunque no se detengan.

## 5. Ejemplo a mano: sumar uno en binario

Haz este ejercicio con papel y lápiz. Dibuja una cinta con las casillas 1, 0, 1, 1 seguidas de casillas vacías, que marcaremos con un guion bajo, y coloca la cabeza en la primera casilla, en el estado A. La tabla tiene dos estados de trabajo:

- En el estado A, si lees 0 o 1, déjalo como está y muévete a la derecha. Si lees una casilla vacía, muévete a la izquierda y pasa al estado B.
- En el estado B, si lees 1, escribe 0, muévete a la izquierda y sigue en B. Si lees 0 o una casilla vacía, escribe 1 y detente.

1. Sigue la máquina paso a paso y anota, en cada paso, el estado, la posición y la cinta. ¿Qué número queda escrito? ¿Cuántos pasos dio?
2. Repite con la cinta 1, 1, 1. ¿Por qué la máquina necesita la regla "si lees una casilla vacía en el estado B, escribe 1"?
3. Explica con tus palabras qué hace el estado A y qué hace el estado B. ¿Se parece a como sumas uno a mano?
4. Diseña una máquina que, en una cinta vacía, escriba 1, 0, 1, 0 y se detenga. ¿Cuántos estados necesitas?

Con 1011 la máquina recorre cuatro casillas a la derecha, encuentra la vacía, retrocede, cambia los dos unos finales por ceros y el cero por un uno, y se detiene con 1100, que es doce, en ocho pasos. Con 111 cambia los tres unos por ceros, llega a la casilla vacía de la izquierda y escribe un 1: queda 1000, que es ocho. La regla de la casilla vacía es la del "me llevo uno" que se escribe a la izquierda cuando todas las cifras eran nueves, o aquí unos. La máquina hace lo mismo que nosotros al sumar a mano, pero dividido en pasos tan pequeños que no requieren entender nada.

## 6. Ejemplo en Python sin dependencias

El programa implementa un simulador de máquinas de Turing en una docena de líneas. La función `ejecutar` recibe una tabla, que es un diccionario de pares (estado, símbolo) en ternas (símbolo que escribe, movimiento, estado siguiente), y la aplica hasta llegar al estado `FIN` o agotar un número máximo de pasos. Con él se prueban tres máquinas: la del ejercicio de la sección 5, el **castor afanoso** de dos estados, que es la máquina de dos estados que más unos escribe en una cinta vacía antes de detenerse, y una máquina que nunca se detiene.

```python
# Una máquina de Turing: un estado, una cinta y una tabla de instrucciones
def ejecutar(tabla, cinta, estado="A", posicion=0, max_pasos=1000):
    celdas = dict(enumerate(cinta))
    pasos = 0
    while estado != "FIN" and pasos < max_pasos:
        simbolo = celdas.get(posicion, "_")
        escribe, mueve, estado = tabla[(estado, simbolo)]
        celdas[posicion] = escribe
        posicion += 1 if mueve == "D" else -1
        pasos += 1
    izquierda, derecha = min(celdas), max(celdas)
    texto = "".join(celdas.get(i, "_") for i in range(izquierda, derecha + 1)).strip("_")
    return texto, pasos, estado

# 1. Sumar uno a un número binario: ir al final, y volver cambiando los 1 finales por 0
incremento = {
    ("A", "0"): ("0", "D", "A"), ("A", "1"): ("1", "D", "A"), ("A", "_"): ("_", "I", "B"),
    ("B", "1"): ("0", "I", "B"), ("B", "0"): ("1", "I", "FIN"), ("B", "_"): ("1", "I", "FIN"),
}
for numero in ["1011", "111", "0"]:
    resultado, pasos, _ = ejecutar(incremento, numero)
    print(f"{numero} + 1 = {resultado} (en {pasos} pasos; comprobación: {int(numero, 2) + 1} = {int(resultado, 2)})")

# 2. El castor afanoso de dos estados: el que más unos escribe antes de detenerse, en una cinta vacía
castor = {
    ("A", "_"): ("1", "D", "B"), ("A", "1"): ("1", "I", "B"),
    ("B", "_"): ("1", "I", "A"), ("B", "1"): ("1", "D", "FIN"),
}
resultado, pasos, estado = ejecutar(castor, "")
print(f"castor de dos estados: cinta {resultado}, {resultado.count('1')} unos, {pasos} pasos, estado final {estado}")

# 3. Una máquina que nunca se detiene: va siempre a la derecha escribiendo unos
sin_fin = {("A", "_"): ("1", "D", "A")}
resultado, pasos, estado = ejecutar(sin_fin, "", max_pasos=50)
print(f"máquina sin fin: después de {pasos} pasos sigue en el estado {estado} con {len(resultado)} unos")

# Salida:
# 1011 + 1 = 1100 (en 8 pasos; comprobación: 12 = 12)
# 111 + 1 = 1000 (en 8 pasos; comprobación: 8 = 8)
# 0 + 1 = 1 (en 3 pasos; comprobación: 1 = 1)
# castor de dos estados: cinta 1111, 4 unos, 6 pasos, estado final FIN
# máquina sin fin: después de 50 pasos sigue en el estado A con 50 unos
```

La máquina de sumar uno da los resultados del ejercicio, y el programa los comprueba convirtiendo de binario a decimal. El castor afanoso de dos estados escribe cuatro unos en seis pasos y se detiene: ninguna máquina de dos estados escribe más. La máquina sin fin sigue escribiendo mientras se le deje, y el simulador la detiene a los cincuenta pasos porque así se lo pedimos, no porque ella se detenga. Esta diferencia es el centro de la clase. Cuando una máquina se detiene, el simulador lo ve. Cuando no se detiene, el simulador solo ve que todavía no se ha detenido, y en general no hay manera de saber si lo hará más adelante. El problema de la detención dice que esa incertidumbre no se puede eliminar con ningún programa.

## 7. Lo computable y lo que no

El resultado de Turing traza una frontera precisa. De un lado están las funciones computables, las que alguna máquina de Turing calcula; del otro, las que ninguna calcula. Hay muchas más del segundo tipo que del primero: las máquinas de Turing son numerables, porque cada una es una tabla finita, pero las funciones de los naturales en los naturales no lo son, por el argumento diagonal de Cantor de la clase 05. Casi todas las funciones son incomputables.

Lo sorprendente es que entre las incomputables hay problemas naturales. Además del problema de la detención, que es el ejemplo básico, el **teorema de Rice**, de 1953, dice en paráfrasis que cualquier propiedad no trivial del comportamiento de los programas es indecidible: no hay un programa que decida, para cualquier programa, si calcula una función que cumpla esa propiedad. No se puede decidir mecánicamente si un programa imprime algo, si dos programas hacen lo mismo o si un programa contiene un virus, en general. Y en 1970, Yuri Matiyasevich completó un trabajo de Martin Davis, Hilary Putnam y Julia Robinson demostrando que el décimo problema de Hilbert, que pedía un procedimiento para decidir si una ecuación polinómica con coeficientes enteros tiene soluciones enteras, no tiene solución: no hay tal procedimiento.

Hay un ejemplo más cercano. El **castor afanoso** de n estados, la máquina de n estados que más tiempo funciona antes de detenerse en una cinta vacía, define una función que crece más deprisa que cualquier función computable, y que por eso no se puede calcular. Se conocen sus valores para n igual a uno, dos, tres, cuatro y, desde 2024, cinco, este último gracias a una colaboración en línea que verificó la demostración con un asistente de demostraciones. El castor de cinco estados funciona 47 176 870 pasos antes de detenerse. Para seis estados se sabe que el número es astronómicamente grande, y es posible que nunca se conozca.

## 8. Lectura: Lovelace, la máquina que teje patrones algebraicos

**Contexto.** Charles Babbage (1791–1871), matemático e inventor inglés, diseñó desde 1834 la **máquina analítica**, una calculadora mecánica que, a diferencia de su anterior máquina de diferencias, podía seguir una secuencia de operaciones dictada por tarjetas perforadas, como las del telar de Jacquard que se usaba para tejer brocados. Tenía un "molino", donde se hacían las operaciones, y un "almacén", donde se guardaban los números, y podía repetir operaciones y elegir entre caminos según los resultados: era, en lo esencial, una computadora de propósito general. Nunca se construyó. En 1842 el ingeniero italiano Luigi Federico Menabrea publicó en francés una descripción de la máquina, y Ada Lovelace (1815–1852), matemática e hija del poeta Lord Byron, la tradujo al inglés en 1843 añadiendo siete notas, de la A a la G, que ocupan el triple que el artículo. La nota G contiene un plan detallado para que la máquina calculara los números de Bernoulli, que se considera el primer programa publicado. Los dos pasajes que siguen son de la nota A, sobre la generalidad de la máquina, y del principio de la nota G, sobre sus límites. Lovelace escribe en primera persona del plural.

> Puede ser conveniente explicar que por la palabra "operación" entendemos cualquier proceso que altera la relación mutua de dos o más cosas, sea cual sea esa relación. Esta es la definición más general, y abarcaría todos los temas del universo. En las matemáticas abstractas, por supuesto, las operaciones alteran aquellas relaciones particulares que intervienen en las consideraciones de número y espacio, y los resultados de las operaciones son aquellos resultados peculiares que corresponden a la naturaleza de los objetos de la operación. Pero la ciencia de las operaciones, derivada especialmente de las matemáticas, es una ciencia por sí misma, y tiene su propia verdad y su propio valor abstractos, igual que la lógica tiene su propia verdad y su propio valor, con independencia de los temas a los que apliquemos sus razonamientos y procesos. […]
>
> El mecanismo operativo puede incluso ponerse en acción con independencia de cualquier objeto sobre el que operar (aunque, por supuesto, entonces no se podría obtener ningún resultado). Además, podría actuar sobre otras cosas aparte del número, si se encontraran objetos cuyas relaciones fundamentales mutuas pudieran expresarse mediante las de la ciencia abstracta de las operaciones, y que fueran también susceptibles de adaptarse a la acción de la notación operativa y del mecanismo de la máquina. Suponiendo, por ejemplo, que las relaciones fundamentales de los sonidos de altura determinada, en la ciencia de la armonía y de la composición musical, fueran susceptibles de tal expresión y adaptación, la máquina podría componer piezas de música elaboradas y científicas, de cualquier grado de complejidad o extensión.
>
> La máquina analítica es una encarnación de la ciencia de las operaciones, construida con especial referencia al número abstracto como objeto de esas operaciones. La máquina de diferencias es la encarnación de un conjunto particular y muy limitado de operaciones […]. Seis repeticiones de la única operación, más, son de hecho toda la suma y el objeto de esa máquina. […]
>
> El rasgo distintivo de la máquina analítica, lo que ha hecho posible dotar a un mecanismo de facultades tan extensas que prometen convertir a esta máquina en la mano derecha ejecutiva del álgebra abstracta, es que se le ha incorporado el principio que Jacquard ideó para regular, mediante tarjetas perforadas, los dibujos más complicados en la fabricación de telas de brocado. En esto reside la diferencia entre las dos máquinas. En la máquina de diferencias no existe nada parecido. Podemos decir, con toda propiedad, que la máquina analítica teje patrones algebraicos igual que el telar de Jacquard teje flores y hojas. […]
>
> Conviene precaverse contra la posibilidad de que surjan ideas exageradas sobre los poderes de la máquina analítica. Al considerar cualquier tema nuevo, suele haber una tendencia, primero, a sobrestimar lo que ya encontramos interesante o notable, y, segundo, por una especie de reacción natural, a subestimar el verdadero estado de la cuestión cuando descubrimos que nuestras ideas habían ido más allá de lo que de verdad era sostenible.
>
> La máquina analítica no tiene ninguna pretensión de originar nada. Puede hacer todo lo que sepamos ordenarle que haga. Puede seguir el análisis, pero no tiene ningún poder de anticipar relaciones o verdades analíticas. Su terreno es ayudarnos a poner a nuestro alcance lo que ya conocemos. Esto lo hará, primera y principalmente, por supuesto, mediante sus facultades ejecutivas; pero es probable que ejerza una influencia indirecta y recíproca sobre la ciencia misma de otra manera. Porque, al distribuir y combinar las verdades y las fórmulas del análisis de modo que se presten con la mayor facilidad y rapidez a las combinaciones mecánicas de la máquina, las relaciones y la naturaleza de muchos temas de esa ciencia quedan necesariamente bajo una luz nueva, y se investigan más a fondo. […] En toda ampliación del poder humano, o en todo añadido al conocimiento humano, hay diversas influencias colaterales, además del objeto principal y primario que se alcanza.
>
> — Ada Lovelace, notas A y G a su traducción de L. F. Menabrea, "Sketch of the Analytical Engine invented by Charles Babbage", *Scientific Memoirs* 3 (1843) (traducción propia desde el inglés)

**Preguntas guía.**

1. ¿Cómo define Lovelace la palabra "operación"? ¿Por qué dice que la ciencia de las operaciones tiene una verdad propia, como la lógica?
2. ¿Qué condición pone Lovelace para que la máquina pueda operar con "otras cosas aparte del número"? ¿Se cumple con la música? ¿Con el texto, las imágenes o el sonido de una computadora actual?
3. ¿Qué diferencia esencial hay, según Lovelace, entre la máquina de diferencias y la máquina analítica? ¿Qué tiene que ver con la máquina universal de Turing?
4. ¿Qué quiere decir que la máquina "no tiene ninguna pretensión de originar nada"? ¿Estás de acuerdo?
5. Lovelace dice que la máquina puede influir indirectamente en la ciencia. ¿De qué manera? ¿Conoces algún ejemplo actual?

**Comentario.** La nota A contiene la intuición más profunda del texto, más importante incluso que el programa de los números de Bernoulli. Lovelace separa la máquina de los números: lo que la máquina hace son operaciones, y las operaciones son cambios en las relaciones entre cosas, cualesquiera que sean. Los números son un caso particular, el que Babbage tenía en mente, pero cualquier dominio cuyas relaciones se puedan expresar con los símbolos de la máquina sirve igual. Es la idea de que una computadora es un manipulador de símbolos, no una calculadora, y es la misma idea que, por otro camino, aparece en Boole, de la clase 13, y en la definición de Turing. Una máquina de Turing no sabe nada de números: lee y escribe símbolos según una tabla, y si esos símbolos representan números, notas musicales o letras, es cosa de quien la usa.

La comparación con el telar es exacta y no solo poética. El telar de Jacquard separaba el dibujo de la tela del mecanismo del telar: el mismo telar tejía cualquier dibujo, según las tarjetas que se le dieran. La máquina de diferencias de Babbage, en cambio, solo hacía una cosa, seis sumas repetidas, y para hacer otra habría que construir otra máquina. Lo que Lovelace subraya es que la máquina analítica tiene el programa fuera del mecanismo, en las tarjetas, y por eso es general. Es la distinción entre una máquina particular y una máquina universal, cien años antes de que Turing la hiciera precisa.

La nota G pone el límite, y lo hace con una frase que se ha citado mil veces: la máquina no puede originar nada, solo hacer lo que sepamos ordenarle. Turing, en su artículo de 1950 sobre si las máquinas pueden pensar, la llamó "la objeción de Lady Lovelace" y le dedicó una sección, que la sección 10 discute. Pero hay que leer la nota entera, porque Lovelace no dice solo eso. Empieza advirtiendo contra dos errores simétricos, la exageración y la reacción de subestimar, y termina con una observación que suele omitirse: la máquina influirá en la ciencia de manera indirecta, porque al preparar los problemas para ella se ven bajo una luz nueva. Es una predicción cumplida. La necesidad de programar las matemáticas para las computadoras ha cambiado la manera de entenderlas, desde el análisis numérico hasta los asistentes de demostración de la clase 12.

Hay que notar, por último, que Lovelace habla de "anticipar relaciones o verdades analíticas", es decir, de descubrir matemáticas nuevas. El problema de la detención y los teoremas de Gödel dan a esa frase un sentido que Lovelace no podía prever. Una máquina no puede decidir todas las verdades aritméticas, ni siquiera saber de todos los programas si se detienen. Pero eso, como veremos, vale igual para nosotros, si nuestras capacidades se pueden describir con un procedimiento finito.

## 9. La tesis de Church y Turing

La definición de Turing tiene una pretensión que va más allá de las matemáticas: dice capturar todo lo que se puede calcular mediante un procedimiento mecánico. Esta afirmación se llama hoy la **tesis de Church y Turing**: una función es calculable por un procedimiento efectivo si y solo si es computable por una máquina de Turing. No es un teorema, porque "procedimiento efectivo" no es un concepto matemático previo que se pueda comparar con la definición. Es una propuesta de análisis conceptual, como cuando se define con precisión una noción que antes era intuitiva.

Hay tres razones para aceptarla. La primera es el análisis de la sección 2: Turing no inventó una máquina arbitraria, sino que descompuso lo que hace una persona que calcula en pasos elementales, y cada paso de la descomposición es difícil de discutir. La segunda es la convergencia: todas las definiciones de lo calculable que se propusieron en los años treinta y después, el cálculo lambda de Church, las funciones recursivas de Gödel y Herbrand, los sistemas de Post, y más tarde los lenguajes de programación, resultaron abarcar exactamente las mismas funciones. La tercera es la experiencia: en noventa años, nadie ha encontrado un procedimiento que todos reconozcan como mecánico y que no se pueda programar en una máquina de Turing.

Gödel, que había sido escéptico con las definiciones anteriores, aceptó la de Turing como la correcta, y en paráfrasis escribió más tarde que gracias a ella se podía dar una definición precisa de "sistema formal", y por tanto una formulación general de sus teoremas de incompletitud, válida para cualquier sistema efectivo. La conexión es directa: un sistema formal es efectivo, como pedía Hilbert, si una máquina de Turing puede comprobar sus demostraciones.

## 10. La objeción de Lovelace

En 1950 Turing publicó en la revista *Mind*, la misma del diálogo de Carroll de la clase 14, el artículo "Maquinaria computadora e inteligencia", donde propuso el juego de la imitación, hoy llamado prueba de Turing, y respondió a nueve objeciones contra la idea de que una máquina pudiera pensar. Una de ellas era la de Lovelace, de la que Turing citó la frase de la nota G. Su respuesta, en paráfrasis, tiene dos partes.

La primera es que la objeción puede reformularse como "una máquina nunca puede sorprendernos", y que eso es falso: las máquinas lo sorprendían a él con frecuencia, porque sus cálculos de lo que harían eran apresurados e inexactos. La segunda es más profunda. Turing sugirió que Lovelace no podía imaginar máquinas que aprendieran, que se modificaran a sí mismas a partir de la experiencia, como un niño que se educa. Una máquina así haría cosas que su programador no previó ni sabría prever, aunque cada paso siguiera reglas. Que la conducta esté determinada por reglas no implica que sea previsible para quien las escribió.

El problema de la detención da un fundamento preciso a esta respuesta. Si no hay un procedimiento general para predecir si un programa se detiene, tampoco lo hay para predecir, en general, lo que un programa hará. La frase de Lovelace, "puede hacer todo lo que sepamos ordenarle que haga", es verdadera en un sentido, el de que la máquina solo sigue sus instrucciones, y falsa en otro, el de que sabemos lo que esas instrucciones producirán. Un programa de unas pocas líneas, como el de la sucesión de Collatz de la sección 12, hace algo que nadie sabe predecir. Los sistemas actuales de aprendizaje automático, entrenados con datos y no programados regla por regla, hacen de esta discusión algo práctico, y la vuelven a plantear en el curso de filosofía de la mente.

## 11. Demostraciones que hace una computadora

El título del módulo incluye "la verificación por computadora", y la clase 13 dejó planteada una pregunta sobre una demostración de doscientos terabytes que ningún humano puede leer. Es el momento de volver a ella, con lo que Turing enseñó: una computadora es una máquina que sigue reglas, y sus resultados son tan fiables como las reglas, el programa y el mecanismo.

**El teorema de los cuatro colores.** En 1976 Kenneth Appel y Wolfgang Haken demostraron que todo mapa plano se puede colorear con cuatro colores sin que dos países vecinos tengan el mismo. La demostración reducía el problema a casi dos mil configuraciones que una computadora comprobó una por una, durante más de mil horas. En 1979 el filósofo Thomas Tymoczko sostuvo, en paráfrasis, que eso cambiaba el concepto de demostración: una demostración tradicional se puede recorrer y comprender, y esta no, así que nuestra confianza en el teorema se parece más a la confianza en un experimento que a la confianza en una deducción. Otros respondieron que siempre confiamos en algo que no comprobamos personalmente, como las tablas de logaritmos o los trabajos de otros matemáticos. En 2005, Georges Gonthier comprobó la demostración entera con un asistente de demostraciones, Coq, lo que trasladó la confianza del programa de Appel y Haken al núcleo pequeño del asistente.

**La conjetura de Kepler.** En 1998 Thomas Hales anunció una demostración, con ayuda de computadora, de que la manera más densa de apilar esferas es la de las naranjas en un mercado. Los revisores de la revista dijeron estar seguros al noventa y nueve por ciento. Hales dirigió entonces un proyecto, llamado Flyspeck, para verificarla formalmente con asistentes de demostraciones, que terminó en 2014.

**Los triples de Pitágoras.** En 2016, Marijn Heule, Oliver Kullmann y Victor Marek resolvieron con un resolvedor SAT, de la clase 13, la pregunta de si los números naturales se pueden pintar de dos colores sin que ningún triple de Pitágoras, como 3, 4, 5, quede de un solo color. La respuesta es que no: es posible hasta el 7824, e imposible a partir del 7825. La demostración ocupaba unos doscientos terabytes, pero fue comprobada por un programa verificador independiente, mucho más sencillo que el resolvedor.

Estos casos muestran que la pregunta de Lovelace se ha invertido. Ya no se trata de si la máquina puede originar verdades, sino de si podemos confiar en las que establece. La respuesta que se ha impuesto es la de Hilbert, en una versión práctica: confiar en un verificador pequeño, que comprueba pasos según reglas fijas, como pedía el programa de la clase 12. Gödel mostró que ese verificador no puede certificar su propia fiabilidad, y la Tortuga de Carroll que alguna regla hay que aceptar sin demostración. Pero entre la certeza absoluta, que no existe, y la confianza ciega, hay un terreno amplio, y en él se mueve la matemática actual.

## 12. Diagonales y sucesiones sin fin

El programa final hace tres cosas que resumen la clase. Primero, calcula los números de Bernoulli que Lovelace quería que la máquina analítica calculara, en su notación, en la que B1, B3, B5 y B7 corresponden a los que hoy se llaman B2, B4, B6 y B8. Segundo, implementa el argumento diagonal de Turing: dado cualquier "decisor" que intente predecir si un programa se detiene, construye un programa contrario que hace lo opuesto de lo que el decisor predice sobre él, y lo prueba con tres decisores. Los programas se representan con generadores de Python, que dan un paso cada vez que se les pide, y un programa que no termina se detecta, de manera provisional, porque sigue dando pasos después de diez mil. Tercero, ejecuta la sucesión de Collatz, un programa de cuatro líneas sobre el que nadie ha podido demostrar que se detenga para todos los números.

```python
# El programa de Lovelace: los números de Bernoulli, que la máquina debía calcular uno tras otro
from fractions import Fraction
from math import comb

def bernoulli(hasta):
    b = [Fraction(1)]
    for m in range(1, hasta + 1):
        b.append(-sum(comb(m + 1, k) * b[k] for k in range(m)) / (m + 1))
    return b

b = bernoulli(8)
for nombre, moderno in [("B1", 2), ("B3", 4), ("B5", 6), ("B7", 8)]:
    print(f"{nombre} de Lovelace = B{moderno} moderno = {b[moderno]}")

# El argumento de Turing: ningún programa decide, para todo programa, si se detiene
def contrario(decide):
    """Construye un programa que hace lo contrario de lo que 'decide' predice sobre él."""
    def programa():
        if decide(programa):        # si el decisor dice que se detiene...
            while True:             # ...da vueltas para siempre
                yield
        return                      # si dice que no se detiene, termina enseguida
        yield
    return programa

def se_detiene_en(programa, presupuesto=10_000):
    pasos = 0
    for _ in programa():
        pasos += 1
        if pasos == presupuesto:
            return False
    return True

decisores = {
    "dice siempre que sí": lambda p: True,
    "dice siempre que no": lambda p: False,
    "mira si el nombre es corto": lambda p: len(p.__name__) < 5,
}
for nombre, decide in decisores.items():
    p = contrario(decide)
    prediccion = decide(p)
    real = se_detiene_en(p)
    print(f"decisor que {nombre}: predice {'se detiene' if prediccion else 'no se detiene'};",
          f"el programa {'se detuvo' if real else 'sigue después de 10000 pasos'}; ¿acertó? {prediccion == real}")

# Un programa sencillo cuya detención para todo número nadie ha demostrado: la sucesión de Collatz
def collatz(n):
    pasos = 0
    while n != 1:
        n = n // 2 if n % 2 == 0 else 3 * n + 1
        pasos += 1
    return pasos

print("pasos hasta llegar a 1:", {n: collatz(n) for n in [6, 7, 27, 97]})
print("el máximo para n menor que 10000:", max(range(1, 10_000), key=collatz), "con", max(collatz(n) for n in range(1, 10_000)), "pasos")

# Salida:
# B1 de Lovelace = B2 moderno = 1/6
# B3 de Lovelace = B4 moderno = -1/30
# B5 de Lovelace = B6 moderno = 1/42
# B7 de Lovelace = B8 moderno = -1/30
# decisor que dice siempre que sí: predice se detiene; el programa sigue después de 10000 pasos; ¿acertó? False
# decisor que dice siempre que no: predice no se detiene; el programa se detuvo; ¿acertó? False
# decisor que mira si el nombre es corto: predice no se detiene; el programa se detuvo; ¿acertó? False
# pasos hasta llegar a 1: {6: 8, 7: 16, 27: 111, 97: 118}
# el máximo para n menor que 10000: 6171 con 261 pasos
```

Los números de Bernoulli coinciden con los que buscaba Lovelace: el B7 de su nota G, el último que su plan calculaba, es menos un treintavo. Los tres decisores fallan, y no por casualidad: el programa contrario se construye para que cada decisor se equivoque sobre él, sea cual sea su estrategia. El que dice siempre que sí predice que el contrario se detiene, y el contrario da vueltas sin fin. Los otros dos predicen que no se detiene, y el contrario termina enseguida. Cualquier otro decisor que escribiéramos fallaría igual, y eso es el teorema de Turing.

La sucesión de Collatz es el recordatorio de que la incertidumbre no es solo teórica. La regla es: si el número es par, divídelo entre dos; si es impar, multiplícalo por tres y suma uno; repite hasta llegar a 1. El 27 tarda 111 pasos, y entre los números menores que diez mil el que más tarda es el 6171, con 261. Se ha comprobado con computadoras que todos los números hasta cifras enormes llegan a 1, pero nadie sabe demostrar que todos lo hagan. Es un problema abierto desde 1937. Un programa de cuatro líneas, cuyas instrucciones entendemos por completo, hace algo que no sabemos predecir. Lovelace tenía razón en que la máquina solo hace lo que le ordenamos; lo que no podía saber es que, a veces, no sabemos qué le hemos ordenado.

Con esta clase termina el módulo 04. Empezó con Boole, que mostró que la lógica se puede calcular; siguió con Carroll, que mostró que el cálculo necesita reglas que no se justifican calculando; con Gödel, que mostró que ningún sistema de reglas captura toda la verdad aritmética; y termina con Turing, que mostró que ninguna máquina decide todo lo que se puede preguntar sobre las máquinas. El sueño de Leibniz, "calculemos", resultó posible y limitado a la vez: se puede calcular mucho más de lo que Leibniz imaginaba, y menos de lo que esperaba Hilbert.

## 13. Ejercicios

1. Describe con tus palabras los componentes de una máquina de Turing y explica por qué Turing supuso que el número de estados es finito.
2. Sigue a mano la máquina de sumar uno con la cinta 1, 0, 0, 1. ¿Qué resultado y cuántos pasos obtienes? Comprueba con el programa.
3. Sigue a mano el castor afanoso de dos estados de la sección 6 y anota la cinta después de cada uno de los seis pasos.
4. Explica qué es una máquina universal y qué relación tiene con una computadora actual.
5. Reconstruye el argumento diagonal del problema de la detención. ¿Dónde aparece la autorreferencia?
6. ¿Por qué la tesis de Church y Turing no es un teorema? ¿Qué razones hay para aceptarla?
7. Explica con tus palabras la objeción de Lovelace y las dos respuestas de Turing. ¿Cuál te parece más fuerte?
8. Escribe un decisor nuevo, distinto de los tres de la sección 12, y comprueba que el programa contrario lo engaña. ¿Podrías escribir uno que no fallara?
9. ¿Qué diferencia hay entre la confianza que tenemos en una demostración que hemos leído y la que tenemos en una demostración comprobada por una computadora? ¿Es una diferencia de grado o de clase?
10. Calcula con el programa cuántos pasos tarda en llegar a 1 la sucesión de Collatz que empieza en 871. ¿Qué te dice este ejemplo sobre la frase de Lovelace de que la máquina "puede hacer todo lo que sepamos ordenarle que haga"?

## 14. Respuestas razonadas

1. Una cinta dividida en casillas con símbolos de un alfabeto finito, una cabeza que lee una casilla, un conjunto finito de estados y una tabla que, para cada estado y símbolo, dice qué escribir, hacia dónde moverse y a qué estado pasar. Turing supuso finitos los estados porque una persona que calcula solo puede distinguir un número finito de estados mentales; si fueran infinitos, algunos serían tan parecidos que se confundirían.
2. La máquina avanza cuatro casillas, encuentra la vacía, retrocede, ve el 1 final, lo cambia por 0, ve el 0 siguiente, lo cambia por 1 y se detiene. Queda 1010, que es diez, nueve más uno. Son cuatro pasos a la derecha, uno de retroceso y dos de cambio: siete pasos.
3. Empezando en A con la cinta vacía: escribe 1 y pasa a B a la derecha (cinta 1_); en B lee vacío, escribe 1 y vuelve a A a la izquierda (11); en A lee 1, escribe 1 y pasa a B a la izquierda (_11); en B lee vacío, escribe 1 y pasa a A a la izquierda (111); en A lee vacío, escribe 1 y pasa a B a la derecha (1111); en B lee 1, escribe 1 y se detiene. Cuatro unos en seis pasos.
4. Es una máquina que, recibiendo la descripción de cualquier otra máquina y un dato, hace lo que esa otra máquina haría con el dato. Una computadora actual es una máquina universal: el programa es un dato en la memoria, y la misma máquina ejecuta cualquier programa.
5. Si hubiera un decisor D de la detención, se construye una máquina C que consulta a D sobre sí misma y hace lo contrario de lo que D predice. Si C se detiene, D dijo que no se detendría; si no se detiene, D dijo que sí. D falla con C. La autorreferencia está en que C recibe su propia descripción, igual que la oración de Gödel habla de su propio número.
6. Porque "procedimiento efectivo" es una noción intuitiva, no una definición matemática, y un teorema solo puede relacionar nociones definidas. Las razones para aceptarla son el análisis de Turing de lo que hace una persona que calcula, la coincidencia de todas las definiciones propuestas y la ausencia de contraejemplos.
7. Lovelace dice que la máquina no puede originar nada, solo hacer lo que se le ordena. Turing responde que las máquinas lo sorprenden a menudo, y que una máquina que aprende puede hacer cosas que su programador no previó. La segunda respuesta es más fuerte, porque la primera solo muestra que nuestros cálculos son apresurados, mientras que la segunda, apoyada en la indecidibilidad, muestra que seguir reglas no implica ser previsible.
8. Por ejemplo, un decisor que responda que sí cuando el texto `str(p)` tiene un número par de caracteres. Si predice que el contrario se detiene, el contrario da vueltas sin fin, y si predice que no, termina enseguida. No se puede escribir uno que no falle: el programa contrario se construye a partir del decisor, sea cual sea, para que el decisor se equivoque sobre él. Eso es lo que demuestra Turing.
9. La demostración leída la entendemos y la hemos comprobado nosotros; la de la computadora la aceptamos porque confiamos en el programa, en el verificador y en el hardware. Puede defenderse que es una diferencia de grado, porque también confiamos en lo que otros matemáticos comprobaron y en nuestra propia memoria, o de clase, porque una demostración que nadie puede recorrer no produce comprensión. Una posición intermedia es que la verificación formal con un núcleo pequeño acerca las dos clases de confianza.
10. La sucesión que empieza en 871 tarda 178 pasos en llegar a 1. Muestra que la frase de Lovelace es verdadera en un sentido y engañosa en otro: el programa hace exactamente lo que le ordenamos, pero no sabemos de antemano qué resultará de ello, y para algunos programas no sabemos ni siquiera si terminarán.

## 15. Conexión con la investigación

La teoría de la computabilidad fundada por Turing se ramificó en varias disciplinas. La **teoría de la complejidad** no pregunta qué se puede calcular, sino qué se puede calcular con recursos razonables de tiempo y memoria, y su problema central, si P es igual a NP, es uno de los grandes problemas abiertos de las matemáticas: pregunta, en esencia, si encontrar una solución es tan fácil como comprobarla. La **teoría de la computabilidad relativa** estudia los grados de incomputabilidad, es decir, cuánto más difícil es un problema que otro, y ha mostrado que entre los problemas computables y el de la detención hay una estructura infinita y muy complicada.

En filosofía, el **computacionalismo** sostiene que la mente es, en algún sentido, una máquina de Turing, y la discusión sobre los argumentos de Lucas y Penrose, de la clase 15, y sobre la objeción de Lovelace, sigue abierta en el contexto de los grandes modelos de lenguaje. En matemáticas, la colaboración que determinó en 2024 el castor afanoso de cinco estados es un ejemplo de un nuevo tipo de investigación, en la que aficionados y profesionales, coordinados en línea, verifican miles de casos con programas y comprueban la demostración final con un asistente de demostraciones. Es, de algún modo, el "calculemos" de Leibniz de la clase 12 realizado: muchas personas que, como él imaginaba, se sientan ante sus ábacos, que ahora son computadoras, resolviendo una pregunta matemática sin dejar lugar a la disputa, y sabiendo a la vez, gracias a Turing, que hay preguntas que ese procedimiento no podrá resolver nunca.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Menabrea, *Sketch of the Analytical Engine*, con las notas de Ada Lovelace (1843), en el Proyecto Gutenberg](https://www.gutenberg.org/ebooks/75107) — el artículo y las siete notas, con el diagrama de los números de Bernoulli (inglés).

**Gratuitos**

- [De Mol, "Turing Machines", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/turing-machine/) — definición, máquina universal, problema de la detención y variantes (inglés).
- [Copeland, "The Church-Turing Thesis", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/church-turing/) — la tesis, sus formulaciones y los malentendidos más comunes (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — los capítulos sobre el formalismo y sobre la filosofía de las matemáticas reciente discuten la computabilidad y sus consecuencias (inglés).
