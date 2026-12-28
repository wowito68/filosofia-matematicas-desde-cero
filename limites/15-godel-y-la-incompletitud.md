---
title: "15 · Gödel y la incompletitud"
layout: default
nav_order: 3
permalink: /limites/godel-y-la-incompletitud/
parent: "04 · Los límites de la demostración"
---
# 15 · Gödel y la incompletitud: verdades que ningún sistema puede demostrar

**Duración sugerida:** 4 a 5 horas, repartidas en dos o tres sesiones. La primera puede cubrir las secciones 1 a 7, la segunda la lectura y las secciones 9 a 12, y la tercera los ejercicios.

**Requisitos previos:** las clases 05 (Cantor y el argumento diagonal), 08 (Poincaré y las paradojas de Richard y Berry), 12 (el programa de Hilbert) y 14 (Carroll y la Tortuga).

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

En 1931 un lógico austriaco de veinticinco años, Kurt Gödel, publicó un artículo que acabó con la versión más ambiciosa del programa de Hilbert. Demostró que en cualquier sistema formal consistente que contenga la aritmética elemental hay enunciados que el sistema no puede demostrar ni refutar, y que un sistema así no puede demostrar su propia consistencia. La demostración usa un truco que viene de muy lejos: una oración que habla de sí misma, como la del mentiroso que dice "estoy mintiendo". La diferencia es que la oración de Gödel no habla de su verdad, sino de su demostrabilidad, y eso convierte una paradoja en un teorema.

Las secciones 1 a 7 presentan a Gödel, los enunciados de los dos teoremas, la idea de la demostración y lo que significan para el programa de Hilbert. El ejemplo a mano de la sección 5, la codificación de fórmulas con números, es la llave de todo lo demás: hazlo con calma antes de leer el código. La sección 8 es la lectura: un pasaje de Cicerón, del siglo I antes de nuestra era, en el que se discute la paradoja del mentiroso y su relación con el modus ponens de la clase 14. Las obras de Gödel no son de dominio público, así que sus ideas se presentan en paráfrasis. Las secciones 9 a 12 tratan la relación entre el mentiroso y Gödel, los enunciados indecidibles concretos que se han encontrado después, los malentendidos más comunes y la autorreferencia en la programación.

## Qué aprenderás

- Situar a Kurt Gödel y su artículo de 1931 en la historia de los fundamentos.
- Enunciar con precisión el primer y el segundo teorema de incompletitud, con sus hipótesis.
- Codificar fórmulas como números y explicar por qué eso permite que la aritmética hable de su propia sintaxis.
- Reconstruir la idea de la oración de Gödel y explicar por qué es verdadera si el sistema es consistente.
- Distinguir la paradoja del mentiroso del teorema de Gödel, y relacionarlos con el argumento diagonal de Cantor.
- Implementar en Python una numeración de Gödel, un análisis de oraciones autorreferentes y un programa que imprime su propio código.
- Reconocer los usos abusivos de los teoremas de incompletitud fuera de la lógica.

## 1. Kurt Gödel

Kurt Gödel (1906–1978) nació en Brünn, en la Moravia del Imperio austrohúngaro, la actual Brno, en la República Checa. Estudió en la Universidad de Viena, donde asistió a las reuniones del Círculo de Viena, el grupo de filósofos y científicos que defendía el positivismo lógico, aunque no compartía sus ideas. Su tesis doctoral, de 1929, demostró el **teorema de completitud** de la lógica de primer orden: todo enunciado que es verdadero en todas las interpretaciones de un conjunto de axiomas se puede demostrar a partir de ellos con las reglas de la lógica. Fue un resultado favorable al programa de Hilbert, porque mostraba que la lógica de primer orden no tiene huecos.

Un año después llegó el resultado contrario. En septiembre de 1930, en un congreso en Königsberg, en los mismos días en que Hilbert pronunció en esa ciudad su discurso "Debemos saber, sabremos", Gödel anunció de pasada, en una mesa redonda, que había encontrado enunciados aritméticos verdaderos que no se pueden demostrar en los sistemas formales usuales. Casi nadie reaccionó, con una excepción: John von Neumann, que habló con él después de la sesión y, pocas semanas más tarde, le escribió para contarle que había obtenido por su cuenta una consecuencia del resultado, el segundo teorema, que Gödel ya había demostrado. El artículo apareció en 1931 en la revista *Monatshefte für Mathematik und Physik* con el título "Sobre las proposiciones formalmente indecidibles de los *Principia Mathematica* y sistemas afines, I". La segunda parte, anunciada en el título, nunca se escribió, porque la primera no necesitaba más.

Gödel hizo después otros trabajos fundamentales, como la demostración, en 1938, de que la hipótesis del continuo de Cantor no se puede refutar a partir de los axiomas usuales de la teoría de conjuntos. En 1940 emigró a los Estados Unidos y se instaló en el Instituto de Estudios Avanzados de Princeton, donde fue amigo cercano de Albert Einstein. Filosóficamente era platónico, como los de la clase 01: creía que los objetos matemáticos existen con independencia de nosotros y que los conocemos por una especie de intuición. Murió en Princeton en 1978.

## 2. Los dos teoremas

Para enunciar los teoremas con cuidado hacen falta tres hipótesis sobre un sistema formal S.

- **Efectividad.** Se puede decidir mecánicamente si una fórmula es un axioma de S y si una sucesión de fórmulas es una demostración en S. Es lo que pedía Hilbert, como vimos en la clase 12: que la corrección de una demostración se pueda comprobar sin pensar.
- **Fuerza aritmética.** S puede expresar y demostrar ciertas verdades básicas sobre los números naturales, la suma y la multiplicación. Basta con mucho menos que toda la aritmética.
- **Consistencia.** S no demuestra a la vez un enunciado y su negación.

El **primer teorema de incompletitud**, en paráfrasis, dice que si S cumple las tres hipótesis, hay un enunciado G en el lenguaje de S tal que ni G ni su negación son teoremas de S. Se dice que G es **indecidible** en S, y que S es **incompleto**. En la versión de 1931, Gödel necesitaba una hipótesis un poco más fuerte que la consistencia, llamada omega-consistencia; en 1936, John Barkley Rosser mostró cómo bastaba con la consistencia simple, cambiando un poco la oración.

El **segundo teorema de incompletitud** dice que si S cumple las tres hipótesis, S no puede demostrar el enunciado que, en su propio lenguaje, afirma que S es consistente. Ningún sistema suficientemente fuerte y consistente puede demostrar su propia consistencia.

Dos aclaraciones evitan muchos errores. La primera: la incompletitud no se arregla añadiendo G como axioma. El sistema nuevo, S más G, también cumple las tres hipótesis, y tiene su propio enunciado indecidible. Ningún sistema efectivo puede capturar toda la verdad aritmética. La segunda: los teoremas no dicen que haya verdades que no se puedan demostrar de ningún modo, sino que para cada sistema efectivo hay verdades que ese sistema no demuestra. Otro sistema más fuerte puede demostrarlas, pero tendrá las suyas.

## 3. La idea de la demostración

La demostración de Gödel tiene tres pasos.

**Primer paso: codificar la sintaxis con números.** A cada signo del lenguaje se le asigna un número, y a cada fórmula, que es una sucesión de signos, un único número, llamado su **número de Gödel**. Gödel usó la factorización en primos: la fórmula cuyos signos tienen los códigos a, b, c recibe el número 2 elevado a la a, por 3 elevado a la b, por 5 elevado a la c. Como la factorización en primos es única, el número determina la fórmula. Lo mismo se hace con las sucesiones de fórmulas, es decir, con las demostraciones.

**Segundo paso: convertir la sintaxis en aritmética.** Una vez que las fórmulas son números, las propiedades de las fórmulas son propiedades de números. "Ser un axioma", "ser una demostración de la fórmula de número n", "ser un teorema" se convierten en propiedades aritméticas, que se pueden expresar con fórmulas del propio sistema. Gödel mostró, con paciencia, que todas ellas se definen con operaciones de una clase muy sencilla, las que hoy llamamos funciones recursivas primitivas, y que el sistema puede razonar sobre ellas. La aritmética, que en principio solo habla de números, puede así hablar de su propia sintaxis.

**Tercer paso: construir una oración que hable de sí misma.** Con una técnica diagonal, emparentada con la de Cantor de la clase 05, Gödel construyó una fórmula G que, leída a través de la codificación, dice: "la fórmula de número g no es un teorema de S", donde g es precisamente el número de G. En otras palabras, G dice "yo no soy demostrable en S". Hoy esta construcción se generaliza en el **lema diagonal**: para cualquier propiedad expresable en el sistema, hay una oración que dice de sí misma que tiene esa propiedad.

Ahora el razonamiento es corto. Si G fuera un teorema de S, S demostraría una oración que dice que G no es un teorema, y eso sería falso; con un poco más de trabajo se ve que S sería inconsistente. Así que, si S es consistente, G no es un teorema. Pero eso es justamente lo que G dice. Luego G es verdadera, y no es demostrable en S. La negación de G tampoco es demostrable, con la hipótesis de omega-consistencia o con el truco de Rosser.

Gödel mismo señaló, en la introducción de su artículo y en paráfrasis, la analogía con la paradoja de Richard, de la clase 08, y el parentesco con la del mentiroso. Lo que en la paradoja produce una contradicción, en el teorema produce una incompletitud, porque "verdadero" y "demostrable" no son lo mismo.

## 4. Verdad y demostración

El núcleo filosófico del primer teorema es la separación entre verdad y demostrabilidad. Antes de 1931 era natural pensar, como Hilbert, que en matemáticas ser verdadero y ser demostrable eran, en el fondo, lo mismo: que todo problema bien planteado tiene una solución, y que la solución se puede alcanzar con una demostración en un sistema adecuado. Gödel mostró que, para cualquier sistema efectivo, las dos cosas se separan.

¿Cómo sabemos que G es verdadera, si el sistema no lo demuestra? Lo sabemos por un razonamiento que se hace fuera de S, y que supone que S es consistente. Ese razonamiento es una demostración en otro sistema, más fuerte que S, que incluye la consistencia de S como hipótesis o como teorema. No hay nada misterioso: la verdad de G se ve desde fuera, con más recursos.

Esto tiene una lectura platónica, que era la de Gödel: la verdad matemática es anterior a los sistemas formales, y ningún sistema la agota. Y tiene una lectura más modesta, que comparten muchos lógicos: la noción de "verdadero en los números naturales" es más rica que cualquier noción de "demostrable en un sistema efectivo", pero eso no obliga a pensar que los números existan como objetos fuera del espacio y del tiempo. Lo que el teorema prueba es la diferencia, no la metafísica.

## 5. Ejemplo a mano: números de Gödel

Haz este ejercicio con papel y lápiz.

1. Usa los códigos siguientes para los signos: el cero, 0, tiene código 1; el sucesor, S, código 2; el signo igual, =, código 3; la suma, +, código 4; los paréntesis, 5 y 6. Así, S0 es "el sucesor de cero", es decir, el uno, y SS0 es el dos.
2. Calcula el número de Gödel de la fórmula 0=0. Sus signos tienen los códigos 1, 3, 1, así que su número es 2 elevado a 1, por 3 elevado a 3, por 5 elevado a 1. ¿Cuánto da?
3. Calcula el número de 0=S0. Tiene cuatro signos, con códigos 1, 3, 2, 1, así que usa los primos 2, 3, 5 y 7.
4. Ahora al revés: ¿qué sucesión de signos tiene el número 90? Factoriza 90 en primos y lee los exponentes.
5. ¿Qué pasa con el número 100? ¿Y con el 128? ¿Por qué no corresponden a ninguna sucesión de signos?

Deberías obtener 270 para 0=0 y 9450 para 0=S0. El 90 es 2 por 3 al cuadrado por 5, y sus exponentes 1, 2, 1 dan la sucesión 0S0, que es una sucesión de signos pero no una fórmula bien formada. El 100 es 2 al cuadrado por 5 al cuadrado, sin el 3, así que le falta un primo y no codifica ninguna sucesión. El 128 es 2 elevado a 7, y no hay ningún signo con código 7. El ejercicio muestra que la codificación es reversible y que hay números que no codifican nada, lo cual es necesario para que "ser el número de una fórmula" sea una propiedad que algunos números tienen y otros no.

## 6. Ejemplo en Python sin dependencias

El programa implementa la numeración del ejercicio. La función `numero_de_godel` convierte una fórmula en un número multiplicando potencias de primos, y la función `decodificar` hace el camino inverso factorizando, y devuelve `None` cuando el número no codifica ninguna sucesión de signos. Después define una propiedad sintáctica, "ser una igualdad de la forma n = n entre numerales", directamente como una propiedad de números, y busca todos los números menores que un millón que la tienen.

```python
# Numeración de Gödel: cada fórmula se convierte en un número, y se puede recuperar de él
CODIGO = {"0": 1, "S": 2, "=": 3, "+": 4, "(": 5, ")": 6}
SIMBOLO = {v: k for k, v in CODIGO.items()}

def primos(n):
    lista, k = [], 2
    while len(lista) < n:
        if all(k % p for p in lista):
            lista.append(k)
        k += 1
    return lista

def numero_de_godel(formula):
    n = 1
    for p, s in zip(primos(len(formula)), formula):
        n *= p ** CODIGO[s]
    return n

def decodificar(n):
    simbolos, k = [], 2
    while n > 1:
        e = 0
        while n % k == 0:
            n //= k
            e += 1
        if e == 0 or e not in SIMBOLO:
            return None          # falta un primo o sobra un factor: no es el número de ninguna fórmula
        simbolos.append(SIMBOLO[e])
        k += 1
        while any(k % d == 0 for d in range(2, k)):
            k += 1
    return "".join(simbolos)

for f in ["0=0", "S0=S0", "S0+S0=SS0", "0=S0"]:
    g = numero_de_godel(f)
    print(f"{f:10} -> {g}  -> vuelve a dar {decodificar(g)}")
for n in [90, 100, 128]:
    print(n, "->", decodificar(n))

# Una propiedad sintáctica convertida en una propiedad de números:
# "la fórmula es una igualdad de numerales cuyos dos lados son iguales"
def es_axioma_de_igualdad(n):
    f = decodificar(n)
    if f is None or f.count("=") != 1:
        return False
    izq, der = f.split("=")
    return izq == der and set(izq) <= {"S", "0"} and izq.endswith("0") and izq.count("0") == 1

encontrados = [n for n in range(1, 1_000_000) if es_axioma_de_igualdad(n)]
print("números menores que un millón que codifican una igualdad n = n:", encontrados)
print("son las fórmulas", [decodificar(n) for n in encontrados])

# Salida:
# 0=0        -> 270  -> vuelve a dar 0=0
# S0=S0      -> 808500  -> vuelve a dar S0=S0
# S0+S0=SS0  -> 21311448365707500  -> vuelve a dar S0+S0=SS0
# 0=S0       -> 9450  -> vuelve a dar 0=S0
# 90 -> 0S0
# 100 -> None
# 128 -> None
# números menores que un millón que codifican una igualdad n = n: [270, 808500]
# son las fórmulas ['0=0', 'S0=S0']
```

La codificación ida y vuelta funciona para las cuatro fórmulas, incluida la fórmula falsa 0=S0, que tiene número de Gödel como cualquier otra: la codificación no distingue lo verdadero de lo falso, solo codifica signos. Los números crecen muy deprisa: la fórmula S0+S0=SS0, que dice que uno más uno es dos, tiene un número de diecisiete cifras. Lo importante está en la última parte. La función `es_axioma_de_igualdad` recibe un número, no una fórmula, y decide si tiene cierta propiedad. Entre el uno y el millón, solo dos números la tienen, 270 y 808500, que codifican 0=0 y S0=S0. Es una propiedad de números, comprobable con divisiones, que corresponde exactamente a una propiedad de fórmulas. Gödel hizo lo mismo, con mucho más trabajo, para la propiedad "ser una demostración", y por eso la aritmética puede hablar de lo que se puede demostrar en ella.

## 7. El fin de la versión fuerte del programa de Hilbert

El segundo teorema afecta directamente al programa de Hilbert de la clase 12. Hilbert quería demostrar la consistencia de los sistemas formales de la matemática con métodos finitarios, que parecían una parte muy pequeña y segura de la aritmética. Pero si esos métodos se pueden formalizar dentro de la aritmética, como parecía razonable, una demostración finitaria de la consistencia de la aritmética sería una demostración dentro de la aritmética de su propia consistencia, y el segundo teorema dice que eso no existe, si la aritmética es consistente. La reducción de toda la matemática a una base finitaria, en su versión fuerte, es imposible.

Von Neumann aceptó la conclusión enseguida y, según se cuenta, dejó de trabajar en fundamentos. Hilbert tardó más; en el prólogo del primer volumen de los *Fundamentos de las matemáticas* que escribió con Paul Bernays, de 1934, sostuvo que el resultado de Gödel solo obligaba a ampliar los métodos finitarios. Esa fue, en efecto, la salida que se encontró. En 1936, Gerhard Gentzen demostró la consistencia de la aritmética de Peano usando, además de métodos finitarios, una forma de inducción que va más allá de los números naturales, hasta un número ordinal infinito llamado épsilon cero. La demostración es legítima, pero usa un principio que la aritmética no demuestra, así que no es la justificación desde abajo que Hilbert quería.

Hay una lección más general, que conecta con la de la clase 14. La Tortuga mostró que la lógica no se puede justificar sin usar lógica. Gödel mostró algo parecido para la consistencia: un sistema no puede certificar su propia fiabilidad, y para confiar en él hay que apoyarse en algo que el sistema no contiene. En los dos casos, la justificación última no está dentro del sistema.

## 8. Lectura: Cicerón, el mentiroso y el primer modo de concluir

**Contexto.** Marco Tulio Cicerón (106–43 antes de nuestra era) escribió en el año 45 los *Académicos*, un diálogo sobre la teoría del conocimiento entre los estoicos, que creían posible el conocimiento cierto, y los académicos, los sucesores escépticos de la Academia de Platón, que lo negaban. El segundo libro de la primera versión lleva el nombre de Lúculo, el general romano que defiende en él la posición dogmática de Antíoco de Ascalón, cercana a la de los estoicos. En el pasaje, Cicerón responde como académico. Ataca la dialéctica de los estoicos, es decir, su lógica, con dos armas: el sorites, la paradoja del montón, y el mentiroso. Crisipo (hacia 280–206), el gran lógico estoico, había escrito varios libros sobre el mentiroso, hoy perdidos. Los estoicos llamaban "axioma" a todo enunciado verdadero o falso, y "primer indemostrable" a la regla que en la clase 14 llamamos modus ponens. "Es de día" traduce el verbo latino "lucere", que significa que hay luz. Hermarco fue el sucesor de Epicuro al frente de su escuela. Una mina era una suma de dinero, el precio de un curso de dialéctica.

> ¿Y qué decir de que esa misma arte, como Penélope cuando desteje su tela, acaba por deshacer lo que hizo antes? ¿Es culpa vuestra o nuestra? Sin duda el fundamento de la dialéctica es que todo lo que se enuncia (lo llaman "axioma", que es como decir "lo enunciado") es verdadero o falso. ¿Y entonces? ¿Esto es verdadero o falso?: si dices que mientes, y lo que dices es verdad, ¿mientes o dices la verdad? Vosotros decís, claro, que estas cosas son "inexplicables". Y eso es más odioso que lo que nosotros llamamos no comprendido y no percibido.
>
> Pero dejo esto. Pregunto lo siguiente: si esas cosas no se pueden explicar, y no se encuentra ningún criterio que os permita responder si son verdaderas o falsas, ¿dónde queda aquella definición, "un enunciado es lo que es verdadero o falso"? Tomadas ciertas premisas, añadiré que de ellas hay que aceptar unas cosas y rechazar otras, las del género contrario.
>
> ¿Cómo juzgas, entonces, que esto está bien concluido?: "Si dices que ahora es de día y dices la verdad, es de día; ahora bien, dices que ahora es de día y dices la verdad; luego es de día". Sin duda aprobáis este género, y decís que la conclusión es rectísima. Por eso, cuando enseñáis, lo dais como el primer modo de concluir. Así que, o aprobaréis todo lo que se concluye del mismo modo, o ese arte vuestro no es nada. Mira, entonces, si vas a aprobar esta conclusión: "Si dices que mientes y dices la verdad, mientes; ahora bien, dices que mientes y dices la verdad; luego mientes". ¿Cómo puedes no aprobarla, si aprobaste la anterior, que es del mismo género? Estas son cosas de Crisipo, que ni él mismo resolvió. ¿Qué haría, en efecto, con esta conclusión?: "Si es de día, es de día; ahora bien, es de día; luego es de día". Cedería, claro, porque la naturaleza misma de la conexión, una vez concedida la primera parte, obliga a conceder la segunda. ¿Y en qué se diferencia de esta otra?: "Si mientes, mientes; ahora bien, mientes; luego mientes". Dices que no puedes ni aprobarla ni rechazarla.
>
> ¿Cómo, entonces, puedes más con la otra? Si el arte, si la razón, si el método, si, en fin, la fuerza de la conclusión vale, es la misma en las dos. Pero este es su último recurso: piden que se haga una excepción con estos "inexplicables". Les aconsejo que acudan a algún tribuno; de mí nunca obtendrán esa excepción. Pues ni siquiera consiguen de Epicuro, que desprecia y ridiculiza toda la dialéctica, que conceda que es verdadero lo que enunciamos así: "o Hermarco vivirá mañana o no vivirá", mientras que los dialécticos establecen que toda disyunción de esta clase, como "o sí o no", no solo es verdadera sino también necesaria. Mira qué astuto es ese al que ellos consideran lento. Si concedo, dice, que una de las dos cosas es necesaria, será necesario que Hermarco mañana viva o no viva; pero no hay en la naturaleza tal necesidad. Con este, pues, que luchen los dialécticos, es decir, Antíoco y los estoicos, porque echa abajo toda la dialéctica. […]
>
> Y conmigo, ¿qué pleito tienen, si sigo su propia disciplina? Cuando se presentaba algo de este tipo, Carnéades solía bromear así: "Si concluí bien, me quedo con la conclusión; si concluí mal, Diógenes me devolverá una mina". Pues había aprendido la dialéctica de ese estoico, y esa era la paga de los dialécticos.
>
> — Marco Tulio Cicerón, *Lúculo* (*Académicos*, libro II), §§ 95–98, según la edición de James S. Reid, *The Academica of Cicero*, Londres, 1874 (traducción propia desde el latín)

**Preguntas guía.**

1. ¿Por qué dice Cicerón que la dialéctica es como Penélope, que desteje por la noche lo que tejió de día?
2. ¿Qué relación hay entre la paradoja del mentiroso y la definición estoica de enunciado como "lo que es verdadero o falso"?
3. Cicerón compara dos razonamientos de la misma forma, uno sobre el día y otro sobre el mentiroso. ¿Qué forma tienen? ¿Qué regla de la clase 14 usan?
4. Los estoicos pedían hacer una excepción con los "inexplicables". ¿Por qué le parece inaceptable a Cicerón? ¿Te parece a ti?
5. ¿Qué tiene que ver la disyunción sobre Hermarco con la clase 11? ¿Por qué dice Cicerón que Epicuro "echa abajo toda la dialéctica"?

**Comentario.** El pasaje es de los testimonios más antiguos que conservamos sobre la discusión lógica del mentiroso, y su interés no es solo histórico. Cicerón no se limita a presentar la paradoja: la usa contra los principios de la lógica estoica. Primero contra el principio de bivalencia, la tesis de que todo enunciado es verdadero o falso. Si "miento" dicho de sí mismo no se puede clasificar, o la definición de enunciado falla, o hay enunciados que la lógica no sabe tratar. Los estoicos llamaban a esos casos "inexplicables" y pedían que se dejaran aparte, y Cicerón responde que una lógica que necesita excepciones no es una lógica.

El segundo ataque es más fino, y es el que conecta con la clase 14. Cicerón construye un razonamiento sobre el mentiroso con la misma forma que el primer modo de concluir de los estoicos, nuestro modus ponens, y pregunta por qué se aceptaría uno y no el otro. Si la fuerza de una conclusión depende solo de su forma, como la lógica estoica sostenía, y las dos conclusiones tienen la misma forma, no se puede aceptar una y suspender el juicio sobre la otra. La Tortuga de Carroll cuestionaba la fuerza de la regla misma; Cicerón no la cuestiona, sino que muestra que, aplicada a ciertas oraciones, lleva a callejones sin salida. La lógica funciona, pero hay oraciones con las que no sabe qué hacer.

La solución moderna de esos callejones tiene dos partes, y las dos se anuncian en el pasaje. La primera es negar que las oraciones autorreferentes como el mentiroso sean enunciados con valor de verdad, o restringir el lenguaje para que no se puedan formar, que es la vía de Russell con su teoría de tipos y la de Alfred Tarski con su distinción entre lenguaje y metalenguaje, de la sección 9. La segunda es la de Gödel: no eliminar la autorreferencia, sino usarla con una noción distinta de la de verdad. La oración de Gödel es un mentiroso domesticado: dice de sí misma, no que es falsa, sino que no es demostrable, y eso no produce contradicción, sino un hueco. Donde los estoicos veían "inexplicables" que había que apartar, Gödel vio la prueba de un teorema.

La disyunción sobre Hermarco es el problema de la batalla naval de Aristóteles, que leímos en la clase 11, en versión epicúrea. Epicuro negaba que "o Hermarco vivirá mañana o no vivirá" fuera verdadero, porque temía que, si lo era, el futuro estuviera determinado. Cicerón señala que eso echa abajo la dialéctica, porque el tercero excluido es uno de sus fundamentos. Así, en una sola página, aparecen dos de los grandes problemas del curso: los límites de la bivalencia, que Brouwer retomaría, y los límites de la autorreferencia, que Gödel convertiría en un teorema. La broma de Carnéades sobre la mina, por último, es la del escéptico: aplicaba la dialéctica de los estoicos contra ellos mismos, y si fallaba, la culpa era del maestro que se la había cobrado.

## 9. El mentiroso, Tarski y la verdad

La relación entre el mentiroso y el teorema de Gödel se precisa con un resultado de Alfred Tarski, de 1933, llamado el **teorema de indefinibilidad de la verdad**. Tarski demostró, en paráfrasis, que en un lenguaje suficientemente rico para hablar de su propia sintaxis, como la aritmética con la numeración de Gödel, no se puede definir el predicado "verdadero" para las oraciones de ese mismo lenguaje. Si se pudiera, el lema diagonal daría una oración que dice de sí misma "no soy verdadera", y eso sería el mentiroso, una contradicción.

Comparemos los dos casos. "Demostrable en S" sí se puede definir en la aritmética, gracias a la numeración de Gödel, porque es una propiedad que se comprueba mecánicamente. Por eso la oración "no soy demostrable" existe, y su existencia no es contradictoria, sino que prueba que S es incompleto. "Verdadero en los números naturales" no se puede definir en la aritmética, y por eso la oración "no soy verdadera" no existe: el lema diagonal, aplicado a un predicado de verdad, mostraría que ese predicado no existe. El mentiroso, en esta lectura, no es un enunciado inexplicable, como pensaban los estoicos, sino la demostración de que un lenguaje no puede contener su propia noción de verdad.

La solución de Tarski para hablar de la verdad es distinguir niveles. La verdad de las oraciones de un lenguaje se define en otro lenguaje más rico, el **metalenguaje**, y la verdad del metalenguaje en un meta-metalenguaje, y así sucesivamente. Es una jerarquía parecida a la de los tipos de Russell, y tiene el mismo aire de precaución: la autorreferencia peligrosa se evita impidiendo que una oración hable de la verdad de su propio nivel.

## 10. Enunciados indecidibles concretos

La oración de Gödel es artificial: nadie la habría planteado si no fuera para demostrar el teorema. Durante décadas se pensó que los enunciados indecidibles serían siempre de ese tipo, curiosidades lógicas sin interés matemático. La historia posterior mostró que no.

**La hipótesis del continuo.** Gödel demostró en 1938 que no se puede refutar a partir de los axiomas de Zermelo y Fraenkel con el axioma de elección, el sistema usual de la teoría de conjuntos, y Paul Cohen demostró en 1963 que tampoco se puede demostrar. La pregunta de Cantor, de la clase 05, de si hay un tamaño de infinito entre el de los naturales y el de los reales, es indecidible en ese sistema. No es una oración que hable de sí misma, sino una pregunta matemática natural.

**El teorema de Goodstein.** Reuben Goodstein demostró en 1944 un resultado sobre ciertas sucesiones de números naturales que, aunque al principio crecen de manera enorme, siempre acaban llegando a cero. Laurie Kirby y Jeff Paris demostraron en 1982 que el teorema, que es verdadero, no se puede demostrar en la aritmética de Peano. Se demuestra con la misma inducción hasta épsilon cero que usó Gentzen. Es un enunciado sobre números naturales, formulable en el lenguaje de la aritmética, verdadero y no demostrable en ella.

**El teorema de Paris y Harrington.** En 1977, Jeff Paris y Leo Harrington encontraron una variante de un resultado combinatorio clásico, el teorema de Ramsey, que es verdadera y no se puede demostrar en la aritmética de Peano. Fue el primer ejemplo de un enunciado matemático "natural" con esa propiedad.

Estos ejemplos responden a la objeción de que la incompletitud solo afecta a oraciones artificiales. Hay preguntas matemáticas genuinas, que interesan por sí mismas, que los sistemas usuales no pueden resolver.

## 11. Lo que los teoremas no dicen

Los teoremas de Gödel son de los resultados matemáticos más citados fuera de las matemáticas, y casi siempre mal. Conviene saber reconocer los usos abusivos.

**"Las matemáticas son inconsistentes" o "no son fiables".** Los teoremas no dicen eso. Dicen que un sistema consistente no puede demostrar su propia consistencia, no que sea inconsistente. Nuestra confianza en la aritmética se apoya en otras razones, como la demostración de Gentzen o el hecho de que los números naturales forman un modelo de sus axiomas.

**"Toda verdad es relativa".** Los teoremas presuponen una noción objetiva de verdad aritmética, la que permite decir que G es verdadera. Si algo, son un argumento a favor de que la verdad matemática no se reduce a lo que acordamos aceptar.

**"Se aplican a cualquier sistema de ideas".** Los teoremas tienen hipótesis precisas: el sistema tiene que ser formal, efectivo, consistente y contener la aritmética. No se aplican a sistemas jurídicos, teorías físicas o religiones, salvo como metáfora, y las metáforas no heredan los teoremas.

**"La mente humana no es una máquina".** Este es el uso más serio, y merece atención. John Lucas en 1961 y Roger Penrose en 1989 argumentaron, en paráfrasis, que nosotros podemos ver que la oración de Gödel de cualquier sistema formal es verdadera, mientras que el sistema no puede demostrarla, y que por tanto nuestra mente no es equivalente a ningún sistema formal. La mayoría de los lógicos rechaza el argumento, por una razón que ya vimos en la sección 4: solo vemos que G es verdadera si sabemos que el sistema es consistente, y no está claro que sepamos eso de cualquier sistema, ni siquiera del que describiría nuestra propia mente. El propio Gödel, en una conferencia de 1951, sacó de sus teoremas solo una disyunción, en paráfrasis: o la mente supera a cualquier máquina, o hay problemas aritméticos que ninguna mente puede resolver. Él se inclinaba por lo primero, pero no por razones que los teoremas demuestren. Esta discusión conecta con el curso de filosofía de la mente.

## 12. Autorreferencia sin paradoja

La autorreferencia no es intrínsecamente paradójica. El mentiroso lo es, pero muchas oraciones que hablan de sí mismas son inofensivas, y algunas son útiles. El programa siguiente hace tres cosas. Primero, busca los valores de verdad coherentes con tres oraciones autorreferentes: el mentiroso, el "veraz" que dice "esta oración es verdadera", y una tautología autorreferente. Segundo, analiza la oración de Gödel, que dice "G no es un teorema de S", para las dos posibilidades: que G sea teorema o que no lo sea. Tercero, construye un **quine**, un programa que imprime exactamente su propio código, y comprueba que lo hace.

```python
# Oraciones que hablan de sí mismas: ¿qué valores de verdad son coherentes con lo que dicen?
oraciones = {
    "esta oración es falsa (el mentiroso)": lambda v: not v,
    "esta oración es verdadera (el veraz)": lambda v: v,
    "esta oración es verdadera o es falsa": lambda v: v or not v,
}
for texto, dice in oraciones.items():
    coherentes = [v for v in (True, False) if dice(v) == v]
    print(f"{texto}: valores coherentes {coherentes}")

# La oración de Gödel cambia "falsa" por "no demostrable en el sistema S"
for g_es_teorema in (True, False):
    g_es_verdadera = not g_es_teorema          # G dice: "G no es un teorema de S"
    s_solo_prueba_verdades = (not g_es_teorema) or g_es_verdadera
    print(f"si G {'es' if g_es_teorema else 'no es'} teorema de S: G es {'verdadera' if g_es_verdadera else 'falsa'};",
          f"{'S solo demuestra verdades' if s_solo_prueba_verdades else 'S demuestra una falsedad'}")

# Un programa que se describe a sí mismo sin paradoja: imprime exactamente su propio código
import contextlib, io
fuente = 's = %r\nprint(s %% s)'
programa = fuente % fuente
salida = io.StringIO()
with contextlib.redirect_stdout(salida):
    exec(programa)
print("el programa tiene", len(programa), "caracteres")
print("¿su salida es su propio código?", salida.getvalue().rstrip("\n") == programa)

# Salida:
# esta oración es falsa (el mentiroso): valores coherentes []
# esta oración es verdadera (el veraz): valores coherentes [True, False]
# esta oración es verdadera o es falsa: valores coherentes [True]
# si G es teorema de S: G es falsa; S demuestra una falsedad
# si G no es teorema de S: G es verdadera; S solo demuestra verdades
# el programa tiene 40 caracteres
# ¿su salida es su propio código? True
```

El mentiroso no tiene ningún valor coherente: si es verdadero, lo que dice lo hace falso, y al revés. El veraz tiene dos, y nada decide entre ellos, lo que es un problema distinto, el de la falta de fundamento. La tautología autorreferente solo tiene uno, verdadero. La oración de Gödel se comporta de otra manera: en las dos posibilidades tiene un valor de verdad definido, y lo único que hay que elegir es entre un sistema que demuestra una falsedad y un sistema que deja sin demostrar una verdad. Si queremos que S solo demuestre verdades, G tiene que ser verdadera e indemostrable. La autorreferencia, en lugar de una contradicción, produce una alternativa.

El quine muestra que un programa puede contener una descripción completa de sí mismo. El truco es el mismo del lema diagonal: el programa contiene una plantilla, la cadena `fuente`, y la aplica a sí misma, de modo que la plantilla llena con su propia descripción es el programa entero. El nombre, que propuso Douglas Hofstadter en 1979, viene del filósofo Willard Van Orman Quine, de la clase 14, que estudió una versión lingüística del truco: la frase "da una falsedad cuando la precede su propia cita" da una falsedad cuando la precede su propia cita. En informática, el **teorema de recursión** de Stephen Kleene, de 1938, demuestra que todo lenguaje de programación suficientemente rico permite escribir programas que acceden a su propio código, y es la versión computacional del lema diagonal. La clase 16 mostrará que el mismo truco prueba que hay problemas que ningún programa puede resolver.

## 13. Ejercicios

1. Enuncia el primer teorema de incompletitud con sus tres hipótesis. ¿Qué pasa si se quita la de efectividad?
2. Calcula el número de Gödel de la fórmula S0=S0 con los códigos de la sección 5, y comprueba que coincide con el del programa.
3. ¿Qué sucesión de signos codifica el número 2 elevado a 2, por 3 elevado a 1, por 5 elevado a 3, por 7 elevado a 2, por 11 elevado a 1? ¿Es una fórmula bien formada? ¿Es verdadera?
4. Explica por qué añadir G como axioma no hace completo al sistema.
5. Explica con tus palabras por qué la oración de Gödel es verdadera, si el sistema es consistente. ¿Desde dónde se ve esa verdad?
6. ¿En qué se parece y en qué se diferencia la oración de Gödel del mentiroso de Cicerón?
7. Explica qué relación tiene el segundo teorema con el programa de Hilbert de la clase 12.
8. Cicerón dice que "si mientes, mientes; ahora bien, mientes; luego mientes" tiene la misma forma que un razonamiento válido. ¿Es válido el razonamiento? ¿Dónde está, entonces, el problema?
9. Evalúa la afirmación: "Gödel demostró que en las matemáticas nunca se puede estar seguro de nada".
10. Modifica el quine de la sección 12 para que, además de su código, imprima una línea con su longitud. ¿Sigue siendo un quine? ¿Qué tendrías que cambiar para que lo fuera?

## 14. Respuestas razonadas

1. Si S es un sistema formal efectivo, que contiene la aritmética elemental y es consistente, hay un enunciado de su lenguaje que S no demuestra ni refuta. Sin la efectividad el teorema falla: el sistema cuyos axiomas son todas las verdades aritméticas es completo y consistente, pero no se puede decidir mecánicamente qué es un axioma.
2. S0=S0 tiene los códigos 2, 1, 3, 2, 1, así que su número es 2 al cuadrado, por 3, por 5 al cubo, por 7 al cuadrado, por 11. Eso es 4 por 3 por 125 por 49 por 11, que da 808500, el mismo valor que el programa.
3. Los exponentes 2, 1, 3, 2, 1 dan S0=S0. Es una fórmula bien formada y verdadera: dice que uno es igual a uno. El número es 808500, el del ejercicio anterior.
4. Porque el sistema S más G sigue siendo efectivo, consistente y aritméticamente fuerte, así que el teorema se le aplica y tiene su propia oración indecidible, distinta de G. Ningún sistema efectivo puede capturar todas las verdades aritméticas.
5. G dice que G no es demostrable en S. Si S es consistente, G no puede ser demostrable, porque si lo fuera, S demostraría algo falso y, con un poco más de trabajo, sería inconsistente. Luego G no es demostrable, y eso es justamente lo que dice, así que es verdadera. La verdad se ve desde fuera de S, en un razonamiento que supone la consistencia de S.
6. Las dos hablan de sí mismas y las dos niegan algo de sí mismas. El mentiroso niega su verdad, y eso produce una contradicción: no tiene ningún valor de verdad coherente. La oración de Gödel niega su demostrabilidad, y eso no produce contradicción, porque verdad y demostrabilidad son distintas: tiene un valor de verdad definido, verdadero si S es consistente.
7. Hilbert quería demostrar la consistencia de la aritmética con métodos finitarios. Si esos métodos se formalizan dentro de la aritmética, la demostración sería una demostración en la aritmética de su propia consistencia, y el segundo teorema dice que no la hay si la aritmética es consistente. La versión fuerte del programa es imposible.
8. La forma, "si P, entonces P; P; luego P", es válida: nunca lleva de premisas verdaderas a una conclusión falsa. El problema no está en la forma, sino en la oración que se pone en el lugar de P. Si "miento" no tiene un valor de verdad coherente, no se puede decir que las premisas sean verdaderas ni falsas, y la regla no tiene a qué aplicarse. El problema es de la bivalencia, no del modus ponens.
9. Es falsa. Gödel demostró que ningún sistema efectivo consistente demuestra todas las verdades aritméticas ni su propia consistencia. Eso no afecta a la certeza de los teoremas que sí se demuestran, y la confianza en la consistencia de la aritmética se apoya en otras razones. El teorema es, además, él mismo un resultado matemático cierto.
10. Si solo se añade una línea `print(len(programa))` fuera de la plantilla, el programa imprime algo distinto de su código, así que deja de ser un quine. Para que lo fuera, la nueva línea tendría que estar también dentro de la plantilla, de modo que el programa reproduzca toda su fuente, incluida la línea que imprime la longitud.

## 15. Conexión con la investigación

Los teoremas de incompletitud abrieron varias líneas de investigación que siguen activas. La **matemática inversa**, iniciada por Harvey Friedman y Stephen Simpson en los años setenta, estudia qué axiomas hacen falta exactamente para demostrar cada teorema de la matemática ordinaria, y ha mostrado que la mayoría de los teoremas clásicos se demuestran en uno de cinco subsistemas de la aritmética de segundo orden. Es una manera de medir la fuerza de los teoremas, y una respuesta parcial a Hilbert: aunque no se pueda justificar todo desde una base finitaria, se puede saber cuánto de la matemática descansa sobre bases relativamente débiles.

Otra línea es la **teoría de la demostración ordinal**, que continúa el trabajo de Gentzen: asigna a cada sistema formal un número ordinal que mide su fuerza, el menor hasta el que se necesita inducción para demostrar su consistencia. Para la aritmética de Peano es épsilon cero; para sistemas más fuertes se conocen ordinales mucho mayores. En la búsqueda de grandes axiomas de la teoría de conjuntos, la incompletitud es el punto de partida: si la hipótesis del continuo es indecidible en el sistema usual, ¿qué nuevos axiomas razonables podrían decidirla? Gödel creía que habría que encontrarlos, y la discusión sigue abierta. En informática, el lema diagonal y el teorema de recursión de Kleene son la base de resultados sobre virus informáticos, compiladores que se compilan a sí mismos y verificación de programas que razonan sobre su propio código.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Cicerón, *Academica*, edición de James S. Reid (1874), en el Proyecto Gutenberg](https://www.gutenberg.org/ebooks/14970) — el texto latino completo con introducción y notas en inglés; el pasaje está en el libro II, capítulos XXIX y XXX.

**Gratuitos**

- [Raatikainen, "Gödel's Incompleteness Theorems", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/goedel-incompleteness/) — exposición clara de los teoremas, sus hipótesis y sus consecuencias (inglés).
- [Beall, Glanzberg y Ripley, "Liar Paradox", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/liar-paradox/) — el mentiroso y las soluciones modernas, incluida la de Tarski (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — el capítulo sobre el formalismo expone los teoremas de Gödel y su efecto sobre el programa de Hilbert (inglés).
