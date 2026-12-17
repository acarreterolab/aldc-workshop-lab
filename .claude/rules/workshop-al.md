---
description: "Alcance y evidencia del incremento AL del taller Customer Follow-up."
paths: ["**/*.al"]
---

# Alcance y evidencia del incremento AL

Usa la especificación aprobada del incremento como fuente del comportamiento de negocio. Conserva la versión de aplicación, el runtime, el rango de objetos y la nomenclatura del starter, salvo que la tarea los cambie de forma explícita.

Usa objetos de extensión y puntos de integración soportados al trabajar con objetos estándar de Business Central. Mantén el trabajo dentro del incremento acordado.

Al entregar, indica los ficheros cambiados y los comandos de compilación o test realmente ejecutados, con su resultado. Anota aparte las comprobaciones no ejecutadas.

En Customer Follow-up, obtén WorkDate en la interfaz y pasa una fecha de referencia explícita a la función de estado. Aplica las reglas aprobadas de días naturales y de repetición de la acción. Mantén la lógica de negocio en la codeunit y verifica las fechas persistidas tras la acción.
