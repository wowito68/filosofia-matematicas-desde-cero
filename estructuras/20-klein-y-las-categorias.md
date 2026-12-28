---
title: "20 · Klein y las categorías"
layout: default
nav_order: 4
permalink: /estructuras/klein-y-las-categorias/
parent: "05 · Estructuras"
---
# 20 · Klein y las categorías: estudiar las transformaciones en lugar de los objetos

**Duración sugerida:** 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** las clases 10 (Hilbert y los axiomas), 18 (Dedekind y los números naturales) y 19 (El estructuralismo).

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

La clase 19 terminó con una sospecha: para decir qué es una estructura hablamos de conjuntos y de relaciones, y los conjuntos son también objetos de los que se puede preguntar de qué están hechos. Esta clase recorre la otra salida, la que empieza por las transformaciones y no por los objetos. Su punto de partida es un folleto de 1872 en el que un matemático de veintitrés años, Felix Klein, propuso una manera nueva de decir qué es una geometría: no un conjunto de figuras con ciertas propiedades, sino un espacio junto con un grupo de transformaciones, y el estudio de lo que esas transformaciones dejan sin cambiar. Setenta años después, Samuel Eilenberg y Saunders Mac Lane generalizaron esa idea y crearon la **teoría de categorías**, en la que una estructura se describe por las flechas que salen de ella y llegan a ella, y que algunos han propuesto como fundamento de toda la matemática en lugar de la teoría de conjuntos.

Las secciones 1 a 7 presentan el Programa de Erlangen, la noción de grupo de transformaciones, la jerarquía de las geometrías, la relación entre invariantes y estructura, y la definición de categoría. Haz a mano el cálculo de la sección 5 antes de correr el código. La sección 8 es la lectura: los párrafos centrales del Programa de Erlangen, traducidos del alemán. Las secciones 9 a 12 tratan la teoría de los conjuntos escrita con flechas de William Lawvere, el debate sobre si las categorías pueden ser un fundamento, la teoría homotópica de tipos y el balance del módulo y del curso.

## Qué aprenderás

- Explicar la tesis del Programa de Erlangen: una geometría es el estudio de los invariantes de un grupo de transformaciones.
- Definir grupo de transformaciones e invariante, y ordenar las geometrías euclídea, afín, proyectiva y topológica por sus grupos.
- Calcular a mano la razón doble de cuatro puntos y comprobar que se conserva bajo una proyección.
- Definir categoría, isomorfismo y propiedad universal, y reconocer un grupo como una categoría con un solo objeto.
- Explicar cómo describe Lawvere los conjuntos y los números naturales solo con flechas, y relacionarlo con Dedekind.
- Discutir las objeciones a la teoría de categorías como fundamento y su relación con el estructuralismo.
- Implementar en Python la comprobación de invariantes bajo distintos grupos, una categoría pequeña de conjuntos finitos y la propiedad universal de los números naturales.

## 1. Erlangen, 1872

Felix Klein nació en 1849 en Düsseldorf y a los veintitrés años fue nombrado profesor en la Universidad de Erlangen, en Baviera. La costumbre pedía que el nuevo profesor presentara un escrito impreso al ingresar en la facultad, y Klein publicó con ese motivo un folleto de unas cincuenta páginas titulado *Vergleichende Betrachtungen über neuere geometrische Forschungen*, "Consideraciones comparativas sobre investigaciones geométricas recientes". En la portada aparece la palabra "Programm", que en las universidades alemanas designaba ese tipo de escrito, y de ahí el nombre con el que se conoce: el **Programa de Erlangen**.

El problema que Klein quería resolver era la dispersión de la geometría. En cincuenta años habían aparecido la geometría proyectiva, las geometrías no euclídeas de Lobachevski y Bolyai, de la clase 10, la geometría de las inversiones, la de las transformaciones racionales y la que entonces se llamaba "analysis situs", la futura topología. Cada una tenía sus métodos y sus resultados, y no estaba claro qué tenían en común ni cómo se relacionaban. Klein, que trabajaba entonces con el noruego Sophus Lie en lo que hoy se llama la teoría de los grupos de Lie, propuso un principio que las ordenaba a todas.

El folleto tuvo poca difusión al principio. Se volvió influyente en los años noventa, cuando se tradujo al italiano, al francés y al inglés, y cuando el propio Klein, ya en Gotinga, se había convertido en una de las figuras centrales de la matemática alemana. Fue él quien llevó a Hilbert a Gotinga en 1895.

## 2. Qué es un grupo de transformaciones

Una **transformación** del plano es una regla que lleva cada punto a otro punto, de modo que puntos distintos van a puntos distintos y todo punto es imagen de alguno. Un giro, una traslación, una ampliación, una reflexión en un espejo son transformaciones. Dos transformaciones se pueden **componer**: hacer primero una y después la otra, y el resultado es otra transformación.

Klein llama **grupo de transformaciones** a una colección de transformaciones cerrada bajo la composición: si dos transformaciones están en la colección, su composición también. Los movimientos del plano, los giros y las traslaciones, forman un grupo, porque un movimiento seguido de otro es un movimiento. Los giros alrededor de un punto fijo forman un grupo más pequeño, contenido en el anterior. Hoy se exige además que cada transformación tenga su inversa en el grupo y que esté la identidad, la transformación que no mueve nada; Klein no lo dice, y el ejercicio 1 pregunta por qué no lo necesitaba en los casos que le interesaban.

Una propiedad de las figuras es un **invariante** de un grupo si no cambia cuando se aplica cualquier transformación del grupo. La longitud de un segmento es un invariante de los movimientos, porque mover un segmento no lo alarga. El ángulo entre dos rectas también. Que un punto esté a la izquierda de otro, en cambio, no lo es, porque un giro de media vuelta lo pone a la derecha.

## 3. La tesis de Klein

La idea central del folleto cabe en una frase. Lo que hace geométrica a una propiedad de una figura es que no depende de dónde está la figura, de su tamaño ni de su orientación. Por tanto, las propiedades geométricas son exactamente las que no cambian bajo los movimientos, las semejanzas y las reflexiones. Klein llama a ese conjunto de transformaciones el **grupo principal**, y dice que las propiedades geométricas se caracterizan por ser invariantes bajo él. Nótese que el grupo principal incluye las ampliaciones: para Klein, la longitud absoluta de un segmento no es una propiedad geométrica, porque depende de la unidad elegida; lo son las razones entre longitudes y los ángulos.

Después viene el paso decisivo. Si quitamos la imagen sensible del espacio y lo vemos solo como una colección de puntos, ningún grupo de transformaciones tiene un privilegio sobre los demás. Cada grupo determina una geometría: la que estudia las propiedades invariantes bajo ese grupo. Con un grupo más grande hay menos invariantes, y la geometría es más pobre pero más general.

La jerarquía resultante es la siguiente, del grupo más pequeño al más grande.

1. **Geometría euclídea:** el grupo principal, con movimientos, reflexiones y semejanzas. Se conservan los ángulos y las razones entre longitudes.
2. **Geometría afín:** se añaden las transformaciones que estiran el plano en una dirección o lo inclinan, como una sombra proyectada por el sol. Se pierden los ángulos y las razones entre longitudes en direcciones distintas, pero se conservan las rectas, el paralelismo y la razón entre segmentos de una misma recta, como el punto medio.
3. **Geometría proyectiva:** se añaden las perspectivas, como la sombra de una lámpara o un dibujo con punto de fuga. Se pierde el paralelismo, porque las vías del tren se juntan en el horizonte, pero se conservan las rectas, la incidencia y una cantidad llamada **razón doble** de cuatro puntos alineados.
4. **Topología:** se admiten todas las deformaciones continuas y reversibles, como estirar una lámina de goma sin romperla. Se pierden las rectas, pero se conserva, por ejemplo, que una curva cerrada separe el plano en un dentro y un fuera, o el número de agujeros de una superficie.

Las geometrías no euclídeas entran en este esquema de una manera que Klein había mostrado en un artículo de 1871: son la geometría proyectiva en la que se fija una figura especial, una cónica, y se toma como grupo el de las transformaciones proyectivas que la dejan en su lugar. Así, la geometría euclídea y las no euclídeas resultan ser subgeometrías de la proyectiva, y la pregunta de la clase 10 sobre cuál es la "verdadera" pierde parte de su urgencia: son estudios de grupos distintos.

## 4. Invariantes y estructura

El Programa de Erlangen es un estructuralismo aplicado a la geometría, y la relación con la clase 19 es exacta. Allí un automorfismo de una estructura era una transformación que conserva todas sus relaciones, y dos posiciones eran indiscernibles si un automorfismo las intercambiaba. Klein invierte la dirección: en lugar de partir de las relaciones y buscar las transformaciones que las conservan, parte de las transformaciones y define como relaciones geométricas las que ellas conservan. Las dos direcciones se corresponden. Dar el grupo de automorfismos de una estructura y dar sus relaciones invariantes son, en los casos que estudió Klein, dos maneras de decir lo mismo.

Esto tiene una consecuencia filosófica. La pregunta "¿qué es un punto?" pierde interés, como la pregunta "¿qué es el número 3?" en la clase 19. En el párrafo 5 del folleto Klein muestra que se puede tomar como elemento del espacio cualquier figura, una recta, un par de puntos, una cónica, y que la geometría no cambia mientras el grupo sea el mismo: cambian solo el orden y la conexión de los teoremas. Lo esencial, concluye, es el grupo de transformaciones; incluso el número de dimensiones es secundario. La geometría de las rectas del espacio, que tiene cuatro dimensiones porque una recta depende de cuatro números, es la misma que la de cierta figura en un espacio de cinco dimensiones, si el grupo es el mismo.

Al final del folleto Klein compara su programa con la teoría de Évariste Galois, que había estudiado las ecuaciones algebraicas por medio de los grupos de permutaciones de sus raíces. En los dos casos, dice, el interés se concentra en grupos de cambios; solo cambian los objetos sobre los que actúan. Esa observación, que el concepto de grupo es el mismo en el álgebra y en la geometría, es una de las razones por las que el grupo se convirtió en una de las nociones centrales de la matemática del siglo XX.

## 5. Ejemplo a mano: la razón doble

Toma cuatro puntos A, B, C y D de una recta. Su **razón doble** es el número que resulta de multiplicar la distancia de A hasta C por la de B hasta D, y dividir entre el producto de la distancia de B hasta C por la de A hasta D, con signos. Si A, B, C y D están en las posiciones 0, 1, 2 y 4: (2 menos 0) por (4 menos 1) es 6; (2 menos 1) por (4 menos 0) es 4; la razón doble es 6 entre 4, es decir, 3/2.

Ahora aplica a los cuatro puntos la transformación que lleva cada x a 1 entre x más 1. Es una transformación proyectiva de la recta. Los puntos 0, 1, 2 y 4 van a 1, 1/2, 1/3 y 1/5. Calcula las distancias: las del principio eran 1, 1 y 2 entre puntos consecutivos, y ahora son 1/2, 1/6 y 2/15. Ninguna se conserva. Calcula también la razón simple entre el segmento AB y el segmento AC: antes era 1 entre 2, y ahora es menos 1/2 entre menos 2/3, es decir, 3/4. Tampoco se conserva. Pero calcula la razón doble de los nuevos puntos: (1/3 menos 1) por (1/5 menos 1/2) es menos 2/3 por menos 3/10, que es 1/5; (1/3 menos 1/2) por (1/5 menos 1) es menos 1/6 por menos 4/5, que es 2/15; y 1/5 entre 2/15 es 3/2. La razón doble es la misma.

Este es el contenido de la tesis de Klein en un caso concreto. La distancia es euclídea; la razón simple es afín; la razón doble es proyectiva. Cada cantidad pertenece a la geometría del grupo más grande que la conserva. El código de la sección 6 hace la misma comprobación con figuras del plano y cinco transformaciones, una de cada tipo. Ten en cuenta que una transformación que cambia una cantidad prueba que esa cantidad no es invariante, pero una transformación que la conserva no prueba que lo sea: para eso hace falta un teorema.

## 6. Ejemplo en Python sin dependencias

El programa define cinco transformaciones del plano, una euclídea, una semejanza, una afín, una proyectiva y una deformación continua que curva las rectas, y calcula ocho magnitudes de unas figuras antes y después de aplicarlas. Usa fracciones exactas para que las comparaciones no dependan del redondeo. Para cada magnitud imprime los grupos en los que se conservó.

```python
# El Programa de Erlangen: cada grupo de transformaciones deja fijas unas magnitudes y no otras
from fractions import Fraction as F

def euclidea(p):    # giro de 90 grados y traslación
    x, y = p
    return (-y + 2, x + 1)

def semejanza(p):   # lo anterior y además una ampliación al doble
    x, y = euclidea(p)
    return (2 * x, 2 * y)

def afin(p):        # un cizallamiento: deforma ángulos y longitudes
    x, y = p
    return (2 * x + y, y + 3)

def proyectiva(p):  # una perspectiva: no conserva el paralelismo
    x, y = p
    d = x + 2 * y + 3
    return (F(x + y, d), F(x - y, d))

def continua(p):    # una deformación continua y reversible que curva las rectas
    x, y = p
    x = x + y ** 3
    return (x, y + x ** 3)

def resta(p, q):
    return (q[0] - p[0], q[1] - p[1])

def dist2(p, q):
    v = resta(p, q)
    return v[0] ** 2 + v[1] ** 2

def cruz(u, v):
    return u[0] * v[1] - u[1] * v[0]

def cos2(vertice, p, q):
    u, v = resta(vertice, p), resta(vertice, q)
    punto = u[0] * v[0] + u[1] * v[1]
    return F(punto ** 2, (u[0] ** 2 + u[1] ** 2) * (v[0] ** 2 + v[1] ** 2))

def alineados(p, q, r):
    return cruz(resta(p, q), resta(p, r)) == 0

def razon_simple(a, b, c):     # AB dividido entre AC, para puntos de una recta no vertical
    return F(b[0] - a[0], 1) / (c[0] - a[0])

def razon_doble(a, b, c, d):   # la razón doble de cuatro puntos de una recta no vertical
    x = [F(t[0], 1) for t in (a, b, c, d)]
    return (x[2] - x[0]) * (x[3] - x[1]) / ((x[2] - x[1]) * (x[3] - x[0]))

# Cuatro puntos en la recta y = 2x + 1, un triángulo rectángulo y un segmento paralelo a PQ
A, B, C, D = (0, 1), (1, 3), (2, 5), (4, 9)
P, Q, R, S = (1, 1), (4, 1), (1, 5), (4, 5)

magnitudes = {
    "longitud de PQ": lambda t: dist2(t(P), t(Q)),
    "razón entre PQ y PR": lambda t: F(dist2(t(P), t(Q)), dist2(t(P), t(R))),
    "coseno al cuadrado del ángulo en P": lambda t: cos2(t(P), t(Q), t(R)),
    "PQ paralelo a RS": lambda t: cruz(resta(t(P), t(Q)), resta(t(R), t(S))) == 0,
    "razón AB entre AC": lambda t: razon_simple(t(A), t(B), t(C)),
    "razón doble de A, B, C, D": lambda t: razon_doble(t(A), t(B), t(C), t(D)),
    "A, B, C alineados": lambda t: alineados(t(A), t(B), t(C)),
    "A, B, C, D distintos": lambda t: len({t(A), t(B), t(C), t(D)}) == 4,
}
grupos = {"euclídeo": euclidea, "semejanzas": semejanza, "afín": afin,
          "proyectivo": proyectiva, "continuo": continua}
identidad = lambda p: p

for nombre, m in magnitudes.items():
    antes = m(identidad)
    fila = [g for g, t in grupos.items() if m(t) == antes]
    print(f"{nombre} (vale {antes}): se conserva en {', '.join(fila)}")

# Salida:
# longitud de PQ (vale 9): se conserva en euclídeo
# razón entre PQ y PR (vale 9/16): se conserva en euclídeo, semejanzas
# coseno al cuadrado del ángulo en P (vale 0): se conserva en euclídeo, semejanzas
# PQ paralelo a RS (vale True): se conserva en euclídeo, semejanzas, afín
# razón AB entre AC (vale 1/2): se conserva en euclídeo, semejanzas, afín
# razón doble de A, B, C, D (vale 3/2): se conserva en euclídeo, semejanzas, afín, proyectivo
# A, B, C alineados (vale True): se conserva en euclídeo, semejanzas, afín, proyectivo
# A, B, C, D distintos (vale True): se conserva en euclídeo, semejanzas, afín, proyectivo, continuo
```

La salida es una escalera. La longitud solo sobrevive a los movimientos; la razón entre longitudes y el ángulo sobreviven también a la semejanza; el paralelismo y la razón simple, también a la transformación afín; la razón doble y la alineación, también a la proyectiva; y la distinción de los puntos, incluso a la deformación continua. Es la jerarquía de la sección 3 leída de abajo arriba.

## 7. De los grupos a las categorías

En 1945 Samuel Eilenberg y Saunders Mac Lane publicaron un artículo titulado "General Theory of Natural Equivalences", "Teoría general de las equivalencias naturales", en el que introdujeron las nociones de categoría, funtor y transformación natural. Su motivación venía de la topología algebraica, pero ellos mismos señalaron, en paráfrasis, que su teoría podía verse como una continuación del Programa de Erlangen: donde Klein tenía un espacio con su grupo de transformaciones, ellos tenían una categoría con su álgebra de aplicaciones.

Una **categoría** consta de objetos y de flechas. Cada flecha va de un objeto a otro. Dos flechas se pueden componer cuando la segunda empieza donde termina la primera. Cada objeto tiene una flecha identidad. Y la composición cumple dos leyes: componer con la identidad no cambia nada, y componer tres flechas da lo mismo sin importar cómo se agrupen. Eso es todo. Los conjuntos con las funciones forman una categoría; los grupos con los homomorfismos, otra; los espacios topológicos con las funciones continuas, otra.

Tres observaciones conectan esta definición con lo anterior. Primera: un grupo, como el de Klein, es una categoría con un solo objeto en la que toda flecha tiene inversa; las flechas son las transformaciones y la composición es la del grupo. Segunda: en una categoría no se habla de los elementos de los objetos, sino de las flechas entre ellos, y sin embargo se puede definir todo lo que importa. Un **isomorfismo** es una flecha que tiene una flecha inversa; dos objetos isomorfos tienen exactamente las mismas flechas con todos los demás, y por tanto no hay nada que la categoría pueda decir de uno y no del otro. Tercera: muchas construcciones se definen por una **propiedad universal**, que dice cómo se relaciona un objeto con todos los demás, y no de qué está hecho. Una propiedad universal determina el objeto salvo isomorfismo, que es exactamente lo que el estructuralista quería: el objeto queda determinado por su lugar en la red de flechas.

El segundo programa, en la sección 9, construye una categoría pequeña y comprueba estas ideas.

## 8. Lectura: Klein, el Programa de Erlangen

**Contexto.** El folleto se imprimió en Erlangen en 1872, en la editorial de Andreas Deichert. Los pasajes traducidos son el comienzo del párrafo 1, que define los grupos y el grupo principal y plantea el problema general; una frase del párrafo 5, sobre la elección del elemento del espacio; y una frase de las observaciones finales, sobre Galois. Klein usa "cambio" y "transformación" como sinónimos. "Variedad" traduce "Mannigfaltigkeit", el término de Riemann para un espacio de cualquier número de dimensiones. "Adjuntar" un grupo quiere decir tomarlo como base del estudio. En la frase sobre las propiedades que no dependen "del sentido en que están ordenadas sus partes", Klein se refiere a la orientación, la diferencia entre una figura y su imagen en el espejo. Los pasajes que Klein escribió en cursiva se dan aquí en letra normal.

> (A) El concepto más esencial que es necesario en las exposiciones siguientes es el de un grupo de cambios del espacio.
>
> Cualquier número de transformaciones del espacio, compuestas, dan siempre de nuevo una transformación. Si una serie dada de transformaciones tiene la propiedad de que todo cambio que resulta por composición de las que le pertenecen le pertenece a su vez, la serie se llamará un grupo de transformaciones.
>
> (B) Hay ahora transformaciones del espacio que dejan sin cambio en absoluto las propiedades geométricas de las figuras espaciales. En efecto, las propiedades geométricas son, por su concepto, independientes de la posición que ocupa en el espacio la figura que se estudia, de su tamaño absoluto y, por último, también del sentido en que están ordenadas sus partes. Las propiedades de una figura espacial quedan, pues, sin cambio por todos los movimientos del espacio, por sus transformaciones de semejanza, por el proceso de la reflexión, así como por todas las transformaciones que se componen de estas. Al conjunto de todas estas transformaciones lo llamamos el grupo principal de cambios del espacio; las propiedades geométricas no se alteran por las transformaciones del grupo principal. También se puede decir a la inversa: las propiedades geométricas se caracterizan por su invariabilidad frente a las transformaciones del grupo principal.
>
> (C) Despojémonos ahora de la imagen sensible, matemáticamente inesencial, y veamos en el espacio solo una variedad de varias dimensiones, es decir, de tres, si nos atenemos a la representación habitual del punto como elemento del espacio. Por analogía con las transformaciones del espacio, hablamos de transformaciones de la variedad; también ellas forman grupos. Solo que ya no hay, como en el espacio, un grupo que se distinga de los demás por su importancia; cada grupo tiene los mismos derechos que cualquier otro. Como generalización de la geometría surge así el siguiente problema general: dada una variedad y en ella un grupo de transformaciones, se deben estudiar las figuras que pertenecen a la variedad respecto de aquellas propiedades que no se alteran por las transformaciones del grupo.
>
> Lo que conviene subrayar especialmente es la arbitrariedad que existe en cuanto a la elección del grupo de transformaciones que se adjunta, y la igualdad de derechos, que de ahí se sigue y que debe entenderse en este sentido, de todos los modos de consideración que caen bajo la exigencia general.
>
> (D) Pero mientras pongamos como base de la investigación geométrica el mismo grupo de cambios, el contenido de la geometría permanece inalterado; es decir, todo teorema que resultaba con una elección del elemento del espacio es también un teorema con cualquier otra elección; solo cambian el orden y el encadenamiento de los teoremas. Lo esencial es, pues, el grupo de transformaciones; el número de dimensiones que queramos atribuir a una variedad aparece como algo secundario.
>
> (E) En la teoría de Galois, como aquí, el interés se concentra en grupos de cambios. Los objetos a los que se refieren los cambios son, ciertamente, distintos: allí se trata de un número finito de elementos discretos, aquí del número infinito de elementos de una variedad continua.
>
> — Felix Klein, *Vergleichende Betrachtungen über neuere geometrische Forschungen* (1872), párrafos 1 y 5 y observaciones finales (traducción propia desde el alemán).

**Preguntas guía.**

1. En el pasaje A, ¿qué condición pone Klein para que una colección de transformaciones sea un grupo? ¿Qué condiciones de la definición actual faltan?
2. En el pasaje B, ¿por qué el tamaño absoluto no es una propiedad geométrica? ¿Estás de acuerdo?
3. En el pasaje C, ¿qué quiere decir "despojarse de la imagen sensible"? Compáralo con la frase de Poincaré de la clase 19 y con los axiomas de Hilbert de la clase 10.
4. ¿En qué sentido tienen "los mismos derechos" todos los grupos? ¿Quiere decir Klein que todas las geometrías son igual de interesantes?
5. En el pasaje D, ¿por qué el número de dimensiones sería secundario? ¿Qué es entonces lo que hace a una geometría ser la que es?

**Comentario.** El pasaje B contiene una definición de lo geométrico que parece modesta y es revolucionaria. No dice qué son las figuras ni qué es el espacio; dice qué transformaciones no importan, y define las propiedades geométricas como las que sobreviven a ellas. Es una definición por invariancia, y el resto del folleto la explota. El pasaje C da el paso que convierte una observación sobre la geometría elemental en un programa: si se quita la imagen sensible, ningún grupo es privilegiado, y cada grupo da una geometría. La "igualdad de derechos" no es un juicio sobre el interés de cada geometría, sino sobre su legitimidad: la geometría proyectiva no es una geometría euclídea incompleta, sino el estudio de otro grupo, con el mismo derecho a existir.

El pasaje D lleva la idea hasta el final. Si se puede cambiar el elemento del espacio, el punto por la recta o la cónica, sin que cambie la geometría, entonces los elementos no son lo esencial. Lo esencial es cómo se transforman. Es la misma conclusión que Poincaré expresaría treinta años después sobre los números, y que Benacerraf convertiría en argumento: los objetos son intercambiables, las relaciones no. Y el pasaje E anuncia el siguiente paso: si el grupo es el mismo concepto en el álgebra de Galois y en la geometría, entonces lo que hay que estudiar no son los objetos de cada disciplina, sino las transformaciones mismas, en abstracto. Ese es el paso que darían el álgebra abstracta del siglo XX y, después, la teoría de categorías.

Hay una limitación que conviene señalar. El programa de Klein funciona para las geometrías que tienen un grupo de transformaciones que actúa sobre todo el espacio, y en la geometría de Riemann, en la que la curvatura cambia de un punto a otro, eso en general no ocurre. La geometría diferencial del siglo XX, con Élie Cartan, tuvo que combinar las ideas de Klein y de Riemann, y por eso el programa no es la última palabra sobre qué es una geometría. Pero su idea central, que se entiende una estructura por sus transformaciones, sobrevivió a sus límites.

## 9. Los conjuntos escritos con flechas

Si una estructura se puede describir por sus flechas, ¿se puede describir así también la teoría de conjuntos, que es la base de todas las estructuras? En 1964 William Lawvere publicó un artículo breve titulado "An Elementary Theory of the Category of Sets", "Una teoría elemental de la categoría de los conjuntos", que respondía que sí. En lugar de empezar por la relación de pertenencia, como Zermelo, Lawvere empezaba por los conjuntos y las funciones, y escribía axiomas sobre cómo se componen las funciones.

Dos ideas de esa teoría muestran su espíritu. La primera es cómo se definen los elementos. En la teoría de Lawvere hay un objeto especial, que se escribe 1, con la propiedad de que de cada objeto sale exactamente una flecha hacia él; es, en la categoría de los conjuntos, un conjunto de un solo elemento. Un **elemento** de un conjunto X es entonces una flecha de 1 en X: elegir una flecha así es elegir un punto de X. La pertenencia deja de ser primitiva y se vuelve un caso de la composición.

La segunda es cómo se definen los números naturales. Lawvere los define como un objeto N con una flecha cero, de 1 en N, y una flecha siguiente, de N en N, que cumple una propiedad universal: para cualquier objeto X con un elemento inicial y una flecha de X en X, hay exactamente una flecha de N en X que lleva el cero al elemento inicial y que convierte el siguiente en la flecha de X. Esta propiedad es el teorema de definición por recursión de Dedekind, el párrafo 126 de la clase 18, convertido en definición. Y de ella se sigue que dos objetos con esa propiedad son isomorfos, por un isomorfismo único, que es el teorema de categoricidad de Dedekind en el lenguaje de las flechas. Ernie y Johnny tienen dos objetos de números naturales distintos, y la propiedad universal da la única flecha que traduce uno en otro.

```python
# Categorías: lo que importa son las flechas y cómo se componen
from itertools import product, permutations

# 1. La categoría de los conjuntos finitos, con conjuntos de 0 a 3 elementos
objetos = {n: tuple(range(n)) for n in range(4)}

def flechas(a, b):
    """Todas las funciones de a en b, cada una como la tupla de sus imágenes."""
    return list(product(objetos[b], repeat=a))

def componer(g, f):
    """Primero f, después g."""
    return tuple(g[x] for x in f)

def identidad(a):
    return objetos[a]

print("Número de flechas de a en b (filas a, columnas b):")
for a in objetos:
    print(f"a = {a}:", [len(flechas(a, b)) for b in objetos])

ok_asoc = all(componer(h, componer(g, f)) == componer(componer(h, g), f)
              for a, b, c, d in product(range(3), repeat=4)
              for f in flechas(a, b) for g in flechas(b, c) for h in flechas(c, d))
ok_id = all(componer(identidad(b), f) == f == componer(f, identidad(a))
            for a, b in product(objetos, repeat=2) for f in flechas(a, b))
print("Asociatividad comprobada en los objetos 0, 1 y 2:", ok_asoc, " identidades:", ok_id)

def isomorfismos(a, b):
    return [f for f in flechas(a, b)
            if any(componer(g, f) == identidad(a) and componer(f, g) == identidad(b) for g in flechas(b, a))]

print("Isomorfismos del objeto 3 en sí mismo:", len(isomorfismos(3, 3)), " del 2 en el 3:", len(isomorfismos(2, 3)))
print("Los elementos del objeto 3, vistos como flechas desde el objeto 1:", flechas(1, 3))

# 2. Un grupo es una categoría con un solo objeto en la que toda flecha se puede deshacer
ID4 = (0, 1, 2, 3)
giros = [tuple((k + j) % 4 for k in range(4)) for j in range(4)]
simetrias = [componer(r, (0, 3, 2, 1)) for r in giros]
cuadrado = giros + simetrias
cerrado = all(componer(g, f) in cuadrado for f in cuadrado for g in cuadrado)
inversas = all(any(componer(g, f) == ID4 for g in cuadrado) for f in cuadrado)
print("Simetrías del cuadrado:", len(set(cuadrado)), " cerradas bajo composición:", cerrado, " con inversas:", inversas)

# 3. Los números naturales como objeto con una propiedad universal (Lawvere, 1964)
def recursion(x0, f):
    """La única flecha h con h(0) = x0 y h(siguiente de n) = f(h(n))."""
    def h(n):
        x = x0
        for _ in range(n):
            x = f(x)
        return x
    return h

def zermelo(n):
    return recursion(frozenset(), lambda s: frozenset({s}))(n)

def von_neumann(n):
    return recursion(frozenset(), lambda s: s | {s})(n)

reloj = recursion(0, lambda x: (x + 1) % 12)
rayas = recursion("", lambda s: s + "I")
print("Hacia un reloj de 12 horas:", [reloj(n) for n in range(15)])
print("Hacia las rayas:", [rayas(n) for n in range(5)])

# La flecha única de los naturales de von Neumann en los de Zermelo, y su inversa
ida = {von_neumann(n): zermelo(n) for n in range(8)}
vuelta = {zermelo(n): von_neumann(n) for n in range(8)}
print("Ida y vuelta devuelven cada número de von Neumann:", all(vuelta[ida[von_neumann(n)]] == von_neumann(n) for n in range(8)))

# Unicidad: entre todas las funciones de {0, ..., 4} en un reloj de 3 horas, solo una cumple las dos condiciones
candidatas = [h for h in product(range(3), repeat=5)
              if h[0] == 0 and all(h[k + 1] == (h[k] + 1) % 3 for k in range(4))]
print("Funciones de {0, ..., 4} en el reloj de 3 horas:", 3 ** 5, " cumplen las condiciones:", len(candidatas), candidatas)

# Salida:
# Número de flechas de a en b (filas a, columnas b):
# a = 0: [1, 1, 1, 1]
# a = 1: [0, 1, 2, 3]
# a = 2: [0, 1, 4, 9]
# a = 3: [0, 1, 8, 27]
# Asociatividad comprobada en los objetos 0, 1 y 2: True  identidades: True
# Isomorfismos del objeto 3 en sí mismo: 6  del 2 en el 3: 0
# Los elementos del objeto 3, vistos como flechas desde el objeto 1: [(0,), (1,), (2,)]
# Simetrías del cuadrado: 8  cerradas bajo composición: True  con inversas: True
# Hacia un reloj de 12 horas: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 0, 1, 2]
# Hacia las rayas: ['', 'I', 'II', 'III', 'IIII']
# Ida y vuelta devuelven cada número de von Neumann: True
# Funciones de {0, ..., 4} en el reloj de 3 horas: 243  cumplen las condiciones: 1 [(0, 1, 2, 0, 1)]
```

La primera parte de la salida reproduce, en una categoría pequeña, lo que Lawvere hace con todos los conjuntos. De un conjunto de a elementos a uno de b elementos hay b elevado a la potencia a flechas; del conjunto vacío a cualquier otro hay exactamente una, la función vacía, y de un conjunto no vacío al vacío no hay ninguna. Los isomorfismos de un conjunto de 3 elementos en sí mismo son las 6 permutaciones, y entre conjuntos de tamaños distintos no hay ninguno. Los elementos del conjunto de 3 elementos son las 3 flechas que llegan a él desde el conjunto de 1 elemento. La segunda parte construye el grupo de simetrías del cuadrado como una categoría de un solo objeto con 8 flechas. La tercera aplica la propiedad universal de los números naturales hacia un reloj, hacia las rayas y hacia los conjuntos de Zermelo, y la última línea comprueba la unicidad en un caso pequeño: entre 243 funciones posibles, solo una cumple las dos condiciones.

## 10. ¿Pueden las categorías ser un fundamento?

Después del artículo de 1964, Lawvere propuso en 1966 ir más lejos y tomar como fundamento la categoría de todas las categorías. A partir de los años setenta, la teoría de los **topos**, desarrollada por Lawvere y Myles Tierney a partir de ideas de Alexander Grothendieck, mostró que hay muchas categorías que se comportan como universos de conjuntos, cada uno con su propia lógica, y en algunas de ellas no vale el tercero excluido. La lógica intuicionista de Brouwer, de la clase 11, aparece así de manera natural, como la lógica interna de ciertos universos.

La propuesta de las categorías como fundamento recibió objeciones serias. En 1977 Solomon Feferman señaló, en paráfrasis, que la noción de categoría presupone la de colección: para hablar de los objetos y las flechas de una categoría hay que hablar de colecciones de objetos y de flechas, y por tanto la teoría de categorías no puede ser lógicamente anterior a una teoría de colecciones como la de conjuntos. En 2003 Geoffrey Hellman, el del estructuralismo modal de la clase 19, preguntó en un artículo si la teoría de categorías ofrece de verdad un marco para el estructuralismo, y respondió que tiene un problema con el lugar donde "viven" las categorías: sus axiomas dicen cómo son, pero no afirman que exista ninguna, y por tanto necesitan apoyarse en algo exterior.

Los defensores, entre ellos Steve Awodey y Colin McLarty, respondieron que la objeción confunde dos cosas. Una categoría no es una colección de objetos y flechas que haya que construir primero, sino un esquema: los axiomas de una teoría categórica describen una forma, y cualquier sistema que la cumpla sirve. En un artículo de 2004, Awodey respondió a Hellman, en paráfrasis, que esa es precisamente la idea del estructuralismo: la matemática no afirma la existencia de un universo de objetos, sino lo que se sigue de ciertas condiciones estructurales, y la teoría de categorías es el lenguaje que hace explícita esa práctica. El debate sigue abierto, y se parece al de las variantes de la clase 19: los defensores de las categorías tienden a un estructuralismo sin objetos, y sus críticos piden que alguien diga dónde están las estructuras.

## 11. Estructuras isomorfas, estructuras iguales

En la práctica, los matemáticos tratan los objetos isomorfos como si fueran el mismo. Hablan de "el" grupo de cuatro elementos con un elemento de orden cuatro, aunque haya infinitas maneras de construirlo, porque todas son isomorfas. Pero en la teoría de conjuntos, que es el fundamento oficial, dos conjuntos isomorfos no son iguales, y cada vez que se pasa de uno a otro hay que transportar los teoremas a mano. Es la misma distancia entre la práctica y el fundamento que motivó el argumento de Benacerraf.

La **teoría homotópica de tipos**, desarrollada en torno a 2010 por el matemático Vladimir Voevodsky y otros, y expuesta en un libro colectivo publicado en 2013 por el Instituto de Estudios Avanzados de Princeton, propone un fundamento en el que esa distancia desaparece. Su axioma central, el de **univalencia**, dice, en forma aproximada, que dos tipos equivalentes son iguales, y como consecuencia, que dos estructuras isomorfas son iguales: todo lo que se demuestra de una vale automáticamente de la otra. Es el estructuralismo convertido en una regla de la lógica, y se puede implementar en asistentes de demostración como los de la clase 16. Voevodsky contó que una de sus motivaciones fue haber encontrado errores en artículos suyos ya publicados, y la convicción de que las demostraciones de la matemática actual son demasiado complejas para revisarlas sin ayuda de una computadora.

## 12. Balance del módulo 05 y del recorrido

El módulo empezó con Dedekind preguntando qué le falta a los racionales y qué son los números naturales, y terminó con una respuesta que habría sorprendido a Platón, de la clase 01: los números, las figuras y los conjuntos no son objetos con una naturaleza propia, sino lugares en estructuras, y las estructuras se entienden por sus transformaciones. Dedekind dio la idea, Poincaré la frase, Benacerraf el argumento, Klein el método y la teoría de categorías el lenguaje.

Visto desde aquí, el curso entero ha sido una discusión sobre los objetos de las matemáticas. El módulo 01 preguntó de qué hablan las matemáticas, y las respuestas fueron objetos: las Formas, las abstracciones de las cosas, las formas de la intuición, las regularidades de la experiencia. El módulo 02 intentó reducirlos a la lógica y a los conjuntos, y encontró paradojas. El módulo 03 intentó prescindir de ellos, con los signos de Hilbert o las construcciones de Brouwer. El módulo 04 mostró que, se tome la posición que se tome, ningún sistema formal captura toda la verdad matemática. Y el módulo 05 propone que la pregunta por los objetos estaba mal planteada, y que lo que la matemática conoce son las relaciones. No es la última palabra: el dilema de la clase 01, cómo podemos conocer algo abstracto, sigue en pie para las estructuras, y el problema de la identidad muestra que tampoco las estructuras son transparentes. Pero es la respuesta en la que más matemáticos se reconocen cuando describen lo que hacen.

## 13. Ejercicios

1. Klein define un grupo solo por la condición de que la composición de dos transformaciones de la colección esté en la colección. Da un ejemplo de colección infinita de transformaciones de la recta que cumpla esa condición y no contenga las inversas. ¿Por qué en una colección finita de transformaciones la condición de Klein basta?
2. ¿Es un grupo el conjunto de las traslaciones del plano? ¿Y el de los giros de 90 grados alrededor de distintos puntos, sin las traslaciones? Justifica tu respuesta.
3. Calcula la razón doble de los puntos 1, 2, 3 y 4, y la de sus imágenes por la transformación que lleva cada x a 1 entre x. ¿Coinciden?
4. Para cada una de las cuatro geometrías de la sección 3, da una propiedad que sea invariante en ella y no en la siguiente.
5. Explica por qué una deformación continua puede convertir un cuadrado en un círculo, y por qué no puede convertir un círculo en una figura en forma de ocho.
6. En la categoría de los conjuntos finitos, ¿cuántas flechas hay de un conjunto de 0 elementos en uno de 0 elementos? ¿Por qué tiene sentido que 0 elevado a 0 sea 1?
7. Comprueba que el grupo de simetrías del cuadrado, visto como categoría, cumple las leyes de identidad y de asociatividad. ¿Cuántos objetos tiene? ¿Cuántas flechas?
8. Demuestra, por inducción, que la flecha de la propiedad universal de los números naturales es única: si dos flechas h y k cumplen las dos condiciones, entonces h y k coinciden en todos los números.
9. Usa la propiedad universal para mostrar que si dos objetos N y M la tienen, hay flechas de N en M y de M en N que, compuestas, dan las identidades.
10. ¿Es el Programa de Erlangen un estructuralismo ante rem, eliminativo o modal? Argumenta usando la lectura.

## 14. Respuestas razonadas

1. Las traslaciones de la recta hacia la derecha por cantidades positivas, las que llevan x a x más t con t mayor que 0, forman una colección cerrada bajo la composición, porque trasladar t y después s es trasladar t más s, que es positivo. Pero ninguna tiene su inversa en la colección, porque la inversa traslada hacia la izquierda. En una colección finita de transformaciones, en cambio, si f está en la colección, también lo están f compuesta consigo misma, y la compuesta tres veces, y así; como la colección es finita, en algún momento se repite una potencia, y de ahí se sigue que alguna potencia de f es la identidad y que la anterior a ella es la inversa de f. Las colecciones que Klein usaba, como los movimientos o las transformaciones proyectivas, ya contenían las inversas, y por eso no necesitaba exigirlo.

2. Las traslaciones forman un grupo: una traslación seguida de otra es una traslación, la traslación nula es la identidad y cada traslación tiene como inversa la traslación opuesta. Los giros de 90 grados alrededor de puntos distintos no: un giro de 90 grados alrededor de un punto seguido de un giro de menos 90 grados alrededor de otro punto da una traslación, que no es un giro. Para tener un grupo hay que incluir las traslaciones y los giros de 180 y de 270 grados, y entonces se obtiene un grupo más grande.

3. Para 1, 2, 3 y 4: (3 menos 1) por (4 menos 2) es 4; (3 menos 2) por (4 menos 1) es 3; la razón doble es 4/3. Las imágenes son 1, 1/2, 1/3 y 1/4. Para ellas: (1/3 menos 1) por (1/4 menos 1/2) es menos 2/3 por menos 1/4, que es 1/6; (1/3 menos 1/2) por (1/4 menos 1) es menos 1/6 por menos 3/4, que es 1/8; y 1/6 entre 1/8 es 4/3. Coinciden, como debe ser, porque llevar x a 1 entre x es una transformación proyectiva de la recta.

4. Euclídea: el ángulo entre dos rectas, que una transformación afín puede cambiar. Afín: el paralelismo, que una perspectiva destruye. Proyectiva: que tres puntos estén alineados, que una deformación continua puede romper. Topológica: por ejemplo, que una curva cerrada sin cortes divida el plano en dos regiones, que es invariante bajo toda deformación continua y reversible; como la topología es la más general de las cuatro, no hay una geometría "siguiente" en la lista, aunque podría añadirse la de todas las transformaciones, en la que casi nada es invariante.

5. Un cuadrado se puede deformar en un círculo redondeando las esquinas, sin cortar ni pegar, y la deformación inversa es también continua. Un círculo no se puede convertir en un ocho porque el ocho tiene un punto en el que se cruzan dos tramos, y quitar ese punto deja el ocho en dos pedazos, mientras que quitar cualquier punto del círculo lo deja en uno solo. Una deformación continua y reversible lleva el punto quitado a un punto quitado y conserva el número de pedazos, así que no puede convertir uno en otro. El número de pedazos que quedan al quitar un punto es un invariante topológico.

6. Hay exactamente una: la función vacía, que no tiene que asignar nada porque no hay elementos de partida. En general hay b elevado a la potencia a funciones de un conjunto de a elementos en uno de b, y el caso de a igual a 0 y b igual a 0 da una función, lo que justifica que 0 elevado a 0 se tome como 1 en combinatoria. La salida del segundo programa lo muestra en la primera fila.

7. Tiene un objeto, el cuadrado, y 8 flechas, las 4 rotaciones y las 4 reflexiones. La identidad es la rotación de 0 grados, y componer con ella no cambia nada. La asociatividad vale porque la composición de transformaciones es siempre asociativa: hacer f, luego g y luego h es lo mismo se agrupe como se agrupe. El programa comprueba además que la colección es cerrada y que cada flecha tiene inversa, lo que hace de esta categoría un grupo.

8. Sean h y k dos flechas que llevan el cero al elemento inicial x y que cumplen que la imagen del siguiente de n es f aplicada a la imagen de n. Entonces h y k coinciden en el cero, porque las dos lo llevan a x. Y si coinciden en n, coinciden en el siguiente de n, porque h del siguiente es f de h de n, k del siguiente es f de k de n, y h de n es igual a k de n. Por inducción, coinciden en todos los números. En el lenguaje de Lawvere, la inducción misma se demuestra con la propiedad universal, y este argumento se convierte en la parte de "exactamente una" de la definición.

9. Como M tiene un cero y un siguiente, la propiedad universal de N da una flecha f de N en M que respeta el cero y el siguiente. Del mismo modo, la de M da una flecha g de M en N. La composición de f seguida de g es una flecha de N en N que respeta el cero y el siguiente; pero la identidad de N también lo hace, y por la unicidad de la propiedad universal de N, aplicada con X igual a N, las dos coinciden. Lo mismo para la otra composición. Por tanto N y M son isomorfos, y el isomorfismo es único. Es el teorema de categoricidad de Dedekind, de la clase 18, demostrado sin mencionar ningún elemento.

10. La lectura más natural es eliminativa. Klein no afirma que exista un objeto abstracto llamado "la geometría proyectiva" aparte de los espacios con sus grupos; dice que, dado un espacio y un grupo, se estudian las propiedades invariantes, y que el elemento del espacio se puede cambiar sin que cambie el contenido. Eso es hablar de todos los sistemas de cierta forma, no de una forma que exista por sí misma. Se puede argumentar también a favor de una lectura ante rem: el pasaje D dice que lo esencial es el grupo, y el grupo, entendido en abstracto como en la observación sobre Galois, parece un objeto que se comparte entre muchos sistemas. Lo que es seguro es que Klein no pensaba en estos términos, que son de un siglo después, y que su texto se presta a las dos lecturas.

## 15. Conexión con la investigación

En matemáticas, el Programa de Erlangen sigue vivo en la geometría y en la física. Las teorías físicas se clasifican por sus grupos de simetría, y el teorema de Emmy Noether, de 1918, asocia a cada simetría continua una cantidad que se conserva: la invariancia bajo traslaciones en el tiempo da la conservación de la energía. La física de partículas del siglo XX se organizó en torno a grupos de simetría, y el "modelo estándar" se describe por un grupo concreto. En la geometría actual, la noción de "geometría de Cartan" combina el programa de Klein con la geometría de Riemann.

En el aprendizaje automático, una corriente reciente llamada **aprendizaje profundo geométrico** se presenta explícitamente como un Programa de Erlangen para las redes neuronales: clasifica las arquitecturas por los grupos de simetría que respetan. Una red convolucional para imágenes es invariante bajo traslaciones, porque un gato es un gato en cualquier parte de la foto; una red de grafos lo es bajo las permutaciones de los nodos, porque el orden en que se numeran no importa; y las redes para moléculas respetan los giros del espacio. La pregunta de Klein, qué transformaciones no deben cambiar el resultado, se ha convertido en un principio de diseño.

En los fundamentos, la teoría de categorías es hoy el lenguaje habitual de la geometría algebraica, de la topología algebraica y de una parte de la informática teórica, en la semántica de los lenguajes de programación y en los sistemas de tipos. La teoría homotópica de tipos y sus variantes son un campo de investigación activo, con bibliotecas de demostraciones formalizadas en varios asistentes. Y el debate filosófico sobre si las categorías pueden ser un fundamento autónomo continúa, ahora con la pregunta añadida de qué significa la univalencia para la noción de identidad.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Klein, *Vergleichende Betrachtungen über neuere geometrische Forschungen* (1872), en el Proyecto Gutenberg](https://gutenberg.org/ebooks/38033) — el folleto completo en alemán, con las notas finales.
- [Klein, "A Comparative Review of Recent Researches in Geometry", traducción de M. W. Haskell (1892), en arXiv](https://arxiv.org/abs/0807.3161v1) — la traducción inglesa clásica, transcrita.

**Gratuitos**

- [Marquis, "Category Theory", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/archives/spr2024/entries/category-theory/) — la historia de la teoría, la teoría de Lawvere y el debate sobre las categorías como fundamento (inglés).
- [Schiemer, "Structuralism in the Philosophy of Mathematics", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/structuralism-mathematics/) — la sección 4 trata el estructuralismo categórico (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — el capítulo sobre el estructuralismo sirve de marco general para esta clase y la anterior (inglés).
