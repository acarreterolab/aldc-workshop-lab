---
description: "Convenciones de Laberit (BizApps BC) para trabajar con ALDC: idioma, publisher, prefijos, rangos de ID y entornos. Regla de la capa de Laberit; path-scoped."
paths: ["**/*.al", "**/app.json"]
---

# Convenciones de Laberit (BizApps BC)

Estas reglas completan las de ALDC; no las sustituyen. Si chocan con `al-naming-conventions`, mandan las de ALDC salvo en lo que aquí se concreta (prefijo, rangos de ID y publisher).

1. **Idioma.** Las especificaciones, las notas de entrega, las descripciones de PR y las respuestas al equipo van en **español**. Los nombres de objetos y variables siguen `al-naming-conventions`.
2. **Publisher.** En el `app.json` de las apps nuevas, `publisher` es `Laberit Sistemas, S.L.`. No lo cambies en una app existente sin que lo pida el responsable.
3. **Prefijo de objetos.** Úsalo según el bloque `## Laberit` del `CLAUDE.md` del proyecto (campo `Prefijo de objetos`).
   - Si no hay prefijo declarado, **pregunta**; no lo inventes.
   - En los repositorios del proyecto de Azure DevOps **DatanetBC** (soluciones horizontales comunes) el prefijo es `DTN`, reservado con Microsoft para el Marketplace.
   - En las unidades de negocio (UN) el prefijo lo decide cada UN y puede variar por cliente, proyecto, repositorio o extensión.
4. **Rangos de ID de objeto.**
   - Respeta el `idRanges` del `app.json` de la extensión.
   - **No uses el rango 60000..99999** en una extensión de una UN: está reservado para DatanetBC.
   - Las extensiones comunes de DatanetBC tienen sus rangos establecidos. Si necesitas asignar o ampliar una nueva numeración, pregunta antes al usuario.
   - En las UN, el rango de cada extensión o repositorio lo decide la UN y debe constar en su `app.json`.
5. **Nunca publiques en producción.** No escribas URLs de entorno ni credenciales en ficheros del repositorio.
6. **Repositorios comunes (DatanetBC).** Son soluciones horizontales que mantenemos entre todos, con responsables técnicos y funcionales concretos.
7. **Nomenclatura y organización de ficheros.**
   - Lo habitual es un fichero por objeto, agrupado en carpetas por tipo de objeto. Si el repositorio ya sigue esa estructura, **respétala**.
   - En esos repositorios se usa la extensión CRS de VS Code para renombrar y organizar los ficheros al guardar. Su configuración en `settings.json` es:

     ```jsonc
     {
       // Sustituye PREFIX por el prefijo del proyecto.
       // Recomendación: no uses "_" en el prefijo si vas a crear un campo en la tabla "Application Area Setup".
       "CRS.ObjectNamePrefix": "PREFIX ",
       "CRS.ExtensionObjectNamePattern": "<Prefix><BaseNameShort>",
       "CRS.FileNamePatternExtensions": "<ObjectNameShort>.<ObjectTypeShortPascalCase>.al",
       "CRS.FileNamePattern": "<ObjectNameShort>.<ObjectTypeShortPascalCase>.al",
       "CRS.OnSaveAlFileAction": "Reorganize"
     }
     ```

   - Si el repositorio es nuevo, o las extensiones están organizadas en carpetas por funcionalidad, usa esa misma estructura.
