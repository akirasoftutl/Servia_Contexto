---
name: historia-a-issue
description: Crea en GitHub la issue de una historia del MVP de Servia (MVP-01 a MVP-29), con su historia, criterios de aceptación, notas y etiqueta, y la vincula como sub-issue de su épica (creando la épica si falta). Úsala cuando pidan "sube la historia MVP-xx", "crea las issues del sprint" o "pasa las historias a GitHub".
---

# Historia del MVP → issue de GitHub

Las épicas y las historias viven en `akirasoftutl/Servia_Contexto`. Las tareas de código van en los otros repos (skill `desglosar-historia`).

## Documentos

Están en `docs/` de Servia_Contexto. Desde esta skill: `../../docs/`. Si trabajas desde un repo de código: `../Servia_Contexto/docs/`.

- `mvp.md`: el texto de cada historia (sección `### MVP-xx`), con su épica (`## E1.` … `## E7.`).
- `equipo-y-forma-de-trabajo.md`: convenciones de títulos y etiquetas.

## Pasos

1. **Identifica las historias.** Acepta `MVP-06`, varias (`MVP-01 a MVP-03`) o "las del Sprint N" (tabla *Plan de sprints* de `mvp.md`).
2. **Evita duplicados.** Busca si ya existe:
   ```bash
   gh issue list -R akirasoftutl/Servia_Contexto --state all --search "MVP-06 in:title" --json number,title,state
   ```
3. **Revisa la épica.** Busca `[Épica] E2.` con el mismo comando. Si no existe, prepárala con la plantilla *Épica*: título `[Épica] E2. Perfil y servicios del negocio`, etiqueta `tipo: épica` y un cuerpo con estas secciones:
   ```
   ### Objetivo
   <una frase con lo que logra la épica>

   ### Alcance
   Incluye:
   - MVP-06 …
   No incluye:
   - <lo que quedó fuera del MVP en esa área>

   ### Cómo sabremos que está terminada
   Todas sus historias están en Done.
   ```
4. **Arma el cuerpo de la historia** con el mismo formato que la plantilla *Historia de usuario*, copiando el texto de `mvp.md` **sin cambiarlo**:
   ```
   ### Historia
   Como …, quiero … para …

   ### Criterios de aceptación
   - [ ] …

   ### Notas
   - App: …
   - Origen: HU-…
   - Reglas: RN-…
   - Decisiones: D…
   - Prioridad: Obligatoria | Deseable
   - Puntos sugeridos: N
   - Sprint planeado: N

   ### Cómo se trabaja
   Esta historia no lleva rama propia. Se divide en tareas (sub-issues) en `Servia_BE`, `Servia_UI` o `Servia_Movil`, y cada tarea trae los comandos para crear su rama, hacer commits y abrir su PR. Guía: [flujo de trabajo con Git](https://github.com/akirasoftutl/Servia_Contexto/blob/main/docs/flujo-de-trabajo-git.md).
   ```
   Título: `[Historia] MVP-06 Registrar y editar el perfil del negocio`.
5. **Muestra al usuario** la lista de issues que vas a crear (títulos y épica) y **espera su confirmación**.
6. **Crea las issues:**
   ```bash
   gh issue create -R akirasoftutl/Servia_Contexto --title "<título>" --label "tipo: historia" --body-file <archivo>
   ```
   Si la etiqueta no existe todavía en el repo, sincronízala primero:
   ```bash
   gh workflow run sync-labels.yml -R akirasoftutl/.github -f repo=Servia_Contexto
   ```
7. **Vincula la historia como sub-issue de la épica.** La API necesita el `id` interno de la issue hija, no su número:
   ```bash
   HIJA_ID=$(gh api repos/akirasoftutl/Servia_Contexto/issues/<num_historia> --jq .id)
   gh api -X POST repos/akirasoftutl/Servia_Contexto/issues/<num_epica>/sub_issues -F sub_issue_id=$HIJA_ID
   ```
8. **Reporta** los enlaces creados. Recuerda que en el tablero el PO llena *Priority*, *Estimate* e *Iteration*.
9. **Ofrece desglosarla** con la skill `desglosar-historia`. Las tareas son las que llevan rama, y cada una trae sus comandos de Git.

## No hagas

- No reescribas criterios ni historias. Si algo no cuadra con `reglas-de-negocio.md` o `decisiones.md`, avisa al PO en lugar de corregirlo por tu cuenta.
- No crees historias que no estén en `mvp.md`. Las que quedan fuera del MVP se suben solo si el PO lo pide.
