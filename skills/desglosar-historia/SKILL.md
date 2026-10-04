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
```

La issue de QA usa la plantilla *Pruebas (QA)*: título `[QA] MVP-06 …`, sección *Qué se prueba* con la referencia a la historia y *Casos de prueba* con un caso por criterio.

## Pasos

1. Lee la historia (de `mvp.md` o de su issue) y propón el desglose como tabla: repo, título y qué criterios cubre.
2. **Espera la confirmación del usuario.**
3. Crea cada tarea con `gh issue create -R akirasoftutl/<repo> --label "tipo: tarea" --label "<área>" --body-file <archivo>`. La de QA lleva `--label "tipo: qa"`.
4. Vincúlalas como sub-issues de la historia (las sub-issues pueden estar en otros repos):
   ```bash
   HIJA_ID=$(gh api repos/akirasoftutl/<repo>/issues/<num_tarea> --jq .id)
   gh api -X POST repos/akirasoftutl/Servia_Contexto/issues/<num_historia>/sub_issues -F sub_issue_id=$HIJA_ID
   ```
5. Reporta los enlaces y la tabla *criterio → tarea*.
