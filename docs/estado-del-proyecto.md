# Estado del proyecto

Foto del **domingo 04/10/2026**, un día antes de empezar el Sprint 0 (asignaciones, proyectos base y Firebase actualizados el mismo día). Actualizada el **lunes 05/10/2026**: Adrianna y Osvaldo aceptaron la invitación y ya tienen sus issues asignadas, y Jonathan quedó como Scrum Master. Actualizada el **miércoles 07/10/2026**: el PO ajustó el modelo de datos de Jonathan (`Servia_BE#27`). Actualizada el **miércoles 21/10/2026**: cierre del Sprint 1 y nuevo reparto de QA (T11). Actualizada el **viernes 30/10/2026**: plan del Sprint 4 (T12). Sirve para que un agente o alguien nuevo sepa qué existe sin recorrer GitHub. Para el estado en vivo, consulta el tablero (`docs/tablero.md`). Actualiza este archivo en cada cierre de sprint con la skill `actualizar-contexto`.

## Organización y repos

| Repo | Visibilidad | Rama por defecto | Ramas fijas | Contenido hoy |
|---|---|---|---|---|
| `Servia_BE` | Privado | `dev` | `main`, `dev` | Proyecto base de NestJS (PR #25) y guía de Firebase en `docs/firebase.md` (PR #26), ya en `dev`. Detalle en `docs/arquitectura.md`. |
| `Servia_UI` | Privado | `dev` | `main`, `dev` | Proyecto base de la PWA (PR #12), ya en `dev`. Detalle en `docs/arquitectura.md`. |
| `Servia_Movil` | Privado | `dev` | `main`, `dev` | Solo `README.md`. El proyecto base es la issue #1. |
| `Servia_Contexto` | Privado | `main` | `main` | Este repo. |
| `.github` | Público | `main` | `main` | Plantillas de issues, etiquetas, guía de Scrum y 3 workflows: *Agregar issues al tablero*, *Sincronizar etiquetas* y *Cerrar historias y épicas terminadas*. |

Antes se llamaban `Servio_UI` y `AkiraSoft_BE`; GitHub redirige los nombres viejos.

**Equipo en GitHub:**
- Miembros: `ZavalaUriel` (PO), `IDGS-803-23001507` (Jonathan), `IDGS-803-23001358` (Adrianna), `Osvaldogms23` (Osvaldo) y `IDGS-903-23001503`. Adrianna y Osvaldo aceptaron la invitación el 05/10/2026; no hay invitaciones pendientes.
- Adrianna y Osvaldo entraron con rol **admin** de la organización. Si deben ser solo miembros, cambiarlo en *People*.
- Aún no existen los equipos `product-owner`, `scrum-master` y `desarrollo` (`scripts/crear-equipos.sh` del repo `.github`).

**Restricción del plan Free:** `main` y `dev` no se pueden proteger porque los repos son privados. No subir directo a esas ramas es un acuerdo del equipo.

## Sprint 0 (05/10 – 10/10): trabajo técnico

Registro: `Servia_Contexto#3`. Ya están en *Done* `Servia_BE#17`, `Servia_BE#20`, `Servia_UI#3`, `Servia_Contexto#4` y `Servia_Contexto#5`. `Servia_BE#19` tiene su PR abierto; las demás, en *Ready*.

| Prioridad | Issue | Tarea | Responsable |
|---|---|---|---|
| P0 | `Servia_BE#20` | Crear el proyecto de Firebase — **Done**, PR #26 | ZavalaUriel |
| P0 | `Servia_Contexto#5` | Elegir el sector y su catálogo de categorías (D7) — **Done**: Belleza y Bienestar Lifestyle, aprobado por el PO el 06/10/2026 | ZavalaUriel, Jonathan |
| P0 | `Servia_Contexto#4` | Elegir al Scrum Master — **Done**: Jonathan, 05/10/2026 | ZavalaUriel, Jonathan |
| P1 | `Servia_BE#19` | Diseñar el modelo de datos en Firestore — **PR #27 abierto**. Jonathan lo subió el 07/10; el PO lo ajustó ese mismo día (commit `c1bdae9`) y le dejó un comentario con los cambios. Falta que Jonathan lo revise y se fusione | Jonathan |
| P1 | `Servia_BE#17` | Proyecto base de NestJS — **Done**, PR #25 | ZavalaUriel |
| P1 | `Servia_UI#3` | Proyecto base de la PWA — **Done**, PR #12 | ZavalaUriel |
| P1 | `Servia_Movil#1` | Proyecto base de Flutter | Jonathan |
| P1 | `Servia_UI#5` | Wireframes del panel del negocio | Adrianna |
| P1 | `Servia_Movil#3` | Wireframes de la app del cliente | ZavalaUriel, Jonathan |
| P1 | `Servia_Contexto#9` | Configurar el tablero (campos y pestañas ya hechos; faltan *Estimate* y cerrar la issue) | ZavalaUriel, Jonathan |
| P2 | `Servia_BE#18` | Integración continua de la API | Osvaldo |
| P2 | `Servia_UI#4` | Integración continua del panel | ZavalaUriel |
| P2 | `Servia_Movil#2` | Integración continua de la app | ZavalaUriel |

## Sprint 1 (12/10 – 17/10): cerrado el 21/10/2026

Registro: `Servia_Contexto#33`. Terminó la API completa y la app del cliente; el panel quedó en revisión.

| Historia | API (`Servia_BE`) | App del cliente (`Servia_Movil`) | Panel del negocio (`Servia_UI`) | QA |
|---|---|---|---|---|
| MVP-01 Registro de cliente | #21 **Done** | #4 **Done** | — | `Servia_Movil#6` **Done** |
| MVP-02 Registro de negocio | #22 **Done** | — | #6 en revisión (PR #27) | `Servia_UI#9` abierta |
| MVP-03 Iniciar y cerrar sesión | #23 **Done** | #5 **Done** | #7 en revisión (PR #28) | `Servia_Movil#7` **Done**, `Servia_UI#10` abierta |
| MVP-06 Perfil del negocio | #24 **Done** | — | #8 en revisión (PR #29) | `Servia_UI#11` abierta |

**No terminado:** `Servia_UI#6`, `#7` y `#8` (PR abiertos, CI en verde; se mergean en ese orden) y sus QA `Servia_UI#9`, `#10` y `#11`; pasan al Sprint 2. Del Sprint 0 sigue abierta `Servia_Movil#3` (wireframes de la app).

**Reparto desde el 21/10/2026 (T11):** las QA del panel y de la API son de Jonathan (`Servia_UI#9`, `#10`, `#11`, `#16`, `#18`, `#20`, `#22`, `#24`, `#26` y `Servia_BE#38`); Uriel hace las de la app del cliente y la API de las historias de la app. Jonathan hace solo la parte de la app (Flutter) en `Servia_Movil`.

| Responsable | Issues del Sprint 1 |
|---|---|
| Adrianna | `Servia_BE#23` y `Servia_UI#6`, `#7`, `#8` |
| Osvaldo | `Servia_BE#21`, `#22` y `#24` |
| Jonathan (también Scrum Master) | `Servia_Movil#4` y `#5`; QA del panel `Servia_UI#9`, `#10`, `#11` |
| ZavalaUriel | `Servia_Movil#6` y `#7` (QA de la app, hechas) |

## Sprint 4 (02/11 – 07/11): plan

Incluye lo que se arrastró de los Sprints 2 y 3 y la API de MVP-17 y de MVP-22. Épicas nuevas: `Servia_Contexto#36` (E5, reservas del cliente) y `Servia_Contexto#37` (E6, gestión de reservas del negocio).

| Responsable | Construcción | QA |
|---|---|---|
| Jonathan | `Servia_Movil#12` y `#14` (app de MVP-13 y 14), `Servia_UI#21` (panel del horario) | `Servia_UI#11` |
| ZavalaUriel | `Servia_BE#35` (API del horario), `Servia_Movil#16` y `#18` (app de MVP-15 y 16) | `Servia_Movil#13`, `#15`, `#17`, `#19`; `Servia_UI#16`, `#18`, `#20`, `#22`, `#24`, `#26` |
| Osvaldo | `Servia_BE#34` (rebasar el PR #41), `#36` y `#37` (API de MVP-11 y 12), `#38` (pruebas con emulador), `Servia_BE#52` (API de MVP-17), `Servia_BE#54` (API de MVP-22) | — |
| Adrianna | `Servia_UI#15`, `#17`, `#19`, `#23`, `#25` (panel de MVP-07 a 09, 11 y 12) | — |

**Pasa al Sprint 5:** MVP-18 completo (`Servia_BE#53`, `Servia_Movil#26`, `Servia_Movil#27`), la app y la QA de MVP-17 (`Servia_Movil#24`, `#25`) y el panel y la QA de MVP-22 (`Servia_UI#38`, `#39`). El Sprint 5 ya traía MVP-19, 20, 23, 24 y 25; es probable que parte se recorra al Sprint 6.

## Reparto de la API entre Adrianna y Osvaldo

Decidido por el PO el 04/10/2026 y asignado en GitHub el 05/10/2026, cuando los dos aceptaron la invitación.

**Para que Adrianna y Osvaldo no choquen en la API:**
- Registro (Osvaldo) y sesión (Adrianna) van en archivos distintos dentro del módulo `auth`, por ejemplo `auth/registro…` y `auth/sesion…`.
- Orden: Adrianna empieza por `BE#23` (solo depende del proyecto base); Osvaldo hace `BE#21` y luego `BE#22`; `BE#24` va al final porque necesita `#22` y `#23`.

**Carga por persona con este plan:**

| Persona | Sprint 0 | Sprint 1 |
|---|---|---|
| ZavalaUriel | BE#20, BE#17, UI#3, UI#4, Movil#2, wireframes de la app (compartido) y las 3 decisiones (compartidas): unos 12 puntos más decisiones | 5 QA: unos 5 puntos |
| Jonathan | BE#19, Movil#1, wireframes de la app y decisiones (compartidos): unos 6 puntos más lo compartido | Movil#4 y #5: 6 puntos (+ Scrum Master) |
| Adrianna | UI#5 wireframes del panel: unos 2 puntos | BE#23, UI#6, #7, #8: 12 puntos |
| Osvaldo | BE#18 integración continua de la API: unos 2 puntos | BE#21, #22, #24: 11 puntos |

## Épicas

| Épica | Issue | Sub-issues hoy |
|---|---|---|
| E1. Cuentas y acceso | `Servia_Contexto#10` | Las 11 de MVP-01, 02 y 03 (historias por repo y QA) |
| E2. Perfil y servicios del negocio | `Servia_Contexto#14` | Las 3 de MVP-06 |
| E3 a E7 | No existen todavía | Se crean en la planeación del sprint que las necesite (skill `historia-a-issue`) |

## Historial de reorganizaciones (para no repetirlas)

- Las historias se crearon primero en `Servia_Contexto` con tareas aparte en cada repo. El PO pidió que vivieran en el repo donde se programan (decisión T8): se cerraron `Servia_Contexto#11`, `#12`, `#13` y `#15` y se reemplazaron por las de la tabla del Sprint 1.
- Las tareas de modelo de datos, Firebase y wireframes se movieron de `Servia_Contexto` a los repos de código (`Servia_BE#19`, `#20`, `Servia_Movil#3`), y se creó `Servia_UI#5`.
- Se cerró `Servia_BE#14` (una épica de prueba).

## Notas técnicas de los proyectos base

- Nest CLI 12 y Vite 8 generan los proyectos con **oxlint** y **Vitest** en lugar de ESLint y Jest. Los comandos siguen siendo `npm run lint` y `npm test`, que es lo que deben correr las tareas de integración continua (`Servia_BE#18`, `Servia_UI#4`, `Servia_Movil#2`).
- npm 11 deja **sin aprobar** los scripts de instalación de `@firebase/util`, `protobufjs` y `@scarf/scarf` (telemetría de Swagger). No son necesarios; es normal ver el aviso `allow-scripts` al hacer `npm install`.
- Los tres repos de código se clonan **junto a** `Servia_Contexto` (misma carpeta) para que su `CLAUDE.md` importe `../Servia_Contexto/AGENTS.md`.
- Cada quien necesita su `.env` en la raíz de `Servia_BE` y de `Servia_UI` (git los ignora). El PO los comparte por privado: el de la API lleva la llave de la cuenta de servicio de Firebase y **nunca** se sube a un repo. Cómo se arma cada uno: `Servia_BE/docs/firebase.md`.

## Pendientes abiertos

- Definir si el negocio elige solo una de las **5 categorías** o también una **subcategoría** del catálogo (`docs/producto.md`). El modelo de `Servia_BE#27` ya tiene las 5 categorías; si se elige subcategoría, se agregan `subcategorias` a cada categoría y `subcategoriaId` al negocio. Afecta a MVP-06 y MVP-14.
- Que Jonathan revise los ajustes al modelo de datos (`Servia_BE#27`) y se fusione. Si cambia algo, actualizar `docs/arquitectura.md`.
- Probar `firestore.rules` con el emulador de Firebase antes de desplegarlas.
- Llenar *Estimate* en el tablero en la planeación.
- Copiar la clave VAPID al `.env` de `Servia_UI` cuando llegue el push web (MVP-29). Está en la consola de Firebase, en *Cloud Messaging → Certificados push web*.
