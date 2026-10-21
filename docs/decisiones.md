# Registro de decisiones

Decisiones del Product Owner que no se deducen del código. Antes de proponer algo que contradiga una de estas, pregunten al PO. Cuando se tome una decisión nueva, agréguenla al final con su fecha (skill `actualizar-contexto`).

## Producto y reglas (2026-10-04)

| # | Decisión | Estado | Reglas |
|---|---|---|---|
| D1 | Toda reserva nueva empieza en **Pendiente** y el negocio la acepta o la rechaza. No hay confirmación automática en el MVP. | Aprobada | RN-43, RN-55, RN-56 |
| D2 | Una reserva **Pendiente ya ocupa el horario**. Se libera si pasa a Rechazada, Rechazada por vencimiento o Cancelada. | Aprobada | RN-41, RN-61 |
| D3 | El negocio tiene **una sola agenda** y atiende **una reserva a la vez**. Una reserva ocupa de su hora de inicio a inicio + duración del servicio. Nada de horarios por servicio. | Aprobada | RN-26, RN-30 |
| D4 | El cliente **retira una Pendiente** en cualquier momento antes de la cita y **cancela una Confirmada hasta 24 horas antes**. El negocio solo cancela Confirmadas, antes de la cita y con motivo; las Pendientes las rechaza. | Aprobada (el PO fijó las 24 h) | RN-49, RN-50 |
| D5 | Una solicitud vence a las **2 horas o a la hora de inicio de la cita, lo que pase primero**. | Aprobada | RN-57, RN-58 |
| D6 | Un servicio **solo se elimina si nunca tuvo reservas**; si tuvo, se desactiva. | Se mantiene | RN-23, RN-24 |
| D7 | La **categoría es del negocio** y se elige de un **catálogo en la base de datos**. Sector: **Belleza y Bienestar Lifestyle**, con 5 categorías (catálogo en `docs/producto.md`). | Aprobada (el PO aprobó el sector el 06/10/2026) | RN-10 |
| D8 | La ubicación es la **dirección en texto**. Sin mapa en el MVP. | Se mantiene | RN-10 |
| D9 | Avisos **dentro de la app** y **push** con Firebase Cloud Messaging. Sin correos en el MVP, salvo recuperar la contraseña. | Se mantiene | RN-60 |
| D10 | El correo es único y **una cuenta es cliente o negocio, nunca los dos**. | Aprobada | RN-02, RN-09 |
| D11 | **Flutter es la app del cliente** y la **PWA es el panel del negocio**. | Aprobada | — |

## Técnicas y de equipo (2026-10-04)

| # | Decisión |
|---|---|
| T1 | Backend en **NestJS** (TypeScript). |
| T2 | **Firebase**: Authentication para el login, Firestore como base de datos y Cloud Messaging para push. |
| T3 | **Solo el backend escribe en Firestore.** Las apps leen y escriben a través de la API. Así las reglas de negocio viven en un solo lugar. |
| T4 | Sprints de **una semana, de lunes a sábado**. Sprint 0 del 05/10 al 10/10/2026; el cuatrimestre termina a finales de noviembre. |
| T5 | El MVP son las **29 historias** de `mvp.md`. Lo que queda fuera regresa al backlog si sobra tiempo. |
| T6 | Repos: `Servia_BE` (API), `Servia_UI` (PWA del negocio), `Servia_Movil` (Flutter del cliente) y `Servia_Contexto` (este repo: documentación, épicas, registros de sprint y contexto para agentes). |
| T7 | Ramas en los repos de código: **`main`** (entregable), **`dev`** (integración y QA, **rama por defecto**) y una rama **`feature/`**, **`fix/`** o **`chore/`** por issue, que sale de `dev` y regresa a `dev` con un PR. Al cierre de cada sprint, `dev` pasa a `main` con un PR, solo con lo que pasó QA. `Servia_Contexto` usa solo `main`. |
| T8 | **Las issues viven en el repo donde se programan:** una issue = una rama = un PR. Cada historia del MVP se divide en una issue por repo (API, app del cliente, panel del negocio) más una issue de QA en el repo de la app. Las épicas, los registros de sprint y las tareas del PO viven en `Servia_Contexto`. Las issues explican qué hay que hacer, qué incluye, criterios, cómo probarlo y de qué dependen, con los comandos de Git plegados (2026-10-04). |
| T9 | **Tablero (2026-10-04):** campo propio **Prioridad** (P0 Primero, P1 Después, P2 Al final) en lugar de *Priority*, que no se puede editar; campo **Sprint** con iteraciones semanales; la pestaña **Mis issues** va primero y **Sprint actual** muestra la semana en curso. Detalle: `docs/tablero.md`. |
| T10 | **Modelo de datos (2026-10-07):** el ID de cada negocio es el `uid` de su dueño; el campo `visible` decide qué negocios salen en la lista y la búsqueda; una reserva vencida queda en `rechazada_vencimiento`. Detalle en `docs/arquitectura.md` y `Servia_BE/docs/modelo-de-datos.md`. |
| T11 | **Reparto de QA y de la API de la app (2026-10-21):** `Servia_Movil` es solo la app (Flutter); la parte de servidor de sus historias va en `Servia_BE`. **Jonathan** hace el QA del panel y de la API y el front de `Servia_UI` y `Servia_Movil` cuando se le asigna. **Uriel** hace el QA de la app del cliente y, por defecto, la API de las historias de la app. **Adrianna** hace el panel y la API, no la app. Para repartir la carga por igual, el PO puede pasar issues sueltas entre ellos: en el Sprint 3, la API de MVP-11 y MVP-12 es de Adrianna, la de MVP-15 y MVP-16 de Osvaldo, y la app de MVP-15 y MVP-16 de Jonathan. Aplica desde el Sprint 2. |
