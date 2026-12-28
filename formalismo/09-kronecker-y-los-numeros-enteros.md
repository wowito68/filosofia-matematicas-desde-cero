---
title: "09 · Kronecker y los números enteros"
layout: default
nav_order: 1
permalink: /formalismo/kronecker-y-los-numeros-enteros/
parent: "03 · Formalismo e intuicionismo"
---
# 09 · Kronecker y los números enteros: aritmetizar todas las matemáticas

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** las clases 05 (Cantor), 06 (Frege) y 08 (Poincaré).

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

El módulo 02 terminó con tres caminos abiertos: el logicismo reformado, el formalismo de Hilbert y el intuicionismo de Brouwer. Este módulo recorre los dos últimos, y empieza un poco antes, con el matemático que los dos tuvieron presente, uno como adversario y otro como antecesor. Leopold Kronecker, en el Berlín de la década de 1880, sostuvo que todas las matemáticas, salvo la geometría y la mecánica, debían reducirse a los números enteros, y que cualquier otra cosa, los números negativos, las fracciones, los irracionales, el infinito actual de Cantor, era o bien una abreviatura de afirmaciones sobre enteros, o bien una ficción sin fundamento.

Las secciones 1 a 7 presentan a Kronecker, su programa de "aritmetización" y la sorprendente técnica con la que eliminaba los números negativos y las fracciones. Haz el cálculo a mano de la sección 5 antes de correr el código. La sección 8 es la lectura: el comienzo y dos párrafos centrales de "Sobre el concepto de número" (1887), traducidos del alemán a partir del escaneo de la revista original. Las secciones 9 a 12 presentan la exigencia más influyente de Kronecker, la de que demostrar que algo existe es dar una manera de encontrarlo, su conflicto con Cantor y con Weierstrass, y el balance de su posición.

## Qué aprenderás

- Situar a Kronecker en la matemática alemana del siglo XIX y en el debate sobre el infinito.
- Explicar qué significa "aritmetizar" una rama de las matemáticas y en qué se diferencia el programa de Kronecker del de Dedekind y Cantor.
- Reconstruir la definición de número de Kronecker a partir de los ordinales, y compararla con la de Frege.
- Usar congruencias para sustituir los números negativos y las fracciones por enteros, siguiendo el párrafo 5 de Kronecker.
- Distinguir entre una demostración de existencia constructiva y una no constructiva, con ejemplos.
- Implementar en Python las técnicas de Kronecker y procedimientos finitos que deciden preguntas sobre enteros y polinomios.
- Reconocer en la aritmética modular y en el álgebra computacional la herencia práctica de Kronecker.

## 1. Kronecker

Leopold Kronecker (1823–1891) nació en Liegnitz, en la Silesia prusiana, hoy Legnica, en Polonia, en una familia judía de comerciantes acomodados. En el bachillerato tuvo como profesor de matemáticas a Ernst Kummer, que sería su maestro y amigo toda la vida. Estudió en Berlín, donde fue alumno de Dirichlet, y se doctoró en 1845 con una tesis sobre las unidades de ciertos cuerpos de números. Después pasó varios años administrando los negocios y las tierras de la familia, y se hizo rico. Esa independencia económica le permitió volver a Berlín en 1855 y dedicarse a las matemáticas sin necesitar un cargo.

Durante años enseñó en la Universidad de Berlín como miembro de la Academia de Ciencias, un derecho que la Academia daba a sus miembros, y en 1883 sucedió a Kummer en la cátedra. Berlín era entonces el centro de las matemáticas alemanas, con Kummer, Weierstrass y Kronecker como sus tres figuras, y Kronecker llegó a ser una de las personas más poderosas de la disciplina. Desde 1880 dirigió, junto con Weierstrass, el *Journal für die reine und angewandte Mathematik*, la revista más importante de Alemania, conocida como el "Crelle" por el nombre de su fundador, y su opinión pesaba en los nombramientos de profesores.

Su obra está en la teoría de números y el álgebra. Varios resultados llevan su nombre: el teorema de Kronecker y Weber, según el cual toda extensión abeliana de los números racionales está contenida en un cuerpo generado por raíces de la unidad; la delta de Kronecker, que cualquier estudiante de álgebra lineal conoce; y un programa de investigación sobre las extensiones abelianas de otros cuerpos, que él llamaba "el sueño más querido de mi juventud" y que Hilbert incluyó en 1900 como el duodécimo de sus célebres problemas.

La frase más citada de Kronecker no está en ninguno de sus escritos. El matemático Heinrich Weber, en la nota necrológica que le dedicó en 1893, contó que Kronecker había dicho en una conferencia de 1886 que los números enteros los hizo Dios, y que todo lo demás es obra humana. La frase resume bien su posición, con una ironía que hay que notar: lo que Kronecker atribuía a Dios era lo más simple, y lo que consideraba humano, y por eso sospechoso, era todo lo que los matemáticos habían construido encima.

## 2. La aritmetización del análisis

Para entender el programa de Kronecker hay que recordar lo que había pasado en el análisis durante el siglo XIX. El cálculo de Newton y Leibniz descansaba en nociones intuitivas: cantidades que varían continuamente, magnitudes infinitamente pequeñas, curvas que se trazan sin levantar el lápiz. Esas nociones producían resultados maravillosos, pero también paradojas y errores, y a lo largo del siglo los matemáticos se propusieron fundarlas en algo más firme.

Cauchy, en la década de 1820, definió el límite y la continuidad sin infinitésimos. Weierstrass, en sus cursos de Berlín desde la década de 1860, dio las definiciones con épsilon y delta que se siguen enseñando. Y en 1872, el mismo año, Dedekind y Cantor publicaron dos construcciones de los números reales a partir de los racionales: Dedekind con sus cortaduras, que el curso verá en el módulo 05, y Cantor con sucesiones de racionales que se acercan unas a otras. Como los racionales se construyen fácilmente a partir de los enteros, el resultado fue que todo el análisis quedaba fundado en la aritmética. A este movimiento se le llama la **aritmetización del análisis**.

Kronecker estaba de acuerdo con el objetivo y en desacuerdo con el resultado. Las construcciones de Dedekind y de Cantor fundan los números reales en los racionales, pero lo hacen con totalidades infinitas: una cortadura de Dedekind es un conjunto infinito de racionales, una sucesión de Cantor es una sucesión infinita. Para Kronecker eso no era reducir el análisis a la aritmética, sino introducir en la aritmética lo mismo que se quería eliminar. Un número real, dicho así, es un objeto infinito, y nadie ha visto nunca un objeto infinito completo.

Su programa era más radical. Aritmetizar, para él, significaba fundar todo "única y exclusivamente en el concepto de número tomado en el sentido más estricto", es decir, en los números enteros positivos, y en afirmaciones sobre ellos que se pudieran comprobar en un número finito de pasos. Cualquier otro objeto tenía que eliminarse: mostrar que las afirmaciones que parecían hablar de él eran, en realidad, maneras abreviadas de hablar de enteros.

## 3. Los ordinales primero

¿Qué son, para Kronecker, los números enteros? Su respuesta, en el párrafo 1 del artículo de 1887, es distinta de la de Frege y de la de Cantor, y conviene compararlas.

Kronecker parte de los **números ordinales**: primero, segundo, tercero, y así sucesivamente. Tenemos, dice, una provisión de designaciones en un orden fijo, que podemos ir poniendo, una a una, a los objetos de una colección. Cuando se nos acaban los objetos, la última designación que usamos nombra el número de la colección. Si ponemos "primero" a la letra a, "segundo" a la b, y así hasta "quinto" a la e, la colección de las cinco letras tiene el número cinco. Los números cardinales, los que responden a la pregunta "¿cuántos?", se obtienen de los ordinales, y el orden de los números, uno es menor que dos y dos menor que tres, no es más que el orden de los ordinales.

Esta definición tiene dos rasgos que importan para todo lo que sigue. El primero es que es una definición por un procedimiento: contar. El número de una colección es el resultado de una acción que se puede hacer en un número finito de pasos, y no un objeto abstracto que exista independientemente de esa acción. El segundo es que Kronecker se pregunta de dónde sale la provisión de ordinales, que tiene que ser suficiente para contar cualquier colección. Su respuesta, en una nota, es que no es una provisión real sino ideal: no tenemos guardados todos los ordinales, sino las reglas para formar nuevos nombres de números, con palabras o con cifras. Lo que poseemos es una "capacidad".

La comparación con Frege, de la clase 06, es instructiva. Frege habría rechazado esta definición en cuanto la leyera, y de hecho había criticado en los *Fundamentos de la aritmética* (1884) definiciones parecidas: un número no puede ser una designación ni el resultado de un acto mental, porque las verdades de la aritmética no dependen de nosotros ni de nuestros signos. Para Frege, cinco es un objeto lógico, la extensión de un concepto; para Kronecker, es lo que se obtiene al contar cinco cosas. Y la comparación con Poincaré, de la clase 08, es todavía más interesante: la "capacidad" de la nota de Kronecker es muy parecida a la "potencia del espíritu" que Poincaré veía detrás de la inducción.

Hay una pregunta que esta definición deja abierta y que Kronecker no esquiva: si cuento las cinco letras en otro orden, por ejemplo empezando por la e, ¿llego también al quinto? Es evidente que sí, pero "evidente" no es una demostración, y la independencia del orden es un teorema que hay que probar. El programa de la sección 6 lo comprueba para las 120 maneras de ordenar cinco letras, lo cual, como diría Poincaré, es una verificación y no una demostración.

## 4. Eliminar los negativos y las fracciones

La parte más original del artículo es el párrafo 5. Allí Kronecker muestra cómo hacer aritmética con números negativos y con fracciones sin admitir que existan. La herramienta que usa es una idea de Gauss: la **congruencia**.

Recordemos que dos enteros son congruentes módulo un número si dejan el mismo resto al dividirse entre ese número. Así, 17 y 5 son congruentes módulo 12, porque los dos dejan resto 5, y se escribe 17 ≡ 5 (mód. 12). Es la aritmética de los relojes: diecisiete horas después de la medianoche, el reloj marca las cinco.

Gauss había extendido esta idea de los números a los polinomios con una "indeterminada" x: dos polinomios son congruentes módulo un tercero si su diferencia es un múltiplo de él. Kronecker usa esta extensión para un fin que Gauss no había previsto.

Tomemos la igualdad 7 − 9 = 3 − 5. Los dos lados valen −2, un número negativo. Kronecker propone escribir, en lugar del factor −1, una indeterminada x, y en lugar del signo igual, una congruencia módulo x + 1. Así, 7 − 9 se convierte en 7 + 9x, 3 − 5 se convierte en 3 + 5x, y la igualdad se convierte en la congruencia

$$7 + 9x \equiv 3 + 5x \pmod{x + 1}.$$

Esta congruencia habla solo de enteros positivos. Dice que, para cualquier entero positivo x, los números 7 + 9x y 3 + 5x dejan el mismo resto al dividirse entre x + 1. Con x = 2, por ejemplo, 7 + 18 = 25 y 3 + 10 = 13, y los dos dejan resto 1 al dividirse entre 3. Es verdad para todo x porque la diferencia, 4 + 4x, es igual a 4 por x + 1.

Kronecker observa dos cosas. La primera es que la congruencia "gana en contenido": en lugar de una sola igualdad dice infinitas cosas, una para cada x. La segunda es que, si se quiere, se recupera la igualdad original haciendo x + 1 = 0, es decir, x = −1. Introducir los números negativos es, desde este punto de vista, decidir tratar a x no como una indeterminada sino como una "magnitud" que cumple x + 1 = 0. La "unidad negativa" no es un objeto nuevo que descubrimos, sino una manera abreviada de manejar congruencias.

Con las fracciones hace lo mismo. En lugar de 1/m escribe una indeterminada, que llama x con subíndice m, y en lugar del signo igual una congruencia módulo m por esa indeterminada menos 1. La idea es que esa indeterminada se comporta como 1/m porque, módulo esa expresión, m por ella es congruente con 1. Las reglas de la suma, el producto y la división de fracciones se convierten en congruencias entre polinomios con coeficientes enteros, y Kronecker escribe las tres identidades que las justifican. La primera, que el programa de la sección 6 comprueba, dice que

$$a x_m + b x_n = (an + bm)\,x_{mn} + an\,x_{mn}(m x_m - 1) + bm\,x_{mn}(n x_n - 1) - (a x_m + b x_n)(mn\,x_{mn} - 1).$$

Es una identidad entre polinomios con coeficientes enteros, que se verifica desarrollando el lado derecho. Y como los tres últimos términos son múltiplos de los módulos, dice que a por x sub m más b por x sub n es congruente con (an + bm) por x sub mn: la regla a/m + b/n = (an + bm)/mn, traducida a enteros.

La frase inicial del párrafo anuncia que el mismo método sirve para los números algebraicos, reales e imaginarios. La idea es la misma: la raíz de 2, por ejemplo, se sustituye por una indeterminada y, y las igualdades por congruencias módulo y² − 2, de modo que el cuadrado de y "vale" 2 sin que haga falta un número irracional. Esta técnica, que Kronecker desarrolló en el resto de su obra, es la base de lo que hoy se llama la construcción de cuerpos por "adjunción" de raíces.

## 5. Ejemplo a mano: el reloj de Kronecker

Haz este cálculo con papel y lápiz.

1. Toma la congruencia 7 + 9x ≡ 3 + 5x (mód. x + 1). Para x = 1, 2, 3 y 4, calcula 7 + 9x, 3 + 5x y x + 1, y el resto de dividir cada uno de los dos primeros entre el tercero. ¿Coinciden siempre?
2. Haz lo mismo con una igualdad falsa, como 7 − 9 = 3 − 4. Escríbela como congruencia y prueba con x = 2 y x = 3. ¿Qué pasa?
3. Escribe 2 − 5 = 1 − 4 como congruencia módulo x + 1 y comprueba que es verdadera para x = 5.
4. Ahora las fracciones, con un truco que hace el cálculo concreto. Trabaja módulo 7 y busca un número que, multiplicado por 2, dé resto 1 al dividirse entre 7. Ese número hace el papel de 1/2. Busca otro que haga el papel de 1/3. ¿Cuánto da su suma módulo 7? ¿Y qué número hace el papel de 5/6?

En el paso 4 deberías encontrar que 4 hace el papel de 1/2, porque 2 por 4 es 8, que deja resto 1; que 5 hace el papel de 1/3, porque 3 por 5 es 15, que deja resto 1; que su suma es 9, que deja resto 2; y que 5/6 corresponde a 5 por el inverso de 6, que es 6 mismo, porque 6 por 6 es 36, que deja resto 1. Y 5 por 6 es 30, que deja resto 2. La regla de la suma de fracciones se cumple en un mundo donde solo hay siete números enteros. Este truco no es exactamente el de Kronecker, que trabaja con indeterminadas y no con un módulo fijo, pero muestra lo mismo: las reglas de las fracciones se pueden obtener sin fracciones.

## 6. Ejemplo en Python sin dependencias

El programa hace tres cosas. Cuenta las cinco letras con ordinales, como en el párrafo 1, y comprueba que el último ordinal es el mismo para los 120 órdenes posibles. Comprueba la congruencia 7 + 9x ≡ 3 + 5x (mód. x + 1) para varios valores de x y muestra que con x = −1 se recupera la igualdad. Y, para las fracciones, elige para cada x sub m un entero que cumple la condición de Kronecker módulo el primo 101, comprueba las reglas de la suma y el producto con esos enteros, y verifica la primera identidad de Kronecker en miles de sustituciones.

```python
# Kronecker: contar con ordinales, y evitar negativos y fracciones sin salir de los enteros
from itertools import permutations

ORDINALES = ["primero", "segundo", "tercero", "cuarto", "quinto", "sexto"]

def contar(objetos):
    """Pone a cada objeto un ordinal, en orden; el número es el último ordinal usado."""
    etiquetas = list(zip(objetos, ORDINALES))
    return etiquetas, etiquetas[-1][1]

etiquetas, ultimo = contar(["a", "b", "c", "d", "e"])
print("etiquetas:", etiquetas)
print("último ordinal:", ultimo)
finales = {contar(list(p))[1] for p in permutations("abcde")}
print("órdenes distintos probados:", len(list(permutations("abcde"))), "último ordinal:", finales)

# I. Negativos: 7 - 9 = 3 - 5 se cambia por 7 + 9x ≡ 3 + 5x (mod x + 1)
for x in range(1, 7):
    print(f"x = {x}: (7+9x) % (x+1) = {(7 + 9*x) % (x + 1)}, (3+5x) % (x+1) = {(3 + 5*x) % (x + 1)}")
print("diferencia (7+9x) - (3+5x) = 4 + 4x = 4(x+1)")
print("con x = -1 la congruencia vuelve a ser la igualdad:", 7 - 9, "=", 3 - 5)

# II. Fracciones: 1/m se cambia por x_m, con m·x_m ≡ 1. Lo probamos con enteros módulo el primo 101
p = 101
x = {m: pow(m, -1, p) for m in (2, 3, 4, 6, 12)}
print("x_m elegidos:", x)
print("1/2 + 1/3 = 5/6 :", (1*x[2] + 1*x[3]) % p, "≡", (5*x[6]) % p)
print("3/4 · 2/3 = 6/12:", (3*x[4] * 2*x[3]) % p, "≡", (6*x[12]) % p)

# La identidad (I) de Kronecker, comprobada con muchos enteros
def identidad_I(a, b, m, n, xm, xn, xmn):
    izq = a*xm + b*xn
    der = ((a*n + b*m)*xmn + a*n*xmn*(m*xm - 1) + b*m*xmn*(n*xn - 1)
           - (a*xm + b*xn)*(m*n*xmn - 1))
    return izq == der

casos = [(a, b, m, n, u, v, w) for a in range(-2, 3) for b in range(-2, 3)
         for m in range(1, 4) for n in range(1, 4) for u in range(-2, 3)
         for v in range(-2, 3) for w in range(-2, 3)]
print("identidad (I) válida en", sum(identidad_I(*c) for c in casos), "de", len(casos), "casos")

# Salida:
# etiquetas: [('a', 'primero'), ('b', 'segundo'), ('c', 'tercero'), ('d', 'cuarto'), ('e', 'quinto')]
# último ordinal: quinto
# órdenes distintos probados: 120 último ordinal: {'quinto'}
# x = 1: (7+9x) % (x+1) = 0, (3+5x) % (x+1) = 0
# x = 2: (7+9x) % (x+1) = 1, (3+5x) % (x+1) = 1
# x = 3: (7+9x) % (x+1) = 2, (3+5x) % (x+1) = 2
# x = 4: (7+9x) % (x+1) = 3, (3+5x) % (x+1) = 3
# x = 5: (7+9x) % (x+1) = 4, (3+5x) % (x+1) = 4
# x = 6: (7+9x) % (x+1) = 5, (3+5x) % (x+1) = 5
# diferencia (7+9x) - (3+5x) = 4 + 4x = 4(x+1)
# con x = -1 la congruencia vuelve a ser la igualdad: -2 = -2
# x_m elegidos: {2: 51, 3: 34, 4: 76, 6: 17, 12: 59}
# 1/2 + 1/3 = 5/6 : 85 ≡ 85
# 3/4 · 2/3 = 6/12: 51 ≡ 51
# identidad (I) válida en 28125 de 28125 casos
```

El primer resultado es el del párrafo 1: el número de la colección es el último ordinal usado, y en los 120 órdenes posibles ese último ordinal es "quinto". El segundo es la congruencia de Kronecker: los restos coinciden para cada x, porque la diferencia es un múltiplo de x + 1. El tercero es el más sorprendente. Módulo 101, el entero 51 hace el papel de 1/2, porque 2 por 51 es 102, que deja resto 1; el 34 hace el papel de 1/3, y el 17 el de 1/6. La suma 51 + 34 = 85 coincide con 5 por 17 = 85, como dice la regla 1/2 + 1/3 = 5/6. En el producto aparece otro detalle: 3/4 por 2/3 da 6/12, y el entero que se obtiene, 51, es el mismo que hace el papel de 1/2. La simplificación de fracciones también se conserva. Por último, la identidad de Kronecker vale en los 28125 casos probados; en este caso sí sabemos que vale siempre, porque se demuestra desarrollando el lado derecho, como en la sección 4.

## 7. Por qué importa para programar

La propuesta de Kronecker parecía, en su época, un capricho filosófico. Hoy es la base de una parte enorme de la informática.

**Aritmética modular.** Los enteros que manejan las computadoras son, en su nivel más bajo, enteros módulo una potencia de 2: un entero de 32 bits vive en la aritmética de los relojes de Gauss, módulo 2 elevado a 32. Los números negativos se representan, en el sistema llamado "complemento a dos", exactamente como sugiere Kronecker: −1 es el número que sumado a 1 da 0 módulo 2 elevado a 32, es decir, el mayor de los enteros sin signo.

**Inversos modulares y criptografía.** El truco de la sección 5, usar un entero que hace el papel de 1/m módulo un primo, es la operación central de la criptografía de clave pública. El algoritmo RSA y la criptografía de curvas elípticas dividen todo el tiempo, y lo hacen calculando inversos modulares, como hace `pow(m, -1, p)` en el programa. Nunca aparece una fracción.

**Álgebra computacional.** Los programas que manipulan fórmulas, como SymPy, Mathematica o Sage, trabajan con números algebraicos a la manera de Kronecker: la raíz de 2 no se guarda como un decimal infinito, sino como un símbolo y con la regla de que su cuadrado es 2. Calcular en un cuerpo de números es calcular con polinomios módulo un polinomio, que es lo que hoy se llama la construcción de Kronecker. Un programador que use estas herramientas está usando, sin saberlo, el párrafo 5 de 1887.

**Exactitud frente a aproximación.** La clase 04 mostró que 0.1 sumado diez veces no da exactamente 1 en coma flotante. Kronecker habría dicho que eso pasa por tratar como números lo que son aproximaciones. Las bibliotecas de aritmética exacta, como `fractions` en Python, siguen su consejo: representan cada número por enteros y hacen todos los cálculos con enteros.

## 8. Lectura: Kronecker, Sobre el concepto de número

**Contexto.** "Ueber den Zahlbegriff" apareció en 1887 en el volumen 101 del *Journal für die reine und angewandte Mathematik*, la revista que Kronecker coeditaba. Una primera versión había salido ese mismo año en un libro de ensayos filosóficos dedicado a Eduard Zeller, el historiador de la filosofía griega, en el cincuentenario de su doctorado. Kronecker empieza citando una carta de Jacobi a Alexander von Humboldt y una frase de Gauss según la cual la matemática es la reina de las ciencias y la aritmética la reina de las matemáticas; el pasaje traducido empieza poco antes de esas citas y retoma el argumento justo después. Los corchetes con tres puntos marcan los cortes. Las notas de Kronecker se reproducen entre corchetes donde las pone él. La palabra alemana "Schaar", que Kronecker usa para la colección de objetos que se cuentan, se traduce por "multitud".

> Desde el campo abierto del trabajo filosófico preparatorio, del cual se pasa a los terrenos cercados de las distintas ciencias, hay que desarrollar también los conceptos de número, de espacio y de tiempo de los que se hace uso en matemáticas. Y parece conveniente llevar allí ese desarrollo tan lejos que los conceptos estén ya provistos de sus propiedades fundamentales cuando comienza el tratamiento propio de cada ciencia especial. Así se hará aquí con el concepto de número, el más simple de esos tres conceptos. […]
>
> En efecto, la aritmética está en una relación semejante con las otras dos disciplinas matemáticas, la geometría y la mecánica, a la que tiene la matemática entera con la astronomía y las demás ciencias naturales; también la aritmética presta múltiples servicios a la geometría y a la mecánica, y recibe a cambio de sus disciplinas hermanas una abundancia de estímulos. Pero la palabra "aritmética" no ha de entenderse en el sentido restringido habitual, sino que bajo ella han de comprenderse todas las disciplinas matemáticas con excepción de la geometría y la mecánica, es decir, en particular el álgebra y el análisis. Y creo también que algún día se logrará "aritmetizar" el contenido entero de todas estas disciplinas matemáticas, es decir, fundarlo única y exclusivamente en el concepto de número tomado en el sentido más estricto, y por tanto despojarlo de nuevo de las modificaciones y ampliaciones de ese concepto que han sido ocasionadas sobre todo por las aplicaciones a la geometría y a la mecánica [nota: Me refiero aquí sobre todo a la incorporación de las magnitudes irracionales y continuas]. La diferencia de principio entre la geometría y la mecánica, por una parte, y las demás disciplinas matemáticas reunidas aquí bajo el nombre de "aritmética", por otra, consiste, según Gauss, en que el objeto de estas últimas, el número, es solo producto de nuestro espíritu, mientras que el espacio, lo mismo que el tiempo, tiene también fuera de nuestro espíritu una realidad a la que no podemos prescribir a priori sus leyes por completo.
>
> § 1. Definición del concepto de número. El punto de partida natural para el desarrollo del concepto de número lo encuentro en los números ordinales. En ellos poseemos una provisión de ciertas designaciones, ordenadas según una sucesión fija, que podemos atribuir a una multitud de objetos distintos y a la vez distinguibles para nosotros. La totalidad de las designaciones empleadas en ello la reunimos en el concepto del "número de los objetos" de que consta la multitud, y vinculamos la expresión de ese concepto, sin ambigüedad, a la última de las designaciones empleadas, ya que su sucesión está fijamente determinada. Así, por ejemplo, en la multitud de las letras (a, b, c, d, e), se puede atribuir a la letra a la designación de "primera", a la letra b la de "segunda", y así sucesivamente, y por último a la letra e la de "quinta". La totalidad de los ordinales empleados, o el "número" de las letras a, b, c, d, e, puede designarse por consiguiente, en conexión con el último de los ordinales empleados, con el número "cinco" [nota: La provisión de designaciones que poseemos en los números ordinales es siempre suficiente porque no es tanto una provisión real como una provisión ideal. En las leyes de formación de nuestra designación de los números con palabras y con cifras poseemos propiamente la "capacidad" de satisfacer cualquier exigencia]. […]
>
> § 5. […] Con la introducción, como principio, de las "indeterminadas" (indeterminatae), que procede de Gauss, la teoría especial de los números enteros se ha ampliado hasta la teoría aritmética general de las funciones enteras de indeterminadas con coeficientes enteros. Esta teoría general permite eliminar todos los conceptos ajenos a la aritmética propiamente dicha: el de los números negativos, el de los fraccionarios, el de los números algebraicos reales e imaginarios.
>
> I. El concepto de los números negativos puede evitarse sustituyendo en las fórmulas el factor −1 por una indeterminada x, y el signo de igualdad por el signo de congruencia de Gauss módulo (x + 1). Así, la igualdad 7 − 9 = 3 − 5 se transforma en la congruencia 7 + 9x ≡ 3 + 5x (mód. x + 1); con ello gana también en contenido, pues la congruencia tiene un significado para todo número entero positivo x, a saber, que 7 + 9x deja al dividirse entre x + 1 el mismo resto que 3 + 5x; y por otra parte esta congruencia pasa inmediatamente a la igualdad en cuanto se concibe x no ya como indeterminada, sino como una "magnitud" definida por la igualdad x + 1 = 0, y se introduce así la "unidad negativa".
>
> — Leopold Kronecker, "Ueber den Zahlbegriff", *Journal für die reine und angewandte Mathematik* 101 (1887), pp. 337–340 y 345 (traducción propia desde el alemán)

**Preguntas guía.**

1. ¿Qué disciplinas quedan fuera de la "aritmética" en el sentido amplio de Kronecker, y por qué?
2. Kronecker cita a Gauss para separar el número del espacio y del tiempo. ¿En qué se parece y en qué se diferencia esta posición de la de Kant, de la clase 03?
3. ¿Por qué define Kronecker el número a partir de los ordinales y no a partir de los cardinales? ¿Qué habría dicho Frege?
4. ¿Qué quiere decir que la provisión de ordinales es "ideal" y no "real"? ¿Qué tiene que ver con el infinito potencial de Aristóteles, de la clase 02?
5. Según Kronecker, la congruencia 7 + 9x ≡ 3 + 5x "gana en contenido" respecto de la igualdad 7 − 9 = 3 − 5. ¿Qué contenido gana?

**Comentario.** El primer párrafo del pasaje es una declaración de método poco común en un matemático. Kronecker dice que los conceptos de número, de espacio y de tiempo pertenecen primero a la filosofía, y que la matemática debería recibirlos ya elaborados. Sin embargo, lo que hace a continuación no es filosofía en el sentido de Frege, que discutía definiciones y criticaba a otros autores, sino matemática: definiciones operativas y técnicas de cálculo. La filosofía de Kronecker está casi entera en sus elecciones técnicas.

La división entre aritmética, por un lado, y geometría y mecánica, por otro, viene de Gauss, y Kronecker la cita con aprobación. El número es producto de nuestro espíritu; el espacio y el tiempo tienen una realidad fuera de él. Esto invierte una parte de la posición de Kant, para quien el espacio y el tiempo eran también formas de nuestra intuición, y está en sintonía con el descubrimiento de las geometrías no euclidianas, que Gauss había hecho en privado: si hay varias geometrías posibles, cuál es la del espacio real es una cuestión empírica. La aritmética, en cambio, sería enteramente nuestra. Esta es la base del programa: lo que está en la aritmética lo controlamos, y lo que entra en ella por las aplicaciones a la geometría, como las magnitudes continuas, es un elemento extraño que hay que eliminar.

La definición del número es una definición por un procedimiento, y eso la distingue de las de Frege y de Cantor, que definen el número por una relación entre totalidades: dos colecciones tienen el mismo número si se pueden poner en correspondencia uno a uno. Kronecker no necesita esa correspondencia para definir el número, sino solo la acción de contar. La nota sobre la provisión "ideal" de ordinales es el punto más fino del pasaje, porque responde a una objeción evidente: si los números son designaciones, ¿qué pasa con los números tan grandes que nadie los ha nombrado nunca? Kronecker responde que no tenemos una lista de nombres, sino reglas para formar nombres, y que esas reglas nos dan la capacidad de nombrar cualquier número que se presente. Es, en otras palabras, el infinito potencial: siempre se puede formar un nombre más, pero nunca están todos.

El párrafo 5 es la aplicación de este principio. Si los únicos objetos legítimos son los enteros positivos, los números negativos y las fracciones tienen que ser maneras de hablar. Kronecker muestra que se pueden traducir a afirmaciones sobre enteros, y añade una observación que hace pensar: la traducción no pierde nada, sino que gana contenido. La igualdad 7 − 9 = 3 − 5 dice una sola cosa; la congruencia dice una cosa para cada x, y la igualdad es un caso especial, el que se obtiene al hacer x = −1. Desde este punto de vista, el número negativo no es un objeto que se añade a los enteros, sino el resultado de especializar una afirmación más general sobre enteros. Es una idea que la matemática del siglo XX retomaría con fuerza, en el álgebra de Emmy Noether y en la geometría algebraica, donde muchos objetos se definen como cocientes de anillos de polinomios por relaciones, exactamente como Kronecker trataba la unidad negativa.

## 9. La existencia constructiva

La exigencia más influyente de Kronecker no está en este artículo, sino en su manera de trabajar y en lo que sus contemporáneos contaron de él. Kronecker sostenía que una definición en matemáticas solo es legítima si permite decidir, en un número finito de pasos, si un objeto dado la cumple o no. Y que demostrar que un objeto existe es dar un procedimiento que lo encuentre o lo construya en un número finito de pasos. Una demostración que solo muestra que suponer lo contrario lleva a una contradicción, sin dar el objeto, no le parecía una demostración de existencia.

Para ver la diferencia, comparemos dos demostraciones.

**Una demostración constructiva.** Euclides demostró que hay infinitos números primos con un argumento que, bien mirado, es un procedimiento. Dada cualquier lista finita de primos, se multiplican todos y se suma 1. El número que resulta no es divisible por ninguno de los primos de la lista, porque deja resto 1 al dividirse entre cada uno. Su menor divisor mayor que 1 es, entonces, un primo que no está en la lista. La demostración no solo dice que existe otro primo: dice cómo encontrarlo, y en un número finito de pasos.

**Una demostración no constructiva.** Un ejemplo clásico es el siguiente teorema: existen dos números irracionales a y b tales que a elevado a b es racional. La demostración considera el número que resulta de elevar la raíz de 2 a la raíz de 2. Si ese número es racional, ya está: a y b son los dos la raíz de 2. Si es irracional, se eleva ese número a la raíz de 2, lo que da la raíz de 2 elevada a la raíz de 2 por la raíz de 2, que es la raíz de 2 al cuadrado, es decir, 2. En los dos casos, existen a y b como se quería. Pero la demostración no dice cuál de los dos casos es el verdadero. Demuestra que existe un par con la propiedad sin decirnos qué par es.

Para un matemático clásico, la segunda demostración es perfectamente buena. Para Kronecker, y después para Brouwer, no lo es: se ha demostrado que "uno de los dos casos" vale, pero no se sabe cuál, y eso descansa en la ley del tercero excluido, según la cual el número en cuestión tiene que ser racional o irracional aunque no sepamos cuál. Se sabe hoy, por un teorema de Gelfond y Schneider de 1934, que es irracional, y en realidad trascendente. Pero la demostración del teorema no usa ese conocimiento.

Kronecker aplicaba la misma exigencia a los números irracionales. La raíz de 2, para él, no es un objeto infinito, sino un procedimiento: una regla que, para cada número de cifras, produce una fracción cuyo cuadrado se acerca a 2 tanto como se quiera. Y la pregunta "¿tiene este polinomio con coeficientes enteros una raíz racional?" es legítima porque se puede decidir en un número finito de pasos: las únicas raíces racionales posibles son fracciones cuyo numerador divide al término independiente y cuyo denominador divide al coeficiente principal, y basta probarlas todas. Kronecker dio también un procedimiento finito, más laborioso, para decidir si un polinomio con coeficientes enteros se puede factorizar.

El programa siguiente hace estas tres cosas: calcula la raíz de 2 con enteros, como una regla que produce aproximaciones; construye un primo nuevo a partir de una lista, como Euclides; y decide si tres polinomios tienen raíces racionales.

```python
# Existencia constructiva: dar el objeto, o un procedimiento finito que lo encuentre
from fractions import Fraction
from math import isqrt, prod

# 1. Raíz de 2 como una regla que produce aproximaciones racionales con enteros
def raiz_de_2(cifras):
    n = isqrt(2 * 10**(2*cifras))          # el mayor entero n con n² <= 2·10^(2·cifras)
    return n, 10**cifras

for c in (1, 5, 30):
    n, d = raiz_de_2(c)
    print(f"{c} cifras: {n}/{d}   (n/d)² - 2 = {(n*n - 2*d*d) / (d*d):.1e}")

# 2. Euclides: dada una lista de primos, se construye un primo que no está en ella
def menor_divisor(n):
    d = 2
    while d * d <= n:
        if n % d == 0:
            return d
        d += 1
    return n

primos = [2, 3, 5, 7, 11, 13]
N = prod(primos) + 1
q = menor_divisor(N)
print("producto + 1 =", N, "=", q, "×", N // q, "-> primo nuevo:", q, "en la lista:", q in primos)

# 3. Decidir en pasos finitos si un polinomio entero tiene raíz racional
def raices_racionales(coef):            # coef[0]·x^k + ... + coef[k], con enteros
    a0, ak = coef[0], coef[-1]
    divisores = lambda n: [d for d in range(1, abs(n) + 1) if n % d == 0]
    candidatos = sorted({s * Fraction(p, q) for p in divisores(ak) for q in divisores(a0) for s in (1, -1)})
    def valor(x):
        return sum(c * x**(len(coef) - 1 - i) for i, c in enumerate(coef))
    return candidatos, [x for x in candidatos if valor(x) == 0]

for nombre, coef in [("x³ - 2", [1, 0, 0, -2]), ("2x² - 3x + 1", [2, -3, 1]), ("x² - 2", [1, 0, -2])]:
    cand, raices = raices_racionales(coef)
    print(f"{nombre}: {len(cand)} candidatos, raíces racionales {[str(r) for r in raices]}")

# Salida:
# 1 cifras: 14/10   (n/d)² - 2 = -4.0e-02
# 5 cifras: 141421/100000   (n/d)² - 2 = -1.0e-05
# 30 cifras: 1414213562373095048801688724209/1000000000000000000000000000000   (n/d)² - 2 = -2.0e-30
# producto + 1 = 30031 = 59 × 509 -> primo nuevo: 59 en la lista: False
# x³ - 2: 4 candidatos, raíces racionales []
# 2x² - 3x + 1: 4 candidatos, raíces racionales ['1/2', '1']
# x² - 2: 4 candidatos, raíces racionales []
```

La raíz de 2 aparece como lo que Kronecker decía que es: una sucesión de fracciones, cada una con un error menor que la anterior. Con treinta cifras el error es del orden de 10 elevado a menos 30, y el procedimiento puede seguir tanto como se quiera, pero en ningún momento ha producido un objeto infinito. La construcción de Euclides a partir de los seis primeros primos da 30031, que no es primo: es 59 por 509. Esto sorprende a veces, porque se cree que el producto más 1 siempre es primo. No lo es; lo que el argumento garantiza es que su menor divisor es un primo nuevo, aquí el 59. Por último, el procedimiento de las raíces racionales decide en cuatro pruebas que x³ − 2 y x² − 2 no tienen raíces racionales, lo que demuestra que la raíz cúbica de 2 y la raíz cuadrada de 2 son irracionales, y encuentra las raíces 1/2 y 1 del tercer polinomio.

## 10. Kronecker contra Cantor y Weierstrass

La filosofía de Kronecker no fue una opinión privada. En el Berlín de las décadas de 1870 y 1880 se convirtió en un conflicto personal y académico.

Con Cantor, el conflicto es el más conocido. Cantor había estudiado en Berlín con Weierstrass y Kronecker, y sus primeros trabajos sobre series trigonométricas se publicaron en el Crelle. Pero su teoría de los conjuntos infinitos era todo lo que Kronecker rechazaba: totalidades infinitas acabadas, demostraciones de existencia sin construcción, infinitos de distintos tamaños. En 1878 Cantor envió al Crelle el artículo en el que demostraba que la recta y el plano tienen el mismo número de puntos, y la publicación se retrasó. Cantor sospechó que Kronecker había intervenido para impedirla, y a partir de entonces dejó de publicar en esa revista. Los historiadores discuten cuánto pesó en realidad la oposición de Kronecker en la carrera de Cantor, que nunca obtuvo una cátedra en Berlín, y si contribuyó a sus crisis de salud; lo seguro es que Cantor la vivió como una persecución.

Con Weierstrass, el conflicto fue más doloroso, porque eran colegas y amigos. Weierstrass había construido el análisis riguroso sobre los números reales y sobre teoremas de existencia, como el de que toda función continua en un intervalo cerrado alcanza un máximo. Kronecker decía en sus clases que esos teoremas no tenían sentido mientras no se diera una manera de encontrar el máximo. Weierstrass escribió en cartas, en la década de 1880, que Kronecker iba diciendo a los jóvenes que los trabajos de Weierstrass serían olvidados, y la amistad se rompió.

Hay una anécdota que se repite con frecuencia: cuando Lindemann demostró en 1882 que el número pi es trascendente, Kronecker le habría preguntado de qué servía esa bella investigación, si los números irracionales no existen. La anécdota circula en muchas versiones, con palabras distintas, y conviene tomarla como una ilustración de cómo veían a Kronecker sus contemporáneos más que como un hecho comprobado.

Lo que no se puede olvidar es que Kronecker no era un crítico desde fuera. Era uno de los mejores matemáticos de su siglo, y su obra en teoría de números y álgebra era exactamente el tipo de matemática que su filosofía permitía: cálculos con enteros y polinomios, procedimientos que terminan, existencia por construcción. Su crítica decía, en el fondo: yo hago matemáticas profundas sin el infinito actual; ¿por qué ustedes lo necesitan?

## 11. ¿Tenía razón Kronecker?

La respuesta de la mayoría de los matemáticos de la época, y de la mayoría de los actuales, es que no. Pero las razones son más interesantes que el veredicto.

**La objeción del precio.** El programa de Kronecker obliga a renunciar a una parte enorme de las matemáticas: casi todo el análisis, como se hacía entonces, descansa en teoremas de existencia no constructivos. Hilbert lo diría con una imagen célebre en 1928, años después: quitar al matemático el principio del tercero excluido sería como quitar al astrónomo el telescopio o al boxeador el uso de los puños. La mayoría de los matemáticos no estaba dispuesta a pagar ese precio.

**La objeción de Dedekind.** Dedekind, en *¿Qué son y para qué sirven los números?* (1888), que el curso leerá en el módulo 05, respondió a una pregunta que Kronecker dejaba sin responder: ¿de dónde vienen los enteros? Para Dedekind, los números naturales tampoco son dados, sino "creaciones libres del espíritu humano", y se definen como cualquier otra estructura matemática. Si los enteros no son más naturales que los reales, la preferencia de Kronecker por ellos es arbitraria. Kronecker podría responder que los enteros son los únicos que se obtienen contando, sin totalidades infinitas, y la discusión queda abierta.

**La objeción de la fecundidad.** Cantor y Dedekind sostenían que la matemática es libre: un matemático puede introducir los objetos que quiera, siempre que no lleven a contradicciones. Esta es la "libertad de las matemáticas" que Cantor defendió en 1883. Kronecker veía en esa libertad una puerta abierta a las ficciones. La paradoja de Russell, en 1901, pareció darle la razón: la libertad de introducir conjuntos sin restricciones llevaba, efectivamente, a contradicciones.

**La respuesta del siglo XX.** La historia posterior no dio la razón a ninguno de los dos lados por completo. El análisis clásico siguió adelante con los métodos no constructivos, fundado en la teoría de conjuntos de Zermelo y Fraenkel. Pero en 1967 Errett Bishop publicó *Fundamentos del análisis constructivo*, donde mostró que una parte muy grande del análisis se puede rehacer con métodos que habrían satisfecho a Kronecker, a menudo con teoremas más informativos, porque cada existencia viene con un procedimiento. Y en la informática, donde todo lo que existe tiene que poder calcularse, la exigencia de Kronecker es la regla y no la excepción.

## 12. Kronecker en el mapa

Kronecker no fue un filósofo de las matemáticas en el sentido en que lo fueron Frege o Poincaré, y nunca escribió una defensa sistemática de su posición. Pero sus ideas están en el origen de las dos escuelas de este módulo.

Del lado del **intuicionismo**, Brouwer retomaría las tres tesis de Kronecker: que los números naturales son la base de todo, que la existencia exige construcción y que el infinito es solo potencial. Añadiría una cuarta, que Kronecker solo practicaba de hecho: el rechazo de la ley del tercero excluido para totalidades infinitas. La clase 11 la estudia.

Del lado del **formalismo**, Hilbert tomó de Kronecker el núcleo finitario: la idea de que hay una parte de las matemáticas, la que trata con objetos finitos y procedimientos que terminan, que es segura más allá de toda duda. Pero Hilbert no quería quedarse en ese núcleo. Quería conservar el paraíso de Cantor, con todo su infinito, y usar el núcleo finitario solo para demostrar que el paraíso no tiene contradicciones. Se ha dicho que Hilbert buscaba vencer a Kronecker con sus propias armas. La clase 10 empieza esa historia con la geometría.

## 13. Ejercicios

1. Explica con tus palabras qué significa "aritmetizar" una rama de las matemáticas, y por qué Kronecker pensaba que las construcciones de Dedekind y Cantor no bastaban.
2. Escribe la igualdad 4 − 7 = 1 − 4 como congruencia módulo x + 1, y comprueba que es verdadera para x = 3 y x = 10.
3. ¿Qué pasa si se escribe como congruencia una igualdad falsa, como 4 − 7 = 1 − 3? Explica por qué la congruencia falla.
4. Trabajando módulo 11, encuentra los enteros que hacen el papel de 1/2, 1/3 y 1/6, y comprueba la regla 1/2 + 1/3 = 5/6.
5. Explica la diferencia entre la definición de número de Kronecker y la de Frege. ¿Cuál de las dos se parece más a lo que hace un niño que aprende a contar?
6. Aplica el procedimiento de Euclides a la lista de primos 2, 3, 5, 7. ¿Qué primo nuevo obtienes?
7. Usa el procedimiento de la sección 9 para decidir si 3x² − 5x + 2 tiene raíces racionales. ¿Cuántos candidatos hay que probar?
8. Explica por qué la demostración de que existen irracionales a y b con a elevado a b racional no es constructiva.
9. Da un ejemplo de una pregunta sobre enteros que se pueda decidir en un número finito de pasos y otra que, hasta donde sabemos, no se pueda.
10. Kronecker decía que el número es solo producto de nuestro espíritu, y Poincaré que la inducción expresa una potencia del espíritu. ¿Qué tienen en común las dos posiciones y en qué se oponen a la de Frege?

## 14. Respuestas razonadas

1. Aritmetizar es fundar los conceptos de una rama en el concepto de número, de modo que todas sus afirmaciones se puedan entender como afirmaciones sobre números. Dedekind y Cantor fundaron los reales en los racionales, pero usando conjuntos o sucesiones infinitas. Para Kronecker eso no era reducir el análisis a la aritmética de los enteros, sino introducir el infinito actual en la aritmética.
2. La igualdad se escribe 4 + 7x ≡ 1 + 4x (mód. x + 1). Para x = 3: 4 + 21 = 25 y 1 + 12 = 13; al dividirse entre 4 dejan resto 1 los dos. Para x = 10: 74 y 41; al dividirse entre 11 dejan resto 8 los dos. La diferencia es 3 + 3x = 3(x + 1), siempre un múltiplo de x + 1.
3. La congruencia sería 4 + 7x ≡ 1 + 3x (mód. x + 1). La diferencia es 3 + 4x, que es igual a 4(x + 1) − 1, y por eso deja resto x al dividirse entre x + 1. No es un múltiplo de x + 1 para ningún entero positivo x, así que la congruencia falla, como debe.
4. Módulo 11, el inverso de 2 es 6, porque 2 por 6 es 12; el de 3 es 4, porque 3 por 4 es 12; el de 6 es 2, porque 6 por 2 es 12. La suma 6 + 4 es 10, y 5 por 2 es 10. La regla se cumple.
5. Para Kronecker, el número de una colección es la última designación que se obtiene al contarla con ordinales, y se define por un procedimiento. Para Frege, es un objeto lógico, la extensión del concepto "equinumeroso con el concepto dado", que no depende de ningún procedimiento ni de ningún signo. Lo que hace un niño al contar se parece mucho más a la definición de Kronecker, aunque Frege diría que eso es psicología, y que la pregunta es qué es el número, no cómo lo aprendemos.
6. 2 por 3 por 5 por 7 es 210, y 211 es primo. El primo nuevo es 211. En este caso el producto más 1 sí es primo, a diferencia del caso con los seis primeros primos.
7. Los candidatos son las fracciones con numerador que divide a 2 y denominador que divide a 3, con los dos signos: ±1, ±2, ±1/3 y ±2/3, ocho en total. Al probarlos se encuentran las raíces 1 y 2/3, porque 3x² − 5x + 2 = (x − 1)(3x − 2).
8. Porque concluye que uno de dos pares de números tiene la propiedad sin decir cuál. La demostración usa que la raíz de 2 elevada a la raíz de 2 es racional o irracional, sin saber cuál de las dos cosas es verdadera. Un constructivista exige que se exhiba el par.
9. "¿Es 30031 primo?" se decide en un número finito de pasos: se prueban los divisores hasta su raíz cuadrada. "¿Hay infinitos primos gemelos, como 11 y 13 o 29 y 31?" es una pregunta sobre enteros que nadie sabe decidir: ningún número finito de comprobaciones la responde, y no se conoce una demostración. Es la conjetura de los primos gemelos.
10. Las dos ponen el origen de la aritmética en una actividad o capacidad del espíritu humano: contar, en Kronecker, y repetir un acto sin fin, en Poincaré. Las dos aceptan el infinito solo como posibilidad de seguir. Frege se opone a ambas porque, para él, las verdades de la aritmética son objetivas e independientes de toda mente, y fundarlas en la mente es caer en el psicologismo que su obra combatía.

## 15. Conexión con la investigación

La herencia de Kronecker vive en tres campos actuales. En **álgebra computacional**, el estudio de algoritmos para factorizar polinomios, calcular en cuerpos de números y resolver sistemas de ecuaciones polinómicas parte de sus procedimientos, aunque los algoritmos modernos, como el de Lenstra, Lenstra y Lovász de 1982 para factorizar polinomios con coeficientes enteros, son mucho más eficientes. El método de Kronecker para factorizar se sigue presentando en los libros, como ejemplo de un algoritmo correcto pero exponencialmente lento.

En **matemática constructiva**, la tradición de Bishop tiene hoy una comunidad activa, y la **teoría de tipos** de Martin-Löf, en la que se basan asistentes de demostración como Agda, es una lógica constructiva en la que cada demostración de existencia es un programa que construye el objeto. Esta es la versión moderna, exacta y computable, de la exigencia de Kronecker.

En **teoría de números**, el "sueño de juventud" de Kronecker, la descripción explícita de las extensiones abelianas de los cuerpos de números, sigue siendo un problema abierto en general. Es el duodécimo problema de Hilbert, y en años recientes ha habido avances importantes para algunos cuerpos, por ejemplo en trabajos de Samit Dasgupta y Mahesh Kakde publicados desde 2021.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Kronecker, "Ueber den Zahlbegriff", *Journal für die reine und angewandte Mathematik* 101 (1887), escaneo en el Göttinger Digitalisierungszentrum](https://gdz.sub.uni-goettingen.de/id/PPN243919689_0101) — el volumen completo; el artículo empieza en la página 337 (alemán).

**Gratuitos**

- [O'Connor y Robertson, "Leopold Kronecker", *MacTutor History of Mathematics*](https://mathshistory.st-andrews.ac.uk/Biographies/Kronecker/) — biografía con citas de la época (inglés).
- [Bridges, Palmgren e Ishihara, "Constructive Mathematics", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/mathematics-constructive/) — panorama de las matemáticas constructivas, de Kronecker a Bishop (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — el capítulo sobre el intuicionismo empieza con los antecedentes constructivistas (inglés).
