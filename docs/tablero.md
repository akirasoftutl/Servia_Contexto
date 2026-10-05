# Tablero del equipo

El tablero es el proyecto **@AkiraSoft** de la organización: https://github.com/orgs/akirasoftutl/projects/1 (número **1**). Recibe solo las issues de todos los repos (workflow *Agregar issues al tablero* del repo `.github`). Hay una explicación con capturas para el equipo en `fuentes/Guia_GitHub_Servia.pdf`.

## Pestañas

| Pestaña | Diseño | Filtro | Para qué |
|---|---|---|---|
| **Mis issues** (primera, se abre al entrar) | Tablero por Status | `assignee:@me is:open -label:"tipo: épica" -label:"tipo: sprint"` | Lo que tiene asignado quien la ve, ordenado por Prioridad. |
| **Backlog** | Tablero por Status | — | Todo lo abierto. |
| **Priority board** | Tablero por Status, agrupado por *Priority* | — | Herencia de la plantilla original; no se usa porque *Priority* está vacío. |
| **Sprint actual** | Tablero por Status | `sprint:@current is:open -label:"tipo: épica" -label:"tipo: sprint"` | Todo el equipo, la semana en curso. Cambia sola cada lunes; los domingos sale vacía. |
| **Team items** | Tabla agrupada por Status | — | Vista de tabla de todo. |
| **Roadmap** | Línea de tiempo | — | Fechas. |

Si alguien cambia el filtro de una pestaña aparecen **Discard** y **Save**. Solo se guarda con *Save*, y el cambio aplica para todos.

## Campos

| Campo | Tipo | Valores | Quién lo llena |
|---|---|---|---|
| **Status** | Selección | Backlog · Ready · In progress · In review · Done | Quien trabaja la issue. *Done* es automático al fusionar con `Closes #`. |
| **Prioridad** | Selección (campo propio del tablero) | **P0 Primero** (bloquea a otras o es lo más urgente) · **P1 Después** (trabajo principal) · **P2 Al final** (puede esperar: QA, integración continua) | PO en la planeación |
| **Sprint** | Iteración de 7 días | Sprint 0 (05/10/2026) … Sprint 7 (23/11/2026) | PO en la planeación |
| **Estimate** | Número | Puntos 1, 2, 3, 5, 8 | Equipo en la planeación |
| *Priority* | Campo de issues de la organización | Sin opciones | **No se usa.** Viene de la configuración de issues de la organización y no se puede editar desde el tablero. |

Columnas con límite: *In progress* tiene límite de 3 en la pestaña *Backlog*.

### Cómo se asigna la prioridad

- **P0:** desbloquea a otras issues (Firebase, el sector, la parte de API de una historia) o es urgente.
- **P1:** el trabajo principal del sprint (proyectos base, pantallas, la mayoría de historias).
- **P2:** lo que depende de que otras terminen o cierra el sprint (integración continua, QA).

## Manejarlo por API

Se necesita el permiso `project` en `gh` (`gh auth refresh -s project`; ya lo tiene la sesión del PO).

| Qué | ID |
|---|---|
| Proyecto | `PVT_kwDOFAE0x84BlGUm` |
| Campo Status | `PVTSSF_lADOFAE0x84BlGUmzhj0dI4` · Backlog `f75ad846` · Ready `61e4505c` · In progress `47fc9ee4` · In review `df73e18b` · Done `98236657` |
| Campo Prioridad | `PVTSSF_lADOFAE0x84BlGUmzhkZgQY` · P0 Primero `2535c87d` · P1 Después `4d039b09` · P2 Al final `0725215e` |
| Campo Sprint | `PVTIF_lADOFAE0x84BlGUmzhkZgPU` · Sprint 0 `074d7388` · Sprint 1 `5223de8d` · Sprint 2 `5cad9e09` · Sprint 3 `8e454594` · Sprint 4 `c45d0e5b` · Sprint 5 `cd3a05f9` · Sprint 6 `6ba8e2b1` · Sprint 7 `4598c052` |
| Campo Estimate | `PVTF_lADOFAE0x84BlGUmzhj0djk` |

Si algún ID deja de funcionar, vuelve a leerlos con `gh project field-list 1 --owner akirasoftutl --format json`.

**Leer el tablero:**
```bash
gh project item-list 1 --owner akirasoftutl --limit 200 --format json \
  --jq '.items[] | "\(.sprint.title // "-") | \(.prioridad // "-") | \(.status) | \(.content.repository) #\(.content.number) \(.title)"'
```

**Poner Sprint, Prioridad y Status a una issue.** Primero se obtiene el id del elemento en el tablero (`PVTI_…`). Si la issue es nueva y todavía no llega, se agrega con `gh project item-add 1 --owner akirasoftutl --url <url-de-la-issue>`, que también devuelve su id.
```bash
ITEM=$(gh project item-list 1 --owner akirasoftutl --limit 200 --format json \
  --jq '.items[] | select(.content.url=="https://github.com/akirasoftutl/Servia_BE/issues/21") | .id')
P=PVT_kwDOFAE0x84BlGUm
gh project item-edit --id $ITEM --project-id $P --field-id PVTIF_lADOFAE0x84BlGUmzhkZgPU --iteration-id 5223de8d            # Sprint 1
gh project item-edit --id $ITEM --project-id $P --field-id PVTSSF_lADOFAE0x84BlGUmzhkZgQY --single-select-option-id 2535c87d   # P0 Primero
gh project item-edit --id $ITEM --project-id $P --field-id PVTSSF_lADOFAE0x84BlGUmzhj0dI4 --single-select-option-id 61e4505c   # Ready
```

**Vistas:** se pueden crear y editar con GraphQL (`createProjectV2View`, `updateProjectV2View`, `deleteProjectV2View`): nombre, diseño (`BOARD_LAYOUT`, `TABLE_LAYOUT`, `ROADMAP_LAYOUT`), filtro y campos visibles. **No** se puede por API: el orden (*Sort by*), la agrupación, el orden de las pestañas ni los límites de columna; eso se hace en la página.

## Lo que el PO hace en el tablero cada semana

1. **Lunes, planeación:** las issues del sprint pasan a *Ready* con su *Sprint*, *Prioridad* y *Estimate*; cada quien se asigna las suyas.
2. **Durante la semana:** cada quien mueve sus tarjetas; *Done* llega solo al fusionar.
3. **Sábado, cierre:** lo que no se terminó se mueve al siguiente *Sprint*.
