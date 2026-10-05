---
name: planear-sprint
description: Prepara la planeación de un sprint de Servia (sprints de una semana, lunes a sábado). Revisa qué quedó del sprint anterior, propone objetivo e historias según el plan del MVP y la capacidad, y crea el registro de sprint en GitHub. Úsala el lunes de planeación o cuando pidan "planea el sprint N" o "abre el registro del sprint".
---

# Planear un sprint

## Documentos

En `docs/` de Servia_Contexto (desde esta skill: `../../docs/`; desde un repo de código: `../Servia_Contexto/docs/`):

- `mvp.md`: tabla *Plan de sprints* (fechas, objetivo, historias, puntos) y puntos de cada historia.
- `equipo-y-forma-de-trabajo.md`: ceremonias y convenciones.

## Pasos

1. **Ubica el sprint.** Si no te dicen el número, calcúlalo con la fecha de hoy y la tabla de `mvp.md`. Sprint 0 = 05/10/2026, cada sprint dura de lunes a sábado.
2. **Revisa el sprint anterior:**
   ```bash
   gh issue list -R akirasoftutl/Servia_Contexto --label "tipo: sprint" --state all --json number,title,state --limit 20
   for r in Servia_BE Servia_UI Servia_Movil; do gh issue list -R akirasoftutl/$r --label "tipo: historia" --state open --json number,title --limit 100; done
   ```
   Si quedaron historias del sprint anterior sin terminar, van primero en la propuesta.
3. **Propón el compromiso:**
   - Las historias planeadas para este sprint en `mvp.md`, más las pendientes del anterior.
   - Capacidad de referencia: **13 a 15 puntos por semana** para el equipo. Si la suma pasa de 15, propone qué mover al siguiente sprint, respetando dependencias: sin cuentas no hay perfil; sin servicios y horario no hay disponibilidad; sin reservas no hay gestión ni avisos.
   - Un objetivo de una frase, como en la tabla.
4. **Muestra la propuesta y espera la confirmación** del PO o del Scrum Master.
5. **Crea el registro** con las secciones de la plantilla *Registro de sprint*:
   ```
   ### Objetivo del sprint
   …

   ### Historias comprometidas
   **MVP-06 Registrar y editar el perfil del negocio** (5 pts)
   - [ ] akirasoftutl/Servia_BE#24
   - [ ] akirasoftutl/Servia_UI#8
   - [ ] akirasoftutl/Servia_UI#11
   (GitHub muestra el título de cada issue junto a la referencia: no lo escribas otra vez.)

   ### Impedimentos
   -

   ### Revisión (al final del sprint)
   Terminado:
   -

   No terminado (regresa al backlog):
   -

   Comentarios del Product Owner:
   -

   ### Retrospectiva (al final del sprint)
   Qué funcionó bien:
   -

   Qué mejorar:
   -

   Acciones para el siguiente sprint:
   - [ ]
   ```
   ```bash
   gh issue create -R akirasoftutl/Servia_Contexto --title "[Sprint] Sprint N (dd/mm - dd/mm)" --label "tipo: sprint" --body-file <archivo>
   ```
6. **Crea las issues de las historias** que aún no existan con la skill `historia-a-issue` (una por repo más QA, ligadas a su épica).
7. **Prepara el tablero** con los comandos de `docs/tablero.md`: las issues comprometidas pasan a **Ready** con su **Sprint** y su **Prioridad**; el registro del sprint lleva solo su *Sprint*. Las que no se terminaron el sprint anterior se mueven al nuevo *Sprint*. Liga las issues comprometidas como sub-issues del registro.
8. **Actualiza `docs/estado-del-proyecto.md`** con el sprint nuevo (skill `actualizar-contexto`). El registro de sprint no lleva rama.

## Cierre del sprint (sábado)

Si piden cerrar el sprint:

1. Llena *Revisión* y *Retrospectiva* en el registro con lo que diga el equipo (`gh issue edit` o un comentario).
2. **Propón pasar `dev` a `main`** en cada repo de código que tuvo cambios, solo con lo que pasó QA y aceptó el PO. Muestra los PR que vas a abrir y espera la confirmación:
   ```bash
   gh pr create -R akirasoftutl/<repo> --base main --head dev --title "chore: liberar el Sprint N" --body "Historias: MVP-… . QA aprobado. Registro: akirasoftutl/Servia_Contexto#<num>"
   ```
   Si en `dev` hay algo que no pasó QA, primero se corrige con una rama `fix/…` o se revierte, y después se abre este PR.
3. Mueve en el tablero al siguiente *Sprint* lo que no se terminó (`docs/tablero.md`).
4. Con la skill `actualizar-contexto`, actualiza `docs/estado-del-proyecto.md` (qué se cerró, qué pasa al siguiente sprint) y, si cambió el plan, la tabla *Plan de sprints* de `mvp.md`.
