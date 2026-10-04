---
name: desglosar-historia
description: Divide una historia de Servia en tareas técnicas por repo (Servia_BE para la API, Servia_UI para la PWA del negocio, Servia_Movil para la app Flutter del cliente) más una issue de QA, y las crea como sub-issues de la historia. Úsala cuando pidan "desglosa MVP-xx", "crea las tareas de la historia #N" o en la planeación del sprint.
---

# Desglosar una historia en tareas

## Documentos

En `docs/` de Servia_Contexto (desde esta skill: `../../docs/`; desde un repo de código: `../Servia_Contexto/docs/`):

- `mvp.md`: la historia, sus criterios y su **App** (en las notas).
- `arquitectura.md`: piezas, reglas técnicas y modelo de datos.
- `reglas-de-negocio.md`: las reglas que la API debe hacer cumplir.
- `flujo-de-trabajo-git.md`: cómo se nombran las ramas y cómo se trabaja una issue.
- Plantilla de la sección de rama: `../../plantillas/seccion-rama.md`.

## Cómo dividir

Una tarea es una pieza que una persona termina en uno o dos días y que se revisa en un solo pull request. Por cada historia, normalmente:

| Repo | Área (etiqueta) | Tareas típicas |
|---|---|---|
| `Servia_BE` | `área: backend` | Modelo o colección en Firestore, endpoint(s) con validación (DTO), reglas de negocio, pruebas unitarias del servicio, documentación en Swagger. |
| `Servia_UI` | `área: frontend` | Pantalla o componente del panel del negocio, consumo del endpoint, estados de carga y error. Solo si la App es PWA. |
| `Servia_Movil` | `área: frontend` | Pantalla en Flutter, consumo del endpoint, estados de carga y error. Solo si la App es Flutter. |
| `Servia_Contexto` | `área: qa` | Una issue de QA con un caso de prueba por criterio de aceptación. |

Reglas para dividir:

- Cada criterio de aceptación debe quedar cubierto por al menos una tarea. Al final, muestra la tabla *criterio → tarea*.
- Lo que toca reglas de negocio va siempre en el backend, nunca solo en la app (decisión T3).
- Si la historia necesita algo del Sprint 0 que todavía no existe (por ejemplo la base de Firebase), menciónalo como dependencia en lugar de duplicarlo.
- Sugiere puntos por tarea solo si el usuario lo pide; la estimación oficial es de la historia.

## Formato de cada tarea

Título: `[Tarea] MVP-06 Endpoint para guardar el perfil del negocio`. Cuerpo con las secciones de la plantilla *Tarea*:

```
### Descripción
<qué hay que hacer, con las reglas RN-… que aplica>

### Historia relacionada
akirasoftutl/Servia_Contexto#<num>

### Área
Backend

### Se considera terminada cuando
- [ ] …

### Cómo trabajar esta issue
<la sección de ../../plantillas/seccion-rama.md, llena con el repo, número y rama de esta tarea>
```

**Cada tarea lleva la sección *Cómo trabajar esta issue*** con los comandos ya llenos, para que quien la tome solo copie y pegue:

- `{{REPO}}`: el repo de la tarea (`Servia_BE`, `Servia_UI` o `Servia_Movil`).
- `{{BASE}}`: siempre `dev` en los repos de código. La rama sale de `dev` y su PR va hacia `dev`, donde QA la prueba.
- `{{NUM}}`: el número de la tarea en ese repo.
- `{{RAMA}}`: `feature/<num>-<descripcion>` para tareas de funcionalidad o `chore/<num>-<descripcion>` para configuración. La descripción sale del título: de 3 a 5 palabras, minúsculas, con guiones, sin acentos ni ñ y sin `[Tarea]` ni `MVP-xx`. Ejemplo: `[Tarea] MVP-06 Endpoint para guardar el perfil del negocio` en la issue 12 → `feature/12-endpoint-guardar-perfil-negocio`.
- `{{COMMIT_EJEMPLO}}` y `{{TITULO_PR}}`: un mensaje realista para esta tarea, por ejemplo `feat: agregar endpoint para guardar el perfil del negocio`.
- `{{ARCHIVOS}}`: las carpetas que probablemente toque (por ejemplo `src/negocios/` en NestJS, `src/pages/perfil/` en React o `lib/features/reservas/` en Flutter). Si no se sabe todavía, deja `<archivos>`.

Como el número se conoce hasta que la issue existe, primero se crea la tarea y después se le agrega la sección (paso 4).

La issue de QA usa la plantilla *Pruebas (QA)*: título `[QA] MVP-06 …`, sección *Qué se prueba* con la referencia a la historia y *Casos de prueba* con un caso por criterio. **No lleva rama:** se prueba sobre `dev` cuando las tareas ya se fusionaron, o sobre la rama del PR antes de fusionarla. Termina su cuerpo con esta nota:

```
### Rama
Esta issue no lleva rama. Se prueba en `dev` (`git fetch origin && git switch dev && git pull --ff-only origin dev`) cuando las tareas de la historia ya se fusionaron ahí. Para probar un PR antes de fusionarlo: `gh pr checkout <numero-del-pr> -R akirasoftutl/<repo>`. Si algo falla, abre un Reporte de error en ese repo; su rama será `fix/<numero>-<descripcion>`, sale de `dev` y regresa a `dev`.
```

## Pasos

1. Lee la historia (de `mvp.md` o de su issue) y propón el desglose como tabla: repo, título y qué criterios cubre.
2. **Espera la confirmación del usuario.**
3. Crea cada tarea con `gh issue create -R akirasoftutl/<repo> --label "tipo: tarea" --label "<área>" --body-file <archivo>`. La de QA lleva `--label "tipo: qa"`. Guarda el número que devuelve cada una.
4. **Agrega la sección de rama a cada tarea.** Llena `../../plantillas/seccion-rama.md` con el número real, agrégala al final del cuerpo y actualiza la issue:
   ```bash
   gh issue edit <num_tarea> -R akirasoftutl/<repo> --body-file <archivo-con-la-seccion>
   ```
   Revisa que el nombre de la rama de cada tarea sea distinto y empiece con su propio número.
5. Vincúlalas como sub-issues de la historia (las sub-issues pueden estar en otros repos):
   ```bash
   HIJA_ID=$(gh api repos/akirasoftutl/<repo>/issues/<num_tarea> --jq .id)
   gh api -X POST repos/akirasoftutl/Servia_Contexto/issues/<num_historia>/sub_issues -F sub_issue_id=$HIJA_ID
   ```
6. Reporta los enlaces, la rama de cada tarea y la tabla *criterio → tarea*.
