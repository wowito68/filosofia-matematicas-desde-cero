---
title: "01 · Platón y el esclavo de Menón"
layout: default
nav_order: 1
permalink: /objetos/platon-y-el-menon/
parent: "01 · ¿De qué hablan las matemáticas?"
---
# 01 · Platón y el esclavo de Menón: saber geometría sin que nadie la enseñe

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** ninguno. Basta saber calcular el área de un cuadrado y leer un programa corto en Python.

**Herramientas:** papel cuadriculado, lápiz y regla; Python recomendado.

## Cómo leer esta clase

Esta es la primera clase del curso, y empieza por la escena más famosa de la filosofía de las matemáticas: un muchacho que nunca estudió geometría descubre, guiado solo por preguntas, cómo construir un cuadrado del doble de área que otro. Platón usó la escena para defender una tesis extraordinaria, que aprender matemáticas es recordar algo que el alma ya sabía. Casi nadie acepta hoy esa tesis tal como Platón la formuló, pero el problema que la motiva sigue abierto: cómo podemos saber verdades necesarias sobre objetos que nunca hemos visto.

Las secciones 1 a 7 plantean las dos preguntas que recorren todo el curso, presentan la escena del Menón y la doctrina platónica de las Formas, y reconstruyen la geometría del diálogo a mano y con un programa. Haz con papel cuadriculado los dibujos de la sección 5 antes de correr el código. La sección 8 es la lectura: el diálogo entre Sócrates y el muchacho, traducido directamente del griego. Las secciones 9 a 12 discuten lo que el diálogo calla, la inconmensurabilidad de la diagonal, las objeciones más fuertes contra el argumento y el platonismo en las matemáticas de hoy. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Distinguir la pregunta ontológica de la filosofía de las matemáticas, qué son sus objetos, de la epistemológica, cómo los conocemos.
- Explicar la paradoja de la búsqueda que plantea Menón y la respuesta de Sócrates.
- Reconstruir paso a paso la geometría del diálogo: los dos errores del muchacho y la solución por la diagonal.
- Exponer la tesis de la reminiscencia y la teoría de las Formas, y separar en ellas lo que hoy se sigue defendiendo de lo que no.
- Definir el platonismo matemático contemporáneo y sus tres tesis: existencia, abstracción e independencia.
- Comprobar con un programa que ningún lado entero ni fraccionario da un cuadrado de área 8, y conectar ese hecho con el descubrimiento griego de la inconmensurabilidad.
- Medir con un programa cuánto dicen las respuestas del muchacho y evaluar la objeción de que Sócrates le dicta la solución.
- Formular el dilema de Benacerraf, la objeción central contra el platonismo en el siglo XX.

## 1. Dos preguntas

Toma una afirmación matemática sencilla: hay infinitos números primos. ¿De qué habla? No de ningún objeto que puedas tocar. Si borras todos los números escritos en el mundo, la afirmación sigue siendo verdadera. Si nadie la hubiera demostrado nunca, también lo sería. Y no habla de ningún primo en particular, sino de todos, incluidos los que nadie escribirá jamás porque tienen más cifras que átomos hay en el universo.

Esa observación lleva a dos preguntas distintas que este curso va a separar con cuidado.

La primera es **ontológica**: ¿qué son los objetos de los que hablan las matemáticas? ¿Existen los números, los triángulos y los conjuntos, y si existen, de qué manera? ¿Están en el mundo físico, en nuestras mentes, en otro lugar, o en ninguno?

La segunda es **epistemológica**: ¿cómo los conocemos? ¿Cómo puede una persona sentada en una silla, sin instrumentos, llegar a saber algo sobre infinitos números a la vez, y saberlo con una certeza que ninguna ciencia experimental tiene?

Las dos preguntas están atadas. Si los números son objetos físicos, los conocemos como conocemos las piedras, por los sentidos, y entonces no se entiende la certeza. Si son objetos de otro mundo, la certeza tal vez se entiende, pero no se entiende cómo llegamos a ellos. Cada posición que estudiaremos en el curso puede verse como una manera distinta de atar esas dos preguntas. La de Platón es la más antigua y, en cierto sentido, la más valiente: acepta que los objetos matemáticos no son de este mundo y busca en el alma misma el camino para conocerlos.

## 2. La escena del Menón y la paradoja de la búsqueda

El *Menón* es un diálogo de Platón escrito hacia el año 385 antes de nuestra era, poco después de que fundara la Academia en Atenas. Menón, un joven aristócrata de Tesalia, le pregunta a Sócrates si la virtud se puede enseñar. Sócrates contesta, como suele, que ni siquiera sabe qué es la virtud. Después de varios intentos fallidos de definirla, Menón pierde la paciencia y lanza un argumento que se conoce desde entonces como la **paradoja de Menón** o **paradoja de la búsqueda**.

El argumento dice así. Una persona no puede buscar lo que ya sabe, porque ya lo sabe. Tampoco puede buscar lo que no sabe, porque no sabría qué buscar, y si lo encontrara por casualidad no lo reconocería. Por lo tanto, buscar conocimiento es imposible.

Es fácil descartarlo como un juego de palabras, y Sócrates lo llama un "argumento erístico", es decir, de discusión por discutir. Pero toca algo real, y lo toca con especial fuerza en matemáticas. Cuando buscas la demostración de un teorema, ¿sabes lo que buscas o no? En cierto sentido sí, porque sabes qué afirma el teorema y reconocerás la demostración cuando la tengas. En otro sentido no, porque no conoces la demostración. Y cuando la encuentras, la reconoces de inmediato como correcta, sin consultar a nadie. ¿Cómo es posible reconocer como verdadero algo que no sabías?

La respuesta de Sócrates es la **teoría de la reminiscencia**: el alma es inmortal, ha vivido muchas veces y ha visto todas las cosas, así que lo que llamamos aprender es en realidad recordar. Para probarlo, en lugar de dar un argumento, hace una demostración práctica. Le pide a Menón que llame a uno de sus esclavos, un muchacho nacido en la casa, que habla griego y nunca ha estudiado geometría, y se pone a hacerle preguntas.

## 3. La geometría del diálogo

El problema que Sócrates le plantea al muchacho es la **duplicación del cuadrado**: dado un cuadrado de lado 2 pies, cuyo área es 4 pies cuadrados, encontrar el lado de un cuadrado cuya área sea el doble, 8 pies cuadrados.

El muchacho comete dos errores, y los dos son instructivos.

**Primer error: doblar el lado.** Si el área se dobla, parece natural que el lado también. Sócrates le hace dibujar el cuadrado de lado 4 y el muchacho ve que contiene cuatro cuadrados como el original: su área es 16, no 8. Doblar el lado cuadruplica el área.

**Segundo error: tomar el término medio.** Si 2 se queda corto y 4 se pasa, el muchacho propone 3. Pero el cuadrado de lado 3 tiene área 9, que todavía se pasa. Entre 2 y 3 no hay ningún número entero, y el muchacho, que solo conoce los enteros, confiesa: "no lo sé".

**La solución: la diagonal.** Sócrates dibuja el cuadrado de lado 4 dividido en cuatro cuadrados de lado 2, y traza en cada uno la diagonal que va de una esquina a la opuesta, de modo que las cuatro diagonales forman un cuadrado inclinado en el centro. Cada diagonal corta su cuadrado pequeño por la mitad. El cuadrado inclinado está formado por cuatro de esas mitades, es decir, por la mitad del cuadrado grande: su área es 8. El lado buscado es la diagonal del cuadrado original.

Hay tres cosas que conviene notar. La primera es que la solución no es un número que el muchacho pueda escribir: es una línea que puede señalar. Sócrates incluso le dice que, si no quiere contar, le muestre la línea. La segunda es que el muchacho reconoce la solución como correcta en cuanto la ve, y la reconoce por razones: porque cuenta mitades de cuadrados. La tercera es que la longitud de esa diagonal, que hoy escribimos como 2√2, no es una fracción de enteros, y los griegos lo sabían. El diálogo no lo menciona, y la sección 9 explica por qué ese silencio importa.

## 4. La teoría de las Formas y el platonismo

La reminiscencia es la parte del argumento que menos ha sobrevivido. La parte que sí sobrevivió es la imagen de los objetos matemáticos que hay detrás. En la *República*, unos años posterior al *Menón*, Platón dice que los geómetras usan figuras dibujadas pero no razonan sobre ellas: razonan sobre "el cuadrado en sí" y "la diagonal en sí", de las que las figuras son solo imágenes. El cuadrado dibujado tiene lados un poco torcidos y un grosor de tiza; el cuadrado del que habla el teorema no tiene ni lo uno ni lo otro. Ese cuadrado perfecto, único, eterno e inmutable es una **Forma** o **Idea**, y para Platón es más real que cualquier cosa visible.

Despojada de la metafísica de las almas inmortales, esa imagen es lo que hoy se llama **platonismo matemático**, y consiste en tres tesis.

- **Existencia.** Hay objetos matemáticos: los números, los conjuntos, las funciones existen de verdad, y las afirmaciones matemáticas son verdaderas o falsas según cómo sean esos objetos.
- **Abstracción.** Esos objetos no están en el espacio ni en el tiempo, no causan nada y no pueden ser percibidos.
- **Independencia.** Existen y tienen sus propiedades con independencia de nosotros, de nuestro lenguaje, de nuestras mentes y de nuestras prácticas.

El platonismo así entendido es la posición que muchos matemáticos adoptan de hecho cuando trabajan, aunque no la defiendan en público. Hablan de "descubrir" teoremas, no de "inventarlos"; dicen que una conjetura es verdadera aunque nadie la haya demostrado; sienten que las estructuras que estudian les ofrecen resistencia, como la ofrecería un objeto real. Esa experiencia es la que Platón intentó explicar.

## 5. Ejemplo a mano

Toma papel cuadriculado y dibuja un cuadrado de lado 2, ocupando cuatro cuadritos. Cuenta: su área es 4.

Ahora dibuja la propuesta del muchacho: un cuadrado de lado 4. Cuenta los cuadritos: 16. Señala dentro de él los cuatro cuadrados de lado 2 que lo forman. El área se cuadruplicó, como reconoce el muchacho en el diálogo.

Dibuja la segunda propuesta, un cuadrado de lado 3, y cuenta: 9. Ya está más cerca, pero se pasa por uno.

Por último, en el cuadrado de lado 4, marca el punto medio de cada lado y únelos con cuatro segmentos. Obtienes un cuadrado inclinado. Cada uno de sus lados es la diagonal de uno de los cuatro cuadrados de lado 2. Cuenta su área por mitades: dentro de cada cuadrado de lado 2 queda medio cuadrado, que vale 2, y hay cuatro, así que el área es 8. Comprueba que el cuadrado inclinado tiene exactamente la mitad del área del cuadrado grande: lo que queda fuera son cuatro triángulos que, juntos, también valen 8.

Antes de pasar al código, intenta una variante: con el mismo método, ¿cómo construirías un cuadrado de área 2 a partir de un cuadrado de área 1? La respuesta está en el ejercicio 1.

## 6. Ejemplo en Python sin dependencias

El programa calcula las áreas de los cuatro cuadrados del diálogo con la fórmula del cordón de zapato, que da el área de cualquier polígono a partir de sus vértices. Después comprueba que ningún lado entero da área 8 y busca la mejor fracción posible con denominadores de hasta 10, 100 y 1000.

```python
# La geometría del Menón: áreas por conteo y por coordenadas
from fractions import Fraction

def area(poligono):
    """Fórmula del cordón de zapato: área de un polígono dado por sus vértices."""
    n = len(poligono)
    s = sum(poligono[i][0] * poligono[(i + 1) % n][1]
            - poligono[(i + 1) % n][0] * poligono[i][1] for i in range(n))
    return abs(s) / 2

cuadrado = lambda l: [(0, 0), (l, 0), (l, l), (0, l)]

# 1. Las tres propuestas del muchacho y la de Sócrates
print("lado 2:", area(cuadrado(2)))
print("lado 4 (el doble):", area(cuadrado(4)))
print("lado 3:", area(cuadrado(3)))
diagonal = [(2, 0), (4, 2), (2, 4), (0, 2)]          # sobre las diagonales de los cuatro cuadrados
print("sobre las diagonales:", area(diagonal))

# 2. Ningún lado entero da 8: los cuadrados saltan de 4 a 9
print([l * l for l in range(1, 7)])

# 3. Tampoco un lado fraccionario: la mejor fracción con denominador hasta q
def mejor_aproximacion(qmax):
    mejor = None
    for q in range(1, qmax + 1):
        p = round(q * 8 ** 0.5)
        error = abs(Fraction(p, q) ** 2 - 8)
        if mejor is None or error < mejor[0]:
            mejor = (error, p, q)
    return mejor

for qmax in (10, 100, 1000):
    error, p, q = mejor_aproximacion(qmax)
    print(qmax, f"{p}/{q}", float(Fraction(p, q) ** 2), "error", float(error), error == 0)

# Salida:
# lado 2: 4.0
# lado 4 (el doble): 16.0
# lado 3: 9.0
# sobre las diagonales: 8.0
# [1, 4, 9, 16, 25, 36]
# 10 17/6 8.027777777777779 error 0.027777777777777776 False
# 100 280/99 7.999183756759514 error 0.0008162432404856647 False
# 1000 2786/985 7.999995877244969 error 4.122755031049499e-06 False
```

Las cuatro primeras líneas confirman la geometría del diálogo. La quinta muestra por qué el muchacho se atasca: entre 4 y 9 no hay ningún cuadrado de un entero. Las tres últimas muestran que las fracciones se acercan cada vez más, con errores que bajan de centésimas a millonésimas, pero ninguna llega: la última columna dice siempre `False`. La fracción 280/99 es el doble de 140/99, y 2786/985 es el doble de 1393/985: las dos son aproximaciones de √2 de la familia que aparece en la sección 9. Que ninguna fracción llegue nunca no se puede comprobar con un programa, porque hay infinitas fracciones. Se tiene que demostrar, y la sección 9 lo hace.

## 7. Qué está en juego

El episodio del Menón contiene en miniatura casi todos los temas del curso.

Contiene la diferencia entre **comprobar y demostrar**. El muchacho no comprueba el área del cuadrado inclinado midiendo; la deduce contando mitades. Su conclusión no es probable, es necesaria: no puede ser de otra manera. El programa de la sección 6, en cambio, solo comprueba casos, y por muchos que revise no demuestra nada sobre las fracciones que no revisó.

Contiene el problema del **conocimiento a priori**, es decir, el que no depende de la experiencia. El muchacho no aprende la solución observando el mundo. La aprende pensando, con ayuda de un dibujo, pero el dibujo no es la fuente de su certeza: un dibujo torcido le habría servido igual. Kant, en la clase 03, intentará explicar este tipo de conocimiento sin almas inmortales. Mill, en la clase 04, negará que exista.

Contiene la pregunta por el **infinito**. La diagonal del cuadrado no se puede medir con ninguna unidad común al lado, por pequeña que sea. Para decir qué es su longitud hace falta algo que los griegos no tenían: los números reales, que se construyeron en el siglo XIX con ayuda del infinito actual. Aristóteles, en la clase 02, intentará evitar ese infinito; Cantor, en el módulo 02, lo aceptará sin reservas.

Y contiene la pregunta por el **papel del maestro**. ¿El muchacho recuerda o Sócrates le enseña? Las preguntas de Sócrates no son neutrales: eligen los pasos, dibujan las líneas, plantean las alternativas. La sección 10 mide cuánto aporta el muchacho y cuánto Sócrates, y la respuesta importa para lo que hoy sabemos sobre cómo se aprenden las matemáticas.

## 8. Lectura: Platón, el Menón

**Contexto.** Platón (hacia 428–348 antes de nuestra era) fue discípulo de Sócrates y fundador de la Academia de Atenas, la escuela en cuya entrada, según una tradición tardía, estaba escrito "que no entre nadie que no sepa geometría". La Academia fue durante casi un siglo el principal centro de matemáticas del mundo griego: ahí trabajaron Teeteto, que estudió los inconmensurables, y Eudoxo, que inventó la teoría de las proporciones que siglos después leería Dedekind. El *Menón* pertenece al periodo en que Platón empieza a separarse de la figura histórica de Sócrates y a desarrollar sus propias doctrinas. Los pasajes que siguen son la paradoja de Menón (80d–e), el resumen que hace Sócrates de la teoría de la reminiscencia (81c–d) y casi toda la escena con el muchacho (82b–86b), con algunos cortes señalados con corchetes. En el diálogo, Sócrates va dibujando en el suelo mientras habla; las palabras "esta línea" y "este espacio" se refieren a esos dibujos.

> MENÓN. ¿Y de qué manera buscarás, Sócrates, aquello que no sabes en absoluto qué es? ¿Cuál de las cosas que no sabes te propondrás buscar? Y aunque dieras con ella por casualidad, ¿cómo sabrás que es esa que no conocías?
>
> SÓCRATES. Entiendo lo que quieres decir, Menón. ¿Ves qué argumento de disputa nos traes? Que no le es posible al hombre buscar ni lo que sabe ni lo que no sabe. No buscaría lo que sabe, porque ya lo sabe, y el que así está no necesita buscar; ni lo que no sabe, porque ni siquiera sabe qué ha de buscar. […]
>
> SÓCRATES. Como el alma es inmortal y ha nacido muchas veces, y ha visto lo de aquí y lo del Hades y todas las cosas, no hay nada que no haya aprendido. […] Nada impide que quien recuerda una sola cosa, lo que los hombres llaman aprender, descubra él mismo todas las demás, si es valiente y no se cansa de buscar. Porque buscar y aprender son, en suma, recordar. […]
>
> SÓCRATES. ¿Es griego y habla griego?
>
> MENÓN. Desde luego, nació en mi casa.
>
> SÓCRATES. Fíjate entonces en qué te parece que hace, si recuerda o si aprende de mí. Dime, muchacho, ¿sabes que un espacio cuadrado es una figura así?
>
> MUCHACHO. Sí.
>
> SÓCRATES. ¿Un espacio cuadrado tiene iguales estas líneas, todas, que son cuatro? […] Si este lado fuera de dos pies y este también de dos, ¿de cuántos pies sería el todo? […]
>
> MUCHACHO. De cuatro, Sócrates.
>
> SÓCRATES. ¿Podría haber otro espacio, el doble de este, pero de la misma clase, con todas las líneas iguales como este?
>
> MUCHACHO. Sí.
>
> SÓCRATES. ¿De cuántos pies será?
>
> MUCHACHO. De ocho.
>
> SÓCRATES. Vamos, intenta decirme qué tan larga será cada línea de aquel. La de este es de dos pies; ¿y la de aquel, el doble?
>
> MUCHACHO. Es evidente, Sócrates, que el doble.
>
> SÓCRATES. ¿Ves, Menón, que yo no le enseño nada, sino que le pregunto todo? Y ahora este cree saber cuál es la línea de la que saldrá el espacio de ocho pies. ¿O no te parece?
>
> MENÓN. A mí sí.
>
> SÓCRATES. ¿Y lo sabe?
>
> MENÓN. Claro que no.
>
> SÓCRATES. Pero cree que de la línea doble. Míralo ahora recordar en orden, como se debe recordar. […] Tracemos sobre ella cuatro iguales. ¿No sería esto lo que dices que es de ocho pies? […] ¿Y no hay en él estos cuatro, cada uno igual a este de cuatro pies? ¿Cuánto resulta, entonces? ¿No cuatro veces tanto?
>
> MUCHACHO. ¿Cómo no?
>
> SÓCRATES. ¿Y es el doble lo que es cuatro veces tanto?
>
> MUCHACHO. No, por Zeus.
>
> SÓCRATES. ¿Cuántas veces, entonces?
>
> MUCHACHO. Cuatro veces. […]
>
> SÓCRATES. ¿No tendrá que ser la línea del espacio de ocho pies mayor que esta de dos pies y menor que la de cuatro? […] Intenta decir qué tan larga dices que es.
>
> MUCHACHO. De tres pies. […]
>
> SÓCRATES. Y tres por tres, ¿cuántos pies son?
>
> MUCHACHO. Nueve.
>
> SÓCRATES. ¿Y de cuántos pies tenía que ser el doble?
>
> MUCHACHO. De ocho.
>
> SÓCRATES. Entonces tampoco de la línea de tres pies resulta el espacio de ocho. […] ¿De cuál, entonces? Intenta decírnoslo con exactitud, y si no quieres contar, muéstranos de cuál.
>
> MUCHACHO. Por Zeus, Sócrates, yo no lo sé.
>
> SÓCRATES. ¿Te das cuenta otra vez, Menón, de por dónde va ya en su camino de recordar? Al principio no sabía cuál es la línea del espacio de ocho pies, como tampoco ahora lo sabe; pero entonces creía saberla, y respondía con confianza, como quien sabe, y no pensaba estar en apuros; ahora ya piensa estar en apuros, y así como no sabe, tampoco cree saber. […] ¿Crees que antes habría intentado buscar o aprender esto que creía saber sin saberlo, antes de caer en el apuro, pensando que no sabía, y de desear saber?
>
> MENÓN. No me lo parece, Sócrates.
>
> SÓCRATES. ¿Le ha servido, entonces, quedarse entumecido? […] Dime tú: ¿no es este nuestro espacio de cuatro pies? […] ¿Y no es esta línea, que va de un ángulo a otro, la que corta en dos a cada uno de estos espacios? […] ¿No resultan estas cuatro líneas iguales, que rodean este espacio? […] Fíjate: ¿qué tan grande es este espacio?
>
> MUCHACHO. No entiendo.
>
> SÓCRATES. De estos cuatro, ¿no ha cortado cada línea la mitad de cada uno hacia dentro? ¿O no?
>
> MUCHACHO. Sí.
>
> SÓCRATES. ¿Cuántas de esas mitades hay en este?
>
> MUCHACHO. Cuatro.
>
> SÓCRATES. ¿Y en este?
>
> MUCHACHO. Dos.
>
> SÓCRATES. ¿Y qué es cuatro respecto de dos?
>
> MUCHACHO. El doble.
>
> SÓCRATES. ¿De cuántos pies resulta entonces este?
>
> MUCHACHO. De ocho pies.
>
> SÓCRATES. ¿A partir de qué línea?
>
> MUCHACHO. De esta.
>
> SÓCRATES. ¿De la que se extiende de un ángulo a otro del de cuatro pies? Los sabios la llaman diagonal. Así que, si su nombre es diagonal, a partir de la diagonal, como tú dices, hijo de Menón, resultaría el espacio doble.
>
> MUCHACHO. Desde luego, Sócrates.
>
> SÓCRATES. ¿Qué te parece, Menón? ¿Respondió con alguna opinión que no fuera suya?
>
> MENÓN. No, sino con las suyas.
>
> SÓCRATES. Y, sin embargo, no sabía, como decíamos hace poco. […] Estaban en él estas opiniones, ¿o no? […] Entonces, en el que no sabe hay opiniones verdaderas sobre aquello que no sabe. […] Y ahora estas opiniones se han agitado en él como en un sueño; pero si alguien le pregunta muchas veces estas mismas cosas y de muchas maneras, sabes que al final las sabrá con tanta exactitud como cualquiera. […] Sin que nadie le enseñe, sino solo porque le preguntan, sabrá, recobrando él mismo de sí mismo el conocimiento. ¿Y recobrar uno en sí mismo el conocimiento no es recordar? […] Si la verdad de las cosas está siempre en nuestra alma, el alma sería inmortal; de modo que lo que ahora no sabes, es decir, lo que no recuerdas, debes intentar con confianza buscarlo y recordarlo.
>
> MENÓN. Me parece que hablas bien, Sócrates, no sé cómo.
>
> SÓCRATES. También a mí, Menón. En lo demás no me empeñaría mucho en defender este argumento; pero que, creyendo que hay que buscar lo que uno no sabe, seríamos mejores, más valientes y menos perezosos que si creyéramos que lo que no sabemos ni se puede encontrar ni hay que buscarlo, por eso sí lucharía con todas mis fuerzas, si fuera capaz, de palabra y de obra.
>
> — Platón, *Menón*, 80d–e, 81c–d y 82b–86c, según el texto griego de John Burnet, *Platonis Opera*, tomo III, Oxford, 1903 (traducción propia desde el griego)

**Preguntas guía.**

1. Reformula la paradoja de Menón con un ejemplo matemático: buscar la demostración de un teorema. ¿En qué sentido sabes lo que buscas y en qué sentido no?
2. El muchacho comete dos errores. ¿Qué tienen en común? ¿Qué le hace ver Sócrates en cada caso para que los abandone?
3. Sócrates dice que el muchacho, al quedarse sin respuesta, está mejor que antes. ¿Por qué? ¿Qué papel juega la perplejidad en el aprendizaje de las matemáticas?
4. Menón responde que el muchacho contestó "con sus propias opiniones". ¿Es cierto? Señala dos momentos en que Sócrates aporta algo que el muchacho no habría aportado solo.
5. Al final, Sócrates dice que no se empeñaría en defender todo el argumento, pero sí la conclusión de que hay que buscar lo que no se sabe. ¿Qué parte del argumento abandona y cuál conserva?

**Comentario.** La paradoja de Menón tiene una estructura que Sócrates aprovecha: opone saber y no saber como si no hubiera nada en medio. La escena del muchacho muestra justamente lo que hay en medio. Al principio el muchacho no sabe y cree saber; después no sabe y sabe que no sabe; al final sabe, o al menos tiene, como dice Sócrates, una opinión verdadera que con repetición se convertirá en conocimiento. La salida de la paradoja es que se puede tener algo sin saberlo del todo, y que la búsqueda consiste en pasar de lo uno a lo otro. Esa idea se puede separar de la tesis de que el alma vivió antes de nacer, y es la que ha sobrevivido.

Lo más notable del episodio, visto con ojos de hoy, es que el muchacho reconoce la solución. No la acepta porque Sócrates lo diga, sino porque cuenta mitades: cuatro mitades en el cuadrado inclinado, dos en el original, y cuatro es el doble de dos. Ese reconocimiento es el núcleo de la experiencia matemática que Platón quiere explicar. Un argumento correcto obliga a quien lo entiende, y lo obliga desde dentro, sin autoridad externa. La reminiscencia es una manera de decir que la fuente de esa obligación está en el propio sujeto.

La frase de Sócrates "si no quieres contar, muéstranos de cuál" es menos inocente de lo que parece. Sócrates sabe que no hay número que contar: la diagonal no se puede expresar como un número entero de pies, ni como una fracción. Por eso la solución tiene que ser una línea y no un número. La geometría griega, a partir de este descubrimiento, trató las longitudes y los números como cosas distintas, y esa separación duró hasta el siglo XVII. El diálogo no lo explica, pero los lectores de la Academia lo sabían.

Por último, el cierre. Sócrates no defiende la reminiscencia con la misma fuerza con que defiende la conclusión práctica: que vale la pena buscar lo que no se sabe. Es un rasgo típico de Platón dejar sus tesis metafísicas envueltas en mitos y reservas, y es una invitación a separar las dos cosas. Puedes rechazar la inmortalidad del alma y aceptar que el muchacho tenía en sí algo que le permitió reconocer la verdad. Lo que no puedes hacer, si quieres entender las matemáticas, es ignorar el problema.

## 9. Lo que el diálogo calla: la diagonal no es una fracción

Que el lado del cuadrado de área 8 no sea una fracción equivale a que √2 no lo sea, porque ese lado es 2√2. La demostración clásica, que Aristóteles menciona como algo conocido, va por el absurdo.

Supón que √2 = p/q, con p y q enteros positivos y la fracción ya simplificada, de modo que p y q no son pares a la vez. Elevando al cuadrado, p² = 2q². Entonces p² es par, y por lo tanto p es par, porque el cuadrado de un impar es impar. Escribe p = 2r. Queda 4r² = 2q², es decir, q² = 2r², y por el mismo argumento q también es par. Pero habíamos supuesto que p y q no eran pares a la vez. La suposición es imposible.

La demostración tiene una característica que la hace filosóficamente importante. Habla de **todas** las fracciones a la vez, infinitas, y lo hace sin revisar ninguna. El programa de la sección 6 revisó unos cuantos miles de denominadores y no encontró ninguna fracción exacta; la demostración dice que no la hay en ningún denominador, ni en el mil millones ni en el que tenga un billón de cifras. Ese salto de lo finito revisado a lo infinito sabido es lo que Platón quería explicar con la reminiscencia, y es lo que cualquier filosofía de las matemáticas tiene que explicar.

Los griegos llamaron a este fenómeno **inconmensurabilidad**: el lado y la diagonal de un cuadrado no tienen una medida común, no hay ninguna unidad, por pequeña que sea, que quepa un número entero de veces en ambos. Según la tradición, el descubrimiento ocurrió en la escuela pitagórica en el siglo V antes de nuestra era y causó una crisis, porque los pitagóricos creían que todo se podía expresar con razones de números enteros. La historia del pitagórico Hípaso arrojado al mar por divulgar el secreto es probablemente una leyenda, pero el hecho matemático cambió la geometría para siempre.

El programa de la sección siguiente explora el fenómeno desde otro ángulo. Hay fracciones p/q que se acercan muchísimo a √2, y entre ellas hay una familia notable, 1/1, 3/2, 7/5, 17/12, 41/29, …, en la que p² − 2q² vale alternadamente −1 y 1. Están tan cerca como es posible estar sin llegar: p² − 2q² no puede valer 0, así que valer ±1 es lo mejor que puede pasar. Esta familia se obtiene con una regla sencilla, de p/q a (p + 2q)/(p + q), que ya conocían los matemáticos griegos con el nombre de números laterales y diagonales.

## 10. La objeción del maestro y lo que dice el muchacho

La objeción más antigua contra el argumento del Menón es que Sócrates no se limita a preguntar: dirige. Elige qué preguntar, en qué orden, qué dibujar. Muchas de sus preguntas son de las que se contestan con "sí". ¿No le está enseñando, aunque lo disfrace de preguntas?

La objeción se puede convertir en una medición. El programa siguiente toma, en orden, las 52 respuestas del muchacho entre 82b y 85b, según el texto griego, y las clasifica en tres grupos: las que solo asienten, las que niegan y las que dicen algo propio. Después reproduce en miniatura el procedimiento de la parte central del diálogo, acotar el lado entre uno que se queda corto y otro que se pasa, y comprueba la familia de fracciones de la sección 9.

```python
# ¿Sócrates enseña o pregunta? Las 52 respuestas del muchacho (82b a 85b)
respuestas = [
    "sí", "claro", "sí", "claro", "sí", "sí", "sí", "cuatro", "sí", "ocho",
    "el doble", "a mí sí", "claro", "sí", "claro", "sí", "cómo no", "no", "cuádruple",
    "dices verdad", "sí", "lo afirmo", "sí", "sí", "así me parece", "sí", "debe",
    "de tres pies", "sí", "parece", "nueve", "ocho", "no", "no sé",
    "sí", "sí", "sí", "claro", "sí", "cuádruple", "claro",
    "sí", "en efecto", "no entiendo", "sí", "cuatro", "dos", "el doble", "de ocho pies",
    "de esta", "sí", "desde luego",
]
asentir = {"sí", "claro", "a mí sí", "cómo no", "dices verdad", "lo afirmo",
           "así me parece", "debe", "parece", "en efecto", "desde luego"}
negar = {"no"}
a = sum(r in asentir for r in respuestas)
n = sum(r in negar for r in respuestas)
otras = [r for r in respuestas if r not in asentir | negar]
print(len(respuestas), "respuestas:", a, "asienten,", n, "niegan,", len(otras), "dicen algo propio")
print(otras)

# Las dos conjeturas equivocadas, y cómo las preguntas de Sócrates las acotan
izquierda, derecha = 2, 4                 # lados cuyo cuadrado se queda corto y se pasa
for paso in range(1, 41):
    medio = (izquierda + derecha) / 2
    if medio * medio < 8:                 # "¿se queda corto?" basta para decidir
        izquierda = medio
    else:
        derecha = medio
    if paso in (1, 2, 10, 20, 40):
        print(paso, izquierda, derecha)

# Ningún cociente p/q cumple p² = 2q²: el residuo de p² − 2q² nunca es cero
pares = [(1, 1), (3, 2), (7, 5), (17, 12), (41, 29), (99, 70), (239, 169), (577, 408)]
print([p * p - 2 * q * q for p, q in pares])
print(any(p * p == 2 * q * q for q in range(1, 20001) for p in (int(q * 2 ** 0.5), int(q * 2 ** 0.5) + 1)))

# Salida:
# 52 respuestas: 35 asienten, 2 niegan, 15 dicen algo propio
# ['cuatro', 'ocho', 'el doble', 'cuádruple', 'de tres pies', 'nueve', 'ocho', 'no sé', 'cuádruple', 'no entiendo', 'cuatro', 'dos', 'el doble', 'de ocho pies', 'de esta']
# 1 2 3.0
# 2 2.5 3.0
# 10 2.828125 2.830078125
# 20 2.8284263610839844 2.828428268432617
# 40 2.8284271247448487 2.8284271247466677
# [-1, 1, -1, 1, -1, 1, -1, 1]
# False
```

Dos de cada tres respuestas del muchacho son asentimientos. De las quince que dicen algo propio, nueve son cuentas sencillas, como "cuatro", "nueve" o "dos"; dos son los errores, "el doble" y "de tres pies"; dos son confesiones, "no sé" y "no entiendo"; y solo las dos últimas, "de ocho pies" y "de esta", señalando la diagonal, contienen la solución. Y esas dos llegan después de que Sócrates trazó las diagonales.

La objeción parece ganar. Pero hay que mirar qué hace el muchacho con cada "sí". Cuando Sócrates pregunta si cuatro veces tanto es el doble, el muchacho no puede asentir por cortesía: tiene que ver que no lo es, y dice "no, por Zeus". Cuando Sócrates pregunta si cada diagonal corta la mitad de cada cuadrado, el muchacho tiene que verlo en el dibujo. Los asentimientos no son pasivos: cada uno es un pequeño juicio que el muchacho hace por sí mismo, y que podría no hacer si no viera lo que se le muestra. La segunda parte del programa lo ilustra a su manera. Con una sola pregunta repetida, "¿el cuadrado de este lado se queda corto?", que cualquiera que sepa multiplicar puede contestar, se llega a la longitud de la diagonal con la precisión que se quiera. Sócrates elige las preguntas, pero las respuestas no las puede elegir él.

Visto así, el debate no es si Sócrates enseña o no, sino qué parte del conocimiento puede transmitirse desde fuera y qué parte tiene que producirse dentro. Sócrates puede trazar la diagonal; no puede hacer que el muchacho vea que cuatro mitades son el doble de dos mitades. Esa visión es lo que Platón llama recordar, y lo que cualquier profesor de matemáticas reconoce como el momento en que un estudiante entiende.

## 11. Otras objeciones: el niño, la evolución y la experiencia

Hay otras dos objeciones que conviene conocer porque reaparecerán en el curso.

**La objeción empirista.** El muchacho no recuerda nada de una vida anterior: recuerda su experiencia de esta vida. Ha visto cuadrados, ha partido panes, ha contado monedas. Su capacidad de reconocer que cuatro mitades son el doble de dos mitades viene de esa experiencia acumulada. Esta es, en esencia, la respuesta de Mill que estudiaremos en la clase 04. Su dificultad es explicar la necesidad: la experiencia muestra lo que ha pasado, no lo que tiene que pasar, y el muchacho está seguro de que el cuadrado inclinado mide 8 en cualquier caso, no solo en los que ha visto.

**La objeción cognitiva.** Las ciencias cognitivas del último medio siglo han mostrado que los bebés y muchos animales tienen capacidades numéricas y geométricas básicas: distinguen cantidades pequeñas, esperan que los objetos no atraviesen paredes, se orientan por la forma de una habitación. Esas capacidades son innatas en un sentido preciso: no se aprenden, vienen con el cerebro. Hay quien ha visto en esto una versión naturalizada de la reminiscencia: el muchacho trae consigo algo que no aprendió, solo que lo trae de la evolución y no de una vida anterior. La dificultad aquí es la inversa de la del empirismo. Una capacidad innata explica por qué el muchacho cree que el área es 8, pero no por qué es verdad que lo sea. Las ilusiones ópticas también son innatas.

Las dos objeciones tienen en común que intentan explicar el conocimiento matemático sin objetos fuera de este mundo. Lo que ninguna explica del todo es la necesidad y la universalidad: que el teorema valga para todos los cuadrados, no solo para los que el muchacho vio o los que sus antepasados encontraron. Ese es el punto fuerte del platonismo, y la razón por la que no ha desaparecido.

## 12. El platonismo hoy y el dilema de Benacerraf

En el siglo XX el platonismo tuvo defensores de primer orden. Gottlob Frege, a quien estudiaremos en el módulo 02, sostuvo que los números son objetos tan independientes de nosotros como el Mar del Norte. Kurt Gödel, en escritos de los años cuarenta y sesenta, defendió que tenemos una especie de percepción de los objetos de la teoría de conjuntos, análoga a la percepción sensible, y que los axiomas se nos imponen como verdaderos de una manera parecida a como se nos imponen los objetos físicos. La mayoría de los matemáticos que trabajan en teoría de números o en análisis hablan, como se dijo en la sección 4, como platonistas.

La objeción más influyente contra esta posición la formuló Paul Benacerraf en un artículo de 1973 titulado "Mathematical Truth". Se conoce como el **dilema de Benacerraf**, y se puede resumir así. Por un lado, queremos que la verdad matemática funcione como la verdad en general: "hay infinitos primos" es verdadera porque hay ciertos objetos, los números primos, con cierta propiedad. Eso empuja hacia el platonismo. Por otro lado, queremos que el conocimiento matemático funcione como el conocimiento en general: saber algo sobre un objeto requiere algún tipo de contacto con él. Pero los objetos abstractos del platonismo, por definición, no están en el espacio ni en el tiempo ni causan nada, así que no puede haber contacto con ellos. Las dos exigencias parecen incompatibles: la que da la mejor explicación de la verdad hace inexplicable el conocimiento, y viceversa.

Esto es, veinticuatro siglos después, el mismo problema que Platón resolvió con la reminiscencia. El alma inmortal que contempló las Formas antes de nacer es precisamente el contacto que falta. Si no aceptas esa respuesta, tienes que dar otra, y el resto del curso puede leerse como una serie de intentos: el de Aristóteles, que pone los objetos matemáticos dentro de las cosas; el de Kant, que los pone en la estructura de nuestra percepción; el de Mill, que los reduce a la experiencia; el de Frege, que los reduce a la lógica; el de Hilbert, que los convierte en signos; el de Brouwer, que los convierte en construcciones mentales; y el del estructuralismo, que deja de preguntar qué son los objetos para preguntar solo por las relaciones entre ellos.

## 13. Ejercicios

1. Con el método de Sócrates, construye un cuadrado de área 2 a partir de un cuadrado de área 1. ¿Cuál es su lado?
2. El muchacho propone primero doblar el lado. ¿Por cuánto hay que multiplicar el lado de un cuadrado para multiplicar su área por 9? ¿Y por 2? ¿Y por un número k cualquiera?
3. Reconstruye la paradoja de Menón como un argumento con dos premisas y una conclusión. ¿Cuál de las premisas ataca la escena del muchacho?
4. Usa la fórmula del cordón de zapato para calcular el área del cuadrado con vértices (0, 0), (3, 1), (2, 4) y (−1, 3). ¿Cuánto mide su lado al cuadrado?
5. Demuestra que si p² es par, entonces p es par. ¿Qué paso de la demostración de la sección 9 usa este hecho?
6. Adapta la demostración de la sección 9 para probar que √3 no es una fracción. ¿Dónde falla el mismo argumento si intentas probar que √4 no es una fracción?
7. A partir de 7/5, aplica dos veces la regla de los números laterales y diagonales, de p/q a (p + 2q)/(p + q). Comprueba que en los dos resultados p² − 2q² vale 1 o −1.
8. De las 52 respuestas del muchacho, ¿qué fracción son asentimientos? ¿Qué fracción contiene un error? Comenta si esos números refuerzan o debilitan la objeción del maestro.
9. Enuncia las tres tesis del platonismo matemático. Para cada una, propón una posición que la niegue y que veremos más adelante en el curso.
10. Explica con tus palabras el dilema de Benacerraf. ¿Qué parte del dilema resuelve la teoría de la reminiscencia, y a qué precio?

## 14. Respuestas razonadas

1. Dibuja el cuadrado de área 1 y su diagonal. El cuadrado construido sobre la diagonal tiene área 2: si lo dibujas dentro de un cuadrado de lado 2, ocupa la mitad de él, igual que en el diálogo. Su lado es la diagonal del cuadrado de lado 1, que mide √2.
2. Para multiplicar el área por 9 hay que multiplicar el lado por 3, porque el área depende del cuadrado del lado. Para multiplicarla por 2, hay que multiplicar el lado por √2, que es lo que hace la diagonal. Para multiplicarla por k, por √k. El error del muchacho consiste en tratar una relación cuadrática como si fuera lineal, un error que se sigue cometiendo con las escalas: una maqueta al doble de tamaño necesita el cuádruple de pintura.
3. Premisa 1: o sabes lo que buscas, o no lo sabes. Premisa 2: si lo sabes, no necesitas buscarlo; si no lo sabes, no puedes buscarlo ni reconocerlo. Conclusión: la búsqueda es imposible o inútil. La escena ataca la premisa 1, al mostrar un estado intermedio: el muchacho tiene opiniones verdaderas que todavía no son conocimiento. También ataca la segunda mitad de la premisa 2, porque el muchacho reconoce la solución sin haberla sabido antes.
4. La fórmula da ∣(0·1 − 3·0) + (3·4 − 2·1) + (2·3 − (−1)·4) + ((−1)·0 − 0·3)∣ / 2 = ∣0 + 10 + 10 + 0∣ / 2 = 10. El lado al cuadrado mide 10, que es 3² + 1², como corresponde a un lado que avanza 3 en horizontal y 1 en vertical.
5. Si p fuera impar, p = 2k + 1, y entonces p² = 4k² + 4k + 1, que es impar. Así que si p² es par, p no puede ser impar. La demostración de la sección 9 usa este hecho dos veces: para concluir que p es par a partir de p² = 2q², y para concluir que q es par a partir de q² = 2r².
6. Supón √3 = p/q simplificada. Entonces p² = 3q², así que 3 divide a p², y como 3 es primo, divide a p. Escribe p = 3r: 9r² = 3q², q² = 3r², y 3 divide a q, contra la suposición. Con √4 el argumento falla en el paso "4 divide a p², luego 4 divide a p", que es falso: 4 divide a 2² = 4 pero no a 2. El argumento necesita que el número sea primo, o al menos libre de cuadrados.
7. De 7/5 se pasa a (7 + 10)/(7 + 5) = 17/12, y de ahí a (17 + 24)/(17 + 12) = 41/29. Para 17/12: 289 − 288 = 1. Para 41/29: 1681 − 1682 = −1.
8. Son 35 de 52, cerca de dos tercios. Contienen un error 2 de 52, menos del 4 %. Los números refuerzan la objeción en un sentido, porque el muchacho dice muy poco por sí mismo, y la debilitan en otro, porque casi nunca se equivoca cuando asiente: sus "sí" son juicios correctos, no complacencias. Si Sócrates lo estuviera manipulando, sería de esperar que asintiera también a cosas falsas.
9. Existencia: hay objetos matemáticos. La niega el formalismo de Hilbert, en una de sus versiones, para el que las matemáticas son manipulación de signos, y el ficcionalismo contemporáneo, para el que "hay infinitos primos" es verdadero solo dentro de una ficción. Abstracción: no están en el espacio y el tiempo. La niega Mill, para quien los números son propiedades de agregados físicos. Independencia: no dependen de nosotros. La niega el intuicionismo de Brouwer, para quien los objetos matemáticos son construcciones de la mente.
10. El dilema dice que la mejor teoría de la verdad matemática, la platonista, hace inexplicable el conocimiento matemático, porque no hay contacto causal con objetos abstractos, y que las teorías que explican bien el conocimiento no explican bien la verdad. La reminiscencia resuelve el lado del conocimiento: hubo contacto, antes de nacer. El precio es aceptar que el alma existió antes que el cuerpo y contempló las Formas, una tesis que no se puede comprobar y que convierte la explicación del conocimiento en un mito.

## 15. Conexión con la investigación

La escena del Menón se sigue estudiando de maneras muy concretas. En educación matemática es el modelo clásico del aprendizaje por descubrimiento guiado, y el debate actual sobre cuánta guía necesita un estudiante, y cuándo conviene dejarlo en la perplejidad que Sócrates elogia, es en buena medida un debate sobre esta escena. En ciencias cognitivas, la línea de investigación de Stanislas Dehaene y Elizabeth Spelke sobre el "sentido numérico" y la geometría intuitiva ha encontrado intuiciones geométricas básicas en culturas sin escolarización formal, como la de los mundurukú de la Amazonia, lo que reaviva la pregunta de qué trae el muchacho consigo.

En filosofía, el dilema de Benacerraf sigue organizando el debate. Las respuestas actuales van desde el platonismo "pleno", que sostiene que todos los objetos matemáticos coherentes existen y que por eso no hace falta contacto para conocerlos, hasta el ficcionalismo de Hartry Field, que intenta mostrar que la física se puede formular sin números y que por lo tanto no hay razón para creer que existan. Y en inteligencia artificial la pregunta del Menón ha vuelto con otra forma: cuando un modelo de lenguaje resuelve un problema de geometría, ¿recuerda soluciones que vio durante su entrenamiento, o hace algo parecido a lo que hizo el muchacho? Los estudios que comparan el desempeño de estos sistemas en problemas publicados y en problemas nuevos son, en el fondo, una versión empírica de la objeción del maestro.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Platón, *Menón*, texto griego de Burnet (1903), en Scaife ATLAS](https://atlas.perseus.tufts.edu/library/urn:cts:greekLit:tlg0059.tlg024.perseus-grc2) — el diálogo completo en griego; la escena del muchacho está en 82b–86c.
- [Platón, *Meno*, traducción de Benjamin Jowett, en Project Gutenberg](https://www.gutenberg.org/ebooks/1643) — la traducción inglesa clásica del siglo XIX, útil para comparar (inglés).

**Gratuitos**

- [Horsten, "Philosophy of Mathematics", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/philosophy-mathematics/) — panorama de todas las posiciones del curso (inglés).
- [Linnebo, "Platonism in the Philosophy of Mathematics", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/platonism-mathematics/) — el platonismo contemporáneo y el dilema de Benacerraf (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — la mejor introducción general; los capítulos 2 y 3 tratan a Platón y a Aristóteles (inglés).
