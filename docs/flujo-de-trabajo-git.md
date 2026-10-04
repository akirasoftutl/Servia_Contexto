# Flujo de trabajo con Git

Cómo se trabaja una issue de principio a fin. Cada issue de **Tarea** o de **Reporte de error** trae al final una sección *Cómo trabajar esta issue* con estos mismos pasos ya llenos con su repo, su número y el nombre de su rama.

Regla base: **una issue = una rama = un pull request**. Nunca se trabaja directo sobre `main`.

## Nombre de la rama

```
tipo/numero-descripcion-corta
```

| Tipo | Cuándo | Ejemplo |
|---|---|---|
| `feature` | Tarea de una historia (funcionalidad nueva) | `feature/12-endpoint-perfil-negocio` |
| `fix` | Reporte de error | `fix/31-login-acepta-cuenta-negocio` |
| `chore` | Configuración, dependencias, proyecto base | `chore/3-proyecto-base-nestjs` |
| `docs` | Solo documentación | `docs/7-decision-sector` |

- `numero` es el **número de la issue en el repo donde está la rama**, no el de la historia.
- La descripción sale del título de la issue: de 3 a 5 palabras, en minúsculas, separadas con guiones, **sin acentos ni ñ** (`configuracion`, `contrasena`) y sin la etiqueta `[Tarea]` ni el `MVP-xx`.

## Pasos

Los ejemplos usan la tarea `#12` de `Servia_BE`. En tu issue vienen con tus datos.

### 1. Toma la issue

En el tablero, asígnate la issue (*Assignees*) y muévela a **In progress**.

### 2. Ten el repo al día

Si es la primera vez, clónalo junto a los demás repos de Servia:

```bash
cd ~/servia
gh repo clone akirasoftutl/Servia_BE
cd Servia_BE
```

Si ya lo tienes, revisa que no tengas cambios sin guardar y actualiza `main`:

```bash
cd ~/servia/Servia_BE
git status                   # debe decir "nothing to commit"
git switch main
git fetch origin
git pull --ff-only origin main
```

Si `git status` muestra cambios de otra cosa, guárdalos antes de cambiar de rama: haz commit en su rama o usa `git stash` (y después `git stash pop` para recuperarlos).

### 3. Crea la rama y cámbiate a ella

**Opción recomendada:** con `gh`. Crea la rama en GitHub desde `main`, la liga a la issue (aparece en *Development*) y te cambia a ella:

```bash
gh issue develop 12 --name feature/12-endpoint-perfil-negocio --base main --checkout
```

**Opción solo con git:**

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

### 6. Si `main` avanzó mientras trabajabas

Trae los cambios de `main` a tu rama antes de abrir o actualizar el PR:

```bash
git fetch origin
git merge origin/main
```

Si hay conflictos: abre los archivos marcados, deja el código correcto, y después:

```bash
git add <archivos-resueltos>
git commit
git push
```

### 7. Abre el pull request

```bash
gh pr create --base main --title "feat: validar y guardar el perfil del negocio" --body "Closes #12"
```

- La descripción **debe** llevar `Closes #12` para que la issue se cierre sola al fusionar.
- Pide revisión a un compañero (`--reviewer <usuario>`) y mueve la issue a **In review**.
- Si te piden cambios, haz más commits en la misma rama y `git push`. El PR se actualiza solo.

### 8. Después de fusionar

```bash
git switch main
git pull --ff-only origin main
git branch -d feature/12-endpoint-perfil-negocio
git fetch --prune
```

## Qué issues llevan rama

| Issue | ¿Rama? |
|---|---|
| Tarea | Sí, en el repo de la tarea. |
| Reporte de error | Sí, tipo `fix`, en el repo donde está el error. |
| Historia de usuario | No. Se trabaja con las ramas de sus tareas. |
| Épica | No. |
| Pruebas (QA) | No. Se prueba sobre la rama del PR o sobre `main`; si algo falla se abre un Reporte de error, que sí lleva rama. |
| Registro de sprint | No. |
