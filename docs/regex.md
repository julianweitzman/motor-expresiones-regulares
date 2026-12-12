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

El patrón describe qué se admite; el algoritmo del motor determina cómo se comprueba. Dos motores pueden aceptar una misma expresión y tener costes muy diferentes.

### Backtracking: explorar decisiones y retroceder

Un motor de backtracking explora una posibilidad y, si no puede completar la coincidencia, vuelve a una decisión anterior para probar otra. Las decisiones pueden surgir de alternativas o de cantidades de repetición.

Este recorrido es una búsqueda en profundidad. Puede implementarse mediante llamadas recursivas o una pila explícita de decisiones pendientes; no requiere necesariamente recursión del lenguaje. Guardar esas decisiones permite conservar prioridades y asociar capturas a cada recorrido.

Por ejemplo, al comprobar `a*a` sobre `aaa`, un recorrido codicioso puede asignar inicialmente las tres letras a `a*`. Como falta una letra para la `a` final, retrocede y deja que `a*` reconozca solo dos; la última letra completa el patrón.

Este enfoque permite implementar muchas construcciones, pero ciertos patrones producen una cantidad enorme de caminos. Con coincidencia completa, `(a+)+` ante muchas letras `a` seguidas de `!` puede obligar a un motor sin optimizaciones suficientes a explorar muchas particiones antes de rechazar la entrada. Para este patrón fijo, el coste de un backtracking ingenuo puede crecer exponencialmente con la longitud del texto.

Cambiar un cuantificador de codicioso a perezoso cambia el orden de exploración, pero no garantiza eliminar el problema. La combinación de un patrón costoso y una entrada controlada externamente puede causar una denegación de servicio por expresiones regulares, conocida como ReDoS.

### Autómatas: mantener estados posibles

Un motor basado en autómatas transforma el patrón en una máquina de estados. Una simulación del autómata no determinista de Thompson mantiene el conjunto de estados que podrían estar activos después de leer cada parte del texto, en lugar de volver a explorar por separado todos los caminos equivalentes.

Para el reconocimiento clásico mediante esta simulación, si `n` es la longitud del texto y `m` el número de estados del autómata compilado, una cota habitual es O(n·m) de tiempo y O(m) de memoria de trabajo. La compilación y el almacenamiento del autómata se consideran por separado. El número de estados depende del patrón y de cómo se expanden construcciones como las repeticiones acotadas.

Por ejemplo, en `a*b`, al inicio se puede intentar leer otra `a` o pasar a reconocer la `b`. Tras leer cada `a`, ambas posibilidades siguen disponibles. Una simulación de Thompson actualiza un conjunto de estados activos; no crea un hilo del sistema operativo por posibilidad. Antes y después del consumo de caracteres debe considerar también las transiciones que no consumen entrada, llamadas transiciones épsilon.

Para decidir únicamente si existe coincidencia, llegar al mismo estado con la misma posición de entrada no requiere conservar todos los caminos anteriores: se puede conservar una sola posibilidad equivalente. Las capturas y las prioridades de selección requieren tratamiento adicional, porque dos caminos que reconocen el mismo texto pueden producir capturas diferentes.

Un autómata determinista, una vez construido y con transiciones de coste constante, puede reconocer el texto en O(n). Sin embargo, construirlo puede requerir un número de estados exponencial respecto al autómata no determinista. Obtener capturas, aplicar Unicode o realizar búsquedas con otras estrategias puede añadir costes que deben analizarse específicamente.

Por eso, decir que «las regex son O(n)» sin identificar el algoritmo, el patrón y la operación es insuficiente. Las retroreferencias generales tampoco encajan directamente en un autómata finito; algunos motores las omiten para ofrecer garantías de rendimiento.

### DFA y construcción bajo demanda

Un autómata finito determinista o DFA representa cada conjunto relevante de estados del autómata no determinista como un solo estado compuesto. La ejecución mantiene un único estado de ese DFA y consulta su transición para cada carácter. Tras terminar la entrada, comprueba si el estado permite aceptar.

La construcción por subconjuntos explica tanto su rapidez como su posible coste: un autómata con `m` estados tiene hasta 2^m subconjuntos. No siempre aparecen todos, pero materializarlos por adelantado puede ser demasiado costoso.

Un DFA perezoso construye y guarda solo los estados y transiciones que necesita durante la ejecución. Si se vuelve a necesitar una transición ya calculada, la reutiliza. Esto reduce el trabajo inicial, aunque sigue necesitando controlar el tamaño de la caché; descartarla o cambiar de algoritmo introduce costes adicionales. Aquí «perezoso» describe la construcción del autómata, no los cuantificadores perezosos.

### Por qué se combinan algoritmos

Los motores prácticos pueden elegir distintos caminos según la consulta: comprobar existencia, localizar los extremos de una coincidencia u obtener capturas. Un DFA puede resultar útil para localizar una coincidencia y otra ejecución puede recuperar sus grupos. Las optimizaciones también pueden buscar primero un literal obligatorio para descartar posiciones que nunca coincidirán.

Una máquina virtual de regex es una forma de representar y ejecutar instrucciones, no una garantía de complejidad: sus instrucciones pueden recorrerse con backtracking o manteniendo conjuntos de estados. Del mismo modo, compilar a código máquina mediante JIT puede reducir costes de ejecución sin eliminar por sí solo la explosión de caminos del algoritmo elegido.

La comparación de backtracking y Thompson se desarrolla en [el primer artículo de Russ Cox](https://swtch.com/~rsc/regexp/regexp1.html); su [descripción de un motor de producción](https://swtch.com/~rsc/regexp/regexp3.html) muestra cómo combinar estrategias, cachés y optimizaciones.

### Límites prácticos

Una regex es apropiada para reconocer estructuras textuales que se puedan describir con claridad, pero una expresión muy larga no sustituye automáticamente a un parser. Para estructuras anidadas, reglas semánticas o transformaciones complejas suele convenir combinar reconocimiento léxico con código específico.

Al evaluar rendimiento deben considerarse tanto entradas válidas como entradas que casi coinciden y fallan al final. También importa reutilizar el patrón compilado cuando la interfaz lo permita, en lugar de volver a compilarlo en cada uso. En motores de backtracking pueden existir límites o tiempos máximos de ejecución; son controles adicionales, no una prueba de que cualquier patrón sea eficiente.
