---
name: contexto-servia
description: Carga el contexto del proyecto Servia (producto, MVP de 29 historias, reglas de negocio RN-01 a RN-62, decisiones del Product Owner, arquitectura NestJS + Firebase + Flutter + PWA, equipo y convenciones). Úsala al empezar cualquier trabajo en Servia_BE, Servia_UI, Servia_Movil o Servia_Contexto, o cuando una pregunta dependa de cómo funciona Servia y no tengas ese contexto cargado.
---

# Contexto de Servia

1. Lee `../../AGENTS.md` (relativo a esta skill). Es el resumen del proyecto y las reglas para agentes.
2. Según la tarea, lee también lo que corresponda de `../../docs/`:
   - Vas a programar una historia → `mvp.md` (la sección `### MVP-xx`), `reglas-de-negocio.md` y `arquitectura.md`.
   - Vas a tocar reservas, horarios o estados → `reglas-de-negocio.md` (incluye el diagrama de estados) y `decisiones.md`.
   - Vas a nombrar cosas en código o pantallas → `glosario.md`.
   - Vas a trabajar con issues, ramas o PR → `equipo-y-forma-de-trabajo.md` y `flujo-de-trabajo-git.md`.
   - Vas a crear una issue → créala en el repo donde se programa y escribe su cuerpo con `../../plantillas/issue.md` (o `issue-qa.md` para QA). Para historias del MVP usa la skill `historia-a-issue`.
   - Necesitas saber de dónde salió una historia o qué quedó fuera del MVP → `historias-de-usuario.md`.
   - Necesitas saber qué issues existen, en qué sprint y de quién → `estado-del-proyecto.md`; para manejar el tablero → `tablero.md`.
3. Si `../Servia_Contexto/` existe junto al repo actual, puede tener una versión más nueva de los documentos que la del plugin instalado. Si no coinciden, usa la del repo clonado.

No repitas todo el contexto al usuario; úsalo para trabajar y cita IDs (`MVP-18`, `RN-41`, `D4`) cuando expliques una decisión.
