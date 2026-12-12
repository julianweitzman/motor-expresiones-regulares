# Introducción a las expresiones regulares

Una **expresión regular**, abreviada habitualmente como **regex**, es un patrón que describe qué textos cumplen una regla. El patrón se escribe mediante una sintaxis que el motor de expresiones regulares interpreta.

Podemos entenderla como una forma de describir un conjunto de cadenas: por ejemplo, las que contienen una palabra concreta o las que están formadas por uno o más dígitos. Sirve para buscar texto, comprobar formatos y seleccionar fragmentos que después se pueden extraer o reemplazar.

## Origen y evolución

Las expresiones regulares tienen su origen en la teoría matemática de la computación. En la década de 1950, Stephen Cole Kleene desarrolló una notación para describir conjuntos de secuencias relacionados con los autómatas finitos. Su informe [*Representation of Events in Nerve Nets and Finite Automata*](https://www.rand.org/pubs/research_memoranda/RM704.html), de 1951, estudia qué secuencias pueden reconocer estos modelos.

Un autómata finito es una máquina abstracta con un número finito de estados: lee una entrada y cambia de estado según lo que encuentra. La relación entre estos autómatas y las expresiones regulares permite conectar una descripción del texto con un procedimiento para reconocerlo.

En la década de 1960, Ken Thompson llevó las expresiones regulares a la búsqueda de texto en el editor QED y publicó su algoritmo en 1968. Después se extendieron por las herramientas de Unix; a finales de la década de 1970 formaban parte de programas como `ed`, `grep`, `sed` y `awk`. Este recorrido se describe en el [artículo de Russ Cox sobre expresiones regulares y autómatas](https://swtch.com/~rsc/regexp/regexp1.html).

Con el tiempo surgieron distintas variantes de sintaxis y capacidades. Por eso, dos herramientas pueden admitir expresiones regulares sin aceptar exactamente los mismos patrones. Algunas variantes incorporan operaciones que van más allá de las expresiones regulares de la teoría matemática.

## Patrón, texto y motor

Para empezar, basta con distinguir tres elementos:

- **Patrón:** la regla que queremos comprobar.
- **Texto:** la entrada sobre la que comprobamos esa regla.
- **Motor:** el programa que interpreta el patrón y determina si el texto coincide.

## Primer paso: patrones literales

Un patrón literal representa exactamente los caracteres escritos, en el mismo orden. Por ejemplo, el patrón `sol` describe la secuencia formada por `s`, seguida de `o` y seguida de `l`.

Por ahora usaremos únicamente letras corrientes en los ejemplos. Más adelante estudiaremos los símbolos que tienen un significado especial y cómo representar esos símbolos literalmente.

## Qué significa coincidir

Hay que distinguir dos operaciones: comprobar si **todo el texto** coincide con el patrón y buscar una coincidencia **dentro del texto**. La respuesta puede cambiar según la operación elegida.

En una coincidencia completa, el patrón debe describir todo el texto, sin que sobren caracteres. Los siguientes ejemplos muestran esta operación:

| Patrón | Texto | ¿Coincide por completo? | Motivo |
| --- | --- | --- | --- |
| `sol` | `sol` | Sí | Las letras y su orden coinciden. |
| `sol` | `sal` | No | La segunda letra es distinta. |
| `sol` | `so` | No | Falta la última letra. |
| `sol` | `soles` | No | Sobran letras al final. |
| `sol` | `el sol` | No | Sobran caracteres al principio. |

Una búsqueda dentro del texto sí podría encontrar `sol` en `el sol`: en ese caso, basta con que una parte del texto coincida con el patrón.

## Para qué sirve un patrón

Con estos patrones literales, comprobar una coincidencia completa equivale a comprobar que los dos textos sean iguales. Es un punto de partida pequeño para entender el motor.

Las expresiones regulares permiten también describir alternativas y repeticiones. Así, un solo patrón puede representar varios textos posibles. Estudiaremos esas reglas una por una después de comprender la coincidencia literal.
