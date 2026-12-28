---
title: "10 · Hilbert y los axiomas"
layout: default
nav_order: 2
permalink: /formalismo/hilbert-y-los-axiomas/
parent: "03 · Formalismo e intuicionismo"
---
# 10 · Hilbert y los axiomas: ¿qué es un punto?

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** las clases 03 (Kant), 06 (Frege) y 09 (Kronecker).

**Herramientas:** papel, lápiz y unas cuantas fichas o monedas; Python recomendado.

## Cómo leer esta clase

En 1899 David Hilbert publicó un libro breve, *Fundamentos de la geometría*, que cambió lo que los matemáticos entienden por un axioma. Durante dos mil años, desde Euclides, los axiomas de la geometría habían sido verdades evidentes sobre el espacio. Para Hilbert son otra cosa: un sistema de condiciones que definen, todas juntas, de qué estamos hablando, sin decir qué son las cosas de las que hablamos. Un "punto" es cualquier cosa que cumpla los axiomas de los puntos. Frege leyó el libro, escribió a Hilbert, discutió con él por carta y, cuando Hilbert no quiso publicar la correspondencia, expuso sus objeciones en un artículo de 1903. Esa discusión, entre el último gran defensor de la concepción clásica y el creador de la concepción moderna, es el tema de la clase.

Las secciones 1 a 7 presentan a Hilbert, el problema que las geometrías no euclidianas plantearon a la idea clásica de axioma, el método de Hilbert y la manera en que prueba que unos axiomas son independientes de otros. Haz el ejercicio con fichas de la sección 5 antes de correr el código. La sección 8 es la lectura: las primeras páginas del artículo de Frege, traducidas del alemán a partir del escaneo de la revista. Las secciones 9 a 12 tratan la consistencia probada con modelos, el balance de la disputa y el camino que va de aquí al programa de Hilbert de la clase 12.

## Qué aprenderás

- Situar a Hilbert y sus *Fundamentos de la geometría* en la historia de las geometrías no euclidianas.
- Distinguir la concepción clásica del axioma, como verdad evidente, de la concepción moderna, como condición que define una estructura.
- Explicar qué es un modelo de un sistema de axiomas y por qué un modelo prueba que los axiomas no se contradicen.
- Usar modelos para probar que un axioma es independiente de otros, como hizo Hilbert con el de las paralelas.
- Reconstruir las objeciones de Frege a Hilbert y valorar cuáles siguen siendo válidas.
- Implementar en Python un verificador de axiomas de incidencia y comprobarlo en varios modelos finitos, incluidos modelos hechos de números.
- Reconocer la herencia de Hilbert en las especificaciones, las interfaces y los verificadores de modelos de la informática.

## 1. Hilbert

David Hilbert (1862–1943) nació en Königsberg, la ciudad de Kant, en Prusia Oriental, y estudió en su universidad, donde hizo amistad con Hermann Minkowski y con Adolf Hurwitz. Se hizo famoso en 1888 al resolver un problema central de la teoría de invariantes, el problema de Gordan, con una demostración de existencia que no construía el objeto. Paul Gordan, cuyo nombre lleva el problema, habría comentado que aquello no era matemática sino teología. La anécdota se repite en muchas versiones y no es seguro que las palabras sean exactas, pero muestra lo que estaba en juego: Hilbert usaba con toda libertad los métodos que Kronecker, en la clase 09, rechazaba.

En 1895 Hilbert pasó a la Universidad de Gotinga, donde trabajaría el resto de su vida y que convirtió en el centro mundial de las matemáticas. Su obra abarca casi todo: teoría de números, geometría, análisis, física matemática, lógica. En el congreso internacional de matemáticos de París, en 1900, presentó una lista de problemas abiertos que orientó buena parte de la investigación del siglo XX. El segundo de ellos pedía demostrar que los axiomas de la aritmética no llevan a una contradicción.

El libro que nos interesa nació de un curso de geometría que Hilbert dio en el invierno de 1898 a 1899. Se publicó en junio de 1899 en un volumen colectivo editado con motivo de la inauguración, en Gotinga, del monumento a Gauss y Weber, y tuvo muchas ediciones ampliadas durante la vida de Hilbert. Es un libro de geometría elemental, casi del nivel de la secundaria, y a la vez uno de los textos que más han influido en cómo se hacen las matemáticas.

## 2. El problema de los axiomas

En los *Elementos* de Euclides, escritos hacia el año 300 antes de nuestra era, la geometría empieza con definiciones, postulados y nociones comunes. "Un punto es lo que no tiene partes." "Una línea es una longitud sin anchura." Los postulados piden poder trazar una recta entre dos puntos cualesquiera, prolongarla, trazar un círculo con cualquier centro y radio, y que todos los ángulos rectos sean iguales. El quinto postulado, el de las paralelas, es más complicado: en la forma que hoy se enseña, dice que por un punto exterior a una recta pasa exactamente una paralela a ella.

Durante siglos, los axiomas se entendieron como verdades evidentes sobre el espacio, de las que se deducían las demás. Eso es lo que hacía de la geometría el modelo del conocimiento seguro, y es lo que Kant, en la clase 03, quiso explicar con su teoría de la intuición pura del espacio. Pero el quinto postulado siempre pareció menos evidente que los otros, y muchos matemáticos intentaron deducirlo de ellos. Todos fracasaron.

En la primera mitad del siglo XIX, Gauss en privado, y Lobachevski y Bolyai en publicaciones, llegaron a la misma conclusión: se puede construir una geometría coherente en la que por un punto exterior a una recta pasan infinitas paralelas. En esa geometría, la suma de los ángulos de un triángulo es menor que dos rectos, y no hay triángulos semejantes de distinto tamaño. En 1868 Eugenio Beltrami mostró que esta geometría se puede representar dentro de la euclidiana, con una superficie en la que las "rectas" son ciertas curvas; después Felix Klein y Henri Poincaré dieron representaciones en un disco, donde las "rectas" son cuerdas o arcos de circunferencia.

Estas representaciones tienen una consecuencia filosófica enorme. Si la geometría no euclidiana se puede representar dentro de la euclidiana, entonces cualquier contradicción en la primera sería una contradicción en la segunda. La geometría no euclidiana es tan coherente como la de Euclides. Y entonces el quinto postulado no se puede deducir de los otros, porque si se pudiera, la geometría que lo niega sería contradictoria. Pero si hay dos geometrías igualmente coherentes, ¿cuál es la verdadera? La pregunta ya no es matemática. Gauss pensaba que era empírica, y lo dijo en la carta que Kronecker cita en la clase 09.

## 3. El método de Hilbert

Hilbert sacó la conclusión radical. Si hay varias geometrías, la tarea del matemático no es decidir cuál describe el espacio, sino estudiar qué se sigue de cada sistema de axiomas. Y para eso no importa qué sean los puntos, las rectas y los planos. Basta con saber qué relaciones hay entre ellos: que un punto está en una recta, que un punto está entre otros dos, que dos segmentos son congruentes. Los axiomas establecen esas relaciones, y los teoremas son lo que se sigue de ellas por pura lógica.

El libro empieza así, en paráfrasis: pensamos tres sistemas de cosas, que llamamos puntos, rectas y planos, y pensamos ciertas relaciones entre ellas, que llamamos "estar en", "estar entre" y "ser congruente". La descripción exacta y completa de esas relaciones la dan los axiomas. Hilbert los divide en cinco grupos:

1. **Incidencia:** por dos puntos pasa una recta y solo una; toda recta tiene al menos dos puntos; hay tres puntos que no están en una recta; y axiomas parecidos para los planos.
2. **Orden:** si B está entre A y C, también está entre C y A, y los tres están en una recta; dados dos puntos, hay otro entre ellos; y otros que fijan el orden de los puntos en una recta.
3. **Paralelas:** por un punto exterior a una recta pasa a lo sumo una paralela.
4. **Congruencia:** las propiedades de la igualdad de segmentos y de ángulos.
5. **Continuidad:** el axioma de Arquímedes, y desde las ediciones siguientes un axioma de completitud.

Este es el orden de la primera edición, que es la que Frege leyó; en ediciones posteriores Hilbert puso la congruencia en el tercer lugar y las paralelas en el cuarto.

El rasgo nuevo no está en los axiomas mismos, muchos de los cuales estaban ya en Euclides o en geómetras alemanes como Moritz Pasch, sino en lo que Hilbert dice de ellos. En el párrafo 3, por ejemplo, escribe que los axiomas del grupo de orden "definen" el concepto "entre". Los axiomas funcionan como una definición: la palabra "entre" significa cualquier relación que los cumpla. A esto se le llama hoy una **definición implícita**, o una definición por axiomas.

Según contó su discípulo Otto Blumenthal en una semblanza de 1935, Hilbert había resumido esta idea años antes, en una conversación en una estación de tren, diciendo que en lugar de "puntos, rectas y planos" se debería poder decir en cualquier momento "mesas, sillas y jarros de cerveza". La frase no es una broma. Quiere decir que, si unas mesas, unas sillas y unos jarros cumplieran las relaciones que piden los axiomas, todos los teoremas de la geometría valdrían para ellos.

## 4. Modelos, consistencia e independencia

Si los axiomas no dicen qué son los puntos, se puede dar a las palabras cualquier interpretación que los cumpla. A una interpretación así se le llama un **modelo** de los axiomas. El capítulo II de los *Fundamentos* usa modelos para responder dos preguntas que antes de Hilbert apenas se planteaban con precisión.

**¿Se contradicen los axiomas?** Hilbert construye un modelo en el que los puntos son pares de números y las rectas son ecuaciones de primer grado, como en la geometría analítica de Descartes. Si los axiomas fueran contradictorios, la contradicción aparecería en ese modelo, es decir, en la aritmética de los números que usa. Esto no prueba que los axiomas no se contradigan, sino algo más modesto y más exacto: que son **consistentes si la aritmética lo es**. A esto se le llama una prueba de consistencia relativa. Y deja abierta la pregunta por la consistencia de la aritmética, que es precisamente el segundo problema de la lista de París.

**¿Es un axioma independiente de los otros?** Para probar que un axioma no se sigue de los demás, basta encontrar un modelo en el que los demás se cumplen y él no. Si existe tal modelo, el axioma no puede ser consecuencia de los otros, porque las consecuencias valen en todos los modelos. Así se prueba que el axioma de las paralelas es independiente: la geometría no euclidiana, con los modelos de Beltrami, Klein o Poincaré, cumple todos los axiomas menos ese. Hilbert hace lo mismo con otros axiomas, y prueba, por ejemplo, que sin el axioma de Arquímedes hay geometrías extrañas, con segmentos "infinitamente pequeños" respecto de otros.

Lo que hace a este método tan poderoso es que convierte preguntas sobre lo que se puede demostrar, que parecen exigir recorrer todas las demostraciones posibles, en preguntas sobre la existencia de modelos, que se responden construyendo un ejemplo.

## 5. Ejemplo a mano: geometrías con fichas

Usa cuatro fichas, que llamaremos A, B, C y D, y considera tres axiomas de incidencia muy simples:

- A1: por dos puntos distintos pasa exactamente una recta.
- A2: toda recta tiene al menos dos puntos.
- A3: hay tres puntos que no están en una misma recta.

Y un cuarto, el de las paralelas en la forma de Playfair: dada una recta y un punto fuera de ella, hay exactamente una recta que pasa por el punto y no corta a la recta dada.

1. Define como "rectas" los seis pares de fichas: AB, AC, AD, BC, BD y CD. Comprueba que se cumplen A1, A2 y A3.
2. Toma la recta AB y el punto C. ¿Qué rectas pasan por C? ¿Cuáles de ellas no cortan a AB? Comprueba que hay exactamente una. Haz lo mismo con otra recta y otro punto.
3. Ahora quita la ficha D y quédate con A, B y C, con las rectas AB, BC y CA. ¿Se siguen cumpliendo A1, A2 y A3? ¿Y el axioma de las paralelas?
4. Por último, toma cinco fichas, con los diez pares como rectas. Toma la recta AB y el punto C. ¿Cuántas rectas pasan por C sin cortar a AB?

Deberías encontrar que con cuatro fichas se cumplen los cuatro axiomas: la única paralela a AB por C es CD. Con tres fichas se cumplen los tres primeros, pero no hay ninguna paralela, porque las dos rectas que pasan por C, que son CA y CB, cortan a AB. Con cinco fichas hay dos paralelas, CD y CE. Estos tres modelos minúsculos prueban algo que costó dos mil años descubrir: el axioma de las paralelas no se sigue de A1, A2 y A3, porque hay modelos de estos tres en los que hay una, ninguna o más de una paralela.

## 6. Ejemplo en Python sin dependencias

El programa revisa los axiomas A1, A2 y A3 y el de las paralelas en varios modelos finitos. Para cada recta y cada punto fuera de ella, cuenta cuántas rectas pasan por el punto sin cortar a la recta, y resume los valores que aparecen. Los modelos son los de la sección 5, el llamado plano de Fano, con siete puntos y siete rectas de tres puntos, y un modelo en el que los "puntos" son una mesa, una silla, un jarro y un vaso.

```python
# Hilbert: los axiomas no dicen qué son los "puntos"; cualquier cosa que los cumpla sirve
from itertools import combinations

def revisar(puntos, rectas):
    rectas = [frozenset(r) for r in rectas]
    a1 = all(sum(1 for r in rectas if p in r and q in r) == 1 for p, q in combinations(puntos, 2))
    a2 = all(len(r) >= 2 for r in rectas)
    a3 = any(not any({p, q, s} <= r for r in rectas) for p, q, s in combinations(puntos, 3))
    paralelas = []                        # para cada recta y punto fuera de ella:
    for r in rectas:                      # cuántas rectas pasan por el punto sin cortar a r
        for p in puntos:
            if p not in r:
                paralelas.append(sum(1 for t in rectas if p in t and not (t & r)))
    a4 = all(n == 1 for n in paralelas)
    return {"A1": a1, "A2": a2, "A3": a3, "paralela única": a4,
            "paralelas posibles": sorted(set(paralelas))}

modelos = {
    "triángulo (3 puntos)": ("ABC", ["AB", "BC", "CA"]),
    "4 puntos, 6 rectas": ("ABCD", ["AB", "AC", "AD", "BC", "BD", "CD"]),
    "5 puntos, 10 rectas": ("ABCDE", ["".join(par) for par in combinations("ABCDE", 2)]),
    "plano de Fano (7 y 7)": ("1234567", ["124", "235", "346", "457", "561", "672", "713"]),
}
for nombre, (P, R) in modelos.items():
    print(f"{nombre:<24}", revisar(list(P), R))

# La misma estructura con otros "puntos": mesas, sillas, jarros y vasos
cosas = ["mesa", "silla", "jarro", "vaso"]
pares = [set(par) for par in combinations(cosas, 2)]
print(f"{'mesas y sillas':<24}", revisar(cosas, pares))

# Salida:
# triángulo (3 puntos)     {'A1': True, 'A2': True, 'A3': True, 'paralela única': False, 'paralelas posibles': [0]}
# 4 puntos, 6 rectas       {'A1': True, 'A2': True, 'A3': True, 'paralela única': True, 'paralelas posibles': [1]}
# 5 puntos, 10 rectas      {'A1': True, 'A2': True, 'A3': True, 'paralela única': False, 'paralelas posibles': [2]}
# plano de Fano (7 y 7)    {'A1': True, 'A2': True, 'A3': True, 'paralela única': False, 'paralelas posibles': [0]}
# mesas y sillas           {'A1': True, 'A2': True, 'A3': True, 'paralela única': True, 'paralelas posibles': [1]}
```

Los cinco modelos cumplen los tres primeros axiomas, y se reparten en tres tipos según el de las paralelas. En el modelo de cuatro puntos hay siempre exactamente una paralela, como en el plano de Euclides. En el triángulo y en el plano de Fano no hay ninguna, como en la geometría de la superficie de una esfera, donde dos círculos máximos siempre se cortan. En el modelo de cinco puntos hay siempre dos, como en la geometría de Lobachevski y Bolyai, donde hay muchas. El último modelo es el de Hilbert en la estación de tren: con una mesa, una silla, un jarro y un vaso, y los pares de objetos como "rectas", los cuatro axiomas se cumplen igual que con las letras. Para los axiomas, los nombres no cuentan.

## 7. Por qué importa para programar

La idea de Hilbert, definir algo por las condiciones que cumple sin decir qué es, es la idea central de la ingeniería de software moderna.

**Interfaces y tipos abstractos.** Una interfaz en Java, un protocolo en Python o una clase de tipos en Haskell especifica operaciones y las propiedades que deben cumplir, sin decir cómo están hechas. Cualquier clase que las implemente sirve. Una pila es cualquier cosa con operaciones de poner y quitar que cumplan que quitar después de poner devuelve lo que se puso. Es exactamente una definición implícita, y las implementaciones son modelos.

**Especificaciones algebraicas.** En la década de 1970 los informáticos desarrollaron lenguajes de especificación, como los tipos abstractos de datos algebraicos, en los que un tipo se define por ecuaciones entre sus operaciones. La pregunta de si una especificación es consistente es la pregunta de Hilbert, y se responde igual: encontrando una implementación que cumpla las ecuaciones.

**Verificadores de modelos y resolvedores.** Los programas llamados resolvedores SMT, como Z3, y los buscadores de modelos finitos, como Alloy o Nitpick en el asistente Isabelle, buscan automáticamente modelos de conjuntos de axiomas. Si encuentran uno que cumple los axiomas pero no un teorema que se quería probar, el teorema es falso, y el modelo es el contraejemplo. Es el método de independencia de Hilbert, mecanizado. El programa de la sección 6 es una versión muy pequeña de esa idea.

**Pruebas basadas en propiedades.** Bibliotecas como Hypothesis en Python o QuickCheck en Haskell no comprueban casos fijos, sino propiedades, como "ordenar dos veces da lo mismo que ordenar una". Las propiedades son axiomas; los datos generados al azar son candidatos a contraejemplo.

## 8. Lectura: Frege, Sobre los fundamentos de la geometría

**Contexto.** Frege leyó los *Fundamentos de la geometría* poco después de su aparición y escribió a Hilbert a fines de diciembre de 1899. Hilbert le contestó, y siguieron algunas cartas más. Cuando Frege propuso publicarlas, Hilbert no aceptó, y Frege expuso entonces su posición en un artículo, en dos partes, en el *Jahresbericht der Deutschen Mathematiker-Vereinigung*, la revista de la sociedad alemana de matemáticos, en 1903. El pasaje traducido son las primeras páginas de la primera parte. Las frases de Hilbert que Frege cita aparecen entre comillas, como en el original. Frege usa "Erklärung", que se traduce por "explicación", para la presentación de los conceptos al comienzo del libro de Hilbert. Las notas de Frege se omiten, salvo una que se reproduce entre corchetes.

> Por el escrito de homenaje del señor Hilbert sobre los fundamentos de la geometría me sentí movido a exponer por carta al señor autor mis opiniones divergentes, y de ahí surgió un intercambio de cartas que por desgracia terminó pronto. En la creencia de que las cuestiones tratadas en él podían ser de interés más general, pensé en una publicación posterior. Pero el señor Hilbert tiene reparos en consentirla, porque sus propias opiniones han cambiado desde entonces. Lo lamento, porque la correspondencia habría introducido al lector del modo más cómodo en el estado de las cuestiones y me habría ahorrado una nueva redacción. […]
>
> Ocupémonos primero de las preguntas: ¿qué es un axioma?, ¿qué es una definición?, ¿en qué relaciones están acaso entre sí?
>
> Desde antiguo se llama axioma a un pensamiento cuya verdad está establecida, sin que pueda, sin embargo, demostrarse por una cadena lógica de inferencias. De este tipo son también las leyes lógicas. […] Sobre la cuestión de en qué se funda el derecho a tener por verdaderos los axiomas no entraremos aquí. Para los geométricos se señala casi siempre como fuente la intuición.
>
> Se llama definición en matemáticas, casi universalmente, a la estipulación del significado de una palabra o de un signo. La definición se distingue de todas las demás proposiciones matemáticas en que contiene una palabra o un signo que hasta entonces no tenía significado y que ahora lo recibe por ella. […] Supongamos, por ejemplo, que el signo más, el signo del tres y el signo del uno son conocidos en cuanto a su significado; entonces podemos dar un significado al signo del cuatro por la igualdad de definición "3 + 1 = 4". Una vez hecho esto, el contenido de esta igualdad es verdadero por sí mismo y no requiere ya demostración. […] Ninguna definición amplía el conocimiento, sino que es solo un medio para reunir un contenido múltiple en una palabra o un signo breves y hacérnoslo así más manejable. Esto y solo esto es la utilidad de las definiciones en matemáticas. Nunca debe la definición pretender más. Y si lo hace, si quiere crear un conocimiento propiamente dicho, ahorrarse una demostración, degenera en un juego de manos lógico. Ante algunas definiciones que se encuentran en los escritos matemáticos, uno quisiera escribir al margen: "Lo que no se puede bien probar, se toma por explicación sin más." Nunca debe presentarse como definición algo que necesita de una demostración o de la intuición para fundar su verdad. […]
>
> Los axiomas no se contradicen entre sí, puesto que son verdaderos; eso no necesita demostración. […]
>
> Por lo que respecta al escrito de homenaje de Hilbert, encontramos en él una peculiar confusión en el uso de las palabras. Cuando en la introducción se dice: "La geometría necesita … para su construcción coherente solo de pocos y simples hechos fundamentales. Estos hechos fundamentales se llaman axiomas de la geometría", eso concuerda por completo con lo expuesto. […] Una concepción muy distinta parece estar en el fondo de la frase (§ 3): "Los axiomas de este grupo definen el concepto 'entre'." ¿Cómo pueden los axiomas definir algo? Aquí se carga sobre los axiomas algo que es asunto de las definiciones. […]
>
> Por la amabilidad del señor Hilbert estoy ahora en condiciones de indicar en qué sentido ha usado la palabra "axioma". Los axiomas son para él [nota: en el momento de la redacción de su escrito y de la fecha de su carta, 29 de diciembre de 1899] partes de sus definiciones. […] Pero ¿es compatible con esto que los axiomas expresen hechos fundamentales de nuestra intuición? Si lo hacen, afirman algo. Pero entonces cada expresión que aparece en ellos tiene que ser ya plenamente conocida. Si, en cambio, los axiomas son partes de definiciones, contendrán expresiones, por ejemplo "punto" y "recta", cuyos significados no están todavía establecidos, sino que han de establecerse. Entonces cada axioma por separado es algo no independiente, no se puede pensar en absoluto sin los otros axiomas que pertenecen a la misma definición. […]
>
> El señor Hilbert trata en su capítulo II las cuestiones de si los axiomas no se contradicen y de si son independientes unos de otros. ¿Cómo ha de entenderse esa independencia? […] Solo por todos los axiomas que, según el señor Hilbert, pertenecen por ejemplo a la definición del punto, recibe la palabra "punto" su sentido; y por tanto también cada axioma en que aparece la palabra "punto" recibe su sentido pleno solo por todos esos axiomas. Una separación de los axiomas en la que se consideraran unos como válidos y otros como no válidos es impensable, porque con ello también los aceptados como válidos recibirían otro sentido. […] Pero tampoco se puede investigar antes de su establecimiento si los axiomas se contradicen, porque solo reciben un sentido por la definición, y en proposiciones sin sentido no se puede hablar en absoluto de contradicción.
>
> — Gottlob Frege, "Über die Grundlagen der Geometrie", *Jahresbericht der Deutschen Mathematiker-Vereinigung* 12 (1903), pp. 319–323 (traducción propia desde el alemán)

**Preguntas guía.**

1. ¿Qué es un axioma para Frege, y qué es una definición? ¿Por qué no pueden confundirse?
2. Frege dice que la definición "3 + 1 = 4" no amplía el conocimiento. ¿Estaría de acuerdo Kant, de la clase 03? ¿Y Poincaré, de la clase 08?
3. ¿Por qué dice Frege que los axiomas, si son verdaderos, no necesitan una prueba de que no se contradicen? ¿Qué supone esta afirmación?
4. ¿Qué tensión encuentra Frege entre la introducción del libro de Hilbert y su párrafo 3?
5. Frege sostiene que no se puede preguntar si un axioma de Hilbert es independiente de los otros. Reconstruye su argumento. ¿Te convence?

**Comentario.** El pasaje empieza con un detalle humano que dice mucho. Hilbert no quiso publicar las cartas "porque sus propias opiniones han cambiado desde entonces". Frege lo lamenta, y añade, con una frialdad muy suya, que da igual si Hilbert sigue pensando lo mismo o no. Lo que le importa es la cuestión, no la persona. Las cartas se publicaron completas mucho después, en la edición de la correspondencia científica de Frege de 1976, y muestran que Hilbert respondió con una frase que se ha hecho famosa, aquí en paráfrasis: si los axiomas no se contradicen, entonces son verdaderos y existen las cosas que ellos definen. Para Hilbert, la consistencia es el criterio de la existencia matemática. Para Frege, es al revés: primero hay que saber de qué se habla y que los axiomas son verdaderos, y entonces la consistencia se sigue sola.

La primera mitad del pasaje expone la concepción clásica con una claridad que nadie ha superado. Un axioma es un pensamiento verdadero que no se demuestra. Una definición es una estipulación: da significado a un signo que antes no lo tenía. Las dos cosas son distintas por naturaleza, y mezclarlas lleva a lo que Frege llama "juego de manos lógico", y que ilustra con un pareado irónico: lo que no se puede probar, se presenta como definición. La crítica tiene un blanco preciso. Muchos matemáticos del siglo XIX, Frege incluido en su juventud, habían visto definiciones que en realidad escondían supuestos, como cuando se "define" un número como el límite de una sucesión sin probar que el límite existe.

La segunda mitad aplica esta concepción a Hilbert, y la crítica es certera en un punto: Hilbert usa la palabra "axioma" de dos maneras incompatibles. En la introducción, los axiomas expresan "hechos fundamentales de nuestra intuición", lo que suena a Euclides y a Kant. En el párrafo 3, los axiomas "definen" un concepto, lo que suena a algo completamente distinto. Frege tiene razón en que no pueden ser las dos cosas a la vez. Si un axioma define qué es un punto, no puede, al mismo tiempo, afirmar algo verdadero sobre los puntos que ya conocíamos.

El argumento final contra la independencia es el más interesante, y el que muestra hasta dónde llega la diferencia entre los dos. Para Frege, un axioma de Hilbert es una parte de una definición, y su sentido depende de todas las demás partes. Si se quita un axioma, cambia lo que significa "punto", y entonces los demás axiomas ya no dicen lo mismo. Preguntar si uno se sigue de los otros sería como preguntar si la segunda mitad de una definición se sigue de la primera. Lo que Hilbert hace, sin embargo, es otra cosa: trata los axiomas como condiciones que una estructura puede cumplir o no, y pregunta si toda estructura que cumple unas condiciones cumple también otra. Esa pregunta tiene sentido, y los modelos la responden. Frege no vio, o no aceptó, que la palabra "punto" en los axiomas de Hilbert funciona como una variable y no como un nombre. Lo que Frege consideraba una confusión, la matemática del siglo XX lo adoptó como método.

## 9. Consistencia con números

El capítulo II de Hilbert prueba la consistencia de su geometría con un modelo aritmético. El programa siguiente hace una versión finita de la misma idea. Los puntos son pares de números módulo un primo p, como en la aritmética de los relojes de la clase 09. Las rectas son los conjuntos de puntos que cumplen una ecuación de la forma y = m por x más b, o de la forma x = c. El programa comprueba que se cumplen A1, A3 y el axioma de las paralelas para p = 2, 3 y 5, y muestra las paralelas a una recta en el caso p = 3.

```python
# Hilbert, capítulo II: un modelo hecho de números prueba que los axiomas no se contradicen
from itertools import combinations, product

def plano_afin(p):
    """Puntos: pares (x, y) de enteros módulo p. Rectas: y = m·x + b, y x = c."""
    puntos = list(product(range(p), repeat=2))
    rectas = [frozenset((x, (m * x + b) % p) for x in range(p)) for m in range(p) for b in range(p)]
    rectas += [frozenset((c, y) for y in range(p)) for c in range(p)]
    return puntos, rectas

def axiomas(puntos, rectas):
    a1 = all(sum(1 for r in rectas if p in r and q in r) == 1 for p, q in combinations(puntos, 2))
    a3 = any(not any({p, q, s} <= r for r in rectas) for p, q, s in combinations(puntos, 3))
    a4 = all(sum(1 for t in rectas if p in t and not (t & r)) == 1
             for r in rectas for p in puntos if p not in r)
    return a1, a3, a4

for p in (2, 3, 5):
    puntos, rectas = plano_afin(p)
    print(f"módulo {p}: {len(puntos)} puntos, {len(rectas)} rectas, "
          f"{min(map(len, rectas))} puntos por recta; A1, A3, paralela única = {axiomas(puntos, rectas)}")

# Si hubiera una contradicción en los axiomas, la habría en la aritmética módulo p.
# Un "teorema" que se sigue de los axiomas vale en todos los modelos; uno que falla en un modelo no se sigue.
puntos, rectas = plano_afin(3)
diagonal = frozenset((x, x) for x in range(3))
print("la recta y = x:", sorted(diagonal))
print("rectas paralelas a y = x:", [sorted(r) for r in rectas if not (r & diagonal)])

# Salida:
# módulo 2: 4 puntos, 6 rectas, 2 puntos por recta; A1, A3, paralela única = (True, True, True)
# módulo 3: 9 puntos, 12 rectas, 3 puntos por recta; A1, A3, paralela única = (True, True, True)
# módulo 5: 25 puntos, 30 rectas, 5 puntos por recta; A1, A3, paralela única = (True, True, True)
# la recta y = x: [(0, 0), (1, 1), (2, 2)]
# rectas paralelas a y = x: [[(0, 1), (1, 2), (2, 0)], [(0, 2), (1, 0), (2, 1)]]
```

El modelo módulo 2 tiene cuatro puntos y seis rectas: es el mismo modelo de cuatro fichas de la sección 5, ahora construido con números. Módulo 3 hay nueve puntos y doce rectas, módulo 5 hay veinticinco y treinta, y en todos hay exactamente una paralela por cada punto exterior. Es un plano de Euclides en miniatura, hecho de aritmética. La recta y = x módulo 3 tiene dos paralelas, las rectas y = x + 1 e y = x + 2, y, junto con ella misma, reparten los nueve puntos en tres filas de tres.

El razonamiento de Hilbert es el que está escrito en el comentario del programa. Si de los axiomas se pudiera deducir una contradicción, la contradicción valdría en todo modelo, y en particular en este, que está hecho de enteros. Así que los axiomas son tan seguros como la aritmética de los enteros. Kronecker, de la clase 09, habría estado contento con esta conclusión, aunque no con el uso que Hilbert haría de ella.

Hay una diferencia importante entre estos modelos finitos y el de Hilbert. Los axiomas de orden y de continuidad de Hilbert no se cumplen en ningún modelo finito, porque piden, por ejemplo, que entre dos puntos haya siempre otro. El modelo de Hilbert usa números reales, o al menos un cuerpo infinito de números, y por eso la consistencia de su geometría depende de la consistencia de la teoría de esos números. La pregunta queda trasladada a la aritmética, y ahí no hay otra teoría más simple a la que trasladarla.

## 10. ¿Quién tenía razón?

La disputa entre Frege y Hilbert se suele contar como una victoria de Hilbert, y en un sentido lo fue: el método axiomático moderno es el de Hilbert, y la idea de que la consistencia se prueba con modelos es la base de una rama entera de la lógica, la **teoría de modelos**, que Alfred Tarski y otros desarrollaron desde la década de 1930. Pero la historia es más interesante si se separan tres puntos.

**En el uso de las palabras, Frege tenía razón.** Hilbert mezclaba dos concepciones del axioma, y en ediciones posteriores de los *Fundamentos* fue más cuidadoso. Hoy se distingue con claridad entre un axioma de una teoría, que es una fórmula con variables, y su verdad en un modelo, que depende de la interpretación.

**En la cuestión de la independencia, Hilbert tenía razón.** La pregunta de si un axioma se sigue de otros tiene sentido y se responde con modelos. Frege la rechazaba porque para él las palabras de los axiomas tenían que tener un significado fijo, y la pregunta de Hilbert solo tiene sentido si se las trata como variables. Lo curioso, como han observado muchos comentaristas, es que la lógica de Frege, con su distinción entre conceptos de primer y segundo nivel, tenía los recursos para entender a Hilbert: un sistema de axiomas de Hilbert puede leerse, en términos de Frege, como un concepto de segundo nivel, bajo el cual caen las estructuras que lo cumplen.

**En la cuestión de la existencia, la discusión sigue abierta.** Hilbert sostuvo que en matemáticas la consistencia basta para la existencia: si un sistema de axiomas no lleva a contradicciones, las cosas que describe existen, en el único sentido en que existen los objetos matemáticos. Frege pensaba que esto era una confusión entre lo que se puede pensar sin contradicción y lo que hay. La posición de Hilbert está en el origen del estructuralismo, que el curso estudia en el módulo 05, y la de Frege en el origen del platonismo de quienes piensan que los objetos matemáticos tienen una existencia propia.

## 11. De la geometría a la aritmética

En 1900, un año después de los *Fundamentos de la geometría*, Hilbert publicó un artículo breve con un título que el lector de la clase 09 reconocerá: "Sobre el concepto de número". Allí presentó los números reales de la misma manera que los puntos y las rectas: como cualquier sistema de cosas que cumpla ciertos axiomas, los de un cuerpo ordenado, completo y arquimediano. No construyó los reales a partir de los racionales, como Dedekind y Cantor, ni a partir de los enteros, como quería Kronecker. Los definió por axiomas, y sostuvo que la única pregunta que quedaba era la de su consistencia.

El contraste con Kronecker, cuyo artículo del mismo título acababa de leerse en la clase 09, no puede ser mayor. Para Kronecker, un número existe si se obtiene contando o calculando con enteros. Para Hilbert, existe si los axiomas que lo describen no se contradicen. Y ahí aparece el problema que ocuparía a Hilbert el resto de su vida: ¿cómo probar que los axiomas de la aritmética no se contradicen? No hay un modelo más simple al que trasladar la pregunta. Hilbert pensó que había que probarlo directamente, con un razonamiento sobre las demostraciones mismas, y que ese razonamiento tenía que ser tan seguro que ni Kronecker pudiera objetarlo. Ese es el programa de Hilbert, el tema de la clase 12.

Entre tanto, la paradoja de Russell, en 1901, mostró que la consistencia no era una cuestión académica: el sistema de Frege, que parecía tan seguro, era contradictorio. Para Hilbert, la lección era que había que probar la consistencia, y no darla por supuesta. Para Brouwer, el tema de la clase 11, la lección era otra: que el error estaba en tratar el infinito como una totalidad acabada.

## 12. Hilbert en el mapa

La concepción de Hilbert del método axiomático triunfó de manera casi completa. Los libros de álgebra, topología o análisis de hoy definen un grupo, un espacio topológico o un espacio vectorial como "un conjunto con unas operaciones que cumplen los siguientes axiomas", y luego estudian todos los modelos a la vez. Esto es lo que Hilbert hizo con la geometría.

Pero la concepción de Frege no desapareció. Cuando un matemático dice que los axiomas de los números naturales son verdaderos, y que la conjetura de Goldbach es verdadera o falsa aunque no se sepa cuál, está hablando como Frege: hay un modelo privilegiado, el de los números de verdad, y los axiomas lo describen. Uno de los resultados más importantes del siglo XX, el teorema de incompletitud de Gödel de 1931, mostró que esa distinción importa: hay afirmaciones verdaderas en los números naturales que los axiomas de la aritmética no pueden demostrar, porque hay modelos de los axiomas en los que son falsas. Los axiomas, en el sentido de Hilbert, no alcanzan a fijar los números en el sentido de Frege. El curso vuelve a esto en el módulo 04.

## 13. Ejercicios

1. Explica la diferencia entre la concepción clásica del axioma y la de Hilbert, con el ejemplo del axioma de las paralelas.
2. ¿Por qué la existencia de la geometría no euclidiana prueba que el quinto postulado no se deduce de los otros?
3. Con las fichas de la sección 5, construye un modelo de A1, A2 y A3 con seis puntos. Pista: no hace falta que todas las rectas tengan el mismo número de puntos.
4. En el plano de Fano del programa, comprueba a mano que dos rectas cualesquiera se cortan siempre en exactamente un punto. Basta con revisar algunas parejas.
5. Explica en tus palabras por qué un modelo en el que A1, A2 y A3 se cumplen y el axioma de las paralelas no prueba que este no es consecuencia de aquellos.
6. ¿Qué quiere decir que la geometría de Hilbert es consistente "si la aritmética lo es"? ¿Por qué no es una prueba absoluta?
7. Frege dice que una definición no amplía el conocimiento. Da un ejemplo de una definición matemática que parezca ampliarlo, y explica qué diría Frege.
8. Escribe una pequeña "interfaz" con axiomas para una pila, con las operaciones poner y quitar. Da dos implementaciones distintas.
9. En el modelo módulo 3, encuentra las paralelas a la recta x = 0. ¿Cuántos puntos tiene cada una?
10. ¿Qué habría pensado Kronecker del modelo aritmético de Hilbert? ¿Y de su artículo "Sobre el concepto de número" de 1900?

## 14. Respuestas razonadas

1. En la concepción clásica, el axioma de las paralelas es una verdad sobre el espacio, que se acepta porque es evidente o porque la intuición la muestra. En la de Hilbert, es una condición que una estructura cumple o no: hay estructuras que cumplen los demás axiomas y este, y otras que cumplen los demás y no este, y la geometría estudia ambas. La pregunta de cuál describe el espacio físico ya no es matemática.
2. Porque la geometría no euclidiana cumple todos los demás postulados y niega el quinto, y se puede representar dentro de la euclidiana, así que es tan coherente como ella. Si el quinto se dedujera de los otros, la geometría no euclidiana, que los acepta y lo niega, sería contradictoria.
3. Un modelo posible: los puntos 1 a 6, una recta larga con los puntos 1, 2, 3 y 4, y como rectas todos los pares que no estén dentro de ella: 15, 16, 25, 26, 35, 36, 45, 46 y 56. Dos puntos de la recta larga están solo en ella; dos puntos que no estén los dos en ella están en un par. Toda recta tiene al menos dos puntos, y 1, 5 y 6 no están en una misma recta.
4. Por ejemplo, las rectas 124 y 235 se cortan en 2; 124 y 346 en 4; 235 y 713 en 3; 457 y 672 en 7. Hay 21 pares de rectas, y en cada uno los dos conjuntos de tres puntos tienen exactamente un punto común. Por eso en el plano de Fano no hay paralelas.
5. Si el axioma de las paralelas fuera consecuencia de A1, A2 y A3, se cumpliría en todo modelo en que estos se cumplen, porque una demostración correcta lleva de premisas verdaderas a conclusiones verdaderas en cualquier interpretación. El triángulo es un modelo en que A1, A2 y A3 se cumplen y el de las paralelas no, así que no puede ser consecuencia.
6. Que el modelo de Hilbert está hecho de números, y que cualquier contradicción en la geometría sería una contradicción en la teoría de esos números. Si la aritmética es consistente, la geometría también. No es absoluta porque no prueba que la aritmética sea consistente; solo traslada la pregunta.
7. La definición de continuidad de una función con épsilon y delta parece ampliar el conocimiento, porque con ella se demuestran teoremas profundos. Frege diría que la definición solo abrevia un contenido complejo, y que el conocimiento está en los teoremas, que se demuestran a partir de la definición y de verdades lógicas, no en la definición misma.
8. Axiomas: quitar después de poner x devuelve x y deja la pila como estaba; una pila recién creada está vacía. Una implementación usa una lista de Python con `append` y `pop`. Otra usa una cadena de nodos, cada uno con un valor y una referencia al de abajo. Las dos son modelos de los mismos axiomas.
9. La recta x = 0 tiene los puntos (0, 0), (0, 1) y (0, 2). Sus paralelas son x = 1 y x = 2, con tres puntos cada una. Por cada punto con x distinto de 0 pasa exactamente una de ellas.
10. Kronecker habría aceptado el modelo módulo un primo, que es aritmética de enteros, pero no el modelo de Hilbert con números reales, que para él no eran objetos legítimos. Y habría rechazado de plano la idea de 1900 de definir los reales por axiomas: decir que existen porque sus axiomas no se contradicen es exactamente la clase de existencia sin construcción que él consideraba vacía.

## 15. Conexión con la investigación

La herencia de la disputa entre Frege y Hilbert está viva en tres frentes. En **lógica**, la teoría de modelos estudia la relación entre teorías axiomáticas y sus modelos, y algunos de sus resultados básicos, los teoremas de Löwenheim y Skolem, muestran que los axiomas de primer orden nunca pueden fijar una estructura infinita de manera única: si tienen un modelo infinito, tienen modelos de otros tamaños infinitos. Esto da, en un sentido técnico, la razón a la sospecha de Frege de que los axiomas de Hilbert no dicen de qué hablan.

En **filosofía de las matemáticas**, el debate sobre las definiciones implícitas renació en las últimas décadas con el neologicismo de Crispin Wright y Bob Hale, que intentan rescatar parte del programa de Frege, y con el estructuralismo de autores como Stewart Shapiro, que desarrolla la idea de Hilbert de que las matemáticas estudian estructuras y no objetos.

En **geometría**, la axiomatización de Hilbert se formalizó por completo en asistentes de demostración: en 2003 Laura Meikle y Jacques Fleuriot la formalizaron en Isabelle y encontraron que algunas demostraciones del libro daban por supuestos pasos que no se seguían de los axiomas, justo el tipo de detalle que Hilbert quería eliminar. La axiomatización de la geometría que Tarski propuso después es otra alternativa, con la ventaja de que la teoría resultante es decidible.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Frege, "Über die Grundlagen der Geometrie", *Jahresbericht der Deutschen Mathematiker-Vereinigung* 12 (1903), escaneo en el Göttinger Digitalisierungszentrum](https://gdz.sub.uni-goettingen.de/id/PPN37721857X_0012) — el volumen completo; la primera parte empieza en la página 319 (alemán).

**Gratuitos**

- [Hilbert, *The Foundations of Geometry*, traducción de E. J. Townsend (1902), en el Proyecto Gutenberg](https://www.gutenberg.org/ebooks/17384) — la primera traducción inglesa del libro de Hilbert, de dominio público (inglés).
- [Blanchette, "The Frege-Hilbert Controversy", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/frege-hilbert/) — exposición detallada de la disputa (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — el capítulo sobre el formalismo trata a Hilbert y su controversia con Frege (inglés).
