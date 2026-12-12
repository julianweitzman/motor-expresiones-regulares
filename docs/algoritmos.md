# Algoritmos de un motor de expresiones regulares

Una expresión regular describe qué textos admite. El algoritmo determina cómo comprobarlo. Un mismo patrón puede ejecutarse explorando caminos, simulando conjuntos de estados o consultando transiciones precalculadas. Estas estrategias tienen costes y capacidades diferentes.

## Qué costes estamos comparando

Hay dos etapas principales:

1. **Compilación:** analizar el patrón y construir su representación ejecutable. Compilar no significa necesariamente generar código máquina: puede producir un árbol, instrucciones o un autómata.
2. **Ejecución:** utilizar esa representación para comprobar un texto, localizar coincidencias u obtener capturas.

En los análisis siguientes, `n` representa la longitud del texto en las unidades que procesa el motor y `m` el número de estados o instrucciones de su representación compilada. El tamaño del patrón escrito y `m` están relacionados, pero no siempre son proporcionales: expandir una repetición como `a{100000}` puede crear muchos estados a partir de pocos caracteres de sintaxis.

Las cotas básicas se refieren a reconocer una coincidencia completa del núcleo regular, sin retroreferencias generales. Capturas, búsquedas repetidas, reglas Unicode y extensiones pueden requerir otro análisis. Tampoco es lo mismo decir «lineal en el texto para un patrón fijo» que «lineal en el tamaño combinado de texto y patrón».

## Backtracking: recorrer caminos y retroceder

### Cómo funciona

El motor sigue una posibilidad hasta que acepta o fracasa. Ante una alternativa o una repetición, guarda las decisiones que todavía podría probar. Si el camino actual falla, restaura una decisión anterior y continúa por otra posibilidad. Es una búsqueda en profundidad.

Se puede implementar mediante recursión o con una pila explícita que guarde posiciones del programa, posiciones del texto y la información necesaria para restaurar capturas. Recursión y backtracking no son sinónimos: la estrategia puede mantenerse aunque cambie la estructura utilizada para implementarla.

Por ejemplo, con `a*a` sobre `aaa`:

1. Una ejecución codiciosa asigna inicialmente las tres letras a `a*`.
2. La `a` final del patrón no encuentra texto y falla.
3. El motor retrocede una repetición de `a*`.
4. Ahora `a*` reconoce `aa` y la `a` final reconoce la tercera letra.

Las alternativas también generan decisiones. Con `(ab|a)b` sobre `ab`, puede probar primero `ab` dentro del grupo. Al faltar la `b` final, vuelve al grupo, elige `a` y completa la coincidencia.

### Por qué puede ser costoso

El problema no es retroceder una vez, sino volver a explorar cantidades enormes de caminos equivalentes. En `(a+)+`, las letras `aaaa` se pueden repartir entre repeticiones como `aaaa`, `aaa+a`, `aa+aa`, `a+aaa`, etc. Si una coincidencia completa falla por un `!` final, un algoritmo ingenuo puede probar muchas particiones antes de rechazarla.

Para un patrón fijo de este tipo, el tiempo puede crecer exponencialmente con `n`. Las optimizaciones de un motor concreto pueden evitar determinados casos; el ejemplo describe la vulnerabilidad del recorrido ingenuo, no un benchmark universal de todas las bibliotecas.

Cambiar de codicioso a perezoso cambia el orden de los caminos, pero no garantiza reducir su cantidad. Un tiempo máximo limita cuánto se espera; no convierte el algoritmo en uno de complejidad lineal. Un patrón costoso frente a entradas externas puede causar ReDoS, una denegación de servicio por consumo de recursos en regex.

### Cuándo resulta útil y dónde se utiliza

El recorrido conserva una historia concreta de decisiones, lo que facilita manejar capturas y extensiones como las retroreferencias. Puede ser rápido cuando encuentra pronto la respuesta y tiene optimizaciones eficaces. Su memoria depende de las decisiones guardadas y no debe suponerse constante.

**PCRE2 utiliza backtracking en `pcre2_match()`**, su operación habitual compatible con Perl. Su opción JIT puede acelerar ese algoritmo sin sustituirlo por una simulación de Thompson. PCRE2 también ofrece una operación alternativa con otras capacidades; se distingue más adelante. [Documentación oficial de algoritmos de PCRE2](https://www.pcre.org/current/doc/html/pcre2matching.html).

## Simulación de Thompson NFA: mantener estados posibles

### Qué es el autómata

Un NFA es un autómata finito no determinista: una representación con estados y transiciones donde puede haber varias posibilidades para continuar. La construcción de Thompson traduce piezas del patrón a fragmentos de autómata y los conecta:

- Un literal añade una transición que consume ese carácter.
- La concatenación conecta el final de un fragmento con el siguiente.
- La alternancia añade una bifurcación.
- La repetición añade caminos para continuar o salir del fragmento repetido.

Algunas conexiones no consumen texto. Se llaman **transiciones épsilon**. La construcción y la ejecución son cuestiones distintas: construir un NFA no obliga por sí solo a elegir una forma concreta de recorrerlo.

### Cómo se simula

La simulación mantiene dos conjuntos: los estados activos antes de leer un carácter y los que quedarán activos después. Para cada carácter:

1. Revisa las transiciones de consumo de los estados activos.
2. Conserva las que aceptan ese carácter.
3. Incorpora los estados alcanzables mediante transiciones épsilon.
4. Evita incluir varias veces un mismo estado en esa posición del texto.

No son hilos del sistema operativo. Son estados o instrucciones dentro de colecciones que el programa actualiza.

Por ejemplo, `a*b` permite seguir leyendo letras `a` o pasar a reconocer la `b`. Sobre `aab`, después de cada `a` siguen disponibles esas posibilidades. Al llegar la `b`, avanza el camino que la espera; tras consumirla queda disponible la aceptación. Si termina el texto sin `b`, no se acepta.

Los caminos que llegan al mismo estado y posición son equivalentes para decidir únicamente si existe coincidencia. Fusionarlos evita volver a recorrer todas sus historias. Esta es la diferencia esencial frente al backtracking ingenuo.

### Coste y capturas

Con conjuntos y eliminación de duplicados apropiados, la simulación clásica tiene una cota de O(n·m) de tiempo y O(m) de memoria de trabajo para reconocimiento. El autómata ocupa memoria adicional y su compilación tiene un coste propio. Las transiciones épsilon deben recorrerse evitando ciclos y visitas repetidas.

Las capturas introducen información adicional: dos caminos que reconocen el mismo texto pueden capturar partes diferentes. Las máquinas de tipo **Pike VM** añaden seguimiento de capturas y prioridades sobre esta familia de simulaciones. No basta con borrar cualquier camino duplicado sin atender a la semántica que se pretende ofrecer.

**`regex-automata`, usado internamente por el crate Rust `regex`, expone `PikeVM`**, una máquina de esta familia con soporte de capturas. No significa que toda llamada a `regex` se ejecute con ella: puede intervenir otro motor interno. [Documentación oficial de `PikeVM`](https://docs.rs/regex-automata/latest/regex_automata/nfa/thompson/pikevm/struct.PikeVM.html).

El [artículo de Russ Cox sobre Thompson](https://swtch.com/~rsc/regexp/regexp1.html) desarrolla la conexión entre regex, autómatas y ejecución sin explosión de caminos.

## DFA completo: precalcular las decisiones

### Cómo se obtiene y ejecuta

Un DFA es un autómata finito determinista: para un estado y una unidad de entrada, la continuación queda determinada. Una manera de construirlo parte de los conjuntos de estados activos de un NFA. Cada conjunto alcanzable se convierte en un estado compuesto del DFA.

Imaginemos que el conjunto `{2, 5, 8}` del NFA recibe una `a`. La construcción calcula el siguiente conjunto y guarda una transición hacia él. Durante la ejecución ya no hace falta recalcular sus componentes: se consulta esa transición.

El bucle de reconocimiento resulta pequeño: mantener un estado, leer una unidad, consultar el siguiente estado y repetir. Al terminar el texto, se comprueba si el estado es de aceptación.

### Qué se gana y qué se paga

Una vez construido, con transiciones de coste constante, el reconocimiento cuesta O(n). Esto no incluye construir el DFA ni implica que cualquier API de búsqueda o captura tenga automáticamente ese mismo coste.

La construcción por subconjuntos puede producir hasta 2^m estados respecto a un NFA de `m` estados. No siempre ocurre, pero hace que tiempo de compilación y memoria sean preocupaciones centrales. La cantidad de transiciones también depende de cómo se represente el alfabeto; Unicode no aconseja una tabla ingenua con una columna por cada carácter posible.

El DFA básico conserva información suficiente para aceptar o rechazar, pero no conserva automáticamente el historial de cada grupo capturado. Existen extensiones y motores deterministas especializados para capturas; no conviene confundirlos con el DFA básico de reconocimiento.

**`regex-automata` ofrece DFA completos densos y dispersos**, con distintas representaciones de transiciones. Su documentación los diferencia de los DFA construidos bajo demanda. [Inventario oficial de motores](https://docs.rs/regex-automata/latest/regex_automata/).

## DFA perezoso: calcular y guardar lo que se necesita

Un DFA perezoso conserva la idea del estado compuesto, pero no construye todos los estados por adelantado. Cuando necesita una transición que todavía no conoce, la calcula a partir del NFA y la guarda en una caché. Si vuelve a necesitarla, reutiliza el resultado.

En una entrada repetitiva, los primeros caracteres pueden construir unas pocas transiciones y los siguientes reutilizarlas muchas veces. Si el patrón y la entrada obligan a visitar numerosos conjuntos diferentes, la caché puede crecer. Limitarla evita un consumo sin control, pero vaciarla obliga a recalcular trabajo o a cambiar de motor.

Por tanto, una transición almacenada puede ser barata; una transición nueva cuesta calcularla. No debe asignarse O(n) incondicional al proceso completo ignorando construcción, fallos de caché y recuperaciones. La cota O(n·m) es una referencia útil para la construcción bajo demanda mediante conjuntos del NFA, pero una implementación concreta debe explicar sus políticas y garantías.

«Perezoso» describe cuándo se construye el autómata. No indica que el patrón use cuantificadores perezosos como `*?`.

**`regex-automata` expone esta estrategia mediante `hybrid::regex::Regex`**. Aquí el nombre `hybrid` se refiere a la combinación de NFA y DFA bajo demanda; no significa necesariamente backtracking más DFA. [Inventario oficial de motores](https://docs.rs/regex-automata/latest/regex_automata/).

## Otras variantes que aclaran la comparación

### Backtracking con memoria de estados visitados

Para el núcleo regular, un recorrido puede recordar que ya exploró un par formado por estado y posición del texto. Así evita repetir ese trabajo. No es correcto afirmar que todo algoritmo que retrocede sea necesariamente exponencial.

El compromiso es la memoria: una tabla de pares puede requerir O(n·m), en lugar de los O(m) del conjunto activo de Thompson. Su tratamiento de capturas y prioridades debe estar diseñado para la semántica elegida; esta deduplicación no se traslada sin más a retroreferencias arbitrarias.

**`regex-automata` ofrece `BoundedBacktracker`**, que evita trabajo repetido y limita el recurso de memoria utilizado. Su documentación conserva una garantía temporal O(n·m), pero advierte de restricciones prácticas por tamaño. [Descripción oficial de los motores](https://docs.rs/regex-automata/latest/regex_automata/).

### Derivadas de expresiones regulares

Otra familia trabaja con el patrón que falta por reconocer. La derivada de una regex respecto a un carácter describe los sufijos que todavía permitirían completar una coincidencia tras consumir ese carácter.

Por ejemplo, para `ab|ac`, después de leer `a` falta reconocer `b|c`; después de leer `b`, queda aceptado el texto vacío. Tras procesar toda la entrada se comprueba si la expresión residual admite el vacío. Simplificar y reutilizar expresiones residuales es esencial para evitar que su representación crezca innecesariamente. Sus costes dependen de esa representación y no se deducen solo de esta descripción.

**El motor `RegexOptions.NonBacktracking` de .NET utiliza una estrategia basada en derivadas simbólicas**. Es una alternativa real al motor habitual de .NET; garantiza procesamiento lineal en la longitud de la entrada para un patrón fijo, con limitaciones de funciones como retroreferencias y lookarounds. [Descripción del algoritmo por sus autores](https://www.microsoft.com/en-us/research/publication/derivative-based-nonbacktracking-real-world-regex-matching-with-backtracking-semantics/), [opciones oficiales de .NET](https://learn.microsoft.com/en-us/dotnet/standard/base-types/regular-expression-options).

### Un nombre comercial o de API no define el algoritmo

**`pcre2_dfa_match()` no construye un DFA tradicional de un solo estado activo**: mantiene varias posibilidades simultáneas. La propia documentación aclara esta diferencia. Tampoco ofrece las mismas capturas y extensiones que `pcre2_match()`. [Comparación oficial de PCRE2](https://www.pcre.org/current/doc/html/pcre2matching.html).

Una máquina virtual es una representación ejecutable: puede recorrer sus instrucciones con backtracking o con conjuntos de estados. Un JIT genera código máquina para acelerar una estrategia, pero no elimina por sí solo la complejidad de sus decisiones. Estas categorías no son algoritmos de reconocimiento mutuamente excluyentes.

## Motores que combinan estrategias

Los motores prácticos pueden seleccionar un algoritmo según el patrón, la longitud del texto y el resultado solicitado. Por ejemplo, localizar una coincidencia y obtener todos sus grupos son trabajos distintos. Un recorrido rápido puede determinar el intervalo y una Pike VM recuperar después las capturas de ese intervalo.

El crate **Rust `regex` se apoya en el metamotor de `regex-automata`**, que combina motores internos. Por eso describirlo solamente como «un DFA» o «un NFA» es incompleto. [Documentación de la arquitectura](https://docs.rs/regex-automata/latest/regex_automata/).

**RE2 también combina técnicas de autómatas**; el artículo de su autor muestra decisiones entre estrategias y optimizaciones. Un motor de producción puede añadir búsqueda de literales obligatorios, análisis previos y límites de memoria. [Recorrido por la implementación de RE2](https://swtch.com/~rsc/regexp/regexp3.html).

## Comparación final

Las cotas siguientes describen reconocimiento básico bajo los supuestos anteriores, no benchmarks. «Capturas» no significa retroreferencias: guardar un intervalo y exigir que se repita su contenido son capacidades diferentes.

| Estrategia | Trabajo durante la ejecución | Coste temporal de referencia | Memoria y preparación | Compromiso principal |
| --- | --- | --- | --- | --- |
| Backtracking ingenuo | Explorar un camino y restaurar decisiones al fallar. | Puede ser exponencial en `n`, incluso con patrón fijo. | Pila e historial dependientes de las decisiones. | Extensiones flexibles, sin una garantía general de tiempo lineal. |
| Thompson NFA | Actualizar y deduplicar estados activos por posición. | O(n·m). | O(m) de trabajo para reconocimiento, más el NFA. | Más trabajo por carácter que una transición de DFA, a cambio de evitar la explosión de caminos. |
| Pike VM con capturas | Simular estados con prioridades y datos de captura. | Depende también de la gestión de capturas. | Añade registros de grupos a la simulación. | Capturas sin adoptar backtracking ingenuo; implementación más compleja que reconocimiento booleano. |
| DFA completo | Consultar una transición por unidad de entrada. | O(n) una vez construido. | Hasta 2^m estados; construcción y tabla pueden ser grandes. | Velocidad de ejecución frente a coste de preparación y memoria. |
| DFA perezoso | Consultar transiciones o construirlas y almacenarlas. | Depende de estados nuevos y política de caché; no asumir O(n) global. | Caché controlable, más representación de partida. | Menor construcción inicial, con mayor complejidad de gestión. |
| Backtracking con memoria de pares | Evitar revisitar estado y posición. | O(n·m) para variantes regulares apropiadas. | Tabla que puede crecer como O(n·m). | Evita explosión temporal pagando memoria ligada al texto. |
| Derivadas | Transformar y simplificar la expresión residual. | Depende de representación, caché y algoritmo concreto. | Almacena expresiones o estados residuales. | Buena conexión algebraica; simplificación y control de crecimiento exigentes. |
| Metamotor | Elegir y combinar las estrategias disponibles. | Depende de las rutas y garantías de sus componentes. | Varios motores, análisis y cachés. | Mejora práctica a costa de mucha complejidad de ingeniería. |

No hay un ganador universal. Para comparar implementaciones se deben medir compilación y ejecución por separado, tanto con coincidencias como con entradas que casi coinciden y fallan al final. También hay que mantener iguales las funciones solicitadas, las reglas Unicode y los límites de recursos. Las garantías teóricas no predicen por sí solas qué implementación tendrá mejores constantes en un caso pequeño.

## Propuesta para este proyecto

La propuesta es utilizar **construcción de Thompson y simulación de NFA** como primer algoritmo general para los operadores regulares. Es una recomendación pendiente de aceptación, no una decisión ya acordada ni una funcionalidad implementada.

El alcance inicial es comprobar coincidencia completa y aprender paso a paso. Primero, los patrones puramente literales pueden resolverse mediante comparación secuencial; no necesitan un autómata como requisito previo. Cuando se incorporen alternativas y repeticiones, Thompson permite conectar cada operación con fragmentos pequeños de estados y transiciones, y observar qué estados quedan activos tras cada carácter.

Esta elección ofrece una garantía de reconocimiento comprensible, O(n·m), sin requerir construir todos los subconjuntos ni explorar repetidamente las mismas particiones. Para una primera respuesta booleana tampoco es necesario implementar capturas, prioridades entre coincidencias ni las extensiones avanzadas estudiadas en la guía de sintaxis. Haber explicado una construcción no la convierte en requisito del motor.

Las otras estrategias quedarían para etapas posteriores por estos motivos:

- **Backtracking ingenuo:** sirve como ejercicio comparativo y puede ser pequeño al principio, pero sus casos exponenciales van contra el objetivo de un rendimiento predecible. No hay una necesidad inicial de retroreferencias que justifique elegirlo como base.
- **DFA completo:** añade la construcción por subconjuntos y su posible crecimiento antes de saber si el rendimiento de Thompson será insuficiente. Es una buena segunda etapa para estudiar el compromiso entre preparación y ejecución.
- **DFA perezoso:** además de los subconjuntos, exige diseñar una caché, sus límites y la recuperación cuando no alcanza. Es útil para optimizar, pero aumenta el número de conceptos simultáneos.
- **Backtracking con memoria de pares:** evita el problema temporal del recorrido ingenuo, pero añade una estructura que crece con el texto cuando Thompson permite reconocimiento con memoria de trabajo ligada al patrón.
- **Pike VM con capturas:** es una evolución posible si se requieren grupos recuperables. Introducirla desde el principio obligaría a resolver información y prioridades que la coincidencia booleana todavía no necesita.
- **Derivadas:** ofrecen un enfoque matemático valioso, pero su representación, simplificación y memoización añaden decisiones algebraicas. Thompson muestra de forma más directa cómo conectar las piezas del patrón con un grafo de ejecución.
- **Metamotor y JIT:** exigen optimizaciones y coordinación entre componentes que todavía no responden a un problema medido en este proyecto.

Antes de programar esta propuesta conviene estudiar estados, transiciones épsilon, cierre épsilon y construcción de los fragmentos básicos. La elección entre procesamiento ASCII y Unicode sigue pendiente y debe estudiarse antes de fijar las unidades del texto y las transiciones.
