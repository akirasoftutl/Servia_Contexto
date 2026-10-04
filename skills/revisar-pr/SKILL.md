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
   gh pr view <N> -R akirasoftutl/<repo> --json title,body,headRefName,commits,files,closingIssuesReferences
   gh pr diff <N> -R akirasoftutl/<repo>
   ```
   Abre la issue que cierra (`Closes #…`) y, si es una tarea, su historia en `Servia_Contexto`. De ahí salen los criterios contra los que se revisa.
2. **Convenciones** (reporta en una lista corta):
   - Rama `feature|fix|chore|docs/<numero>-<descripcion>`, y el número es el de la issue que cierra el PR. Si la issue tiene sección *Cómo trabajar esta issue*, la rama debe ser la misma que indica.
   - Rama actualizada con `main`: si `gh pr view` marca conflictos, pide `git fetch origin && git merge origin/main` (ver `docs/flujo-de-trabajo-git.md`, paso 6).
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

No publiques la revisión en GitHub (`gh pr review` o comentarios) sin que el usuario lo confirme. Por regla del equipo, nadie aprueba su propio PR.
