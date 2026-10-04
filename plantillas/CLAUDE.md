# <Nombre del repo>

<!-- Copia este archivo a la raíz de Servia_BE, Servia_UI o Servia_Movil (como CLAUDE.md y, si usan otros agentes, también como AGENTS.md). Borra los bloques que no apliquen. -->

@../Servia_Contexto/AGENTS.md

## Este repo

<!-- Servia_BE -->
- **Qué es:** la API de Servia en NestJS. Es la única pieza que escribe en Firestore y la que hace cumplir las reglas de negocio.
- **Historias que le tocan:** todas, en su parte de backend.
<!-- Servia_UI -->
- **Qué es:** el panel del **negocio**, una PWA con React + Vite. Solo acepta cuentas de tipo negocio.
- **Historias que le tocan:** las que en `docs/mvp.md` dicen *App: PWA* o *App: Flutter y PWA*.
<!-- Servia_Movil -->
- **Qué es:** la app del **cliente** en Flutter. Solo acepta cuentas de tipo cliente.
- **Historias que le tocan:** las que en `docs/mvp.md` dicen *App: Flutter* o *App: Flutter y PWA*.

## Comandos

<!-- Llenar en el Sprint 0, cuando exista el proyecto base. -->
- Instalar dependencias:
- Correr en local:
- Pruebas:
- Lint:

## Cómo trabajar aquí

- Las issues de tarea de este repo son sub-issues de una historia en `Servia_Contexto`. Antes de programar, lee los criterios de esa historia.
- Antes de abrir un PR que toque reservas, horarios o cuentas, usa la skill `verificar-reglas`.
