---
title: "14 · Carroll y la Tortuga"
layout: default
nav_order: 2
permalink: /limites/carroll-y-la-tortuga/
parent: "04 · Los límites de la demostración"
---
# 14 · Carroll y la Tortuga: ¿qué nos obliga a aceptar una conclusión?

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 12.

**Requisitos previos:** las clases 02 (Aristóteles y el infinito potencial), 12 (el programa de Hilbert) y 13 (Boole).

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

En abril de 1895 la revista de filosofía *Mind* publicó un texto de tres páginas firmado por Lewis Carroll, el autor de *Alicia en el país de las maravillas*. Es un diálogo entre Aquiles y la Tortuga, los dos personajes de la paradoja de Zenón, y parece una broma. La Tortuga acepta las premisas de un razonamiento de Euclides, pero se niega a aceptar la conclusión hasta que Aquiles le escriba, como premisa adicional, que la conclusión se sigue de las premisas. Aquiles la escribe, y la Tortuga pide otra, y luego otra, y el regreso no termina nunca. Detrás de la broma hay una de las preguntas más profundas de la filosofía de la lógica: si toda demostración se apoya en reglas de inferencia, ¿en qué se apoyan las reglas?

Las secciones 1 a 7 presentan a Carroll, el argumento de la Tortuga, la distinción entre premisas y reglas que el argumento obliga a hacer, y la manera en que los sistemas formales de Frege y de Hilbert la respetan. Haz el ejercicio de la sección 5 antes de correr el código. La sección 8 es la lectura: el diálogo casi completo, traducido del inglés. Las secciones 9 a 12 tratan las respuestas que se han dado al problema, desde Russell hasta Wittgenstein y Quine, y lo que el diálogo enseña sobre los límites del programa de Hilbert.

## Qué aprenderás

- Situar a Lewis Carroll como lógico, además de escritor, en la Inglaterra victoriana.
- Reconstruir el regreso de la Tortuga y explicar por qué no termina.
- Distinguir entre una premisa, una afirmación condicional y una regla de inferencia.
- Explicar por qué los sistemas formales necesitan al menos una regla que no sea un axioma.
- Comprobar con tablas de verdad qué reglas de inferencia son válidas y reconocer dos falacias clásicas.
- Implementar en Python el regreso de la Tortuga y un comprobador de demostraciones que acepta solo pasos justificados por una regla.
- Relacionar el diálogo con las discusiones posteriores sobre seguir una regla y sobre la verdad por convención.

## 1. Lewis Carroll, lógico

Lewis Carroll es el seudónimo de Charles Lutwidge Dodgson (1832–1898), que fue durante casi toda su vida profesor de matemáticas en el colegio de Christ Church, en la Universidad de Oxford. Allí escribió *Alicia en el país de las maravillas* (1865) y *A través del espejo* (1871), y también una serie de libros de matemáticas y de lógica que firmaba con su nombre o con su seudónimo según el público al que iban dirigidos.

Entre sus obras de matemáticas están *Euclides y sus rivales modernos* (1879), una defensa de la geometría de Euclides frente a los manuales nuevos de su época, escrita en parte como un diálogo; *El juego de la lógica* (1886), un método para enseñar silogismos a los niños con un tablero y fichas; y *Lógica simbólica* (1896), un libro de texto en el que usaba diagramas propios, parecidos a los de Venn, y que contiene centenares de ejercicios de silogismos con premisas deliberadamente absurdas, como "ningún pato baila el vals". Dejó inacabada una segunda parte, que se encontró y publicó en 1977.

Carroll no fue un lógico innovador como Boole o Frege, y su lógica era, en lo esencial, la de los silogismos. Pero tenía un talento especial para encontrar las grietas de los razonamientos que todos dan por buenos. Sus dos artículos en *Mind*, uno de 1894 sobre una paradoja de los condicionales y el de 1895 sobre la Tortuga, se siguen leyendo y discutiendo, y el segundo es uno de los textos más citados de la filosofía de la lógica.

## 2. El argumento de la Tortuga

El diálogo empieza después de la carrera de Zenón. Aquiles ha alcanzado a la Tortuga, aunque Zenón había "demostrado" que no podía, porque antes de alcanzarla tenía que recorrer infinitas distancias. La Tortuga le propone otra carrera, que la mayoría de la gente cree poder terminar en dos o tres pasos, pero que en realidad tiene infinitos pasos, cada uno más largo que el anterior.

La carrera es un razonamiento de la primera proposición de Euclides, reducido a lo esencial:

- (A) Las cosas que son iguales a una misma cosa son iguales entre sí.
- (B) Los dos lados de este triángulo son iguales a una misma cosa.
- (Z) Los dos lados de este triángulo son iguales entre sí.

Cualquiera que acepte A y B, dice Aquiles, tiene que aceptar Z. La Tortuga responde que hay dos clases de lectores que podrían no aceptar Z. El primero no acepta A o B, aunque admite que, si A y B fueran verdaderas, Z lo sería. El segundo acepta A y B, pero no acepta la proposición hipotética "si A y B son verdaderas, Z es verdadera". La Tortuga se declara lectora de la segunda clase, y desafía a Aquiles a obligarla, lógicamente, a aceptar Z.

Aquiles le pide que acepte la hipotética, a la que llaman C:

- (C) Si A y B son verdaderas, Z es verdadera.

La Tortuga la acepta, con tal de que Aquiles la escriba en su cuaderno. Ahora tiene A, B y C. ¿Tiene que aceptar Z? Aquiles dice que sí, porque Z se sigue de A, B y C. La Tortuga observa que eso es otra hipotética:

- (D) Si A, B y C son verdaderas, Z es verdadera.

Y mientras no la acepte, no está obligada a aceptar Z. Aquiles la escribe, y la Tortuga pide la siguiente. Cuando el narrador vuelve, meses después, Aquiles sigue sentado sobre la Tortuga escribiendo en su cuaderno, que está casi lleno, y la Tortuga le anuncia que van mil una y que faltan varios millones.

## 3. Premisas y reglas

¿Dónde está el error de Aquiles? La respuesta que la mayoría de los lógicos aceptan es que Aquiles confunde dos cosas distintas: una **premisa** y una **regla de inferencia**.

Una premisa es una afirmación que se acepta como punto de partida de un razonamiento. A y B son premisas. Una afirmación condicional, como C, también puede ser una premisa: dice que, si A y B son verdaderas, Z lo es. Pero una regla de inferencia no es una afirmación, sino un permiso para pasar de unas afirmaciones a otras. La regla que se usa aquí, llamada **modus ponens**, dice: si has aceptado P y has aceptado "si P, entonces Q", puedes aceptar Q.

El regreso de la Tortuga surge porque cada vez que Aquiles intenta usar la regla, la Tortuga la convierte en una premisa más, y una premisa, por sí sola, no autoriza a sacar ninguna conclusión. Hace falta, otra vez, una regla para pasar de las premisas a la conclusión, y si esa regla se convierte también en premisa, se necesita otra. Ninguna cantidad de premisas puede reemplazar a una regla, porque las premisas son lo que se dice y la regla es lo que se hace con ello.

Hay una manera sencilla de ver la diferencia. Si en un cuaderno están escritas A, B y C, el cuaderno no contiene Z. Para que Z aparezca, alguien tiene que escribirla. Las premisas son lo que está en el cuaderno; la regla es lo que autoriza a escribir algo nuevo. Aquiles cree que, escribiendo cada vez más cosas, llegará un momento en que Z se escriba sola. Pero nunca se escribe sola.

## 4. Lo que hacen los sistemas formales

Frege, en su *Conceptografía* de 1879, ya había hecho la distinción que Aquiles no hace. Su sistema tenía axiomas, que son afirmaciones, y una regla de inferencia principal, el modus ponens, que no es un axioma. Los sistemas de Hilbert, de la clase 12, tienen la misma estructura: una lista de axiomas y unas pocas reglas, y una demostración es una sucesión de fórmulas en la que cada una es un axioma o se obtiene de las anteriores por una regla.

El diálogo de Carroll muestra por qué esto no es un detalle técnico, sino una necesidad. Un sistema formal no puede tener solo axiomas. Necesita al menos una regla, algo que diga qué se puede hacer con los axiomas, porque los axiomas solos no producen nada. Y esa regla no puede justificarse con un axioma más, porque para usar ese axioma haría falta otra vez la regla.

Esto tiene una consecuencia para el programa de Hilbert. La metamatemática debía justificar los sistemas formales con razonamientos finitarios. Pero los razonamientos finitarios también usan reglas, como el modus ponens. En algún punto hay que aceptar que ciertas reglas son correctas sin una demostración, porque cualquier demostración de que son correctas las usaría. Lo que Carroll mostró es que la lógica no puede fundarse a sí misma desde cero: siempre hay algo que se hace, y no solo algo que se dice.

## 5. Ejemplo a mano: la libreta de Aquiles

Haz este ejercicio con papel y lápiz.

1. Escribe en una hoja las premisas A y B de la sección 2 y la conclusión Z. ¿Aceptas Z? ¿Por qué?
2. Escribe la hipotética C. Ahora pregúntate: ¿qué te autoriza a escribir Z después de A, B y C? Escribe tu respuesta en una frase.
3. Si tu respuesta fue "que Z se sigue de A, B y C", escríbela como una hipotética, D. ¿Cambió algo?
4. Ahora haz lo contrario. En lugar de escribir más hipotéticas, escribe al margen de la hoja, con otro color, una regla: "si tienes P y tienes si P, entonces Q, puedes escribir Q". Usa la regla para pasar de A, B y C a Z. ¿Necesitas escribir D?
5. Por último, piensa en un niño que aprende a sumar. Le explicas que 2 + 2 = 4, y él pregunta: "¿y por qué tengo que escribir 4?". ¿Qué le responderías? ¿Le darías una premisa más o le enseñarías a hacer algo?

El ejercicio muestra que la regla del paso 4 no entra en la lista de premisas: está en otro nivel, al margen. No es algo que se afirma, sino algo que se aplica. Y la pregunta del niño tiene la misma estructura que la de la Tortuga. La respuesta, en los dos casos, no es un argumento más, sino una práctica: así es como se hace.

## 6. Ejemplo en Python sin dependencias

El programa simula la libreta de Aquiles. Cada vez que la Tortuga lo pide, añade una nueva hipotética que dice que de todas las premisas anteriores se sigue Z, y cuenta las premisas. Después hace lo que la Tortuga no permite: aplica una regla, el modus ponens, como una operación que añade conclusiones a lo que ya se sabe, en lugar de añadir premisas.

```python
# La Tortuga de Carroll: si la regla se convierte en una premisa más, hace falta otra regla
LETRAS = "ABCDEFGHIJ"

def paso_de_la_tortuga(libreta):
    """La Tortuga exige escribir, como premisa nueva, que de todas las anteriores se sigue Z."""
    nombre = LETRAS[len(libreta)]
    return libreta + [(nombre, "si " + " y ".join(n for n, _ in libreta) + " son verdaderas, Z es verdadera")]

libreta = [("A", "lo que es igual a lo mismo es igual entre sí"),
           ("B", "los dos lados de este triángulo son iguales a lo mismo")]
for paso in range(5):
    libreta = paso_de_la_tortuga(libreta)
    nombre, texto = libreta[-1]
    print(f"({nombre}) {texto}")
print("premisas en la libreta:", len(libreta), "¿ya se puede escribir Z? la Tortuga dice que todavía no")

# Con una regla (modus ponens) en lugar de una premisa, el regreso desaparece
def modus_ponens(hechos, condicionales):
    nuevos = set(hechos)
    cambio = True
    while cambio:
        cambio = False
        for antecedentes, consecuente in condicionales:
            if set(antecedentes) <= nuevos and consecuente not in nuevos:
                nuevos.add(consecuente)
                cambio = True
    return nuevos

print("con la regla:", sorted(modus_ponens({"A", "B"}, [(("A", "B"), "Z")])))
print("sin la premisa B:", sorted(modus_ponens({"A"}, [(("A", "B"), "Z")])))

# Salida:
# (C) si A y B son verdaderas, Z es verdadera
# (D) si A y B y C son verdaderas, Z es verdadera
# (E) si A y B y C y D son verdaderas, Z es verdadera
# (F) si A y B y C y D y E son verdaderas, Z es verdadera
# (G) si A y B y C y D y E y F son verdaderas, Z es verdadera
# premisas en la libreta: 7 ¿ya se puede escribir Z? la Tortuga dice que todavía no
# con la regla: ['A', 'B', 'Z']
# sin la premisa B: ['A']
```

Las cinco primeras vueltas del regreso producen las hipotéticas C a G, cada una más larga que la anterior, y la libreta tiene siete premisas sin que Z aparezca nunca. La carrera de la Tortuga es, en efecto, una carrera de infinitos pasos cada vez más largos, como la Tortuga había anunciado. En cambio, la función `modus_ponens` no añade premisas: recorre las condicionales y, cuando sus antecedentes ya se saben, añade el consecuente. Con A y B y la condicional "si A y B, entonces Z", obtiene Z en un paso. Sin la premisa B, no obtiene nada. La diferencia entre las dos partes del programa es la diferencia entre premisa y regla: la primera es un dato en la lista, la segunda es código que actúa sobre la lista.

## 7. Por qué importa para programar

La distinción entre lo que se dice y lo que se hace con ello, entre datos y procedimientos, es una de las ideas centrales de la informática, y el diálogo de Carroll es una de sus versiones más antiguas.

**Datos y código.** Un archivo de configuración, una tabla de reglas de negocio o una base de conocimientos son datos. No hacen nada por sí mismos. Para que tengan efecto, un programa tiene que leerlos y actuar según ellos. Si se intenta escribir el programa también como datos, hace falta otro programa que interprete esos datos, y en algún punto hay que tener un intérprete que no sea un dato más, sino que se ejecute. En informática, ese punto es el procesador, que ejecuta instrucciones sin que nada las interprete.

**Intérpretes y la torre de lenguajes.** Un intérprete de Python está escrito, normalmente, en C; el compilador de C está escrito en C y fue compilado por otro compilador; y en el fondo de la torre hay instrucciones de máquina que el procesador ejecuta directamente. Cada nivel convierte el anterior en datos que alguien tiene que ejecutar. La Tortuga pide que cada nivel se justifique en el siguiente; la informática detiene el regreso en el hardware.

**Motores de reglas.** Los sistemas expertos y los motores de inferencia, como los de Prolog o los que se usan en bases de datos deductivas, tienen exactamente la estructura de la sección 6: una base de hechos y de reglas condicionales, que son datos, y un motor de inferencia, que es el procedimiento que aplica el modus ponens a esos datos. El motor no está en la base, y no podría estarlo.

**Aplicación de funciones.** Según la correspondencia de Curry y Howard, de la clase 11, una demostración de "si P, entonces Q" es una función de P en Q, y el modus ponens es la aplicación de esa función a un argumento. La aplicación no es una función más: es la operación básica del lenguaje, la que hace que las funciones hagan algo. Un lenguaje que solo tuviera funciones, sin la operación de aplicarlas, no podría calcular nada.

## 8. Lectura: Carroll, Lo que la Tortuga le dijo a Aquiles

**Contexto.** El diálogo apareció en el número de abril de 1895 de *Mind*, la revista de filosofía más importante de Gran Bretaña, en la sección de notas. Carroll juega con la paradoja de Zenón, en la que Aquiles no puede alcanzar a la Tortuga porque tiene que recorrer infinitas distancias, y con varios anacronismos: Aquiles es un guerrero griego que conoce a Euclides siglos antes de que Euclides escriba. "La primera proposición de Euclides" es la construcción de un triángulo equilátero sobre un segmento dado, cuya demostración usa el axioma A. El diálogo termina con dos juegos de palabras intraducibles, que se omiten. La traducción cubre casi todo el texto; los corchetes con tres puntos marcan los cortes.

> Aquiles había alcanzado a la Tortuga y se había sentado cómodamente sobre su caparazón.
>
> —¿Así que has llegado al final de nuestra pista de carreras? —dijo la Tortuga—. ¿Aunque consista en una serie infinita de distancias? Creí que algún sabihondo había demostrado que no se podía hacer.
>
> —Se puede hacer —dijo Aquiles—. ¡Se ha hecho! Se resuelve andando. Verás, las distancias iban disminuyendo constantemente, y así…
>
> —Pero ¿y si hubieran ido aumentando constantemente? —interrumpió la Tortuga—. ¿Qué pasaría entonces? […] Bueno, ¿te gustaría oír hablar de una pista de carreras que la mayoría de la gente cree poder recorrer hasta el final en dos o tres pasos, mientras que en realidad consiste en un número infinito de distancias, cada una más larga que la anterior? […] Esa hermosa primera proposición de Euclides —murmuró soñadora la Tortuga—. ¿Admiras a Euclides? […] Bueno, tomemos un pedacito del argumento de esa primera proposición: solo dos pasos, y la conclusión que se saca de ellos. Ten la amabilidad de anotarlos en tu cuaderno. Y para referirnos a ellos cómodamente, llamémoslos A, B y Z:
>
> (A) Las cosas que son iguales a una misma cosa son iguales entre sí.
>
> (B) Los dos lados de este triángulo son cosas que son iguales a una misma cosa.
>
> (Z) Los dos lados de este triángulo son iguales entre sí.
>
> Los lectores de Euclides concederán, supongo, que Z se sigue lógicamente de A y B, de modo que cualquiera que acepte A y B como verdaderas tiene que aceptar Z como verdadera.
>
> —¡Sin duda! […]
>
> —Y si algún lector no hubiera aceptado todavía A y B como verdaderas, podría aceptar sin embargo la secuencia como válida, supongo.
>
> —Sin duda podría existir un lector así. Podría decir: "Acepto como verdadera la proposición hipotética de que, si A y B son verdaderas, Z tiene que ser verdadera; pero no acepto A y B como verdaderas". Un lector así haría bien en abandonar a Euclides y dedicarse al fútbol.
>
> —¿Y no podría haber también algún lector que dijera: "Acepto A y B como verdaderas, pero no acepto la hipotética"?
>
> —Ciertamente podría. Ese también haría mejor en dedicarse al fútbol.
>
> —Y ninguno de estos lectores —continuó la Tortuga— está todavía bajo ninguna necesidad lógica de aceptar Z como verdadera.
>
> —Así es —asintió Aquiles.
>
> —Bueno, pues quiero que me consideres a mí un lector de la segunda clase, y que me obligues, lógicamente, a aceptar Z como verdadera. […]
>
> —¿Tengo que obligarte a aceptar Z? —dijo Aquiles pensativo—. Y tu posición actual es que aceptas A y B, pero no aceptas la hipotética…
>
> —Llamémosla C —dijo la Tortuga.
>
> —… pero no aceptas (C): si A y B son verdaderas, Z tiene que ser verdadera.
>
> —Esa es mi posición actual —dijo la Tortuga.
>
> —Entonces tengo que pedirte que aceptes C.
>
> —Lo haré —dijo la Tortuga— en cuanto la hayas anotado en ese cuaderno tuyo. […] Ahora escribe lo que te dicto: […]
>
> (C) Si A y B son verdaderas, Z tiene que ser verdadera.
>
> (Z) Los dos lados de este triángulo son iguales entre sí.
>
> —Deberías llamarla D, no Z —dijo Aquiles—. Viene a continuación de las otras tres. Si aceptas A, B y C, tienes que aceptar Z.
>
> —¿Y por qué tengo que hacerlo?
>
> —Porque se sigue lógicamente de ellas. Si A, B y C son verdaderas, Z tiene que ser verdadera. Eso no lo discutes, me imagino.
>
> —Si A, B y C son verdaderas, Z tiene que ser verdadera —repitió pensativa la Tortuga—. Eso es otra hipotética, ¿no? Y si yo no viera su verdad, podría aceptar A, B y C y seguir sin aceptar Z, ¿no es así?
>
> —Podrías —admitió el cándido héroe—, aunque semejante torpeza sería ciertamente fenomenal. Con todo, el caso es posible. Así que tengo que pedirte que concedas una hipotética más.
>
> —Muy bien. Estoy dispuesta a concederla en cuanto la hayas escrito. La llamaremos (D): si A, B y C son verdaderas, Z tiene que ser verdadera. ¿La has anotado en tu cuaderno?
>
> —¡Sí! —exclamó Aquiles con alegría, mientras guardaba el lápiz en su funda—. ¡Y por fin hemos llegado al final de esta pista ideal! Ahora que aceptas A, B, C y D, por supuesto aceptas Z.
>
> —¿La acepto? —dijo la Tortuga con inocencia—. Dejémoslo bien claro. Acepto A, B, C y D. ¿Y si me siguiera negando a aceptar Z?
>
> —¡Entonces la Lógica te agarraría por el cuello y te obligaría a hacerlo! —respondió Aquiles triunfante—. La Lógica te diría: "No tienes escapatoria. Ahora que has aceptado A, B, C y D, tienes que aceptar Z". Así que no tienes elección, ¿ves?
>
> —Todo lo que la Lógica tenga la bondad de decirme merece ser anotado —dijo la Tortuga—. Así que escríbelo en tu cuaderno, por favor. Lo llamaremos (E): si A, B, C y D son verdaderas, Z tiene que ser verdadera. Mientras no haya concedido eso, por supuesto, no tengo que conceder Z. Así que es un paso bastante necesario, ¿ves?
>
> —Ya veo —dijo Aquiles, y había un toque de tristeza en su tono.
>
> Aquí el narrador, que tenía asuntos urgentes en el banco, tuvo que dejar a la feliz pareja, y no volvió a pasar por el lugar hasta algunos meses después. Cuando lo hizo, Aquiles seguía sentado sobre el caparazón de la sufrida Tortuga, y escribía en su cuaderno, que parecía estar casi lleno. La Tortuga decía:
>
> —¿Has anotado el último paso? Si no he perdido la cuenta, van mil uno. Faltan todavía varios millones. […]
>
> — Lewis Carroll, "What the Tortoise said to Achilles", *Mind* 4, n.º 14 (abril de 1895), pp. 278–280 (traducción propia desde el inglés)

**Preguntas guía.**

1. ¿Qué relación hay entre la carrera de la Tortuga y la de la paradoja de Zenón? ¿En qué se diferencian?
2. La Tortuga distingue dos clases de lectores que no aceptan Z. ¿Cuál es la diferencia entre ellos? ¿Por qué es la segunda clase la que interesa?
3. Aquiles dice que la Lógica agarraría a la Tortuga por el cuello. ¿Qué responde la Tortuga, y por qué es una respuesta tan eficaz?
4. ¿Dónde está, según tú, el error de Aquiles? ¿Hay algún error en la Tortuga?
5. El diálogo no dice cuál es la solución. ¿Crees que Carroll tenía una? ¿Qué te hace pensarlo?

**Comentario.** El comienzo del diálogo es una pista que conviene no pasar por alto. Aquiles responde a la paradoja de Zenón con "se resuelve andando", "solvitur ambulando" en el original: la prueba de que se puede llegar es que he llegado. Y la Tortuga le propone una carrera en la que andar no basta, porque las distancias, en lugar de disminuir, aumentan. En la paradoja de Zenón, la serie infinita de distancias tiene una suma finita, y por eso Aquiles llega, como la clase 02 discutió. En la carrera de la Tortuga, cada hipotética es más larga que la anterior, y no hay suma finita. Carroll sugiere así, desde el principio, que esta vez el infinito no se puede atravesar, y que la solución no será encontrar el final de la serie, sino salir de ella.

La distinción entre las dos clases de lectores es el centro lógico del texto. El primer lector duda de las premisas; el segundo acepta las premisas y duda del paso que lleva de ellas a la conclusión. Contra el primero, Aquiles puede argumentar, dando razones a favor de A y de B. Contra el segundo, cualquier argumento que dé será un conjunto de premisas más, y el segundo lector podrá aceptarlas todas sin dar el paso. La Tortuga ha encontrado la posición desde la que ningún argumento puede alcanzarla: la de quien acepta todo lo que se le dice, pero no hace nada con ello.

La respuesta de la Tortuga a la amenaza de la Lógica es lo más ingenioso del diálogo. Aquiles intenta, por fin, pasar de las premisas a la acción: la Lógica te obligará. Pero lo dice con palabras, y la Tortuga trata esas palabras como lo ha tratado todo: como otra premisa para el cuaderno. "Todo lo que la Lógica tenga la bondad de decirme merece ser anotado." Mientras la lógica hable, la Tortuga la escuchará y la anotará. Lo único que no puede anotarse es el acto de inferir, y ese acto es justamente lo que la Tortuga no realiza.

Carroll no da la solución, y los lectores no se han puesto de acuerdo sobre si la tenía. Lo que el diálogo deja claro es que hay algo en el razonamiento que no se reduce a premisas: la disposición a pasar de unas a otras. Esa disposición puede describirse con una regla, pero la regla descrita es otra vez un enunciado, y el enunciado no se aplica solo. Es la misma lección de la sección 6, contada con un humor que hace que se recuerde.

## 9. Russell y el "por lo tanto"

Uno de los primeros en tomar en serio el diálogo fue Bertrand Russell, que lo cita en sus *Principios de las matemáticas* de 1903. Russell distinguió allí, en paráfrasis, entre la implicación, que es una relación entre proposiciones que se puede afirmar o negar como cualquier otra, y la inferencia, que es el acto de afirmar la conclusión porque se han afirmado las premisas. Y señaló que el diálogo de Carroll muestra que la inferencia no puede reducirse a la implicación: el "por lo tanto" no es lo mismo que el "si…, entonces".

Esta distinción se hizo canónica en la lógica del siglo XX. En los sistemas formales se escriben las implicaciones con un símbolo, como una flecha, que forma parte de las fórmulas; y las inferencias se representan con reglas, que no son fórmulas del sistema sino instrucciones sobre cómo pasar de unas fórmulas a otras. Gerhard Gentzen, el de la clase 12, construyó en 1935 sistemas, llamados de deducción natural y de secuentes, en los que las reglas son el centro y los axiomas casi desaparecen. En ellos cada conectiva lógica se define por sus reglas de introducción y de eliminación, y el modus ponens es la regla de eliminación de la implicación.

## 10. Seguir una regla

El diálogo de Carroll anticipa un problema que Ludwig Wittgenstein planteó con fuerza en sus *Investigaciones filosóficas*, publicadas en 1953, después de su muerte. Wittgenstein no cita a Carroll en ese pasaje, pero el problema tiene la misma forma. Supongamos que alguien ha aprendido a continuar la serie 2, 4, 6, 8, y la continúa correctamente hasta 1000, y después escribe 1004, 1008, 1012. Cuando le decimos que se ha equivocado, responde que creía que la regla era "sumar dos hasta mil, y cuatro a partir de ahí". Todos los ejemplos que le dimos son compatibles con su interpretación. ¿Qué hace que la regla "sumar dos" signifique sumar dos siempre?

Si respondemos con otra regla, como "sumar dos en cada paso, sin excepción", esa regla también tiene que interpretarse, y la persona podría interpretarla de otra manera. Como en el diálogo, cada explicación es una premisa más, y ninguna fija por sí sola cómo hay que seguirla. La respuesta de Wittgenstein, en paráfrasis, es que seguir una regla no es interpretarla, sino una práctica, una costumbre, algo que se aprende a hacer en una comunidad. En algún punto, las justificaciones se acaban y solo queda decir: así es como lo hacemos. Esta es la respuesta que el ejercicio de la sección 5 sugería para el niño que pregunta por qué tiene que escribir 4.

## 11. La verdad por convención

En 1936, Willard Van Orman Quine usó un argumento de la misma forma contra una tesis muy difundida entre los positivistas lógicos, como Rudolf Carnap: que las verdades de la lógica son verdaderas por convención, porque las aceptamos como reglas del lenguaje. Quine observó, en paráfrasis, que las convenciones generales, como "toda fórmula de tal forma es verdadera", son infinitas en sus aplicaciones, y para aplicarlas a cada caso particular hace falta razonar: "esta fórmula tiene tal forma; toda fórmula de tal forma es verdadera; por lo tanto, esta fórmula es verdadera". Ese razonamiento usa la lógica, y por eso la lógica no puede derivarse de las convenciones: hace falta lógica para aplicar cualquier convención. Es la Tortuga otra vez, con otro vestuario.

El argumento de Quine tiene una consecuencia para el formalismo, de la clase 12. Si las matemáticas fueran solo un juego de símbolos con reglas convencionales, haría falta, para jugar el juego, saber aplicar las reglas, y eso no es una regla más del juego. Hilbert lo aceptaba: la metamatemática usa un razonamiento finitario que no se justifica por convención, sino que se considera evidente. Lo que Carroll, Wittgenstein y Quine muestran es que esa evidencia es inevitable. Ninguna teoría de la lógica puede justificar todas las reglas que usa, porque para justificar una regla hay que usar reglas.

## 12. ¿Validez o justificación?

Queda una pregunta que el diálogo no responde. Aunque no podamos justificar el modus ponens con premisas, ¿no podemos al menos comprobar que es una buena regla? En cierto sentido, sí. Una regla es **válida** si nunca lleva de premisas verdaderas a una conclusión falsa, y eso se puede comprobar con una tabla de verdad, como en la clase 13. El programa siguiente comprueba cuatro reglas: el modus ponens, el modus tollens, que va de "no Q" y "si P, entonces Q" a "no P", y dos falacias clásicas, la de afirmar el consecuente y la de negar el antecedente. Después implementa un comprobador de demostraciones que acepta un paso solo si está justificado por una regla, y lo prueba con el modus ponens y con una regla que permite afirmar el consecuente.

```python
# ¿Qué reglas merecen ser reglas? Las que nunca llevan de premisas verdaderas a una conclusión falsa
from itertools import product

def si(a, b):
    return (not a) or b

reglas = {   # cada regla: (premisas, conclusión) como funciones de los valores de p y q
    "modus ponens: p, si p entonces q / q": ([lambda p, q: p, lambda p, q: si(p, q)], lambda p, q: q),
    "modus tollens: no q, si p entonces q / no p": ([lambda p, q: not q, lambda p, q: si(p, q)], lambda p, q: not p),
    "afirmar el consecuente: q, si p entonces q / p": ([lambda p, q: q, lambda p, q: si(p, q)], lambda p, q: p),
    "negar el antecedente: no p, si p entonces q / no q": ([lambda p, q: not p, lambda p, q: si(p, q)], lambda p, q: not q),
}
for nombre, (premisas, conclusion) in reglas.items():
    malas = [(p, q) for p, q in product([False, True], repeat=2)
             if all(f(p, q) for f in premisas) and not conclusion(p, q)]
    print(f"{nombre}: {'válida' if not malas else 'inválida, contraejemplo p, q = ' + str(malas[0])}")

# Un comprobador de demostraciones que solo acepta pasos hechos con una regla dada
def comprobar(demostracion, premisas, condicionales, regla):
    sabido = set(premisas)
    for linea in demostracion:
        if not regla(linea, sabido, condicionales):
            return f"el paso '{linea}' no está justificado"
        sabido.add(linea)
    return "demostración aceptada"

def ponens(linea, sabido, condicionales):
    return any(c == linea and a in sabido for a, c in condicionales)

def consecuente(linea, sabido, condicionales):
    return ponens(linea, sabido, condicionales) or any(a == linea and c in sabido for a, c in condicionales)

condicionales = [("llueve", "la calle está mojada")]
print(comprobar(["llueve"], ["la calle está mojada"], condicionales, ponens))
print(comprobar(["llueve"], ["la calle está mojada"], condicionales, consecuente))

# Salida:
# modus ponens: p, si p entonces q / q: válida
# modus tollens: no q, si p entonces q / no p: válida
# afirmar el consecuente: q, si p entonces q / p: inválida, contraejemplo p, q = (False, True)
# negar el antecedente: no p, si p entonces q / no q: inválida, contraejemplo p, q = (False, True)
# el paso 'llueve' no está justificado
# demostración aceptada
```

El modus ponens y el modus tollens son válidos: en ninguna fila de la tabla las premisas son verdaderas y la conclusión falsa. Las dos falacias tienen el mismo contraejemplo, P falsa y Q verdadera: puede ser que la calle esté mojada sin que llueva, porque alguien la regó. El comprobador muestra la consecuencia práctica. Con el modus ponens, de "la calle está mojada" y "si llueve, la calle está mojada" no se puede concluir "llueve", y el comprobador rechaza el paso. Con la regla de afirmar el consecuente, el comprobador acepta la demostración, aunque la conclusión no se siga.

Pero hay que ver lo que la comprobación de validez hace y lo que no. Para comprobar que el modus ponens es válido, el programa razona así: "en esta fila, las premisas son verdaderas y la conclusión es verdadera; en las demás, alguna premisa es falsa; luego la regla es válida". Ese razonamiento usa reglas, entre ellas, de una forma u otra, el propio modus ponens. La comprobación no justifica la regla desde fuera de la lógica; muestra que la regla es coherente con lo que significan "si…, entonces" y "verdadero", según la tabla. Michael Dummett estudió este tipo de justificación en "La justificación de la deducción" (1973), y hoy suele llamarse "circular de regla": no es un círculo vicioso, porque no supone la conclusión como premisa, pero tampoco es una justificación que pueda convencer a la Tortuga. Para la Tortuga, el resultado del programa sería, una vez más, algo que merece ser anotado.

## 13. Ejercicios

1. Explica con tus palabras la diferencia entre una premisa y una regla de inferencia, con un ejemplo distinto del de Euclides.
2. Escribe las hipotéticas F y G del regreso de la Tortuga. ¿Cuántas premisas hay en la libreta cuando se escribe G?
3. ¿Por qué no se puede detener el regreso añadiendo una premisa general, como "para cualquier P y Q, si se acepta P y se acepta si P, entonces Q, hay que aceptar Q"?
4. Comprueba con una tabla de verdad que el modus tollens es válido.
5. Da un ejemplo de la vida diaria de la falacia de afirmar el consecuente, y explica por qué es una falacia.
6. ¿Qué tiene en común el diálogo de Carroll con la paradoja de Zenón? ¿En qué se diferencian las dos series infinitas?
7. Explica la distinción de Russell entre implicación e inferencia.
8. En el comprobador de la sección 12, ¿qué pasaría si se añadiera una regla que permitiera concluir cualquier cosa a partir de cualquier cosa? Escribe la función.
9. Explica el argumento de Quine contra la verdad por convención y su relación con el diálogo.
10. Un programa contiene una tabla con reglas de negocio y un motor que las aplica. ¿Qué parte corresponde a las premisas de Aquiles y qué parte a la regla? ¿Podría el motor estar en la tabla?

## 14. Respuestas razonadas

1. Una premisa es una afirmación que se acepta, como "si hace frío, me pongo abrigo" o "hace frío". Una regla es un permiso para pasar de afirmaciones a otras, como "de P y de si P, entonces Q, se puede pasar a Q". La premisa está en la lista de lo aceptado; la regla dice qué se puede añadir a esa lista.
2. F: si A, B, C, D y E son verdaderas, Z es verdadera. G: si A, B, C, D, E y F son verdaderas, Z es verdadera. Cuando se escribe G, la libreta tiene siete premisas: A, B, C, D, E, F y G.
3. Porque esa premisa general es también una premisa. Para aplicarla al caso de A, B y C hay que razonar: "esta es una situación en que se acepta P y si P, entonces Q; la premisa general dice que en esa situación hay que aceptar Q; luego hay que aceptar Z". Ese razonamiento usa otra vez el modus ponens, y la Tortuga puede pedir que se escriba como premisa.
4. Las premisas son "no Q" y "si P, entonces Q", y la conclusión es "no P". En las cuatro filas: si P y Q son verdaderas, "no Q" es falsa; si P es verdadera y Q falsa, "si P, entonces Q" es falsa; si P es falsa y Q verdadera, "no Q" es falsa; si las dos son falsas, las premisas son verdaderas y "no P" también. No hay fila con premisas verdaderas y conclusión falsa.
5. "Si alguien tiene gripe, tiene fiebre; Juan tiene fiebre; luego Juan tiene gripe." Es una falacia porque la fiebre puede tener otras causas, y la condicional no dice que solo la gripe la produzca.
6. Las dos son series infinitas de pasos que Aquiles debe recorrer. En la de Zenón las distancias disminuyen y su suma es finita, así que Aquiles llega. En la de la Tortuga cada paso es más largo que el anterior, porque cada hipotética contiene a todas las anteriores, y no hay manera de llegar al final recorriéndolos. La solución no es completar la serie, sino no entrar en ella.
7. La implicación es una relación entre proposiciones que se puede expresar en una proposición, como "si P, entonces Q", y afirmar o negar. La inferencia es el acto de afirmar Q porque se han afirmado P y "si P, entonces Q". La implicación puede ser una premisa; la inferencia no, porque es lo que se hace con las premisas.
8. Por ejemplo, `def todo_vale(linea, sabido, condicionales): return True`. Con esa regla, el comprobador aceptaría cualquier demostración, incluida una que concluyera algo falso, y el sistema dejaría de distinguir entre lo que se sigue y lo que no. Es una regla que convierte el sistema en inconsistente.
9. Quine argumentó que, si las verdades lógicas fueran verdaderas por convenciones generales, para aplicar esas convenciones a cada caso haría falta razonar lógicamente, y por eso la lógica no puede derivarse de las convenciones. Es el mismo regreso del diálogo: toda regla que se enuncia necesita, para aplicarse, de una inferencia que no es la regla enunciada.
10. La tabla de reglas corresponde a las premisas de Aquiles, incluidas las hipotéticas: son datos que dicen qué se sigue de qué. El motor que las aplica corresponde a la regla de inferencia. El motor no podría estar en la tabla, porque si estuviera, haría falta otro motor que leyera la tabla y lo ejecutara.

## 15. Conexión con la investigación

El problema de la Tortuga sigue siendo un tema activo de la filosofía de la lógica, sobre todo en la discusión sobre la **justificación de la deducción**: si y cómo se pueden justificar las reglas lógicas básicas sin circularidad. Una línea de trabajo, iniciada por Dummett y desarrollada por Dag Prawitz y otros, sostiene que las reglas de introducción de cada conectiva fijan su significado, y que las reglas de eliminación se justifican por estar en armonía con ellas. Esta idea, llamada **semántica de la teoría de la demostración**, es una forma de responder a la Tortuga desde dentro de la práctica de inferir.

Otra línea relaciona el diálogo con la **epistemología de la lógica**: si conocemos las reglas lógicas, ¿cómo las conocemos? Algunos autores sostienen que estamos justificados en usar el modus ponens sin una justificación previa, por el simple hecho de que usarlo forma parte de lo que significa entender "si…, entonces". En informática, la pregunta tiene una versión práctica: los asistentes de demostración tienen un núcleo pequeño que se acepta sin verificar, y la confianza en todo el sistema depende de ese núcleo. Reducirlo al mínimo y verificarlo con otros medios es un objetivo de la investigación en verificación, como en el proyecto CakeML, un compilador verificado que se usa para construir núcleos de demostradores verificados.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Carroll, "What the Tortoise said to Achilles", *Mind* (1895), en el Fair Use Repository](https://fair-use.org/mind/1895/04/what-the-tortoise-said-to-achilles) — el diálogo completo (inglés).

**Gratuitos**

- [Lewis Carroll, *Symbolic Logic*, parte I (1896), en el Proyecto Gutenberg](https://www.gutenberg.org/ebooks/28696) — el manual de lógica de Carroll, con sus diagramas y sus silogismos absurdos (inglés).
- [Shapiro y Kouri Kissel, "Classical Logic", *Stanford Encyclopedia of Philosophy*](https://plato.stanford.edu/entries/logic-classical/) — exposición de la lógica clásica, con la distinción entre sistemas de axiomas y de reglas (inglés).

**Libro comercial opcional**

- [Shapiro, *Thinking about Mathematics: The Philosophy of Mathematics*](https://openlibrary.org/books/OL49375796M) — el capítulo sobre el formalismo discute qué se necesita para seguir las reglas de un sistema formal (inglés).
