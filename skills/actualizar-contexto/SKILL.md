---
name: actualizar-contexto
description: Registra en Servia_Contexto una decisión nueva del Product Owner, un cambio en una regla de negocio, en el alcance del MVP, en el plan de sprints, en la arquitectura o en el equipo, y lo propaga a todos los documentos que lo mencionan para que no se contradigan. Úsala cuando digan "decidimos que…", "cambia la regla…", "movemos la historia al sprint…" o "ya elegimos el sector / el Scrum Master".
---

# Actualizar el contexto

Este repo es la memoria del proyecto. Un cambio a medias deja a los agentes con información contradictoria, así que cada cambio se propaga completo.

## Dónde vive cada cosa

Desde esta skill, la raíz del repo es `../../`.

| Tipo de cambio | Archivo principal | También revisar |
|---|---|---|
| Decisión del PO | `docs/decisiones.md` (fila nueva o cambio de *Estado*, con fecha) | `docs/mvp.md` (tabla de decisiones y criterios afectados), `AGENTS.md` (sección *Lo que más se rompe*) |
| Regla de negocio | `docs/reglas-de-negocio.md` | Criterios en `docs/mvp.md` que citan esa regla; diagrama de estados; `docs/glosario.md` |
| Alcance del MVP (entra o sale una historia) | `docs/mvp.md` (historia, *Fuera del MVP*, totales de épicas y puntos) | `docs/producto.md` (tabla de épicas), `docs/historias-de-usuario.md` (columna *Motivo del cambio*) |
| Plan de sprints | `docs/mvp.md` (*Plan de sprints*) | `docs/equipo-y-forma-de-trabajo.md` (tabla de sprints) |
| Arquitectura o modelo de datos | `docs/arquitectura.md` | `docs/glosario.md` (nombres en código), `docs/decisiones.md` si es una decisión técnica |
| Issues creadas, cerradas o movidas de sprint; cierre de sprint | `docs/estado-del-proyecto.md` | `docs/tablero.md` si cambian campos o pestañas |
| Equipo, roles o repos | `docs/equipo-y-forma-de-trabajo.md` | `AGENTS.md` (las 6 líneas del proyecto), `docs/decisiones.md` (*Pendientes*) |

## Pasos

1. **Confirma el cambio exacto** con quien lo pide, y si viene del PO. Las decisiones de producto son del PO (Zavala).
2. **Busca todas las menciones**, no solo el archivo principal:
   ```bash
   grep -rn "RN-50\|D4\|24 horas" docs/ AGENTS.md CLAUDE.md skills/
   ```
3. **Edita** todos los archivos afectados. Conserva los IDs: no renumeres reglas ni historias. Una regla nueva toma el siguiente ID libre (después de RN-62). Una historia nueva del MVP toma el siguiente `MVP-xx`.
4. **Revisa la coherencia:** los totales de puntos de `mvp.md` cuadran con la suma de las historias, las tablas de sprints coinciden entre archivos y ninguna decisión aparece como pendiente en un lado y aprobada en otro.
5. **Haz el cambio con su issue, su rama y su PR** en `Servia_Contexto`. No subas nada sin la confirmación del usuario.
   1. Crea una issue de tipo *Tarea*, área *Documentación*: título `[Tarea] Documentar <el cambio>`, etiquetas `tipo: tarea` y `área: documentación`.
   2. Escribe su cuerpo con `../../plantillas/issue.md`, con `{{BASE}}` = `main` (este repo no usa `dev`), su número y la rama `docs/<numero>-<descripcion>` (`gh issue edit <num> --body-file …`).
   3. Sigue esos mismos pasos: actualiza `main` con `git fetch` y `git pull --ff-only`, crea la rama con `gh issue develop <num> --name docs/<num>-<descripcion> --base main --checkout`, haz commits `docs: …` y abre el PR con `Closes #<num>`, explicando qué cambió y por qué.
6. Los archivos de `fuentes/` (Word, Excel y PDF) **no se editan** desde aquí. Si el PO quiere que reflejen el cambio, avísale que hay que regenerarlos.
