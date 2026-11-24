# Glosario

Usen estos términos en issues, código y pantallas para que todos hablen igual.

| Término | Significa | En código |
|---|---|---|
| Cliente | Persona que busca servicios y los reserva. Usa la app Flutter. | `cliente` |
| Negocio | Quien ofrece servicios y atiende reservas. Usa la PWA. | `negocio` |
| Perfil completo | El negocio ya registró nombre, descripción, categoría, teléfono, correo de contacto y dirección (RN-10). Sin esto no publica servicios. | `perfilCompleto` |
| Negocio visible | Negocio activo, con perfil completo y al menos un servicio activo. Solo estos salen en la lista y la búsqueda de la app del cliente (RN-11). | `visible` |
| Servicio | Lo que el negocio ofrece, con nombre, descripción, precio y duración (RN-18). Puede estar activo o inactivo. | `servicio` |
| Horario de atención | Días laborables y horas de apertura y cierre de cada día. Un solo turno por día. | `horario` |
| Bloqueo | Fecha, rango de fechas u horas en que el negocio no recibe reservas (vacaciones, días no laborables, imprevistos). | `bloqueo` |
| Disponibilidad | Horarios de inicio en los que un servicio cabe completo, dentro del horario de atención, sin chocar con reservas activas ni bloqueos. | `disponibilidad` |
| Solicitud | Reserva recién enviada, en estado Pendiente, que espera respuesta del negocio. | — |
| Reserva activa | Reserva Pendiente o Confirmada. Ocupa el horario. | — |
| Folio | Identificador corto que se le muestra al cliente para consultar su reserva. Formato `SRV-` y 6 caracteres, por ejemplo `SRV-7KQ2MX`. | `folio` |
| Vencimiento | Paso automático de Pendiente a Rechazada por vencimiento cuando el negocio no responde a tiempo (2 h o la hora de la cita). | `venceEn` |
| Retirar | El cliente cancela una solicitud Pendiente. | — |
| Pausar reservas | El negocio deja de recibir reservas nuevas temporalmente; su perfil sigue visible. | `aceptaReservas` |
| Aviso | Notificación dentro de la app; también llega como push si el usuario dio permiso. | `notificacion` |
| Categoría | Clasificación del negocio dentro del sector, tomada del catálogo (D7). | `categoriaId` |
| Categoría de servicio | Clasificación opcional de un servicio, del catálogo de su categoría de negocio o personalizada (hasta 40 caracteres), nunca las dos (T19). No se copia a la reserva. | `categorias-servicio` |
| Reprogramar | El cliente cambia la fecha u hora de una reserva Pendiente o Confirmada (hasta 24 h antes). Queda Pendiente, sin alargar el plazo de vencimiento (T18, T19). | `RESERVA_REPROGRAMADA` |
| Cliente eliminado | Nombre que ve el negocio en las reservas pasadas de un cliente que borró su cuenta (T19). | — |

## Estados de una reserva

| Estado | En código | Ocupa horario |
|---|---|---|
| Pendiente | `pendiente` | Sí |
| Confirmada | `confirmada` | Sí |
| Rechazada | `rechazada` | No |
| Rechazada por vencimiento | `rechazada_vencimiento` | No |
| Cancelada | `cancelada` | No |
| Completada | `completada` | No |
