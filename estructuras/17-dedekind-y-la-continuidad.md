---
title: "17 · Dedekind y la continuidad"
layout: default
nav_order: 1
permalink: /estructuras/dedekind-y-la-continuidad/
parent: "05 · Estructuras"
---
# 17 · Dedekind y la continuidad: qué le falta a los números racionales

**Duración sugerida:** 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** las clases 02 (Aristóteles y el infinito potencial), 05 (Cantor y el argumento diagonal) y 09 (Kronecker y los números enteros).

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

En el otoño de 1858, un profesor joven del Politécnico de Zúrich tenía que enseñar cálculo por primera vez, y se encontró con que no sabía justificar con rigor un teorema que todos usaban: que una cantidad que crece siempre, pero sin pasar de cierto límite, tiene que acercarse a un valor límite. Recurría a dibujos, a la intuición de la recta, y eso lo dejaba insatisfecho. El 24 de noviembre de ese año encontró la respuesta, y catorce años después la publicó en un folleto de veinticuatro páginas: *Continuidad y números irracionales*. El profesor era Richard Dedekind, y su idea, la **cortadura**, es todavía una de las dos maneras estándar de construir los números reales.

Las secciones 1 a 7 presentan a Dedekind, el problema de los huecos de los racionales, la definición de cortadura y lo que significa "crear" un número. Haz a mano el ejercicio de la sección 5 antes de correr el código. La sección 8 es la lectura: pasajes del prólogo y de los párrafos 3, 4 y 6 del folleto de 1872, traducidos del alemán. Las secciones 9 a 12 tratan la crítica de Russell, la comparación con Eudoxo y con Cantor, la lectura estructuralista de Dedekind y la relación con los números que calcula una computadora.

## Qué aprenderás

- Situar a Richard Dedekind en la aritmetización del análisis del siglo XIX.
- Explicar por qué los números racionales tienen "huecos" y qué significa que la recta sea continua.
- Definir una cortadura de Dedekind y construir con ella los números irracionales.
- Reconstruir la demostración de Dedekind de que la cortadura de la raíz cuadrada de 2 no tiene ni máximo abajo ni mínimo arriba.
- Explicar en qué sentido el principio de continuidad es, para Dedekind, un axioma sobre la recta.
- Discutir las interpretaciones filosóficas de la "creación" de números: la de Dedekind, la de Russell y la estructuralista.
- Implementar en Python cortaduras como reglas, la función de Dedekind que acerca a la raíz de 2 y el cálculo de un producto de cortaduras.

## 1. Richard Dedekind

Julius Wilhelm Richard Dedekind (1831–1916) nació en Braunschweig, en el norte de Alemania, y estudió en Gotinga, donde fue el último doctorando de Carl Friedrich Gauss y amigo de Bernhard Riemann. Escuchó también las clases de Peter Gustav Lejeune Dirichlet, cuyas lecciones de teoría de números editaría después, añadiendo apéndices que contienen algunas de sus propias ideas más importantes, como la noción de ideal en álgebra. De 1858 a 1862 enseñó en el Politécnico de Zúrich, y desde 1862 hasta su jubilación en la Escuela Técnica Superior de Braunschweig, una institución modesta para alguien de su talla. Nunca se casó y vivió con su hermana. Murió en 1916, a los ochenta y cuatro años.

Dedekind publicó poco y despacio, pero casi todo lo que publicó cambió alguna rama de las matemáticas. En álgebra, introdujo nociones como las de anillo de enteros algebraicos, ideal y módulo, y una manera de trabajar con conjuntos de objetos y con las operaciones entre ellos que es el antecedente directo del álgebra abstracta del siglo XX. En los fundamentos, escribió dos folletos breves: *Continuidad y números irracionales*, de 1872, que es el tema de esta clase, y *¿Qué son y para qué sirven los números?*, de 1888, que es el tema de la siguiente. Se atribuye a Emmy Noether, una de las fundadoras del álgebra moderna, la costumbre de decir a sus estudiantes: "Todo está ya en Dedekind".

## 2. Los huecos de los racionales

Los números racionales, las fracciones de enteros, tienen una propiedad que parece suficiente para cualquier medida: son **densos**. Entre dos racionales distintos, por cercanos que estén, siempre hay otro racional, por ejemplo su promedio, y por tanto infinitos. Si se marcan todos los racionales sobre una recta, no queda ningún intervalo vacío, por pequeño que sea.

Y sin embargo hay huecos. Desde la escuela pitagórica se sabe que la diagonal de un cuadrado de lado uno no se puede expresar como fracción: no hay ningún racional cuyo cuadrado sea 2. Si se dibuja la diagonal y se lleva su longitud sobre la recta a partir del cero, su extremo cae en un punto que no corresponde a ningún racional. Lo mismo pasa con infinitos otros puntos. Los racionales son densos, pero no **continuos**: la recta tiene puntos que ellos no alcanzan.

Esto plantea un problema para el cálculo. El cálculo trabaja con límites: con sucesiones de números que se acercan cada vez más a un valor. La sucesión 1, 1.4, 1.41, 1.414, 1.4142, y así, está formada por racionales y se acerca cada vez más a la raíz de 2. Pero si solo existen los racionales, esa sucesión no tiene límite, porque el valor al que se acerca no existe. El teorema que preocupaba a Dedekind, el de que una sucesión creciente y acotada tiene límite, es falso en los racionales. Para que el cálculo funcione hacen falta números que llenen los huecos. La pregunta es qué son esos números.

## 3. La respuesta de Dedekind: la cortadura

La respuesta tradicional era geométrica: los números reales son las longitudes, o las razones entre longitudes. Dedekind la rechazó, porque hacía depender la aritmética de la geometría, y la noción de longitud, como él señala, nunca se había definido con rigor. Quería que la aritmética "se desarrollara a partir de sí misma", como dice en la lectura.

Su idea parte de una observación sobre la recta. Cada punto de la recta la divide en dos partes, de modo que todo punto de una parte está a la izquierda de todo punto de la otra. Dedekind encontró la esencia de la continuidad en la afirmación recíproca: si los puntos de la recta se reparten en dos clases, de modo que todo punto de la primera esté a la izquierda de todo punto de la segunda, hay un único punto que produce esa división. La recta no tiene huecos porque toda manera de partirla en dos la parte por un punto.

Los racionales no tienen esa propiedad. Se pueden repartir en dos clases, la inferior y la superior, de modo que todo racional de la inferior sea menor que todo racional de la superior, sin que ningún racional produzca la división. Basta con poner en la clase superior los racionales positivos cuyo cuadrado es mayor que 2, y en la inferior todos los demás. Esa partición, que Dedekind llamó **cortadura**, no tiene un racional en la frontera: la clase inferior no tiene máximo y la superior no tiene mínimo. Es un hueco, descrito sin hablar de la recta, solo con racionales.

Y aquí viene el paso decisivo. Dedekind propuso que, cada vez que una cortadura no esté producida por un racional, **creemos** un número nuevo, irracional, que consideramos definido por esa cortadura. Los números reales son entonces los racionales y estos números nuevos, uno por cada cortadura. Se puede demostrar que el sistema resultante es continuo en el sentido de la recta: toda cortadura de los reales está producida por un real. Ya no hay huecos.

## 4. Calcular con cortaduras

Una definición de número solo sirve si con ella se puede calcular. Dedekind mostró cómo definir las operaciones con cortaduras a partir de las operaciones con racionales. La suma, por ejemplo, se define así: un racional c está en la clase inferior de la suma de dos números reales si hay un racional en la clase inferior del primero y otro en la clase inferior del segundo cuya suma es mayor o igual que c. Con definiciones parecidas se obtienen la resta, el producto, el cociente, las potencias y las raíces, y se demuestran todas las propiedades usuales.

Dedekind subrayó, con una frase que se ha citado mucho, que de este modo se llega a demostraciones reales de teoremas como que la raíz de 2 por la raíz de 3 es la raíz de 6, "que hasta donde sé nunca se han demostrado". La frase parece exagerada: todo el mundo sabía que eso era cierto. Pero su punto era exacto. Mientras no se supiera qué es la raíz de 2, no se podía demostrar nada sobre ella; solo se podía calcular con ella como si se supiera. La cortadura da por primera vez un objeto sobre el que la demostración es posible.

La teoría de Dedekind no fue la única de su época. En el mismo año de 1872, Georg Cantor, de la clase 05, y Eduard Heine publicaron otra construcción de los reales, basada en sucesiones de racionales que se acercan unas a otras, las hoy llamadas sucesiones de Cauchy; y Karl Weierstrass enseñaba desde antes, en sus clases de Berlín, una construcción propia. Dedekind conocía el artículo de Heine, que menciona en su prólogo. Las dos construcciones que sobreviven en los libros de texto, las cortaduras y las sucesiones de Cauchy, dan sistemas que son iguales en un sentido preciso: hay una correspondencia entre ellos que respeta el orden, la suma y el producto. Este hecho es el germen del estructuralismo de la clase 19.

## 5. Ejemplo a mano: una cortadura sin frontera

Haz este ejercicio con papel y lápiz. Trabajamos con la cortadura de la raíz de 2: en la clase superior van los racionales positivos cuyo cuadrado es mayor que 2, y en la inferior todos los demás.

1. Decide en qué clase está cada uno de estos racionales: menos 3, 0, 1, 7/5, 3/2, 141/100, 142/100. Para los positivos, calcula su cuadrado y compáralo con 2.
2. Dedekind demostró que la clase inferior no tiene un máximo usando la fórmula siguiente, donde x es un racional positivo de la clase inferior y D vale 2:

$$
y = \frac{x\,(x^2 + 3D)}{3x^2 + D}
$$

Calcula y para x igual a 1. Comprueba que y es mayor que x y que su cuadrado sigue siendo menor que 2.

3. Repite el cálculo con x igual al resultado anterior. ¿Qué número obtienes? ¿Cuánto le falta a su cuadrado para llegar a 2?
4. Explica con tus palabras por qué esto prueba que la clase inferior no tiene máximo. ¿Qué tendrías que hacer para probar que la superior no tiene mínimo?

Con x igual a 1, la fórmula da 1 por 7 entre 5, que es 7/5. Su cuadrado, 49/25, es 1.96, menor que 2. Con x igual a 7/5, la fórmula da 1393/985, cuyo cuadrado se queda a una millonésima de 2. El argumento es que, para cualquier x positivo de la clase inferior, la fórmula da un y mayor que x que sigue en la clase inferior; por tanto ningún x es el máximo. Para la clase superior se usa la misma fórmula: si x está arriba, y es menor que x y sigue arriba. La fórmula de Dedekind tiene, además, una propiedad que él no menciona y que el código mostrará: los y se acercan a la raíz de 2 muy deprisa.

## 6. Ejemplo en Python sin dependencias

El programa representa la cortadura de la raíz de 2 como una regla: una función que recibe un racional y responde si está en la clase superior. Usa el módulo `fractions` de Python para trabajar con fracciones exactas, sin redondeos. Después aplica cuatro veces la función de Dedekind a partir de x igual a 1, y comprueba en cada paso que y es mayor que x y que sigue en la clase inferior. Por último comprueba, con cuatro valores concretos, las dos identidades algebraicas que Dedekind usa en su demostración.

```python
# Una cortadura de Dedekind: una regla que reparte los racionales en dos clases
from fractions import Fraction as Q

def cortadura_de_raiz(D):
    """Clase superior: racionales positivos con cuadrado mayor que D; clase inferior: todos los demás."""
    return lambda x: x > 0 and x * x > D            # devuelve True si x está en la clase superior

raiz2 = cortadura_de_raiz(2)
for x in [Q(-3), Q(0), Q(1), Q(7, 5), Q(3, 2), Q(141, 100), Q(142, 100)]:
    print(f"{str(x)} está en la clase {'superior' if raiz2(x) else 'inferior'} de la cortadura de raíz de 2")

# La función de Dedekind: de cualquier x de la clase inferior saca un y mayor que sigue en ella
def siguiente(x, D):
    return x * (x * x + 3 * D) / (3 * x * x + D)

x = Q(1)
for paso in range(4):
    y = siguiente(x, 2)
    texto = str(y) if len(str(y)) < 25 else f"una fracción de {len(str(y.denominator))} cifras en el denominador"
    print(f"x = {str(x)[:12]}...  ->  y = {texto};" if len(str(x)) > 12 else f"x = {x}  ->  y = {texto};",
          f"  y > x: {y > x}; sigue abajo: {not raiz2(y)}; 2 - y² = {float(2 - y * y):.1e}")
    x = y

# Comprobación de las dos identidades de la página 14 con números concretos
for x in [Q(1), Q(7, 5), Q(3, 2), Q(2)]:
    y = siguiente(x, 2)
    print(x, y - x == 2 * x * (2 - x * x) / (3 * x * x + 2), y * y - 2 == (x * x - 2) ** 3 / (3 * x * x + 2) ** 2)

# Salida:
# -3 está en la clase inferior de la cortadura de raíz de 2
# 0 está en la clase inferior de la cortadura de raíz de 2
# 1 está en la clase inferior de la cortadura de raíz de 2
# 7/5 está en la clase inferior de la cortadura de raíz de 2
# 3/2 está en la clase superior de la cortadura de raíz de 2
# 141/100 está en la clase inferior de la cortadura de raíz de 2
# 71/50 está en la clase superior de la cortadura de raíz de 2
# x = 1  ->  y = 7/5;   y > x: True; sigue abajo: True; 2 - y² = 4.0e-02
# x = 7/5  ->  y = 1393/985;   y > x: True; sigue abajo: True; 2 - y² = 1.0e-06
# x = 1393/985  ->  y = 10812186007/7645370045;   y > x: True; sigue abajo: True; 2 - y² = 1.7e-20
# x = 10812186007/...  ->  y = una fracción de 31 cifras en el denominador;   y > x: True; sigue abajo: True; 2 - y² = 7.8e-62
# 1 True True
# 7/5 True True
# 3/2 True True
# 2 True True
```

La clasificación coincide con la del ejercicio: 141/100 está abajo, porque su cuadrado es 1.9881, y 142/100, que Python simplifica a 71/50, está arriba, porque su cuadrado es 2.0164. Los iterados de la función de Dedekind se acercan a la raíz de 2 a una velocidad notable: el error de su cuadrado pasa de cuatro centésimas a una millonésima, después a diez elevado a menos veinte y después a diez elevado a menos sesenta y dos. El número de cifras correctas se triplica en cada paso. Es el método que hoy se llama de Halley, de orden tres, y Dedekind lo usa sin decirlo, solo como instrumento para su demostración. Las dos identidades se cumplen exactamente para todos los valores probados, como debe ser, porque son identidades algebraicas.

Lo importante filosóficamente es que la cortadura, en el programa, no es una lista de números, que sería infinita, sino una regla finita que decide para cada racional a qué lado está. La raíz de 2, vista así, no es un número escrito con infinitas cifras, sino un procedimiento para comparar cualquier racional con ella. La sección 12 vuelve sobre esta idea.

## 7. ¿Qué quiere decir "crear" un número?

La palabra más discutida del folleto es "crear". Dedekind dice que, ante una cortadura que no está producida por un racional, "creamos" un número irracional nuevo. En el prólogo de su segundo folleto, el de 1888, llamaría a los números "creaciones libres del espíritu humano". ¿Qué puede querer decir que un número se crea?

Hay al menos tres lecturas. La primera es psicológica: los números serían construcciones mentales, como pensaba Brouwer, de la clase 11. Pero Dedekind no era intuicionista: aceptaba sin problemas el infinito actual y los razonamientos no constructivos. La segunda es que "crear" es solo una manera de hablar, y que lo que se hace en realidad es identificar el número con la cortadura misma, con el par de clases de racionales. Esta es la lectura que se impuso en los libros de texto, y la que defendió Russell, como veremos en la sección 9. La tercera es estructuralista: el número no es la cortadura, ni una entidad mental, sino una posición en un sistema de relaciones, y "crear" significa introducir un sistema cuyas posiciones cumplen ciertas condiciones. En una carta a Heinrich Weber de 1888, Dedekind rechazó, en paráfrasis, que el número irracional fuera la cortadura misma: la cortadura tiene propiedades que no queremos atribuir al número, y el número es algo nuevo que la cortadura determina. Esa respuesta apoya la tercera lectura, que la clase 19 desarrollará.

La cuestión no es solo verbal. Si los números son cortaduras, la raíz de 2 es un conjunto infinito de racionales, y preguntar si la raíz de 2 contiene al número 1 tiene una respuesta: sí, porque 1 está en la clase inferior. Pero esa pregunta parece absurda, y su respuesta depende de la construcción elegida: con sucesiones de Cauchy, la respuesta sería otra. El estructuralismo sostiene que esas preguntas no tienen sentido matemático, porque lo único que importa de un número son sus relaciones con los demás.

## 8. Lectura: Dedekind, continuidad y números irracionales

**Contexto.** El folleto se publicó en 1872 como un escrito de ocasión, en alemán "Gelegenheitsschrift". El prólogo cuenta el origen de la idea en Zúrich, y menciona a Heinrich Durège, colega de Dedekind en el Politécnico, y el artículo de Eduard Heine sobre los fundamentos de la teoría de funciones, aparecido el mismo año. En los párrafos 1 y 2, que no se traducen, Dedekind repasa las propiedades de los racionales y su correspondencia con los puntos de una recta L en la que se han fijado un origen o y una unidad de longitud; llama R al sistema de los racionales. Los pasajes traducidos son del prólogo, del párrafo 3, sobre la continuidad de la recta, del párrafo 4, sobre la creación de los irracionales, y del párrafo 6, sobre el cálculo con números reales. La traducción se ha hecho sobre la tercera edición, de 1905, que reproduce sin cambios la primera.

> Las consideraciones que forman el objeto de este pequeño escrito proceden del otoño de 1858. Me encontraba entonces como profesor en el Politécnico federal de Zúrich, por primera vez en la situación de tener que exponer los elementos del cálculo diferencial, y sentí entonces, más vivamente que nunca, la falta de una fundamentación verdaderamente científica de la aritmética. En el concepto de aproximación de una magnitud variable a un valor límite fijo, y en particular en la demostración del teorema de que toda magnitud que crece constantemente, pero no por encima de todo límite, tiene que acercarse sin duda a un valor límite, me refugiaba en evidencias geométricas. Todavía hoy considero que recurrir así a la intuición geométrica en la primera enseñanza del cálculo diferencial es, desde el punto de vista didáctico, extraordinariamente útil, e incluso indispensable, si no se quiere perder demasiado tiempo. Pero nadie negará que esta manera de introducir el cálculo diferencial no puede pretender ser científica. Para mí, ese sentimiento de insatisfacción era entonces tan abrumador que tomé la firme decisión de reflexionar todo el tiempo que hiciera falta hasta encontrar una fundamentación puramente aritmética y completamente rigurosa de los principios del análisis infinitesimal. Se dice con mucha frecuencia que el cálculo diferencial se ocupa de las magnitudes continuas, y sin embargo en ninguna parte se da una explicación de esa continuidad […]. Lo que importaba era descubrir el verdadero origen [de aquel teorema] en los elementos de la aritmética, y conseguir así, al mismo tiempo, una definición real de la esencia de la continuidad. Lo logré el 24 de noviembre de 1858. […]
>
> Ahora bien, es de la mayor importancia el hecho de que en la recta L hay infinitos puntos que no corresponden a ningún número racional. […] Ya los antiguos griegos sabían y demostraron que hay longitudes que son inconmensurables con una unidad de longitud dada, por ejemplo la diagonal del cuadrado cuyo lado es la unidad de longitud. Si se lleva una longitud así sobre la recta a partir del punto o, se obtiene un extremo que no corresponde a ningún número racional. Como además se demuestra fácilmente que hay infinitas longitudes inconmensurables con la unidad, podemos afirmar: la recta L es infinitamente más rica en individuos-punto que el dominio R de los números racionales en individuos-número. Si se quiere, como es el deseo, seguir también aritméticamente todos los fenómenos de la recta, los números racionales no bastan para ello, y se hace por tanto absolutamente necesario refinar esencialmente el instrumento R, que se había construido mediante la creación de los números racionales, por medio de una creación de números nuevos de tal clase que el dominio de los números adquiera la misma completitud o, como diremos enseguida, la misma continuidad que la recta. […]
>
> La introducción de los números irracionales que se ha usado hasta ahora se apoya directamente en el concepto de las magnitudes extensivas (que, sin embargo, no se define rigurosamente en ninguna parte) y explica el número como el resultado de la medición de una de esas magnitudes por otra de la misma clase. En lugar de eso, exijo que la aritmética se desarrolle a partir de sí misma. […] Así como los números racionales negativos y fraccionarios se establecen mediante una creación libre, y así como las leyes del cálculo con estos números tienen que reducirse, y pueden reducirse, a las leyes del cálculo con números enteros positivos, del mismo modo hay que aspirar a que también los números irracionales queden completamente definidos por los números racionales solos. Solo queda la pregunta: ¿cómo? […] ¿En qué consiste, pues, propiamente esta continuidad? En la respuesta a esta pregunta tiene que estar contenido todo, y solo por ella se obtendrá un fundamento científico para la investigación de todos los dominios continuos. Con discursos vagos sobre la conexión ininterrumpida en las partes más pequeñas no se consigue, naturalmente, nada; se trata de indicar una característica precisa de la continuidad que pueda usarse como base para deducciones reales. Durante mucho tiempo reflexioné sobre ello en vano, pero por fin encontré lo que buscaba. […] Consiste en lo siguiente. En el párrafo anterior se ha llamado la atención sobre el hecho de que cada punto p de la recta produce una división de ella en dos partes de tal clase que todo punto de una de las partes está a la izquierda de todo punto de la otra. Pues bien, encuentro la esencia de la continuidad en la inversa, es decir, en el principio siguiente: "Si todos los puntos de la recta se dividen en dos clases de tal clase que todo punto de la primera clase está a la izquierda de todo punto de la segunda clase, existe uno y solo un punto que produce esta división de todos los puntos en dos clases, este corte de la recta en dos partes".
>
> Como ya he dicho, creo no equivocarme si supongo que todo el mundo admitirá de inmediato la verdad de esta afirmación; la mayoría de mis lectores quedarán muy decepcionados al enterarse de que con esta trivialidad se ha de revelar el secreto de la continuidad. A esto observo lo siguiente. Me alegra mucho que todo el mundo encuentre el principio anterior tan evidente y tan de acuerdo con sus representaciones de una línea, porque yo no estoy en condiciones de aportar ninguna demostración de su exactitud, y nadie lo está. La aceptación de esta propiedad de la línea no es más que un axioma, mediante el cual solo nosotros atribuimos a la línea su continuidad, mediante el cual introducimos con el pensamiento la continuidad en la línea. Si el espacio tiene en general una existencia real, no tiene por qué ser necesariamente continuo; innumerables propiedades suyas seguirían siendo las mismas aunque fuera discontinuo. Y si supiéramos con certeza que el espacio es discontinuo, nada podría impedirnos, si así nos placiera, convertirlo en el pensamiento en un espacio continuo llenando sus huecos; pero ese relleno consistiría en una creación de nuevos individuos-punto y habría que llevarlo a cabo de acuerdo con el principio anterior. […]
>
> En esta propiedad, la de que no todas las cortaduras están producidas por números racionales, consiste la incompletitud o discontinuidad del dominio R de todos los números racionales. Ahora bien, cada vez que se presenta una cortadura que no está producida por ningún número racional, creamos un número nuevo, un número irracional, que consideramos completamente definido por esa cortadura; diremos que el número corresponde a esa cortadura, o que produce esa cortadura. […]
>
> Del mismo modo que la adición, pueden definirse también las demás operaciones de la llamada aritmética elemental, a saber, la formación de diferencias, productos, cocientes, potencias, raíces y logaritmos, y de esta manera se llega a demostraciones reales de teoremas (como, por ejemplo, que la raíz de 2 por la raíz de 3 es la raíz de 6) que, hasta donde sé, nunca se han demostrado hasta ahora.
>
> — Richard Dedekind, *Stetigkeit und irrationale Zahlen*, Braunschweig, Vieweg, 1872; prólogo y §§ 3, 4 y 6, pp. 1–2, 9–12, 14 y 20 de la tercera edición, 1905 (traducción propia desde el alemán)

**Preguntas guía.**

1. ¿Qué insatisfacción describe Dedekind en el prólogo? ¿Por qué no le bastaba la intuición geométrica, si él mismo la considera útil para enseñar?
2. ¿Qué quiere decir que la recta es "infinitamente más rica en individuos-punto" que los racionales? Relaciónalo con el argumento diagonal de Cantor de la clase 05.
3. ¿Por qué rechaza Dedekind definir el número como resultado de la medición de una magnitud?
4. Dedekind dice que su principio de continuidad es un axioma, y que nadie puede demostrarlo. ¿Un axioma sobre qué? ¿Qué consecuencia saca sobre el espacio real?
5. ¿Qué significa, según el texto, "crear" un número irracional? ¿Qué preguntas deja abiertas esa palabra?

**Comentario.** El prólogo es un documento raro en la historia de las matemáticas: un matemático cuenta con detalle la insatisfacción que lo llevó a un resultado, y la fecha exacta en que lo encontró. Lo que lo inquietaba no era un error, sino un hueco en la justificación. Todos sabían usar el teorema de las sucesiones crecientes y acotadas, y todos sabían que era verdadero, pero nadie sabía por qué. La única razón disponible era la recta, y la recta, para Dedekind, no es un argumento matemático, sino una imagen. Su gesto es el de toda la aritmetización del análisis: sustituir las evidencias geométricas por definiciones y demostraciones que solo usan números.

El párrafo sobre la riqueza de la recta conecta con Cantor. Dedekind dice que la recta tiene "infinitamente más" puntos que racionales, pero en 1872 esa frase no tenía un sentido preciso; Cantor demostraría a fines de 1873, en cartas al propio Dedekind, que los reales no son numerables, y lo publicaría en 1874, y daría al "más" un significado exacto. Los dos se habían conocido ese mismo año, en unas vacaciones en Suiza, y su amistad fue decisiva para la teoría de conjuntos.

El pasaje más profundo es el de la continuidad como axioma. Dedekind no dice que la recta física sea continua, ni que lo sea el espacio. Dice que la continuidad es algo que "introducimos con el pensamiento" en la línea, y que un espacio discontinuo conservaría casi todas sus propiedades. Es una posición sorprendentemente moderna, que anticipa la idea de Hilbert, de la clase 10, de que los axiomas de la geometría no describen el espacio, sino que definen una estructura, y la duda de la física actual sobre si el espacio y el tiempo son continuos a escalas muy pequeñas. La continuidad, para Dedekind, no es un hecho que se descubre, sino una condición que se impone a un sistema de objetos. Y esa misma condición, aplicada a los racionales, es lo que obliga a crear los irracionales.

La frase final sobre la raíz de 2 por la raíz de 3 suele leerse como una muestra de arrogancia, pero es más bien una muestra de exactitud. Dedekind no dice que nadie supiera que la igualdad era cierta, sino que nadie la había demostrado, porque no había una definición de los objetos sobre la que apoyar la demostración. En matemáticas, como en la Tortuga de la clase 14, saber hacer algo y poder justificarlo son cosas distintas, y el folleto de Dedekind es el paso de la primera a la segunda para los números reales.

## 9. Russell y las ventajas del robo

La creación de números de Dedekind tuvo un crítico ilustre. Bertrand Russell, en su *Introducción a la filosofía matemática* de 1919, comentó en paráfrasis que el método de postular lo que se necesita tiene muchas ventajas, las mismas que tiene el robo sobre el trabajo honrado. Su objeción era que Dedekind no demuestra que exista un número para cada cortadura: simplemente lo postula, y postular la existencia de algo no lo hace existir. Si los números irracionales se "crean", ¿cómo sabemos que la creación es coherente?

La alternativa de Russell era identificar el número real con la clase inferior de la cortadura: la raíz de 2 sería, literalmente, el conjunto de los racionales cuyo cuadrado es menor que 2, junto con los negativos. Con esa definición no hay que postular nada, porque los conjuntos de racionales existen, si se acepta la teoría de conjuntos, y basta con demostrar que tienen las propiedades que queremos para los reales. Esta es la versión que aparece hoy en muchos libros de análisis.

La respuesta de Dedekind, en la carta a Weber, fue que el número y la cortadura tienen propiedades distintas, y que identificarlos introduce propiedades indeseadas. Ambas partes tienen razón en algo. Russell tiene razón en que hace falta garantizar la existencia de algo que cumpla las condiciones, y la teoría de conjuntos lo hace. Dedekind tiene razón en que lo que importa del número no es de qué está hecho, sino cómo se relaciona con los demás. La discusión es una versión temprana del dilema de Benacerraf, de la clase 19: si los números pueden construirse de varias maneras, ¿cuál de ellas es la verdadera?

## 10. Eudoxo, Cantor y las otras construcciones

La idea de la cortadura tiene un antecedente antiguo. En el libro V de los *Elementos* de Euclides se expone una teoría de las proporciones, atribuida a Eudoxo de Cnido, del siglo IV antes de nuestra era, que permite comparar magnitudes inconmensurables. Dos razones son iguales, según la definición quinta de ese libro, si para todos los números enteros m y n, la primera magnitud tomada m veces es mayor, igual o menor que la segunda tomada n veces exactamente cuando lo mismo ocurre con las otras dos. En otras palabras, una razón queda determinada por cómo se compara con todas las fracciones n/m: por qué fracciones quedan por debajo y cuáles por encima. Es casi la cortadura de Dedekind, y Dedekind, que conocía bien a Euclides, reconoció el parentesco. La diferencia es que Eudoxo comparaba razones entre magnitudes que se suponían dadas, y Dedekind usa las cortaduras para crear los números que faltan.

La otra gran construcción, la de Cantor y Heine con sucesiones de Cauchy, define un número real como una sucesión de racionales cuyos términos se acercan entre sí tanto como se quiera, considerando iguales dos sucesiones cuya diferencia tiende a cero. Es más cercana a la práctica del cálculo, porque los números se presentan como aproximaciones, y es la que se generaliza mejor a otros contextos, como los números p-ádicos de la teoría de números. La de Dedekind, en cambio, es más cercana al orden, y se generaliza a otras estructuras ordenadas. En la práctica matemática actual, los números reales no se definen por una construcción, sino por una lista de propiedades: un cuerpo ordenado en el que todo conjunto no vacío y acotado superiormente tiene supremo. Se demuestra que cualquier estructura que cumpla esa lista es isomorfa a cualquier otra, y las construcciones sirven solo para garantizar que existe al menos una.

## 11. Huecos, continuidad y física

El pasaje de Dedekind sobre el espacio plantea una pregunta que sigue abierta: ¿es el espacio físico continuo? Las teorías físicas clásicas y la mecánica cuántica usan números reales para las posiciones y los tiempos, y por tanto suponen la continuidad. Pero algunas propuestas de gravedad cuántica sugieren que a distancias del orden de la longitud de Planck, unos diez elevado a menos treinta y cinco metros, el espacio podría tener una estructura discreta o al menos no clásica. Ninguna medición actual se acerca a esa escala.

Dedekind ya había visto lo esencial: la continuidad es una propiedad del modelo matemático, no un dato de la experiencia. Ninguna medición puede distinguir entre un número real y un racional muy cercano, porque toda medición tiene un error. Lo que la física obtiene de la continuidad no es una descripción comprobada del mundo, sino un instrumento de cálculo, el análisis, que funciona extraordinariamente bien. La pregunta de si el espacio "es realmente" continuo puede no tener respuesta empírica, y en ese caso la decisión de modelarlo con los reales es, como dice Dedekind, algo que introducimos con el pensamiento.

## 12. Los reales que calcula una computadora

Las computadoras no trabajan con números reales. Trabajan con números de coma flotante, que son racionales con un número fijo de cifras binarias, y por eso sus cálculos acumulan errores de redondeo. El programa siguiente toma otra vía, más cercana a Dedekind: trata cada número real como una regla que decide de qué lado de la cortadura está cualquier racional, y calcula con esas reglas. Con una búsqueda cifra por cifra obtiene, para cada número, el mayor racional de denominador diez elevado a k que está en la clase inferior. Con esas cotas encierra el producto de la raíz de 2 por la raíz de 3 en un intervalo, y comprueba que ese intervalo se cruza con el de la raíz de 6, cada vez más estrecho. Después prueba la definición de suma de Dedekind con la raíz de 2 más la raíz de 2, y la compara con la raíz de 8.

```python
# Calcular con cortaduras: Dedekind prueba que raíz de 2 por raíz de 3 es raíz de 6
from fractions import Fraction as Q

def clase_superior_de_raiz(D):
    return lambda x: x > 0 and x * x > D

def cota_inferior(superior, k):
    """El mayor racional de la forma n / 10^k que está en la clase inferior."""
    n = 0
    paso = 10 ** k
    while not superior(Q(n + paso, 10 ** k)):     # avanza de unidad en unidad...
        n += paso
    while paso > 1:                               # ...y luego afina dígito por dígito
        paso //= 10
        while not superior(Q(n + paso, 10 ** k)):
            n += paso
    return Q(n, 10 ** k)

r2, r3, r6 = (clase_superior_de_raiz(D) for D in (2, 3, 6))
for k in range(1, 7):
    e = Q(1, 10 ** k)
    a, b, c = cota_inferior(r2, k), cota_inferior(r3, k), cota_inferior(r6, k)
    producto = (a * b, (a + e) * (b + e))       # el producto está en este intervalo
    se_cruzan = producto[0] < c + e and c < producto[1]
    print(f"k = {k}: el producto está entre {float(producto[0]):.7f} y {float(producto[1]):.7f};",
          f"raíz de 6 está entre {float(c):.6f} y {float(c + e):.6f}; ¿se cruzan? {se_cruzan}")

# La suma según la definición de Dedekind: c está abajo si hay a abajo y b abajo con a + b mayor o igual que c
def suma_abajo(c, superior_a, superior_b, k=6):
    a, b = cota_inferior(superior_a, k), cota_inferior(superior_b, k)
    return a + b >= c

r8 = clase_superior_de_raiz(8)
pruebas = [Q(28284, 10000), Q(28285, 10000), Q(282842, 100000), Q(282843, 100000)]
for c in pruebas:
    print(f"{float(c)}: abajo en raíz de 2 más raíz de 2: {suma_abajo(c, r2, r2)}; abajo en raíz de 8: {not r8(c)}")

# Salida:
# k = 1: el producto está entre 2.3800000 y 2.7000000; raíz de 6 está entre 2.400000 y 2.500000; ¿se cruzan? True
# k = 2: el producto está entre 2.4393000 y 2.4708000; raíz de 6 está entre 2.440000 y 2.450000; ¿se cruzan? True
# k = 3: el producto está entre 2.4490480 y 2.4521950; raíz de 6 está entre 2.449000 y 2.450000; ¿se cruzan? True
# k = 4: el producto está entre 2.4493944 y 2.4497090; raíz de 6 está entre 2.449400 y 2.449500; ¿se cruzan? True
# k = 5: el producto está entre 2.4494824 y 2.4495139; raíz de 6 está entre 2.449480 y 2.449490; ¿se cruzan? True
# k = 6: el producto está entre 2.4494876 y 2.4494908; raíz de 6 está entre 2.449489 y 2.449490; ¿se cruzan? True
# 2.8284: abajo en raíz de 2 más raíz de 2: True; abajo en raíz de 8: True
# 2.8285: abajo en raíz de 2 más raíz de 2: False; abajo en raíz de 8: False
# 2.82842: abajo en raíz de 2 más raíz de 2: True; abajo en raíz de 8: True
# 2.82843: abajo en raíz de 2 más raíz de 2: False; abajo en raíz de 8: False
```

Para cada precisión, desde una cifra decimal hasta seis, el intervalo del producto y el de la raíz de 6 se cruzan, y los dos se estrechan alrededor del mismo valor, 2.449489. La suma se comporta igual: los racionales que la definición de Dedekind pone abajo en la raíz de 2 más la raíz de 2 son exactamente los que están abajo en la raíz de 8, en los cuatro casos probados. Esto no es una demostración, porque solo prueba unos cuantos casos y con aproximaciones, pero ilustra la idea: con cortaduras se puede calcular con números irracionales sin escribirlos nunca enteros, solo comparándolos con racionales.

Esta idea tiene una versión precisa en la teoría de la computabilidad. Turing, en el mismo artículo de 1936 de la clase 16, definió los **números computables**: los reales cuyas cifras puede calcular una máquina de Turing. Un número real es computable exactamente cuando su cortadura se puede decidir con un programa, para los racionales que no son el número mismo. La raíz de 2, pi y e son computables. Pero como los programas son numerables y los reales no, casi todos los números reales no son computables: no hay ninguna regla finita que diga de qué lado están los racionales. La cortadura de Dedekind existe para todos ellos, si se acepta la teoría de conjuntos, pero solo para una parte numerable hay una regla que podamos escribir. Los intuicionistas y los constructivistas, de la clase 11, sacan de aquí la conclusión de que los reales no computables son una ficción; los clásicos, que son tan reales como los otros, aunque no podamos nombrarlos.

## 13. Ejercicios

1. Explica con tus palabras la diferencia entre que un conjunto de números sea denso y que sea continuo. Da un ejemplo de conjunto denso que no sea continuo.
2. Define la cortadura correspondiente al número racional 1/2. ¿Tiene máximo la clase inferior? ¿Tiene mínimo la superior?
3. Define la cortadura de la raíz cúbica de 5. ¿Qué racionales van en cada clase?
4. Calcula a mano el resultado de aplicar la función de Dedekind con D igual a 3 a x igual a 1. ¿Está el resultado en la clase inferior de la raíz de 3?
5. Explica por qué la cortadura de la raíz de 2 no está producida por ningún racional. ¿Qué dos hechos hay que probar?
6. ¿Por qué dice Dedekind que su principio de continuidad es un axioma? ¿Estás de acuerdo en que no se puede demostrar?
7. Expón la objeción de Russell a la creación de números y la respuesta de Dedekind.
8. Compara la teoría de Eudoxo del libro V de los *Elementos* con la de Dedekind. ¿En qué se parecen y en qué se diferencian?
9. Usa el programa de la sección 12 para comprobar, con seis cifras, que la raíz de 2 por la raíz de 8 es 4. ¿Qué tendrías que cambiar?
10. Explica por qué casi todos los números reales no son computables. ¿Qué significa eso para la idea de que una cortadura es una regla?

## 14. Respuestas razonadas

1. Un conjunto es denso si entre dos elementos siempre hay otro; es continuo si no tiene huecos, en el sentido de que toda cortadura está producida por un elemento. Los racionales son densos pero no continuos: entre dos racionales siempre hay otro, pero la cortadura de la raíz de 2 no está producida por ningún racional.
2. La clase inferior contiene los racionales menores o iguales que 1/2 y la superior los mayores. La clase inferior tiene máximo, 1/2, y la superior no tiene mínimo. También se puede poner 1/2 en la clase superior; Dedekind considera las dos cortaduras como esencialmente la misma.
3. En la clase superior van los racionales cuyo cubo es mayor que 5, y en la inferior los demás. Como el cubo es creciente, no hace falta distinguir los negativos: todos tienen cubo negativo y van abajo.
4. Con D igual a 3 y x igual a 1, y es 1 por 10 entre 6, es decir, 5/3. Su cuadrado es 25/9, aproximadamente 2.78, menor que 3, así que está en la clase inferior, y es mayor que 1.
5. Hay que probar que ningún racional tiene cuadrado igual a 2, y que la clase inferior no tiene máximo y la superior no tiene mínimo. Lo primero es el argumento clásico de la irracionalidad; lo segundo se prueba con la función de Dedekind, que da para cada x de una clase un y más cercano que sigue en la misma clase.
6. Porque no se puede deducir de otra cosa: es una propiedad que atribuimos a la recta, no algo que hayamos comprobado. Se puede discutir si es demostrable en algún sistema, por ejemplo a partir de los axiomas de Hilbert de la geometría, pero entonces la continuidad está en alguno de esos axiomas, como el de completitud que Hilbert añadió en ediciones posteriores de sus *Fundamentos de la geometría*.
7. Russell objeta que Dedekind postula la existencia de un número para cada cortadura sin demostrarla, y propone identificar el número con la clase inferior, que sí existe como conjunto. Dedekind respondió, en su carta a Weber, que el número no es la cortadura, porque la cortadura tiene propiedades que no queremos atribuir al número.
8. Los dos determinan una magnitud o un número por su comparación con todas las fracciones: qué fracciones quedan por debajo y cuáles por encima. Eudoxo lo hacía para comparar razones entre magnitudes que se suponían dadas; Dedekind lo usa para crear números donde no los hay, sin suponer ninguna magnitud previa.
9. Basta con calcular las cotas de la raíz de 2 y de la raíz de 8, multiplicar los extremos de sus intervalos y comprobar que el intervalo resultante contiene al 4. Con seis cifras, el producto queda entre 3.99999 y 4.00001 aproximadamente.
10. Porque cada número computable corresponde a un programa, y los programas son numerables, mientras que los reales no lo son. Así que solo una parte numerable de los reales tiene una regla finita que decida su cortadura. Para los demás, la cortadura existe como conjunto, si se acepta la teoría de conjuntos, pero no como regla que podamos escribir.

## 15. Conexión con la investigación

La construcción de Dedekind se ha generalizado mucho más allá de los números reales. En teoría del orden, la **completación de Dedekind y MacNeille** extiende cualquier conjunto ordenado a uno en el que todo subconjunto tiene supremo e ínfimo, usando una versión de las cortaduras; se aplica en lógica, en informática teórica y en la teoría de retículos. John Conway, en los años setenta, usó una generalización audaz de las cortaduras para construir los **números surreales**, un sistema que contiene a los reales, a los ordinales infinitos de Cantor y a infinitesimales, todos definidos por pares de conjuntos, como las cortaduras de Dedekind.

En los fundamentos constructivos, la cuestión de qué es un número real sigue abierta. En la matemática constructiva y en la teoría de tipos homotópica, las cortaduras de Dedekind y las sucesiones de Cauchy ya no dan el mismo sistema, porque la equivalencia entre ellas usa principios no constructivos. Se estudian así varias clases de reales distintas, y la elección entre ellas tiene consecuencias para los asistentes de demostración. En el análisis computable y la **aritmética exacta de reales**, hay bibliotecas de software que representan los reales como programas que producen aproximaciones con cualquier precisión pedida, en la línea de la sección 12, y se usan para verificar cálculos numéricos que deben ser absolutamente fiables.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Dedekind, *Stetigkeit und irrationale Zahlen*, tercera edición (1905), en la biblioteca digital de la TIB de Hannover](https://goobi.tib.eu/viewer/metadata/892631139/1/) — el folleto completo en alemán, con imágenes y texto.
- [Dedekind, *Essays on the Theory of Numbers*, traducción de W. W. Beman (1901), en el Proyecto Gutenberg](https://www.gutenberg.org/ebooks/21016) — los dos folletos de Dedekind en inglés.

**Gratuitos**

- [Reck, "Dedekind's Contributions to the Foundations of Mathematics", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/dedekind-foundations/) — las cortaduras, la teoría de los números naturales y la interpretación estructuralista (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — el capítulo sobre el estructuralismo parte de Dedekind (inglés).
