---
name: revisar-pr
description: Revisa un pull request de cualquier repo de Servia (Servia_BE, Servia_UI, Servia_Movil, Servia_Contexto) contra los criterios de aceptación de su issue y su historia, las reglas de negocio y las convenciones del equipo (rama, commits, Closes #, tamaño). Úsala cuando pidan "revisa el PR #N" o antes de aprobar un PR.
---

# Revisar un pull request

## Documentos

En `docs/` de Servia_Contexto (desde esta skill: `../../docs/`; desde un repo de código: `../Servia_Contexto/docs/`): `mvp.md`, `reglas-de-negocio.md`, `decisiones.md`, `arquitectura.md` y `equipo-y-forma-de-trabajo.md`.

## Pasos

1. **Lee el PR y su contexto:**
   ```bash
   gh pr view <N> -R akirasoftutl/<repo> --json title,body,headRefName,baseRefName,commits,files,mergeable
   gh pr diff <N> -R akirasoftutl/<repo>
   ```
   Issues que cierra el PR (con GraphQL, porque `gh pr view` no trae este dato en versiones viejas de `gh`, como la 2.45 de Ubuntu):
   ```bash
   gh api graphql -f query='{repository(owner:"akirasoftutl",name:"<repo>"){pullRequest(number:<N>){closingIssuesReferences(first:10){nodes{number title repository{name}}}}}}' --jq '.data.repository.pullRequest.closingIssuesReferences.nodes'
   ```
   Si la lista sale vacía, el PR no tiene `Closes #numero` (o apunta a otra rama que no es la de por defecto): repórtalo como problema de convenciones.
   Abre la issue que cierra (`Closes #…`) y, si es una tarea, su historia en `Servia_Contexto`. De ahí salen los criterios contra los que se revisa.
2. **Convenciones** (reporta en una lista corta):
   - Rama `feature|fix|chore|docs/<numero>-<descripcion>`, y el número es el de la issue que cierra el PR. Si la issue tiene sección *Cómo trabajar esta issue*, la rama debe ser la misma que indica.
   - **Base correcta:** en `Servia_BE`, `Servia_UI` y `Servia_Movil` el PR de una issue va hacia `dev`; en `Servia_Contexto`, hacia `main`. Un PR de issue hacia `main` en un repo de código está mal: pide `gh pr edit <N> --base dev`. La única excepción es el PR de cierre de sprint `dev` → `main` (ver abajo).
   - Rama actualizada con su base: si `gh pr view` marca conflictos, pide `git fetch origin && git merge origin/dev` (o `origin/main` en `Servia_Contexto`). Ver `docs/flujo-de-trabajo-git.md`, paso 6.
   - Commits en español con prefijo `feat:`, `fix:`, `chore:`, `docs:` o `test:`; nada de "cambios" o "avance".
   - Descripción con `Closes #numero` y la lista de verificación de la plantilla.
   - Un PR por issue y de tamaño razonable.
3. **Criterios de aceptación:** para cada criterio de la issue (y los de la historia que le tocan a esta tarea), indica si el diff lo cumple, lo cumple a medias o no lo toca, citando `archivo:línea`.
4. **Reglas de negocio:** aplica la skill `verificar-reglas` sobre el diff.
5. **Calidad:** errores reales (casos límite, manejo de errores, seguridad, datos de otro usuario accesibles), pruebas que faltan para lo que cambió y textos de la interfaz en español. No reportes gustos de estilo.
6. **Resultado:** termina con una de estas tres:
   - **Aprobar:** cumple los criterios y no hay errores.
   - **Pedir cambios:** lista numerada de lo que se debe corregir y por qué.
   - **Comentar:** dudas que no bloquean.

**PR de cierre de sprint (`dev` → `main`):** no se revisa código línea por línea, porque ya se revisó en cada PR hacia `dev`. Revisa que la lista de historias del PR coincida con las que pasaron QA en el registro del sprint, que no entre nada que haya fallado QA y que el PO esté de acuerdo.

No publiques la revisión en GitHub (`gh pr review` o comentarios) sin que el usuario lo confirme. Por regla del equipo, nadie aprueba su propio PR.
