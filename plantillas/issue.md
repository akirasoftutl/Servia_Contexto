<!--
Plantilla del cuerpo de una issue de Historia, Tarea o Reporte de error en Servia.
Cada issue vive en el repo donde se programa y tiene una rama y un PR.

Cómo escribirla:
- "Qué hay que hacer": 2 a 4 frases en lenguaje claro. Quién lo usa, qué pasa y para qué. Que alguien que no leyó nada más lo entienda.
- "Qué incluye": lo concreto de ESTE repo (endpoints, pantallas, campos, mensajes). Nada de otros repos.
- "Criterios de aceptación": comprobables, con las reglas RN-xx entre paréntesis cuando aplique.
- "Cómo probarlo": pasos numerados que cualquiera del equipo pueda seguir.
- "Relacionado": épica, historia completa en docs/mvp.md, de qué depende, qué la usa, QA, reglas, origen y puntos.
- "Rama": nombre de la rama + comandos plegados. Nada de comandos fuera del bloque <details>.

Valores:
- {{BASE}}: `dev` en Servia_BE, Servia_UI y Servia_Movil; `main` en Servia_Contexto y .github.
- {{NUM}}: número de la issue. Se crea primero la issue y luego se agrega esta sección con `gh issue edit`.
- {{RAMA}}: feature|fix|chore|docs/{{NUM}}-descripcion (3 a 5 palabras, minúsculas, guiones, sin acentos ni ñ).
- {{COMMIT}}: mensaje realista con prefijo (feat:, fix:, test:, docs:, chore:). También es el título del PR.

Ejemplo real: akirasoftutl/Servia_BE#21.
-->
## Qué hay que hacer

<2 a 4 frases claras>

## Qué incluye

- <entregable concreto de este repo>

## Criterios de aceptación

- [ ] <criterio comprobable> (RN-xx)

## Cómo probarlo

1. <paso>

## Relacionado

- Épica: akirasoftutl/Servia_Contexto#<n> · Historia completa: [MVP-xx](https://github.com/akirasoftutl/Servia_Contexto/blob/main/docs/mvp.md#mvp-xx-...)
- Depende de: <issues>
- La usa / QA: <issues>
- Reglas: RN-… · Origen: HU-…
- La historia completa vale N puntos; esta parte se estima en la planeación.

## Rama

`{{RAMA}}` · sale de `{{BASE}}` · el PR va hacia `{{BASE}}` con `Closes #{{NUM}}`

<details>
<summary>Ver comandos</summary>

```bash
git fetch origin
git switch {{BASE}}
git pull --ff-only origin {{BASE}}
gh issue develop {{NUM}} --name {{RAMA}} --base {{BASE}} --checkout

# trabaja y haz commits pequeños, por ejemplo:
git add <archivos>
git commit -m "{{COMMIT}}"
git push

gh pr create --base {{BASE}} --title "{{COMMIT}}" --body "Closes #{{NUM}}"
```

Si la rama ya existe: `git fetch origin && git switch {{RAMA}} && git pull`. Paso a paso completo: [guía de Git](https://github.com/akirasoftutl/Servia_Contexto/blob/main/docs/flujo-de-trabajo-git.md).
</details>
