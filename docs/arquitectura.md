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

- **Login.** Firebase Authentication maneja contraseñas, el correo de recuperación y el correo único (RN-02). El tipo de cuenta (`cliente` o `negocio`, RN-09) se guarda en el perfil del usuario en Firestore y como *custom claim* `tipo` en el token, que la API revisa en cada endpoint. Cada app rechaza cuentas del otro tipo.
- **Nada de escrituras directas a Firestore desde las apps.** Las reglas de seguridad de Firestore niegan las escrituras de los clientes. Las lecturas en tiempo real son opcionales y solo de documentos propios.
- **Sin dobles reservas (RN-30, RN-40, RN-61).** Crear y confirmar una reserva se hace dentro de una **transacción** de Firestore que vuelve a leer las reservas activas del negocio en ese día y verifica que no se traslapen.
- **Vencimiento a las 2 horas (RN-57, RN-58).** Cada reserva guarda `venceEn = min(creadaEn + 2 h, inicio)`. Hay dos mecanismos:
  1. Una tarea programada (`@nestjs/schedule`) que cada minuto pasa a *Rechazada por vencimiento* las Pendientes vencidas y avisa al cliente.
  2. Si el hosting apaga el servidor y la tarea se retrasa, la API trata como vencida cualquier Pendiente con `venceEn` en el pasado al leerla o al intentar aceptarla.
- **Precio y duración congelados.** La reserva guarda una copia del nombre, precio y duración del servicio al momento de reservar (MVP-09).
- **Búsqueda (MVP-14).** Firestore no busca por texto. Cada negocio guarda `palabrasClave`: su nombre y los nombres de sus servicios activos, en minúsculas y sin acentos. Se consulta con `array-contains` junto con `visible == true`.
- **Push.** La API guarda los tokens de FCM de cada usuario y manda el aviso cuando cambia el estado de una reserva. En iPhone, el push web de la PWA solo llega si está instalada en la pantalla de inicio (iOS 16.4 o posterior).
- **Fechas.** Se guardan en UTC y se muestran en la zona horaria de México (`America/Mexico_City`).

## Lo que ya está implementado

Proyectos base del Sprint 0, ya fusionados en `dev`. Cada repo tiene además su `README.md` (cómo correrlo) y su `CLAUDE.md` (comandos y convenciones).

### Proyecto de Firebase (`Servia_BE#20`)

| Tema | Cómo quedó |
|---|---|
| Proyecto | **Servia**, ID `servia-akirasoft`, plan Spark (gratuito), sin Google Analytics ni Gemini |
| Authentication | Correo y contraseña |
| Firestore | Base `(default)`, edición Standard, ubicación `nam5` (no se puede cambiar). Reglas en **modo producción**: niegan todo a las apps; la API entra con la cuenta de servicio, que no pasa por las reglas. Sin copias de seguridad (piden el plan Blaze) |
| Cloud Messaging | API v1 habilitada y un par de claves para push web (VAPID) |
| Apps registradas | Web *Servia Panel (PWA)* y Android *Servia Cliente* con paquete `com.akirasoft.servia`. iOS no |
| Acceso a la consola | El PO es propietario; Jonathan, Adrianna y Osvaldo son editores |

La guía para configurar cada repo (variables del `.env`, de dónde sale cada valor y cómo se conecta Flutter) está en `Servia_BE/docs/firebase.md`. La llave de la cuenta de servicio se comparte por privado y nunca va en un repo.

### API (`Servia_BE`), PR #25

| Tema | Cómo quedó |
|---|---|
| Versiones | NestJS 12 (TypeScript estricto, **módulos ES**: los imports locales llevan `.js`), firebase-admin 14, Node 22 o más nuevo |
| Lint y pruebas | **oxlint** (`npm run lint`) y **Vitest** (`npm test`, `npm run test:e2e`). Prettier para formato. Son los que trae NestJS 12 en lugar de ESLint y Jest |
| Puerto | 3000. Swagger en `/docs`, salud en `GET /salud` |
| Configuración | `src/configuracion.ts` lee el `.env` (`PORT`, `CORS_ORIGENES`, `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY`). CORS acepta por defecto `localhost:5173` y `localhost:4173` |
| Firebase | `FirebaseService` (`src/comun/firebase`) es el único acceso: `auth()`, `firestore()` y `messaging()`. Sin credenciales la API arranca y esas llamadas responden **503** |
| Autenticación | Guard **global** `FirebaseAuthGuard`: toda ruta pide `Authorization: Bearer <ID token>` y responde 401 si falta o no es válido. Las rutas públicas llevan `@Publico()`; el usuario se obtiene con `@UsuarioActual()` → `{ uid, correo, tipo }`, donde `tipo` es el custom claim `cliente`/`negocio` |
| Validación | `ValidationPipe` global con `whitelist` y `forbidNonWhitelisted`: los DTO con `class-validator` rechazan campos de más |
| Módulos | `comun` (global), `salud`, `auth`, `usuarios`, `negocios` (los tres últimos vacíos, listos para MVP-01 a MVP-06) |

Para agregar un endpoint protegido: crear el controlador en su módulo; el guard ya lo protege. Para uno público (por ejemplo el registro), ponerle `@Publico()`. Para el tipo de cuenta (MVP-03, `Servia_BE#23`) se agrega un decorador que revise `tipo`.

### Panel del negocio (`Servia_UI`), PR #12

| Tema | Cómo quedó |
|---|---|
| Versiones | React 19, Vite 8, TypeScript, React Router 8, Firebase web 12, vite-plugin-pwa 2 |
| Lint y pruebas | **oxlint** (`npm run lint`) y **Vitest + Testing Library** con jsdom (`npm test`) |
| Puertos | `npm run dev` en 5173 (service worker apagado); `npm run build && npm run preview` en 4173 para probar la PWA instalable |
| PWA | Manifest *Servia · Panel del negocio* (`es-MX`, `standalone`, color `#E27441`), íconos 192/512/maskable generados del logo en `public/`, service worker con `registerType: autoUpdate` |
| Firebase | `src/servicios/firebase.ts` exporta `auth` (o `null` si faltan las variables `VITE_FIREBASE_*`) y `firebaseConfigurado` |
| API | `api<T>(ruta, opciones)` en `src/servicios/api.ts`: usa `VITE_API_URL`, agrega el token de Firebase si hay sesión y lanza `ErrorApi` con `estado` (código HTTP) y el mensaje del servidor |
| Rutas | `src/router.tsx` con `Layout` (encabezado de Servia), `Inicio` (provisional: muestra si ve a la API y a Firebase) y `NoEncontrado` |

Para agregar una pantalla: crear la página en `src/paginas`, agregarla a `rutas` en `src/router.tsx` y llamar a la API con `api()`.

### App del cliente (`Servia_Movil`)

Todavía sin proyecto base (`Servia_Movil#1`). La app Android ya está registrada en Firebase con el paquete `com.akirasoft.servia`: al crear el proyecto se conecta con `flutterfire configure --project=servia-akirasoft --platforms=android`, eligiendo esa app en lugar de crear otra.

### Después del MVP (T13)

Dos mejoras fuera de las 29 historias (P2, Backlog), ya decididas en T13. Ninguna cambia D8 (sin mapa) ni T3 (la API es la única que escribe).

| Tema | Cómo queda |
|---|---|
| Autocompletado del domicilio | `GET /lugares/autocompletar` en `Servia_BE` llama a Google Places API (New) con la variable `GOOGLE_PLACES_API_KEY` (solo en el servidor, restringida a esa API). El panel solo habla con la API. La dirección se guarda como texto |
| Almacenamiento de fotos | **Supabase Storage**, bucket público (por ejemplo `fotos-negocios`). Firebase Storage no se usa. Variables de la API: `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` (secreta, solo en el servidor) y `SUPABASE_STORAGE_BUCKET`. Sin ellas la API arranca y solo las rutas de fotos responden 503. Los valores nunca van en un repo |
| Ruta de los archivos | `negocios/{uid}/{fotoId}.{ext}` con `ext` = `jpg`, `png` o `webp` |
| Campo `fotos` del negocio | `{ portada: { id, url } \| null, galeria: [{ id, url }] }`; la galería admite 5 como máximo. Se guarda la URL pública, nunca la ruta interna |
| Endpoints | `POST /negocios/mio/fotos` (portada o galería) y `DELETE /negocios/mio/fotos/{fotoId}`, solo para el negocio dueño; las fotos viajan en `GET /negocios/{id}` y `GET /negocios/mio` |

Guía de configuración de Supabase: `docs/supabase.md` en `Servia_BE`.

### Reglas confirmadas de los módulos de T17 y T18 (T19)

Fuera de las 29 historias (P2). Las cifras las confirmó el PO el 24/11/2026 (T19); la decisión completa está en `docs/decisiones.md`. Todo se escribe solo desde la API (T3).

| Módulo | Regla técnica |
|---|---|
| Reprogramar una reserva | Pendiente: `venceEn = min(venceEn original, nuevo inicio)`. Confirmada → Pendiente: `venceEn = min(ahora + 2 h, nuevo inicio)`. Aviso `RESERVA_REPROGRAMADA` al negocio: el push respeta la preferencia `nuevaSolicitud` (T15) y la bandeja se crea siempre (D9) |
| Eliminar la cuenta del cliente | Solo sin reservas activas (Pendiente o Confirmada futura; una Pendiente vencida no cuenta). Se conservan las reservas pasadas (el negocio ve «Cliente eliminado»); `reportes` y `reservas.observaciones` no se tocan. Si Authentication falla, **503** sin borrar nada; la limpieza posterior es de mejor esfuerzo. Crear una reserva con una cuenta en eliminación o sin perfil responde **403** |
| Favoritos | Hasta 100 de negocios y 100 de servicios por cliente, contados por separado |
| Imágenes de servicio | Hasta 3 por servicio, 5 MB, JPEG, PNG o WebP, en Supabase como T13. Un servicio inactivo admite imágenes; no hay portada ni reordenar |
| Foto de perfil del cliente | Una por cliente, 5 MB, JPEG, PNG o WebP; se puede quitar |
| Categorías por servicio | Catálogo en la base (editable), 21 categorías iniciales en 5 grupos (`CATEGORIAS_SERVICIO_INICIALES` en `Servia_BE`, `src/negocios/categorias-servicio.util.ts`). Cada servicio tiene una categoría del catálogo **o** una personalizada de hasta 40 caracteres, nunca las dos. No se copia a `reservas.servicio` |
| Recordatorio de la cita | Un solo aviso unas 2 horas antes, solo reservas Confirmadas, respetando las preferencias de notificaciones (T15); `Servia_BE#112` |

### Módulos nuevos del panel (T14)

Cuatro módulos fuera de las 29 historias (P2, Sprint 7, épica E8). No agregan colecciones ni campos: todo se calcula con las reservas y los servicios del negocio del token (RN-46).

| Módulo | API (`Servia_BE`) | Panel (`Servia_UI`) |
|---|---|---|
| Resumen de actividad | `GET /negocios/mio/resumen`: pendientes, hoy, próximos 7 días, servicios publicados, clientes atendidos y las 5 próximas citas | `/resumen`, nueva primera pantalla |
| Vista previa del perfil | Ninguna nueva: usa `GET /negocios/{id}` | `/mi-perfil/vista-previa` |
| Clientes e historial | `GET /negocios/mio/clientes` (búsqueda por nombre y cursor) y `GET /negocios/mio/clientes/{clienteUid}/reservas` | `/clientes` y `/clientes/:clienteUid` |
| Estadísticas | `GET /negocios/mio/estadisticas?desde=&hasta=` (máximo 366 días; por omisión, 30) | `/estadisticas` |

Todas son solo para cuentas de negocio (`@SoloNegocio()`). Las fechas y «hoy» se calculan en `America/Mexico_City`. «Clientes atendidos» cuenta clientes con reservas Completadas (RN-51).

## Modelo de datos

Definido en `Servia_BE#19` y ajustado por el PO el 07/10/2026 en el PR `Servia_BE#27` (en revisión de Jonathan). El detalle completo (tipos, ejemplos, consultas, índices y reglas de seguridad) está en `Servia_BE/docs/modelo-de-datos.md`, junto con `firestore.rules`, `firestore.indexes.json` y `firebase.json`. Si cambia, se actualiza allá y aquí.

| Colección | Campos principales |
|---|---|
| `usuarios/{uid}` | `tipo` (cliente/negocio), `nombre`, `correo`, `telefono`, `activo`, `creadoEn`, `actualizadoEn` |
| `usuarios/{uid}/tokens/{token}` | `token`, `plataforma` (android/ios/web), `activo`, `creadoEn` |
| `categorias/{id}` | `nombre`, `orden`, `activo` (catálogo del sector, D7) |
| `negocios/{uid del dueño}` | `uidDueno`, `nombre`, `descripcion`, `categoriaId`, `telefono`, `correoContacto`, `direccion`, `zonaHoraria`, `activo`, `perfilCompleto`, `visible`, `aceptaReservas`, `tieneHorario`, `serviciosActivos`, `palabrasClave[]` |
| `negocios/{id}/servicios/{id}` | `nombre`, `descripcion`, `precio`, `duracionMin`, `activo`, `tuvoReservas` |
| `negocios/{id}/horario/semana` | Un campo por día: `{ abre: "09:00", cierra: "18:00" }` o `null` si es de descanso |
| `negocios/{id}/bloqueos/{id}` | `inicio`, `fin`, `motivo`, `activo` |
| `reservas/{id}` | `folio`, `clienteUid`, `negocioId`, `servicio { id, nombre, precio, duracionMin }`, `inicio`, `fin`, `estado`, `observaciones`, `motivo`, `venceEn`, `canceladaPor`, `canceladaEn`, `creadaEn`, `actualizadaEn` |
| `notificaciones/{id}` | `uid`, `tipo`, `reservaId`, `titulo`, `cuerpo`, `leida`, `creadaEn` |

Estados de `reservas.estado`: `pendiente`, `confirmada`, `rechazada`, `rechazada_vencimiento`, `cancelada`, `completada` (RN-48).

**Lo que se ajustó sobre la propuesta de Jonathan (07/10/2026):**

- **ID del negocio = `uid` del dueño** (T10). Cada cuenta de negocio tiene un solo negocio y las reglas comprueban la propiedad sin leer otro documento.
- **Campos obligatorios en dos niveles.** Al registrarse (MVP-02) el negocio se crea con `nombre` y `telefono`. Descripción, categoría, correo de contacto y dirección se exigen para `perfilCompleto` (RN-10, MVP-06).
- **`visible`** = `activo && perfilCompleto && serviciosActivos > 0`. Solo los negocios visibles salen en la lista y la búsqueda (RN-11, MVP-13, MVP-14). "Acepta reservas" además pide `tieneHorario` y `aceptaReservas`.
- **Una reserva vencida es `rechazada_vencimiento`**, no `rechazada` con motivo (RN-48, RN-58).
- **Un servicio con reservas no se borra**, solo se desactiva (D6).
- **Folio:** `SRV-` y 6 caracteres sin `0`, `O`, `1` ni `I` (por ejemplo `SRV-7KQ2MX`), único, generado en la transacción que crea la reserva.
- **Catálogo inicial** con IDs `cabello-barba`, `estetica-facial-corporal`, `unas-pestanas-cejas`, `fitness` y `maquillaje-imagen`. La API lo carga al iniciar si no existe.
- **Tipos de aviso**, con su destinatario:

| Tipo | Para | Historia |
|---|---|---|
| `SOLICITUD_REGISTRADA`, `RESERVA_CONFIRMADA`, `RESERVA_RECHAZADA`, `RESERVA_VENCIDA`, `RESERVA_CANCELADA_NEGOCIO` | Cliente | MVP-25, MVP-26, MVP-28 |
| `NUEVA_SOLICITUD`, `RESERVA_CANCELADA_CLIENTE` | Negocio | MVP-21, MVP-29 |

**Índices compuestos** (`firestore.indexes.json`): reservas por negocio y fecha, por cliente y fecha, por negocio, estado y fecha, y pendientes vencidas (`estado`, `venceEn`); avisos por usuario y fecha (`uid`, `creadaEn`); y negocios visibles por nombre, por categoría y nombre, por palabra y por categoría y palabra. Se despliegan con `firebase deploy --only firestore` desde `Servia_BE`.
