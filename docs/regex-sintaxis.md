# Sintaxis de las expresiones regulares

## Patrones literales

Un patrón literal representa exactamente los caracteres escritos, en el mismo orden. Por ejemplo, el patrón `sol` describe la secuencia formada por `s`, seguida de `o` y seguida de `l`.

Los ejemplos siguientes utilizan coincidencia completa: debe coincidir todo el texto. La notación presentada es habitual en muchos motores, aunque existen variantes de sintaxis.

## Concatenación: una cosa después de otra

Escribir dos patrones uno junto al otro expresa concatenación: primero debe coincidir el de la izquierda y después el de la derecha. No requiere un símbolo adicional.

El patrón `ab` reconoce una `a` seguida de una `b`. Coincide con `ab`, pero no con `ba`, `a` ni `abc` cuando comprobamos todo el texto. El patrón literal `sol` también es una concatenación: `s`, después `o` y después `l`.

## Alternancia: una cosa u otra

El símbolo `|` permite elegir entre patrones. Por ejemplo, `gato|perro` coincide con `gato` o con `perro`. No coincide por completo con `gatoperro`.

La alternancia representa las posibilidades admitidas; no obliga al motor a utilizar un algoritmo concreto para evaluarlas.

## Repetición: cero o más veces

El símbolo `*`, llamado estrella de Kleene, permite repetir el elemento anterior cero o más veces. Por ejemplo, `a*` coincide con el texto vacío, con `a`, con `aa` y con cualquier cantidad finita de letras `a` consecutivas.

El **texto vacío** es una cadena de longitud cero. No contiene espacios ni otros caracteres. Que se permita repetir cero veces significa que esa parte del patrón puede reconocer el texto vacío.

La estrella afecta al elemento inmediatamente anterior. Por eso, `ab*` significa «una `a`, seguida de cero o más letras `b`». Coincide con `a`, `ab` y `abbb`, pero no con `abab`.

## Agrupación y orden de aplicación

Los paréntesis permiten tratar varios elementos como una unidad. En `(ab)*`, la estrella repite toda la secuencia `ab`: el patrón coincide con el texto vacío, `ab`, `abab`, etc.

El orden de aplicación, de mayor a menor prioridad, es:

1. Repetición.
2. Concatenación.
3. Alternancia.

Así, `ab|cd` ofrece dos alternativas completas: `ab` o `cd`. En cambio, `a(b|c)d` exige una `a`, después una `b` o una `c`, y finalmente una `d`: coincide con `abd` o `acd`.

Estos símbolos son **metacaracteres**: tienen una función dentro de la sintaxis. Los paréntesis usados para agrupar no representan paréntesis en el texto, ni `*` representa un asterisco literal. Cómo escribir esos caracteres literalmente se estudia mediante las reglas de escape.

## Combinación de las tres operaciones

El patrón `(a|b)*c` reúne alternancia, repetición y concatenación. Describe cero o más letras, cada una elegida entre `a` y `b`, seguidas de una `c`.

Coincide por completo con `c`, `ac`, `bbc` y `abac`. No coincide con `aba`, porque falta la `c` final, ni con `cac`, porque queda texto fuera de la estructura descrita.

La elección puede cambiar en cada repetición: `(a|b)*` permite mezclar letras `a` y `b`. No significa elegir una de las dos letras una sola vez y repetir exclusivamente esa letra.

Para elegir una sola clase de repetición, la alternancia debe quedar fuera de ella. El patrón `a(b*|c*)` admite una `a` seguida únicamente de letras `b` o únicamente de letras `c`. Coincide con `abbbb`, `accc` y también con `a`, pero no con `abc`.

En cambio, `ab*|c*` tiene dos alternativas completas: `ab*` y `c*`. Admite `abbbb` o `ccc`, pero no `accc`.

## Cuantificadores: controlar cuántas veces se repite

Los operadores que indican cuántas veces puede aparecer un elemento se llaman **cuantificadores**. Todos los siguientes afectan al elemento inmediatamente anterior, que puede ser un carácter o un grupo:

| Cuantificador | Cantidad permitida | Ejemplo |
| --- | --- | --- |
| `*` | Cero o más. | `a*` admite el texto vacío, `a`, `aa`, etc. |
| `+` | Una o más. | `a+` admite `a`, `aa`, etc., pero no el texto vacío. |
| `?` | Cero o una. | `ab?` admite `a` o `ab`. |
| `{n}` | Exactamente `n`. | `a{3}` admite únicamente `aaa`. |
| `{n,m}` | Entre `n` y `m`, incluidos ambos límites. | `a{2,4}` admite `aa`, `aaa` o `aaaa`. |
| `{n,}` | Al menos `n`, sin límite superior fijado. | `a{2,}` admite `aa`, `aaa`, etc. |

En estas notaciones, `n` y `m` representan números enteros no negativos; en `{n,m}`, el límite inferior no debe superar al superior.

La diferencia entre `*` y `+` permite precisar el ejemplo anterior: `a(b+|c+)` exige al menos una `b` o al menos una `c` después de la `a`. Admite `abbbb` y `accc`, pero no `a` ni `abc`.

La agrupación sigue determinando qué se repite: `ab{3}` admite `abbb`, mientras que `(ab){3}` admite `ababab`.

## Clases de caracteres: elegir un carácter de un conjunto

Los corchetes `[...]` definen una clase de caracteres: permiten reconocer **un solo carácter** entre los que contienen. Por ejemplo, `[abc]` coincide con `a`, con `b` o con `c`, pero no coincide por completo con `abc`.

Al añadir un cuantificador, cada repetición elige un carácter del conjunto de forma independiente. Así, `[abc]{2}` admite dos caracteres, como `aa`, `ab`, `bc` o `ca`. No admite `abc`, porque contiene tres caracteres.

Los corchetes y los paréntesis cumplen funciones diferentes:

- `(abc){2}` repite la secuencia completa y reconoce `abcabc`.
- `[abc]{2}` reconoce dos caracteres elegidos entre `a`, `b` y `c`.

No hace falta escribir alternancias dentro de una clase: `[abc]` ofrece las mismas opciones de carácter que `(a|b|c)`. En `[a|b]`, la barra vertical representa otra opción literal: el carácter `|`.

### Rangos dentro de una clase

Un guion entre dos extremos permite expresar un rango. En los siguientes ejemplos usamos rangos ASCII:

- `[a-z]`: una letra minúscula entre `a` y `z`.
- `[A-Z]`: una letra mayúscula entre `A` y `Z`.
- `[0-9]`: un dígito entre `0` y `9`.

Los extremos están incluidos. Estos rangos no representan todas las letras o todos los dígitos de Unicode: por ejemplo, `[a-z]` no incluye `ñ` ni `á`.

Una clase puede reunir varios rangos: `[a-zA-Z]` admite una letra ASCII minúscula o mayúscula. Sigue reconociendo un solo carácter; para reconocer varios se añade un cuantificador.

Por ejemplo, `[A-Z][0-9]{3}` describe una letra ASCII mayúscula seguida de exactamente tres dígitos ASCII. Coincide con `A123` o `Z007`, pero no con `a123` ni con `A12`.

### Clases negadas: excluir caracteres

Un `^` justo después del corchete de apertura niega la clase. Por ejemplo, `[^0-9]` reconoce un solo carácter que no sea un dígito ASCII. Puede ser una letra, un espacio o un signo.

Con coincidencia completa, `a` coincide con `[^0-9]`, pero `ab` no, porque contiene dos caracteres. El patrón `[^0-9]+` permite uno o más caracteres de esa clase: admite `ab`, pero no `ab3`.

La negación depende de la posición del símbolo: aquí se explica `^` inmediatamente después de `[`. Fuera de los corchetes tiene otra función.

## Metacaracteres y escapes

Un metacarácter tiene una función sintáctica, como `+` para repetir. Para representar literalmente muchos de estos símbolos, se antepone una barra invertida `\`, llamada carácter de escape.

Por ejemplo, `a+` admite una o más letras `a`, mientras que `a\+` reconoce el texto literal `a+`. De la misma forma, `\*` reconoce un asterisco y `\(ab\)` reconoce el texto `(ab)`, incluidos sus paréntesis. Para reconocer una barra invertida literal se escribe `\\` en el patrón.

La barra invertida no es un carácter adicional que deba aparecer en el texto cuando introduce estos escapes. Además, no debe añadirse indiscriminadamente a cualquier carácter: algunas secuencias con barra invertida tienen significados especiales y otras pueden ser inválidas según el motor.

### El punto: un carácter comodín

Fuera de una clase, `.` es un metacarácter que reconoce un carácter, normalmente con la excepción de los saltos de línea. El tratamiento exacto de esos saltos depende del motor y de sus opciones. Para estos ejemplos usaremos textos sin saltos de línea.

El patrón `a.b` admite `acb`, `a7b` y `a.b`: entre la `a` y la `b` debe haber exactamente un carácter. No admite `ab` ni `axxb` por completo.

Para exigir un punto literal se escribe `\.`. Por ejemplo, `archivo\.txt` reconoce `archivo.txt`, pero no `archivoXtxt`.

### Patrón y cadena del lenguaje de programación

Los ejemplos anteriores muestran el patrón que recibe el motor. Si se escribe dentro de una cadena de un lenguaje de programación, puede haber una segunda capa de escapes.

Por ejemplo, el patrón `a\+` se puede escribir como `r"a\+"` en Rust o como `@"a\+"` en C#. En una cadena ordinaria de ambos lenguajes se escribe `"a\\+"`. Las tres formas entregan el mismo patrón al motor; las comillas y los prefijos pertenecen al lenguaje anfitrión.

## Clases abreviadas y Unicode

Muchas sintaxis proporcionan abreviaturas para clases frecuentes. Cada una de las siguientes reconoce un carácter de su clase; para reconocer varios se añade un cuantificador.

| Abreviatura | Clase habitual |
| --- | --- |
| `\d` | Dígitos decimales. |
| `\w` | Caracteres de palabra, según la definición del motor. |
| `\s` | Caracteres de espacio en blanco, como espacios, tabulaciones y saltos de línea. |
| `\D` | Caracteres que no pertenecen a `\d`. |
| `\W` | Caracteres que no pertenecen a `\w`. |
| `\S` | Caracteres que no pertenecen a `\s`. |

Por ejemplo, `\d+` reconoce uno o más dígitos. `\s+` reconoce uno o más caracteres de espacio en blanco, que pueden incluir saltos de línea. `\S+` reconoce una secuencia sin espacios en blanco.

Estas abreviaturas no siempre equivalen a conjuntos ASCII. Según el motor y sus opciones, `\d` puede reconocer solo `[0-9]` o también otros dígitos decimales Unicode, como `٣`. Si se necesitan exclusivamente los diez dígitos ASCII, `[0-9]` expresa ese conjunto de forma explícita.

En un modo ASCII habitual, `\w` equivale a `[a-zA-Z0-9_]`: incluye dígitos y guion bajo, por lo que no significa «solo letras». Con Unicode puede incluir muchas más letras y otros caracteres; la definición exacta depende del motor. Por tanto, `\w+` tampoco garantiza que el resultado sea una palabra de un idioma natural ni un identificador válido de un lenguaje de programación.

La barra invertida no convierte siempre el carácter siguiente en literal: `\+` representa un signo más, pero `\d` introduce una clase. Cada secuencia debe interpretarse conforme a la sintaxis del motor.

### Carácter visible y unidad reconocida

En Unicode, un símbolo visible puede estar formado por varios puntos de código. Por ejemplo, una `é` puede representarse con un único punto de código o con una `e` seguida de un acento combinante. Un patrón no debe suponerse capaz de tratar ambas representaciones como equivalentes automáticamente.

Según el motor, sus opciones y su representación del texto, una operación puede trabajar sobre bytes, unidades de código o puntos de código. Ninguno de estos conceptos equivale siempre a un carácter visible completo, también llamado grafema. Esto importa al interpretar «un carácter» en clases, comodines y cuantificadores.

## Cuantificadores codiciosos y perezosos

Un patrón puede admitir varias coincidencias en un mismo texto. En muchos motores, los cuantificadores ordinarios son **codiciosos**: prefieren consumir tantas repeticiones como sea posible, siempre que el resto del patrón pueda coincidir.

Para observar esa preferencia, aquí buscamos una coincidencia dentro del texto, en lugar de exigir coincidencia completa. Al buscar `<.*>` en `<uno><dos>`, la coincidencia es `<uno><dos>`: `.*` puede abarcar `uno><dos` y dejar el último `>` para completar el patrón. El motor no interpreta las etiquetas ni trata el primer `>` como un límite implícito.

Muchas sintaxis permiten añadir `?` a un cuantificador para hacerlo **perezoso**: prefiere la menor cantidad de repeticiones que permita completar el patrón. Al buscar `<.*?>` en el mismo texto, la primera coincidencia es `<uno>`.

| Codicioso | Perezoso |
| --- | --- |
| `*` | `*?` |
| `+` | `+?` |
| `?` | `??` |
| `{n,m}` | `{n,m}?` |
| `{n,}` | `{n,}?` |

La diferencia es una preferencia, no una prohibición de consumir más o menos. Si se exige coincidencia completa, `<.*?>` también puede reconocer todo `<uno><dos>`: terminar en el primer `>` dejaría texto sin reconocer, por lo que necesita una coincidencia más larga.

También se puede limitar directamente lo que admite la repetición. En `<[^>]*>`, la clase `[^>]` impide consumir un `>` dentro del contenido. Así, la búsqueda en `<uno><dos>` encuentra primero `<uno>` sin necesitar un cuantificador perezoso. Expresar el límite mediante el conjunto de caracteres permitidos y cambiar la preferencia del cuantificador son decisiones diferentes.

Estos ejemplos muestran selección de fragmentos, no un parser de HTML. Un patrón de esta forma no contempla la estructura general ni todas las reglas de ese lenguaje.

Las preferencias descritas son habituales en motores con selección de tipo Perl. Otros motores pueden aplicar reglas como la coincidencia más larga y no admitir cuantificadores perezosos. Codicioso o perezoso tampoco determina por sí solo la eficiencia ni exige un algoritmo concreto de ejecución.

## Capturas: recuperar partes de una coincidencia

En muchas sintaxis, los paréntesis ordinarios `(...)` cumplen dos funciones: agrupan elementos y crean una **captura**. Una captura permite recuperar el fragmento de texto reconocido por ese grupo.

Por ejemplo, el patrón `([0-9]{4})-([0-9]{2})-([0-9]{2})`, aplicado a `2026-12-25`, reconoce la fecha completa y distingue tres partes:

| Resultado | Texto |
| --- | --- |
| Coincidencia completa | `2026-12-25` |
| Grupo 1 | `2026` |
| Grupo 2 | `12` |
| Grupo 3 | `25` |

Los grupos de captura ordinarios se numeran por el orden de sus paréntesis de apertura, empezando por 1. Muchas interfaces utilizan el grupo 0 para la coincidencia completa. El programa consulta esos resultados mediante la interfaz del motor; capturar no convierte automáticamente los fragmentos a números ni valida que la fecha exista.

Los paréntesis anidados también pueden capturar: en `(a(b))`, aplicado a `ab`, el grupo 1 contiene `ab` y el grupo 2 contiene `b`.

### Agrupar sin capturar

Si solo se necesita organizar el patrón, muchas sintaxis ofrecen `(?:...)`, un **grupo no capturante**. Por ejemplo, `(?:ab)+` repite la secuencia `ab` sin crear una captura para ese grupo.

En cambio, `(ab)+` agrupa y captura. No debe interpretarse como una petición universal de una lista con todas las repeticiones: muchos motores exponen solo la última captura del grupo repetido; otros ofrecen además un historial. La coincidencia completa sigue incluyendo toda la secuencia reconocida.

El prefijo `?:` forma parte de la apertura del grupo no capturante. En esa posición, el `?` no significa «cero o una vez». Como ocurre con otros metacaracteres, su función depende del contexto.

### Referencias a capturas: repetir el mismo texto

Una **referencia a captura**, también llamada retroreferencia o *backreference*, exige que vuelva a aparecer el texto reconocido por un grupo anterior. En muchas sintaxis, `\1` referencia el grupo 1, `\2` el grupo 2, etc. La notación exacta y sus posibles ambigüedades dependen del motor.

Por ejemplo, `([ab])\1` admite `aa` o `bb`, pero no `ab` ni `ba`: el grupo captura una letra y la referencia exige esa misma letra. En cambio, `[ab]{2}` admite las cuatro combinaciones, porque cada repetición elige de forma independiente.

La captura puede abarcar varios caracteres. Con coincidencia completa, `([a-z]+)-\1` admite `hola-hola` y `abc-abc`, pero no `hola-adios`. El grupo captura una secuencia y la referencia exige que se repita después del guion. Estos ejemplos asumen comparación sensible a mayúsculas y minúsculas, sin opciones que la alteren.

Una referencia no vuelve a ejecutar el patrón del grupo: exige el texto que ese grupo capturó en la coincidencia que se está evaluando. Por eso, `([a-z]+)-([a-z]+)` sí permite dos secuencias diferentes: son dos capturas independientes, no una referencia de la segunda a la primera.

También hay que distinguir una referencia dentro del patrón de la notación usada para insertar capturas en un reemplazo. Por ejemplo, una herramienta puede usar `\1` en el patrón y `$1` en el texto de reemplazo; esas notaciones pertenecen a operaciones distintas y deben consultarse para cada herramienta.

Las retroreferencias son una extensión que no ofrecen todos los motores. En general, permiten expresar restricciones que van más allá de los lenguajes regulares clásicos: recordar una cadena de longitud arbitraria y exigir su repetición exacta no puede resolverse en general con un autómata finito. Esto afecta a los algoritmos disponibles y sus garantías de rendimiento, aunque no significa que todo patrón con referencias sea lento.

## Anclas: condiciones sobre la posición

Los patrones también pueden exigir dónde debe ocurrir una coincidencia. Las **anclas** comprueban posiciones sin consumir caracteres del texto.

En el comportamiento habitual sin modo multilínea, `^` exige el inicio del texto. Al buscar `sol` en `el sol`, se puede encontrar la palabra; al buscar `^sol`, no, porque la palabra no comienza al inicio del texto. En cambio, `^sol` puede encontrarse en `sol brillante`: el ancla inicial no exige que la coincidencia abarque también el final.

El símbolo `$` exige una posición final. Su significado preciso depende del motor: puede admitir también la posición anterior a un salto de línea final. Para un texto sin saltos de línea, `sol$` permite encontrar `sol` en `el sol`, pero no en `sol brillante`.

En un texto sin saltos de línea, `^sol$` exige que `sol` ocupe todo el texto. Sin embargo, para comprobar coincidencia completa en general conviene conocer la operación que ofrece el motor y sus reglas; rodear un patrón con `^` y `$` no es una sustitución universal de esa operación.

El **modo multilínea**, cuando está disponible, permite que estas anclas reconozcan también límites de línea dentro de un texto. Es una opción distinta de permitir que `.` reconozca saltos de línea: cambiar las anclas no cambia por sí solo el comodín.

El contexto determina la función de `^`: en `[^0-9]` niega una clase de caracteres; fuera de la clase, como en `^sol`, es un ancla de inicio.

### Límites de palabra

Al buscar `sol` dentro de un texto, también se puede encontrar en `girasol` o `soles`. Para exigir límites de palabra, muchas sintaxis ofrecen la aserción `\b`. El patrón `\bsol\b` encuentra `sol` en `el sol brilla`, pero no en `girasol` ni en `soles`.

Un límite de palabra se define mediante la clase de caracteres de palabra del motor, habitualmente la misma que utiliza `\w`. Existe en una posición donde un lado es un carácter de palabra y el otro no; el inicio o el final del texto también pueden formar ese límite cuando tienen un carácter de palabra al lado.

El límite no tiene que ser un espacio: `\bsol\b` puede encontrar `sol` en `(sol)` o `sol!`. En cambio, normalmente no lo encuentra en `sol_1`, porque el guion bajo y el dígito también pertenecen a `\w`.

Como las anclas, `\b` comprueba una posición sin consumir caracteres. En ` sol `, la coincidencia de `\bsol\b` es `sol`, sin los espacios que la rodean. La definición exacta de carácter de palabra y, por tanto, de sus límites depende del motor y sus opciones; no equivale necesariamente a una palabra de un idioma natural.

La aserción `\B` exige una posición que no sea un límite de palabra. Por ejemplo, `\Bsol` puede encontrar `sol` dentro de `girasol`, porque entre `a` y `s` no hay límite: ambos son caracteres de palabra.

El contexto vuelve a ser importante: lo anterior describe `\b` fuera de una clase. En muchas sintaxis, `[\b]` representa el carácter de retroceso, no una aserción de límite de palabra.

## Aserciones de contexto: lookahead y lookbehind

Estas construcciones comprueban el texto situado antes o después de la posición actual sin consumirlo como parte de la aserción. No todos los motores las admiten.

| Construcción | Condición | Ejemplo de búsqueda |
| --- | --- | --- |
| `(?=...)` | Lo siguiente debe coincidir con el contenido. | `sol(?=!)` encuentra `sol` en `sol!`, sin incluir `!`. |
| `(?!...)` | Lo siguiente no debe coincidir con el contenido. | `sol(?!!)` encuentra `sol` en `sol?`, pero no en `sol!`. |
| `(?<=...)` | Lo anterior debe coincidir con el contenido. | `(?<=€)[0-9]+` encuentra `25` en `€25`, sin incluir `€`. |
| `(?<!...)` | Lo anterior no debe coincidir con el contenido. | `(?<!a)b` encuentra `b` en `cb`, pero no en `ab`. |

La aserción puede examinar caracteres sin incluirlos en la coincidencia. En `sol(?=!)`, el signo debe existir aunque no se consuma. La ausencia de consumo importa si se exige coincidencia completa: ese patrón no reconoce por completo `sol!`, porque deja el signo fuera.

Muchos motores restringen la longitud de los patrones dentro de un lookbehind; algunos exigen una longitud fija y otros admiten más posibilidades. Estas construcciones no deben suponerse portables sin consultar el motor.

## Opciones de interpretación

Además del patrón, el motor puede recibir opciones. Algunas sintaxis permiten declararlas dentro de la expresión, mediante indicadores como los siguientes:

| Indicador habitual | Efecto |
| --- | --- |
| `(?i)` | Comparación sin distinguir mayúsculas y minúsculas. |
| `(?m)` | Modo multilínea: cambia los límites que reconocen `^` y `$`. |
| `(?s)` | Modo dotall: permite que `.` reconozca también saltos de línea. |
| `(?x)` | Modo extendido: permite organizar el patrón con espacios de formato y comentarios, según las reglas del motor. |

Por ejemplo, `(?i)sol` puede reconocer `sol`, `Sol` o `SOL`. Las reglas exactas de comparación de letras Unicode dependen del motor y sus opciones.

Los modos multilínea y dotall son independientes. En un texto con varias líneas, `(?m)^sol$` puede buscar una línea cuyo contenido sea `sol`; no hace que el punto reconozca saltos de línea. Por su parte, `(?s)a.*b` puede abarcar saltos de línea entre `a` y `b` sin modificar por sí solo las anclas.

El modo extendido afecta a la escritura del patrón, no elimina espacios del texto de entrada. Los detalles sobre espacios literales, clases y comentarios deben consultarse para la sintaxis elegida. Algunas herramientas ofrecen opciones equivalentes mediante su interfaz en lugar de estos indicadores.

## Reemplazos con capturas

El reemplazo utiliza el resultado de una búsqueda para construir otro texto. Su plantilla tiene una sintaxis propia, distinta de la del patrón.

Por ejemplo, se puede buscar `([0-9]{4})-([0-9]{2})-([0-9]{2})` y utilizar la plantilla `$3/$2/$1`, en una herramienta que admita referencias de reemplazo con `$n`. Así, `2026-12-25` se transforma en `25/12/2026`.

El patrón captura año, mes y día; la plantilla los coloca en otro orden e inserta barras literales. `$1` no significa aquí «reconocer de nuevo el grupo 1», sino «insertar el contenido capturado por el grupo 1».

La notación para referencias, signos de dólar literales y barras invertidas depende de la herramienta. También debe distinguirse reemplazar solo la primera coincidencia de reemplazar todas. Algunas interfaces permiten una función de reemplazo para realizar cálculos o transformaciones que una plantilla no expresa.

## Glosario de símbolos

Esta referencia reúne todos los símbolos presentados en la guía. Se ampliará conforme se estudien otros; los motores de regex tienen variantes y extensiones, por lo que no existe una lista universal válida para todos ellos.

| Símbolo o notación | Nombre o función | Significado |
| --- | --- | --- |
| `a`, `b`, etc. | Caracteres literales. | Representan esos mismos caracteres. |
| `ab` | Concatenación, sin símbolo propio. | Primero `a` y después `b`. |
| `\|` | Alternancia. | Permite elegir entre el patrón de la izquierda y el de la derecha. |
| `(...)` | Grupo capturante en muchas sintaxis. | Trata el contenido como una unidad y permite recuperar el fragmento reconocido. |
| `(?:...)` | Grupo no capturante. | Agrupa el contenido sin crear una captura, en las sintaxis que lo admiten. |
| `(?=...)` / `(?!...)` | Lookahead positivo / negativo. | Exigen o descartan una coincidencia a continuación sin consumirla. |
| `(?<=...)` / `(?<!...)` | Lookbehind positivo / negativo. | Exigen o descartan una coincidencia anterior sin consumirla. |
| `(?i)` | Opción de comparación. | Activa comparación sin distinguir mayúsculas y minúsculas, donde se admita. |
| `(?m)` | Opción multilínea. | Cambia las posiciones reconocidas por las anclas de inicio y final. |
| `(?s)` | Opción dotall. | Permite que el punto reconozca saltos de línea. |
| `(?x)` | Opción de formato extendido. | Permite espacios de formato y comentarios conforme a las reglas del motor. |
| `$1`, `$2`, etc., en una plantilla | Inserción de capturas en reemplazos. | Inserta el grupo indicado en las herramientas que usan esta notación. |
| `\1`, `\2`, etc. | Referencias a capturas. | Exigen el texto capturado por el grupo indicado, en las sintaxis que admiten esta notación. |
| `[...]` | Clase de caracteres. | Reconoce un carácter perteneciente al conjunto indicado. |
| `-` dentro de una clase, entre extremos | Rango. | En `[a-z]`, incluye los caracteres desde `a` hasta `z`. |
| `[^...]` | Clase negada. | Reconoce un carácter que no pertenece al conjunto indicado. |
| `^` fuera de una clase | Ancla de inicio. | Exige el inicio del texto o, en modo multilínea, un inicio de línea según el motor. |
| `$` fuera de una clase | Ancla de final. | Comprueba una posición final según las reglas del motor y del modo multilínea. |
| `\b` fuera de una clase | Límite de palabra. | Comprueba una transición entre carácter de palabra y otro que no lo sea, incluidos los extremos cuando corresponda. |
| `\B` fuera de una clase | Ausencia de límite de palabra. | Comprueba una posición que no sea un límite de palabra. |
| `.` fuera de una clase | Comodín de un carácter. | Reconoce un carácter; el tratamiento de los saltos de línea depende del motor y sus opciones. |
| `\` | Escape. | Introduce un escape, como `\+` para un signo más literal. |
| `\.` | Punto literal. | Reconoce el carácter `.`. |
| `\\` | Barra invertida literal. | Reconoce una barra invertida. |
| `\d` / `\D` | Dígitos / complemento. | Reconocen un dígito decimal o un carácter que no lo sea, según la definición del motor. |
| `\w` / `\W` | Caracteres de palabra / complemento. | Reconocen un carácter de palabra o uno que no pertenezca a esa clase. |
| `\s` / `\S` | Espacio en blanco / complemento. | Reconocen un carácter de espacio en blanco o uno que no lo sea. |
| `*` | Cero o más repeticiones. | Permite que el elemento anterior no aparezca o se repita. |
| `+` | Una o más repeticiones. | Exige al menos una aparición del elemento anterior. |
| `?` | Elemento opcional. | Permite cero o una aparición del elemento anterior. |
| `*?`, `+?`, `??`, `{n,m}?`, `{n,}?` | Cuantificadores perezosos. | En las sintaxis que los admiten, prefieren la menor cantidad de repeticiones que permita completar la coincidencia. |
| `{n}` | Repetición exacta. | Exige `n` apariciones del elemento anterior. |
| `{n,m}` | Repetición con límites. | Permite entre `n` y `m` apariciones del elemento anterior. |
| `{n,}` | Repetición con mínimo. | Exige al menos `n` apariciones del elemento anterior. |

Las llaves y la coma forman parte de la notación de los cuantificadores: en `a{2,4}` no representan caracteres del texto. El texto vacío tampoco requiere un símbolo literal dentro del patrón: es una cadena sin caracteres que algunos patrones pueden reconocer.
