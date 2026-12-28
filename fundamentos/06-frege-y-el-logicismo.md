---
title: "06 · Frege y el logicismo"
layout: default
nav_order: 2
permalink: /fundamentos/frege-y-el-logicismo/
parent: "02 · La crisis de los fundamentos"
---
# 06 · Frege y el logicismo: ¿qué es el número cero?

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** las clases 03 (Kant), 04 (Mill) y 05 (Cantor).

**Herramientas:** papel y lápiz; unos cuantos objetos para emparejar, como cucharas y tazas; Python recomendado.

## Cómo leer esta clase

Kant pensaba que la aritmética necesita la intuición del tiempo; Mill, que es una generalización de la experiencia con guijarros. Gottlob Frege sostuvo que las dos respuestas están equivocadas por la misma razón: confunden los números con algo que se ve, se imagina o se toca. Para Frege la aritmética es lógica pura. Sus verdades se siguen de definiciones por leyes lógicas, sin ninguna intuición ni experiencia, y los números son objetos lógicos, tan objetivos como la Luna pero sin lugar en el espacio.

Para probarlo, Frege tenía que hacer algo que nadie había hecho: definir el número. No el 2 o el 3 en particular, sino qué es un número en general, de manera que el 0, el 1 y el siguiente de cada número quedaran definidos con conceptos puramente lógicos. *Los fundamentos de la aritmética*, de 1884, es el libro donde propuso esa definición. Es uno de los libros más claros y más ingeniosos de la historia de la filosofía, y también el comienzo de la filosofía analítica.

Las secciones 1 a 7 explican las tres ideas de Frege: que una afirmación de número dice algo de un concepto, que el número se define mediante la correspondencia uno a uno, y que los números son extensiones de conceptos. Haz el ejercicio de emparejar de la sección 5 antes de correr el código. La sección 8 es la lectura, una selección de *Los fundamentos* traducida del alemán. Las secciones 9 a 12 presentan las dificultades de la definición, el problema de Julio César y la herencia de Frege, que la clase 07 completa con la paradoja que derribó su sistema.

## Qué aprenderás

- Exponer los tres principios metodológicos de *Los fundamentos de la aritmética*.
- Explicar por qué, según Frege, "Venus tiene cero lunas" dice algo de un concepto y no de un montón de cosas.
- Enunciar el principio de Hume y la definición de número como extensión del concepto "equinumeroso con F".
- Reconstruir las definiciones de Frege del 0 y del 1.
- Comprobar con un programa, en un universo finito, que la definición de Frege satisface el principio de Hume, y ver por qué un universo finito no basta.
- Explicar la tesis de Frege de que las verdades aritméticas son analíticas en un sentido nuevo, "como la planta en la semilla".
- Reconocer el papel de las extensiones en la definición y por qué ahí está el punto débil que explotará la paradoja de Russell.

## 1. Frege y su obra

Gottlob Frege nació en Wismar, en la costa báltica de Alemania, en 1848, y murió en 1925. Fue profesor de matemáticas en la Universidad de Jena durante más de cuarenta años, con pocos alumnos y casi sin reconocimiento. Entre los pocos que lo leyeron con atención estuvieron Bertrand Russell, Edmund Husserl, Rudolf Carnap, que asistió a sus clases, y Ludwig Wittgenstein, que lo visitó. Hoy se le considera el fundador de la lógica moderna y uno de los fundadores de la filosofía analítica. Sus diarios de los últimos años, publicados mucho después, muestran opiniones antisemitas y antidemocráticas que sus admiradores descubrieron con desconcierto.

Su obra tiene tres libros principales, todos al servicio del mismo proyecto. En la *Conceptografía* de 1879 inventó un lenguaje formal para la lógica, el primero con cuantificadores, es decir, con una manera precisa de decir "para todo" y "existe". Es el antepasado directo de la lógica que se enseña hoy y de los lenguajes de los asistentes de demostración. En *Los fundamentos de la aritmética* de 1884, escrito casi sin fórmulas, explicó en prosa por qué la aritmética debía reducirse a la lógica y cómo podía hacerse. En los *Principios básicos de la aritmética*, cuyos dos volúmenes aparecieron en 1893 y 1903, llevó a cabo la reducción en todo detalle, con su lenguaje formal. Mientras el segundo volumen estaba en la imprenta recibió la carta de Russell que lo arruinó todo.

## 2. Contra Kant y contra Mill

*Los fundamentos* empieza con una crítica de las opiniones de su tiempo sobre la naturaleza de los números, y dedica muchas páginas a Kant y a Mill.

**Contra Mill**, Frege es implacable. Pregunta qué hecho físico afirma la definición del número 777864, y se burla de la idea de que las verdades aritméticas dependan de que las cosas se puedan separar: si todo estuviera clavado y remachado, dice con ironía, 2 + 1 no sería 3. Llama a la teoría de los guijarros una aritmética de galletas y piedritas. Su objeción de fondo es la que vimos en la clase 04: los números se aplican a todo lo que se puede pensar, no solo a lo que se puede tocar, y por eso no pueden ser propiedades físicas.

**Contra Kant**, Frege es más respetuoso, pero igual de firme. Acepta que la geometría es sintética a priori y se apoya en la intuición del espacio: se puede negar un axioma de la geometría sin contradicción, como muestran las geometrías no euclidianas, y eso prueba que esos axiomas no son leyes lógicas. Pero la aritmética es distinta. Frege no admite que haya una intuición del número 100000, y menos aún del número en general. Y pregunta: si se negara un principio de la aritmética, ¿no se volvería todo confuso? ¿Sería todavía posible pensar? La geometría gobierna lo que se puede imaginar en el espacio; la aritmética gobierna lo que se puede contar, y se puede contar todo lo que se puede pensar. Por eso sus leyes deben estar en la más íntima conexión con las leyes del pensamiento, es decir, con la lógica.

## 3. Los tres principios

En la introducción de *Los fundamentos*, Frege enuncia tres principios metodológicos que guiaron su investigación. Cada uno es el germen de una corriente de la filosofía del siglo XX.

**Separar lo psicológico de lo lógico, lo subjetivo de lo objetivo.** Las ideas que tenemos en la mente cuando pensamos en el número 7 varían de persona a persona: unos ven siete puntos, otros el signo 7, otros nada. Pero el número 7 es el mismo para todos, y los teoremas sobre él son verdaderos o falsos independientemente de lo que cada quien imagine. La psicología estudia las ideas; la lógica estudia lo que es verdadero. Esta separación, que Husserl también defendió, es la crítica del "psicologismo" que dominaba la filosofía alemana de la época.

**Preguntar por el significado de las palabras en el contexto de la oración, no aisladas.** Es el famoso **principio del contexto**. Si uno pregunta qué es el 7 tratando de imaginarlo, no encuentra nada. Pero si pregunta qué significan las oraciones en las que aparece el 7, como "el número de los días de la semana es 7", la respuesta es clara. Una palabra tiene significado si las oraciones en las que aparece lo tienen.

**No perder de vista la diferencia entre concepto y objeto.** Un concepto es lo que se dice de algo: "ser rojo", "ser luna de Venus". Un objeto es aquello de lo que se dice: la Luna, Venus, el número 7. Frege sostiene que los números son objetos, no conceptos: por eso decimos "el 7", con artículo definido, y no "un 7", y no hablamos de "los sietes".

## 4. Una afirmación de número dice algo de un concepto

La primera idea positiva de Frege resuelve el problema que Mill no podía resolver. Mira una arboleda. Puedes decir con la misma verdad "esto es una arboleda" y "estos son cinco árboles". Lo que miras no ha cambiado: son las mismas cosas. Lo que cambió es el concepto bajo el que las miras. "Arboleda" da 1; "árbol de esta arboleda" da 5. El número no es una propiedad del montón de cosas, porque el mismo montón tiene números distintos según el concepto.

La idea se ve aún más clara con el cero. "Venus tiene cero lunas" no dice nada de ningún montón de lunas, porque no hay ninguna. Dice algo del concepto "luna de Venus": que nada cae bajo él. Y "el carro del emperador lo tiran cuatro caballos" le atribuye el número cuatro al concepto "caballo que tira del carro del emperador". Una afirmación de número, concluye Frege, contiene una afirmación sobre un concepto.

Con esto, el cero y el uno dejan de ser casos raros. Mill no podía decir qué hecho físico es el cero; Frege dice que el cero es el número de un concepto bajo el cual no cae nada. Y la aplicabilidad universal de los números, que Mill explicaba diciendo que todo está hecho de partes, se explica ahora de otro modo: todo lo que se puede pensar cae bajo algún concepto, y los conceptos tienen números.

## 5. Ejemplo a mano: el camarero

Frege da un ejemplo que vale la pena hacer. Un camarero quiere estar seguro de que puso en la mesa tantos cuchillos como platos. No necesita contar unos ni otros: basta que ponga un cuchillo a la derecha de cada plato, de manera que cada cuchillo quede a la derecha de un plato. Platos y cuchillos quedan así en **correspondencia uno a uno**, y el camarero sabe que hay tantos de unos como de otros sin saber cuántos hay.

Haz el ejercicio con cucharas y tazas: pon una cuchara en cada taza. Si no sobran ni cucharas ni tazas, hay tantas de unas como de otras. Ahora pregúntate: ¿necesitaste los números para saberlo? No. Esa es la idea de Frege. La relación "hay tantos F como G", que él llama **equinumerosidad**, se puede definir sin números: F y G son equinumerosos si hay una relación que empareja cada F con exactamente un G y cada G con exactamente un F. Y se puede definir con lógica pura, porque "relación", "cada", "exactamente uno" son nociones lógicas.

Por último, escribe en un papel cinco conceptos y decide, para cada uno, cuántas cosas caen bajo él: "dedo de mi mano derecha", "luna de la Tierra", "luna de Venus", "número primo par", "persona que es más alta que sí misma". El último, como el que Frege usa para el cero, no tiene nada bajo sí, y no por un accidente de la naturaleza, sino por lógica.

## 6. Ejemplo en Python sin dependencias

El programa construye un pequeño mundo con cinco pinos, una arboleda, Venus y la Luna, y le pregunta a cada concepto cuántos objetos caen bajo él. Después reproduce el ejemplo del camarero y define la equinumerosidad sin contar: emparejar uno con uno, quitando un elemento de cada lado, hasta que se acabe alguno.

```python
# Frege: el número es una propiedad de un concepto, no de un montón de cosas
# Un pequeño "mundo" de objetos y algunos conceptos sobre él
mundo = ["pino1", "pino2", "pino3", "pino4", "pino5", "arboleda", "Venus", "Luna"]
conceptos = {
    "árbol de la arboleda": lambda x: x.startswith("pino"),
    "arboleda": lambda x: x == "arboleda",
    "luna de Venus": lambda x: False,
    "distinto de sí mismo": lambda x: x != x,
    "luna de la Tierra": lambda x: x == "Luna",
}

def numero(concepto):
    return sum(1 for x in mundo if conceptos[concepto](x))

for c in conceptos:
    print(f"{c!r}: {numero(c)}")

# El camarero: cuchillos y platos se emparejan sin contarlos
platos = ["plato A", "plato B", "plato C"]
cuchillos = ["cuchillo 1", "cuchillo 2", "cuchillo 3"]
mesa = list(zip(platos, cuchillos))          # un cuchillo a la derecha de cada plato
print(mesa)

# Equinumerosidad sin contar: emparejar uno con uno hasta que se acabe alguno
def equinumerosos(F, G):
    F, G = list(F), list(G)
    while F and G:
        F.pop()
        G.pop()
    return not F and not G

print(equinumerosos(platos, cuchillos), equinumerosos(platos, cuchillos[:2]))

# Salida:
# 'árbol de la arboleda': 5
# 'arboleda': 1
# 'luna de Venus': 0
# 'distinto de sí mismo': 0
# 'luna de la Tierra': 1
# [('plato A', 'cuchillo 1'), ('plato B', 'cuchillo 2'), ('plato C', 'cuchillo 3')]
# True False
```

El mismo mundo da 5 al concepto "árbol de la arboleda" y 1 al concepto "arboleda": el número depende del concepto, no del montón. El concepto "luna de Venus" da 0 por un hecho astronómico, y "distinto de sí mismo" da 0 por lógica; los dos tienen el mismo número, y esa es justamente la definición del cero de Frege. La función de equinumerosidad responde que tres platos y tres cuchillos se emparejan, y que tres platos y dos cuchillos no, sin haber calculado en ningún momento cuántos son. Nota que el programa sí cuenta, en la función `numero`, para mostrar los resultados; la definición de Frege, en cambio, tiene que funcionar sin contar, porque es la definición de lo que significa contar.

## 7. Por qué importa para programar

La *Conceptografía* de Frege es el antepasado de casi toda la lógica que usan las computadoras, y *Los fundamentos* contiene ideas que reaparecen en la programación de maneras directas.

**Conceptos como funciones.** Frege entendía un concepto como una función que a cada objeto le asigna un valor de verdad: "ser luna de Venus" manda la Luna a falso y cualquier luna de Venus, si hubiera, a verdadero. Es exactamente lo que un programador llama un predicado: en el programa, cada concepto es una función que recibe un objeto y devuelve `True` o `False`. Frege fue el primero en pensar los conceptos así, y la idea de que una función puede tomar funciones como argumentos, central en la programación funcional, está ya en su obra.

**El principio del contexto y la semántica de los lenguajes.** Que una expresión tiene significado por su contribución a las oraciones donde aparece es la idea básica de la semántica composicional, la manera en que se define el significado de los lenguajes de programación: el valor de una expresión depende del valor de sus partes y de cómo se combinan.

**Igualdad y abstracción.** La estrategia de Frege para definir el número, partir de una relación de equivalencia como la equinumerosidad y tomar como nuevo objeto la clase de todo lo que es equivalente, es la que se usa en la programación para construir tipos cociente y para definir la igualdad de objetos. Frege la ilustra con las direcciones de las rectas: la dirección de una recta es lo que comparten todas las rectas paralelas a ella. Un programador reconocerá aquí la diferencia entre la identidad de dos objetos en memoria y su igualdad según cierto criterio.

## 8. Lectura: Frege, Los fundamentos de la aritmética

**Contexto.** *Los fundamentos de la aritmética. Una investigación lógico-matemática sobre el concepto de número* se publicó en Breslau en 1884. Tiene una introducción y 109 parágrafos numerados. La selección sigue el orden del libro: los tres principios de la introducción; el parágrafo 14, sobre la diferencia entre geometría y aritmética; el 46, sobre las afirmaciones de número; el 62, con el principio del contexto; el 68, con la definición de número; el 74, con la definición del cero; y el 88, sobre la clase de analiticidad que Frege reclama para la aritmética. Frege usa "extensión" (en alemán, "Umfang") para lo que hoy llamaríamos el conjunto de las cosas que caen bajo un concepto, y "equinumeroso" (en alemán, "gleichzahlig") para la relación de la sección 5. La definición de igualdad de Leibniz, que menciona en el parágrafo 74, dice que dos cosas son iguales si una puede sustituirse por la otra sin que cambie la verdad.

> En esta investigación he mantenido como principios los siguientes: hay que separar tajantemente lo psicológico de lo lógico, lo subjetivo de lo objetivo; hay que preguntar por el significado de las palabras en el contexto de la oración, no aisladas; no hay que perder de vista la diferencia entre concepto y objeto. […]
>
> § 14. […] Las proposiciones de la experiencia valen para la realidad física o psicológica; las verdades geométricas gobiernan el dominio de lo espacialmente intuible, sea realidad o producto de la imaginación. Los delirios más disparatados de la fiebre, las invenciones más audaces de la leyenda y de los poetas, que hacen hablar a los animales, detienen a los astros, convierten piedras en hombres y hombres en árboles, y enseñan cómo salir del pantano tirándose del propio pelo, están todavía, mientras sigan siendo intuibles, sujetos a los axiomas de la geometría. […] Para el pensamiento conceptual se puede, en todo caso, suponer lo contrario de este o aquel axioma geométrico sin enredarse en contradicciones consigo mismo, cuando se sacan conclusiones de esas suposiciones que contradicen la intuición. Esta posibilidad muestra que los axiomas geométricos son independientes entre sí y de las leyes lógicas primitivas, y por tanto sintéticos. ¿Se puede decir lo mismo de los principios de la ciencia del número? ¿No se hunde todo en la confusión si se quisiera negar uno de ellos? ¿Sería entonces todavía posible pensar? ¿No está el fundamento de la aritmética a mayor profundidad que el de todo saber de experiencia, a mayor profundidad incluso que el de la geometría? Las verdades aritméticas gobiernan el dominio de lo contable. Este es el más amplio; porque no solo le pertenece lo real, no solo lo intuible, sino todo lo pensable. ¿No deberían estar, pues, las leyes de los números en la más íntima conexión con las del pensamiento?
>
> § 46. Para aclarar el asunto será bueno considerar el número en el contexto de un juicio, donde se muestra su manera originaria de aplicarse. Si, ante el mismo fenómeno exterior, puedo decir con la misma verdad "esto es una arboleda" y "estos son cinco árboles", o "aquí hay cuatro compañías" y "aquí hay quinientos hombres", lo que cambia no es lo individual ni el todo, el agregado, sino mi manera de nombrarlo. Pero eso es solo la señal de que se ha sustituido un concepto por otro. Con ello se nos sugiere, como respuesta a la primera pregunta del parágrafo anterior, que la afirmación de número contiene un enunciado sobre un concepto. Esto es quizá más claro en el caso del número 0. Si digo "Venus tiene 0 lunas", no hay ninguna luna ni agregado de lunas del que se pueda enunciar algo; pero al concepto "luna de Venus" se le atribuye con ello una propiedad, la de no comprender nada bajo sí. Si digo "el carro del emperador lo tiran cuatro caballos", atribuyo el número cuatro al concepto "caballo que tira del carro del emperador".
>
> § 62. ¿Cómo se nos ha de dar, entonces, un número, si no podemos tener de él ninguna representación ni intuición? Solo en el contexto de una oración significan algo las palabras. Se trata, pues, de explicar el sentido de una oración en la que aparece un numeral. […] Ya hemos establecido que por los numerales hay que entender objetos independientes. Con ello se nos da una clase de oraciones que deben tener sentido: las que expresan un reconocimiento. Si el signo a ha de designarnos un objeto, tenemos que tener un criterio que decida en todos los casos si b es lo mismo que a, aunque no siempre esté en nuestro poder aplicar ese criterio. […]
>
> § 68. […] Si la recta a es paralela a la recta b, la extensión del concepto "recta paralela a la recta a" es igual a la extensión del concepto "recta paralela a la recta b"; y a la inversa: si las extensiones de esos conceptos son iguales, a es paralela a b. Intentemos, pues, explicar: la dirección de la recta a es la extensión del concepto "paralela a la recta a"; la forma del triángulo d es la extensión del concepto "semejante al triángulo d". Si queremos aplicar esto a nuestro caso, tenemos que poner conceptos en lugar de las rectas o los triángulos, y en lugar del paralelismo o la semejanza, la posibilidad de poner en correspondencia uno a uno los objetos que caen bajo un concepto con los que caen bajo el otro. Para abreviar, llamaré al concepto F equinumeroso con el concepto G cuando se dé esa posibilidad, pero tengo que pedir que se considere esta palabra como una designación elegida arbitrariamente, cuyo significado no ha de tomarse de su composición lingüística, sino de esta estipulación. Defino, pues: el número que corresponde al concepto F es la extensión del concepto "equinumeroso con el concepto F". […]
>
> § 74. […] Como bajo el concepto "distinto de sí mismo" no cae nada, explico: 0 es el número que corresponde al concepto "distinto de sí mismo". Quizá se encuentre chocante que aquí hable de un concepto. Se objetará tal vez que contiene una contradicción, y se recordarán los viejos conocidos, el hierro de madera y el círculo cuadrado. Pues yo pienso que no son tan malos como se los pinta. Útiles, ciertamente, no serán; pero tampoco pueden hacer daño, mientras no se suponga que algo cae bajo ellos; y eso no se hace por el mero uso de los conceptos. Que un concepto contenga una contradicción no siempre es tan evidente que no requiera investigación; para eso hay que tenerlo primero y tratarlo lógicamente como a cualquier otro. Todo lo que se puede exigir de un concepto desde el punto de vista de la lógica y del rigor de la demostración es que esté nítidamente delimitado, que esté determinado para cada objeto si cae bajo él o no. Esta exigencia la satisfacen perfectamente los conceptos que contienen una contradicción, como "distinto de sí mismo", porque de cada objeto se sabe que no cae bajo él. […] Para definir el 0 habría podido tomar cualquier otro concepto bajo el que no cae nada. Pero me importaba elegir uno del que esto pudiera demostrarse de manera puramente lógica […].
>
> § 88. Kant, probablemente a consecuencia de una delimitación demasiado estrecha del concepto, ha subestimado el valor de los juicios analíticos […]. Las definiciones más fecundas trazan líneas de frontera que todavía no estaban dadas. Lo que se puede concluir de ellas no se puede abarcar con la vista de antemano; no se saca simplemente de la caja lo que se había metido en ella. Estas conclusiones amplían nuestros conocimientos, y por eso, según Kant, deberían tenerse por sintéticas; y sin embargo pueden demostrarse de manera puramente lógica, y son, por tanto, analíticas. Están, en efecto, contenidas en las definiciones, pero como la planta en la semilla, no como la viga en la casa.
>
> — Gottlob Frege, *Die Grundlagen der Arithmetik*, Breslau, Koebner, 1884, introducción y §§ 14, 46, 62, 68, 74 y 88 (traducción propia desde el alemán)

**Preguntas guía.**

1. ¿Por qué, según el parágrafo 14, negar un axioma de la geometría no lleva a contradicción y negar uno de la aritmética sí? ¿Estás de acuerdo?
2. En el parágrafo 46, ¿qué cambia y qué permanece cuando paso de "una arboleda" a "cinco árboles"? ¿Qué muestra esto contra Mill?
3. ¿Qué es un "enunciado de reconocimiento" en el parágrafo 62, y por qué Frege necesita un criterio para decidir si b es lo mismo que a?
4. Explica la analogía de la dirección de una recta. ¿Qué papel juega en ella el paralelismo, y qué papel juega la equinumerosidad en la definición de número?
5. ¿Por qué Frege define el 0 con el concepto "distinto de sí mismo" y no con "luna de Venus"? ¿Qué ganaría y qué perdería con el segundo?

**Comentario.** La lectura tiene la estructura de una demostración. Empieza por los principios, pasa por la crítica de Kant, encuentra en el parágrafo 46 el punto de apoyo, que los números se dicen de conceptos, y construye sobre él la definición. Vale la pena seguir el paso del 62 al 68, porque ahí está la idea más original del libro. Frege no pregunta "¿qué es el número?", pregunta "¿qué significa una oración de la forma 'el número de F es el número de G'?". Y la respuesta parece casi obvia: significa que F y G son equinumerosos, que sus objetos se pueden emparejar. Esta respuesta, que Frege toma de una frase de Hume que cita en el parágrafo 63, se conoce hoy como el **principio de Hume**.

Pero el principio de Hume no basta como definición, y Frege lo explica en los parágrafos 65 a 67, que no se leen aquí. El principio dice cuándo dos números son iguales, pero no dice qué son. Con solo el principio no podríamos decidir si el número 2 es Julio César, porque el principio solo compara números con números. Es el famoso **problema de Julio César**. Para resolverlo, Frege da en el 68 una definición explícita: el número de F es la extensión de cierto concepto, es decir, una clase de conceptos. Así el número es un objeto bien determinado, y es seguro que no es Julio César, porque Julio César no es una extensión. La definición, como Frege muestra después, implica el principio de Hume, y de él, junto con las definiciones del 0 y del sucesor, se sigue toda la aritmética.

El precio de la definición está en una frase que Frege repite dos veces, en una nota al parágrafo 68 y en el resumen del parágrafo 107: supone que el lector sabe qué es la extensión de un concepto. Frege no explica qué son las extensiones; las da por supuestas, como algo que la lógica proporciona. En los *Principios básicos* de 1893 las regula con una ley, la ley básica V, que dice que dos conceptos tienen la misma extensión si y solo si caen bajo ellos los mismos objetos. La ley parece tan obvia como el principio de Hume. Pero permite formar la extensión de cualquier concepto, incluido el concepto "extensión de un concepto bajo el que no cae ella misma". La clase 07 muestra lo que pasa entonces.

El parágrafo 74 tiene una ironía que Frege no podía ver. Defiende que los conceptos contradictorios, como "distinto de sí mismo", son inofensivos: no sirven para mucho, pero no hacen daño, siempre que no se suponga que algo cae bajo ellos. Tiene razón. El peligro no estaba en los conceptos contradictorios, sino en suponer que todo concepto tiene una extensión.

El último fragmento contiene la respuesta de Frege a Kant. Kant pensaba que los juicios analíticos solo explican lo que ya pensábamos, y que el conocimiento matemático, como amplía, tiene que ser sintético. Frege responde que Kant tenía una idea demasiado pobre de las definiciones. Una buena definición no se limita a juntar notas que ya teníamos, como "hombre no casado" junta "hombre" y "no casado"; traza fronteras nuevas, y de ella se siguen cosas que nadie veía. Esas consecuencias amplían el conocimiento y, sin embargo, son lógicas. Están en las definiciones como la planta en la semilla: no a la vista, pero ya ahí. Es una de las imágenes más citadas de la filosofía de las matemáticas, y describe bien lo que sentimos cuando un teorema sorprendente se sigue de definiciones simples.

## 9. La definición en un universo finito

El segundo programa pone a prueba la definición de Frege en un universo con solo cuatro objetos. En un universo finito, cada concepto queda representado por su extensión, el subconjunto de objetos que caen bajo él, y hay dieciséis extensiones posibles. El número de un concepto F se define, como en el parágrafo 68, como la extensión del concepto "equinumeroso con F": la clase de todas las extensiones que se pueden emparejar con la de F.

```python
# La definición de Frege (§ 68) en un universo finito de cuatro objetos
from itertools import combinations

U = ["a", "b", "c", "d"]
# En un universo finito, un concepto queda representado por su extensión: un subconjunto de U
extensiones = [frozenset(c) for k in range(len(U) + 1) for c in combinations(U, k)]

def equinumerosos(F, G):                     # emparejar uno con uno, como el camarero
    F, G = list(F), list(G)
    while F and G:
        F.pop(); G.pop()
    return not F and not G

def numero(F):
    """El número de F es la extensión del concepto 'equinumeroso con F'."""
    return frozenset(G for G in extensiones if equinumerosos(F, G))

cero = numero(frozenset(x for x in U if x != x))       # § 74: 'distinto de sí mismo'
print("0 =", [set(G) for G in cero])
uno = numero(frozenset({"a"}))
print("1 contiene", len(uno), "extensiones:", sorted("".join(sorted(G)) for G in uno))

# Principio de Hume (§ 63): el número de F es el de G si y solo si F y G son equinumerosos
print(all((numero(F) == numero(G)) == equinumerosos(F, G) for F in extensiones for G in extensiones))

# ¿Cuántos números distintos hay en este universo?
numeros = {numero(F) for F in extensiones}
print(len(numeros), "números:", sorted(len(next(iter(n))) for n in numeros))

# Frege obtiene infinitos objetos con los números mismos: el número de {0, 1, ..., n} es n + 1
objetos = []
for paso in range(6):
    nuevo = ("N", tuple(objetos))                          # el número de lo que ya tenemos
    objetos.append(nuevo)
print(len(objetos), "objetos, todos distintos:", len(set(objetos)) == len(objetos))

# Salida:
# 0 = [set()]
# 1 contiene 4 extensiones: ['a', 'b', 'c', 'd']
# True
# 5 números: [0, 1, 2, 3, 4]
# 6 objetos, todos distintos: True
```

El cero resulta ser la clase que contiene solo a la extensión vacía, y el uno, la clase de las cuatro extensiones con un solo objeto. El programa comprueba el principio de Hume para todos los pares de conceptos: el número de F es igual al número de G exactamente cuando F y G son equinumerosos. Hasta aquí, la definición funciona.

Pero el programa también muestra un problema. En un universo de cuatro objetos hay solo cinco números: 0, 1, 2, 3 y 4. No hay ningún concepto con cinco objetos, así que no hay número 5, y el 4 no tiene sucesor. La aritmética necesita infinitos números, y para eso hacen falta infinitos objetos. ¿De dónde los saca Frege, si no quiere apoyarse en la experiencia, que solo da cosas finitas?

Su respuesta es brillante: de los números mismos. El 0 es un objeto. Por tanto, el concepto "igual a 0" tiene un objeto bajo sí, y su número es el 1, que es otro objeto. El concepto "igual a 0 o igual a 1" tiene dos objetos, y su número es el 2. En general, el concepto "miembro de la serie de los números que termina en n" tiene n + 1 objetos, y su número es el sucesor de n. Cada número produce el siguiente, y la serie nunca se detiene. La última parte del programa imita esta construcción: cada nuevo objeto es "el número de los objetos que ya tenemos", y todos resultan distintos. Es un modelo simplificado, pero muestra la idea: Frege no necesita encontrar infinitos objetos en el mundo, porque la lógica los fabrica.

## 10. Las dificultades

La definición de Frege tiene tres dificultades, de gravedad muy distinta.

**La artificialidad.** La definición dice que el número 2 es la clase de todas las extensiones con dos objetos: la de los ojos de Juana, la de los polos de la Tierra, la de los números primos pares menores que cinco, y una infinidad más. Muchos lectores han sentido que eso no es lo que "dos" significa. Frege responde que no pretende describir lo que la gente piensa al decir "dos", sino dar un objeto que se comporte exactamente como el número 2 debe comportarse. Es la primera vez que se plantea con claridad una pregunta que el módulo 05 retoma: ¿importa qué son los números, o solo cómo se comportan?

**El problema de Julio César.** Como vimos en el comentario, Frege rechaza tomar el principio de Hume como definición porque no determina si un número es o no Julio César. Algunos filósofos piensan que Frege exageró el problema; otros, que lo resolvió solo trasladándolo a las extensiones, porque tampoco está claro qué es una extensión.

**Las extensiones.** La dificultad decisiva. La definición presupone que todo concepto tiene una extensión, y que las extensiones son objetos a los que se les pueden aplicar conceptos. La ley básica V de los *Principios básicos* lo dice explícitamente. Esa ley es inconsistente, y Russell lo descubrió en 1901. El sistema de Frege, con sus dos volúmenes de demostraciones minuciosas, se apoyaba en una contradicción.

## 11. El neologicismo

Durante casi cien años se pensó que el logicismo había muerto con la paradoja de Russell. Pero en 1983 Crispin Wright mostró, y después George Boolos y otros lo precisaron, algo sorprendente: la ley básica V es la única parte inconsistente del sistema de Frege, y en lo esencial Frege solo la usa para deducir el principio de Hume. Si se toma el principio de Hume como axioma, en lugar de la ley V, todo el resto de la aritmética se sigue igual, con la lógica de segundo orden que Frege usaba. Este resultado se conoce como el **teorema de Frege**: los axiomas de la aritmética, los que Dedekind y Peano habían formulado, se deducen del principio de Hume.

Y el principio de Hume, a diferencia de la ley V, no lleva a ninguna contradicción conocida; se puede probar que es consistente si la aritmética de segundo orden lo es. Wright y Bob Hale propusieron entonces el **neologicismo**: la aritmética es casi lógica, porque se deduce de un principio que es una especie de definición del concepto de número, una explicación de lo que significa "el número de F es el número de G". El debate sobre si el principio de Hume es realmente analítico, y si resuelve el problema de Julio César, es hoy uno de los más técnicos y activos de la disciplina.

## 12. El logicismo en el mapa

El logicismo ocupa un lugar peculiar entre las respuestas del curso. Comparte con Platón la idea de que los números son objetos objetivos, independientes de la mente, y de hecho Frege es el platonista más riguroso de la historia: sus números existen, son eternos, y los conocemos por la razón. Pero a diferencia de Platón, no necesita ningún contacto misterioso con un mundo aparte. Conocemos los números porque conocemos la lógica, y conocemos la lógica porque es la ley de todo pensamiento.

Comparte con Kant la idea de que las matemáticas son a priori, pero rechaza, para la aritmética, la intuición. Y rechaza de raíz el empirismo de Mill. El logicismo fue el programa más ambicioso de su época, y su fracaso, en la forma que Frege le dio, es el acontecimiento central de este módulo. Russell, que descubrió el error, intentó repararlo con su propia versión del logicismo en los *Principia Mathematica*, escritos con Whitehead; la clase 07 cuenta esa historia.

## 13. Ejercicios

1. Enuncia con tus palabras los tres principios de Frege y da un ejemplo de cómo se viola cada uno.
2. Para el mismo objeto, una baraja de cartas, da tres conceptos con números distintos.
3. ¿Qué concepto usarías para definir el número 2 al estilo de Frege, usando solo el 0 y el 1? Escríbelo.
4. Explica por qué "distinto de sí mismo" tiene número 0 por lógica y "luna de Venus" tiene número 0 por astronomía.
5. Explica el principio de Hume con el ejemplo de los asientos de un cine y las personas que van a la función.
6. En el programa de la sección 9, ¿cuántas extensiones contiene el número 2? ¿Y el número 3? Calcúlalo sin correr el programa.
7. Si el universo tuviera cien objetos, ¿cuántos números habría con la definición del programa? ¿Habría sucesor para cada uno?
8. ¿Qué es el problema de Julio César? ¿Por qué la definición del parágrafo 68 lo resuelve?
9. Frege dice que las consecuencias de las definiciones están "como la planta en la semilla, no como la viga en la casa". Da un ejemplo de teorema que te parezca una planta y no una viga.
10. ¿Qué diría Mill de la definición del 0 de Frege? ¿Qué diría Kant?

## 14. Respuestas razonadas

1. Separar lo psicológico de lo lógico: se viola si se define el número 7 como "la imagen que me hago al pensar en siete cosas". Preguntar por el significado en el contexto de la oración: se viola si se busca qué es "el 7" imaginándolo aislado. Distinguir concepto y objeto: se viola si se trata "número" y "el 7" como si fueran lo mismo, o si se dice que el 7 es una propiedad de un montón de cosas.
2. "Baraja" da 1; "carta de esta baraja" da 52, en una baraja francesa sin comodines; "palo de esta baraja" da 4. Otras respuestas valen.
3. El concepto "igual a 0 o igual a 1". Bajo él caen exactamente dos objetos, el 0 y el 1, así que el 2 es el número que le corresponde.
4. Para saber que nada cae bajo "distinto de sí mismo" basta la lógica: todo objeto es igual a sí mismo. Para saber que nada cae bajo "luna de Venus" hay que observar Venus. Los dos conceptos tienen el mismo número, pero solo el primero permite una definición puramente lógica del 0.
5. Si cada persona ocupa un asiento y no quedan ni asientos vacíos ni personas de pie, el número de personas es igual al número de asientos, aunque nadie haya contado. A la inversa, si los números son iguales, se puede sentar a cada persona en un asiento sin que sobre nada.
6. El número 2 contiene todas las extensiones con dos objetos de un universo de cuatro: hay 6 maneras de elegir dos de cuatro. El 3 contiene 4 extensiones, las que se obtienen quitando uno de los cuatro objetos.
7. Habría 101 números, del 0 al 100. El 100 no tendría sucesor, porque no hay ningún concepto con 101 objetos en un universo de 100. En cualquier universo finito la serie se detiene.
8. El principio de Hume dice cuándo dos números son iguales, pero no dice nada sobre si un número es igual a algo que no es un número, como Julio César. Si el número se define solo por el principio, la pregunta "¿es el 2 Julio César?" no tiene respuesta. La definición del 68 la responde porque dice exactamente qué objeto es el número: una extensión, y Julio César no es una extensión.
9. Un ejemplo es el teorema de que hay infinitos primos: de la definición de número primo, que es muy simple, se sigue algo que nadie vería con solo leerla. Otro es el teorema de Pitágoras, que no está a la vista en las definiciones de triángulo y de ángulo recto.
10. Mill diría que la definición no corresponde a ningún hecho físico y que por eso es una construcción verbal, o que un concepto contradictorio no puede fundar nada real. Kant diría que, aunque las conclusiones de Frege se sigan lógicamente, el conocimiento de que hay objetos bajo los conceptos, que la serie numérica continúa, requiere la intuición del tiempo; y quizá señalaría que Frege necesita que existan infinitos objetos, y que eso no parece una verdad lógica.

## 15. Conexión con la investigación

El estudio de Frege es una de las industrias más grandes de la filosofía analítica. El neologicismo de Wright y Hale, la reconstrucción del teorema de Frege por Boolos y Richard Heck, y la discusión sobre qué principios de abstracción, como el de Hume, son aceptables y cuáles, como la ley V, llevan a contradicción, forman un programa de investigación activo. Una pregunta abierta es si hay un criterio general que separe los principios de abstracción buenos de los malos; el llamado "problema de la mala compañía" muestra que hay principios con la misma forma que el de Hume que son inconsistentes entre sí.

En informática, la herencia de Frege es directa. La lógica de predicados que inventó es la base de la verificación formal, de las bases de datos relacionales y de los asistentes de demostración. Varias formalizaciones del teorema de Frege se han verificado por computadora, y la estrategia de definir objetos como clases de equivalencia es el método habitual para construir los números enteros, los racionales y los reales en bibliotecas como Mathlib, la biblioteca matemática de Lean.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Frege, *Die Grundlagen der Arithmetik* (1884), en Project Gutenberg](https://www.gutenberg.org/ebooks/48312) — el libro completo (alemán).

**Gratuitos**

- [Zalta, "Gottlob Frege", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/frege/) — panorama de la obra de Frege (inglés).
- [Zalta, "Frege's Theorem and Foundations for Arithmetic", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/frege-theorem/) — el teorema de Frege y el neologicismo (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — incluye un capítulo sobre el logicismo (inglés).
