# Producto

## Qué es Servia

Una plataforma donde los **negocios** publican sus servicios y administran sus citas, y los **clientes** encuentran esos servicios y los reservan.

- **Problema:** a los clientes les cuesta encontrar servicios y llevar sus reservas, y los negocios pequeños no tienen un lugar centralizado para promocionarse y atender solicitudes.
- **Objetivo:** una app móvil y una web que conecten negocios que ofrecen servicios con clientes que quieren contratarlos.
- **Sector:** el equipo se va a enfocar en **un solo sector**. Todavía no se elige cuál (decisión D7, pendiente).

Proyecto de las materias *Desarrollo móvil progresivo* y *Desarrollo web progresivo* (UTL). Profesores: Alejandro y Dario.

## Quién usa qué

| Usuario | App | Qué hace en el MVP |
|---|---|---|
| Cliente | App móvil (Flutter) | Se registra, busca negocios, consulta servicios y disponibilidad, solicita reservas, da seguimiento, cancela y recibe avisos. |
| Negocio | Panel web (PWA con React + Vite) | Se registra, arma su perfil, publica servicios, define horario y bloqueos, acepta o rechaza solicitudes, cancela o completa reservas y recibe avisos. |

Una cuenta es de cliente **o** de negocio, nunca de los dos (RN-09). Cada app solo acepta su tipo de cuenta.

## Alcance del MVP

El MVP son **29 historias en 7 épicas, 85 puntos**. El detalle, con criterios de aceptación, está en [`mvp.md`](mvp.md).

| Épica | Historias |
|---|---|
| E1. Cuentas y acceso | MVP-01 a MVP-05 |
| E2. Perfil y servicios del negocio | MVP-06 a MVP-09 |
| E3. Horarios del negocio | MVP-10 a MVP-12 |
| E4. Descubrimiento | MVP-13 a MVP-16 |
| E5. Reservas del cliente | MVP-17 a MVP-21 |
| E6. Gestión de reservas del negocio | MVP-22 a MVP-27 |
| E7. Notificaciones | MVP-28 y MVP-29 |

**Fuera del MVP** (siguen en el backlog): reseñas, favoritos, mapa, mensajes, pagos, promociones, estadísticas, soporte, modificar reservas, horarios por servicio y políticas configurables por negocio. La lista completa con motivos está al final de [`mvp.md`](mvp.md).

## Documentos de origen

Están en [`../fuentes/`](../fuentes/):

| Archivo | Qué es |
|---|---|
| `Documento_Servia_original.docx` | Documento del proyecto tal como se entregó. |
| `Documento_Servia_corregido.docx` | Misma versión con los datos corregidos y una columna *Motivo del cambio*. |
| `Historias_de_Usuario_Servia_original.ods` | Backlog y 211 historias originales. |
| `Historias_de_Usuario_Servia_corregido.ods` | Backlog corregido, 212 historias y columna *Motivo del cambio*. |
| `MVP_Historias_Consolidadas.pdf` | El MVP en el formato del documento del proyecto. |
| `Guia_GitHub_Servia.pdf` | Guía para el equipo con capturas: repos, cómo leer y trabajar una issue, el tablero, QA, épicas y automatizaciones. |

Si un documento de origen y un archivo de `docs/` no coinciden, manda el de `docs/`, porque es el que se mantiene al día.
