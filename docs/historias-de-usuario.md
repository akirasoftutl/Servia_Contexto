# Historias de usuario

Backlog completo de Servia. Sale de `fuentes/Historias_de_Usuario_Servia_corregido.ods`. La columna *Motivo del cambio* dice si la historia entra al MVP (y en qué historia `MVP-xx` quedó) o por qué queda fuera.

Para trabajar el MVP usen `docs/mvp.md`. Este archivo sirve para saber de dónde viene cada historia y qué queda pendiente para después.

## Backlog de épicas

| Orden | ID | Épica | Módulo | Prioridad | Motivo | Motivo del cambio |
|---|---|---|---|---|---|---|
| 1 | N01 | Registro y acceso del negocio | Negocio | 🔴 Muy alta | Sin negocios registrados no existen servicios que ofrecer. |  |
| 2 | N02 | Perfil del negocio | Negocio | 🔴 Muy alta | Permite presentar la información básica del negocio al cliente. |  |
| 3 | N03 | Administración de servicios | Negocio | 🔴 Muy alta | Es necesario que los negocios publiquen qué servicios ofrecen. |  |
| 4 | N05 | Horarios y disponibilidad | Negocio | 🔴 Muy alta | Sin disponibilidad no se puede construir correctamente el sistema de reservas. |  |
| 5 | C01 | Registro y acceso del cliente | Cliente | 🔴 Muy alta | El cliente necesita una cuenta para utilizar las funciones principales. |  |
| 6 | C03 | Descubrimiento de negocios | Cliente | 🔴 Muy alta | Permite al cliente encontrar negocios y servicios. |  |
| 7 | C04 | Información del negocio | Cliente | 🔴 Muy alta | El cliente necesita conocer el servicio antes de reservar. |  |
| 8 | C05 | Consulta de servicios | Cliente | 🔴 Muy alta | El cliente necesita ver precio, duración y descripción del servicio antes de reservar. | Faltaba en el backlog aunque sus historias (HU-C37 a HU-C42) sí están en la hoja de épicas. Entra al MVP (MVP-16 y MVP-17). |
| 9 | C06 | Disponibilidad | Cliente | 🔴 Muy alta | Permite consultar fechas y horarios disponibles. |  |
| 10 | C07 | Reservaciones | Cliente | 🔴 Muy alta | Es una de las funciones centrales de Servia. | Se cambió "Conecta" por "Servia" (nombre oficial). |
| 11 | N06 | Gestión de reservas | Negocio | 🔴 Muy alta | Permite al negocio recibir y administrar las reservas. |  |
| 12 | N07 | Estados de las reservas | Negocio | 🔴 Muy alta | Permite aceptar, rechazar, cancelar y completar reservas. |  |
| 13 | C08 | Mis reservas | Cliente | 🟠 Alta | Permite al cliente consultar las reservas que realizó. |  |
| 14 | C09 | Cancelación/modificación | Cliente | 🟠 Alta | Permite administrar una reserva después de realizarla. |  |
| 15 | N09 | Notificaciones | Negocio | 🟠 Alta | Informa al negocio sobre nuevas reservas y cambios. |  |
| 16 | C10 | Notificaciones | Cliente | 🟠 Alta | Informa al cliente sobre cambios en sus reservas. |  |
| 17 | N16 | Configuración del negocio | Negocio | 🟠 Alta | Permite definir reglas que afectan las reservas. |  |
| 18 | C02 | Perfil del cliente | Cliente | 🟠 Alta | Permite administrar los datos del cliente. | Prioridad de Media a Alta: el documento incluye "Administrar su cuenta" en el MVP (MVP-05). Se movió junto a las épicas de prioridad Alta. |
| 19 | N15 | Ubicación del negocio | Negocio | 🟡 Media | Facilita que el cliente encuentre físicamente el negocio. |  |
| 20 | N04 | Categorías de servicios | Negocio | 🟡 Media | Permite clasificar los servicios para facilitar su búsqueda. | Faltaba en el backlog (HU-N31 a HU-N34). Queda fuera del MVP: la categoría será del negocio y saldrá de un catálogo (decisión D7). |
| 21 | C13 | Ubicación | Cliente | 🟡 Media | Facilita que el cliente llegue al negocio. | Faltaba en el backlog (HU-C91 a HU-C94). Se le asignó el ID C13, que estaba libre. En el MVP solo se muestra la dirección (MVP-15); el mapa queda fuera. |
| 22 | N08 | Gestión de clientes | Negocio | 🟡 Media | Facilita al negocio consultar información relacionada con sus clientes. |  |
| 23 | N10 | Panel del negocio | Negocio | 🟡 Media | Facilita visualizar rápidamente la actividad del negocio. |  |
| 24 | N11 | Calificaciones y reseñas | Negocio | 🟢 Baja | Aporta confianza y retroalimentación, pero no es necesaria para reservar. |  |
| 25 | C11 | Calificaciones y reseñas | Cliente | 🟢 Baja | Funcionalidad complementaria. |  |
| 26 | C12 | Favoritos | Cliente | 🟢 Baja | Funcionalidad complementaria. | Faltaba en el backlog (HU-C81 a HU-C84). Se le asignó el ID C12, que estaba libre. Queda fuera del MVP. |
| 27 | N12 | Promociones y descuentos | Negocio | 🟢 Baja | Mejora la plataforma, pero no es necesaria para el flujo principal. |  |
| 28 | C16 | Promociones | Cliente | 🟢 Baja | Depende de que exista el módulo de promociones. |  |
| 29 | N14 | Comunicación con clientes | Negocio | 🟢 Baja | Puede facilitar la comunicación, pero no es indispensable para el MVP. |  |
| 30 | C15 | Comunicación con negocios | Cliente | 🟢 Baja | Funcionalidad complementaria. |  |
| 31 | N13 | Pagos | Negocio | 🟢 Baja | Solo necesaria si Servia procesará pagos. | Se cambió "Conecta" por "Servia" (nombre oficial). |
| 32 | C14 | Pagos | Cliente | 🟢 Baja | Puede dejarse fuera si el pago ocurre directamente con el negocio. |  |
| 33 | N17 | Estadísticas | Negocio | 🟢 Baja | Funcionalidad administrativa posterior al MVP. |  |
| 34 | N18 | Soporte | Negocio | 🟢 Baja | No es necesaria para el funcionamiento principal. |  |
| 35 | C17 | Soporte | Cliente | 🟢 Baja | Puede implementarse posteriormente. |  |
| 36 | N19 | Reportes | Negocio | 🟢 Baja | Funcionalidad complementaria. |  |
| 37 | C19 | Reportes | Cliente | 🟢 Baja | Funcionalidad complementaria. |  |

## Épicas del cliente

### Registro y acceso del cliente

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-C01 | Como cliente, quiero registrarme en Servia para crear una cuenta y utilizar la plataforma. | Alta | Entra al MVP: es la base de MVP-01. Se cambió "Conecta" por "Servia" (nombre oficial). |
| HU-C02 | Como cliente, quiero iniciar sesión para acceder a las funcionalidades de mi cuenta. | Alta | Entra al MVP: es la base de MVP-03. |
| HU-C03 | Como cliente, quiero cerrar sesión para proteger mi cuenta cuando termine de utilizar la aplicación. | Media | Entra al MVP: se juntó en MVP-03 como criterio de aceptación. |
| HU-C04 | Como cliente, quiero recuperar mi contraseña para volver a acceder a mi cuenta si la olvido. | Media | Entra al MVP: es la base de MVP-04. |
| HU-C05 | Como cliente, quiero cambiar mi contraseña para mantener segura mi cuenta. | Media | Entra al MVP: se juntó en MVP-04 como criterio de aceptación. |
| HU-C06 | Como cliente, quiero recibir un mensaje cuando mis datos de acceso sean incorrectos para saber que debo corregirlos. | Media | Entra al MVP: se juntó en MVP-03 como criterio de aceptación. |
| HU-C07 | Como cliente, quiero saber si mi registro fue exitoso para confirmar que mi cuenta fue creada correctamente. | Media | Entra al MVP: se juntó en MVP-01 como criterio de aceptación. |
| HU-C08 | Como cliente, quiero que el sistema valide mis datos durante el registro para evitar información incorrecta o incompleta. | Alta | Entra al MVP: se juntó en MVP-01 como criterio de aceptación. |

### Perfil del cliente

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-C09 | Como cliente, quiero consultar mi perfil para visualizar mis datos personales. | Media | Entra al MVP: es la base de MVP-05. |
| HU-C10 | Como cliente, quiero editar mi información personal para mantener mis datos actualizados. | Media | Entra al MVP: es la base de MVP-05. |
| HU-C11 | Como cliente, quiero agregar una fotografía de perfil para personalizar mi cuenta. | Baja | Fuera del MVP por ahora. Prioridad Baja. Requiere guardar archivos. |
| HU-C12 | Como cliente, quiero actualizar mi número telefónico para mantener un medio de contacto vigente. | Media | Entra al MVP: se juntó en MVP-05 como criterio de aceptación. |
| HU-C13 | Como cliente, quiero actualizar mi correo electrónico para mantener mis datos de contacto actualizados. | Media | Entra al MVP: se juntó en MVP-05 como criterio de aceptación. |
| HU-C14 | Como cliente, quiero eliminar mi cuenta para dejar de utilizar la plataforma. | Baja | Fuera del MVP por ahora. Prioridad Baja. Antes hay que definir qué pasa con las reservas y el historial. |
| HU-C15 | Como cliente, quiero consultar mis datos de contacto antes de realizar una reserva para verificar que sean correctos. | Baja | Entra al MVP: se juntó en MVP-18 como criterio de aceptación. Ajuste: Se cumple en el resumen previo a reservar (MVP-18), no en el perfil. |

### Descubrimiento de negocios

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-C16 | Como cliente, quiero consultar los negocios disponibles para encontrar servicios que sean de mi interés. | Alta | Entra al MVP: es la base de MVP-13. |
| HU-C17 | Como cliente, quiero buscar negocios por nombre para encontrar rápidamente un negocio específico. | Alta | Entra al MVP: es la base de MVP-14. |
| HU-C18 | Como cliente, quiero buscar negocios por categoría para encontrar servicios relacionados con mis necesidades. | Alta | Entra al MVP: es la base de MVP-14. |
| HU-C19 | Como cliente, quiero buscar negocios por tipo de servicio para encontrar proveedores que ofrezcan lo que necesito. | Alta | Entra al MVP: se juntó en MVP-14 como criterio de aceptación. Ajuste: "Tipo de servicio" se interpreta como el nombre del servicio, porque las categorías de servicio quedan fuera (D7). |
| HU-C20 | Como cliente, quiero filtrar los negocios para reducir los resultados y encontrar opciones más relevantes. | Media | Entra al MVP: se juntó en MVP-14 como criterio de aceptación. Ajuste: El filtro del MVP es por categoría. |
| HU-C21 | Como cliente, quiero ordenar los resultados para consultar los negocios según diferentes criterios. | Baja | Fuera del MVP por ahora. Prioridad Baja. |
| HU-C22 | Como cliente, quiero consultar la ubicación de un negocio para saber dónde se encuentra. | Media | Entra al MVP: se juntó en MVP-15 como criterio de aceptación. |
| HU-C23 | Como cliente, quiero consultar el horario de atención de un negocio para saber cuándo puedo acudir. | Alta | Entra al MVP: se juntó en MVP-15 como criterio de aceptación. |
| HU-C24 | Como cliente, quiero consultar información de contacto de un negocio para poder comunicarme con él cuando sea necesario. | Media | Entra al MVP: se juntó en MVP-15 como criterio de aceptación. |
| HU-C25 | Como cliente, quiero identificar si un negocio está disponible para reservas para saber si puedo contratar sus servicios mediante Servia. | Alta | Entra al MVP: se juntó en MVP-13 como criterio de aceptación. Ajuste: El negocio sigue visible, marcado como "No acepta reservas". Se cambió "Conecta" por "Servia" (nombre oficial). |
| HU-C26 | Como cliente, quiero ver los negocios destacados para descubrir nuevas opciones de servicios. | Baja | Fuera del MVP por ahora. Prioridad Baja. |

### Información del negocio

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-C27 | Como cliente, quiero consultar el perfil de un negocio para conocer información sobre él. | Alta | Entra al MVP: es la base de MVP-15. |
| HU-C28 | Como cliente, quiero consultar la descripción de un negocio para conocer qué servicios ofrece. | Alta | Entra al MVP: se juntó en MVP-15 como criterio de aceptación. |
| HU-C29 | Como cliente, quiero consultar los servicios que ofrece un negocio para elegir el que necesito. | Alta | Entra al MVP: es la base de MVP-16. |
| HU-C30 | Como cliente, quiero consultar el precio de cada servicio para conocer su costo antes de reservar. | Alta | Entra al MVP: se juntó en MVP-16 como criterio de aceptación. |
| HU-C31 | Como cliente, quiero consultar la duración de un servicio para saber cuánto tiempo requiere. | Alta | Entra al MVP: se juntó en MVP-16 como criterio de aceptación. |
| HU-C32 | Como cliente, quiero consultar imágenes del negocio o de sus servicios para conocer mejor lo que ofrece. | Baja | Fuera del MVP por ahora. Prioridad Baja. Requiere guardar archivos. |
| HU-C33 | Como cliente, quiero consultar la dirección del negocio para saber dónde recibiré el servicio. | Alta | Entra al MVP: repite lo que dice HU-C22; se juntó en MVP-15. |
| HU-C34 | Como cliente, quiero consultar los horarios de atención del negocio para saber cuándo puedo solicitar un servicio. | Alta | Entra al MVP: repite lo que dice HU-C23; se juntó en MVP-15. |
| HU-C35 | Como cliente, quiero consultar las condiciones de un servicio para conocer sus restricciones antes de reservar. | Media | Fuera del MVP por ahora. Depende de las políticas configurables (HU-N105 a HU-N107). |
| HU-C36 | Como cliente, quiero consultar las opiniones de otros clientes para conocer sus experiencias con el negocio. | Baja | Fuera del MVP por ahora. Prioridad Baja. No se necesita para reservar. |

### Consulta de servicios

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-C37 | Como cliente, quiero consultar un servicio para conocer sus características. | Alta | Entra al MVP: se juntó en MVP-16 como criterio de aceptación. |
| HU-C38 | Como cliente, quiero consultar el precio de un servicio para saber cuánto debo pagar. | Alta | Entra al MVP: repite lo que dice HU-C30; se juntó en MVP-16. |
| HU-C39 | Como cliente, quiero consultar la duración de un servicio para organizar mi tiempo. | Alta | Entra al MVP: repite lo que dice HU-C31; se juntó en MVP-16. |
| HU-C40 | Como cliente, quiero consultar la descripción de un servicio para saber qué incluye. | Alta | Entra al MVP: se juntó en MVP-16 como criterio de aceptación. |
| HU-C41 | Como cliente, quiero consultar la disponibilidad de un servicio para saber cuándo puedo reservarlo. | Alta | Entra al MVP: es la base de MVP-17. |
| HU-C42 | Como cliente, quiero seleccionar un servicio para iniciar el proceso de reserva. | Alta | Entra al MVP: se juntó en MVP-18 como criterio de aceptación. |

### Disponibilidad

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-C43 | Como cliente, quiero consultar las fechas disponibles para elegir cuándo recibir el servicio. | Alta | Entra al MVP: se juntó en MVP-17 como criterio de aceptación. |
| HU-C44 | Como cliente, quiero consultar los horarios disponibles para elegir una hora conveniente. | Alta | Entra al MVP: se juntó en MVP-17 como criterio de aceptación. |
| HU-C45 | Como cliente, quiero seleccionar una fecha para consultar los horarios disponibles de ese día. | Alta | Entra al MVP: se juntó en MVP-17 como criterio de aceptación. |
| HU-C46 | Como cliente, quiero saber si un horario ya fue reservado para evitar seleccionar un horario ocupado. | Alta | Entra al MVP: se juntó en MVP-17 como criterio de aceptación. |
| HU-C47 | Como cliente, quiero que el sistema actualice la disponibilidad después de una reserva para evitar reservas duplicadas. | Alta | Entra al MVP: se juntó en MVP-18 como criterio de aceptación. |
| HU-C48 | Como cliente, quiero saber cuándo un negocio no tiene disponibilidad para evitar intentar reservar horarios que no existen. | Alta | Entra al MVP: se juntó en MVP-17 como criterio de aceptación. |

### Reservaciones

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-C49 | Como cliente, quiero seleccionar un servicio para realizar una reserva. | Alta | Entra al MVP: repite lo que dice HU-C42; se juntó en MVP-18. |
| HU-C50 | Como cliente, quiero seleccionar una fecha para programar mi reserva. | Alta | Entra al MVP: repite lo que dice HU-C45; se juntó en MVP-18. |
| HU-C51 | Como cliente, quiero seleccionar un horario disponible para programar mi reserva. | Alta | Entra al MVP: repite lo que dice HU-C44; se juntó en MVP-18. |
| HU-C52 | Como cliente, quiero confirmar los datos de mi reserva antes de enviarla para asegurarme de que sean correctos. | Alta | Entra al MVP: se juntó en MVP-18 como criterio de aceptación. |
| HU-C53 | Como cliente, quiero realizar una reserva para asegurar un horario para el servicio que deseo. | Alta | Entra al MVP: es la base de MVP-18. |
| HU-C54 | Como cliente, quiero recibir confirmación de que mi reserva fue registrada correctamente. | Alta | Entra al MVP: se juntó en MVP-18 como criterio de aceptación. |
| HU-C55 | Como cliente, quiero consultar el precio total de mi reserva antes de confirmarla. | Alta | Entra al MVP: se juntó en MVP-18 como criterio de aceptación. |
| HU-C56 | Como cliente, quiero agregar observaciones a mi reserva para comunicar información adicional al negocio. | Media | Entra al MVP: se juntó en MVP-18 como criterio de aceptación. |
| HU-C57 | Como cliente, quiero recibir un identificador de mi reserva para poder consultarla posteriormente. | Media | Entra al MVP: se juntó en MVP-18 como criterio de aceptación. |
| HU-C58 | Como cliente, quiero evitar reservar un horario que ya no esté disponible para evitar conflictos. | Alta | Entra al MVP: repite lo que dice HU-C46; se juntó en MVP-18. |
| HU-C59 | Como cliente, quiero saber si mi reserva requiere aprobación del negocio para conocer el estado de mi solicitud. | Alta | Entra al MVP: se juntó en MVP-18 como criterio de aceptación. Ajuste: En el MVP toda reserva requiere aprobación (D1); se informa con el estado Pendiente. |

### Mis reservas

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-C60 | Como cliente, quiero consultar mis reservas para conocer los servicios que tengo programados. | Alta | Entra al MVP: es la base de MVP-19. |
| HU-C61 | Como cliente, quiero consultar las próximas reservas para saber qué servicios tengo pendientes. | Alta | Entra al MVP: se juntó en MVP-19 como criterio de aceptación. |
| HU-C62 | Como cliente, quiero consultar mis reservas anteriores para revisar mi historial. | Media | Entra al MVP: se juntó en MVP-19 como criterio de aceptación. |
| HU-C63 | Como cliente, quiero consultar el detalle de una reserva para conocer toda su información. | Alta | Entra al MVP: es la base de MVP-20. |
| HU-C64 | Como cliente, quiero consultar el estado de mi reserva para saber si está pendiente, confirmada, rechazada o cancelada. | Alta | Entra al MVP: se juntó en MVP-20 como criterio de aceptación. |
| HU-C65 | Como cliente, quiero consultar la fecha y hora de mi reserva para recordar cuándo tengo programado el servicio. | Alta | Entra al MVP: se juntó en MVP-20 como criterio de aceptación. |
| HU-C66 | Como cliente, quiero consultar el negocio asociado a mi reserva para saber dónde recibiré el servicio. | Alta | Entra al MVP: se juntó en MVP-20 como criterio de aceptación. |
| HU-C67 | Como cliente, quiero consultar el servicio asociado a mi reserva para saber qué servicio contraté. | Alta | Entra al MVP: se juntó en MVP-20 como criterio de aceptación. |

### Cancelación y modificación de reservas

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-C68 | Como cliente, quiero cancelar una reserva para liberar el horario cuando ya no pueda asistir. | Alta | Entra al MVP: es la base de MVP-21. |
| HU-C69 | Como cliente, quiero recibir confirmación después de cancelar una reserva para saber que fue cancelada correctamente. | Alta | Entra al MVP: se juntó en MVP-21 como criterio de aceptación. |
| HU-C70 | Como cliente, quiero conocer las condiciones de cancelación antes de cancelar una reserva. | Media | Entra al MVP: se juntó en MVP-21 como criterio de aceptación. Ajuste: Las condiciones son fijas para todos los negocios (D4). |
| HU-C71 | Como cliente, quiero modificar la fecha de una reserva para cambiarla a otro día disponible. | Media | Fuera del MVP por ahora. Media/Baja. En el MVP se cancela y se pide otra reserva. |
| HU-C72 | Como cliente, quiero modificar el horario de una reserva para elegir otro horario disponible. | Media | Fuera del MVP por ahora. Media/Baja. En el MVP se cancela y se pide otra reserva. |
| HU-C73 | Como cliente, quiero cambiar el servicio reservado cuando las reglas del negocio lo permitan. | Baja | Fuera del MVP por ahora. Media/Baja. En el MVP se cancela y se pide otra reserva. |
| HU-C74 | Como cliente, quiero saber cuando no puedo modificar una reserva para conocer las restricciones existentes. | Media | Fuera del MVP por ahora. Media/Baja. En el MVP se cancela y se pide otra reserva. |

### Notificaciones

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-C75 | Como cliente, quiero recibir una notificación cuando mi reserva sea registrada para saber que mi solicitud fue recibida. | Media | Entra al MVP: se juntó en MVP-28 como criterio de aceptación. |
| HU-C76 | Como cliente, quiero recibir una notificación cuando mi reserva sea confirmada para saber que el negocio aceptó mi solicitud. | Media | Entra al MVP: es la base de MVP-28. |
| HU-C77 | Como cliente, quiero recibir una notificación cuando mi reserva sea rechazada para saber que debo buscar otra disponibilidad. | Media | Entra al MVP: es la base de MVP-28. |
| HU-C78 | Como cliente, quiero recibir una notificación cuando mi reserva sea cancelada para estar informado del cambio. | Media | Entra al MVP: se juntó en MVP-28 como criterio de aceptación. |
| HU-C79 | Como cliente, quiero recibir un recordatorio antes de mi reserva para recordar que tengo un servicio programado. | Baja | Fuera del MVP por ahora. Prioridad Baja. Es buen candidato para después: reutiliza el push. |
| HU-C80 | Como cliente, quiero consultar mis notificaciones para revisar información relacionada con mis reservas. | Baja | Entra al MVP: se juntó en MVP-28 como criterio de aceptación. |

### Favoritos

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-C81 | Como cliente, quiero guardar un negocio como favorito para encontrarlo fácilmente posteriormente. | Baja | Fuera del MVP por ahora. Prioridad Baja. |
| HU-C82 | Como cliente, quiero consultar mis negocios favoritos para acceder rápidamente a ellos. | Baja | Fuera del MVP por ahora. Prioridad Baja. |
| HU-C83 | Como cliente, quiero eliminar un negocio de favoritos para mantener organizada mi lista. | Baja | Fuera del MVP por ahora. Prioridad Baja. |
| HU-C84 | Como cliente, quiero guardar servicios como favoritos para encontrarlos posteriormente. | Baja | Fuera del MVP por ahora. Prioridad Baja. |

### Calificaciones y reseñas

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-C85 | Como cliente, quiero calificar un servicio recibido para compartir mi experiencia. | Baja | Fuera del MVP por ahora. Prioridad Baja. No se necesita para reservar. |
| HU-C86 | Como cliente, quiero escribir una reseña sobre un servicio recibido para ayudar a otros clientes. | Baja | Fuera del MVP por ahora. Prioridad Baja. No se necesita para reservar. |
| HU-C87 | Como cliente, quiero consultar las calificaciones de un negocio para conocer la experiencia de otros clientes. | Baja | Fuera del MVP por ahora. Prioridad Baja. No se necesita para reservar. |
| HU-C88 | Como cliente, quiero consultar las reseñas de un negocio para obtener referencias antes de reservar. | Baja | Fuera del MVP por ahora. Prioridad Baja. No se necesita para reservar. |
| HU-C89 | Como cliente, quiero modificar mi reseña cuando sea necesario para mantener actualizada mi opinión. | Baja | Fuera del MVP por ahora. Prioridad Baja. No se necesita para reservar. |
| HU-C90 | Como cliente, quiero eliminar mi reseña para retirar una opinión que ya no deseo mantener publicada. | Baja | Fuera del MVP por ahora. Prioridad Baja. No se necesita para reservar. |

### Ubicación

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-C91 | Como cliente, quiero consultar la ubicación de un negocio para saber dónde se encuentra. | Media | Entra al MVP: repite lo que dice HU-C22; se juntó en MVP-15. |
| HU-C92 | Como cliente, quiero visualizar un negocio en un mapa para identificar su ubicación. | Baja | Fuera del MVP por ahora. Prioridad Baja. En el MVP la ubicación es la dirección en texto (D8). |
| HU-C93 | Como cliente, quiero encontrar negocios cercanos a mi ubicación para elegir servicios próximos a mí. | Baja | Fuera del MVP por ahora. Prioridad Baja. En el MVP la ubicación es la dirección en texto (D8). |
| HU-C94 | Como cliente, quiero calcular una ruta hacia un negocio para saber cómo llegar. | Baja | Fuera del MVP por ahora. Prioridad Baja. En el MVP la ubicación es la dirección en texto (D8). |

### Comunicación con el negocio

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-C102 | Como cliente, quiero comunicarme con un negocio para resolver dudas sobre sus servicios. | Baja | Fuera del MVP por ahora. Prioridad Baja. El teléfono y el correo del perfil cubren el contacto. |
| HU-C103 | Como cliente, quiero enviar un mensaje a un negocio antes de reservar para aclarar dudas. | Baja | Fuera del MVP por ahora. Prioridad Baja. El teléfono y el correo del perfil cubren el contacto. |
| HU-C104 | Como cliente, quiero consultar mis conversaciones con los negocios para revisar mensajes anteriores. | Baja | Fuera del MVP por ahora. Prioridad Baja. El teléfono y el correo del perfil cubren el contacto. |
| HU-C105 | Como cliente, quiero recibir una notificación cuando un negocio responda mi mensaje. | Baja | Fuera del MVP por ahora. Prioridad Baja. El teléfono y el correo del perfil cubren el contacto. |

### Soporte

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-C114 | Como cliente, quiero consultar una sección de ayuda para resolver dudas sobre el uso de Servia. | Baja | Fuera del MVP por ahora. Prioridad Baja. Se cambió "Conecta" por "Servia" (nombre oficial). |
| HU-C115 | Como cliente, quiero consultar preguntas frecuentes para encontrar rápidamente respuestas a problemas comunes. | Baja | Fuera del MVP por ahora. Prioridad Baja. |
| HU-C116 | Como cliente, quiero reportar un problema para solicitar ayuda cuando encuentre un error. | Baja | Fuera del MVP por ahora. Prioridad Baja. |
| HU-C117 | Como cliente, quiero contactar al soporte para recibir asistencia con mi cuenta o reservas. | Baja | Fuera del MVP por ahora. Prioridad Baja. |

### Reportes

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-C118 | Como cliente, quiero reportar un negocio para informar sobre contenido o comportamiento inapropiado. | Baja | Fuera del MVP por ahora. Prioridad Baja. Requieren un rol de administrador que no existe. |
| HU-C119 | Como cliente, quiero reportar una reseña para informar sobre contenido que incumpla las reglas de la plataforma. | Baja | Fuera del MVP por ahora. Prioridad Baja. Requieren un rol de administrador que no existe. |
| HU-C120 | Como cliente, quiero reportar un problema con una reserva para solicitar atención sobre una situación ocurrida. | Baja | Fuera del MVP por ahora. Prioridad Baja. Requieren un rol de administrador que no existe. |

## Épicas del negocio

### Registro y acceso del negocio

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-N01 | Como negocio, quiero registrarme en Servia para crear una cuenta y publicar mis servicios. | Alta | Entra al MVP: es la base de MVP-02. Se cambió "Conecta" por "Servia" (nombre oficial). |
| HU-N02 | Como negocio, quiero iniciar sesión para acceder a las funciones de administración de mi negocio. | Alta | Entra al MVP: es la base de MVP-03. |
| HU-N03 | Como negocio, quiero cerrar sesión para proteger mi cuenta cuando termine de utilizar la plataforma. | Media | Entra al MVP: se juntó en MVP-03 como criterio de aceptación. |
| HU-N04 | Como negocio, quiero recuperar mi contraseña para volver a acceder a mi cuenta si la olvido. | Media | Entra al MVP: es la base de MVP-04. |
| HU-N05 | Como negocio, quiero cambiar mi contraseña para mantener segura mi cuenta. | Media | Entra al MVP: se juntó en MVP-04 como criterio de aceptación. |
| HU-N06 | Como negocio, quiero que el sistema valide mis datos durante el registro para evitar información incorrecta o incompleta. | Alta | Entra al MVP: se juntó en MVP-02 como criterio de aceptación. |
| HU-N07 | Como negocio, quiero recibir una confirmación cuando mi registro sea exitoso para saber que mi cuenta fue creada correctamente. | Media | Entra al MVP: se juntó en MVP-02 como criterio de aceptación. |
| HU-N08 | Como negocio, quiero activar o desactivar mi cuenta para controlar temporalmente mi presencia en la plataforma. | Baja | Fuera del MVP por ahora. Prioridad Baja. MVP-12 cubre pausar las reservas. |

### Perfil del negocio

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-N09 | Como negocio, quiero consultar mi perfil para visualizar la información que tengo registrada. | Alta | Entra al MVP: se juntó en MVP-06 como criterio de aceptación. |
| HU-N10 | Como negocio, quiero registrar la información de mi negocio para presentarlo a los clientes. | Alta | Entra al MVP: es la base de MVP-06. |
| HU-N11 | Como negocio, quiero editar el nombre de mi negocio para mantener actualizada mi información. | Alta | Entra al MVP: se juntó en MVP-06 como criterio de aceptación. |
| HU-N12 | Como negocio, quiero agregar una descripción para explicar a los clientes qué ofrece mi negocio. | Alta | Entra al MVP: se juntó en MVP-06 como criterio de aceptación. |
| HU-N13 | Como negocio, quiero actualizar mi número telefónico para mantener un medio de contacto vigente. | Media | Entra al MVP: se juntó en MVP-06 como criterio de aceptación. |
| HU-N14 | Como negocio, quiero actualizar mi correo electrónico para mantener mis datos de contacto actualizados. | Media | Entra al MVP: se juntó en MVP-06 como criterio de aceptación. |
| HU-N15 | Como negocio, quiero registrar la dirección de mi negocio para que los clientes puedan conocer su ubicación. | Alta | Entra al MVP: se juntó en MVP-06 como criterio de aceptación. |
| HU-N16 | Como negocio, quiero agregar imágenes de mi negocio para mostrar a los clientes sus instalaciones o productos. | Baja | Fuera del MVP por ahora. Prioridad Baja. Requiere guardar archivos. |
| HU-N17 | Como negocio, quiero actualizar la categoría de mi negocio para aparecer en búsquedas relacionadas. | Media | Entra al MVP: se juntó en MVP-06 como criterio de aceptación. Ajuste: La categoría se elige de un catálogo (D7). |
| HU-N18 | Como negocio, quiero consultar cómo se muestra mi perfil a los clientes para verificar que la información sea correcta. | Baja | Fuera del MVP por ahora. Prioridad Baja. |

### Administración de servicios

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-N19 | Como negocio, quiero crear un servicio para publicarlo en Servia y ofrecerlo a los clientes. | Alta | Entra al MVP: es la base de MVP-07. Se cambió "Conecta" por "Servia" (nombre oficial). |
| HU-N20 | Como negocio, quiero editar un servicio para mantener actualizada su información. | Alta | Entra al MVP: es la base de MVP-09. |
| HU-N21 | Como negocio, quiero eliminar un servicio para dejar de ofrecerlo. | Alta | Entra al MVP: es la base de MVP-09. |
| HU-N22 | Como negocio, quiero activar o desactivar un servicio para controlar temporalmente su disponibilidad. | Alta | Entra al MVP: es la base de MVP-09. |
| HU-N23 | Como negocio, quiero registrar el nombre de un servicio para identificarlo ante los clientes. | Alta | Entra al MVP: se juntó en MVP-07 como criterio de aceptación. |
| HU-N24 | Como negocio, quiero agregar una descripción del servicio para explicar qué incluye. | Alta | Entra al MVP: se juntó en MVP-07 como criterio de aceptación. |
| HU-N25 | Como negocio, quiero establecer el precio de un servicio para informar al cliente cuánto cuesta. | Alta | Entra al MVP: se juntó en MVP-07 como criterio de aceptación. |
| HU-N26 | Como negocio, quiero establecer la duración de un servicio para que el sistema pueda gestionar correctamente los horarios. | Alta | Entra al MVP: se juntó en MVP-07 como criterio de aceptación. |
| HU-N27 | Como negocio, quiero agregar imágenes de un servicio para mostrarlo visualmente a los clientes. | Baja | Fuera del MVP por ahora. Prioridad Baja. Requiere guardar archivos. |
| HU-N28 | Como negocio, quiero asignar una categoría a un servicio para facilitar su búsqueda. | Media | Fuera del MVP por ahora. En el MVP la categoría es del negocio y sale de un catálogo (D7). |
| HU-N29 | Como negocio, quiero consultar mis servicios publicados para administrar la oferta de mi negocio. | Alta | Entra al MVP: es la base de MVP-08. |
| HU-N30 | Como negocio, quiero consultar mis servicios activos e inactivos para conocer cuáles están disponibles para los clientes. | Media | Entra al MVP: se juntó en MVP-08 como criterio de aceptación. |

### Categorías de servicios

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-N31 | Como negocio, quiero consultar las categorías disponibles para clasificar mis servicios. | Media | Fuera del MVP por ahora. En el MVP la categoría es del negocio y sale de un catálogo (D7). |
| HU-N32 | Como negocio, quiero asignar una categoría a un servicio para facilitar que los clientes lo encuentren. | Media | Fuera del MVP por ahora. En el MVP la categoría es del negocio y sale de un catálogo (D7). |
| HU-N33 | Como negocio, quiero cambiar la categoría de un servicio para mantenerlo correctamente clasificado. | Baja | Fuera del MVP por ahora. En el MVP la categoría es del negocio y sale de un catálogo (D7). |
| HU-N34 | Como negocio, quiero crear una categoría personalizada para clasificar un servicio que no pertenece a las categorías existentes. | Baja | Fuera del MVP por ahora. En el MVP la categoría es del negocio y sale de un catálogo (D7). |

### Horarios y disponibilidad

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-N35 | Como negocio, quiero configurar mis horarios de atención para indicar cuándo puedo ofrecer mis servicios. | Alta | Entra al MVP: es la base de MVP-10. |
| HU-N36 | Como negocio, quiero modificar mis horarios de atención para mantener actualizada mi disponibilidad. | Alta | Entra al MVP: se juntó en MVP-10 como criterio de aceptación. |
| HU-N37 | Como negocio, quiero establecer los días en los que trabajo para definir cuándo puedo recibir reservas. | Alta | Entra al MVP: se juntó en MVP-10 como criterio de aceptación. |
| HU-N38 | Como negocio, quiero establecer mis días de descanso para evitar reservas cuando no estoy disponible. | Alta | Entra al MVP: se juntó en MVP-10 como criterio de aceptación. Ajuste: Los días de descanso se marcan en el horario semanal. |
| HU-N39 | Como negocio, quiero configurar diferentes horarios para distintos días para adaptar mi disponibilidad a mi operación. | Alta | Entra al MVP: se juntó en MVP-10 como criterio de aceptación. |
| HU-N40 | Como negocio, quiero establecer horarios específicos para un servicio para controlar cuándo puede reservarse. | Alta | Fuera del MVP por ahora. Choca con RN-26 y complica el cálculo de disponibilidad (D3). Es la única historia Alta que queda fuera. |
| HU-N41 | Como negocio, quiero consultar mi disponibilidad configurada para verificar que mis horarios sean correctos. | Media | Entra al MVP: se juntó en MVP-10 como criterio de aceptación. |
| HU-N42 | Como negocio, quiero bloquear temporalmente un horario para evitar que los clientes puedan reservarlo. | Alta | Entra al MVP: es la base de MVP-11. |
| HU-N43 | Como negocio, quiero desbloquear un horario para volver a permitir reservas. | Media | Entra al MVP: se juntó en MVP-11 como criterio de aceptación. |
| HU-N44 | Como negocio, quiero registrar días no laborables para evitar reservas durante esas fechas. | Media | Entra al MVP: se juntó en MVP-11 como criterio de aceptación. Ajuste: Los días no laborables se registran como bloqueo de fecha. |
| HU-N45 | Como negocio, quiero registrar vacaciones para indicar que no estaré disponible durante un periodo determinado. | Baja | Entra al MVP: se juntó en MVP-11 como criterio de aceptación. Ajuste: Las vacaciones se registran como bloqueo de un rango de fechas. |

### Gestión de reservas

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-N46 | Como negocio, quiero consultar las reservas realizadas por los clientes para administrar mis servicios. | Alta | Entra al MVP: es la base de MVP-22. |
| HU-N47 | Como negocio, quiero consultar las reservas pendientes para saber cuáles solicitudes requieren mi atención. | Alta | Entra al MVP: se juntó en MVP-22 como criterio de aceptación. |
| HU-N48 | Como negocio, quiero consultar las reservas confirmadas para conocer los servicios que debo prestar. | Alta | Entra al MVP: se juntó en MVP-22 como criterio de aceptación. |
| HU-N49 | Como negocio, quiero consultar las reservas canceladas para mantener un registro de las mismas. | Media | Entra al MVP: se juntó en MVP-22 como criterio de aceptación. |
| HU-N50 | Como negocio, quiero consultar el detalle de una reserva para conocer toda la información relacionada con ella. | Alta | Entra al MVP: es la base de MVP-23. |
| HU-N51 | Como negocio, quiero consultar los datos del cliente asociados a una reserva para saber quién solicitó el servicio. | Alta | Entra al MVP: se juntó en MVP-23 como criterio de aceptación. |
| HU-N52 | Como negocio, quiero consultar el servicio reservado para saber qué servicio debo proporcionar. | Alta | Entra al MVP: se juntó en MVP-23 como criterio de aceptación. |
| HU-N53 | Como negocio, quiero consultar la fecha y hora de una reserva para organizar mi agenda. | Alta | Entra al MVP: se juntó en MVP-23 como criterio de aceptación. |
| HU-N54 | Como negocio, quiero consultar las observaciones realizadas por el cliente para conocer información adicional sobre la reserva. | Media | Entra al MVP: se juntó en MVP-23 como criterio de aceptación. |

### Estados de las reservas

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-N55 | Como negocio, quiero aceptar una reserva para confirmar al cliente que puede recibir el servicio. | Alta | Entra al MVP: es la base de MVP-24. |
| HU-N56 | Como negocio, quiero rechazar una reserva para indicar al cliente que no puedo atender su solicitud. | Alta | Entra al MVP: es la base de MVP-24. |
| HU-N57 | Como negocio, quiero cancelar una reserva para informar al cliente que el servicio ya no podrá realizarse. | Alta | Entra al MVP: es la base de MVP-26. |
| HU-N58 | Como negocio, quiero marcar una reserva como completada para registrar que el servicio fue realizado. | Media | Entra al MVP: es la base de MVP-27. |
| HU-N59 | Como negocio, quiero consultar el estado de cada reserva para conocer su situación actual. | Alta | Entra al MVP: se juntó en MVP-22 como criterio de aceptación. |
| HU-N60 | Como negocio, quiero registrar el motivo de rechazo de una reserva para proporcionar información al cliente. | Media | Entra al MVP: se juntó en MVP-24 como criterio de aceptación. |
| HU-N61 | Como negocio, quiero registrar el motivo de cancelación de una reserva para informar al cliente sobre el cambio. | Media | Entra al MVP: se juntó en MVP-26 como criterio de aceptación. |
| HU-N119 | Como negocio, quiero que las solicitudes que no responda en 2 horas venzan automáticamente para que el cliente pueda buscar otra opción. | Alta | Historia nueva: las reglas RN-57 a RN-60 (vencimiento a las 2 horas) no tenían ninguna historia. Entra al MVP como MVP-25. |

### Gestión de clientes

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-N62 | Como negocio, quiero consultar los clientes que han realizado reservas para conocer a quiénes debo atender. | Media | Fuera del MVP por ahora. Media/Baja. Los datos del cliente se ven en cada reserva (MVP-23). |
| HU-N63 | Como negocio, quiero consultar la información básica de un cliente para identificarlo en una reserva. | Media | Entra al MVP: se juntó en MVP-23 como criterio de aceptación. |
| HU-N64 | Como negocio, quiero consultar el historial de reservas de un cliente para conocer sus servicios anteriores. | Baja | Fuera del MVP por ahora. Media/Baja. Los datos del cliente se ven en cada reserva (MVP-23). |
| HU-N65 | Como negocio, quiero consultar las próximas reservas de un cliente para organizar su atención. | Media | Entra al MVP: se juntó en MVP-22 como criterio de aceptación. |
| HU-N66 | Como negocio, quiero identificar al cliente asociado a una reserva para saber quién solicitó el servicio. | Alta | Entra al MVP: repite lo que dice HU-N51; se juntó en MVP-23. |

### Notificaciones

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-N67 | Como negocio, quiero recibir una notificación cuando un cliente realice una reserva para saber que tengo una nueva solicitud. | Alta | Entra al MVP: es la base de MVP-29. |
| HU-N68 | Como negocio, quiero recibir una notificación cuando un cliente cancele una reserva para actualizar mi agenda. | Alta | Entra al MVP: es la base de MVP-29. |
| HU-N69 | Como negocio, quiero recibir una notificación cuando una reserva sea modificada para conocer los nuevos datos. | Media | Fuera del MVP por ahora. Media/Baja. En el MVP se cancela y se pide otra reserva. |
| HU-N70 | Como negocio, quiero consultar mis notificaciones para revisar información importante de mi negocio. | Media | Entra al MVP: se juntó en MVP-29 como criterio de aceptación. |
| HU-N71 | Como negocio, quiero marcar una notificación como leída para identificar cuáles ya revisé. | Baja | Entra al MVP: se juntó en MVP-29 como criterio de aceptación. Ajuste: El aviso se marca como leído al abrirlo. |
| HU-N72 | Como negocio, quiero recibir recordatorios de próximas reservas para organizar mi trabajo. | Baja | Fuera del MVP por ahora. Prioridad Baja. Es buen candidato para después: reutiliza el push. |

### Panel del negocio

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-N73 | Como negocio, quiero consultar un panel principal para conocer rápidamente la actividad de mi negocio. | Media | Fuera del MVP por ahora. Media/Baja. MVP-22 ya muestra las pendientes y las próximas. |
| HU-N74 | Como negocio, quiero consultar el número de reservas pendientes para saber cuántas solicitudes debo atender. | Media | Fuera del MVP por ahora. Media/Baja. MVP-22 ya muestra las pendientes y las próximas. |
| HU-N75 | Como negocio, quiero consultar mis próximas reservas para organizar mi agenda. | Media | Entra al MVP: repite lo que dice HU-N65; se juntó en MVP-22. |
| HU-N76 | Como negocio, quiero consultar el número de servicios publicados para conocer mi oferta actual. | Baja | Fuera del MVP por ahora. Media/Baja. MVP-22 ya muestra las pendientes y las próximas. |
| HU-N77 | Como negocio, quiero consultar el número de clientes atendidos para conocer mi actividad. | Baja | Fuera del MVP por ahora. Media/Baja. MVP-22 ya muestra las pendientes y las próximas. |
| HU-N78 | Como negocio, quiero consultar un resumen de mi actividad para conocer el funcionamiento general de mi negocio. | Baja | Fuera del MVP por ahora. Media/Baja. MVP-22 ya muestra las pendientes y las próximas. |

### Calificaciones y reseñas

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-N79 | Como negocio, quiero consultar las calificaciones recibidas para conocer la opinión de mis clientes. | Baja | Fuera del MVP por ahora. Prioridad Baja. No se necesita para reservar. |
| HU-N80 | Como negocio, quiero consultar las reseñas de mis clientes para conocer sus experiencias con mis servicios. | Baja | Fuera del MVP por ahora. Prioridad Baja. No se necesita para reservar. |
| HU-N81 | Como negocio, quiero consultar mi calificación promedio para conocer la valoración general de mis servicios. | Baja | Fuera del MVP por ahora. Prioridad Baja. No se necesita para reservar. |
| HU-N82 | Como negocio, quiero responder a una reseña para poder comunicarme con el cliente sobre su experiencia. | Baja | Fuera del MVP por ahora. Prioridad Baja. No se necesita para reservar. |
| HU-N83 | Como negocio, quiero reportar una reseña para informar si considero que incumple las reglas de la plataforma. | Baja | Fuera del MVP por ahora. Prioridad Baja. No se necesita para reservar. |

### Comunicación con clientes

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-N96 | Como negocio, quiero recibir mensajes de los clientes para resolver dudas sobre mis servicios. | Baja | Fuera del MVP por ahora. Prioridad Baja. El teléfono y el correo del perfil cubren el contacto. |
| HU-N97 | Como negocio, quiero responder mensajes de los clientes para proporcionar información sobre mis servicios. | Baja | Fuera del MVP por ahora. Prioridad Baja. El teléfono y el correo del perfil cubren el contacto. |
| HU-N98 | Como negocio, quiero iniciar una conversación con un cliente para comunicar información relacionada con una reserva. | Baja | Fuera del MVP por ahora. Prioridad Baja. El teléfono y el correo del perfil cubren el contacto. |
| HU-N99 | Como negocio, quiero consultar mis conversaciones para revisar mensajes anteriores. | Baja | Fuera del MVP por ahora. Prioridad Baja. El teléfono y el correo del perfil cubren el contacto. |
| HU-N100 | Como negocio, quiero recibir una notificación cuando un cliente me envíe un mensaje para poder responder oportunamente. | Baja | Fuera del MVP por ahora. Prioridad Baja. El teléfono y el correo del perfil cubren el contacto. |

### Ubicación del negocio

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-N101 | Como negocio, quiero registrar mi dirección para indicar a los clientes dónde se encuentra mi establecimiento. | Alta | Entra al MVP: repite lo que dice HU-N15; se juntó en MVP-06. |
| HU-N102 | Como negocio, quiero editar mi dirección para mantener actualizada mi ubicación. | Media | Entra al MVP: se juntó en MVP-06 como criterio de aceptación. |
| HU-N103 | Como negocio, quiero visualizar mi ubicación en un mapa para verificar que sea correcta. | Baja | Fuera del MVP por ahora. Prioridad Baja. En el MVP la ubicación es la dirección en texto (D8). |
| HU-N104 | Como negocio, quiero registrar mi ubicación geográfica para facilitar que los clientes encuentren mi establecimiento. | Baja | Fuera del MVP por ahora. Prioridad Baja. En el MVP la ubicación es la dirección en texto (D8). |

### Configuración del negocio

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-N105 | Como negocio, quiero configurar mis políticas de cancelación para establecer las condiciones aplicables a las reservas. | Media | Fuera del MVP por ahora. Media. En el MVP las reglas son fijas (D4). |
| HU-N106 | Como negocio, quiero establecer con cuánto tiempo de anticipación puede realizarse una reserva para controlar mi agenda. | Media | Fuera del MVP por ahora. Media. En el MVP las reglas son fijas (D4). |
| HU-N107 | Como negocio, quiero establecer con cuánto tiempo de anticipación puede cancelarse una reserva para organizar mi disponibilidad. | Media | Fuera del MVP por ahora. Media. En el MVP las reglas son fijas (D4). |
| HU-N108 | Como negocio, quiero activar o desactivar las reservas para controlar temporalmente si los clientes pueden solicitar mis servicios. | Alta | Entra al MVP: es la base de MVP-12. |
| HU-N109 | Como negocio, quiero configurar mis preferencias de notificaciones para decidir qué avisos deseo recibir. | Baja | Fuera del MVP por ahora. Prioridad Baja. |

### Estadísticas

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-N110 | Como negocio, quiero consultar el número de reservas realizadas para conocer la demanda de mis servicios. | Baja | Fuera del MVP por ahora. Prioridad Baja. |
| HU-N111 | Como negocio, quiero consultar los servicios más reservados para identificar cuáles tienen mayor demanda. | Baja | Fuera del MVP por ahora. Prioridad Baja. |
| HU-N112 | Como negocio, quiero consultar las reservas por periodo para analizar la actividad de mi negocio. | Baja | Fuera del MVP por ahora. Prioridad Baja. |
| HU-N113 | Como negocio, quiero consultar el número de cancelaciones para conocer la frecuencia con la que se cancelan mis reservas. | Baja | Fuera del MVP por ahora. Prioridad Baja. |
| HU-N114 | Como negocio, quiero consultar el número de clientes atendidos para conocer el alcance de mis servicios. | Baja | Fuera del MVP por ahora. Prioridad Baja. |

### Soporte

| ID | Historia de usuario | Prioridad | Motivo del cambio |
|---|---|---|---|
| HU-N115 | Como negocio, quiero consultar una sección de ayuda para resolver dudas sobre el uso de Servia. | Baja | Fuera del MVP por ahora. Prioridad Baja. Se cambió "Conecta" por "Servia" (nombre oficial). |
| HU-N116 | Como negocio, quiero consultar preguntas frecuentes para encontrar respuestas a problemas comunes. | Baja | Fuera del MVP por ahora. Prioridad Baja. |
| HU-N117 | Como negocio, quiero reportar un problema para solicitar ayuda cuando encuentre un error. | Baja | Fuera del MVP por ahora. Prioridad Baja. |
| HU-N118 | Como negocio, quiero contactar al soporte para recibir asistencia con mi cuenta o reservas. | Baja | Fuera del MVP por ahora. Prioridad Baja. |
