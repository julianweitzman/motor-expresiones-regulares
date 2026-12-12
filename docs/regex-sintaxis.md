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

## Glosario de símbolos

Esta referencia reúne todos los símbolos presentados en la guía. Se ampliará conforme se estudien otros; los motores de regex tienen variantes y extensiones, por lo que no existe una lista universal válida para todos ellos.

| Símbolo o notación | Nombre o función | Significado |
| --- | --- | --- |
| `a`, `b`, etc. | Caracteres literales. | Representan esos mismos caracteres. |
| `ab` | Concatenación, sin símbolo propio. | Primero `a` y después `b`. |
| `\|` | Alternancia. | Permite elegir entre el patrón de la izquierda y el de la derecha. |
| `(...)` | Agrupación. | Trata el contenido como una unidad; los paréntesis delimitan el grupo. |
| `[...]` | Clase de caracteres. | Reconoce un carácter perteneciente al conjunto indicado. |
| `-` dentro de una clase, entre extremos | Rango. | En `[a-z]`, incluye los caracteres desde `a` hasta `z`. |
| `*` | Cero o más repeticiones. | Permite que el elemento anterior no aparezca o se repita. |
| `+` | Una o más repeticiones. | Exige al menos una aparición del elemento anterior. |
| `?` | Elemento opcional. | Permite cero o una aparición del elemento anterior. |
| `{n}` | Repetición exacta. | Exige `n` apariciones del elemento anterior. |
| `{n,m}` | Repetición con límites. | Permite entre `n` y `m` apariciones del elemento anterior. |
| `{n,}` | Repetición con mínimo. | Exige al menos `n` apariciones del elemento anterior. |

Las llaves y la coma forman parte de la notación de los cuantificadores: en `a{2,4}` no representan caracteres del texto. El texto vacío tampoco requiere un símbolo literal dentro del patrón: es una cadena sin caracteres que algunos patrones pueden reconocer.
