# Flujo de trabajo con Git

Cómo se trabaja una issue de principio a fin. Cada issue de **Historia**, **Tarea** o **Reporte de error** trae al final una sección *Rama* con el nombre de su rama y, plegados en *Ver comandos*, estos mismos pasos ya llenos con su número.

## Ramas

En los repos de código (`Servia_BE`, `Servia_UI`, `Servia_Movil`):

```mermaid
gitGraph
  commit id: "inicio"
  branch dev
  checkout dev
  branch feature/12-perfil-negocio
  checkout feature/12-perfil-negocio
  commit id: "feat: ..."
  commit id: "test: ..."
  checkout dev
  merge feature/12-perfil-negocio id: "PR #13 (Closes #12)"
  branch fix/31-login-negocio
  checkout fix/31-login-negocio
  commit id: "fix: ..."
  checkout dev
  merge fix/31-login-negocio id: "PR #32"
  checkout main
  merge dev id: "Sprint 1 (QA aprobado)"
```

| Rama | Para qué | Quién sube ahí |
|---|---|---|
| `main` | Lo **entregable**: lo que ya pasó QA y aceptó el Product Owner. Se actualiza al cierre de cada sprint. | Nadie directo. Solo con el PR `dev` → `main`. |
| `dev` | **Integración y QA.** Aquí se fusiona cada `feature/*` y `fix/*` terminado para que QA lo pruebe. Es la **rama por defecto**. | Nadie directo. Solo con PR desde una rama de issue. |
| `feature/<num>-<descripcion>` | Una por cada **historia o tarea** de ese repo. Sale de `dev` y regresa a `dev`. | Quien tiene asignada la issue. |
| `fix/<num>-<descripcion>` | Una por cada **reporte de error**. Sale de `dev` y regresa a `dev`. | Quien tiene asignada la issue. |
| `chore/…` y `docs/…` | Configuración o documentación de un repo de código. Igual que `feature`. | Quien tiene asignada la issue. |

Reglas:

- **Una issue = una rama = un pull request.** Nunca se trabaja directo sobre `main` ni sobre `dev`.
- Las ramas de issue **salen de `dev`** y su PR va **hacia `dev`**.
- Como `dev` es la rama por defecto, `Closes #12` cierra la issue al fusionar el PR en `dev` y la tarjeta pasa sola a *Done*.
- `Servia_Contexto` y `.github` solo usan `main`: ahí las ramas `docs/…` salen de `main` y regresan a `main`.

## Nombre de la rama

```
tipo/numero-descripcion-corta
```

| Tipo | Cuándo | Ejemplo |
|---|---|---|
| `feature` | Historia o tarea con funcionalidad nueva | `feature/21-registro-cliente` |
| `fix` | Reporte de error | `fix/31-login-acepta-cuenta-negocio` |
| `chore` | Configuración, dependencias, proyecto base | `chore/3-proyecto-base-nestjs` |
| `docs` | Solo documentación | `docs/7-decision-sector` |

- `numero` es el **número de la issue en el repo donde está la rama**, no el de la historia.
- La descripción sale del título de la issue: de 3 a 5 palabras, en minúsculas, separadas con guiones, **sin acentos ni ñ** (`configuracion`, `contrasena`) y sin `[Historia]`, `[Tarea]`, el `MVP-xx` ni la parte entre paréntesis.

## Pasos para trabajar una issue

Los ejemplos usan la issue `#12` de `Servia_BE`. En tu issue vienen con tus datos. En `Servia_Contexto` cambia `dev` por `main`.

### 1. Toma la issue

En el tablero, asígnate la issue (*Assignees*) y muévela a **In progress**.

### 2. Ten el repo al día

Si es la primera vez, clónalo junto a los demás repos de Servia (al clonar quedas en `dev`, que es la rama por defecto):

```bash
cd ~/servia
gh repo clone akirasoftutl/Servia_BE
cd Servia_BE
```

Si ya lo tienes, revisa que no tengas cambios sin guardar y actualiza `dev`:

```bash
cd ~/servia/Servia_BE
git status                   # debe decir "nothing to commit"
git fetch origin
git switch dev
git pull --ff-only origin dev
```

- Si `git status` muestra cambios de otra cosa, guárdalos antes de cambiar de rama: haz commit en su rama o usa `git stash` (y después `git stash pop` para recuperarlos).
- Si clonaste el repo antes de que existiera `dev` y `git switch dev` falla, corre `git fetch origin` y vuelve a intentarlo; git crea tu `dev` local a partir de `origin/dev`.

### 3. Crea la rama desde `dev` y cámbiate a ella

**Opción recomendada:** con `gh`. Crea la rama en GitHub desde `dev`, la liga a la issue (aparece en *Development*) y te cambia a ella:

```bash
gh issue develop 12 --name feature/12-endpoint-perfil-negocio --base dev --checkout
```

**Opción solo con git** (estando en `dev` actualizado):

```bash
git switch -c feature/12-endpoint-perfil-negocio
```

**Si la rama ya existe**, porque alguien la empezó o vienes de otra computadora, no la crees de nuevo. Descárgala y cámbiate:

```bash
git fetch origin
git switch feature/12-endpoint-perfil-negocio
git pull
```

Para confirmar en qué rama estás: `git branch --show-current`.

### 4. Haz commits pequeños en esa rama

Un commit por cada cambio lógico, en español, en presente y con prefijo:

```bash
git add src/negocios/negocios.service.ts src/negocios/dto/
git commit -m "feat: validar los campos obligatorios del perfil del negocio"

git add src/negocios/negocios.service.spec.ts
git commit -m "test: agregar pruebas de la validación del perfil"
```

| Prefijo | Para |
|---|---|
| `feat:` | Algo nuevo que hace el sistema |
| `fix:` | Corrección de un error |
| `test:` | Pruebas |
| `docs:` | Documentación |
| `chore:` | Configuración, dependencias, limpieza |

Evita `git add .` si tienes archivos que no son de esta issue, y nunca subas secretos (`.env`, llaves de Firebase).

### 5. Sube la rama

```bash
git push -u origin feature/12-endpoint-perfil-negocio   # la primera vez
git push                                                # las siguientes
```

Si creaste la rama con `gh issue develop`, ya existe en GitHub y basta con `git push`.

### 6. Si `dev` avanzó mientras trabajabas

Trae los cambios de `dev` a tu rama antes de abrir o actualizar el PR:

```bash
git fetch origin
git merge origin/dev
```

Si hay conflictos: abre los archivos marcados, deja el código correcto, y después:

```bash
git add <archivos-resueltos>
git commit
git push
```

### 7. Abre el pull request hacia `dev`

```bash
gh pr create --base dev --title "feat: validar y guardar el perfil del negocio" --body "Closes #12"
```

- La base **siempre es `dev`** en los repos de código. Si te equivocas, cámbiala en el PR (*Edit* junto al título) o con `gh pr edit <num> --base dev`.
- La descripción **debe** llevar `Closes #12` para que la issue se cierre sola al fusionar.
- Pide revisión a un compañero (`--reviewer <usuario>`) y mueve la issue a **In review**.
- Si te piden cambios, haz más commits en la misma rama y `git push`. El PR se actualiza solo.

### 8. Después de fusionar

```bash
git switch dev
git pull --ff-only origin dev
git branch -d feature/12-endpoint-perfil-negocio
git fetch --prune
```

## QA en `dev`

Cuando un PR se fusiona en `dev`, ya se puede probar.

1. Quien hace QA actualiza su copia de `dev` (`git switch dev && git pull --ff-only origin dev`) o prueba en el ambiente que se despliegue desde `dev`.
2. Sigue los casos de la issue de *Pruebas (QA)* de la historia y los marca conforme pasan.
3. Si algo falla, abre un *Reporte de error* en el repo correspondiente. Su rama `fix/<num>-…` sale de `dev` y regresa a `dev` con el mismo flujo.
4. Para probar un PR **antes** de fusionarlo: `gh pr checkout <numero-del-pr>`.

## Pasar `dev` a `main` (cierre del sprint)

El sábado, después de la revisión del sprint, lo que pasó QA y aceptó el PO se pasa a `main`:

```bash
gh pr create -R akirasoftutl/Servia_BE --base main --head dev --title "chore: liberar el Sprint 1" --body "Historias: MVP-01, MVP-02, MVP-03, MVP-06. QA aprobado."
```

- Lo abre el Scrum Master o el PO, uno por repo.
- Si algo en `dev` **no** pasó QA, primero se corrige en `dev` (con una rama `fix/…`) o se revierte con un PR, y después se pasa a `main`.
- Nadie fusiona `dev` → `main` sin que QA y el PO estén de acuerdo.

## Qué issues llevan rama

| Issue | ¿Rama? |
|---|---|
| Historia de usuario | Sí, `feature/…`, desde `dev`, en el repo de la issue. Cada repo tiene su propia issue de la historia. |
| Tarea | Sí, `feature/…`, `chore/…` o `docs/…`, desde `dev` (o `main` en `Servia_Contexto`). |
| Reporte de error | Sí, `fix/…`, desde `dev`, en el repo donde está el error. |
| Épica | No. |
| Pruebas (QA) | No. Se prueba sobre `dev` cuando las issues de la historia ya se fusionaron; si algo falla se abre un Reporte de error, que sí lleva rama. |
| Registro de sprint | No. |
