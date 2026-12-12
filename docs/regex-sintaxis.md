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
