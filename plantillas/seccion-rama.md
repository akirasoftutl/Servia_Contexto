<!--
Plantilla de la sección que las skills agregan al final de cada issue de Tarea o de Reporte de error.

Cómo llenarla:
- {{REPO}}: repo de la issue, por ejemplo Servia_BE.
- {{NUM}}: número de la issue. Se conoce hasta que la issue existe, así que se crea primero y luego se agrega esta sección con `gh issue edit`.
- {{RAMA}}: tipo/numero-descripcion-corta, según docs/flujo-de-trabajo-git.md. Por ejemplo feature/12-endpoint-perfil-negocio.
- {{COMMIT_EJEMPLO}}: un commit realista para esta issue, con su prefijo (feat:, fix:, test:, docs:, chore:).
- {{TITULO_PR}}: el título del PR, igual que el commit principal.
- {{ARCHIVOS}}: carpetas o archivos que probablemente toque la issue; si no se sabe, usar <archivos>.

Copiar desde "### Cómo trabajar esta issue" hasta el final, sin este comentario.
-->
### Cómo trabajar esta issue

Rama: `{{RAMA}}`. Guía completa: [flujo de trabajo con Git](https://github.com/akirasoftutl/Servia_Contexto/blob/main/docs/flujo-de-trabajo-git.md).

**1. Toma la issue.** Asígnatela y muévela a *In progress* en el tablero.

**2. Actualiza el repo.** Si no lo tienes, clónalo primero con `gh repo clone akirasoftutl/{{REPO}}`.

```bash
cd ~/servia/{{REPO}}
git status                      # sin cambios pendientes; si hay, haz commit o git stash
git switch main
git fetch origin
git pull --ff-only origin main
```

**3. Crea la rama ligada a esta issue y cámbiate a ella.**

```bash
gh issue develop {{NUM}} --name {{RAMA}} --base main --checkout
```

Si la rama ya existe (alguien la empezó o vienes de otra computadora):

```bash
git fetch origin
git switch {{RAMA}}
git pull
```

Revisa que estás en ella con `git branch --show-current`.

**4. Haz commits pequeños en esta rama** (en español, con prefijo):

```bash
git add {{ARCHIVOS}}
git commit -m "{{COMMIT_EJEMPLO}}"
git push                        # si pide upstream: git push -u origin {{RAMA}}
```

**5. Si `main` avanzó mientras trabajabas:**

```bash
git fetch origin
git merge origin/main           # resuelve conflictos, git add, git commit
git push
```

**6. Abre el pull request** y mueve la issue a *In review*:

```bash
gh pr create --base main --title "{{TITULO_PR}}" --body "Closes #{{NUM}}"
```

**7. Cuando se fusione:**

```bash
git switch main && git pull --ff-only origin main
git branch -d {{RAMA}}
```
