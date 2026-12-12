# Introducción a las expresiones regulares

Una **expresión regular**, abreviada habitualmente como **regex**, es un patrón que describe qué textos cumplen una regla. El patrón se escribe mediante una sintaxis que el motor de expresiones regulares interpreta.

Para empezar, basta con distinguir tres elementos:

- **Patrón:** la regla que queremos comprobar.
- **Texto:** la entrada sobre la que comprobamos esa regla.
- **Motor:** el programa que interpreta el patrón y determina si el texto coincide.

## Primer paso: patrones literales

Un patrón literal representa exactamente los caracteres escritos, en el mismo orden. Por ejemplo, el patrón `sol` describe la secuencia formada por `s`, seguida de `o` y seguida de `l`.

Por ahora usaremos únicamente letras corrientes en los ejemplos. Más adelante estudiaremos los símbolos que tienen un significado especial y cómo representar esos símbolos literalmente.

## Qué significa coincidir

Hay que distinguir dos operaciones: comprobar si **todo el texto** coincide con el patrón y buscar una coincidencia **dentro del texto**. La respuesta puede cambiar según la operación elegida.

En la primera versión de este proyecto usaremos coincidencia completa: el patrón debe describir todo el texto, sin que sobren caracteres.

| Patrón | Texto | ¿Coincide por completo? | Motivo |
| --- | --- | --- | --- |
| `sol` | `sol` | Sí | Las letras y su orden coinciden. |
| `sol` | `sal` | No | La segunda letra es distinta. |
| `sol` | `so` | No | Falta la última letra. |
| `sol` | `soles` | No | Sobran letras al final. |
| `sol` | `el sol` | No | Sobran caracteres al principio. |

Una búsqueda dentro del texto sí podría encontrar `sol` en `el sol`. Esa operación queda fuera del alcance inicial del motor.

## Para qué sirve un patrón

Con estos patrones literales, comprobar una coincidencia completa equivale a comprobar que los dos textos sean iguales. Es un punto de partida pequeño para entender el motor.

Las expresiones regulares permiten también describir alternativas y repeticiones. Así, un solo patrón puede representar varios textos posibles. Estudiaremos esas reglas una por una después de comprender la coincidencia literal.

Estos ejemplos explican el comportamiento que queremos entender; no indican que el motor ya esté implementado. La elección de cómo procesar ASCII y Unicode sigue pendiente.
