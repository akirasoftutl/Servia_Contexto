# Equipo y forma de trabajo

## Equipo

| Integrante | GitHub | Rol |
|---|---|---|
| Jose Luis Uriel Zavala Zavala | `ZavalaUriel` | Product Owner/ Developer. QA de la app del cliente y API de las historias de la app |
| Jonathan Brandon Gomez Deanda | `IDGS-803-23001507` | Scrum Master/ Developer. QA del panel y de la API; en la app del cliente solo la parte de la app |
| Adrianna Michelle Galvan Rodriguez | `IDGS-803-23001358` | Developer |
| Jose Osvaldo Muñoz Olivares | `Osvaldogms23` | Developer |

## Repos

| Repo | Qué tiene | Qué issues van aquí |
|---|---|---|
| `Servia_Contexto` | Documentación, contexto y skills para agentes. Lo usa sobre todo el PO. | Épicas, registros de sprint y tareas del PO |
| `Servia_BE` | API en NestJS | Historias (parte de la API), tareas técnicas y errores de la API |
| `Servia_UI` | Panel del negocio (PWA con React + Vite) | Historias (parte del panel), QA del negocio, tareas y errores del panel |
| `Servia_Movil` | App del cliente (Flutter) | Historias (parte de la app), QA del cliente, tareas y errores de la app |
| `.github` | Plantillas, etiquetas, workflows y la guía de Scrum de la organización | Cambios a la configuración de la organización |

**Una issue = una rama = un PR, en el repo donde se programa.** Una historia del MVP que toca la API y una app se divide en una issue por repo (por ejemplo, MVP-01 es `Servia_BE#21` para la API y `Servia_Movil#4` para la app), más una issue de QA en el repo de la app. Todas son **sub-issues de su épica** en `Servia_Contexto`, y la épica se cierra sola cuando todas están cerradas. Todo llega solo al [tablero](https://github.com/orgs/akirasoftutl/projects/1), donde cada issue lleva su *Sprint* y su *Prioridad*; la pestaña *Mis issues* muestra lo de cada quien (detalle en [`tablero.md`](tablero.md)). Lo que existe hoy está en [`estado-del-proyecto.md`](estado-del-proyecto.md).

## Sprints

Sprints de **una semana, de lunes a sábado**. Plan completo en [`mvp.md`](mvp.md#plan-de-sprints).

| Sprint | Fechas | Historias |
|---|---|---|
| 0 | 05/10 – 10/10 | Trabajo técnico, sin historias |
| 1 | 12/10 – 17/10 | MVP-01, 02, 03, 06 |
| 2 | 19/10 – 24/10 | MVP-07, 08, 09, 10 |
| 3 | 26/10 – 31/10 | MVP-11, 12, 13, 14, 15, 16 |
| 4 | 02/11 – 07/11 | MVP-17, 18, 22 |
| 5 | 09/11 – 14/11 | MVP-19, 20, 23, 24, 25 |
| 6 | 16/11 – 21/11 | MVP-05, 21, 26, 28, 29 (el 16/11 es festivo) |
| 7 | 23/11 – 28/11 | Pruebas, corrección de errores, entrega y deseables (MVP-04, 27) |

| Reunión | Cuándo | Duración |
|---|---|---|
| Planeación | Lunes | 45 min |
| Daily | Lunes a sábado | 10 min (puede ser por mensaje) |
| Refinamiento | Miércoles | 30 min |
| Revisión y retrospectiva | Sábado | 45 min |

## Convenciones

Las reglas completas están en el repo `.github` ([SCRUM.md](https://github.com/akirasoftutl/.github/blob/main/SCRUM.md) y [CONTRIBUTING.md](https://github.com/akirasoftutl/.github/blob/main/CONTRIBUTING.md)). Resumen:

- **Issues:** siempre con plantilla (Historia, Tarea, Bug, QA, Épica o Sprint). Títulos: `[Historia] MVP-06 Registrar y editar el perfil del negocio (API)`, `[Historia] MVP-06 … (panel del negocio)`, `[QA] MVP-06 …`. El cuerpo sigue `plantillas/issue.md`: qué hay que hacer, qué incluye, criterios, cómo probarlo, relacionado y la rama con los comandos plegados.
- **Etiquetas:** `tipo: ...` la pone la plantilla; `área: ...` indica la parte del sistema; `bloqueado` si no puede avanzar. Estado, prioridad y puntos van en el tablero, no en etiquetas.
- **Ramas:** una por issue, `tipo/numero-descripcion-corta`, con el número de la issue en su repo. Ejemplo: `feature/21-registro-cliente`. Cada issue trae su rama en la sección *Rama*, con los comandos plegados; el paso a paso completo está en [`flujo-de-trabajo-git.md`](flujo-de-trabajo-git.md).
- **Commits:** en español, en presente, con prefijo: `feat:`, `fix:`, `chore:`, `docs:`, `test:`.
- **Ramas fijas:** en los repos de código, `main` (entregable, se actualiza al cierre de cada sprint) y `dev` (integración y QA, rama por defecto). En `Servia_Contexto` solo `main`.
- **Pull requests:** hacia `dev` en los repos de código (hacia `main` en `Servia_Contexto`), uno por issue, con `Closes #numero` y revisión de al menos otra persona. Al cierre del sprint se abre un PR `dev` → `main` por repo.
- **Ready:** historia con criterios de aceptación y estimada. Si pasa de 8 puntos se divide.
- **Done:** cumple los criterios, PR revisado y fusionado en `dev`, QA aprobado en `dev` y el PO la aceptó. Llega a `main` con el PR de cierre del sprint.
- **Idioma:** todo en español: issues, commits, documentación y textos de las apps.
