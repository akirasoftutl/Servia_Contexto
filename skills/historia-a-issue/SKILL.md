---
name: historia-a-issue
description: Convierte una historia del MVP de Servia (MVP-01 a MVP-29) en issues de GitHub en los repos donde se programa (Servia_BE para la API, Servia_Movil para la app del cliente, Servia_UI para el panel del negocio), cada una con su rama, más su issue de QA, todas ligadas como sub-issues de su épica en Servia_Contexto. Úsala cuando pidan "sube la historia MVP-xx", "crea las issues del sprint N" o "pasa las historias a GitHub".
---

# Historia del MVP → issues por repo

Regla del equipo: **una issue = una rama = un PR, en el repo donde se programa.** Una historia que toca la API y una app se convierte en una issue por repo. Las épicas viven en `Servia_Contexto` y son el padre de todo.

## Documentos

Desde esta skill, la raíz de Servia_Contexto es `../../`; desde un repo de código, `../Servia_Contexto/`.

- `docs/mvp.md`: la historia (`### MVP-xx`), su épica (`## E1.` … `## E7.`), sus criterios y su **App** en las notas.
- `docs/arquitectura.md`: endpoints, colecciones y reglas técnicas, para escribir bien la parte de la API.
- `plantillas/issue.md` y `plantillas/issue-qa.md`: el formato del cuerpo.
- Ejemplos reales del formato: `akirasoftutl/Servia_BE#21`, `akirasoftutl/Servia_Movil#4` y `akirasoftutl/Servia_Movil#6`.

## Qué issues salen de cada historia

| App en `mvp.md` | Issues de historia | Issue de QA |
|---|---|---|
| Flutter | `Servia_BE` (API) + `Servia_Movil` (app del cliente) | `Servia_Movil` |
| PWA | `Servia_BE` (API) + `Servia_UI` (panel del negocio) | `Servia_UI` |
| Flutter y PWA | `Servia_BE` + `Servia_Movil` + `Servia_UI` | Una en `Servia_Movil` y otra en `Servia_UI` |
| Solo backend | `Servia_BE` | `Servia_BE` |

Si la historia no necesita cambios en la API (por ejemplo, algo solo visual), no se crea la issue de `Servia_BE`. Dilo al proponer.

Títulos:
- `[Historia] MVP-01 Registro de cliente (API)`
- `[Historia] MVP-01 Registro de cliente (app del cliente)`
- `[Historia] MVP-02 Registro de negocio (panel del negocio)`
- `[QA] MVP-01 Registro de cliente`

Etiquetas: `tipo: historia` + `área: backend` o `área: frontend`; QA lleva `tipo: qa` + `área: qa`.

## Cómo escribir cada issue

Sigue `plantillas/issue.md`. Lo importante es que **se entienda sin leer nada más**:

- **Qué hay que hacer:** 2 a 4 frases. Quién lo usa, qué pasa y para qué; cómo encaja la parte de este repo con la de los otros. Ejemplo: "La API recibe los datos, crea el usuario en Firebase Authentication y guarda su perfil con el tipo `cliente`. Después, la app inicia sesión".
- **Qué incluye:** solo lo de este repo. En la API: endpoints con su método y ruta, validaciones, códigos de respuesta y documentos de Firestore. En las apps: pantallas, campos, mensajes exactos y a dónde lleva cada acción.
- **Criterios de aceptación:** reparte los criterios de `mvp.md` entre los repos según a quién le tocan; no los copies todos en todas. Agrega las reglas (RN-xx).
- **Cómo probarlo:** pasos concretos. En la API, con Swagger (`/docs`) y la consola de Firebase. En las apps, con la API de `dev`.
- **Relacionado:** la épica, el enlace a la historia en `mvp.md`, de qué issues depende (la app depende de la API) y su QA.
- **Rama:** el nombre de la rama y los comandos **dentro del bloque `<details>`**. No pongas comandos fuera de ese bloque.

No cambies el sentido de los criterios de `mvp.md`. Si algo no cuadra con `docs/reglas-de-negocio.md` o `docs/decisiones.md`, avisa al PO.

## Pasos

1. **Identifica las historias:** `MVP-06`, varias, o "las del Sprint N" (tabla *Plan de sprints* de `mvp.md`).
2. **Evita duplicados:**
   ```bash
   for r in Servia_BE Servia_UI Servia_Movil; do gh issue list -R akirasoftutl/$r --state all --search "MVP-06 in:title" --json number,title; done
   ```
3. **Revisa la épica** en `Servia_Contexto` (`--search "[Épica] E2 in:title"`). Si no existe, créala con `tipo: épica` y un cuerpo con *Objetivo*, *Alcance* (Incluye: sus historias MVP-xx; No incluye: lo que quedó fuera del MVP en esa área) y *Cómo sabremos que está terminada*.
4. **Propón al usuario** la lista de issues: repo, título y un resumen de una línea de cada una. **Espera su confirmación.**
5. **Crea las issues** en este orden: primero la de la API, luego las de las apps y al final QA, para poder escribir los números de las dependencias. Como la sección *Rama* necesita el número, crea cada issue con un cuerpo provisional y después pon el cuerpo final:
   ```bash
   gh issue create -R akirasoftutl/<repo> --title "<título>" --label "tipo: historia" --label "área: backend" --body "En preparación."
   gh issue edit <num> -R akirasoftutl/<repo> --body-file <cuerpo-final.md>
   ```
6. **Liga todas como sub-issues de la épica** (sirven issues de otros repos; la API pide el `id` interno, no el número):
   ```bash
   HIJA_ID=$(gh api repos/akirasoftutl/<repo>/issues/<num> --jq .id)
   gh api -X POST repos/akirasoftutl/Servia_Contexto/issues/<num_epica>/sub_issues -F sub_issue_id=$HIJA_ID
   ```
   La épica se cierra sola cuando todas sus sub-issues estén cerradas (workflow `cerrar-padres.yml` del repo `.github`).
7. **Llena el tablero** de cada issue creada, con los IDs y comandos de `docs/tablero.md`:
   - **Sprint:** el de la tabla *Plan de sprints* de `mvp.md`.
   - **Prioridad:** **P0** la issue de la API (desbloquea a las apps), **P1** las de las apps, **P2** las de QA. Ajusta si la historia es urgente o depende de otra.
   - **Status:** *Backlog*; pasa a *Ready* en la planeación de su sprint.
   Si la issue todavía no llega al tablero, agrégala con `gh project item-add 1 --owner akirasoftutl --url <url>`.
8. **Reporta** los enlaces con la rama, el sprint y la prioridad de cada issue, y actualiza `docs/estado-del-proyecto.md` (skill `actualizar-contexto`).

## No hagas

- No crees issues de historia en `Servia_Contexto`: ahí solo van épicas, registros de sprint y tareas del PO.
- No crees "tareas" aparte para una historia. Si una issue pasa de 8 puntos, divídela en dos issues del mismo repo, cada una con su rama.
- No crees historias que no estén en `mvp.md` sin que el PO lo pida.
