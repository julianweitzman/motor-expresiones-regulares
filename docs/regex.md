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

## Usos de las expresiones regulares

El mismo patrón puede utilizarse en operaciones diferentes. La herramienta que lo ejecuta determina qué se hace con las coincidencias:

- **Validar un formato:** comprobar que toda una entrada respeta una estructura, como tres letras seguidas de cuatro dígitos.
- **Buscar:** localizar fragmentos que cumplen una regla, como códigos de producto dentro de un documento.
- **Extraer:** recuperar una coincidencia o partes de ella, como el año, el mes y el día de una fecha.
- **Reemplazar:** sustituir los fragmentos encontrados, por ejemplo, para cambiar el formato de fechas.
- **Dividir:** separar un texto usando un patrón como delimitador, por ejemplo, una coma con espacios alrededor.

El patrón reconoce la estructura; la extracción, el reemplazo y la división son operaciones que la herramienta realiza aprovechando ese reconocimiento.

Validar un formato no siempre basta para validar su significado. Una fecha puede tener dos dígitos para el día, dos para el mes y cuatro para el año y, aun así, representar un día inexistente. Una regex puede comprobar la forma y el programa puede completar la validación con reglas del calendario.

## Conceptos que componen un patrón

Cuando un patrón representa un texto literal, como `sol`, comprobar una coincidencia completa equivale a comprobar que los dos textos sean iguales. Para describir conjuntos más amplios de textos, las expresiones regulares combinan varios conceptos:

| Concepto | Qué permite expresar | Ejemplo descrito en palabras |
| --- | --- | --- |
| Literal | Un carácter concreto. | La letra `a`. |
| Concatenación | Una secuencia en un orden determinado. | Una `a` seguida de una `b`. |
| Alternancia | Una elección entre posibilidades. | La palabra `gato` o la palabra `perro`. |
| Repetición | Cuántas veces puede aparecer un elemento. | Uno o más dígitos. |
| Clase de caracteres | Un conjunto de caracteres entre los que se admite uno. | Una letra entre `a`, `b` y `c`. |
| Agrupación | Varios elementos tratados como una unidad. | Repetir la secuencia `ab` completa. |
| Captura | Conservar el fragmento reconocido por una parte del patrón. | Recuperar el año dentro de una fecha. |
| Aserción de posición | Una condición sobre el lugar donde ocurre la coincidencia. | Exigir que comience al principio del texto. |

Agrupar y capturar son ideas distintas: agrupar organiza el patrón; capturar permite recuperar parte del texto reconocido. Algunas sintaxis ofrecen grupos que hacen ambas cosas y grupos que solo organizan.

Una aserción de posición tampoco representa un carácter que haya que consumir: comprueba una condición en la posición actual.

Estas reglas pueden combinarse. Por ejemplo, «tres letras seguidas de cuatro dígitos» reúne clases de caracteres, repeticiones y concatenación. La [guía de sintaxis](regex-sintaxis.md) comienza con los patrones literales como base para aprender cómo escribir estas reglas.

## Relación con los lenguajes y los parsers

En teoría de la computación, un **lenguaje** es un conjunto de cadenas. Una expresión regular clásica describe un lenguaje regular; un autómata finito puede reconocer si una cadena pertenece a él.

Esta capacidad resulta útil en el análisis léxico: reconocer unidades como identificadores o números dentro de un código fuente. Un parser analiza cómo se relacionan esas unidades para formar estructuras mayores. Las estructuras con anidamiento arbitrario, como paréntesis dentro de paréntesis sin un límite fijo, requieren mecanismos que van más allá de las expresiones regulares clásicas.

Las variantes prácticas pueden añadir capacidades adicionales, por lo que conviene distinguir los conceptos teóricos de las funciones que ofrece un motor concreto.

## Ejecución y rendimiento

El algoritmo del motor determina cómo se evalúa el patrón y qué costes tiene. La [guía de algoritmos](algoritmos.md) explica el backtracking, los autómatas, sus variantes y sus compromisos de rendimiento.
