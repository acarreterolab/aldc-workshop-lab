# Evidencia de una ejecución · Lab 01

- Tipo: directo.
- Fecha y hora: 17/12/2026; C01–C06 a las 13:09, C01–C12 a las 13:18 (hora local).
- Laboratorio y objetivo: Lab 01 · Contrato y contexto. Completar `GetReviewStatus` con las reglas explícitas del contrato.
- Commit o diff: sobre `2a2a472` (rama `lab1`), commit de cierre `d0b9d4a`. Diff de código: `App/src/CustomerFollowUpMgt.Codeunit.al`, procedimiento `GetReviewStatus` (+7/−2 líneas).
- Contrato utilizado: `contract.es.md` (contrato docente v1) y `cases.csv`.
- Harness y destino de sesión: Claude Code (extensión de VS Code) con el plugin ALDC 1.1.10 y aldc-verify 1.0.1. Todo el laboratorio se hace con Claude Code.
- Modelo: Claude Opus 5.5.
- VS Code / AL Language / ALTool: AL Language 18.1.2842859 (alc 18.1.43.24897) con .NET Runtime 10.0.16.
- Entorno BC y runner, si aplica: sandbox BC del participante con símbolos 29.1 (las apps declaran BC 28 y runtime 16). Explorador de tests integrado de AL, perfil Publish & Run. Extensiones instaladas comprobadas en Extension Management: Lab1 y Lab1-Test 1.0.0.0, más otra extensión del entorno que no tiene relación con el lab.

## Observación

| Pregunta | Evidencia local o enlace | Interpretación y límite |
|---|---|---|
| Contexto descubierto/cargado | El agente leyó explícitamente: `contract.es.md`, `cases.csv`, `Test/src/FollowUpTests.Codeunit.al` (C01–C06), las convenciones del taller (hoy en `.claude/rules/workshop-project.md` y `.claude/rules/workshop-al.md`) y la skill `review-date-rules` (`SKILL.md` y `boundary-cases.md`). Las reglas ALDC de `.claude/rules/` las cargó el harness al editar el `.al`. | Al cerrar el lab, las primitivas generadas por `Prepare-Lab01.ps1` se pasaron a formato Claude Code: reglas `.claude/rules/workshop-*.md`, skill `.claude/skills/review-date-rules/`, subagente de solo lectura `.claude/agents/followup-reviewer.md` y comando `/review-followup` (`.claude/commands/`). Que existan no significa que se carguen: hay que comprobarlo en una sesión nueva. |
| Herramienta invocada y retorno | `tools/Test-Lab01.ps1`: todo PRESENTE salvo `aldc.yaml` (FALTA, viene del preflight). `tools/Prepare-Lab01.ps1`: 6 primitivas copiadas. `aldc-verify` (L1 y L2): App y Test con 0 errores y 0 warnings del compilador. | La primera compilación devolvió `tool-failure` (alc necesitaba .NET 10). Se instaló .NET Runtime 10.0.16 y se repitió. Los warnings de analizador (AA0215×6, AA0073×1) son del starter y ninguno está en el código cambiado. |
| Cambio realizado | `GetReviewStatus`: `0D` → Unscheduled; menor que la referencia → Overdue; igual → DueToday; mayor → Scheduled. Se conservan `CheckRequiredDate(AsOfDate)` y `CheckOptionalDate(NextReviewDate)`. | `MarkReviewed`, los tests, `cases.csv` y los ficheros gestionados por ALDC no se tocan. El participante cambió además `id`, `name` y `publisher` en los dos `app.json`, de forma coherente, para tener su propia identidad en la sandbox. |
| Comprobación ejecutada | El participante ejecutó C01–C06 y después C01–C12 con Publish & Run en Test Explorer. El log confirma la publicación de `Laberit Sistemas, S.L._Lab1-Test_1.0.0.0.app`. | El nombre "October Workshops Follow-up Tests" del log y de Test Results lo pone la extensión AL de VS Code a partir de la identidad anterior. Extension Management confirma que lo instalado es Lab1 / Lab1-Test. |

| Paso 5: archivos presentes | `git diff 2a2a472 d0b9d4a`: no hay `.github/copilot-instructions.md` en el repo y no se ha tocado; `CLAUDE.md` solo tiene el bloque ALDC que añadió la inicialización. Existen `.claude/rules/workshop-al.md` (`paths: **/*.al`) y `.claude/rules/workshop-project.md` (sin `paths`, se carga siempre). | Es el equivalente en Claude Code de `.github/instructions/workshop-*.instructions.md`. Que estén presentes no prueba que se apliquen. |
| Paso 5: contexto aplicado | Sesión nueva, panel *Instructions* (`/memory`) al empezar: `./CLAUDE.md` (Project instructions) y `.claude/rules/workshop-project.md`. No aparece ninguna de las 11 reglas con `paths:` (`workshop-al.md`, `al-*.md`, `laberit-convenciones.md`). En la sesión de cierre, el harness registró el subagente `followup-reviewer` con las herramientas Read, Grep, Glob y Skill, la skill `review-date-rules` y el comando `/review-followup`. `/agents` ya no existe en esta versión de Claude Code. Tras pedir que leyera `App/src/CustomerFollowUpMgt.Codeunit.al`, el agente dijo tener cargadas, entre otras, `al-performance`, `al-security`, `laberit-convenciones` y `workshop-al` ("al leer el `.al`"). Dijo que no se cargaron `al-agent-toolkit` ni `al-testing`. El panel *Instructions* siguió mostrando solo `CLAUDE.md` y `workshop-project.md`. | Al empezar solo se aplica lo que no tiene `paths:`. Las reglas con ruta entran al tocar un fichero que coincide, y no entran las que no coinciden, como se esperaba. Límites: la carga de las reglas con ruta solo consta por lo que dice el agente (el panel lista lo que se carga al arrancar, no lo que entra después), la captura solo muestra parte de la tabla y no se ejecutó el ALDC Doctor. El agente señaló, sin cambiar nada, `Label` sin `Comment` y un `Error('Workshop action pending implementation.')` literal. Vienen del starter y quedan fuera del Lab 01 (el segundo desaparece con `MarkReviewed` en el Lab 05). |

### Casos

| Caso | Esperado | Observado (ejecución del participante) |
|---|---|---|
| C01 próxima vacía | Unscheduled | pasa |
| C02 14/10 vs 15/10 | Overdue | pasa |
| C03 15/10 vs 15/10 | DueToday | pasa |
| C04 16/10 vs 15/10 | Scheduled | pasa |
| C05 referencia vacía | error de referencia | pasa |
| C06 fecha de cierre | error de fecha de cierre | pasa |
| C07 revisión vacía | error de referencia | pasa |
| C08 15/10/2026 + 30 | 14/11/2026 | pasa |
| C09 31/01/2024 + 30 | 01/03/2024 | pasa |
| C10 15/12/2026 + 30 | 14/01/2027 | pasa |
| C11 revisar dos veces | mismas fechas, nombre conservado | falla: "Workshop action pending implementation." |
| C12 persistencia | fechas persistidas | falla: "Workshop action pending implementation." |

## Resultado

El resultado de C01–C12 es 10/12, el que espera la guía. C02, C03 y C04 fallaban en el starter y ahora pasan con el cambio de `GetReviewStatus`. C11 y C12 fallan porque `MarkReviewed` sigue sin implementar a propósito (Lab 05). Es lo esperado, no un defecto del Lab 01.

El agente compiló con aldc-verify, pero no ejecutó ningún test. Todas las ejecuciones las hizo el participante en la sandbox. La compilación y los analizadores no dicen nada sobre las reglas de negocio; eso lo cubren los tests anteriores.

El paso 5 se hizo en una sesión nueva: ver las filas "Paso 5" de la tabla de observación.

Sin ejecutar: la comprobación funcional en Customer Card (WorkDate desde la interfaz) y el ALDC Doctor.

## Siguiente acción

- El commit «docs: cerrar Lab 01» incluye el cambio de código, los `app.json` con la identidad del participante, la inicialización de ALDC (`.claude/rules/`, `.claude/plans/memory.md`, `CLAUDE.md`), las primitivas del taller en `.claude/` y esta nota. Quedan fuera los `launch.json` y `rad.json` locales y el borrado de los `launch.json.example`.
- Lab 05: implementar `MarkReviewed` para cerrar C11 y C12.
