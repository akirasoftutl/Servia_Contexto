# Estado del proyecto

Foto del **domingo 04/10/2026**, un día antes de empezar el Sprint 0 (asignaciones, proyectos base y Firebase actualizados el mismo día). Sirve para que un agente o alguien nuevo sepa qué existe sin recorrer GitHub. Para el estado en vivo, consulta el tablero (`docs/tablero.md`). Actualiza este archivo en cada cierre de sprint con la skill `actualizar-contexto`.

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
- Miembros: `ZavalaUriel` (PO), `IDGS-803-23001507` (Jonathan) y `IDGS-903-23001503` (sin confirmar de quién es).
- Con invitación pendiente: `IDGS-803-23001358` (Adrianna) y `Osvaldogms23` (Osvaldo). No se les pueden asignar issues hasta que acepten en https://github.com/orgs/akirasoftutl/invitation (botón *Join akirasoftutl*). Los dos están invitados con rol **admin** de la organización; si deben ser solo miembros, cambiarlo en *People → Invitations*.
- Aún no existen los equipos `product-owner`, `scrum-master` y `desarrollo` (`scripts/crear-equipos.sh` del repo `.github`).

**Restricción del plan Free:** `main` y `dev` no se pueden proteger porque los repos son privados. No subir directo a esas ramas es un acuerdo del equipo.

## Sprint 0 (05/10 – 10/10): trabajo técnico

Registro: `Servia_Contexto#3`. Ya están en *Done* `Servia_BE#17`, `Servia_BE#20` y `Servia_UI#3`; las demás, en *Ready*.

| Prioridad | Issue | Tarea | Responsable |
|---|---|---|---|
| P0 | `Servia_BE#20` | Crear el proyecto de Firebase — **Done**, PR #26 | ZavalaUriel |
| P0 | `Servia_Contexto#5` | Elegir el sector y su catálogo de categorías (D7) | ZavalaUriel, Jonathan |
| P0 | `Servia_Contexto#4` | Elegir al Scrum Master | ZavalaUriel, Jonathan |
| P1 | `Servia_BE#19` | Diseñar el modelo de datos en Firestore | Jonathan |
| P1 | `Servia_BE#17` | Proyecto base de NestJS — **Done**, PR #25 | ZavalaUriel |
| P1 | `Servia_UI#3` | Proyecto base de la PWA — **Done**, PR #12 | ZavalaUriel |
| P1 | `Servia_Movil#1` | Proyecto base de Flutter | Jonathan (provisional) |
| P1 | `Servia_UI#5` | Wireframes del panel del negocio | ZavalaUriel, Jonathan → **pasa a Adrianna** (ver *Asignaciones pendientes*) |
| P1 | `Servia_Movil#3` | Wireframes de la app del cliente | ZavalaUriel, Jonathan |
| P1 | `Servia_Contexto#9` | Configurar el tablero (campos y pestañas ya hechos; faltan *Estimate* y cerrar la issue) | ZavalaUriel, Jonathan |
| P2 | `Servia_BE#18` | Integración continua de la API | ZavalaUriel → **pasa a Osvaldo** (ver *Asignaciones pendientes*) |
| P2 | `Servia_UI#4` | Integración continua del panel | ZavalaUriel |
| P2 | `Servia_Movil#2` | Integración continua de la app | ZavalaUriel |

## Sprint 1 (12/10 – 17/10): ya creado, en *Backlog*

| Historia | API (`Servia_BE`) | App del cliente (`Servia_Movil`) | Panel del negocio (`Servia_UI`) | QA |
|---|---|---|---|---|
| MVP-01 Registro de cliente | #21 (P0) | #4 (P1) | — | `Servia_Movil#6` |
| MVP-02 Registro de negocio | #22 (P0) | — | #6 (P1) | `Servia_UI#9` |
| MVP-03 Iniciar y cerrar sesión | #23 (P0) | #5 (P1) | #7 (P1) | `Servia_Movil#7`, `Servia_UI#10` |
| MVP-06 Perfil del negocio | #24 (P1) | — | #8 (P1) | `Servia_UI#11` |

Todas las QA son P2.

| Responsable | Issues del Sprint 1 |
|---|---|
| Adrianna (pendiente de aceptar la invitación) | `Servia_BE#23` y `Servia_UI#6`, `#7`, `#8` |
| Osvaldo (pendiente de aceptar la invitación) | `Servia_BE#21`, `#22` y `#24` |
| Jonathan (provisional: puede pasar a ser Scrum Master) | `Servia_Movil#4` y `#5` |
| ZavalaUriel | Las 5 de QA: `Servia_Movil#6`, `#7` y `Servia_UI#9`, `#10`, `#11` |

## Asignaciones pendientes

Decididas por el PO el 04/10/2026. **No se pudieron asignar en GitHub porque Adrianna y Osvaldo todavía no aceptan la invitación a la organización.** En cuanto acepten, asígnalas (y quita a quien las tenga provisionalmente):

| Issue | Para | Motivo |
|---|---|---|
| `Servia_UI#5` Wireframes del panel del negocio | Adrianna (`IDGS-803-23001358`) | Ella va a programar esas páginas. Quitar a ZavalaUriel y Jonathan. |
| `Servia_UI#6` MVP-02 Registro de negocio (panel) | Adrianna | Paquete del panel del negocio. |
| `Servia_UI#7` MVP-03 Sesión (panel) | Adrianna | Paquete del panel; usa su propia API (`BE#23`). |
| `Servia_UI#8` MVP-06 Perfil del negocio (panel) | Adrianna | Paquete del panel. |
| `Servia_BE#23` MVP-03 Sesión y permisos (API) | Adrianna | Así hace las dos mitades del login del negocio y no depende de Osvaldo para empezar. |
| `Servia_BE#18` Integración continua de la API | Osvaldo (`Osvaldogms23`) | Es el repo donde va a trabajar. Quitar a ZavalaUriel. |
| `Servia_BE#21` MVP-01 Registro de cliente (API) | Osvaldo | Cadena de registro: #21 → #22 → #24. |
| `Servia_BE#22` MVP-02 Registro de negocio (API) | Osvaldo | Reusa las validaciones de #21. |
| `Servia_BE#24` MVP-06 Perfil del negocio (API) | Osvaldo | Usa el negocio que crea #22. |

Comprobar si ya aceptaron y asignar:
```bash
gh api orgs/akirasoftutl/invitations --jq '[.[].login]'      # si ya no aparecen, ya son miembros
gh issue edit 5  -R akirasoftutl/Servia_UI --add-assignee IDGS-803-23001358 --remove-assignee ZavalaUriel,IDGS-803-23001507
gh issue edit 6  -R akirasoftutl/Servia_UI --add-assignee IDGS-803-23001358
gh issue edit 7  -R akirasoftutl/Servia_UI --add-assignee IDGS-803-23001358
gh issue edit 8  -R akirasoftutl/Servia_UI --add-assignee IDGS-803-23001358
gh issue edit 23 -R akirasoftutl/Servia_BE --add-assignee IDGS-803-23001358
gh issue edit 18 -R akirasoftutl/Servia_BE --add-assignee Osvaldogms23 --remove-assignee ZavalaUriel
gh issue edit 21 -R akirasoftutl/Servia_BE --add-assignee Osvaldogms23
gh issue edit 22 -R akirasoftutl/Servia_BE --add-assignee Osvaldogms23
gh issue edit 24 -R akirasoftutl/Servia_BE --add-assignee Osvaldogms23
```
Después de asignarlas, mueve estas filas a las tablas de arriba y borra esta sección.

**Para que Adrianna y Osvaldo no choquen en la API:**
- Registro (Osvaldo) y sesión (Adrianna) van en archivos distintos dentro del módulo `auth`, por ejemplo `auth/registro…` y `auth/sesion…`.
- Orden: Adrianna empieza por `BE#23` (solo depende del proyecto base); Osvaldo hace `BE#21` y luego `BE#22`; `BE#24` va al final porque necesita `#22` y `#23`.

**Carga por persona con este plan:**

| Persona | Sprint 0 | Sprint 1 |
|---|---|---|
| ZavalaUriel | BE#20, BE#17, UI#3, UI#4, Movil#2, wireframes de la app (compartido) y las 3 decisiones (compartidas): unos 12 puntos más decisiones | 5 QA: unos 5 puntos |
| Jonathan | BE#19, Movil#1, wireframes de la app y decisiones (compartidos): unos 6 puntos más lo compartido | Movil#4 y #5: 6 puntos (+ Scrum Master si se confirma) |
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

- Elegir **Scrum Master** (`Servia_Contexto#4`). Probablemente Jonathan; si se confirma, revisar si conserva las issues de Flutter.
- Elegir **sector y categorías** (`Servia_Contexto#5`): bloquea MVP-06 en el Sprint 1.
- Confirmar de quién es la cuenta `IDGS-903-23001503`.
- Que Adrianna y Osvaldo acepten la invitación, y aplicar las *Asignaciones pendientes*.
- Llenar *Estimate* en el tablero en la planeación.
- Copiar la clave VAPID al `.env` de `Servia_UI` cuando llegue el push web (MVP-29). Está en la consola de Firebase, en *Cloud Messaging → Certificados push web*.
