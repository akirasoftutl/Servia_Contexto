# Equipo y forma de trabajo

## Equipo

| Integrante | GitHub | Rol |
|---|---|---|
| Jose Luis Uriel Zavala Zavala | `ZavalaUriel` | Product Owner |
| Jonathan Brandon Gomez Deanda | `IDGS-803-23001507` | Desarrollo |
| Adrianna Michelle Galvan Rodriguez | `IDGS-803-23001358` | Desarrollo |
| Jose Osvaldo Muñoz Olivares | `Osvaldogms23` | Desarrollo |

- **Scrum Master:** por definir.
- La cuenta `IDGS-903-23001503` también es miembro de la organización; falta confirmar de quién es.

## Repos

| Repo | Qué tiene | Dónde se crean las issues |
|---|---|---|
| `Servia_Contexto` | Documentación, épicas e historias, contexto y skills para agentes | **Épicas e historias de usuario** |
| `Servia_BE` | API en NestJS | Tareas de backend, bugs |
| `Servia_UI` | PWA del negocio (React + Vite) | Tareas del panel web, bugs |
| `Servia_Movil` | App del cliente (Flutter) | Tareas de la app móvil, bugs |
| `.github` | Plantillas, etiquetas, workflows y la guía de Scrum de la organización | — |

Una historia vive en `Servia_Contexto` y sus tareas son **sub-issues** en el repo donde se programan. Todo llega solo al [tablero](https://github.com/orgs/akirasoftutl/projects/1).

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

- **Issues:** siempre con plantilla (Historia, Tarea, Bug, QA, Épica o Sprint). Títulos: `[Historia] MVP-06 Registrar y editar el perfil del negocio`, `[Tarea] MVP-06 Endpoint para guardar el perfil`.
- **Etiquetas:** `tipo: ...` la pone la plantilla; `área: ...` indica la parte del sistema; `bloqueado` si no puede avanzar. Estado, prioridad y puntos van en el tablero, no en etiquetas.
- **Ramas:** `tipo/numero-descripcion-corta`, con el número de la issue de la tarea. Ejemplo: `feature/12-registro-cliente`. El paso a paso (fetch, crear la rama, commits, PR) está en [`flujo-de-trabajo-git.md`](flujo-de-trabajo-git.md), y cada tarea lo trae ya lleno en su sección *Cómo trabajar esta issue*.
- **Commits:** en español, en presente, con prefijo: `feat:`, `fix:`, `chore:`, `docs:`, `test:`.
- **Ramas fijas:** en los repos de código, `main` (entregable, se actualiza al cierre de cada sprint) y `dev` (integración y QA, rama por defecto). En `Servia_Contexto` solo `main`.
- **Pull requests:** hacia `dev` en los repos de código (hacia `main` en `Servia_Contexto`), uno por issue, con `Closes #numero` y revisión de al menos otra persona. Al cierre del sprint se abre un PR `dev` → `main` por repo.
- **Ready:** historia con criterios de aceptación y estimada. Si pasa de 8 puntos se divide.
- **Done:** cumple los criterios, PR revisado y fusionado en `dev`, QA aprobado en `dev` y el PO la aceptó. Llega a `main` con el PR de cierre del sprint.
- **Idioma:** todo en español: issues, commits, documentación y textos de las apps.
