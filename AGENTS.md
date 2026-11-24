# Servia: contexto para agentes

Lee esto antes de trabajar en cualquier repo de Servia. Aplica a cualquier agente (Claude Code, Codex, Copilot, Cursor u otro).

## El proyecto en 6 líneas

- **Servia** conecta negocios que ofrecen servicios con clientes que los reservan. Es un proyecto escolar de la UTL hecho con Scrum.
- **Cliente → app Flutter** (`Servia_Movil`). **Negocio → PWA React + Vite** (`Servia_UI`). **API → NestJS** (`Servia_BE`). **Firebase**: Auth, Firestore y Cloud Messaging.
- Solo la API escribe en Firestore. Las reglas de negocio viven en la API.
- El MVP son **29 historias (MVP-01 a MVP-29)**. Lo demás está fuera del MVP por ahora.
- Sprints de una semana (lunes a sábado). Sprint 0: 05/10/2026. Entrega: finales de noviembre de 2026.
- Product Owner: Jose Luis Uriel Zavala Zavala (`ZavalaUriel`). Scrum Master: Jonathan Brandon Gomez Deanda (`IDGS-803-23001507`).

## Dónde está cada cosa

Si trabajas desde otro repo, este repo suele estar clonado al lado, en `../Servia_Contexto/`.

| Necesitas | Lee |
|---|---|
| Qué se construye y para quién | `docs/producto.md` |
| Historias del MVP con criterios de aceptación, puntos, app y plan de sprints | `docs/mvp.md` |
| Reglas de negocio (RN-01 a RN-62) y ciclo de vida de una reserva | `docs/reglas-de-negocio.md` |
| Decisiones del PO (D1 a D11, T1 a T19) y pendientes | `docs/decisiones.md` |
| Stack, flujo entre piezas, el proyecto de Firebase, lo ya implementado en cada repo (cómo agregar un endpoint o una pantalla) y modelo de datos | `docs/arquitectura.md` |
| Equipo, repos, sprints y convenciones de Git | `docs/equipo-y-forma-de-trabajo.md` |
| Paso a paso para trabajar una issue: fetch, rama, commits, PR | `docs/flujo-de-trabajo-git.md` |
| El tablero: pestañas, campos Prioridad y Sprint, IDs y comandos | `docs/tablero.md` |
| Qué issues existen hoy, en qué sprint, con qué prioridad y de quién | `docs/estado-del-proyecto.md` |
| Términos y nombres en código | `docs/glosario.md` |
| Backlog completo con todas las historias originales | `docs/historias-de-usuario.md` |

## Reglas para agentes

1. **No reabras decisiones.** Lo que está en `docs/decisiones.md` ya lo decidió el PO. Si algo que te piden lo contradice, dilo y pregunta antes de hacerlo.
2. **Cita reglas y historias por ID** (`RN-41`, `MVP-18`, `HU-C53`) en issues, PR y comentarios de código importantes.
3. **No inventes alcance.** Si una petición cae fuera de las 29 historias del MVP, avisa que está fuera del MVP antes de construirla.
4. **Respeta el flujo de Git** (`docs/flujo-de-trabajo-git.md`): en los repos de código las ramas de issue (`feature/`, `fix/`, `chore/`, `docs/` + `numero-descripcion`) **salen de `dev` y su PR va hacia `dev`**, que es la rama por defecto y donde QA prueba; `main` solo recibe `dev` al cierre del sprint. En `Servia_Contexto` todo va contra `main`. Antes de crear la rama haz `git fetch` y `git pull --ff-only` de la base; commits `feat:`/`fix:`/`chore:`/`docs:`/`test:` en español y PR con `Closes #numero`. Nunca trabajes directo sobre `main` ni `dev`.
5. **Las issues viven en el repo donde se programan:** una issue = una rama = un PR. Una historia que toca la API y una app se divide en una issue por repo, más una de QA en el repo de la app; todas son sub-issues de su épica en `Servia_Contexto`. En `Servia_Contexto` solo van épicas, registros de sprint y tareas del PO. El cuerpo de cada issue sigue `plantillas/issue.md` (o `plantillas/issue-qa.md`): explica claramente qué hay que hacer, qué incluye, criterios, cómo probarlo, de qué depende, y deja los comandos de Git plegados en un bloque `<details>`.
6. **Toda issue nueva de historia, tarea o QA lleva en el tablero su *Sprint* y su *Prioridad*** (P0 Primero, P1 Después o P2 Al final). Cómo hacerlo: `docs/tablero.md`.
7. **Pide confirmación antes de cualquier acción en GitHub** (crear issues, PR, etiquetas o repos, comentar, fusionar).
8. **Todo en español:** textos de la app, issues, commits y documentación.
9. **Si algo cambia, actualiza el contexto.** Una decisión nueva o una regla corregida se refleja en `docs/` en el mismo cambio (skill `actualizar-contexto`).

## Lo que más se rompe

- **Doble reserva:** crear o confirmar una reserva siempre en una transacción que verifique que no hay traslape (RN-30, RN-40, RN-61).
- **Una Pendiente ya ocupa el horario** (RN-41). Se libera al rechazarse, vencer o cancelarse.
- **Vencimiento:** `venceEn = min(creadaEn + 2 h, inicio)`. Una Pendiente vencida no se acepta aunque la tarea programada no haya corrido (RN-57 a RN-59).
- **Reprogramar (T18, T19):** la reserva queda Pendiente (única vía de Confirmada a Pendiente) y no se alarga el plazo: Pendiente `min(venceEn original, nuevo inicio)`, Confirmada `min(ahora + 2 h, nuevo inicio)`.
- **Cancelación del cliente:** una Confirmada solo hasta 24 horas antes de la cita; una Pendiente en cualquier momento antes de la cita (RN-49, RN-50).
- **Tipo de cuenta:** la app Flutter solo acepta clientes y la PWA solo negocios (RN-09).
