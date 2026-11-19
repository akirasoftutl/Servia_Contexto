# Servia — Historias de usuario del MVP (consolidadas)

Product Owner: Jose Luis Uriel Zavala Zavala. Decisiones validadas el 2026-10-04. Parte de [historias-de-usuario.md](historias-de-usuario.md) (211 historias originales) y de las reglas de negocio de [reglas-de-negocio.md](reglas-de-negocio.md).

**Resultado:** 29 historias para el MVP (26 obligatorias y 3 deseables), agrupadas en 7 épicas. Las historias que eran campos, pasos o duplicados de otra se volvieron criterios de aceptación. Las que no entran al MVP están en la sección [Fuera del MVP](#fuera-del-mvp) con su motivo, así que ninguna se pierde.

## Stack

| Pieza | Tecnología | Quién la usa |
|---|---|---|
| App móvil | Flutter | **Cliente** |
| Web (PWA) | React + Vite | **Negocio** (panel de administración) |
| Backend (API) | NestJS | Las dos apps |
| Login | Firebase Authentication | Las dos apps |
| Base de datos | Cloud Firestore, escrita solo por el backend | — |
| Notificaciones push | Firebase Cloud Messaging | Las dos apps |

Cada historia indica en sus notas en qué app se programa.

## Cómo leer este documento

- **Origen:** las historias del Excel que cubre cada historia nueva.
- **Prioridad:** *Obligatoria* (sin ella el MVP no funciona) o *Deseable* (entra si alcanza el tiempo).
- **Puntos:** estimación sugerida para arrancar la planeación. El equipo la ajusta en el refinamiento.
- **Reglas de negocio:** se citan con la numeración corregida de *Documento_Servia_corregido.docx*, donde cada ID es único (RN-01 a RN-62).

## Decisiones tomadas para que las reglas no se contradigan

Estas decisiones resuelven los huecos y contradicciones del documento original. El Product Owner las revisó el 2026-10-04.

| # | Decisión | Estado | Por qué |
|---|---|---|---|
| D1 | Toda reserva nueva empieza en **Pendiente** y el negocio la acepta o la rechaza. La confirmación automática queda fuera del MVP. | Aprobada | RN-43 decía que el estado inicial dependía de la política del negocio y contradecía a RN-55; se corrigió RN-43. La HU-C59 se cumple mostrando el estado Pendiente. |
| D2 | Una reserva **Pendiente ya ocupa el horario**. Se libera si pasa a Rechazada, Rechazada por vencimiento o Cancelada. | Aprobada | Cumple RN-41 y evita que dos clientes pidan el mismo horario. RN-61 queda como verificación extra al confirmar. |
| D3 | El negocio tiene **una sola agenda** y atiende **una reserva a la vez**. Cada reserva ocupa desde su hora de inicio hasta inicio + duración del servicio. | Aprobada | RN-26 (el horario es del negocio) y RN-30 (una reserva por horario). Por eso los horarios por servicio (HU-N40) quedan fuera. |
| D4 | El cliente puede **retirar una solicitud Pendiente** en cualquier momento antes de la cita, y puede **cancelar una Confirmada hasta 24 horas antes** de la cita. El negocio solo cancela **Confirmadas**, antes de la cita; las Pendientes las rechaza. | Aprobada con cambio (24 h) | Las "condiciones establecidas" de RN-50 son el límite de 24 horas. Retirar una Pendiente se permite porque el negocio todavía no la ha aceptado. Las políticas configurables por negocio (HU-N105 a HU-N107) siguen fuera del MVP. |
| D5 | Una solicitud vence a las **2 horas o a la hora de inicio de la reserva, lo que pase primero**. | Aprobada | RN-57 y RN-58 no dicen qué pasa si la reserva es para dentro de menos de 2 horas. |
| D6 | Un servicio **solo se elimina si nunca ha tenido reservas**. Si ya tuvo alguna, se desactiva. | Se mantiene | RN-36, RN-23 y RN-24: borrar un servicio con reservas rompería el historial. |
| D7 | La **categoría pertenece al negocio** y se elige de un **catálogo** guardado en la base de datos. | Aprobada (06/10/2026): sector **Belleza y Bienestar Lifestyle**, catálogo en `docs/producto.md` | El equipo se enfoca en un solo sector. El catálogo es configurable, así que el código no cambia cuando se defina. Las categorías de servicio (HU-N28, HU-N31 a HU-N34) quedan fuera. |
| D8 | La ubicación es la **dirección en texto**. | Se mantiene | RN-10 la exige. El mapa (HU-N103, HU-C92 a HU-C94) queda fuera. |
| D9 | Las notificaciones se ven **dentro de la app** y también llegan como **push** por Firebase Cloud Messaging. En el MVP no se mandan correos, salvo el de recuperar la contraseña. | Se mantiene | RN-60 exige notificar. El push web es una de las funciones que hacen "progresiva" a la PWA. |
| D10 | El correo es único y cada cuenta es de un solo tipo. Quien tenga un negocio y quiera reservar como cliente necesita otro correo. | Aprobada | RN-02 y RN-09, tal como están escritas. |
| D11 | La app **Flutter es para el cliente** y la **PWA es el panel del negocio**. | Aprobada | Cada historia con pantalla se programa en una sola app. |

## Épicas del MVP

| Épica | Historias | Épicas originales que agrupa | Puntos |
|---|---|---|---|
| E1. Cuentas y acceso | MVP-01 a MVP-05 | C01, N01, C02 | 13 |
| E2. Perfil y servicios del negocio | MVP-06 a MVP-09 | N02, N03, N15 (dirección), N04 (catálogo) | 13 |
| E3. Horarios del negocio | MVP-10 a MVP-12 | N05, N16 (pausar reservas) | 10 |
| E4. Descubrimiento | MVP-13 a MVP-16 | C03, C04, C05 | 10 |
| E5. Reservas del cliente | MVP-17 a MVP-21 | C06, C07, C08, C09 | 17 |
| E6. Gestión de reservas del negocio | MVP-22 a MVP-27 | N06, N07, N08 (datos del cliente) | 14 |
| E7. Notificaciones | MVP-28 y MVP-29 | C10, N09 | 8 |
| **Total** | **29** | | **85** |

## Cobertura del MVP del documento

Todo lo que la sección "8. MVP" del documento pide queda cubierto:

| MVP del documento | Historias |
|---|---|
| Cliente: Registrarse / Hacer login | MVP-01, MVP-03 |
| Cliente: Consultar negocios y servicios disponibles | MVP-13 a MVP-16 |
| Cliente: Consultar disponibilidad | MVP-17 |
| Cliente: Reservar un servicio | MVP-18 |
| Cliente: Consultar los servicios ya reservados | MVP-19, MVP-20 |
| Cliente: Administrar su cuenta | MVP-05 (y MVP-04, deseable) |
| Negocio: Registro / Login | MVP-02, MVP-03 |
| Negocio: Administrar su perfil | MVP-06 |
| Negocio: CRUD de servicios | MVP-07 a MVP-09 |
| Negocio: Disponibilidad | MVP-10 a MVP-12 |
| Negocio: Consultar y gestionar reservas | MVP-22 a MVP-27 |
| *(Usuarios del sistema)* Cliente: Cancelar reservas | MVP-21 |
| *(Reglas RN-57 a RN-60)* Vencimiento y notificaciones | MVP-25, MVP-28, MVP-29 |

---

## E1. Cuentas y acceso

### MVP-01 Registro de cliente

**Historia:** Como cliente, quiero crear una cuenta con mis datos para poder reservar servicios.

**Criterios de aceptación**
- [ ] El formulario pide nombre, correo, teléfono y contraseña.
- [ ] Se validan los campos obligatorios, el formato del correo y una contraseña de al menos 8 caracteres. Los errores aparecen junto a cada campo.
- [ ] Si el correo ya pertenece a cualquier cuenta (cliente o negocio), no se crea la cuenta y se muestra un aviso.
- [ ] La cuenta se crea con el tipo Cliente.
- [ ] La cuenta se crea en Firebase Authentication. La contraseña nunca se guarda en nuestra base de datos.
- [ ] Al terminar se muestra un mensaje de registro exitoso y la sesión queda iniciada.

**Notas** · App: Flutter · Origen: HU-C01, HU-C07, HU-C08 · Reglas: RN-01, RN-02, RN-09 · Prioridad: Obligatoria · Puntos: 3

### MVP-02 Registro de negocio

**Historia:** Como negocio, quiero crear una cuenta para poder publicar mis servicios en Servia.

**Criterios de aceptación**
- [ ] El formulario pide nombre del negocio, correo, teléfono y contraseña, con las mismas validaciones que MVP-01.
- [ ] Si el correo ya pertenece a cualquier cuenta, no se crea la cuenta y se muestra un aviso.
- [ ] La cuenta se crea con el tipo Negocio.
- [ ] Al terminar se muestra un mensaje de registro exitoso y se lleva al negocio a completar su perfil (MVP-06), indicando que lo necesita para publicar servicios.

**Notas** · App: PWA · Origen: HU-N01, HU-N06, HU-N07 · Reglas: RN-02, RN-05, RN-09, RN-10 · Prioridad: Obligatoria · Puntos: 3

### MVP-03 Iniciar y cerrar sesión

**Historia:** Como cliente o negocio, quiero iniciar y cerrar sesión para usar mi cuenta de forma segura.

**Criterios de aceptación**
- [ ] Se inicia sesión con correo y contraseña.
- [ ] Si los datos son incorrectos, aparece el mensaje "Correo o contraseña incorrectos", sin decir cuál de los dos falló.
- [ ] Una cuenta desactivada no puede iniciar sesión.
- [ ] La app Flutter solo acepta cuentas de cliente y la PWA solo cuentas de negocio. Si alguien entra con una cuenta del otro tipo, se le explica qué app debe usar.
- [ ] Las acciones que requieren cuenta piden iniciar sesión. Un cliente no puede usar las funciones de un negocio, y al revés.
- [ ] Al cerrar sesión, la sesión termina en ese dispositivo y se regresa a la pantalla de inicio.

**Notas** · App: Flutter y PWA · Origen: HU-C02, HU-C03, HU-C06, HU-N02, HU-N03 · Reglas: RN-01, RN-03, RN-04, RN-07, RN-08, RN-09 · Prioridad: Obligatoria · Puntos: 3 · El backend y Firebase son los mismos para los dos tipos de cuenta; cada app hace su pantalla.

### MVP-04 Recuperar y cambiar la contraseña

**Historia:** Como cliente o negocio, quiero recuperar mi contraseña si la olvido y poder cambiarla para mantener segura mi cuenta.

**Criterios de aceptación**
- [ ] Desde el inicio de sesión, "Olvidé mi contraseña" envía al correo registrado un enlace para crear una contraseña nueva.
- [ ] El enlace sirve una sola vez y caduca en 1 hora.
- [ ] El mensaje que se muestra es el mismo exista o no el correo, para no revelar qué cuentas existen.
- [ ] Con la sesión iniciada, el usuario puede cambiar su contraseña escribiendo la actual y la nueva.

**Notas** · App: Flutter y PWA · Origen: HU-C04, HU-C05, HU-N04, HU-N05 · Prioridad: Deseable · Puntos: 2 · Firebase Authentication ya trae el correo de recuperación y el cambio de contraseña. Solo hay que hacer las pantallas.

### MVP-05 Consultar y editar mi perfil de cliente

**Historia:** Como cliente, quiero consultar y editar mis datos para mantener actualizada mi información de contacto.

**Criterios de aceptación**
- [ ] El cliente ve su nombre, correo y teléfono.
- [ ] Puede editar su nombre y su teléfono.
- [ ] Puede cambiar su correo solo si no lo usa otra cuenta.
- [ ] Solo puede ver y editar su propio perfil.

**Notas** · App: Flutter · Origen: HU-C09, HU-C10, HU-C12, HU-C13 · Reglas: RN-02, RN-04 · Prioridad: Obligatoria (el documento la incluye en el MVP como "Administrar su cuenta") · Puntos: 2

## E2. Perfil y servicios del negocio

### MVP-06 Registrar y editar el perfil del negocio

**Historia:** Como negocio, quiero registrar y mantener actualizada la información de mi negocio para presentarlo a los clientes.

**Criterios de aceptación**
- [ ] El perfil tiene nombre, descripción, categoría, teléfono, correo de contacto y dirección. Todos son obligatorios.
- [ ] La categoría se elige de un catálogo guardado en la base de datos (D7).
- [ ] El negocio puede consultar su perfil y editar cualquier campo.
- [ ] Mientras falte un campo obligatorio, el negocio no puede publicar servicios y el sistema le dice qué le falta.
- [ ] Solo el propio negocio puede editar su perfil.

**Notas** · App: PWA · Origen: HU-N09, HU-N10, HU-N11, HU-N12, HU-N13, HU-N14, HU-N15, HU-N17, HU-N101, HU-N102 · Reglas: RN-05, RN-06, RN-07, RN-10 · Decisiones: D7, D8 · Prioridad: Obligatoria · Puntos: 5

### MVP-07 Crear un servicio

**Historia:** Como negocio, quiero publicar un servicio con su nombre, descripción, precio y duración para ofrecerlo a los clientes.

**Criterios de aceptación**
- [ ] Solo se puede crear si el perfil del negocio está completo.
- [ ] Nombre, descripción, precio y duración son obligatorios.
- [ ] El precio debe ser mayor o igual a 0 y la duración mayor a 0 minutos.
- [ ] El servicio queda ligado al negocio que lo crea, y un negocio puede tener varios.
- [ ] El servicio se crea activo.

**Notas** · App: PWA · Origen: HU-N19, HU-N23, HU-N24, HU-N25, HU-N26 · Reglas: RN-05, RN-10, RN-12, RN-17, RN-18, RN-19, RN-20 · Prioridad: Obligatoria · Puntos: 3

### MVP-08 Ver mis servicios

**Historia:** Como negocio, quiero ver todos mis servicios y su estado para administrar lo que ofrezco.

**Criterios de aceptación**
- [ ] Se listan los servicios del negocio con nombre, precio, duración y estado (activo o inactivo).
- [ ] La lista se puede filtrar por activos o inactivos.
- [ ] El negocio solo ve sus propios servicios.

**Notas** · App: PWA · Origen: HU-N29, HU-N30 · Reglas: RN-06 · Prioridad: Obligatoria · Puntos: 2

### MVP-09 Editar, desactivar o eliminar un servicio

**Historia:** Como negocio, quiero modificar, desactivar o eliminar mis servicios para mantener mi oferta al día.

**Criterios de aceptación**
- [ ] El negocio puede editar los datos de un servicio, con las mismas validaciones que MVP-07.
- [ ] Si cambia el precio o la duración, las reservas que ya existen conservan los valores con los que se hicieron.
- [ ] Puede activar o desactivar un servicio. Un servicio inactivo no se muestra para reservar, y sus reservas existentes no cambian.
- [ ] Solo puede eliminar un servicio que nunca ha tenido reservas. Si ya tuvo, el sistema ofrece desactivarlo.
- [ ] Si el negocio se queda sin servicios activos, deja de aparecer como disponible para reservas.
- [ ] Un negocio solo puede modificar sus propios servicios.

**Notas** · App: PWA · Origen: HU-N20, HU-N21, HU-N22 · Reglas: RN-36, RN-11, RN-15, RN-16, RN-21, RN-22, RN-23, RN-24 · Decisión: D6 · Prioridad: Obligatoria · Puntos: 3

## E3. Horarios del negocio

### MVP-10 Configurar el horario de atención

**Historia:** Como negocio, quiero definir qué días trabajo y en qué horario cada día para que los clientes solo reserven cuando puedo atenderlos.

**Criterios de aceptación**
- [ ] Para cada día de la semana, el negocio indica si es laborable o de descanso. Si es laborable, indica la hora de apertura y la de cierre.
- [ ] La hora de cierre debe ser posterior a la de apertura.
- [ ] El negocio puede consultar y modificar su horario en cualquier momento.
- [ ] Si un cambio deja fuera del horario alguna reserva Pendiente o Confirmada, el sistema la muestra y pide confirmar. Esas reservas no se cancelan solas.
- [ ] Un negocio sin horario configurado no puede recibir reservas.
- [ ] Los días de descanso no muestran disponibilidad.

**Notas** · App: PWA · Origen: HU-N35, HU-N36, HU-N37, HU-N38, HU-N39, HU-N41 · Reglas: RN-25, RN-26, RN-27, RN-28, RN-34 · Decisión: D3 · Prioridad: Obligatoria · Puntos: 5 · En el MVP hay un solo turno por día. Para cerrar a la hora de comida se puede usar un bloqueo (MVP-11).

### MVP-11 Bloquear fechas u horarios

**Historia:** Como negocio, quiero bloquear un día, un rango de días o unas horas para no recibir reservas cuando no voy a estar disponible (vacaciones, días no laborables o imprevistos).

**Criterios de aceptación**
- [ ] Se puede bloquear una fecha completa, un rango de fechas o un intervalo de horas dentro de una fecha, con un motivo opcional.
- [ ] Los horarios bloqueados no se ofrecen a los clientes y no se pueden reservar.
- [ ] No se puede bloquear un periodo que tenga reservas Pendientes o Confirmadas. El sistema las muestra para que el negocio primero las rechace o cancele.
- [ ] El negocio puede ver sus bloqueos y quitarlos.

**Notas** · App: PWA · Origen: HU-N42, HU-N43, HU-N44, HU-N45 · Reglas: RN-32, RN-33, RN-34 · Prioridad: Obligatoria · Puntos: 3

### MVP-12 Pausar la recepción de reservas

**Historia:** Como negocio, quiero pausar y reanudar la recepción de reservas para controlar temporalmente si los clientes pueden solicitar mis servicios.

**Criterios de aceptación**
- [ ] Un interruptor activa o pausa la recepción de reservas.
- [ ] Mientras está pausada, el perfil sigue visible, pero aparece como "No acepta reservas por ahora" y no se pueden crear reservas nuevas.
- [ ] Las reservas que ya existen no cambian.

**Notas** · App: PWA · Origen: HU-N108 · Reglas: RN-13, RN-14 · Prioridad: Obligatoria · Puntos: 2

## E4. Descubrimiento

### MVP-13 Ver los negocios disponibles

**Historia:** Como cliente, quiero ver la lista de negocios para encontrar servicios que me interesen.

**Criterios de aceptación**
- [ ] Solo aparecen negocios con perfil completo y al menos un servicio activo.
- [ ] Cada negocio muestra su nombre y categoría, y si acepta reservas.
- [ ] Se marca "Acepta reservas" solo si el negocio tiene horario configurado y no tiene las reservas pausadas.
- [ ] La lista se puede consultar sin iniciar sesión.
- [ ] La lista carga por partes (paginación o carga al desplazarse).

**Notas** · App: Flutter · Origen: HU-C16, HU-C25 · Reglas: RN-01, RN-10, RN-11, RN-13, RN-14, RN-25 · Prioridad: Obligatoria · Puntos: 3

### MVP-14 Buscar y filtrar negocios

**Historia:** Como cliente, quiero buscar negocios por nombre o por servicio y filtrarlos por categoría para encontrar rápido lo que necesito.

**Criterios de aceptación**
- [ ] La búsqueda por texto encuentra negocios por su nombre o por el nombre de sus servicios activos.
- [ ] Los resultados se pueden filtrar por categoría.
- [ ] La búsqueda y el filtro se pueden combinar.
- [ ] Si no hay resultados, se muestra un mensaje claro.

**Notas** · App: Flutter · Origen: HU-C17, HU-C18, HU-C19, HU-C20 · Prioridad: Obligatoria · Puntos: 3

### MVP-15 Ver el perfil de un negocio

**Historia:** Como cliente, quiero ver la información de un negocio para saber qué ofrece, dónde está y cuándo atiende.

**Criterios de aceptación**
- [ ] Se muestran el nombre, la descripción, la categoría, la dirección, el teléfono, el correo y el horario de atención de cada día.
- [ ] Se indica si el negocio acepta reservas en este momento.
- [ ] Se muestran sus servicios activos (ver MVP-16).

**Notas** · App: Flutter · Origen: HU-C22, HU-C23, HU-C24, HU-C27, HU-C28, HU-C33, HU-C34, HU-C91 · Prioridad: Obligatoria · Puntos: 2

### MVP-16 Ver los servicios de un negocio

**Historia:** Como cliente, quiero ver los servicios de un negocio con su precio y duración para elegir el que necesito.

**Criterios de aceptación**
- [ ] Se listan los servicios activos con nombre, precio y duración. Los inactivos no aparecen.
- [ ] El detalle de un servicio muestra también su descripción.
- [ ] El botón "Reservar" solo aparece si el negocio acepta reservas.

**Notas** · App: Flutter · Origen: HU-C29, HU-C30, HU-C31, HU-C37, HU-C38, HU-C39, HU-C40 · Reglas: RN-16, RN-21 · Prioridad: Obligatoria · Puntos: 2

## E5. Reservas del cliente

### MVP-17 Consultar la disponibilidad de un servicio

**Historia:** Como cliente, quiero ver qué fechas y horarios están libres para un servicio para elegir cuándo recibirlo.

**Criterios de aceptación**
- [ ] Un calendario muestra los próximos 30 días. Los días sin disponibilidad (descanso, bloqueados o llenos) aparecen deshabilitados.
- [ ] Al elegir una fecha se muestran los horarios de inicio de ese día.
- [ ] Solo se ofrecen horarios en los que el servicio completo cabe dentro del horario de atención y no choca con reservas Pendientes o Confirmadas ni con bloqueos.
- [ ] Los horarios ocupados se ven como ocupados y no se pueden seleccionar.
- [ ] No se ofrecen horarios que ya pasaron.
- [ ] Si no hay disponibilidad, se muestra un mensaje claro.
- [ ] Se puede consultar sin iniciar sesión.

**Notas** · App: Flutter · Origen: HU-C41, HU-C43, HU-C44, HU-C45, HU-C46, HU-C48 · Reglas: RN-38, RN-39, RN-28, RN-29, RN-30, RN-33, RN-34 · Decisiones: D2, D3 · Prioridad: Obligatoria · Puntos: 5 · Propuesta: horarios de inicio cada 30 minutos.

### MVP-18 Solicitar una reserva

**Historia:** Como cliente, quiero enviar una solicitud de reserva para el servicio, la fecha y el horario que elegí para apartar ese horario.

**Criterios de aceptación**
- [ ] Si el cliente no ha iniciado sesión, se le pide hacerlo y después regresa al mismo punto de la reserva.
- [ ] Antes de enviar se muestra un resumen con el negocio, el servicio, la fecha, la hora, la duración, el precio total y los datos de contacto del cliente.
- [ ] El cliente puede agregar observaciones (opcional).
- [ ] Al enviar, el sistema vuelve a verificar la disponibilidad. Si el horario ya no está libre, no crea la reserva, lo avisa y regresa a elegir horario.
- [ ] Si dos clientes envían el mismo horario al mismo tiempo, solo se registra una de las dos reservas.
- [ ] La reserva queda ligada al cliente, al negocio y al servicio, con su fecha y hora, y guarda el precio y la duración de ese momento.
- [ ] La reserva empieza en estado Pendiente. Se avisa al cliente que el negocio tiene hasta 2 horas para aceptarla.
- [ ] Si la cita es dentro de menos de 24 horas, el resumen avisa que, una vez confirmada, ya no se podrá cancelar.
- [ ] El horario queda ocupado para los demás clientes en ese momento.
- [ ] Se muestra una confirmación con el folio de la reserva.

**Notas** · App: Flutter · Origen: HU-C15, HU-C42, HU-C47, HU-C49, HU-C50, HU-C51, HU-C52, HU-C53, HU-C54, HU-C55, HU-C56, HU-C57, HU-C58, HU-C59 · Reglas: RN-35, RN-36, RN-37, RN-40, RN-41, RN-42, RN-03, RN-31, RN-55, RN-56, RN-57 · Decisiones: D1, D2 · Prioridad: Obligatoria · Puntos: 5

### MVP-19 Ver mis reservas

**Historia:** Como cliente, quiero ver mis reservas próximas y pasadas para saber qué tengo programado y revisar mi historial.

**Criterios de aceptación**
- [ ] La pestaña "Próximas" muestra las reservas Pendientes y Confirmadas que aún no ocurren, ordenadas por fecha.
- [ ] La pestaña "Historial" muestra las demás: pasadas, Rechazadas, Rechazadas por vencimiento, Canceladas y Completadas.
- [ ] Cada reserva muestra el negocio, el servicio, la fecha, la hora y el estado.
- [ ] El cliente solo ve sus propias reservas.

**Notas** · App: Flutter · Origen: HU-C60, HU-C61, HU-C62 · Reglas: RN-45 · Prioridad: Obligatoria · Puntos: 3

### MVP-20 Ver el detalle de una reserva

**Historia:** Como cliente, quiero ver todos los datos de una reserva y su estado para saber qué contraté, cuándo y dónde.

**Criterios de aceptación**
- [ ] Se muestran el folio, el estado, la fecha y la hora, el servicio (nombre, duración y precio), el negocio (nombre, dirección y teléfono) y las observaciones.
- [ ] Si la reserva fue rechazada o cancelada por el negocio, se muestra el motivo.
- [ ] El cliente solo puede abrir sus propias reservas.

**Notas** · App: Flutter · Origen: HU-C63, HU-C64, HU-C65, HU-C66, HU-C67 · Reglas: RN-45 · Prioridad: Obligatoria · Puntos: 2

### MVP-21 Cancelar una reserva (cliente)

**Historia:** Como cliente, quiero cancelar una reserva para liberar el horario cuando ya no pueda asistir.

**Criterios de aceptación**
- [ ] El cliente puede retirar una reserva Pendiente en cualquier momento antes de la cita.
- [ ] El cliente puede cancelar una reserva Confirmada solo hasta 24 horas antes de la cita. Después de ese límite, el botón no aparece y se explica por qué.
- [ ] Antes de cancelar se muestran las condiciones de cancelación y se pide confirmar.
- [ ] Al cancelar, la reserva pasa a Cancelada, el horario se libera y se muestra un mensaje de confirmación.
- [ ] Una reserva Cancelada no puede volver a Confirmada.
- [ ] El negocio recibe una notificación (MVP-29).

**Notas** · App: Flutter · Origen: HU-C68, HU-C69, HU-C70 · Reglas: RN-44, RN-45, RN-50, RN-53 · Decisión: D4 · Prioridad: Obligatoria · Puntos: 2 · En el MVP, las condiciones son las de D4 y son iguales para todos los negocios.

## E6. Gestión de reservas del negocio

### MVP-22 Ver las reservas de mi negocio

**Historia:** Como negocio, quiero ver mis reservas filtradas por estado y por fecha para saber qué solicitudes debo atender y organizar mi agenda.

**Criterios de aceptación**
- [ ] Las reservas se pueden filtrar por estado: Pendiente, Confirmada, Rechazada, Rechazada por vencimiento, Cancelada y Completada.
- [ ] Las Pendientes aparecen primero y muestran cuánto tiempo queda para responder.
- [ ] Una vista de "Próximas" muestra las Confirmadas ordenadas por fecha y hora.
- [ ] Cada reserva muestra el cliente, el servicio, la fecha, la hora y el estado.
- [ ] El negocio solo ve las reservas de sus servicios.

**Notas** · App: PWA · Origen: HU-N46, HU-N47, HU-N48, HU-N49, HU-N59, HU-N65, HU-N75 · Reglas: RN-46, RN-57 · Prioridad: Obligatoria · Puntos: 3

### MVP-23 Ver el detalle de una reserva (negocio)

**Historia:** Como negocio, quiero ver todos los datos de una reserva y de quien la pidió para preparar el servicio.

**Criterios de aceptación**
- [ ] Se muestran el folio, el estado, el servicio, la fecha y la hora, y las observaciones del cliente.
- [ ] Se muestran los datos del cliente: nombre, teléfono y correo.
- [ ] El negocio solo puede abrir reservas de sus servicios.

**Notas** · App: PWA · Origen: HU-N50, HU-N51, HU-N52, HU-N53, HU-N54, HU-N63, HU-N66 · Reglas: RN-46 · Prioridad: Obligatoria · Puntos: 2

### MVP-24 Aceptar o rechazar una solicitud

**Historia:** Como negocio, quiero aceptar o rechazar las solicitudes de reserva para confirmar al cliente si puedo atenderlo.

**Criterios de aceptación**
- [ ] Solo se pueden aceptar o rechazar reservas Pendientes.
- [ ] Al aceptar, la reserva pasa a Confirmada, siempre que el horario siga dentro del horario de atención. Si no es así, el sistema lo advierte y no la confirma.
- [ ] Para rechazar hay que escribir un motivo. La reserva pasa a Rechazada y el horario se libera.
- [ ] Una reserva Rechazada no puede volver a Confirmada.
- [ ] Una reserva Rechazada por vencimiento ya no se puede aceptar.
- [ ] El cliente recibe una notificación (MVP-28).

**Notas** · App: PWA · Origen: HU-N55, HU-N56, HU-N60 · Reglas: RN-44, RN-46, RN-49, RN-52, RN-56, RN-59, RN-60, RN-61 · Prioridad: Obligatoria · Puntos: 3

### MVP-25 Vencimiento automático de solicitudes

**Historia:** Como cliente, quiero que mi solicitud no se quede pendiente para siempre, para poder buscar otra opción si el negocio no responde.

**Criterios de aceptación**
- [ ] Una reserva Pendiente que nadie responde en 2 horas pasa sola a "Rechazada por vencimiento".
- [ ] Si la hora de inicio llega antes de que pasen las 2 horas, la reserva vence en ese momento.
- [ ] Al vencer, el horario se libera.
- [ ] Una reserva vencida ya no se puede confirmar.
- [ ] El cliente recibe una notificación (MVP-28).
- [ ] El vencimiento ocurre aunque nadie tenga la app abierta: lo hace una tarea programada en el backend.
- [ ] Aunque la tarea programada se retrase, ninguna pantalla muestra como Pendiente una reserva cuyo plazo ya pasó, y no se puede aceptar.

**Notas** · App: Solo backend · Origen: HU-N119, historia nueva que se agregó al Excel corregido. Sale de las reglas RN-57 a RN-60, que no tenían historia. · Decisión: D5 · Prioridad: Obligatoria · Puntos: 3

### MVP-26 Cancelar una reserva confirmada (negocio)

**Historia:** Como negocio, quiero cancelar una reserva confirmada para avisar al cliente que el servicio ya no podrá realizarse.

**Criterios de aceptación**
- [ ] El negocio solo puede cancelar reservas Confirmadas cuya hora de inicio no ha llegado. Las Pendientes se rechazan (MVP-24).
- [ ] Para cancelar hay que escribir un motivo.
- [ ] La reserva pasa a Cancelada, el horario se libera y la reserva no puede volver a Confirmada.
- [ ] El cliente recibe una notificación con el motivo (MVP-28).

**Notas** · App: PWA · Origen: HU-N57, HU-N61 · Reglas: RN-50, RN-53 · Decisión: D4 · Prioridad: Obligatoria · Puntos: 2

### MVP-27 Marcar una reserva como completada

**Historia:** Como negocio, quiero marcar una reserva como completada para registrar que el servicio se realizó.

**Criterios de aceptación**
- [ ] Solo se pueden completar reservas Confirmadas cuya hora de inicio ya pasó.
- [ ] Una reserva Completada no se puede modificar.

**Notas** · App: PWA · Origen: HU-N58 · Reglas: RN-51, RN-54 · Prioridad: Deseable · Puntos: 1

## E7. Notificaciones

### MVP-28 Notificaciones al cliente

**Historia:** Como cliente, quiero recibir avisos cuando cambie el estado de mi reserva para estar siempre informado.

**Criterios de aceptación**
- [ ] El cliente recibe un aviso cuando su solicitud se registra, se confirma, se rechaza (con el motivo), vence o el negocio la cancela (con el motivo).
- [ ] Los avisos aparecen en una lista dentro de la app, con indicador de no leídos. Un aviso se marca como leído al abrirlo.
- [ ] Si el cliente dio permiso, los avisos también llegan como notificación push, aunque la app esté cerrada.
- [ ] Al tocar un aviso se abre el detalle de la reserva.

**Notas** · App: Flutter · Origen: HU-C75, HU-C76, HU-C77, HU-C78, HU-C80 · Reglas: RN-60 · Decisión: D9 · Prioridad: Obligatoria · Puntos: 5 (incluye montar Firebase Cloud Messaging)

### MVP-29 Notificaciones al negocio

**Historia:** Como negocio, quiero recibir avisos de nuevas solicitudes y cancelaciones para responder a tiempo y mantener mi agenda al día.

**Criterios de aceptación**
- [ ] El negocio recibe un aviso cuando llega una solicitud nueva y cuando un cliente cancela una reserva.
- [ ] Los avisos aparecen en una lista dentro de la app, con indicador de no leídos. Un aviso se marca como leído al abrirlo.
- [ ] Si el negocio dio permiso, los avisos también llegan como notificación push.
- [ ] Al tocar un aviso se abre el detalle de la reserva.

**Notas** · App: PWA · Origen: HU-N67, HU-N68, HU-N70, HU-N71 · Decisión: D9 · Prioridad: Obligatoria · Puntos: 3 · Push web desde la PWA, con el mismo backend que MVP-28. En iPhone, el push web solo llega si la PWA está instalada en la pantalla de inicio (iOS 16.4 o posterior).

---

## Plan de sprints

Sprints de **una semana, de lunes a sábado**. El cuatrimestre termina a finales de noviembre, así que hay 8 sprints. El orden respeta las dependencias: sin negocios con servicios y horario no hay nada que buscar ni reservar.

| Sprint | Fechas | Objetivo | Historias | Puntos |
|---|---|---|---|---|
| 0 | 05/10 – 10/10 | Dejar listo el terreno | Sin historias. Ver trabajo técnico abajo. | — |
| 1 | 12/10 – 17/10 | Clientes y negocios pueden crear su cuenta, y el negocio arma su perfil | MVP-01, 02, 03, 06 | 14 |
| 2 | 19/10 – 24/10 | El negocio publica sus servicios y su horario | MVP-07, 08, 09, 10 | 13 |
| 3 | 26/10 – 31/10 | El cliente encuentra negocios y ve sus servicios | MVP-11, 12, 13, 14, 15, 16 | 15 |
| 4 | 02/11 – 07/11 | El cliente pide una reserva y el negocio la ve | MVP-17, 18, 22 | 13 |
| 5 | 09/11 – 14/11 | El negocio responde y el cliente da seguimiento | MVP-19, 20, 23, 24, 25 | 13 |
| 6 | 16/11 – 21/11 | Cancelaciones, avisos y perfil del cliente | MVP-05, 21, 26, 28, 29 | 14 |
| 7 | 23/11 – 28/11 | Cierre: pruebas, corrección de errores y preparación de la entrega | Deseables MVP-04 y 27, si da tiempo | 3 |

El lunes 16/11 es día de descanso oficial, por eso el Sprint 6 tiene un día menos.

**Ceremonias en sprints de una semana**

| Reunión | Cuándo | Duración |
|---|---|---|
| Planeación | Lunes | 45 minutos |
| Daily | Lunes a sábado | 10 minutos (puede ser por mensaje) |
| Refinamiento | Miércoles | 30 minutos |
| Revisión y retrospectiva | Sábado | 45 minutos en total |

**Trabajo técnico del Sprint 0** (como issues de tipo *Tarea*, no como historias):
- Elegir al Scrum Master.
- Renombrar los repos y crear el de Flutter.
- Elegir el sector y su catálogo de categorías (D7). Es necesario antes de MVP-06, en el Sprint 1.
- Crear el proyecto de Firebase: Authentication, Firestore y Cloud Messaging.
- Diseñar el modelo de datos en Firestore: usuarios, negocios, servicios, horarios, bloqueos, reservas y notificaciones.
- Crear los proyectos base de los 3 repos (NestJS, React + Vite y Flutter) e integración continua (al menos compilar y correr pruebas en cada PR).
- Documentar la API con Swagger (OpenAPI) para que las dos apps la consuman igual.
- Preparar la base de la PWA: manifest, service worker y que se pueda instalar.
- Hacer los wireframes de las pantallas principales.

---

## Fuera del MVP

Ninguna historia se borra: estas regresan al backlog para después del MVP.

| Historias | Qué cubren | Motivo |
|---|---|---|
| HU-C11 | Foto de perfil del cliente | Prioridad Baja. Requiere guardar archivos. |
| HU-C14 | Eliminar cuenta | Prioridad Baja. Antes hay que definir qué pasa con las reservas y el historial. |
| HU-C21, HU-C26 | Ordenar resultados y negocios destacados | Prioridad Baja. |
| HU-C32, HU-N16, HU-N27 | Imágenes del negocio y de los servicios | Prioridad Baja. Requiere guardar archivos. HU-C32 y HU-N16 (imágenes del negocio) ya tienen plan en T13 (Supabase Storage, P2); HU-N27 (servicios) no. |
| HU-C35 | Condiciones de un servicio | Depende de las políticas configurables (HU-N105 a HU-N107). |
| HU-C36, HU-C85 a HU-C90, HU-N79 a HU-N83 | Calificaciones y reseñas | Prioridad Baja. No se necesita para reservar. |
| HU-C71 a HU-C74, HU-N69 | Modificar una reserva y avisar de la modificación | Media/Baja. En el MVP se cancela y se pide otra reserva. |
| HU-C79, HU-N72 | Recordatorios antes de la reserva | Prioridad Baja. Es buen candidato para después: reutiliza el push. |
| HU-C81 a HU-C84 | Favoritos | Prioridad Baja. |
| HU-C92 a HU-C94, HU-N103, HU-N104 | Mapa, negocios cercanos y ruta | Prioridad Baja. En el MVP la ubicación es la dirección en texto (D8). |
| HU-C102 a HU-C105, HU-N96 a HU-N100 | Mensajes entre cliente y negocio | Prioridad Baja. El teléfono y el correo del perfil cubren el contacto. |
| HU-C114 a HU-C117, HU-N115 a HU-N118 | Soporte | Prioridad Baja. |
| HU-C118 a HU-C120 | Reportes de negocios, reseñas o reservas | Prioridad Baja. Requieren un rol de administrador que no existe. |
| HU-N08 | Activar o desactivar la cuenta del negocio | Prioridad Baja. MVP-12 cubre pausar las reservas. |
| HU-N18 | Vista previa del perfil como lo ve el cliente | Prioridad Baja. Ya tiene plan en T14. |
| HU-N28, HU-N31 a HU-N34 | Categorías de servicio | En el MVP la categoría es del negocio y sale de un catálogo (D7). |
| HU-N40 | Horarios distintos por servicio | Choca con RN-26 y complica el cálculo de disponibilidad (D3). Es la única historia Alta que queda fuera. |
| HU-N62, HU-N64 | Lista de clientes e historial por cliente | Media/Baja. Los datos del cliente se ven en cada reserva (MVP-23). Ya tiene plan en T14. |
| HU-N73, HU-N74, HU-N76 a HU-N78 | Panel con resumen de actividad | Media/Baja. MVP-22 ya muestra las pendientes y las próximas. Ya tiene plan en T14. |
| HU-N105 a HU-N107 | Políticas de cancelación y anticipación configurables | Media. En el MVP las reglas son fijas (D4). |
| HU-N109 | Preferencias de notificaciones | Prioridad Baja. |
| HU-N110 a HU-N114 | Estadísticas | Prioridad Baja. Ya tiene plan en T14. |

Las épicas de **Pagos** (N13, C14) y **Promociones** (N12, C16) del backlog no tienen historias en el Excel y también quedan fuera del MVP.

---

## Anexo. Trazabilidad de las 211 historias

Qué pasó con cada historia del Excel. **Ninguna se borró.** Cada una quedó en uno de estos casos:

- **Base:** la historia del MVP se escribió a partir de ella.
- **Criterio:** se convirtió en un criterio de aceptación de la historia del MVP indicada.
- **Duplicado:** dice lo mismo que otra historia del Excel; quedó cubierta en la misma historia del MVP.
- **Fuera:** no entra al MVP por ahora y sigue en el backlog.

La columna *Ajuste* señala las 11 historias cuyo sentido se precisó para que cuadrara con las reglas de negocio.

**Resumen:** 37 base, 82 criterio, 12 duplicado y 80 fuera = 211 historias.

### Épicas — Cliente

**Registro y acceso del cliente**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-C01 | registrarme en Conecta para crear una cuenta y utilizar la plataforma. | Alta | MVP-01 | Base |  |
| HU-C02 | iniciar sesión para acceder a las funcionalidades de mi cuenta. | Alta | MVP-03 | Base |  |
| HU-C03 | cerrar sesión para proteger mi cuenta cuando termine de utilizar la aplicación. | Media | MVP-03 | Criterio |  |
| HU-C04 | recuperar mi contraseña para volver a acceder a mi cuenta si la olvido. | Media | MVP-04 | Base |  |
| HU-C05 | cambiar mi contraseña para mantener segura mi cuenta. | Media | MVP-04 | Criterio |  |
| HU-C06 | recibir un mensaje cuando mis datos de acceso sean incorrectos para saber que debo corregirlos. | Media | MVP-03 | Criterio |  |
| HU-C07 | saber si mi registro fue exitoso para confirmar que mi cuenta fue creada correctamente. | Media | MVP-01 | Criterio |  |
| HU-C08 | que el sistema valide mis datos durante el registro para evitar información incorrecta o incompleta. | Alta | MVP-01 | Criterio |  |

**Perfil del cliente**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-C09 | consultar mi perfil para visualizar mis datos personales. | Media | MVP-05 | Base |  |
| HU-C10 | editar mi información personal para mantener mis datos actualizados. | Media | MVP-05 | Base |  |
| HU-C11 | agregar una fotografía de perfil para personalizar mi cuenta. | Baja | Fuera | Fuera |  |
| HU-C12 | actualizar mi número telefónico para mantener un medio de contacto vigente. | Media | MVP-05 | Criterio |  |
| HU-C13 | actualizar mi correo electrónico para mantener mis datos de contacto actualizados. | Media | MVP-05 | Criterio |  |
| HU-C14 | eliminar mi cuenta para dejar de utilizar la plataforma. | Baja | Fuera | Fuera |  |
| HU-C15 | consultar mis datos de contacto antes de realizar una reserva para verificar que sean correctos. | Baja | MVP-18 | Criterio | Se cumple en el resumen previo a reservar (MVP-18), no en el perfil. |

**Descubrimiento de negocios**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-C16 | consultar los negocios disponibles para encontrar servicios que sean de mi interés. | Alta | MVP-13 | Base |  |
| HU-C17 | buscar negocios por nombre para encontrar rápidamente un negocio específico. | Alta | MVP-14 | Base |  |
| HU-C18 | buscar negocios por categoría para encontrar servicios relacionados con mis necesidades. | Alta | MVP-14 | Base |  |
| HU-C19 | buscar negocios por tipo de servicio para encontrar proveedores que ofrezcan lo que necesito. | Alta | MVP-14 | Criterio | "Tipo de servicio" se interpreta como el nombre del servicio, porque las categorías de servicio quedan fuera (D7). |
| HU-C20 | filtrar los negocios para reducir los resultados y encontrar opciones más relevantes. | Media | MVP-14 | Criterio | El filtro del MVP es por categoría. |
| HU-C21 | ordenar los resultados para consultar los negocios según diferentes criterios. | Baja | Fuera | Fuera |  |
| HU-C22 | consultar la ubicación de un negocio para saber dónde se encuentra. | Media | MVP-15 | Criterio |  |
| HU-C23 | consultar el horario de atención de un negocio para saber cuándo puedo acudir. | Alta | MVP-15 | Criterio |  |
| HU-C24 | consultar información de contacto de un negocio para poder comunicarme con él cuando sea necesario. | Media | MVP-15 | Criterio |  |
| HU-C25 | identificar si un negocio está disponible para reservas para saber si puedo contratar sus servicios mediante Conecta. | Alta | MVP-13 | Criterio | El negocio sigue visible, marcado como "No acepta reservas". |
| HU-C26 | ver los negocios destacados para descubrir nuevas opciones de servicios. | Baja | Fuera | Fuera |  |

**Información del negocio**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-C27 | consultar el perfil de un negocio para conocer información sobre él. | Alta | MVP-15 | Base |  |
| HU-C28 | consultar la descripción de un negocio para conocer qué servicios ofrece. | Alta | MVP-15 | Criterio |  |
| HU-C29 | consultar los servicios que ofrece un negocio para elegir el que necesito. | Alta | MVP-16 | Base |  |
| HU-C30 | consultar el precio de cada servicio para conocer su costo antes de reservar. | Alta | MVP-16 | Criterio |  |
| HU-C31 | consultar la duración de un servicio para saber cuánto tiempo requiere. | Alta | MVP-16 | Criterio |  |
| HU-C32 | consultar imágenes del negocio o de sus servicios para conocer mejor lo que ofrece. | Baja | Fuera | Fuera |  |
| HU-C33 | consultar la dirección del negocio para saber dónde recibiré el servicio. | Alta | MVP-15 | Duplicado de HU-C22 |  |
| HU-C34 | consultar los horarios de atención del negocio para saber cuándo puedo solicitar un servicio. | Alta | MVP-15 | Duplicado de HU-C23 |  |
| HU-C35 | consultar las condiciones de un servicio para conocer sus restricciones antes de reservar. | Media | Fuera | Fuera |  |
| HU-C36 | consultar las opiniones de otros clientes para conocer sus experiencias con el negocio. | Baja | Fuera | Fuera |  |

**Consulta de servicios**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-C37 | consultar un servicio para conocer sus características. | Alta | MVP-16 | Criterio |  |
| HU-C38 | consultar el precio de un servicio para saber cuánto debo pagar. | Alta | MVP-16 | Duplicado de HU-C30 |  |
| HU-C39 | consultar la duración de un servicio para organizar mi tiempo. | Alta | MVP-16 | Duplicado de HU-C31 |  |
| HU-C40 | consultar la descripción de un servicio para saber qué incluye. | Alta | MVP-16 | Criterio |  |
| HU-C41 | consultar la disponibilidad de un servicio para saber cuándo puedo reservarlo. | Alta | MVP-17 | Base |  |
| HU-C42 | seleccionar un servicio para iniciar el proceso de reserva. | Alta | MVP-18 | Criterio |  |

**Disponibilidad**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-C43 | consultar las fechas disponibles para elegir cuándo recibir el servicio. | Alta | MVP-17 | Criterio |  |
| HU-C44 | consultar los horarios disponibles para elegir una hora conveniente. | Alta | MVP-17 | Criterio |  |
| HU-C45 | seleccionar una fecha para consultar los horarios disponibles de ese día. | Alta | MVP-17 | Criterio |  |
| HU-C46 | saber si un horario ya fue reservado para evitar seleccionar un horario ocupado. | Alta | MVP-17 | Criterio |  |
| HU-C47 | que el sistema actualice la disponibilidad después de una reserva para evitar reservas duplicadas. | Alta | MVP-18 | Criterio |  |
| HU-C48 | saber cuándo un negocio no tiene disponibilidad para evitar intentar reservar horarios que no existen. | Alta | MVP-17 | Criterio |  |

**Reservaciones**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-C49 | seleccionar un servicio para realizar una reserva. | Alta | MVP-18 | Duplicado de HU-C42 |  |
| HU-C50 | seleccionar una fecha para programar mi reserva. | Alta | MVP-18 | Duplicado de HU-C45 |  |
| HU-C51 | seleccionar un horario disponible para programar mi reserva. | Alta | MVP-18 | Duplicado de HU-C44 |  |
| HU-C52 | confirmar los datos de mi reserva antes de enviarla para asegurarme de que sean correctos. | Alta | MVP-18 | Criterio |  |
| HU-C53 | realizar una reserva para asegurar un horario para el servicio que deseo. | Alta | MVP-18 | Base |  |
| HU-C54 | recibir confirmación de que mi reserva fue registrada correctamente. | Alta | MVP-18 | Criterio |  |
| HU-C55 | consultar el precio total de mi reserva antes de confirmarla. | Alta | MVP-18 | Criterio |  |
| HU-C56 | agregar observaciones a mi reserva para comunicar información adicional al negocio. | Media | MVP-18 | Criterio |  |
| HU-C57 | recibir un identificador de mi reserva para poder consultarla posteriormente. | Media | MVP-18 | Criterio |  |
| HU-C58 | evitar reservar un horario que ya no esté disponible para evitar conflictos. | Alta | MVP-18 | Duplicado de HU-C46 |  |
| HU-C59 | saber si mi reserva requiere aprobación del negocio para conocer el estado de mi solicitud. | Alta | MVP-18 | Criterio | En el MVP toda reserva requiere aprobación (D1); se informa con el estado Pendiente. |

**Mis reservas**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-C60 | consultar mis reservas para conocer los servicios que tengo programados. | Alta | MVP-19 | Base |  |
| HU-C61 | consultar las próximas reservas para saber qué servicios tengo pendientes. | Alta | MVP-19 | Criterio |  |
| HU-C62 | consultar mis reservas anteriores para revisar mi historial. | Media | MVP-19 | Criterio |  |
| HU-C63 | consultar el detalle de una reserva para conocer toda su información. | Alta | MVP-20 | Base |  |
| HU-C64 | consultar el estado de mi reserva para saber si está pendiente, confirmada, rechazada o cancelada. | Alta | MVP-20 | Criterio |  |
| HU-C65 | consultar la fecha y hora de mi reserva para recordar cuándo tengo programado el servicio. | Alta | MVP-20 | Criterio |  |
| HU-C66 | consultar el negocio asociado a mi reserva para saber dónde recibiré el servicio. | Alta | MVP-20 | Criterio |  |
| HU-C67 | consultar el servicio asociado a mi reserva para saber qué servicio contraté. | Alta | MVP-20 | Criterio |  |

**Cancelación y modificación de reservas**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-C68 | cancelar una reserva para liberar el horario cuando ya no pueda asistir. | Alta | MVP-21 | Base |  |
| HU-C69 | recibir confirmación después de cancelar una reserva para saber que fue cancelada correctamente. | Alta | MVP-21 | Criterio |  |
| HU-C70 | conocer las condiciones de cancelación antes de cancelar una reserva. | Media | MVP-21 | Criterio | Las condiciones son fijas para todos los negocios (D4). |
| HU-C71 | modificar la fecha de una reserva para cambiarla a otro día disponible. | Media | Fuera | Fuera |  |
| HU-C72 | modificar el horario de una reserva para elegir otro horario disponible. | Media | Fuera | Fuera |  |
| HU-C73 | cambiar el servicio reservado cuando las reglas del negocio lo permitan. | Baja | Fuera | Fuera |  |
| HU-C74 | saber cuando no puedo modificar una reserva para conocer las restricciones existentes. | Media | Fuera | Fuera |  |

**Notificaciones**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-C75 | recibir una notificación cuando mi reserva sea registrada para saber que mi solicitud fue recibida. | Media | MVP-28 | Criterio |  |
| HU-C76 | recibir una notificación cuando mi reserva sea confirmada para saber que el negocio aceptó mi solicitud. | Media | MVP-28 | Base |  |
| HU-C77 | recibir una notificación cuando mi reserva sea rechazada para saber que debo buscar otra disponibilidad. | Media | MVP-28 | Base |  |
| HU-C78 | recibir una notificación cuando mi reserva sea cancelada para estar informado del cambio. | Media | MVP-28 | Criterio |  |
| HU-C79 | recibir un recordatorio antes de mi reserva para recordar que tengo un servicio programado. | Baja | Fuera | Fuera |  |
| HU-C80 | consultar mis notificaciones para revisar información relacionada con mis reservas. | Baja | MVP-28 | Criterio |  |

**Favoritos**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-C81 | guardar un negocio como favorito para encontrarlo fácilmente posteriormente. | Baja | Fuera | Fuera |  |
| HU-C82 | consultar mis negocios favoritos para acceder rápidamente a ellos. | Baja | Fuera | Fuera |  |
| HU-C83 | eliminar un negocio de favoritos para mantener organizada mi lista. | Baja | Fuera | Fuera |  |
| HU-C84 | guardar servicios como favoritos para encontrarlos posteriormente. | Baja | Fuera | Fuera |  |

**Calificaciones y reseñas**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-C85 | calificar un servicio recibido para compartir mi experiencia. | Baja | Fuera | Fuera |  |
| HU-C86 | escribir una reseña sobre un servicio recibido para ayudar a otros clientes. | Baja | Fuera | Fuera |  |
| HU-C87 | consultar las calificaciones de un negocio para conocer la experiencia de otros clientes. | Baja | Fuera | Fuera |  |
| HU-C88 | consultar las reseñas de un negocio para obtener referencias antes de reservar. | Baja | Fuera | Fuera |  |
| HU-C89 | modificar mi reseña cuando sea necesario para mantener actualizada mi opinión. | Baja | Fuera | Fuera |  |
| HU-C90 | eliminar mi reseña para retirar una opinión que ya no deseo mantener publicada. | Baja | Fuera | Fuera |  |

**Ubicación**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-C91 | consultar la ubicación de un negocio para saber dónde se encuentra. | Media | MVP-15 | Duplicado de HU-C22 |  |
| HU-C92 | visualizar un negocio en un mapa para identificar su ubicación. | Baja | Fuera | Fuera |  |
| HU-C93 | encontrar negocios cercanos a mi ubicación para elegir servicios próximos a mí. | Baja | Fuera | Fuera |  |
| HU-C94 | calcular una ruta hacia un negocio para saber cómo llegar. | Baja | Fuera | Fuera |  |

**Comunicación con el negocio**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-C102 | comunicarme con un negocio para resolver dudas sobre sus servicios. | Baja | Fuera | Fuera |  |
| HU-C103 | enviar un mensaje a un negocio antes de reservar para aclarar dudas. | Baja | Fuera | Fuera |  |
| HU-C104 | consultar mis conversaciones con los negocios para revisar mensajes anteriores. | Baja | Fuera | Fuera |  |
| HU-C105 | recibir una notificación cuando un negocio responda mi mensaje. | Baja | Fuera | Fuera |  |

**Soporte**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-C114 | consultar una sección de ayuda para resolver dudas sobre el uso de Conecta. | Baja | Fuera | Fuera |  |
| HU-C115 | consultar preguntas frecuentes para encontrar rápidamente respuestas a problemas comunes. | Baja | Fuera | Fuera |  |
| HU-C116 | reportar un problema para solicitar ayuda cuando encuentre un error. | Baja | Fuera | Fuera |  |
| HU-C117 | contactar al soporte para recibir asistencia con mi cuenta o reservas. | Baja | Fuera | Fuera |  |

**Reportes**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-C118 | reportar un negocio para informar sobre contenido o comportamiento inapropiado. | Baja | Fuera | Fuera |  |
| HU-C119 | reportar una reseña para informar sobre contenido que incumpla las reglas de la plataforma. | Baja | Fuera | Fuera |  |
| HU-C120 | reportar un problema con una reserva para solicitar atención sobre una situación ocurrida. | Baja | Fuera | Fuera |  |

### Épicas — Negocio

**Registro y acceso del negocio**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-N01 | registrarme en Conecta para crear una cuenta y publicar mis servicios. | Alta | MVP-02 | Base |  |
| HU-N02 | iniciar sesión para acceder a las funciones de administración de mi negocio. | Alta | MVP-03 | Base |  |
| HU-N03 | cerrar sesión para proteger mi cuenta cuando termine de utilizar la plataforma. | Media | MVP-03 | Criterio |  |
| HU-N04 | recuperar mi contraseña para volver a acceder a mi cuenta si la olvido. | Media | MVP-04 | Base |  |
| HU-N05 | cambiar mi contraseña para mantener segura mi cuenta. | Media | MVP-04 | Criterio |  |
| HU-N06 | que el sistema valide mis datos durante el registro para evitar información incorrecta o incompleta. | Alta | MVP-02 | Criterio |  |
| HU-N07 | recibir una confirmación cuando mi registro sea exitoso para saber que mi cuenta fue creada correctamente. | Media | MVP-02 | Criterio |  |
| HU-N08 | activar o desactivar mi cuenta para controlar temporalmente mi presencia en la plataforma. | Baja | Fuera | Fuera |  |

**Perfil del negocio**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-N09 | consultar mi perfil para visualizar la información que tengo registrada. | Alta | MVP-06 | Criterio |  |
| HU-N10 | registrar la información de mi negocio para presentarlo a los clientes. | Alta | MVP-06 | Base |  |
| HU-N11 | editar el nombre de mi negocio para mantener actualizada mi información. | Alta | MVP-06 | Criterio |  |
| HU-N12 | agregar una descripción para explicar a los clientes qué ofrece mi negocio. | Alta | MVP-06 | Criterio |  |
| HU-N13 | actualizar mi número telefónico para mantener un medio de contacto vigente. | Media | MVP-06 | Criterio |  |
| HU-N14 | actualizar mi correo electrónico para mantener mis datos de contacto actualizados. | Media | MVP-06 | Criterio |  |
| HU-N15 | registrar la dirección de mi negocio para que los clientes puedan conocer su ubicación. | Alta | MVP-06 | Criterio |  |
| HU-N16 | agregar imágenes de mi negocio para mostrar a los clientes sus instalaciones o productos. | Baja | Fuera | Fuera |  |
| HU-N17 | actualizar la categoría de mi negocio para aparecer en búsquedas relacionadas. | Media | MVP-06 | Criterio | La categoría se elige de un catálogo (D7). |
| HU-N18 | consultar cómo se muestra mi perfil a los clientes para verificar que la información sea correcta. | Baja | Fuera | Fuera |  |

**Administración de servicios**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-N19 | crear un servicio para publicarlo en Conecta y ofrecerlo a los clientes. | Alta | MVP-07 | Base |  |
| HU-N20 | editar un servicio para mantener actualizada su información. | Alta | MVP-09 | Base |  |
| HU-N21 | eliminar un servicio para dejar de ofrecerlo. | Alta | MVP-09 | Base |  |
| HU-N22 | activar o desactivar un servicio para controlar temporalmente su disponibilidad. | Alta | MVP-09 | Base |  |
| HU-N23 | registrar el nombre de un servicio para identificarlo ante los clientes. | Alta | MVP-07 | Criterio |  |
| HU-N24 | agregar una descripción del servicio para explicar qué incluye. | Alta | MVP-07 | Criterio |  |
| HU-N25 | establecer el precio de un servicio para informar al cliente cuánto cuesta. | Alta | MVP-07 | Criterio |  |
| HU-N26 | establecer la duración de un servicio para que el sistema pueda gestionar correctamente los horarios. | Alta | MVP-07 | Criterio |  |
| HU-N27 | agregar imágenes de un servicio para mostrarlo visualmente a los clientes. | Baja | Fuera | Fuera |  |
| HU-N28 | asignar una categoría a un servicio para facilitar su búsqueda. | Media | Fuera | Fuera |  |
| HU-N29 | consultar mis servicios publicados para administrar la oferta de mi negocio. | Alta | MVP-08 | Base |  |
| HU-N30 | consultar mis servicios activos e inactivos para conocer cuáles están disponibles para los clientes. | Media | MVP-08 | Criterio |  |

**Categorías de servicios**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-N31 | consultar las categorías disponibles para clasificar mis servicios. | Media | Fuera | Fuera |  |
| HU-N32 | asignar una categoría a un servicio para facilitar que los clientes lo encuentren. | Media | Fuera | Fuera |  |
| HU-N33 | cambiar la categoría de un servicio para mantenerlo correctamente clasificado. | Baja | Fuera | Fuera |  |
| HU-N34 | crear una categoría personalizada para clasificar un servicio que no pertenece a las categorías existentes. | Baja | Fuera | Fuera |  |

**Horarios y disponibilidad**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-N35 | configurar mis horarios de atención para indicar cuándo puedo ofrecer mis servicios. | Alta | MVP-10 | Base |  |
| HU-N36 | modificar mis horarios de atención para mantener actualizada mi disponibilidad. | Alta | MVP-10 | Criterio |  |
| HU-N37 | establecer los días en los que trabajo para definir cuándo puedo recibir reservas. | Alta | MVP-10 | Criterio |  |
| HU-N38 | establecer mis días de descanso para evitar reservas cuando no estoy disponible. | Alta | MVP-10 | Criterio | Los días de descanso se marcan en el horario semanal. |
| HU-N39 | configurar diferentes horarios para distintos días para adaptar mi disponibilidad a mi operación. | Alta | MVP-10 | Criterio |  |
| HU-N40 | establecer horarios específicos para un servicio para controlar cuándo puede reservarse. | Alta | Fuera | Fuera |  |
| HU-N41 | consultar mi disponibilidad configurada para verificar que mis horarios sean correctos. | Media | MVP-10 | Criterio |  |
| HU-N42 | bloquear temporalmente un horario para evitar que los clientes puedan reservarlo. | Alta | MVP-11 | Base |  |
| HU-N43 | desbloquear un horario para volver a permitir reservas. | Media | MVP-11 | Criterio |  |
| HU-N44 | registrar días no laborables para evitar reservas durante esas fechas. | Media | MVP-11 | Criterio | Los días no laborables se registran como bloqueo de fecha. |
| HU-N45 | registrar vacaciones para indicar que no estaré disponible durante un periodo determinado. | Baja | MVP-11 | Criterio | Las vacaciones se registran como bloqueo de un rango de fechas. |

**Gestión de reservas**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-N46 | consultar las reservas realizadas por los clientes para administrar mis servicios. | Alta | MVP-22 | Base |  |
| HU-N47 | consultar las reservas pendientes para saber cuáles solicitudes requieren mi atención. | Alta | MVP-22 | Criterio |  |
| HU-N48 | consultar las reservas confirmadas para conocer los servicios que debo prestar. | Alta | MVP-22 | Criterio |  |
| HU-N49 | consultar las reservas canceladas para mantener un registro de las mismas. | Media | MVP-22 | Criterio |  |
| HU-N50 | consultar el detalle de una reserva para conocer toda la información relacionada con ella. | Alta | MVP-23 | Base |  |
| HU-N51 | consultar los datos del cliente asociados a una reserva para saber quién solicitó el servicio. | Alta | MVP-23 | Criterio |  |
| HU-N52 | consultar el servicio reservado para saber qué servicio debo proporcionar. | Alta | MVP-23 | Criterio |  |
| HU-N53 | consultar la fecha y hora de una reserva para organizar mi agenda. | Alta | MVP-23 | Criterio |  |
| HU-N54 | consultar las observaciones realizadas por el cliente para conocer información adicional sobre la reserva. | Media | MVP-23 | Criterio |  |

**Estados de las reservas**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-N55 | aceptar una reserva para confirmar al cliente que puede recibir el servicio. | Alta | MVP-24 | Base |  |
| HU-N56 | rechazar una reserva para indicar al cliente que no puedo atender su solicitud. | Alta | MVP-24 | Base |  |
| HU-N57 | cancelar una reserva para informar al cliente que el servicio ya no podrá realizarse. | Alta | MVP-26 | Base |  |
| HU-N58 | marcar una reserva como completada para registrar que el servicio fue realizado. | Media | MVP-27 | Base |  |
| HU-N59 | consultar el estado de cada reserva para conocer su situación actual. | Alta | MVP-22 | Criterio |  |
| HU-N60 | registrar el motivo de rechazo de una reserva para proporcionar información al cliente. | Media | MVP-24 | Criterio |  |
| HU-N61 | registrar el motivo de cancelación de una reserva para informar al cliente sobre el cambio. | Media | MVP-26 | Criterio |  |

**Gestión de clientes**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-N62 | consultar los clientes que han realizado reservas para conocer a quiénes debo atender. | Media | Fuera | Fuera |  |
| HU-N63 | consultar la información básica de un cliente para identificarlo en una reserva. | Media | MVP-23 | Criterio |  |
| HU-N64 | consultar el historial de reservas de un cliente para conocer sus servicios anteriores. | Baja | Fuera | Fuera |  |
| HU-N65 | consultar las próximas reservas de un cliente para organizar su atención. | Media | MVP-22 | Criterio |  |
| HU-N66 | identificar al cliente asociado a una reserva para saber quién solicitó el servicio. | Alta | MVP-23 | Duplicado de HU-N51 |  |

**Notificaciones**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-N67 | recibir una notificación cuando un cliente realice una reserva para saber que tengo una nueva solicitud. | Alta | MVP-29 | Base |  |
| HU-N68 | recibir una notificación cuando un cliente cancele una reserva para actualizar mi agenda. | Alta | MVP-29 | Base |  |
| HU-N69 | recibir una notificación cuando una reserva sea modificada para conocer los nuevos datos. | Media | Fuera | Fuera |  |
| HU-N70 | consultar mis notificaciones para revisar información importante de mi negocio. | Media | MVP-29 | Criterio |  |
| HU-N71 | marcar una notificación como leída para identificar cuáles ya revisé. | Baja | MVP-29 | Criterio | El aviso se marca como leído al abrirlo. |
| HU-N72 | recibir recordatorios de próximas reservas para organizar mi trabajo. | Baja | Fuera | Fuera |  |

**Panel del negocio**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-N73 | consultar un panel principal para conocer rápidamente la actividad de mi negocio. | Media | Fuera | Fuera |  |
| HU-N74 | consultar el número de reservas pendientes para saber cuántas solicitudes debo atender. | Media | Fuera | Fuera |  |
| HU-N75 | consultar mis próximas reservas para organizar mi agenda. | Media | MVP-22 | Duplicado de HU-N65 |  |
| HU-N76 | consultar el número de servicios publicados para conocer mi oferta actual. | Baja | Fuera | Fuera |  |
| HU-N77 | consultar el número de clientes atendidos para conocer mi actividad. | Baja | Fuera | Fuera |  |
| HU-N78 | consultar un resumen de mi actividad para conocer el funcionamiento general de mi negocio. | Baja | Fuera | Fuera |  |

**Calificaciones y reseñas**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-N79 | consultar las calificaciones recibidas para conocer la opinión de mis clientes. | Baja | Fuera | Fuera |  |
| HU-N80 | consultar las reseñas de mis clientes para conocer sus experiencias con mis servicios. | Baja | Fuera | Fuera |  |
| HU-N81 | consultar mi calificación promedio para conocer la valoración general de mis servicios. | Baja | Fuera | Fuera |  |
| HU-N82 | responder a una reseña para poder comunicarme con el cliente sobre su experiencia. | Baja | Fuera | Fuera |  |
| HU-N83 | reportar una reseña para informar si considero que incumple las reglas de la plataforma. | Baja | Fuera | Fuera |  |

**Comunicación con clientes**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-N96 | recibir mensajes de los clientes para resolver dudas sobre mis servicios. | Baja | Fuera | Fuera |  |
| HU-N97 | responder mensajes de los clientes para proporcionar información sobre mis servicios. | Baja | Fuera | Fuera |  |
| HU-N98 | iniciar una conversación con un cliente para comunicar información relacionada con una reserva. | Baja | Fuera | Fuera |  |
| HU-N99 | consultar mis conversaciones para revisar mensajes anteriores. | Baja | Fuera | Fuera |  |
| HU-N100 | recibir una notificación cuando un cliente me envíe un mensaje para poder responder oportunamente. | Baja | Fuera | Fuera |  |

**Ubicación del negocio**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-N101 | registrar mi dirección para indicar a los clientes dónde se encuentra mi establecimiento. | Alta | MVP-06 | Duplicado de HU-N15 |  |
| HU-N102 | editar mi dirección para mantener actualizada mi ubicación. | Media | MVP-06 | Criterio |  |
| HU-N103 | visualizar mi ubicación en un mapa para verificar que sea correcta. | Baja | Fuera | Fuera |  |
| HU-N104 | registrar mi ubicación geográfica para facilitar que los clientes encuentren mi establecimiento. | Baja | Fuera | Fuera |  |

**Configuración del negocio**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-N105 | configurar mis políticas de cancelación para establecer las condiciones aplicables a las reservas. | Media | Fuera | Fuera |  |
| HU-N106 | establecer con cuánto tiempo de anticipación puede realizarse una reserva para controlar mi agenda. | Media | Fuera | Fuera |  |
| HU-N107 | establecer con cuánto tiempo de anticipación puede cancelarse una reserva para organizar mi disponibilidad. | Media | Fuera | Fuera |  |
| HU-N108 | activar o desactivar las reservas para controlar temporalmente si los clientes pueden solicitar mis servicios. | Alta | MVP-12 | Base |  |
| HU-N109 | configurar mis preferencias de notificaciones para decidir qué avisos deseo recibir. | Baja | Fuera | Fuera |  |

**Estadísticas**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-N110 | consultar el número de reservas realizadas para conocer la demanda de mis servicios. | Baja | Fuera | Fuera |  |
| HU-N111 | consultar los servicios más reservados para identificar cuáles tienen mayor demanda. | Baja | Fuera | Fuera |  |
| HU-N112 | consultar las reservas por periodo para analizar la actividad de mi negocio. | Baja | Fuera | Fuera |  |
| HU-N113 | consultar el número de cancelaciones para conocer la frecuencia con la que se cancelan mis reservas. | Baja | Fuera | Fuera |  |
| HU-N114 | consultar el número de clientes atendidos para conocer el alcance de mis servicios. | Baja | Fuera | Fuera |  |

**Soporte**

| ID | Historia original ("Como …, quiero …") | Prioridad | Destino | Cómo se usó | Ajuste |
|---|---|---|---|---|---|
| HU-N115 | consultar una sección de ayuda para resolver dudas sobre el uso de Conecta. | Baja | Fuera | Fuera |  |
| HU-N116 | consultar preguntas frecuentes para encontrar respuestas a problemas comunes. | Baja | Fuera | Fuera |  |
| HU-N117 | reportar un problema para solicitar ayuda cuando encuentre un error. | Baja | Fuera | Fuera |  |
| HU-N118 | contactar al soporte para recibir asistencia con mi cuenta o reservas. | Baja | Fuera | Fuera |  |

