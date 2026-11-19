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
| T11 | **Reparto de QA y de la API de la app (2026-10-21):** **Jonathan** hace el QA del panel (`Servia_UI`) y de la API (`Servia_BE`) y, en `Servia_Movil`, solo la parte de la app (Flutter). **Uriel** hace el QA de la app del cliente y la parte de API (`Servia_BE`) de las historias de la app. Aplica desde el Sprint 2. |
| T12 | **Plan del Sprint 4 y reparto (2026-10-30):** el trabajo que se arrastró de los Sprints 2 y 3 pasa al Sprint 4, junto con la API de MVP-17 y de MVP-22. Para aliviar a Jonathan, **Uriel** toma la API del horario (`Servia_BE#35`), la app de MVP-15 y MVP-16 (`Servia_Movil#16` y `#18`) y las QA del panel; **Osvaldo** toma la API de MVP-11 y MVP-12 (`Servia_BE#36` y `#37`) y las pruebas con el emulador (`Servia_BE#38`). Jonathan conserva la app de MVP-13 y MVP-14, el panel del horario y una QA. MVP-18 completo, la app y la QA de MVP-17, y el panel y la QA de MVP-22 pasan al Sprint 5. Esto retrasa MVP-18 un sprint frente al plan de `mvp.md`. |
| T13 | **Domicilio con sugerencias y fotos del negocio (2026-11-01; fotos con Supabase el 2026-11-18):** **Autocompletado del domicilio:** con Google Places API (New); la llave vive solo en la API (`GOOGLE_PLACES_API_KEY`), nunca en el navegador; la dirección se sigue guardando como texto (respeta D8: sin mapa ni coordenadas); solo México y en español. **Fotos del negocio:** una portada y hasta 5 fotos de galería, guardadas en **Supabase Storage** (bucket público) y **no en Firebase Storage**; Firebase sigue para Authentication, Firestore y Cloud Messaging (T3). Las fotos se suben **por la API** con la service role key (`SUPABASE_SERVICE_ROLE_KEY`, solo en el servidor); el panel y la app nunca escriben en el bucket, igual que T3 con Firestore. JPEG, PNG o WebP de hasta 5 MB; se ven en el perfil del negocio en la app. Ambas quedan **fuera de las 29 historias del MVP**, en el Backlog con prioridad P2 y sin sprint. Detalle en `docs/arquitectura.md` (*Después del MVP*). |
| T14 | **Módulos nuevos del panel del negocio (2026-11-19):** el PO agrega cuatro módulos web fuera de las 29 historias, para el Sprint 7 (23–28/11) y solo si el MVP queda cerrado: **resumen de actividad** (HU-N73, N74, N76, N77, N78), **vista previa del perfil** (HU-N18), **clientes e historial por cliente** (HU-N62, N64) y **estadísticas** (HU-N110 a N114). Lo que se cuenta se calcula en la API (conteos agregados de Firestore y hora de México) y el panel solo lo muestra; las gráficas se hacen sin librería nueva. «Clientes atendidos» cuenta clientes con reservas Completadas (RN-51) y vale 0 hasta que exista MVP-27. Un negocio solo ve a los clientes que reservaron con él (RN-46). **No entran** las políticas de cancelación configurables (HU-N105 a N107), porque cambian D4 y RN-50 a RN-53. Ninguna historia del MVP cambia; los módulos quedan en el Backlog con prioridad P2 (épica E8, `Servia_Contexto#42`). |
