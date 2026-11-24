# Reglas de negocio

Fuente de verdad de las reglas de Servia. Sale de `fuentes/Documento_Servia_corregido.docx`, donde la columna *Motivo del cambio* explica cada regla corregida o renumerada. Cada ID es único.

Cuando una historia, una tarea o el código citen una regla, usen estos IDs. Si una regla cambia, se cambia aquí, en el Word corregido y en `docs/decisiones.md` (ver la skill `actualizar-contexto`).

## Cuentas y acceso (RN-01 a RN-09)

| ID | Regla |
|---|---|
| RN-01 | Un usuario debe tener una cuenta registrada para utilizar las funciones que requieran autenticación. |
| RN-02 | Un correo electrónico solo puede estar asociado a una cuenta. |
| RN-03 | Un usuario debe iniciar sesión para realizar una reserva. |
| RN-04 | Un usuario debe iniciar sesión para administrar su información personal. |
| RN-05 | Un negocio debe tener una cuenta registrada para publicar servicios. |
| RN-06 | Un negocio solo puede administrar la información correspondiente a su propia cuenta. |
| RN-07 | Un cliente no puede modificar la información de un negocio. |
| RN-08 | Una cuenta desactivada no podrá realizar las operaciones restringidas por el sistema. |
| RN-09 | Una cuenta solo podrá ser de un tipo: Negocio o Cliente, nunca de ambos. |

## Negocio (RN-10 a RN-16)

| ID | Regla |
|---|---|
| RN-10 | Todo negocio debe contar con nombre, descripción, categoría, información de contacto y ubicación registrada para publicar servicios. |
| RN-11 | Un negocio debe tener al menos un servicio activo para aparecer como opción disponible para reservas. |
| RN-12 | Un negocio puede tener múltiples servicios. |
| RN-13 | Un negocio puede activar o desactivar temporalmente su disponibilidad para recibir reservas. |
| RN-14 | Un negocio desactivado no podrá recibir nuevas reservas. |
| RN-15 | Un negocio solo puede modificar o eliminar sus propios servicios. |
| RN-16 | Un servicio desactivado no podrá ser reservado por los clientes. |

## Servicios (RN-17 a RN-24)

| ID | Regla |
|---|---|
| RN-17 | Todo servicio debe pertenecer a un negocio. |
| RN-18 | Todo servicio debe tener nombre, descripción, precio y duración. |
| RN-19 | El precio de un servicio debe ser igual o mayor a cero. |
| RN-20 | La duración de un servicio debe ser mayor a cero. |
| RN-21 | Un servicio debe estar activo para poder ser reservado. |
| RN-22 | Un negocio puede modificar la información de sus servicios. |
| RN-23 | Un negocio solo podrá eliminar un servicio que nunca haya tenido reservas; si ya tuvo reservas, deberá desactivarlo. |
| RN-24 | Cuando un servicio deje de ofrecerse, podrá desactivarse para conservar el historial de reservas anteriores. |

## Horarios y disponibilidad (RN-25 a RN-34)

| ID | Regla |
|---|---|
| RN-25 | Un negocio debe configurar su horario antes de recibir reservas. |
| RN-26 | Un horario debe pertenecer a un negocio. |
| RN-27 | Un negocio puede tener diferentes horarios según el día de la semana. |
| RN-28 | El sistema no debe mostrar horarios fuera del horario de atención configurado. |
| RN-29 | Un cliente solo podrá seleccionar horarios disponibles. |
| RN-30 | El negocio atiende una reserva a la vez: un horario ocupado por una reserva Pendiente o Confirmada no podrá reservarse nuevamente. |
| RN-31 | El sistema debe verificar nuevamente la disponibilidad antes de confirmar una reserva. |
| RN-32 | Un negocio puede bloquear fechas u horarios específicos. |
| RN-33 | Un horario bloqueado no podrá recibir nuevas reservas. |
| RN-34 | Los días de descanso y vacaciones no deberán mostrar disponibilidad para reservas. |

## Reservas (RN-35 a RN-46)

| ID | Regla |
|---|---|
| RN-35 | Solo un cliente autenticado puede realizar una reserva. |
| RN-36 | Una reserva debe estar asociada a un cliente, negocio y servicio. |
| RN-37 | Una reserva debe contener fecha y hora. |
| RN-38 | Una reserva solo puede realizarse dentro de los horarios disponibles del negocio. |
| RN-39 | Una reserva no puede realizarse en un horario que ya no esté disponible. |
| RN-40 | El sistema debe verificar la disponibilidad antes de registrar una reserva. |
| RN-41 | Una vez registrada una reserva, aunque esté Pendiente, el sistema debe ocupar ese horario. El horario se libera si la reserva es rechazada, vence o se cancela. |
| RN-42 | Una reserva debe tener un estado. |
| RN-43 | Toda reserva nueva inicia en estado Pendiente hasta que el negocio la acepte o la rechace. |
| RN-44 | Una reserva no puede ser modificada por un usuario que no esté autorizado. |
| RN-45 | Un cliente solo puede consultar y administrar sus propias reservas. |
| RN-46 | Un negocio solo puede consultar y administrar las reservas correspondientes a sus servicios. |

## Estados de la reserva (RN-47 a RN-54)

| ID | Regla |
|---|---|
| RN-47 | Toda reserva debe tener un estado. |
| RN-48 | Los estados permitidos serán: Pendiente, Confirmada, Rechazada, Rechazada por vencimiento, Cancelada y Completada. |
| RN-49 | Una reserva Pendiente puede ser confirmada o rechazada por el negocio, o retirada por el cliente antes de la cita. |
| RN-50 | Una reserva Confirmada puede ser cancelada por el cliente hasta 24 horas antes de la cita, y por el negocio antes de la cita indicando el motivo. |
| RN-51 | Una reserva Confirmada puede pasar a Completada cuando el servicio haya sido realizado. |
| RN-52 | Una reserva Rechazada no puede volver a Confirmada. |
| RN-53 | Una reserva Cancelada no puede volver a Confirmada. |
| RN-54 | Una reserva Completada no puede ser modificada. |

## Flujo de aprobación (RN-55 a RN-62)

| ID | Regla |
|---|---|
| RN-55 | Toda nueva reserva tendrá inicialmente el estado pendiente |
| RN-56 | El negocio deberá aceptar o rechazar una solicitud de reserva. |
| RN-57 | El negocio tendrá un máximo de 2 horas para responder una solicitud, o hasta la hora de inicio de la reserva si ésta llega antes. |
| RN-58 | Si transcurre el tiempo máximo sin respuesta, la reserva cambiará automáticamente a Rechazada por vencimiento. |
| RN-59 | Una reserva rechazada por vencimiento no podrá ser confirmada posteriormente. |
| RN-60 | El cliente será notificado cuando su reserva sea aceptada, rechazada, cancelada por el negocio o haya vencido. |
| RN-61 | Una reserva solo podrá ser confirmada si el horario continúa disponible. |
| RN-62 | El negocio podrá establecer una anticipación mínima para las reservas (fuera del MVP). |

## Ciclo de vida de una reserva

Resume RN-41, RN-43, RN-47 a RN-62 y las decisiones D1, D2, D4 y D5, más la reprogramación de T18 y T19 (fuera de las 29 historias).

```mermaid
stateDiagram-v2
    [*] --> Pendiente: el cliente envía la solicitud (ocupa el horario)
    Pendiente --> Confirmada: el negocio acepta (el horario sigue disponible)
    Pendiente --> Rechazada: el negocio rechaza (con motivo)
    Pendiente --> RechazadaPorVencimiento: pasan 2 h o llega la hora de la cita
    Pendiente --> Cancelada: el cliente la retira antes de la cita
    Confirmada --> Pendiente: el cliente la reprograma (hasta 24 h antes; solo por reprogramación)
    Pendiente --> Pendiente: el cliente la reprograma (el plazo no se alarga)
    Confirmada --> Cancelada: cliente (hasta 24 h antes) o negocio (antes de la cita, con motivo)
    Confirmada --> Completada: el negocio la marca después de la hora de inicio
    Rechazada --> [*]
    RechazadaPorVencimiento --> [*]
    Cancelada --> [*]
    Completada --> [*]
```

- Los estados finales (Rechazada, Rechazada por vencimiento, Cancelada y Completada) nunca regresan a Confirmada (RN-52, RN-53, RN-59) y una Completada no se modifica (RN-54).
- Pendiente y Confirmada ocupan el horario del negocio. Los demás estados lo liberan (RN-41, decisión D2).
- **Reprogramar (T18, T19):** es la única forma de pasar de Confirmada a Pendiente. El cliente reprograma una Pendiente antes de la cita o una Confirmada hasta 24 horas antes (mismo límite de RN-50). La reserva queda Pendiente (RN-43, RN-55) y el negocio la acepta o la rechaza como cualquier solicitud (RN-56). Libera el horario anterior y ocupa el nuevo (RN-41), verificado en transacción (RN-40). El plazo de respuesta (RN-57) no se alarga: una Pendiente conserva `venceEn = min(venceEn original, nuevo inicio)` y una Confirmada que vuelve a Pendiente recibe `venceEn = min(ahora + 2 h, nuevo inicio)`. Una Completada no se reprograma (RN-54) y las demás no vuelven a Confirmada (RN-52, RN-53, RN-59).
- El negocio atiende una reserva a la vez: dos reservas activas no se pueden traslapar (RN-30, decisión D3).
