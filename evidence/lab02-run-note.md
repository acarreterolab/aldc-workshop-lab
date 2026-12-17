# Evidencia de una ejecución · Lab 02

- Tipo: directo.
- Fecha y hora: 17/12/2026; la revisión del paso 4 terminó a las 17:17 (hora local).
- Laboratorio y objetivo: Lab 02 · Plugin utilizable. Preparar, registrar y usar un plugin local que reutiliza la revisión de fechas del Lab 01.
- Commit o diff: rama `lab2`, creada desde `lab1` (`ea50394`). No cambia código AL.
- Contrato utilizado: `contract.es.md` y `templates/plugin` (ejemplo suministrado).
- Harness y destino de sesión: Claude Code, como en el Lab 01, con ALDC 1.1.10. El registro y el uso se hicieron con la CLI de Claude Code en el terminal (v2.1.347), porque la extensión de VS Code no tiene `/plugin` y no cargó los servidores MCP HTTP de plugins.
- Modelo: Claude Opus 5.5.
- VS Code / AL Language / ALTool: sin cambios desde el Lab 01. No se compiló.
- Entorno BC y runner, si aplica: no aplica. Es una revisión estática, no se ejecutaron tests.

## Adaptación a Claude Code

La plantilla `templates/plugin` sigue el formato Agent Plugins y trae el agente y el comando bajo `com.github.copilot/`. Se preparó el mismo contenido como plugin de Claude Code en la carpeta hermana `C:\Repositorios\review-dates-lab`:

| Plantilla | Plugin de Claude Code |
|---|---|
| `plugin.json.example` | `.claude-plugin/plugin.json` (`review-dates-lab` 0.2.0) |
| `skills/review-date-rules/SKILL.md.example` + `boundary-cases.md` | `skills/review-date-rules/` (mismo contenido) |
| `com.github.copilot/agents/followup-reviewer.agent.md.example` | `agents/followup-reviewer.md`, solo lectura: `Read, Grep, Glob, Skill` |
| `com.github.copilot/commands/review-followup.md.example` | `commands/review-followup.md` |
| `mcp.json.example` | `.mcp.json`: `microsoft-learn`, `type: http`, `https://learn.microsoft.com/api/mcp` |
| (no existe) | `.claude-plugin/marketplace.json`: marketplace local `review-dates-local` para poder instalarlo |

`claude plugin validate` dio el plugin por válido, con dos avisos que solo importan para el directorio público: falta un icono y una URL de privacidad.

## Observación

| Pregunta | Evidencia local o enlace | Interpretación y límite |
|---|---|---|
| Registro | `claude plugin marketplace add C:\Repositorios\review-dates-lab` y `claude plugin install review-dates-lab@review-dates-local`. `claude plugin list`: v0.2.0, `Read from: C:\Repositorios\review-dates-lab`, scope user, enabled. En `/plugin` → Installed aparece `review-dates-lab` (review-dates-local). | Equivale al «Install from Source» de VS Code. Queda en los ajustes de usuario, fuera del repo. `/plugin` en la extensión de VS Code responde «isn't available in this environment». |
| Duplicados | La skill, el agente y el comando locales del Lab 01 (`.claude/skills/review-date-rules/`, `.claude/agents/followup-reviewer.md`, `.claude/commands/review-followup.md`) se movieron a la carpeta hermana `C:\Repositorios\lab01-primitivas-reserva`. Se mantienen las reglas `.claude/rules/workshop-*.md` y ALDC. | Equivale a `Prepare-Lab02.ps1 -Action DisableLocal`, que solo sabe mover rutas `.github/`. Git muestra las cuatro rutas como eliminaciones; siguen en `lab1`. |
| Componentes cargados | En una sesión nueva tras recargar, el harness lista la skill `review-dates-lab:review-date-rules`, el comando `review-dates-lab:review-followup` y el agente `review-dates-lab:followup-reviewer` (Read, Grep, Glob, Skill). | El prefijo `review-dates-lab:` identifica el plugin como origen. No quedaba otra copia en el workspace. |
| MCP del plugin | `claude plugin list --json` lee la configuración: `review-dates-lab` → `microsoft-learn` (http, `https://learn.microsoft.com/api/mcp`). Pero ni `/plugin` → Installed (ALDC muestra sus 3 MCP debajo; review-dates-lab ninguno) ni `/mcp` ni `claude mcp list` muestran `plugin:review-dates-lab:microsoft-learn`. `/mcp` sí muestra `plugin:aldc:microsoft-docs` conectado, con 3 tools, y oculta los conectores de claude.ai con el aviso «hidden – same URL as your server 'plugin:aldc:microsoft-docs'». | El servidor del plugin está declarado pero no se carga. Lo más probable es que Claude Code lo descarte por tener la misma URL que el de ALDC: así trata, visiblemente, a los conectores. Para el nuestro no se vio ningún mensaje que lo confirme. **El MCP de Learn disponible es el de ALDC, no el del plugin.** |
| MCP en VS Code | En la extensión, `/mcp` solo lista `plugin:aldc:al-symbols-mcp` (stdio). No aparece ningún servidor HTTP de plugins, tampoco los de ALDC. | Por eso el paso 4 se hizo en la CLI del terminal. |
| Paso 4: skill | Respuesta del agente: «Origen: la skill review-date-rules del plugin review-dates-lab (v0.2.0, Laberit), que llega por el marketplace local review-dates-local. Ruta: `C:\Repositorios\review-dates-lab\skills\review-date-rules\SKILL.md`, con los casos límite en `boundary-cases.md`». También dice que la copia del proyecto figura como borrada en `git status`. | Origen coherente con la carga observada. Límite: la ruta es la que indica el agente. El plugin instalado se sirve desde la caché (`~\.claude\plugins\cache\review-dates-local\review-dates-lab\0.2.0`), que es una copia de esa carpeta. No se guardó la transcripción de herramientas (Ctrl+O). |
| Paso 4: Microsoft Learn | El agente consultó `System.WorkDate([Date])` (learn.microsoft.com/…/methods-auto/system/system-workdate-method). Devuelve o fija la fecha de trabajo de la sesión; si se fija con `Today` o `0D`, sigue la fecha del calendario. | Por la observación anterior, la única herramienta de Learn conectada era `plugin:aldc:microsoft-docs`. **No se atribuye al plugin `review-dates-lab`.** Límite: no se guardó el nombre exacto de la herramienta llamada. |
| Paso 4: revisión | Tabla C01–C06 contra `App/src/CustomerFollowUpMgt.Codeunit.al:6-17`, todo «no ejecutado» (revisión estática). La referencia es explícita: no hay `WorkDate()`, `Today()` ni escrituras en la función. | Coincide con lo que se observó al ejecutar en el Lab 01 (C01–C10 pasan). Esta revisión no ejecuta nada. |
| Archivos modificados | Ningún fichero AL. En el repo: las cuatro eliminaciones de primitivas locales y esta nota. | La revisión del paso 4 no modificó archivos. |

### Hallazgos de la revisión (paso 4)

1. **`GetReviewStatus` sin discrepancias.** Compara dos `Date` en el orden del contrato (vacía → anterior → igual → posterior). Conserva la firma, el ID 71200 y los ayudantes.
2. **`cases.csv` describe el starter.** La columna `starter_expected` da C02, C03 y C04 como fallidos, que era lo que pasaba antes del Lab 01. No es un defecto. No se toca, por regla del lab.
3. **Fuera de alcance:** `MarkReviewed` (líneas 25-30) sigue lanzando `Error('Workshop action pending implementation.')`. C11 y C12 quedan para el Lab 05.
4. **Observación menor, sin corrección:** si el usuario escribe una fecha de cierre en *OW Next Review Date*, el error salta en `GetReviewStatus`, llamada desde `OnValidate` (`CustomerFollowUp.PageExt.al:21-24`). En la práctica se rechaza, como pide el contrato.

Relación con WorkDate: `GetReviewStatus` recibe la fecha en `AsOfDate` y no lee `WorkDate()`. La ficha le pasa `WorkDate()` (`CustomerFollowUp.PageExt.al:63` y `:49`). El estado depende de la fecha de trabajo de la sesión y no del reloj, y los tests son deterministas con fechas fijas. Según Learn, `WorkDate()` no devuelve `0D`, así que el error de referencia vacía protege a otros llamantes, como C05.

## Resultado

El plugin se preparó, se registró y se usó: la skill, el comando y el agente vienen de `review-dates-lab`, y la revisión no encontró defectos en `GetReviewStatus`. La consulta real a Microsoft Learn se hizo con el MCP de ALDC (`plugin:aldc:microsoft-docs`). El `microsoft-learn` del plugin está declarado pero no se carga, porque comparte URL con el de ALDC. Es justo el caso del aviso de la guía de no atribuir el origen de un MCP al plugin sin comprobarlo.

Sin ejecutar: compilación y tests (la revisión es estática), y la transcripción detallada de herramientas (Ctrl+O) con el nombre exacto de la herramienta MCP llamada.

## Siguiente acción

- Si se quiere probar el MCP del propio plugin: desactivar temporalmente `plugin:aldc:microsoft-docs` en `/plugin`, repetir la consulta de Learn y volver a activarlo.
- Para volver a las primitivas locales: desinstalar el plugin (`claude plugin uninstall review-dates-lab@review-dates-local`) y devolver las cuatro rutas desde `C:\Repositorios\lab01-primitivas-reserva`.
- Lab 03.
