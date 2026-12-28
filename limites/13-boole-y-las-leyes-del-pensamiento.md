---
title: "13 · Boole y las leyes del pensamiento"
layout: default
nav_order: 1
permalink: /limites/boole-y-las-leyes-del-pensamiento/
parent: "04 · Los límites de la demostración"
---
# 13 · Boole y las leyes del pensamiento: ¿es la lógica una parte del álgebra?

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** las clases 04 (Mill), 06 (Frege) y 12 (el programa de Hilbert).

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

El módulo 03 terminó con un sueño y su límite: Leibniz imaginó un cálculo en el que todo razonamiento correcto fuera una cuenta, Hilbert quiso convertir esa idea en el fundamento de las matemáticas, y Gödel y Turing mostraron que el sueño tiene un techo. Este módulo estudia de dónde viene la idea de que razonar es calcular, qué hay detrás de ella y dónde se detiene. Empieza con el primer matemático que realmente construyó un cálculo de la lógica: George Boole, un maestro de escuela autodidacta que en 1854 publicó *Una investigación de las leyes del pensamiento*. Boole mostró que las reglas de la lógica de Aristóteles se pueden escribir como ecuaciones, y que esas ecuaciones son las del álgebra ordinaria con una ley más: x² = x.

Las secciones 1 a 7 presentan a Boole, la idea de representar clases con letras, la ley especial de su álgebra y la manera en que convierte un silogismo en una cuenta. Haz el ejercicio de la sección 5 antes de correr el código. La sección 8 es la lectura: pasajes de los tres primeros capítulos de las *Leyes del pensamiento*, traducidos del inglés. Las secciones 9 a 12 tratan el destino del álgebra de Boole, desde Jevons hasta los circuitos de Shannon, y las preguntas filosóficas que deja abiertas: si las leyes de la lógica son leyes de la mente, y qué tiene que ver la lógica con el número.

## Qué aprenderás

- Situar a Boole en la historia de la lógica, entre Aristóteles, Leibniz y Frege.
- Representar clases y operaciones entre clases con símbolos algebraicos, como Boole.
- Explicar la ley x² = x, por qué solo la cumplen el 0 y el 1, y cómo Boole deriva de ella el principio de contradicción.
- Traducir silogismos a ecuaciones y comprobar su validez con los valores 0 y 1.
- Distinguir la "suma" de Boole, que exige clases disjuntas, de la disyunción inclusiva que se usa hoy.
- Implementar en Python el álgebra de Boole y un sumador binario construido solo con sus operaciones.
- Discutir la tesis de Boole de que las leyes de la lógica son leyes del pensamiento, y la crítica de Frege a esa tesis.

## 1. Boole

George Boole (1815–1864) nació en Lincoln, en Inglaterra, hijo de un zapatero aficionado a los instrumentos científicos. La familia no podía pagarle estudios universitarios, y Boole aprendió por su cuenta latín, griego, francés, alemán y matemáticas. A los dieciséis años ya enseñaba en una escuela para ayudar a mantener a sus padres, y a los diecinueve abrió la suya propia. En sus ratos libres leía a Lagrange y a Laplace, y empezó a publicar artículos de matemáticas en una revista de Cambridge. En 1844 la Royal Society le concedió su medalla por un trabajo sobre métodos algebraicos para resolver ecuaciones diferenciales.

En 1847 publicó un folleto, *El análisis matemático de la lógica*, en el que proponía tratar la lógica con los métodos del álgebra. Ese mismo año, Augustus De Morgan, profesor en Londres y amigo de Boole, publicó su *Lógica formal*, y los dos libros marcaron el comienzo de la lógica simbólica en Inglaterra. En 1849, a pesar de no tener un título universitario, Boole fue nombrado profesor de matemáticas en el recién fundado Queen's College de Cork, en Irlanda, donde pasó el resto de su vida. Allí escribió su obra mayor, *Una investigación de las leyes del pensamiento*, publicada en 1854.

Boole se casó en 1855 con Mary Everest, sobrina del geógrafo que dio nombre a la montaña, que después sería una educadora y escritora sobre la enseñanza de las matemáticas. Tuvieron cinco hijas, entre ellas Alicia Boole Stott, que hizo descubrimientos sobre los poliedros de cuatro dimensiones, y Ethel Lilian Voynich, que fue novelista. Boole murió en 1864, a los cuarenta y nueve años, de una neumonía.

## 2. Letras para las clases

La idea central de Boole es representar las clases de cosas con letras. La letra x puede representar "hombres", la letra y "cosas blancas", la letra z "europeos". Y las operaciones que hacemos con las clases cuando pensamos y hablamos se representan con las operaciones del álgebra.

**El producto.** Si x es "hombres" y y es "cosas blancas", el producto xy es la clase de las cosas que son a la vez hombres y blancas: los hombres blancos. Es lo que hoy llamamos la intersección de dos conjuntos. Como "hombres blancos" y "blancos hombres" son la misma clase, se cumple que xy = yx: el producto es conmutativo, como en el álgebra de los números.

**La suma.** Si x es "hombres" y y es "mujeres", la suma x + y es la clase de los hombres y las mujeres. Para Boole, la suma solo tiene sentido cuando las clases no tienen elementos comunes, como en este ejemplo. "Hombres europeos y mujeres europeas" es lo mismo que "hombres y mujeres europeos", así que z(x + y) = zx + zy: el producto se distribuye sobre la suma, otra vez como en el álgebra ordinaria.

**La resta.** La expresión x − y representa la clase x sin la clase y, cuando y está contenida en x: "los hombres excepto los asiáticos".

**El cero y el uno.** El símbolo 0 representa la clase vacía, "nada", y el 1 representa el universo, la clase de todas las cosas de las que se habla. Entonces 1 − x es la clase de las cosas que no son x: los "no hombres".

Hasta aquí, todo parece una coincidencia feliz: las leyes de las clases son las mismas que las de los números. Pero hay una diferencia, y Boole la vio como la clave de todo.

## 3. La ley x² = x

¿Qué clase representa xx, el producto de x por sí misma? Las cosas que son a la vez hombres y hombres, es decir, simplemente los hombres. Así que xx = x, o, con la notación del álgebra, **x² = x**. Boole lo ilustra con el lenguaje: decir "buenos, buenos hombres" es, salvo por el énfasis, lo mismo que decir "buenos hombres".

Esta ley no vale para los números en general: 3² es 9, no 3. Los únicos números que la cumplen son las soluciones de la ecuación x² = x, que son 0 y 1. Boole sacó de aquí una conclusión audaz. Si las leyes de la lógica son las leyes del álgebra más la ley x² = x, entonces la lógica es exactamente el álgebra de una cantidad que solo puede valer 0 o 1. Para razonar sobre clases basta calcular como si las letras fueran números que solo valen 0 o 1, y luego interpretar el resultado.

De la ley x² = x Boole deduce, con un cálculo de una línea, el principio que Aristóteles consideraba el más firme de todos: el de contradicción. Si x² = x, entonces x − x² = 0, es decir, x(1 − x) = 0. Ahora bien, 1 − x es la clase de las cosas que no son x, y el producto x(1 − x) es la clase de las cosas que son a la vez x y no x. La ecuación dice que esa clase es vacía: nada es a la vez hombre y no hombre. Lo que la metafísica tomaba como un axioma último aparece así como una consecuencia de una ley del álgebra.

## 4. Proposiciones como ecuaciones

Con estas herramientas, Boole traduce las proposiciones de la lógica tradicional a ecuaciones. Las cuatro proposiciones clásicas de Aristóteles se escriben, en una forma moderna cercana a la de Boole, así:

- **Todo x es y:** x(1 − y) = 0. No hay nada que sea x y no sea y.
- **Ningún x es y:** xy = 0. No hay nada que sea x y sea y.
- **Algún x es y:** xy ≠ 0. Hay algo que es x y es y.
- **Algún x no es y:** x(1 − y) ≠ 0.

Boole manejaba las dos últimas de otra manera, con un símbolo especial para "algunos", que hacía su sistema más complicado; la forma con "distinto de cero" es la que se usa hoy.

Un silogismo es entonces un sistema de ecuaciones, y su conclusión se obtiene eliminando el término medio, como se elimina una incógnita en el álgebra. Por ejemplo, el silogismo llamado Barbara dice: todo hombre es animal, todo animal es mortal; luego todo hombre es mortal. Con h, a y m para hombres, animales y mortales, las premisas son h(1 − a) = 0 y a(1 − m) = 0, y la conclusión es h(1 − m) = 0. Boole tenía un método general para eliminar símbolos de cualquier número de ecuaciones y obtener todo lo que se sigue de ellas sobre los símbolos restantes. Ese método, y no solo la notación, era para él lo esencial: la lógica tradicional tenía reglas para los silogismos, pero no un método para resolver problemas con muchas premisas y muchos términos.

## 5. Ejemplo a mano: el silogismo como cuenta

Haz este cálculo con papel y lápiz.

1. Escribe las premisas de Barbara como ecuaciones: h(1 − a) = 0 y a(1 − m) = 0.
2. Hay ocho maneras de dar a h, a y m los valores 0 o 1. Escríbelas todas.
3. Para cada una, calcula h(1 − a), a(1 − m) y h(1 − m).
4. Tacha las filas en que alguna premisa no da 0. ¿Qué vale h(1 − m) en las filas que quedan?
5. Haz lo mismo con el silogismo "todo hombre es mortal, todo perro es mortal; luego todo hombre es perro", con h, p y m. ¿Encuentras una fila en que las premisas dan 0 y la conclusión no?

En el primer caso quedan cuatro filas, y en todas h(1 − m) vale 0: la conclusión se sigue. En el segundo, la fila h = 1, p = 0, m = 1 cumple las dos premisas y no la conclusión: es un individuo que es hombre y mortal, pero no perro, y muestra que el silogismo es inválido. Fíjate en lo que acabas de hacer. Una fila de unos y ceros es una manera de describir una cosa posible: dice si esa cosa es hombre, animal o mortal. Comprobar todas las filas es comprobar todas las clases de cosas posibles. Por eso el cálculo con 0 y 1 alcanza para decidir la validez de un silogismo.

## 6. Ejemplo en Python sin dependencias

El programa representa clases de un universo pequeño como funciones que dan 1 a los individuos de la clase y 0 a los demás. Con esa representación, el producto de Boole es la intersección y 1 − x es la clase contraria. Después comprueba la ley x² = x y el principio de contradicción para cada individuo, busca qué enteros cumplen x² = x, y verifica las leyes del álgebra de Boole para todas las combinaciones de 0 y 1.

```python
# Boole: clases como símbolos que solo valen 0 o 1, y el álgebra que resulta
from itertools import product

# Un universo pequeño y algunas clases dentro de él
universo = ["Ana", "Beto", "Carla", "Diego", "Elena", "Fermín"]
hombres  = {"Beto", "Diego", "Fermín"}
europeos = {"Carla", "Diego", "Elena"}

def como_funcion(clase):                 # x(individuo) = 1 si está en la clase, 0 si no
    return {i: int(i in clase) for i in universo}

x, z = como_funcion(hombres), como_funcion(europeos)
xz = {i: x[i] * z[i] for i in universo}                    # producto: intersección
no_x = {i: 1 - x[i] for i in universo}                     # 1 - x: la clase contraria
print("xz (hombres europeos):", [i for i in universo if xz[i]])
print("1 - x (no hombres):", [i for i in universo if no_x[i]])
print("x·x = x para cada individuo:", all(x[i] * x[i] == x[i] for i in universo))
print("x(1 - x) = 0 para cada individuo:", all(x[i] * (1 - x[i]) == 0 for i in universo))

# ¿Qué números cumplen la ley de Boole x² = x?
print("soluciones enteras de x² = x entre -5 y 5:", [n for n in range(-5, 6) if n * n == n])

# Las leyes del álgebra de Boole, comprobadas para todos los valores 0 y 1
leyes = {
    "xy = yx": lambda x, y, z: x * y == y * x,
    "z(x + y) = zx + zy": lambda x, y, z: z * (x + y) == z * x + z * y,
    "x² = x": lambda x, y, z: x * x == x,
    "x(1 - x) = 0": lambda x, y, z: x * (1 - x) == 0,
    "x + x = x (falla)": lambda x, y, z: x + x == x,
}
for nombre, ley in leyes.items():
    print(f"{nombre}: {all(ley(*v) for v in product([0, 1], repeat=3))}")

# Salida:
# xz (hombres europeos): ['Diego']
# 1 - x (no hombres): ['Ana', 'Carla', 'Elena']
# x·x = x para cada individuo: True
# x(1 - x) = 0 para cada individuo: True
# soluciones enteras de x² = x entre -5 y 5: [0, 1]
# xy = yx: True
# z(x + y) = zx + zy: True
# x² = x: True
# x(1 - x) = 0: True
# x + x = x (falla): False
```

El producto de "hombres" y "europeos" da la clase que tiene solo a Diego, el único hombre europeo del universo. La clase contraria a los hombres tiene a Ana, Carla y Elena. Las leyes x² = x y x(1 − x) = 0 se cumplen para cada individuo, y entre los enteros del −5 al 5 solo el 0 y el 1 cumplen x² = x, como dice Boole. La última línea muestra el límite de la analogía: la ley x + x = x, que diría que "hombres o hombres" es lo mismo que "hombres", no vale en la aritmética de Boole, porque 1 + 1 es 2. Por eso Boole exigía que la suma solo se aplicara a clases sin elementos comunes, y por eso sus sucesores cambiaron la definición de la suma, como se verá en la sección 9.

## 7. Por qué importa para programar

Cada vez que un programa evalúa una condición, está usando el álgebra de Boole, y por eso el tipo de datos de los valores verdadero y falso se llama "booleano" en casi todos los lenguajes.

**Condiciones y leyes.** Las leyes de Boole son reglas de transformación de condiciones. La conmutatividad dice que `a and b` es lo mismo que `b and a`; la ley x² = x dice que `a and a` es lo mismo que `a`; el principio de contradicción dice que `a and not a` es siempre falso. Los compiladores usan estas leyes para simplificar las condiciones, y los programadores para refactorizar código sin cambiar lo que hace. Una diferencia práctica: en Python y en muchos lenguajes, `and` y `or` evalúan de izquierda a derecha y se detienen en cuanto conocen el resultado, así que el orden sí importa cuando la segunda condición tiene efectos o puede fallar.

**Bits y máscaras.** Los operadores de bits de Python, como `&` para el producto y `^` para el o exclusivo, aplican el álgebra de Boole a cada bit de un entero por separado. Un conjunto de hasta 64 elementos se puede representar con un solo entero de 64 bits, y la intersección de dos conjuntos es un solo `&`. Esta técnica, que se usa en bases de datos, en motores de ajedrez y en sistemas de permisos, es la representación de Boole de una clase como una función que vale 0 o 1 en cada individuo.

**Circuitos.** Los procesadores están hechos de puertas lógicas que calculan productos, sumas y negaciones de Boole sobre señales eléctricas. El programa de la sección 9 construye un sumador binario solo con esas operaciones. Un procesador moderno contiene miles de millones de estas puertas.

**Consultas.** Una consulta a una base de datos o a un buscador, como "documentos que contengan filosofía y matemáticas pero no Kant", es una expresión del álgebra de Boole sobre clases de documentos. La lógica de Boole fue, en su origen, una lógica de clases, y así se sigue usando.

## 8. Lectura: Boole, Una investigación de las leyes del pensamiento

**Contexto.** El libro de Boole tiene veintidós capítulos. Los primeros quince tratan de la lógica y los siguientes de la teoría de la probabilidad, que Boole quería fundar sobre su lógica; el último trata de la constitución del intelecto. Los pasajes traducidos son del capítulo I, donde Boole explica el propósito de la obra, del capítulo II, donde introduce los signos y sus leyes, y del capítulo III, donde deriva el principio de contradicción. Los números de los párrafos son los de Boole. Donde Boole escribe una fórmula, la traducción la conserva. El "dictum de Aristóteles", "de omni et nullo", es el principio de que lo que se dice de todos los miembros de una clase se dice de cada uno, y lo que se niega de todos se niega de cada uno.

> 1. El propósito del tratado que sigue es investigar las leyes fundamentales de aquellas operaciones de la mente por las cuales se realiza el razonamiento; darles expresión en el lenguaje simbólico de un cálculo, y sobre este fundamento establecer la ciencia de la lógica y construir su método; hacer de ese método la base de un método general para la aplicación de la doctrina matemática de las probabilidades; y, finalmente, recoger de los diversos elementos de verdad que salgan a la luz en el curso de estas investigaciones algunos indicios probables sobre la naturaleza y la constitución de la mente humana. […]
>
> 4. […] El conocimiento de las leyes de la mente no requiere como base una extensa colección de observaciones. La verdad general se ve en el caso particular, y no se confirma por la repetición de casos. Podemos ilustrar esta posición con un ejemplo evidente. Puede ser una cuestión si la fórmula de razonamiento llamada el dictum de Aristóteles, "de omni et nullo", expresa una ley primaria del razonamiento humano o no; pero no es una cuestión que expresa una verdad general de la lógica. Ahora bien, esa verdad se manifiesta en toda su generalidad por la reflexión sobre un solo caso de su aplicación. […]
>
> 6. […] Hay no solo una estrecha analogía entre las operaciones de la mente en el razonamiento general y sus operaciones en la ciencia particular del álgebra, sino que hay, en una medida considerable, un acuerdo exacto en las leyes por las que se conducen las dos clases de operaciones. […] Hasta cierto punto, estos elementos [los signos] son arbitrarios. Su interpretación es puramente convencional: se nos permite emplearlos en el sentido que queramos. Pero este permiso está limitado por dos condiciones indispensables: primero, que nunca nos apartemos, en el mismo proceso de razonamiento, del sentido una vez establecido por convención; segundo, que las leyes por las que se conduce el proceso se funden exclusivamente en ese sentido o significado fijo de los símbolos empleados. […] [Las investigaciones de este libro] muestran esas leyes como idénticas en su forma a las leyes de los símbolos generales del álgebra, con esta sola adición: que los símbolos de la lógica están sujetos además a una ley especial, a la que los símbolos de cantidad, en cuanto tales, no están sujetos. […]
>
> II, 9. Como la combinación de dos símbolos literales en la forma xy expresa toda la clase de objetos a la que son aplicables a la vez los nombres o cualidades representados por x y por y, se sigue que, si los dos símbolos tienen exactamente el mismo significado, su combinación no expresa más de lo que expresaría cualquiera de los dos tomado solo. En ese caso tendríamos, por tanto, xy = x. Pero como se supone que y tiene el mismo significado que x, podemos sustituirla por x en la ecuación anterior, y obtenemos así xx = x. Ahora bien, en el álgebra común la combinación xx se representa más brevemente por x². […] Decir "bueno, bueno", con respecto a cualquier sujeto, aunque sea un pleonasmo engorroso e inútil, es lo mismo que decir "bueno". […]
>
> II, 15. […] Hemos visto que los símbolos de la lógica están sujetos a la ley especial x² = x. Ahora bien, de los símbolos del número solo hay dos, a saber, 0 y 1, que estén sujetos a la misma ley formal. Sabemos que 0² = 0 y que 1² = 1; y la ecuación x² = x, considerada como algebraica, no tiene otras raíces que 0 y 1. […] Concibamos, pues, un álgebra en la que los símbolos x, y, z, etcétera, admitan indiferentemente los valores 0 y 1, y solo estos valores. Las leyes, los axiomas y los procesos de esa álgebra serán idénticos, en toda su extensión, a las leyes, los axiomas y los procesos de un álgebra de la lógica. Solo la diferencia de interpretación las separará. Sobre este principio se establece el método de la obra que sigue. […]
>
> III, 15. Proposición IV. Aquel axioma de los metafísicos que se llama el principio de contradicción, y que afirma que es imposible que un ser posea una cualidad y al mismo tiempo no la posea, es una consecuencia de la ley fundamental del pensamiento cuya expresión es x² = x. Escribamos esta ecuación en la forma x − x² = 0, de donde tenemos x(1 − x) = 0. […] Demos, para simplificar, al símbolo x la interpretación particular de "hombres"; entonces 1 − x representará la clase de los "no hombres". Ahora bien, el producto formal de las expresiones de dos clases representa la clase de individuos que es común a ambas. Por tanto, x(1 − x) representará la clase cuyos miembros son a la vez "hombres" y "no hombres", y la ecuación expresa así el principio de que una clase cuyos miembros sean a la vez hombres y no hombres no existe. […] Lo que se ha considerado comúnmente como el axioma fundamental de la metafísica no es sino la consecuencia de una ley del pensamiento, matemática en su forma. Quiero llamar también la atención sobre la circunstancia de que la ecuación en que se expresa esa ley fundamental del pensamiento es una ecuación de segundo grado. […] Es una consecuencia del hecho de que la ecuación fundamental del pensamiento sea de segundo grado que realicemos la operación de análisis y clasificación por división en pares de opuestos, o, como se dice técnicamente, por dicotomía.
>
> — George Boole, *An Investigation of the Laws of Thought*, Londres, Walton and Maberly, 1854, capítulo I, párrafos 1, 4 y 6; capítulo II, párrafos 9 y 15; capítulo III, párrafo 15 (traducción propia desde el inglés)

**Preguntas guía.**

1. ¿Qué cuatro propósitos enumera Boole en el primer párrafo? ¿Cuál de ellos te parece más ambicioso?
2. Boole dice que las leyes de la mente se ven "en el caso particular" y no se confirman por la repetición de casos. ¿Qué diría Mill, de la clase 04? ¿Y Poincaré, de la clase 08, sobre la inducción?
3. ¿Qué dos condiciones pone Boole al uso convencional de los signos? Compáralas con lo que Frege pedía a las definiciones en la clase 10.
4. Reconstruye el argumento de Boole para la ley x² = x. ¿Es una demostración, o una observación sobre el lenguaje?
5. Boole dice que la dicotomía, la división en pares de opuestos, es consecuencia de que la ecuación fundamental sea de segundo grado. ¿Te convence? ¿Qué significaría una lógica con una ecuación de tercer grado?

**Comentario.** El primer párrafo muestra que el libro de Boole no es solo un libro de lógica. Su título habla de leyes del pensamiento, y su último propósito es aprender algo sobre la mente humana. Para Boole, las leyes de la lógica son leyes de cómo pensamos cuando razonamos bien, y estudiarlas es una parte de la ciencia de la mente. Por eso el libro termina con un capítulo sobre la constitución del intelecto. Esta tesis es la que Frege, en la clase 06, llamaría psicologismo, y la que rechazaría con toda su energía: las leyes de la lógica no describen cómo pensamos, sino cómo hay que pensar para llegar a la verdad, y no dependen de la constitución de ninguna mente.

El párrafo 4 matiza la posición de Boole y la aleja de la de Mill. Si las leyes de la mente fueran como las de la naturaleza, generalizaciones a partir de muchos casos, serían solo probables. Boole sostiene que no es así: la verdad general se ve en un solo caso, como cuando se entiende que un silogismo es válido, y ver más casos no la hace más segura. Esta es una posición más cercana a la de Kant que a la de Mill, aunque Boole no lo dice, y es interesante compararla con la de Poincaré sobre la inducción matemática.

El párrafo 6 es el corazón del método. Boole no dice que la lógica sea una parte del álgebra de los números, sino que las leyes de la lógica y las del álgebra tienen la misma forma, con una sola excepción. El acuerdo es formal, y Boole insiste en que los dos dominios de interpretación permanecen separados. Esta idea, que una misma estructura de símbolos y leyes puede tener interpretaciones distintas, es la que Hilbert, en la clase 10, convertiría en el principio del método axiomático. Las dos condiciones que Boole pone al uso de los signos, mantener fijo su sentido y fundar las reglas solo en ese sentido, son una versión temprana de lo que la lógica moderna llama la semántica de un lenguaje formal.

La deducción del principio de contradicción, en el capítulo III, es la parte más audaz y la más discutible. Boole presenta el principio que Aristóteles consideraba el más firme de todos, el que no puede demostrarse porque cualquier demostración lo supone, como una consecuencia de una ecuación algebraica. Pero la ecuación x² = x se justificó por una observación sobre el significado del producto de clases, y esa observación ya supone que una clase es una clase, y no otra cosa. El cálculo no demuestra el principio de contradicción desde fuera de la lógica, sino que muestra que, en el álgebra de Boole, el principio y la ley x² = x son equivalentes. Lo cual es, de todos modos, una observación profunda. Y la especulación final, sobre una lógica de tercer grado que no podemos concebir, muestra a un Boole que, como Hilbert con sus geometrías, ya pensaba en sistemas de leyes distintos de los que de hecho rigen.

## 9. De Boole a Shannon

El álgebra de Boole tuvo un destino curioso. Los filósofos de su tiempo la consideraron casi siempre una curiosidad, y los matemáticos tardaron en verla como una rama del álgebra. Pero varias personas la transformaron en lo que hoy usamos.

**Jevons y la suma inclusiva.** William Stanley Jevons, economista y lógico inglés, criticó en 1864 la exigencia de Boole de que la suma solo se aplicara a clases sin elementos comunes, y propuso entender "x o y" de manera inclusiva: las cosas que son x, o y, o ambas. Con esta definición se cumple la ley x + x = x, y desaparece la extraña asimetría entre el producto y la suma. En 1869 Jevons construyó incluso una máquina, el "piano lógico", que resolvía problemas de lógica de clases con teclas y varillas.

**Peirce y Schröder.** Charles Sanders Peirce, en Estados Unidos, y Ernst Schröder, en Alemania, desarrollaron en las décadas de 1870 a 1890 el álgebra de la lógica hasta convertirla en una teoría completa, que incluía las relaciones además de las clases. Peirce observó también, en una carta de 1886, que las operaciones lógicas se podían realizar con circuitos eléctricos. La observación quedó sin consecuencias durante medio siglo.

**Shannon y los circuitos.** En 1937 Claude Shannon, un estudiante del Instituto Tecnológico de Massachusetts, escribió una tesis de maestría que se publicó al año siguiente con el título "Un análisis simbólico de los circuitos de relés y de conmutación". En ella mostró que los circuitos hechos de interruptores se describen exactamente con el álgebra de Boole: un interruptor cerrado es un 1, uno abierto un 0, dos interruptores en serie son un producto, dos en paralelo una suma. Con esa observación, el diseño de circuitos se convirtió en un problema de álgebra, y el álgebra de Boole se convirtió en el lenguaje de la electrónica digital.

El programa siguiente hace las dos cosas de este capítulo de la historia. Primero comprueba silogismos con el método de la sección 5, buscando contraejemplos entre todas las combinaciones de 0 y 1. Después define la disyunción inclusiva de Jevons y la disyunción exclusiva con la aritmética de Boole, y con ellas construye un sumador de números binarios, como los que hay en un procesador.

```python
# De Boole a los circuitos: silogismos como ecuaciones y un sumador hecho solo de 0 y 1
from itertools import product

# "Todo x es y" se escribe x(1 - y) = 0: no hay nada que sea x y no sea y
def todo(x, y):
    return x * (1 - y) == 0

# Barbara: todo hombre es animal, todo animal es mortal; luego todo hombre es mortal
casos = list(product([0, 1], repeat=3))
contraejemplos = [(h, a, m) for h, a, m in casos if todo(h, a) and todo(a, m) and not todo(h, m)]
print("Barbara:", "válido" if not contraejemplos else contraejemplos)
# Un silogismo inválido: todo hombre es mortal, todo perro es mortal; luego todo hombre es perro
malos = [(h, p, m) for h, p, m in casos if todo(h, m) and todo(p, m) and not todo(h, p)]
print("silogismo inválido, contraejemplo:", malos[0])

# Operaciones escritas con la aritmética de Boole
def y(a, b):  return a * b
def o(a, b):  return a + b - a * b       # para clases que pueden solaparse
def ox(a, b): return a + b - 2 * a * b   # "o exclusivo": una u otra, no las dos

def sumar(bits_a, bits_b):               # cifras binarias, de la menos a la más significativa
    resultado, lleva = [], 0
    for a, b in zip(bits_a, bits_b):
        resultado.append(ox(ox(a, b), lleva))
        lleva = o(y(a, b), y(lleva, ox(a, b)))
    return resultado + [lleva]

def a_bits(n, k):  return [(n >> i) & 1 for i in range(k)]
def a_numero(bits): return sum(b << i for i, b in enumerate(bits))

print("11 + 6 =", a_numero(sumar(a_bits(11, 4), a_bits(6, 4))))
errores = sum(a_numero(sumar(a_bits(m, 4), a_bits(n, 4))) != m + n for m in range(16) for n in range(16))
print("sumas de 4 cifras binarias comprobadas: 256, errores:", errores)

# Salida:
# Barbara: válido
# silogismo inválido, contraejemplo: (1, 0, 1)
# 11 + 6 = 17
# sumas de 4 cifras binarias comprobadas: 256, errores: 0
```

Barbara resulta válido, porque ninguna combinación de 0 y 1 cumple las premisas sin cumplir la conclusión. El silogismo inválido tiene un contraejemplo, h = 1, p = 0, m = 1, que es el de la sección 5. El sumador está hecho solo de las tres operaciones de Boole escritas con productos, sumas y restas de ceros y unos: la disyunción inclusiva es a + b − ab, que vale 1 si a o b valen 1, y la exclusiva es a + b − 2ab, que vale 1 si exactamente uno de los dos vale 1. Con ellas, el programa suma 11 y 6 y obtiene 17, y comprueba sin errores las 256 sumas de dos números de cuatro cifras binarias. Lo que hace un procesador cuando suma es, literalmente, esta cuenta.

## 10. ¿Son leyes del pensamiento?

El título del libro de Boole plantea una pregunta que la filosofía de la lógica sigue discutiendo: ¿de qué son leyes las leyes de la lógica?

**Leyes de la mente.** Para Boole, como para muchos lógicos del siglo XIX, son leyes de las operaciones de la mente cuando razona. Esto explica por qué podemos conocerlas reflexionando sobre un solo caso: son leyes de nuestra propia actividad, que conocemos desde dentro. Pero tiene un problema evidente, que la psicología del siglo XX confirmaría con experimentos: la gente razona mal con mucha frecuencia. Si las leyes de la lógica fueran leyes de cómo pensamos, los errores de razonamiento serían imposibles, o las leyes tendrían excepciones.

**Leyes de la verdad.** Frege, en el prólogo de sus *Leyes fundamentales de la aritmética* de 1893, propuso otra respuesta. Las leyes de la lógica no son leyes de cómo pensamos, sino leyes de la verdad: dicen qué se sigue de qué, independientemente de que alguien lo piense. Son normas para el pensamiento solo de manera indirecta: quien quiera llegar a la verdad tiene que respetarlas, pero no describen cómo piensa la gente, del mismo modo que las leyes de la geometría no describen cómo dibuja la gente. Esta respuesta es la que adoptó la mayor parte de la lógica del siglo XX.

**Leyes de las estructuras.** La respuesta de Boole tenía, sin embargo, otra cara, que es la que sobrevivió. Si las leyes de la lógica son idénticas en su forma a las de un álgebra con dos valores, entonces la lógica es el estudio de una estructura matemática, que puede tener muchas interpretaciones: clases, proposiciones, circuitos, conjuntos de bits. Desde este punto de vista, que la teoría de las álgebras de Boole desarrolló en el siglo XX, la pregunta de si son leyes de la mente o de la verdad pierde importancia. Son leyes de una estructura, y la mente, los circuitos y las proposiciones son algunos de sus modelos.

## 11. Lógica y número

La relación que Boole encontró entre la lógica y el álgebra plantea una pregunta que conecta este curso de principio a fin. Para Frege, en la clase 06, la aritmética era una parte de la lógica: los números se definen con conceptos lógicos. Para Boole, en cierto sentido, ocurría lo contrario: la lógica era una parte, o al menos un caso especial, del álgebra, la de una cantidad que solo vale 0 o 1. Las dos tesis no se contradicen exactamente, porque hablan de cosas distintas: Frege de la naturaleza de los números, y Boole de la forma de las leyes. Pero muestran que la relación entre la lógica y la matemática no es tan simple como suponían los logicistas.

Hay una manera moderna de ver esta relación que habría interesado a los dos. La lógica de enunciados de Boole es la de un álgebra con dos elementos, y la lógica intuicionista de Brouwer, en la clase 11, es la de otras álgebras, las de Heyting, que tienen más elementos. Cada tipo de álgebra da una lógica, y cada lógica corresponde a un tipo de álgebra. Esta correspondencia, que se estudia en la llamada lógica algebraica, es la realización más completa de la idea de Boole: no hay una sola lógica que el álgebra imita, sino una familia de lógicas que son álgebras.

## 12. Boole en el mapa

Boole está en el origen de dos de las tradiciones que este curso ha seguido. Por un lado, la de la lógica formal: Frege leyó a Boole y criticó que su lógica fuera solo una lógica de clases, sin cuantificadores ni relaciones, y construyó la suya para superarla; Peirce, Schröder y después Löwenheim y Skolem desarrollaron la lógica algebraica que viene directamente de Boole. Por otro lado, la de la computación: Leibniz soñó un cálculo del razonamiento, Boole construyó el primero que funciona para una parte de la lógica, Shannon lo convirtió en electrónica, y Turing, en la clase 16, definirá qué puede calcular cualquier máquina. La clase siguiente plantea una pregunta que el cálculo de Boole deja abierta: si razonar es aplicar reglas, ¿qué nos obliga a aceptar las reglas?

## 13. Ejercicios

1. Con x para "hombres", y para "cosas blancas" y z para "europeos", escribe con símbolos de Boole: "hombres blancos europeos", "europeos que no son hombres", "cosas blancas que no son europeas".
2. Explica con tus palabras por qué la ley x² = x vale para las clases pero no para los números en general.
3. Deduce, como Boole, el principio de contradicción a partir de x² = x. ¿Qué interpretación tiene cada paso?
4. Escribe como ecuaciones de Boole las premisas y la conclusión del silogismo "ningún reptil tiene pelo, todas las serpientes son reptiles; luego ninguna serpiente tiene pelo". Comprueba su validez con las ocho combinaciones de 0 y 1.
5. ¿Por qué Boole exigía que en x + y las clases x e y no tuvieran elementos comunes? Da un ejemplo en que, sin esa condición, la suma de Boole daría un resultado sin interpretación.
6. Comprueba que la disyunción inclusiva a + b − ab vale 0 solo cuando a y b valen 0, y que la exclusiva a + b − 2ab vale 1 solo cuando a y b son distintos.
7. Calcula a mano, con el sumador de la sección 9, la suma de 5 y 3 en binario. Escribe la cifra y el acarreo en cada paso.
8. Boole dice que las leyes de la mente se ven en un solo caso. Da un ejemplo de un razonamiento cuya validez veas así, y otro de una verdad que solo aprendas por la repetición de casos.
9. Explica la diferencia entre la tesis de Boole de que las leyes de la lógica son leyes del pensamiento y la de Frege de que son leyes de la verdad.
10. Boole sugiere que con una ecuación fundamental de tercer grado, x³ = x, la mente clasificaría en tres. ¿Qué números cumplen x³ = x? ¿Por qué dice Boole que esa ecuación no tiene interpretación en su sistema?

## 14. Respuestas razonadas

1. "Hombres blancos europeos" es xyz. "Europeos que no son hombres" es z(1 − x). "Cosas blancas que no son europeas" es y(1 − z).
2. Porque xx representa la clase de las cosas que son x y también x, que es la misma clase x. En los números, multiplicar por sí mismo cambia el número, salvo para 0 y 1, que son las únicas soluciones de x² = x.
3. De x² = x se pasa a x − x² = 0, restando x² de los dos lados, y de ahí a x(1 − x) = 0, sacando factor común. La primera ecuación dice que lo que es x y x es x; la última, que la clase de lo que es x y no es x está vacía. El principio de contradicción dice exactamente esto último.
4. Con r, p y s para reptiles, cosas con pelo y serpientes: las premisas son rp = 0 y s(1 − r) = 0, y la conclusión es sp = 0. Si s = 1 y p = 1, la segunda premisa exige r = 1, y entonces rp = 1, que viola la primera. Así que ninguna combinación cumple las premisas con sp = 1, y el silogismo es válido.
5. Porque en su aritmética 1 + 1 es 2, y no hay ninguna clase que corresponda a 2. Si x es "hombres" y y es "cosas blancas", para un hombre blanco x + y valdría 2, que no se puede interpretar como "pertenece" o "no pertenece". Exigir que las clases sean disjuntas evita que aparezca ese 2.
6. Si a = b = 0, a + b − ab vale 0; si alguno vale 1 y el otro 0, vale 1; si los dos valen 1, vale 1 + 1 − 1 = 1. Para la exclusiva: con 0 y 0 da 0, con 1 y 1 da 1 + 1 − 2 = 0, y con valores distintos da 1.
7. 5 es 101 y 3 es 011 en binario; de la cifra menos significativa a la más: 1 + 1 da cifra 0 y acarreo 1; 0 + 1 con acarreo 1 da cifra 0 y acarreo 1; 1 + 0 con acarreo 1 da cifra 0 y acarreo 1; y el acarreo final es 1. El resultado es 1000, es decir, 8.
8. La validez de "si todo A es B y todo B es C, todo A es C" se ve en un solo caso, entendiendo por qué funciona. Que el agua hierve a cien grados a nivel del mar se aprende por la repetición de observaciones, y podría ser de otro modo.
9. Para Boole, las leyes de la lógica describen cómo opera la mente cuando razona, y su estudio es una parte de la ciencia de la mente. Para Frege, dicen qué se sigue de qué, independientemente de que alguien lo piense, y son normas para el pensamiento, pero no descripciones de él. Si alguien razona mal, Boole tendría que decir que su mente no siguió sus leyes; Frege diría que esa persona no respetó leyes que valen de todos modos.
10. Las soluciones de x³ = x son 0, 1 y −1. Boole dice que la ecuación no tiene interpretación porque, al factorizarla, aparecen los factores 1 + x y −1 − x, que no corresponden a ninguna clase: no se puede sumar una clase al universo, y −1 no cumple la ley x(1 − x) = 0 que cumplen todas las clases.

## 15. Conexión con la investigación

El álgebra de Boole es hoy una teoría matemática completa. El teorema de representación de Marshall Stone, de 1936, muestra que toda álgebra de Boole es, en esencia, un álgebra de subconjuntos de un espacio topológico, lo que conecta la lógica de Boole con la topología. La **lógica algebraica**, que estudia las lógicas a través de sus álgebras, se ha extendido a las lógicas intuicionistas, modales y de muchos valores.

En informática, el **problema de satisfacibilidad booleana**, que pregunta si una fórmula de Boole tiene una asignación de 0 y 1 que la haga verdadera, fue el primer problema que Stephen Cook demostró NP-completo, en 1971. Los programas que lo resuelven, llamados resolvedores SAT, son hoy capaces de manejar fórmulas con millones de variables y se usan para verificar circuitos, planificar tareas y resolver problemas matemáticos. En 2016, un resolvedor SAT resolvió un problema de la teoría de Ramsey sobre los triples de Pitágoras, con una demostración de doscientos terabytes que plantea preguntas filosóficas nuevas sobre qué es una demostración que ningún humano puede leer. La clase 16 vuelve a esa pregunta.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Boole, *An Investigation of the Laws of Thought*, en el Proyecto Gutenberg](https://www.gutenberg.org/ebooks/15114) — el libro completo, en PDF y en TeX (inglés).

**Gratuitos**

- [Burris, "George Boole", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/boole/) — la vida de Boole y una exposición detallada de su álgebra, con sus diferencias respecto del álgebra de Boole moderna (inglés).
- [O'Connor y Robertson, "George Boole", *MacTutor History of Mathematics*](https://mathshistory.st-andrews.ac.uk/Biographies/Boole/) — biografía (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — el capítulo sobre el logicismo sitúa a Frege frente a la lógica algebraica de su tiempo (inglés).
