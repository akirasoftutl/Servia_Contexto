# Arquitectura

## Piezas

```mermaid
flowchart LR
  C[App del cliente<br/>Flutter] -->|HTTPS + token de Firebase| API
  N[Panel del negocio<br/>PWA React + Vite] -->|HTTPS + token de Firebase| API
  C -. login .-> AUTH[Firebase Authentication]
  N -. login .-> AUTH
  API[API<br/>NestJS] -->|firebase-admin| FS[(Cloud Firestore)]
  API -->|firebase-admin| FCM[Firebase Cloud Messaging]
  FCM -. push .-> C
  FCM -. push web .-> N
```

| Pieza | Repo | Notas |
|---|---|---|
| API | `Servia_BE` | NestJS. Valida el token de Firebase en cada petición, aplica las reglas de negocio y es el único que escribe en Firestore. Documenta la API con Swagger (OpenAPI). |
| Panel del negocio | `Servia_UI` | React + Vite como PWA: manifest, service worker, se puede instalar y recibe push web. |
| App del cliente | `Servia_Movil` | Flutter. Push con `firebase_messaging`. |
| Contexto | `Servia_Contexto` | Este repo. No tiene código de la app. |

## Reglas técnicas que salen de las reglas de negocio

- **Login.** Firebase Authentication maneja contraseñas, el correo de recuperación y el correo único (RN-02). El tipo de cuenta (`cliente` o `negocio`, RN-09) se guarda en el perfil del usuario en Firestore y la API lo revisa en cada endpoint. Cada app rechaza cuentas del otro tipo.
- **Nada de escrituras directas a Firestore desde las apps.** Las reglas de seguridad de Firestore niegan las escrituras de los clientes. Las lecturas en tiempo real son opcionales y solo de documentos propios.
- **Sin dobles reservas (RN-30, RN-40, RN-61).** Crear y confirmar una reserva se hace dentro de una **transacción** de Firestore que vuelve a leer las reservas activas del negocio en ese día y verifica que no se traslapen.
- **Vencimiento a las 2 horas (RN-57, RN-58).** Cada reserva guarda `venceEn = min(creadaEn + 2 h, inicio)`. Hay dos mecanismos:
  1. Una tarea programada (`@nestjs/schedule`) que cada minuto pasa a *Rechazada por vencimiento* las Pendientes vencidas y avisa al cliente.
  2. Si el hosting apaga el servidor y la tarea se retrasa, la API trata como vencida cualquier Pendiente con `venceEn` en el pasado al leerla o al intentar aceptarla.
- **Precio y duración congelados.** La reserva guarda una copia del nombre, precio y duración del servicio al momento de reservar (MVP-09).
- **Búsqueda (MVP-14).** Firestore no busca por texto. Cada negocio guarda `palabrasClave`: su nombre y los nombres de sus servicios activos, en minúsculas y sin acentos. Se consulta con `array-contains`.
- **Push.** La API guarda los tokens de FCM de cada usuario y manda el aviso cuando cambia el estado de una reserva. En iPhone, el push web de la PWA solo llega si está instalada en la pantalla de inicio (iOS 16.4 o posterior).
- **Fechas.** Se guardan en UTC y se muestran en la zona horaria de México (`America/Mexico_City`).

## Modelo de datos (borrador para el Sprint 0)

Propuesta inicial. Se confirma en el Sprint 0 y, cuando cambie, se actualiza aquí.

| Colección | Campos principales |
|---|---|
| `usuarios/{uid}` | `tipo` (cliente/negocio), `nombre`, `correo`, `telefono`, `activo`, `creadoEn` |
| `usuarios/{uid}/tokens/{token}` | `plataforma` (android/ios/web), `creadoEn` |
| `categorias/{id}` | `nombre`, `orden` (catálogo del sector, D7) |
| `negocios/{id}` | `uidDueno`, `nombre`, `descripcion`, `categoriaId`, `telefono`, `correoContacto`, `direccion`, `perfilCompleto`, `aceptaReservas`, `tieneHorario`, `serviciosActivos`, `palabrasClave[]` |
| `negocios/{id}/servicios/{id}` | `nombre`, `descripcion`, `precio`, `duracionMin`, `activo`, `tuvoReservas` |
| `negocios/{id}/horario/semana` | Un campo por día: `{ abre: "09:00", cierra: "18:00" }` o `null` si es de descanso |
| `negocios/{id}/bloqueos/{id}` | `inicio`, `fin`, `motivo` |
| `reservas/{id}` | `folio`, `clienteUid`, `negocioId`, `servicio { id, nombre, precio, duracionMin }`, `inicio`, `fin`, `estado`, `observaciones`, `motivo`, `venceEn`, `creadaEn`, `actualizadaEn` |
| `notificaciones/{id}` | `uid`, `tipo`, `reservaId`, `titulo`, `cuerpo`, `leida`, `creadaEn` |

Estados de `reservas.estado`: `pendiente`, `confirmada`, `rechazada`, `rechazada_vencimiento`, `cancelada`, `completada` (RN-48).
