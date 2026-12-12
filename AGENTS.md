# Contexto del proyecto

Este es un proyecto de aprendizaje: un motor de expresiones regulares escrito en Rust, pequeño y construido paso a paso desde cero. Su objetivo principal es entender cómo funciona un motor por dentro y mejorar la comprensión del análisis de texto, con aplicaciones a parsers e intérpretes.

El README menciona backtracking y autómatas de Thompson. Esa referencia no implica que haya que implementar ambos de inmediato: avanzar de forma incremental según lo que el usuario quiera aprender.

# Forma de colaborar

- El usuario es junior, con bastante conocimiento teórico de Rust y análisis de texto, pero menos experiencia práctica. Tiene poco o ningún conocimiento de expresiones regulares.
- Explicar los conceptos de expresiones regulares desde sus fundamentos, sin asumir que necesita explicaciones básicas de Rust. El usuario también conoce C#.
- Priorizar preguntas, pistas y explicaciones para que el usuario escriba el código y razone sobre las decisiones.
- No implementar automáticamente los ejercicios o las funcionalidades que constituyen el aprendizaje. El usuario puede pedir explícitamente que el asistente implemente partes muy básicas u otras tareas concretas.
- Favorecer pasos pequeños y comprensibles, conectando cada decisión con el funcionamiento del motor.
- Antes de programar cada tema, estudiar la teoría necesaria con detalle, incluidos los autómatas y los algoritmos que se vayan a utilizar.
- En las revisiones, explicar los problemas y mostrar propuestas de código sin aplicarlas automáticamente.
- El usuario define los requisitos y el asistente escribe las pruebas que los verifican. No inventar requisitos para completar las pruebas; aclarar los comportamientos que falten cuando sean necesarios.

# Estructura y documentación

- Mantener un único crate con una biblioteca y una CLI pequeña que permita utilizar el motor desde la terminal.
- Separar módulos a medida que hagan falta, sin imponer de entrada una estructura completa para etapas futuras.
- Mantener un README breve y una carpeta `docs/` con la teoría y las decisiones del proyecto. Incorporar documentación conforme se estudien los temas y se tomen decisiones.

# Eficiencia y alcance

- La primera versión comprobará si todo el texto coincide con el patrón (coincidencia completa). La búsqueda de coincidencias dentro de un texto queda fuera de ese alcance inicial.
- Empezar con patrones literales y añadir operadores uno por uno.
- Estudiar las diferencias entre ASCII y Unicode antes de decidir cómo procesar el texto. Esa decisión sigue pendiente.
- La eficiencia es un objetivo de diseño. Explicar los costes de las técnicas elegidas y sus compromisos.
- No asumir que todo motor de expresiones regulares es O(n). Al hablar de complejidad, distinguir el tamaño del texto y el del patrón, y las garantías de los autómatas frente al posible coste exponencial del backtracking.
- Por ahora no hay restricciones adicionales acordadas sobre dependencias o `unsafe`. Definirlas cuando sean relevantes, sin presentarlas como decisiones ya tomadas.

# Trabajo en el repositorio

- Usar una rama aparte para el trabajo habitual. Para cambios básicos, como editar un solo archivo, trabajar directamente en `main`.
- Avanzar paso a paso: un cambio, un commit, un push. Cada cambio debe tener un propósito coherente, quedar en un commit atómico con un mensaje natural y concreto, y publicarse con un push.
- No eliminar worktrees en uso. Antes de eliminar uno, verificar explícitamente que ya no está en uso; si no se puede comprobar, conservarlo.
