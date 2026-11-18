---
name: verificar-reglas
description: Revisa código, un diff, un diseño, un modelo de datos o unos criterios de aceptación de Servia contra las reglas de negocio (RN-01 a RN-62) y las decisiones del Product Owner (D1 a D11, T1 a T13), y reporta qué regla se rompe, dónde y cómo corregirlo. Úsala cuando pregunten "¿esto cumple las reglas?", antes de abrir un PR que toque reservas, horarios o cuentas, o al refinar una historia.
---

# Verificar reglas de negocio

## Documentos

En `docs/` de Servia_Contexto (desde esta skill: `../../docs/`; desde un repo de código: `../Servia_Contexto/docs/`):

- `reglas-de-negocio.md`: todas las reglas y el diagrama de estados de la reserva.
- `decisiones.md`: decisiones del PO que precisan las reglas.
- `arquitectura.md`: cómo se aplican en la API (transacciones, vencimiento, solo el backend escribe).

## Qué revisar según lo que toca el cambio

| Si toca… | Revisa sobre todo |
|---|---|
| Registro, login, permisos | RN-01 a RN-09; que cada app acepte solo su tipo de cuenta (D11) |
| Perfil del negocio, categorías | RN-05 a RN-07, RN-10, D7, D8 |
| Servicios | RN-15 a RN-24; eliminar solo sin reservas (D6); precio y duración congelados en la reserva |
| Horario, bloqueos, disponibilidad | RN-25 a RN-34; una reserva a la vez (D3); no bloquear sobre reservas activas |
| Crear reserva | RN-35 a RN-43, RN-55; transacción contra traslapes; Pendiente ocupa el horario (D2) |
| Cambios de estado | RN-47 a RN-54, RN-56 a RN-61; diagrama de estados; motivo obligatorio al rechazar o cancelar |
| Cancelación | RN-49, RN-50; 24 h para Confirmadas del cliente (D4) |
| Vencimiento | RN-57 a RN-59; `venceEn = min(creadaEn + 2 h, inicio)`; también se verifica al leer |
| Avisos | RN-60, D9 |
| Acceso a datos | RN-44 a RN-46: cada quien solo ve y modifica lo suyo |

## Cómo reportar

1. Lee el material completo (archivos, diff o texto). Si es código, sigue la lógica hasta donde realmente se toma la decisión; no te quedes en los nombres de funciones.
2. Para cada problema reporta:
   - **Regla:** ID y texto corto.
   - **Dónde:** `archivo:línea`, criterio o parte del diseño.
   - **Qué pasa:** un caso concreto que la rompe (por ejemplo: "dos clientes envían 10:00 al mismo tiempo y se crean dos reservas").
   - **Cómo corregirlo:** en una o dos frases.
3. Separa **incumplimientos** (la regla se rompe) de **riesgos** (puede romperse según cómo se use) y de **reglas no cubiertas** (el cambio debería aplicarlas y no lo hace).
4. Si una regla y una decisión parecen contradecirse, no elijas tú: señálalo para el PO.
5. Si todo cumple, dilo en una línea y enumera las reglas que revisaste.
