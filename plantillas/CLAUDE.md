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

<!-- Servia_BE y Servia_UI ya tienen su CLAUDE.md con estos datos; úsalos de ejemplo. -->
- Instalar dependencias:
- Correr en local:
- Pruebas:
- Lint:

## Convenciones del código

<!-- Lo propio de este repo: estructura de carpetas, cómo se agrega una ruta/pantalla, cómo se llama a la API. Ver docs/arquitectura.md, sección "Lo que ya está implementado". -->
- Las reglas de negocio se validan en la API, nunca solo en las apps (decisión T3).
- Textos de la interfaz, issues y commits en español.

## Cómo trabajar aquí

- Cada issue de este repo es la parte de una historia que le toca a este repo (o una tarea técnica), con su propia rama y su PR hacia `dev` (decisión T8). Lee sus secciones *Qué hay que hacer*, *Criterios* y *Cómo probarlo* antes de programar.
- Antes de abrir un PR que toque reservas, horarios o cuentas, usa la skill `verificar-reglas`.
